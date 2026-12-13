# Grupo 3: RoomSense

## Miembros y roles

El desarrollo es compartido: cada miembro es responsable de sus sensores/actuadores
de extremo a extremo (montaje, firmware, integración en la nube, dashboard y documentación),
por lo que todos participamos en todas las capas del sistema.
Además, cada miembro coordina un área para mantener la coherencia del conjunto.
La documentación de la Wiki es una responsabilidad común de todo el grupo.

| Miembro | Nodo IoT a cargo | Área que coordina |
|---|---|---|
| Federico Mahy (CEO) | Nodo 2: presencia (PIR) + luz (LED de 3 W) | Gestión del proyecto e integración |
| Manuel Estévez | Nodo 1: pantalla LCD | Firmware y comunicaciones MQTT |
| George Raynnier | Nodo 4: ventana (servo SG90 + sensor de efecto Hall) | Hardware y pruebas |
| Mohamed Said | Nodo 5: calefacción (relé) + pulsador de modo | Backend / Node-RED |
| Jorge Otero | Nodo 3: calidad del aire y luz (SCD30 + BH1750) | Frontend / dashboard |

El detalle de cada nodo está en la página [P2 – Nodos IoT](P2-Nodos-IoT).

**Responsabilidades comunes de todos los miembros:** desarrollo de sus componentes en todas
las capas, pruebas de sus componentes y documentación en la Wiki.

**Roles flexibles:** el reparto anterior es orientativo. Si un área o un componente necesita
más personal en algún momento del proyecto, cualquier miembro puede pasar a apoyarla, siempre
en coordinación con el responsable de esa área y con el resto del grupo, para que la carga de
trabajo esté equilibrada y el proyecto avance sin bloqueos.

## Descripción del proyecto
RoomSense es un sistema IoT de control de la climatización para varias habitaciones de un recinto.
Cada habitación mide temperatura, humedad, calidad del aire (CO<sub>2</sub>), luz y presencia, y el sistema
decide de forma automática si ventilar (abriendo las ventanas) o calefactar, teniendo en cuenta
el clima exterior obtenido de una API meteorológica. Los datos se muestran en un dashboard y
en una pantalla local, y el modo (ventilar o calefactar) se puede cambiar manualmente con un pulsador.

## Sensores y actuadores

### Sensores

| Variable medida | Componente | Interfaz | Referencia / Observaciones |
|---|---|---|---|
| Temperatura | SCD30 | I²C | Usado en otra materia. Un solo módulo mide las tres variables |
| Humedad relativa | SCD30 | I²C | (mismo módulo) |
| CO₂ | SCD30 | I²C | (mismo módulo) |
| Luz interior | BH1750 | I²C | Usado en otra materia. **Alternativa:** sensor nº 21 de la lista del kit |
| Presencia | Sensor PIR | Digital | Sensor nº 18 de la lista del kit |
| Cambio de modo (ventilar / calefacción) | Pulsador | Digital | Posición 7 de la lista del kit |
| Posición de las ventanas (abierta / cerrada) | Sensor de efecto Hall | Digital | Sensor nº 12 de la lista del kit |

### Fuentes de datos externas

| Dato | Fuente | Observaciones |
|---|---|---|
| Clima exterior | API de OpenWeatherMap | Condiciones meteorológicas actuales |
| Hora local | Reloj del sistema (zona `Europe/Madrid`) | Se calcula en Node-RED |

### Actuadores

| Función | Componente | Control | Referencia / Observaciones |
|---|---|---|---|
| Luz de la habitación | LED de 3 W | PWM | Simula la iluminación. 3.º en la lista del kit |
| Apertura / cierre de ventanas | Servomotor SG90 (9 g) | PWM | Posición 45 de la lista del kit |
| Calefacción | Módulo de relé simple | Digital | Project 38: Single Relay |
| Pantalla con resumen de datos | Pantalla LCD | — | Project 47: LCD Display |

## Prácticas
- [P1 – Arquitectura Cloud con Node-RED](P1-Arquitectura-Cloud)
- [P2 – Nodos IoT](P2-Nodos-IoT)
- [P3 – Cloudlet (Edge Computing)](P3-‐-Cloudlet)
- [P4 – Fog Computing](P4-Fog)