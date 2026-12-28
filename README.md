# Free OpenVPN servers (auto-updated)

Updated **2026-12-28 00:58 UTC** - **9 countries**, **17 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇦🇷 [Argentina](#ar) | 1 | 175.7 ms |
| 🇩🇰 [Denmark](#dk) | 1 | 144.9 ms |
| 🇪🇨 [Ecuador](#ec) | 1 | 113.8 ms |
| 🇬🇧 [United Kingdom](#gb) | 1 | 170.4 ms |
| 🇯🇵 [Japan](#jp) | 3 | 110.9 ms |
| 🇰🇬 [Kyrgyzstan](#kg) | 1 | 391.8 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 135.1 ms |
| 🇹🇭 [Thailand](#th) | 3 | 206.9 ms |
| 🇻🇳 [Viet Nam](#vn) | 3 | 182 ms |

<a id="ar"></a>
## 🇦🇷 Argentina

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [AR_181.116.252.0_udp_3656.ovpn](servers/AR/AR_181.116.252.0_udp_3656.ovpn) | udp | 3656 | 175.7 ms | vpngate |

<a id="dk"></a>
## 🇩🇰 Denmark

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [DK_86.52.56.88_tcp_1920.ovpn](servers/DK/DK_86.52.56.88_tcp_1920.ovpn) | tcp | 1920 | 144.9 ms | vpngate |

<a id="ec"></a>
## 🇪🇨 Ecuador

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [EC_191.100.171.8_udp_20767.ovpn](servers/EC/EC_191.100.171.8_udp_20767.ovpn) | udp | 20767 | 113.8 ms | vpngate |

<a id="gb"></a>
## 🇬🇧 United Kingdom

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [GB_86.149.25.118_tcp_1731.ovpn](servers/GB/GB_86.149.25.118_tcp_1731.ovpn) | tcp | 1731 | 170.4 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.172_tcp_443.ovpn](servers/JP/JP_219.100.37.172_tcp_443.ovpn) | tcp | 443 | 110.9 ms | vpngate |
| 2 | [JP_219.100.37.176_tcp_443.ovpn](servers/JP/JP_219.100.37.176_tcp_443.ovpn) | tcp | 443 | 111 ms | vpngate |
| 3 | [JP_219.100.37.117_tcp_443.ovpn](servers/JP/JP_219.100.37.117_tcp_443.ovpn) | tcp | 443 | 111 ms | vpngate |

<a id="kg"></a>
## 🇰🇬 Kyrgyzstan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KG_213.109.64.130_tcp_1194.ovpn](servers/KG/KG_213.109.64.130_tcp_1194.ovpn) | tcp | 1194 | 391.8 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_119.198.38.10_tcp_1685.ovpn](servers/KR/KR_119.198.38.10_tcp_1685.ovpn) | tcp | 1685 | 135.1 ms | vpngate |
| 2 | [KR_14.42.117.133_tcp_995.ovpn](servers/KR/KR_14.42.117.133_tcp_995.ovpn) | tcp | 995 | 135.6 ms | vpngate |
| 3 | [KR_182.226.193.209_tcp_1236.ovpn](servers/KR/KR_182.226.193.209_tcp_1236.ovpn) | tcp | 1236 | 136.8 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.46.135_tcp_1882.ovpn](servers/TH/TH_27.130.46.135_tcp_1882.ovpn) | tcp | 1882 | 206.9 ms | vpngate |
| 2 | [TH_58.136.229.226_tcp_1589.ovpn](servers/TH/TH_58.136.229.226_tcp_1589.ovpn) | tcp | 1589 | 210.3 ms | vpngate |
| 3 | [TH_27.130.187.97_udp_1239.ovpn](servers/TH/TH_27.130.187.97_udp_1239.ovpn) | udp | 1239 | 226 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_118.70.72.237_tcp_1755.ovpn](servers/VN/VN_118.70.72.237_tcp_1755.ovpn) | tcp | 1755 | 182 ms | vpngate |
| 2 | [VN_113.22.125.144_tcp_1343.ovpn](servers/VN/VN_113.22.125.144_tcp_1343.ovpn) | tcp | 1343 | 194.3 ms | vpngate |
| 3 | [VN_113.190.254.210_tcp_1561.ovpn](servers/VN/VN_113.190.254.210_tcp_1561.ovpn) | tcp | 1561 | 215.6 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
