# Free OpenVPN servers (auto-updated)

Updated **2026-12-21 05:25 UTC** - **9 countries**, **16 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇦🇺 [Australia](#au) | 1 | 211.9 ms |
| 🇭🇰 [Hong Kong](#hk) | 1 | 217.3 ms |
| 🇮🇳 [India](#in) | 1 | 233.4 ms |
| 🇯🇵 [Japan](#jp) | 3 | 153.9 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 174.3 ms |
| 🇹🇭 [Thailand](#th) | 3 | 251.9 ms |
| 🇹🇼 [Taiwan](#tw) | 1 | 185.8 ms |
| 🇺🇸 [United States](#us) | 2 | 23.6 ms |
| 🇻🇳 [Viet Nam](#vn) | 1 | 235.9 ms |

<a id="au"></a>
## 🇦🇺 Australia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [AU_120.147.155.231_tcp_1785.ovpn](servers/AU/AU_120.147.155.231_tcp_1785.ovpn) | tcp | 1785 | 211.9 ms | vpngate |

<a id="hk"></a>
## 🇭🇰 Hong Kong

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [HK_58.152.117.236_tcp_1852.ovpn](servers/HK/HK_58.152.117.236_tcp_1852.ovpn) | tcp | 1852 | 217.3 ms | vpngate |

<a id="in"></a>
## 🇮🇳 India

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [IN_103.189.215.42_udp_6820.ovpn](servers/IN/IN_103.189.215.42_udp_6820.ovpn) | udp | 6820 | 233.4 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_118.240.129.23_tcp_1606.ovpn](servers/JP/JP_118.240.129.23_tcp_1606.ovpn) | tcp | 1606 | 153.9 ms | vpngate |
| 2 | [JP_219.100.37.175_tcp_443.ovpn](servers/JP/JP_219.100.37.175_tcp_443.ovpn) | tcp | 443 | 154.1 ms | vpngate |
| 3 | [JP_219.100.37.96_tcp_443.ovpn](servers/JP/JP_219.100.37.96_tcp_443.ovpn) | tcp | 443 | 154.1 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_125.130.211.142_tcp_995.ovpn](servers/KR/KR_125.130.211.142_tcp_995.ovpn) | tcp | 995 | 174.3 ms | vpngate |
| 2 | [KR_211.227.70.98_tcp_995.ovpn](servers/KR/KR_211.227.70.98_tcp_995.ovpn) | tcp | 995 | 174.3 ms | vpngate |
| 3 | [KR_121.168.25.111_tcp_995.ovpn](servers/KR/KR_121.168.25.111_tcp_995.ovpn) | tcp | 995 | 174.4 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_180.183.154.195_tcp_1441.ovpn](servers/TH/TH_180.183.154.195_tcp_1441.ovpn) | tcp | 1441 | 251.9 ms | vpngate |
| 2 | [TH_184.82.42.159_tcp_1502.ovpn](servers/TH/TH_184.82.42.159_tcp_1502.ovpn) | tcp | 1502 | 255.7 ms | vpngate |
| 3 | [TH_49.48.93.75_tcp_1397.ovpn](servers/TH/TH_49.48.93.75_tcp_1397.ovpn) | tcp | 1397 | 260.3 ms | vpngate |

<a id="tw"></a>
## 🇹🇼 Taiwan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TW_140.111.148.17_tcp_992.ovpn](servers/TW/TW_140.111.148.17_tcp_992.ovpn) | tcp | 992 | 185.8 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_64.44.31.151_tcp_443.ovpn](servers/US/US_64.44.31.151_tcp_443.ovpn) | tcp | 443 | 23.6 ms | vpngate |
| 2 | [US_71.193.15.231_udp_1313.ovpn](servers/US/US_71.193.15.231_udp_1313.ovpn) | udp | 1313 | 86.4 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_42.115.128.111_tcp_1242.ovpn](servers/VN/VN_42.115.128.111_tcp_1242.ovpn) | tcp | 1242 | 235.9 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
