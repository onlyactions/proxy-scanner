# Free Proxy Scanner

> **Really tested** free proxy aggregator. Every proxy below was fetched from public sources, tunneled through with Xray/sing-box, and verified to actually change your egress IP. No CSV-validation theater, no blind relisting.

![working](badges/working.json) ![alive](badges/alive.json) ![speed](badges/speed.json) ![up-speed](badges/up-speed.json) ![max-speed](badges/max-speed.json) ![clean](badges/clean.json) ![countries](badges/countries.json) ![sources](badges/sources.json) ![updated](badges/updated.json)

## What this is

A GitHub Actions pipeline (runs daily) that fetches free proxy configs from **173 URL subscriptions** and **81 Telegram channels**, parses 9 protocols (vless / vmess / trojan / ss / hysteria2 / hysteria / tuic / socks / http), deduplicates them, and **actually connects through every single one** to separate working proxies from dead ones.

Latest run: **2026-12-04 04:27:42 UTC** — 126361 unique proxies collected from 100/100 URL sources and 8/8 Telegram channels; **4523** endpoints really tested, **1050** reachable, **1017** verified working (egress IP confirmed changed) across **44 exit countries** — **97** of them on unflagged ('clean') exit IPs and **288** on residential IPs.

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

All 1017 working proxies are published in [`subs/all.txt`](subs/all.txt); this table shows the top 25. The `name` column is exactly what your client will show (see [How to read a proxy name](#how-to-read-a-proxy-name)).

| # | name | proto | entry server | latency | engine |
|---|------|-------|--------------|---------|--------|
| 1 | #1 🇺🇸 US | GTHost AS63023 | ↓30.1 ↑6.5Mbps | 38.128.66.32 | DC·Flag | `ss` | `38.128.66.32:19999` | 183 ms | xray |
| 2 | #2 🇺🇸 US | Multacom AS35916 | ↓29.6 ↑7.1Mbps | 148.135.86.162 | RES·Flag | `vless` | `148.135.86.162:10000` | 640 ms | xray |
| 3 | #3 🇺🇸 US | GTHost AS63023 | ↓28.7 ↑17.5Mbps | 38.64.138.135 | RES·Flag | `ss` | `38.64.138.135:19999` | 91 ms | xray |
| 4 | #4 🇺🇸 US | GTHost AS63023 | ↓28.6 ↑15.4Mbps | 216.106.178.169 | RES·Flag | `ss` | `216.106.178.169:19999` | 144 ms | xray |
| 5 | #5 🇺🇸 US | GTHost AS63023 | ↓28.5 ↑8.8Mbps | 38.128.66.249 | DC·Flag | `vmess` | `38.128.66.249:1270` | 312 ms | xray |
| 6 | #6 🇺🇸 US | GTHost AS63023 | ↓28.3 ↑13.5Mbps | 38.64.138.135 | RES·Flag | `vmess` | `38.64.138.135:1270` | 133 ms | xray |
| 7 | #7 🇺🇸 US | GTHost AS63023 | ↓26.7 ↑16.4Mbps | 67.220.73.178 | DC·Flag | `ss` | `67.220.73.178:19999` | 107 ms | xray |
| 8 | #8 🇺🇸 US | Alibaba Cloud AS45102 | ↓26.7 ↑23.1Mbps | 47.89.232.46 | DC·Flag | `hysteria2` | `47.89.232.46:8443` | 213 ms | singbox |
| 9 | #9 🇺🇸 US | GTHost AS63023 | ↓26.6 ↑15.3Mbps | 38.64.138.187 | RES·Flag | `vmess` | `38.64.138.187:1270` | 113 ms | xray |
| 10 | #10 🇺🇸 US | GTHost AS63023 | ↓26.5 ↑20.8Mbps | 67.220.73.167 | DC·Flag | `ss` | `67.220.73.247:443` | 130 ms | xray |
| 11 | #11 🇺🇸 US | GTHost AS63023 | ↓25.7 ↑14.9Mbps | 38.128.66.241 | DC·Flag | `vmess` | `38.128.66.241:1270` | 117 ms | xray |
| 12 | #12 🇺🇸 US | GTHost AS63023 | ↓25.4 ↑16.0Mbps | 38.128.66.212 | DC·Flag | `vmess` | `38.128.66.212:1270` | 116 ms | xray |
| 13 | #13 🇺🇸 US | DigitalOcean AS14061 | ↓25.2 ↑15.8Mbps | 137.184.89.151 | DC·Flag | `ss` | `137.184.89.151:19999` | 97 ms | xray |
| 14 | #14 🇺🇸 US | HostPapa AS36352 | ↓25.1 ↑15.2Mbps | 107.150.19.24 | DC·Flag | `vmess` | `107.150.19.24:54321` | 178 ms | xray |
| 15 | #15 🇺🇸 US | GTHost AS63023 | ↓24.9 ↑7.5Mbps | 162.251.61.46 | DC·Flag | `vmess` | `162.251.61.46:1270` | 134 ms | xray |
| 16 | #16 🇺🇸 US | OVH AS16276 | ↓24.5 ↑12.4Mbps | 15.204.97.216 | DC·Flag | `vless` | `15.204.97.216:23576` | 195 ms | xray |
| 17 | #17 🇺🇸 US | OVH AS16276 | ↓24.3 ↑14.1Mbps | 15.204.97.219 | DC·Flag | `vless` | `15.204.97.219:23576` | 178 ms | xray |
| 18 | #18 🇺🇸 US | Contabo AS40021 | ↓22.9 ↑13.7Mbps | 207.244.243.12 | DC·Flag | `vless` | `207.244.243.12:443` | 181 ms | xray |
| 19 | #19 🇺🇸 US | HostPapa AS36352 | ↓22.2 ↑9.8Mbps | 172.245.106.236 | DC·Clean | `vmess` | `172.245.106.236:52080` | 273 ms | xray |
| 20 | #20 🇺🇸 US | GTHost AS63023 | ↓22.0 ↑13.1Mbps | 95.215.201.143 | DC·Flag | `ss` | `95.215.201.18:19999` | 209 ms | xray |
| 21 | #21 🇺🇸 US | GTHost AS63023 | ↓21.6 ↑10.7Mbps | 23.150.152.38 | RES·Flag | `ss` | `23.150.152.38:19999` | 169 ms | xray |
| 22 | #22 🇺🇸 US | Amazon.com AS16509 | ↓21.5 ↑14.4Mbps | 18.144.176.31 | DC·Flag | `vless` | `18.144.176.31:443` | 148 ms | xray |
| 23 | #23 🇺🇸 US | GTHost AS63023 | ↓21.0 ↑2.3Mbps | 169.197.141.33 | DC·Flag | `vmess` | `192.9.250.241:443` | 224 ms | xray |
| 24 | #24 🇺🇸 US | GSL Networks AS137409 | ↓20.9 ↑11.8Mbps | 173.244.56.9 | DC·Flag | `ss` | `173.244.56.9:443` | 169 ms | xray |
| 25 | #25 🇺🇸 US | GTHost AS63023 | ↓20.8 ↑14.6Mbps | 162.251.60.97 | DC·Flag | `vmess` | `162.251.60.97:1270` | 197 ms | xray |

## Exit locations — which countries work

Every working proxy, grouped by the country of its **verified exit IP** (phase 2), with a dedicated subscription file per country. Currently 44 countries have at least one working exit.

| country | working | avg speed | best latency | share | list |
|---------|--------:|----------:|-------------:|------:|------|
| 🇺🇸 United States | 261 | 13.2 Mbps | 91 ms | 26% | [`US.txt`](subs/by-country/US.txt) |
| 🇯🇵 Japan | 170 | 3.5 Mbps | 372 ms | 17% | [`JP.txt`](subs/by-country/JP.txt) |
| 🇳🇱 Netherlands | 135 | 4.7 Mbps | 365 ms | 13% | [`NL.txt`](subs/by-country/NL.txt) |
| 🇩🇪 Germany | 117 | 4.6 Mbps | 303 ms | 12% | [`DE.txt`](subs/by-country/DE.txt) |
| 🇬🇧 United Kingdom | 43 | 4.6 Mbps | 370 ms | 4% | [`GB.txt`](subs/by-country/GB.txt) |
| 🇫🇷 France | 39 | 5.5 Mbps | 390 ms | 4% | [`FR.txt`](subs/by-country/FR.txt) |
| 🇸🇬 Singapore | 31 | 3.7 Mbps | 554 ms | 3% | [`SG.txt`](subs/by-country/SG.txt) |
| 🇨🇦 Canada | 29 | 7.0 Mbps | 157 ms | 3% | [`CA.txt`](subs/by-country/CA.txt) |
| 🇫🇮 Finland | 21 | 5.4 Mbps | 452 ms | 2% | [`FI.txt`](subs/by-country/FI.txt) |
| 🇭🇰 Hong Kong | 19 | 3.0 Mbps | 565 ms | 2% | [`HK.txt`](subs/by-country/HK.txt) |
| 🇸🇪 Sweden | 15 | 5.3 Mbps | 494 ms | 1% | [`SE.txt`](subs/by-country/SE.txt) |
| 🇨🇭 Switzerland | 14 | 5.3 Mbps | 442 ms | 1% | [`CH.txt`](subs/by-country/CH.txt) |
| 🇮🇹 Italy | 14 | 5.9 Mbps | 451 ms | 1% | [`IT.txt`](subs/by-country/IT.txt) |
| 🇰🇷 South Korea | 11 | 5.1 Mbps | 552 ms | 1% | [`KR.txt`](subs/by-country/KR.txt) |
| 🇵🇱 Poland | 10 | 4.4 Mbps | 575 ms | 1% | [`PL.txt`](subs/by-country/PL.txt) |
| 🇱🇰 LK | 9 | 3.2 Mbps | 993 ms | 1% | [`LK.txt`](subs/by-country/LK.txt) |
| 🇪🇸 Spain | 8 | 5.4 Mbps | 615 ms | 1% | [`ES.txt`](subs/by-country/ES.txt) |
| 🇷🇺 Russia | 8 | 3.4 Mbps | 778 ms | 1% | [`RU.txt`](subs/by-country/RU.txt) |
| 🇧🇾 BY | 7 | 4.0 Mbps | 1206 ms | 1% | [`BY.txt`](subs/by-country/BY.txt) |
| 🇮🇳 India | 7 | 1.5 Mbps | 997 ms | 1% | [`IN.txt`](subs/by-country/IN.txt) |
| 🇰🇿 Kazakhstan | 5 | 2.7 Mbps | 1168 ms | 0% | [`KZ.txt`](subs/by-country/KZ.txt) |
| 🇦🇹 Austria | 4 | 6.2 Mbps | 454 ms | 0% | [`AT.txt`](subs/by-country/AT.txt) |
| 🇧🇷 Brazil | 4 | 5.4 Mbps | 686 ms | 0% | [`BR.txt`](subs/by-country/BR.txt) |
| 🇻🇳 Vietnam | 4 | 1.6 Mbps | 1045 ms | 0% | [`VN.txt`](subs/by-country/VN.txt) |
| 🇦🇺 Australia | 3 | 5.0 Mbps | 744 ms | 0% | [`AU.txt`](subs/by-country/AU.txt) |
| 🇹🇼 Taiwan | 3 | 4.0 Mbps | 627 ms | 0% | [`TW.txt`](subs/by-country/TW.txt) |
| 🇦🇪 UAE | 3 | 2.4 Mbps | 997 ms | 0% | [`AE.txt`](subs/by-country/AE.txt) |
| 🇨🇿 Czechia | 2 | 5.4 Mbps | 759 ms | 0% | [`CZ.txt`](subs/by-country/CZ.txt) |
| 🇪🇪 Estonia | 2 | 5.8 Mbps | 604 ms | 0% | [`EE.txt`](subs/by-country/EE.txt) |
| 🇷🇴 Romania | 2 | 3.2 Mbps | 710 ms | 0% | [`RO.txt`](subs/by-country/RO.txt) |
| 🇿🇦 South Africa | 2 | 3.6 Mbps | 927 ms | 0% | [`ZA.txt`](subs/by-country/ZA.txt) |
| 🇹🇷 Turkey | 2 | 2.0 Mbps | 747 ms | 0% | [`TR.txt`](subs/by-country/TR.txt) |
| 🇲🇾 Malaysia | 2 | - | 605 ms | 0% | [`MY.txt`](subs/by-country/MY.txt) |
| 🇲🇽 Mexico | 1 | 13.6 Mbps | 377 ms | 0% | [`MX.txt`](subs/by-country/MX.txt) |
| 🇨🇴 Colombia | 1 | 8.4 Mbps | 435 ms | 0% | [`CO.txt`](subs/by-country/CO.txt) |
| 🇱🇻 Latvia | 1 | 5.7 Mbps | 664 ms | 0% | [`LV.txt`](subs/by-country/LV.txt) |
| 🇨🇱 Chile | 1 | 5.7 Mbps | 794 ms | 0% | [`CL.txt`](subs/by-country/CL.txt) |
| 🇧🇬 Bulgaria | 1 | 5.1 Mbps | 761 ms | 0% | [`BG.txt`](subs/by-country/BG.txt) |
| 🇪🇬 Egypt | 1 | 4.7 Mbps | 807 ms | 0% | [`EG.txt`](subs/by-country/EG.txt) |
| 🇮🇱 Israel | 1 | 4.7 Mbps | 748 ms | 0% | [`IL.txt`](subs/by-country/IL.txt) |
| 🇬🇷 Greece | 1 | 4.6 Mbps | 730 ms | 0% | [`GR.txt`](subs/by-country/GR.txt) |
| 🇵🇭 Philippines | 1 | 3.8 Mbps | 973 ms | 0% | [`PH.txt`](subs/by-country/PH.txt) |
| 🇦🇱 AL | 1 | 1.4 Mbps | 2049 ms | 0% | [`AL.txt`](subs/by-country/AL.txt) |
| 🇨🇳 China | 1 | - | 1481 ms | 0% | [`CN.txt`](subs/by-country/CN.txt) |

A `??` exit means the geo lookup could not resolve the exit IP. Base64 variants of every country file sit next to them as `<CC>.base64.txt`.

## Protocol distribution

| protocol | tested | alive | working | alive rate |
|----------|-------:|------:|--------:|-----------:|
| `vless` | 2544 | 473 | 451 | 19% |
| `ss` | 605 | 345 | 343 | 57% |
| `vmess` | 1132 | 172 | 167 | 15% |
| `hysteria2` | 145 | 53 | 49 | 37% |
| `trojan` | 92 | 6 | 6 | 7% |
| `socks` | 2 | 1 | 1 | 50% |
| `http` | 3 | 0 | 0 | 0% |

Per-protocol working lists: [`subs/by-proto/`](subs/by-proto/) (one `vless.txt`, `vmess.txt`, ... per protocol, plus `.base64.txt` variants).

## Engine breakdown

Which core verified each working proxy. The engine fallback means a proxy that failed on its primary core got a second chance on the other one.

| engine | working | note |
|--------|--------:|------|
| Xray-core | 886 | [`allxray.txt`](subs/by-engine/allxray.txt) |
| sing-box | 130 | [`allsingbox.txt`](subs/by-engine/allsingbox.txt) |
| direct (curl) | 1 | plain http/socks, [`alldirect.txt`](subs/by-engine/alldirect.txt) |

## Speed & latency profile

| speed tier | proxies |
|-----------|--------:|
| >= 5 Mbps | 452 |
| 1 - 5 Mbps | 273 |
| 0.25 - 1 Mbps | 65 |
| < 0.25 Mbps | 0 |
| unmeasured | 227 |

Latency (phase-1 HTTPS round trip): median **600 ms**, p90 **3248 ms**. 33 proxies passed connectivity but failed egress verification (leaked the runner IP or broke on the exit check) and are excluded.

## Source health

108 active, 146 auto-retired (10 fetch failures / 10 all-dead runs / 10 days without anything new). Best contributors this run:

| source | kind | tested | alive | new this run |
|--------|------|-------:|------:|-------------:|
| `EV` | url | 1016 | 793 | 3554 |
| `NK` | url | 964 | 610 | 3405 |
| `SK` | url | 819 | 467 | 0 |
| `Ni` | url | 541 | 402 | 22 |
| `EV-VL` | url | 540 | 366 | 0 |
| `HP` | url | 395 | 342 | 19 |
| `RD-SS` | url | 526 | 315 | 312 |
| `EV-SS` | url | 337 | 301 | 232 |
| `F0` | url | 320 | 292 | 1 |
| `AG-PL` | url | 422 | 234 | 1091 |
| `AN` | url | 286 | 233 | 2 |
| `HC` | url | 1058 | 154 | 283 |
| `RD-VL` | url | 1995 | 144 | 3464 |
| `ET` | url | 288 | 139 | 1932 |
| `RD-VM` | url | 551 | 124 | 4098 |
| `IG` | url | 202 | 124 | 399 |
| `EV-VM` | url | 135 | 123 | 620 |
| `LA` | url | 763 | 111 | 15493 |
| `ST-VL` | url | 1938 | 109 | 699 |
| `AZN` | url | 146 | 95 | 176 |

## History

working per run (last 30): ▆▆█▆▆▇█████████████▇▇█▇██████▇

| date (UTC) | tested | alive | working | avg ↓ | max ↓ | avg ↑ | clean |
|------------|-------:|------:|--------:|----:|----:|----:|------:|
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
| 2026-11-21 03:33 | 4514 | 1155 | 1120 | 11.2M | 128.3M | - | - |
| 2026-11-20 03:37 | 4517 | 1203 | 1171 | 8.6M | 61.0M | - | - |
| 2026-11-19 03:39 | 4520 | 1168 | 1134 | 10.2M | 73.9M | - | - |

## Subscription files

Everything under [`subs/`](subs/) is regenerated every run. Plain lists are one proxy URI per line; `.base64.txt` variants are the same list base64-encoded for clients that need the classic sub format.

| file | contents | direct subscription URL |
|------|----------|--------------------------|
| [`all.txt`](subs/all.txt) | ALL working proxies, ranked by speed (1017) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.txt` |
| [`all.base64.txt`](subs/all.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.base64.txt` |
| [`top150.txt`](subs/top150.txt) | top 150 ranked (150) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.txt` |
| [`top150.base64.txt`](subs/top150.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.base64.txt` |
| [`by-proto/`](subs/by-proto/) | one list per protocol (6 protocols) | ...`/subs/by-proto/<proto>.txt` |
| [`by-engine/allxray.txt`](subs/by-engine/allxray.txt) | verified on Xray (886) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allxray.txt` |
| [`by-engine/allsingbox.txt`](subs/by-engine/allsingbox.txt) | verified on sing-box (130) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allsingbox.txt` |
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

The typical aggregator relists whatever it scraped, so 80-95% of entries are dead within hours — this run found **77% unreachable** and **78% unusable** overall. Only tunnels that completed a real HTTPS handshake, returned a verifiable foreign exit IP, and moved a 1 MB download **and** a 512 KB upload through the tunnel are counted as working here.

## Disclaimers

- Free proxies are **public and untrusted**. Anything you send through them can be observed or modified by their operators. Never use them for authentication, payments, or anything sensitive.
- All configs are collected from publicly posted sources (GitHub subscriptions and public Telegram channels); no credentials are guessed or brute-forced. Removal requests: open an issue.
- Availability is transient: the working list is re-verified daily, and past performance never guarantees future availability.

