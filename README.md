# Free OpenVPN servers (auto-updated)

Updated **2026-12-13 21:23 UTC** - **6 countries**, **10 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 110.5 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 133 ms |
| 🇳🇱 [Netherlands](#nl) | 1 | 191.9 ms |
| 🇷🇴 [Romania](#ro) | 1 | 133.3 ms |
| 🇹🇭 [Thailand](#th) | 1 | 202.7 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 209.9 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_153.189.177.188_tcp_1820.ovpn](servers/JP/JP_153.189.177.188_tcp_1820.ovpn) | tcp | 1820 | 110.5 ms | vpngate |
| 2 | [JP_122.27.150.36_tcp_1663.ovpn](servers/JP/JP_122.27.150.36_tcp_1663.ovpn) | tcp | 1663 | 126.7 ms | vpngate |
| 3 | [JP_219.100.37.206_tcp_443.ovpn](servers/JP/JP_219.100.37.206_tcp_443.ovpn) | tcp | 443 | 131.6 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_218.158.183.96_tcp_995.ovpn](servers/KR/KR_218.158.183.96_tcp_995.ovpn) | tcp | 995 | 133 ms | vpngate |
| 2 | [KR_61.73.152.142_tcp_995.ovpn](servers/KR/KR_61.73.152.142_tcp_995.ovpn) | tcp | 995 | 133.8 ms | vpngate |
| 3 | [KR_121.165.121.91_tcp_995.ovpn](servers/KR/KR_121.165.121.91_tcp_995.ovpn) | tcp | 995 | 134.9 ms | vpngate |

<a id="nl"></a>
## 🇳🇱 Netherlands

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [NL_46.7.178.170_tcp_1956.ovpn](servers/NL/NL_46.7.178.170_tcp_1956.ovpn) | tcp | 1956 | 191.9 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 133.3 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.46.35_udp_1716.ovpn](servers/TH/TH_27.130.46.35_udp_1716.ovpn) | udp | 1716 | 202.7 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_42.113.174.184_tcp_1317.ovpn](servers/VN/VN_42.113.174.184_tcp_1317.ovpn) | tcp | 1317 | 209.9 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
