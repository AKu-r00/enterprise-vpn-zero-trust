# Design decisions

This page explains how the original project separates networking, authorization, visibility and response. It is a design rationale, not a new implementation.

| Problem | Design choice | Trade-off |
|---|---|---|
| VPN connectivity can be mistaken for authorization | Treat encrypted peer identity and resource permission as distinct controls | Requires independent policy testing |
| More than one remote user needs a different business role | Use separate WireGuard peers in the remote-user demonstration | The two peers share a lab VM, unlike real managed employee devices |
| A site tunnel aggregates several origins | Apply sector policy on the site gateway, before NAT | Site gateway becomes a trusted local policy point |
| A central sensor loses visibility into translated source addresses | Observe policy violations within both enforcement zones | Distributed observations require consistent clocks and state reconciliation |
| A dashboard should show what the running network actually does | Expose tunnel, policy and event observations via Glass | Privileged management cannot be treated as a normal end-user web app |
| Defensive isolation can disrupt legitimate access | Bound and review isolation; allow recovery | Production response policy needs stronger independent verification |
| Reboots may invalidate transient networking state | Use persistent network and service configuration | Successful network recovery does not prove every application service restarted |

## Reading one request

For a remote worker, the two main questions are whether the tunnel routes the request and whether the central access policy authorizes its destination service. For the site workstation, the corresponding questions are whether the local gateway permits that originating sector and whether the authorized request is routed through the shared tunnel. Glass's observations and Sentinel's logs provide complementary operator visibility.

## Scope

The design demonstrates service segmentation, not a complete transactional IAM, device posture or universal security policy. The original source packages and live VM state must be recovered before changing or redeploying the implementation. See [evidence](VALIDATION.md) for observed outcomes.
