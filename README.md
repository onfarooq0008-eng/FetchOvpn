# Free OpenVPN servers (auto-updated)

Updated **2026-12-29 06:58 UTC** - **6 countries**, **13 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 135.4 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 156.7 ms |
| 🇷🇴 [Romania](#ro) | 1 | 144.8 ms |
| 🇹🇭 [Thailand](#th) | 2 | 226.8 ms |
| 🇺🇸 [United States](#us) | 1 | 26.5 ms |
| 🇻🇳 [Viet Nam](#vn) | 3 | 211.1 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_118.156.222.242_tcp_1940.ovpn](servers/JP/JP_118.156.222.242_tcp_1940.ovpn) | tcp | 1940 | 135.4 ms | vpngate |
| 2 | [JP_219.100.37.167_tcp_443.ovpn](servers/JP/JP_219.100.37.167_tcp_443.ovpn) | tcp | 443 | 135.6 ms | vpngate |
| 3 | [JP_36.12.244.203_tcp_1916.ovpn](servers/JP/JP_36.12.244.203_tcp_1916.ovpn) | tcp | 1916 | 135.7 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_106.244.202.130_tcp_1455.ovpn](servers/KR/KR_106.244.202.130_tcp_1455.ovpn) | tcp | 1455 | 156.7 ms | vpngate |
| 2 | [KR_118.34.223.128_tcp_995.ovpn](servers/KR/KR_118.34.223.128_tcp_995.ovpn) | tcp | 995 | 157 ms | vpngate |
| 3 | [KR_121.155.187.242_tcp_1881.ovpn](servers/KR/KR_121.155.187.242_tcp_1881.ovpn) | tcp | 1881 | 157.3 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 144.8 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.215.64_udp_1215.ovpn](servers/TH/TH_27.130.215.64_udp_1215.ovpn) | udp | 1215 | 226.8 ms | vpngate |
| 2 | [TH_27.130.208.158_udp_1316.ovpn](servers/TH/TH_27.130.208.158_udp_1316.ovpn) | udp | 1316 | 229.6 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_72.49.252.75_udp_1431.ovpn](servers/US/US_72.49.252.75_udp_1431.ovpn) | udp | 1431 | 26.5 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_118.68.58.86_tcp_1356.ovpn](servers/VN/VN_118.68.58.86_tcp_1356.ovpn) | tcp | 1356 | 211.1 ms | vpngate |
| 2 | [VN_1.52.150.46_tcp_1684.ovpn](servers/VN/VN_1.52.150.46_tcp_1684.ovpn) | tcp | 1684 | 221.3 ms | vpngate |
| 3 | [VN_113.22.125.144_tcp_1343.ovpn](servers/VN/VN_113.22.125.144_tcp_1343.ovpn) | tcp | 1343 | 224.9 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
