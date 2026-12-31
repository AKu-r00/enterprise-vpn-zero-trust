# Enterprise VPN Zero-Trust Lab

**Hybrid VPN infrastructure with peer-based network segmentation, observability and distributed defensive response.**

![WireGuard](https://img.shields.io/badge/WireGuard-Encrypted%20transport-88171A?logo=wireguard&logoColor=white)
![Go](https://img.shields.io/badge/Go-Dashboard%20%26%20Sentinel-00ADD8?logo=go&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Networking-FCC624?logo=linux&logoColor=black)
![VMware](https://img.shields.io/badge/VMware-5%20VMs-607078)
![Security](https://img.shields.io/badge/Security-Segmentation-20776E)

[Architecture](#architecture) · [Components](#the-four-components) · [Access policy](#access-policy) · [Operations](#management-and-persistence) · [Validation](#validation) · [Documentation](#documentation)

## Why I built this

A VPN can encrypt network traffic without giving an organization meaningful control over which resources an employee should reach. A site-to-site VPN introduces another problem: several machines can share a single tunnel identity. How do we keep their business permissions separate?

This lab explores the answer with **WireGuard, two VPN deployment models, independently enforced access policy, real-time network visibility, and defensive feedback**. It was built as a five-machine virtual environment rather than a single VPN server.

| 5 Linux VMs | 3 isolated LAN segments | 2 VPN modes | 4 system components |
|---|---|---|---|
| Central gateway, remote client, protected services, site gateway, Dev workstation | Transit, protected LAN, remote site | Individual remote peers and routed site | Core, Glass, Zero-Trust, Sentinel |

> **Repository scope:** documentation of the implemented lab and archived test results. Original source files and VM exports have not been recovered into this public repository; this is not an installable code release.

## Architecture

![Full hybrid topology](diagrams/01-hybrid-topology.png)

### Virtual infrastructure

| Virtual machine | Networks / interfaces | Purpose |
|---|---|---|
| **server-vpn** | Transit 10.10.10.1, internal 192.168.50.1, WireGuard 10.0.0.1 | Central gateway, tunnel termination, remote policy, Glass and Sentinel |
| **client-vpn** | Transit 10.10.10.2, RH 10.0.0.2, Finance 10.0.0.3 | Simulates two individual VPN peers on one VM |
| **interne** | Protected LAN 192.168.50.10 | Three internal role-specific HTTP services |
| **sec-vpn** | Transit 10.10.10.4, remote LAN 192.168.60.1, tunnel 10.0.0.10 | Site gateway, local sector policy, source translation, Sentinel-site |
| **dev-vpn** | Remote LAN 192.168.60.10 | Development workstation routed through sec-vpn; no individual VPN client |

### Network planes

| VMware segment | Subnet | Responsibility |
|---|---|---|
| `net-lab` | 10.10.10.0/24 | Simulated transit network between VPN endpoints |
| `net-inside` | 192.168.50.0/24 | Protected HTTP services and central gateway |
| `net-site` | 192.168.60.0/24 | Remote office and site gateway |
| WireGuard overlay | 10.0.0.0/24 | Tunnel peer identities |
| Maintenance NAT | VMware-assigned, where configured | Installation and maintenance connectivity, separate from intended business flows |

### How the VPN modes differ

**Remote access.** RH and Finance are separate WireGuard peers, even though the lab simulates them on the same client VM. Source-aware routing selects the correct tunnel on that client. The central gateway then evaluates each peer's access to the protected RH, Finance or Dev service.

**Site-to-site.** The Dev workstation sends its protected-network traffic through the remote gateway. That gateway observes the original workstation source, checks local sector policy, and forwards permitted traffic through a shared site tunnel. The central gateway sees the trusted site peer after translation rather than a distinct employee identity. This is why fine-grained site policy must be enforced before NAT.

The full [VM interfaces and data flows](docs/ARCHITECTURE.md) describe the network planes and management path.

## The four components

![Component architecture](diagrams/02-components.png)

### Core — encrypted transport

Core comprises the WireGuard endpoints, peer provisioning scripts, Linux forwarding, routing, and the site gateway. WireGuard binds a peer to its cryptographic identity; it does not automatically decide business-resource permission. Linux implements the routing paths necessary to reach the internal services. Persistent networking and service units support reboot recovery.

**Technologies:** WireGuard, Linux networking, netplan, systemd, shell scripts.

### Zero-Trust — independent authorization

The policy layer separates transport connectivity from permission to reach a resource. The central gateway handles individual peer permissions; the site gateway handles local sector permissions. Keeping the site decision ahead of translation avoids conflating several workstation sources with the shared site identity.

This is a network-level Zero-Trust-inspired design, not a claim of a comprehensive enterprise ZTNA implementation.

### Glass — management and observability

Glass is the Go-based web application on the central gateway. It brings tunnel status, per-peer traffic, historical counters, policy, events and capture comparisons together so an operator can inspect the current running environment.

| View / route documented | Responsibility |
|---|---|
| `/` | Dashboard |
| `/api` | Current peer and traffic state |
| `/api/history` | Traffic history |
| `/api/events` | Event summaries |
| `/api/capture` | Encrypted/plaintext capture comparison |
| `/api/policy` | Combined central and remote-site policy view |

The transcript records a working combined-policy response and a successful final Go build; the operator also reported a successful interactive rule change. The complete provisioning and management lifecycle is not independently validated. Glass is privileged administration software and must not be exposed as a public management interface.

### Sentinel — distributed defensive feedback

Sentinel is a Go service that observes kernel policy logs. Its design separates observation, repeated-violation attribution, controlled isolation and recovery. A central Sentinel instance observes remote peers; Sentinel-site observes the remote LAN before NAT hides the original source. The prototype records a central isolation test with the other peer remaining reachable. Site response and timed release have less complete archived evidence.

![Sentinel logical flow](diagrams/04-sentinel-flow.png)

## Access policy

The protected server offers three demonstration services: RH on TCP 8081, Finance on TCP 8082 and Dev on TCP 8083. Role and service names represent synthetic departments in the lab.

![Recorded baseline access matrix](diagrams/03-access-matrix.png)

This matrix represents the **recorded baseline**, not the final live firewall configuration. Dev-site outcomes are operator-reported; untested cells are explicitly marked. A later management demo changed a rule. Service-port tests, rather than ping alone, are the relevant authorization checks.

## Management and persistence

- WireGuard provides the transport layer; routing and forwarding connect network planes.
- Persistent service and network configurations were described to survive reboot.
- Glass presents both policy zones over a logical management path.
- Sentinel consumes policy-denial telemetry for defensive response.
- Management of privileged policy is a separate trust boundary from ordinary VPN traffic.

The initial reboot test required manually restoring the RH/Finance HTTP services. Later service persistence was described but not independently rerun.

## Validation

| Observed scenario | Archived result |
|---|---|
| RH remote / Finance remote service matrix | Both own-role responses shown; opposite-role requests had no matching response |
| Site tunnel after reboot | 2/2 ICMP replies, followed by an HTTP service response |
| Security gateway access | All three protected service responses shown |
| Dev-site segmentation | Reported successful; complete per-service terminal output unavailable |
| Sentinel alerts | Six recorded violations across two identities |
| Central defensive isolation | RH service no longer responded as before; Finance remained reachable |
| Glass policy | Central and site chains returned in JSON |
| Glass build | Final Go build returned exit code 0 |

Every test is mapped to the available source transcript in the [validation register](docs/VALIDATION.md) and [sanitized observations](evidence/OBSERVATIONS.md). These are archived outcomes, not new executions. No throughput or latency benchmark is supplied.

## Design decisions and security limits

| Choice | Why it matters |
|---|---|
| Separate transit, protected and remote-site segments | Makes the topology and policy boundaries explicit |
| Two individual peers plus one shared site tunnel | Demonstrates both remote-work and office connectivity |
| Pre-NAT authorization and site-local observation | Preserves the original site source for policy and monitoring |
| Independent monitoring and transport services | Allows security and visibility to be reasoned about separately |
| Distinguish read-only visibility and privileged policy management | Limits the impact of a management-plane compromise |

The original lab used address- and port-based authorization rather than continuous IAM/device posture. A production-quality version would require authenticated management, scoped privileges, change auditing, rollback, a comprehensive default-deny policy and independent tests. See [security model](docs/SECURITY.md) and [design decisions](docs/DESIGN_DECISIONS.md).

## Documentation

| If you want to… | Start here |
|---|---|
| Understand the topology and every VM | [Architecture](docs/ARCHITECTURE.md) |
| Inspect the modules and API views | [Components](docs/COMPONENTS.md) |
| Understand the engineering trade-offs | [Design decisions](docs/DESIGN_DECISIONS.md) |
| Evaluate access control and residual risks | [Security](docs/SECURITY.md) |
| Review what was actually tested | [Validation register](docs/VALIDATION.md) · [Evidence](evidence/OBSERVATIONS.md) |
| Prepare a demonstration safely | [Reproduction boundaries](docs/REPRODUCTION.md) |
| Recover the original implementation | [Source inventory](source-inventory/FILES.md) |
| Plan future improvements | [Roadmap](docs/ROADMAP.md) |

```text
.
├── README.md
├── docs/                 # Technical reference and design rationale
├── diagrams/             # PNG schematics and editable Graphviz sources
├── evidence/             # Sanitized test observations and access matrix
└── source-inventory/    # Original artifacts to recover
```

## Author

**Mahdi KAJJAR** · Cybersecurity engineering, EMSI Casablanca

Skills demonstrated: network engineering, Linux administration, VPN architecture, Go service development, segmentation, policy testing, monitoring, and defensive automation.

The original code and licenses must be reviewed before a source release. The public documentation does not include private keys or live peer configurations.
