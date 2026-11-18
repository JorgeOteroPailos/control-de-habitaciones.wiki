# P1 – Arquitectura Cloud con Node-RED

## 1. Diseño de la arquitectura

<img width="1549" height="450" alt="Captura desde 2026-11-18 21-16-58" src="https://github.com/user-attachments/assets/a414782a-0b32-49ce-b28d-1b64a0fa5f43" />


La arquitectura se organiza en tres capas más los servicios externos:

- **Capa de nodos IoT:** cada habitación dispone de un nodo con sus sensores (SCD30, BH1750, PIR,
  sensor Hall y pulsador) y actuadores (LED, servo, relé y pantalla LCD). En esta práctica los nodos
  se sustituyen por **sensores virtuales** que generan datos con el mismo formato que enviarán
  después los ESP32 reales.
- **Capa de comunicaciones:** los nodos y la nube se comunican mediante **MQTT** a través del broker
  público `test.mosquitto.org` (puerto 1883). Cada habitación publica sus datos en su propio topic.
- **Capa Cloud:** **Node-RED** desplegado en **GitHub Codespaces**. Recibe los datos de todas las
  habitaciones, aplica la lógica de control (ventilar o calefactar), consulta la API de
  OpenWeatherMap y muestra la información en un dashboard.
- **Servicios externos:** API de **OpenWeatherMap** para obtener el clima exterior.

## 2. Implementación: sensores virtuales y comunicación MQTT

### Despliegue de Node-RED
Node-RED se ejecuta en un GitHub Codespace del repositorio del grupo:

    npm install -g node-red
    node-red --userDir ./datos_nodered

El flujo se guarda en `datos_nodered/flows.json` dentro del repositorio.

### Flujo implementado
<img width="1312" height="450" alt="Captura desde 2026-11-18 20-49-29" src="https://github.com/user-attachments/assets/dfe6464f-7154-4f95-83f6-256b9ede54a4" />

El flujo tiene dos partes:

- **Simulación de la capa IoT** (basada en el Anexo de la práctica, adaptada a nuestros sensores):
  un nodo `inject` dispara cada 5 segundos un nodo `function` que genera un mensaje por cada
  habitación (hab1, hab2 y hab3). Los valores evolucionan de forma gradual para parecerse a
  datos reales: por ejemplo, el CO₂ aumenta cuando hay presencia y la luz depende de la hora del día.
  Los mensajes se publican en el broker con un nodo `mqtt out`.
- **Recepción en la nube:** un nodo `mqtt in` suscrito a `roomsenseg3/+/sensores` recibe los datos
  de todas las habitaciones (el comodín `+` agrupa todas las habitaciones) y los convierte a objeto JSON.

Aunque el simulador se ejecuta dentro de Node-RED, los datos **salen al broker público y vuelven**,
igual que harán los nodos ESP32 reales.

### Configuración del broker MQTT
<img width="892" height="571" alt="Captura desde 2026-11-18 20-50-57" src="https://github.com/user-attachments/assets/426ad3da-53ce-404b-8e6e-4949fd3bba01" />

<img width="683" height="527" alt="image" src="https://github.com/user-attachments/assets/7212d0a4-ad3b-43e1-85d9-5ec1256f358e" />



| Parámetro | Valor |
|---|---|
| Broker | `test.mosquitto.org` |
| Puerto | 1883 (sin TLS) |
| Protocolo | MQTT v3.1.1 |
| Topic de sensores | `roomsenseg3/<habitación>/sensores` |
| Topic de actuadores (fases siguientes) | `roomsenseg3/<habitación>/actuadores` |

### Formato de los mensajes
Cada habitación publica un mensaje JSON con los valores de todos sus sensores:

| Campo | Tipo | Unidad | Sensor real |
|---|---|---|---|
| `habitacion` | texto | — | Identificador del nodo |
| `timestamp` | texto (ISO 8601, UTC) | — | Reloj del nodo |
| `temperatura` | número | °C | SCD30 |
| `humedad` | número | % | SCD30 |
| `co2` | número | ppm | SCD30 |
| `luz` | número | lux | BH1750 |
| `presencia` | booleano | — | PIR |
| `ventana_abierta` | booleano | — | Sensor de efecto Hall |
| `modo` | texto | — | Pulsador |

> El `timestamp` está en UTC (sufijo `Z`): `19:51 Z` corresponde a las 20:51 en hora peninsular.

### Verificación
<img width="798" height="460" alt="Captura desde 2026-11-18 20-52-01" src="https://github.com/user-attachments/assets/69967b36-8850-49c6-ba41-586fa1f023ce" />

Los nodos MQTT aparecen como **conectado** y la consola de depuración muestra cada 5 segundos
los mensajes de las tres habitaciones con todos sus campos.





