# Reproduction and demonstration boundaries

This archive is a publication-ready **case study**, not an installable VM image. Original source and configuration exports are required for exact reproduction. Do not overwrite a working lab based on this documentation.

Required original materials:
- Five isolated Linux VM exports or equivalent VMware snapshots, with their networking configuration.
- Original Core shell scripts, Glass Go package, Sentinel Go packages, and service unit files.
- Redacted peer templates, not actual private keys.
- Netplan, routing and firewall exports reviewed for secrets and current correctness.
- Original captures and test output, if available.

Safe demonstration checklist in your own isolated VM lab:
1. Verify VM segment mapping and WireGuard handshake state.
2. Confirm the two remote identities and the protected service health.
3. Test the baseline role matrix using benign HTTP service requests.
4. Verify site routing and the baseline Dev/service permissions.
5. Check existing Sentinel event logs and isolation/recovery records, without disruptive changes.
6. Open Glass; compare displayed policy data to the current read-only state. Confirm the management UI separately in a snapshot or disposable copy.

Read-only status commands in the authorized lab: `ip addr`, `ip route`, `wg show` (redact peer identifiers before publishing), `systemctl status`, and `iptables -S` (do not publish private network details outside the lab). No services or configurations were changed when producing this case study.

See [source inventory](../source-inventory/FILES.md) for recovery targets.
