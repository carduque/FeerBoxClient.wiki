* Install tuptime:
cd /opt/FeerBox/FeerBox  
sudo git clone https://github.com/rfrail3/tuptime.git  
cd tuptime  
sudo sh tuptime-install.sh  

* Fix corrupted systemfile
sudo touch /forcefsck  
sudo reboot  