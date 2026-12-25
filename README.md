# Free OpenVPN servers (auto-updated)

Updated **2026-12-25 18:40 UTC** - **8 countries**, **13 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 135.1 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 157.1 ms |
| 🇵🇱 [Poland](#pl) | 1 | 133.3 ms |
| 🇷🇴 [Romania](#ro) | 1 | 139.7 ms |
| 🇷🇺 [Russian Federation](#ru) | 2 | 184.3 ms |
| 🇹🇭 [Thailand](#th) | 1 | 236 ms |
| 🇺🇦 [Ukraine](#ua) | 1 | 136.6 ms |
| 🇺🇸 [United States](#us) | 1 | 56.5 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_59.138.139.69_udp_1781.ovpn](servers/JP/JP_59.138.139.69_udp_1781.ovpn) | udp | 1781 | 135.1 ms | vpngate |
| 2 | [JP_219.100.37.193_tcp_443.ovpn](servers/JP/JP_219.100.37.193_tcp_443.ovpn) | tcp | 443 | 135.5 ms | vpngate |
| 3 | [JP_219.100.37.168_tcp_443.ovpn](servers/JP/JP_219.100.37.168_tcp_443.ovpn) | tcp | 443 | 136.5 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_1.240.213.9_tcp_995.ovpn](servers/KR/KR_1.240.213.9_tcp_995.ovpn) | tcp | 995 | 157.1 ms | vpngate |
| 2 | [KR_221.163.54.203_tcp_995.ovpn](servers/KR/KR_221.163.54.203_tcp_995.ovpn) | tcp | 995 | 157.2 ms | vpngate |
| 3 | [KR_58.120.95.249_tcp_995.ovpn](servers/KR/KR_58.120.95.249_tcp_995.ovpn) | tcp | 995 | 157.2 ms | vpngate |

<a id="pl"></a>
## 🇵🇱 Poland

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [PL_83.6.185.51_tcp_1345.ovpn](servers/PL/PL_83.6.185.51_tcp_1345.ovpn) | tcp | 1345 | 133.3 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 139.7 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_37.140.57.53_tcp_1336.ovpn](servers/RU/RU_37.140.57.53_tcp_1336.ovpn) | tcp | 1336 | 184.3 ms | vpngate |
| 2 | [RU_46.48.236.29_tcp_1763.ovpn](servers/RU/RU_46.48.236.29_tcp_1763.ovpn) | tcp | 1763 | 222.9 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.229.140_udp_1307.ovpn](servers/TH/TH_27.130.229.140_udp_1307.ovpn) | udp | 1307 | 236 ms | vpngate |

<a id="ua"></a>
## 🇺🇦 Ukraine

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [UA_45.14.24.203_tcp_1858.ovpn](servers/UA/UA_45.14.24.203_tcp_1858.ovpn) | tcp | 1858 | 136.6 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_47.145.250.247_tcp_1221.ovpn](servers/US/US_47.145.250.247_tcp_1221.ovpn) | tcp | 1221 | 56.5 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
