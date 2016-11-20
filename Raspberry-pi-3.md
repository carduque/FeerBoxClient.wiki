# Things needs to be installed
1. Configure wifi  
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf  
(tabs are a must)
sudo nao /etc/network/interfaces  

2. Java  

`java version "1.8.0"`
`Java(TM) SE Runtime Environment (build 1.8.0-b132)`
`Java HotSpot(TM) Client VM (build 25.0-b70, mixed mode)`

3. Maven  

`Apache Maven 3.0.4`
`Maven home: /usr/share/maven`
`Java version: 1.8.0, vendor: Oracle Corporation`
`Java home: /usr/lib/jvm/jdk-8-oracle-arm-vfp-hflt/jre`
`Default locale: en_GB, platform encoding: UTF-8`
`OS name: "linux", version: "4.1.19+", arch: "arm", family: "unix"`

4. Git  

`git version 1.7.10.4`

5. SQLITE  

`3.7.13 2012-06-11 02:05:22 f5b5a13f7394dc143aa136f1d4faba6839eaa6dc`

6. RTC  
 
sudo nano /etc/rc.local
`echo ds1307 0x68 > /sys/class/i2c-adapter/i2c-1/new_device`
`sudo hwclock -s`
`date`
`exit 0`

7. FeerboxStart at booting time 
 
sudo nano /etc/init.d/feerbox.sh

`#!/bin/bash`
`# MyApp`
`#`
`# description: bla bla`

`case  in`
    `start)`
        `/bin/bash /opt/pi4j/examples/feerbox-start.sh`
    `;;`
    `stop)`
        `/bin/bash /opt/pi4j/examples/feerbox-stop.sh`
    `;;`
    `restart)`
        `/bin/bash /opt/pi4j/examples/feerbox-stop.sh`
        `/bin/bash /opt/pi4j/examples/feerbox-start.sh`
    `;;`
`esac`
`exit 0`


# Real steps
1. Write image raspbian Jessie 4.4 to device
2. Update wpa_supplicant.conf to add wifi networks
3. sudo apt-get update
4. sudo apt-get dist-upgrade
5. 
