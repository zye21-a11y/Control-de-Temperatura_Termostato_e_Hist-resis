P.Control-Temperatura-Histeresis

Este proyecto sustituye los termostatos mecánicos bimetálicos tradicionales por un sistema de control digital basado en el microcontrolador ESP32. Mide la temperatura ambiente mediante un divisor de tensión con termistor NTC de 10 kΩ, procesa la señal con el ADC de 12 bits (3.3V) y gestiona la conmutación de un relé electromecánico de 5V con etapa de potencia desacoplada BC547/BC337 y diodo flyback 1N4007. La información se muestra en una pantalla LCD 20x4 I2C.
La clave del firmware es la aplicación de un margen de histéresis por software (±1.0 °C) alrededor de los 22.0 °C de consigna, evitando el desgaste mecánico del relé por oscilaciones térmicas.
