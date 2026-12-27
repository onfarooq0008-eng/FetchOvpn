# Free OpenVPN servers (auto-updated)

Updated **2026-12-27 05:34 UTC** - **3 countries**, **8 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 100.9 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 122.5 ms |
| 🇺🇸 [United States](#us) | 2 | 52.8 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.222_tcp_443.ovpn](servers/JP/JP_219.100.37.222_tcp_443.ovpn) | tcp | 443 | 100.9 ms | vpngate |
| 2 | [JP_219.100.37.60_tcp_443.ovpn](servers/JP/JP_219.100.37.60_tcp_443.ovpn) | tcp | 443 | 101.1 ms | vpngate |
| 3 | [JP_219.100.37.107_tcp_443.ovpn](servers/JP/JP_219.100.37.107_tcp_443.ovpn) | tcp | 443 | 101.1 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_14.42.131.238_tcp_995.ovpn](servers/KR/KR_14.42.131.238_tcp_995.ovpn) | tcp | 995 | 122.5 ms | vpngate |
| 2 | [KR_14.46.190.186_tcp_995.ovpn](servers/KR/KR_14.46.190.186_tcp_995.ovpn) | tcp | 995 | 122.7 ms | vpngate |
| 3 | [KR_211.59.179.59_tcp_1998.ovpn](servers/KR/KR_211.59.179.59_tcp_1998.ovpn) | tcp | 1998 | 122.8 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_135.135.212.212_tcp_1858.ovpn](servers/US/US_135.135.212.212_tcp_1858.ovpn) | tcp | 1858 | 52.8 ms | vpngate |
| 2 | [US_70.22.134.111_tcp_1437.ovpn](servers/US/US_70.22.134.111_tcp_1437.ovpn) | tcp | 1437 | 82.1 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
