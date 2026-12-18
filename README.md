# Free OpenVPN servers (auto-updated)

Updated **2026-12-18 00:29 UTC** - **7 countries**, **12 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 143.4 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 165 ms |
| 🇵🇦 [Panama](#pa) | 1 | 204.3 ms |
| 🇷🇺 [Russian Federation](#ru) | 1 | 174.8 ms |
| 🇹🇭 [Thailand](#th) | 2 | 232.2 ms |
| 🇺🇸 [United States](#us) | 1 | 3.6 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 221.6 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.204_tcp_443.ovpn](servers/JP/JP_219.100.37.204_tcp_443.ovpn) | tcp | 443 | 143.4 ms | vpngate |
| 2 | [JP_219.100.37.32_tcp_443.ovpn](servers/JP/JP_219.100.37.32_tcp_443.ovpn) | tcp | 443 | 143.4 ms | vpngate |
| 3 | [JP_219.100.37.198_tcp_443.ovpn](servers/JP/JP_219.100.37.198_tcp_443.ovpn) | tcp | 443 | 143.6 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_221.165.229.38_tcp_1632.ovpn](servers/KR/KR_221.165.229.38_tcp_1632.ovpn) | tcp | 1632 | 165 ms | vpngate |
| 2 | [KR_175.199.235.10_tcp_995.ovpn](servers/KR/KR_175.199.235.10_tcp_995.ovpn) | tcp | 995 | 166 ms | vpngate |
| 3 | [KR_220.83.248.107_tcp_995.ovpn](servers/KR/KR_220.83.248.107_tcp_995.ovpn) | tcp | 995 | 166.2 ms | vpngate |

<a id="pa"></a>
## 🇵🇦 Panama

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [PA_179.43.187.14_udp_4802.ovpn](servers/PA/PA_179.43.187.14_udp_4802.ovpn) | udp | 4802 | 204.3 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_5.206.84.224_tcp_1811.ovpn](servers/RU/RU_5.206.84.224_tcp_1811.ovpn) | tcp | 1811 | 174.8 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.72.64_udp_1491.ovpn](servers/TH/TH_27.130.72.64_udp_1491.ovpn) | udp | 1491 | 232.2 ms | vpngate |
| 2 | [TH_171.5.184.4_tcp_1479.ovpn](servers/TH/TH_171.5.184.4_tcp_1479.ovpn) | tcp | 1479 | 235.9 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 3.6 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_1.55.123.100_tcp_1443.ovpn](servers/VN/VN_1.55.123.100_tcp_1443.ovpn) | tcp | 1443 | 221.6 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
