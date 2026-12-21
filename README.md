# Free OpenVPN servers (auto-updated)

Updated **2026-12-21 14:59 UTC** - **5 countries**, **12 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 135.8 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 157.4 ms |
| 🇷🇺 [Russian Federation](#ru) | 2 | 215 ms |
| 🇹🇭 [Thailand](#th) | 3 | 221.5 ms |
| 🇺🇦 [Ukraine](#ua) | 1 | 165.4 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.92_tcp_443.ovpn](servers/JP/JP_219.100.37.92_tcp_443.ovpn) | tcp | 443 | 135.8 ms | vpngate |
| 2 | [JP_159.28.242.14_tcp_1856.ovpn](servers/JP/JP_159.28.242.14_tcp_1856.ovpn) | tcp | 1856 | 135.8 ms | vpngate |
| 3 | [JP_219.100.37.171_tcp_443.ovpn](servers/JP/JP_219.100.37.171_tcp_443.ovpn) | tcp | 443 | 135.8 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_119.196.23.11_tcp_1604.ovpn](servers/KR/KR_119.196.23.11_tcp_1604.ovpn) | tcp | 1604 | 157.4 ms | vpngate |
| 2 | [KR_112.165.183.127_tcp_1952.ovpn](servers/KR/KR_112.165.183.127_tcp_1952.ovpn) | tcp | 1952 | 157.8 ms | vpngate |
| 3 | [KR_14.72.158.13_tcp_1933.ovpn](servers/KR/KR_14.72.158.13_tcp_1933.ovpn) | tcp | 1933 | 157.9 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_5.143.109.3_udp_5423.ovpn](servers/RU/RU_5.143.109.3_udp_5423.ovpn) | udp | 5423 | 215 ms | vpngate |
| 2 | [RU_92.37.143.87_udp_1104.ovpn](servers/RU/RU_92.37.143.87_udp_1104.ovpn) | udp | 1104 | 215.6 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_184.82.79.73_tcp_1777.ovpn](servers/TH/TH_184.82.79.73_tcp_1777.ovpn) | tcp | 1777 | 221.5 ms | vpngate |
| 2 | [TH_27.130.41.136_udp_1835.ovpn](servers/TH/TH_27.130.41.136_udp_1835.ovpn) | udp | 1835 | 223.9 ms | vpngate |
| 3 | [TH_180.183.154.195_tcp_1441.ovpn](servers/TH/TH_180.183.154.195_tcp_1441.ovpn) | tcp | 1441 | 223.9 ms | vpngate |

<a id="ua"></a>
## 🇺🇦 Ukraine

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [UA_31.43.129.131_tcp_5555.ovpn](servers/UA/UA_31.43.129.131_tcp_5555.ovpn) | tcp | 5555 | 165.4 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
