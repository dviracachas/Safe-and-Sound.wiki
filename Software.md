# Implementación de Software
 

<p align="center">
    <img width="200" src=https://openthread.io/images/ot-contrib-espressif.png>
</p>

Una parte importante a escoger del proyecto es el lenguaje en el que se iba a programa el microcontrolador ESP32, siendo esta una decisión importante ya que el lenguaje permite y limita a su vez el alcance del proyecto. Como principales opciones se tenían Micropython y ESP IDF. Evaluando las capacidades de cada uno, se terminó eligiendo el lenguaje nativo de la ESP32, ESP IDF, ya que Micropython al tener una sintaxis más sencilla, no cuenta con la capacidad de programar Bluetooth BLE (Bluetooth Low Energy), siendo esta una de las principales características del proyecto por no decir que la fundamental.

De esta forma, se procede a investigar el uso de este lenguaje nativo basado en C, y el cual guarda muchas características similares de este. Las ventajas que incluye el programar el microcontrolador en este lenguaje es la gran cantidad de librerías existentes ya listas para esta, ya que estas fueron creadas específicamente por Espressif. Además usa el sistema operativo FreeRTOS, el cual permite la realización de diferentes tareas al mismo tiempo para aprovechar el doble núcleo de la ESP32.

De destacar se trabajó la librería de Classic BT, la cual permite la comunicación entre un dispositivo móvil y el chip ESP32 implementado en la placa PCB, siendo este tipo de comunicación la más básica y ,como su nombre lo dice, clásica que se puede encontrar permitiendo la transferencia de archivos y datos en general, además que es más simple de usar que la librería BLE, la cual incluye más componentes a tener en cuenta.

Esta sección de software la distribuimos en tres grandes partes; Audio y comunicación, Detección de accidentes mediante acelerómetro y funcionalidades de los botones.

## Detección de accidentes mediante acelerómetro.
