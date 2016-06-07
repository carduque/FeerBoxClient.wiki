* Check config file
`sudo nano /opt/FeerBoxClient/FeerBoxClient/target/classes/config.properties`
* Test 5 buttons
* Check /opt/FeerBoxClient/FeerBoxClient/target/classes/feerbox-client.log
* check time on client
* check time stored in DB from answers  
**  sqlite3 /opt/pi4j/examples/feerbox2.db "select * from Answers order by id desc limit 5;"
* check code version
* check wifi spot
`sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`
* terminal is updating status
* delete feerbox2.db: clean-db.sh
* Update hardware clock:  
** sudo ntpd -gq  
** sudo hwclock -w  
* Delete old feerbox.log  
