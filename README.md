# Free OpenVPN servers (auto-updated)

Updated **2026-12-05 00:54 UTC** - **7 countries**, **11 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 130.6 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 138.4 ms |
| 🇳🇱 [Netherlands](#nl) | 1 | 192 ms |
| 🇳🇴 [Norway](#no) | 1 | 189 ms |
| 🇵🇱 [Poland](#pl) | 1 | 186 ms |
| 🇷🇴 [Romania](#ro) | 1 | 134.7 ms |
| 🇷🇺 [Russian Federation](#ru) | 1 | 192 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_126.66.183.189_tcp_1409.ovpn](servers/JP/JP_126.66.183.189_tcp_1409.ovpn) | tcp | 1409 | 130.6 ms | vpngate |
| 2 | [JP_219.100.37.25_tcp_443.ovpn](servers/JP/JP_219.100.37.25_tcp_443.ovpn) | tcp | 443 | 131 ms | vpngate |
| 3 | [JP_219.100.37.206_tcp_443.ovpn](servers/JP/JP_219.100.37.206_tcp_443.ovpn) | tcp | 443 | 131.1 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_59.15.129.198_tcp_1551.ovpn](servers/KR/KR_59.15.129.198_tcp_1551.ovpn) | tcp | 1551 | 138.4 ms | vpngate |
| 2 | [KR_175.123.66.109_tcp_995.ovpn](servers/KR/KR_175.123.66.109_tcp_995.ovpn) | tcp | 995 | 144.1 ms | vpngate |
| 3 | [KR_121.165.121.91_tcp_995.ovpn](servers/KR/KR_121.165.121.91_tcp_995.ovpn) | tcp | 995 | 145.6 ms | vpngate |

<a id="nl"></a>
## 🇳🇱 Netherlands

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [NL_217.120.147.214_tcp_1574.ovpn](servers/NL/NL_217.120.147.214_tcp_1574.ovpn) | tcp | 1574 | 192 ms | vpngate |

<a id="no"></a>
## 🇳🇴 Norway

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [NO_84.49.148.241_tcp_1718.ovpn](servers/NO/NO_84.49.148.241_tcp_1718.ovpn) | tcp | 1718 | 189 ms | vpngate |

<a id="pl"></a>
## 🇵🇱 Poland

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [PL_83.9.100.82_tcp_1345.ovpn](servers/PL/PL_83.9.100.82_tcp_1345.ovpn) | tcp | 1345 | 186 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 134.7 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_95.24.183.250_udp_1756.ovpn](servers/RU/RU_95.24.183.250_udp_1756.ovpn) | udp | 1756 | 192 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
