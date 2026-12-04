# Free OpenVPN servers (auto-updated)

Updated **2026-12-04 17:54 UTC** - **6 countries**, **12 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 128.4 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 130.7 ms |
| 🇷🇴 [Romania](#ro) | 1 | 138.3 ms |
| 🇷🇺 [Russian Federation](#ru) | 3 | 208.6 ms |
| 🇹🇭 [Thailand](#th) | 1 | 220.6 ms |
| 🇻🇪 [Venezuela](#ve) | 1 | 130.7 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_60.36.27.254_tcp_1601.ovpn](servers/JP/JP_60.36.27.254_tcp_1601.ovpn) | tcp | 1601 | 128.4 ms | vpngate |
| 2 | [JP_126.125.123.228_udp_1401.ovpn](servers/JP/JP_126.125.123.228_udp_1401.ovpn) | udp | 1401 | 129.4 ms | vpngate |
| 3 | [JP_219.100.37.194_tcp_443.ovpn](servers/JP/JP_219.100.37.194_tcp_443.ovpn) | tcp | 443 | 131 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_118.222.41.172_tcp_1410.ovpn](servers/KR/KR_118.222.41.172_tcp_1410.ovpn) | tcp | 1410 | 130.7 ms | vpngate |
| 2 | [KR_58.123.250.75_tcp_1401.ovpn](servers/KR/KR_58.123.250.75_tcp_1401.ovpn) | tcp | 1401 | 134.2 ms | vpngate |
| 3 | [KR_14.47.68.46_tcp_1215.ovpn](servers/KR/KR_14.47.68.46_tcp_1215.ovpn) | tcp | 1215 | 134.6 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 138.3 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_109.124.226.120_udp_10705.ovpn](servers/RU/RU_109.124.226.120_udp_10705.ovpn) | udp | 10705 | 208.6 ms | vpngate |
| 2 | [RU_212.20.43.5_tcp_1812.ovpn](servers/RU/RU_212.20.43.5_tcp_1812.ovpn) | tcp | 1812 | 233.9 ms | vpngate |
| 3 | [RU_213.129.44.61_tcp_1465.ovpn](servers/RU/RU_213.129.44.61_tcp_1465.ovpn) | tcp | 1465 | 292.3 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.39.166_udp_1806.ovpn](servers/TH/TH_27.130.39.166_udp_1806.ovpn) | udp | 1806 | 220.6 ms | vpngate |

<a id="ve"></a>
## 🇻🇪 Venezuela

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VE_154.23.118.141_tcp_995.ovpn](servers/VE/VE_154.23.118.141_tcp_995.ovpn) | tcp | 995 | 130.7 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
