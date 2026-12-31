# Sanitized transcript evidence

Source: the user's `conversation_vpn_mahdi.md`. Selected excerpts from operator messages are presented below, with commands/channel prompts removed where they are not needed. They are not new screenshots or a new live validation. The full private transcript contains key material and is not copied.

## Remote roles, after reboot (lines 1125–1138)

```text
RH identity → RH service:
Service RH
Service RH

RH identity → Finance service:
[no matching response text in transcript]

Finance identity → Finance service:
Service Finance
Service Finance

Finance identity → RH service:
[no matching response text in transcript]
```

The role isolation test used service-content matching, not an explicit HTTP status/exit-code record for denied requests. Internal services had been manually restarted before the first post-reboot test. Later automatic service setup was acknowledged.

## Site persistence, after reboot (lines 2775–2784)

```text
PING 192.168.50.10 (192.168.50.10) 56(84) bytes of data.
64 bytes from 192.168.50.10: icmp_seq=1 ttl=62 time=11.3 ms
64 bytes from 192.168.50.10: icmp_seq=2 ttl=62 time=8.00 ms
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
Service RH
Service RH
```

This occurred before the site-segmentation test. The two ping samples do not form a latency benchmark.

## Security role access (lines 2987–2997)

```text
Service RH
Service RH
Service Finance
Service Finance
Service Dev
Service Dev
```

The complementary Dev isolation was reported by the operator at line 3018; raw per-service responses were not pasted.

## Sentinel central detection (lines 3574–3601)

```text
SENTINEL v1 - Detection des violations
Surveillance du Zero-Trust en cours...
[ALERTE] 14:02:39
  Type    : RH-vers-FIN
  Source  : 10.0.0.2 (tentative #1)
  Cible   : port 8082
[ALERTE] 14:02:52
  Type    : RH-vers-FIN
  Source  : 10.0.0.2 (tentative #2)
  Cible   : port 8082
[ALERTE] 14:02:52
  Type    : RH-vers-FIN
  Source  : 10.0.0.2 (tentative #3)
  Cible   : port 8082
[ALERTE] 14:02:54
  Type    : RH-vers-FIN
  Source  : 10.0.0.2 (tentative #4)
  Cible   : port 8082
[ALERTE] 14:03:04
  Type    : FIN-vers-RH
  Source  : 10.0.0.3 (tentative #1)
  Cible   : port 8081
[ALERTE] 14:03:06
  Type    : FIN-vers-RH
  Source  : 10.0.0.3 (tentative #2)
  Cible   : port 8081
```

## Sentinel response (lines 3666–3671, 3697–3706)

The archived output reports a successful ban of the RH lab identity. Its normally permitted service then returned no matched text, while the Finance identity still returned `Service Finance`. Exact response policy configuration is not reproduced here. Temporary release was subsequently acknowledged by the operator; the release log is missing.

## Glass combined policy API (lines 4444–4458)

```text
"source": "10.0.0.2", "chain": "ZEROTRUST"
"source": "10.0.0.3", "chain": "ZEROTRUST"
"source": "10.0.0.2", "chain": "ZEROTRUST"
"source": "10.0.0.3", "chain": "ZEROTRUST"
"source": "192.168.60.10", "chain": "ZTSITE"
"source": "192.168.60.10", "chain": "ZTSITE"
"source": "192.168.60.10", "chain": "ZTSITE"
```

The lines are selected and paired for readability, not a complete JSON export.

## Glass compilation (lines 5072–5074, 5089–5092)

```text
--- build : 0 ---
--- build : 0 ---
```

The operator subsequently stated that the interactive policy change worked (line 5345). The final provisioning and complete UI integration tests are not present. The transcript describes screenshots but does not contain their image bytes, so none are fabricated.
