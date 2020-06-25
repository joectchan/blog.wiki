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
* After watching zephy display applciation shows falling text string via VNC, `ctrl-c` in the docker image to stop zephyr app. `exit` will end the docker image and the VNC session. 

