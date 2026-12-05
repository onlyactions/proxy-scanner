# Free Proxy Scanner

> **Really tested** free proxy aggregator. Every proxy below was fetched from public sources, tunneled through with Xray/sing-box, and verified to actually change your egress IP. No CSV-validation theater, no blind relisting.

![working](badges/working.json) ![alive](badges/alive.json) ![speed](badges/speed.json) ![up-speed](badges/up-speed.json) ![max-speed](badges/max-speed.json) ![clean](badges/clean.json) ![countries](badges/countries.json) ![sources](badges/sources.json) ![updated](badges/updated.json)

## What this is

A GitHub Actions pipeline (runs daily) that fetches free proxy configs from **173 URL subscriptions** and **81 Telegram channels**, parses 9 protocols (vless / vmess / trojan / ss / hysteria2 / hysteria / tuic / socks / http), deduplicates them, and **actually connects through every single one** to separate working proxies from dead ones.

Latest run: **2026-12-05 12:06:40 UTC** — 123961 unique proxies collected from 100/100 URL sources and 8/8 Telegram channels; **4528** endpoints really tested, **1052** reachable, **1007** verified working (egress IP confirmed changed) across **43 exit countries** — **125** of them on unflagged ('clean') exit IPs and **249** on residential IPs.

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

All 1007 working proxies are published in [`subs/all.txt`](subs/all.txt); this table shows the top 25. The `name` column is exactly what your client will show (see [How to read a proxy name](#how-to-read-a-proxy-name)).

| # | name | proto | entry server | latency | engine |
|---|------|-------|--------------|---------|--------|
| 1 | #1 🇺🇸 US | GTHost AS63023 | ↓73.3 ↑60.7Mbps | 67.220.95.49 | DC·Flag | `vmess` | `67.220.95.49:1270` | 25 ms | xray |
| 2 | #2 🇺🇸 US | Wedeploy AS210699 | ↓71.2 ↑45.5Mbps | 200.102.179.179 | DC·Flag | `ss` | `200.102.179.179:8388` | 111 ms | xray |
| 3 | #3 🇺🇸 US | GTHost AS63023 | ↓69.8 ↑69.3Mbps | 172.111.38.72 | DC·Flag | `ss` | `172.111.38.72:19999` | 34 ms | xray |
| 4 | #4 🇺🇸 US | GTHost AS63023 | ↓67.9 ↑30.6Mbps | 45.86.51.144 | DC·Flag | `ss` | `45.86.51.18:19999` | 21 ms | xray |
| 5 | #5 🇺🇸 US | Alibaba Cloud AS45102 | ↓67.5 ↑51.3Mbps | 47.253.226.114 | DC·Flag | `vless` | `47.253.226.114:443` | 27 ms | xray |
| 6 | #6 🇺🇸 US | OVH AS16276 | ↓63.3 ↑52.5Mbps | 40.160.86.43 | DC·Flag | `ss` | `40.160.86.43:8388` | 27 ms | xray |
| 7 | #7 🇺🇸 US | Psychz Networks AS40676 | ↓59.7 ↑46.1Mbps | 108.181.133.97 | DC·Flag | `ss` | `108.181.133.138:443` | 24 ms | xray |
| 8 | #8 🇺🇸 US | Clouvider AS62240 | ↓58.8 ↑12.6Mbps | 185.195.57.173 | DC·Flag | `vless` | `169.40.42.35:443` | 182 ms | xray |
| 9 | #9 🇺🇸 US | Ilia Baikov AS41745 | ↓55.3 ↑43.5Mbps | 45.138.100.248 | RES·Flag | `vless` | `45.138.100.248:10443` | 53 ms | singbox |
| 10 | #10 🇺🇸 US | DigitalOcean AS14061 | ↓54.0 ↑6.9Mbps | 138.197.89.234 | DC·Flag | `ss` | `138.197.89.234:28960` | 39 ms | xray |
| 11 | #11 🇺🇸 US | Clouvider AS62240 | ↓51.5 ↑17.6Mbps | 162.120.69.88 | RES·Flag | `vless` | `169.40.42.163:443` | 73 ms | xray |
| 12 | #12 🇺🇸 US | GTHost AS63023 | ↓50.4 ↑37.9Mbps | 38.107.226.140 | RES·Flag | `ss` | `38.107.226.140:19999` | 16 ms | xray |
| 13 | #13 🇺🇸 US | Ilia Baikov AS41745 | ↓49.7 ↑12.0Mbps | 185.95.231.156 | RES·Flag | `vless` | `185.95.231.156:443` | 91 ms | xray |
| 14 | #14 🇺🇸 US | Ilia Baikov AS41745 | ↓47.4 ↑32.6Mbps | 45.138.100.248 | RES·Flag | `vless` | `45.138.100.248:14430` | 70 ms | singbox |
| 15 | #15 🇺🇸 US | OVH AS16276 | ↓47.3 ↑34.4Mbps | 135.148.42.13 | DC·Flag | `ss` | `135.148.42.13:8388` | 26 ms | xray |
| 16 | #16 🇺🇸 US | GTHost AS63023 | ↓46.9 ↑21.7Mbps | 67.220.85.46 | ? | `vmess` | `67.220.85.46:18000` | 130 ms | xray |
| 17 | #17 🇺🇸 US | GTHost AS63023 | ↓45.8 ↑55.5Mbps | 172.111.38.246 | DC·Flag | `vmess` | `172.111.38.246:1270` | 24 ms | xray |
| 18 | #18 🇨🇦 CA | OVH AS16276 | ↓43.5 ↑32.8Mbps | 54.39.96.233 | DC·Flag | `ss` | `15.235.121.109:8080` | 163 ms | xray |
| 19 | #19 🇺🇸 US | Clouvider AS62240 | ↓43.4 ↑15.4Mbps | 162.120.69.84 | RES·Flag | `vless` | `169.40.42.229:443` | 71 ms | xray |
| 20 | #20 🇺🇸 US | Interserver AS19318 | ↓43.2 ↑31.7Mbps | 69.10.44.154 | DC·Clean | `ss` | `69.10.61.54:18854` | 38 ms | xray |
| 21 | #21 🇺🇸 US | Clouvider AS62240 | ↓41.6 ↑23.5Mbps | 185.195.57.177 | DC·Flag | `vless` | `169.40.42.231:443` | 195 ms | xray |
| 22 | #22 🇺🇸 US | New Jersey AS63023 | ↓41.0 ↑23.6Mbps | 193.151.163.139 | DC·Flag | `ss` | `193.151.163.18:19999` | 39 ms | xray |
| 23 | #23 🇺🇸 US | GTHost AS63023 | ↓39.7 ↑25.3Mbps | 142.202.48.87 | DC·Flag | `vmess` | `142.202.48.87:1270` | 120 ms | xray |
| 24 | #24 🇺🇸 US | GTHost AS63023 | ↓39.5 ↑25.5Mbps | 38.91.100.16 | DC·Flag | `vmess` | `38.91.100.16:1270` | 176 ms | xray |
| 25 | #25 🇺🇸 US | Clouvider AS62240 | ↓38.6 ↑16.3Mbps | 185.195.57.168 | DC·Flag | `vless` | `169.40.42.90:443` | 197 ms | xray |

## Exit locations — which countries work

Every working proxy, grouped by the country of its **verified exit IP** (phase 2), with a dedicated subscription file per country. Currently 43 countries have at least one working exit.

| country | working | avg speed | best latency | share | list |
|---------|--------:|----------:|-------------:|------:|------|
| 🇺🇸 United States | 252 | 19.7 Mbps | 16 ms | 25% | [`US.txt`](subs/by-country/US.txt) |
| 🇯🇵 Japan | 162 | 3.9 Mbps | 487 ms | 16% | [`JP.txt`](subs/by-country/JP.txt) |
| 🇳🇱 Netherlands | 154 | 6.7 Mbps | 260 ms | 15% | [`NL.txt`](subs/by-country/NL.txt) |
| 🇩🇪 Germany | 105 | 5.4 Mbps | 292 ms | 10% | [`DE.txt`](subs/by-country/DE.txt) |
| 🇫🇷 France | 40 | 7.8 Mbps | 265 ms | 4% | [`FR.txt`](subs/by-country/FR.txt) |
| 🇬🇧 United Kingdom | 37 | 6.4 Mbps | 243 ms | 4% | [`GB.txt`](subs/by-country/GB.txt) |
| 🇸🇬 Singapore | 31 | 2.7 Mbps | 673 ms | 3% | [`SG.txt`](subs/by-country/SG.txt) |
| 🇨🇦 Canada | 28 | 12.9 Mbps | 67 ms | 3% | [`CA.txt`](subs/by-country/CA.txt) |
| 🇫🇮 Finland | 21 | 5.5 Mbps | 432 ms | 2% | [`FI.txt`](subs/by-country/FI.txt) |
| 🇸🇪 Sweden | 20 | 5.1 Mbps | 355 ms | 2% | [`SE.txt`](subs/by-country/SE.txt) |
| 🇨🇭 Switzerland | 17 | 6.7 Mbps | 318 ms | 2% | [`CH.txt`](subs/by-country/CH.txt) |
| 🇭🇰 Hong Kong | 17 | 3.5 Mbps | 865 ms | 2% | [`HK.txt`](subs/by-country/HK.txt) |
| 🇮🇹 Italy | 13 | 6.6 Mbps | 334 ms | 1% | [`IT.txt`](subs/by-country/IT.txt) |
| 🇱🇰 LK | 13 | 2.5 Mbps | 1003 ms | 1% | [`LK.txt`](subs/by-country/LK.txt) |
| 🇪🇸 Spain | 10 | 4.9 Mbps | 472 ms | 1% | [`ES.txt`](subs/by-country/ES.txt) |
| 🇵🇱 Poland | 10 | 4.7 Mbps | 434 ms | 1% | [`PL.txt`](subs/by-country/PL.txt) |
| 🇰🇷 South Korea | 10 | 4.0 Mbps | 650 ms | 1% | [`KR.txt`](subs/by-country/KR.txt) |
| 🇮🇳 India | 8 | 1.6 Mbps | 811 ms | 1% | [`IN.txt`](subs/by-country/IN.txt) |
| 🇰🇿 Kazakhstan | 7 | 3.6 Mbps | 1017 ms | 1% | [`KZ.txt`](subs/by-country/KZ.txt) |
| 🇧🇾 BY | 7 | 1.7 Mbps | 1338 ms | 1% | [`BY.txt`](subs/by-country/BY.txt) |
| 🇪🇪 Estonia | 4 | 7.7 Mbps | 452 ms | 0% | [`EE.txt`](subs/by-country/EE.txt) |
| 🇹🇼 Taiwan | 4 | 3.0 Mbps | 799 ms | 0% | [`TW.txt`](subs/by-country/TW.txt) |
| 🇦🇹 Austria | 3 | 5.8 Mbps | 357 ms | 0% | [`AT.txt`](subs/by-country/AT.txt) |
| 🇧🇷 Brazil | 3 | 5.8 Mbps | 535 ms | 0% | [`BR.txt`](subs/by-country/BR.txt) |
| 🇦🇪 UAE | 3 | 3.5 Mbps | 822 ms | 0% | [`AE.txt`](subs/by-country/AE.txt) |
| 🇦🇺 Australia | 3 | 3.8 Mbps | 888 ms | 0% | [`AU.txt`](subs/by-country/AU.txt) |
| 🇻🇳 Vietnam | 3 | 2.6 Mbps | 1108 ms | 0% | [`VN.txt`](subs/by-country/VN.txt) |
| 🇱🇹 Lithuania | 3 | 0.9 Mbps | 4477 ms | 0% | [`LT.txt`](subs/by-country/LT.txt) |
| 🇷🇴 Romania | 2 | 7.6 Mbps | 543 ms | 0% | [`RO.txt`](subs/by-country/RO.txt) |
| 🇿🇦 South Africa | 2 | 3.0 Mbps | 811 ms | 0% | [`ZA.txt`](subs/by-country/ZA.txt) |
| 🇱🇻 Latvia | 2 | 2.4 Mbps | 520 ms | 0% | [`LV.txt`](subs/by-country/LV.txt) |
| 🇲🇾 Malaysia | 2 | - | 6569 ms | 0% | [`MY.txt`](subs/by-country/MY.txt) |
| 🇨🇴 Colombia | 1 | 10.4 Mbps | 332 ms | 0% | [`CO.txt`](subs/by-country/CO.txt) |
| 🇨🇿 Czechia | 1 | 9.1 Mbps | 524 ms | 0% | [`CZ.txt`](subs/by-country/CZ.txt) |
| 🇲🇽 Mexico | 1 | 7.2 Mbps | 792 ms | 0% | [`MX.txt`](subs/by-country/MX.txt) |
| 🇧🇬 Bulgaria | 1 | 6.8 Mbps | 606 ms | 0% | [`BG.txt`](subs/by-country/BG.txt) |
| 🇨🇱 Chile | 1 | 6.8 Mbps | 4870 ms | 0% | [`CL.txt`](subs/by-country/CL.txt) |
| 🇵🇹 Portugal | 1 | 4.7 Mbps | 1186 ms | 0% | [`PT.txt`](subs/by-country/PT.txt) |
| 🇵🇭 Philippines | 1 | 2.6 Mbps | 1120 ms | 0% | [`PH.txt`](subs/by-country/PH.txt) |
| 🇮🇱 Israel | 1 | 0.9 Mbps | 1372 ms | 0% | [`IL.txt`](subs/by-country/IL.txt) |
| 🇨🇳 China | 1 | - | 1393 ms | 0% | [`CN.txt`](subs/by-country/CN.txt) |
| 🇦🇱 AL | 1 | - | 1568 ms | 0% | [`AL.txt`](subs/by-country/AL.txt) |
| 🇬🇷 Greece | 1 | - | 3627 ms | 0% | [`GR.txt`](subs/by-country/GR.txt) |

A `??` exit means the geo lookup could not resolve the exit IP. Base64 variants of every country file sit next to them as `<CC>.base64.txt`.

## Protocol distribution

| protocol | tested | alive | working | alive rate |
|----------|-------:|------:|--------:|-----------:|
| `vless` | 2641 | 483 | 458 | 18% |
| `ss` | 620 | 339 | 324 | 55% |
| `vmess` | 1108 | 173 | 171 | 16% |
| `hysteria2` | 109 | 49 | 46 | 45% |
| `trojan` | 45 | 6 | 6 | 13% |
| `socks` | 2 | 2 | 2 | 100% |
| `http` | 3 | 0 | 0 | 0% |

Per-protocol working lists: [`subs/by-proto/`](subs/by-proto/) (one `vless.txt`, `vmess.txt`, ... per protocol, plus `.base64.txt` variants).

## Engine breakdown

Which core verified each working proxy. The engine fallback means a proxy that failed on its primary core got a second chance on the other one.

| engine | working | note |
|--------|--------:|------|
| Xray-core | 842 | [`allxray.txt`](subs/by-engine/allxray.txt) |
| sing-box | 163 | [`allsingbox.txt`](subs/by-engine/allsingbox.txt) |
| direct (curl) | 2 | plain http/socks, [`alldirect.txt`](subs/by-engine/alldirect.txt) |

## Speed & latency profile

| speed tier | proxies |
|-----------|--------:|
| >= 5 Mbps | 457 |
| 1 - 5 Mbps | 234 |
| 0.25 - 1 Mbps | 67 |
| < 0.25 Mbps | 0 |
| unmeasured | 249 |

Latency (phase-1 HTTPS round trip): median **686 ms**, p90 **4626 ms**. 45 proxies passed connectivity but failed egress verification (leaked the runner IP or broke on the exit check) and are excluded.

## Source health

108 active, 146 auto-retired (10 fetch failures / 10 all-dead runs / 10 days without anything new). Best contributors this run:

| source | kind | tested | alive | new this run |
|--------|------|-------:|------:|-------------:|
| `EV` | url | 854 | 708 | 29 |
| `NK` | url | 902 | 556 | 3766 |
| `SK` | url | 840 | 495 | 0 |
| `HP` | url | 529 | 482 | 26 |
| `EV-VL` | url | 436 | 341 | 2524 |
| `Ni` | url | 406 | 329 | 7 |
| `RD-SS` | url | 556 | 300 | 629 |
| `F0` | url | 325 | 292 | 11 |
| `EV-SS` | url | 319 | 280 | 23 |
| `AG-PL` | url | 432 | 243 | 1208 |
| `HC` | url | 1104 | 189 | 341 |
| `AN` | url | 186 | 178 | 68 |
| `RD-VL` | url | 2122 | 172 | 3419 |
| `ST-VL` | url | 2101 | 166 | 520 |
| `IG` | url | 160 | 137 | 547 |
| `RD-VM` | url | 539 | 123 | 4172 |
| `ET` | url | 209 | 120 | 1647 |
| `SB-VL` | url | 1970 | 101 | 0 |
| `ST-VM` | url | 536 | 99 | 47 |
| `LA` | url | 731 | 95 | 14487 |

## History

working per run (last 30): ▆█▆▆▇█████████████▇▇█▇██████▇▇

| date (UTC) | tested | alive | working | avg ↓ | max ↓ | avg ↑ | clean |
|------------|-------:|------:|--------:|----:|----:|----:|------:|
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
| 2026-11-20 03:37 | 4517 | 1203 | 1171 | 8.6M | 61.0M | - | - |

## Subscription files

Everything under [`subs/`](subs/) is regenerated every run. Plain lists are one proxy URI per line; `.base64.txt` variants are the same list base64-encoded for clients that need the classic sub format.

| file | contents | direct subscription URL |
|------|----------|--------------------------|
| [`all.txt`](subs/all.txt) | ALL working proxies, ranked by speed (1007) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.txt` |
| [`all.base64.txt`](subs/all.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.base64.txt` |
| [`top150.txt`](subs/top150.txt) | top 150 ranked (150) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.txt` |
| [`top150.base64.txt`](subs/top150.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.base64.txt` |
| [`by-proto/`](subs/by-proto/) | one list per protocol (6 protocols) | ...`/subs/by-proto/<proto>.txt` |
| [`by-engine/allxray.txt`](subs/by-engine/allxray.txt) | verified on Xray (842) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allxray.txt` |
| [`by-engine/allsingbox.txt`](subs/by-engine/allsingbox.txt) | verified on sing-box (163) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allsingbox.txt` |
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

The typical aggregator relists whatever it scraped, so 80-95% of entries are dead within hours — this run found **77% unreachable** and **78% unusable** overall. Only tunnels that completed a real HTTPS handshake, returned a verifiable foreign exit IP, and moved a 1 MB download **and** a 512 KB upload through the tunnel are counted as working here.

## Disclaimers

- Free proxies are **public and untrusted**. Anything you send through them can be observed or modified by their operators. Never use them for authentication, payments, or anything sensitive.
- All configs are collected from publicly posted sources (GitHub subscriptions and public Telegram channels); no credentials are guessed or brute-forced. Removal requests: open an issue.
- Availability is transient: the working list is re-verified daily, and past performance never guarantees future availability.

