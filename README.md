# Free Proxy Scanner

> **Really tested** free proxy aggregator. Every proxy below was fetched from public sources, tunneled through with Xray/sing-box, and verified to actually change your egress IP. No CSV-validation theater, no blind relisting.

![working](badges/working.json) ![alive](badges/alive.json) ![speed](badges/speed.json) ![up-speed](badges/up-speed.json) ![max-speed](badges/max-speed.json) ![clean](badges/clean.json) ![countries](badges/countries.json) ![sources](badges/sources.json) ![updated](badges/updated.json)

## What this is

A GitHub Actions pipeline (runs daily) that fetches free proxy configs from **173 URL subscriptions** and **81 Telegram channels**, parses 9 protocols (vless / vmess / trojan / ss / hysteria2 / hysteria / tuic / socks / http), deduplicates them, and **actually connects through every single one** to separate working proxies from dead ones.

Latest run: **2026-12-07 13:40:18 UTC** — 125873 unique proxies collected from 100/100 URL sources and 8/8 Telegram channels; **4518** endpoints really tested, **1115** reachable, **1076** verified working (egress IP confirmed changed) across **40 exit countries** — **185** of them on unflagged ('clean') exit IPs and **296** on residential IPs.

## How the testing works (the *really* part)

```mermaid
flowchart LR
  S1[URL subs<br/>+ Telegram] --> F[fetch &<br/>parse]
  F --> C[clean &<br/>dedupe]
  C --> T1[phase 1<br/>connectivity<br/>gstatic 204]
  T1 -->|reachable| T2[phase 2<br/>exit IP + ISP +<br/>reputation check]
  T1 -->|dead| X[drop]
  T2 -->|egress changed| T3[↓ 1 MB + ↑ 0.5 MB<br/>speed test]
  T2 -->|same IP| X2[mark leak]
  T3 --> R[README + subs<br/>+ badges]
```

1. **Phase 1 — connectivity.** Each proxy is loaded as an outbound into a real Xray or sing-box instance (or used directly via `curl -x` for plain http/socks). An HTTPS request to `gstatic.com/generate_204` goes through the tunnel with **DNS resolved on the proxy side**. Only an HTTP 204 counts as reachable.
2. **Phase 2 — egress verification.** An ip-api request through the same tunnel must return an exit IP **different from the runner's own IP**. The same lookup also returns the exit's **country, city, ISP, AS number and IP-reputation flags** (datacenter / residential / mobile, proxy-DB listing) — all of which end up in the proxy's name. Proxies that pass phase 1 but keep your IP are marked as leaks and excluded from the working list.
3. **Throughput, both directions.** Working proxies download 1 MB from and upload 512 KB to `speed.cloudflare.com` through the tunnel; the measured down/up rates are the `↓`/`↑` numbers you see in the names and tables.
4. **Engine fallback.** If a proxy fails on Xray, it is retried on sing-box (and vice versa) before being declared dead — some configs only work on one core.

## How to read a proxy name

Every proxy in the subscription files is named so that the node list in your client already tells you **exactly what you would be connecting to** — entry and exit country, the ISP and AS operating the **verified exit IP**, measured download **and upload** speed, the exit IP itself, and the IP's reputation:

```text
#42 🇺🇸 US → 🇩🇪 DE | Contabo AS141995 | ↓12.0 ↑1.2Mbps | 84.247.155.196 | DC·Clean
  │            │        │               │               │                │
 rank   entry→exit   ISP + AS   measured ↓/↑   verified exit   IP type·reputation
```

| tag | meaning |
|-----|---------|
| `↓` / `↑` | measured download / upload throughput through the live tunnel (Mbps); `?` = test failed or skipped
| `DC` | the exit IP belongs to a datacenter / hosting network
| `RES` | residential IP (not in hosting ranges — usually the best bet for not getting blocked as a bot/VPN)
| `MOB` | mobile / carrier IP (CGNAT — often the "cleanest" class for streaming and sign-ups)
| `Clean` | exit IP is **not** listed in ip-api's proxy/VPN/Tor database
| `Flag` | exit IP **is** listed as a proxy/VPN exit — expect streaming and anti-bot blocks
| `→` | entry country → exit country; a single flag means the tunnel exits where it enters (no cross-country relay)

So `#42 🇺🇸 US → 🇩🇪 DE | Contabo AS141995 | ↓12.0 ↑1.2Mbps | 84.247.155.196 | DC·Clean` reads as: rank 42, enter in the US, exit in Germany on a Contabo datacenter address (AS141995) at 12 Mbps down / 1.2 Mbps up, and the exit is not listed in proxy databases.

## Top working proxies

All 1076 working proxies are published in [`subs/all.txt`](subs/all.txt); this table shows the top 25. The `name` column is exactly what your client will show (see [How to read a proxy name](#how-to-read-a-proxy-name)).

| # | name | proto | entry server | latency | engine |
|---|------|-------|--------------|---------|--------|
| 1 | #1 🇺🇸 US | GTT Americ AS48529 | ↓61.8 ↑50.1Mbps | 69.17.3.150 | RES·Flag | `vless` | `69.17.3.150:2001` | 76 ms | singbox |
| 2 | #2 🇺🇸 US | GTHost AS63023 | ↓60.6 ↑25.1Mbps | 95.215.201.143 | DC·Flag | `ss` | `95.215.201.18:19999` | 22 ms | xray |
| 3 | #3 🇺🇸 US | Akamai Technologies AS63949 | ↓56.5 ↑38.3Mbps | 172.236.241.130 | DC·Clean | `vless` | `172.236.241.130:443` | 63 ms | singbox |
| 4 | #4 🇺🇸 US | Akamai Technologies AS63949 | ↓55.5 ↑33.1Mbps | 172.235.51.71 | DC·Clean | `vless` | `172.235.51.71:443` | 63 ms | singbox |
| 5 | #5 🇺🇸 US | Akamai Technologies AS63949 | ↓53.7 ↑33.1Mbps | 172.235.50.209 | DC·Clean | `vless` | `172.235.50.209:443` | 70 ms | singbox |
| 6 | #6 🇺🇸 US | Melbikomas U AS8849 | ↓52.5 ↑26.6Mbps | 95.174.71.177 | DC·Flag | `vless` | `content.plumstatic.com:443` | 173 ms | xray |
| 7 | #7 🇺🇸 US | Akamai Technologies AS63949 | ↓51.1 ↑36.6Mbps | 172.235.32.253 | DC·Clean | `vless` | `172.235.32.253:443` | 67 ms | singbox |
| 8 | #8 🇺🇸 US | HostPapa AS36352 | ↓51.1 ↑32.9Mbps | 192.255.149.219 | DC·Clean | `vless` | `192.255.149.219:443` | 4040 ms | xray |
| 9 | #9 🇺🇸 US | Multacom AS35916 | ↓50.7 ↑33.5Mbps | 148.135.86.162 | RES·Flag | `vless` | `148.135.86.162:10000` | 670 ms | xray |
| 10 | #10 🇺🇸 US | Akamai Technologies AS63949 | ↓50.0 ↑29.4Mbps | 172.233.129.172 | DC·Clean | `vless` | `172.233.129.172:443` | 90 ms | singbox |
| 11 | #11 🇺🇸 US | Psychz Networks AS40676 | ↓45.5 ↑49.2Mbps | 108.181.0.177 | DC·Clean | `ss` | `108.181.9.202:443` | 44 ms | xray |
| 12 | #12 🇺🇸 US | GTHost AS63023 | ↓42.6 ↑35.1Mbps | 23.150.152.65 | RES·Flag | `vmess` | `23.150.152.65:1270` | 61 ms | xray |
| 13 | #13 🇺🇸 US | GSL Networks AS137409 | ↓42.1 ↑28.0Mbps | 173.244.56.6 | DC·Flag | `ss` | `173.244.56.6:443` | 49 ms | xray |
| 14 | #14 🇺🇸 US | GSL Networks AS137409 | ↓41.1 ↑29.0Mbps | 173.244.56.9 | DC·Flag | `ss` | `173.244.56.9:443` | 54 ms | xray |
| 15 | #15 🇺🇸 US | Enzu AS18978 | ↓39.8 ↑42.3Mbps | 38.145.220.193 | RES·Flag | `vless` | `38.145.220.193:443` | 53 ms | xray |
| 16 | #16 🇺🇸 US | GTHost AS63023 | ↓37.8 ↑22.1Mbps | 23.150.152.38 | RES·Flag | `ss` | `23.150.152.38:19999` | 45 ms | xray |
| 17 | #17 🇺🇸 US | HostPapa AS36352 | ↓36.9 ↑31.2Mbps | 107.174.40.74 | DC·Clean | `hysteria2` | `107.174.40.74:443` | 107 ms | singbox |
| 18 | #18 🇺🇸 US | Alibaba Cloud AS45102 | ↓35.9 ↑35.3Mbps | 47.89.232.46 | DC·Flag | `hysteria2` | `47.89.232.46:8443` | 122 ms | singbox |
| 19 | #19 🇺🇸 US | GTHost AS63023 | ↓34.2 ↑18.5Mbps | 169.197.142.68 | DC·Flag | `vmess` | `169.197.142.68:1270` | 4512 ms | xray |
| 20 | #20 🇺🇸 US | DigitalOcean AS14061 | ↓33.0 ↑29.4Mbps | 137.184.89.151 | DC·Flag | `ss` | `137.184.89.151:19999` | 68 ms | xray |
| 21 | #21 🇺🇸 US | Amazon.com AS16509 | ↓32.9 ↑20.7Mbps | 18.144.176.31 | DC·Flag | `vless` | `18.144.176.31:443` | 142 ms | xray |
| 22 | #22 🇺🇸 US | HostPapa AS36352 | ↓28.4 ↑2.0Mbps | 107.175.54.116 | ? | `vmess` | `172.64.145.93:443` | 789 ms | xray |
| 23 | #23 🇺🇸 US | GTHost AS63023 | ↓28.0 ↑18.3Mbps | 169.197.142.68 | DC·Flag | `ss` | `169.197.142.68:19999` | 78 ms | xray |
| 24 | #24 🇺🇸 US | GTHost AS63023 | ↓27.5 ↑19.3Mbps | 216.106.185.141 | DC·Flag | `vless` | `216.106.185.158:443` | 109 ms | singbox |
| 25 | #25 🇺🇸 US | Datacamp AS60068 | ↓24.3 ↑13.9Mbps | 84.17.41.2 | ? | `vmess` | `84.17.41.2:18000` | 245 ms | xray |

## Exit locations — which countries work

Every working proxy, grouped by the country of its **verified exit IP** (phase 2), with a dedicated subscription file per country. Currently 40 countries have at least one working exit.

| country | working | avg speed | best latency | share | list |
|---------|--------:|----------:|-------------:|------:|------|
| 🇺🇸 United States | 260 | 14.6 Mbps | 22 ms | 24% | [`US.txt`](subs/by-country/US.txt) |
| 🇳🇱 Netherlands | 162 | 4.1 Mbps | 434 ms | 15% | [`NL.txt`](subs/by-country/NL.txt) |
| 🇯🇵 Japan | 161 | 4.6 Mbps | 337 ms | 15% | [`JP.txt`](subs/by-country/JP.txt) |
| 🇩🇪 Germany | 151 | 3.3 Mbps | 426 ms | 14% | [`DE.txt`](subs/by-country/DE.txt) |
| 🇫🇷 France | 41 | 5.0 Mbps | 444 ms | 4% | [`FR.txt`](subs/by-country/FR.txt) |
| 🇬🇧 United Kingdom | 40 | 4.5 Mbps | 425 ms | 4% | [`GB.txt`](subs/by-country/GB.txt) |
| 🇸🇬 Singapore | 30 | 3.8 Mbps | 544 ms | 3% | [`SG.txt`](subs/by-country/SG.txt) |
| 🇨🇦 Canada | 29 | 6.4 Mbps | 212 ms | 3% | [`CA.txt`](subs/by-country/CA.txt) |
| 🇨🇭 Switzerland | 19 | 4.6 Mbps | 468 ms | 2% | [`CH.txt`](subs/by-country/CH.txt) |
| 🇫🇮 Finland | 18 | 3.9 Mbps | 512 ms | 2% | [`FI.txt`](subs/by-country/FI.txt) |
| 🇵🇱 Poland | 17 | 3.4 Mbps | 685 ms | 2% | [`PL.txt`](subs/by-country/PL.txt) |
| 🇭🇰 Hong Kong | 16 | 3.7 Mbps | 664 ms | 1% | [`HK.txt`](subs/by-country/HK.txt) |
| 🇮🇹 Italy | 15 | 5.1 Mbps | 473 ms | 1% | [`IT.txt`](subs/by-country/IT.txt) |
| 🇸🇪 Sweden | 14 | 4.4 Mbps | 508 ms | 1% | [`SE.txt`](subs/by-country/SE.txt) |
| 🇮🇳 India | 12 | 1.9 Mbps | 1042 ms | 1% | [`IN.txt`](subs/by-country/IN.txt) |
| 🇱🇰 LK | 11 | - | 1232 ms | 1% | [`LK.txt`](subs/by-country/LK.txt) |
| 🇰🇷 South Korea | 9 | 5.3 Mbps | 560 ms | 1% | [`KR.txt`](subs/by-country/KR.txt) |
| 🇪🇸 Spain | 7 | 4.7 Mbps | 647 ms | 1% | [`ES.txt`](subs/by-country/ES.txt) |
| 🇦🇺 Australia | 5 | 4.3 Mbps | 676 ms | 0% | [`AU.txt`](subs/by-country/AU.txt) |
| 🇪🇪 Estonia | 5 | 3.6 Mbps | 773 ms | 0% | [`EE.txt`](subs/by-country/EE.txt) |
| 🇧🇬 Bulgaria | 5 | 3.9 Mbps | 881 ms | 0% | [`BG.txt`](subs/by-country/BG.txt) |
| 🇰🇿 Kazakhstan | 5 | 2.7 Mbps | 1172 ms | 0% | [`KZ.txt`](subs/by-country/KZ.txt) |
| 🇦🇪 UAE | 4 | 3.0 Mbps | 744 ms | 0% | [`AE.txt`](subs/by-country/AE.txt) |
| 🇱🇹 Lithuania | 4 | 2.3 Mbps | 834 ms | 0% | [`LT.txt`](subs/by-country/LT.txt) |
| 🇳🇴 Norway | 3 | 6.0 Mbps | 718 ms | 0% | [`NO.txt`](subs/by-country/NO.txt) |
| 🇦🇹 Austria | 3 | 5.7 Mbps | 494 ms | 0% | [`AT.txt`](subs/by-country/AT.txt) |
| 🇧🇷 Brazil | 3 | 5.2 Mbps | 698 ms | 0% | [`BR.txt`](subs/by-country/BR.txt) |
| 🇱🇻 Latvia | 3 | 3.9 Mbps | 1394 ms | 0% | [`LV.txt`](subs/by-country/LV.txt) |
| 🇷🇺 Russia | 3 | 3.6 Mbps | 865 ms | 0% | [`RU.txt`](subs/by-country/RU.txt) |
| 🇮🇱 Israel | 3 | 3.5 Mbps | 792 ms | 0% | [`IL.txt`](subs/by-country/IL.txt) |
| 🇹🇼 Taiwan | 3 | 4.2 Mbps | 603 ms | 0% | [`TW.txt`](subs/by-country/TW.txt) |
| 🇷🇴 Romania | 2 | 4.8 Mbps | 2136 ms | 0% | [`RO.txt`](subs/by-country/RO.txt) |
| 🇿🇦 South Africa | 2 | 3.5 Mbps | 958 ms | 0% | [`ZA.txt`](subs/by-country/ZA.txt) |
| 🇹🇷 Turkey | 2 | 2.8 Mbps | 1964 ms | 0% | [`TR.txt`](subs/by-country/TR.txt) |
| 🇨🇳 China | 2 | 1.3 Mbps | 661 ms | 0% | [`CN.txt`](subs/by-country/CN.txt) |
| 🇻🇳 Vietnam | 2 | 1.4 Mbps | 6817 ms | 0% | [`VN.txt`](subs/by-country/VN.txt) |
| 🇲🇾 Malaysia | 2 | - | 2025 ms | 0% | [`MY.txt`](subs/by-country/MY.txt) |
| 🇨🇱 Chile | 1 | 6.1 Mbps | 776 ms | 0% | [`CL.txt`](subs/by-country/CL.txt) |
| 🇹🇭 Thailand | 1 | 4.0 Mbps | 1424 ms | 0% | [`TH.txt`](subs/by-country/TH.txt) |
| 🇲🇽 Mexico | 1 | 3.8 Mbps | 997 ms | 0% | [`MX.txt`](subs/by-country/MX.txt) |

A `??` exit means the geo lookup could not resolve the exit IP. Base64 variants of every country file sit next to them as `<CC>.base64.txt`.

## Protocol distribution

| protocol | tested | alive | working | alive rate |
|----------|-------:|------:|--------:|-----------:|
| `vless` | 2698 | 507 | 479 | 19% |
| `ss` | 642 | 364 | 359 | 57% |
| `vmess` | 1033 | 178 | 173 | 17% |
| `hysteria2` | 79 | 56 | 55 | 71% |
| `trojan` | 62 | 8 | 8 | 13% |
| `socks` | 2 | 2 | 2 | 100% |
| `http` | 2 | 0 | 0 | 0% |

Per-protocol working lists: [`subs/by-proto/`](subs/by-proto/) (one `vless.txt`, `vmess.txt`, ... per protocol, plus `.base64.txt` variants).

## Engine breakdown

Which core verified each working proxy. The engine fallback means a proxy that failed on its primary core got a second chance on the other one.

| engine | working | note |
|--------|--------:|------|
| Xray-core | 896 | [`allxray.txt`](subs/by-engine/allxray.txt) |
| sing-box | 178 | [`allsingbox.txt`](subs/by-engine/allsingbox.txt) |
| direct (curl) | 2 | plain http/socks, [`alldirect.txt`](subs/by-engine/alldirect.txt) |

## Speed & latency profile

| speed tier | proxies |
|-----------|--------:|
| >= 5 Mbps | 414 |
| 1 - 5 Mbps | 342 |
| 0.25 - 1 Mbps | 67 |
| < 0.25 Mbps | 0 |
| unmeasured | 253 |

Latency (phase-1 HTTPS round trip): median **765 ms**, p90 **4663 ms**. 39 proxies passed connectivity but failed egress verification (leaked the runner IP or broke on the exit check) and are excluded.

## Source health

108 active, 146 auto-retired (10 fetch failures / 10 all-dead runs / 10 days without anything new). Best contributors this run:

| source | kind | tested | alive | new this run |
|--------|------|-------:|------:|-------------:|
| `EV` | url | 975 | 767 | 36 |
| `NK` | url | 970 | 630 | 4110 |
| `SK` | url | 826 | 502 | 201 |
| `HP` | url | 459 | 403 | 22 |
| `Ni` | url | 481 | 382 | 14 |
| `EV-VL` | url | 494 | 355 | 3078 |
| `RD-SS` | url | 556 | 328 | 603 |
| `EV-SS` | url | 337 | 297 | 30 |
| `F0` | url | 308 | 288 | 8 |
| `AG-PL` | url | 446 | 257 | 1235 |
| `HC` | url | 1226 | 211 | 286 |
| `RD-VL` | url | 2173 | 173 | 3024 |
| `ET` | url | 240 | 173 | 2299 |
| `AN` | url | 152 | 145 | 19 |
| `IG` | url | 165 | 139 | 517 |
| `KA` | url | 3000 | 138 | 6085 |
| `ST-VL` | url | 2095 | 136 | 573 |
| `LA` | url | 753 | 129 | 15296 |
| `RD-VM` | url | 573 | 127 | 4283 |
| `ST-VM` | url | 565 | 103 | 39 |

## History

working per run (last 30): ▆▆▇█████████████▇▇█▇██████▇▇██

| date (UTC) | tested | alive | working | avg ↓ | max ↓ | avg ↑ | clean |
|------------|-------:|------:|--------:|----:|----:|----:|------:|
| 2026-12-07 14:25 | 4518 | 1115 | 1076 | 6.8M | 61.8M | 4.3M | 185 |
| 2026-12-06 12:48 | 4523 | 1130 | 1068 | 7.5M | 54.6M | 4.7M | 168 |
| 2026-12-05 12:50 | 4528 | 1052 | 1007 | 9.8M | 73.3M | 6.2M | 125 |
| 2026-12-04 05:07 | 4523 | 1050 | 1017 | 7.0M | 30.1M | 4.3M | 97 |
| 2026-12-03 03:09 | 4537 | 1114 | 1091 | 7.3M | 48.0M | 4.6M | 114 |
| 2026-12-01 06:05 | 4522 | 1076 | 1038 | 9.9M | 85.9M | 6.5M | 379 |
| 2026-11-30 05:26 | 4517 | 1135 | 1097 | 7.7M | 49.0M | 4.7M | 406 |
| 2026-11-29 05:01 | 4522 | 1108 | 1075 | 8.2M | 113.9M | 5.8M | 407 |
| 2026-11-28 05:04 | 4521 | 1060 | 1036 | 7.0M | 32.2M | 4.3M | 389 |
| 2026-11-27 05:07 | 4521 | 1181 | 1147 | 7.6M | 72.8M | 4.9M | 412 |
| 2026-11-26 05:02 | 4523 | 1027 | 968 | 10.5M | 141.6M | 7.4M | 295 |
| 2026-11-25 05:08 | 4511 | 1108 | 1053 | 6.5M | 76.6M | 4.0M | 341 |
| 2026-11-24 15:17 | 4518 | 1039 | 979 | 6.4M | 60.1M | 4.1M | 310 |
| 2026-11-24 03:38 | 4517 | 1065 | 1017 | 10.5M | 138.1M | - | - |
| 2026-11-22 03:38 | 4516 | 1213 | 1159 | 10.1M | 139.3M | - | - |

## Subscription files

Everything under [`subs/`](subs/) is regenerated every run. Plain lists are one proxy URI per line; `.base64.txt` variants are the same list base64-encoded for clients that need the classic sub format.

| file | contents | direct subscription URL |
|------|----------|--------------------------|
| [`all.txt`](subs/all.txt) | ALL working proxies, ranked by speed (1076) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.txt` |
| [`all.base64.txt`](subs/all.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.base64.txt` |
| [`top150.txt`](subs/top150.txt) | top 150 ranked (150) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.txt` |
| [`top150.base64.txt`](subs/top150.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.base64.txt` |
| [`by-proto/`](subs/by-proto/) | one list per protocol (6 protocols) | ...`/subs/by-proto/<proto>.txt` |
| [`by-engine/allxray.txt`](subs/by-engine/allxray.txt) | verified on Xray (896) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allxray.txt` |
| [`by-engine/allsingbox.txt`](subs/by-engine/allsingbox.txt) | verified on sing-box (178) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allsingbox.txt` |
| [`by-country/`](subs/by-country/) | one list per exit country (40 countries, e.g. [`US.txt`](subs/by-country/US.txt), [`DE.txt`](subs/by-country/DE.txt)) | ...`/subs/by-country/<CC>.txt` |
| [`sing-box-client.json`](subs/sing-box-client.json) | top 150 as a ready-to-run sing-box client config | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/sing-box-client.json` |
| [`xray-client.json`](subs/xray-client.json) | top 150 as a ready-to-run xray client config | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/xray-client.json` |
| [`archive/`](archive/) | gz snapshot of every collection (30 kept) | — |

## Use the proxies

- **v2rayN / v2rayNG / Nekobox / Hiddify / Shadowrocket**: add subscription `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.base64.txt` (everything working) or `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.base64.txt` (curated top 150).
- **Want a specific country?** Grab `subs/by-country/<CC>.txt` (see the Exit locations table above) — e.g. `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-country/US.txt`, `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-country/DE.txt`.
- **Only one protocol?** `subs/by-proto/<proto>.txt` — e.g. `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-proto/vless.txt`, `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-proto/hysteria2.txt`.
- **sing-box**: download [`subs/sing-box-client.json`](subs/sing-box-client.json) and run `sing-box run -c sing-box-client.json` — it listens on `127.0.0.1:2080` (mixed) with a selector + auto urltest group.
- **Xray**: download [`subs/xray-client.json`](subs/xray-client.json), socks inbound on `127.0.0.1:2080`.
- Raw snapshots of every collection: [`archive/`](archive/) (30 kept).

## Repository layout

```
sources/            url_subs.yml + telegram.yml (scannable source lists)
scripts/            collect.py, test.py, report.py + lib/
state/              source health, alive-recall pool, geo cache (committed)
data/               stats, history, compact last-run results
subs/               THE PRODUCT: verified working proxies, split by
                    proto / engine / exit country + all + top150 lists
badges/             shields.io endpoint badges
archive/            gz snapshots of every collection
```

## Why most "free proxy lists" lie

The typical aggregator relists whatever it scraped, so 80-95% of entries are dead within hours — this run found **75% unreachable** and **76% unusable** overall. Only tunnels that completed a real HTTPS handshake, returned a verifiable foreign exit IP, and moved a 1 MB download **and** a 512 KB upload through the tunnel are counted as working here.

## Disclaimers

- Free proxies are **public and untrusted**. Anything you send through them can be observed or modified by their operators. Never use them for authentication, payments, or anything sensitive.
- All configs are collected from publicly posted sources (GitHub subscriptions and public Telegram channels); no credentials are guessed or brute-forced. Removal requests: open an issue.
- Availability is transient: the working list is re-verified daily, and past performance never guarantees future availability.

