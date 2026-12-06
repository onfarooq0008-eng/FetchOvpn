# Free OpenVPN servers (auto-updated)

Updated **2026-12-06 02:18 UTC** - **8 countries**, **14 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇦🇪 [United Arab Emirates](#ae) | 1 | 219.3 ms |
| 🇯🇵 [Japan](#jp) | 3 | 127.2 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 123.2 ms |
| 🇷🇴 [Romania](#ro) | 1 | 137.3 ms |
| 🇷🇺 [Russian Federation](#ru) | 2 | 234.7 ms |
| 🇹🇭 [Thailand](#th) | 2 | 221.6 ms |
| 🇺🇸 [United States](#us) | 1 | 808.6 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 178.6 ms |

<a id="ae"></a>
## 🇦🇪 United Arab Emirates

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [AE_5.35.47.83_udp_51045.ovpn](servers/AE/AE_5.35.47.83_udp_51045.ovpn) | udp | 51045 | 219.3 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_118.156.222.242_tcp_1940.ovpn](servers/JP/JP_118.156.222.242_tcp_1940.ovpn) | tcp | 1940 | 127.2 ms | vpngate |
| 2 | [JP_14.14.148.93_tcp_1822.ovpn](servers/JP/JP_14.14.148.93_tcp_1822.ovpn) | tcp | 1822 | 127.8 ms | vpngate |
| 3 | [JP_219.100.37.171_tcp_443.ovpn](servers/JP/JP_219.100.37.171_tcp_443.ovpn) | tcp | 443 | 130.2 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_58.120.95.249_tcp_995.ovpn](servers/KR/KR_58.120.95.249_tcp_995.ovpn) | tcp | 995 | 123.2 ms | vpngate |
| 2 | [KR_58.233.80.160_tcp_995.ovpn](servers/KR/KR_58.233.80.160_tcp_995.ovpn) | tcp | 995 | 123.4 ms | vpngate |
| 3 | [KR_203.228.62.104_tcp_995.ovpn](servers/KR/KR_203.228.62.104_tcp_995.ovpn) | tcp | 995 | 131.5 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 137.3 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_90.189.174.134_udp_5017.ovpn](servers/RU/RU_90.189.174.134_udp_5017.ovpn) | udp | 5017 | 234.7 ms | vpngate |
| 2 | [RU_188.0.31.54_udp_9278.ovpn](servers/RU/RU_188.0.31.54_udp_9278.ovpn) | udp | 9278 | 245.7 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_183.89.56.241_udp_1235.ovpn](servers/TH/TH_183.89.56.241_udp_1235.ovpn) | udp | 1235 | 221.6 ms | vpngate |
| 2 | [TH_27.130.67.114_tcp_1230.ovpn](servers/TH/TH_27.130.67.114_tcp_1230.ovpn) | tcp | 1230 | 231.7 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_216.67.40.108_tcp_1502.ovpn](servers/US/US_216.67.40.108_tcp_1502.ovpn) | tcp | 1502 | 808.6 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_42.117.149.98_udp_46109.ovpn](servers/VN/VN_42.117.149.98_udp_46109.ovpn) | udp | 46109 | 178.6 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
