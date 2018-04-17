The Raspberry Pi is a series of small single-board computers.    

[Dokumentace](https://www.raspberrypi.org)

## :sparkles: Navigation
1. [Operating Systems](#sparkles-best-operating-systems-for-raspberry-pi-3)
    * Raspbian OS – The Best OS for Raspberry Pi 3
    * Windows 10 IoT Core
    * Arch Linux ARM
    * Snappy Ubuntu
2. [Setup RASPBERRY PI whithout a monitor or keyboard (Windows) + interface](#sparkles-setup-raspberry-pi-whithout-a-monitor-or-keyboard-windows--interface)
4. [How to connect ZCU Eduroam](#sparkles-how-to-connect-zcu-eduroam)
5. Python packeges install
6.  [A module to control Raspberry Pi GPIO channels](#sparkles-a-module-to-control-raspberry-pi-gpio-channels)
    * [GPIO install for Raspbian Wheezy](#diamond_shape_with_a_dot_inside-for-raspbian-wheezy)
    * [GPIO install for other distributions](#diamond_shape_with_a_dot_inside--other-distributions)
    * [GRIO example control](#diamond_shape_with_a_dot_inside--gpio-control-example)
7. [CMake install (Version 3.10)](#sparkles-cmake-install-version-310)
8. [Boost install (Version 1.65.1)](#sparkles-boost-install-version-1651)
9. Lab Streaming layers install

## :sparkles: Best Operating Systems for Raspberry Pi 3:
#### :diamond_shape_with_a_dot_inside: 1. Raspbian OS – The Best OS for Raspberry Pi 3    
[Download](https://www.raspberrypi.org/downloads/)    
      
<img src="http://infoweb.org.ua/wp-content/uploads/2016/06/Raspbian-1024x552.png" width="450" heigth="350">
        
> * The Raspbian is a lightweight OS which is based on Debian distribution
> * It comes with pre-installed software like LibreOffice, email client, etc.
> * You will easily find the guidelines and troubleshooting for Raspbian

#### :diamond_shape_with_a_dot_inside:  2. Windows 10 IoT Core

<img src="https://i0.wp.com/www.iotleague.com/wp-content/uploads/2015/11/DefaultApp.png?fit=564%2C427" width="450" heigth="350">
        
> * Projects like automated robots, home automation system, building smart gadgets, etc. can be successfully completed by the support of this Operating System
> * Windows 10 IoT Core is best for prototype development of connected devices

#### :diamond_shape_with_a_dot_inside: 3. Arch Linux ARM

<img src="http://wordpress.gambas.one/wp-content/uploads/2017/01/Arch-Linux-ARM.png" width="450" heigth="350">
        
> * Full control over your Pi device
> * It is a distribution of Linux for ARM computers
> * Its simple base structure will provide you with the access of shaping the system according to your needs.

#### :diamond_shape_with_a_dot_inside: 4. Snappy Ubuntu

<img src="https://www.raspberrypistarterkits.com/wp-content/uploads/2017/02/snappy.jpeg" width="450" heigth="350">
        
> * It is one of the most recommended Raspberry Pi Operating Systems
> * The Snappy Ubuntu Core 15.04 can be downloaded and loaded on an SD card with 4GB storage space
> * It includes the advanced applications from Github and others
> * The updates are made automatically
    
    
[Link](https://www.raspberrypistarterkits.com/products/operating-systems-raspberry-pi/)

## :sparkles: Setup Raspberry Pi whithout a monitor or keyboard (Windows) + Interface:
#### :diamond_shape_with_a_dot_inside: Toolchain

* [SDFormatter](https://www.sdcard.org/downloads/formatter_4/)
* [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/)
* [Advanced IP Scanner](http://www.advanced-ip-scanner.com/index2.php?utm_expid=62919999-64.-FO7UY40RKWq85Ty4Z8jaw.1)
* [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

#### :diamond_shape_with_a_dot_inside: for interface
* [VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/)

#### :diamond_shape_with_a_dot_inside: Setup

1. Download Raspbian Image      
[OS for Raspberry download](https://www.raspberrypi.org/downloads/)
2. Write Image to SD Card
Write the image to SD card. Use Win32 Disk Imager or [Etcher](https://etcher.io/)
3. Add “SSH” File to the SD Card Root
Enable SSH by placing a file named “ssh” (without any extension) onto the boot partition of the SD card

4. Boot Rasspberry Pi
Pop your prepared SD card, power and a network cable into the Pi.
5. Find your Pi’s IP Address
6. SSH into your Pi    
<img src="http://i30.beon.ru/77/22/2282277/96/127305896/2.png" width="450" heigth="350">    
 
We use **PuTTY**    
The default credentials are:    

```bash
username: pi
password: raspberry
```

7. Configure your Pi

`sudo raspi-config`     

<img src="http://i30.beon.ru/77/22/2282277/45/127305945/4.png" width="450" heigth="350">       
       
      
> To use VNC Viewer you will need to config your PI:
> 1. `5 Interfacing option` -> `SSH`
> 2. `5 Interfacing option` -> `VNC`

#### :diamond_shape_with_a_dot_inside:  Setup with interface
1. Use VNC Viewer
2. File -> New Connection
3. Add your Pi’s IP Address

## :sparkles: How to connect ZCU Eduroam:
#### :diamond_shape_with_a_dot_inside:  Step 1. Edit `wpa_supplicant.conf`

`sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`       
And add to `wpa_supplicant.conf` this kode:

```bash
country=CZ
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
  ssid="eduroam"
  key_mgmt=WPA-EAP
  pairwise=CCMP
  group=CCMP TKIP
  eap=PEAP
  ca_cert="/etc/wpa_supplicant/ca.pem"
  identity="ORION-LOGIN@zcu.cz"
  domain_suffix_match="zcu.cz"
  phase2="auth=MSCHAPV2"
  password="PASSWORD"
}
```
> Warning! `Ctrl+v` doesnt work here      
> Save this file (in nano, press `ctrl+O`), then exit (`ctrl+x`).  

<img src="http://i30.beon.ru/77/22/2282277/62/127305962/5.png" width="450" heigth="350">    

#### :diamond_shape_with_a_dot_inside:  Step 2. Edit `interfaces` file
` sudo nano /etc/network/interfaces`      
And add to `interfaces` this kode:

```bash
# interfaces(5) file used by ifup(8) and ifdown(8)

# Please note that this file is written to be used with dhcpcd
# For static IP, consult /etc/dhcpcd.conf and 'man dhcpcd.conf'

# Include files from /etc/network/interfaces.d:
source-directory /etc/network/interfaces.d

auto lo
iface lo inet loopback

iface eth0 inet manual

allow-hotplug wlan0
iface wlan0 inet manual
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf

allow-hotplug wlan1
iface wlan1 inet manual
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
```

> Warning! `Ctrl+v` doesnt work here      
> Save this file (in nano, press `ctrl+O`), then exit (`ctrl+x`).  

<img src="http://i30.beon.ru/77/22/2282277/63/127305963/6.png" width="450" heigth="350">  

#### :diamond_shape_with_a_dot_inside:  Step 3. Reboot your RPi

`sudo reboot`

#### :diamond_shape_with_a_dot_inside:  Step 4. Control connection
1. Use `iwlist wlan0 scan | grep ESSID ` to show list all wi-fi
2. Use `iwconfig wlan0` to show wi-fi you're connect 

## :sparkles: A module to control Raspberry Pi GPIO channels:
These pins are a physical interface between the Pi and the outside world.
![pins-img](https://www.raspberrypi.org/documentation/usage/gpio/images/a-and-b-gpio-numbers.png)    
[Download RPi.GPIO](https://pypi.python.org/pypi/RPi.GPIO)     
#### :diamond_shape_with_a_dot_inside: For Raspbian Wheezy
```bash
$ sudo apt-get update
$ sudo apt-get install python-rpi.gpio python3-rpi.gpio

# To install the latest development version from the project source code library:

$ sudo apt-get install python-dev python3-dev
$ sudo apt-get install mercurial
$ sudo apt-get install python-pip python3-pip
$ sudo apt-get remove python-rpi.gpio python3-rpi.gpio
$ sudo pip install hg+http://hg.code.sf.net/p/raspberry-gpio-python/code#egg=RPi.GPIO
$ sudo pip-3.2 install hg+http://hg.code.sf.net/p/raspberry-gpio-python/code#egg=RPi.GPIO

# To revert back to the default version in Raspbian:

$ sudo pip uninstall RPi.GPIO
$ sudo pip-3.2 uninstall RPi.GPIO
$ sudo apt-get install python-rpi.gpio python3-rpi.gpio
```

#### :diamond_shape_with_a_dot_inside:  Other Distributions
```bash
$ sudo pip install RPi.GPIO
```

#### :diamond_shape_with_a_dot_inside:  GPIO Control Example
[Example Link](http://explainingcomputers.com/rasp_pi_robotics.html)
> How to turn on and off LEDs on Raspberry Pi's general purpose input-output (GPIO) pins.
```python
import RPi.GPIO as GPIO
import time
GPIO.setmode(GPIO.BOARD) # set board mode
GPIO.setup(7,GPIO.OUT)   # set up pin 7 to out
GPIO.setup(11,GPIO.OUT)  # set up pin 11 to out
GPIO.setup(13,GPIO.OUT)  # set up pin 13 to out
for x in range(0,7):
    GPIO.output(7,True)  # turn on pin 7
    time.sleep(.5)
# GPIO.output(7, 1)
    GPIO.output(7,False) # turn off pin 7
    GPIO.output(11,True)
    time.sleep(.5)
    GPIO.output(11,False)
    GPIO.output(13,True)
    time.sleep(.5)
    GPIO.output(13,False)
GPIO.cleanup()
```

## :sparkles: CMake install (Version 3.10)

#### :diamond_shape_with_a_dot_inside: Create a folder

```
pi@raspberrypi ~ $ mkdir Download
pi@raspberrypi ~ $ cd Download
```

#### :diamond_shape_with_a_dot_inside: Download necessary file and extract it  

```
pi@raspberrypi ~/Download $ wget https://cmake.org/files/v3.10/cmake-3.10.3.tar.gz
pi@raspberrypi ~/Download $ tar -xvzf cmake-3.10.3.tar.gz
```

#### :diamond_shape_with_a_dot_inside: Compile and install cmake

```
pi@raspberrypi ~/Download $ cd cmake-3.4.1/
pi@raspberrypi ~/Download/cmake-3.10.3 $ sudo ./bootstrap
pi@raspberrypi ~/Download/cmake-3.10.3 $ sudo make
pi@raspberrypi ~/Download/cmake-3.10.3 $ sudo make install
```
## :sparkles: Boost install (Version 1.65.1)


#### :diamond_shape_with_a_dot_inside: Download and Extract file

```
pi@raspberrypi ~ $ mkdir boost
pi@raspberrypi ~ $ cd boost
pi@raspberrypi ~/boost $ wget https://sourceforge.net/projects/boost/files/boost/1.65.1/boost_1_65_1.tar.gz
pi@raspberrypi ~/boost $ tar -xvzf boost_1_65_1.tar.gz
```

#### :diamond_shape_with_a_dot_inside: Install Full Boost Library

```
pi@raspberrypi ~/boost $ cd boost_1_65_1
pi@raspberrypi ~/boost/boost_1_65_1 $ ./bootstrap.sh
pi@raspberrypi ~/boost/boost_1_65_1 $ sudo ./b2 install
```