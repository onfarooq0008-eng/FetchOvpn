# Free OpenVPN servers (auto-updated)

Updated **2026-12-24 10:11 UTC** - **5 countries**, **13 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇭🇷 [Croatia (LOCAL Name: Hrvatska)](#hr) | 3 | 194.3 ms |
| 🇯🇵 [Japan](#jp) | 3 | 97.5 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 134 ms |
| 🇷🇺 [Russian Federation](#ru) | 1 | 214.9 ms |
| 🇹🇭 [Thailand](#th) | 3 | 207.1 ms |

<a id="hr"></a>
## 🇭🇷 Croatia (LOCAL Name: Hrvatska)

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HR_150.40.105.7_tcp_443.ovpn](servers/HR/HR_150.40.105.7_tcp_443.ovpn) | tcp | 443 | 194.3 ms | vpngate |
| 2 | [HR_150.40.105.12_tcp_443.ovpn](servers/HR/HR_150.40.105.12_tcp_443.ovpn) | tcp | 443 | 196.2 ms | vpngate |
| 3 | [HR_150.40.105.9_tcp_443.ovpn](servers/HR/HR_150.40.105.9_tcp_443.ovpn) | tcp | 443 | 200.5 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.178_tcp_443.ovpn](servers/JP/JP_219.100.37.178_tcp_443.ovpn) | tcp | 443 | 97.5 ms | vpngate |
| 2 | [JP_219.100.37.208_tcp_443.ovpn](servers/JP/JP_219.100.37.208_tcp_443.ovpn) | tcp | 443 | 102.3 ms | vpngate |
| 3 | [JP_219.100.37.25_tcp_443.ovpn](servers/JP/JP_219.100.37.25_tcp_443.ovpn) | tcp | 443 | 102.8 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_125.136.28.172_tcp_1992.ovpn](servers/KR/KR_125.136.28.172_tcp_1992.ovpn) | tcp | 1992 | 134 ms | vpngate |
| 2 | [KR_125.140.154.31_tcp_995.ovpn](servers/KR/KR_125.140.154.31_tcp_995.ovpn) | tcp | 995 | 134.2 ms | vpngate |
| 3 | [KR_183.97.226.15_tcp_995.ovpn](servers/KR/KR_183.97.226.15_tcp_995.ovpn) | tcp | 995 | 134.2 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_188.232.150.215_tcp_995.ovpn](servers/RU/RU_188.232.150.215_tcp_995.ovpn) | tcp | 995 | 214.9 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.13.2_udp_1519.ovpn](servers/TH/TH_27.130.13.2_udp_1519.ovpn) | udp | 1519 | 207.1 ms | vpngate |
| 2 | [TH_49.48.68.71_tcp_1350.ovpn](servers/TH/TH_49.48.68.71_tcp_1350.ovpn) | tcp | 1350 | 224.1 ms | vpngate |
| 3 | [TH_27.130.198.24_tcp_1582.ovpn](servers/TH/TH_27.130.198.24_tcp_1582.ovpn) | tcp | 1582 | 231.4 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
