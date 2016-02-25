cd /opt/FeerBoxClient/FeerBoxClient/  

sudo git fetch origin  
sudo git reset --hard origin/master  

sudo mvn clean  
sudo mvn install -Dmaven.test.skip=true      

sudo mvn clean install

//copy new libs from pom.xml from /root/.m2/repository to /opt/pi4j/lib  
sudo cp src/main/resources/config.properties target/classes/   
sudo nano target/classes/config.properties  

sudo reboot  
sudo chmod 777 /opt/pi4j/examples/feerbox2.db  