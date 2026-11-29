# Free Proxy Scanner

> **Really tested** free proxy aggregator. Every proxy below was fetched from public sources, tunneled through with Xray/sing-box, and verified to actually change your egress IP. No CSV-validation theater, no blind relisting.

![working](badges/working.json) ![alive](badges/alive.json) ![speed](badges/speed.json) ![up-speed](badges/up-speed.json) ![max-speed](badges/max-speed.json) ![clean](badges/clean.json) ![countries](badges/countries.json) ![sources](badges/sources.json) ![updated](badges/updated.json)

## What this is

A GitHub Actions pipeline (runs daily) that fetches free proxy configs from **173 URL subscriptions** and **81 Telegram channels**, parses 9 protocols (vless / vmess / trojan / ss / hysteria2 / hysteria / tuic / socks / http), deduplicates them, and **actually connects through every single one** to separate working proxies from dead ones.

Latest run: **2026-11-29 04:17:00 UTC** — 122937 unique proxies collected from 104/104 URL sources and 8/8 Telegram channels; **4522** endpoints really tested, **1108** reachable, **1075** verified working (egress IP confirmed changed) across **46 exit countries** — **407** of them on unflagged ('clean') exit IPs and **306** on residential IPs.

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

All 1075 working proxies are published in [`subs/all.txt`](subs/all.txt); this table shows the top 25. The `name` column is exactly what your client will show (see [How to read a proxy name](#how-to-read-a-proxy-name)).

| # | name | proto | entry server | latency | engine |
|---|------|-------|--------------|---------|--------|
| 1 | #1 🇺🇸 US | GTHost AS63023 | ↓113.9 ↑96.5Mbps | 38.64.138.187 | RES·Flag | `vmess` | `38.64.138.187:1270` | 103 ms | xray |
| 2 | #2 🇺🇸 US | GTHost AS63023 | ↓106.1 ↑85.9Mbps | 162.251.60.97 | DC·Flag | `vmess` | `162.251.60.97:1270` | 147 ms | xray |
| 3 | #3 🇺🇸 US | GTHost AS63023 | ↓56.8 ↑?Mbps | 67.220.73.167 | DC·Flag | `ss` | `67.220.73.247:443` | 22 ms | xray |
| 4 | #4 🇺🇸 US | Contabo AS40021 | ↓51.8 ↑1.9Mbps | 207.244.243.12 | DC·Clean | `vless` | `207.244.243.12:443` | 158 ms | xray |
| 5 | #5 🇺🇸 US | G-Core Labs AS199524 | ↓49.7 ↑29.0Mbps | 176.126.122.82 | RES·Clean | `vless` | `104.18.12.225:443` | 109 ms | xray |
| 6 | #6 🇺🇸 US | IONOS SE AS8560 | ↓48.3 ↑26.0Mbps | 69.48.201.136 | DC·Flag | `vless` | `69.48.201.136:30016` | 1310 ms | singbox |
| 7 | #7 🇺🇸 US | GTHost AS63023 | ↓46.1 ↑70.7Mbps | 38.128.66.241 | DC·Flag | `vmess` | `38.128.66.241:1270` | 44 ms | xray |
| 8 | #8 🇺🇸 US | GTHost AS63023 | ↓45.2 ↑16.1Mbps | 172.111.38.72 | DC·Flag | `ss` | `172.111.38.72:19999` | 108 ms | xray |
| 9 | #9 🇺🇸 US | GTHost AS63023 | ↓44.0 ↑26.7Mbps | 45.86.51.144 | DC·Flag | `ss` | `45.86.51.18:19999` | 115 ms | xray |
| 10 | #10 🇺🇸 US | GTHost AS63023 | ↓43.6 ↑62.6Mbps | 38.128.66.249 | DC·Flag | `vmess` | `38.128.66.249:1270` | 38 ms | xray |
| 11 | #11 🇺🇸 US | GTHost AS63023 | ↓42.0 ↑18.5Mbps | 67.220.95.49 | DC·Flag | `vmess` | `67.220.95.49:1270` | 127 ms | xray |
| 12 | #12 🇺🇸 US | Datacamp AS212238 | ↓41.9 ↑26.6Mbps | 149.40.57.133 | DC·Flag | `ss` | `149.40.57.133:19999` | 140 ms | xray |
| 13 | #13 🇺🇸 US | IONOS SE AS8560 | ↓41.8 ↑25.6Mbps | 69.48.201.136 | DC·Flag | `vless` | `uspanel.unixzone.us:30016` | 130 ms | singbox |
| 14 | #14 🇺🇸 US | Datacamp AS212238 | ↓40.7 ↑24.9Mbps | 37.19.198.243 | DC·Flag | `ss` | `37.19.198.243:443` | 167 ms | xray |
| 15 | #15 🇺🇸 US | Datacamp AS212238 | ↓40.6 ↑24.4Mbps | 37.19.198.236 | DC·Flag | `ss` | `37.19.198.236:443` | 190 ms | xray |
| 16 | #16 🇺🇸 US | GTHost AS63023 | ↓37.7 ↑?Mbps | 38.64.138.135 | RES·Flag | `vmess` | `38.64.138.135:1270` | 40 ms | xray |
| 17 | #17 🇺🇸 US | Datacamp AS212238 | ↓37.4 ↑24.2Mbps | 37.19.198.244 | DC·Flag | `ss` | `37.19.198.244:443` | 79 ms | xray |
| 18 | #18 🇺🇸 US | Washington DC AS63023 | ↓37.2 ↑25.8Mbps | 185.230.230.142 | DC·Flag | `ss` | `185.230.230.18:19999` | 122 ms | xray |
| 19 | #19 🇺🇸 US | OVH AS16276 | ↓36.4 ↑12.7Mbps | 135.148.42.13 | DC·Flag | `ss` | `135.148.42.13:8388` | 118 ms | xray |
| 20 | #20 🇺🇸 US | Wedeploy AS210699 | ↓36.0 ↑22.0Mbps | 200.102.179.179 | DC·Clean | `ss` | `200.102.179.179:8388` | 108 ms | xray |
| 21 | #21 🇨🇦 CA → 🇦🇺 AU | The Constant AS20473 | ↓34.3 ↑5.9Mbps | 45.76.115.243 | DC·Clean | `vmess` | `23.162.200.198:18000` | 73 ms | xray |
| 22 | #22 🇺🇸 US | Psychz Networks AS40676 | ↓34.0 ↑19.7Mbps | 199.71.214.201 | DC·Flag | `ss` | `108.181.88.2:443` | 97 ms | xray |
| 23 | #23 🇺🇸 US | Datacamp AS60068 | ↓33.8 ↑22.7Mbps | 156.146.38.170 | DC·Flag | `ss` | `156.146.38.170:443` | 187 ms | xray |
| 24 | #24 🇺🇸 US | Datacamp AS212238 | ↓33.0 ↑26.2Mbps | 149.40.57.135 | DC·Flag | `ss` | `149.40.57.135:19999` | 75 ms | xray |
| 25 | #25 🇺🇸 US | GTHost AS63023 | ↓32.8 ↑15.2Mbps | 38.91.100.39 | DC·Flag | `ss` | `38.91.100.39:19999` | 3476 ms | xray |

## Exit locations — which countries work

Every working proxy, grouped by the country of its **verified exit IP** (phase 2), with a dedicated subscription file per country. Currently 46 countries have at least one working exit.

| country | working | avg speed | best latency | share | list |
|---------|--------:|----------:|-------------:|------:|------|
| 🇺🇸 United States | 280 | 16.2 Mbps | 22 ms | 26% | [`US.txt`](subs/by-country/US.txt) |
| 🇳🇱 Netherlands | 169 | 5.7 Mbps | 297 ms | 16% | [`NL.txt`](subs/by-country/NL.txt) |
| 🇯🇵 Japan | 152 | 3.2 Mbps | 418 ms | 14% | [`JP.txt`](subs/by-country/JP.txt) |
| 🇩🇪 Germany | 101 | 5.8 Mbps | 319 ms | 9% | [`DE.txt`](subs/by-country/DE.txt) |
| 🇸🇬 Singapore | 50 | 3.0 Mbps | 649 ms | 5% | [`SG.txt`](subs/by-country/SG.txt) |
| 🇫🇷 France | 45 | 6.8 Mbps | 235 ms | 4% | [`FR.txt`](subs/by-country/FR.txt) |
| 🇬🇧 United Kingdom | 37 | 6.4 Mbps | 296 ms | 3% | [`GB.txt`](subs/by-country/GB.txt) |
| 🇨🇦 Canada | 27 | 11.9 Mbps | 95 ms | 3% | [`CA.txt`](subs/by-country/CA.txt) |
| 🇮🇱 Israel | 21 | 3.2 Mbps | 461 ms | 2% | [`IL.txt`](subs/by-country/IL.txt) |
| 🇭🇰 Hong Kong | 19 | 3.2 Mbps | 663 ms | 2% | [`HK.txt`](subs/by-country/HK.txt) |
| 🇮🇹 Italy | 15 | 7.2 Mbps | 364 ms | 1% | [`IT.txt`](subs/by-country/IT.txt) |
| 🇸🇪 Sweden | 15 | 5.8 Mbps | 377 ms | 1% | [`SE.txt`](subs/by-country/SE.txt) |
| 🇰🇷 South Korea | 13 | 3.9 Mbps | 620 ms | 1% | [`KR.txt`](subs/by-country/KR.txt) |
| 🇷🇺 Russia | 12 | 3.5 Mbps | 608 ms | 1% | [`RU.txt`](subs/by-country/RU.txt) |
| 🇨🇭 Switzerland | 11 | 6.0 Mbps | 371 ms | 1% | [`CH.txt`](subs/by-country/CH.txt) |
| 🇫🇮 Finland | 10 | 5.9 Mbps | 396 ms | 1% | [`FI.txt`](subs/by-country/FI.txt) |
| 🇪🇸 Spain | 9 | 3.2 Mbps | 643 ms | 1% | [`ES.txt`](subs/by-country/ES.txt) |
| 🇦🇺 Australia | 8 | 13.4 Mbps | 73 ms | 1% | [`AU.txt`](subs/by-country/AU.txt) |
| 🇮🇳 India | 8 | 3.1 Mbps | 491 ms | 1% | [`IN.txt`](subs/by-country/IN.txt) |
| 🇰🇿 Kazakhstan | 7 | 2.7 Mbps | 1059 ms | 1% | [`KZ.txt`](subs/by-country/KZ.txt) |
| 🇧🇾 BY | 6 | 2.4 Mbps | 621 ms | 1% | [`BY.txt`](subs/by-country/BY.txt) |
| 🇦🇹 Austria | 5 | 3.9 Mbps | 402 ms | 0% | [`AT.txt`](subs/by-country/AT.txt) |
| 🇧🇷 Brazil | 5 | 6.2 Mbps | 603 ms | 0% | [`BR.txt`](subs/by-country/BR.txt) |
| 🇹🇼 Taiwan | 5 | 3.4 Mbps | 711 ms | 0% | [`TW.txt`](subs/by-country/TW.txt) |
| 🇵🇱 Poland | 4 | 6.4 Mbps | 492 ms | 0% | [`PL.txt`](subs/by-country/PL.txt) |
| 🇨🇿 Czechia | 4 | 3.3 Mbps | 521 ms | 0% | [`CZ.txt`](subs/by-country/CZ.txt) |
| 🇪🇪 Estonia | 4 | 5.0 Mbps | 501 ms | 0% | [`EE.txt`](subs/by-country/EE.txt) |
| 🇻🇳 Vietnam | 4 | 1.5 Mbps | 1105 ms | 0% | [`VN.txt`](subs/by-country/VN.txt) |
| 🇮🇪 Ireland | 3 | 9.3 Mbps | 328 ms | 0% | [`IE.txt`](subs/by-country/IE.txt) |
| 🇦🇪 UAE | 3 | 2.3 Mbps | 1168 ms | 0% | [`AE.txt`](subs/by-country/AE.txt) |
| 🇿🇦 South Africa | 3 | 3.1 Mbps | 879 ms | 0% | [`ZA.txt`](subs/by-country/ZA.txt) |
| 🇷🇴 Romania | 2 | 3.6 Mbps | 611 ms | 0% | [`RO.txt`](subs/by-country/RO.txt) |
| 🇬🇷 Greece | 2 | 5.0 Mbps | 926 ms | 0% | [`GR.txt`](subs/by-country/GR.txt) |
| 🇹🇭 Thailand | 2 | 3.7 Mbps | 905 ms | 0% | [`TH.txt`](subs/by-country/TH.txt) |
| 🇱🇰 LK | 2 | 3.5 Mbps | 955 ms | 0% | [`LK.txt`](subs/by-country/LK.txt) |
| 🇨🇳 China | 2 | 1.1 Mbps | 1000 ms | 0% | [`CN.txt`](subs/by-country/CN.txt) |
| 🇱🇻 Latvia | 1 | 6.2 Mbps | 595 ms | 0% | [`LV.txt`](subs/by-country/LV.txt) |
| 🇧🇬 Bulgaria | 1 | 6.2 Mbps | 625 ms | 0% | [`BG.txt`](subs/by-country/BG.txt) |
| 🇨🇾 Cyprus | 1 | 6.0 Mbps | 609 ms | 0% | [`CY.txt`](subs/by-country/CY.txt) |
| 🇮🇷 Iran | 1 | 5.8 Mbps | 553 ms | 0% | [`IR.txt`](subs/by-country/IR.txt) |
| 🇹🇷 Turkey | 1 | 5.4 Mbps | 816 ms | 0% | [`TR.txt`](subs/by-country/TR.txt) |
| 🇷🇸 Serbia | 1 | 4.9 Mbps | 962 ms | 0% | [`RS.txt`](subs/by-country/RS.txt) |
| 🇸🇦 Saudi Arabia | 1 | 4.2 Mbps | 1002 ms | 0% | [`SA.txt`](subs/by-country/SA.txt) |
| 🇱🇮 LI | 1 | 1.1 Mbps | 531 ms | 0% | [`LI.txt`](subs/by-country/LI.txt) |
| 🇲🇾 Malaysia | 1 | - | 1489 ms | 0% | [`MY.txt`](subs/by-country/MY.txt) |
| 🇳🇴 Norway | 1 | - | 2455 ms | 0% | [`NO.txt`](subs/by-country/NO.txt) |

A `??` exit means the geo lookup could not resolve the exit IP. Base64 variants of every country file sit next to them as `<CC>.base64.txt`.

## Protocol distribution

| protocol | tested | alive | working | alive rate |
|----------|-------:|------:|--------:|-----------:|
| `vless` | 2664 | 576 | 552 | 22% |
| `ss` | 624 | 336 | 331 | 54% |
| `vmess` | 1050 | 151 | 148 | 14% |
| `hysteria2` | 58 | 41 | 41 | 71% |
| `socks` | 2 | 2 | 2 | 100% |
| `trojan` | 122 | 2 | 1 | 2% |
| `http` | 2 | 0 | 0 | 0% |

Per-protocol working lists: [`subs/by-proto/`](subs/by-proto/) (one `vless.txt`, `vmess.txt`, ... per protocol, plus `.base64.txt` variants).

## Engine breakdown

Which core verified each working proxy. The engine fallback means a proxy that failed on its primary core got a second chance on the other one.

| engine | working | note |
|--------|--------:|------|
| Xray-core | 940 | [`allxray.txt`](subs/by-engine/allxray.txt) |
| sing-box | 133 | [`allsingbox.txt`](subs/by-engine/allsingbox.txt) |
| direct (curl) | 2 | plain http/socks, [`alldirect.txt`](subs/by-engine/alldirect.txt) |

## Speed & latency profile

| speed tier | proxies |
|-----------|--------:|
| >= 5 Mbps | 506 |
| 1 - 5 Mbps | 292 |
| 0.25 - 1 Mbps | 79 |
| < 0.25 Mbps | 0 |
| unmeasured | 198 |

Latency (phase-1 HTTPS round trip): median **606 ms**, p90 **3852 ms**. 33 proxies passed connectivity but failed egress verification (leaked the runner IP or broke on the exit check) and are excluded.

## Source health

112 active, 142 auto-retired (10 fetch failures / 10 all-dead runs / 10 days without anything new). Best contributors this run:

| source | kind | tested | alive | new this run |
|--------|------|-------:|------:|-------------:|
| `EV` | url | 966 | 820 | 41 |
| `NK` | url | 939 | 651 | 4235 |
| `SK` | url | 801 | 529 | 48 |
| `EV-VL` | url | 490 | 397 | 2793 |
| `HP` | url | 346 | 322 | 14 |
| `F0` | url | 321 | 304 | 4 |
| `RD-SS` | url | 544 | 300 | 618 |
| `Ni` | url | 349 | 287 | 15 |
| `EV-SS` | url | 320 | 285 | 19 |
| `RD-VL` | url | 2166 | 241 | 3050 |
| `HC` | url | 1148 | 228 | 191 |
| `ET` | url | 248 | 217 | 886 |
| `AG-PL` | url | 414 | 194 | 895 |
| `AN` | url | 199 | 192 | 5 |
| `ST-VL` | url | 2131 | 184 | 484 |
| `LA` | url | 796 | 139 | 15261 |
| `EV-VM` | url | 135 | 123 | 433 |
| `RD-VM` | url | 539 | 107 | 3982 |
| `SB-VL` | url | 1973 | 95 | 0 |
| `SB` | url | 2248 | 84 | 1 |

## History

working per run (last 30): ▇▆▆▆▆▆█▆▆▇█████████████▇▇█▇███

| date (UTC) | tested | alive | working | avg ↓ | max ↓ | avg ↑ | clean |
|------------|-------:|------:|--------:|----:|----:|----:|------:|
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
| 2026-11-13 03:31 | 4507 | 1150 | 1119 | 9.4M | 56.3M | - | - |

## Subscription files

Everything under [`subs/`](subs/) is regenerated every run. Plain lists are one proxy URI per line; `.base64.txt` variants are the same list base64-encoded for clients that need the classic sub format.

| file | contents | direct subscription URL |
|------|----------|--------------------------|
| [`all.txt`](subs/all.txt) | ALL working proxies, ranked by speed (1075) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.txt` |
| [`all.base64.txt`](subs/all.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.base64.txt` |
| [`top150.txt`](subs/top150.txt) | top 150 ranked (150) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.txt` |
| [`top150.base64.txt`](subs/top150.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.base64.txt` |
| [`by-proto/`](subs/by-proto/) | one list per protocol (6 protocols) | ...`/subs/by-proto/<proto>.txt` |
| [`by-engine/allxray.txt`](subs/by-engine/allxray.txt) | verified on Xray (940) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allxray.txt` |
| [`by-engine/allsingbox.txt`](subs/by-engine/allsingbox.txt) | verified on sing-box (133) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allsingbox.txt` |
| [`by-country/`](subs/by-country/) | one list per exit country (46 countries, e.g. [`US.txt`](subs/by-country/US.txt), [`DE.txt`](subs/by-country/DE.txt)) | ...`/subs/by-country/<CC>.txt` |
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

