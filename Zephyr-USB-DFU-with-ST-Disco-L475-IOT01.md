# Backbround
This [page](https://docs.zephyrproject.org/latest/samples/subsys/usb/dfu/README.html) discribe a sample application showing how to use USB DFU to upgrade firmware.

* Following
```
https://hub.mender.io/t/updating-device-firmware-using-dfu-in-zephyr-project-on-a-frdm-k64f-board/1618/1
https://www.methodpark.de/blog/a-setup-for-firmware-updates-over-the-air-part-3-wireless-sensor-nodes-mcuboot/
```

* Adapting to this STM dev board:
```
ST Disco L475 IOT01 (B-L475E-IOT01A)
https://docs.zephyrproject.org/latest/boards/arm/disco_l475_iot1/doc/index.html
```

* This is the copy of git repo where I build MCUBoot
```
cd ~/workspace/zephyrproject2/
```

* This is the copy of git repo where I build MCUBoot
```
cd zephpyr
source zephyr-env.sh
cd ..
```

* Try this. It should build for you:
```
west build -p auto -s bootloader/mcuboot/boot/zephyr -d build-mcuboot -b disco_l475_iot1 
```
But for me, I had tried a few things successfully and unsuccessfully. I need to use `-p always` to let the build system forget my previous status and just build again from beginning.
```
west build -p always -s bootloader/mcuboot/boot/zephyr -d build-mcuboot -b disco_l475_iot1 
```
This is a screenshot of what I typed and my result.
```
joseph@nuc:~/workspace/zephyrproject2$ west build -p auto -s bootloader/mcuboot/boot/zephyr -d build-mcuboot -b disco_l475_iot1 
ninja: no work to do.
joseph@nuc:~/workspace/zephyrproject2$ west build -p always -s bootloader/mcuboot/boot/zephyr -d build-mcuboot -b disco_l475_iot1 
-- west build: making build dir /home/joseph/workspace/zephyrproject2/build-mcuboot pristine
-- west build: generating a build system
-- Application: /home/joseph/workspace/zephyrproject2/bootloader/mcuboot/boot/zephyr
-- Zephyr version: 2.2.99 (/home/joseph/workspace/zephyrproject2/zephyr)
-- Found Python3: /usr/bin/python3.7 (found suitable exact version "3.7.5") found components:  Interpreter 
-- Board: disco_l475_iot1
-- Found west: /home/joseph/.local/bin/west (found suitable version "0.7.2", minimum required is "0.7.1")
-- Found toolchain: zephyr (/home/joseph/zephyr-sdk-0.11.2)
-- Found BOARD.dts: /home/joseph/workspace/zephyrproject2/zephyr/boards/arm/disco_l475_iot1/disco_l475_iot1.dts
-- Found devicetree overlay: /home/joseph/workspace/zephyrproject2/bootloader/mcuboot/boot/zephyr/dts.overlay
-- Generated zephyr.dts: /home/joseph/workspace/zephyrproject2/build-mcuboot/zephyr/zephyr.dts
-- Generated devicetree_unfixed.h: /home/joseph/workspace/zephyrproject2/build-mcuboot/zephyr/include/generated/devicetree_unfixed.h
Parsing /home/joseph/workspace/zephyrproject2/bootloader/mcuboot/boot/zephyr/Kconfig
Loaded configuration '/home/joseph/workspace/zephyrproject2/zephyr/boards/arm/disco_l475_iot1/disco_l475_iot1_defconfig'
Merged configuration '/home/joseph/workspace/zephyrproject2/bootloader/mcuboot/boot/zephyr/prj.conf'
Merged configuration '/home/joseph/workspace/zephyrproject2/bootloader/mcuboot/boot/zephyr/boards/disco_l475_iot1.conf'
Configuration saved to '/home/joseph/workspace/zephyrproject2/build-mcuboot/zephyr/.config'
Kconfig header saved to '/home/joseph/workspace/zephyrproject2/build-mcuboot/zephyr/include/generated/autoconf.h'
-- The C compiler identification is GNU 9.2.0
-- The CXX compiler identification is GNU 9.2.0
-- The ASM compiler identification is GNU
-- Found assembler: /home/joseph/zephyr-sdk-0.11.2/arm-zephyr-eabi/bin/arm-zephyr-eabi-gcc
-- Cache files will be written to: /home/joseph/.cache/zephyr
-- Configuring done
-- Generating done
-- Build files have been written to: /home/joseph/workspace/zephyrproject2/build-mcuboot
-- west build: building application
[1/239] Preparing syscall dependency handling

[234/239] Linking C executable zephyr/zephyr_prebuilt.elf
Memory region         Used Size  Region Size  %age Used
           FLASH:       48080 B        64 KB     73.36%
            SRAM:       29596 B        96 KB     30.11%
        IDT_LIST:         168 B         2 KB      8.20%
[239/239] Linking C executable zephyr/zephyr.elf
joseph@nuc:~/workspace/zephyrproject2$ 
```
* Flash MCUBoot elf to target
```
west flash -d build-mcuboot

-- west flash: rebuilding
ninja: no work to do.
-- west flash: using runner openocd
-- runners.openocd: Flashing file: /home/joseph/workspace/zephyrproject2/build-mcuboot/zephyr/zephyr.hex
Open On-Chip Debugger 0.10.0+dev-01340-ga0e8edc4e-dirty (2020-02-14-05:38)
Licensed under GNU GPL v2
For bug reports, read
	http://openocd.org/doc/doxygen/bugs.html
Info : The selected transport took over low-level target control. The results might differ compared to plain JTAG/SWD
srst_only separate srst_nogate srst_open_drain connect_deassert_srst

Info : clock speed 500 kHz
Info : STLINK V2J36M26 (API v2) VID:PID 0483:374B
Info : Target voltage: 3.219435
Error: jtag status contains invalid mode value - communication failure
Polling target stm32l4x.cpu failed, trying to reexamine
Examination failed, GDB will be halted. Polling again in 100ms
Info : Previous state query failed, trying to reconnect
Error: jtag status contains invalid mode value - communication failure
Polling target stm32l4x.cpu failed, trying to reexamine
Examination failed, GDB will be halted. Polling again in 300ms
Error: couldn't bind gdb to socket on port 3333: Address already in use
    TargetName         Type       Endian TapName            State       
--  ------------------ ---------- ------ ------------------ ------------
 0* stm32l4x.cpu       hla_target little stm32l4x.cpu       unknown

Info : Unable to match requested speed 500 kHz, using 480 kHz
Info : Unable to match requested speed 500 kHz, using 480 kHz
Error: mem2array: Read @ 0xe0042004, w=4, cnt=1, failed
Error executing event examine-end on target stm32l4x.cpu:
/home/joseph/zephyr-sdk-0.11.2/sysroots/x86_64-pokysdk-linux/usr/share/openocd/scripts/mem_helper.tcl:6: Error: 
in procedure 'ocd_process_reset' 
in procedure 'ocd_process_reset_inner' called at file "embedded:startup.tcl", line 230
in procedure 'mmw' called at file "/home/joseph/zephyr-sdk-0.11.2/sysroots/x86_64-pokysdk-linux/usr/share/openocd/scripts/target/stm32l4x.cfg", line 91
in procedure 'mrw' called at file "/home/joseph/zephyr-sdk-0.11.2/sysroots/x86_64-pokysdk-linux/usr/share/openocd/scripts/mem_helper.tcl", line 36
at file "/home/joseph/zephyr-sdk-0.11.2/sysroots/x86_64-pokysdk-linux/usr/share/openocd/scripts/mem_helper.tcl", line 6
Info : Previous state query failed, trying to reconnect
target halted due to debug-request, current mode: Thread 
xPSR: 0x01000000 pc: 0x0800319c msp: 0x2000b050
Polling target stm32l4x.cpu failed, trying to reexamine
Info : stm32l4x.cpu: hardware has 6 breakpoints, 4 watchpoints
Info : device idcode = 0x10076415 (STM32L47/L48xx - Rev: 4)
Info : flash size = 1024kbytes
Info : flash mode : dual-bank
Warn : Adding extra erase range, 0x0800ba70 .. 0x0800bfff
auto erase enabled
wrote 47728 bytes from file /home/joseph/workspace/zephyrproject2/build-mcuboot/zephyr/zephyr.hex in 2.253314s (20.685 KiB/s)

Info : Unable to match requested speed 500 kHz, using 480 kHz
Info : Unable to match requested speed 500 kHz, using 480 kHz
target halted due to debug-request, current mode: Thread 
xPSR: 0x01000000 pc: 0x08002f54 msp: 0x200057e8
verified 47728 bytes in 1.444849s (32.259 KiB/s)

Info : Unable to match requested speed 500 kHz, using 480 kHz
Info : Unable to match requested speed 500 kHz, using 480 kHz
shutdown command invoked
```

* Serial port message shows error
*** Booting Zephyr OS build zephyr-v2.2.0-1076-g9162e7d81298  ***
[00:00:00.005,000] <inf> mcuboot: Starting bootloader
[00:00:00.006,000] <wrn> mcuboot: Failed reading sectors; BOOT_MAX_IMG_SECTORS=128 - too small?
[00:00:00.006,000] <err> mcuboot: Image in the primary slot is not valid!
[00:00:00.006,000] <err> mcuboot: Unable to find bootable image



