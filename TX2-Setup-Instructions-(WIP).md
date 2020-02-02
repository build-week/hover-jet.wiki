The TX2 and TX2i are being evaluated as the next generation platform for the jet.  The following is a dump of how to get started.

# Flashing Linux
Install 

* [Nvidia SDK Manager](https://developer.nvidia.com/nvidia-sdk-manager)

SDK Manager should install an `nvidia/nvidia_sdk/` directory in `${HOME}`. 

## Flashing Jetson TX2 Development Board
Follow the directions detailed [here](https://docs.nvidia.com/sdk-manager/install-with-sdkm-jetson/index.html), targeting a TX2 target and JetPack 4.3. After this, there should be a directory `nvidia/nvidia_sdk/JetPack_4.3_Linux_P3310`.

At the end of the instructions, the board will be flashed with the OS.

### Changing TX2 Dev Board Device Tree Files

#### Kernel DTB Files

Decompile the Device Tree Binary (DTB) file used for the spacely carrier.  Commands should be run from `~/nvidia/nvidia_sdk/JetPack_4.2.2_Linux_GA_P3489/Linux_for_Tegra`

`dtc -I dtb -O dts kernel/dtb/tegra186-quill-p3310-1000-a00-00-base.dtb -o kernel/dtb/tegra186-quill-p3310-1000-a00-00-base.dts` 

Edit `kernel/dtb/tegra186-quill-p3310-1000-a00-00-base.dts` as desired.

Back up the existing Device Tree Binary file.

`mv kernel/dtb/tegra186-quill-p3310-1000-a00-00-base.dtb kernel/dtb/tegra186-quill-p3310-1000-a00-00-base.dtb.bak`

Recompile the DTB.

`dtc -I dts -O dtb kernel/dtb/tegra186-quill-p3310-1000-a00-00-base.dts -o kernel/dtb/tegra186-quill-p3310-1000-a00-00-base.dtb` 

Flash the DTB.

`sudo ./flash.sh -r -k kernel-dtb -d kernel/dtb/tegra186-quill-p3310-1000-a00-00-base.dtb jetson-tx2 mmcblk0p1` 

#### Bootloader DTB Files

This process is the same as for kernel DTB files, but the DTB file referenced is different, as is the flashing command.  

Backup `kernel/dtb/tegra186-quill-p3310-1000-c03-00-base.dtb` and then decompile, edit, and recompile.

Flash with 

`sudo ./flash.sh -r -k bootloader-dtb jetson-tx2 mmcblk0p1`

## Flashing TX2i in Spacely Carrier
Download

* [TX2i CTI L4T BSP for JetPack 4.2.2](http://www.connecttech.com/ftp/Drivers/CTI-L4T-TX2-32.2.1-V004.tgz)

Follow the directions detailed from CTI [here](http://connecttech.com/resource-center/kdb373/) for the TX2i with JetPack 4.2.1 and above.

After running the `sudo ./install.sh` in the `CTI-L4T` directory, the kernel and other related files will be inserted into the JetPack folder.

Flashing the device can be done by running 

`cti-flash.sh` 

or 

`./flash.sh cti/tx2i/spacely-base.conf mmcblk0p1`

Once finished, press the reset button and the device will boot with the new OS.

### Changing Spacely TX2i Device Tree Files
Decompile the Device Tree Binary (DTB) file used for the spacely carrier.  Commands should be run from `~/nvidia/nvidia_sdk/JetPack_4.2.2_Linux_GA_P3489/Linux_for_Tegra`

`dtc -I dtb -O dts kernel/dtb/tegra186-tx2i-cti-ASG006-base.dtb -o kernel/dtb/tegra186-tx2i-cti-ASG006-base.dts` 

Edit `kernel/dtb/tegra186-tx2i-cti-ASG006-base.dts` as desired.

Back up the existing Device Tree Binary file.

`mv kernel/dtb/tegra186-tx2i-cti-ASG006-base.dtb kernel/dtb/tegra186-tx2i-cti-ASG006-base.dtb.bak`

Recompile the DTB.

`dtc -I dts -O dtb kernel/dtb/tegra186-tx2i-cti-ASG006-base.dts -o kernel/dtb/tegra186-tx2i-cti-ASG006-base.dtb` 

Flash the DTB.

`sudo ./flash.sh -r -k kernel-dtb -d kernel/dtb/tegra186-tx2i-cti-ASG006-base.dtb jetson-tx2 mmcblk0p1`

### Enabling Spacely Carrier SPI Bus

First edit the DTB file to enable the `spidev` kernel driver for SPI1. Add the following entry for `spi@0` to `spi@3240000`:

```
	spi@3240000 {
                ...
 		spi@0 {
		    compatible = "spidev";
		    reg = <0x0>;
		    spi-max-frequency = <0x1312D00>;
		    nvidia,enable-hw-based-cs;
		    nvidia,cs-setup-clk-count = <0x1e>;
		    nvidia,cs-hold-clk-count = <0x1e>;
		    nvidia,rx-clk-tap-delay = <0x1f>;
		    nvidia,tx-clk-tap-delau = <0x0>;
  		};
	};
```

Edit the pinmux file `bootloader/t186ref/BCT/tegra186-mb1-bct-pinmux-quill-p3489-1000-a00.cfg` to replace the entries for `gpio_cam4_pn3` through `gpio_cam7_pn6`.

```
 pinmux.0x02430038 = 0x00000401; # gpio_cam4_pn3: spi4, tristate-disable, input-disable
 pinmux.0x02430040 = 0x00000455; # gpio_cam5_pn4: spi4, pull-down, tristate-enable, input-enable
 pinmux.0x02430048 = 0x00000401; # gpio_cam6_pn5: spi4, tristate-disable, input-disable
 pinmux.0x02430050 = 0x00000409; # gpio_cam7_pn6: spi4, pull-up, tristate-disable, input-disable
```

The SPI bus will now be available at `/dev/spidev3.0`.

# Flashing SPE Firmware
**Requirements**

Download

* [Sensor Processing Engine Developer Guide](https://developer.nvidia.com/embedded/dlc/NVIDIA_Jetson_Sensor_Processing_Engine_DevGuide)

* [Sensor Processing Engine Software Source](https://developer.nvidia.com/embedded/dlc/l4t_rt_aux_cpu_src)

**Installing**

`tar -xvjf l4t_rt_aux_cpu_src.tbz2`

`cd l4t-rt`

Make modifications to `l4t-rt/main.c` as necessary.  To change the application that is activated on compilation, edit `l4t-rt/rt-aux-cpu-demo/soc/t18x/target_specific.mk`

## I2C Application
The SPE Software Development Guide mentions some modifications necessary to get the I2C demo working. These modifications can be done in the .dts file that is decompiled from the system DTB file.  

Follow the directions for decompiling the kernel DTB files above, and delete the section for 

```
i2c@c240000 {
    ...
};
```

Additionally, search for `bus@1` and delete that entry.

```
bus@1 {
    ...
};
```

Recompile the kernel DTB and continue the instructions.

Additionally, the bootloader has its own version of the DTB that will try to take control of the I2C bus.  Edit the bootloader DTB as detailed above and make the same modifications.

## Devicetree IVC Application

The SPE Software Development Guide mentions adding an entry for `aon_echo` to `tegra186-aon.dtsi`.  This is an issue on the TX2i in the Spacely carrier as `.dtsi` files are _include_ files for `.dts` files, which CTI does not provide.  As referenced above, CTI only provides the DTB files. Fortunately, we can just decompile the DTB file and add the required entry with some minor modifications.

After decompiling the DTB file, search for the `aon@c160000` entry.  Below this entry, there is an `aondbg` entry.  Add the following:

```
aon@c160000 {
    ...
};

aondbg {
    ...
};

aon_echo {
    compatible = "nvidia,tegra186-aon-ivc-echo";
    mboxes = <0x2e 0x0>;
    status = "okay";
};
```

Note that the value of `mboxes = <0x2e 0x0>` (used for Spacely carrier) must be changed to `mboxes = <0x40 0x0>` for the Jetson development board.

Adding this change results in the required entry in `/sys/devices/aon_echo` to appear when the device boots, which is referenced [here](https://devtalk.nvidia.com/default/topic/1062294/jetson-tx2/how-to-integrated-work-spe-fw-and-cuda-/1).

To communicate, data can be written to and read from `/sys/devices/aon_echo/data_channel` as root.

# Placing Device in Flashing Mode

These steps must be executed any time `flash.sh` is executed.

1) Plug the Jetson board into the host computer using the micro USB plug on the board.
2) If the device is powered off, press the power button.
3) Press and hold the recovery button (REC on the Jetson dev board).
4) Press and release the reset button
5) Release the recovery button.

# Debugging SPE Firmware

## Jetson Development Board

`UARTG` in the SPE acts as a debug port for printing messages.  This UART is brought out to connector `J10`, but this is hard to access.  Directly to the right of the `J10` silkscreen there are three resistors vertically oriented. They are `R85`, `R87`, and `R91` (left to right).  `R85` (leftmost) is a 0-ohm resistor on the TX of the debug UART, and `R87` (middle) is a 0-ohm on the RX of the debug UART. 

As of this writing, it is unclear if `UARTG` actually works to print debug messages, as they have not been seen on the 0-ohm resistor for transmission from the SPE.

## Spacely Carrier Board

This has not been investigated yet.

# Relevant Links

[Install SDK Manager](https://docs.nvidia.com/sdk-manager/install-with-sdkm-jetson/index.html)

[Jetson Developer Kit User Guide](https://developer.download.nvidia.com/embedded/L4T/r27_Release_v1.0/Docs/Jetson_X2_Developer_Kit_User_Guide.pdf)

[Jetson Download Center](https://developer.nvidia.com/embedded/downloads)

Use to access all official nvidia documentation. Relevant:

* Jetson TX2 Developer Kit User Guide
* Jetson TX2 Developer Kit Carrier Board Specification 
* Jetson TX2 Series Module Data Sheet 
* Tegra X2 (Parker Series SoC) Technical Reference Manual 
* Jetson TX2 Series Pin and Function Names Guide Application Note 

[Tegra Linux Driver Package Development Guide](http://www.tsuremote.net/Karekinada/jetson/nvl4t_docs/nvl4t_docs/Tegra%20Linux%20Driver%20Package%20Development%20Guide/baggage/Tegra_Linux_Driver_Package_Development_Guide.pdf)

[Building Jetson Containers for CTI Devices](https://codepyre.com/2019/08/building-for-cti-devices/)

[Tegra Boot Flow](https://http.download.nvidia.com/tegra-public-appnotes/tegra-boot-flow.html)

**Forum Links**

[Debugging SPE FW Demo](https://devtalk.nvidia.com/default/topic/1061995/jetson-tx2/how-could-i-debug-or-run-spe-fw-demo-/)

[SPE FW to Linux Communication](https://devtalk.nvidia.com/default/topic/1062294/jetson-tx2/how-to-integrated-work-spe-fw-and-cuda-/1)
