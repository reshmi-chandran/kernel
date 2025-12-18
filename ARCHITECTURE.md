# Windows Kernel Driver Architecture

## Purpose
- Provide a Windows kernel driver that can **monitor and control** file upload/download and clipboard copy/paste operations triggered by a designated user-space application.
- Expose a reliable policy/telemetry channel between user mode and kernel so the application can enforce decisions with low latency and strong isolation.

## Scope and Assumptions
- Target OS: Windows 10/11 x64, Secure Boot enabled, HVCI compatible.
- Driver model: KMDF + supporting filter components (File System Mini-Filter, Windows Filtering Platform callouts).
- Driver is signed (EV + attestation/Cross-Signed for test) and shipped with an installer that registers filters and required WFP sublayers.
- Clipboard control is primarily a user-mode concern; the driver supplies enforcement hooks and process validation but does not bypass the Win32 clipboard API.

## High-Level Architecture
```
[User App] ──API──> [User-Space Controller/Service]
                         │  ▲
               policy IOCTL│  │events/decisions
                         ▼  │
                    [KMDF Control Driver]
                    ├─ IOCTL interface + policy cache
                    ├─ File System Mini-Filter (FltMgr)
                    ├─ WFP Callouts (ALE/Stream/HTTP layers)
                    └─ Event/decision queues (nonpaged lookaside)
```

## Components
- **User-Space Controller/Service**
  - Runs with least privileges required to manage policy and consume telemetry.
  - Owns policy storage (local DB/registry) and sends updates to the driver via IOCTLs.
  - Receives events from the driver, performs allow/deny decisions (optionally ML/regex rules), and returns verdicts.
  - Handles clipboard monitoring using Win32 APIs (`AddClipboardFormatListener`, window message pump) and requests driver validation when needed (e.g., ensure the triggering process is the approved one).

- **KMDF Control Driver**
  - Creates a device object with secure ACLs (only the controller SID allowed). Exposes IOCTLs for policy updates, event retrieval, and decision submission.
  - Caches active policy in nonpaged memory; validates input (buffer lengths, handles, process IDs).
  - Provides a bounded event queue and completion queue to avoid unbounded allocations; timeouts fail-safe per policy (fail-open or fail-closed).
  - Uses ETW provider for operational telemetry and debug tracing.

- **File System Mini-Filter (FltMgr)**
  - Attaches at a moderate altitude to observe `IRP_MJ_CREATE`, `IRP_MJ_WRITE`, `IRP_MJ_READ`, `IRP_MJ_SET_INFORMATION`.
  - Filters by originating process/image and target paths to catch application-triggered file moves/downloads/uploads to disk.
  - Sends metadata (process, user SID, path, operation, size, hash snippet) to the driver core for policy evaluation; supports synchronous blocking.

- **Windows Filtering Platform (WFP) Callouts**
  - Registers sublayer and callouts at ALE_CONNECT/ALE_FLOW_ESTABLISHED for TCP and at stream/HTTP layers for payload inspection when policy requires.
  - Correlates flows to the originating process (via `FWPS_CONNECTION0`/`FWPS_INCOMING_VALUES` fields).
  - Classifies upload/download attempts; can block or permit before connect/first send. For HTTPS, relies on SNI/endpoint/IP/port/process rules (content inspection only if TLS termination is allowed by policy and legal).

- **Clipboard Control Path**
  - Implemented primarily in the user-space controller using Win32 clipboard APIs to detect copy/paste events.
  - Driver provides process identity validation and optional rate limiting: the controller can request a token/lease from the driver before allowing clipboard operations, ensuring only the approved process triggers them.
  - Avoids unsupported kernel hooks into `win32k.sys`, keeping the solution forward-compatible and stable.

## Data and Control Flows
- **Policy Update**
  1) Controller builds rules (process allowlist, paths, domains, sizes, MIME types, timeouts).
  2) Sends IOCTL to the driver; driver validates and updates in-memory policy atomically.

- **File Operation (download/upload to disk)**
  1) Mini-filter pre-operation callback captures metadata.
  2) Driver checks fast-path rules; if uncertain, enqueues event to controller.
  3) Controller returns allow/deny; driver completes the IRP accordingly. On timeout, use configured default (fail-closed for sensitive targets, fail-open for availability).

- **Network Upload/Download**
  1) WFP callout at ALE_CONNECT/ALE_FLOW_ESTABLISHED classifies the flow (process, endpoint).
  2) Optional deeper inspection at stream/HTTP layers if policy requires content-type/size checks.
  3) Driver enforces allow/deny before data leaves/enters; controller involvement as above for complex rules.

- **Clipboard Copy/Paste**
  1) Controller receives clipboard change notifications in user mode.
  2) For sensitive contexts, controller asks driver to confirm the triggering process and to enforce a token/lease.
  3) If policy denies, controller clears clipboard or blocks paste action; driver can log and rate-limit to prevent abuse.

- **Logging and Telemetry**
  - ETW channels for high-volume diagnostics; optional user-mode forwarding to SIEM.
  - Persistent audit trail stored by controller (not in kernel) to keep the driver lean.

## Security and Hardening
- Strict device ACLs; only the trusted controller service can open handles/IOCTLs.
- Validate all user buffers; probe and lock paged buffers; avoid double fetch.
- Minimize attack surface: no undocumented hooks, no SSDT/inline patching; rely on supported filter frameworks.
- Use nonpaged lookaside lists for buffers; guard against pool overflow and use quotas per client.
- Enforce context checks: verify caller PID/TID/SID where applicable.
- Support secure boot, HVCI, and CFG; build with /GS, /guard:cf.

## Reliability and Performance
- Bounded queues with back-pressure; per-flow and per-process rate limits.
- Timeouts with clear policy defaults; watchdog to drain stale requests if controller dies.
- Degraded mode: allow-list essential system processes; optionally fail-open to keep system usable when policy service is down (configurable).
- Comprehensive tracing flags to diagnose latency; use WPP tracing in production.

## Testing Strategy
- Unit tests for policy parser and IOCTL contract (user-mode).
- Driver Verifier (with filter verifier settings) in pre-production.
- WFP and mini-filter integration tests using test signing on isolated VMs.
- HLK/WHQL runs for target OS SKUs; performance baselines under upload/download stress and clipboard storm scenarios.

