# Free OpenVPN servers (auto-updated)

Updated **2026-12-22 16:41 UTC** - **10 countries**, **16 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇦🇷 [Argentina](#ar) | 1 | 162.5 ms |
| 🇦🇺 [Australia](#au) | 1 | 227.1 ms |
| 🇬🇧 [United Kingdom](#gb) | 1 | 127.4 ms |
| 🇬🇩 [Grenada](#gd) | 1 | 122.1 ms |
| 🇭🇺 [Hungary](#hu) | 1 | 123.5 ms |
| 🇯🇵 [Japan](#jp) | 3 | 163.5 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 186.3 ms |
| 🇹🇭 [Thailand](#th) | 3 | 256.7 ms |
| 🇺🇦 [Ukraine](#ua) | 1 | 116.5 ms |
| 🇺🇸 [United States](#us) | 1 | 18.5 ms |

<a id="ar"></a>
## 🇦🇷 Argentina

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [AR_186.13.208.34_udp_10479.ovpn](servers/AR/AR_186.13.208.34_udp_10479.ovpn) | udp | 10479 | 162.5 ms | vpngate |

<a id="au"></a>
## 🇦🇺 Australia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [AU_112.141.32.72_tcp_1475.ovpn](servers/AU/AU_112.141.32.72_tcp_1475.ovpn) | tcp | 1475 | 227.1 ms | vpngate |

<a id="gb"></a>
## 🇬🇧 United Kingdom

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GB_82.35.101.213_tcp_1468.ovpn](servers/GB/GB_82.35.101.213_tcp_1468.ovpn) | tcp | 1468 | 127.4 ms | vpngate |

<a id="gd"></a>
## 🇬🇩 Grenada

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GD_74.122.88.200_tcp_443.ovpn](servers/GD/GD_74.122.88.200_tcp_443.ovpn) | tcp | 443 | 122.1 ms | vpngate |

<a id="hu"></a>
## 🇭🇺 Hungary

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HU_89.133.38.115_tcp_1855.ovpn](servers/HU/HU_89.133.38.115_tcp_1855.ovpn) | tcp | 1855 | 123.5 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_118.0.88.143_udp_1121.ovpn](servers/JP/JP_118.0.88.143_udp_1121.ovpn) | udp | 1121 | 163.5 ms | vpngate |
| 2 | [JP_59.128.74.144_tcp_1637.ovpn](servers/JP/JP_59.128.74.144_tcp_1637.ovpn) | tcp | 1637 | 169.5 ms | vpngate |
| 3 | [JP_126.71.250.101_tcp_1409.ovpn](servers/JP/JP_126.71.250.101_tcp_1409.ovpn) | tcp | 1409 | 169.9 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_211.213.23.156_tcp_1366.ovpn](servers/KR/KR_211.213.23.156_tcp_1366.ovpn) | tcp | 1366 | 186.3 ms | vpngate |
| 2 | [KR_115.22.223.14_tcp_1762.ovpn](servers/KR/KR_115.22.223.14_tcp_1762.ovpn) | tcp | 1762 | 189.4 ms | vpngate |
| 3 | [KR_14.45.235.224_tcp_995.ovpn](servers/KR/KR_14.45.235.224_tcp_995.ovpn) | tcp | 995 | 189.5 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.74.214_udp_1570.ovpn](servers/TH/TH_27.130.74.214_udp_1570.ovpn) | udp | 1570 | 256.7 ms | vpngate |
| 2 | [TH_27.130.217.29_tcp_1540.ovpn](servers/TH/TH_27.130.217.29_tcp_1540.ovpn) | tcp | 1540 | 260.1 ms | vpngate |
| 3 | [TH_182.53.204.196_udp_1486.ovpn](servers/TH/TH_182.53.204.196_udp_1486.ovpn) | udp | 1486 | 263.2 ms | vpngate |

<a id="ua"></a>
## 🇺🇦 Ukraine

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [UA_5.58.0.221_udp_1195.ovpn](servers/UA/UA_5.58.0.221_udp_1195.ovpn) | udp | 1195 | 116.5 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 18.5 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
