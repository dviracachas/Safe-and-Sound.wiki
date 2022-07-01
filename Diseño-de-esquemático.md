# Consideraciones de la ESP32
Siendo el componente principal del proyecto, fue necesario revisar las especificaciones técnicas de la ESP32 y sus consideraciones de diseño, en donde, principalmente, se destaca el uso de resistencias de pull-up y botones a tierra en los pines de IO0 y EN, puesto que estos se usan para la programación del microcontrolador y, así mismo, se usan los pines de TX y RX de manera exclusiva con el programador. También se siguen recomendaciones de pines que deben permanecer flotantes durante el arranque y se comprueba que los pines escogidos para los periféricos son compatibles para sus determinados propósitos.
<p align="center">
    <img width="400" src=https://user-images.githubusercontent.com/70417923/176805285-fb76957c-822c-41b6-b4d5-30ede49070c5.png>
</p>

# Regulación de tensión
Se revisa el datasheet del LDO MCP1825T para seguir las recomendaciones del fabricante con respecto a los condensadores a usar en la entrada y salida del integrado. Para su alimentación, se implementa un switch que cumple función de encendido y apagado, y simultáneamiente, permite que el circuito pueda ser alimentado en el modo de programación (teniendo en cuenta que esto solo se hace antes de que un usuario final lo manipule). Finalmente, no se hace uso de los pines de apagado y de indicación de poder, pues en este caso dichas características realmente no resultan necesarias.
<p align="center">
    <img width="400" src=https://user-images.githubusercontent.com/70417923/176805498-ab8c5d3f-342d-4b03-bb26-05b95d288032.png>
</p>

# Cargador de batería
Se usa la configuración recomendada en el datasheet del MCP73831.
<p align="center">
    <img width="400" src=https://user-images.githubusercontent.com/70417923/176805551-7dc138ec-ec5b-4ae9-bcf0-b697faaf8b3e.png>
</p>

# Botones e interfaz de usuario
Se realizan circuitos antirrebote para los botones los cuales son conectados a pines GPIO disponibles, se emplea un Led de usuario con su respectiva resistencia para limitación de corriente y se conecta un potenciómetro a un pin con capacidad ADC para interpretar su resistencia variable.
<p align="center">
    <img width="400" src=https://user-images.githubusercontent.com/70417923/176805738-df32dd60-39cf-421d-a235-1a72e75d0b85.png>
</p>

# Conectores y periféricos
Se emplean conectores tipo socket siguiendo las recomendaciones de los fabricantes de los módulos y se hace revisión de los tipos de entradas/salidas para conectarlas adecuadamente a la ESP32.
<p align="center">
    <img width="600" src=https://user-images.githubusercontent.com/70417923/176805640-7eb7b904-72a1-49c2-be45-25ef32dc364b.png>
</p>

# Resultado final
<p align="center">
    <img width="800" src=https://user-images.githubusercontent.com/70417923/176805843-0e58529b-54d9-4ce2-845b-a48a3ac62c67.png>
</p>