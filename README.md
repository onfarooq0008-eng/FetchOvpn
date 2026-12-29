# Free OpenVPN servers (auto-updated)

Updated **2026-12-29 17:11 UTC** - **5 countries**, **11 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 107.6 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 129.8 ms |
| 🇷🇴 [Romania](#ro) | 1 | 115.3 ms |
| 🇹🇭 [Thailand](#th) | 3 | 195.8 ms |
| 🇺🇸 [United States](#us) | 1 | 21.8 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.91_tcp_443.ovpn](servers/JP/JP_219.100.37.91_tcp_443.ovpn) | tcp | 443 | 107.6 ms | vpngate |
| 2 | [JP_219.100.37.25_tcp_443.ovpn](servers/JP/JP_219.100.37.25_tcp_443.ovpn) | tcp | 443 | 107.7 ms | vpngate |
| 3 | [JP_219.100.37.27_tcp_443.ovpn](servers/JP/JP_219.100.37.27_tcp_443.ovpn) | tcp | 443 | 107.8 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_175.212.202.252_tcp_995.ovpn](servers/KR/KR_175.212.202.252_tcp_995.ovpn) | tcp | 995 | 129.8 ms | vpngate |
| 2 | [KR_125.141.69.206_tcp_1904.ovpn](servers/KR/KR_125.141.69.206_tcp_1904.ovpn) | tcp | 1904 | 130.1 ms | vpngate |
| 3 | [KR_117.123.68.21_tcp_995.ovpn](servers/KR/KR_117.123.68.21_tcp_995.ovpn) | tcp | 995 | 130.6 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 115.3 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.38.82_udp_1444.ovpn](servers/TH/TH_27.130.38.82_udp_1444.ovpn) | udp | 1444 | 195.8 ms | vpngate |
| 2 | [TH_27.130.59.219_udp_54073.ovpn](servers/TH/TH_27.130.59.219_udp_54073.ovpn) | udp | 54073 | 196.3 ms | vpngate |
| 3 | [TH_27.130.42.44_udp_1925.ovpn](servers/TH/TH_27.130.42.44_udp_1925.ovpn) | udp | 1925 | 198.3 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_50.39.225.192_tcp_1871.ovpn](servers/US/US_50.39.225.192_tcp_1871.ovpn) | tcp | 1871 | 21.8 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
