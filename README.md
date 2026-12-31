# Free OpenVPN servers (auto-updated)

Updated **2026-12-31 06:06 UTC** - **6 countries**, **13 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇮🇩 [Indonesia](#id) | 1 | 293.6 ms |
| 🇯🇵 [Japan](#jp) | 3 | 168.7 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 182.1 ms |
| 🇷🇴 [Romania](#ro) | 1 | 169.2 ms |
| 🇹🇭 [Thailand](#th) | 2 | 247.2 ms |
| 🇻🇳 [Viet Nam](#vn) | 3 | 216.6 ms |

<a id="id"></a>
## 🇮🇩 Indonesia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [ID_118.137.222.144_tcp_1550.ovpn](servers/ID/ID_118.137.222.144_tcp_1550.ovpn) | tcp | 1550 | 293.6 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.95_tcp_443.ovpn](servers/JP/JP_219.100.37.95_tcp_443.ovpn) | tcp | 443 | 168.7 ms | vpngate |
| 2 | [JP_180.39.80.65_tcp_1549.ovpn](servers/JP/JP_180.39.80.65_tcp_1549.ovpn) | tcp | 1549 | 170.3 ms | vpngate |
| 3 | [JP_111.216.79.139_tcp_1735.ovpn](servers/JP/JP_111.216.79.139_tcp_1735.ovpn) | tcp | 1735 | 171.8 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_180.66.206.69_tcp_1882.ovpn](servers/KR/KR_180.66.206.69_tcp_1882.ovpn) | tcp | 1882 | 182.1 ms | vpngate |
| 2 | [KR_1.230.134.224_tcp_995.ovpn](servers/KR/KR_1.230.134.224_tcp_995.ovpn) | tcp | 995 | 183 ms | vpngate |
| 3 | [KR_175.200.129.249_tcp_1195.ovpn](servers/KR/KR_175.200.129.249_tcp_1195.ovpn) | tcp | 1195 | 183.1 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 169.2 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_184.82.149.64_tcp_1964.ovpn](servers/TH/TH_184.82.149.64_tcp_1964.ovpn) | tcp | 1964 | 247.2 ms | vpngate |
| 2 | [TH_183.89.10.30_udp_1790.ovpn](servers/TH/TH_183.89.10.30_udp_1790.ovpn) | udp | 1790 | 251.8 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_118.71.204.136_tcp_1368.ovpn](servers/VN/VN_118.71.204.136_tcp_1368.ovpn) | tcp | 1368 | 216.6 ms | vpngate |
| 2 | [VN_1.55.18.63_udp_32205.ovpn](servers/VN/VN_1.55.18.63_udp_32205.ovpn) | udp | 32205 | 225.2 ms | vpngate |
| 3 | [VN_58.186.71.146_udp_41707.ovpn](servers/VN/VN_58.186.71.146_udp_41707.ovpn) | udp | 41707 | 225.7 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
