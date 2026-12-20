# Free OpenVPN servers (auto-updated)

Updated **2026-12-20 17:14 UTC** - **8 countries**, **14 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇬🇧 [United Kingdom](#gb) | 1 | 91.6 ms |
| 🇭🇷 [Croatia (LOCAL Name: Hrvatska)](#hr) | 2 | 129 ms |
| 🇯🇵 [Japan](#jp) | 3 | 154.3 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 173.8 ms |
| 🇷🇴 [Romania](#ro) | 1 | 155.9 ms |
| 🇹🇭 [Thailand](#th) | 2 | 252.5 ms |
| 🇹🇼 [Taiwan](#tw) | 1 | 212.4 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 238.9 ms |

<a id="gb"></a>
## 🇬🇧 United Kingdom

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GB_46.64.38.241_tcp_1231.ovpn](servers/GB/GB_46.64.38.241_tcp_1231.ovpn) | tcp | 1231 | 91.6 ms | vpngate |

<a id="hr"></a>
## 🇭🇷 Croatia (LOCAL Name: Hrvatska)

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HR_150.40.105.6_tcp_443.ovpn](servers/HR/HR_150.40.105.6_tcp_443.ovpn) | tcp | 443 | 129 ms | vpngate |
| 2 | [HR_150.40.105.23_tcp_443.ovpn](servers/HR/HR_150.40.105.23_tcp_443.ovpn) | tcp | 443 | 133.1 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_90.149.58.33_tcp_1248.ovpn](servers/JP/JP_90.149.58.33_tcp_1248.ovpn) | tcp | 1248 | 154.3 ms | vpngate |
| 2 | [JP_147.192.116.48_tcp_1624.ovpn](servers/JP/JP_147.192.116.48_tcp_1624.ovpn) | tcp | 1624 | 154.4 ms | vpngate |
| 3 | [JP_219.100.37.169_tcp_443.ovpn](servers/JP/JP_219.100.37.169_tcp_443.ovpn) | tcp | 443 | 154.7 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_121.171.191.39_tcp_995.ovpn](servers/KR/KR_121.171.191.39_tcp_995.ovpn) | tcp | 995 | 173.8 ms | vpngate |
| 2 | [KR_58.78.145.112_tcp_1937.ovpn](servers/KR/KR_58.78.145.112_tcp_1937.ovpn) | tcp | 1937 | 174.9 ms | vpngate |
| 3 | [KR_221.162.188.86_tcp_995.ovpn](servers/KR/KR_221.162.188.86_tcp_995.ovpn) | tcp | 995 | 175 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 155.9 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_49.228.59.54_tcp_1631.ovpn](servers/TH/TH_49.228.59.54_tcp_1631.ovpn) | tcp | 1631 | 252.5 ms | vpngate |
| 2 | [TH_27.130.78.220_udp_1883.ovpn](servers/TH/TH_27.130.78.220_udp_1883.ovpn) | udp | 1883 | 257.3 ms | vpngate |

<a id="tw"></a>
## 🇹🇼 Taiwan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TW_140.111.148.17_tcp_992.ovpn](servers/TW/TW_140.111.148.17_tcp_992.ovpn) | tcp | 992 | 212.4 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_42.117.128.46_tcp_1343.ovpn](servers/VN/VN_42.117.128.46_tcp_1343.ovpn) | tcp | 1343 | 238.9 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
