# Free OpenVPN servers (auto-updated)

Updated **2026-12-08 18:10 UTC** - **5 countries**, **10 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 100.1 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 120.3 ms |
| 🇷🇴 [Romania](#ro) | 1 | 111.1 ms |
| 🇹🇭 [Thailand](#th) | 2 | 185.8 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 182.6 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.50_tcp_443.ovpn](servers/JP/JP_219.100.37.50_tcp_443.ovpn) | tcp | 443 | 100.1 ms | vpngate |
| 2 | [JP_219.100.37.166_tcp_443.ovpn](servers/JP/JP_219.100.37.166_tcp_443.ovpn) | tcp | 443 | 100.5 ms | vpngate |
| 3 | [JP_219.100.37.56_tcp_443.ovpn](servers/JP/JP_219.100.37.56_tcp_443.ovpn) | tcp | 443 | 100.6 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_121.159.143.36_tcp_995.ovpn](servers/KR/KR_121.159.143.36_tcp_995.ovpn) | tcp | 995 | 120.3 ms | vpngate |
| 2 | [KR_220.121.252.209_tcp_995.ovpn](servers/KR/KR_220.121.252.209_tcp_995.ovpn) | tcp | 995 | 123 ms | vpngate |
| 3 | [KR_175.200.186.38_tcp_1292.ovpn](servers/KR/KR_175.200.186.38_tcp_1292.ovpn) | tcp | 1292 | 124.8 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 111.1 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_125.24.10.181_udp_1206.ovpn](servers/TH/TH_125.24.10.181_udp_1206.ovpn) | udp | 1206 | 185.8 ms | vpngate |
| 2 | [TH_27.130.100.46_udp_1313.ovpn](servers/TH/TH_27.130.100.46_udp_1313.ovpn) | udp | 1313 | 193.1 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_42.118.208.83_udp_43059.ovpn](servers/VN/VN_42.118.208.83_udp_43059.ovpn) | udp | 43059 | 182.6 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
