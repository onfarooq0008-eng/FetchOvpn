# Free OpenVPN servers (auto-updated)

Updated **2026-12-22 06:37 UTC** - **8 countries**, **15 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇬🇧 [United Kingdom](#gb) | 1 | 164.7 ms |
| 🇯🇵 [Japan](#jp) | 3 | 100.5 ms |
| 🇰🇬 [Kyrgyzstan](#kg) | 1 | 227.4 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 123.8 ms |
| 🇵🇪 [Peru](#pe) | 1 | 185.4 ms |
| 🇷🇺 [Russian Federation](#ru) | 1 | 203.2 ms |
| 🇹🇭 [Thailand](#th) | 3 | 186.9 ms |
| 🇺🇸 [United States](#us) | 2 | 50.4 ms |

<a id="gb"></a>
## 🇬🇧 United Kingdom

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GB_109.122.3.231_udp_65336.ovpn](servers/GB/GB_109.122.3.231_udp_65336.ovpn) | udp | 65336 | 164.7 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.59_tcp_443.ovpn](servers/JP/JP_219.100.37.59_tcp_443.ovpn) | tcp | 443 | 100.5 ms | vpngate |
| 2 | [JP_219.100.37.102_tcp_443.ovpn](servers/JP/JP_219.100.37.102_tcp_443.ovpn) | tcp | 443 | 100.5 ms | vpngate |
| 3 | [JP_219.100.37.29_tcp_443.ovpn](servers/JP/JP_219.100.37.29_tcp_443.ovpn) | tcp | 443 | 100.6 ms | vpngate |

<a id="kg"></a>
## 🇰🇬 Kyrgyzstan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KG_213.109.64.130_tcp_1194.ovpn](servers/KG/KG_213.109.64.130_tcp_1194.ovpn) | tcp | 1194 | 227.4 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_183.98.22.140_tcp_1810.ovpn](servers/KR/KR_183.98.22.140_tcp_1810.ovpn) | tcp | 1810 | 123.8 ms | vpngate |
| 2 | [KR_220.94.59.166_tcp_995.ovpn](servers/KR/KR_220.94.59.166_tcp_995.ovpn) | tcp | 995 | 124 ms | vpngate |
| 3 | [KR_14.43.106.184_tcp_1303.ovpn](servers/KR/KR_14.43.106.184_tcp_1303.ovpn) | tcp | 1303 | 124.4 ms | vpngate |

<a id="pe"></a>
## 🇵🇪 Peru

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [PE_38.25.50.0_udp_1370.ovpn](servers/PE/PE_38.25.50.0_udp_1370.ovpn) | udp | 1370 | 185.4 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_94.229.18.171_udp_4363.ovpn](servers/RU/RU_94.229.18.171_udp_4363.ovpn) | udp | 4363 | 203.2 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.46.135_udp_1546.ovpn](servers/TH/TH_27.130.46.135_udp_1546.ovpn) | udp | 1546 | 186.9 ms | vpngate |
| 2 | [TH_183.88.6.150_udp_9874.ovpn](servers/TH/TH_183.88.6.150_udp_9874.ovpn) | udp | 9874 | 188.5 ms | vpngate |
| 3 | [TH_183.88.15.93_udp_1782.ovpn](servers/TH/TH_183.88.15.93_udp_1782.ovpn) | udp | 1782 | 189.6 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 50.4 ms | vpngate |
| 2 | [US_172.248.247.17_tcp_1431.ovpn](servers/US/US_172.248.247.17_tcp_1431.ovpn) | tcp | 1431 | 82.7 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
