# Free OpenVPN servers (auto-updated)

Updated **2026-12-11 23:19 UTC** - **9 countries**, **16 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇭🇷 [Croatia (LOCAL Name: Hrvatska)](#hr) | 2 | 135.9 ms |
| 🇮🇩 [Indonesia](#id) | 1 | 231.9 ms |
| 🇯🇵 [Japan](#jp) | 3 | 143.6 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 164.9 ms |
| 🇲🇽 [Mexico](#mx) | 1 | 96.3 ms |
| 🇵🇹 [Portugal](#pt) | 1 | 117.1 ms |
| 🇷🇴 [Romania](#ro) | 1 | 148.4 ms |
| 🇷🇺 [Russian Federation](#ru) | 2 | 156 ms |
| 🇹🇭 [Thailand](#th) | 2 | 228.8 ms |

<a id="hr"></a>
## 🇭🇷 Croatia (LOCAL Name: Hrvatska)

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HR_150.40.105.25_tcp_443.ovpn](servers/HR/HR_150.40.105.25_tcp_443.ovpn) | tcp | 443 | 135.9 ms | vpngate |
| 2 | [HR_150.40.105.16_tcp_443.ovpn](servers/HR/HR_150.40.105.16_tcp_443.ovpn) | tcp | 443 | 136.8 ms | vpngate |

<a id="id"></a>
## 🇮🇩 Indonesia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [ID_111.95.58.226_tcp_1291.ovpn](servers/ID/ID_111.95.58.226_tcp_1291.ovpn) | tcp | 1291 | 231.9 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.170_tcp_443.ovpn](servers/JP/JP_219.100.37.170_tcp_443.ovpn) | tcp | 443 | 143.6 ms | vpngate |
| 2 | [JP_219.100.37.214_tcp_443.ovpn](servers/JP/JP_219.100.37.214_tcp_443.ovpn) | tcp | 443 | 144.1 ms | vpngate |
| 3 | [JP_219.100.37.193_tcp_443.ovpn](servers/JP/JP_219.100.37.193_tcp_443.ovpn) | tcp | 443 | 144.5 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_112.165.112.49_tcp_1966.ovpn](servers/KR/KR_112.165.112.49_tcp_1966.ovpn) | tcp | 1966 | 164.9 ms | vpngate |
| 2 | [KR_1.241.28.181_tcp_1468.ovpn](servers/KR/KR_1.241.28.181_tcp_1468.ovpn) | tcp | 1468 | 166.5 ms | vpngate |
| 3 | [KR_220.89.2.86_tcp_1443.ovpn](servers/KR/KR_220.89.2.86_tcp_1443.ovpn) | tcp | 1443 | 168.1 ms | vpngate |

<a id="mx"></a>
## 🇲🇽 Mexico

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [MX_177.239.89.181_udp_1542.ovpn](servers/MX/MX_177.239.89.181_udp_1542.ovpn) | udp | 1542 | 96.3 ms | vpngate |

<a id="pt"></a>
## 🇵🇹 Portugal

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [PT_94.60.118.99_udp_1195.ovpn](servers/PT/PT_94.60.118.99_udp_1195.ovpn) | udp | 1195 | 117.1 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 148.4 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_89.109.45.120_udp_7261.ovpn](servers/RU/RU_89.109.45.120_udp_7261.ovpn) | udp | 7261 | 156 ms | vpngate |
| 2 | [RU_95.81.206.139_tcp_1722.ovpn](servers/RU/RU_95.81.206.139_tcp_1722.ovpn) | tcp | 1722 | 165.6 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.212.232_tcp_1981.ovpn](servers/TH/TH_27.130.212.232_tcp_1981.ovpn) | tcp | 1981 | 228.8 ms | vpngate |
| 2 | [TH_183.89.85.43_udp_1372.ovpn](servers/TH/TH_183.89.85.43_udp_1372.ovpn) | udp | 1372 | 245.2 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
