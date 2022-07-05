# Implementación de Software
 

<p align="center">
    <img width="200" src=https://openthread.io/images/ot-contrib-espressif.png>
</p>

Una parte importante a escoger del proyecto es el lenguaje en el que se iba a programa el microcontrolador ESP32, siendo esta una decisión importante ya que el lenguaje permite y limita a su vez el alcance del proyecto. Como principales opciones se tenían Micropython y ESP IDF. Evaluando las capacidades de cada uno, se terminó eligiendo el lenguaje nativo de la ESP32, ESP IDF, ya que Micropython al tener una sintaxis más sencilla, no cuenta con la capacidad de programar Bluetooth BLE (Bluetooth Low Energy), siendo esta una de las principales características del proyecto por no decir que la fundamental.

De esta forma, se procede a investigar el uso de este lenguaje nativo basado en C, y el cual guarda muchas características similares de este. Las ventajas que incluye el programar el microcontrolador en este lenguaje es la gran cantidad de librerías existentes ya listas para esta, ya que estas fueron creadas específicamente por Espressif. Además usa el sistema operativo FreeRTOS, el cual permite la realización de diferentes tareas al mismo tiempo para aprovechar el doble núcleo de la ESP32.

De destacar se trabajó la librería de Classic BT, la cual permite la comunicación entre un dispositivo móvil y el chip ESP32 implementado en la placa PCB, siendo este tipo de comunicación la más básica y ,como su nombre lo dice, clásica que se puede encontrar permitiendo la transferencia de archivos y datos en general, además que es más simple de usar que la librería BLE, la cual incluye más componentes a tener en cuenta.

Esta sección de software la distribuimos en tres grandes partes; Audio y comunicación, Detección de accidentes mediante acelerómetro y funcionalidades de los botones.

## Detección de accidentes mediante acelerómetro.

```c
#include <stdio.h>
#include "driver/gpio.h"
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_log.h"
#include "freertos/timers.h"
#include "driver/adc.h"
#define led1 2
#define ledR 33
#define ledG 25
#define ledB 26
uint8_t led_level = 0;
static const char *tag = "Main";
TimerHandle_t xTimers;
int interval = 100;
int timerId = 1;
int posx = 0;
int posy = 0;
int posz = 0;

esp_err_t init_led(void);
esp_err_t blink_led(void);
esp_err_t set_timer(void);
esp_err_t set_adc(void);

void vTimerCallback(TimerHandle_t pxTimer)
{

    blink_led();
    posx = adc1_get_raw(ADC1_CHANNEL_4);
    posy = adc1_get_raw(ADC1_CHANNEL_7);
    posz = adc1_get_raw(ADC1_CHANNEL_6);

    ESP_LOGI(tag, "Pos x: %i Pos y: %i Pos z: %i", posx, posy, posz);

    if ((posx > 2400 || posx < 1800)&&(posy > 2400 || posy < 1800)&&(posz > 2000 || posz < 1400))
    
    {

            gpio_set_level(ledR, 1);
           
    
    }
    else
    {

        gpio_set_level(ledR, 0);
        gpio_set_level(ledG, 0);
        gpio_set_level(ledB, 0);
    }

}
void app_main(void)
{
    init_led();
    set_timer();
}

esp_err_t init_led(void)
{
    gpio_reset_pin(led1);
    gpio_set_direction(led1, GPIO_MODE_OUTPUT);

    gpio_reset_pin(ledR);
    gpio_set_direction(ledR, GPIO_MODE_OUTPUT);

    gpio_reset_pin(ledG);
    gpio_set_direction(ledG, GPIO_MODE_OUTPUT);

    gpio_reset_pin(ledB);
    gpio_set_direction(ledB, GPIO_MODE_OUTPUT);
    return ESP_OK;
}
esp_err_t blink_led(void)
{
    led_level = !led_level;
    gpio_set_level(led1, led_level);
    return ESP_OK;
}
esp_err_t set_timer(void)
{

    xTimers = xTimerCreate("Timer",                   // Just a text name, not used by the kernel.
                           (pdMS_TO_TICKS(interval)), // The timer period in ticks.
                           pdTRUE,                    // The timers will auto-reload themselves when they expire.
                           (void *)timerId,           // Assign each timer a unique id equal to its array index.
                           vTimerCallback             // Each timer calls the same callback when it expires.
    );

    if (xTimers == NULL)
    {
    }
    else
    {
        if (xTimerStart(xTimers, 0) != pdPASS)
        {
        }
    }
    return ESP_OK;
}
esp_err_t set_adc(void)
{
    return ESP_OK;

    adc1_config_channel_atten(ADC1_CHANNEL_4, ADC_ATTEN_DB_11);
    adc1_config_width(ADC_WIDTH_BIT_12);

    adc1_config_channel_atten(ADC1_CHANNEL_7, ADC_ATTEN_DB_11);
    adc1_config_width(ADC_WIDTH_BIT_12);

    adc1_config_channel_atten(ADC1_CHANNEL_6, ADC_ATTEN_DB_11);
    adc1_config_width(ADC_WIDTH_BIT_12);
}```
