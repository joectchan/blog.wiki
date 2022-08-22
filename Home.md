# Embedded Systems
## Zephyr RTOS
* 2020-04-20 [Build MCUBoot. Install signed Zephyr sample USB DFU app in slot 0. Update two signed apps in slot 1.](https://github.com/joectchan/blog/wiki/Zephyr-USB-DFU-with-ST-Disco-L475-IOT01)
* 2020-04-20 [Installs Zephyr RTOS on Ubuntu on x86. builds Hello World for STM32 Disco-L475-IOT01](https://github.com/joectchan/blog/wiki/Zephyr-RTOS-initial-setup-and-building-Hello-World)
* This [pdf](https://ostconf.com/system/attachments/files/000/001/537/original/WYOGv3.pdf?1540914672) show implementing USB CDC EEM and Vendor Specific device with Zephyr
* This [issue](https://github.com/zephyrproject-rtos/zephyr/issues/25433) has a comment saying that loopback device and WebUSB device are examples of non-standard class and provide link to documentation on what needs to be changed.

# Time Series Data Science Class at Santa Clara Adult Education
Attended a class taught by [Dan Bikle](https://github.com/danbikle) four years ago. [website](http://tsds4.herokuapp.com/)

# 2 day workshop - Deep Learning for NLP with PyTorch 
* [AICamp](https://www.aicamp.ai)
* [Learning NLP](https://github.com/yasheshshroff/NLPworkshop)
* [Natural Language Processing with PyTorch](https://github.com/ravi-ilango/aicamp-mar-2021)
* [Scattertext](https://github.com/JasonKessler/scattertext)
* [scikit-learn](https://scikit-learn.org/stable/index.html)
* [spaCy](https://spacy.io/)
* [Understand LSTM](https://colah.github.io/posts/2015-08-Understanding-LSTMs/)

# Ubuntu PC
I have one monitor attached to my Windows laptop. My development are all done on a NUC x86 running Ubuntu. I keep it headless and use RDP from Windows to access Gnome desktop. I also setup VNC access to this Gnome desktop, so that I can choose either RDP or VNC.

This [link](https://www.linuxtechi.com/things-to-do-after-installing-ubuntu-20-04-lts/) talks about a lot of customizations I like. I add a few more for my own environment.

## grub
I need to enable grub menu on boot because I have Ubuntu 19.10 and 20.04 on my NUC

Use `sudo vi /etc/default/grub` to add non-zero timeout.
```
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=30
```
Use `sudo update-grub` after finished editing.

## ssh
Configure ssh server [link](https://linuxconfig.org/enable-ssh-on-ubuntu-20-04-focal-fossa-linux)

Do NOT follow their optional step of allowing ssh login as root!!

## clamav and rkhunter
Install with `sudo apt install clamav rkhunter`

Use `sudo vi /etc/default/rkhunter` to change these.
```
CRON_DAILY_RUN="true"
CRON_DB_UPDATE="true"
REPORT_EMAIL="your username on your ubuntu"
APT_AUTOGEN="true"
NICE="19"
```

Use `sudo vi /etc/rkhunter.conf` to change these.
```
UPDATE_MIRRORS=1
MIRRORS_MODE=0
MAIL-ON-WARNING=your username on your ubuntu
WEB_CMD="curl"
```
Use `sudo vi /etc/rkhunter.conf.local` to add these for specific config for ubuntu and apps that I use, because rkhunter warns against them. I prefer to  keep overrides in a separate file, instead of modifying /etc/rkhunter.conf.
```
PKGMGR=DPKG
ALLOWDEVFILE="/dev/shm/pulse-shm-*"
ALLOWHIDDENDIR=/etc/.java
ALLOWIPCPROC=/usr/bin/gnome-software
ALLOWIPCPROC=/usr/bin/nautilus-desktop
ALLOWIPCPROC=/usr/bin/nautilus
ALLOWIPCPROC=/usr/bin/evince
ALLOWIPCPROC=/usr/lib/firefox/firefox
```
This is how I started my first scan with rkhunter
```
sudo rkhunter --update
sudo rkhunter --propupd
sudo rkhunter --versioncheck

sudo rkhunter --check -sk
```
Besides the warnings that I ended up supressing with rkhunter.conf.local, it gave me a real warning about my poor config of ssd. I need to fix by
```
/etc/ssh/sshd_config

PermitRootLogin=no
```
I never need to config clamav. I just run it by `clamscan -r -i`

I setup cron job to run clamav and rkhunter daily. `sudo crontab -e`
```
0 0 * * * /usr/bin/rkhunter -c 2>&1 | mail -s "Report of My Laptop: rkhunter" <your email>
3 0 * * * /usr/bin/clamscan -r -i /root 2>&1 | mail -s "Report of My Laptop: clamscan /root" <your email>
6 0 * * * /usr/bin/clamscan -r -i /home 2>&1 | mail -s "Report of My Laptop: clamscan /home" <your email>
```
I know rkhunter scan is pretty fast. I don't use root account for anything so clamscan /root should be fast. I estimate they take 3 minutes each. Scan /home takes a long time...
* [Config clam](https://www.howtoforge.com/tutorial/configure-clamav-to-scan-and-notify-virus-and-malware/) This is a much more elaborated configuration of clamav

## arandr
I have two monitors at work. I use arandr to config their rotation and placement setting. This is very useful when I am not setting up a headless Ubuntu.
```
sudo apt install arandr
arandr
```
## xrdp
I setup my headless NUC for RDP to use the built-in rdp client on Windows 10.
- Wifi connection drop will not hurt. Just reconnect.
- RDP desktop size depends on RDP client size when making connection. VNC desktop size does not change.

Make my Ubuntu boots in text mode. Otherwise, my Gnome desktop will be display on the non-existing monitor and xrdp will not be able to show me a desktop remotely.
```
systemctl set-default multi-user.target
```
Reboot to confirm Ubuntu boots into text mode. Then install and confirm xrdp runs.

I will visit `https://c-nergy.be` and get their xrdp-installer script. I got mine under their Product tab, version 1.2 for ubuntu 20.04. My commands only installs xrdp and check it is running.
```
(Obsolete commands. Use the script I mentioned instead.)
sudo apt install xrdp
sudo systemctl status xrdp
```
`ip addr show` shows ip address of my NUC. Over on my Windows laptop, I use the built-in rdp client and enter the IP address of my NUC.

`hostnamectl status` shows the hostname of my NUC. (which is nuc in my case.) I can do a `ping nuc.local` on my Windows laptop to find the ip address of my NUC, thanks to avahi-daemon. [link](https://fedoramagazine.org/find-systems-easily-lan-mdns/)

## VNC
VNC server is built-in to Ubuntu GUI desktop. If you keep the default graphical.target with systemctl, you can open Settings..Sharing. Enable sharing with the sliding button. Click Screen Sharing. Enable screen share with another sliding button.

Check this setup with command `avahi-browse -a` at the shell. You will see.
```
+   wlo1 IPv6 joseph's remote desktop on nuc                VNC Remote Access    local
+   wlo1 IPv4 joseph's remote desktop on nuc                VNC Remote Access    local
```
When I use another Ubuntu in my LAN to access my NUC machine, I can open Remmina and type nuc.local into the address bar of Remmina and press Enter. The avahi-browse command has already confirmed VNC server is advertising its service in my LAN. Hence, Remmina on another Ubuntu will be able to see that service in the same LAN.

The quality of graphics is poor by default because the VNC connection is using 8 bit color. I will quit and properly add a connection to my NUC. Edit color depth to High color and quality to Medium.

Remmina also support SFTP and SSH protocols. I like to add an sftp connection to NUC to facilitate file transfer between linux machines on my LAN.
## Gnome Extensions and Gnome Tweaks
Open Terminal and type the following.
```
sudo apt install gnome-shell-extensions gnome-tweaks
```
Logout and login. Open Terminal and type the following.
```
gnome-tweaks
```
Under General, I turn off animation because I use xrdp to remote access. I need to cut down eye candy.
Under Extensions, I recommend to use `Workspace Indicator`. Alternatively, I also like an extension called `Workspaces to dock`. [link](https://extensions.gnome.org/extension/427/workspaces-to-dock/)

## UFW
Allow ssh, rdp and vnc connection within my LAN 192.168.1.X.
```
sudo ufw allow proto tcp from 192.168.1.0/24 to any port 22,3389,5900
sudo ufw enable
sudo ufw status numbered
```

## Raspberry pi wifi scan
I installed KDE on ubuntu on a rpi. It bugs me for root password to do wifi scan all the time. That is because NetworkManager permission is not configured properly.
`sudo nmcli general permissions`
```
PERMISSION                                                        VALUE
org.freedesktop.NetworkManager.wifi.scan                          unknown
```
This command shows the detail of this polkit policy `sudo pkaction --action-id org.freedesktop.NetworkManager.wifi.scan --verbose`
```
org.freedesktop.NetworkManager.wifi.scan:
  description:       Allow control of Wi-Fi scans
  message:           System policy prevents Wi-Fi scans
  vendor:            NetworkManager
  vendor_url:        http://www.gnome.org/projects/NetworkManager
  icon:              nm-icon
  implicit any:      auth_admin
  implicit inactive: yes
  implicit active:   yes
```

I create a new file `46-allow.wifi.scan.pkla` in `/etc/polkit-1/localauthority/50-local.d/` to get rid of the permission issue.
```
[Allow WiFi scan all Users]
Identity=unix-user:*
Action=org.freedesktop.NetworkManager.wifi.scan
ResultAny=yes
ResultInactive=yes
ResultActive=yes
```

## Gnome shell extensions
They are installed by default in `~/.local/share/gnome-shell/extensions/`

```
ls ~/.local/share/gnome-shell/extensions/

workspaces-to-dock@passingthru67.gmail.com

```
Enable an extension via command line by

`gnome-shell-extension-tool -e workspaces-to-dock@passingthru67.gmail.com`

This is useful to know for shell scripting some installation.

## OpenGPG
I come across these pages showing to setup OpenPGP keys on windows. I will try to do that on Ubuntu instead in the future.
[Generate OpenPGP keys ](https://blogs.itemis.com/en/openpgp-on-the-job-part-4-generating-keys)
[SSH with OpenPGP and YubiKey](https://blogs.itemis.com/en/openpgp-on-the-job-part-8-ssh-with-openpgp-and-yubikey)

## IPv6
When `ping nuc.local` does not respond, i.e. mDNS somehow does not work, I use IPv6 instead to connect to my headless linux boxes. First, find the name of the ethernet interface of my local linux box.

```
ip addr show | grep "state UP"
3: wlp2s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
```

Ssh back to localhost via IPv6
```
ssh -6 ::1
```

Show the IPv6 addresses of this interface.
```
ip -6 addr show dev wlp2s0

or

route -A inet6 | grep  wlp9s0
```

Detect IPv6 neighbors
```
ip -6 neigh show
```

Alternatively, detect IPv6-active hosts on a link by using ping6 to the link-local all-node multicast address.
```
ping6 -I wlp2s0 ff02::1
```

Ssh to the neighbor, the headless linux box, using its IPv6 address and the local interface used to connect to that address.
```
ssh -6 fe80::fc42:3cdd:7c2c:57c%wlp2s0
```

Follow this [link](http://ipv6-or-no-ipv6.blogspot.com/2009/02/enabling-ipv6-support-in-avaha.html) to configure Avahi with IPv6

## Turn off laptop screen in text console
Since I use my old laptop as headless linux box, I want to turn off the LCD screen. Configure using DPMS in text conssole. Login at my laptop into a console. Enter this command to force the LCD screen off.
```
setterm -blank force -powerdown 1 -powersave powerdown
```

## Serial port permission
[Link](https://websistent.com/fix-serial-port-permission-denied-errors-linux/) shows the steps to grant myself access to serial port. It is basically adding myself to the `dialout` group and reboot.

## VPN using sshuttle
[Link](https://github.com/sshuttle/sshuttle/blob/master/docs/windows.rst)

# Tech links
## Periodic
* Michael Larabel's [Phoronix](https://www.phoronix.com/scan.php?page=home)
* Mattias Geniar's [Cron Weekly](https://ma.ttias.be/cronweekly/)
* [i-programmer](https://www.i-programmer.info/)

## Tech Articles
* [Top 14 Things to do After Installing Ubuntu 20.04 LTS](https://www.linuxtechi.com/things-to-do-after-installing-ubuntu-20-04-lts/)
* [Differential Equations as a Neural Network Layers](https://towardsdatascience.com/differential-equations-as-a-neural-network-layer-ac3092632255)
* [We tried to build an end-to-end ML platform. Here’s why it failed](https://towardsdatascience.com/we-tried-to-build-an-end-to-end-ml-platform-heres-why-it-failed-190c0f503536)
* [Python Pitfall: Mutable Default Arguments](https://towardsdatascience.com/python-pitfall-mutable-default-arguments-9385e8265422)
* [Firmware Update over Bluetooth Low Energy on PineTime Smart Watch](https://lupyuen.github.io/pinetime-rust-mynewt/articles/dfu)
* [Configure Mynewt for SPI Flash on PineTime Smart Watch](https://medium.com/@ly.lee/configure-mynewt-for-spi-flash-on-pinetime-smart-watch-nrf52-99e4dd7a29f8)
* [MCUBoot Bootloader for PineTime Smart Watch](https://medium.com/@ly.lee/mcuboot-bootloader-for-pinetime-smart-watch-nrf52-3339220fb10a)

## git
* [git tips](https://opensource.com/article/20/10/advanced-git-tips) Search git for a string. Show file in another branch
* [Learn Git Branching](https://learngitbranching.js.org)
* [Read json file from a private github repo](https://gist.github.com/porthunt/b994154c054deeab7ab4073273aa75bc)

## Data structure and Algorithm
* [Understanding CRC](http://www.sunshine2k.de/articles/coding/crc/understanding_crc.html)
* [Pdf of a paper on CRC Polynomial Selection For Embedded Networks](http://users.ece.cmu.edu/~koopman/roses/dsn04/koopman04_crc_poly_embedded.pdf)
* [Interval tree](https://en.wikipedia.org/wiki/Interval_tree)
* [log-structured merge-tree](https://en.wikipedia.org/wiki/Log-structured_merge-tree)
* [Parallel Hashmap](https://greg7mdp.github.io/parallel-hashmap/)
* [Parallel Hashmap code](https://github.com/greg7mdp/parallel-hashmap)
* [video](https://youtu.be/ncHmEUmJZf4) CppCon 2017: Matt Kulukundis “Designing a Fast, Efficient, Cache-friendly Hash Table, Step by Step”
* [video](https://www.youtube.com/watch?v=JZE3_0qvrMg) CppCon 2019: Matt Kulukundis
* [video](https://www.youtube.com/watch?v=lkgszkPnV8g) CppCon 2017: Louis Brandy "Curiously Recurring C++ Bugs"
* [Abseil SwissTable](https://abseil.io/about/design/swisstables)
* [Abseil Hash](https://abseil.io/docs/cpp/guides/hash)

## C links
* [ControlFlag](https://github.com/IntelLabs/control-flag)ControlFlag: A Self-supervised Idiosyncratic Pattern Detection System for Software Control Structures
* [ThreadSanitizer](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/35604.pdf)
* [linker](https://lwn.net/Articles/276782/) 20 part linker essay
* [kcachegrind](https://kcachegrind.github.io/html/Home.html) Call graph viewer
* [Remake](http://bashdb.sourceforge.net/remake/remake.html/index.html) Make debugger
* [Makefile flags explanation](https://earthly.dev/blog/make-flags/)
* [Cross compile with LLVM/Clang](https://interrupt.memfault.com/blog/arm-cortexm-with-llvm-clang)
* [Zephyr firmware for the nRF52832 PineTime smartwatch ](https://github.com/endian-albin/pinetime-hypnos)
* [preprocessor and macro blog page](https://caiorss.github.io/C-Cpp-Notes/Preprocessor_and_Macros.html)
* [c macro](http://saadahmad.ca/cc-preprocessor-metaprogramming-macro-basicsrules/) C macro metaprogramming
* [for each c macro](https://stackoverflow.com/questions/1872220/is-it-possible-to-iterate-over-arguments-in-variadic-macros)
* [c macro for each](https://codecraft.co/2014/11/25/variadic-macros-tricks/)
* [Another c macro trick](http://jhnet.co.uk/articles/cpp_magic)
* [Mentioned in the previous link](https://github.com/pfultz2/Cloak/wiki/C-Preprocessor-tricks,-tips,-and-idioms)
* [Read this as well](https://github.com/pfultz2/Cloak/wiki/Is-the-C-preprocessor-Turing-complete%3F)
* [c wrapper over an API that use JSMN for client-server communcation](https://github.com/18sg/uSHET/blob/master/doc/ezshet_tutorial.md)
* [printf %jd %ju](https://en.cppreference.com/w/cpp/io/c/fprintf)
* [awesome-cpp](https://github.com/fffaraz/awesome-cpp)
* [order c preprocessor library](https://github.com/rofl0r/order-pp)
* [chaos c preprocessor library](https://github.com/rofl0r/chaos-pp)
* [b-tree](https://github.com/tidwall/btree.c)
* [hashmap](https://github.com/tidwall/hashmap.c)
* [nanopb](https://jpa.kapsi.fi/nanopb/docs/index.html) Nanopb is an ANSI-C library for encoding and decoding messages in Google’s Protocol Buffers format with minimal requirements for RAM and code space. It is primarily suitable for 32-bit microcontrollers.
* [libraries for protobuf](https://github.com/protocolbuffers/protobuf/blob/master/docs/third_party.md)

## Debug
* [GNU poke](http://www.jemarch.net/poke) Analyze binary file
* [link](https://github.com/GabrielMajeri/separate-symbols)Steps to separate debug symbol out of elf binary
* [medium link](https://medium.com/@ffugavr/creating-and-using-debug-symbol-tables-with-cmake-and-gdb-7554868d51ea)Creating and using debug symbol tables with CMake and GDB
* [pretty print STL in gdb](https://sourceware.org/gdb/wiki/STLSupport)
* [Recipe of config pretty print STL in gdb on ubuntu](https://gist.github.com/daverigby/99dae6997bced43a8fcdbfcb15e36116)
* [Add python modules to the python interpreter inside gdb](https://interrupt.memfault.com/blog/using-pypi-packages-with-gdb)
* [Config VSCode debug with gdb and pretty print STL](https://rtd.xfel.eu/docs/karabo/en/latest/tools/vscode.html#configure-gdb-pretty-printing)
* [Summary of Debugging Tools for Parallel Applications] (http://pramodkumbhar.com/2018/06/summary-of-debugging-tools/)
* [Config ddd to use modern gdb and custom pretty printer](https://begriffs.com/posts/2022-07-17-debugging-gdb-ddd.html) ddd can record history of a watched variable. Use python script to test variable type and custom pretty print your datatype.
* [Gotcha](https://github.com/LLNL/GOTCHA) is a library that wraps functions. Tools can use gotcha to install hooks into other libraries, for example putting a wrapper function around libc's malloc.
* [GDB dashboard](https://github.com/cyrus-and/gdb-dashboard) is a standalone .gdbinit file written using the Python API that enables a modular interface showing relevant information about the program being debugged.
* Write up about [gdbgui](https://blog.logrocket.com/visual-debugging-using-gdbgui/). It can "monitor the value of certain variables over time on a chart." This is the installation [guide](https://www.gdbgui.com/guides/)
* [link](https://interrupt.memfault.com/blog/instruction-tracing-mtb-m33) ARM Micro Trace Buffer and gdb python script to interpret buffer data.
* [link](https://interrupt.memfault.com/blog/cortex-m-fault-debug#registers-prior-to-exception) Debug ARM hard fault
* [link](https://embeddedartistry.com/blog/2021/01/11/hard-fault-debugging/) Describe fault handler and PyCortexMDebug gdb py script to parse svd file and apply in gdb
* [pdf](https://tracingsummit.org/ts/2018/files/Tracingsummit2018-coresight-poulose.pdf) Tracing Summit 2018 Evolution of self-hosted Tracing with ARM CoreSight
* [pdf](https://elinux.org/images/b/b3/Hardware_Assisted_Tracing_on_ARM.pdf) Hardware Assisted Tracing on ARM 
with CoreSight and OpenCSD, by Mathieu Poirier
* [link](https://thenewstack.io/hardware-tracing-fast-precise-performance-analysis/) Hardware Tracing for Fast and Precise Performance Analysis. Intel and ARM
* [link](https://www.asset-intertech.com/resources/eresources/category/software-debug/) Intel CPU tracing tool vendor books.
* [link](https://www.asset-intertech.com/resources/blog/2021/09/using-the-intel-trace-hub-for-at-speed-printf/) One blog post from the above vendor. Using the Intel Trace Hub for at-speed printf
* [link](https://easyperf.net/blog/2019/08/23/Intel-Processor-Trace) 2019 Explain Intel Processor Trace
* [Linaro OpenCSD lib](https://www.linaro.org/blog/opencsd-operation-use-library/index.html) Decoding CoreSight trace.
* [pdf](https://ctpd.dorsal.polymtl.ca/system/files/Adrien_Verg%C3%A9-Hardware-Assisted_Software_Event_Tracing-2014.pdf) 2014 Hardware-Assisted Software Event Tracing, performance
* [link](https://resources.mipi.org/blog/good-news-for-debug-and-test-developers-mipi-sys-t-is-now-part-of-linux#) MIPI System Software - Trace (MIPI SyS-TSM) is a common data format for transmitting software trace and debug information between a test system and a device, such as a system-on-chip (SoC) or platform.
* [link](https://www.linaro.org/blog/stm-and-its-usage/) 2016 Linaro blog. System Trace Module (STM) and its usage. Has link to a sample dtsi file for Spreadtrum’s SC9836
* [link](https://elixir.bootlin.com/linux/v5.4.47/source/Documentation/devicetree/bindings/arm/coresight.txt)Linux 5.4.47 Documentation/devicetree/bindings/arm/coresight.txt
* [link](https://community.arm.com/arm-community-blogs/b/tools-software-ides-blog/posts/do-a-coresight-trace-on-linux-without-ds-5) Trace capture/decode with CoreSight driver and Perf on Linux, using arch/arm64/boot/dts/arm/juno-base.dtsi board
* [Generate backtrace with abseil-cpp](https://gitlab.cncf.ci/envoyproxy/envoy/blob/fbb7f9ae4171b89a5b622587fec0564820e400ce/source/server/backtrace.h)
* [Print stack trace example](https://eli.thegreenplace.net/2015/programmatic-access-to-the-call-stack-in-c/)
* [Print stack trace example](https://panthema.net/2008/0901-stacktrace-demangled/)
* [Print stack trace example](https://blog.bachi.net/?p=7830)
* [backward-cpp](https://github.com/bombela/backward-cpp) C++ header only library to print stacktrace
* [Icecream-cpp](https://github.com/renatoGarcia/icecream-cpp) header only debugging lib for cpp
* [Embedded C trace](https://github.com/rokath/trice) Trace macro. Tool to strip trace text and only transmit binary. Pair with json to reconstruct the message on host.
* [Perfetto](https://perfetto.dev/docs/instrumentation/tracing-sdk)The Perfetto Tracing SDK is a C++11 library that allows userspace applications to emit trace events and add more app-specific context to a Perfetto trace.
* [Eclipse Trace Compass](https://www.eclipse.org/tracecompass/) Visualizing CommonTraceFormat, [gdb trace](http://archive.eclipse.org/tracecompass/doc/stable/org.eclipse.tracecompass.gdbtrace.doc.user/User-Guide.html)
* [uftrace](https://uftrace.github.io/slide/) Capture function trace of a user space application compiled with -pg. Slide 5 shows a list of libraries to compile uftrace.
* [Linux Full Stack Tracing](https://www.kdab.com/full-stack-tracing-part-2/)
Cross-compile ARM linux kernel and install Lttng tools. Use shell scripts to start and stop Lttng capture.
* [metal-ci](https://github.com/metal-ci/test) Bare metal uniting testing. Python-gdb script helps to print the values on the target when test failed. Or just serial port unit testing, where serial port message shows a test condition failed without providing the runtime value(s) failing that test.

## Performance
* [Always-on Profiling for Production Systems](https://0x.tools/)
* [AwesomePerfCpp](https://github.com/fenbf/AwesomePerfCpp)
* [Summary of Profiling Tools for Parallel Applications](http://pramodkumbhar.com/2017/04/summary-of-profiling-tools/)
* [Timing + Memory + Hardware Counter Utilities for C / C++ / CUDA / Python](https://pypi.org/project/timemory/)
*  Performance Application Programming Interface [PAPI](https://bitbucket.org/icl/papi/wiki/Home) provides tool designers and application engineers with a consistent interface and methodology for the use of low-level performance counter hardware found across the entire compute system (i.e. CPUs, GPUs, on/off-chip memory, interconnects, I/O system, energy/power, etc.). PAPI enables users to see, in near real time, the relations between software performance and hardware events across the entire computer system.

## Buses links
### USB
* [USB documentation for software engineer](https://doc.micrium.com/display/DOC/uC-USB-Device+User+Manual)
* [USB in a NutShell](https://www.beyondlogic.org/usbnutshell/usb1.shtml)
* [USB CDC-ECM example for STM32F072 microcontroller](https://github.com/majbthrd/stm32ecm)
* [link](https://community.st.com/s/question/0D50X00009XkZ0G/ethernet-over-usb) Forum post about modify ST CDC USB Class code to make a CDC-ECM
* [TinyUSB](https://github.com/hathach/tinyusb)
* [Tiny USB ESP32-S2](https://blog.adafruit.com/2020/04/10/tinyusb-esp32-s2-support-merged-and-a-live-stream-in-4-hours-about-it/)
* [IntergatedCircuits](https://github.com/IntergatedCircuits)IPoverUSB, USBDevice4Cube, freertos-mcpp, threadx-mcpp
* [CherryUSB](https://www.cnx-software.com/2022/05/23/cherryusb-lightweight-usb-device-host-stack-for-embedded-systems/)

### I3C
* [I3C FAQ](https://www.mipi.org/resources/I3C-frequently-asked-questions)

### IO-Link
* [IO-Link](https://www.io-link.com/en/)

### CAN
* [Free CANopen Stack](https://github.com/embedded-office/canopen-stack)
* [SocketCAN x Kubernetes](https://www.collabora.com/news-and-blog/news-and-events/socketcan-x-kubernetes.html)

## ARM
* [Project Cassini](https://www.arm.com/solutions/infrastructure/edge-computing/project-cassini) standards-based hardware, boot loader, embedded linux
* [Simplifying Embedded Linux with SystemReady IR](https://community.arm.com/arm-community-blogs/b/architectures-and-processors-blog/posts/simplifying-embedded-linux-with-systemready-ir)

## C/C++ programming
* [lua-c++](https://github.com/ThePhD/sol2)
* [pikascript](https://www.cnx-software.com/2022/05/18/pikascript-a-lightweight-python-implementation-that-runs-on-stm32-and-other-low-end-mcus/) PikaScript is an ultra-lightweight Python engine
* [c++ embedded](https://sii.pl/blog/tag/embedded-competency-center/) Call Stack Logger post, c++17 state machine posts
* [F Prime](https://github.com/nasa/fprime)A C++ framework that provides core capabilities such as message queues and threads
* [Evolution of functions in modern cpp](https://mariusbancila.ro/blog/2022/01/01/the-evolution-of-functions-in-modern-cpp/)
* [enum reflection](https://taylorconor.com/blog/enum-reflection/)
* [Magic enum](https://github.com/Neargye/magic_enum)
* [bestofcpp](bestofcpp.com) Directory of cpp libraries
* [qLibc](https://github.com/wolkykim/qlibc) c library of containers
* [ZBar](http://zbar.sourceforge.net/)
```
ZBar is an open source software suite for reading bar codes from various sources, such as video streams, image files and raw intensity sensors. It supports many popular symbologies (types of bar codes) including EAN-13/UPC-A, UPC-E, EAN-8, Code 128, Code 39, Interleaved 2 of 5 and QR Code.

The flexible, layered implementation facilitates bar code scanning and decoding for any application: use it stand-alone with the included GUI and command line programs, easily integrate a bar code scanning widget into your Qt, GTK+ or PyGTK GUI application, leverage one of the script or programming interfaces (Python, Perl, C++) ...all the way down to a streamlined C library suitable for embedded use.
```
* [Kompex SQLite Wrapper for C++](sqlitewrapper.kompex-online.com)
* [CBOR](https://cbor.io/)
* [Embedded Template Library](https://www.etlcpp.com/) Statically allocated containers
* [Heaptrack](https://github.com/KDE/heaptrack) heap memory profiler for Linux
* [Catch2](https://github.com/catchorg/Catch2) C++ unit testing framework
* [JSON C++](https://github.com/nlohmann/json) C++11 header only library
* [C++ and Embedded Systems](https://medium.com/@rir_87464/c-and-embedded-systems-part-1-etl-vs-stl-algorithms-3dd761dca6f9)
* [Bayarea C/C++ User](https://github.com/accuBayArea/Slides/blob/master/README.md)
* [Floating point number](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html)
* [Why would I ever use push_back instead of emplace_back?](https://stackoverflow.com/questions/10890653/why-would-i-ever-use-push-back-instead-of-emplace-back/36919571#36919571)
* [emplace_back](https://stackoverflow.com/questions/4303513/push-back-vs-emplace-back)
* [C++ Core Guidlines](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md)
* [Guidelines Support Library](https://github.com/microsoft/GSL) 
* [More C++ Idioms](https://en.wikibooks.org/wiki/More_C%2B%2B_Idioms)
* [Nonius](https://nonius.io) c++ header only micro-benchmarking framework
* [An Improved Thread with C++20](http://modernescpp.com/index.php/an-improved-thread-with-c-20)
* [c++17 c++20 thread](http://www.modernescpp.com/index.php/category/multithreading-c-17-and-c-20)
* [c++11 thread](https://eli.thegreenplace.net/2016/the-promises-and-challenges-of-stdasync-task-based-parallelism-in-c11/)
* [link](https://randomascii.wordpress.com/2020/11/29/arm-and-lock-free-programming/#more-3634) ARM and Lock-Free Programming. 
<details>
<summary> C++ code </summary>

```
    // Producer thread:
    Data_t g_data1, g_data2, g_data3;
    std::atomic<bool> g_flag

    g_data1 = calc1();
    g_data2 = calc2();
    g_data3 = calc3();
    g_flag.store(true, std::memory_order_release);

    // Consumer thread:
    if (g_flag.load(std::memory_order_acquire)) {
      DoSomething(g_data1, g_data1, g_data2, g_data3);
```

</details>

* [Protobuf enum as string](https://stackoverflow.com/questions/32161409/how-to-get-protobuf-enum-as-string)
* My own c++ example code showing the result of troubleshooting class member definition of a template class and using std::move() to pass functor into std::thread(). 
<details>
<summary> C++ code </summary>

Execute online with [Coliru](https://coliru.stacked-crooked.com/)

```
#include <iostream>
#include <utility>
#include <thread>
#include <chrono>
#include <memory>
#include <syncstream>

// TODO: Reference additional headers your program requires here.

/*
Example 1: If a functor has data member of the type std::unique_ptr, then
            passing functor object to std::thread() REQUIRES
            either      std::move(functor object) in order to invoke the default move constructor
            or          define your copy constructor explicitly
*/
struct Vec3
{
    int x, y, z;
 
    // following constructor is no longer needed since C++20
    Vec3(int x = 0, int y = 0, int z = 0) noexcept : x(x), y(y), z(z) { }
 
    friend std::ostream& operator<<(std::ostream& os, const Vec3& v) {
        return os << "{ x=" << v.x << ", y=" << v.y << ", z=" << v.z << " }";
    }
};

class foo
{
public:
    foo() { std::cout << "foo()" << " count: " << ++count << " n: " << n << '\n'; };
#if 1
    // This functor class does not have a unique_ptr as a data member.
    // We can pass it into thread by using:
    //      std::thread(foo)
    // without writing our custom copy constructor. Default copy constructor works.
    // You can change the #if to zero to try that.
    foo(const foo& org) : n(org.n) { std::cout << "foo(const foo&)" << " count: " << ++count << " n: " << n << '\n'; };
    foo(foo&& org) : n(std::exchange(org.n, 0)) { std::cout << "foo(foo&&)" << " count: " << count << " n: " << n << '\n'; };
#else
    foo(const foo&) = default;
    foo(foo&&) = default;
#endif    
    
    void operator()()
    {
        std::osyncstream synced_out(std::cout);
        v1_ = Vec3{3,4,5};
        for (int i = 0; i < 5; ++i) {
            synced_out << "Thread foo executing\n";
            ++n;
            std::this_thread::sleep_for(std::chrono::milliseconds(10));
        }
        synced_out << "Vec3{3,4,5}: " << v1_ << " n: " << n << '\n';        
    }
    
    int n = 10;
    static int count;
    
private:
    Vec3 v1_;
    
};


 
class baz
{
public:
    baz() {std::cout << "baz()" << " count: " << ++count << " n: " << n << '\n'; };
#if 1
    // This functor class has a unique_ptr as a data member.
    // We can pass it into thread by:
    //      std::thread(std::move(baz))
    // Default move constructor works.
    //
    // Or write and a custom copy constructor that copy everything except the unique_ptr.
    // Then we can continue to use the syntax
    //      std::thread(baz)
    baz(const baz& org) : n(org.n) { std::cout << "baz(const baz&)" << " count: " << ++count << " n: " << n << '\n'; };
    baz(baz&& org) : n(std::exchange(org.n, 0)), v2_(std::move(org.v2_)) { std::cout << "baz(baz&&)" << " count: " << count << " n: " << n << '\n'; };
#else
    baz(const baz&) = default;
    baz(baz&&) = default;
#endif    
    
    void operator()()
    {
        std::osyncstream synced_out(std::cout);
        v2_ = std::make_unique<Vec3>(0,1,2);
        for (int i = 0; i < 5; ++i) {
            synced_out << "Thread baz executing\n";
            ++n;
            std::this_thread::sleep_for(std::chrono::milliseconds(10));
        }
        synced_out << "make_unique<Vec3>(0,1,2): " << *v2_ << " n: " << n << '\n';        
    }
    
    int n = 20;
    static int count;
    
private:
    std::unique_ptr<Vec3> v2_ = nullptr;
    
};

int foo::count = 0;
int baz::count = 0;

/*
Please read main() to understand the point made by example 1. Try uncommenting thread 4 code.
*/


/*
Example 2: Class data member of a template class can only be defined with an initializer.
            Without an initializer, that statement is only a declaration statement.
*/

namespace grpc {
class Channel {
public:
    Channel(const std::string& target) { std::clog << "Channel to " + target + " | class data member, implicit_init_ptr: " << implicit_init_ptr << '\n'; };
private:
    static int* implicit_init_ptr;
};

int global_integer = 42;

#if 1
// Non-template class can define class data member by implicit initialization
int* Channel::implicit_init_ptr;
#else
// Non-template class can also define class data member with explicit initialization
int* Channel::implicit_init_ptr = &global_integer;
#endif

std::shared_ptr<Channel> CreateChannel(const std::string& target) {
    return std::make_shared<Channel>(target);
};

} // namespace grpc

namespace ws {
    class Op {
    public:
        Op() { std::clog << "Op()\n"; };
    };

    class Api {
    public:
        Api() { std::clog << "Api()\n"; };
    };
} // namespace ws

template <typename T>
class WebServiceGrpcClient {
public:
    static void ini_channel(const std::string& host) {
		WebServiceGrpcClient<T>::channel_ =
			::grpc::CreateChannel(host);
    };

private:
    // All stubs (threads) share a single channel to hwmond.
    static std::shared_ptr<::grpc::Channel> channel_;
};

#if 0
// Template class can NOT define class data member by implicit initialization. These lines will be treated as declarations. Compilation will fail.
//
// main.cpp:(.text.startup+0x5b): undefined reference to `WebServiceGrpcClient<ws::Op>::channel_'
// main.cpp:(.text.startup+0x159): undefined reference to `WebServiceGrpcClient<ws::Api>::channel_'
//
template <>
std::shared_ptr<::grpc::Channel> WebServiceGrpcClient<::ws::Op>::channel_;
template <>
std::shared_ptr<::grpc::Channel> WebServiceGrpcClient<::ws::Api>::channel_;
#else
// Template class MUST define class data member with explicit initialization. These lines can compile and run
template <>
std::shared_ptr<::grpc::Channel> WebServiceGrpcClient<::ws::Op>::channel_ = nullptr;
template <>
std::shared_ptr<::grpc::Channel> WebServiceGrpcClient<::ws::Api>::channel_ = nullptr;

#endif

/*
End of example 2
*/

int main()
{
	WebServiceGrpcClient<::ws::Op>::ini_channel("op.web.service.com");
	WebServiceGrpcClient<::ws::Api>::ini_channel("api.web.service.api");

    int n = 0;
    foo f;
    baz b1;
    baz b2;
    
    f.n = 100;
    b1.n = 30;
    b2.n = 40;
    
    std::thread t1(std::move(f)); //  Default move constructor does not destory f.n. Our custom move constructor use std::exchange() and destory f.n after move.
    std::thread t2(f); //  Use f after std::move() is bad! Doing this just to observe the behavioral difference between the default and our custom  move constructor
    std::thread t3(std::move(b1)); //  //  Default move constructor does not destory b1.n. Our custom move constructor use std::exchange() and destory b1.n after move.
    std::thread t4(b2); // Compilation error when using the default copy constructor. Unique pointer has no copy constructor. Our custom copy constructor deliberately skips the unique pointer and that make this line work again.
    t1.join();
    t2.join();
    t3.join();
    t4.join();
    
    std::cout << "Final value of n is " << n << '\n';
    std::cout << "Final value of f.n (foo::n) is " << f.n << '\n';      //  Use after std::move() is bad! Doing this for educational purpose.
    std::cout << "Final value of b1.n (baz::n) is " << b1.n << '\n';      //  Use after std::move() is bad! Doing this for educational purpose.
    std::cout << "Final value of b2.n (baz::n) is " << b2.n << '\n';

  return 0;
}
```

</details>

## Online C++ compiler
* [Coliru](https://coliru.stacked-crooked.com/)
* [Compiler Explorer](https://github.com/compiler-explorer/compiler-explorer)
* [C++ Insights](https://github.com/andreasfertig/cppinsights)

## C++ IDE
* [Cevelop](https://www.cevelop.com/)

## CMake
* [CPM.cmake](https://github.com/cpm-cmake/CPM.cmake) Setup-free CMake dependency management
* [ModernCppStarter](https://github.com/TheLartians/ModernCppStarter)  A boilerplate template to start new modern C++ project.

## Container
* [Alternatives to Docker](https://blog.logrocket.com/top-docker-alternatives-2022/) Podman, Buildah, ...

## Golang links
* [Learning Go by examples](https://dev.to/aurelievache/learning-go-by-examples-part-6-create-a-grpc-app-in-go-2ja3) Create a gRPC app in Go
* [TinyGo](https://github.com/tinygo-org)
* [TinyGo examples](https://gitlab.com/TitiMoby/tinygo-examples)

## Rust links
* [MS Beginner's Series to Rust. Video and Github](https://www.i-programmer.info/news/150-training-a-education/15574-take-the-beginners-series-to-rust.html)
* [lilos: minimum async RTOS in Rust](https://github.com/cbiffle/lilos)
* [Run rust firmware on cortex-m](https://github.com/knurling-rs)
* [Tock OS](https://www.tockos.org)
* [Visual Embedded Rust Programming with Visual Studio Code](https://blog.usejournal.com/visual-embedded-rust-programming-with-visual-studio-code-1bc1262e398c)
* [Embedded Rust Book](https://rust-embedded.github.io/book/intro/index.html)
* [Using C Libraries in Rust](https://medium.com/dwelo-r-d/using-c-libraries-in-rust-13961948c72a)
* [Paper about Rust applications for Zephyr](https://ntnuopen.ntnu.no/ntnu-xmlui/bitstream/handle/11250/2625662/no.ntnu:inspera:2508114.pdf?sequence=1)
* [Rust on Zephyr RTOS module](https://github.com/tylerwhall/zephyr-rust)
* [Simple github project showing a Rust app runing on Zephyr](https://github.com/tomoyuki-nakabayashi/zephyr-rust-integration)
* [ITM](https://blog.japaric.io/itm/) Using ITM in Rust
* [Rux](https://github.com/sorpaas/rux) Rux is a hobbyist microkernel written in Rust, featuring a capability-based system similar to seL4.
* [Redox](https://www.redox-os.org/docs/) Redox is a Unix-like Operating System written in Rust
* [Learning resources](https://ferrous-systems.com/blog/omg-wtf-rs-resources-to-help-you-get-started-with-rust/)
* [Rust http clients](https://blog.logrocket.com/the-state-of-rust-http-clients/)
* [Blog post](http://dtrace.org/blogs/bmc/2020/10/11/rust-after-the-honeymoon/) Seem to emphasize on embedded use of rust.
* [Support new STM32](https://jitter.company/blog/2020/11/23/bootstrapping-support-for-the-stm32wle-with-the-embedded-rust-ecosystem/) Bootstrapping support for the STM32WLE with the Embedded Rust ecosystem
* [CXX](https://cxx.rs/index.html) This library provides a safe mechanism for calling C++ code from Rust and Rust code from C++
* [CXX-Qt](https://www.kdab.com/cxx-qt/)
* [Hubris](https://hubris.oxide.computer/reference) Hubris is a small operating system intended for deeply-embedded computer systems.
* [Bytehound github](https://github.com/koute/bytehound) Bytehound, which is a memory profiler written in Rust

## Python links
* [Python 3 standard library](https://pymotw.com/3/)
* [cmd](https://pymotw.com/2/cmd/) Create line-oriented command processors
* [prompt_toolkit](https://python-prompt-toolkit.readthedocs.io/en/master/pages/gallery.html) prompt_toolkit is a library for building powerful interactive command line and terminal applications
* [Modern Python Developer's Toolkit](https://pycon.switowski.com/99-summary/)
* [pipx and visidata](https://www.visidata.org/install/)
```
$python3 -m pip install --user pipx
Collecting pipx
  Using cached https://files.pythonhosted.org/packages/f6/7c/db71a08fe11bf509bd9fa3b6d89066dc5e8d0623f9280c7c235b4e012103/pipx-0.16.1.0-py3-none-any.whl
Will not install to the user site because it will lack sys.path precedence to colorama in /opt/python3.6c/lib/python3.6/site-packages

$ python3 -m pip install --user --no-deps pipx 
Collecting pipx
  Using cached https://files.pythonhosted.org/packages/f6/7c/db71a08fe11bf509bd9fa3b6d89066dc5e8d0623f9280c7c235b4e012103/pipx-0.16.1.0-py3-none-any.whl
Installing collected packages: pipx
Successfully installed pipx-0.16.1.0
```
* [microservices with grpc](https://realpython.com/python-microservices-grpc/)
* [Example of pybind11](https://yyc.solvcon.net/writing/2018/python_in_cpp/)
* [Example of Boost.Pythoon](https://sixty-north.com/blog/how-to-write-boost-python-type-converters.html)
* [Kplugs](http://kplugs.org/) KPlugs is a Linux kernel module which provides an interface for dynamically executing scripts inside the Linux kernel
* [Using Python in the Linux Kernel](https://www.meetup.com/Silicon-Valley-Linux-Technology/events/274968704/?rv=co2&_xtd=gatlbWFpbF9jbGlja9oAJGZiYTFkMTNmLWM1YjktNDNkYS04Njc4LWQ0NjkxYmZiMTViMw&utm_campaign=rsvp-confirmation-social&utm_medium=email&utm_source=join_rsvp_info) Meetup. Compile micropython to run as linux module
* [link](https://gist.github.com/Jongy/ecf46708fb4f398d7c3089d817d70c70) Ternminal history of the previous link
* [code tracer](https://opensource.com/article/20/11/python-code-viztracer)
* [treelib](https://treelib.readthedocs.io/en/latest/#examples)
* [treelib to graphviz](https://stackoverflow.com/questions/40118113/how-to-convert-json-data-into-a-tree-image)
* [plotly](https://plotly.com/python/)
* [monkeyhex](https://github.com/rhelmot/monkeyhex)
* [jupyter](https://opensource.com/article/20/11/surprising-jupyter) Use jupyter to make web app, game
* [Python in a container](https://code.visualstudio.com/docs/containers/quickstart-python)
* [MS Learn](https://docs.microsoft.com/en-us/learn/paths/introduction-python-space-exploration-nasa/) MS web-based learning. This one is NASA related python learning module.
* [link](https://realpython.com/podcasts/rpp/28/) Using Pylance to Write Better Python Inside of Visual Studio Code
* [Data Science in Visual Studio Code](https://code.visualstudio.com/docs/python/data-science-tutorial)
* [Pygame ebook](https://opensource.com/article/20/10/learn-python-ebook) Learn Python by creating a video game
* [Numba](https://numba.pydata.org/) Python JIT and parallelize
* [fastcore library](https://www.kdnuggets.com/2020/10/fastcore-underrated-python-library.html) Python fastcore library
* [link](https://www.infoworld.com/article/3586120/8-great-little-python-web-frameworks.html) Python web frameworks
* [Python Exception Class Hierarchy](https://airbrake.io/blog/python-exception-handling/class-hierarchy)
* [Python Package](https://py-pkgs.org/) Guide to use Cookiecutter & Poetry to Create a Python Package
* [Project template](https://github.com/NSLS-II/scientific-python-cookiecutter) scientific python project template
* [Package Python Projects the Proper Way with Poetry](https://hackersandslackers.com/python-poetry-package-manager/) shows how to use Poetry with an example and some explanations.
* [Poetry](https://python-poetry.org/)  is a tool for dependency management and packaging in Python. It allows you to declare the libraries your project depends on and it will manage (install/update) them for you.
* [Configuring Python Projects with INI, TOML, YAML, and ENV files](https://hackersandslackers.com/simplify-your-python-projects-configuration/)
```
pip install pyyaml

import yaml
try:
    with open (path_to_yaml, 'r') as file:
    config = yaml.safe_load(file)
except Exception as e:
    print('Error reading the config file')
```
* [Read modify write JSON in Python](https://stackoverflow.com/questions/13949637/how-to-update-json-file-with-python)
* [The Pandas DataFrame – loading, editing, and viewing data in Python](https://www.shanelynn.ie/using-pandas-dataframe-creating-editing-viewing-data-in-python/)
* [Creating Pandas DataFrames from Lists and Dictionaries ](https://pbpython.com/pandas-list-dict.html)
* [Import csv file into Pandas data frame](https://stackoverflow.com/questions/32400867/pandas-read-csv-from-url/41880513#41880513)
* [Export Pandas DataFrame to a CSV File](https://datatofish.com/export-dataframe-to-csv/)
* [Filter pandas DataFrame by substring critera](https://stackoverflow.com/questions/11350770/filter-pandas-dataframe-by-substring-critera)
* [Example for query/filter Pandas data frame](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.query.html?highlight=query)
* [Another example for query/filter Pandas data frame](https://www.listendata.com/2019/07/how-to-filter-pandas-dataframe.html)
* [pandastable example](https://blog.furas.pl/python-tkinter-pandastable-examples-gb.html)
* [pandastable doc](https://pandastable.readthedocs.io/en/latest/description.html) for python/tkinter GUI developers who want to include a table in their application that can store and process large amounts of data
* [Get parent dir from pathlib.path](https://stackoverflow.com/questions/35490148/how-to-get-folder-name-in-which-given-file-resides-from-pathlib-path)


## python snippets
One line functions for pdb to save object as a text file using pretty print
```
def py_pp(o, fname, hdg): from pprint import pprint; outfile = open(fname+'.txt', 'w'); pprint(hdg, stream=outfile); pprint(o, stream=outfile); outfile.close()

def py_pp_vars(o, fname, hdg): from pprint import pprint; outfile = open(fname+'.txt', 'w'); pprint(hdg, stream=outfile); pprint(vars(o), stream=outfile); outfile.close()
```
pdb can accept multiline command. Use `interact` to enter a shell context. You can continue to access the variables you want to examine. In this example, I can print a `desc_list`, which contains objects of type `fields`. I print the name of the `field` object and then the content of the `field` object.
```
interact  
from pprint import pprint  
for rd in desc_list:
  print ('---')	
  for f in rd.fields:
    print (f.name)
    print ('---')	
    pprint (vars(f))
```

## bash shell snippets
### run command 10 times 
```
for i in {1..10}; do commandNameHere; done
```
### Mem and cpu usage of node
```
ps -C node -o pid,rss,pcpu,comm
```
### Mem usage of users on the system
```
ps hax -o rss,user | awk '{a[$2]+=$1;}END{for(i in a)print i" "int(a[i]/1024+0.5);}' | sort -rnk2
```
* [link](https://opensource.com/article/19/10/programming-bash-logical-operators-shell-expansions) logical op and shell expansion
* [link](https://saveriomiroddi.github.io/Shell-scripting-adventures-introduction/) Shell scripting. awk perl array whiptail
* [link](https://github.com/pageauc/FileBrowser) File browser using bash and whiptail
* [link](https://github.com/l3laze/sind) Pure bash script for user to build a menu for user to select
* [link](https://stackoverflow.com/questions/19482123/extract-part-of-a-string-using-bash-cut-split) Bash cut part of a string
* [link](https://askubuntu.com/questions/662190/write-the-output-of-multiple-sequential-commands-to-a-text-file#:~:text=You%20can%20use%20the%20command%20grouping%20%7B%7D%20feature,run%20the%20commands%20in%20a%20subshell%20%28%29%20%3A) Command grouping with `{cmd1; cmd2 ; cmd3} > single_output.txt` or launch subshell with `(cmd1; cmd2 ; cmd3) > single_output.txt`

## gRPC links
* [gRPC-web](https://torq.io/blog/grpc-web-using-grpc-in-your-front-end-application/) A JavaScript implementation of gRPC for browser clients.
* [Envoy](https://www.cncf.io/projects/envoy/) Cloud-native high-performance edge/middle/service proxy
* [Learning Go by examples gRPC](https://dev.to/aurelievache/learning-go-by-examples-part-6-create-a-grpc-app-in-go-2ja3) Create a gRPC app in Go
* [microservices with grpc](https://realpython.com/python-microservices-grpc/)


## Linux links
* [rsyslog](https://www.tecmint.com/install-rsyslog-centralized-logging-in-centos-ubuntu/) Setup remote syslog
* [rsyslog](https://www.thegeekdiary.com/configuring-remote-logging-using-rsyslog-in-centos-rhel/) More examples setting rsyslog
* [rsyslog](https://www.keycdn.com/support/configure-syslog-server) More examples setting rsyslog. Syntax seems to be newer.
* [Evolution](https://rc.partners.org/kb/article/2702) Set up Evolution to work with MS Office365 account
* [LXD](https://linuxcontainers.org/lxd/introduction/) container manager
* [Linux homebrew](https://www.varstack.com/2015/06/26/Linuxbrew/) homebrew for linux. Install package for single user without sudo. If your linux system does not have ruby pre-installed. Then use rvm to installl ruby for single user.If your system is old, do not `brew update`. I could get trufflerruby and linuxbrew running on an old pc with fedora 25. I attempted `brew update` then the newer brew code wants to access ruby in (/usr/bin:/bin:/usr/sbin:/sbin). That defeats my goal of single user install without sudo. At least I have tried. Oh well.
* [RVM](https://rvm.io/rvm/install) This shows how to install rvm. Basically:
```
command curl -sSL https://rvm.io/pkuczynski.asc | gpg2 --import -
command curl -sSL https://rvm.io/mpapis.asc | gpg2 --import -
curl -sSL https://get.rvm.io | bash -s -- --version latest
source ~/.rvm/scripts/rvm
rvm list known

# My test pc has an old fedora. It does not have pre-built binaries for ruby 2
rvm install ruby-2.3
Searching for binary rubies, this might take some time.
No binary rubies available for: fedora/25/x86_64/ruby-2.3.8.
Continuing with compilation. Please read 'rvm help mount' to get more information on binary rubies.
Checking requirements for fedora.
Installing requirements for fedora.
Installing required packages: libyaml-devel..josephc password required for 'dnf install -y libyaml-devel': 

#I have to use truffleruby
rvm install truffleruby
Checking requirements for fedora.
Requirements installation successful.
```
Ran into this error when testing PyIDM, a tk and python app:
```
X Error of failed request:  BadLength (poly request too large or internal Xlib length error)
  Major opcode of failed request:  139 (RENDER)
  Minor opcode of failed request:  20 (RenderAddGlyphs)
  Serial number of failed request:  3026
  Current serial number in output stream:  3058
```
Ended up fixing the error by installing font to ubuntu 18.04 and 20.04
```
sudo apt install fonts-symbola
```
I had installed quite a number of prerequisites before PyIDM could run. This is my installation steps:
```
git clone https://github.com/pyIDM/PyIDM.git
sudo apt install ffmpeg fonts-symbola libcurl4-openssl-dev libssl-dev python3-pip python3-pil python3-pil.imagetk python3-tk 
python3 setup.py install --user
python3 -m pyidm
```
* [sshfs busy](https://superuser.com/questions/207269/sshfs-device-is-busy) sshfs mounted dir is busy. cannot umount.
* [LTTng, Mini Core Dump, Common Trace Format](https://diamon.org)
* [Lynis](https://opensource.com/article/20/5/linux-security-lynis) security auditing tool
* [graudit](https://opensource.com/article/20/8/static-code-security-analysis) application source code static analysis for security problem
* [Radare2](https://opensource.com/article/21/1/linux-radare2) binary analysis tool for linux executables.
* [Start using systemd as a troubleshooting tool](https://opensource.com/article/20/5/systemd-troubleshooting-tool)
* [Peek](https://github.com/phw/peek) is a linux tool that creates silent screencasts of an area of the screen for creating GIF animations or silent WebM or MP4 videos.
* [asciinema](https://asciinema.org) capture text console and upload the text-based screencast to that website.
* [vi](http://www.usenix.org.uk/content/vim.html)
* [byobu](https://simonfredsted.com/1588)
* [tmux](https://devhints.io/tmux)
* [screen](http://www.usenix.org.uk/content/screen.html)
* [link](https://unix.stackexchange.com/questions/526275/start-python-script-in-byobu-session-at-startup) Start python script in byobu session at startup
* [shell history aggregation and search with loki & fsf](https://opensource.com/article/20/10/shell-history-loki-fzf)
* [fzf-git](https://junegunn.kr/2016/07/fzf-git/) integrate git and fzf
* [bat](https://github.com/sharkdp/bat) replace cat. Has syntax highlight for markdown, source code; git aware; paginate when too large to fit screen
* [fd](https://github.com/sharkdp/fd) replace find.
* [ripgrep](https://github.com/BurntSushi/ripgrep) replace grep.
* [highlight](http://www.andre-simon.de/doku/highlight/en/highlight.php) Convert source code to html
* [Environment modules](https://modules.readthedocs.io/en/latest/FAQ.html)

## RTOS links
* [µOS++](http://micro-os-plus.github.io/)
* [secure usb rtos](https://wookey-project.github.io/index.html)

## Micropython links
* [project](https://github.com/micropython)
* [stm32 port](https://github.com/micropython/micropython/tree/master/ports/stm32)
* [zephyr port](https://github.com/micropython/micropython/tree/master/ports/zephyr)
* [doc](http://docs.micropython.org/en/latest/index.html)
* [forum](https://forum.micropython.org/)


## STM32 links
* [Docker image. Cmake STM32 project](https://github.com/mariobarbareschi/stm32-compiler-docker)
* [Cmake STM32 project](https://github.com/ObKo/stm32-cmake)
* [STM32 Build server](https://blog.jumper.io/stm32-build-server/)
* [Build and Test environment based on ubuntu 14.04](https://github.com/istarc/stm32)
* [Step-through debugging with no debugger on Cortex-M](https://interrupt.memfault.com/blog/cortex-m-debug-monitor)
* [STM32F4 – In-circuit Debugging Revisited](https://istarc.wordpress.com/2014/11/03/stm32f4-in-circuit-debugging-revisited/)
* [STM32F4 – Deploy FreeRTOS Embedded OS in under 10 seconds](https://istarc.wordpress.com/2014/07/10/stm32f4-deploy-freertos-in-under-10-seconds/)
* [STM32F4 – Template Project with Generic Makefile](https://istarc.wordpress.com/2014/07/02/stm32f4-template-project-with-generic-makefile/)
* [STM32F4 – mbed Your Code: Zero Switching Costs When Changing ARM Platforms](https://istarc.wordpress.com/2014/07/28/stm32f4-mbed-your-code/)
* [Shell script to generate STM32 project for mbed-RTOS FreeRTOS and SafeRTOS](https://istarc.wordpress.com/2014/08/04/stm32f4-behold-the-project-wizard/)
* [STM32F4 – Object-oriented Programming with Embedded Systems](https://istarc.wordpress.com/2014/07/18/stm32f4-oop-with-embedded-systems/)
* [SWO and ITM debugging/profiling/lofging](https://interrupt.memfault.com/blog/profiling-firmware-on-cortex-m)
* [Orbuculum](https://github.com/orbcode/orbuculum) is a set of tools for decoding and presenting output flows from the Debug pins of a CORTEX-M CPU. This [link](https://stackoverflow.com/questions/50075076/show-cortex-m4-swo-log-with-openocd) to stackoverflow shows how to use gdb openocd and orbuculum.
* [Custom class for STM32 USB device library](https://higaski.at/custom-class-for-stm32-usb-device-library/) walk through how to implement non standard USB device with STM32 LL API functions.
* [STM32 Greybus](https://github.com/BayLibre/stm32-greybus)
* [Blink an LED using Linux, Zephyr & Greybus via Bluetooth](https://gist.github.com/cfriedt/f2026ed38025b30c67103088e14198d6)
* This [project](https://www.instructables.com/id/Mini-Oscilloscope/) builds an oscilloscope with STM32F030F4 and ST7735 TFT display
* This [answer](https://electronics.stackexchange.com/questions/313306/implementing-repeated-start-on-an-stm32-f0-i2c-slave) points out STM32 L4 library example code for using i2c repeated start via HAL API
* [st-link](https://github.com/stlink-org/stlink) Open source version of the STMicroelectronics STLINK Tools
* [stlink-trace](https://github.com/obe1line/stlink-trace) c program that uses libusb to connect to stlink-v2 debugger and access ITM trace port.
* [SWO-Parser](https://github.com/robertlong13/SWO-Parser) Python3 script that talks to OpenOCD to get ITM trace.
* [QTrace Probe](https://www.pdqlogic.com/) Low cost ETM probe. Client app runs on Windows.
* [unbrick jlink probe](ttps://hackaday.com/2020/12/30/unbricking-a-segger-j-link-v9-debug-probe/)
* [DirtyJTAG](https://github.com/jeanthom/DirtyJTAG)
* [DirtyJTAG](https://www.cnx-software.com/2018/04/05/dirtyjtag-firmware-convert-2-stm32-bluepill-boards-or-st-link-v2-clones-into-jtag-adapters/)Convert STM32 Bluepill to JTAG adapter
* [UrJTAG](https://sourceforge.net/projects/urjtag/)
* [Versaloon](https://github.com/zoobab/versaloon)JTAG Versaloon firmware for the STM32 Bluepill board
* [ThreadX](https://blog.st.com/azure-rtos/) ThreadX is now AzureRTOS
* [Visual Studio 2022 + AzureRTOS](https://devblogs.microsoft.com/cppblog/visual-studio-embedded-development/)
* [Visual Studio Code + AzureRTOS](https://devblogs.microsoft.com/cppblog/vscode-embedded-development/)
* [stm32-rs](https://github.com/stm32-rs/stm32-rs)STM32 Peripheral Access Crates
* [Unison RTOS](https://blog.st.com/unison-rtos-stm32-rowebots/) Unison RTOS

## Espressif ESP32
* [Smooth](https://github.com/PerMalmberg/Smooth)Smooth provides a set of C++ classes that makes life as a developer easier compared to working directly with ESP-IDF & FreeRTOS APIs.
* [Rust on the ESP32](https://mabez.dev/blog/posts/esp32-rust-svd-pac)
* [esp-idf-template](https://github.com/esp-rs/esp-idf-template)
* [esp-who](https://github.com/espressif/esp-who)image processing dev platform


## AI links
* [List of edge AI links](https://github.com/crespum/edge-ai)
* [AI quora post](https://www.quora.com/Why-is-artificial-intelligence-a-hype/answer/Brent-Oster?ch=15&oid=282120758&share=6f359d16&srid=RDRL&target_type=answer)
* [Practical Deep Learning for Coders](https://course.fast.ai/)
* [AICamp](https://learn.xnextcon.com/) has some free AI webinars
* [Kaggle](https://www.kaggle.com/)
* [NanoEdge AI](https://blog.st.com/nanoedge-ai-studio/)runs unsupervised learning and inferences on one MCU.
* [2020 22 tools for ML](https://www.analyticsvidhya.com/blog/2020/06/22-tools-data-science-machine-learning/)
* [2020 Sept GPU buying](https://timdettmers.com/2020/09/07/which-gpu-for-deep-learning/)
* [multi core ML in Python](https://machinelearningmastery.com/multi-core-machine-learning-in-python/)
* [BERT](https://searchengineland.com/faq-all-about-the-bert-algorithm-in-google-search-324193) BERT and Google search
* [GFPGAN](https://github.com/TencentARC/GFPGAN) Face restoration for blurry picture
* [Gradio app](https://github.com/gradio-app/gradio) Framework to wrtie in Python some web apps to demo your machine learning models

## Embedded software links
* [buildroot example](https://habr.com/en/post/500122/) Buildroot adding new package example
* [How to cross-compile for embedded with CMake like a champ](https://kubasejdak.com/how-to-cross-compile-for-embedded-with-cmake-like-a-champ)
* [Better Firmware with LLVM/Clang](https://interrupt.memfault.com/blog/arm-cortexm-with-llvm-clang)
* [LLVM Embedded Toolchain for Arm](https://github.com/ARM-software/LLVM-embedded-toolchain-for-Arm)
* [GNU Toolchain for the Cortex-A Family](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-a/downloads)

## Hardware links
* [Backblaze Hard Drive Stats Q1 2020](https://www.backblaze.com/blog/backblaze-hard-drive-stats-q1-2020/)
* [Chip Design with Deep Reinforcement Learning](https://ai.googleblog.com/2020/04/chip-design-with-deep-reinforcement.html)
* [Adaptive FPGA Placement Optimization via Reinforcement Learning](https://www.eecg.utoronto.ca/~kmurray/rl_place/mlcad2019_rlplace.pdf)
* [SystemRDL compiler](https://systemrdl-compiler.readthedocs.io/en/stable/index.html)

## Android links
* [Termux](https://wiki.termux.com/wiki/Main_Page)
* [Another Term](https://green-green-avk.github.io/AnotherTerm-docs/installing-libusb-for-nonrooted-android.html#main_content)

## iOS links
* [LibTerm](https://libterm.app/)
* [a-Shell](https://holzschu.github.io/a-Shell_iOS/)

## Graphing links
* [ZenUML](https://app.zenuml.com/) Online UML tool whose language syntax is similar to c++/java
* [Mermaid](https://mermaid-js.github.io/mermaid/#/n00b-overview) Online UML tool whose language syntax is similar to markdown
* [Simple intro to graphviz language](https://www.contentful.com/blog/2018/05/04/using-graphviz-to-visualize-structured-content-from-contentful-spaces/)
* [online graphviz 1](http://graphviz.it/#/) Good gallery
* [online graphviz 2](http://magjac.com/graphviz-visual-editor/) Export different output format
* [online graphviz 3](https://dreampuf.github.io/GraphvizOnline) Zoom in/out preview. Undo/redo edit view.
* [link](https://modeling-languages.com/text-uml-tools-complete-list/) Text to UML tools – Fastest way to create your models
* [Gaphor](https://gaphor.org/) Desktop UML graphical editor
* [link](https://www.rushis.com/plantuml-with-vscode/) PlantUML with VSCode
* [link](https://crashedmind.github.io/PlantUMLHitchhikersGuide/) PlantUML Hitchhikers Guide
* [link](https://github.community/t/support-uml-diagrams-in-markdown-with-plantuml-syntax/626/23) Support UML diagrams in markdown with plantuml syntax
* [link](https://github.com/DBuret/journal/blob/master/github-adoc-puml.adoc) Using plantuml in AsciiDoc on GitHub
* [Borwser extension](https://github.com/WillBooster/plantuml-visualizer) PlantUML Visualizer extension
* [link](https://blog.anoff.io/2018-07-31-diagrams-with-plantuml/) Use PlantUML proxy service to render UML for github page
* [link](https://stackoverflow.com/questions/32203610/how-to-integrate-uml-diagrams-into-gitlab-or-github) How to integrate UML diagrams into GitLab or GitHub
* [link](https://dsaber.com/2016/10/02/a-dramatic-tour-through-pythons-data-visualization-landscape-including-ggplot-and-altair/) A Dramatic Tour through Python’s Data Visualization Landscape (including ggplot and Altair)
* [Altair](https://altair-viz.github.io/user_guide/data.html)
* [Plotly Dash](https://dash.plotly.com/)

## Windows links
* [ETW/xperf profiling](https://randomascii.wordpress.com/2015/09/24/etw-central/)
* [Windows hdd as VM](https://opensource.com/article/21/1/virtualbox-windows-linux) Configured a VirtualBox VM to use a physical Windows drive on my Linux workstation

### WSL2 links
* [/etc/wsl.conf](https://github.com/microsoft/WSL/issues/4234) Windows path mixing with linux path caused a lot of troubles for me. Need to disable windows path inside linux. Another [link](https://devblogs.microsoft.com/commandline/automatically-configuring-wsl/) to a description of what wsl.conf contains.
* [WSL documentation](https://docs.microsoft.com/en-us/windows/wsl/) I used their tutorial to install sqlite3 and DirectML
* [Miniconda](https://docs.conda.io/en/latest/miniconda.html) The instructions for DirectML setup include setting up development environment using miniconda.
* [Connecting USB devices to WSL](https://devblogs.microsoft.com/commandline/connecting-usb-devices-to-wsl/)
* [Use Intel iGPU in WSL for OpenVINO from MS](https://devblogs.microsoft.com/commandline/oneapi-l0-openvino-and-opencl-coming-to-the-windows-subsystem-for-linux-for-intel-gpus/)
* [Use Intel iGPU in WSL for OpenVINO from Intel](https://www.intel.com/content/www/us/en/artificial-intelligence/harness-the-power-of-intel-igpu-on-your-machine.html)
* [Use yubikey from WSL](https://token2shell.com/howto/using-yubikey-from-windows-subsystem-for-linux-wsl/) I have NOT tested this method!

## Security
* [Tails](https://tails.boum.org/index.en.html) Tails is a portable operating system that protects against surveillance and censorship.
* [Flowcrypt](https://flowcrypt.com/blog/article/2016-12-10-simplest-pgp-for-gmail/) FlowCrypt is the simplest PGP encryption for Gmail
* [Keybase](https://book.keybase.io/) Keybase is a safe, secure, and private app for everything you do online.
* [OpenKeychain](https://www.openkeychain.org/)
* [Oversec](https://help.oversec.io/en/encryption-parameters/symmetric-keys/) Overlay encryption over Android apps. Symmetric keys based on passphrase
* [pass](https://www.passwordstore.org/) the standard unix password manager
* [Yubikey Guide](https://github.com/drduh/YubiKey-Guide)
* [Yubikey SSH](https://developers.yubico.com/SSH/)
* [Generate ssh key for a hadware security key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key-for-a-hardware-security-key)
* [Github Host key](https://github.blog/2021-09-01-improving-git-protocol-security-github/#how-do-i-prepare)
* [link](https://gist.github.com/artizirk/d09ce3570021b0f65469cb450bee5e29) Switch from OpenSSH ssh-agent to GnuPG as ssh-agent

## Quantum computing
* [A practical introduction to quantum computing](https://indico.cern.ch/event/970904/)

## Programmer interview 
* [Embedded Interview Topics](https://embetronicx.com/embedded-interview-topics/) Many RTOS tutorials too.
* [Programmer interview test](https://app.codility.com/programmers/)
* [Interview Handbook](https://www.techinterviewhandbook.org/)
* [Levels.fyi](https://www.levels.fyi)
* [Layoffs.fyi](https://layoffs.fyi/tracker)
* [Leetcode](https://github.com/illuz/leetcode)

## Logging library
[fmtlib](https://github.com/fmtlib/fmt/issues/843)Use fmtlib as header only library
* [Installing loguru](https://williamlfang.github.io/post/2020-03-23-c++%E6%97%A5%E5%BF%97%E6%A8%A1%E5%9D%97-loguru/#%E5%AE%89%E8%A3%85)
* [Another blog about loguru](https://www.ilikebigbits.com/2015_11_07_loguru.html)
* [fmtlog](https://www.gushiciku.cn/pl/gANF/zh-hk)
* [G3log](https://kjellkod.wordpress.com/2015/06/30/the-worlds-fastest-logger-vs-g3log/)
* [One of two Nanolog](https://github.com/Iyengar111/NanoLog)
* [Nanolog, by completely different author](https://github.com/PlatformLab/NanoLog)
* [binlog](https://github.com/morganstanley/binlog)

## C++ and other lanaguage library
* [awesomelib](https://awesomelib.com/)

## Tech book
* [Tech Book](https://notes.shichao.io/books/#books)

## Tool to read csv
* [Visidata](https://www.visidata.org) This is a ncurse type python program. It reads csv, json, ... etc and present a grid of data (a sheet). You can select rows based on some criteria and spawn a new sheet. You can define new columns using Python expression. You can [join](https://www.visidata.org/docs/join) two sheets.
* [q - Text as Data](https://harelba.github.io/q/) Run SQL directly on csv files

# Other links

## Blog
* [LESSWRONG](https://www.lesswrong.com)
* [](https://wiki.nikiv.dev)


## Financial
* Credit freeze; Opt out credit increase offer; Annual credit report [Link](https://krebsonsecurity.com/2018/09/credit-freezes-are-free-let-the-ice-age-begin/)

## Car
* [Car complaints](https://www.carcomplaints.com/)

## Math
* [Online graphing calculator and math tutorials](https://www.geogebra.org)
* [CERN quantum computing video](https://indico.cern.ch/event/970904/)

## Books
* [Download All Free Textbooks from Springer using Python](https://towardsdatascience.com/download-all-free-textbooks-from-springer-using-python-bd0b10e0ccc)

## Date / Time since 1AD, epoch, etc
* [link](https://www.epochconverter.com/seconds-days-since-y0)

## Markdown
* [Markdown table generator](https://www.tablesgenerator.com/markdown_tables)
* [Markdown syntax and tools](https://www.markdownguide.org/extended-syntax)
* [Add image to github readme](https://stackoverflow.com/questions/14494747/how-to-add-images-to-readme-md-on-github)

## Restructured Text
* [Wikipedia explanation](https://en.wikipedia.org/wiki/ReStructuredText) It says since 2016 Linux uses rst for documentation.
* [Restructured Text and Sphinx CheatSheet](https://thomas-cokelaer.info/tutorials/sphinx/rest_syntax.html)

## Asciidoc
* [Its homepage](http://asciidoc.org/) Go to the "Try AsciiDoc on the Web" section of the homepage for online tools to try (AsciiDocBox and DocGist)
* An [opinion](https://mister-gold.pro/posts/en/asciidoc-vs-markdown/) why use AsciiDoc

## Wiki comparison
* [www.wikimatrix](https://www.wikimatrix.org/)

## Build Github pages with 
* [Getting Started with MkDocs](https://www.mkdocs.org/getting-started/)

## Build Github pages with Gatsby
- [How to Deploy a GatsbyJS Blog on GitHub Pages as a User Site](https://jarednielsen.com/deploy-gatsbyjs-github-pages-user/)
- [How Gatsby Works with GitHub Pages](https://www.gatsbyjs.org/docs/how-gatsby-works-with-github-pages/)
- [Markdown Blog Starter](https://jamstackthemes.dev/theme/gatsby-markdown-blog-starter/)
- [Gatsby Pocket] (https://jamstackthemes.dev/theme/gatsby-theme-pocket/)

## Build Github pages with Jekyll
I spent an entire day trying out many themes. I ended up using [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) Other themes gave me too many problems. I had to delete my `https://github.com/joectchan/joectchan.github.io` repo to start from scratch.

**Use** [this](https://github.com/mmistakes/mm-github-pages-starter/generate) to clone mmistakes as my new `https://github.com/joectchan/joectchan.github.io` repo. Use [this](https://favicon.io/) to create a favicon.ico and save it at the root of my repo because mmistakes does NOT provide a favicon.ico.

I ignored the entire GETTING STARTED section and plunged into CUSTOMIZATION.

## Resources for building website with Jekyll
* Online md editor with preview [Dillinger](https://dillinger.io)
* Free or paid themes [Jekyll Themes](http://jekyllthemes.org)
* Free videos and pictures for building website. [Pexels](https://www.pexels.com/)
* Build browser based presentation (https://github.com/hakimel/reveal.js)
* Nice clean theme with text [Ed](https://elotroalex.github.io/ed/)
* Pictures and background video theme [Bef](http://jekyllthemes.org/themes/bef)
* Clone of Medium [Memoirs](http://jekyllthemes.org/themes/memoirs-jekyll-theme/)
* Dev oriented theme [Anon Developer](https://willianjusten.github.io/cards-jekyll-template)
* Modernized with html5 theme [Forty](https://andrewbanchich.gitlab.io/forty-jekyll-theme)
* Feature rich theme [Feeling Responsive](https://github.com/Phlow/feeling-responsive)
* Calendar based theme (http://jlord.us/sheetsee-calendar/)
* Map based theme (http://jlord.us/hack-spots/)
* [link](https://salifm.hashnode.dev/add-javascript-code-in-md-file-for-github-pages-cke4epwmf001oaks16cjggnyc) Add JavaScript code in .md file for GitHub Pages. However, I was able to embed a mermaid graph in my github page. That involved using `mermaid.min.js` and the code did NOT show. I had to explicitly add another paragraph with a code block to explicitly show the code. May be the link referred to some point in history when github page did not hide script. Saved here just for reference.
* [HTML Tags You Can Use on GitHub](https://gist.github.com/seanh/13a93686bf4c2cb16e658b3cf96807f2) `<details> <summary></summary></details>` is very useful

# Online games
* [Jitsi](https://meet.jit.si) WebRTC base video conference. Just use browser on computer. No download no account is needed. (Android and iOS needs to download mobile app, however.

* [Netgames](https://netgames.io) Love letter, Avalon, Secret Hitler, ... Just use browser on mobile phone. No download no account is needed.

* [Maque](https://maque.games) 4 player mahjong. Can either play as guest or register for a free account.

* [Free or paid boardgames online](https://en.boardgamearena.com/account)

* [Paid Dominion cardgame online](https://dominion.games/)

* [List](https://docs.google.com/document/d/10iOD7Wy_YU4NmkPU7ZH7YTrq11qJAANjZZ0PAotKhR8/preview?fbclid=IwAR3pXjb9pVr5m5DltV4JUvLHnIiWuKhhgHp18-xe0TdlXTdR3fda8ZTLeBE) of online games

