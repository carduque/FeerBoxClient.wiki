# Things needs to be installed
1. Configure wifi
2. Java
3. Maven
4. Git
5. SQLITE
6. RTC
sudo nano /etc/rc.local
`echo ds1307 0x68 > /sys/class/i2c-adapter/i2c-1/new_device`
`sudo hwclock -s`
`date`
`exit 0`

7. FeerboxStart at booting time

# Real steps
1. Write image raspbian Jessie 4.4 to device
