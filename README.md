# Free Proxy Scanner

> **Really tested** free proxy aggregator. Every proxy below was fetched from public sources, tunneled through with Xray/sing-box, and verified to actually change your egress IP. No CSV-validation theater, no blind relisting.

![working](badges/working.json) ![alive](badges/alive.json) ![speed](badges/speed.json) ![up-speed](badges/up-speed.json) ![max-speed](badges/max-speed.json) ![clean](badges/clean.json) ![countries](badges/countries.json) ![sources](badges/sources.json) ![updated](badges/updated.json)

## What this is

A GitHub Actions pipeline (runs daily) that fetches free proxy configs from **173 URL subscriptions** and **81 Telegram channels**, parses 9 protocols (vless / vmess / trojan / ss / hysteria2 / hysteria / tuic / socks / http), deduplicates them, and **actually connects through every single one** to separate working proxies from dead ones.

Latest run: **2026-12-10 18:26:14 UTC** — 124395 unique proxies collected from 99/99 URL sources and 7/7 Telegram channels; **4528** endpoints really tested, **1104** reachable, **1038** verified working (egress IP confirmed changed) across **44 exit countries** — **231** of them on unflagged ('clean') exit IPs and **271** on residential IPs.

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
| 1 | #1 🇺🇸 US | OVH AS16276 | ↓70.1 ↑59.4Mbps | 40.160.86.43 | DC·Flag | `ss` | `40.160.86.43:8388` | 36 ms | xray |
| 2 | #2 🇺🇸 US | GTHost AS63023 | ↓62.5 ↑59.7Mbps | 38.107.226.140 | RES·Flag | `ss` | `38.107.226.140:19999` | 50 ms | xray |
| 3 | #3 🇺🇸 US | GTHost AS63023 | ↓59.0 ↑52.6Mbps | 172.111.38.72 | DC·Flag | `ss` | `172.111.38.72:19999` | 76 ms | xray |
| 4 | #4 🇺🇸 US | Psychz Networks AS40676 | ↓58.1 ↑64.1Mbps | 108.181.133.97 | DC·Flag | `ss` | `108.181.133.138:443` | 107 ms | xray |
| 5 | #5 🇺🇸 US | GTHost AS63023 | ↓50.5 ↑46.9Mbps | 172.111.38.246 | DC·Flag | `vmess` | `172.111.38.246:1270` | 38 ms | xray |
| 6 | #6 🇺🇸 US | New Jersey AS63023 | ↓44.6 ↑26.4Mbps | 193.151.163.139 | DC·Flag | `ss` | `193.151.163.18:19999` | 63 ms | xray |
| 7 | #7 🇺🇸 US | GTHost AS63023 | ↓42.3 ↑43.6Mbps | 38.107.226.5 | RES·Flag | `vmess` | `38.107.226.5:1270` | 40 ms | xray |
| 8 | #8 🇺🇸 US | GTHost AS63023 | ↓39.3 ↑22.8Mbps | 38.91.100.39 | DC·Flag | `ss` | `38.91.100.39:19999` | 51 ms | xray |
| 9 | #9 🇺🇸 US | DigitalOcean AS14061 | ↓37.1 ↑19.5Mbps | 138.197.89.234 | DC·Flag | `ss` | `138.197.89.234:28960` | 81 ms | xray |
| 10 | #10 🇨🇦 CA | Vladislav Doniy AS219506 | ↓35.6 ↑18.9Mbps | 31.59.156.83 | DC·Clean | `vless` | `31.59.156.105:443` | 100 ms | xray |
| 11 | #11 🇨🇦 CA | OVH AS16276 | ↓35.2 ↑17.1Mbps | 192.99.151.230 | DC·Flag | `ss` | `192.99.151.230:8388` | 99 ms | xray |
| 12 | #12 🇺🇸 US | GTHost AS63023 | ↓32.9 ↑18.1Mbps | 67.220.73.178 | DC·Flag | `ss` | `67.220.73.178:19999` | 131 ms | xray |
| 13 | #13 🇨🇦 CA | OVH AS16276 | ↓32.6 ↑19.0Mbps | 66.70.179.198 | DC·Flag | `vless` | `66.70.179.198:2053` | 118 ms | xray |
| 14 | #14 🇺🇸 US | GTHost AS63023 | ↓32.4 ↑16.7Mbps | 38.64.138.187 | RES·Flag | `vmess` | `38.64.138.187:1270` | 125 ms | xray |
| 15 | #15 🇺🇸 US | GTHost AS63023 | ↓31.6 ↑16.4Mbps | 38.128.66.32 | DC·Flag | `ss` | `38.128.66.32:19999` | 148 ms | xray |
| 16 | #16 🇺🇸 US | GTHost AS63023 | ↓31.4 ↑14.4Mbps | 38.128.66.212 | DC·Flag | `vmess` | `38.128.66.212:1270` | 165 ms | xray |
| 17 | #17 🇺🇸 US | GTHost AS63023 | ↓31.2 ↑14.5Mbps | 38.64.138.135 | RES·Flag | `ss` | `38.64.138.135:19999` | 92 ms | xray |
| 18 | #18 🇺🇸 US | GTHost AS63023 | ↓30.9 ↑13.5Mbps | 38.64.138.135 | RES·Flag | `vmess` | `38.64.138.135:1270` | 3153 ms | xray |
| 19 | #19 🇺🇸 US | GTHost AS63023 | ↓30.9 ↑15.3Mbps | 38.128.66.241 | DC·Flag | `vmess` | `38.128.66.241:1270` | 164 ms | xray |
| 20 | #20 🇨🇦 CA | GLOBALTELEHOST AS62563 | ↓30.8 ↑16.7Mbps | 66.163.113.3 | DC·Flag | `vless` | `66.163.113.9:443` | 120 ms | singbox |
| 21 | #21 🇺🇸 US | GTHost AS63023 | ↓30.0 ↑15.4Mbps | 38.91.107.19 | DC·Flag | `ss` | `38.91.107.19:19999` | 122 ms | xray |
| 22 | #22 🇺🇸 US | GTHost AS63023 | ↓30.0 ↑3.3Mbps | 38.91.100.69 | DC·Flag | `vmess` | `38.91.100.69:1270` | 68 ms | xray |
| 23 | #23 🇺🇸 US | GTHost AS63023 | ↓29.6 ↑12.3Mbps | 38.128.66.32 | DC·Flag | `vless` | `38.128.66.32:52014` | 116 ms | xray |
| 24 | #24 🇺🇸 US | GTHost AS63023 | ↓29.5 ↑13.9Mbps | 38.128.66.249 | DC·Flag | `vmess` | `38.128.66.249:1270` | 180 ms | xray |
| 25 | #25 🇺🇸 US | Cogent Communications AS174 | ↓29.3 ↑11.5Mbps | 154.40.137.87 | RES·Clean | `vless` | `154.40.137.87:443` | 215 ms | xray |

## Exit locations — which countries work

Every working proxy, grouped by the country of its **verified exit IP** (phase 2), with a dedicated subscription file per country. Currently 44 countries have at least one working exit.

| country | working | avg speed | best latency | share | list |
|---------|--------:|----------:|-------------:|------:|------|
| 🇺🇸 United States | 253 | 15.9 Mbps | 28 ms | 24% | [`US.txt`](subs/by-country/US.txt) |
| 🇯🇵 Japan | 157 | 3.8 Mbps | 470 ms | 15% | [`JP.txt`](subs/by-country/JP.txt) |
| 🇳🇱 Netherlands | 156 | 5.6 Mbps | 284 ms | 15% | [`NL.txt`](subs/by-country/NL.txt) |
| 🇩🇪 Germany | 124 | 4.8 Mbps | 290 ms | 12% | [`DE.txt`](subs/by-country/DE.txt) |
| 🇬🇧 United Kingdom | 39 | 5.2 Mbps | 258 ms | 4% | [`GB.txt`](subs/by-country/GB.txt) |
| 🇫🇷 France | 39 | 8.0 Mbps | 299 ms | 4% | [`FR.txt`](subs/by-country/FR.txt) |
| 🇸🇬 Singapore | 31 | 2.8 Mbps | 668 ms | 3% | [`SG.txt`](subs/by-country/SG.txt) |
| 🇨🇦 Canada | 19 | 18.7 Mbps | 99 ms | 2% | [`CA.txt`](subs/by-country/CA.txt) |
| 🇫🇮 Finland | 19 | 5.6 Mbps | 480 ms | 2% | [`FI.txt`](subs/by-country/FI.txt) |
| 🇸🇪 Sweden | 19 | 4.6 Mbps | 417 ms | 2% | [`SE.txt`](subs/by-country/SE.txt) |
| 🇭🇰 Hong Kong | 18 | 2.8 Mbps | 636 ms | 2% | [`HK.txt`](subs/by-country/HK.txt) |
| 🇮🇹 Italy | 17 | 8.1 Mbps | 325 ms | 2% | [`IT.txt`](subs/by-country/IT.txt) |
| 🇨🇭 Switzerland | 17 | 4.9 Mbps | 354 ms | 2% | [`CH.txt`](subs/by-country/CH.txt) |
| 🇱🇰 LK | 17 | - | 1311 ms | 2% | [`LK.txt`](subs/by-country/LK.txt) |
| 🇵🇱 Poland | 14 | 3.8 Mbps | 464 ms | 1% | [`PL.txt`](subs/by-country/PL.txt) |
| 🇰🇷 South Korea | 10 | 3.7 Mbps | 631 ms | 1% | [`KR.txt`](subs/by-country/KR.txt) |
| 🇮🇳 India | 9 | 3.2 Mbps | 840 ms | 1% | [`IN.txt`](subs/by-country/IN.txt) |
| 🇹🇷 Turkey | 8 | 3.9 Mbps | 610 ms | 1% | [`TR.txt`](subs/by-country/TR.txt) |
| 🇪🇸 Spain | 6 | 6.3 Mbps | 586 ms | 1% | [`ES.txt`](subs/by-country/ES.txt) |
| 🇰🇿 Kazakhstan | 6 | 3.4 Mbps | 898 ms | 1% | [`KZ.txt`](subs/by-country/KZ.txt) |
| 🇷🇸 Serbia | 5 | 5.6 Mbps | 623 ms | 0% | [`RS.txt`](subs/by-country/RS.txt) |
| 🇪🇪 Estonia | 5 | 4.5 Mbps | 669 ms | 0% | [`EE.txt`](subs/by-country/EE.txt) |
| 🇦🇹 Austria | 4 | 6.4 Mbps | 367 ms | 0% | [`AT.txt`](subs/by-country/AT.txt) |
| 🇱🇻 Latvia | 4 | 3.5 Mbps | 612 ms | 0% | [`LV.txt`](subs/by-country/LV.txt) |
| 🇭🇷 Croatia | 4 | 4.3 Mbps | 838 ms | 0% | [`HR.txt`](subs/by-country/HR.txt) |
| 🇧🇷 Brazil | 3 | 6.9 Mbps | 533 ms | 0% | [`BR.txt`](subs/by-country/BR.txt) |
| 🇷🇺 Russia | 3 | 3.5 Mbps | 669 ms | 0% | [`RU.txt`](subs/by-country/RU.txt) |
| 🇦🇺 Australia | 3 | 4.2 Mbps | 865 ms | 0% | [`AU.txt`](subs/by-country/AU.txt) |
| 🇱🇹 Lithuania | 3 | 2.7 Mbps | 650 ms | 0% | [`LT.txt`](subs/by-country/LT.txt) |
| 🇹🇼 Taiwan | 3 | 3.4 Mbps | 765 ms | 0% | [`TW.txt`](subs/by-country/TW.txt) |
| 🇧🇬 Bulgaria | 3 | 2.2 Mbps | 693 ms | 0% | [`BG.txt`](subs/by-country/BG.txt) |
| 🇻🇳 Vietnam | 3 | 0.6 Mbps | 864 ms | 0% | [`VN.txt`](subs/by-country/VN.txt) |
| 🇮🇱 Israel | 2 | 5.5 Mbps | 1886 ms | 0% | [`IL.txt`](subs/by-country/IL.txt) |
| 🇿🇦 South Africa | 2 | 4.2 Mbps | 800 ms | 0% | [`ZA.txt`](subs/by-country/ZA.txt) |
| 🇷🇴 Romania | 2 | 2.2 Mbps | 580 ms | 0% | [`RO.txt`](subs/by-country/RO.txt) |
| 🇹🇭 Thailand | 2 | 2.7 Mbps | 1059 ms | 0% | [`TH.txt`](subs/by-country/TH.txt) |
| 🇦🇪 UAE | 2 | 0.6 Mbps | 863 ms | 0% | [`AE.txt`](subs/by-country/AE.txt) |
| 🇧🇾 BY | 1 | 8.1 Mbps | 601 ms | 0% | [`BY.txt`](subs/by-country/BY.txt) |
| 🇳🇴 Norway | 1 | 8.0 Mbps | 496 ms | 0% | [`NO.txt`](subs/by-country/NO.txt) |
| 🇲🇾 Malaysia | 1 | 4.0 Mbps | 1976 ms | 0% | [`MY.txt`](subs/by-country/MY.txt) |
| 🇨🇱 Chile | 1 | 3.3 Mbps | 977 ms | 0% | [`CL.txt`](subs/by-country/CL.txt) |
| 🇳🇬 NG | 1 | 2.2 Mbps | 2432 ms | 0% | [`NG.txt`](subs/by-country/NG.txt) |
| 🇲🇩 Moldova | 1 | 1.1 Mbps | 2108 ms | 0% | [`MD.txt`](subs/by-country/MD.txt) |
| 🇲🇽 Mexico | 1 | - | 438 ms | 0% | [`MX.txt`](subs/by-country/MX.txt) |

A `??` exit means the geo lookup could not resolve the exit IP. Base64 variants of every country file sit next to them as `<CC>.base64.txt`.

## Protocol distribution

| protocol | tested | alive | working | alive rate |
|----------|-------:|------:|--------:|-----------:|
| `vless` | 2481 | 533 | 485 | 21% |
| `ss` | 670 | 338 | 324 | 50% |
| `vmess` | 1237 | 165 | 161 | 13% |
| `hysteria2` | 85 | 63 | 63 | 74% |
| `trojan` | 51 | 3 | 3 | 6% |
| `socks` | 2 | 2 | 2 | 100% |
| `http` | 2 | 0 | 0 | 0% |

Per-protocol working lists: [`subs/by-proto/`](subs/by-proto/) (one `vless.txt`, `vmess.txt`, ... per protocol, plus `.base64.txt` variants).

## Engine breakdown

Which core verified each working proxy. The engine fallback means a proxy that failed on its primary core got a second chance on the other one.

| engine | working | note |
|--------|--------:|------|
| Xray-core | 859 | [`allxray.txt`](subs/by-engine/allxray.txt) |
| sing-box | 177 | [`allsingbox.txt`](subs/by-engine/allsingbox.txt) |
| direct (curl) | 2 | plain http/socks, [`alldirect.txt`](subs/by-engine/alldirect.txt) |

## Speed & latency profile

| speed tier | proxies |
|-----------|--------:|
| >= 5 Mbps | 429 |
| 1 - 5 Mbps | 266 |
| 0.25 - 1 Mbps | 69 |
| < 0.25 Mbps | 0 |
| unmeasured | 274 |

Latency (phase-1 HTTPS round trip): median **769 ms**, p90 **4985 ms**. 66 proxies passed connectivity but failed egress verification (leaked the runner IP or broke on the exit check) and are excluded.

## Source health

106 active, 148 auto-retired (10 fetch failures / 10 all-dead runs / 10 days without anything new). Best contributors this run:

| source | kind | tested | alive | new this run |
|--------|------|-------:|------:|-------------:|
| `EV` | url | 1034 | 802 | 3065 |
| `NK` | url | 1003 | 652 | 3696 |
| `SK` | url | 829 | 508 | 0 |
| `HP` | url | 547 | 416 | 25 |
| `EV-VL` | url | 522 | 380 | 0 |
| `RD-SS` | url | 601 | 309 | 610 |
| `F0` | url | 330 | 280 | 8 |
| `EV-SS` | url | 328 | 268 | 24 |
| `Ni` | url | 331 | 254 | 31 |
| `AG-PL` | url | 439 | 244 | 1199 |
| `ET` | url | 307 | 212 | 1692 |
| `HC` | url | 1243 | 196 | 145 |
| `AN` | url | 181 | 167 | 5 |
| `KA` | url | 3086 | 164 | 7168 |
| `RD-VL` | url | 1874 | 155 | 2939 |
| `ST-VL` | url | 1869 | 137 | 543 |
| `EV-VM` | url | 152 | 127 | 606 |
| `RD-VM` | url | 563 | 121 | 4365 |
| `ST-VM` | url | 558 | 99 | 46 |
| `HC-SS` | url | 199 | 91 | 4 |

## History

working per run (last 30): █████████████▇▇█▇██████▇▇█████

| date (UTC) | tested | alive | working | avg ↓ | max ↓ | avg ↑ | clean |
|------------|-------:|------:|--------:|----:|----:|----:|------:|
| 2026-12-10 19:07 | 4528 | 1104 | 1038 | 8.1M | 70.1M | 5.4M | 231 |
| 2026-12-09 17:36 | 4517 | 1150 | 1097 | 8.1M | 65.4M | 5.6M | 244 |
| 2026-12-08 15:18 | 4523 | 1100 | 1049 | 6.6M | 66.1M | 4.4M | 212 |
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

## Subscription files

Everything under [`subs/`](subs/) is regenerated every run. Plain lists are one proxy URI per line; `.base64.txt` variants are the same list base64-encoded for clients that need the classic sub format.

| file | contents | direct subscription URL |
|------|----------|--------------------------|
| [`all.txt`](subs/all.txt) | ALL working proxies, ranked by speed (1038) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.txt` |
| [`all.base64.txt`](subs/all.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.base64.txt` |
| [`top150.txt`](subs/top150.txt) | top 150 ranked (150) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.txt` |
| [`top150.base64.txt`](subs/top150.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.base64.txt` |
| [`by-proto/`](subs/by-proto/) | one list per protocol (6 protocols) | ...`/subs/by-proto/<proto>.txt` |
| [`by-engine/allxray.txt`](subs/by-engine/allxray.txt) | verified on Xray (859) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allxray.txt` |
| [`by-engine/allsingbox.txt`](subs/by-engine/allsingbox.txt) | verified on sing-box (177) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allsingbox.txt` |
| [`by-country/`](subs/by-country/) | one list per exit country (44 countries, e.g. [`US.txt`](subs/by-country/US.txt), [`DE.txt`](subs/by-country/DE.txt)) | ...`/subs/by-country/<CC>.txt` |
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

