# Free OpenVPN servers (auto-updated)

Updated **2026-12-31 14:27 UTC** - **6 countries**, **12 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇬🇧 [United Kingdom](#gb) | 1 | 89.8 ms |
| 🇯🇵 [Japan](#jp) | 3 | 158.3 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 180.8 ms |
| 🇷🇴 [Romania](#ro) | 1 | 167.9 ms |
| 🇹🇭 [Thailand](#th) | 2 | 245.5 ms |
| 🇺🇸 [United States](#us) | 2 | 20.8 ms |

<a id="gb"></a>
## 🇬🇧 United Kingdom

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GB_86.149.25.118_tcp_1731.ovpn](servers/GB/GB_86.149.25.118_tcp_1731.ovpn) | tcp | 1731 | 89.8 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_147.192.42.21_tcp_1932.ovpn](servers/JP/JP_147.192.42.21_tcp_1932.ovpn) | tcp | 1932 | 158.3 ms | vpngate |
| 2 | [JP_36.12.244.203_tcp_1916.ovpn](servers/JP/JP_36.12.244.203_tcp_1916.ovpn) | tcp | 1916 | 158.5 ms | vpngate |
| 3 | [JP_59.138.185.144_tcp_1305.ovpn](servers/JP/JP_59.138.185.144_tcp_1305.ovpn) | tcp | 1305 | 160 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_119.192.210.134_tcp_1403.ovpn](servers/KR/KR_119.192.210.134_tcp_1403.ovpn) | tcp | 1403 | 180.8 ms | vpngate |
| 2 | [KR_221.161.109.10_tcp_995.ovpn](servers/KR/KR_221.161.109.10_tcp_995.ovpn) | tcp | 995 | 182.8 ms | vpngate |
| 3 | [KR_112.186.230.96_tcp_1434.ovpn](servers/KR/KR_112.186.230.96_tcp_1434.ovpn) | tcp | 1434 | 182.9 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 167.9 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.32.222_udp_1262.ovpn](servers/TH/TH_27.130.32.222_udp_1262.ovpn) | udp | 1262 | 245.5 ms | vpngate |
| 2 | [TH_27.130.75.194_tcp_1873.ovpn](servers/TH/TH_27.130.75.194_tcp_1873.ovpn) | tcp | 1873 | 246.6 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 20.8 ms | vpngate |
| 2 | [US_47.149.127.50_tcp_1841.ovpn](servers/US/US_47.149.127.50_tcp_1841.ovpn) | tcp | 1841 | 67.1 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
