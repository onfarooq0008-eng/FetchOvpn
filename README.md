# Free OpenVPN servers (auto-updated)

Updated **2026-12-09 05:39 UTC** - **8 countries**, **14 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇦🇺 [Australia](#au) | 1 | 247.4 ms |
| 🇮🇩 [Indonesia](#id) | 1 | 284.4 ms |
| 🇯🇵 [Japan](#jp) | 3 | 172.9 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 177.4 ms |
| 🇷🇴 [Romania](#ro) | 1 | 187.8 ms |
| 🇹🇭 [Thailand](#th) | 2 | 266.6 ms |
| 🇺🇸 [United States](#us) | 2 | 23.1 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 258.8 ms |

<a id="au"></a>
## 🇦🇺 Australia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [AU_112.213.195.20_udp_5969.ovpn](servers/AU/AU_112.213.195.20_udp_5969.ovpn) | udp | 5969 | 247.4 ms | vpngate |

<a id="id"></a>
## 🇮🇩 Indonesia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [ID_118.137.222.144_tcp_1550.ovpn](servers/ID/ID_118.137.222.144_tcp_1550.ovpn) | tcp | 1550 | 284.4 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.18_tcp_443.ovpn](servers/JP/JP_219.100.37.18_tcp_443.ovpn) | tcp | 443 | 172.9 ms | vpngate |
| 2 | [JP_114.181.31.11_tcp_995.ovpn](servers/JP/JP_114.181.31.11_tcp_995.ovpn) | tcp | 995 | 173.4 ms | vpngate |
| 3 | [JP_133.32.130.81_udp_9609.ovpn](servers/JP/JP_133.32.130.81_udp_9609.ovpn) | udp | 9609 | 174.6 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_211.207.4.232_tcp_995.ovpn](servers/KR/KR_211.207.4.232_tcp_995.ovpn) | tcp | 995 | 177.4 ms | vpngate |
| 2 | [KR_175.125.132.174_tcp_1697.ovpn](servers/KR/KR_175.125.132.174_tcp_1697.ovpn) | tcp | 1697 | 180.6 ms | vpngate |
| 3 | [KR_1.230.134.224_tcp_995.ovpn](servers/KR/KR_1.230.134.224_tcp_995.ovpn) | tcp | 995 | 181.9 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 187.8 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.97.158_udp_1704.ovpn](servers/TH/TH_27.130.97.158_udp_1704.ovpn) | udp | 1704 | 266.6 ms | vpngate |
| 2 | [TH_27.130.82.252_tcp_1449.ovpn](servers/TH/TH_27.130.82.252_tcp_1449.ovpn) | tcp | 1449 | 287.1 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_184.14.209.125_tcp_1538.ovpn](servers/US/US_184.14.209.125_tcp_1538.ovpn) | tcp | 1538 | 23.1 ms | vpngate |
| 2 | [US_128.211.249.131_udp_1195.ovpn](servers/US/US_128.211.249.131_udp_1195.ovpn) | udp | 1195 | 28 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_1.52.253.189_tcp_1419.ovpn](servers/VN/VN_1.52.253.189_tcp_1419.ovpn) | tcp | 1419 | 258.8 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
