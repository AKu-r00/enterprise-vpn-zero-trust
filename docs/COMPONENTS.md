# Component and module inventory

## Core

- WireGuard: encrypted tunnel transport and cryptographic peer authentication.
- Shell provisioning scripts: `setup-server.sh` and `add-client.sh` existed on the gateway.
- Linux network forwarding and routing; per-source policy routing for multiple remote identities on one test VM.
- Site router: subnet routes, forwarding, NAT and persistent site tunnel.
- Protected HTTP demo services: role-specific RH, Finance, Dev content on one internal VM.

## Glass (Go)

The original directory listing includes `main.go`, `capture.go`, `dashboard.go`, `go.mod`, and metadata for peers. The dashboard includes traffic history, per-peer information, event activity, capture comparison, and a Zero-Trust access matrix. The transcript records root cause analysis for stale executable versions, broken HTML insertions, and initial asynchronous loading bugs.

| Original route or view | Purpose |
|---|---|
| `/` | Dashboard |
| `/api` | Peer/traffic state |
| `/api/history` | Traffic history |
| `/api/events` | Event summaries |
| `/api/capture` | Capture comparison |
| `/api/policy` | Combined policy view for remote and site chains |

Management and provisioning extensions were developed; the user reported an interactive access-rule change working. Successful compilation alone does not validate the full management/provisioning workflow.

## Zero-Trust

The central and site chains implement a documented role/sector matrix at the resource-port level. Remote identities use individual peer addresses; site traffic uses the local origin address before NAT. Tests use TCP access to services, not ICMP reachability, to judge application permissions.

## Sentinel (Go)

- Version 1: consume kernel journal entries, parse policy violations, classify by rule, source and destination service, count observations.
- Version 2: policy enforcement feedback can isolate a repeatedly violating lab identity.
- Version 3: temporary ban and automatic release; synchronization and a timer were described.
- Distributed extension: Sentinel-site on the site router captures local policy violations before source translation.

Actual source code blocks for several modules were replaced by bracketed descriptions in the archived transcript. They must be restored from the original VMs before source-level reproduction. The recorded remote ban test and alerts are preserved as sanitized evidence. Site response and automatic release lack complete raw logs in the supplied transcript.

## Security-critical distinction

Encryption does not itself authorize business-resource access. A VPN joins a network; the policy layer decides the permitted service. The source-address policy is a lab approximation of identity; it does not prove user identity on a shared workstation without additional authentication and device controls.
