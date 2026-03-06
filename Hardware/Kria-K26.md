---
cmake_plat: kria_k26
xcompiler_arg: -DAARCH64=1
arm_hardware: true
platform: AMD Kria K26 SOM
arch: ARMv8A
virtualization: true
iommu: true
soc: Zynq UltraScale+ MPSoC
cpu: Cortex-A53
verification: [AARCH64]
Contrib: '<a href="https://github.com/potanin">Alex Potanin</a>, <a href="https://github.com/SeedRizvi">Asad Rizvi</a>, <a href="https://github.com/alwentiu">Alwen Tiu</a>'
Maintained: '<a href="https://github.com/potanin">Alex Potanin</a>'
parent: /Hardware/
SPDX-License-Identifier: CC-BY-SA-4.0
SPDX-FileCopyrightText: 2020 seL4 Project a Series of LF Projects, LLC.
---

# AMD Kria K26

The [Kria K26](https://www.amd.com/en/products/system-on-modules/kria/k26.html) is an AMD/Xilinx System-on-Module (SOM) based on the Zynq UltraScale+ MPSoC, compatible with the KV260 and KR260 carrier boards.

{% include hw-info.html %}

AMD maintains [online material](https://www.amd.com/en/products/system-on-modules/kria/k26.html), including designs and documentation.

## Building

### seL4test

{% include sel4test.md %}

The Kria K26 also supports AArch32 mode. If you choose to build the AArch32 kernel, please be sure to pass `-DAARCH32=1` instead of `-DAARCH64=1`. This requires modifications to U-Boot to execute in 32-bit mode. See the ZCU102 page for instructions.

## Development Environment

The Kria K26 is a SOM rather than a complete evaluation board. To generate the First Stage Boot Loader (FSBL), PMU firmware and FPGA bitstream, follow an example such as this [AMD tutorial](https://xilinx.github.io/Vitis-Tutorials/master/docs-jp/docs/Vitis_Platform_Creation/Design_Tutorials/01-Edge-KV260/step1.html), then refer to the ZCU102 page for the remaining steps.

## Booting via JTAG

Start the Xilinx debug tool (shipped with Vivado/Vitis SDK):

```tcl
connect
targets -set -filter {name =~ "PSU"}
# change boot mode to JTAG
mwr 0xff5e0200 0x0100
rst -system
after 3000
# allow pmufw to be loaded
mwr 0xffca0038 0x1ff
targets -set -filter {name =~ "MicroBlaze*"}
dow ./pmufw.elf
con
targets -set -filter {name == "PL"}
fpga ./bitstream.bit
targets -set -filter {name =~ "Cortex-A53 #0*"}
rst -processor
dow ./fsbl.elf
con
puts "Executing FSBL, please wait 30 seconds..."
# wait period scales with the Vivado HW design complexity, '3000' assumes a relatively simple design
after 3000
stop
# Load the seL4 image in ELF format, the file can be found in the sel4test build directory
dow elfloader/elfloader
con
```

## U-Boot

```bash
git clone https://github.com/Xilinx/u-boot-xlnx.git
cd u-boot-xlnx
make xilinx_zynqmp_virt_defconfig
# Use "make menuconfig" to open the configuration interface, change the value
in "Default Device Tree" to "zynqmp-sm-k26-revA"
make CROSS_COMPILE=aarch64-linux-gnu-
```

## Booting via SD Card

The SD card on the Kria K26 is accessible via `mmc 1` rather than `mmc 0` as on the ZCU102. Otherwise, follow the same SD card boot instructions as the ZCU102.