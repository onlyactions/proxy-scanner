# Free Proxy Scanner

> **Really tested** free proxy aggregator. Every proxy below was fetched from public sources, tunneled through with Xray/sing-box, and verified to actually change your egress IP. No CSV-validation theater, no blind relisting.

![working](badges/working.json) ![alive](badges/alive.json) ![speed](badges/speed.json) ![up-speed](badges/up-speed.json) ![max-speed](badges/max-speed.json) ![clean](badges/clean.json) ![countries](badges/countries.json) ![sources](badges/sources.json) ![updated](badges/updated.json)

## What this is

A GitHub Actions pipeline (runs daily) that fetches free proxy configs from **173 URL subscriptions** and **81 Telegram channels**, parses 9 protocols (vless / vmess / trojan / ss / hysteria2 / hysteria / tuic / socks / http), deduplicates them, and **actually connects through every single one** to separate working proxies from dead ones.

Latest run: **2026-12-08 14:34:59 UTC** — 124460 unique proxies collected from 99/99 URL sources and 8/8 Telegram channels; **4523** endpoints really tested, **1100** reachable, **1049** verified working (egress IP confirmed changed) across **42 exit countries** — **212** of them on unflagged ('clean') exit IPs and **270** on residential IPs.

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

All 1049 working proxies are published in [`subs/all.txt`](subs/all.txt); this table shows the top 25. The `name` column is exactly what your client will show (see [How to read a proxy name](#how-to-read-a-proxy-name)).

| # | name | proto | entry server | latency | engine |
|---|------|-------|--------------|---------|--------|
| 1 | #1 🇺🇸 US | Alibaba Cloud AS45102 | ↓66.1 ↑84.3Mbps | 47.89.232.46 | DC·Flag | `hysteria2` | `47.89.232.46:8443` | 8214 ms | singbox |
| 2 | #2 🇺🇸 US | DigitalOcean AS14061 | ↓61.4 ↑2.7Mbps | 137.184.89.151 | DC·Flag | `ss` | `137.184.89.151:19999` | 138 ms | xray |
| 3 | #3 🇺🇸 US | Amazon.com AS16509 | ↓57.6 ↑81.5Mbps | 18.144.176.31 | DC·Flag | `vless` | `18.144.176.31:443` | 39 ms | xray |
| 4 | #4 🇺🇸 US | GTT Americ AS48529 | ↓54.7 ↑44.6Mbps | 69.17.3.150 | RES·Flag | `vless` | `69.17.3.150:2001` | 93 ms | singbox |
| 5 | #5 🇺🇸 US | Akamai Technologies AS63949 | ↓54.1 ↑28.9Mbps | 172.235.50.209 | DC·Clean | `vless` | `172.235.50.209:443` | 88 ms | singbox |
| 6 | #6 🇺🇸 US | GTHost AS63023 | ↓53.4 ↑41.4Mbps | 23.150.152.38 | RES·Flag | `ss` | `23.150.152.38:19999` | 189 ms | xray |
| 7 | #7 🇺🇸 US | GTHost AS63023 | ↓52.3 ↑33.9Mbps | 216.106.185.141 | DC·Flag | `vless` | `216.106.185.158:443` | 46 ms | singbox |
| 8 | #8 🇺🇸 US | GTHost AS63023 | ↓51.5 ↑35.3Mbps | 216.106.185.141 | DC·Flag | `vmess` | `avgobeat.org:443` | 333 ms | xray |
| 9 | #9 🇺🇸 US | Akamai Technologies AS63949 | ↓50.5 ↑31.0Mbps | 172.236.241.130 | DC·Clean | `vless` | `172.236.241.130:443` | 70 ms | singbox |
| 10 | #10 🇺🇸 US | Multacom AS35916 | ↓50.1 ↑24.9Mbps | 148.135.86.162 | RES·Flag | `vless` | `148.135.86.162:10000` | 578 ms | xray |
| 11 | #11 🇺🇸 US | Akamai Technologies AS63949 | ↓46.5 ↑29.4Mbps | 172.233.129.172 | DC·Clean | `vless` | `172.233.129.172:443` | 79 ms | singbox |
| 12 | #12 🇺🇸 US | HostPapa AS36352 | ↓46.3 ↑25.0Mbps | 192.255.149.219 | DC·Clean | `vless` | `192.255.149.219:443` | 88 ms | xray |
| 13 | #13 🇺🇸 US | Akamai Technologies AS63949 | ↓46.2 ↑39.3Mbps | 172.235.32.253 | DC·Clean | `vless` | `172.235.32.253:443` | 81 ms | singbox |
| 14 | #14 🇺🇸 US | HostPapa AS36352 | ↓45.6 ↑38.8Mbps | 107.174.133.115 | DC·Clean | `vmess` | `107.174.133.115:52080` | 6255 ms | xray |
| 15 | #15 🇺🇸 US | Psychz Networks AS40676 | ↓43.7 ↑44.0Mbps | 108.181.0.177 | DC·Clean | `ss` | `108.181.9.202:443` | 64 ms | xray |
| 16 | #16 🇺🇸 US | Enzu AS18978 | ↓43.1 ↑24.4Mbps | 38.145.220.193 | RES·Flag | `vless` | `38.145.220.193:443` | 54 ms | xray |
| 17 | #17 🇺🇸 US | GTHost AS63023 | ↓41.9 ↑22.6Mbps | 169.197.142.22 | ? | `vmess` | `169.197.142.22:18000` | 647 ms | xray |
| 18 | #18 🇺🇸 US | Akamai Technologies AS63949 | ↓41.7 ↑37.7Mbps | 172.235.51.71 | DC·Clean | `vless` | `172.235.51.71:443` | 82 ms | singbox |
| 19 | #19 🇺🇸 US | GTHost AS63023 | ↓41.1 ↑45.1Mbps | 169.197.142.68 | DC·Flag | `ss` | `169.197.142.68:19999` | 3613 ms | xray |
| 20 | #20 🇺🇸 US | Akamai Technologies AS63949 | ↓38.9 ↑48.2Mbps | 172.236.252.162 | DC·Clean | `vmess` | `172.236.252.162:443` | 47 ms | xray |
| 21 | #21 🇺🇸 US | GTHost AS63023 | ↓37.0 ↑28.3Mbps | 23.150.152.65 | RES·Flag | `vmess` | `23.150.152.65:1270` | 54 ms | xray |
| 22 | #22 🇺🇸 US | OVH AS16276 | ↓35.8 ↑23.6Mbps | 15.204.97.216 | DC·Flag | `vless` | `15.204.97.216:23576` | 148 ms | xray |
| 23 | #23 🇺🇸 US | OVH AS16276 | ↓35.0 ↑25.3Mbps | 15.204.97.219 | DC·Flag | `vless` | `15.204.97.219:23576` | 90 ms | xray |
| 24 | #24 🇺🇸 US | GTHost AS63023 | ↓33.6 ↑37.5Mbps | 169.197.142.68 | DC·Flag | `vmess` | `169.197.142.68:1270` | 36 ms | xray |
| 25 | #25 🇺🇸 US | NTT America AS2914 | ↓32.8 ↑34.0Mbps | 204.1.68.178 | RES·Clean | `vless` | `216.167.119.75:40410` | 71 ms | xray |

## Exit locations — which countries work

Every working proxy, grouped by the country of its **verified exit IP** (phase 2), with a dedicated subscription file per country. Currently 42 countries have at least one working exit.

| country | working | avg speed | best latency | share | list |
|---------|--------:|----------:|-------------:|------:|------|
| 🇺🇸 United States | 262 | 13.5 Mbps | 36 ms | 25% | [`US.txt`](subs/by-country/US.txt) |
| 🇳🇱 Netherlands | 157 | 3.9 Mbps | 439 ms | 15% | [`NL.txt`](subs/by-country/NL.txt) |
| 🇯🇵 Japan | 151 | 3.4 Mbps | 331 ms | 14% | [`JP.txt`](subs/by-country/JP.txt) |
| 🇩🇪 Germany | 143 | 3.6 Mbps | 453 ms | 14% | [`DE.txt`](subs/by-country/DE.txt) |
| 🇬🇧 United Kingdom | 44 | 4.7 Mbps | 422 ms | 4% | [`GB.txt`](subs/by-country/GB.txt) |
| 🇫🇷 France | 37 | 5.0 Mbps | 478 ms | 4% | [`FR.txt`](subs/by-country/FR.txt) |
| 🇨🇦 Canada | 29 | 6.0 Mbps | 203 ms | 3% | [`CA.txt`](subs/by-country/CA.txt) |
| 🇸🇬 Singapore | 29 | 3.4 Mbps | 535 ms | 3% | [`SG.txt`](subs/by-country/SG.txt) |
| 🇨🇭 Switzerland | 20 | 3.9 Mbps | 519 ms | 2% | [`CH.txt`](subs/by-country/CH.txt) |
| 🇸🇪 Sweden | 16 | 3.7 Mbps | 560 ms | 2% | [`SE.txt`](subs/by-country/SE.txt) |
| 🇫🇮 Finland | 16 | 3.7 Mbps | 703 ms | 2% | [`FI.txt`](subs/by-country/FI.txt) |
| 🇭🇰 Hong Kong | 15 | 3.2 Mbps | 632 ms | 1% | [`HK.txt`](subs/by-country/HK.txt) |
| 🇮🇹 Italy | 15 | 5.2 Mbps | 504 ms | 1% | [`IT.txt`](subs/by-country/IT.txt) |
| 🇵🇱 Poland | 14 | 3.4 Mbps | 666 ms | 1% | [`PL.txt`](subs/by-country/PL.txt) |
| 🇱🇰 LK | 13 | - | 970 ms | 1% | [`LK.txt`](subs/by-country/LK.txt) |
| 🇰🇷 South Korea | 11 | 3.8 Mbps | 501 ms | 1% | [`KR.txt`](subs/by-country/KR.txt) |
| 🇮🇳 India | 8 | 1.9 Mbps | 918 ms | 1% | [`IN.txt`](subs/by-country/IN.txt) |
| 🇪🇪 Estonia | 6 | 2.3 Mbps | 902 ms | 1% | [`EE.txt`](subs/by-country/EE.txt) |
| 🇪🇸 Spain | 5 | 4.7 Mbps | 699 ms | 0% | [`ES.txt`](subs/by-country/ES.txt) |
| 🇷🇺 Russia | 5 | 3.7 Mbps | 870 ms | 0% | [`RU.txt`](subs/by-country/RU.txt) |
| 🇦🇹 Austria | 4 | 3.4 Mbps | 558 ms | 0% | [`AT.txt`](subs/by-country/AT.txt) |
| 🇦🇪 UAE | 4 | 3.2 Mbps | 1040 ms | 0% | [`AE.txt`](subs/by-country/AE.txt) |
| 🇦🇺 Australia | 3 | 5.9 Mbps | 657 ms | 0% | [`AU.txt`](subs/by-country/AU.txt) |
| 🇧🇷 Brazil | 3 | 4.8 Mbps | 765 ms | 0% | [`BR.txt`](subs/by-country/BR.txt) |
| 🇱🇻 Latvia | 3 | 2.8 Mbps | 745 ms | 0% | [`LV.txt`](subs/by-country/LV.txt) |
| 🇹🇷 Turkey | 3 | 3.3 Mbps | 674 ms | 0% | [`TR.txt`](subs/by-country/TR.txt) |
| 🇧🇬 Bulgaria | 3 | 4.6 Mbps | 835 ms | 0% | [`BG.txt`](subs/by-country/BG.txt) |
| 🇹🇼 Taiwan | 3 | 4.3 Mbps | 596 ms | 0% | [`TW.txt`](subs/by-country/TW.txt) |
| 🇻🇳 Vietnam | 3 | 3.9 Mbps | 670 ms | 0% | [`VN.txt`](subs/by-country/VN.txt) |
| 🇭🇷 Croatia | 3 | 3.5 Mbps | 1331 ms | 0% | [`HR.txt`](subs/by-country/HR.txt) |
| 🇰🇿 Kazakhstan | 3 | 2.4 Mbps | 1187 ms | 0% | [`KZ.txt`](subs/by-country/KZ.txt) |
| 🇿🇦 South Africa | 3 | 3.3 Mbps | 1003 ms | 0% | [`ZA.txt`](subs/by-country/ZA.txt) |
| 🇳🇴 Norway | 2 | 5.7 Mbps | 701 ms | 0% | [`NO.txt`](subs/by-country/NO.txt) |
| 🇮🇱 Israel | 2 | 2.5 Mbps | 969 ms | 0% | [`IL.txt`](subs/by-country/IL.txt) |
| 🇱🇹 Lithuania | 2 | 1.8 Mbps | 2824 ms | 0% | [`LT.txt`](subs/by-country/LT.txt) |
| 🇷🇴 Romania | 2 | 1.2 Mbps | 2110 ms | 0% | [`RO.txt`](subs/by-country/RO.txt) |
| 🇨🇳 China | 2 | 1.0 Mbps | 2750 ms | 0% | [`CN.txt`](subs/by-country/CN.txt) |
| 🇲🇽 Mexico | 1 | 9.6 Mbps | 665 ms | 0% | [`MX.txt`](subs/by-country/MX.txt) |
| 🇹🇭 Thailand | 1 | 2.7 Mbps | 1213 ms | 0% | [`TH.txt`](subs/by-country/TH.txt) |
| 🇬🇷 Greece | 1 | 1.1 Mbps | 4213 ms | 0% | [`GR.txt`](subs/by-country/GR.txt) |
| 🇮🇪 Ireland | 1 | - | 402 ms | 0% | [`IE.txt`](subs/by-country/IE.txt) |
| 🇦🇱 AL | 1 | - | 692 ms | 0% | [`AL.txt`](subs/by-country/AL.txt) |

A `??` exit means the geo lookup could not resolve the exit IP. Base64 variants of every country file sit next to them as `<CC>.base64.txt`.

## Protocol distribution

| protocol | tested | alive | working | alive rate |
|----------|-------:|------:|--------:|-----------:|
| `vless` | 2422 | 505 | 476 | 21% |
| `ss` | 704 | 357 | 342 | 51% |
| `vmess` | 1249 | 175 | 169 | 14% |
| `hysteria2` | 72 | 56 | 55 | 78% |
| `trojan` | 72 | 5 | 5 | 7% |
| `socks` | 2 | 2 | 2 | 100% |
| `http` | 2 | 0 | 0 | 0% |

Per-protocol working lists: [`subs/by-proto/`](subs/by-proto/) (one `vless.txt`, `vmess.txt`, ... per protocol, plus `.base64.txt` variants).

## Engine breakdown

Which core verified each working proxy. The engine fallback means a proxy that failed on its primary core got a second chance on the other one.

| engine | working | note |
|--------|--------:|------|
| Xray-core | 884 | [`allxray.txt`](subs/by-engine/allxray.txt) |
| sing-box | 163 | [`allsingbox.txt`](subs/by-engine/allsingbox.txt) |
| direct (curl) | 2 | plain http/socks, [`alldirect.txt`](subs/by-engine/alldirect.txt) |

## Speed & latency profile

| speed tier | proxies |
|-----------|--------:|
| >= 5 Mbps | 398 |
| 1 - 5 Mbps | 338 |
| 0.25 - 1 Mbps | 70 |
| < 0.25 Mbps | 0 |
| unmeasured | 243 |

Latency (phase-1 HTTPS round trip): median **812 ms**, p90 **4817 ms**. 51 proxies passed connectivity but failed egress verification (leaked the runner IP or broke on the exit check) and are excluded.

## Source health

107 active, 147 auto-retired (10 fetch failures / 10 all-dead runs / 10 days without anything new). Best contributors this run:

| source | kind | tested | alive | new this run |
|--------|------|-------:|------:|-------------:|
| `EV` | url | 995 | 791 | 30 |
| `SK` | url | 934 | 578 | 4098 |
| `NK` | url | 870 | 522 | 0 |
| `HP` | url | 494 | 396 | 38 |
| `EV-VL` | url | 514 | 363 | 2483 |
| `RD-SS` | url | 623 | 317 | 656 |
| `F0` | url | 324 | 290 | 5 |
| `EV-SS` | url | 312 | 278 | 22 |
| `AG-PL` | url | 458 | 247 | 1214 |
| `Ni` | url | 323 | 247 | 18 |
| `AN` | url | 213 | 200 | 6 |
| `HC` | url | 1136 | 199 | 507 |
| `RD-VL` | url | 1849 | 166 | 3421 |
| `ST-VL` | url | 1820 | 147 | 384 |
| `LA` | url | 784 | 133 | 15325 |
| `EV-VM` | url | 141 | 127 | 555 |
| `RD-VM` | url | 556 | 126 | 4346 |
| `HC-SS` | url | 239 | 119 | 16 |
| `SB` | url | 1990 | 112 | 0 |
| `HC-VM` | url | 681 | 106 | 955 |

## History

working per run (last 30): ▆▇█████████████▇▇█▇██████▇▇███

| date (UTC) | tested | alive | working | avg ↓ | max ↓ | avg ↑ | clean |
|------------|-------:|------:|--------:|----:|----:|----:|------:|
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
| 2026-11-24 03:38 | 4517 | 1065 | 1017 | 10.5M | 138.1M | - | - |

## Subscription files

Everything under [`subs/`](subs/) is regenerated every run. Plain lists are one proxy URI per line; `.base64.txt` variants are the same list base64-encoded for clients that need the classic sub format.

| file | contents | direct subscription URL |
|------|----------|--------------------------|
| [`all.txt`](subs/all.txt) | ALL working proxies, ranked by speed (1049) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.txt` |
| [`all.base64.txt`](subs/all.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/all.base64.txt` |
| [`top150.txt`](subs/top150.txt) | top 150 ranked (150) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.txt` |
| [`top150.base64.txt`](subs/top150.base64.txt) | same, base64 | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/top150.base64.txt` |
| [`by-proto/`](subs/by-proto/) | one list per protocol (6 protocols) | ...`/subs/by-proto/<proto>.txt` |
| [`by-engine/allxray.txt`](subs/by-engine/allxray.txt) | verified on Xray (884) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allxray.txt` |
| [`by-engine/allsingbox.txt`](subs/by-engine/allsingbox.txt) | verified on sing-box (163) | `https://raw.githubusercontent.com/onlyactions/proxy-scanner/main/subs/by-engine/allsingbox.txt` |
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

The typical aggregator relists whatever it scraped, so 80-95% of entries are dead within hours — this run found **76% unreachable** and **77% unusable** overall. Only tunnels that completed a real HTTPS handshake, returned a verifiable foreign exit IP, and moved a 1 MB download **and** a 512 KB upload through the tunnel are counted as working here.

## Disclaimers

- Free proxies are **public and untrusted**. Anything you send through them can be observed or modified by their operators. Never use them for authentication, payments, or anything sensitive.
- All configs are collected from publicly posted sources (GitHub subscriptions and public Telegram channels); no credentials are guessed or brute-forced. Removal requests: open an issue.
- Availability is transient: the working list is re-verified daily, and past performance never guarantees future availability.

