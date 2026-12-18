# Free OpenVPN servers (auto-updated)

Updated **2026-12-18 09:28 UTC** - **8 countries**, **14 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇬🇩 [Grenada](#gd) | 1 | 143.6 ms |
| 🇯🇵 [Japan](#jp) | 3 | 99 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 128.1 ms |
| 🇷🇴 [Romania](#ro) | 1 | 136.5 ms |
| 🇷🇺 [Russian Federation](#ru) | 1 | 231 ms |
| 🇹🇭 [Thailand](#th) | 2 | 209.8 ms |
| 🇹🇼 [Taiwan](#tw) | 1 | 164.1 ms |
| 🇺🇸 [United States](#us) | 2 | 26 ms |

<a id="gd"></a>
## 🇬🇩 Grenada

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GD_74.122.88.200_tcp_443.ovpn](servers/GD/GD_74.122.88.200_tcp_443.ovpn) | tcp | 443 | 143.6 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.85_tcp_443.ovpn](servers/JP/JP_219.100.37.85_tcp_443.ovpn) | tcp | 443 | 99 ms | vpngate |
| 2 | [JP_219.100.37.171_tcp_443.ovpn](servers/JP/JP_219.100.37.171_tcp_443.ovpn) | tcp | 443 | 99.4 ms | vpngate |
| 3 | [JP_219.100.37.27_tcp_443.ovpn](servers/JP/JP_219.100.37.27_tcp_443.ovpn) | tcp | 443 | 100 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_14.43.106.184_tcp_1303.ovpn](servers/KR/KR_14.43.106.184_tcp_1303.ovpn) | tcp | 1303 | 128.1 ms | vpngate |
| 2 | [KR_124.111.152.70_tcp_1463.ovpn](servers/KR/KR_124.111.152.70_tcp_1463.ovpn) | tcp | 1463 | 131.1 ms | vpngate |
| 3 | [KR_121.178.46.161_tcp_1427.ovpn](servers/KR/KR_121.178.46.161_tcp_1427.ovpn) | tcp | 1427 | 132.1 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 136.5 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_46.180.194.40_tcp_1639.ovpn](servers/RU/RU_46.180.194.40_tcp_1639.ovpn) | tcp | 1639 | 231 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.213.58_udp_1953.ovpn](servers/TH/TH_27.130.213.58_udp_1953.ovpn) | udp | 1953 | 209.8 ms | vpngate |
| 2 | [TH_184.82.114.14_tcp_1930.ovpn](servers/TH/TH_184.82.114.14_tcp_1930.ovpn) | tcp | 1930 | 216.9 ms | vpngate |

<a id="tw"></a>
## 🇹🇼 Taiwan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TW_36.228.97.118_tcp_443.ovpn](servers/TW/TW_36.228.97.118_tcp_443.ovpn) | tcp | 443 | 164.1 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_23.93.249.44_tcp_1433.ovpn](servers/US/US_23.93.249.44_tcp_1433.ovpn) | tcp | 1433 | 26 ms | vpngate |
| 2 | [US_38.13.11.64_tcp_1329.ovpn](servers/US/US_38.13.11.64_tcp_1329.ovpn) | tcp | 1329 | 37.2 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
