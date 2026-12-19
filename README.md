# Free OpenVPN servers (auto-updated)

Updated **2026-12-19 21:12 UTC** - **8 countries**, **16 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 154.9 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 173.9 ms |
| 🇷🇴 [Romania](#ro) | 1 | 161.6 ms |
| 🇷🇺 [Russian Federation](#ru) | 2 | 150.3 ms |
| 🇹🇭 [Thailand](#th) | 3 | 255.8 ms |
| 🇹🇼 [Taiwan](#tw) | 1 | 196.6 ms |
| 🇺🇸 [United States](#us) | 2 | 24.1 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 251.2 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.58_tcp_443.ovpn](servers/JP/JP_219.100.37.58_tcp_443.ovpn) | tcp | 443 | 154.9 ms | vpngate |
| 2 | [JP_159.28.192.37_tcp_1921.ovpn](servers/JP/JP_159.28.192.37_tcp_1921.ovpn) | tcp | 1921 | 156.2 ms | vpngate |
| 3 | [JP_219.100.37.205_tcp_443.ovpn](servers/JP/JP_219.100.37.205_tcp_443.ovpn) | tcp | 443 | 156.3 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_221.150.184.121_tcp_995.ovpn](servers/KR/KR_221.150.184.121_tcp_995.ovpn) | tcp | 995 | 173.9 ms | vpngate |
| 2 | [KR_121.156.82.27_tcp_1648.ovpn](servers/KR/KR_121.156.82.27_tcp_1648.ovpn) | tcp | 1648 | 174.2 ms | vpngate |
| 3 | [KR_175.208.245.143_tcp_1600.ovpn](servers/KR/KR_175.208.245.143_tcp_1600.ovpn) | tcp | 1600 | 174.4 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 161.6 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_5.189.45.196_tcp_1259.ovpn](servers/RU/RU_5.189.45.196_tcp_1259.ovpn) | tcp | 1259 | 150.3 ms | vpngate |
| 2 | [RU_37.204.218.229_tcp_1732.ovpn](servers/RU/RU_37.204.218.229_tcp_1732.ovpn) | tcp | 1732 | 446.8 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_101.109.168.174_udp_1206.ovpn](servers/TH/TH_101.109.168.174_udp_1206.ovpn) | udp | 1206 | 255.8 ms | vpngate |
| 2 | [TH_27.130.75.242_udp_1523.ovpn](servers/TH/TH_27.130.75.242_udp_1523.ovpn) | udp | 1523 | 255.8 ms | vpngate |
| 3 | [TH_180.183.150.146_tcp_1742.ovpn](servers/TH/TH_180.183.150.146_tcp_1742.ovpn) | tcp | 1742 | 272.4 ms | vpngate |

<a id="tw"></a>
## 🇹🇼 Taiwan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TW_140.111.148.17_tcp_992.ovpn](servers/TW/TW_140.111.148.17_tcp_992.ovpn) | tcp | 992 | 196.6 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 24.1 ms | vpngate |
| 2 | [US_147.124.216.186_tcp_995.ovpn](servers/US/US_147.124.216.186_tcp_995.ovpn) | tcp | 995 | 34.4 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_42.117.112.221_tcp_1485.ovpn](servers/VN/VN_42.117.112.221_tcp_1485.ovpn) | tcp | 1485 | 251.2 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
