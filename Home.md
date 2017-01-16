Welcome to the raspberrypi wiki!

**image download**
- raspbian jessi download
  https://www.raspberrypi.org/downloads/raspbian/

- Win32 Disk Imager download
  https://sourceforge.net/projects/win32diskimager/?source=typ_redirect


**Real SD card volume**
- sudo raspi-config
- select 1. Expand Filesystem

**Language - Korean**
- sudo apt-get update
- sudo apt-get install ibus
- sudo apt-get install ibus-hangul
- sudo apt-get install ttf-unfonts-core

> when sudo apt-get update or upgrade, occur the err
- sudo nano /etc/apt/sources.list
- clear all line and add
- deb http://archive.raspbian.org/raspbian wheezy main contrib non-free
- deb-src http://archive.raspbian.org/raspbian wheezy main contrib non-free
- exit and save CTRL-X
- sudo apt-get upgrade
- sudo apt-get update





