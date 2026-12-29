# R619AC Kwrt firmware build

Custom firmware for the P&W R619AC (竞斗云, 128M NAND variant,
OpenWrt device `p2w_r619ac-128m`, ipq40xx/generic, IPQ4019),
built with GitHub Actions: official OpenWrt 25.12 (kernel 6.12)
plus the kiddin9 Kwrt DIY overlay.

## Template

Adapted 2026-12-29 from the Newifi D2 build
(`Sea361/newifi-d2-xwrt`) at the user's request — same package
set, same removals, same defaults:

- smartdns, frpc (client only), old Passwall + sing-box only
  (sing-box slimmed: no Tailscale/gVisor/Clash API/ACME),
  AmneziaWG trio
- 系统-用户访问 (luci-app-natflow-users) and 系统-高级选项
  (luci-app-natcap + natcapd), copied from x-wrt/com.x-wrt by
  the workflow; traffic shaping, web access control and
  application recognition (DPI) patched out the same way
- UPnP, ksmbd network sharing, WiFi client history
- bootstrap theme only, zh_Hans, dnsmasq-full, wpad-mbedtls,
  px5g-mbedtls; WireGuard/DDNS/print server/SQM/Macvlan/
  MultiWAN/multi-dial/mesh/one-click VPN/wizard removed
- LAN 192.168.168.1/24, LAN IPv6 services off, hostname and
  SSID `iKuai`, SYN-flood protection off, HTTP→HTTPS redirect,
  root password hash and Wi-Fi key preset in the overlay
  (public repo per user decision; move to an Actions secret
  for the final build)

## Platform differences vs the Newifi template

- Target `ipq40xx/generic`, single device `p2w_r619ac-128m`;
  Kwrt devices dir `devices/ipq40xx_generic`, `TARGET=ipq40xx_generic`
- Wireless is ath10k: `kmod-ath10k-ct` +
  `ath10k-firmware-qca4019-ct` required explicitly; no preset
  `etc/config/wireless` (radio paths differ) — uci-defaults
  configures every detected radio/interface (channel auto,
  country CN, SSID iKuai, sae-mixed, preset key) and leaves
  band/htmode at detected defaults
- `swconfig` stays selected: the QCA8075 switch is
  swconfig-based in 25.12 (Newifi is DSA, where it was slimmed)
- 128M NAND is roomy; the Newifi slimming list is kept anyway
  (swconfig excepted). Image-size guard in the verifier is
  110 MiB (sanity limit for the UBI rootfs volume)
- Images: `factory.ubi` + `squashfs-sysupgrade.bin`
  (sysupgrade tar) + initramfs, under
  `bin/targets/ipq40xx/generic/`
- The ipq40xx diy.sh CPU-frequency patch download is covered
  by the same fail-fast patch-download verification step

## Build contract

`kwrt/.config` is a minimal seed; `make defconfig` expands it
and `scripts/check-config-kwrt.py` enforces required/forbidden
packages. `scripts/verify-image-kwrt.py` checks the built
image (size, rootfs markers, manifest agreement) before the
artifact is uploaded. The repository is public because the
account's private-repo Actions quota is exhausted.
