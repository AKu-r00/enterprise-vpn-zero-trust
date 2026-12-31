# Final lab architecture

## VM-to-network mapping

| VM | VMware connections and logical interfaces | Responsibilities |
|---|---|---|
| server-vpn | net-lab, net-inside; WireGuard wg0; maintenance network where configured | Central transit endpoint, internal gateway, remote policy, Glass and Sentinel |
| client-vpn | net-lab; WireGuard wg0 and wg1 | Simulates separate RH and Finance remote peers on one Linux system |
| interne | net-inside | Three protected demonstration HTTP services; no direct public exposure intended |
| sec-vpn | NAT (ens33, DHCP), net-lab (ens37), net-site (ens38); WireGuard wgsite | Remote-site router, forwarding, site policy, NAT, logical Security sector, Sentinel-site |
| dev-vpn | net-site; maintenance NAT if configured | Routed Dev endpoint, route to protected LAN via site router; no WireGuard client |

The exact guest OS releases, CPU/RAM allocations and VMnet numbers were not established by this conversation. LAN Segment names, role assignment and final addresses were recovered. Earlier temporary addresses for Dev and Security on net-inside were superseded by their final site roles.

| Plane | Network | Function |
|---|---|---|
| Transit | net-lab / 10.10.10.0/24 | Simulated transit, central gateway 10.10.10.1, remote client .2, site gateway .4 |
| Protected | net-inside / 192.168.50.0/24 | Central gateway .1, service VM .10 |
| Remote site | net-site / 192.168.60.0/24 | Site gateway .1, Dev .10 |
| Encrypted overlay | 10.0.0.0/24 | Central .1, RH .2, Finance .3, site gateway .10 |

## Remote flow

The remote client's two WireGuard interfaces represent different peer identities. A source-based policy routing rule selects the corresponding interface/route for traffic from the Finance tunnel identity. The central gateway receives the packet, applies its remote policy, and forwards permitted traffic to the protected network. The internal service host presents RH (TCP 8081), Finance (TCP 8082), and Dev (TCP 8083) demonstration services.

## Site flow

Dev sends traffic for 192.168.50.0/24 to the site gateway at 192.168.60.1. The site gateway applies local policy while the original source address remains visible, then forwards permitted traffic through its WireGuard site tunnel. The lab used NAT/MASQUERADE on the site gateway and forwarding at the central gateway. Translation means the central gateway cannot infer a distinct end-user identity behind a shared site tunnel. This is why sector enforcement belongs before translation at the site gateway.

## Management and persistence

Glass is hosted at the central gateway. It combines central policy data and a management channel to the site router. That channel is logically distinct from user traffic, even though this prototype shares a transit network. Service persistence relies on systemd, netplan, sysctl and saved netfilter rules. The transcript confirms TCP tests after reboot; exact boot-service artifacts are missing.

See [topology](../diagrams/01-hybrid-topology.png) and [component diagram](../diagrams/02-components.png).
