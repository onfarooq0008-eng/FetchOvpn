# Free OpenVPN servers (auto-updated)

Updated **2026-12-26 01:06 UTC** - **7 countries**, **11 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇩🇰 [Denmark](#dk) | 1 | 130.3 ms |
| 🇭🇷 [Croatia (LOCAL Name: Hrvatska)](#hr) | 1 | 145.3 ms |
| 🇯🇵 [Japan](#jp) | 3 | 134.7 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 156.6 ms |
| 🇷🇴 [Romania](#ro) | 1 | 140.4 ms |
| 🇷🇺 [Russian Federation](#ru) | 1 | 158.1 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 214 ms |

<a id="dk"></a>
## 🇩🇰 Denmark

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [DK_2.110.193.215_tcp_1739.ovpn](servers/DK/DK_2.110.193.215_tcp_1739.ovpn) | tcp | 1739 | 130.3 ms | vpngate |

<a id="hr"></a>
## 🇭🇷 Croatia (LOCAL Name: Hrvatska)

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HR_150.40.105.12_tcp_443.ovpn](servers/HR/HR_150.40.105.12_tcp_443.ovpn) | tcp | 443 | 145.3 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_159.28.242.14_tcp_1856.ovpn](servers/JP/JP_159.28.242.14_tcp_1856.ovpn) | tcp | 1856 | 134.7 ms | vpngate |
| 2 | [JP_175.177.49.119_udp_1282.ovpn](servers/JP/JP_175.177.49.119_udp_1282.ovpn) | udp | 1282 | 135.2 ms | vpngate |
| 3 | [JP_133.32.219.90_udp_6667.ovpn](servers/JP/JP_133.32.219.90_udp_6667.ovpn) | udp | 6667 | 135.9 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_14.72.158.13_tcp_1933.ovpn](servers/KR/KR_14.72.158.13_tcp_1933.ovpn) | tcp | 1933 | 156.6 ms | vpngate |
| 2 | [KR_121.156.82.27_tcp_1648.ovpn](servers/KR/KR_121.156.82.27_tcp_1648.ovpn) | tcp | 1648 | 156.6 ms | vpngate |
| 3 | [KR_222.116.131.2_tcp_995.ovpn](servers/KR/KR_222.116.131.2_tcp_995.ovpn) | tcp | 995 | 156.8 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 140.4 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_94.180.234.27_tcp_1821.ovpn](servers/RU/RU_94.180.234.27_tcp_1821.ovpn) | tcp | 1821 | 158.1 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_1.54.163.40_tcp_1271.ovpn](servers/VN/VN_1.54.163.40_tcp_1271.ovpn) | tcp | 1271 | 214 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
