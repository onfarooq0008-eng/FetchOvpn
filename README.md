# Free OpenVPN servers (auto-updated)

Updated **2026-12-05 20:23 UTC** - **8 countries**, **12 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇬🇧 [United Kingdom](#gb) | 1 | 148.1 ms |
| 🇯🇵 [Japan](#jp) | 3 | 110.2 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 130.9 ms |
| 🇷🇺 [Russian Federation](#ru) | 1 | 207.1 ms |
| 🇸🇪 [Sweden](#se) | 1 | 153.1 ms |
| 🇺🇦 [Ukraine](#ua) | 1 | 164.3 ms |
| 🇺🇸 [United States](#us) | 1 | 100.1 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 207.6 ms |

<a id="gb"></a>
## 🇬🇧 United Kingdom

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GB_86.18.150.218_tcp_1752.ovpn](servers/GB/GB_86.18.150.218_tcp_1752.ovpn) | tcp | 1752 | 148.1 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_118.154.64.54_tcp_1948.ovpn](servers/JP/JP_118.154.64.54_tcp_1948.ovpn) | tcp | 1948 | 110.2 ms | vpngate |
| 2 | [JP_219.100.37.60_tcp_443.ovpn](servers/JP/JP_219.100.37.60_tcp_443.ovpn) | tcp | 443 | 111.1 ms | vpngate |
| 3 | [JP_219.100.37.23_tcp_443.ovpn](servers/JP/JP_219.100.37.23_tcp_443.ovpn) | tcp | 443 | 111.1 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_118.42.53.222_tcp_995.ovpn](servers/KR/KR_118.42.53.222_tcp_995.ovpn) | tcp | 995 | 130.9 ms | vpngate |
| 2 | [KR_59.6.114.202_tcp_1941.ovpn](servers/KR/KR_59.6.114.202_tcp_1941.ovpn) | tcp | 1941 | 131 ms | vpngate |
| 3 | [KR_121.174.37.76_tcp_995.ovpn](servers/KR/KR_121.174.37.76_tcp_995.ovpn) | tcp | 995 | 131.2 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_188.18.26.125_udp_1248.ovpn](servers/RU/RU_188.18.26.125_udp_1248.ovpn) | udp | 1248 | 207.1 ms | vpngate |

<a id="se"></a>
## 🇸🇪 Sweden

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [SE_83.226.240.20_tcp_995.ovpn](servers/SE/SE_83.226.240.20_tcp_995.ovpn) | tcp | 995 | 153.1 ms | vpngate |

<a id="ua"></a>
## 🇺🇦 Ukraine

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [UA_176.37.63.78_tcp_1925.ovpn](servers/UA/UA_176.37.63.78_tcp_1925.ovpn) | tcp | 1925 | 164.3 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_172.101.0.245_tcp_1563.ovpn](servers/US/US_172.101.0.245_tcp_1563.ovpn) | tcp | 1563 | 100.1 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_1.53.21.197_tcp_1775.ovpn](servers/VN/VN_1.53.21.197_tcp_1775.ovpn) | tcp | 1775 | 207.6 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
