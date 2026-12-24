# Free OpenVPN servers (auto-updated)

Updated **2026-12-24 18:41 UTC** - **5 countries**, **11 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 104.8 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 129.8 ms |
| 🇹🇭 [Thailand](#th) | 3 | 219.5 ms |
| 🇹🇼 [Taiwan](#tw) | 1 | 155.9 ms |
| 🇺🇸 [United States](#us) | 1 | 33.8 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.91_tcp_443.ovpn](servers/JP/JP_219.100.37.91_tcp_443.ovpn) | tcp | 443 | 104.8 ms | vpngate |
| 2 | [JP_219.100.37.85_tcp_443.ovpn](servers/JP/JP_219.100.37.85_tcp_443.ovpn) | tcp | 443 | 106.6 ms | vpngate |
| 3 | [JP_219.100.37.27_tcp_443.ovpn](servers/JP/JP_219.100.37.27_tcp_443.ovpn) | tcp | 443 | 108 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_61.76.87.157_tcp_995.ovpn](servers/KR/KR_61.76.87.157_tcp_995.ovpn) | tcp | 995 | 129.8 ms | vpngate |
| 2 | [KR_118.42.53.222_tcp_995.ovpn](servers/KR/KR_118.42.53.222_tcp_995.ovpn) | tcp | 995 | 132.9 ms | vpngate |
| 3 | [KR_14.72.158.13_tcp_1933.ovpn](servers/KR/KR_14.72.158.13_tcp_1933.ovpn) | tcp | 1933 | 133.3 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.118.113_udp_1226.ovpn](servers/TH/TH_27.130.118.113_udp_1226.ovpn) | udp | 1226 | 219.5 ms | vpngate |
| 2 | [TH_27.130.46.230_udp_1414.ovpn](servers/TH/TH_27.130.46.230_udp_1414.ovpn) | udp | 1414 | 227.7 ms | vpngate |
| 3 | [TH_27.130.86.163_udp_1457.ovpn](servers/TH/TH_27.130.86.163_udp_1457.ovpn) | udp | 1457 | 235.9 ms | vpngate |

<a id="tw"></a>
## 🇹🇼 Taiwan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TW_114.43.162.138_tcp_995.ovpn](servers/TW/TW_114.43.162.138_tcp_995.ovpn) | tcp | 995 | 155.9 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_47.152.34.147_tcp_1350.ovpn](servers/US/US_47.152.34.147_tcp_1350.ovpn) | tcp | 1350 | 33.8 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
