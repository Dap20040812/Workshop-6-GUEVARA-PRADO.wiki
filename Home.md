El siguiente workshop muestra una solución de monitore de temperatura utilizando un sensor analógico conectado a un Arduino y una Raspberry Pi para recopilar y visualizar los datos. La comunicación entre el Arduino y la Raspberry Pi se llevará a cabo a través del protocolo I2C, permitiendo una transferencia de información entre los dispositivos.

El sensor de temperatura conectado al Arduino proporcionará lecturas analógicas de la temperatura ambiente, que luego serán transmitas a la Raspberry Pi a través del bus I2C. En la Raspberry Pi, se procesarán y mostrarán loas lecturas de temperatura en tiempo real, enviándolas a un dashboard de ThingSpeak.

El proceso que se realizó se puede observar en el siguiente diagrama:

<img width="693" alt="image" src="https://github.com/Dap20040812/Workshop-6-GUEVARA-PRADO/assets/78450717/a9a51941-10fe-4805-8393-9e66a1b0e6ed">

