# OpenWrt for TP-Link Archer D2 v1

This is a work-in-progress OpenWrt port for the TP-Link Archer D2 v1 DSL router.

## Project Status: Working

The device now boots from internal SPI flash with full Ethernet functionality.

### What Works

- **Permanent flash boot** from 16MB SPI NOR
- **3x Gigabit LAN ports** via GSWIP switch (DSA)
- **1x LAN4/WAN port** (configurable, uses external PHY)
- **USB 2.0** host support
- **Serial console** (115200 baud)

### What Doesn't Work (Yet)

- **WiFi (MT7610E 5GHz)** - PCIe initialization errors, needs debugging
- **DSL modem** - Not tested - unlikely that i'll work on this

## Hardware Specifications

| Component | Details |
|-----------|---------|
| SoC | Lantiq xRX300 (AR10) - Dual MIPS 34Kc @ 500MHz |
| RAM | 64MB DDR2 |
| Flash | 16MB SPI NOR (Winbond W25Q128)  |
| WiFi 2.4GHz | Integrated WAVE300 (not supported in mainline) |
| WiFi 5GHz | MediaTek MT7610EN (PCIe) |
| Ethernet | 3x GbE (internal GPHY) + 1x GbE LAN4/WAN (PEF7071V)|
| DSL | Integrated xDSL modem (VDSL2/ADSL2+) |
| USB | 1x USB 2.0 |


## Building

This is based on OpenWrt main branch with kernel 6.12.

```bash
# Clone OpenWrt
git clone https://git.openwrt.org/openwrt/openwrt.git
cd openwrt

# Copy the files from this repo
cp -r path/to/this/repo/target/linux/lantiq/* target/linux/lantiq/
cp -r path/to/this/repo/package/* package/

# Update feeds
./scripts/feeds update -a
./scripts/feeds install -a

# Configure
make menuconfig
# Select: Target System -> Lantiq
# Select: Subtarget -> xRX200
# Select: Target Profile -> TP-Link Archer D2 v1

# Build
make -j$(nproc)
```

## Installation

### First-time Install

Use U-Boot and TFTP:

1. Connect serial console (115200 8N1)
2. Connect LAN cable between router and TFTP server
3. Power on and interrupt U-Boot
4. Load and flash:

```
tftpboot 0x81000000 openwrt-lantiq-xrx200-tplink_archer-d2-v1-squashfs-sysupgrade.bin
sf probe 0
sf erase 0x20000 0xf90000
sf write 0x81000000 0x20000 <size_in_hex>
reset
```

### Sysupgrade (from OpenWrt)

Standard sysupgrade should work once the initial image is installed.

## Flash Layout

| Partition | Offset | Size | Purpose |
|-----------|--------|------|---------|
| u-boot | 0x0 | 128KB | Bootloader (read-only) |
| firmware | 0x20000 | 15.5MB | Kernel + RootFS |
| radioDECT | 0xFB0000 | 64KB | DECT calibration |
| romfile | 0xFC0000 | 64KB | MAC address, serial |
| config | 0xFD0000 | 64KB | Device config |
| rom | 0xFE0000 | 64KB | ROM data |
| radio | 0xFF0000 | 64KB | WiFi calibration |

## Key Technical Details

### Why AR10 Uses xRX200 Target

The Lantiq AR10 (xRX300) is the successor to VR9 (xRX200). OpenWrt groups them under the `xrx200` subtarget because they share most drivers and infrastructure.

### GPHY Firmware

The AR10 has integrated Gigabit PHYs that require firmware loading:
- VR9/xRX200 uses: `xrx200_phy11g_a14.bin` or `xrx200_phy11g_a22.bin`
- AR10/xRX300 uses: `xrx300_phy11g_a21.bin`

The DTS specifies `compatible = "lantiq,xrx300-gphy-fw"` which tells the driver to request the xRX300 firmware.

### Port Mapping

| Physical Jack | Interface | PHY Address | Notes |
|---------------|-----------|-------------|-------|
| 1 | lan1 | 0x01 | Internal GPHY |
| 2 | lan3 | 0x04 | Internal GPHY |
| 3 | lan2 | 0x02 | Internal GPHY |
| 4 | lan4/wan | 0x05 | External PEF7071V via RGMII |

## Files Changed/Added

### DTS Files
- `target/linux/lantiq/files/arch/mips/boot/dts/lantiq/vr9_tplink_archer-d2.dts` - Board DTS
- `target/linux/lantiq/files/arch/mips/boot/dts/lantiq/ar10.dtsi` - AR10 SoC include

### Image Generation
- `target/linux/lantiq/image/tp-link.mk` - Device definition

### Firmware Package
- `package/firmware/lantiq/lantiq-gphy-firmware/Makefile` - Added xRX300 packages
- `package/firmware/lantiq/lantiq-gphy-firmware/files/xrx300_phy11g_a21.bin`
- `package/firmware/lantiq/lantiq-gphy-firmware/files/xrx300_phy22f_a21.bin`

### Patches
- `target/linux/lantiq/patches-6.12/0329-net-dsa-tag_gswip-use-SPPID.patch`
- `target/linux/lantiq/patches-6.12/0330-net-dsa-lantiq_gswip-fix-DEFPVID.patch`

## Contributing

This is a personal WIP project. Once stable, patches will be submitted upstream to OpenWrt.

## License

OpenWrt is licensed under GPL-2.0. The GPHY firmware files are redistributed from TP-Link GPL sources.

