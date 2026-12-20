# ROOter OpenWrt 25.12.6 — Netgear R7800 & XR500

Personal build compiled with AI assistance, since official ROOter auto-builds stopped at OpenWrt 21.

- Target: `ipq806x/generic` (Netgear Nighthawk X4S R7800 & XR500)
- Base: OpenWrt 25.12.6 + ROOter
- Tested hardware: Netgear XR500 with Sierra Wireless EM7511 (4G LTE via USB) — working fine for daily use.

## Files
- `*-factory.img`: First-time flash from stock Netgear firmware.
- `*-sysupgrade.bin`: Upgrade from an existing OpenWrt / ROOter installation. Do **not** keep settings when upgrading across major versions (e.g., from OpenWrt 21).

## SHA256
- `openwrt-ipq806x-generic-netgear_r7800-squashfs-factory.img`: `b5d1f69e8edbc5d5c727ae6eceea19794cd6e0a5f33093afd05064745f1c0250`
- `openwrt-ipq806x-generic-netgear_r7800-squashfs-sysupgrade.bin`: `a4d9f61d021944a97eae639fe19f09eca4edc5b48d94b23b2061e3d45b9786b5`
- `openwrt-ipq806x-generic-netgear_xr500-squashfs-factory.img`: `91f9040dd0975af55a9a9c52bd2ada80386590771ecff73992f7d779f6559759`
- `openwrt-ipq806x-generic-netgear_xr500-squashfs-sysupgrade.bin`: `46d657b84892169e67af21fb9d3322535a47d61329c7e2898742e8b956b18c17`

## Notes
- Not a developer; this is just my own build shared in case it helps someone else keep these routers running.
- Flash at your own risk. Always verify SHA256 checksums before flashing.
