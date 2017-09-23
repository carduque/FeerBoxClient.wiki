
Mirar que la propietat de weather estigui a true.

Per mirar si hi ha temperatures a la BD:
sqlite3 /opt/FeerBoxClient/FeerBoxClient/db/feerboxclient.db "select count(*) from weathersensor;"


Mirar el log del weathersensor:
cat /opt/FeerBoxClient/FeerBoxClient/logs/temhum.log


cd /opt/FeerBoxClient/FeerBoxClient/scripts/temperatura-humidity/
sudo python temhum.py

Compra en:
https://www.electronicaembajadores.com/es/Productos/Detalle/SSHUDHT22/sensores/sensores-de-humedad-agua-/sensor-de-humedad-y-temperatura-dht22-am2302-

Al log ha de sortir
2017-09-18 11:49:14 DEBUG WeatherSensorRegister:16 - Weather sensor enabled
2017-09-20 15:59:02 DEBUG InformationServerRegister:52 - Going to update weather data 4