# Free OpenVPN servers (auto-updated)

Updated **2026-12-16 17:05 UTC** - **9 countries**, **16 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇧🇾 [Belarus](#by) | 1 | 170.5 ms |
| 🇮🇳 [India](#in) | 1 | 233 ms |
| 🇯🇵 [Japan](#jp) | 3 | 100.2 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 133.7 ms |
| 🇳🇱 [Netherlands](#nl) | 1 | 199.7 ms |
| 🇷🇴 [Romania](#ro) | 1 | 139.6 ms |
| 🇷🇺 [Russian Federation](#ru) | 2 | 195.3 ms |
| 🇹🇭 [Thailand](#th) | 3 | 227.5 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 206 ms |

<a id="by"></a>
## 🇧🇾 Belarus

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [BY_46.53.210.243_udp_24085.ovpn](servers/BY/BY_46.53.210.243_udp_24085.ovpn) | udp | 24085 | 170.5 ms | vpngate |

<a id="in"></a>
## 🇮🇳 India

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [IN_49.204.129.130_udp_32178.ovpn](servers/IN/IN_49.204.129.130_udp_32178.ovpn) | udp | 32178 | 233 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.206_tcp_443.ovpn](servers/JP/JP_219.100.37.206_tcp_443.ovpn) | tcp | 443 | 100.2 ms | vpngate |
| 2 | [JP_219.100.37.91_tcp_443.ovpn](servers/JP/JP_219.100.37.91_tcp_443.ovpn) | tcp | 443 | 101.7 ms | vpngate |
| 3 | [JP_219.100.37.212_tcp_443.ovpn](servers/JP/JP_219.100.37.212_tcp_443.ovpn) | tcp | 443 | 105 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_175.202.66.44_tcp_1828.ovpn](servers/KR/KR_175.202.66.44_tcp_1828.ovpn) | tcp | 1828 | 133.7 ms | vpngate |
| 2 | [KR_168.126.13.106_tcp_995.ovpn](servers/KR/KR_168.126.13.106_tcp_995.ovpn) | tcp | 995 | 135.2 ms | vpngate |
| 3 | [KR_211.197.16.167_tcp_995.ovpn](servers/KR/KR_211.197.16.167_tcp_995.ovpn) | tcp | 995 | 137.2 ms | vpngate |

<a id="nl"></a>
## 🇳🇱 Netherlands

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [NL_46.7.178.170_tcp_1956.ovpn](servers/NL/NL_46.7.178.170_tcp_1956.ovpn) | tcp | 1956 | 199.7 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 139.6 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_109.68.187.94_tcp_1695.ovpn](servers/RU/RU_109.68.187.94_tcp_1695.ovpn) | tcp | 1695 | 195.3 ms | vpngate |
| 2 | [RU_176.115.47.221_udp_1289.ovpn](servers/RU/RU_176.115.47.221_udp_1289.ovpn) | udp | 1289 | 197.6 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.86.163_udp_1457.ovpn](servers/TH/TH_27.130.86.163_udp_1457.ovpn) | udp | 1457 | 227.5 ms | vpngate |
| 2 | [TH_49.48.207.212_tcp_1289.ovpn](servers/TH/TH_49.48.207.212_tcp_1289.ovpn) | tcp | 1289 | 228.8 ms | vpngate |
| 3 | [TH_183.89.74.234_udp_1811.ovpn](servers/TH/TH_183.89.74.234_udp_1811.ovpn) | udp | 1811 | 229.6 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_1.54.83.56_tcp_1512.ovpn](servers/VN/VN_1.54.83.56_tcp_1512.ovpn) | tcp | 1512 | 206 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
