# Free OpenVPN servers (auto-updated)

Updated **2026-12-28 22:20 UTC** - **8 countries**, **15 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇭🇷 [Croatia (LOCAL Name: Hrvatska)](#hr) | 1 | 134.7 ms |
| 🇯🇵 [Japan](#jp) | 3 | 154 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 174.7 ms |
| 🇳🇱 [Netherlands](#nl) | 1 | 90.4 ms |
| 🇸🇦 [Saudi Arabia](#sa) | 1 | 186.7 ms |
| 🇹🇭 [Thailand](#th) | 1 | 262.3 ms |
| 🇺🇸 [United States](#us) | 2 | 23.9 ms |
| 🇻🇳 [Viet Nam](#vn) | 3 | 245.1 ms |

<a id="hr"></a>
## 🇭🇷 Croatia (LOCAL Name: Hrvatska)

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HR_150.40.105.24_tcp_443.ovpn](servers/HR/HR_150.40.105.24_tcp_443.ovpn) | tcp | 443 | 134.7 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.114_tcp_443.ovpn](servers/JP/JP_219.100.37.114_tcp_443.ovpn) | tcp | 443 | 154 ms | vpngate |
| 2 | [JP_219.100.37.186_tcp_443.ovpn](servers/JP/JP_219.100.37.186_tcp_443.ovpn) | tcp | 443 | 154.3 ms | vpngate |
| 3 | [JP_219.100.37.121_tcp_443.ovpn](servers/JP/JP_219.100.37.121_tcp_443.ovpn) | tcp | 443 | 154.7 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_211.104.245.92_tcp_995.ovpn](servers/KR/KR_211.104.245.92_tcp_995.ovpn) | tcp | 995 | 174.7 ms | vpngate |
| 2 | [KR_183.109.115.54_tcp_995.ovpn](servers/KR/KR_183.109.115.54_tcp_995.ovpn) | tcp | 995 | 174.8 ms | vpngate |
| 3 | [KR_222.102.95.219_tcp_995.ovpn](servers/KR/KR_222.102.95.219_tcp_995.ovpn) | tcp | 995 | 175.1 ms | vpngate |

<a id="nl"></a>
## 🇳🇱 Netherlands

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [NL_193.7.203.190_tcp_443.ovpn](servers/NL/NL_193.7.203.190_tcp_443.ovpn) | tcp | 443 | 90.4 ms | vpngate |

<a id="sa"></a>
## 🇸🇦 Saudi Arabia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [SA_188.54.50.0_tcp_992.ovpn](servers/SA/SA_188.54.50.0_tcp_992.ovpn) | tcp | 992 | 186.7 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_183.88.47.247_udp_1915.ovpn](servers/TH/TH_183.88.47.247_udp_1915.ovpn) | udp | 1915 | 262.3 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 23.9 ms | vpngate |
| 2 | [US_47.152.34.147_tcp_1350.ovpn](servers/US/US_47.152.34.147_tcp_1350.ovpn) | tcp | 1350 | 64.1 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_118.70.180.136_tcp_1396.ovpn](servers/VN/VN_118.70.180.136_tcp_1396.ovpn) | tcp | 1396 | 245.1 ms | vpngate |
| 2 | [VN_14.162.193.238_tcp_1721.ovpn](servers/VN/VN_14.162.193.238_tcp_1721.ovpn) | tcp | 1721 | 272.5 ms | vpngate |
| 3 | [VN_42.115.251.2_tcp_1783.ovpn](servers/VN/VN_42.115.251.2_tcp_1783.ovpn) | tcp | 1783 | 474.4 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
