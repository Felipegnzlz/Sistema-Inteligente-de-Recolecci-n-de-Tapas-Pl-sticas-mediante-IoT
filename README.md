# Sistema Inteligente de Recolección de Tapas Plásticas mediante IoT

En este repositorio se encuentra la documentación y el código fuente necesarios para el desarrollo del proyecto de Ingeniería Electrónica de la Unidad Central del Valle del Cauca (UCEVA). Este proyecto consiste en el diseño e implementación de un sistema automatizado para la recolección de tapas plásticas, integrando tecnologías de electrónica embebida, comunicación inalámbrica LoRaWAN e Internet de las Cosas (IoT).

El sistema utiliza un ESP32 Heltec para controlar el proceso de recolección, realizar el conteo de tapas, medir el peso acumulado y gestionar un mecanismo de dosificación de premios. Los datos obtenidos son transmitidos mediante LoRaWAN hacia una plataforma IoT que permite su procesamiento, almacenamiento y visualización remota.

El proyecto integra los siguientes componentes y tecnologías:

- *ESP32 Heltec* para procesamiento de información, adquisición de datos y control del sistema.
- *Sensor infrarrojo* para detección y contabilización de tapas plásticas.
- *Celda de carga y módulo HX711* para medición del peso del material recolectado.
- *Servomotor* para controlar el mecanismo de dosificación de premios.
- *Pantalla LCD 16x2* para visualización local de las variables del sistema.
- *LoRaWAN* para transmisión inalámbrica de información.
- *Dragino LPS8N* como gateway de comunicación LoRaWAN.
- *The Things Network (TTN)* para gestión de dispositivos y recepción de datos.
- *Node-RED* para procesamiento, integración y gestión de información.
- *InfluxDB* para almacenamiento de datos históricos y variables de operación.
- *AWS EC2* para despliegue de los servicios en la nube.
- *Telegram Bot* para generación de alertas cuando el sistema supera el 80 % de su capacidad.

# Hardware requerido

- ESP32 Heltec Wireless Stick V3.
- Sensor infrarrojo para detección de tapas.
- Celda de carga.
- Módulo amplificador HX711.
- Servomotor de 180°.
- Pantalla LCD 16x2.
- Pulsadores para control de funciones.
- Indicadores LED RGB.
- Gateway LoRaWAN Dragino LPS8N.
- Fuente de alimentación adecuada para los componentes electrónicos.
- Antena LoRa compatible con el dispositivo Heltec.

# Conexiones

# ESP32 Heltec

El ESP32 Heltec funciona como unidad principal de procesamiento y control del sistema. Se encarga de adquirir las señales de los sensores, controlar los actuadores y transmitir la información mediante LoRaWAN.

# Celda de carga y módulo HX711

- DT (DOUT) del HX711 a GPIO 19.
- SCK del HX711 a GPIO 47.
- VCC a alimentación compatible con el módulo.
- GND a GND.
- Celda de carga conectada a las entradas correspondientes del HX711.

# Sensor infrarrojo

- Salida digital del sensor a GPIO 45.
- VCC a alimentación compatible con el sensor.
- GND a GND.

# Pantalla LCD 16x2

- RS a GPIO 1.
- E a GPIO 2.
- D4 a GPIO 3.
- D5 a GPIO 21.
- D6 a GPIO 33.
- D7 a GPIO 34.

# Indicadores LED

- LED azul a GPIO 38.
- LED verde a GPIO 36.
- LED rojo a GPIO 37.
- LED blanco a GPIO 35.

# Software requerido

- *Arduino IDE* para programación del ESP32.
- *Heltec ESP32 Dev-Boards* para soporte de la placa.
- *HX711* para lectura de la celda de carga.
- *ESP32Servo* para control del servomotor.
- *LiquidCrystal* para gestión de la pantalla LCD.
- *Preferences* para almacenamiento de variables en memoria no volátil.
- *Node-RED* para procesamiento y gestión de datos.
- *InfluxDB* para almacenamiento de información.
- *The Things Network* para gestión de la comunicación LoRaWAN.

# Funcionamiento del sistema

El sistema detecta cada tapa plástica que ingresa al dispositivo mediante un sensor infrarrojo, incrementando el contador de unidades recolectadas. Simultáneamente, la celda de carga permite registrar el peso acumulado del material.

Mediante un mecanismo controlado por servomotor se realiza la dosificación de premios, de acuerdo con una probabilidad configurada en el firmware.

La información de tapas, premios y peso es transmitida mediante paquetes LoRaWAN hacia The Things Network. Posteriormente, Node-RED procesa los datos y los almacena en InfluxDB para su consulta y visualización.

El sistema también permite generar ciclos de recolección, almacenar los registros correspondientes y enviar notificaciones mediante Telegram cuando se supera el 80 % de la capacidad establecida.

# Autores

Proyecto desarrollado en el programa de Ingeniería Electrónica de la Unidad Central del Valle del Cauca (UCEVA) por los estudiantes Jose Alejandro Gonzalez Escobar y Andres Felipe Gonzalez Villegas.
