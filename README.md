# Free OpenVPN servers (auto-updated)

Updated **2027-01-02 05:57 UTC** - **6 countries**, **12 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇦🇺 [Australia](#au) | 1 | 201.6 ms |
| 🇬🇩 [Grenada](#gd) | 1 | 91.7 ms |
| 🇯🇵 [Japan](#jp) | 3 | 158.3 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 182.4 ms |
| 🇹🇭 [Thailand](#th) | 3 | 245 ms |
| 🇺🇸 [United States](#us) | 1 | 66 ms |

<a id="au"></a>
## 🇦🇺 Australia

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [AU_124.170.229.150_tcp_1621.ovpn](servers/AU/AU_124.170.229.150_tcp_1621.ovpn) | tcp | 1621 | 201.6 ms | vpngate |

<a id="gd"></a>
## 🇬🇩 Grenada

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GD_74.122.88.200_tcp_443.ovpn](servers/GD/GD_74.122.88.200_tcp_443.ovpn) | tcp | 443 | 91.7 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_143.189.226.118_udp_1195.ovpn](servers/JP/JP_143.189.226.118_udp_1195.ovpn) | udp | 1195 | 158.3 ms | vpngate |
| 2 | [JP_111.111.5.138_tcp_1662.ovpn](servers/JP/JP_111.111.5.138_tcp_1662.ovpn) | tcp | 1662 | 159.2 ms | vpngate |
| 3 | [JP_125.53.59.79_tcp_1278.ovpn](servers/JP/JP_125.53.59.79_tcp_1278.ovpn) | tcp | 1278 | 159.4 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_118.42.11.232_tcp_995.ovpn](servers/KR/KR_118.42.11.232_tcp_995.ovpn) | tcp | 995 | 182.4 ms | vpngate |
| 2 | [KR_220.116.244.110_tcp_995.ovpn](servers/KR/KR_220.116.244.110_tcp_995.ovpn) | tcp | 995 | 183.2 ms | vpngate |
| 3 | [KR_14.36.8.144_tcp_1746.ovpn](servers/KR/KR_14.36.8.144_tcp_1746.ovpn) | tcp | 1746 | 183.8 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.31.207_udp_1921.ovpn](servers/TH/TH_27.130.31.207_udp_1921.ovpn) | udp | 1921 | 245 ms | vpngate |
| 2 | [TH_184.22.149.178_udp_1742.ovpn](servers/TH/TH_184.22.149.178_udp_1742.ovpn) | udp | 1742 | 253 ms | vpngate |
| 3 | [TH_27.130.176.110_udp_1981.ovpn](servers/TH/TH_27.130.176.110_udp_1981.ovpn) | udp | 1981 | 257.4 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_157.131.112.74_tcp_995.ovpn](servers/US/US_157.131.112.74_tcp_995.ovpn) | tcp | 995 | 66 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
