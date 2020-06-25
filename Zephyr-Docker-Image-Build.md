# Summary
I use zephy-build docker image to build zephyr 2.3.0 source code.

# Steps
* Fork Zephyr upstream 

* git clone my fork to local drive. ~/ws/github/joectchan/zephyr
```
cd ~/ws/github/joectchan

git clone git@github.com:joectchan/zephyr.git

cd zephyr

git checkout -b joectchan/master-2020-06-25

~/ws/github/joectchan/zephyr$ ls
arch            CODE_OF_CONDUCT.md  drivers  Kconfig.zephyr  Makefile    samples  subsys        west.yml
boards          CODEOWNERS          dts      kernel          misc        scripts  tests         zephyr-env.cmd
cmake           CONTRIBUTING.rst    include  lib             modules     share    VERSION       zephyr-env.sh
CMakeLists.txt  doc                 Kconfig  LICENSE         README.rst  soc      version.h.in
```

* Install docker per [link](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository) and [link](https://docs.docker.com/engine/install/linux-postinstall/)

* Test I can run docker image as myself, instead of sudo.
```
docker run hello-world

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

* Pull pre-built zephyr-build docker image. Or build your docker image with instructions on github page [here](https://github.com/zephyrproject-rtos/docker-image). Map the location of my local copy of the zephyr code to /workdit in the docker image.
```
docker run -ti -v ~/ws/github/joectchan/zephyr:/workdir docker.io/zephyrprojectrtos/zephyr-build:latest

Unable to find image 'zephyrprojectrtos/zephyr-build:latest' locally
latest: Pulling from zephyrprojectrtos/zephyr-build
```
It takes a long time, but eventually:
```
ce4d121d51fd: Pull complete 
1fb0d7f6988a: Pull complete 
Digest: sha256:21db381769d9bb942075275ac149a29d626bda10421b6da9cfdd4e9a70b7e7be
Status: Downloaded newer image for zephyrprojectrtos/zephyr-build:latest
Openbox-Message: Unable to find a valid menu file "/var/lib/openbox/debian-menu.xml"
user@2a2f4095b2a2:/workdir$ 
The VNC desktop is:      2a2f4095b2a2:0
PORT=5900

user@2a2f4095b2a2:/workdir$ ls
arch            CODE_OF_CONDUCT.md  drivers  Kconfig.zephyr  Makefile    samples  subsys        west.yml
boards          CODEOWNERS          dts      kernel          misc        scripts  tests         zephyr-env.cmd
cmake           CONTRIBUTING.rst    include  lib             modules     share    VERSION       zephyr-env.sh
CMakeLists.txt  doc                 Kconfig  LICENSE         README.rst  soc      version.h.in
user@2a2f4095b2a2:/workdir$
```
Note that it is now running inside the docker image and able to see the contents of ~/ws/github/joectchan/zephyr as in /workdir

* Build sample application hello world
```
cd samples/hello_world
mkdir build
cd build
cmake -DBOARD=qemu_x86 ..
make run
```

Take a short time to compile. The result is:
```
Scanning dependencies of target zephyr_final
[ 97%] Building C object zephyr/CMakeFiles/zephyr_final.dir/misc/empty_file.c.obj
[ 98%] Linking C executable zephyr.elf
Generating files from zephyr.elf for board: qemu_x86
[ 98%] Built target zephyr_final
Scanning dependencies of target run
[100%] 
To exit from QEMU enter: 'CTRL+a, x'
[QEMU] CPU: qemu32,+nx,+pae
SeaBIOS (version rel-1.12.1-0-ga5cab58-dirty-20200214_052440-f7294c49af13-zephyr
)
Booting from ROM..Optimal CONFIG_X86_MMU_PAGE_POOL_PAGES 6
*** Booting Zephyr OS build zephyr-v2.3.0-602-gf42cddf0830c  ***
Hello World! qemu_x86

```

* Exit QEMU with ctrl-a, x and exit docker image by exit
```
QEMU: Terminated
[100%] Built target run

exit
```

* Start docker image and map vnc port 5900 to host port 5900. This let us use vnc client on the host to connect to the zephyr display running inside the docker image.
```
docker run -ti -p 5900:5900 -v ~/ws/github/joectchan/zephyr:/workdir docker.io/zephyrprojectrtos/zephyr-build:latest
```

* Build display sample applciation for native POSIX board
```
cd /workdir/samples/display/cfb
mkdir build
cd build
cmake -DBOARD=native_posix -GNinja ..
ninja run
```

Take a short time to compile. The result is:
```
[64/65] cd /workdir/samples/display/cfb/build && /workdir/samples/display/cfb/build/zephyr/zephyr.exe
*** Booting Zephyr OS build zephyr-v2.3.0-359-g8e4faab30a50  ***
initialized DISPLAY
[00:00:00.000,000] <dbg> cfb.cfb_framebuffer_init: number of fonts 3
font width 10, font height 16
font width 15, font height 24
font width 20, font height 32
x_res 250, y_res 120, ppt 8, rows 15, cols 250
```

* Use a VNC client on your host can connect to localhost:5900. I use Remmina as my VNC client. Search for "password" on github page [here](https://github.com/zephyrproject-rtos/docker-image) to find the default VNC password.

* After watching zephyr display applciation shows falling text string via VNC, `ctrl-c` in the docker image to stop zephyr app. I could use `exit` to end the docker image and the VNC session.


* In my first attempt, I proceeded to build a binary for my STM disco_l475_iot1 test board. I did not exit my docker.

* Go back to samples/hello_world. Create another dir to build binary for my disco_l475_iot1 in this new dir.
```
cd /workdir/samples/hello_world
mkdir build_disco_l475_iot1               
cd build_disco_l475_iot1
cmake -DBOARD=disco_l475_iot1 ..

user@dcfcf0b032c0:/workdir/samples/hello_world/build_disco_l475_iot1$ cmake -DBOARD=disco_l475_iot1 ..
Including boilerplate (Zephyr base): /workdir/cmake/app/boilerplate.cmake
-- Application: /workdir/samples/hello_world
-- Zephyr version: 2.3.99 (/workdir)
-- Found Python3: /usr/bin/python3.6 (found suitable exact version "3.6.9") found components: Interpreter 
-- Board: disco_l475_iot1
-- Found toolchain: zephyr (/opt/toolchains/zephyr-sdk-0.11.2)
-- Found west: /usr/local/bin/west (found suitable version "0.7.2", minimum required is "0.7.1")
FATAL ERROR: no west workspace found from "/workdir"; "west topdir" requires one.
Things to try:
  - Change directory to somewhere inside a west workspace and retry.
  - Set ZEPHYR_BASE to a zephyr repository path in a west workspace.
  - Run "west init" to set up a workspace here.
  - Run "west init -h" for additional information.

-- Found dtc: /opt/toolchains/zephyr-sdk-0.11.2/sysroots/x86_64-pokysdk-linux/usr/bin/dtc (found suitable version "1.5.0
", minimum required is "1.4.6")
-- Found BOARD.dts: /workdir/boards/arm/disco_l475_iot1/disco_l475_iot1.dts
-- Generated zephyr.dts: /workdir/samples/hello_world/build_disco_l475_iot1/zephyr/zephyr.dts
-- Generated devicetree_unfixed.h: /workdir/samples/hello_world/build_disco_l475_iot1/zephyr/include/generated/devicetre
e_unfixed.h
Parsing /workdir/Kconfig
Loaded configuration '/workdir/boards/arm/disco_l475_iot1/disco_l475_iot1_defconfig'
Merged configuration '/workdir/samples/hello_world/prj.conf' 
Configuration saved to '/workdir/samples/hello_world/build_disco_l475_iot1/zephyr/.config'
Kconfig header saved to '/workdir/samples/hello_world/build_disco_l475_iot1/zephyr/include/generated/autoconf.h'
-- The C compiler identification is GNU 9.2.0
-- The CXX compiler identification is GNU 9.2.0
-- The ASM compiler identification is GNU
-- Found assembler: /opt/toolchains/zephyr-sdk-0.11.2/arm-zephyr-eabi/bin/arm-zephyr-eabi-gcc
-- Cache files will be written to: /home/user/.cache/zephyr
-- Configuring done
-- Generating done
-- Build files have been written to: /workdir/samples/hello_world/build_disco_l475_iot1
```

```
user@dcfcf0b032c0:/workdir/samples/hello_world/build_disco_l475_iot1$ ls zephyr
arch    CMakeFiles                    disco_l475_iot1.dts.pre.d    include  lib       runners.yaml  zephyr.dts
boards  cmake_install.cmake           disco_l475_iot1.dts.pre.tmp  kconfig  Makefile  soc
cmake   disco_l475_iot1.dts_compiled  drivers                      kernel   misc      subsys
user@dcfcf0b032c0:/workdir/samples/hello_world/build_disco_l475_iot1$ make
Scanning dependencies of target parse_syscalls_target
[  1%] Generating misc/generated/syscalls.json, misc/generated/struct_tags.json
[  2%] Built target parse_syscalls_target
Scanning dependencies of target kobj_types_h_target
[  3%] Generating include/generated/kobj-types-enum.h, include/generated/otype-to-str.h
[  3%] Built target kobj_types_h_target
Scanning dependencies of target syscall_list_h_target
[  3%] Generating include/generated/syscall_dispatch.c, include/generated/syscall_list.h
[  6%] Built target syscall_list_h_target
Scanning dependencies of target driver_validation_h_target
[  7%] Generating include/generated/driver-validation.h
[  9%] Built target driver_validation_h_target
Scanning dependencies of target offsets
[ 10%] Building C object zephyr/CMakeFiles/offsets.dir/arch/arm/core/offsets/offsets.c.obj
In file included from /workdir/include/arch/arm/aarch32/cortex_m/cmsis.h:17,
                 from /workdir/include/arch/arm/aarch32/cortex_m/mpu/arm_mpu_v7m.h:10,
                 from /workdir/include/arch/arm/aarch32/cortex_m/mpu/arm_mpu.h:13,
                 from /workdir/include/arch/arm/aarch32/arch.h:248,
                 from /workdir/include/arch/cpu.h:19,
                 from /workdir/include/kernel_includes.h:39,
                 from /workdir/include/kernel.h:17,
                 from /workdir/arch/arm/core/offsets/offsets_aarch32.c:25,
                 from /workdir/arch/arm/core/offsets/offsets.c:12:
/workdir/soc/arm/st_stm32/stm32l4/soc.h:27:10: fatal error: stm32l4xx.h: No such file or directory
   27 | #include <stm32l4xx.h>
      |          ^~~~~~~~~~~~~
compilation terminated.
zephyr/CMakeFiles/offsets.dir/build.make:62: recipe for target 'zephyr/CMakeFiles/offsets.dir/arch/arm/core/offsets/offs
ets.c.obj' failed
make[2]: *** [zephyr/CMakeFiles/offsets.dir/arch/arm/core/offsets/offsets.c.obj] Error 1
CMakeFiles/Makefile2:1558: recipe for target 'zephyr/CMakeFiles/offsets.dir/all' failed
make[1]: *** [zephyr/CMakeFiles/offsets.dir/all] Error 2
Makefile:83: recipe for target 'all' failed
make: *** [all] Error 2
```

* I exit docker image. Create a new dir on the host filesystem. Leave it empty and map to docker image as /workdir.
```
cd ~/ws/github/joectchan
mkdir zephyr_docker_workdir
docker run -ti -v ~/ws/github/joectchan/zephyr_docker_workdir:/workdir docker.io/zephyrprojectrtos/zephyr-build:latest
```

Since I am starting from sratch again, I follow Getting Started Guide [link](https://docs.zephyrproject.org/latest/getting_started/index.html#get-zephyr-and-install-python-dependencies) to download the source again using the `west` from the docker image.
```
user@822c237b9851:/workdir$ west init zephyrproject

=== Initializing in /workdir/zephyrproject                                                                              
--- Cloning manifest repository from https://github.com/zephyrproject-rtos/zephyr, rev. master                          
Initialized empty Git repository in /workdir/zephyrproject/.west/manifest-tmp/.git/                                     
remote: Enumerating objects: 38, done.                                                                                  
remote: Counting objects: 100% (38/38), done.                                                                           
remote: Compressing objects: 100% (34/34), done.                                                                        
remote: Total 469778 (delta 13), reused 13 (delta 4), pack-reused 469740                                                
Receiving objects: 100% (469778/469778), 329.28 MiB | 1.37 MiB/s, done.                                                 
Resolving deltas: 100% (354657/354657), done.                                                                           
From https://github.com/zephyrproject-rtos/zephyr                                                                       
 * branch                  master                  -> FETCH_HEAD          
 * [new branch]            arch_timer_ppi          -> origin/arch_timer_ppi
 * [new branch]            master                  -> origin/master
```
After a long time ...
```
 * [new tag]               zephyr-v2.2.1           -> zephyr-v2.2.1                                                     
 * [new tag]               zephyr-v2.3.0           -> zephyr-v2.3.0                                                     
22be0d8fd5902da11c9bf55a44012abc7c2cf1c1 refs/remotes/origin/master       
Checking out files: 100% (12374/12374), done.                                                                           
Branch 'master' set up to track remote branch 'master' from 'origin'.      
Already on 'master'                                                                                                     
--- setting manifest.path to zephyr                                                                                     
=== Initialized. Now run "west update" inside /workdir/zephyrproject.                                                   
```
Follow the instruction to run `west update`. This will pull in a lot of modules
```
user@822c237b9851:/workdir$ ls                                                                                          
zephyrproject

user@822c237b9851:/workdir$ cd zephyrproject/
user@822c237b9851:/workdir/zephyrproject$ west update
=== updating cmsis (modules/hal/cmsis):
--- cmsis: fetching, need revision 542b2296e6d515b265e25c6b7208e8fea3014f90
remote: Enumerating objects: 535, done.
remote: Total 535 (delta 267), reused 508 (delta 251), pack-reused 0
Receiving objects: 100% (535/535), 2.20 MiB | 2.15 MiB/s, done.
Resolving deltas: 100% (267/267), done.
From https://github.com/zephyrproject-rtos/cmsis
 * [new branch]      master     -> refs/west/master
HEAD is now at 542b229 DSP: Integrate CMSIS-DSP 1.8.0 (CMSIS 5.7.0)
HEAD is now at 542b229 DSP: Integrate CMSIS-DSP 1.8.0 (CMSIS 5.7.0)
=== updating hal_atmel (modules/hal/atmel):
```
Another long wait ...
```
=== updating edtt (tools/edtt):
--- edtt: initializing
Initialized empty Git repository in /workdir/zephyrproject/tools/edtt/.git/
--- edtt: fetching, need revision c39888ff74acf421eeff9a7514fa9b172c3373f7
remote: Enumerating objects: 213, done.
remote: Counting objects: 100% (213/213), done.
remote: Compressing objects: 100% (119/119), done.
remote: Total 213 (delta 131), reused 172 (delta 90), pack-reused 0
Receiving objects: 100% (213/213), 225.78 KiB | 1.76 MiB/s, done.
Resolving deltas: 100% (131/131), done.
From https://github.com/zephyrproject-rtos/edtt
 * [new branch]      public_master -> refs/west/public_master
HEAD is now at c39888f Update unsupported commands test to handle command status response
HEAD is now at c39888f Update unsupported commands test to handle command status response
=== updating trusted-firmware-m (modules/tee/tfm):
--- trusted-firmware-m: initializing
Initialized empty Git repository in /workdir/zephyrproject/modules/tee/tfm/.git/
--- trusted-firmware-m: fetching, need revision 7de2daa1967b2dc12cbe0fcc0171ac3064ea596b
remote: Enumerating objects: 45, done.
remote: Counting objects: 100% (45/45), done.
remote: Compressing objects: 100% (31/31), done.
remote: Total 5067 (delta 18), reused 24 (delta 9), pack-reused 5022
Receiving objects: 100% (5067/5067), 19.21 MiB | 2.71 MiB/s, done.
Resolving deltas: 100% (1764/1764), done.
From https://github.com/zephyrproject-rtos/trusted-firmware-m
 * [new branch]      master     -> refs/west/master
HEAD is now at 7de2daa zephyr: cmake: TF-M libraries to be used by the ns-app
HEAD is now at 7de2daa zephyr: cmake: TF-M libraries to be used by the ns-app

user@822c237b9851:/workdir/zephyrproject$
```
Confirm the missing file from the previous step is present.
```
user@822c237b9851:/workdir/zephyrproject$ find . -name stm32l4xx.h
./modules/hal/stm32/stm32cube/stm32l4xx/soc/stm32l4xx.h
./modules/lib/loramac-node/src/boards/NucleoL476/cmsis/stm32l4xx.h
user@822c237b9851:/workdir/zephyrproject$ 
```
Export a Zephyr CMake package with `west zephyr-export`. This [link](https://docs.zephyrproject.org/latest/guides/zephyr_cmake_package.html#zephyr-cmake-package-export-west) describe this step using `west` and without using `west`.
> If you follow the link, you will see a section called "Zephyr application structure". When we develop a real project, we will need to know that. I am just trying to run hello world app for now, which is a "Zephyr repository application". I think "Zephyr freestanding application" would be a better structure for non-trivial projects.
```
user@822c237b9851:/workdir/zephyrproject$ west zephyr-export
WARNING: ZEPHYR_BASE=/workdir in the calling environment will be used,
but the zephyr.base config option in /workdir/zephyrproject is "zephyr"
which implies a different ZEPHYR_BASE=/workdir/zephyrproject/zephyr
To disable this warning in the future, execute 'west config --global zephyr.base-prefer env'
Zephyr (/workdir/zephyrproject/zephyr/share/zephyr-package/cmake)
has been added to the user package registry in:
~/.cmake/packages/Zephyr

ZephyrUnittest (/workdir/zephyrproject/zephyr/share/zephyrunittest-package/cmake)
has been added to the user package registry in:
~/.cmake/packages/ZephyrUnittest

user@822c237b9851:/workdir/zephyrproject$
```
I didn't know what that error is about. I try to proceed to build, but ran into it again.
```
user@822c237b9851:/workdir/zephyrproject$ west build -p auto -s zephyr/samples/hello_world -d build-hello-world -b disco_l475_iot1

user@822c237b9851:/workdir/zephyrproject$ west build -p auto -s zephyr/samples/hello_world -d build-hello-world -b disco
_l475_iot1
WARNING: ZEPHYR_BASE=/workdir in the calling environment will be used,
but the zephyr.base config option in /workdir/zephyrproject is "zephyr"
which implies a different ZEPHYR_BASE=/workdir/zephyrproject/zephyr
To disable this warning in the future, execute 'west config --global zephyr.base-prefer env'
-- west build: generating a build system
Including boilerplate (Zephyr base): /workdir/cmake/app/boilerplate.cmake
CMake Error at /workdir/zephyrproject/zephyr/share/zephyr-package/cmake/ZephyrConfig.cmake:24 (include):
  include could not find load file:

    /workdir/cmake/app/boilerplate.cmake
Call Stack (most recent call first):
  /workdir/zephyrproject/zephyr/share/zephyr-package/cmake/ZephyrConfig.cmake:35 (include_boilerplate)
  CMakeLists.txt:5 (find_package)

```
I found the file is in
```
user@822c237b9851:/workdir/zephyrproject$ ls /workdir/zephyrproject/zephyr/cmake/app/boilerplate.cmake
/workdir/zephyrproject/zephyr/cmake/app/boilerplate.cmake
```
`zephyr.base-prefer` is explained in the file zephyr/doc/guides/west/config.rst
```
   * - ``zephyr.base-prefer``
     - String, one the values ``"env"`` and ``"configfile"``. If set to
       ``"env"`` (the default), setting :envvar:`ZEPHYR_BASE` in the calling
       environment overrides the value of the ``zephyr.base`` configuration
       option. If set to ``"configfile"``, the configuration option wins
       instead.
```
Hence, I want to use "configfile" in my situation. I decide to wipe out my failed build dir and start again.
```
cd /workdir/zephyrproject
rm -rf build-hello-world
west config --global zephyr.base-prefer configfile
west zephyr-export
west build -p auto -s zephyr/samples/hello_world -d build-hello-world -b disco_l475_iot1
```
This is my screenshot
```
user@822c237b9851:/workdir/zephyrproject$ cd /workdir/zephyrproject
user@822c237b9851:/workdir/zephyrproject$ rm -rf build-hello-world
user@822c237b9851:/workdir/zephyrproject$ west config --global zephyr.base-prefer configfile
user@822c237b9851:/workdir/zephyrproject$ west zephyr-export

user@822c237b9851:/workdir/zephyrproject$ west build -p auto -s zephyr/samples/hello_world -d build-hello-world -b disco_l475_iot1
-- west build: generating a build system
Including boilerplate (Zephyr base): /workdir/zephyrproject/zephyr/cmake/app/boilerplate.cmake
-- Application: /workdir/zephyrproject/zephyr/samples/hello_world
-- Zephyr version: 2.3.99 (/workdir/zephyrproject/zephyr)
-- Found Python3: /usr/bin/python3.6 (found suitable exact version "3.6.9") found components: Interpreter 
-- Board: disco_l475_iot1
-- Found toolchain: zephyr (/opt/toolchains/zephyr-sdk-0.11.2)
-- Found west: /usr/local/bin/west (found suitable version "0.7.2", minimum required is "0.7.1")
-- Found dtc: /opt/toolchains/zephyr-sdk-0.11.2/sysroots/x86_64-pokysdk-linux/usr/bin/dtc (found suitable version "1.5.0", minimum required is "1.4.6")
-- Found BOARD.dts: /workdir/zephyrproject/zephyr/boards/arm/disco_l475_iot1/disco_l475_iot1.dts
-- Generated zephyr.dts: /workdir/zephyrproject/build-hello-world/zephyr/zephyr.dts
-- Generated devicetree_unfixed.h: /workdir/zephyrproject/build-hello-world/zephyr/include/generated/devicetree_unfixed.h
Parsing /workdir/zephyrproject/zephyr/Kconfig
Loaded configuration '/workdir/zephyrproject/zephyr/boards/arm/disco_l475_iot1/disco_l475_iot1_defconfig'
Merged configuration '/workdir/zephyrproject/zephyr/samples/hello_world/prj.conf'
Configuration saved to '/workdir/zephyrproject/build-hello-world/zephyr/.config'
Kconfig header saved to '/workdir/zephyrproject/build-hello-world/zephyr/include/generated/autoconf.h'
-- The C compiler identification is GNU 9.2.0
-- The CXX compiler identification is GNU 9.2.0
-- The ASM compiler identification is GNU
-- Found assembler: /opt/toolchains/zephyr-sdk-0.11.2/arm-zephyr-eabi/bin/arm-zephyr-eabi-gcc
-- Cache files will be written to: /home/user/.cache/zephyr
-- Configuring done
-- Generating done
-- Build files have been written to: /workdir/zephyrproject/build-hello-world
-- west build: building application
[1/130] Preparing syscall dependency handling

... (Cutting out some lines) ...

[125/130] Linking C executable zephyr/zephyr_prebuilt.elf
Memory region         Used Size  Region Size  %age Used
           FLASH:       13128 B         1 MB      1.25%
            SRAM:        4304 B        96 KB      4.38%
        IDT_LIST:         168 B         2 KB      8.20%
[130/130] Linking C executable zephyr/zephyr.elf
```
Confirming the file is there.
```
user@822c237b9851:/workdir/zephyrproject$ ls -al build-hello-world/zephyr/zephyr.elf 
-rwxr-xr-x 1 user user 488780 Jun 25 20:53 build-hello-world/zephyr/zephyr.elf
```
I exit my docker image. Connect host USB port to ST-Link on the disco_l475_iot1. I use `ll /dev/ttyACM0` to confirm the host can see the target board.
```
user@822c237b9851:/workdir/zephyrproject$ exit
exit
caught signal: 1
```
I exit restart my docker image with `--privileged` to give it full access to host. This is security problem! But I will just get it work first.
```
joseph@hp-envy:~/ws/github/joectchan$ docker run -ti --privileged -v ~/ws/github/joectchan/zephyr_docker_workdir:/workdir docker.io/zephyrprojectrtos/zephyr-build:latest
Openbox-Message: Unable to find a valid menu file "/var/lib/openbox/debian-menu.xml"
user@483d548d939a:/workdir$ 
The VNC desktop is:      483d548d939a:0
PORT=5900

user@483d548d939a:/workdir$ ls /dev
autofs           i2c-0     loop15        port    sg0       tty17  tty34  tty51      ttyS0   ttyS26   vcs    vcsu5
bsg              i2c-1     loop2         ppp     sg1       tty18  tty35  tty52      ttyS1   ttyS27   vcs1   vcsu6
btrfs-control    i2c-2     loop3         psaux   sg2       tty19  tty36  tty53      ttyS10  ttyS28   vcs2   vfio
bus              i2c-3     loop4         ptmx    shm       tty2   tty37  tty54      ttyS11  ttyS29   vcs3   vga_arbiter
console          i2c-4     loop5         pts     snapshot  tty20  tty38  tty55      ttyS12  ttyS3    vcs4   vhci
core             i2c-5     loop6         random  snd       tty21  tty39  tty56      ttyS13  ttyS30   vcs5   vhost-net
cpu              i2c-6     loop7         rfkill  stderr    tty22  tty4   tty57      ttyS14  ttyS31   vcs6   vhost-vsock
cpu_dma_latency  i2c-7     loop8         rtc0    stdin     tty23  tty40  tty58      ttyS15  ttyS4    vcsa   video0
cuse             input     loop9         sda     stdout    tty24  tty41  tty59      ttyS16  ttyS5    vcsa1  video1
dri              kmsg      loop-control  sda1    tty       tty25  tty42  tty6       ttyS17  ttyS6    vcsa2  zero
drm_dp_aux0      kvm       mapper        sda2    tty0      tty26  tty43  tty60      ttyS18  ttyS7    vcsa3  zfs
ecryptfs         lightnvm  mcelog        sda3    tty1      tty27  tty44  tty61      ttyS19  ttyS8    vcsa4
fb0              loop0     media0        sda4    tty10     tty28  tty45  tty62      ttyS2   ttyS9    vcsa5
fd               loop1     mei0          sda5    tty11     tty29  tty46  tty63      ttyS20  udmabuf  vcsa6
full             loop10    mem           sda6    tty12     tty3   tty47  tty7       ttyS21  uhid     vcsu
fuse             loop11    mqueue        sda7    tty13     tty30  tty48  tty8       ttyS22  uinput   vcsu1
hidraw0          loop12    net           sdb     tty14     tty31  tty49  tty9       ttyS23  urandom  vcsu2
hpet             loop13    null          sdb1    tty15     tty32  tty5   ttyACM0    ttyS24  usb      vcsu3
hwrng            loop14    nvram         sdc     tty16     tty33  tty50  ttyprintk  ttyS25  userio   vcsu4
```
Go back to the "/workdir/zephyrproject/" dir. Because I restart docker image, "west" complained about zephyr.base again. Add the command to set up zephyr.base-prefer to use configfile. Use `west flash -d build-hello-world` to flash the elf image to target.
```
cd /workdir/zephyrproject/
west config --global zephyr.base-prefer configfile
west flash -d build-hello-world

-- west flash: rebuilding
ninja: no work to do.
-- west flash: using runner openocd
-- runners.openocd: Flashing file: /workdir/zephyrproject/build-hello-world/zephyr/zephyr.hex
Open On-Chip Debugger 0.10.0+dev-01340-ga0e8edc4e-dirty (2020-02-14-05:38)
Licensed under GNU GPL v2
For bug reports, read
        http://openocd.org/doc/doxygen/bugs.html
Info : The selected transport took over low-level target control. The results might differ compared to plain JTAG/SWD
srst_only separate srst_nogate srst_open_drain connect_deassert_srst

Info : clock speed 500 kHz
Error: libusb_open() failed with LIBUSB_ERROR_ACCESS
Error: open failed


FATAL ERROR: command exited with status 1: /opt/toolchains/zephyr-sdk-0.11.2/sysroots/x86_64-pokysdk-linux/usr/bin/openocd -s /workdir/zephyrproject/zephyr/boards/arm/disco_l475_iot1/support -s /opt/toolchains/zephyr-sdk-0.11.2/sysroots/x86_64-pokysdk-linux/usr/share/openocd/scripts -f /workdir/zephyrproject/zephyr/boards/arm/disco_l475_iot1/support/openocd.cfg -c init -c targets -c 'reset halt' -c 'flash write_image erase /workdir/zephyrproject/build-hello-world/zephyr/zephyr.hex' -c 'reset halt' -c 'verify_image /workdir/zephyrproject/build-hello-world/zephyr/zephyr.hex' -c 'reset run' -c shutdown
user@483d548d939a:/workdir/zephyrproject$ 
```
One of the step in Zephyr Getting Start Guide [link](https://docs.zephyrproject.org/latest/getting_started/index.html#install-a-toolchain) says that we need to:
> Install udev rules, which allow you to flash most Zephyr boards as a regular user:
That file is already in the docker image. We need to install it onto the host. First, copy the rule in docker image to the shared dir between docker and host, i.e. /workdir/
```
cp /opt/toolchains/zephyr-sdk-0.11.2/sysroots/x86_64-pokysdk-linux/usr/share/openocd/contrib/60-openocd.rules /workdir/
```
On the host, sudo copy the rule from the shared dir, i.e. /ws/github/joectchan/zephyr_docker_workdir/, to /etc/udev/rules.d/
Then, enable the new rule 
```
joseph@hp-envy:~/ws/github/joectchan$ sudo cp zephyr_docker_workdir/60-openocd.rules /etc/udev/rules.d
joseph@hp-envy:~/ws/github/joectchan$ sudo udevadm control --reload
```
I was not able to get the new rule to work without a reboot of my host machine. I spent over an hour searching and testing various ideas. Maybe I will discover exactly what's wrong someday. For now, a reboot of the host machine and starting my priviledged docker image can let me flash my disco_l475_iot1

```
joseph@hp-envy:~$ docker run -ti --privileged -v ~/ws/github/joectchan/zephyr_docker_workdir:/workdir docker.io/zephyrpr
ojectrtos/zephyr-build:latest                               
Openbox-Message: Unable to find a valid menu file "/var/lib/openbox/debian-menu.xml"
user@8a609e637ea0:/workdir$                                                                                             
The VNC desktop is:      8a609e637ea0:0
PORT=5900                                                                                                               
                                                                                                                        user@8a609e637ea0:/workdir$ cd /workdir/zephyrproject/
user@8a609e637ea0:/workdir/zephyrproject$ west config --global zephyr.base-prefer configfile                            user@8a609e637ea0:/workdir/zephyrproject$ west flash -d build-hello-world
-- west flash: rebuilding                                                                                               ninja: no work to do.
-- west flash: using runner openocd                    
-- runners.openocd: Flashing file: /workdir/zephyrproject/build-hello-world/zephyr/zephyr.hex
Open On-Chip Debugger 0.10.0+dev-01340-ga0e8edc4e-dirty (2020-02-14-05:38)
Licensed under GNU GPL v2                                   
For bug reports, read                                                                                                   
        http://openocd.org/doc/doxygen/bugs.html           
Info : The selected transport took over low-level target control. The results might differ compared to plain JTAG/SWD
srst_only separate srst_nogate srst_open_drain connect_deassert_srst
                                                            
Info : clock speed 500 kHz
Info : STLINK V2J36M26 (API v2) VID:PID 0483:374B                                                                       
Info : Target voltage: 3.218898
Error: jtag status contains invalid mode value - communication failure
Polling target stm32l4x.cpu failed, trying to reexamine                                                                 
Examination failed, GDB will be halted. Polling again in 100ms
Info : Previous state query failed, trying to reconnect
Error: jtag status contains invalid mode value - communication failure
Polling target stm32l4x.cpu failed, trying to reexamine
Examination failed, GDB will be halted. Polling again in 300ms
Info : Listening on port 3333 for gdb connections                                                                       
    TargetName         Type       Endian TapName            State       
--  ------------------ ---------- ------ ------------------ ------------
 0* stm32l4x.cpu       hla_target little stm32l4x.cpu       unknown

Info : Unable to match requested speed 500 kHz, using 480 kHz
Info : Unable to match requested speed 500 kHz, using 480 kHz
Error: mem2array: Read @ 0xe0042004, w=4, cnt=1, failed
Error executing event examine-end on target stm32l4x.cpu:
/opt/toolchains/zephyr-sdk-0.11.2/sysroots/x86_64-pokysdk-linux/usr/share/openocd/scripts/mem_helper.tcl:6: Error: 
in procedure 'ocd_process_reset' 
in procedure 'ocd_process_reset_inner' called at file "embedded:startup.tcl", line 230
in procedure 'mmw' called at file "/opt/toolchains/zephyr-sdk-0.11.2/sysroots/x86_64-pokysdk-linux/usr/share/openocd/scr
ipts/target/stm32l4x.cfg", line 91
in procedure 'mrw' called at file "/opt/toolchains/zephyr-sdk-0.11.2/sysroots/x86_64-pokysdk-linux/usr/share/openocd/scr
ipts/mem_helper.tcl", line 36
at file "/opt/toolchains/zephyr-sdk-0.11.2/sysroots/x86_64-pokysdk-linux/usr/share/openocd/scripts/mem_helper.tcl", line
 6
Info : Previous state query failed, trying to reconnect
target halted due to debug-request, current mode: Thread 
xPSR: 0x01000000 pc: 0x08002f24 msp: 0x200063e8
Polling target stm32l4x.cpu failed, trying to reexamine
Info : stm32l4x.cpu: hardware has 6 breakpoints, 4 watchpoints
Info : device idcode = 0x10076415 (STM32L47/L48xx - Rev: 4)
Info : flash size = 1024kbytes 
Info : flash mode : dual-bank
Warn : Adding extra erase range, 0x08003348 .. 0x080037ff
auto erase enabled
wrote 13128 bytes from file /workdir/zephyrproject/build-hello-world/zephyr/zephyr.hex in 0.825071s (15.538 KiB/s)

Info : Unable to match requested speed 500 kHz, using 480 kHz
Info : Unable to match requested speed 500 kHz, using 480 kHz
target halted due to debug-request, current mode: Thread 
xPSR: 0x01000000 pc: 0x08000f40 msp: 0x20000790
verified 13128 bytes in 0.455112s (28.170 KiB/s)

Info : Unable to match requested speed 500 kHz, using 480 kHz
Info : Unable to match requested speed 500 kHz, using 480 kHz
shutdown command invoked
user@8a609e637ea0:/workdir/zephyrproject$ 
```
I use PuTTY (on Ubuntu) to watch the output from disco_l475_iot1. Select Connection type to be serial. Serial line is /dev/ttyACM0 on my host. Speed is 115200.

The "Hello World" message is printed once after the target board boots.
If you missed it, try running `west flash -d build-hello-world` in the docker image. That will reprogram the flash on the target and reboot. Watch your PuTTY and catch the "Hello World" string.
```
*** Booting Zephyr OS build zephyr-v2.3.0-608-g22be0d8fd590  ***
Hello World! disco_l475_iot1
```
Since I know my whole process is working, I will avoid giving the docker image "--privileged". On the host, use lsusb to find the ST-LINK device exposed by the disco_l475_iot1 board.
```
joseph@hp-envy:~$ lsusb
Bus 002 Device 002: ID 0483:374b STMicroelectronics ST-LINK/V2.1
```
Exit my docker image and start it with the ST-LINK device directly.
```
docker run -ti --device=/dev/bus/usb/002/002 -v ~/ws/github/joectchan/zephyr_docker_workdir:/workdir/docker.io/zephyrprojectrtos/zephyr-build:latest
```
Try the same command in docker image to confirm you can still flash the target. Watch PuTTY to confirm "Hello World" string still appears on ttyACM0.
```
cd /workdir/zephyrproject/
west config --global zephyr.base-prefer configfile
west flash -d build-hello-world
```
