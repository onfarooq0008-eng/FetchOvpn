# Free OpenVPN servers (auto-updated)

Updated **2026-12-17 12:53 UTC** - **8 countries**, **14 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 100.3 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 122.6 ms |
| 🇷🇴 [Romania](#ro) | 1 | 104.2 ms |
| 🇷🇺 [Russian Federation](#ru) | 1 | 216.1 ms |
| 🇹🇭 [Thailand](#th) | 2 | 189.9 ms |
| 🇹🇼 [Taiwan](#tw) | 1 | 133.8 ms |
| 🇺🇸 [United States](#us) | 2 | 29.5 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 177.7 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.170_tcp_443.ovpn](servers/JP/JP_219.100.37.170_tcp_443.ovpn) | tcp | 443 | 100.3 ms | vpngate |
| 2 | [JP_219.100.37.22_tcp_443.ovpn](servers/JP/JP_219.100.37.22_tcp_443.ovpn) | tcp | 443 | 100.8 ms | vpngate |
| 3 | [JP_219.100.37.106_tcp_443.ovpn](servers/JP/JP_219.100.37.106_tcp_443.ovpn) | tcp | 443 | 101 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_222.114.112.189_tcp_1635.ovpn](servers/KR/KR_222.114.112.189_tcp_1635.ovpn) | tcp | 1635 | 122.6 ms | vpngate |
| 2 | [KR_175.208.8.51_tcp_995.ovpn](servers/KR/KR_175.208.8.51_tcp_995.ovpn) | tcp | 995 | 123.4 ms | vpngate |
| 3 | [KR_61.82.162.106_tcp_1333.ovpn](servers/KR/KR_61.82.162.106_tcp_1333.ovpn) | tcp | 1333 | 124.2 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 104.2 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_95.26.86.232_udp_29183.ovpn](servers/RU/RU_95.26.86.232_udp_29183.ovpn) | udp | 29183 | 216.1 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.92.20_udp_1238.ovpn](servers/TH/TH_27.130.92.20_udp_1238.ovpn) | udp | 1238 | 189.9 ms | vpngate |
| 2 | [TH_184.22.68.1_udp_1840.ovpn](servers/TH/TH_184.22.68.1_udp_1840.ovpn) | udp | 1840 | 199.9 ms | vpngate |

<a id="tw"></a>
## 🇹🇼 Taiwan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TW_140.111.148.17_tcp_992.ovpn](servers/TW/TW_140.111.148.17_tcp_992.ovpn) | tcp | 992 | 133.8 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_156.47.87.249_udp_1607.ovpn](servers/US/US_156.47.87.249_udp_1607.ovpn) | udp | 1607 | 29.5 ms | vpngate |
| 2 | [US_50.82.101.117_tcp_1390.ovpn](servers/US/US_50.82.101.117_tcp_1390.ovpn) | tcp | 1390 | 64.6 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_118.70.72.237_tcp_1755.ovpn](servers/VN/VN_118.70.72.237_tcp_1755.ovpn) | tcp | 1755 | 177.7 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
