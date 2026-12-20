# Free OpenVPN servers (auto-updated)

Updated **2026-12-20 21:30 UTC** - **9 countries**, **15 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇧🇾 [Belarus](#by) | 1 | 174.3 ms |
| 🇬🇧 [United Kingdom](#gb) | 1 | 209 ms |
| 🇭🇷 [Croatia (LOCAL Name: Hrvatska)](#hr) | 3 | 190.5 ms |
| 🇯🇵 [Japan](#jp) | 3 | 101.8 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 136.2 ms |
| 🇷🇸 [Serbia](#rs) | 1 | 189.4 ms |
| 🇷🇺 [Russian Federation](#ru) | 1 | 191.9 ms |
| 🇹🇭 [Thailand](#th) | 1 | 224.5 ms |
| 🇺🇸 [United States](#us) | 1 | 61.9 ms |

<a id="by"></a>
## 🇧🇾 Belarus

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [BY_46.53.210.243_udp_18957.ovpn](servers/BY/BY_46.53.210.243_udp_18957.ovpn) | udp | 18957 | 174.3 ms | vpngate |

<a id="gb"></a>
## 🇬🇧 United Kingdom

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GB_93.123.84.162_udp_40127.ovpn](servers/GB/GB_93.123.84.162_udp_40127.ovpn) | udp | 40127 | 209 ms | vpngate |

<a id="hr"></a>
## 🇭🇷 Croatia (LOCAL Name: Hrvatska)

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HR_150.40.105.23_tcp_443.ovpn](servers/HR/HR_150.40.105.23_tcp_443.ovpn) | tcp | 443 | 190.5 ms | vpngate |
| 2 | [HR_150.40.105.9_tcp_443.ovpn](servers/HR/HR_150.40.105.9_tcp_443.ovpn) | tcp | 443 | 196.5 ms | vpngate |
| 3 | [HR_150.40.105.12_tcp_443.ovpn](servers/HR/HR_150.40.105.12_tcp_443.ovpn) | tcp | 443 | 201.9 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.27_tcp_443.ovpn](servers/JP/JP_219.100.37.27_tcp_443.ovpn) | tcp | 443 | 101.8 ms | vpngate |
| 2 | [JP_219.100.37.177_tcp_443.ovpn](servers/JP/JP_219.100.37.177_tcp_443.ovpn) | tcp | 443 | 101.9 ms | vpngate |
| 3 | [JP_219.100.37.208_tcp_443.ovpn](servers/JP/JP_219.100.37.208_tcp_443.ovpn) | tcp | 443 | 102.5 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_211.104.178.53_tcp_1278.ovpn](servers/KR/KR_211.104.178.53_tcp_1278.ovpn) | tcp | 1278 | 136.2 ms | vpngate |
| 2 | [KR_211.197.16.167_tcp_995.ovpn](servers/KR/KR_211.197.16.167_tcp_995.ovpn) | tcp | 995 | 137.4 ms | vpngate |
| 3 | [KR_168.126.13.106_tcp_995.ovpn](servers/KR/KR_168.126.13.106_tcp_995.ovpn) | tcp | 995 | 137.7 ms | vpngate |

<a id="rs"></a>
## 🇷🇸 Serbia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RS_217.79.148.246_tcp_1541.ovpn](servers/RS/RS_217.79.148.246_tcp_1541.ovpn) | tcp | 1541 | 189.4 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_109.68.187.94_tcp_1661.ovpn](servers/RU/RU_109.68.187.94_tcp_1661.ovpn) | tcp | 1661 | 191.9 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.47.4_udp_1290.ovpn](servers/TH/TH_27.130.47.4_udp_1290.ovpn) | udp | 1290 | 224.5 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 61.9 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
