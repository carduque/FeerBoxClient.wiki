-- Know when client was started  
cat /opt/FeerBoxClient/FeerBoxClient/logs/feerbox-client.log | grep Started

-- Grep errors with 2 lines context  
cat /opt/FeerBoxClient/FeerBoxClient/logs/feerbox-client.log | grep -i error -C 2

