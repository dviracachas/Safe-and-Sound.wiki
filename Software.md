# Implementación de Software
 
_Librerías diferentes/especiales_

Una parte importante a escoger del proyecto es el lenguaje en el que se iba a programa el microcontrolador ESP32, siendo esta una decisión importante ya que el lenguaje permite y limita a su vez el alcance del proyecto. Como principales opciones se tenían Micropython y ESP IDF. Evaluando las capacidades de cada uno, se terminó eligiendo el lenguaje nativo de la ESP32, ESP IDF, ya que Micropython al tener una sintaxis más sencilla, no cuenta con la capacidad de programar Bluetooth BLE (Bluetooth Low Energy), siendo esta una de las principales características del proyecto por no decir que la fundamental.

![espressif](https://openthread.io/images/ot-contrib-espressif.png)

De esta forma, se procede a investigar el uso de este lenguaje nativo basado en C, y el cual guarda muchas características similares de este. Las ventajas que incluye el programar el microcontrolador en este lenguaje es la gran cantidad de librerías existentes ya listas para esta, ya que estas fueron creadas específicamente por Espressif. Además usa el sistema operativo FreeRTOS, el cual permite la realización de diferentes tareas al mismo tiempo para aprovechar el doble núcleo de la ESP32.
