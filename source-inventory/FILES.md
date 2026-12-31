# Source recovery inventory

The attached conversation is not the original repository. Bracketed messages such as "[Code policy.go complet]" do not contain recoverable bytes.

| Original location or artifact | Evidence | Required before a runnable release |
|---|---|---|
| server: ~/vpn-core/setup-server.sh | Directory listing, line 1953 | Export |
| server: ~/vpn-core/add-client.sh | Directory listing, line 1950 | Export |
| server: ~/vpn-core/glass/{main.go,capture.go,dashboard.go,go.mod} | Listing, lines 4164–4177 | Export final directory |
| server: ~/vpn-core/glass/policy.go | Described and compiled, policy API observed | Export |
| server: Glass management/provisioning extensions | Mentioned, final build observed | Export |
| server: ~/vpn-core/sentinel/ | Build and alerts captured | Export |
| site: ~/sentinel-site/ | Deployment and compilation reported | Export |
| WireGuard configuration | Contains private key material | Export sanitized templates only; rotate exposed keys |
| Network, firewall and systemd configuration | Described in conversation | Export read-only and sanitize |
| VMware images, screenshots | Not attached | Export only if appropriate |

No original code file has been invented. The PNGs and Markdown files in this archive are new drawings and public documentation.
