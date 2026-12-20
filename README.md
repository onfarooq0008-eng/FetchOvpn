# Free OpenVPN servers (auto-updated)

Updated **2026-12-20 12:00 UTC** - **9 countries**, **15 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇬🇧 [United Kingdom](#gb) | 1 | 226.1 ms |
| 🇯🇵 [Japan](#jp) | 3 | 158.6 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 181.2 ms |
| 🇳🇿 [New Zealand](#nz) | 1 | 181.1 ms |
| 🇷🇺 [Russian Federation](#ru) | 1 | 223.9 ms |
| 🇹🇭 [Thailand](#th) | 1 | 250.2 ms |
| 🇹🇼 [Taiwan](#tw) | 1 | 201.2 ms |
| 🇺🇸 [United States](#us) | 2 | 20.6 ms |
| 🇻🇳 [Viet Nam](#vn) | 2 | 242.4 ms |

<a id="gb"></a>
## 🇬🇧 United Kingdom

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GB_109.122.3.231_udp_51801.ovpn](servers/GB/GB_109.122.3.231_udp_51801.ovpn) | udp | 51801 | 226.1 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.127_tcp_443.ovpn](servers/JP/JP_219.100.37.127_tcp_443.ovpn) | tcp | 443 | 158.6 ms | vpngate |
| 2 | [JP_219.100.37.185_tcp_443.ovpn](servers/JP/JP_219.100.37.185_tcp_443.ovpn) | tcp | 443 | 159 ms | vpngate |
| 3 | [JP_219.100.37.6_tcp_443.ovpn](servers/JP/JP_219.100.37.6_tcp_443.ovpn) | tcp | 443 | 159.1 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_211.198.239.248_tcp_1821.ovpn](servers/KR/KR_211.198.239.248_tcp_1821.ovpn) | tcp | 1821 | 181.2 ms | vpngate |
| 2 | [KR_221.149.211.116_tcp_1597.ovpn](servers/KR/KR_221.149.211.116_tcp_1597.ovpn) | tcp | 1597 | 182.3 ms | vpngate |
| 3 | [KR_1.227.69.194_tcp_1960.ovpn](servers/KR/KR_1.227.69.194_tcp_1960.ovpn) | tcp | 1960 | 182.3 ms | vpngate |

<a id="nz"></a>
## 🇳🇿 New Zealand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [NZ_203.109.204.188_udp_1195.ovpn](servers/NZ/NZ_203.109.204.188_udp_1195.ovpn) | udp | 1195 | 181.1 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_217.150.73.45_udp_10103.ovpn](servers/RU/RU_217.150.73.45_udp_10103.ovpn) | udp | 10103 | 223.9 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_183.89.25.39_tcp_1905.ovpn](servers/TH/TH_183.89.25.39_tcp_1905.ovpn) | tcp | 1905 | 250.2 ms | vpngate |

<a id="tw"></a>
## 🇹🇼 Taiwan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TW_140.111.148.17_tcp_992.ovpn](servers/TW/TW_140.111.148.17_tcp_992.ovpn) | tcp | 992 | 201.2 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 20.6 ms | vpngate |
| 2 | [US_128.211.249.131_udp_1195.ovpn](servers/US/US_128.211.249.131_udp_1195.ovpn) | udp | 1195 | 23.5 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_113.22.127.228_tcp_1317.ovpn](servers/VN/VN_113.22.127.228_tcp_1317.ovpn) | tcp | 1317 | 242.4 ms | vpngate |
| 2 | [VN_118.68.164.154_tcp_1443.ovpn](servers/VN/VN_118.68.164.154_tcp_1443.ovpn) | tcp | 1443 | 242.7 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
