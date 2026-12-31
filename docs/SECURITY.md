# Security design and limitations

## Network policy

| Origin | RH service | Finance service | Dev service |
|---|---|---|---|
| RH remote | Allow | Deny | Not evidenced |
| Finance remote | Deny | Allow | Not evidenced |
| Dev site | Deny (reported) | Deny (reported) | Allow (reported) |
| Security / site gateway | Allow | Allow | Allow |

This is the recorded baseline. A later demonstration temporarily adjusted Dev-to-RH permission through Glass; the final live matrix was not re-exported. Do not treat this table as current configuration state.

## Security properties

- Distinct WireGuard peers for remote identities.
- Segregated transit, protected LAN and remote-site LAN.
- Local pre-NAT sector filtering for the site model.
- Kernel log based monitoring and reversible isolation.
- Separation of transport, authorization, observability and response.

## Critical boundary: management plane

Glass needs privileged visibility and policy-management capability on both gateways. The transcript describes SSH-based management and elevated network privileges. This is a critical trust boundary: a console compromise must not become unrestricted firewall control. Production deployment would require separate management segmentation, console authentication and authorization, narrowly scoped administration privileges, change auditing, atomic policy changes, rollback and strong protection of management credentials. Their deployment is not established by the transcript.

## Limitations

- Role mapping is by tunnel/source address and destination port, not full user-aware authorization or device posture.
- The Security role is modelled by the site router's own local traffic, which is distinct from forwarded traffic. It is not a per-employee IAM implementation.
- The base matrix is not evidence of full default-deny policy across protocols/ports.
- ICMP routing and TCP access control are different. A failed cross-segment ping is not proof of comprehensive isolation.
- Temporary defensive isolation can affect legitimate business access and needs operator oversight.
- Historical test results do not establish production robustness or compliance.
- The original conversation contained private WireGuard key material. It is excluded from this repository. If those keys are still in use, rotate them before exposing the project or network.

