# Free OpenVPN servers (auto-updated)

Updated **2026-12-14 13:56 UTC** - **7 countries**, **15 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 100 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 131.9 ms |
| 🇳🇱 [Netherlands](#nl) | 1 | 202.6 ms |
| 🇷🇴 [Romania](#ro) | 1 | 132.1 ms |
| 🇷🇺 [Russian Federation](#ru) | 3 | 201.9 ms |
| 🇹🇭 [Thailand](#th) | 3 | 205.8 ms |
| 🇺🇸 [United States](#us) | 1 | 44 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.27_tcp_443.ovpn](servers/JP/JP_219.100.37.27_tcp_443.ovpn) | tcp | 443 | 100 ms | vpngate |
| 2 | [JP_219.100.37.28_tcp_443.ovpn](servers/JP/JP_219.100.37.28_tcp_443.ovpn) | tcp | 443 | 104.1 ms | vpngate |
| 3 | [JP_219.100.37.178_tcp_443.ovpn](servers/JP/JP_219.100.37.178_tcp_443.ovpn) | tcp | 443 | 104.4 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_175.123.66.109_tcp_995.ovpn](servers/KR/KR_175.123.66.109_tcp_995.ovpn) | tcp | 995 | 131.9 ms | vpngate |
| 2 | [KR_211.57.221.188_tcp_995.ovpn](servers/KR/KR_211.57.221.188_tcp_995.ovpn) | tcp | 995 | 134.6 ms | vpngate |
| 3 | [KR_58.127.236.242_tcp_1727.ovpn](servers/KR/KR_58.127.236.242_tcp_1727.ovpn) | tcp | 1727 | 141.5 ms | vpngate |

<a id="nl"></a>
## 🇳🇱 Netherlands

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [NL_46.7.178.170_tcp_1956.ovpn](servers/NL/NL_46.7.178.170_tcp_1956.ovpn) | tcp | 1956 | 202.6 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 132.1 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_109.68.187.94_tcp_1661.ovpn](servers/RU/RU_109.68.187.94_tcp_1661.ovpn) | tcp | 1661 | 201.9 ms | vpngate |
| 2 | [RU_77.35.136.124_tcp_1280.ovpn](servers/RU/RU_77.35.136.124_tcp_1280.ovpn) | tcp | 1280 | 298.4 ms | vpngate |
| 3 | [RU_77.35.53.52_tcp_1751.ovpn](servers/RU/RU_77.35.53.52_tcp_1751.ovpn) | tcp | 1751 | 300.4 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.46.35_udp_1716.ovpn](servers/TH/TH_27.130.46.35_udp_1716.ovpn) | udp | 1716 | 205.8 ms | vpngate |
| 2 | [TH_183.89.74.244_udp_1980.ovpn](servers/TH/TH_183.89.74.244_udp_1980.ovpn) | udp | 1980 | 219.8 ms | vpngate |
| 3 | [TH_27.130.47.4_udp_1290.ovpn](servers/TH/TH_27.130.47.4_udp_1290.ovpn) | udp | 1290 | 221.6 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_104.180.13.158_udp_1511.ovpn](servers/US/US_104.180.13.158_udp_1511.ovpn) | udp | 1511 | 44 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
