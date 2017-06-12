sudo apt-get install i2c-tools

sudo nano /boot/config.txt  
dtoverlay=i2c-rtc,ds1307


http://www.raspberrypi-spy.co.uk/2015/05/adding-a-ds3231-real-time-clock-to-the-raspberry-pi/


http://raspberrypi.stackexchange.com/questions/9791/how-can-i-automatically-update-the-hwclock-with-ntp-when-i-have-internet-connect

date  
sudo hwclock -r  
sudo ntpdate-debian  
sudo hwclock -w  
sudo hwclock -r  
date  


sudo systemctl start systemd-timesyncd  