# Introducción
Cuando se mida el ancho de un pulso, vamos a obtener una palabra de 32 bits (8+8+8+8) que más tarde querremos enviar por un puerto serie con el objetivo de emplear un programa terminal serie o un programa a medida realizado en processing para obtener los datos en ms, ns, sg ... o convertirlo a la unidad de medida deseada (velocidad, metros...)

Como primer parte del proyecto vamos a mostrar un módulo que hemos llamado "Send32.Ice" que se encargará de serializar los 32 bits que recibe como dato por el puerto serie cada vez que se introduzca un "tic" de inicio que desencadenará el envio serie de los 32 bits.

El patillaje general del módulo es el siguiente:

![Send32.ice](./fotos/02_Send32.png)

Podemos ver con un poco más de detalle las partes de que se compone el módulo:

![Detalles Send32.ice](./fotos/02_ModuloSend32.png)

### Descripción:  

En a,b,c,d tenemos 32 bits que queremos transmitir por el puerto serie cada vez que se detecta un Tic ( flanco de subida-bajada del ancho del periodo del reloj de 12Mhz ).  

Cada vez que se recibe un "tic" por "TicStart" el biestable RS cambia a "1" habilitando el contador de 2 bits que nos hará el control de la multiplexación de los 4 bytes a enviar.Una vez el contador se desborde,osea, vuelva a cero, el biestable RS se reseteará y dejará deshabilitado el contador. 

Se crea un módulo que producirá un cambio de estado ( de 0 a 1, de 1 a 0 ... ) cada vez que el contador se incremente con la excepción de cuando cambie de 3 a 0 (desbordamiento) ya que no habrán más datos a enviar (multiplexar), el cambio de estado será aprovechado por un bloque detector de cambio de estado para producir un "tic" al módulo transmisor serie cada vez que hay un cambio, provocando así el envio de cada uno de los datos por el puerto serie.

Se aprovecha señal "done" del puerto serie para incrementar el contador (multiplexar al siguiente dato a enviar ) y cambiar de estado en el módulo detector de cambio de estado para que transmita el siguiente dato si queda algún dato por enviar.
