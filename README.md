# Free Proxy Scanner

> **Really tested** free proxy aggregator. Every proxy below was fetched from public sources, tunneled through with Xray/sing-box, and verified to actually change your egress IP. No CSV-validation theater, no blind relisting.

![working](badges/working.json) ![alive](badges/alive.json) ![speed](badges/speed.json) ![up-speed](badges/up-speed.json) ![max-speed](badges/max-speed.json) ![clean](badges/clean.json) ![countries](badges/countries.json) ![sources](badges/sources.json) ![updated](badges/updated.json)

## What this is

A GitHub Actions pipeline (runs daily) that fetches free proxy configs from **173 URL subscriptions** and **81 Telegram channels**, parses 9 protocols (vless / vmess / trojan / ss / hysteria2 / hysteria / tuic / socks / http), deduplicates them, and **actually connects through every single one** to separate working proxies from dead ones.

Latest run: **2026-12-12 18:25:37 UTC** — 124338 unique proxies collected from 98/98 URL sources and 7/7 Telegram channels; **4517** endpoints really tested, **1000** reachable, **959** verified working (egress IP confirmed changed) across **42 exit countries** — **202** of them on unflagged ('clean') exit IPs and **233** on residential IPs.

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

All 959 working proxies are published in [`subs/all.txt`](subs/all.txt); this table shows the top 25. The `name` column is exactly what your client will show (see [How to read a proxy name](#how-to-read-a-proxy-name)).

| # | name | proto | entry server | latency | engine |
|---|------|-------|--------------|---------|--------|
| 1 | #1 🇺🇸 US | GTHost AS63023 | ↓68.4 ↑90.2Mbps | 67.220.95.3 | ? | `vmess` | `67.220.95.3:18000` | 3016 ms | xray |
| 2 | #2 🇺🇸 US | Psychz Networks AS40676 | ↓65.8 ↑93.4Mbps | 108.181.133.97 | DC·Flag | `ss` | `108.181.133.138:443` | 27 ms | xray |
| 3 | #3 🇺🇸 US | GTHost AS63023 | ↓64.5 ↑44.7Mbps | 45.86.51.144 | DC·Flag | `ss` | `45.86.51.18:19999` | 26 ms | xray |
| 4 | #4 🇺🇸 US | GTHost AS63023 | ↓58.2 ↑73.4Mbps | 38.107.226.5 | RES·Flag | `vmess` | `38.107.226.5:1270` | 34 ms | xray |
| 5 | #5 🇺🇸 US | Washington DC AS63023 | ↓57.7 ↑80.8Mbps | 185.230.230.142 | DC·Flag | `ss` | `185.230.230.18:19999` | 25 ms | xray |
| 6 | #6 🇺🇸 US | GTHost AS63023 | ↓56.5 ↑87.2Mbps | 38.107.226.140 | RES·Flag | `ss` | `38.107.226.140:19999` | 26 ms | xray |
| 7 | #7 🇺🇸 US | GTHost AS63023 | ↓53.0 ↑0.8Mbps | 172.111.38.246 | DC·Flag | `vmess` | `172.111.38.246:1270` | 36 ms | xray |
| 8 | #8 🇺🇸 US | OVH AS16276 | ↓52.8 ↑27.5Mbps | 135.148.42.13 | DC·Flag | `ss` | `135.148.42.13:8388` | 32 ms | xray |
| 9 | #9 🇺🇸 US | Datacamp AS212238 | ↓45.8 ↑22.3Mbps | 149.40.57.134 | DC·Flag | `ss` | `149.40.57.134:19999` | 159 ms | xray |
| 10 | #10 🇺🇸 US | DigitalOcean AS14061 | ↓45.0 ↑46.6Mbps | 138.197.89.234 | DC·Flag | `ss` | `138.197.89.234:28960` | 43 ms | xray |
| 11 | #11 🇺🇸 US | FranTech Solutions AS53667 | ↓43.0 ↑29.6Mbps | 199.195.254.136 | DC·Flag | `vless` | `199.195.254.136:27393` | 63 ms | xray |
| 12 | #12 🇺🇸 US | Wedeploy AS210699 | ↓42.3 ↑39.5Mbps | 200.102.179.179 | DC·Flag | `ss` | `200.102.179.179:8388` | 71 ms | xray |
| 13 | #13 🇺🇸 US | GTHost AS63023 | ↓40.4 ↑18.7Mbps | 67.220.85.46 | ? | `vmess` | `67.220.85.46:18000` | 4517 ms | xray |
| 14 | #14 🇺🇸 US | GTHost AS63023 | ↓38.3 ↑27.6Mbps | 38.91.100.39 | DC·Flag | `ss` | `38.91.100.39:19999` | 49 ms | xray |
| 15 | #15 🇨🇦 CA | Vladislav Doniy AS219506 | ↓36.8 ↑23.5Mbps | 31.59.156.83 | DC·Clean | `vless` | `31.59.156.105:443` | 96 ms | xray |
| 16 | #16 🇺🇸 US | GTHost AS63023 | ↓36.8 ↑13.8Mbps | 67.220.73.178 | DC·Flag | `ss` | `67.220.73.178:19999` | 88 ms | xray |
| 17 | #17 🇨🇦 CA | OVH AS16276 | ↓35.9 ↑21.8Mbps | 66.70.179.198 | DC·Flag | `vless` | `66.70.179.198:2053` | 107 ms | xray |
| 18 | #18 🇺🇸 US | GTHost AS63023 | ↓35.4 ↑18.8Mbps | 38.64.138.135 | RES·Flag | `vmess` | `38.64.138.135:1270` | 110 ms | xray |
| 19 | #19 🇺🇸 US | GTHost AS63023 | ↓35.3 ↑20.3Mbps | 38.64.138.135 | RES·Flag | `ss` | `38.64.138.135:19999` | 101 ms | xray |
| 20 | #20 🇺🇸 US | GTHost AS63023 | ↓35.0 ↑23.5Mbps | 38.91.100.69 | DC·Flag | `vmess` | `38.91.100.69:1270` | 205 ms | xray |
| 21 | #21 🇺🇸 US | GTHost AS63023 | ↓34.9 ↑12.8Mbps | 38.128.66.32 | DC·Flag | `ss` | `38.128.66.32:19999` | 92 ms | xray |
| 22 | #22 🇺🇸 US | GTHost AS63023 | ↓34.8 ↑19.2Mbps | 38.128.66.249 | DC·Flag | `vmess` | `38.128.66.249:1270` | 127 ms | xray |
| 23 | #23 🇺🇸 US | GTHost AS63023 | ↓34.4 ↑4.5Mbps | 38.64.138.187 | RES·Flag | `vmess` | `38.64.138.187:1270` | 101 ms | xray |
| 24 | #24 🇺🇸 US | GTHost AS63023 | ↓33.4 ↑17.8Mbps | 162.251.61.46 | DC·Flag | `vmess` | `162.251.61.46:1270` | 173 ms | xray |
| 25 | #25 🇺🇸 US | GTHost AS63023 | ↓33.3 ↑19.1Mbps | 38.128.66.241 | DC·Flag | `vmess` | `38.128.66.241:1270` | 108 ms | xray |

## Exit locations — which countries work

Every working proxy, grouped by the country of its **verified exit IP** (phase 2), with a dedicated subscription file per country. Currently 42 countries have at least one working exit.

| country | working | avg speed | best latency | share | list |
|---------|--------:|----------:|-------------:|------:|------|
| 🇺🇸 United States | 250 | 16.1 Mbps | 24 ms | 26% | [`US.txt`](subs/by-country/US.txt) |
| 🇯🇵 Japan | 163 | 4.5 Mbps | 480 ms | 17% | [`JP.txt`](subs/by-country/JP.txt) |
| 🇳🇱 Netherlands | 143 | 5.5 Mbps | 271 ms | 15% | [`NL.txt`](subs/by-country/NL.txt) |
| 🇩🇪 Germany | 102 | 4.4 Mbps | 311 ms | 11% | [`DE.txt`](subs/by-country/DE.txt) |
| 🇬🇧 United Kingdom | 38 | 6.3 Mbps | 245 ms | 4% | [`GB.txt`](subs/by-country/GB.txt) |
| 🇫🇷 France | 31 | 7.2 Mbps | 298 ms | 3% | [`FR.txt`](subs/by-country/FR.txt) |
| 🇸🇬 Singapore | 31 | 3.0 Mbps | 670 ms | 3% | [`SG.txt`](subs/by-country/SG.txt) |
| 🇨🇦 Canada | 20 | 14.9 Mbps | 82 ms | 2% | [`CA.txt`](subs/by-country/CA.txt) |
| 🇭🇰 Hong Kong | 20 | 3.0 Mbps | 836 ms | 2% | [`HK.txt`](subs/by-country/HK.txt) |
| 🇮🇹 Italy | 16 | 7.5 Mbps | 325 ms | 2% | [`IT.txt`](subs/by-country/IT.txt) |
| 🇨🇭 Switzerland | 15 | 5.9 Mbps | 323 ms | 2% | [`CH.txt`](subs/by-country/CH.txt) |
| 🇫🇮 Finland | 15 | 4.4 Mbps | 447 ms | 2% | [`FI.txt`](subs/by-country/FI.txt) |
| 🇸🇪 Sweden | 14 | 5.0 Mbps | 359 ms | 1% | [`SE.txt`](subs/by-country/SE.txt) |
| 🇵🇱 Poland | 12 | 4.1 Mbps | 481 ms | 1% | [`PL.txt`](subs/by-country/PL.txt) |
| 🇱🇰 LK | 10 | - | 987 ms | 1% | [`LK.txt`](subs/by-country/LK.txt) |
| 🇰🇷 South Korea | 9 | 3.7 Mbps | 689 ms | 1% | [`KR.txt`](subs/by-country/KR.txt) |
| 🇮🇳 India | 7 | 2.9 Mbps | 775 ms | 1% | [`IN.txt`](subs/by-country/IN.txt) |
| 🇰🇿 Kazakhstan | 6 | 2.6 Mbps | 1040 ms | 1% | [`KZ.txt`](subs/by-country/KZ.txt) |
| 🇪🇸 Spain | 5 | 5.2 Mbps | 422 ms | 1% | [`ES.txt`](subs/by-country/ES.txt) |
| 🇹🇷 Turkey | 5 | 4.4 Mbps | 577 ms | 1% | [`TR.txt`](subs/by-country/TR.txt) |
| 🇪🇪 Estonia | 5 | 1.5 Mbps | 661 ms | 1% | [`EE.txt`](subs/by-country/EE.txt) |
| 🇱🇻 Latvia | 4 | 6.7 Mbps | 515 ms | 0% | [`LV.txt`](subs/by-country/LV.txt) |
| 🇦🇹 Austria | 3 | 5.5 Mbps | 369 ms | 0% | [`AT.txt`](subs/by-country/AT.txt) |
| 🇧🇷 Brazil | 3 | 6.6 Mbps | 538 ms | 0% | [`BR.txt`](subs/by-country/BR.txt) |
| 🇷🇺 Russia | 3 | 2.9 Mbps | 632 ms | 0% | [`RU.txt`](subs/by-country/RU.txt) |
| 🇦🇺 Australia | 3 | 3.9 Mbps | 869 ms | 0% | [`AU.txt`](subs/by-country/AU.txt) |
| 🇹🇼 Taiwan | 3 | 3.3 Mbps | 775 ms | 0% | [`TW.txt`](subs/by-country/TW.txt) |
| 🇻🇳 Vietnam | 3 | 1.1 Mbps | 2363 ms | 0% | [`VN.txt`](subs/by-country/VN.txt) |
| 🇮🇱 Israel | 2 | 4.3 Mbps | 636 ms | 0% | [`IL.txt`](subs/by-country/IL.txt) |
| 🇦🇪 UAE | 2 | 3.5 Mbps | 884 ms | 0% | [`AE.txt`](subs/by-country/AE.txt) |
| 🇿🇦 South Africa | 2 | 4.2 Mbps | 818 ms | 0% | [`ZA.txt`](subs/by-country/ZA.txt) |
| 🇳🇬 NG | 2 | 1.6 Mbps | 765 ms | 0% | [`NG.txt`](subs/by-country/NG.txt) |
| 🇱🇹 Lithuania | 2 | 1.8 Mbps | 3626 ms | 0% | [`LT.txt`](subs/by-country/LT.txt) |
| 🇧🇬 Bulgaria | 2 | 2.0 Mbps | 605 ms | 0% | [`BG.txt`](subs/by-country/BG.txt) |
| 🇲🇽 Mexico | 1 | 10.9 Mbps | 1269 ms | 0% | [`MX.txt`](subs/by-country/MX.txt) |
| 🇷🇴 Romania | 1 | 7.2 Mbps | 5246 ms | 0% | [`RO.txt`](subs/by-country/RO.txt) |
| 🇲🇾 Malaysia | 1 | 4.0 Mbps | 947 ms | 0% | [`MY.txt`](subs/by-country/MY.txt) |
| 🇹🇭 Thailand | 1 | 2.6 Mbps | 1408 ms | 0% | [`TH.txt`](subs/by-country/TH.txt) |
| 🇵🇪 PE | 1 | 2.1 Mbps | 1951 ms | 0% | [`PE.txt`](subs/by-country/PE.txt) |
| 🇦🇱 AL | 1 | 1.7 Mbps | 1123 ms | 0% | [`AL.txt`](subs/by-country/AL.txt) |
| 🇬🇷 Greece | 1 | - | 1152 ms | 0% | [`GR.txt`](subs/by-country/GR.txt) |
| 🇸🇨 SC | 1 | - | 4555 ms | 0% | [`SC.txt`](subs/by-country/SC.txt) |

A `??` exit means the geo lookup could not resolve the exit IP. Base64 variants of every country file sit next to them as `<CC>.base64.txt`.

## Protocol distribution

| protocol | tested | alive | working | alive rate |
|----------|-------:|------:|--------:|-----------:|
| `vless` | 2441 | 454 | 429 | 19% |
| `ss` | 705 | 309 | 298 | 44% |
| `vmess` | 1214 | 170 | 165 | 14% |
| `hysteria2` | 86 | 60 | 60 | 70% |
| `trojan` | 67 | 5 | 5 | 7% |
| `socks` | 2 | 2 | 2 | 100% |
| `http` | 2 | 0 | 0 | 0% |

Per-protocol working lists: [`subs/by-proto/`](subs/by-proto/) (one `vless.txt`, `vmess.txt`, ... per protocol, plus `.base64.txt` variants).

## Engine breakdown

Which core verified each working proxy. The engine fallback means a proxy that failed on its primary core got a second chance on the other one.

| engine | working | note |
|--------|--------:|------|
| Xray-core | 774 | [`allxray.txt`](subs/by-engine/allxray.txt) |
| sing-box | 183 | [`allsingbox.txt`](subs/by-engine/allsingbox.txt) |
| direct (curl) | 2 | plain http/socks, [`alldirect.txt`](subs/by-engine/alldirect.txt) |

## Speed & latency profile

| speed tier | proxies |
|-----------|--------:|
| >= 5 Mbps | 392 |
| 1 - 5 Mbps | 242 |
| 0.25 - 1 Mbps | 74 |
| < 0.25 Mbps | 0 |
| unmeasured | 251 |

Latency (phase-1 HTTPS round trip): median **851 ms**, p90 **5710 ms**. 41 proxies passed connectivity but failed egress verification (leaked the runner IP or broke on the exit check) and are excluded.

## Source health

105 active, 149 auto-retired (10 fetch failures / 10 all-dead runs / 10 days without anything new). Best contributors this run:

| source | kind | tested | alive | new this run |
|--------|------|-------:|------:|-------------:|
| `EV` | url | 1020 | 799 | 23 |
| `NK` | url | 925 | 555 | 3053 |
| `SK` | url | 888 | 520 | 0 |
| `EV-VL` | url | 508 | 358 | 2672 |
| `RD-SS` | url | 634 | 287 | 348 |
| `EV-SS` | url | 316 | 281 | 227 |
| `HP` | url | 341 | 262 | 20 |
| `AG-PL` | url | 498 | 261 | 1222 |
| `F0` | url | 275 | 252 | 2 |
| `Ni` | url | 339 | 241 | 45 |
| `ET` | url | 355 | 233 | 1508 |
| `AN` | url | 215 | 203 | 9 |
| `HC` | url | 1052 | 153 | 450 |
| `EV-VM` | url | 177 | 147 | 629 |
| `RD-VM` | url | 538 | 129 | 4380 |
| `RD-VL` | url | 1788 | 129 | 3071 |
| `ST-VL` | url | 1730 | 106 | 962 |
| `ST-VM` | url | 536 | 106 | 78 |
| `LA` | url | 788 | 92 | 14356 |
| `ST-SS` | url | 399 | 73 | 275 |

## History

working per run (last 30): ███████████▇▇█▇██████▇▇█████▇▇

| date (UTC) | tested | alive | working | avg ↓ | max ↓ | avg ↑ | clean |
|------------|-------:|------:|--------:|----:|----:|----:|------:|
| 2026-12-12 19:04 | 4517 | 1000 | 959 | 8.5M | 68.4M | 6.1M | 202 |
| 2026-12-11 20:23 | 4522 | 1006 | 975 | 8.3M | 86.1M | 6.3M | 206 |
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

## Subscription files

Everything under [`subs/`](subs/) is regenerated every run. Plain lists are one proxy URI per line; `.base64.txt` variants are the same list base64-encoded for clients that need the classic sub format.

| file | contents | direct subscription URL |
|------|----------|--------------------------|
| [`all.txt`](subs/all.txt) | ALL working proxies, ranked by speed (959) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.txt` |
| [`all.base64.txt`](subs/all.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.base64.txt` |
| [`top150.txt`](subs/top150.txt) | top 150 ranked (150) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.txt` |
| [`top150.base64.txt`](subs/top150.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.base64.txt` |
| [`by-proto/`](subs/by-proto/) | one list per protocol (6 protocols) | ...`/subs/by-proto/<proto>.txt` |
| [`by-engine/allxray.txt`](subs/by-engine/allxray.txt) | verified on Xray (774) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allxray.txt` |
| [`by-engine/allsingbox.txt`](subs/by-engine/allsingbox.txt) | verified on sing-box (183) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allsingbox.txt` |
| [`by-country/`](subs/by-country/) | one list per exit country (42 countries, e.g. [`US.txt`](subs/by-country/US.txt), [`DE.txt`](subs/by-country/DE.txt)) | ...`/subs/by-country/<CC>.txt` |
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

The typical aggregator relists whatever it scraped, so 80-95% of entries are dead within hours — this run found **78% unreachable** and **79% unusable** overall. Only tunnels that completed a real HTTPS handshake, returned a verifiable foreign exit IP, and moved a 1 MB download **and** a 512 KB upload through the tunnel are counted as working here.

## Disclaimers

- Free proxies are **public and untrusted**. Anything you send through them can be observed or modified by their operators. Never use them for authentication, payments, or anything sensitive.
- All configs are collected from publicly posted sources (GitHub subscriptions and public Telegram channels); no credentials are guessed or brute-forced. Removal requests: open an issue.
- Availability is transient: the working list is re-verified daily, and past performance never guarantees future availability.

