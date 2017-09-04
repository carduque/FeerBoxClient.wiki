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
5. java -version
`java version "1.8.0_65"`
`Java(TM) SE Runtime Environment (build 1.8.0_65-b17)`
`Java HotSpot(TM) Client VM (build 25.65-b01, mixed mode)`

6. sudo apt-get install maven  
`Apache Maven 3.0.5`
`Maven home: /usr/share/maven`
`Java version: 1.8.0_65, vendor: Oracle Corporation`
`Java home: /usr/lib/jvm/jdk-8-oracle-arm32-vfp-hflt/jre`
`Default locale: en_GB, platform encoding: UTF-8`
`OS name: "linux", version: "4.4.32-v7+", arch: "arm", family: "unix"`

7. Git already installed
`git version 2.1.4`

8. sudo apt-get install sqlite3
`3.8.7.1 2014-10-29 13:59:56 3b7b72c4685aa5cf5e675c2c47ebec10d9704221`

9. sudo mkdir /opt/FeerBoxClient

10. sudo git clone https://github.com/carduque/FeerBoxClient.git

11. cd /opt/FeerBoxClient/FeerBoxClient/scripts

12. sudo chmod 777 *

13. ./deploy-feerbox.sh

15. sudo mkdir /opt/FeerBoxClient/FeerBoxClient/logs

15a. sudo mkdir /opt/FeerBoxClient/FeerBoxClient/config

16. sudo mkdir /opt/FeerBoxClient/FeerBoxClient/db

17. sudo sqlite3 /opt/FeerBoxClient/FeerBoxClient/db/feerboxclient.db ""

17. If step above don't work create one tabla manually 

18. sudo chmod 777 /opt/FeerBoxClient/FeerBoxClient/db/feerboxclient.db

19. sudo chmod 777 /opt/FeerBoxClient/FeerBoxClient/db

20. http://www.stuffaboutcode.com/2012/06/raspberry-pi-run-program-at-start-up.html  

sudo nano /etc/init.d/feerbox.sh

21.  sudo update-alternatives --config java