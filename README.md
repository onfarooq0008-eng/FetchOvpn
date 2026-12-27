# Free OpenVPN servers (auto-updated)

Updated **2026-12-27 13:03 UTC** - **8 countries**, **12 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇬🇩 [Grenada](#gd) | 1 | 363.8 ms |
| 🇭🇷 [Croatia (LOCAL Name: Hrvatska)](#hr) | 1 | 178.6 ms |
| 🇯🇵 [Japan](#jp) | 3 | 100.7 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 122.4 ms |
| 🇳🇱 [Netherlands](#nl) | 1 | 167 ms |
| 🇹🇭 [Thailand](#th) | 1 | 198.6 ms |
| 🇺🇸 [United States](#us) | 1 | 47.8 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 178.2 ms |

<a id="gd"></a>
## 🇬🇩 Grenada

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GD_74.122.88.200_tcp_443.ovpn](servers/GD/GD_74.122.88.200_tcp_443.ovpn) | tcp | 443 | 363.8 ms | vpngate |

<a id="hr"></a>
## 🇭🇷 Croatia (LOCAL Name: Hrvatska)

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HR_150.40.105.12_tcp_443.ovpn](servers/HR/HR_150.40.105.12_tcp_443.ovpn) | tcp | 443 | 178.6 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.29_tcp_443.ovpn](servers/JP/JP_219.100.37.29_tcp_443.ovpn) | tcp | 443 | 100.7 ms | vpngate |
| 2 | [JP_219.100.37.20_tcp_443.ovpn](servers/JP/JP_219.100.37.20_tcp_443.ovpn) | tcp | 443 | 100.8 ms | vpngate |
| 3 | [JP_219.100.37.164_tcp_443.ovpn](servers/JP/JP_219.100.37.164_tcp_443.ovpn) | tcp | 443 | 101 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_211.49.151.5_tcp_1786.ovpn](servers/KR/KR_211.49.151.5_tcp_1786.ovpn) | tcp | 1786 | 122.4 ms | vpngate |
| 2 | [KR_1.230.134.224_tcp_995.ovpn](servers/KR/KR_1.230.134.224_tcp_995.ovpn) | tcp | 995 | 122.7 ms | vpngate |
| 3 | [KR_121.129.61.138_tcp_1952.ovpn](servers/KR/KR_121.129.61.138_tcp_1952.ovpn) | tcp | 1952 | 123.3 ms | vpngate |

<a id="nl"></a>
## 🇳🇱 Netherlands

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [NL_193.7.203.190_tcp_443.ovpn](servers/NL/NL_193.7.203.190_tcp_443.ovpn) | tcp | 443 | 167 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.74.127_udp_1729.ovpn](servers/TH/TH_27.130.74.127_udp_1729.ovpn) | udp | 1729 | 198.6 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_47.186.229.112_tcp_1295.ovpn](servers/US/US_47.186.229.112_tcp_1295.ovpn) | tcp | 1295 | 47.8 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_1.52.150.145_tcp_1684.ovpn](servers/VN/VN_1.52.150.145_tcp_1684.ovpn) | tcp | 1684 | 178.2 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
