# Free OpenVPN servers (auto-updated)

Updated **2026-12-03 09:06 UTC** - **9 countries**, **15 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇨🇦 [Canada](#ca) | 1 | 73 ms |
| 🇮🇳 [India](#in) | 1 | 225.1 ms |
| 🇯🇵 [Japan](#jp) | 3 | 174.3 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 182.5 ms |
| 🇷🇴 [Romania](#ro) | 1 | 169.8 ms |
| 🇷🇺 [Russian Federation](#ru) | 3 | 115.5 ms |
| 🇹🇭 [Thailand](#th) | 1 | 251.1 ms |
| 🇺🇸 [United States](#us) | 1 | 230.4 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 250.8 ms |

<a id="ca"></a>
## 🇨🇦 Canada

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [CA_184.68.30.116_tcp_1697.ovpn](servers/CA/CA_184.68.30.116_tcp_1697.ovpn) | tcp | 1697 | 73 ms | vpngate |

<a id="in"></a>
## 🇮🇳 India

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [IN_124.123.177.148_udp_19485.ovpn](servers/IN/IN_124.123.177.148_udp_19485.ovpn) | udp | 19485 | 225.1 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_133.32.226.132_udp_7682.ovpn](servers/JP/JP_133.32.226.132_udp_7682.ovpn) | udp | 7682 | 174.3 ms | vpngate |
| 2 | [JP_60.108.9.205_tcp_1355.ovpn](servers/JP/JP_60.108.9.205_tcp_1355.ovpn) | tcp | 1355 | 174.4 ms | vpngate |
| 3 | [JP_124.213.66.51_tcp_1346.ovpn](servers/JP/JP_124.213.66.51_tcp_1346.ovpn) | tcp | 1346 | 174.9 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_222.234.186.190_tcp_1979.ovpn](servers/KR/KR_222.234.186.190_tcp_1979.ovpn) | tcp | 1979 | 182.5 ms | vpngate |
| 2 | [KR_58.120.113.176_tcp_1288.ovpn](servers/KR/KR_58.120.113.176_tcp_1288.ovpn) | tcp | 1288 | 185.2 ms | vpngate |
| 3 | [KR_220.123.64.32_tcp_995.ovpn](servers/KR/KR_220.123.64.32_tcp_995.ovpn) | tcp | 995 | 186.9 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 169.8 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_5.228.119.101_udp_18069.ovpn](servers/RU/RU_5.228.119.101_udp_18069.ovpn) | udp | 18069 | 115.5 ms | vpngate |
| 2 | [RU_94.190.50.143_tcp_1470.ovpn](servers/RU/RU_94.190.50.143_tcp_1470.ovpn) | tcp | 1470 | 142.1 ms | vpngate |
| 3 | [RU_95.24.183.250_udp_1756.ovpn](servers/RU/RU_95.24.183.250_udp_1756.ovpn) | udp | 1756 | 154 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_183.89.30.163_udp_1205.ovpn](servers/TH/TH_183.89.30.163_udp_1205.ovpn) | udp | 1205 | 251.1 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_168.144.252.216_tcp_995.ovpn](servers/US/US_168.144.252.216_tcp_995.ovpn) | tcp | 995 | 230.4 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_118.71.16.226_tcp_1956.ovpn](servers/VN/VN_118.71.16.226_tcp_1956.ovpn) | tcp | 1956 | 250.8 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
