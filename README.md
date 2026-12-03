# Free Proxy Scanner

> **Really tested** free proxy aggregator. Every proxy below was fetched from public sources, tunneled through with Xray/sing-box, and verified to actually change your egress IP. No CSV-validation theater, no blind relisting.

![working](badges/working.json) ![alive](badges/alive.json) ![speed](badges/speed.json) ![up-speed](badges/up-speed.json) ![max-speed](badges/max-speed.json) ![clean](badges/clean.json) ![countries](badges/countries.json) ![sources](badges/sources.json) ![updated](badges/updated.json)

## What this is

A GitHub Actions pipeline (runs daily) that fetches free proxy configs from **173 URL subscriptions** and **81 Telegram channels**, parses 9 protocols (vless / vmess / trojan / ss / hysteria2 / hysteria / tuic / socks / http), deduplicates them, and **actually connects through every single one** to separate working proxies from dead ones.

Latest run: **2026-12-03 02:30:50 UTC** — 126611 unique proxies collected from 100/100 URL sources and 8/8 Telegram channels; **4537** endpoints really tested, **1114** reachable, **1091** verified working (egress IP confirmed changed) across **43 exit countries** — **114** of them on unflagged ('clean') exit IPs and **289** on residential IPs.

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

All 1091 working proxies are published in [`subs/all.txt`](subs/all.txt); this table shows the top 25. The `name` column is exactly what your client will show (see [How to read a proxy name](#how-to-read-a-proxy-name)).

| # | name | proto | entry server | latency | engine |
|---|------|-------|--------------|---------|--------|
| 1 | #1 🇺🇸 US | GTHost AS63023 | ↓48.0 ↑?Mbps | 38.128.66.241 | DC·Flag | `vmess` | `38.128.66.241:1270` | 4955 ms | xray |
| 2 | #2 🇺🇸 US | GTHost AS63023 | ↓46.8 ↑11.8Mbps | 38.128.66.249 | DC·Flag | `vmess` | `38.128.66.249:1270` | 130 ms | xray |
| 3 | #3 🇺🇸 US | GTHost AS63023 | ↓34.5 ↑32.0Mbps | 38.64.138.135 | RES·Flag | `vmess` | `38.64.138.135:1270` | 111 ms | xray |
| 4 | #4 🇺🇸 US | GTHost AS63023 | ↓32.9 ↑20.7Mbps | 216.106.178.169 | RES·Flag | `ss` | `216.106.178.169:19999` | 143 ms | xray |
| 5 | #5 🇺🇸 US | GTHost AS63023 | ↓31.9 ↑36.5Mbps | 38.128.66.212 | DC·Flag | `vmess` | `38.128.66.212:1270` | 123 ms | xray |
| 6 | #6 🇺🇸 US | Datacamp AS60068 | ↓31.6 ↑?Mbps | 156.146.38.168 | DC·Flag | `ss` | `156.146.38.168:443` | 161 ms | xray |
| 7 | #7 🇺🇸 US | velia.net AS30083 | ↓30.0 ↑7.8Mbps | 148.72.168.41 | DC·Clean | `ss` | `148.72.168.41:11675` | 89 ms | xray |
| 8 | #8 🇺🇸 US | GTHost AS63023 | ↓29.6 ↑29.8Mbps | 162.251.61.46 | DC·Flag | `vmess` | `162.251.61.46:1270` | 107 ms | xray |
| 9 | #9 🇺🇸 US | Datacamp AS60068 | ↓29.5 ↑19.2Mbps | 156.146.38.170 | DC·Flag | `ss` | `156.146.38.170:443` | 197 ms | xray |
| 10 | #10 🇺🇸 US | Psychz Networks AS40676 | ↓28.4 ↑28.5Mbps | 199.71.214.201 | DC·Flag | `ss` | `108.181.88.2:443` | 77 ms | xray |
| 11 | #11 🇺🇸 US | IONOS SE AS8560 | ↓27.9 ↑14.4Mbps | 69.48.201.136 | DC·Flag | `vless` | `69.48.201.136:30016` | 150 ms | singbox |
| 12 | #12 🇺🇸 US | GTHost AS63023 | ↓26.7 ↑16.8Mbps | 38.64.138.187 | RES·Flag | `vmess` | `38.64.138.187:1270` | 116 ms | xray |
| 13 | #13 🇺🇸 US | GTHost AS63023 | ↓26.4 ↑35.5Mbps | 67.220.73.167 | DC·Flag | `ss` | `67.220.73.247:443` | 309 ms | xray |
| 14 | #14 🇺🇸 US | GTHost AS63023 | ↓26.3 ↑12.4Mbps | 38.107.226.140 | RES·Flag | `ss` | `38.107.226.140:19999` | 83 ms | xray |
| 15 | #15 🇺🇸 US | GTHost AS63023 | ↓26.1 ↑?Mbps | 38.128.66.32 | DC·Flag | `ss` | `38.128.66.32:19999` | 100 ms | xray |
| 16 | #16 🇺🇸 US | Datacamp AS212238 | ↓25.9 ↑6.1Mbps | 149.40.57.135 | DC·Flag | `vless` | `149.40.57.135:52014` | 132 ms | xray |
| 17 | #17 🇨🇦 CA | Leaseweb Canada AS32613 | ↓25.4 ↑?Mbps | 184.107.106.78 | DC·Flag | `ss` | `184.107.106.78:8388` | 144 ms | xray |
| 18 | #18 🇺🇸 US | Datacamp AS212238 | ↓25.0 ↑3.5Mbps | 37.19.198.244 | DC·Flag | `ss` | `37.19.198.244:443` | 142 ms | xray |
| 19 | #19 🇺🇸 US | IONOS SE AS8560 | ↓24.7 ↑19.9Mbps | 69.48.201.136 | DC·Flag | `vless` | `uspanel.unixzone.us:30016` | 177 ms | singbox |
| 20 | #20 🇺🇸 US | DigitalOcean AS14061 | ↓24.6 ↑12.2Mbps | 138.197.89.234 | DC·Flag | `ss` | `138.197.89.234:28960` | 132 ms | xray |
| 21 | #21 🇺🇸 US | OVH AS16276 | ↓24.5 ↑17.0Mbps | 40.160.86.43 | DC·Flag | `ss` | `40.160.86.43:8388` | 117 ms | xray |
| 22 | #22 🇺🇸 US | HostPapa AS36352 | ↓24.1 ↑11.6Mbps | 107.175.76.215 | DC·Clean | `vmess` | `107.175.76.215:1288` | 152 ms | singbox |
| 23 | #23 🇺🇸 US | GTHost AS63023 | ↓24.0 ↑10.4Mbps | 172.111.38.246 | DC·Flag | `vmess` | `172.111.38.246:1270` | 215 ms | xray |
| 24 | #24 🇺🇸 US | GTHost AS63023 | ↓23.4 ↑?Mbps | 38.64.138.135 | RES·Flag | `ss` | `38.64.138.135:19999` | 47 ms | xray |
| 25 | #25 🇺🇸 US | GTHost AS63023 | ↓23.4 ↑12.1Mbps | 167.88.63.99 | DC·Flag | `vmess` | `167.88.63.99:1270` | 127 ms | xray |

## Exit locations — which countries work

Every working proxy, grouped by the country of its **verified exit IP** (phase 2), with a dedicated subscription file per country. Currently 43 countries have at least one working exit.

| country | working | avg speed | best latency | share | list |
|---------|--------:|----------:|-------------:|------:|------|
| 🇺🇸 United States | 274 | 13.5 Mbps | 47 ms | 25% | [`US.txt`](subs/by-country/US.txt) |
| 🇯🇵 Japan | 170 | 3.4 Mbps | 403 ms | 16% | [`JP.txt`](subs/by-country/JP.txt) |
| 🇳🇱 Netherlands | 161 | 5.8 Mbps | 332 ms | 15% | [`NL.txt`](subs/by-country/NL.txt) |
| 🇩🇪 Germany | 115 | 5.3 Mbps | 357 ms | 11% | [`DE.txt`](subs/by-country/DE.txt) |
| 🇭🇰 Hong Kong | 59 | 3.8 Mbps | 592 ms | 5% | [`HK.txt`](subs/by-country/HK.txt) |
| 🇫🇷 France | 40 | 5.5 Mbps | 364 ms | 4% | [`FR.txt`](subs/by-country/FR.txt) |
| 🇬🇧 United Kingdom | 37 | 5.9 Mbps | 314 ms | 3% | [`GB.txt`](subs/by-country/GB.txt) |
| 🇨🇦 Canada | 31 | 8.2 Mbps | 111 ms | 3% | [`CA.txt`](subs/by-country/CA.txt) |
| 🇸🇬 Singapore | 26 | 3.4 Mbps | 598 ms | 2% | [`SG.txt`](subs/by-country/SG.txt) |
| 🇫🇮 Finland | 22 | 5.2 Mbps | 450 ms | 2% | [`FI.txt`](subs/by-country/FI.txt) |
| 🇵🇱 Poland | 19 | 4.5 Mbps | 507 ms | 2% | [`PL.txt`](subs/by-country/PL.txt) |
| 🇨🇭 Switzerland | 16 | 5.3 Mbps | 404 ms | 1% | [`CH.txt`](subs/by-country/CH.txt) |
| 🇮🇹 Italy | 14 | 6.8 Mbps | 391 ms | 1% | [`IT.txt`](subs/by-country/IT.txt) |
| 🇰🇷 South Korea | 12 | 4.4 Mbps | 577 ms | 1% | [`KR.txt`](subs/by-country/KR.txt) |
| 🇸🇪 Sweden | 11 | 6.1 Mbps | 413 ms | 1% | [`SE.txt`](subs/by-country/SE.txt) |
| 🇷🇺 Russia | 8 | 4.5 Mbps | 658 ms | 1% | [`RU.txt`](subs/by-country/RU.txt) |
| 🇮🇳 India | 8 | 2.7 Mbps | 855 ms | 1% | [`IN.txt`](subs/by-country/IN.txt) |
| 🇧🇾 BY | 7 | 5.4 Mbps | 610 ms | 1% | [`BY.txt`](subs/by-country/BY.txt) |
| 🇦🇹 Austria | 6 | 6.4 Mbps | 442 ms | 1% | [`AT.txt`](subs/by-country/AT.txt) |
| 🇰🇿 Kazakhstan | 6 | 3.7 Mbps | 1144 ms | 1% | [`KZ.txt`](subs/by-country/KZ.txt) |
| 🇪🇸 Spain | 5 | 5.6 Mbps | 566 ms | 0% | [`ES.txt`](subs/by-country/ES.txt) |
| 🇪🇪 Estonia | 4 | 5.7 Mbps | 545 ms | 0% | [`EE.txt`](subs/by-country/EE.txt) |
| 🇧🇷 Brazil | 4 | 5.9 Mbps | 620 ms | 0% | [`BR.txt`](subs/by-country/BR.txt) |
| 🇻🇳 Vietnam | 4 | 2.5 Mbps | 1035 ms | 0% | [`VN.txt`](subs/by-country/VN.txt) |
| 🇲🇽 Mexico | 3 | 14.9 Mbps | 236 ms | 0% | [`MX.txt`](subs/by-country/MX.txt) |
| 🇦🇪 UAE | 3 | 2.6 Mbps | 851 ms | 0% | [`AE.txt`](subs/by-country/AE.txt) |
| 🇲🇾 Malaysia | 3 | 4.3 Mbps | 831 ms | 0% | [`MY.txt`](subs/by-country/MY.txt) |
| 🇹🇼 Taiwan | 3 | 3.6 Mbps | 697 ms | 0% | [`TW.txt`](subs/by-country/TW.txt) |
| 🇱🇰 LK | 3 | 3.6 Mbps | 932 ms | 0% | [`LK.txt`](subs/by-country/LK.txt) |
| 🇿🇦 South Africa | 2 | 3.8 Mbps | 884 ms | 0% | [`ZA.txt`](subs/by-country/ZA.txt) |
| 🇦🇺 Australia | 2 | 2.7 Mbps | 815 ms | 0% | [`AU.txt`](subs/by-country/AU.txt) |
| 🇨🇳 China | 2 | 1.7 Mbps | 826 ms | 0% | [`CN.txt`](subs/by-country/CN.txt) |
| 🇨🇴 Colombia | 1 | 8.9 Mbps | 467 ms | 0% | [`CO.txt`](subs/by-country/CO.txt) |
| 🇧🇪 Belgium | 1 | 5.9 Mbps | 753 ms | 0% | [`BE.txt`](subs/by-country/BE.txt) |
| 🇷🇴 Romania | 1 | 5.8 Mbps | 547 ms | 0% | [`RO.txt`](subs/by-country/RO.txt) |
| 🇧🇬 Bulgaria | 1 | 5.8 Mbps | 681 ms | 0% | [`BG.txt`](subs/by-country/BG.txt) |
| 🇪🇬 Egypt | 1 | 5.4 Mbps | 682 ms | 0% | [`EG.txt`](subs/by-country/EG.txt) |
| 🇳🇴 Norway | 1 | 5.3 Mbps | 760 ms | 0% | [`NO.txt`](subs/by-country/NO.txt) |
| 🇹🇷 Turkey | 1 | 4.8 Mbps | 854 ms | 0% | [`TR.txt`](subs/by-country/TR.txt) |
| 🇨🇿 Czechia | 1 | 4.3 Mbps | 872 ms | 0% | [`CZ.txt`](subs/by-country/CZ.txt) |
| 🇵🇭 Philippines | 1 | 3.8 Mbps | 1009 ms | 0% | [`PH.txt`](subs/by-country/PH.txt) |
| 🇨🇱 Chile | 1 | 1.6 Mbps | 584 ms | 0% | [`CL.txt`](subs/by-country/CL.txt) |
| 🇦🇱 AL | 1 | - | 573 ms | 0% | [`AL.txt`](subs/by-country/AL.txt) |

A `??` exit means the geo lookup could not resolve the exit IP. Base64 variants of every country file sit next to them as `<CC>.base64.txt`.

## Protocol distribution

| protocol | tested | alive | working | alive rate |
|----------|-------:|------:|--------:|-----------:|
| `vless` | 2629 | 485 | 467 | 18% |
| `ss` | 600 | 371 | 370 | 62% |
| `vmess` | 1104 | 166 | 163 | 15% |
| `hysteria2` | 103 | 86 | 85 | 83% |
| `trojan` | 95 | 5 | 5 | 5% |
| `socks` | 3 | 1 | 1 | 33% |
| `http` | 3 | 0 | 0 | 0% |

Per-protocol working lists: [`subs/by-proto/`](subs/by-proto/) (one `vless.txt`, `vmess.txt`, ... per protocol, plus `.base64.txt` variants).

## Engine breakdown

Which core verified each working proxy. The engine fallback means a proxy that failed on its primary core got a second chance on the other one.

| engine | working | note |
|--------|--------:|------|
| Xray-core | 943 | [`allxray.txt`](subs/by-engine/allxray.txt) |
| sing-box | 147 | [`allsingbox.txt`](subs/by-engine/allsingbox.txt) |
| direct (curl) | 1 | plain http/socks, [`alldirect.txt`](subs/by-engine/alldirect.txt) |

## Speed & latency profile

| speed tier | proxies |
|-----------|--------:|
| >= 5 Mbps | 552 |
| 1 - 5 Mbps | 316 |
| 0.25 - 1 Mbps | 57 |
| < 0.25 Mbps | 0 |
| unmeasured | 166 |

Latency (phase-1 HTTPS round trip): median **578 ms**, p90 **3072 ms**. 23 proxies passed connectivity but failed egress verification (leaked the runner IP or broke on the exit check) and are excluded.

## Source health

108 active, 146 auto-retired (10 fetch failures / 10 all-dead runs / 10 days without anything new). Best contributors this run:

| source | kind | tested | alive | new this run |
|--------|------|-------:|------:|-------------:|
| `EV` | url | 1154 | 879 | 5481 |
| `NK` | url | 997 | 672 | 3133 |
| `SK` | url | 841 | 519 | 0 |
| `Ni` | url | 503 | 422 | 42 |
| `EV-VL` | url | 642 | 406 | 0 |
| `HP` | url | 435 | 364 | 27 |
| `EV-SS` | url | 364 | 352 | 266 |
| `RD-SS` | url | 517 | 329 | 313 |
| `F0` | url | 297 | 293 | 4 |
| `AG-PL` | url | 476 | 269 | 1431 |
| `ET` | url | 283 | 206 | 1411 |
| `AN` | url | 204 | 198 | 7 |
| `HC` | url | 1142 | 187 | 362 |
| `IG` | url | 192 | 172 | 525 |
| `RD-VL` | url | 1987 | 138 | 3588 |
| `RD-VM` | url | 524 | 122 | 4048 |
| `ST-VL` | url | 1926 | 112 | 734 |
| `LA` | url | 735 | 102 | 14604 |
| `AZN` | url | 139 | 98 | 121 |
| `EV-VM` | url | 115 | 95 | 623 |

## History

working per run (last 30): ▆▆▆█▆▆▇█████████████▇▇█▇██████

| date (UTC) | tested | alive | working | avg ↓ | max ↓ | avg ↑ | clean |
|------------|-------:|------:|--------:|----:|----:|----:|------:|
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
| 2026-11-21 03:33 | 4514 | 1155 | 1120 | 11.2M | 128.3M | - | - |
| 2026-11-20 03:37 | 4517 | 1203 | 1171 | 8.6M | 61.0M | - | - |
| 2026-11-19 03:39 | 4520 | 1168 | 1134 | 10.2M | 73.9M | - | - |
| 2026-11-17 03:38 | 4521 | 1198 | 1174 | 10.0M | 83.1M | - | - |

## Subscription files

Everything under [`subs/`](subs/) is regenerated every run. Plain lists are one proxy URI per line; `.base64.txt` variants are the same list base64-encoded for clients that need the classic sub format.

| file | contents | direct subscription URL |
|------|----------|--------------------------|
| [`all.txt`](subs/all.txt) | ALL working proxies, ranked by speed (1091) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.txt` |
| [`all.base64.txt`](subs/all.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.base64.txt` |
| [`top150.txt`](subs/top150.txt) | top 150 ranked (150) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.txt` |
| [`top150.base64.txt`](subs/top150.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.base64.txt` |
| [`by-proto/`](subs/by-proto/) | one list per protocol (6 protocols) | ...`/subs/by-proto/<proto>.txt` |
| [`by-engine/allxray.txt`](subs/by-engine/allxray.txt) | verified on Xray (943) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allxray.txt` |
| [`by-engine/allsingbox.txt`](subs/by-engine/allsingbox.txt) | verified on sing-box (147) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allsingbox.txt` |
| [`by-country/`](subs/by-country/) | one list per exit country (43 countries, e.g. [`US.txt`](subs/by-country/US.txt), [`DE.txt`](subs/by-country/DE.txt)) | ...`/subs/by-country/<CC>.txt` |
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

