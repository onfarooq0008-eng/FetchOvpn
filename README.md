# Free OpenVPN servers (auto-updated)

Updated **2026-12-18 21:53 UTC** - **8 countries**, **14 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇬🇩 [Grenada](#gd) | 1 | 101.5 ms |
| 🇯🇵 [Japan](#jp) | 3 | 135.6 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 156.4 ms |
| 🇷🇴 [Romania](#ro) | 1 | 137.4 ms |
| 🇹🇭 [Thailand](#th) | 2 | 224.3 ms |
| 🇹🇼 [Taiwan](#tw) | 1 | 167.9 ms |
| 🇺🇸 [United States](#us) | 2 | 12.9 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 215.8 ms |

<a id="gd"></a>
## 🇬🇩 Grenada

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GD_74.122.88.200_tcp_443.ovpn](servers/GD/GD_74.122.88.200_tcp_443.ovpn) | tcp | 443 | 101.5 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.162_tcp_443.ovpn](servers/JP/JP_219.100.37.162_tcp_443.ovpn) | tcp | 443 | 135.6 ms | vpngate |
| 2 | [JP_147.192.109.104_tcp_1216.ovpn](servers/JP/JP_147.192.109.104_tcp_1216.ovpn) | tcp | 1216 | 135.9 ms | vpngate |
| 3 | [JP_219.100.37.181_tcp_443.ovpn](servers/JP/JP_219.100.37.181_tcp_443.ovpn) | tcp | 443 | 136.2 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_180.182.139.209_tcp_995.ovpn](servers/KR/KR_180.182.139.209_tcp_995.ovpn) | tcp | 995 | 156.4 ms | vpngate |
| 2 | [KR_175.199.235.10_tcp_995.ovpn](servers/KR/KR_175.199.235.10_tcp_995.ovpn) | tcp | 995 | 156.5 ms | vpngate |
| 3 | [KR_211.226.71.219_tcp_1808.ovpn](servers/KR/KR_211.226.71.219_tcp_1808.ovpn) | tcp | 1808 | 158.2 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 137.4 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.65.174_tcp_1897.ovpn](servers/TH/TH_27.130.65.174_tcp_1897.ovpn) | tcp | 1897 | 224.3 ms | vpngate |
| 2 | [TH_183.89.25.39_tcp_1905.ovpn](servers/TH/TH_183.89.25.39_tcp_1905.ovpn) | tcp | 1905 | 226.2 ms | vpngate |

<a id="tw"></a>
## 🇹🇼 Taiwan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TW_140.111.148.17_tcp_992.ovpn](servers/TW/TW_140.111.148.17_tcp_992.ovpn) | tcp | 992 | 167.9 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 12.9 ms | vpngate |
| 2 | [US_207.237.64.101_tcp_995.ovpn](servers/US/US_207.237.64.101_tcp_995.ovpn) | tcp | 995 | 43.1 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_113.22.125.144_tcp_1343.ovpn](servers/VN/VN_113.22.125.144_tcp_1343.ovpn) | tcp | 1343 | 215.8 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
