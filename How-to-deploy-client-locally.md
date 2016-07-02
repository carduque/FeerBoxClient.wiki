cd /opt/FeerBoxClient/FeerBoxClient/  

sudo git fetch origin  
sudo git reset --hard origin/master  

sudo mvn clean install -Dmaven.test.skip=true -Dparam=default     

//copy new libs from pom.xml from /root/.m2/repository to /opt/pi4j/lib  
sudo cp src/main/resources/config.properties target/classes/   
sudo nano target/classes/config.properties  

sudo reboot  
sudo chmod 777 /opt/pi4j/examples/feerbox2.db  

## LCD  
`sudo java -cp diozero-0.7.jar:tinylog.jar:pi4j-core-1.1-SNAPSHOT.jar:diozero-provider-pi4j-0.7.jar:. -Dcom.diozero.devicefactory=com.diozero.internal.provider.pi4j.Pi4jDeviceFactory LCDTest3  `

mvn install:install-file -Dfile=diozero-provider-pi4j-0.8-SNAPSHOT.jar -DgroupId=com.diozero -DartifactId=diozero-provider-pi4j -Dversion=0.8-SNAPSHOT -Dpackaging=jar

mvn install:install-file -Dfile=diozero-core-0.8-SNAPSHOT.jar -DgroupId=com.diozero -DartifactId=diozero -Dversion=0.8-SNAPSHOT -Dpackaging=jar


## Upgrade Java to JDK8
pi@raspberrypi ~ $ java -version  
java version "1.7.0_101"  
OpenJDK Runtime Environment (IcedTea 2.6.6) (7u101-2.6.6-2~deb7u1+rpi1)  
OpenJDK Zero VM (build 24.95-b01, interpreted mode)  

old one was:  /usr/lib/jvm/java-7-openjdk-armhf/bin/javac  

http://www.rpiblog.com/2014/03/installing-oracle-jdk-8-on-raspberry-pi.html

sudo update-alternatives --install /usr/bin/javac javac /usr/lib/jvm/jdk-8-oracle-arm-vfp-hflt/bin/javac 1  

## Reconnect wifi
cd /etc/ifplugd/action.d/  
sudo mv ifupdown ifupdown.original  
sudo cp /etc/wpa_supplicant/ifupdown.sh ./ifupdown  
sudo reboot


## Update & Upgrade Raspbian
sudo apt-get update  
sudo apt-get dist-upgrade  

## HW CLOCK
sudo nano /etc/modules  
adding this modules:
snd-bcm2835  
i2c-bcm2835  
i2c-dev  
rtc-ds1307  

sudo nano /boot/config.txt  
dtparam=i2c1=on  
dtparam=i2c_arm=on  

sudo nano /opt/pi4j/examples/feerbox-start.sh 
echo ds1307 0x68 > /sys/class/i2c-adapter/i2c-1/new_device  
sudo hwclock -s  
  
## Kismet
sudo apt-get install libncurses-dev  
sudo apt-get install libpcap-dev  
sudo apt-get install screen gpsd  
sudo apt-get install  tcpdump  
wget http://www.kismetwireless.net/code/kismet-2016-01-R1.tar.xz  
tar xf kismet-2016-01-R1.tar.xz  
cd kismet-2016-01-R1.tar.xz  
sudo ./configure  
sudo make install  

## Kismet 2013
sudo wget http://www.kismetwireless.net/code/kismet-2013-03-R1b.tar.gz  
sudo apt-get install screen ncurses-dev libpcap-dev tcpdump libnl-dev wireshark  
tar xfvz kismet-2013-03-R1b.tar.gz   
cd kismet-2013-03-R1b   
./configure   
make   
sudo make install suidinstall  