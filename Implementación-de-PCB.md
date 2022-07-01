# Diseño
Una vez se definieron los componentes a usar y se establecieron sus conexiones en el esquemático de Kicad se procedió a realizar el diseño físico del circuito mediante una PCB de 2 capas. Cabe recordar que es importante mantener el circuito lo más pequeño posible a pesar de que sea un prototipo, dada su naturaleza portátil y el ambiente comercial en el que se encuentra. Dicho esto, se realiza un diseño rectangular con el ancho mínimo requerido para la ESP32, su antena y espacio para los módulos escogidos teniendo en cuenta su orientación de manera que los periféricos que necesitan flexilibilidad (micrófono y bocina) puedan ser manipulados por el usuario final para su ubicación dentro del casco. Con estos objetivos en mente y teniendo en cuenta limitaciones de diferentes fabricantes, se trazan las conexiones entre los componentes procurando evitar caminos muy largos y usando todo el espacio sobrante de la placa como una zona GND. De esta manera se llega al siguiente diseño:

<p align="center">
    <img width="600" src=https://user-images.githubusercontent.com/70417923/176798897-cff995a4-e0f9-43ef-b21b-4ff01728e22c.png>
    <img width="600" src=https://user-images.githubusercontent.com/70417923/176799085-66c3ecdc-9f36-47d6-855b-50c9d83ad603.png>
</p>

# Fabricación
## Impresión de la PCB
En nuestro caso, se usó el servicio online de JLCPCB, para ello, se generan los archivos Gerber desde Kicad y se cargan en su sitio web como se muestra en la siguiente imagen:
<p align="center">
    <img width="800" src=https://user-images.githubusercontent.com/70417923/176799868-5d413743-e9c6-4307-92f1-08909ea5245e.png>
</p>
Este proceso costó alrededor de $8 con el envío y, al encargar el pedido, se tenía presupuestado que la placa llegara entre 16 y 24 días hábiles, por fortuna, este tiempo fue finalmente de 12 días hábiles lo que nos permitió continuar más rápidamente con otros aspectos del proyecto.

## Integración de componentes
Una vez se tuvo la placa, se buscaron los módulos y componentes SMD en el mercado colombiano, en el cual se encontraron ciertas limitaciones como no encontrar el conector JST escogido así como algunos valores de resistencias, sockets con más pines de los necesarios y componentes cuya huella fue diferente a la prevista. Para ello, se encontraron soluciones como prescindir del conector, usar valores de resistencias comerciales para los divisores de tensión, cortar los sockets y  hacer uso de conductores extra dentro de la placa, siendo este el resultado final de la soldadura:
<p align="center">
    <img width="800" src=https://user-images.githubusercontent.com/70417923/176802046-4e46f8d6-a72d-4115-b975-8d537f18d0d4.png>
</p>
