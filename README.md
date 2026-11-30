# Free Proxy Scanner

> **Really tested** free proxy aggregator. Every proxy below was fetched from public sources, tunneled through with Xray/sing-box, and verified to actually change your egress IP. No CSV-validation theater, no blind relisting.

![working](badges/working.json) ![alive](badges/alive.json) ![speed](badges/speed.json) ![up-speed](badges/up-speed.json) ![max-speed](badges/max-speed.json) ![clean](badges/clean.json) ![countries](badges/countries.json) ![sources](badges/sources.json) ![updated](badges/updated.json)

## What this is

A GitHub Actions pipeline (runs daily) that fetches free proxy configs from **173 URL subscriptions** and **81 Telegram channels**, parses 9 protocols (vless / vmess / trojan / ss / hysteria2 / hysteria / tuic / socks / http), deduplicates them, and **actually connects through every single one** to separate working proxies from dead ones.

Latest run: **2026-11-30 04:38:00 UTC** — 124738 unique proxies collected from 103/103 URL sources and 8/8 Telegram channels; **4517** endpoints really tested, **1135** reachable, **1097** verified working (egress IP confirmed changed) across **45 exit countries** — **406** of them on unflagged ('clean') exit IPs and **328** on residential IPs.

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

All 1097 working proxies are published in [`subs/all.txt`](subs/all.txt); this table shows the top 25. The `name` column is exactly what your client will show (see [How to read a proxy name](#how-to-read-a-proxy-name)).

| # | name | proto | entry server | latency | engine |
|---|------|-------|--------------|---------|--------|
| 1 | #1 🇺🇸 US | GTHost AS63023 | ↓49.0 ↑17.8Mbps | 38.128.66.32 | DC·Flag | `ss` | `38.128.66.32:19999` | 58 ms | xray |
| 2 | #2 🇺🇸 US | GTHost AS63023 | ↓46.2 ↑16.6Mbps | 216.106.178.169 | RES·Flag | `ss` | `216.106.178.169:19999` | 71 ms | xray |
| 3 | #3 🇺🇸 US | Datacamp AS60068 | ↓44.5 ↑29.7Mbps | 156.146.38.169 | DC·Flag | `ss` | `156.146.38.169:443` | 109 ms | xray |
| 4 | #4 🇺🇸 US | Datacamp AS60068 | ↓43.8 ↑30.2Mbps | 156.146.38.168 | DC·Flag | `ss` | `156.146.38.168:443` | 71 ms | xray |
| 5 | #5 🇺🇸 US | GTHost AS63023 | ↓43.6 ↑14.5Mbps | 38.128.66.249 | DC·Flag | `vmess` | `38.128.66.249:1270` | 100 ms | xray |
| 6 | #6 🇺🇸 US | Datacamp AS60068 | ↓42.7 ↑30.1Mbps | 156.146.38.170 | DC·Flag | `ss` | `156.146.38.170:443` | 89 ms | xray |
| 7 | #7 🇺🇸 US | GTHost AS63023 | ↓41.6 ↑13.8Mbps | 38.64.138.135 | RES·Flag | `vmess` | `38.64.138.135:1270` | 95 ms | xray |
| 8 | #8 🇺🇸 US | Psychz Networks AS40676 | ↓38.1 ↑29.1Mbps | 199.71.214.201 | DC·Flag | `ss` | `108.181.88.2:443` | 121 ms | xray |
| 9 | #9 🇺🇸 US | Ryamer AS400587 | ↓34.2 ↑14.0Mbps | 121.127.34.173 | RES·Clean | `vless` | `121.127.34.173:8443` | 181 ms | xray |
| 10 | #10 🇺🇸 US | GTHost AS63023 | ↓33.8 ↑17.9Mbps | 67.220.73.167 | DC·Flag | `ss` | `67.220.73.247:443` | 86 ms | xray |
| 11 | #11 🇺🇸 US | GTHost AS63023 | ↓31.2 ↑30.5Mbps | 38.64.138.187 | RES·Flag | `vmess` | `38.64.138.187:1270` | 130 ms | xray |
| 12 | #12 🇺🇸 US | Contabo AS40021 | ↓30.7 ↑22.1Mbps | 207.244.243.12 | DC·Clean | `vless` | `207.244.243.12:443` | 168 ms | xray |
| 13 | #13 🇺🇸 US | GTHost AS63023 | ↓30.4 ↑15.8Mbps | 38.128.66.212 | DC·Flag | `vmess` | `38.128.66.212:1270` | 143 ms | xray |
| 14 | #14 🇺🇸 US | Newserverlife AS49791 | ↓30.3 ↑?Mbps | 38.107.232.36 | DC·Flag | `vless` | `3h-unitedstates1.09vpn.com:80` | 122 ms | singbox |
| 15 | #15 🇺🇸 US | Datacamp AS212238 | ↓28.8 ↑16.6Mbps | 37.19.198.160 | DC·Flag | `ss` | `37.19.198.160:443` | 97 ms | xray |
| 16 | #16 🇺🇸 US | GTHost AS63023 | ↓28.7 ↑16.0Mbps | 38.64.138.135 | RES·Flag | `ss` | `38.64.138.135:19999` | 110 ms | xray |
| 17 | #17 🇺🇸 US | GTHost AS63023 | ↓28.5 ↑18.4Mbps | 67.220.73.178 | DC·Flag | `ss` | `67.220.73.178:19999` | 109 ms | xray |
| 18 | #18 🇺🇸 US | GTHost AS63023 | ↓28.4 ↑23.3Mbps | 162.251.60.97 | DC·Flag | `vmess` | `162.251.60.97:1270` | 118 ms | xray |
| 19 | #19 🇺🇸 US | GTHost AS63023 | ↓28.4 ↑15.8Mbps | 162.251.61.46 | DC·Flag | `vmess` | `162.251.61.46:1270` | 122 ms | xray |
| 20 | #20 🇺🇸 US | GTHost AS63023 | ↓28.2 ↑30.4Mbps | 38.128.66.241 | DC·Flag | `vmess` | `38.128.66.241:1270` | 152 ms | xray |
| 21 | #21 🇺🇸 US | Baykov Ilya Sergeevich AS41745 | ↓28.1 ↑12.4Mbps | 45.138.100.248 | RES·Flag | `vless` | `45.138.100.248:10443` | 127 ms | singbox |
| 22 | #22 🇺🇸 US | Datacamp AS212238 | ↓27.9 ↑15.8Mbps | 37.19.198.244 | DC·Flag | `ss` | `37.19.198.244:443` | 105 ms | xray |
| 23 | #23 🇺🇸 US | Datacamp AS212238 | ↓27.7 ↑16.6Mbps | 37.19.198.236 | DC·Flag | `ss` | `37.19.198.236:443` | 115 ms | xray |
| 24 | #24 🇺🇸 US | GTHost AS63023 | ↓26.7 ↑12.2Mbps | 38.107.226.5 | RES·Flag | `vmess` | `38.107.226.5:1270` | 140 ms | xray |
| 25 | #25 🇺🇸 US | Baykov Ilya Sergeevich AS41745 | ↓26.0 ↑12.5Mbps | 45.138.100.248 | RES·Flag | `vless` | `45.138.100.248:14430` | 147 ms | singbox |

## Exit locations — which countries work

Every working proxy, grouped by the country of its **verified exit IP** (phase 2), with a dedicated subscription file per country. Currently 45 countries have at least one working exit.

| country | working | avg speed | best latency | share | list |
|---------|--------:|----------:|-------------:|------:|------|
| 🇺🇸 United States | 301 | 15.0 Mbps | 58 ms | 27% | [`US.txt`](subs/by-country/US.txt) |
| 🇳🇱 Netherlands | 169 | 5.2 Mbps | 345 ms | 15% | [`NL.txt`](subs/by-country/NL.txt) |
| 🇯🇵 Japan | 164 | 3.8 Mbps | 410 ms | 15% | [`JP.txt`](subs/by-country/JP.txt) |
| 🇩🇪 Germany | 117 | 4.7 Mbps | 352 ms | 11% | [`DE.txt`](subs/by-country/DE.txt) |
| 🇫🇷 France | 42 | 5.7 Mbps | 367 ms | 4% | [`FR.txt`](subs/by-country/FR.txt) |
| 🇬🇧 United Kingdom | 36 | 5.8 Mbps | 324 ms | 3% | [`GB.txt`](subs/by-country/GB.txt) |
| 🇸🇬 Singapore | 29 | 3.4 Mbps | 597 ms | 3% | [`SG.txt`](subs/by-country/SG.txt) |
| 🇨🇦 Canada | 27 | 9.1 Mbps | 141 ms | 2% | [`CA.txt`](subs/by-country/CA.txt) |
| 🇮🇱 Israel | 20 | 2.5 Mbps | 653 ms | 2% | [`IL.txt`](subs/by-country/IL.txt) |
| 🇸🇪 Sweden | 17 | 5.6 Mbps | 421 ms | 2% | [`SE.txt`](subs/by-country/SE.txt) |
| 🇮🇹 Italy | 16 | 6.3 Mbps | 402 ms | 1% | [`IT.txt`](subs/by-country/IT.txt) |
| 🇰🇷 South Korea | 14 | 4.6 Mbps | 581 ms | 1% | [`KR.txt`](subs/by-country/KR.txt) |
| 🇭🇰 Hong Kong | 14 | 2.4 Mbps | 591 ms | 1% | [`HK.txt`](subs/by-country/HK.txt) |
| 🇫🇮 Finland | 13 | 4.9 Mbps | 438 ms | 1% | [`FI.txt`](subs/by-country/FI.txt) |
| 🇨🇭 Switzerland | 12 | 5.7 Mbps | 379 ms | 1% | [`CH.txt`](subs/by-country/CH.txt) |
| 🇷🇺 Russia | 12 | 3.9 Mbps | 677 ms | 1% | [`RU.txt`](subs/by-country/RU.txt) |
| 🇵🇱 Poland | 9 | 4.2 Mbps | 528 ms | 1% | [`PL.txt`](subs/by-country/PL.txt) |
| 🇪🇸 Spain | 8 | 3.9 Mbps | 445 ms | 1% | [`ES.txt`](subs/by-country/ES.txt) |
| 🇮🇳 India | 8 | 1.7 Mbps | 658 ms | 1% | [`IN.txt`](subs/by-country/IN.txt) |
| 🇪🇪 Estonia | 7 | 4.4 Mbps | 548 ms | 1% | [`EE.txt`](subs/by-country/EE.txt) |
| 🇧🇾 BY | 7 | 4.2 Mbps | 693 ms | 1% | [`BY.txt`](subs/by-country/BY.txt) |
| 🇻🇳 Vietnam | 6 | 1.3 Mbps | 1043 ms | 1% | [`VN.txt`](subs/by-country/VN.txt) |
| 🇧🇷 Brazil | 5 | 4.8 Mbps | 642 ms | 0% | [`BR.txt`](subs/by-country/BR.txt) |
| 🇹🇼 Taiwan | 5 | 4.1 Mbps | 676 ms | 0% | [`TW.txt`](subs/by-country/TW.txt) |
| 🇰🇿 Kazakhstan | 5 | 3.2 Mbps | 1182 ms | 0% | [`KZ.txt`](subs/by-country/KZ.txt) |
| 🇦🇹 Austria | 4 | 4.2 Mbps | 433 ms | 0% | [`AT.txt`](subs/by-country/AT.txt) |
| 🇦🇪 UAE | 3 | 2.1 Mbps | 975 ms | 0% | [`AE.txt`](subs/by-country/AE.txt) |
| 🇨🇾 Cyprus | 2 | 4.6 Mbps | 669 ms | 0% | [`CY.txt`](subs/by-country/CY.txt) |
| 🇦🇺 Australia | 2 | 4.7 Mbps | 822 ms | 0% | [`AU.txt`](subs/by-country/AU.txt) |
| 🇹🇭 Thailand | 2 | 3.7 Mbps | 846 ms | 0% | [`TH.txt`](subs/by-country/TH.txt) |
| 🇨🇿 Czechia | 2 | 3.8 Mbps | 549 ms | 0% | [`CZ.txt`](subs/by-country/CZ.txt) |
| 🇿🇦 South Africa | 2 | 3.7 Mbps | 895 ms | 0% | [`ZA.txt`](subs/by-country/ZA.txt) |
| 🇬🇷 Greece | 2 | 2.3 Mbps | 3231 ms | 0% | [`GR.txt`](subs/by-country/GR.txt) |
| 🇱🇰 LK | 2 | 3.5 Mbps | 960 ms | 0% | [`LK.txt`](subs/by-country/LK.txt) |
| 🇨🇳 China | 2 | 1.4 Mbps | 968 ms | 0% | [`CN.txt`](subs/by-country/CN.txt) |
| 🇹🇷 Turkey | 2 | - | 1528 ms | 0% | [`TR.txt`](subs/by-country/TR.txt) |
| 🇨🇱 Chile | 1 | 6.3 Mbps | 478 ms | 0% | [`CL.txt`](subs/by-country/CL.txt) |
| 🇱🇻 Latvia | 1 | 6.1 Mbps | 593 ms | 0% | [`LV.txt`](subs/by-country/LV.txt) |
| 🇧🇬 Bulgaria | 1 | 5.7 Mbps | 682 ms | 0% | [`BG.txt`](subs/by-country/BG.txt) |
| 🇸🇦 Saudi Arabia | 1 | 4.1 Mbps | 1023 ms | 0% | [`SA.txt`](subs/by-country/SA.txt) |
| 🇮🇷 Iran | 1 | 3.5 Mbps | 954 ms | 0% | [`IR.txt`](subs/by-country/IR.txt) |
| 🇷🇴 Romania | 1 | 2.3 Mbps | 660 ms | 0% | [`RO.txt`](subs/by-country/RO.txt) |
| 🇳🇴 Norway | 1 | 1.4 Mbps | 899 ms | 0% | [`NO.txt`](subs/by-country/NO.txt) |
| 🇮🇩 Indonesia | 1 | 0.8 Mbps | 2015 ms | 0% | [`ID.txt`](subs/by-country/ID.txt) |
| 🇲🇾 Malaysia | 1 | - | 1721 ms | 0% | [`MY.txt`](subs/by-country/MY.txt) |

A `??` exit means the geo lookup could not resolve the exit IP. Base64 variants of every country file sit next to them as `<CC>.base64.txt`.

## Protocol distribution

| protocol | tested | alive | working | alive rate |
|----------|-------:|------:|--------:|-----------:|
| `vless` | 2704 | 574 | 548 | 21% |
| `ss` | 600 | 352 | 348 | 59% |
| `vmess` | 1047 | 162 | 154 | 15% |
| `hysteria2` | 60 | 43 | 43 | 72% |
| `trojan` | 102 | 2 | 2 | 2% |
| `socks` | 2 | 2 | 2 | 100% |
| `http` | 2 | 0 | 0 | 0% |

Per-protocol working lists: [`subs/by-proto/`](subs/by-proto/) (one `vless.txt`, `vmess.txt`, ... per protocol, plus `.base64.txt` variants).

## Engine breakdown

Which core verified each working proxy. The engine fallback means a proxy that failed on its primary core got a second chance on the other one.

| engine | working | note |
|--------|--------:|------|
| Xray-core | 944 | [`allxray.txt`](subs/by-engine/allxray.txt) |
| sing-box | 151 | [`allsingbox.txt`](subs/by-engine/allsingbox.txt) |
| direct (curl) | 2 | plain http/socks, [`alldirect.txt`](subs/by-engine/alldirect.txt) |

## Speed & latency profile

| speed tier | proxies |
|-----------|--------:|
| >= 5 Mbps | 500 |
| 1 - 5 Mbps | 251 |
| 0.25 - 1 Mbps | 98 |
| < 0.25 Mbps | 0 |
| unmeasured | 248 |

Latency (phase-1 HTTPS round trip): median **591 ms**, p90 **3833 ms**. 38 proxies passed connectivity but failed egress verification (leaked the runner IP or broke on the exit check) and are excluded.

## Source health

111 active, 143 auto-retired (10 fetch failures / 10 all-dead runs / 10 days without anything new). Best contributors this run:

| source | kind | tested | alive | new this run |
|--------|------|-------:|------:|-------------:|
| `EV` | url | 951 | 806 | 3264 |
| `SK` | url | 949 | 658 | 3922 |
| `NK` | url | 813 | 524 | 3 |
| `HP` | url | 497 | 452 | 21 |
| `EV-VL` | url | 517 | 407 | 0 |
| `Ni` | url | 383 | 320 | 16 |
| `F0` | url | 329 | 310 | 15 |
| `RD-SS` | url | 525 | 305 | 346 |
| `EV-SS` | url | 310 | 296 | 248 |
| `AG-PL` | url | 456 | 253 | 1008 |
| `RD-VL` | url | 2196 | 245 | 3048 |
| `HC` | url | 1192 | 220 | 160 |
| `AN` | url | 224 | 217 | 14 |
| `ST-VL` | url | 2155 | 181 | 433 |
| `AZN` | url | 192 | 163 | 245 |
| `RD-VM` | url | 545 | 117 | 4013 |
| `LA` | url | 750 | 113 | 14517 |
| `SB-VL` | url | 2009 | 100 | 0 |
| `SB` | url | 2265 | 99 | 0 |
| `EV-VM` | url | 100 | 86 | 321 |

## History

working per run (last 30): ▆▆▆▆▆█▆▆▇█████████████▇▇█▇████

| date (UTC) | tested | alive | working | avg ↓ | max ↓ | avg ↑ | clean |
|------------|-------:|------:|--------:|----:|----:|----:|------:|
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
| 2026-11-16 03:41 | 4523 | 1137 | 1100 | 10.3M | 83.4M | - | - |
| 2026-11-14 03:41 | 4514 | 1104 | 1067 | 10.7M | 135.5M | - | - |

## Subscription files

Everything under [`subs/`](subs/) is regenerated every run. Plain lists are one proxy URI per line; `.base64.txt` variants are the same list base64-encoded for clients that need the classic sub format.

| file | contents | direct subscription URL |
|------|----------|--------------------------|
| [`all.txt`](subs/all.txt) | ALL working proxies, ranked by speed (1097) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.txt` |
| [`all.base64.txt`](subs/all.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.base64.txt` |
| [`top150.txt`](subs/top150.txt) | top 150 ranked (150) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.txt` |
| [`top150.base64.txt`](subs/top150.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.base64.txt` |
| [`by-proto/`](subs/by-proto/) | one list per protocol (6 protocols) | ...`/subs/by-proto/<proto>.txt` |
| [`by-engine/allxray.txt`](subs/by-engine/allxray.txt) | verified on Xray (944) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allxray.txt` |
| [`by-engine/allsingbox.txt`](subs/by-engine/allsingbox.txt) | verified on sing-box (151) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allsingbox.txt` |
| [`by-country/`](subs/by-country/) | one list per exit country (45 countries, e.g. [`US.txt`](subs/by-country/US.txt), [`DE.txt`](subs/by-country/DE.txt)) | ...`/subs/by-country/<CC>.txt` |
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

