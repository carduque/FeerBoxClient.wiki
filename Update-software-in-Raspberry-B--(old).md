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