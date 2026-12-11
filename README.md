# openwrt-archer-c6-v2-custom-feed

OpenWrt feed for TP-Link Archer C6 v2.

| Package | What |
|---|---|
| `wan-led-monitor` | WAN LED like stock: off / amber (no internet) / green. Config: `/etc/config/wan-led-monitor` |
| `kmod-shortcut-fe`, `kmod-fast-classifier` | Shortcut-FE + Qualcomm fast path (NAT Boost). Needs the 952-954 kernel hooks in the OpenWrt tree |
