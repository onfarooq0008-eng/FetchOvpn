# Free OpenVPN servers (auto-updated)

Updated **2026-12-06 11:45 UTC** - **7 countries**, **14 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇦🇺 [Australia](#au) | 1 | 177.1 ms |
| 🇯🇵 [Japan](#jp) | 3 | 135.8 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 156.9 ms |
| 🇷🇺 [Russian Federation](#ru) | 3 | 210.3 ms |
| 🇹🇭 [Thailand](#th) | 2 | 223 ms |
| 🇺🇸 [United States](#us) | 1 | 191.9 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 212.1 ms |

<a id="au"></a>
## 🇦🇺 Australia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [AU_103.135.86.18_tcp_1821.ovpn](servers/AU/AU_103.135.86.18_tcp_1821.ovpn) | tcp | 1821 | 177.1 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.214_tcp_443.ovpn](servers/JP/JP_219.100.37.214_tcp_443.ovpn) | tcp | 443 | 135.8 ms | vpngate |
| 2 | [JP_219.100.37.61_tcp_443.ovpn](servers/JP/JP_219.100.37.61_tcp_443.ovpn) | tcp | 443 | 135.9 ms | vpngate |
| 3 | [JP_219.100.37.21_tcp_443.ovpn](servers/JP/JP_219.100.37.21_tcp_443.ovpn) | tcp | 443 | 135.9 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_211.38.219.29_tcp_995.ovpn](servers/KR/KR_211.38.219.29_tcp_995.ovpn) | tcp | 995 | 156.9 ms | vpngate |
| 2 | [KR_203.228.110.251_tcp_1346.ovpn](servers/KR/KR_203.228.110.251_tcp_1346.ovpn) | tcp | 1346 | 159 ms | vpngate |
| 3 | [KR_220.119.109.118_tcp_1290.ovpn](servers/KR/KR_220.119.109.118_tcp_1290.ovpn) | tcp | 1290 | 159.1 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_188.17.1.78_tcp_1888.ovpn](servers/RU/RU_188.17.1.78_tcp_1888.ovpn) | tcp | 1888 | 210.3 ms | vpngate |
| 2 | [RU_37.21.237.36_tcp_1569.ovpn](servers/RU/RU_37.21.237.36_tcp_1569.ovpn) | tcp | 1569 | 211.8 ms | vpngate |
| 3 | [RU_45.140.95.8_tcp_1857.ovpn](servers/RU/RU_45.140.95.8_tcp_1857.ovpn) | tcp | 1857 | 222 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.97.158_udp_1704.ovpn](servers/TH/TH_27.130.97.158_udp_1704.ovpn) | udp | 1704 | 223 ms | vpngate |
| 2 | [TH_27.130.5.158_udp_1940.ovpn](servers/TH/TH_27.130.5.158_udp_1940.ovpn) | udp | 1940 | 224.7 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_50.7.86.141_udp_46115.ovpn](servers/US/US_50.7.86.141_udp_46115.ovpn) | udp | 46115 | 191.9 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_183.80.17.164_tcp_1684.ovpn](servers/VN/VN_183.80.17.164_tcp_1684.ovpn) | tcp | 1684 | 212.1 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
