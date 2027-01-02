# Free OpenVPN servers (auto-updated)

Updated **2027-01-02 13:31 UTC** - **7 countries**, **13 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇦🇺 [Australia](#au) | 1 | 206.4 ms |
| 🇮🇳 [India](#in) | 1 | 237.7 ms |
| 🇯🇵 [Japan](#jp) | 3 | 134.8 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 156.2 ms |
| 🇷🇴 [Romania](#ro) | 1 | 139.1 ms |
| 🇹🇭 [Thailand](#th) | 3 | 221.1 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 206.4 ms |

<a id="au"></a>
## 🇦🇺 Australia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [AU_112.141.32.72_tcp_1475.ovpn](servers/AU/AU_112.141.32.72_tcp_1475.ovpn) | tcp | 1475 | 206.4 ms | vpngate |

<a id="in"></a>
## 🇮🇳 India

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [IN_106.51.189.183_tcp_1531.ovpn](servers/IN/IN_106.51.189.183_tcp_1531.ovpn) | tcp | 1531 | 237.7 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_175.132.59.112_tcp_1716.ovpn](servers/JP/JP_175.132.59.112_tcp_1716.ovpn) | tcp | 1716 | 134.8 ms | vpngate |
| 2 | [JP_223.132.1.215_udp_1195.ovpn](servers/JP/JP_223.132.1.215_udp_1195.ovpn) | udp | 1195 | 135.5 ms | vpngate |
| 3 | [JP_219.100.37.29_tcp_443.ovpn](servers/JP/JP_219.100.37.29_tcp_443.ovpn) | tcp | 443 | 136.1 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_211.44.188.45_tcp_1917.ovpn](servers/KR/KR_211.44.188.45_tcp_1917.ovpn) | tcp | 1917 | 156.2 ms | vpngate |
| 2 | [KR_121.156.82.27_tcp_1648.ovpn](servers/KR/KR_121.156.82.27_tcp_1648.ovpn) | tcp | 1648 | 157 ms | vpngate |
| 3 | [KR_211.194.156.17_tcp_995.ovpn](servers/KR/KR_211.194.156.17_tcp_995.ovpn) | tcp | 995 | 157.4 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 139.1 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.17.182_udp_1519.ovpn](servers/TH/TH_27.130.17.182_udp_1519.ovpn) | udp | 1519 | 221.1 ms | vpngate |
| 2 | [TH_180.183.118.112_tcp_1806.ovpn](servers/TH/TH_180.183.118.112_tcp_1806.ovpn) | tcp | 1806 | 223.4 ms | vpngate |
| 3 | [TH_183.89.25.253_udp_1205.ovpn](servers/TH/TH_183.89.25.253_udp_1205.ovpn) | udp | 1205 | 223.9 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_42.116.218.219_tcp_1206.ovpn](servers/VN/VN_42.116.218.219_tcp_1206.ovpn) | tcp | 1206 | 206.4 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
