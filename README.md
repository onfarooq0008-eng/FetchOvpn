# Free OpenVPN servers (auto-updated)

Updated **2026-12-04 06:59 UTC** - **9 countries**, **17 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇬🇩 [Grenada](#gd) | 1 | 146 ms |
| 🇮🇩 [Indonesia](#id) | 1 | 215.1 ms |
| 🇯🇵 [Japan](#jp) | 3 | 127.3 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 126 ms |
| 🇲🇾 [Malaysia](#my) | 1 | 198.5 ms |
| 🇷🇴 [Romania](#ro) | 1 | 132.9 ms |
| 🇷🇺 [Russian Federation](#ru) | 3 | 198.4 ms |
| 🇹🇭 [Thailand](#th) | 3 | 220.5 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 182.1 ms |

<a id="gd"></a>
## 🇬🇩 Grenada

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GD_74.122.88.200_tcp_443.ovpn](servers/GD/GD_74.122.88.200_tcp_443.ovpn) | tcp | 443 | 146 ms | vpngate |

<a id="id"></a>
## 🇮🇩 Indonesia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [ID_118.137.222.144_tcp_1550.ovpn](servers/ID/ID_118.137.222.144_tcp_1550.ovpn) | tcp | 1550 | 215.1 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_58.89.76.181_tcp_1931.ovpn](servers/JP/JP_58.89.76.181_tcp_1931.ovpn) | tcp | 1931 | 127.3 ms | vpngate |
| 2 | [JP_60.143.120.123_tcp_1999.ovpn](servers/JP/JP_60.143.120.123_tcp_1999.ovpn) | tcp | 1999 | 129.5 ms | vpngate |
| 3 | [JP_118.241.5.212_udp_1195.ovpn](servers/JP/JP_118.241.5.212_udp_1195.ovpn) | udp | 1195 | 131.5 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_211.177.79.22_tcp_1267.ovpn](servers/KR/KR_211.177.79.22_tcp_1267.ovpn) | tcp | 1267 | 126 ms | vpngate |
| 2 | [KR_220.92.53.186_udp_1275.ovpn](servers/KR/KR_220.92.53.186_udp_1275.ovpn) | udp | 1275 | 130.2 ms | vpngate |
| 3 | [KR_211.224.65.45_tcp_995.ovpn](servers/KR/KR_211.224.65.45_tcp_995.ovpn) | tcp | 995 | 135.7 ms | vpngate |

<a id="my"></a>
## 🇲🇾 Malaysia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [MY_61.6.46.233_tcp_1998.ovpn](servers/MY/MY_61.6.46.233_tcp_1998.ovpn) | tcp | 1998 | 198.5 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 132.9 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_78.81.115.10_tcp_1551.ovpn](servers/RU/RU_78.81.115.10_tcp_1551.ovpn) | tcp | 1551 | 198.4 ms | vpngate |
| 2 | [RU_79.126.118.20_tcp_1705.ovpn](servers/RU/RU_79.126.118.20_tcp_1705.ovpn) | tcp | 1705 | 222.4 ms | vpngate |
| 3 | [RU_2.63.200.248_udp_3794.ovpn](servers/RU/RU_2.63.200.248_udp_3794.ovpn) | udp | 3794 | 238.6 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_183.88.72.20_udp_1577.ovpn](servers/TH/TH_183.88.72.20_udp_1577.ovpn) | udp | 1577 | 220.5 ms | vpngate |
| 2 | [TH_184.82.119.150_tcp_1646.ovpn](servers/TH/TH_184.82.119.150_tcp_1646.ovpn) | tcp | 1646 | 226 ms | vpngate |
| 3 | [TH_223.206.223.0_udp_1930.ovpn](servers/TH/TH_223.206.223.0_udp_1930.ovpn) | udp | 1930 | 364.4 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_113.22.80.182_tcp_1528.ovpn](servers/VN/VN_113.22.80.182_tcp_1528.ovpn) | tcp | 1528 | 182.1 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
