# Free Proxy Scanner

> **Really tested** free proxy aggregator. Every proxy below was fetched from public sources, tunneled through with Xray/sing-box, and verified to actually change your egress IP. No CSV-validation theater, no blind relisting.

![working](badges/working.json) ![alive](badges/alive.json) ![speed](badges/speed.json) ![up-speed](badges/up-speed.json) ![max-speed](badges/max-speed.json) ![clean](badges/clean.json) ![countries](badges/countries.json) ![sources](badges/sources.json) ![updated](badges/updated.json)

## What this is

A GitHub Actions pipeline (runs daily) that fetches free proxy configs from **173 URL subscriptions** and **81 Telegram channels**, parses 9 protocols (vless / vmess / trojan / ss / hysteria2 / hysteria / tuic / socks / http), deduplicates them, and **actually connects through every single one** to separate working proxies from dead ones.

Latest run: **2026-12-01 05:22:00 UTC** — 124652 unique proxies collected from 103/103 URL sources and 8/8 Telegram channels; **4522** endpoints really tested, **1076** reachable, **1038** verified working (egress IP confirmed changed) across **43 exit countries** — **379** of them on unflagged ('clean') exit IPs and **277** on residential IPs.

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

All 1038 working proxies are published in [`subs/all.txt`](subs/all.txt); this table shows the top 25. The `name` column is exactly what your client will show (see [How to read a proxy name](#how-to-read-a-proxy-name)).

| # | name | proto | entry server | latency | engine |
|---|------|-------|--------------|---------|--------|
| 1 | #1 🇺🇸 US | GTHost AS63023 | ↓85.9 ↑53.0Mbps | 38.107.226.5 | RES·Flag | `vmess` | `38.107.226.5:1270` | 158 ms | xray |
| 2 | #2 🇺🇸 US | GTHost AS63023 | ↓85.1 ↑53.2Mbps | 172.111.38.246 | DC·Flag | `vmess` | `172.111.38.246:1270` | 152 ms | xray |
| 3 | #3 🇺🇸 US | Washington DC AS63023 | ↓75.0 ↑64.4Mbps | 185.230.230.142 | DC·Flag | `ss` | `185.230.230.18:19999` | 31 ms | xray |
| 4 | #4 🇺🇸 US | Psychz Networks AS40676 | ↓70.1 ↑65.6Mbps | 108.181.133.97 | DC·Flag | `ss` | `108.181.133.138:443` | 37 ms | xray |
| 5 | #5 🇺🇸 US | OVH AS16276 | ↓67.2 ↑52.3Mbps | 135.148.42.13 | DC·Flag | `ss` | `135.148.42.13:8388` | 53 ms | xray |
| 6 | #6 🇺🇸 US | GTHost AS63023 | ↓63.1 ↑58.8Mbps | 45.86.51.144 | DC·Flag | `ss` | `45.86.51.18:19999` | 26 ms | xray |
| 7 | #7 🇺🇸 US | GTHost AS63023 | ↓62.5 ↑43.6Mbps | 67.220.95.49 | DC·Flag | `vmess` | `67.220.95.49:1270` | 89 ms | xray |
| 8 | #8 🇺🇸 US | Wedeploy AS210699 | ↓55.9 ↑35.1Mbps | 200.102.179.179 | DC·Clean | `ss` | `200.102.179.179:8388` | 79 ms | xray |
| 9 | #9 🇺🇸 US | GTHost AS63023 | ↓55.0 ↑32.8Mbps | 67.220.95.3 | ? | `vmess` | `67.220.95.3:18000` | 240 ms | xray |
| 10 | #10 🇺🇸 US | GTHost AS63023 | ↓53.5 ↑27.0Mbps | 172.111.38.72 | DC·Flag | `ss` | `172.111.38.72:19999` | 28 ms | xray |
| 11 | #11 🇺🇸 US | OVH AS16276 | ↓53.3 ↑59.1Mbps | 40.160.86.43 | DC·Clean | `ss` | `40.160.86.43:8388` | 40 ms | xray |
| 12 | #12 🇺🇸 US | Datacamp AS212238 | ↓53.0 ↑40.4Mbps | 37.19.198.236 | DC·Flag | `ss` | `37.19.198.236:443` | 64 ms | xray |
| 13 | #13 🇺🇸 US | Datacamp AS212238 | ↓52.6 ↑39.2Mbps | 37.19.198.244 | DC·Flag | `ss` | `37.19.198.244:443` | 51 ms | xray |
| 14 | #14 🇺🇸 US | Datacamp AS212238 | ↓51.8 ↑40.3Mbps | 37.19.198.160 | DC·Flag | `ss` | `37.19.198.160:443` | 55 ms | xray |
| 15 | #15 🇺🇸 US | Datacamp AS212238 | ↓49.1 ↑32.0Mbps | 149.40.57.134 | DC·Flag | `ss` | `149.40.57.134:19999` | 61 ms | xray |
| 16 | #16 🇺🇸 US | Clouvider AS62240 | ↓45.0 ↑20.6Mbps | 185.195.57.174 | DC·Flag | `vless` | `169.40.42.74:443` | 156 ms | xray |
| 17 | #17 🇺🇸 US | Clouvider AS62240 | ↓43.8 ↑27.3Mbps | 45.144.112.55 | DC·Flag | `vless` | `45.144.112.55:443` | 218 ms | xray |
| 18 | #18 🇺🇸 US | Clouvider AS62240 | ↓43.4 ↑18.4Mbps | 45.144.112.54 | DC·Flag | `vless` | `169.40.42.202:443` | 139 ms | xray |
| 19 | #19 🇺🇸 US | Baykov Ilya Sergeevich AS41745 | ↓43.4 ↑26.7Mbps | 185.95.231.156 | RES·Flag | `vless` | `185.95.231.156:443` | 72 ms | xray |
| 20 | #20 🇺🇸 US | New Jersey AS63023 | ↓43.1 ↑23.6Mbps | 193.151.163.139 | DC·Flag | `ss` | `193.151.163.18:19999` | 50 ms | xray |
| 21 | #21 🇺🇸 US | Datacamp AS212238 | ↓42.1 ↑31.8Mbps | 149.40.57.133 | DC·Flag | `ss` | `149.40.57.133:19999` | 60 ms | xray |
| 22 | #22 🇺🇸 US | Datacamp AS212238 | ↓41.4 ↑32.9Mbps | 149.40.57.138 | DC·Flag | `ss` | `149.40.57.138:19999` | 62 ms | xray |
| 23 | #23 🇺🇸 US | Clouvider AS62240 | ↓39.4 ↑27.0Mbps | 162.120.69.88 | RES·Flag | `vless` | `169.40.42.163:443` | 698 ms | xray |
| 24 | #24 🇺🇸 US | OVH AS16276 | ↓38.8 ↑25.8Mbps | 15.204.246.108 | DC·Flag | `ss` | `15.204.246.108:8881` | 39 ms | xray |
| 25 | #25 🇺🇸 US | GTHost AS63023 | ↓38.7 ↑20.6Mbps | 38.91.100.16 | DC·Flag | `vmess` | `38.91.100.16:1270` | 183 ms | xray |

## Exit locations — which countries work

Every working proxy, grouped by the country of its **verified exit IP** (phase 2), with a dedicated subscription file per country. Currently 43 countries have at least one working exit.

| country | working | avg speed | best latency | share | list |
|---------|--------:|----------:|-------------:|------:|------|
| 🇺🇸 United States | 286 | 18.8 Mbps | 26 ms | 28% | [`US.txt`](subs/by-country/US.txt) |
| 🇳🇱 Netherlands | 168 | 7.1 Mbps | 284 ms | 16% | [`NL.txt`](subs/by-country/NL.txt) |
| 🇯🇵 Japan | 166 | 2.8 Mbps | 466 ms | 16% | [`JP.txt`](subs/by-country/JP.txt) |
| 🇩🇪 Germany | 83 | 6.7 Mbps | 283 ms | 8% | [`DE.txt`](subs/by-country/DE.txt) |
| 🇬🇧 United Kingdom | 42 | 7.1 Mbps | 254 ms | 4% | [`GB.txt`](subs/by-country/GB.txt) |
| 🇫🇷 France | 37 | 7.6 Mbps | 306 ms | 4% | [`FR.txt`](subs/by-country/FR.txt) |
| 🇨🇦 Canada | 26 | 10.9 Mbps | 80 ms | 3% | [`CA.txt`](subs/by-country/CA.txt) |
| 🇸🇬 Singapore | 26 | 3.0 Mbps | 677 ms | 3% | [`SG.txt`](subs/by-country/SG.txt) |
| 🇭🇰 Hong Kong | 22 | 2.5 Mbps | 645 ms | 2% | [`HK.txt`](subs/by-country/HK.txt) |
| 🇮🇱 Israel | 16 | 4.1 Mbps | 407 ms | 2% | [`IL.txt`](subs/by-country/IL.txt) |
| 🇫🇮 Finland | 16 | 5.8 Mbps | 437 ms | 2% | [`FI.txt`](subs/by-country/FI.txt) |
| 🇮🇹 Italy | 15 | 7.4 Mbps | 330 ms | 1% | [`IT.txt`](subs/by-country/IT.txt) |
| 🇵🇱 Poland | 12 | 5.3 Mbps | 448 ms | 1% | [`PL.txt`](subs/by-country/PL.txt) |
| 🇰🇷 South Korea | 12 | 4.3 Mbps | 614 ms | 1% | [`KR.txt`](subs/by-country/KR.txt) |
| 🇨🇭 Switzerland | 11 | 7.1 Mbps | 335 ms | 1% | [`CH.txt`](subs/by-country/CH.txt) |
| 🇸🇪 Sweden | 11 | 6.6 Mbps | 397 ms | 1% | [`SE.txt`](subs/by-country/SE.txt) |
| 🇷🇺 Russia | 11 | 4.6 Mbps | 642 ms | 1% | [`RU.txt`](subs/by-country/RU.txt) |
| 🇪🇸 Spain | 10 | 3.6 Mbps | 422 ms | 1% | [`ES.txt`](subs/by-country/ES.txt) |
| 🇮🇳 India | 8 | 2.2 Mbps | 807 ms | 1% | [`IN.txt`](subs/by-country/IN.txt) |
| 🇧🇾 BY | 7 | 5.5 Mbps | 525 ms | 1% | [`BY.txt`](subs/by-country/BY.txt) |
| 🇪🇪 Estonia | 5 | 6.8 Mbps | 461 ms | 0% | [`EE.txt`](subs/by-country/EE.txt) |
| 🇰🇿 Kazakhstan | 5 | 3.7 Mbps | 1029 ms | 0% | [`KZ.txt`](subs/by-country/KZ.txt) |
| 🇧🇷 Brazil | 4 | 7.1 Mbps | 529 ms | 0% | [`BR.txt`](subs/by-country/BR.txt) |
| 🇹🇼 Taiwan | 4 | 3.2 Mbps | 806 ms | 0% | [`TW.txt`](subs/by-country/TW.txt) |
| 🇻🇳 Vietnam | 4 | 2.4 Mbps | 1170 ms | 0% | [`VN.txt`](subs/by-country/VN.txt) |
| 🇦🇹 Austria | 3 | 8.1 Mbps | 352 ms | 0% | [`AT.txt`](subs/by-country/AT.txt) |
| 🇿🇦 South Africa | 3 | 4.0 Mbps | 811 ms | 0% | [`ZA.txt`](subs/by-country/ZA.txt) |
| 🇹🇭 Thailand | 3 | 2.9 Mbps | 790 ms | 0% | [`TH.txt`](subs/by-country/TH.txt) |
| 🇱🇰 LK | 3 | 2.5 Mbps | 1145 ms | 0% | [`LK.txt`](subs/by-country/LK.txt) |
| 🇲🇽 Mexico | 2 | 10.0 Mbps | 218 ms | 0% | [`MX.txt`](subs/by-country/MX.txt) |
| 🇷🇴 Romania | 2 | 4.6 Mbps | 640 ms | 0% | [`RO.txt`](subs/by-country/RO.txt) |
| 🇦🇪 UAE | 2 | 4.7 Mbps | 856 ms | 0% | [`AE.txt`](subs/by-country/AE.txt) |
| 🇦🇺 Australia | 2 | 3.8 Mbps | 904 ms | 0% | [`AU.txt`](subs/by-country/AU.txt) |
| 🇨🇳 China | 2 | 2.4 Mbps | 1081 ms | 0% | [`CN.txt`](subs/by-country/CN.txt) |
| 🇧🇬 Bulgaria | 1 | 6.7 Mbps | 594 ms | 0% | [`BG.txt`](subs/by-country/BG.txt) |
| 🇱🇻 Latvia | 1 | 6.6 Mbps | 613 ms | 0% | [`LV.txt`](subs/by-country/LV.txt) |
| 🇨🇾 Cyprus | 1 | 6.4 Mbps | 566 ms | 0% | [`CY.txt`](subs/by-country/CY.txt) |
| 🇧🇪 Belgium | 1 | 4.5 Mbps | 866 ms | 0% | [`BE.txt`](subs/by-country/BE.txt) |
| 🇨🇿 Czechia | 1 | 3.2 Mbps | 903 ms | 0% | [`CZ.txt`](subs/by-country/CZ.txt) |
| 🇪🇬 Egypt | 1 | 1.6 Mbps | 595 ms | 0% | [`EG.txt`](subs/by-country/EG.txt) |
| 🇬🇷 Greece | 1 | 1.3 Mbps | 6673 ms | 0% | [`GR.txt`](subs/by-country/GR.txt) |
| 🇹🇷 Turkey | 1 | - | 598 ms | 0% | [`TR.txt`](subs/by-country/TR.txt) |
| 🇲🇾 Malaysia | 1 | - | 7942 ms | 0% | [`MY.txt`](subs/by-country/MY.txt) |

A `??` exit means the geo lookup could not resolve the exit IP. Base64 variants of every country file sit next to them as `<CC>.base64.txt`.

## Protocol distribution

| protocol | tested | alive | working | alive rate |
|----------|-------:|------:|--------:|-----------:|
| `vless` | 2716 | 524 | 499 | 19% |
| `ss` | 599 | 343 | 338 | 57% |
| `vmess` | 1042 | 162 | 154 | 16% |
| `hysteria2` | 61 | 42 | 42 | 69% |
| `trojan` | 99 | 3 | 3 | 3% |
| `socks` | 3 | 2 | 2 | 67% |
| `http` | 2 | 0 | 0 | 0% |

Per-protocol working lists: [`subs/by-proto/`](subs/by-proto/) (one `vless.txt`, `vmess.txt`, ... per protocol, plus `.base64.txt` variants).

## Engine breakdown

Which core verified each working proxy. The engine fallback means a proxy that failed on its primary core got a second chance on the other one.

| engine | working | note |
|--------|--------:|------|
| Xray-core | 895 | [`allxray.txt`](subs/by-engine/allxray.txt) |
| sing-box | 141 | [`allsingbox.txt`](subs/by-engine/allsingbox.txt) |
| direct (curl) | 2 | plain http/socks, [`alldirect.txt`](subs/by-engine/alldirect.txt) |

## Speed & latency profile

| speed tier | proxies |
|-----------|--------:|
| >= 5 Mbps | 524 |
| 1 - 5 Mbps | 252 |
| 0.25 - 1 Mbps | 42 |
| < 0.25 Mbps | 0 |
| unmeasured | 220 |

Latency (phase-1 HTTPS round trip): median **503 ms**, p90 **3259 ms**. 38 proxies passed connectivity but failed egress verification (leaked the runner IP or broke on the exit check) and are excluded.

## Source health

110 active, 144 auto-retired (10 fetch failures / 10 all-dead runs / 10 days without anything new). Best contributors this run:

| source | kind | tested | alive | new this run |
|--------|------|-------:|------:|-------------:|
| `EV` | url | 870 | 742 | 2840 |
| `SK` | url | 935 | 645 | 3853 |
| `NK` | url | 863 | 574 | 0 |
| `Ni` | url | 478 | 378 | 3 |
| `EV-VL` | url | 449 | 349 | 0 |
| `RD-SS` | url | 541 | 318 | 615 |
| `HP` | url | 361 | 301 | 46 |
| `F0` | url | 314 | 288 | 16 |
| `EV-SS` | url | 293 | 281 | 24 |
| `AG-PL` | url | 479 | 258 | 956 |
| `AN` | url | 210 | 200 | 92 |
| `RD-VL` | url | 2204 | 182 | 3552 |
| `HC` | url | 1152 | 181 | 177 |
| `ST-VL` | url | 2178 | 152 | 498 |
| `ET` | url | 196 | 146 | 1612 |
| `IG` | url | 159 | 136 | 639 |
| `RD-VM` | url | 578 | 120 | 4009 |
| `AZN` | url | 147 | 108 | 143 |
| `LA` | url | 749 | 104 | 15248 |
| `SB` | url | 2379 | 102 | 1 |

## History

working per run (last 30): ▆▆▆▆█▆▆▇█████████████▇▇█▇█████

| date (UTC) | tested | alive | working | avg ↓ | max ↓ | avg ↑ | clean |
|------------|-------:|------:|--------:|----:|----:|----:|------:|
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
| 2026-11-16 03:41 | 4523 | 1137 | 1100 | 10.3M | 83.4M | - | - |

## Subscription files

Everything under [`subs/`](subs/) is regenerated every run. Plain lists are one proxy URI per line; `.base64.txt` variants are the same list base64-encoded for clients that need the classic sub format.

| file | contents | direct subscription URL |
|------|----------|--------------------------|
| [`all.txt`](subs/all.txt) | ALL working proxies, ranked by speed (1038) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.txt` |
| [`all.base64.txt`](subs/all.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.base64.txt` |
| [`top150.txt`](subs/top150.txt) | top 150 ranked (150) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.txt` |
| [`top150.base64.txt`](subs/top150.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.base64.txt` |
| [`by-proto/`](subs/by-proto/) | one list per protocol (6 protocols) | ...`/subs/by-proto/<proto>.txt` |
| [`by-engine/allxray.txt`](subs/by-engine/allxray.txt) | verified on Xray (895) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allxray.txt` |
| [`by-engine/allsingbox.txt`](subs/by-engine/allsingbox.txt) | verified on sing-box (141) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allsingbox.txt` |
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

The typical aggregator relists whatever it scraped, so 80-95% of entries are dead within hours — this run found **76% unreachable** and **77% unusable** overall. Only tunnels that completed a real HTTPS handshake, returned a verifiable foreign exit IP, and moved a 1 MB download **and** a 512 KB upload through the tunnel are counted as working here.

## Disclaimers

- Free proxies are **public and untrusted**. Anything you send through them can be observed or modified by their operators. Never use them for authentication, payments, or anything sensitive.
- All configs are collected from publicly posted sources (GitHub subscriptions and public Telegram channels); no credentials are guessed or brute-forced. Removal requests: open an issue.
- Availability is transient: the working list is re-verified daily, and past performance never guarantees future availability.

