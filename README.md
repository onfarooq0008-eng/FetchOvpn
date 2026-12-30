# Free OpenVPN servers (auto-updated)

Updated **2026-12-30 06:07 UTC** - **8 countries**, **14 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇨🇦 [Canada](#ca) | 1 | 58.4 ms |
| 🇯🇵 [Japan](#jp) | 3 | 110.8 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 135.6 ms |
| 🇳🇱 [Netherlands](#nl) | 1 | 148.5 ms |
| 🇷🇴 [Romania](#ro) | 1 | 124 ms |
| 🇹🇭 [Thailand](#th) | 1 | 210.6 ms |
| 🇺🇸 [United States](#us) | 2 | 49 ms |
| 🇻🇳 [Viet Nam](#vn) | 2 | 192.3 ms |

<a id="ca"></a>
## 🇨🇦 Canada

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [CA_70.79.233.9_tcp_995.ovpn](servers/CA/CA_70.79.233.9_tcp_995.ovpn) | tcp | 995 | 58.4 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.167_tcp_443.ovpn](servers/JP/JP_219.100.37.167_tcp_443.ovpn) | tcp | 443 | 110.8 ms | vpngate |
| 2 | [JP_219.100.37.110_tcp_443.ovpn](servers/JP/JP_219.100.37.110_tcp_443.ovpn) | tcp | 443 | 110.9 ms | vpngate |
| 3 | [JP_219.100.37.49_tcp_443.ovpn](servers/JP/JP_219.100.37.49_tcp_443.ovpn) | tcp | 443 | 111 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_175.200.253.213_tcp_995.ovpn](servers/KR/KR_175.200.253.213_tcp_995.ovpn) | tcp | 995 | 135.6 ms | vpngate |
| 2 | [KR_59.5.39.246_tcp_1593.ovpn](servers/KR/KR_59.5.39.246_tcp_1593.ovpn) | tcp | 1593 | 136.3 ms | vpngate |
| 3 | [KR_121.185.208.81_tcp_995.ovpn](servers/KR/KR_121.185.208.81_tcp_995.ovpn) | tcp | 995 | 136.8 ms | vpngate |

<a id="nl"></a>
## 🇳🇱 Netherlands

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [NL_193.7.203.190_tcp_443.ovpn](servers/NL/NL_193.7.203.190_tcp_443.ovpn) | tcp | 443 | 148.5 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 124 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_125.27.248.54_tcp_1890.ovpn](servers/TH/TH_125.27.248.54_tcp_1890.ovpn) | tcp | 1890 | 210.6 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 49 ms | vpngate |
| 2 | [US_50.53.241.118_tcp_1371.ovpn](servers/US/US_50.53.241.118_tcp_1371.ovpn) | tcp | 1371 | 373.2 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_115.72.107.76_tcp_1550.ovpn](servers/VN/VN_115.72.107.76_tcp_1550.ovpn) | tcp | 1550 | 192.3 ms | vpngate |
| 2 | [VN_1.55.207.213_tcp_1271.ovpn](servers/VN/VN_1.55.207.213_tcp_1271.ovpn) | tcp | 1271 | 196.9 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
