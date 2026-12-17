# Free OpenVPN servers (auto-updated)

Updated **2026-12-17 19:42 UTC** - **8 countries**, **16 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇭🇷 [Croatia (LOCAL Name: Hrvatska)](#hr) | 3 | 190.7 ms |
| 🇯🇵 [Japan](#jp) | 3 | 99.9 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 132.8 ms |
| 🇷🇴 [Romania](#ro) | 1 | 131.3 ms |
| 🇷🇺 [Russian Federation](#ru) | 2 | 235.5 ms |
| 🇹🇭 [Thailand](#th) | 2 | 223.9 ms |
| 🇺🇸 [United States](#us) | 1 | 62.9 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 180.2 ms |

<a id="hr"></a>
## 🇭🇷 Croatia (LOCAL Name: Hrvatska)

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HR_150.40.105.20_tcp_443.ovpn](servers/HR/HR_150.40.105.20_tcp_443.ovpn) | tcp | 443 | 190.7 ms | vpngate |
| 2 | [HR_150.40.105.13_tcp_443.ovpn](servers/HR/HR_150.40.105.13_tcp_443.ovpn) | tcp | 443 | 191.1 ms | vpngate |
| 3 | [HR_150.40.105.24_tcp_443.ovpn](servers/HR/HR_150.40.105.24_tcp_443.ovpn) | tcp | 443 | 192.9 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.193_tcp_443.ovpn](servers/JP/JP_219.100.37.193_tcp_443.ovpn) | tcp | 443 | 99.9 ms | vpngate |
| 2 | [JP_219.100.37.208_tcp_443.ovpn](servers/JP/JP_219.100.37.208_tcp_443.ovpn) | tcp | 443 | 100.2 ms | vpngate |
| 3 | [JP_219.100.37.171_tcp_443.ovpn](servers/JP/JP_219.100.37.171_tcp_443.ovpn) | tcp | 443 | 108.9 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_118.42.53.222_tcp_995.ovpn](servers/KR/KR_118.42.53.222_tcp_995.ovpn) | tcp | 995 | 132.8 ms | vpngate |
| 2 | [KR_119.195.5.247_tcp_995.ovpn](servers/KR/KR_119.195.5.247_tcp_995.ovpn) | tcp | 995 | 133.4 ms | vpngate |
| 3 | [KR_59.8.32.44_tcp_1353.ovpn](servers/KR/KR_59.8.32.44_tcp_1353.ovpn) | tcp | 1353 | 133.8 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 131.3 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_176.50.50.92_tcp_1842.ovpn](servers/RU/RU_176.50.50.92_tcp_1842.ovpn) | tcp | 1842 | 235.5 ms | vpngate |
| 2 | [RU_109.68.187.94_tcp_1661.ovpn](servers/RU/RU_109.68.187.94_tcp_1661.ovpn) | tcp | 1661 | 276.5 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.17.158_udp_1521.ovpn](servers/TH/TH_27.130.17.158_udp_1521.ovpn) | udp | 1521 | 223.9 ms | vpngate |
| 2 | [TH_27.130.16.15_udp_1588.ovpn](servers/TH/TH_27.130.16.15_udp_1588.ovpn) | udp | 1588 | 236.6 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_5555.ovpn](servers/US/US_64.44.31.151_tcp_5555.ovpn) | tcp | 5555 | 62.9 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_1.55.162.58_udp_1592.ovpn](servers/VN/VN_1.55.162.58_udp_1592.ovpn) | udp | 1592 | 180.2 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
