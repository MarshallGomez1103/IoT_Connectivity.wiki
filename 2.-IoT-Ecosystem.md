Los dispositivos que estamos simulando en packet tracer son una SoC y un router que nos permite la comunicacion inalambrica, ya que estamos simulando una esp32 con lora.

La funcion de cada nodo diferente es recopilar la misma informacion que consiste en las variables ambientales y comunicarla hacia el web server principal para luego ahi mostrarla en el Dashboard.

En Cisco usamos muchos gateways ya que en ves de routers (usamos routers porque no estan las antenitas) vamos a usar antenas de NB-IoT o LTeM.

El sistema esta conectado a internet por medio de MQTTS la cual es MQTT pero usando TLS para un handshake seguro.

La idea principal detras del plan es que el servidor que va a tener el MQTT es Mosquitto.

Nuestro usuario final es la alcaldia la cual ya esta previamente autorizada para poder ver el dashboard


FOOOOOOOOOOOOOOOOOOOTOOOOOOOOOOOOOOOOOOOOOOOOOO