# OpenWrt support for Aruba IAP-305

Patches and prebuilt images to run **OpenWrt 24.10.7** on the **Aruba Instant AP-305** (IAP-305-RW), with both radios functional including the external 5 GHz Qualcomm QCA9990.

> **Notes**
> - Community port, not an official OpenWrt target — **use at your own risk**.
> - I haven't submitted to the OpenWRT project. Treat it as documentation and sharing, not a maintained fork.
> - Work in progress: I've been tinkering with this AP for over a year.
> - Expect some bugs. I've tested a lot, but a few things still need polish, and I might be wrong on some non-critical details.
> - Confirmed working on the IAP-305. Support for the AP-305 has not yet been confirmed. See [Issue #3](https://github.com/Fr4ctbyte/OpenWRT-Aruba305/issues/3) for details. Thanks to [@Mimikrakra](https://github.com/Mimikrakra) for reporting this!

## Hardware

| Component | Detail |
|---|---|
| Model | Aruba IAP-305-RW |
| Internal codename | Glenmorangie / AP-30x family |
| SoC | Qualcomm IPQ4029 (ARMv7 quad-core Cortex-A7) |
| 2.4 GHz radio | IPQ4019 integrated, AHB `a000000.wifi` (chip_id `0xb`) |
| 5 GHz radio | **Qualcomm QCA9990 / AR900B hw2.0** on PCIe `0000:01:00.0` (devid `168c:0040`, chip_id `0x9`) |
| RAM | 512 MiB |
| NAND | 128 MiB (Macronix MX30LF1G18AC) |
| SPI NOR | 4 MiB (Macronix MX25R3235F) |
| Bootloader | Aruba APBoot 2.4.0.8 (U-Boot fork) |

The key distinction vs the IAP-303 (which uses both IPQ4019 internal radios) is the **external QCA9990 PCIe 5 GHz radio** — the same topology as the Meraki MR42.

## What works

- Boot from NAND (kernel 6.6.141)
- Ethernet (single gigabit port via QCA8K switch)
- 2.4 GHz Wi-Fi (IPQ4019 AHB, phy0/wlan0) with factory calibration
- **5 GHz Wi-Fi (QCA9990 PCIe, phy1/wlan1) with factory calibration**
- Hardware watchdog (GPIO-toggle, TLMM 3)
- TPM (Atmel AT97SC3203, declared but no driver)
- Temperature sensor (AD7416)
- Power monitor (ISL28022, declared but no driver)
- USB host port (Qualcomm dwc3 / xHCI)
- Status & Wi-Fi LEDs

## Quick install

Two paths depending on what's currently on the AP:

- **Stock ArubaOS** → follow the first-time steps right below to get a working OpenWrt running first.
- **Already running OpenWrt** (any flavor: `aruba_ap-303`, `aruba_ap-365`, or an earlier AP-305 build) → skip to [From any running OpenWrt](#from-any-running-openwrt--flash-the-ap-305-image).

### First time on a stock ArubaOS AP

TFTP RAM-boot the AP-305 **ramboot** image (the `...initramfs-uImage.itb` from the [latest release](https://github.com/Fr4ctbyte/OpenWRT-Aruba305/releases/latest)) over the serial console, then flash the base image to NAND with `sysupgrade`.

> ⚠️ **The ramboot file must be renamed to `ipq40xx.ari` for TFTP to work.** APBoot always fetches one fixed filename.

See **[docs/installation.md](docs/installation.md)** for the full step-by-step (serial pinout, APBoot TFTP/ramboot commands, then the NAND flash).

**If the AP reboots every ~60 s (watchdog):** the AP-305 image kicks the watchdog on **TLMM 3** automatically, so this normally won't happen. But if your batch is wired differently, or you started from a different OpenWrt image (see below), kick it from userspace once OpenWrt is up:

```sh
echo 515 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio515/direction
while true; do
  echo 0 > /sys/class/gpio/gpio515/value; sleep 1
  echo 1 > /sys/class/gpio/gpio515/value; sleep 1
done &
```

If `export` fails (`Device or resource busy`), the sysfs base may differ on your kernel. See [docs/hardware.md](docs/hardware.md#sysfs-gpio-base-mapping) for the math.

<details>
<summary>Starting from a different OpenWrt image (e.g. the official <code>aruba_ap-303</code>) instead?</summary>

The official OpenWrt [AP-303 install procedure](https://openwrt.org/toh/aruba/ap-303) also works (same Glenmorangie codename, bootloader and NAND layout). The catch: 5 GHz won't come up, and the watchdog **isn't** kicked, so you'll reboot every ~60 s until you run the userspace watchdog kick from the note above.
</details>

### From any running OpenWrt → flash the AP-305 image

```sh
wget https://github.com/Fr4ctbyte/OpenWRT-Aruba305/releases/latest/download/openwrt-ipq40xx-generic-aruba_ap-305-squashfs-sysupgrade.bin -O /tmp/sysupgrade.bin
sysupgrade -F -n /tmp/sysupgrade.bin
# -F : required because the compatible string changes (e.g. aruba,ap-365 → aruba,ap-305)
# -n : do not preserve config (target differs)
```

Prebuilt images live on the [releases page of this documentation repo](https://github.com/Fr4ctbyte/OpenWRT-Aruba305/releases):
- `...squashfs-sysupgrade.bin` — the **base** image (device defaults + LuCI), for flashing to NAND
- `...initramfs-uImage.itb` (a.k.a. `ipq40xx.ari`) — the **ramboot** image (minimal, <8 MB), for TFTP RAM boot without touching the flash

## Verification after reboot

```sh
cat /sys/firmware/devicetree/base/compatible
# Expected: aruba,ap-305

dmesg | grep -E "ath10k_pci|qca99x0|wifi[012]"
# Expected:
#   ath10k_pci 0000:01:00.0: qca99x0 hw2.0 target 0x01000000 ...
#   ath10k_pci 0000:01:00.0: pre-calibration data from nvmem-cells: found
#   ath10k_pci 0000:01:00.0: 10.4 wmi init: vdevs: 16 peers: 48 ...

iw phy
# Should list phy0 (2.4 GHz) and phy1 (5 GHz)
```

## Repository layout

```
.
├── README.md                            this file
├── AGENTS.md                            local AI guardrails for this public repo
├── REPO_MEMORY.md                       durable repo-role memory
├── LICENSE                              GPL-2.0-only (same as OpenWrt)
├── docs/                                public device documentation
│   ├── hardware.md
│   ├── calibration-mechanism.md
│   ├── installation.md
│   ├── verifying-cal.md
│   └── maintainers/                     workflows and upstream-prep notes
├── patches/
│   ├── README.md
│   ├── upstream/                        clean exported patch material
│   └── archive/                         historical references, not PR-ready
├── configs/
│   ├── README.md
│   └── public/                          public build-config seeds
├── release-notes/                       release note drafts and published notes
├── releases/                            manifests, checksums, release metadata
│   ├── checksums/
│   ├── manifests/
│   └── artifacts/                       README only; binaries stay off Git
└── staging/                             ignored handoff area for local exports
```

## Build from source

If you prefer building yourself (Why would you trust a random repo on the internet anyway?):

```sh
git clone --branch v24.10.7 https://github.com/openwrt/openwrt.git
cd openwrt
./scripts/feeds update -a && ./scripts/feeds install -a
```

Then add the AP-305 support — pick one of the two:

**Option 1 — Apply the patch (one command):**

```sh
git apply /path/to/this-repo/patches/upstream/0001-aruba-ap-305-support.patch
```

**Option 2 — Drop in the files by hand (if you want to see what changes):**

```sh
# 1. Copy the DTS into the tree:
cp /path/to/this-repo/patches/upstream/qcom-ipq4029-ap-305.dts \
   target/linux/ipq40xx/files-6.6/arch/arm/boot/dts/qcom/

# 2. Register the device profile in image/generic.mk:
cat <<'EOF' >> target/linux/ipq40xx/image/generic.mk

define Device/aruba_ap-305
	$(call Device/aruba_glenmorangie)
	DEVICE_MODEL := AP-305
	DEVICE_PACKAGES := kmod-hwmon-ad7418 ath10k-firmware-qca99x0-ct
	DEVICE_DTS_CONFIG := Glenmorangie@1
endef
TARGET_DEVICES += aruba_ap-305
EOF
```

Then select the profile and build:

```sh
make defconfig
echo "CONFIG_TARGET_PROFILE=\"DEVICE_aruba_ap-305\"" >> .config
echo "CONFIG_TARGET_ipq40xx_generic_DEVICE_aruba_ap-305=y" >> .config
make defconfig
make -j$(nproc)

# Output:
ls bin/targets/ipq40xx/generic/openwrt-*-aruba_ap-305-*
```

## Key DTS modifications

The patch creates `qcom-ipq4029-ap-305.dts` derived from `qcom-ipq4029-ap-365.dts` with four changes:

### 1. Watchdog GPIO

On the AP-365, OpenWrt uses `<&tlmm 41>`. On the AP-305 the watchdog flip-flop is wired to **`<&tlmm 3>`**. Without this fix the board reboots every ~60 s.

### 2. wifi1 disabled, PCIe enabled

The AP-305 does not wire the IPQ4019's integrated 5 GHz radio (`a800000.wifi`). 5 GHz comes from the external QCA9990 on PCIe instead. So:

- `&wifi1 { status = "disabled"; };`
- `&pcie0 { status = "okay"; ... wifi2: wifi@1,0 { ... }; };`

### 3. Calibration via `nvmem-cells`

Aruba's proprietary driver reads cal data **directly from the MTD ART partition** at fixed offsets:

| Radio | ART offset | Size | Format |
|---|---|---|---|
| 2.4 GHz (IPQ4019) | `0x1000` | 12 064 B | QCA `qc98xx` |
| 5 GHz (QCA9990) | `0x9000` | 12 064 B | QCA `qc98xx` |

ath10k supports the exact same format via `nvmem-cells`, with no extraction or per-device file needed. The patch adds the appropriate `precal_art_*` cells to the ART partition's `nvmem-layout` and references them from the wifi nodes.

See [docs/calibration-mechanism.md](docs/calibration-mechanism.md) for the full reverse-engineering walkthrough.

### 4. LED / GPIO map

The AP-365's LED nodes (gpio 46/49/61) and a `phy-reset` GPIO-hog on gpio42 were wrong for the AP-305 — the hog forced the system LED permanently amber. They're corrected to the device's two tricolor LEDs, decoded from the ArubaOS Glenmorangie device tree and verified live: System 37/52/42 (green/red/amber) and Wi-Fi 51/68/61 (green/red/amber), all active-high, declared with `function`/`color`. The `phy-reset` hog moves gpio42 → gpio47 (the real PHY enable line). Full map in [docs/hardware.md](docs/hardware.md#gpio-summary).

## Important caveats

- **The calibration is per-device.** Each AP-305 has its own factory-calibrated cal data in its own ART. The build itself contains no calibration — it only declares the nvmem-cell paths. ath10k reads the cal from your device's ART at boot. **Don't redistribute another device's ART dump.**
- **Watchdog GPIO 3 is empirical.** Confirmed working on my IAP-305-RW. If your AP reboots every minute despite this fix, the wiring may differ — try toggling other TLMM pins from userspace to find the right one.
- **Compatible string change** requires `sysupgrade -F` at first flash.

## Credits

- Forum thread that started this: https://forum.openwrt.org/t/openwrt-support-for-aruba-ap-305/63218
- Existing AP-303 / AP-365 OpenWrt support (the base): work from the OpenWrt community
- ath10k & ath10k-ct projects for the Wi-Fi stack
- Thanks to idovitz for the GPIO findings on the IAP-305

## License

GPL-2.0-only, matching the OpenWrt project license. See [LICENSE](LICENSE).
