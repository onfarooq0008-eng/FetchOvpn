# Free OpenVPN servers (auto-updated)

Updated **2026-12-23 05:52 UTC** - **7 countries**, **14 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇮🇩 [Indonesia](#id) | 1 | 271.3 ms |
| 🇯🇵 [Japan](#jp) | 3 | 170.8 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 178.7 ms |
| 🇵🇪 [Peru](#pe) | 1 | 105.1 ms |
| 🇹🇭 [Thailand](#th) | 2 | 254.8 ms |
| 🇺🇸 [United States](#us) | 2 | 21.3 ms |
| 🇻🇳 [Viet Nam](#vn) | 2 | 217.3 ms |

<a id="id"></a>
## 🇮🇩 Indonesia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [ID_118.137.235.16_tcp_1531.ovpn](servers/ID/ID_118.137.235.16_tcp_1531.ovpn) | tcp | 1531 | 271.3 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_126.124.246.43_tcp_1507.ovpn](servers/JP/JP_126.124.246.43_tcp_1507.ovpn) | tcp | 1507 | 170.8 ms | vpngate |
| 2 | [JP_126.59.87.77_tcp_1661.ovpn](servers/JP/JP_126.59.87.77_tcp_1661.ovpn) | tcp | 1661 | 171.1 ms | vpngate |
| 3 | [JP_126.76.229.97_tcp_1528.ovpn](servers/JP/JP_126.76.229.97_tcp_1528.ovpn) | tcp | 1528 | 172.3 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_211.44.188.45_tcp_1917.ovpn](servers/KR/KR_211.44.188.45_tcp_1917.ovpn) | tcp | 1917 | 178.7 ms | vpngate |
| 2 | [KR_1.230.134.224_tcp_995.ovpn](servers/KR/KR_1.230.134.224_tcp_995.ovpn) | tcp | 995 | 180 ms | vpngate |
| 3 | [KR_175.125.132.174_tcp_1697.ovpn](servers/KR/KR_175.125.132.174_tcp_1697.ovpn) | tcp | 1697 | 183 ms | vpngate |

<a id="pe"></a>
## 🇵🇪 Peru

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [PE_38.25.50.0_udp_1370.ovpn](servers/PE/PE_38.25.50.0_udp_1370.ovpn) | udp | 1370 | 105.1 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.0.235_udp_62936.ovpn](servers/TH/TH_27.130.0.235_udp_62936.ovpn) | udp | 62936 | 254.8 ms | vpngate |
| 2 | [TH_171.4.189.95_tcp_1571.ovpn](servers/TH/TH_171.4.189.95_tcp_1571.ovpn) | tcp | 1571 | 450.3 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 21.3 ms | vpngate |
| 2 | [US_24.44.8.109_tcp_1214.ovpn](servers/US/US_24.44.8.109_tcp_1214.ovpn) | tcp | 1214 | 31.8 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_42.118.128.61_udp_44455.ovpn](servers/VN/VN_42.118.128.61_udp_44455.ovpn) | udp | 44455 | 217.3 ms | vpngate |
| 2 | [VN_14.169.123.104_tcp_1716.ovpn](servers/VN/VN_14.169.123.104_tcp_1716.ovpn) | tcp | 1716 | 324 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
