# Free OpenVPN servers (auto-updated)

Updated **2027-01-01 17:18 UTC** - **6 countries**, **12 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇬🇩 [Grenada](#gd) | 1 | 93 ms |
| 🇭🇺 [Hungary](#hu) | 1 | 115.3 ms |
| 🇯🇵 [Japan](#jp) | 3 | 170.3 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 185.7 ms |
| 🇷🇴 [Romania](#ro) | 1 | 190.7 ms |
| 🇹🇭 [Thailand](#th) | 3 | 247 ms |

<a id="gd"></a>
## 🇬🇩 Grenada

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GD_74.122.88.200_tcp_443.ovpn](servers/GD/GD_74.122.88.200_tcp_443.ovpn) | tcp | 443 | 93 ms | vpngate |

<a id="hu"></a>
## 🇭🇺 Hungary

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HU_87.97.117.243_udp_1195.ovpn](servers/HU/HU_87.97.117.243_udp_1195.ovpn) | udp | 1195 | 115.3 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_159.28.242.14_tcp_1856.ovpn](servers/JP/JP_159.28.242.14_tcp_1856.ovpn) | tcp | 1856 | 170.3 ms | vpngate |
| 2 | [JP_114.164.110.198_tcp_1674.ovpn](servers/JP/JP_114.164.110.198_tcp_1674.ovpn) | tcp | 1674 | 171 ms | vpngate |
| 3 | [JP_59.138.72.186_tcp_1481.ovpn](servers/JP/JP_59.138.72.186_tcp_1481.ovpn) | tcp | 1481 | 171.9 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_14.39.88.203_tcp_1424.ovpn](servers/KR/KR_14.39.88.203_tcp_1424.ovpn) | tcp | 1424 | 185.7 ms | vpngate |
| 2 | [KR_1.224.241.184_tcp_995.ovpn](servers/KR/KR_1.224.241.184_tcp_995.ovpn) | tcp | 995 | 186.9 ms | vpngate |
| 3 | [KR_211.228.72.161_tcp_995.ovpn](servers/KR/KR_211.228.72.161_tcp_995.ovpn) | tcp | 995 | 187.3 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 190.7 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.32.222_udp_1262.ovpn](servers/TH/TH_27.130.32.222_udp_1262.ovpn) | udp | 1262 | 247 ms | vpngate |
| 2 | [TH_27.130.72.21_udp_1541.ovpn](servers/TH/TH_27.130.72.21_udp_1541.ovpn) | udp | 1541 | 254.3 ms | vpngate |
| 3 | [TH_183.89.105.130_udp_1608.ovpn](servers/TH/TH_183.89.105.130_udp_1608.ovpn) | udp | 1608 | 260.1 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
