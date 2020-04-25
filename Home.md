# Embedded Systems
## Zephyr RTOS
* 2020-04-20 [Build MCUBoot. Install signed Zephyr sample USB DFU app in slot 0. Update two signed apps in slot 1.](https://github.com/joectchan/blog/wiki/Zephyr-USB-DFU-with-ST-Disco-L475-IOT01)
* 2020-04-20 [Installs Zephyr RTOS on Ubuntu on x86. builds Hello World for STM32 Disco-L475-IOT01](https://github.com/joectchan/blog/wiki/Zephyr-RTOS-initial-setup-and-building-Hello-World)
# Time Series Data Science Class at Santa Clara Adult Education
Attended a class taught by [Dan Bikle](https://github.com/danbikle) four years ago. [website](http://tsds4.herokuapp.com/)
# Ubuntu PC
I have one monitor attached to my Windows laptop. My development are all done on a NUC x86 running Ubuntu. I keep it headless and use RDP from Windows to access Gnome desktop.
## grub
I need to enable grub menu on boot because I have Ubuntu 19.10 and 20.04 on my NUC

Use `sudo vi /etc/default/grub` to add non-zero timeout.
```
GRUB_TIMEOUT=30
```
Use `sudo update-grub` after finished editing.
## xrdp
Make my Ubuntu boots in text mode. Otherwise, my Gnome desktop will be display on the non-existing monitor and xrdp will not be able to show me a desktop remotely.
```
systemctl set-default multi-user.target
```
Reboot to confirm Ubuntu boots into text mode. Then install and confirm xrdp runs.
```
sudo apt install xrdp
sudo systemctl status xrdp
ip addr show
```
The last command shows ip address of my NUC. Over on my Windows laptop, I use the built-in rdp client and enter the IP address of my NUC.
### Gnome Extensions and Gnome Tweaks
Open Terminal and type the following.
```
sudo apt install gnome-shell-extensions gnome-tweaks
```
Logout and login. Open Terminal and type the following.
```
gnome-tweaks
```
Under General, I turn off animation because I use xrdp to remote access. I need to cut down eye candy.
Under Externsions, I recommend to use `Workspace Indicator`.

Personally, I download an additional extension called `Workspaces to dock`. Multiple workspaces are very useful to me. I want a good tool to manage them.
# Game

