# Free OpenVPN servers (auto-updated)

Updated **2026-12-30 14:17 UTC** - **5 countries**, **10 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 103.3 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 125.6 ms |
| 🇷🇴 [Romania](#ro) | 1 | 158 ms |
| 🇹🇭 [Thailand](#th) | 2 | 238.7 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 196.8 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.30_tcp_443.ovpn](servers/JP/JP_219.100.37.30_tcp_443.ovpn) | tcp | 443 | 103.3 ms | vpngate |
| 2 | [JP_219.100.37.187_tcp_443.ovpn](servers/JP/JP_219.100.37.187_tcp_443.ovpn) | tcp | 443 | 104.7 ms | vpngate |
| 3 | [JP_219.100.37.180_tcp_443.ovpn](servers/JP/JP_219.100.37.180_tcp_443.ovpn) | tcp | 443 | 104.8 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_116.126.25.228_tcp_1640.ovpn](servers/KR/KR_116.126.25.228_tcp_1640.ovpn) | tcp | 1640 | 125.6 ms | vpngate |
| 2 | [KR_119.198.38.10_tcp_1685.ovpn](servers/KR/KR_119.198.38.10_tcp_1685.ovpn) | tcp | 1685 | 127.5 ms | vpngate |
| 3 | [KR_59.24.182.137_tcp_1950.ovpn](servers/KR/KR_59.24.182.137_tcp_1950.ovpn) | tcp | 1950 | 131.8 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 158 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.153.113_udp_1262.ovpn](servers/TH/TH_27.130.153.113_udp_1262.ovpn) | udp | 1262 | 238.7 ms | vpngate |
| 2 | [TH_182.52.253.186_udp_1486.ovpn](servers/TH/TH_182.52.253.186_udp_1486.ovpn) | udp | 1486 | 257 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_113.22.125.144_tcp_1343.ovpn](servers/VN/VN_113.22.125.144_tcp_1343.ovpn) | tcp | 1343 | 196.8 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
