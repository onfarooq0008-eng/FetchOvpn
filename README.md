# Free OpenVPN servers (auto-updated)

Updated **2026-12-21 22:34 UTC** - **7 countries**, **13 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 127.5 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 147.4 ms |
| 🇵🇦 [Panama](#pa) | 1 | 217.6 ms |
| 🇷🇸 [Serbia](#rs) | 1 | 158.5 ms |
| 🇹🇭 [Thailand](#th) | 2 | 227.7 ms |
| 🇺🇸 [United States](#us) | 1 | 37.4 ms |
| 🇻🇳 [Viet Nam](#vn) | 2 | 209.8 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.168_tcp_443.ovpn](servers/JP/JP_219.100.37.168_tcp_443.ovpn) | tcp | 443 | 127.5 ms | vpngate |
| 2 | [JP_219.100.37.179_tcp_443.ovpn](servers/JP/JP_219.100.37.179_tcp_443.ovpn) | tcp | 443 | 127.5 ms | vpngate |
| 3 | [JP_219.100.37.50_tcp_443.ovpn](servers/JP/JP_219.100.37.50_tcp_443.ovpn) | tcp | 443 | 127.6 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_121.159.143.36_tcp_995.ovpn](servers/KR/KR_121.159.143.36_tcp_995.ovpn) | tcp | 995 | 147.4 ms | vpngate |
| 2 | [KR_222.109.75.138_tcp_995.ovpn](servers/KR/KR_222.109.75.138_tcp_995.ovpn) | tcp | 995 | 148 ms | vpngate |
| 3 | [KR_175.208.215.225_tcp_995.ovpn](servers/KR/KR_175.208.215.225_tcp_995.ovpn) | tcp | 995 | 148.7 ms | vpngate |

<a id="pa"></a>
## 🇵🇦 Panama

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [PA_179.43.187.14_udp_8377.ovpn](servers/PA/PA_179.43.187.14_udp_8377.ovpn) | udp | 8377 | 217.6 ms | vpngate |

<a id="rs"></a>
## 🇷🇸 Serbia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RS_217.79.148.246_tcp_1541.ovpn](servers/RS/RS_217.79.148.246_tcp_1541.ovpn) | tcp | 1541 | 158.5 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.120.4_udp_1680.ovpn](servers/TH/TH_27.130.120.4_udp_1680.ovpn) | udp | 1680 | 227.7 ms | vpngate |
| 2 | [TH_27.130.6.162_udp_1633.ovpn](servers/TH/TH_27.130.6.162_udp_1633.ovpn) | udp | 1633 | 240 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 37.4 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_115.75.13.5_tcp_1296.ovpn](servers/VN/VN_115.75.13.5_tcp_1296.ovpn) | tcp | 1296 | 209.8 ms | vpngate |
| 2 | [VN_42.118.128.61_udp_44493.ovpn](servers/VN/VN_42.118.128.61_udp_44493.ovpn) | udp | 44493 | 219.8 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
