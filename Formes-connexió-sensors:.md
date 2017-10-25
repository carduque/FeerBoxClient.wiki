**Formes connexió sensors:**

Tuto Onrom pàg. 41 moltes de les diferents formes de connectar i alimentar un sensor, amb esquemes de 2 fils a relé, 3 fils, 4 fils...:
https://es.slideshare.net/IvanRocanlover281107/sensores-15345193

Per connectar els retroreflectors xinesos amb 5 cables amb sortida de relé:
imatge

Un relé no te polaritat:
http://www.forosdeelectronica.com/f27/polaridades-rele-53609/

Un relé és un circuit...

**Connexió a 2 fils**:

Com diu la imatge és un relé d'estat sòlit de corrent alterna Ca o contínua CC. L'alimentació es fa amb sèrie amb la carga i te un contacte normalment obert NO. La alimentació va de 15v. a 250v. en cc o ca.
http://controlreal.com/es/cr-content/uploads/2015/10/Dos-hilos.png
https://image.slidesharecdn.com/sensores-121125231503-phpapp01/95/sensores-41-638.jpg?cb=1353885668
Els seus inconvenients i avantatges:
https://image.slidesharecdn.com/sensores-121125231503-phpapp01/95/sensores-42-638.jpg?cb=1353885668

Com hem dit el corrent de la font d'alimentació circula per la carega i aquest corrent pot ser suficient per activar l'entrada de per exemple un autòmat. Si activem l'entrada de la nostra rpi per tensió potser això no ens afectarà. Com diu a la pàg. 28 de la presentació, podrien fer-lo funcionar interposant un relé que requereix de corrents més altes i no saltaria amb els corrents tan baixos.
https://es.slideshare.net/ford81/teroria-de-sensores

Com calcular el circuit:
http://controlreal.com/es/conexion-a-dos-y-tres-hilos-sensores-digitales/

En aquest també fan servir un relé:
http://dircasa-calora.blogspot.com.es/2011/09/como-conectar-un-sensor-de-dos-hilos-ac.html#.WfC2TeSkL9A

Segons manual Schneider:
Estos aparatos se alimentan en serie con la carga solicitada. Por tal motivo
están  expuestos  a:
- una corriente de fuga (en estado abierto),
- una tensión residual (en estado cerrado).
En a,  deben  respetarse  las  polaridades  de  conexión  de  los  aparatos
polarizados.
Para los aparatos no polarizados, las polaridades de conexión y la posición
de la carga del lado + o - resultan indiferentes.
Ventajas:
-  Conexión  en  serie  como  interruptores  de  posición  mecánicos.
-  En  c  y z,  conexión  indiferente  en  entradas  de  lógica  positiva  (PNP)  o
negativa  (NPN).  No  existe  peligro  de  conexión  incorrecta.
Pero:
se recomienda comprobar la posible influencia de la corriente de fuga y de la
tensión  residual  en  el  elemento  de  entrada  (umbrales  de  accionamiento  y
desaccionamiento).




