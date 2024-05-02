# Funcionamiento
En este workshop, el Arduino actúa como el dispositivo “esclavo”, encargado de leer la temperatura del entorno mediante un sensor analógico y luego comunicar esta información a una Raspberry Pi a través del protocolo I2C.

Para la implementación se inicio conectando el sensor de temperatura TM35 el cual da una señal analógica. Este se conecto a el pin A0 del Arduino, a 5V y a ground como se ve en la siguiente imagen.

![image](https://github.com/Dap20040812/Workshop-6-GUEVARA-PRADO/assets/78441763/6db0ef94-0a99-41b7-8ddb-a8814aaa468f)
[1]

Ahora bien, para conectar el Arduino a la Raspberry Pi por el protocolo I2C se utilizo los pines A4 y A5 los cuales se conectaron a otros pines en la Raspberry Pi, además se conectó un pin de ground del Arduino a uno del Raspberry Pi para tener un polo a tierra en común entre ambos dispositivos. Esta conexión se puede ver ejemplificada de mejor manera con la siguiente imagen.

![image](https://github.com/Dap20040812/Workshop-6-GUEVARA-PRADO/assets/78441763/fb7401e2-b279-46ff-8baf-f1da8d53b42d)
[2]

Finalmente, una vez teniendo todo conectado se prosiguió con el código del Arduino, para esto se importó la biblioteca Wire la cual es necesaria para la comunicación. Luego se tuvo que definir la dirección del Arduino la cual fue “0x04”, básicamente esta dirección es la que usó la Raspberry Pi para comunicarse con el Arduino a través del bus I2C. Después se procedió a inicializar la comunicación en el método setup para que finalmente en el método “requestEvent” lea la temperatura del sensor analógico y lo manda a la Raspberri Pi.

# Documentación
Inicilamente se puede ver como se definió la dirección del arduino y se importó la biblioteca de I2C

![image](https://github.com/Dap20040812/Workshop-6-GUEVARA-PRADO/assets/78441763/69f216fc-7ba7-46e7-92c3-a7096b8bb9f3)

Se inicializa la variable del pin donde se conectó el sensor de temperatura, que en este caso fua A0

![image](https://github.com/Dap20040812/Workshop-6-GUEVARA-PRADO/assets/78441763/22a930e0-555c-4bb4-8e95-b8fc451bf9ba)

Se inicializa la conexión con la raspberry pi indicando la dirección que debe tomar, e indica que función va a ejecutar.

![image](https://github.com/Dap20040812/Workshop-6-GUEVARA-PRADO/assets/78441763/b6a215ec-7649-40f0-8bfc-ce4d5df5550b)

Finalmente se crea el metodo requestEvent el cual se puso en el setup del wire para que este metodo se ejecute y mande la información que se requiere. Básicamente en el método se lee el pin analogico A0 donde esta conectado el sendor y con el metodo de Wire.write() manda la información a la raspberry pi.

![image](https://github.com/Dap20040812/Workshop-6-GUEVARA-PRADO/assets/78441763/bc5c04aa-76d0-42fe-b451-7ce5bbabb869)

