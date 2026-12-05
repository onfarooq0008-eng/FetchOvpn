# Free OpenVPN servers (auto-updated)

Updated **2026-12-05 11:48 UTC** - **4 countries**, **9 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 115.9 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 124.9 ms |
| 🇷🇴 [Romania](#ro) | 1 | 161.3 ms |
| 🇹🇭 [Thailand](#th) | 2 | 221.5 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_153.194.200.162_udp_1265.ovpn](servers/JP/JP_153.194.200.162_udp_1265.ovpn) | udp | 1265 | 115.9 ms | vpngate |
| 2 | [JP_113.150.169.61_udp_1455.ovpn](servers/JP/JP_113.150.169.61_udp_1455.ovpn) | udp | 1455 | 129.4 ms | vpngate |
| 3 | [JP_219.100.37.189_tcp_443.ovpn](servers/JP/JP_219.100.37.189_tcp_443.ovpn) | tcp | 443 | 129.9 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_58.120.105.129_tcp_995.ovpn](servers/KR/KR_58.120.105.129_tcp_995.ovpn) | tcp | 995 | 124.9 ms | vpngate |
| 2 | [KR_219.240.6.118_tcp_1435.ovpn](servers/KR/KR_219.240.6.118_tcp_1435.ovpn) | tcp | 1435 | 130 ms | vpngate |
| 3 | [KR_14.43.64.89_tcp_995.ovpn](servers/KR/KR_14.43.64.89_tcp_995.ovpn) | tcp | 995 | 131.9 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 161.3 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_183.89.76.243_udp_1811.ovpn](servers/TH/TH_183.89.76.243_udp_1811.ovpn) | udp | 1811 | 221.5 ms | vpngate |
| 2 | [TH_183.88.43.32_udp_1687.ovpn](servers/TH/TH_183.88.43.32_udp_1687.ovpn) | udp | 1687 | 231.1 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
