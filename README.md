# Free OpenVPN servers (auto-updated)

Updated **2026-12-26 21:43 UTC** - **10 countries**, **15 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇦🇷 [Argentina](#ar) | 1 | 174.8 ms |
| 🇬🇧 [United Kingdom](#gb) | 1 | 204 ms |
| 🇭🇷 [Croatia (LOCAL Name: Hrvatska)](#hr) | 1 | 153.7 ms |
| 🇯🇵 [Japan](#jp) | 3 | 135.5 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 156.9 ms |
| 🇲🇽 [Mexico](#mx) | 1 | 65.7 ms |
| 🇳🇱 [Netherlands](#nl) | 1 | 109.6 ms |
| 🇵🇦 [Panama](#pa) | 2 | 103.1 ms |
| 🇷🇴 [Romania](#ro) | 1 | 144.5 ms |
| 🇸🇬 [Singapore](#sg) | 1 | 214.5 ms |

<a id="ar"></a>
## 🇦🇷 Argentina

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [AR_181.116.252.0_udp_3656.ovpn](servers/AR/AR_181.116.252.0_udp_3656.ovpn) | udp | 3656 | 174.8 ms | vpngate |

<a id="gb"></a>
## 🇬🇧 United Kingdom

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GB_109.122.3.231_udp_29243.ovpn](servers/GB/GB_109.122.3.231_udp_29243.ovpn) | udp | 29243 | 204 ms | vpngate |

<a id="hr"></a>
## 🇭🇷 Croatia (LOCAL Name: Hrvatska)

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HR_150.40.105.12_tcp_443.ovpn](servers/HR/HR_150.40.105.12_tcp_443.ovpn) | tcp | 443 | 153.7 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_131.147.221.99_udp_1195.ovpn](servers/JP/JP_131.147.221.99_udp_1195.ovpn) | udp | 1195 | 135.5 ms | vpngate |
| 2 | [JP_219.100.37.28_tcp_443.ovpn](servers/JP/JP_219.100.37.28_tcp_443.ovpn) | tcp | 443 | 135.7 ms | vpngate |
| 3 | [JP_219.100.37.106_tcp_443.ovpn](servers/JP/JP_219.100.37.106_tcp_443.ovpn) | tcp | 443 | 135.8 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_121.156.82.27_tcp_1648.ovpn](servers/KR/KR_121.156.82.27_tcp_1648.ovpn) | tcp | 1648 | 156.9 ms | vpngate |
| 2 | [KR_211.63.204.240_tcp_1597.ovpn](servers/KR/KR_211.63.204.240_tcp_1597.ovpn) | tcp | 1597 | 157 ms | vpngate |
| 3 | [KR_14.47.68.46_tcp_1215.ovpn](servers/KR/KR_14.47.68.46_tcp_1215.ovpn) | tcp | 1215 | 157.1 ms | vpngate |

<a id="mx"></a>
## 🇲🇽 Mexico

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [MX_189.228.57.97_tcp_1564.ovpn](servers/MX/MX_189.228.57.97_tcp_1564.ovpn) | tcp | 1564 | 65.7 ms | vpngate |

<a id="nl"></a>
## 🇳🇱 Netherlands

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [NL_193.7.203.190_tcp_443.ovpn](servers/NL/NL_193.7.203.190_tcp_443.ovpn) | tcp | 443 | 109.6 ms | vpngate |

<a id="pa"></a>
## 🇵🇦 Panama

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [PA_186.74.138.23_tcp_1941.ovpn](servers/PA/PA_186.74.138.23_tcp_1941.ovpn) | tcp | 1941 | 103.1 ms | vpngate |
| 2 | [PA_179.43.187.14_udp_16014.ovpn](servers/PA/PA_179.43.187.14_udp_16014.ovpn) | udp | 16014 | 195.6 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 144.5 ms | vpngate |

<a id="sg"></a>
## 🇸🇬 Singapore

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [SG_118.200.133.91_tcp_1990.ovpn](servers/SG/SG_118.200.133.91_tcp_1990.ovpn) | tcp | 1990 | 214.5 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
