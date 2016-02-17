cd /opt/FeerBoxClient/FeerBoxClient/  
A 
sudo git fetch  
sudo git reset --hard  
B
sudo git fetch origin  
sudo git reset --hard origin/master  

sudo mvn clean  
sudo mvn install    
sudo cp src/main/resources/config.properties target/classes/   
sudo nano target/classes/config.properties  

sudo reboot
