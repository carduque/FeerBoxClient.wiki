1. Update with feerbox web admin
- ssh to device
- sudo /etc/init.d/lighttpd start    
(if not working, try this: sudo service lighttpd start
- type "ifconfig" to know the IP
- Access to web admin with a normal browser


2. Update by command line:
- ssh to device
- cd /opt/FeerBoxClient/FeerBoxClient/scripts
- ./deploy.sh -w
- sudo reboot


Si es antiga

sudo apt-get update
sudo apt-get dist-upgrade
sudo touch /forcefsck
sudo reboot
cd /opt/FeerBoxClient/FeerBoxClient/scripts
sudo chmod 777 *
./deploy-feerbox.sh
sudo mkdir /opt/FeerBoxClient/FeerBoxClient/logs
sudo mkdir /opt/FeerBoxClient/FeerBoxClient/db
sudo sqlite3 /opt/FeerBoxClient/FeerBoxClient/db/feerboxclient.db 