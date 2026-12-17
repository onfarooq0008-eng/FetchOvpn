# Free OpenVPN servers (auto-updated)

Updated **2026-12-17 05:42 UTC** - **9 countries**, **15 servers**. A GitHub Actions workflow refreshes this repo every 3 hours.

Every server listed answered a real OpenVPN handshake from the GitHub runner just before publishing. Ping is measured from that runner (US data center), so treat it as a quality signal rather than your own latency.

| Country | Servers | Fastest |
|---|---:|---:|
| 🇫🇷 [France](#fr) | 1 | 84.9 ms |
| 🇯🇵 [Japan](#jp) | 3 | 153.8 ms |
| 🇰🇬 [Kyrgyzstan](#kg) | 1 | 168.6 ms |
| 🇰🇷 [Korea Republic of](#kr) | 3 | 173.8 ms |
| 🇵🇾 [Paraguay](#py) | 1 | 162.8 ms |
| 🇷🇴 [Romania](#ro) | 1 | 157.4 ms |
| 🇹🇭 [Thailand](#th) | 1 | 257.1 ms |
| 🇺🇸 [United States](#us) | 2 | 26.1 ms |
| 🇻🇳 [Viet Nam](#vn) | 2 | 238.6 ms |

<a id="fr"></a>
## 🇫🇷 France

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [FR_92.169.249.163_tcp_1694.ovpn](servers/FR/FR_92.169.249.163_tcp_1694.ovpn) | tcp | 1694 | 84.9 ms | vpngate |

<a id="jp"></a>
## 🇯🇵 Japan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [JP_219.100.37.182_tcp_443.ovpn](servers/JP/JP_219.100.37.182_tcp_443.ovpn) | tcp | 443 | 153.8 ms | vpngate |
| 2 | [JP_219.100.37.19_tcp_443.ovpn](servers/JP/JP_219.100.37.19_tcp_443.ovpn) | tcp | 443 | 154 ms | vpngate |
| 3 | [JP_219.100.37.102_tcp_443.ovpn](servers/JP/JP_219.100.37.102_tcp_443.ovpn) | tcp | 443 | 154.4 ms | vpngate |

<a id="kg"></a>
## 🇰🇬 Kyrgyzstan

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KG_213.109.64.130_tcp_1194.ovpn](servers/KG/KG_213.109.64.130_tcp_1194.ovpn) | tcp | 1194 | 168.6 ms | vpngate |

<a id="kr"></a>
## 🇰🇷 Korea Republic of

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [KR_211.177.79.22_tcp_1267.ovpn](servers/KR/KR_211.177.79.22_tcp_1267.ovpn) | tcp | 1267 | 173.8 ms | vpngate |
| 2 | [KR_121.136.101.250_tcp_995.ovpn](servers/KR/KR_121.136.101.250_tcp_995.ovpn) | tcp | 995 | 173.9 ms | vpngate |
| 3 | [KR_221.165.229.38_tcp_1632.ovpn](servers/KR/KR_221.165.229.38_tcp_1632.ovpn) | tcp | 1632 | 174.2 ms | vpngate |

<a id="py"></a>
## 🇵🇾 Paraguay

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [PY_181.91.85.30_udp_11539.ovpn](servers/PY/PY_181.91.85.30_udp_11539.ovpn) | udp | 11539 | 162.8 ms | vpngate |

<a id="ro"></a>
## 🇷🇴 Romania

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [RO_217.138.212.62_tcp_443.ovpn](servers/RO/RO_217.138.212.62_tcp_443.ovpn) | tcp | 443 | 157.4 ms | vpngate |

<a id="th"></a>
## 🇹🇭 Thailand

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [TH_27.130.68.229_udp_1727.ovpn](servers/TH/TH_27.130.68.229_udp_1727.ovpn) | udp | 1727 | 257.1 ms | vpngate |

<a id="us"></a>
## 🇺🇸 United States

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [US_184.14.209.125_tcp_1538.ovpn](servers/US/US_184.14.209.125_tcp_1538.ovpn) | tcp | 1538 | 26.1 ms | vpngate |
| 2 | [US_174.44.74.54_tcp_1380.ovpn](servers/US/US_174.44.74.54_tcp_1380.ovpn) | tcp | 1380 | 28.2 ms | vpngate |

<a id="vn"></a>
## 🇻🇳 Viet Nam

| # | Config | Proto | Port | Ping | Source |
|--:|---|---|--:|--:|---|
| 1 | [VN_42.115.128.111_tcp_1242.ovpn](servers/VN/VN_42.115.128.111_tcp_1242.ovpn) | tcp | 1242 | 238.6 ms | vpngate |
| 2 | [VN_118.70.180.136_tcp_1396.ovpn](servers/VN/VN_118.70.180.136_tcp_1396.ovpn) | tcp | 1396 | 239.1 ms | vpngate |

---

These are public relays run by third parties. The operator can see your unencrypted traffic, so do not use them for banking, logins or anything sensitive. Configs are sanitised (script, plugin and file-path directives removed) before they are saved here.
