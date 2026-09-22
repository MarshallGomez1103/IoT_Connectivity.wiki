El protocolo que usamos entre los nodos y el gateway es MQTT ya que es el solicitado en clase pero igual si no hubiera sido solicitado seria el mismo ya que es bueno por que es ligero, rapido y eficiente.

Una ventaja de este es que lo podemos mandar por internet comun y corriente por TCP y con TLS asi que Llegua bien y cifrado.


## MQTT:

Los publisher son los SBC que representan Neusa, Tomine y Sisga los cuales envian los datos de los sensores.

El Broker es el SBC-Broker, el cual es el encargado de recibir y distribuir los mensajes MQTT.

EL Subscriber es el Dashboard que recibe todos esos datos (telemetria) y los nodos pueden recibir comandos de control

Los topicos que usamos son: sabanacentro/neusa/telemetria, sisga/telemetria y tomine/telemetria.

Y de nuevo, MQTT es adecuado porque es ligero lo cual es super importante, consume muy poco ancho de banda y es ideal porque facilita la comunicacion entre dispositivos IoT.
