# Free OpenVPN servers (auto-updated)

Updated **2026-12-24 01:23 UTC** - **9 countries**, **16 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇦🇷 [Argentina](#ar) | 1 | 146 ms |
| 🇭🇰 [Hong Kong](#hk) | 1 | 201.2 ms |
| 🇭🇺 [Hungary](#hu) | 1 | 252.4 ms |
| 🇮🇩 [Indonesia](#id) | 1 | 258.2 ms |
| 🇯🇵 [Japan](#jp) | 3 | 158.7 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 182.6 ms |
| 🇲🇽 [Mexico](#mx) | 2 | 68.8 ms |
| 🇹🇭 [Thailand](#th) | 3 | 246 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 232.5 ms |

<a id="ar"></a>
## 🇦🇷 Argentina

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [AR_186.158.220.152_udp_4279.ovpn](servers/AR/AR_186.158.220.152_udp_4279.ovpn) | udp | 4279 | 146 ms | vpngate |

<a id="hk"></a>
## 🇭🇰 Hong Kong

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HK_58.152.117.236_tcp_1852.ovpn](servers/HK/HK_58.152.117.236_tcp_1852.ovpn) | tcp | 1852 | 201.2 ms | vpngate |

<a id="hu"></a>
## 🇭🇺 Hungary

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HU_145.236.49.90_tcp_1640.ovpn](servers/HU/HU_145.236.49.90_tcp_1640.ovpn) | tcp | 1640 | 252.4 ms | vpngate |

<a id="id"></a>
## 🇮🇩 Indonesia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [ID_103.89.78.224_udp_1194.ovpn](servers/ID/ID_103.89.78.224_udp_1194.ovpn) | udp | 1194 | 258.2 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_36.12.244.203_tcp_1916.ovpn](servers/JP/JP_36.12.244.203_tcp_1916.ovpn) | tcp | 1916 | 158.7 ms | vpngate |
| 2 | [JP_219.100.37.187_tcp_443.ovpn](servers/JP/JP_219.100.37.187_tcp_443.ovpn) | tcp | 443 | 158.8 ms | vpngate |
| 3 | [JP_219.100.37.185_tcp_443.ovpn](servers/JP/JP_219.100.37.185_tcp_443.ovpn) | tcp | 443 | 158.8 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_222.109.196.4_tcp_995.ovpn](servers/KR/KR_222.109.196.4_tcp_995.ovpn) | tcp | 995 | 182.6 ms | vpngate |
| 2 | [KR_59.15.245.216_tcp_995.ovpn](servers/KR/KR_59.15.245.216_tcp_995.ovpn) | tcp | 995 | 183.5 ms | vpngate |
| 3 | [KR_211.63.219.212_tcp_995.ovpn](servers/KR/KR_211.63.219.212_tcp_995.ovpn) | tcp | 995 | 183.5 ms | vpngate |

<a id="mx"></a>
## 🇲🇽 Mexico

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [MX_189.203.69.7_tcp_1798.ovpn](servers/MX/MX_189.203.69.7_tcp_1798.ovpn) | tcp | 1798 | 68.8 ms | vpngate |
| 2 | [MX_189.129.219.50_tcp_1925.ovpn](servers/MX/MX_189.129.219.50_tcp_1925.ovpn) | tcp | 1925 | 72.9 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.41.66_tcp_1428.ovpn](servers/TH/TH_27.130.41.66_tcp_1428.ovpn) | tcp | 1428 | 246 ms | vpngate |
| 2 | [TH_27.130.217.29_tcp_1540.ovpn](servers/TH/TH_27.130.217.29_tcp_1540.ovpn) | tcp | 1540 | 251.8 ms | vpngate |
| 3 | [TH_171.5.33.176_tcp_1832.ovpn](servers/TH/TH_171.5.33.176_tcp_1832.ovpn) | tcp | 1832 | 252.4 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_183.81.1.160_tcp_1997.ovpn](servers/VN/VN_183.81.1.160_tcp_1997.ovpn) | tcp | 1997 | 232.5 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
