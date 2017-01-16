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

**TTS**
- https://developers.naver.com/docs/labs/tts
- python code
import os 
mport sys 
import urllib.request 
client_id = "YOUR_CLIENT_ID" 
client_secret = "YOUR_CLIENT_SECRET" 
encText = urllib.parse.quote("반갑습니다 네이버") 
data = "speaker=mijin&speed=0&text=" + encText
url = "https://openapi.naver.com/v1/voice/tts.bin" 
request = urllib.request.Request(url) 
request.add_header("X-Naver-Client-Id",client_id) 
request.add_header("X-Naver-Client-Secret",client_secret) 
response = urllib.request.urlopen(request, data=data.encode('utf-8')) 
rescode = response.getcode() 
if(rescode==200): 
     print("TTS mp3 저장") 
     response_body = response.read() 
     with open('1111.mp3', 'wb') as f: 
     f.write(response_body) 
else: print("Error Code:" + rescode) 

**sound play**
- sudo apt-get update
- sudo apt-get upgrade
- sudo apt-get install alsa-utils
- sudo apt-get install mplayer

**execute command line**
- import subprocess
- subprocess.call('ls -al', shell=True)
