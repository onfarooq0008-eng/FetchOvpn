# Free OpenVPN servers (auto-updated)

Updated **2026-12-07 02:29 UTC** - **8 countries**, **15 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇮🇳 [India](#in) | 1 | 233.9 ms |
| 🇯🇵 [Japan](#jp) | 3 | 170.2 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 187.3 ms |
| 🇵🇭 [Philippines](#ph) | 1 | 241.2 ms |
| 🇵🇹 [Portugal](#pt) | 1 | 99.7 ms |
| 🇷🇴 [Romania](#ro) | 1 | 194.2 ms |
| 🇹🇭 [Thailand](#th) | 3 | 252 ms |
| 🇻🇳 [Viet Nam](#vn) | 2 | 236.6 ms |

<a id="in"></a>
## 🇮🇳 India

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [IN_49.206.61.218_udp_3285.ovpn](servers/IN/IN_49.206.61.218_udp_3285.ovpn) | udp | 3285 | 233.9 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.93_tcp_443.ovpn](servers/JP/JP_219.100.37.93_tcp_443.ovpn) | tcp | 443 | 170.2 ms | vpngate |
| 2 | [JP_219.100.37.30_tcp_443.ovpn](servers/JP/JP_219.100.37.30_tcp_443.ovpn) | tcp | 443 | 170.6 ms | vpngate |
| 3 | [JP_27.84.184.174_tcp_1292.ovpn](servers/JP/JP_27.84.184.174_tcp_1292.ovpn) | tcp | 1292 | 172.7 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_1.242.92.71_tcp_1403.ovpn](servers/KR/KR_1.242.92.71_tcp_1403.ovpn) | tcp | 1403 | 187.3 ms | vpngate |
| 2 | [KR_121.138.244.175_tcp_1293.ovpn](servers/KR/KR_121.138.244.175_tcp_1293.ovpn) | tcp | 1293 | 188.9 ms | vpngate |
| 3 | [KR_59.15.245.216_tcp_995.ovpn](servers/KR/KR_59.15.245.216_tcp_995.ovpn) | tcp | 995 | 189 ms | vpngate |

<a id="ph"></a>
## 🇵🇭 Philippines

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [PH_122.2.108.74_udp_21572.ovpn](servers/PH/PH_122.2.108.74_udp_21572.ovpn) | udp | 21572 | 241.2 ms | vpngate |

<a id="pt"></a>
## 🇵🇹 Portugal

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [PT_94.60.118.99_udp_1195.ovpn](servers/PT/PT_94.60.118.99_udp_1195.ovpn) | udp | 1195 | 99.7 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 194.2 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_183.89.61.34_udp_21659.ovpn](servers/TH/TH_183.89.61.34_udp_21659.ovpn) | udp | 21659 | 252 ms | vpngate |
| 2 | [TH_27.130.218.82_udp_1704.ovpn](servers/TH/TH_27.130.218.82_udp_1704.ovpn) | udp | 1704 | 263.9 ms | vpngate |
| 3 | [TH_27.130.145.53_udp_1379.ovpn](servers/TH/TH_27.130.145.53_udp_1379.ovpn) | udp | 1379 | 271.6 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_42.117.149.98_udp_46109.ovpn](servers/VN/VN_42.117.149.98_udp_46109.ovpn) | udp | 46109 | 236.6 ms | vpngate |
| 2 | [VN_115.72.107.76_tcp_1550.ovpn](servers/VN/VN_115.72.107.76_tcp_1550.ovpn) | tcp | 1550 | 243.8 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
