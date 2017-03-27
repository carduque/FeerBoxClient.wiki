sudo apt-get install i2c-tools

sudo nano /boot/config.txt  
dtoverlay=i2c-rtc,ds1307


http://www.raspberrypi-spy.co.uk/2015/05/adding-a-ds3231-real-time-clock-to-the-raspberry-pi/