# Grupo 3: RoomSense

## Miembros y roles

El desarrollo es compartido: cada miembro es responsable de sus sensores/actuadores
de extremo a extremo (montaje, firmware, integración en la nube, dashboard y documentación),
por lo que todos participamos en todas las capas del sistema.
Además, cada miembro coordina un área para mantener la coherencia del conjunto.
La documentación de la Wiki es una responsabilidad común de todo el grupo.

| Miembro | Sensores/actuadores a cargo | Área que coordina |
|---|---|---|
| Federico Mahy (CEO) | Relé (calefacción), pulsador (modo) | Gestión del proyecto e integración |
| Manuel Estévez | Sensor de luz ambiental, sensor de gases (calidad del aire) | Firmware y comunicaciones MQTT |
| George Raynnier | Servo (ventanas), ultrasonidos (posición ventana) | Hardware y pruebas |
| Mohamed Said | PIR (presencia), LED (luz de la habitación) | Backend / Node-RED |
| Jorge Otero | Sensor SCD30 (CO₂, temperatura y humedad), pantalla | Frontend / dashboard |

**Responsabilidades comunes de todos los miembros:** desarrollo de sus componentes en todas
las capas, pruebas de sus componentes y documentación en la Wiki.
## Descripción del proyecto
RoomSense es un sistema IoT de control de la climatización para varias habitaciones de un recinto.
Cada habitación mide temperatura, humedad, calidad del aire (CO<sub>2</sub>), luz y presencia, y el sistema
decide de forma automática si ventilar (abriendo las ventanas) o calefactar, teniendo en cuenta
el clima exterior obtenido de una API meteorológica. Los datos se muestran en un dashboard y
en una pantalla local, y el modo (ventilar o calefactar) se puede cambiar manualmente con un pulsador.