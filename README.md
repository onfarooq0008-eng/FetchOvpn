# Free OpenVPN servers (auto-updated)

Updated **2026-12-22 22:58 UTC** - **9 countries**, **17 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇧🇾 [Belarus](#by) | 1 | 109.4 ms |
| 🇩🇰 [Denmark](#dk) | 1 | 111.2 ms |
| 🇭🇷 [Croatia (LOCAL Name: Hrvatska)](#hr) | 3 | 131.8 ms |
| 🇯🇵 [Japan](#jp) | 3 | 169.9 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 184.4 ms |
| 🇷🇺 [Russian Federation](#ru) | 1 | 144.3 ms |
| 🇹🇭 [Thailand](#th) | 1 | 266.7 ms |
| 🇺🇸 [United States](#us) | 2 | 21 ms |
| 🇻🇳 [Viet Nam](#vn) | 2 | 223.1 ms |

<a id="by"></a>
## 🇧🇾 Belarus

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [BY_46.53.249.123_udp_19964.ovpn](servers/BY/BY_46.53.249.123_udp_19964.ovpn) | udp | 19964 | 109.4 ms | vpngate |

<a id="dk"></a>
## 🇩🇰 Denmark

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [DK_2.110.193.215_tcp_1739.ovpn](servers/DK/DK_2.110.193.215_tcp_1739.ovpn) | tcp | 1739 | 111.2 ms | vpngate |

<a id="hr"></a>
## 🇭🇷 Croatia (LOCAL Name: Hrvatska)

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HR_150.40.105.7_tcp_443.ovpn](servers/HR/HR_150.40.105.7_tcp_443.ovpn) | tcp | 443 | 131.8 ms | vpngate |
| 2 | [HR_150.40.105.12_tcp_443.ovpn](servers/HR/HR_150.40.105.12_tcp_443.ovpn) | tcp | 443 | 135.2 ms | vpngate |
| 3 | [HR_150.40.105.9_tcp_443.ovpn](servers/HR/HR_150.40.105.9_tcp_443.ovpn) | tcp | 443 | 153.1 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_59.138.6.89_tcp_1615.ovpn](servers/JP/JP_59.138.6.89_tcp_1615.ovpn) | tcp | 1615 | 169.9 ms | vpngate |
| 2 | [JP_126.59.87.77_tcp_1661.ovpn](servers/JP/JP_126.59.87.77_tcp_1661.ovpn) | tcp | 1661 | 171.4 ms | vpngate |
| 3 | [JP_60.125.195.98_tcp_1615.ovpn](servers/JP/JP_60.125.195.98_tcp_1615.ovpn) | tcp | 1615 | 173.8 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_124.216.101.8_tcp_1623.ovpn](servers/KR/KR_124.216.101.8_tcp_1623.ovpn) | tcp | 1623 | 184.4 ms | vpngate |
| 2 | [KR_121.156.82.27_tcp_1648.ovpn](servers/KR/KR_121.156.82.27_tcp_1648.ovpn) | tcp | 1648 | 185.1 ms | vpngate |
| 3 | [KR_61.85.153.157_tcp_1675.ovpn](servers/KR/KR_61.85.153.157_tcp_1675.ovpn) | tcp | 1675 | 186.8 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_185.190.43.32_udp_1195.ovpn](servers/RU/RU_185.190.43.32_udp_1195.ovpn) | udp | 1195 | 144.3 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_58.136.108.240_tcp_1499.ovpn](servers/TH/TH_58.136.108.240_tcp_1499.ovpn) | tcp | 1499 | 266.7 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 21 ms | vpngate |
| 2 | [US_72.188.213.89_tcp_1445.ovpn](servers/US/US_72.188.213.89_tcp_1445.ovpn) | tcp | 1445 | 55.1 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_118.71.62.201_udp_1195.ovpn](servers/VN/VN_118.71.62.201_udp_1195.ovpn) | udp | 1195 | 223.1 ms | vpngate |
| 2 | [VN_42.112.69.108_tcp_1527.ovpn](servers/VN/VN_42.112.69.108_tcp_1527.ovpn) | tcp | 1527 | 875.3 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
