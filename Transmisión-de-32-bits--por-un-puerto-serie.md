# Introducción
Cuando se mida el ancho de un pulso, vamos a obtener una palabra de 32 bits (8+8+8+8) que más tarde querremos enviar por un puerto serie con el objetivo de emplear un programa terminal serie o un programa a medida realizado en processing para obtener los datos en ms, ns, sg ... o convertirlo a la unidad de medida deseada (velocidad, metros...)

Como primer parte del proyecto vamos a mostrar un módulo que hemos llamado "Send32.Ice" que se encargará de serializar los 32 bits que recibe como dato por el puerto serie cada vez que se introduzca un "tic" de inicio que desencadenará el envio serie de los 32 bits.

El patillaje general del módulo es el siguiente:

![Send32.ice](./fotos/02_Send32.png)

Podemos ver con un poco más de detalle las partes de que se compone el módulo:

![Detalles Send32.ice] (./fotos/02_ModuloSend32.png)


