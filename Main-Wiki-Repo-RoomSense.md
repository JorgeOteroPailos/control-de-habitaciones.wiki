# Grupo 3: RoomSense

## Miembros y roles
| Miembro | Rol | Responsabilidades | Sensores/actuadores |
|---|---|---|---|
| Federico Mahy | CEO – Gestión e integración | Planificación, reparto de tareas, control de plazos e integración entre capas | Relé (calefacción), pulsador (modo) |
| Manuel Estévez | Firmware edge | Programación de los ESP32, comunicación MQTT y formato de los mensajes | Sensor de temperatura y humedad, pantalla |
| George | Hardware y pruebas | Montaje y conexionado de sensores y actuadores, pruebas de extremo a extremo | Servo (ventanas), ultrasonidos (posición ventana) |
| Mohamed | Backend / Cloud | Flujos de Node-RED, lógica de control e integración de APIs | PIR (presencia), LED (luz de la habitación) |
| Jorge | Frontend y documentación | Dashboard y mantenimiento de la Wiki | Sensor de luz ambiental, sensor de gases (calidad del aire) |

## Descripción del proyecto
RoomSense es un sistema IoT de control de la climatización para varias habitaciones de un recinto.
Cada habitación mide temperatura, humedad, calidad del aire (CO<sub>2</sub>), luz y presencia, y el sistema
decide de forma automática si ventilar (abriendo las ventanas) o calefactar, teniendo en cuenta
el clima exterior obtenido de una API meteorológica. Los datos se muestran en un dashboard y
en una pantalla local, y el modo (ventilar o calefactar) se puede cambiar manualmente con un pulsador.