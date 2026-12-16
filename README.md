# Free OpenVPN servers (auto-updated)

Updated **2026-12-16 05:53 UTC** - **6 countries**, **11 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇦🇺 [Australia](#au) | 1 | 206.4 ms |
| 🇯🇵 [Japan](#jp) | 3 | 135.8 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 158.1 ms |
| 🇹🇭 [Thailand](#th) | 1 | 234.7 ms |
| 🇺🇸 [United States](#us) | 2 | 28.1 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 224.6 ms |

<a id="au"></a>
## 🇦🇺 Australia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [AU_202.144.170.53_tcp_1332.ovpn](servers/AU/AU_202.144.170.53_tcp_1332.ovpn) | tcp | 1332 | 206.4 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_175.132.193.61_tcp_1744.ovpn](servers/JP/JP_175.132.193.61_tcp_1744.ovpn) | tcp | 1744 | 135.8 ms | vpngate |
| 2 | [JP_219.100.37.58_tcp_443.ovpn](servers/JP/JP_219.100.37.58_tcp_443.ovpn) | tcp | 443 | 135.9 ms | vpngate |
| 3 | [JP_219.100.37.2_tcp_443.ovpn](servers/JP/JP_219.100.37.2_tcp_443.ovpn) | tcp | 443 | 136.1 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_220.117.95.231_tcp_1334.ovpn](servers/KR/KR_220.117.95.231_tcp_1334.ovpn) | tcp | 1334 | 158.1 ms | vpngate |
| 2 | [KR_211.194.138.171_tcp_1524.ovpn](servers/KR/KR_211.194.138.171_tcp_1524.ovpn) | tcp | 1524 | 158.2 ms | vpngate |
| 3 | [KR_112.173.55.224_tcp_995.ovpn](servers/KR/KR_112.173.55.224_tcp_995.ovpn) | tcp | 995 | 158.7 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.189.79_udp_1859.ovpn](servers/TH/TH_27.130.189.79_udp_1859.ovpn) | udp | 1859 | 234.7 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_38.49.242.56_udp_1975.ovpn](servers/US/US_38.49.242.56_udp_1975.ovpn) | udp | 1975 | 28.1 ms | vpngate |
| 2 | [US_35.135.43.241_udp_1494.ovpn](servers/US/US_35.135.43.241_udp_1494.ovpn) | udp | 1494 | 72.7 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_42.117.51.127_tcp_1419.ovpn](servers/VN/VN_42.117.51.127_tcp_1419.ovpn) | tcp | 1419 | 224.6 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
