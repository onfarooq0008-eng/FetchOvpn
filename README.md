# Free OpenVPN servers (auto-updated)

Updated **2026-12-07 13:08 UTC** - **6 countries**, **14 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 109.9 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 130.7 ms |
| 🇷🇺 [Russian Federation](#ru) | 3 | 190.5 ms |
| 🇹🇭 [Thailand](#th) | 3 | 207.5 ms |
| 🇺🇸 [United States](#us) | 1 | 63.2 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 202.7 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_131.147.221.99_udp_1195.ovpn](servers/JP/JP_131.147.221.99_udp_1195.ovpn) | udp | 1195 | 109.9 ms | vpngate |
| 2 | [JP_219.100.37.5_tcp_443.ovpn](servers/JP/JP_219.100.37.5_tcp_443.ovpn) | tcp | 443 | 111 ms | vpngate |
| 3 | [JP_219.100.37.187_tcp_443.ovpn](servers/JP/JP_219.100.37.187_tcp_443.ovpn) | tcp | 443 | 111.3 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_59.27.95.241_tcp_995.ovpn](servers/KR/KR_59.27.95.241_tcp_995.ovpn) | tcp | 995 | 130.7 ms | vpngate |
| 2 | [KR_175.213.105.116_tcp_995.ovpn](servers/KR/KR_175.213.105.116_tcp_995.ovpn) | tcp | 995 | 130.9 ms | vpngate |
| 3 | [KR_121.166.129.222_tcp_995.ovpn](servers/KR/KR_121.166.129.222_tcp_995.ovpn) | tcp | 995 | 131.4 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_94.242.168.40_udp_2098.ovpn](servers/RU/RU_94.242.168.40_udp_2098.ovpn) | udp | 2098 | 190.5 ms | vpngate |
| 2 | [RU_84.42.76.219_udp_3280.ovpn](servers/RU/RU_84.42.76.219_udp_3280.ovpn) | udp | 3280 | 196.6 ms | vpngate |
| 3 | [RU_46.50.208.3_tcp_1400.ovpn](servers/RU/RU_46.50.208.3_tcp_1400.ovpn) | tcp | 1400 | 217.9 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.17.138_udp_1358.ovpn](servers/TH/TH_27.130.17.138_udp_1358.ovpn) | udp | 1358 | 207.5 ms | vpngate |
| 2 | [TH_58.136.229.98_tcp_1257.ovpn](servers/TH/TH_58.136.229.98_tcp_1257.ovpn) | tcp | 1257 | 208.5 ms | vpngate |
| 3 | [TH_223.205.216.64_udp_1893.ovpn](servers/TH/TH_223.205.216.64_udp_1893.ovpn) | udp | 1893 | 213.9 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_38.71.123.196_tcp_1363.ovpn](servers/US/US_38.71.123.196_tcp_1363.ovpn) | tcp | 1363 | 63.2 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_1.54.30.242_tcp_1512.ovpn](servers/VN/VN_1.54.30.242_tcp_1512.ovpn) | tcp | 1512 | 202.7 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
