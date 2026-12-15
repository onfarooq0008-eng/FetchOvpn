# Free OpenVPN servers (auto-updated)

Updated **2026-12-15 11:59 UTC** - **6 countries**, **12 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇨🇷 [Costa Rica](#cr) | 1 | 147.4 ms |
| 🇯🇵 [Japan](#jp) | 3 | 91.6 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 131.1 ms |
| 🇷🇴 [Romania](#ro) | 1 | 148.6 ms |
| 🇷🇺 [Russian Federation](#ru) | 3 | 219.8 ms |
| 🇹🇭 [Thailand](#th) | 1 | 216.9 ms |

<a id="cr"></a>
## 🇨🇷 Costa Rica

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [CR_186.32.194.80_tcp_1257.ovpn](servers/CR/CR_186.32.194.80_tcp_1257.ovpn) | tcp | 1257 | 147.4 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.208_tcp_443.ovpn](servers/JP/JP_219.100.37.208_tcp_443.ovpn) | tcp | 443 | 91.6 ms | vpngate |
| 2 | [JP_219.100.37.85_tcp_443.ovpn](servers/JP/JP_219.100.37.85_tcp_443.ovpn) | tcp | 443 | 96.7 ms | vpngate |
| 3 | [JP_219.100.37.177_tcp_443.ovpn](servers/JP/JP_219.100.37.177_tcp_443.ovpn) | tcp | 443 | 97.4 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_114.200.185.104_tcp_995.ovpn](servers/KR/KR_114.200.185.104_tcp_995.ovpn) | tcp | 995 | 131.1 ms | vpngate |
| 2 | [KR_121.135.6.125_tcp_995.ovpn](servers/KR/KR_121.135.6.125_tcp_995.ovpn) | tcp | 995 | 131.9 ms | vpngate |
| 3 | [KR_14.72.158.13_tcp_1933.ovpn](servers/KR/KR_14.72.158.13_tcp_1933.ovpn) | tcp | 1933 | 132.1 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 148.6 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_217.151.235.177_tcp_1928.ovpn](servers/RU/RU_217.151.235.177_tcp_1928.ovpn) | tcp | 1928 | 219.8 ms | vpngate |
| 2 | [RU_212.20.43.5_tcp_1812.ovpn](servers/RU/RU_212.20.43.5_tcp_1812.ovpn) | tcp | 1812 | 236.1 ms | vpngate |
| 3 | [RU_79.105.231.68_tcp_1728.ovpn](servers/RU/RU_79.105.231.68_tcp_1728.ovpn) | tcp | 1728 | 284.3 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_183.89.107.165_udp_1608.ovpn](servers/TH/TH_183.89.107.165_udp_1608.ovpn) | udp | 1608 | 216.9 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
