# Free OpenVPN servers (auto-updated)

Updated **2026-12-29 23:29 UTC** - **6 countries**, **11 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇭🇺 [Hungary](#hu) | 1 | 110.4 ms |
| 🇯🇵 [Japan](#jp) | 3 | 154 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 174 ms |
| 🇳🇱 [Netherlands](#nl) | 1 | 91.6 ms |
| 🇷🇴 [Romania](#ro) | 1 | 170.6 ms |
| 🇺🇸 [United States](#us) | 2 | 24.3 ms |

<a id="hu"></a>
## 🇭🇺 Hungary

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HU_85.67.226.229_udp_1643.ovpn](servers/HU/HU_85.67.226.229_udp_1643.ovpn) | udp | 1643 | 110.4 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.120_tcp_443.ovpn](servers/JP/JP_219.100.37.120_tcp_443.ovpn) | tcp | 443 | 154 ms | vpngate |
| 2 | [JP_219.100.37.206_tcp_443.ovpn](servers/JP/JP_219.100.37.206_tcp_443.ovpn) | tcp | 443 | 154.2 ms | vpngate |
| 3 | [JP_219.100.37.5_tcp_443.ovpn](servers/JP/JP_219.100.37.5_tcp_443.ovpn) | tcp | 443 | 154.2 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_121.142.148.62_tcp_995.ovpn](servers/KR/KR_121.142.148.62_tcp_995.ovpn) | tcp | 995 | 174 ms | vpngate |
| 2 | [KR_183.103.132.202_tcp_995.ovpn](servers/KR/KR_183.103.132.202_tcp_995.ovpn) | tcp | 995 | 174.5 ms | vpngate |
| 3 | [KR_121.165.121.91_tcp_995.ovpn](servers/KR/KR_121.165.121.91_tcp_995.ovpn) | tcp | 995 | 175.4 ms | vpngate |

<a id="nl"></a>
## 🇳🇱 Netherlands

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [NL_193.7.203.190_tcp_443.ovpn](servers/NL/NL_193.7.203.190_tcp_443.ovpn) | tcp | 443 | 91.6 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 170.6 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 24.3 ms | vpngate |
| 2 | [US_135.135.212.212_tcp_1858.ovpn](servers/US/US_135.135.212.212_tcp_1858.ovpn) | tcp | 1858 | 43.2 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
