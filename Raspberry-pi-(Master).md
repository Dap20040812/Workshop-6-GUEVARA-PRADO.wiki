La raspberry pi toma el papel de master en este sistema i2c, el cual se encarga de recibir los datos obtenidos por el arduino y mandarlos a nuestro dashboard en thing speak, para esto se utilizó un script en python encargado de hacer la conexión y la lectura de datos, incluyendo el ajuste de los datos analógicos a un valor digital.

 
![image](https://github.com/Dap20040812/Workshop-6-GUEVARA-PRADO/assets/78450717/686197a9-de56-4b1e-ba06-9439a9af4437)


Para la conexión con thing speak se utilizó la librería de python correspondiente y se colocó las credenciales necesarias 

![image](https://github.com/Dap20040812/Workshop-6-GUEVARA-PRADO/assets/78450717/7d3741fb-c825-4d16-bc4b-84694f65c9c0)

Finalmente, se implementó un while que se encargara de leer los datos hasta que el programa sea detenido en intervalos de 1 segundo.

![image](https://github.com/Dap20040812/Workshop-6-GUEVARA-PRADO/assets/78450717/3b31ffbc-de3c-44e8-92a5-d121c693e267)
