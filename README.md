# Free OpenVPN servers (auto-updated)

Updated **2026-12-26 09:47 UTC** - **5 countries**, **12 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 99.4 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 130.9 ms |
| 🇷🇴 [Romania](#ro) | 1 | 140.1 ms |
| 🇹🇭 [Thailand](#th) | 3 | 207.5 ms |
| 🇺🇸 [United States](#us) | 2 | 53.9 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.177_tcp_443.ovpn](servers/JP/JP_219.100.37.177_tcp_443.ovpn) | tcp | 443 | 99.4 ms | vpngate |
| 2 | [JP_219.100.37.25_tcp_443.ovpn](servers/JP/JP_219.100.37.25_tcp_443.ovpn) | tcp | 443 | 100.1 ms | vpngate |
| 3 | [JP_219.100.37.124_tcp_443.ovpn](servers/JP/JP_219.100.37.124_tcp_443.ovpn) | tcp | 443 | 101.1 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_220.81.67.152_tcp_995.ovpn](servers/KR/KR_220.81.67.152_tcp_995.ovpn) | tcp | 995 | 130.9 ms | vpngate |
| 2 | [KR_218.159.1.213_tcp_1745.ovpn](servers/KR/KR_218.159.1.213_tcp_1745.ovpn) | tcp | 1745 | 134.2 ms | vpngate |
| 3 | [KR_203.254.127.203_tcp_1358.ovpn](servers/KR/KR_203.254.127.203_tcp_1358.ovpn) | tcp | 1358 | 134.7 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 140.1 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_223.204.192.60_tcp_1831.ovpn](servers/TH/TH_223.204.192.60_tcp_1831.ovpn) | tcp | 1831 | 207.5 ms | vpngate |
| 2 | [TH_58.136.57.159_tcp_1930.ovpn](servers/TH/TH_58.136.57.159_tcp_1930.ovpn) | tcp | 1930 | 211.8 ms | vpngate |
| 3 | [TH_27.130.36.149_udp_1364.ovpn](servers/TH/TH_27.130.36.149_udp_1364.ovpn) | udp | 1364 | 212.2 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_50.39.225.192_tcp_1871.ovpn](servers/US/US_50.39.225.192_tcp_1871.ovpn) | tcp | 1871 | 53.9 ms | vpngate |
| 2 | [US_47.232.214.214_tcp_1488.ovpn](servers/US/US_47.232.214.214_tcp_1488.ovpn) | tcp | 1488 | 672.1 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
