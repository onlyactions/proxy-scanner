# Free Proxy Scanner

> **Really tested** free proxy aggregator. Every proxy below was fetched from public sources, tunneled through with Xray/sing-box, and verified to actually change your egress IP. No CSV-validation theater, no blind relisting.

![working](badges/working.json) ![alive](badges/alive.json) ![speed](badges/speed.json) ![up-speed](badges/up-speed.json) ![max-speed](badges/max-speed.json) ![clean](badges/clean.json) ![countries](badges/countries.json) ![sources](badges/sources.json) ![updated](badges/updated.json)

## What this is

A GitHub Actions pipeline (runs daily) that fetches free proxy configs from **173 URL subscriptions** and **81 Telegram channels**, parses 9 protocols (vless / vmess / trojan / ss / hysteria2 / hysteria / tuic / socks / http), deduplicates them, and **actually connects through every single one** to separate working proxies from dead ones.

Latest run: **2026-12-06 12:03:53 UTC** — 124779 unique proxies collected from 100/100 URL sources and 8/8 Telegram channels; **4523** endpoints really tested, **1130** reachable, **1068** verified working (egress IP confirmed changed) across **45 exit countries** — **168** of them on unflagged ('clean') exit IPs and **281** on residential IPs.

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

All 1068 working proxies are published in [`subs/all.txt`](subs/all.txt); this table shows the top 25. The `name` column is exactly what your client will show (see [How to read a proxy name](#how-to-read-a-proxy-name)).

| # | name | proto | entry server | latency | engine |
|---|------|-------|--------------|---------|--------|
| 1 | #1 🇺🇸 US | UpCloud U AS25697 | ↓54.6 ↑10.5Mbps | 209.50.50.174 | DC·Flag | `vless` | `209.50.50.174:443` | 172 ms | xray |
| 2 | #2 🇺🇸 US | GTHost AS63023 | ↓46.6 ↑15.2Mbps | 38.64.138.187 | RES·Flag | `vmess` | `38.64.138.187:1270` | 57 ms | xray |
| 3 | #3 🇺🇸 US | GTHost AS63023 | ↓40.1 ↑13.8Mbps | 38.64.138.135 | RES·Flag | `vmess` | `38.64.138.135:1270` | 117 ms | xray |
| 4 | #4 🇺🇸 US | GTHost AS63023 | ↓37.2 ↑15.0Mbps | 38.128.66.241 | DC·Flag | `vmess` | `38.128.66.241:1270` | 65 ms | xray |
| 5 | #5 🇺🇸 US | GTHost AS63023 | ↓36.3 ↑16.5Mbps | 162.251.60.97 | DC·Flag | `vmess` | `162.251.60.97:1270` | 61 ms | xray |
| 6 | #6 🇺🇸 US | Newserverlife AS49791 | ↓31.4 ↑?Mbps | 38.107.232.36 | DC·Flag | `vless` | `38.107.232.36:80` | 104 ms | singbox |
| 7 | #7 🇺🇸 US | GTHost AS63023 | ↓30.5 ↑34.3Mbps | 38.128.66.212 | DC·Flag | `vmess` | `38.128.66.212:1270` | 125 ms | xray |
| 8 | #8 🇺🇸 US | IONOS SE AS8560 | ↓30.4 ↑?Mbps | 69.48.201.136 | DC·Flag | `vless` | `69.48.201.136:30016` | 138 ms | singbox |
| 9 | #9 🇺🇸 US | Psychz Networks AS40676 | ↓28.2 ↑20.3Mbps | 199.71.214.201 | DC·Flag | `ss` | `108.181.88.2:443` | 75 ms | xray |
| 10 | #10 🇺🇸 US | GTHost AS63023 | ↓27.9 ↑12.5Mbps | 67.220.95.49 | DC·Flag | `vmess` | `67.220.95.49:1270` | 119 ms | xray |
| 11 | #11 🇺🇸 US | GTHost AS63023 | ↓27.3 ↑29.0Mbps | 67.220.73.178 | DC·Flag | `ss` | `67.220.73.178:19999` | 185 ms | xray |
| 12 | #12 🇺🇸 US | GTHost AS63023 | ↓27.1 ↑14.6Mbps | 216.106.178.169 | RES·Flag | `ss` | `216.106.178.169:19999` | 43 ms | xray |
| 13 | #13 🇨🇦 CA | GLOBALTELEHOST AS62563 | ↓27.0 ↑12.9Mbps | 134.195.198.212 | DC·Flag | `ss` | `134.195.198.163:443` | 153 ms | xray |
| 14 | #14 🇺🇸 US | Ilia Baikov AS41745 | ↓26.5 ↑0.8Mbps | 45.138.100.248 | RES·Flag | `vless` | `45.138.100.248:10443` | 131 ms | singbox |
| 15 | #15 🇺🇸 US | GTHost AS63023 | ↓26.2 ↑26.5Mbps | 38.128.66.249 | DC·Flag | `vmess` | `38.128.66.249:1270` | 125 ms | xray |
| 16 | #16 🇺🇸 US | GTHost AS63023 | ↓26.2 ↑14.3Mbps | 162.251.61.46 | DC·Flag | `vmess` | `162.251.61.46:1270` | 105 ms | xray |
| 17 | #17 🇺🇸 US | GTHost AS63023 | ↓25.6 ↑16.5Mbps | 38.128.66.32 | DC·Flag | `ss` | `38.128.66.32:19999` | 89 ms | xray |
| 18 | #18 🇺🇸 US | Ilia Baikov AS41745 | ↓25.5 ↑14.5Mbps | 185.95.231.156 | RES·Flag | `vless` | `185.95.231.156:443` | 226 ms | xray |
| 19 | #19 🇺🇸 US | GTHost AS63023 | ↓25.3 ↑12.8Mbps | 45.86.51.144 | DC·Flag | `ss` | `45.86.51.18:19999` | 162 ms | xray |
| 20 | #20 🇺🇸 US | Unredacted AS401401 | ↓25.2 ↑19.1Mbps | 23.191.200.205 | DC·Flag | `vless` | `piracy-android.video-streams.org:443` | 249 ms | xray |
| 21 | #21 🇨🇦 CA | GLOBALTELEHOST AS62563 | ↓24.8 ↑15.2Mbps | 134.195.196.211 | ? | `vmess` | `134.195.196.211:18000` | 122 ms | singbox |
| 22 | #22 🇺🇸 US | DigitalOcean AS14061 | ↓24.5 ↑12.1Mbps | 138.197.89.234 | DC·Flag | `ss` | `138.197.89.234:28960` | 121 ms | xray |
| 23 | #23 🇺🇸 US | GTHost AS63023 | ↓24.3 ↑12.1Mbps | 38.121.43.18 | RES·Flag | `ss` | `38.121.43.18:19999` | 103 ms | xray |
| 24 | #24 🇺🇸 US | OVH AS16276 | ↓24.2 ↑16.2Mbps | 40.160.86.43 | DC·Flag | `ss` | `40.160.86.43:8388` | 123 ms | xray |
| 25 | #25 🇺🇸 US | GTHost AS63023 | ↓24.2 ↑12.7Mbps | 172.111.38.246 | DC·Flag | `vmess` | `172.111.38.246:1270` | 141 ms | xray |

## Exit locations — which countries work

Every working proxy, grouped by the country of its **verified exit IP** (phase 2), with a dedicated subscription file per country. Currently 45 countries have at least one working exit.

| country | working | avg speed | best latency | share | list |
|---------|--------:|----------:|-------------:|------:|------|
| 🇺🇸 United States | 248 | 15.9 Mbps | 43 ms | 23% | [`US.txt`](subs/by-country/US.txt) |
| 🇯🇵 Japan | 157 | 3.9 Mbps | 411 ms | 15% | [`JP.txt`](subs/by-country/JP.txt) |
| 🇳🇱 Netherlands | 146 | 4.8 Mbps | 337 ms | 14% | [`NL.txt`](subs/by-country/NL.txt) |
| 🇩🇪 Germany | 138 | 4.3 Mbps | 350 ms | 13% | [`DE.txt`](subs/by-country/DE.txt) |
| 🇫🇷 France | 44 | 5.5 Mbps | 372 ms | 4% | [`FR.txt`](subs/by-country/FR.txt) |
| 🇬🇧 United Kingdom | 41 | 5.2 Mbps | 332 ms | 4% | [`GB.txt`](subs/by-country/GB.txt) |
| 🇸🇬 Singapore | 35 | 3.1 Mbps | 591 ms | 3% | [`SG.txt`](subs/by-country/SG.txt) |
| 🇨🇦 Canada | 32 | 9.1 Mbps | 101 ms | 3% | [`CA.txt`](subs/by-country/CA.txt) |
| 🇱🇰 LK | 24 | 2.9 Mbps | 906 ms | 2% | [`LK.txt`](subs/by-country/LK.txt) |
| 🇸🇪 Sweden | 21 | 4.7 Mbps | 411 ms | 2% | [`SE.txt`](subs/by-country/SE.txt) |
| 🇫🇮 Finland | 20 | 4.0 Mbps | 598 ms | 2% | [`FI.txt`](subs/by-country/FI.txt) |
| 🇨🇭 Switzerland | 18 | 5.5 Mbps | 405 ms | 2% | [`CH.txt`](subs/by-country/CH.txt) |
| 🇭🇰 Hong Kong | 18 | 3.3 Mbps | 643 ms | 2% | [`HK.txt`](subs/by-country/HK.txt) |
| 🇮🇹 Italy | 16 | 5.5 Mbps | 432 ms | 1% | [`IT.txt`](subs/by-country/IT.txt) |
| 🇵🇱 Poland | 14 | 4.2 Mbps | 535 ms | 1% | [`PL.txt`](subs/by-country/PL.txt) |
| 🇪🇸 Spain | 11 | 3.6 Mbps | 565 ms | 1% | [`ES.txt`](subs/by-country/ES.txt) |
| 🇰🇷 South Korea | 8 | 3.6 Mbps | 717 ms | 1% | [`KR.txt`](subs/by-country/KR.txt) |
| 🇮🇳 India | 8 | 2.8 Mbps | 973 ms | 1% | [`IN.txt`](subs/by-country/IN.txt) |
| 🇧🇾 BY | 7 | 3.5 Mbps | 1657 ms | 1% | [`BY.txt`](subs/by-country/BY.txt) |
| 🇦🇪 UAE | 6 | 3.3 Mbps | 586 ms | 1% | [`AE.txt`](subs/by-country/AE.txt) |
| 🇦🇹 Austria | 4 | 5.3 Mbps | 415 ms | 0% | [`AT.txt`](subs/by-country/AT.txt) |
| 🇧🇷 Brazil | 4 | 6.0 Mbps | 615 ms | 0% | [`BR.txt`](subs/by-country/BR.txt) |
| 🇱🇹 Lithuania | 4 | 3.3 Mbps | 675 ms | 0% | [`LT.txt`](subs/by-country/LT.txt) |
| 🇱🇻 Latvia | 4 | 3.4 Mbps | 1091 ms | 0% | [`LV.txt`](subs/by-country/LV.txt) |
| 🇰🇿 Kazakhstan | 4 | 2.1 Mbps | 1168 ms | 0% | [`KZ.txt`](subs/by-country/KZ.txt) |
| 🇻🇳 Vietnam | 4 | 1.9 Mbps | 1145 ms | 0% | [`VN.txt`](subs/by-country/VN.txt) |
| 🇧🇬 Bulgaria | 3 | 5.5 Mbps | 692 ms | 0% | [`BG.txt`](subs/by-country/BG.txt) |
| 🇦🇺 Australia | 3 | 4.8 Mbps | 803 ms | 0% | [`AU.txt`](subs/by-country/AU.txt) |
| 🇪🇪 Estonia | 3 | 3.8 Mbps | 633 ms | 0% | [`EE.txt`](subs/by-country/EE.txt) |
| 🇨🇳 China | 3 | 1.6 Mbps | 770 ms | 0% | [`CN.txt`](subs/by-country/CN.txt) |
| 🇷🇴 Romania | 2 | 3.4 Mbps | 2241 ms | 0% | [`RO.txt`](subs/by-country/RO.txt) |
| 🇮🇱 Israel | 2 | 4.1 Mbps | 721 ms | 0% | [`IL.txt`](subs/by-country/IL.txt) |
| 🇿🇦 South Africa | 2 | 3.6 Mbps | 883 ms | 0% | [`ZA.txt`](subs/by-country/ZA.txt) |
| 🇹🇼 Taiwan | 2 | 3.7 Mbps | 702 ms | 0% | [`TW.txt`](subs/by-country/TW.txt) |
| 🇲🇾 Malaysia | 2 | - | 912 ms | 0% | [`MY.txt`](subs/by-country/MY.txt) |
| 🇳🇴 Norway | 1 | 7.4 Mbps | 583 ms | 0% | [`NO.txt`](subs/by-country/NO.txt) |
| 🇩🇰 Denmark | 1 | 6.6 Mbps | 527 ms | 0% | [`DK.txt`](subs/by-country/DK.txt) |
| 🇱🇾 LY | 1 | 5.3 Mbps | 671 ms | 0% | [`LY.txt`](subs/by-country/LY.txt) |
| 🇨🇱 Chile | 1 | 5.2 Mbps | 863 ms | 0% | [`CL.txt`](subs/by-country/CL.txt) |
| 🇲🇽 Mexico | 1 | 4.9 Mbps | 272 ms | 0% | [`MX.txt`](subs/by-country/MX.txt) |
| 🇷🇺 Russia | 1 | 4.1 Mbps | 3685 ms | 0% | [`RU.txt`](subs/by-country/RU.txt) |
| 🇹🇷 Turkey | 1 | 4.0 Mbps | 747 ms | 0% | [`TR.txt`](subs/by-country/TR.txt) |
| 🇵🇭 Philippines | 1 | 3.6 Mbps | 1082 ms | 0% | [`PH.txt`](subs/by-country/PH.txt) |
| 🇨🇿 Czechia | 1 | 2.9 Mbps | 5333 ms | 0% | [`CZ.txt`](subs/by-country/CZ.txt) |
| 🇦🇱 AL | 1 | - | 5795 ms | 0% | [`AL.txt`](subs/by-country/AL.txt) |

A `??` exit means the geo lookup could not resolve the exit IP. Base64 variants of every country file sit next to them as `<CC>.base64.txt`.

## Protocol distribution

| protocol | tested | alive | working | alive rate |
|----------|-------:|------:|--------:|-----------:|
| `vless` | 2688 | 547 | 505 | 20% |
| `ss` | 622 | 355 | 345 | 57% |
| `vmess` | 1040 | 160 | 150 | 15% |
| `hysteria2` | 89 | 55 | 55 | 62% |
| `trojan` | 80 | 11 | 11 | 14% |
| `socks` | 2 | 2 | 2 | 100% |
| `http` | 2 | 0 | 0 | 0% |

Per-protocol working lists: [`subs/by-proto/`](subs/by-proto/) (one `vless.txt`, `vmess.txt`, ... per protocol, plus `.base64.txt` variants).

## Engine breakdown

Which core verified each working proxy. The engine fallback means a proxy that failed on its primary core got a second chance on the other one.

| engine | working | note |
|--------|--------:|------|
| Xray-core | 876 | [`allxray.txt`](subs/by-engine/allxray.txt) |
| sing-box | 190 | [`allsingbox.txt`](subs/by-engine/allsingbox.txt) |
| direct (curl) | 2 | plain http/socks, [`alldirect.txt`](subs/by-engine/alldirect.txt) |

## Speed & latency profile

| speed tier | proxies |
|-----------|--------:|
| >= 5 Mbps | 446 |
| 1 - 5 Mbps | 290 |
| 0.25 - 1 Mbps | 65 |
| < 0.25 Mbps | 0 |
| unmeasured | 267 |

Latency (phase-1 HTTPS round trip): median **754 ms**, p90 **4726 ms**. 62 proxies passed connectivity but failed egress verification (leaked the runner IP or broke on the exit check) and are excluded.

## Source health

108 active, 146 auto-retired (10 fetch failures / 10 all-dead runs / 10 days without anything new). Best contributors this run:

| source | kind | tested | alive | new this run |
|--------|------|-------:|------:|-------------:|
| `EV` | url | 1030 | 857 | 33 |
| `SK` | url | 886 | 534 | 3548 |
| `NK` | url | 822 | 478 | 0 |
| `EV-VL` | url | 528 | 409 | 3745 |
| `Ni` | url | 513 | 383 | 12 |
| `HP` | url | 459 | 376 | 32 |
| `RD-SS` | url | 548 | 318 | 597 |
| `EV-SS` | url | 335 | 307 | 43 |
| `F0` | url | 323 | 304 | 9 |
| `AG-PL` | url | 515 | 301 | 1563 |
| `ET` | url | 289 | 243 | 1478 |
| `HC` | url | 1220 | 218 | 215 |
| `AN` | url | 207 | 191 | 7 |
| `RD-VL` | url | 2142 | 176 | 2980 |
| `ST-VL` | url | 2123 | 159 | 432 |
| `IG` | url | 190 | 133 | 377 |
| `EV-VM` | url | 153 | 131 | 793 |
| `LA` | url | 768 | 124 | 15122 |
| `RD-VM` | url | 574 | 102 | 4226 |
| `SB` | url | 1916 | 95 | 146 |

## History

working per run (last 30): █▆▆▇█████████████▇▇█▇██████▇▇█

| date (UTC) | tested | alive | working | avg ↓ | max ↓ | avg ↑ | clean |
|------------|-------:|------:|--------:|----:|----:|----:|------:|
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
| 2026-11-21 03:33 | 4514 | 1155 | 1120 | 11.2M | 128.3M | - | - |

## Subscription files

Everything under [`subs/`](subs/) is regenerated every run. Plain lists are one proxy URI per line; `.base64.txt` variants are the same list base64-encoded for clients that need the classic sub format.

| file | contents | direct subscription URL |
|------|----------|--------------------------|
| [`all.txt`](subs/all.txt) | ALL working proxies, ranked by speed (1068) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.txt` |
| [`all.base64.txt`](subs/all.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.base64.txt` |
| [`top150.txt`](subs/top150.txt) | top 150 ranked (150) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.txt` |
| [`top150.base64.txt`](subs/top150.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.base64.txt` |
| [`by-proto/`](subs/by-proto/) | one list per protocol (6 protocols) | ...`/subs/by-proto/<proto>.txt` |
| [`by-engine/allxray.txt`](subs/by-engine/allxray.txt) | verified on Xray (876) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allxray.txt` |
| [`by-engine/allsingbox.txt`](subs/by-engine/allsingbox.txt) | verified on sing-box (190) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allsingbox.txt` |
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

