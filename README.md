# Free OpenVPN servers (auto-updated)

Updated **2026-12-19 16:57 UTC** - **7 countries**, **13 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 99.3 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 133.1 ms |
| 🇷🇴 [Romania](#ro) | 1 | 131.4 ms |
| 🇷🇺 [Russian Federation](#ru) | 3 | 198.7 ms |
| 🇹🇭 [Thailand](#th) | 1 | 279 ms |
| 🇹🇼 [Taiwan](#tw) | 1 | 170.4 ms |
| 🇺🇸 [United States](#us) | 1 | 62.2 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.177_tcp_443.ovpn](servers/JP/JP_219.100.37.177_tcp_443.ovpn) | tcp | 443 | 99.3 ms | vpngate |
| 2 | [JP_219.100.37.27_tcp_443.ovpn](servers/JP/JP_219.100.37.27_tcp_443.ovpn) | tcp | 443 | 99.5 ms | vpngate |
| 3 | [JP_219.100.37.28_tcp_443.ovpn](servers/JP/JP_219.100.37.28_tcp_443.ovpn) | tcp | 443 | 99.9 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_175.204.195.177_tcp_1612.ovpn](servers/KR/KR_175.204.195.177_tcp_1612.ovpn) | tcp | 1612 | 133.1 ms | vpngate |
| 2 | [KR_121.154.37.176_tcp_995.ovpn](servers/KR/KR_121.154.37.176_tcp_995.ovpn) | tcp | 995 | 134.9 ms | vpngate |
| 3 | [KR_61.73.152.142_tcp_995.ovpn](servers/KR/KR_61.73.152.142_tcp_995.ovpn) | tcp | 995 | 137.8 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 131.4 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_176.115.47.221_udp_1289.ovpn](servers/RU/RU_176.115.47.221_udp_1289.ovpn) | udp | 1289 | 198.7 ms | vpngate |
| 2 | [RU_178.205.46.152_tcp_1640.ovpn](servers/RU/RU_178.205.46.152_tcp_1640.ovpn) | tcp | 1640 | 206.2 ms | vpngate |
| 3 | [RU_212.164.38.180_udp_5723.ovpn](servers/RU/RU_212.164.38.180_udp_5723.ovpn) | udp | 5723 | 237.4 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.46.14_udp_1932.ovpn](servers/TH/TH_27.130.46.14_udp_1932.ovpn) | udp | 1932 | 279 ms | vpngate |

<a id="tw"></a>
## 🇹🇼 Taiwan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TW_140.111.148.17_tcp_992.ovpn](servers/TW/TW_140.111.148.17_tcp_992.ovpn) | tcp | 992 | 170.4 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 62.2 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
