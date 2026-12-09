# Free Proxy Scanner

> **Really tested** free proxy aggregator. Every proxy below was fetched from public sources, tunneled through with Xray/sing-box, and verified to actually change your egress IP. No CSV-validation theater, no blind relisting.

![working](badges/working.json) ![alive](badges/alive.json) ![speed](badges/speed.json) ![up-speed](badges/up-speed.json) ![max-speed](badges/max-speed.json) ![clean](badges/clean.json) ![countries](badges/countries.json) ![sources](badges/sources.json) ![updated](badges/updated.json)

## What this is

A GitHub Actions pipeline (runs daily) that fetches free proxy configs from **173 URL subscriptions** and **81 Telegram channels**, parses 9 protocols (vless / vmess / trojan / ss / hysteria2 / hysteria / tuic / socks / http), deduplicates them, and **actually connects through every single one** to separate working proxies from dead ones.

Latest run: **2026-12-09 16:54:24 UTC** — 125379 unique proxies collected from 99/99 URL sources and 7/7 Telegram channels; **4517** endpoints really tested, **1150** reachable, **1097** verified working (egress IP confirmed changed) across **48 exit countries** — **244** of them on unflagged ('clean') exit IPs and **296** on residential IPs.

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
| 1 | #1 🇺🇸 US | Washington DC AS63023 | ↓65.4 ↑64.6Mbps | 185.230.230.142 | DC·Flag | `ss` | `185.230.230.18:19999` | 25 ms | xray |
| 2 | #2 🇺🇸 US | GTHost AS63023 | ↓63.0 ↑71.2Mbps | 45.86.51.144 | DC·Flag | `ss` | `45.86.51.18:19999` | 25 ms | xray |
| 3 | #3 🇺🇸 US | OVH AS16276 | ↓61.7 ↑18.3Mbps | 40.160.86.43 | DC·Flag | `ss` | `40.160.86.43:8388` | 36 ms | xray |
| 4 | #4 🇺🇸 US | OVH AS16276 | ↓49.3 ↑61.7Mbps | 135.148.42.13 | DC·Flag | `ss` | `135.148.42.13:8388` | 42 ms | xray |
| 5 | #5 🇺🇸 US | GTHost AS63023 | ↓45.9 ↑42.3Mbps | 67.220.95.49 | DC·Flag | `vmess` | `67.220.95.49:1270` | 77 ms | xray |
| 6 | #6 🇺🇸 US | GTHost AS63023 | ↓43.8 ↑58.8Mbps | 67.220.95.3 | ? | `vmess` | `67.220.95.3:18000` | 3709 ms | xray |
| 7 | #7 🇺🇸 US | Clouvider AS62240 | ↓41.4 ↑14.7Mbps | 185.195.57.174 | DC·Flag | `vless` | `169.40.42.74:443` | 1258 ms | xray |
| 8 | #8 🇺🇸 US | New Jersey AS63023 | ↓41.1 ↑26.7Mbps | 193.151.163.139 | DC·Flag | `ss` | `193.151.163.18:19999` | 58 ms | xray |
| 9 | #9 🇺🇸 US | Clouvider AS62240 | ↓39.5 ↑?Mbps | 45.144.112.54 | DC·Flag | `vless` | `169.40.42.202:443` | 179 ms | xray |
| 10 | #10 🇺🇸 US | Clouvider AS62240 | ↓37.9 ↑17.2Mbps | 45.144.112.55 | DC·Flag | `vless` | `45.144.112.55:443` | 5512 ms | xray |
| 11 | #11 🇺🇸 US | Datacamp AS212238 | ↓35.3 ↑17.6Mbps | 149.40.57.133 | DC·Flag | `ss` | `149.40.57.133:19999` | 110 ms | xray |
| 12 | #12 🇺🇸 US | GTHost AS63023 | ↓35.3 ↑19.2Mbps | 38.91.100.16 | DC·Flag | `vmess` | `38.91.100.16:1270` | 106 ms | xray |
| 13 | #13 🇺🇸 US | Psychz Networks AS40676 | ↓34.6 ↑66.9Mbps | 108.181.133.97 | DC·Flag | `ss` | `108.181.133.138:443` | 115 ms | xray |
| 14 | #14 🇺🇸 US | Clouvider AS62240 | ↓33.6 ↑15.1Mbps | 185.195.57.177 | DC·Flag | `vless` | `169.40.42.231:443` | 133 ms | xray |
| 15 | #15 🇺🇸 US | Cogent Communications AS174 | ↓33.5 ↑16.9Mbps | 38.125.120.177 | RES·Clean | `vless` | `38.125.120.177:443` | 99 ms | xray |
| 16 | #16 🇨🇦 CA | Vladislav Doniy AS219506 | ↓32.5 ↑15.4Mbps | 31.59.156.83 | DC·Clean | `vless` | `31.59.156.105:443` | 163 ms | xray |
| 17 | #17 🇺🇸 US | GTHost AS63023 | ↓32.1 ↑19.9Mbps | 142.202.48.87 | DC·Flag | `vmess` | `142.202.48.87:1270` | 87 ms | xray |
| 18 | #18 🇺🇸 US | OVH AS16276 | ↓32.0 ↑16.8Mbps | 15.204.247.244 | DC·Flag | `ss` | `15.204.247.244:4444` | 39 ms | xray |
| 19 | #19 🇨🇦 CA | OVH AS16276 | ↓31.6 ↑18.4Mbps | 66.70.179.198 | DC·Flag | `vless` | `66.70.179.198:2053` | 132 ms | xray |
| 20 | #20 🇺🇸 US | GTHost AS63023 | ↓30.9 ↑19.4Mbps | 38.91.100.69 | DC·Flag | `vmess` | `38.91.100.69:1270` | 84 ms | xray |
| 21 | #21 🇺🇸 US | GTHost AS63023 | ↓30.8 ↑24.5Mbps | 38.99.82.140 | RES·Flag | `ss` | `38.99.82.34:443` | 60 ms | xray |
| 22 | #22 🇺🇸 US | GTHost AS63023 | ↓30.7 ↑16.5Mbps | 38.128.66.212 | DC·Flag | `vmess` | `38.128.66.212:1270` | 189 ms | xray |
| 23 | #23 🇺🇸 US | GTHost AS63023 | ↓30.2 ↑17.6Mbps | 193.151.160.141 | DC·Flag | `ss` | `193.151.160.18:19999` | 140 ms | xray |
| 24 | #24 🇺🇸 US | GTHost AS63023 | ↓29.9 ↑13.2Mbps | 38.64.138.135 | RES·Flag | `vmess` | `38.64.138.135:1270` | 121 ms | xray |
| 25 | #25 🇺🇸 US | GTHost AS63023 | ↓29.9 ↑15.3Mbps | 169.197.140.247 | DC·Flag | `ss` | `169.197.140.247:19999` | 108 ms | xray |

## Exit locations — which countries work

Every working proxy, grouped by the country of its **verified exit IP** (phase 2), with a dedicated subscription file per country. Currently 48 countries have at least one working exit.

| country | working | avg speed | best latency | share | list |
|---------|--------:|----------:|-------------:|------:|------|
| 🇺🇸 United States | 263 | 15.6 Mbps | 25 ms | 24% | [`US.txt`](subs/by-country/US.txt) |
| 🇳🇱 Netherlands | 167 | 5.7 Mbps | 271 ms | 15% | [`NL.txt`](subs/by-country/NL.txt) |
| 🇯🇵 Japan | 164 | 3.4 Mbps | 473 ms | 15% | [`JP.txt`](subs/by-country/JP.txt) |
| 🇩🇪 Germany | 151 | 5.0 Mbps | 289 ms | 14% | [`DE.txt`](subs/by-country/DE.txt) |
| 🇬🇧 United Kingdom | 43 | 5.7 Mbps | 261 ms | 4% | [`GB.txt`](subs/by-country/GB.txt) |
| 🇫🇷 France | 38 | 7.1 Mbps | 300 ms | 3% | [`FR.txt`](subs/by-country/FR.txt) |
| 🇸🇬 Singapore | 29 | 2.9 Mbps | 666 ms | 3% | [`SG.txt`](subs/by-country/SG.txt) |
| 🇨🇦 Canada | 22 | 12.4 Mbps | 99 ms | 2% | [`CA.txt`](subs/by-country/CA.txt) |
| 🇨🇭 Switzerland | 21 | 6.7 Mbps | 323 ms | 2% | [`CH.txt`](subs/by-country/CH.txt) |
| 🇫🇮 Finland | 19 | 4.0 Mbps | 485 ms | 2% | [`FI.txt`](subs/by-country/FI.txt) |
| 🇮🇹 Italy | 18 | 8.0 Mbps | 325 ms | 2% | [`IT.txt`](subs/by-country/IT.txt) |
| 🇸🇪 Sweden | 16 | 4.8 Mbps | 366 ms | 1% | [`SE.txt`](subs/by-country/SE.txt) |
| 🇵🇱 Poland | 16 | 4.1 Mbps | 472 ms | 1% | [`PL.txt`](subs/by-country/PL.txt) |
| 🇭🇰 Hong Kong | 16 | 3.0 Mbps | 658 ms | 1% | [`HK.txt`](subs/by-country/HK.txt) |
| 🇱🇰 LK | 12 | 0.6 Mbps | 1513 ms | 1% | [`LK.txt`](subs/by-country/LK.txt) |
| 🇰🇷 South Korea | 10 | 3.9 Mbps | 663 ms | 1% | [`KR.txt`](subs/by-country/KR.txt) |
| 🇮🇳 India | 9 | 1.4 Mbps | 843 ms | 1% | [`IN.txt`](subs/by-country/IN.txt) |
| 🇪🇪 Estonia | 7 | 2.0 Mbps | 824 ms | 1% | [`EE.txt`](subs/by-country/EE.txt) |
| 🇹🇷 Turkey | 6 | 4.2 Mbps | 480 ms | 1% | [`TR.txt`](subs/by-country/TR.txt) |
| 🇦🇹 Austria | 5 | 6.6 Mbps | 363 ms | 0% | [`AT.txt`](subs/by-country/AT.txt) |
| 🇷🇸 Serbia | 5 | 5.5 Mbps | 579 ms | 0% | [`RS.txt`](subs/by-country/RS.txt) |
| 🇷🇺 Russia | 5 | 3.3 Mbps | 672 ms | 0% | [`RU.txt`](subs/by-country/RU.txt) |
| 🇪🇸 Spain | 4 | 7.9 Mbps | 464 ms | 0% | [`ES.txt`](subs/by-country/ES.txt) |
| 🇷🇴 Romania | 4 | 3.0 Mbps | 596 ms | 0% | [`RO.txt`](subs/by-country/RO.txt) |
| 🇰🇿 Kazakhstan | 4 | 3.7 Mbps | 1005 ms | 0% | [`KZ.txt`](subs/by-country/KZ.txt) |
| 🇳🇴 Norway | 3 | 8.9 Mbps | 478 ms | 0% | [`NO.txt`](subs/by-country/NO.txt) |
| 🇦🇪 UAE | 3 | 3.8 Mbps | 565 ms | 0% | [`AE.txt`](subs/by-country/AE.txt) |
| 🇧🇷 Brazil | 3 | 7.1 Mbps | 531 ms | 0% | [`BR.txt`](subs/by-country/BR.txt) |
| 🇱🇻 Latvia | 3 | 3.2 Mbps | 692 ms | 0% | [`LV.txt`](subs/by-country/LV.txt) |
| 🇦🇺 Australia | 3 | 4.3 Mbps | 882 ms | 0% | [`AU.txt`](subs/by-country/AU.txt) |
| 🇹🇼 Taiwan | 3 | 3.4 Mbps | 781 ms | 0% | [`TW.txt`](subs/by-country/TW.txt) |
| 🇭🇷 Croatia | 3 | 1.9 Mbps | 674 ms | 0% | [`HR.txt`](subs/by-country/HR.txt) |
| 🇨🇾 Cyprus | 2 | 5.6 Mbps | 1160 ms | 0% | [`CY.txt`](subs/by-country/CY.txt) |
| 🇮🇱 Israel | 2 | 2.9 Mbps | 658 ms | 0% | [`IL.txt`](subs/by-country/IL.txt) |
| 🇿🇦 South Africa | 2 | 4.3 Mbps | 810 ms | 0% | [`ZA.txt`](subs/by-country/ZA.txt) |
| 🇹🇭 Thailand | 2 | 2.2 Mbps | 1057 ms | 0% | [`TH.txt`](subs/by-country/TH.txt) |
| 🇧🇬 Bulgaria | 2 | 1.7 Mbps | 1339 ms | 0% | [`BG.txt`](subs/by-country/BG.txt) |
| 🇱🇹 Lithuania | 2 | 1.6 Mbps | 3843 ms | 0% | [`LT.txt`](subs/by-country/LT.txt) |
| 🇭🇺 Hungary | 1 | 6.7 Mbps | 5470 ms | 0% | [`HU.txt`](subs/by-country/HU.txt) |
| 🇲🇾 Malaysia | 1 | 4.1 Mbps | 961 ms | 0% | [`MY.txt`](subs/by-country/MY.txt) |
| 🇸🇦 Saudi Arabia | 1 | 3.7 Mbps | 1209 ms | 0% | [`SA.txt`](subs/by-country/SA.txt) |
| 🇻🇳 Vietnam | 1 | 2.9 Mbps | 852 ms | 0% | [`VN.txt`](subs/by-country/VN.txt) |
| 🇲🇩 Moldova | 1 | 2.8 Mbps | 6352 ms | 0% | [`MD.txt`](subs/by-country/MD.txt) |
| 🇬🇷 Greece | 1 | 0.6 Mbps | 568 ms | 0% | [`GR.txt`](subs/by-country/GR.txt) |
| 🇮🇪 Ireland | 1 | - | 225 ms | 0% | [`IE.txt`](subs/by-country/IE.txt) |
| 🇲🇽 Mexico | 1 | - | 382 ms | 0% | [`MX.txt`](subs/by-country/MX.txt) |
| 🇧🇾 BY | 1 | - | 556 ms | 0% | [`BY.txt`](subs/by-country/BY.txt) |
| 🇵🇪 PE | 1 | - | 1984 ms | 0% | [`PE.txt`](subs/by-country/PE.txt) |

A `??` exit means the geo lookup could not resolve the exit IP. Base64 variants of every country file sit next to them as `<CC>.base64.txt`.

## Protocol distribution

| protocol | tested | alive | working | alive rate |
|----------|-------:|------:|--------:|-----------:|
| `vless` | 2437 | 533 | 513 | 22% |
| `ss` | 719 | 368 | 348 | 51% |
| `vmess` | 1198 | 176 | 164 | 15% |
| `hysteria2` | 89 | 66 | 65 | 74% |
| `trojan` | 70 | 5 | 5 | 7% |
| `socks` | 2 | 2 | 2 | 100% |
| `http` | 2 | 0 | 0 | 0% |

Per-protocol working lists: [`subs/by-proto/`](subs/by-proto/) (one `vless.txt`, `vmess.txt`, ... per protocol, plus `.base64.txt` variants).

## Engine breakdown

Which core verified each working proxy. The engine fallback means a proxy that failed on its primary core got a second chance on the other one.

| engine | working | note |
|--------|--------:|------|
| Xray-core | 912 | [`allxray.txt`](subs/by-engine/allxray.txt) |
| sing-box | 183 | [`allsingbox.txt`](subs/by-engine/allsingbox.txt) |
| direct (curl) | 2 | plain http/socks, [`alldirect.txt`](subs/by-engine/alldirect.txt) |

## Speed & latency profile

| speed tier | proxies |
|-----------|--------:|
| >= 5 Mbps | 420 |
| 1 - 5 Mbps | 283 |
| 0.25 - 1 Mbps | 74 |
| < 0.25 Mbps | 0 |
| unmeasured | 320 |

Latency (phase-1 HTTPS round trip): median **704 ms**, p90 **4143 ms**. 53 proxies passed connectivity but failed egress verification (leaked the runner IP or broke on the exit check) and are excluded.

## Source health

106 active, 148 auto-retired (10 fetch failures / 10 all-dead runs / 10 days without anything new). Best contributors this run:

| source | kind | tested | alive | new this run |
|--------|------|-------:|------:|-------------:|
| `EV` | url | 1073 | 836 | 2906 |
| `NK` | url | 1065 | 697 | 3874 |
| `SK` | url | 904 | 543 | 0 |
| `EV-VL` | url | 561 | 394 | 0 |
| `HP` | url | 422 | 368 | 15 |
| `RD-SS` | url | 651 | 337 | 365 |
| `F0` | url | 331 | 295 | 1 |
| `Ni` | url | 381 | 291 | 25 |
| `EV-SS` | url | 321 | 280 | 284 |
| `AN` | url | 243 | 232 | 10 |
| `HC` | url | 1119 | 218 | 324 |
| `AG-PL` | url | 412 | 210 | 1185 |
| `RD-VL` | url | 1796 | 177 | 3008 |
| `ET` | url | 246 | 176 | 2144 |
| `ST-VL` | url | 1746 | 149 | 611 |
| `EV-VM` | url | 164 | 138 | 558 |
| `LA` | url | 797 | 121 | 14748 |
| `RD-VM` | url | 550 | 121 | 4357 |
| `MH` | url | 156 | 107 | 32 |
| `ST-VM` | url | 549 | 104 | 45 |

## History

working per run (last 30): ▇█████████████▇▇█▇██████▇▇████

| date (UTC) | tested | alive | working | avg ↓ | max ↓ | avg ↑ | clean |
|------------|-------:|------:|--------:|----:|----:|----:|------:|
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
| 2026-11-24 15:17 | 4518 | 1039 | 979 | 6.4M | 60.1M | 4.1M | 310 |

## Subscription files

Everything under [`subs/`](subs/) is regenerated every run. Plain lists are one proxy URI per line; `.base64.txt` variants are the same list base64-encoded for clients that need the classic sub format.

| file | contents | direct subscription URL |
|------|----------|--------------------------|
| [`all.txt`](subs/all.txt) | ALL working proxies, ranked by speed (1097) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.txt` |
| [`all.base64.txt`](subs/all.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.base64.txt` |
| [`top150.txt`](subs/top150.txt) | top 150 ranked (150) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.txt` |
| [`top150.base64.txt`](subs/top150.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.base64.txt` |
| [`by-proto/`](subs/by-proto/) | one list per protocol (6 protocols) | ...`/subs/by-proto/<proto>.txt` |
| [`by-engine/allxray.txt`](subs/by-engine/allxray.txt) | verified on Xray (912) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allxray.txt` |
| [`by-engine/allsingbox.txt`](subs/by-engine/allsingbox.txt) | verified on sing-box (183) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allsingbox.txt` |
| [`by-country/`](subs/by-country/) | one list per exit country (48 countries, e.g. [`US.txt`](subs/by-country/US.txt), [`DE.txt`](subs/by-country/DE.txt)) | ...`/subs/by-country/<CC>.txt` |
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

