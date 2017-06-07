Kill java process (top)  
sudo apt-get update  
sudo apt-get dist-upgrade  
sudo touch /forcefsck  
sudo reboot  
cd /opt/FeerBoxClient/FeerBoxClient/scripts  
sudo chmod 777 *  
./deploy-feerbox.sh  
sudo mkdir /opt/FeerBoxClient/FeerBoxClient/logs  
sudo mkdir /opt/FeerBoxClient/FeerBoxClient/db  
sudo sqlite3 /opt/FeerBoxClient/FeerBoxClient/db/feerboxclient.db ""  