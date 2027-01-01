# Free OpenVPN servers (auto-updated)

Updated **2027-01-01 06:41 UTC** - **8 countries**, **13 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇧🇷 [Brazil](#br) | 1 | 168.7 ms |
| 🇭🇺 [Hungary](#hu) | 1 | 284.2 ms |
| 🇯🇵 [Japan](#jp) | 3 | 107.4 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 129.7 ms |
| 🇳🇱 [Netherlands](#nl) | 1 | 225.5 ms |
| 🇷🇴 [Romania](#ro) | 1 | 115.6 ms |
| 🇺🇸 [United States](#us) | 1 | 63.1 ms |
| 🇻🇳 [Viet Nam](#vn) | 2 | 184 ms |

<a id="br"></a>
## 🇧🇷 Brazil

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [BR_138.117.182.120_udp_6024.ovpn](servers/BR/BR_138.117.182.120_udp_6024.ovpn) | udp | 6024 | 168.7 ms | vpngate |

<a id="hu"></a>
## 🇭🇺 Hungary

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HU_145.236.49.90_tcp_1640.ovpn](servers/HU/HU_145.236.49.90_tcp_1640.ovpn) | tcp | 1640 | 284.2 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.175_tcp_443.ovpn](servers/JP/JP_219.100.37.175_tcp_443.ovpn) | tcp | 443 | 107.4 ms | vpngate |
| 2 | [JP_219.100.37.194_tcp_443.ovpn](servers/JP/JP_219.100.37.194_tcp_443.ovpn) | tcp | 443 | 107.4 ms | vpngate |
| 3 | [JP_219.100.37.198_tcp_443.ovpn](servers/JP/JP_219.100.37.198_tcp_443.ovpn) | tcp | 443 | 107.6 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_39.125.107.107_tcp_995.ovpn](servers/KR/KR_39.125.107.107_tcp_995.ovpn) | tcp | 995 | 129.7 ms | vpngate |
| 2 | [KR_222.96.225.229_tcp_995.ovpn](servers/KR/KR_222.96.225.229_tcp_995.ovpn) | tcp | 995 | 130.3 ms | vpngate |
| 3 | [KR_124.216.168.202_tcp_995.ovpn](servers/KR/KR_124.216.168.202_tcp_995.ovpn) | tcp | 995 | 130.9 ms | vpngate |

<a id="nl"></a>
## 🇳🇱 Netherlands

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [NL_109.66.245.72_udp_36525.ovpn](servers/NL/NL_109.66.245.72_udp_36525.ovpn) | udp | 36525 | 225.5 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 115.6 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_69.178.55.98_tcp_1957.ovpn](servers/US/US_69.178.55.98_tcp_1957.ovpn) | tcp | 1957 | 63.1 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_42.119.207.65_tcp_1443.ovpn](servers/VN/VN_42.119.207.65_tcp_1443.ovpn) | tcp | 1443 | 184 ms | vpngate |
| 2 | [VN_42.113.121.116_tcp_1242.ovpn](servers/VN/VN_42.113.121.116_tcp_1242.ovpn) | tcp | 1242 | 185.4 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
