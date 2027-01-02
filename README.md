# Free OpenVPN servers (auto-updated)

Updated **2027-01-02 19:58 UTC** - **7 countries**, **13 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇬🇩 [Grenada](#gd) | 1 | 92 ms |
| 🇯🇵 [Japan](#jp) | 3 | 163.8 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 188.5 ms |
| 🇷🇴 [Romania](#ro) | 1 | 172.5 ms |
| 🇹🇭 [Thailand](#th) | 2 | 247.2 ms |
| 🇺🇸 [United States](#us) | 2 | 69.1 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 248.8 ms |

<a id="gd"></a>
## 🇬🇩 Grenada

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GD_74.122.88.200_tcp_443.ovpn](servers/GD/GD_74.122.88.200_tcp_443.ovpn) | tcp | 443 | 92 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_118.0.88.143_udp_1122.ovpn](servers/JP/JP_118.0.88.143_udp_1122.ovpn) | udp | 1122 | 163.8 ms | vpngate |
| 2 | [JP_175.129.117.170_tcp_1213.ovpn](servers/JP/JP_175.129.117.170_tcp_1213.ovpn) | tcp | 1213 | 169 ms | vpngate |
| 3 | [JP_114.164.110.198_tcp_1674.ovpn](servers/JP/JP_114.164.110.198_tcp_1674.ovpn) | tcp | 1674 | 171.4 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_175.123.66.109_tcp_995.ovpn](servers/KR/KR_175.123.66.109_tcp_995.ovpn) | tcp | 995 | 188.5 ms | vpngate |
| 2 | [KR_121.155.166.24_tcp_995.ovpn](servers/KR/KR_121.155.166.24_tcp_995.ovpn) | tcp | 995 | 189.3 ms | vpngate |
| 3 | [KR_119.202.83.192_tcp_995.ovpn](servers/KR/KR_119.202.83.192_tcp_995.ovpn) | tcp | 995 | 191.8 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 172.5 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_184.22.168.234_udp_1840.ovpn](servers/TH/TH_184.22.168.234_udp_1840.ovpn) | udp | 1840 | 247.2 ms | vpngate |
| 2 | [TH_27.130.183.102_tcp_1374.ovpn](servers/TH/TH_27.130.183.102_tcp_1374.ovpn) | tcp | 1374 | 262.6 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_173.41.135.141_tcp_1587.ovpn](servers/US/US_173.41.135.141_tcp_1587.ovpn) | tcp | 1587 | 69.1 ms | vpngate |
| 2 | [US_47.229.129.14_tcp_1600.ovpn](servers/US/US_47.229.129.14_tcp_1600.ovpn) | tcp | 1600 | 81.3 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_115.75.13.5_tcp_1296.ovpn](servers/VN/VN_115.75.13.5_tcp_1296.ovpn) | tcp | 1296 | 248.8 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
