# Free OpenVPN servers (auto-updated)

Updated **2027-01-01 23:30 UTC** - **4 countries**, **8 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇫🇷 [France](#fr) | 1 | 160.1 ms |
| 🇯🇵 [Japan](#jp) | 3 | 99.6 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 126.7 ms |
| 🇷🇴 [Romania](#ro) | 1 | 138.3 ms |

<a id="fr"></a>
## 🇫🇷 France

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [FR_82.126.40.235_tcp_1907.ovpn](servers/FR/FR_82.126.40.235_tcp_1907.ovpn) | tcp | 1907 | 160.1 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.25_tcp_443.ovpn](servers/JP/JP_219.100.37.25_tcp_443.ovpn) | tcp | 443 | 99.6 ms | vpngate |
| 2 | [JP_219.100.37.212_tcp_443.ovpn](servers/JP/JP_219.100.37.212_tcp_443.ovpn) | tcp | 443 | 101.8 ms | vpngate |
| 3 | [JP_219.100.37.27_tcp_443.ovpn](servers/JP/JP_219.100.37.27_tcp_443.ovpn) | tcp | 443 | 104.8 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_58.120.113.186_tcp_1288.ovpn](servers/KR/KR_58.120.113.186_tcp_1288.ovpn) | tcp | 1288 | 126.7 ms | vpngate |
| 2 | [KR_220.123.49.114_tcp_1911.ovpn](servers/KR/KR_220.123.49.114_tcp_1911.ovpn) | tcp | 1911 | 130.1 ms | vpngate |
| 3 | [KR_210.113.75.95_tcp_995.ovpn](servers/KR/KR_210.113.75.95_tcp_995.ovpn) | tcp | 995 | 133.1 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 138.3 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
