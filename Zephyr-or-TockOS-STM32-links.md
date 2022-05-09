# Zephyr
## Twitter channel for Zephyr
[link](https://twitter.com/zephyriot)

## github Zephyr hal_stm32
[link](https://github.com/zephyrproject-rtos/hal_stm32)

## Docker image for Zephyr
* [This](https://github.com/zephyrproject-rtos/docker-image) seems to be better than the next link.

## Docker file
* [Zephyr CircleCI Example](https://gist.github.com/gmarull/8a2681d1ed926590db4da365d60509c3)
```
mkdir zephyr_ci; cd zephyr_ci
(download and extract three files from that link)
docker build -t "zephyr_ci:Dockerfile" .
docker run --publish 222222:22 --detach --name my_z_ci zephyr_ci:Dockerfile
docker stop my_z_ci
```

## PR
* [Enable USB for stm32wb. #24958](https://github.com/zephyrproject-rtos/zephyr/pull/24958)
* [Convert STM32 CAN driver to DT macros usage #24396](https://github.com/zephyrproject-rtos/zephyr/pull/24396/files)
* [stm32f4 i2c bug fixes for 1.14 #23663](https://github.com/zephyrproject-rtos/zephyr/pull/23663/files)
* [boards: stm32: Use dt API for serial peripheral configuration](https://github.com/zephyrproject-rtos/zephyr/commit/81f27c226566dd0ad42a95264736bd0172d00310)
* [stm32: dma: enable dma with peripheral #23396](https://github.com/zephyrproject-rtos/zephyr/pull/23396/files)
* [spi: stm32: Enable DMA client #23157](https://github.com/zephyrproject-rtos/zephyr/pull/23157/files)
* [boards: arm: stm32_min_dev: Add ADC 1 #24466](https://github.com/zephyrproject-rtos/zephyr/pull/24466/files)
* [doc: write documentation about DT-based device init #24920](https://github.com/zephyrproject-rtos/zephyr/pull/24920/files)
* [devicetree: Add DT_FOR_EACH_CHILD macro #24848](https://github.com/zephyrproject-rtos/zephyr/pull/24848)
* [Additional DT sample cleanups #24949](https://github.com/zephyrproject-rtos/zephyr/pull/24949/files)
* [boards: arm: Add I2C node and alias for SAM0 Xplained Pro boards #24957](https://github.com/zephyrproject-rtos/zephyr/pull/24957/files)
* [drivers: flash: Add driver for AT45 compatible SPI flash chips #23399](https://github.com/zephyrproject-rtos/zephyr/pull/23399/files)
* [Add support for the RNG on STM32L0 #25135](https://github.com/zephyrproject-rtos/zephyr/pull/25135/files)
* [[RFC] spi: Add API support for DDR, Dual, Quad and Octal modes #20564](https://github.com/zephyrproject-rtos/zephyr/pull/20564)

## Code repo
* [Customizing zephyr project](https://gitlab.com/zmkproject/zmk/-/commits/master/)
* [Zephyr STM32F4 async ADC driver with DMA transfer](https://github.com/StefJar/zephyr_stm32_adc1_dma_driver#stm32f4-async-adc-driver-with-dma-transfer)
* [disco_l475_iot1](https://github.com/zephyrproject-rtos/zephyr/tree/master/boards/arm/disco_l475_iot1)
* [Zephyr firmware for the nRF52832 PineTime smartwatch ](https://github.com/endian-albin/pinetime-hypnos)
* [Zephyr C++20 Framework](https://github.com/lowlander/zpp)

## Issue
* [Add VREF, TEMPSENSOR, VBAT internal channels to the stm32 adc driver](https://github.com/zephyrproject-rtos/zephyr/issues/17375)
* [RFC: API change: Add I2C bus recovery API](https://github.com/zephyrproject-rtos/zephyr/issues/23441)
* [Bluetooth: bt_recv deadlock on supervision timeout with pending GATT Write Commands #23364](https://github.com/zephyrproject-rtos/zephyr/issues/23364)
* [Mitigation in case system [created] threads hang/non-responsive #23423](https://github.com/zephyrproject-rtos/zephyr/issues/23423)
* [RFC: minimal build container for zephyr #30](https://github.com/zephyrproject-rtos/docker-image/issues/30)

## People
* [Erwan Gouriou](https://www.gitmemory.com/erwango)

## Blog post
* [LittleFs file support for QSPI flash in Zephyr](https://medium.com/home-wireless/implement-littlefs-for-qspi-flash-in-zephyr-37e591f86b48)
* [Updating device firmware using DFU in Zephyr Project on a FRDM-K64F board](https://hub.mender.io/t/updating-device-firmware-using-dfu-in-zephyr-project-on-a-frdm-k64f-board/1618)

# OpenOCD script for STM32
* [link] (https://github.com/erwango/openocd-stm32)

# TockOS
* [TockOS STM32 board](https://www.tockos.org/hardware/#stm32-discovery)
* [TockOS STM32 github](https://github.com/tock/tock/tree/master/boards/stm32f3discovery)
* [OpenSK](https://security.googleblog.com/2020/01/say-hello-to-opensk-fully-open-source.html)
