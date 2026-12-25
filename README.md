# Free OpenVPN servers (auto-updated)

Updated **2026-12-25 10:19 UTC** - **8 countries**, **14 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇨🇦 [Canada](#ca) | 1 | 47.8 ms |
| 🇯🇵 [Japan](#jp) | 3 | 154.4 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 173.4 ms |
| 🇷🇴 [Romania](#ro) | 1 | 156.7 ms |
| 🇷🇺 [Russian Federation](#ru) | 1 | 187.9 ms |
| 🇹🇭 [Thailand](#th) | 3 | 253.1 ms |
| 🇺🇸 [United States](#us) | 1 | 66.2 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 246.5 ms |

<a id="ca"></a>
## 🇨🇦 Canada

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [CA_142.188.86.170_tcp_1823.ovpn](servers/CA/CA_142.188.86.170_tcp_1823.ovpn) | tcp | 1823 | 47.8 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.220_tcp_443.ovpn](servers/JP/JP_219.100.37.220_tcp_443.ovpn) | tcp | 443 | 154.4 ms | vpngate |
| 2 | [JP_219.100.37.181_tcp_443.ovpn](servers/JP/JP_219.100.37.181_tcp_443.ovpn) | tcp | 443 | 154.5 ms | vpngate |
| 3 | [JP_219.100.37.27_tcp_443.ovpn](servers/JP/JP_219.100.37.27_tcp_443.ovpn) | tcp | 443 | 154.5 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_115.21.181.10_tcp_995.ovpn](servers/KR/KR_115.21.181.10_tcp_995.ovpn) | tcp | 995 | 173.4 ms | vpngate |
| 2 | [KR_220.84.13.241_tcp_995.ovpn](servers/KR/KR_220.84.13.241_tcp_995.ovpn) | tcp | 995 | 174.3 ms | vpngate |
| 3 | [KR_59.6.63.22_tcp_995.ovpn](servers/KR/KR_59.6.63.22_tcp_995.ovpn) | tcp | 995 | 174.4 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 156.7 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_2.63.122.122_tcp_1826.ovpn](servers/RU/RU_2.63.122.122_tcp_1826.ovpn) | tcp | 1826 | 187.9 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.21.135_udp_1519.ovpn](servers/TH/TH_27.130.21.135_udp_1519.ovpn) | udp | 1519 | 253.1 ms | vpngate |
| 2 | [TH_27.130.207.128_udp_1316.ovpn](servers/TH/TH_27.130.207.128_udp_1316.ovpn) | udp | 1316 | 254.1 ms | vpngate |
| 3 | [TH_27.130.108.27_udp_1621.ovpn](servers/TH/TH_27.130.108.27_udp_1621.ovpn) | udp | 1621 | 257 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_47.149.127.50_tcp_1841.ovpn](servers/US/US_47.149.127.50_tcp_1841.ovpn) | tcp | 1841 | 66.2 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_42.118.128.61_udp_44519.ovpn](servers/VN/VN_42.118.128.61_udp_44519.ovpn) | udp | 44519 | 246.5 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
