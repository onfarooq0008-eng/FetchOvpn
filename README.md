# Free OpenVPN servers (auto-updated)

Updated **2026-12-19 04:59 UTC** - **7 countries**, **15 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇦🇷 [Argentina](#ar) | 2 | 227 ms |
| 🇨🇷 [Costa Rica](#cr) | 1 | 170.3 ms |
| 🇯🇵 [Japan](#jp) | 3 | 93.8 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 128.7 ms |
| 🇷🇴 [Romania](#ro) | 1 | 137.6 ms |
| 🇹🇭 [Thailand](#th) | 3 | 214.9 ms |
| 🇺🇸 [United States](#us) | 2 | 62.6 ms |

<a id="ar"></a>
## 🇦🇷 Argentina

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [AR_186.158.220.152_udp_6002.ovpn](servers/AR/AR_186.158.220.152_udp_6002.ovpn) | udp | 6002 | 227 ms | vpngate |
| 2 | [AR_181.117.29.225_udp_3787.ovpn](servers/AR/AR_181.117.29.225_udp_3787.ovpn) | udp | 3787 | 251.3 ms | vpngate |

<a id="cr"></a>
## 🇨🇷 Costa Rica

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [CR_186.32.194.80_tcp_1257.ovpn](servers/CR/CR_186.32.194.80_tcp_1257.ovpn) | tcp | 1257 | 170.3 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.25_tcp_443.ovpn](servers/JP/JP_219.100.37.25_tcp_443.ovpn) | tcp | 443 | 93.8 ms | vpngate |
| 2 | [JP_219.100.37.171_tcp_443.ovpn](servers/JP/JP_219.100.37.171_tcp_443.ovpn) | tcp | 443 | 98.8 ms | vpngate |
| 3 | [JP_219.100.37.217_tcp_443.ovpn](servers/JP/JP_219.100.37.217_tcp_443.ovpn) | tcp | 443 | 103 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_14.43.106.184_tcp_1303.ovpn](servers/KR/KR_14.43.106.184_tcp_1303.ovpn) | tcp | 1303 | 128.7 ms | vpngate |
| 2 | [KR_124.111.152.70_tcp_1463.ovpn](servers/KR/KR_124.111.152.70_tcp_1463.ovpn) | tcp | 1463 | 131 ms | vpngate |
| 3 | [KR_210.223.231.217_tcp_1252.ovpn](servers/KR/KR_210.223.231.217_tcp_1252.ovpn) | tcp | 1252 | 132.2 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 137.6 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.205.72_udp_1805.ovpn](servers/TH/TH_27.130.205.72_udp_1805.ovpn) | udp | 1805 | 214.9 ms | vpngate |
| 2 | [TH_49.48.68.71_tcp_1350.ovpn](servers/TH/TH_49.48.68.71_tcp_1350.ovpn) | tcp | 1350 | 233.6 ms | vpngate |
| 3 | [TH_183.88.40.77_udp_1805.ovpn](servers/TH/TH_183.88.40.77_udp_1805.ovpn) | udp | 1805 | 238.9 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 62.6 ms | vpngate |
| 2 | [US_64.233.229.158_tcp_1502.ovpn](servers/US/US_64.233.229.158_tcp_1502.ovpn) | tcp | 1502 | 90 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
