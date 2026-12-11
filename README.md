# Free Proxy Scanner

> **Really tested** free proxy aggregator. Every proxy below was fetched from public sources, tunneled through with Xray/sing-box, and verified to actually change your egress IP. No CSV-validation theater, no blind relisting.

![working](badges/working.json) ![alive](badges/alive.json) ![speed](badges/speed.json) ![up-speed](badges/up-speed.json) ![max-speed](badges/max-speed.json) ![clean](badges/clean.json) ![countries](badges/countries.json) ![sources](badges/sources.json) ![updated](badges/updated.json)

## What this is

A GitHub Actions pipeline (runs daily) that fetches free proxy configs from **173 URL subscriptions** and **81 Telegram channels**, parses 9 protocols (vless / vmess / trojan / ss / hysteria2 / hysteria / tuic / socks / http), deduplicates them, and **actually connects through every single one** to separate working proxies from dead ones.

Latest run: **2026-12-11 19:44:44 UTC** — 122817 unique proxies collected from 99/99 URL sources and 7/7 Telegram channels; **4522** endpoints really tested, **1006** reachable, **975** verified working (egress IP confirmed changed) across **43 exit countries** — **206** of them on unflagged ('clean') exit IPs and **248** on residential IPs.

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

All 975 working proxies are published in [`subs/all.txt`](subs/all.txt); this table shows the top 25. The `name` column is exactly what your client will show (see [How to read a proxy name](#how-to-read-a-proxy-name)).

| # | name | proto | entry server | latency | engine |
|---|------|-------|--------------|---------|--------|
| 1 | #1 🇺🇸 US | OVH AS16276 | ↓86.1 ↑18.9Mbps | 135.148.42.13 | DC·Flag | `ss` | `135.148.42.13:8388` | 22 ms | xray |
| 2 | #2 🇺🇸 US | GTHost AS63023 | ↓85.4 ↑37.3Mbps | 45.86.51.144 | DC·Flag | `ss` | `45.86.51.18:19999` | 26 ms | xray |
| 3 | #3 🇺🇸 US | Psychz Networks AS40676 | ↓81.1 ↑82.9Mbps | 108.181.133.97 | DC·Flag | `ss` | `108.181.133.138:443` | 18 ms | xray |
| 4 | #4 🇺🇸 US | GTHost AS63023 | ↓73.9 ↑57.0Mbps | 67.220.95.3 | ? | `vmess` | `67.220.95.3:18000` | 2001 ms | xray |
| 5 | #5 🇺🇸 US | OVH AS16276 | ↓71.6 ↑93.0Mbps | 40.160.86.43 | DC·Flag | `ss` | `40.160.86.43:8388` | 20 ms | xray |
| 6 | #6 🇺🇸 US | GTHost AS63023 | ↓71.4 ↑92.9Mbps | 38.107.226.140 | RES·Flag | `ss` | `38.107.226.140:19999` | 5018 ms | xray |
| 7 | #7 🇺🇸 US | GTHost AS63023 | ↓66.5 ↑60.1Mbps | 38.107.226.5 | RES·Flag | `vmess` | `38.107.226.5:1270` | 21 ms | xray |
| 8 | #8 🇺🇸 US | Cogent Communications AS174 | ↓44.7 ↑21.6Mbps | 38.125.120.177 | RES·Clean | `vless` | `38.125.120.177:443` | 117 ms | xray |
| 9 | #9 🇺🇸 US | DigitalOcean AS14061 | ↓41.9 ↑44.5Mbps | 159.89.87.21 | DC·Flag | `vless` | `159.89.87.21:28190` | 106 ms | xray |
| 10 | #10 🇺🇸 US | Wedeploy AS210699 | ↓40.5 ↑48.5Mbps | 200.102.179.179 | DC·Flag | `ss` | `200.102.179.179:8388` | 48 ms | xray |
| 11 | #11 🇺🇸 US | New Jersey AS63023 | ↓40.3 ↑29.9Mbps | 193.151.163.139 | DC·Flag | `ss` | `193.151.163.18:19999` | 39 ms | xray |
| 12 | #12 🇺🇸 US | Ilia Baikov AS41745 | ↓38.6 ↑18.0Mbps | 185.95.231.156 | RES·Flag | `vless` | `185.95.231.156:443` | 71 ms | xray |
| 13 | #13 🇺🇸 US | GTHost AS63023 | ↓36.9 ↑22.2Mbps | 67.220.85.46 | ? | `vmess` | `67.220.85.46:18000` | 252 ms | xray |
| 14 | #14 🇨🇦 CA | OVH AS16276 | ↓36.0 ↑21.1Mbps | 66.70.179.198 | DC·Flag | `vless` | `66.70.179.198:2053` | 104 ms | xray |
| 15 | #15 🇺🇸 US | GTHost AS63023 | ↓35.3 ↑?Mbps | 38.64.138.187 | RES·Flag | `vmess` | `38.64.138.187:1270` | 103 ms | xray |
| 16 | #16 🇺🇸 US | GTHost AS63023 | ↓35.1 ↑18.8Mbps | 172.111.36.123 | DC·Flag | `ss` | `172.111.36.123:19999` | 88 ms | xray |
| 17 | #17 🇺🇸 US | GTHost AS63023 | ↓35.1 ↑4.9Mbps | 38.64.138.135 | RES·Flag | `ss` | `38.64.138.135:19999` | 83 ms | xray |
| 18 | #18 🇺🇸 US | GTHost AS63023 | ↓35.1 ↑19.5Mbps | 185.215.132.144 | DC·Flag | `ss` | `185.215.132.18:19999` | 82 ms | xray |
| 19 | #19 🇨🇦 CA | GLOBALTELEHOST AS62563 | ↓35.0 ↑32.0Mbps | 134.195.198.212 | DC·Flag | `ss` | `134.195.198.163:443` | 411 ms | xray |
| 20 | #20 🇺🇸 US | Datacamp AS212238 | ↓35.0 ↑15.4Mbps | 149.40.57.138 | DC·Flag | `ss` | `149.40.57.138:19999` | 79 ms | xray |
| 21 | #21 🇺🇸 US | Cogent Communications AS63023 | ↓34.9 ↑21.4Mbps | 38.22.17.214 | RES·Flag | `ss` | `38.22.17.214:19999` | 53 ms | xray |
| 22 | #22 🇺🇸 US | OVH AS16276 | ↓34.9 ↑35.3Mbps | 15.204.247.244 | DC·Flag | `ss` | `15.204.247.244:443` | 96 ms | xray |
| 23 | #23 🇺🇸 US | GTHost AS63023 | ↓32.4 ↑21.8Mbps | 185.215.132.134 | DC·Flag | `ss` | `185.215.132.9:19999` | 88 ms | xray |
| 24 | #24 🇨🇦 CA | GLOBALTELEHOST AS62563 | ↓32.2 ↑24.2Mbps | 66.163.113.3 | DC·Flag | `vless` | `66.163.113.9:443` | 92 ms | singbox |
| 25 | #25 🇺🇸 US | GTHost AS63023 | ↓32.1 ↑4.4Mbps | 38.128.66.32 | DC·Flag | `ss` | `38.128.66.32:19999` | 108 ms | xray |

## Exit locations — which countries work

Every working proxy, grouped by the country of its **verified exit IP** (phase 2), with a dedicated subscription file per country. Currently 43 countries have at least one working exit.

| country | working | avg speed | best latency | share | list |
|---------|--------:|----------:|-------------:|------:|------|
| 🇺🇸 United States | 242 | 16.7 Mbps | 18 ms | 25% | [`US.txt`](subs/by-country/US.txt) |
| 🇯🇵 Japan | 158 | 3.5 Mbps | 511 ms | 16% | [`JP.txt`](subs/by-country/JP.txt) |
| 🇳🇱 Netherlands | 152 | 5.7 Mbps | 252 ms | 16% | [`NL.txt`](subs/by-country/NL.txt) |
| 🇩🇪 Germany | 114 | 4.4 Mbps | 303 ms | 12% | [`DE.txt`](subs/by-country/DE.txt) |
| 🇬🇧 United Kingdom | 39 | 6.4 Mbps | 247 ms | 4% | [`GB.txt`](subs/by-country/GB.txt) |
| 🇫🇷 France | 30 | 8.9 Mbps | 267 ms | 3% | [`FR.txt`](subs/by-country/FR.txt) |
| 🇸🇬 Singapore | 30 | 3.1 Mbps | 695 ms | 3% | [`SG.txt`](subs/by-country/SG.txt) |
| 🇨🇦 Canada | 23 | 11.7 Mbps | 81 ms | 2% | [`CA.txt`](subs/by-country/CA.txt) |
| 🇱🇰 LK | 18 | 1.2 Mbps | 1012 ms | 2% | [`LK.txt`](subs/by-country/LK.txt) |
| 🇭🇰 Hong Kong | 16 | 2.8 Mbps | 895 ms | 2% | [`HK.txt`](subs/by-country/HK.txt) |
| 🇮🇹 Italy | 15 | 8.1 Mbps | 312 ms | 2% | [`IT.txt`](subs/by-country/IT.txt) |
| 🇫🇮 Finland | 15 | 3.6 Mbps | 312 ms | 2% | [`FI.txt`](subs/by-country/FI.txt) |
| 🇸🇪 Sweden | 14 | 5.8 Mbps | 334 ms | 1% | [`SE.txt`](subs/by-country/SE.txt) |
| 🇵🇱 Poland | 14 | 3.5 Mbps | 475 ms | 1% | [`PL.txt`](subs/by-country/PL.txt) |
| 🇨🇭 Switzerland | 12 | 4.9 Mbps | 344 ms | 1% | [`CH.txt`](subs/by-country/CH.txt) |
| 🇰🇷 South Korea | 10 | 2.5 Mbps | 816 ms | 1% | [`KR.txt`](subs/by-country/KR.txt) |
| 🇮🇳 India | 7 | 3.1 Mbps | 827 ms | 1% | [`IN.txt`](subs/by-country/IN.txt) |
| 🇰🇿 Kazakhstan | 6 | 2.6 Mbps | 2007 ms | 1% | [`KZ.txt`](subs/by-country/KZ.txt) |
| 🇷🇸 Serbia | 5 | 5.8 Mbps | 589 ms | 1% | [`RS.txt`](subs/by-country/RS.txt) |
| 🇷🇺 Russia | 5 | 2.5 Mbps | 628 ms | 1% | [`RU.txt`](subs/by-country/RU.txt) |
| 🇭🇷 Croatia | 4 | 4.8 Mbps | 798 ms | 0% | [`HR.txt`](subs/by-country/HR.txt) |
| 🇦🇹 Austria | 3 | 6.2 Mbps | 354 ms | 0% | [`AT.txt`](subs/by-country/AT.txt) |
| 🇪🇸 Spain | 3 | 6.5 Mbps | 477 ms | 0% | [`ES.txt`](subs/by-country/ES.txt) |
| 🇧🇷 Brazil | 3 | 6.1 Mbps | 521 ms | 0% | [`BR.txt`](subs/by-country/BR.txt) |
| 🇹🇷 Turkey | 3 | 3.8 Mbps | 849 ms | 0% | [`TR.txt`](subs/by-country/TR.txt) |
| 🇦🇺 Australia | 3 | 3.7 Mbps | 863 ms | 0% | [`AU.txt`](subs/by-country/AU.txt) |
| 🇹🇼 Taiwan | 3 | 3.0 Mbps | 835 ms | 0% | [`TW.txt`](subs/by-country/TW.txt) |
| 🇱🇹 Lithuania | 3 | 2.2 Mbps | 1110 ms | 0% | [`LT.txt`](subs/by-country/LT.txt) |
| 🇱🇻 Latvia | 3 | 1.8 Mbps | 756 ms | 0% | [`LV.txt`](subs/by-country/LV.txt) |
| 🇻🇳 Vietnam | 3 | 2.1 Mbps | 851 ms | 0% | [`VN.txt`](subs/by-country/VN.txt) |
| 🇷🇴 Romania | 2 | 3.4 Mbps | 598 ms | 0% | [`RO.txt`](subs/by-country/RO.txt) |
| 🇳🇬 NG | 2 | 2.9 Mbps | 783 ms | 0% | [`NG.txt`](subs/by-country/NG.txt) |
| 🇮🇱 Israel | 2 | 2.7 Mbps | 674 ms | 0% | [`IL.txt`](subs/by-country/IL.txt) |
| 🇦🇪 UAE | 2 | 2.6 Mbps | 1037 ms | 0% | [`AE.txt`](subs/by-country/AE.txt) |
| 🇿🇦 South Africa | 2 | 3.8 Mbps | 824 ms | 0% | [`ZA.txt`](subs/by-country/ZA.txt) |
| 🇧🇬 Bulgaria | 2 | 2.0 Mbps | 3907 ms | 0% | [`BG.txt`](subs/by-country/BG.txt) |
| 🇲🇽 Mexico | 1 | 8.9 Mbps | 372 ms | 0% | [`MX.txt`](subs/by-country/MX.txt) |
| 🇪🇪 Estonia | 1 | 6.0 Mbps | 668 ms | 0% | [`EE.txt`](subs/by-country/EE.txt) |
| 🇲🇾 Malaysia | 1 | 3.8 Mbps | 966 ms | 0% | [`MY.txt`](subs/by-country/MY.txt) |
| 🇹🇭 Thailand | 1 | 2.4 Mbps | 1722 ms | 0% | [`TH.txt`](subs/by-country/TH.txt) |
| 🇦🇱 AL | 1 | 2.1 Mbps | 762 ms | 0% | [`AL.txt`](subs/by-country/AL.txt) |
| 🇵🇪 PE | 1 | 1.8 Mbps | 2007 ms | 0% | [`PE.txt`](subs/by-country/PE.txt) |
| 🇬🇷 Greece | 1 | 0.8 Mbps | 4513 ms | 0% | [`GR.txt`](subs/by-country/GR.txt) |

A `??` exit means the geo lookup could not resolve the exit IP. Base64 variants of every country file sit next to them as `<CC>.base64.txt`.

## Protocol distribution

| protocol | tested | alive | working | alive rate |
|----------|-------:|------:|--------:|-----------:|
| `vless` | 2486 | 462 | 440 | 19% |
| `ss` | 658 | 298 | 294 | 45% |
| `vmess` | 1230 | 178 | 174 | 14% |
| `hysteria2` | 87 | 59 | 59 | 68% |
| `trojan` | 57 | 7 | 6 | 12% |
| `socks` | 2 | 2 | 2 | 100% |
| `http` | 2 | 0 | 0 | 0% |

Per-protocol working lists: [`subs/by-proto/`](subs/by-proto/) (one `vless.txt`, `vmess.txt`, ... per protocol, plus `.base64.txt` variants).

## Engine breakdown

Which core verified each working proxy. The engine fallback means a proxy that failed on its primary core got a second chance on the other one.

| engine | working | note |
|--------|--------:|------|
| Xray-core | 793 | [`allxray.txt`](subs/by-engine/allxray.txt) |
| sing-box | 180 | [`allsingbox.txt`](subs/by-engine/allsingbox.txt) |
| direct (curl) | 2 | plain http/socks, [`alldirect.txt`](subs/by-engine/alldirect.txt) |

## Speed & latency profile

| speed tier | proxies |
|-----------|--------:|
| >= 5 Mbps | 377 |
| 1 - 5 Mbps | 307 |
| 0.25 - 1 Mbps | 83 |
| < 0.25 Mbps | 0 |
| unmeasured | 208 |

Latency (phase-1 HTTPS round trip): median **808 ms**, p90 **5041 ms**. 31 proxies passed connectivity but failed egress verification (leaked the runner IP or broke on the exit check) and are excluded.

## Source health

105 active, 149 auto-retired (10 fetch failures / 10 all-dead runs / 10 days without anything new). Best contributors this run:

| source | kind | tested | alive | new this run |
|--------|------|-------:|------:|-------------:|
| `EV` | url | 1016 | 791 | 36 |
| `NK` | url | 936 | 576 | 3477 |
| `SK` | url | 889 | 530 | 0 |
| `HP` | url | 479 | 434 | 63 |
| `EV-VL` | url | 499 | 344 | 3073 |
| `Ni` | url | 363 | 279 | 5 |
| `EV-SS` | url | 324 | 275 | 270 |
| `RD-SS` | url | 566 | 272 | 356 |
| `F0` | url | 289 | 255 | 6 |
| `AG-PL` | url | 447 | 236 | 1271 |
| `HC` | url | 1265 | 181 | 180 |
| `AN` | url | 182 | 174 | 21 |
| `ET` | url | 260 | 157 | 1032 |
| `EV-VM` | url | 168 | 150 | 559 |
| `RD-VM` | url | 558 | 135 | 4392 |
| `RD-VL` | url | 1911 | 126 | 2912 |
| `ST-VL` | url | 1918 | 122 | 446 |
| `ST-VM` | url | 544 | 107 | 59 |
| `WD` | url | 98 | 83 | 62 |
| `LA` | url | 748 | 77 | 14385 |

## History

working per run (last 30): ████████████▇▇█▇██████▇▇█████▇

| date (UTC) | tested | alive | working | avg ↓ | max ↓ | avg ↑ | clean |
|------------|-------:|------:|--------:|----:|----:|----:|------:|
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
| 2026-11-26 05:02 | 4523 | 1027 | 968 | 10.5M | 141.6M | 7.4M | 295 |

## Subscription files

Everything under [`subs/`](subs/) is regenerated every run. Plain lists are one proxy URI per line; `.base64.txt` variants are the same list base64-encoded for clients that need the classic sub format.

| file | contents | direct subscription URL |
|------|----------|--------------------------|
| [`all.txt`](subs/all.txt) | ALL working proxies, ranked by speed (975) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.txt` |
| [`all.base64.txt`](subs/all.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.base64.txt` |
| [`top150.txt`](subs/top150.txt) | top 150 ranked (150) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.txt` |
| [`top150.base64.txt`](subs/top150.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.base64.txt` |
| [`by-proto/`](subs/by-proto/) | one list per protocol (6 protocols) | ...`/subs/by-proto/<proto>.txt` |
| [`by-engine/allxray.txt`](subs/by-engine/allxray.txt) | verified on Xray (793) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allxray.txt` |
| [`by-engine/allsingbox.txt`](subs/by-engine/allsingbox.txt) | verified on sing-box (180) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allsingbox.txt` |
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

The typical aggregator relists whatever it scraped, so 80-95% of entries are dead within hours — this run found **78% unreachable** and **78% unusable** overall. Only tunnels that completed a real HTTPS handshake, returned a verifiable foreign exit IP, and moved a 1 MB download **and** a 512 KB upload through the tunnel are counted as working here.

## Disclaimers

- Free proxies are **public and untrusted**. Anything you send through them can be observed or modified by their operators. Never use them for authentication, payments, or anything sensitive.
- All configs are collected from publicly posted sources (GitHub subscriptions and public Telegram channels); no credentials are guessed or brute-forced. Removal requests: open an issue.
- Availability is transient: the working list is re-verified daily, and past performance never guarantees future availability.

