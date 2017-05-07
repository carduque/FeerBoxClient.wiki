* Check config file
`sudo nano /opt/FeerBoxClient/FeerBoxClient/target/classes/config.properties`
* Test 5 buttons
* Check tail -f /opt/FeerBoxClient/FeerBoxClient/logs/feerbox-client.log
* Check tail -f /opt/FeerBoxClient/FeerBoxClient/logs/macs.log
* check time on client
* check time stored in DB from answers  
**   sqlite3 /opt/FeerBoxClient/FeerBoxClient/db/feerboxclient.db "select * from Answers order by id desc limit 5;"
* check sniffing MACS
**  sqlite3 /opt/FeerBoxClient/FeerBoxClient/db/feerboxclient.db "select * from MACS order by id desc limit 10;"
* check code version
* check wifi spot
`sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`
* terminal is updating status
* delete feerbox2.db: clean-db.sh
* Update hardware clock:  
** sudo ntpd -gq  
** sudo hwclock -w  
* Delete old feerbox.log  
* Delete macs.log
* tail /var/log/syslog -n 50
* dmesg -l err,warn
* Check timezone:  timedatectl 
* feerbox admin is up and running