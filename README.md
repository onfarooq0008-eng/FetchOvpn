# Free OpenVPN servers (auto-updated)

Updated **2026-12-13 05:56 UTC** - **7 countries**, **14 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇯🇵 [Japan](#jp) | 3 | 136.2 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 157 ms |
| 🇷🇴 [Romania](#ro) | 1 | 138.7 ms |
| 🇷🇺 [Russian Federation](#ru) | 1 | 177.7 ms |
| 🇹🇭 [Thailand](#th) | 3 | 223.5 ms |
| 🇺🇸 [United States](#us) | 2 | 19 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 209.2 ms |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.211_tcp_443.ovpn](servers/JP/JP_219.100.37.211_tcp_443.ovpn) | tcp | 443 | 136.2 ms | vpngate |
| 2 | [JP_219.100.37.29_tcp_443.ovpn](servers/JP/JP_219.100.37.29_tcp_443.ovpn) | tcp | 443 | 137.3 ms | vpngate |
| 3 | [JP_36.13.158.166_tcp_1367.ovpn](servers/JP/JP_36.13.158.166_tcp_1367.ovpn) | tcp | 1367 | 137.7 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_220.123.64.32_tcp_995.ovpn](servers/KR/KR_220.123.64.32_tcp_995.ovpn) | tcp | 995 | 157 ms | vpngate |
| 2 | [KR_218.153.159.13_tcp_995.ovpn](servers/KR/KR_218.153.159.13_tcp_995.ovpn) | tcp | 995 | 157.4 ms | vpngate |
| 3 | [KR_211.38.219.135_tcp_995.ovpn](servers/KR/KR_211.38.219.135_tcp_995.ovpn) | tcp | 995 | 157.6 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 138.7 ms | vpngate |

<a id="ru"></a>
## 🇷🇺 Russian Federation

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RU_188.168.161.66_tcp_1315.ovpn](servers/RU/RU_188.168.161.66_tcp_1315.ovpn) | tcp | 1315 | 177.7 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_183.89.27.245_udp_1965.ovpn](servers/TH/TH_183.89.27.245_udp_1965.ovpn) | udp | 1965 | 223.5 ms | vpngate |
| 2 | [TH_183.89.60.46_udp_1478.ovpn](servers/TH/TH_183.89.60.46_udp_1478.ovpn) | udp | 1478 | 224.8 ms | vpngate |
| 3 | [TH_27.145.85.13_udp_4048.ovpn](servers/TH/TH_27.145.85.13_udp_4048.ovpn) | udp | 4048 | 237.4 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_198.98.207.112_tcp_1260.ovpn](servers/US/US_198.98.207.112_tcp_1260.ovpn) | tcp | 1260 | 19 ms | vpngate |
| 2 | [US_67.149.59.86_tcp_1564.ovpn](servers/US/US_67.149.59.86_tcp_1564.ovpn) | tcp | 1564 | 32.6 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_1.53.205.104_tcp_1342.ovpn](servers/VN/VN_1.53.205.104_tcp_1342.ovpn) | tcp | 1342 | 209.2 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
