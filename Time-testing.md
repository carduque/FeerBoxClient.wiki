
apt-get remove ntp


Not working:
* Check time status

timedatectl status

* Then disable it:
timedatectl set-ntp 0

Raspberry b+

sudo update-rc.d -f ntp remove

 dmesg|grep rtc

dmesg|grep i2c

