# Implementación de Hardware

## Componentes empleados

### ESP32
El System on Chip (SoC) seleccionado para trabajar en el proyecto es el denominado y conocido ESP32, el cual es fabricado por la empresa Espressif y ofrece versatilidad al momento de su uso, debido a que puede ser trabajado en diferentes lenguajes de programación, como lo son Arduino, Micropython y C.
Este chip nos otorga además una herramienta clave para el desarrollo de Safe & Sound, el cual es la implementación de la tecnología Bluetooth. A continuación se puede observar una imagen del chip en cuestión.

<img src="https://user-images.githubusercontent.com/47614558/173198692-b1e50e6a-1d69-428c-9be1-3c510affa25c.jpg" width="150">


El proyecto se dividirá en 4 partes, desde donde se abordará y se empezará a trabajar:
* Comunicación Bluetooth
* Acelerómetro
* Interfaz
* Caja

### Comunicación Bluetooth
_Insertar acerca del tema (Microfono, parlante, Bluetooth)_

### Acelerómetro
_Insertar acerca del tema (Funcionamiento del acelerómetro)_

### Interfaz
Para poder controlar las diferentes funcionalidades que tiene el dispositivo, se usarán pulsadores SMD sobre la placa PCB mostrados a continuación, los  cuales tienen el poder de controlar la conexión Bluetooth, el reinicio del dispositivo en dado caso, y un botón multiuso para la conexión con el celular para, por ejemplo, controlar la música.
<img src="https://user-images.githubusercontent.com/47614558/173197910-a327c09d-fc7b-4406-8fc0-187ad62118f6.PNG" width="150">
<img src="https://user-images.githubusercontent.com/47614558/173197911-b2592da1-8276-4eb9-a8dc-3fed8646f97d.PNG" width="150">

Así mismo, se puede observar en la imagen anterior de la parte derecha, el interruptor a usar para el encendido y apagado del sistema completo. De igual manera, se contará con un LED que avisará al usuario, dependiendo de la frecuencia con que se ilumine, diferentes funciones que se estén ejecutando, sobretodo relacionadas con la conexión Bluetooth.

## Implementación de PCB
### Diseño
Una vez se definieron los componentes a usar y se establecieron sus conexiones en el esquemático de Kicad se procedió a realizar el diseño físico del circuito mediante una PCB de 2 capas. Cabe recordar que es importante mantener el circuito lo más pequeño posible a pesar de que sea un prototipo, dada su naturaleza portátil y el ambiente comercial en el que se encuentra. Dicho esto, se realiza un diseño rectangular con el ancho mínimo requerido para la ESP32, su antena y espacio para los módulos escogidos teniendo en cuenta su orientación de manera que los periféricos que necesitan flexilibilidad (micrófono y bocina) puedan ser manipulados por el usuario final para su ubicación dentro del casco. Con estos objetivos en mente y teniendo en cuenta limitaciones de diferentes fabricantes, se llega al siguiente diseño:

<p align="center">
    <img width="600" src=https://user-images.githubusercontent.com/70417923/176798897-cff995a4-e0f9-43ef-b21b-4ff01728e22c.png>
    <img width="600" src=https://user-images.githubusercontent.com/70417923/176799085-66c3ecdc-9f36-47d6-855b-50c9d83ad603.png>
</p>

### Fabricación
En nuestro caso, se usó el servicio online de JLCPCB, para ello, se generan los archivos Gerber desde Kicad y se cargan en su sitio web como se muestra en la siguiente imagen:
<p align="center">
    <img width="800" src=https://user-images.githubusercontent.com/70417923/176799868-5d413743-e9c6-4307-92f1-08909ea5245e.png>
</p>
Este proceso costó alrededor de $8 con el envío y, al encargar el pedido, se tenía presupuestado que la placa llegara entre 16 y 24 días hábiles, por fortuna, este tiempo fue finalmente de 12 días hábiles lo que nos permitió continuar más rápidamente con otros aspectos del proyecto.

Una vez se tuvo la placa, se buscaron los módulos y componentes SMD en el mercado colombiano, en el cual se encontraron ciertas limitaciones como no encontrar el conector JST escogido así como algunos valores de resistencias, sockets con más pines de los necesarios y componentes cuya huella fue diferente a la prevista. Para ello, se encontraron soluciones como prescindir del conector, usar valores de resistencias comerciales para los divisores de tensión, cortar los sockets y  hacer uso de conductores extra dentro de la placa, siendo este el resultado final de la soldadura:
<p align="center">
    <img width="800" src=https://user-images.githubusercontent.com/70417923/176802046-4e46f8d6-a72d-4115-b975-8d537f18d0d4.png>
</p>


## Caja 

_Insertar acerca del tema (Diseño de la caja)_