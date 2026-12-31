# Roadmap (not claimed as implemented)

## Confirm the existing baseline

- Export original Core, Glass and Sentinel code with an explicit source revision.
- Verify full UI provisioning, deprovisioning, consistent first render, and policy rollback.
- Verify temporary isolation/release and distributed site response from raw logs.
- Document exact VM/software versions and clean-lab installation.

## Technical VPN extensions discussed

- Kill switch when tunnel state is lost, designed and tested without bypassing legitimate policy.
- Key rotation with safe revocation and auditable lifecycle.
- Multipath/failover and tunnel health measurements.
- Split-tunnelling policy, dynamic microsegmentation, NAT traversal.
- Flow observability, tunnel quality and anomaly monitoring.
- Versioned policies, what-if simulation and topology visualization.

Neither the suggested adaptive policy nor the VPN honeypot tunnel is shown as built. The AI deception system GhostNet is a separate project.
