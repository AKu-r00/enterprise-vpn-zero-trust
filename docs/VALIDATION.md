# Validation register

All results are recovered from the provided transcript. Direct excerpts are in [sanitized evidence](../evidence/OBSERVATIONS.md). No original VM was accessed and no tests were run during repository assembly.

| ID | Scenario | Result | Confidence/source |
|---|---|---|---|
| V01 | RH remote to RH service | HTTP content shown | Direct terminal lines 1125–1130 |
| V02 | RH remote to Finance service | No matching output | Direct terminal line 1131; consistent with policy, no HTTP exit code captured |
| V03 | Finance remote to Finance service | HTTP content shown | Direct terminal lines 1134–1136 |
| V04 | Finance remote to RH service | No matching output | Direct terminal lines 1137–1138 |
| V05 | Site tunnel and forwarding after reboot | 2 transmitted, 2 received, 0% loss; service responded | Direct terminal lines 2774–2784; before site-segmentation test |
| V06 | Security site gateway access | Three service responses | Direct terminal lines 2987–2997 |
| V07 | Dev site segmentation | Operator reports success | Operator line 3018; raw per-service output absent |
| V08 | Sentinel central alerts | 6 logged violations, 2 source identities | Direct terminal lines 3574–3601 |
| V09 | Sentinel isolation | Alert; RH service no matching response; Finance still replies | Direct terminal lines 3666–3671 and 3697–3706 |
| V10 | Automatic release | Operator reports completion | Lines 3807–3813; no final timed event log |
| V11 | Sentinel-site | Compilation/deployment described | Lines 3895–3906; enforcement result ambiguous |
| V12 | Glass reads local + site policies | Both chains in returned JSON | Direct terminal lines 4444–4458 |
| V13 | Glass build | Go build returned 0 | Direct terminal lines 5072–5092 |
| V14 | Interactive policy change | Operator says change worked via service test | Line 5345; not a complete UI/role management regression |

The first reboot demonstration required manually re-starting RH and Finance HTTP services. Later systemd setup was acknowledged but not independently rerun here.
