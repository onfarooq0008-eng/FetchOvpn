# Free OpenVPN servers (auto-updated)

Updated **2026-12-31 21:21 UTC** - **6 countries**, **12 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 154.5 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 175.2 ms |
| 🇷🇴 [Romania](#ro) | 1 | 165.4 ms |
| 🇷🇺 [Russian Federation](#ru) | 1 | 146.2 ms |
| 🇹🇭 [Thailand](#th) | 3 | 262.2 ms |
| 🇺🇸 [United States](#us) | 1 | 24.4 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.206_tcp_443.ovpn](servers/JP/JP_219.100.37.206_tcp_443.ovpn) | tcp | 443 | 154.5 ms | vpngate |
| 2 | [JP_219.100.37.162_tcp_443.ovpn](servers/JP/JP_219.100.37.162_tcp_443.ovpn) | tcp | 443 | 154.5 ms | vpngate |
| 3 | [JP_219.100.37.56_tcp_443.ovpn](servers/JP/JP_219.100.37.56_tcp_443.ovpn) | tcp | 443 | 154.6 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_211.63.204.240_tcp_1597.ovpn](servers/KR/KR_211.63.204.240_tcp_1597.ovpn) | tcp | 1597 | 175.2 ms | vpngate |
| 2 | [KR_121.165.121.91_tcp_995.ovpn](servers/KR/KR_121.165.121.91_tcp_995.ovpn) | tcp | 995 | 175.4 ms | vpngate |
| 3 | [KR_210.90.135.221_tcp_1945.ovpn](servers/KR/KR_210.90.135.221_tcp_1945.ovpn) | tcp | 1945 | 175.5 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 165.4 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_95.27.110.240_udp_1281.ovpn](servers/RU/RU_95.27.110.240_udp_1281.ovpn) | udp | 1281 | 146.2 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.190.146_udp_1367.ovpn](servers/TH/TH_27.130.190.146_udp_1367.ovpn) | udp | 1367 | 262.2 ms | vpngate |
| 2 | [TH_27.130.188.157_udp_1727.ovpn](servers/TH/TH_27.130.188.157_udp_1727.ovpn) | udp | 1727 | 262.5 ms | vpngate |
| 3 | [TH_27.130.170.176_tcp_1386.ovpn](servers/TH/TH_27.130.170.176_tcp_1386.ovpn) | tcp | 1386 | 282.4 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 24.4 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
