# P1 – Arquitectura Cloud con Node-RED

## 1. Diseño de la arquitectura

<img width="1540" height="450" alt="image" src="https://github.com/user-attachments/assets/c03bb66a-c40c-4d0d-a7ee-4b82c8758c3a" />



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


## 3. Dashboard (Dashboard 2.0)

Para la visualización se ha usado **Dashboard 2.0** (`@flowfuse/node-red-dashboard`),
instalado desde *Gestionar paleta* en Node-RED. El dashboard es accesible en la ruta
`/dashboard/roomsense` de la instancia de Node-RED en GitHub Codespaces.

### Flujo
<img width="968" height="500" alt="image" src="https://github.com/user-attachments/assets/bb1709cd-c894-4ce0-aeeb-d9e41d1f2a44" />


Los datos que llegan por MQTT al nodo `Recibir sensores` se procesan por dos caminos:

- **Valores actuales por habitación:** un nodo `switch` (`Por habitación`) separa los mensajes
  según el campo `habitacion`. Para cada habitación, un nodo `function` (`Extraer habN`) divide
  el mensaje en 5 salidas, una por widget: temperatura, humedad, CO₂, luz y estado
  (presencia, posición de la ventana y modo).
- **Históricos:** un nodo `function` (`Series gráficas`) genera dos mensajes, uno para la
  temperatura y otro para el CO₂, usando el nombre de la habitación como `topic`. Así cada
  gráfica dibuja una línea por habitación.

### Diseño del dashboard
El dashboard tiene una página, **RoomSense**, con un grupo (tarjeta) por habitación y un grupo
de históricos:

| Widget | Tipo | Rango | Tramos de color |
|---|---|---|---|
| Temperatura | Galga 3/4 | 10 – 35 °C | < 18 °C frío · 18–25 °C confort · > 25 °C calor |
| Humedad | Galga 3/4 | 0 – 100 % | < 30 % seco · 30–70 % confort · > 70 % húmedo |
| CO₂ | Galga 3/4 | 400 – 2000 ppm | < 800 ppm buena · 800–1200 ppm mejorable · > 1200 ppm ventilar |
| Luz | Texto | — | Valor en lux |
| Estado | Texto | — | Presencia, ventana y modo de funcionamiento |
| Temperatura (°C) | Gráfica de líneas | 10 – 35 °C | Una serie por habitación, última hora |
| CO₂ (ppm) | Gráfica de líneas | 400 – 2000 ppm | Una serie por habitación, última hora |

Los tramos de color permiten ver de un vistazo si una habitación necesita ventilación o
calefacción, que es la decisión que tomará el sistema de control.

<img width="1277" height="538" alt="image" src="https://github.com/user-attachments/assets/0252e3db-335d-4f13-bc04-3eeb3e6b0e15" />

<img width="631" height="494" alt="image" src="https://github.com/user-attachments/assets/a60bd142-7778-48ce-8899-2aac01c6160e" />

<img width="1270" height="521" alt="image" src="https://github.com/user-attachments/assets/3d21a06f-0e44-494d-a627-ab0d5dd76ac0" />

### Configuración de los widgets
Ejemplo de configuración de la galga de CO₂: tipo *3/4 Gauge*, rango 400–2000 ppm y tres
tramos de color.

<img width="603" height="522" alt="image" src="https://github.com/user-attachments/assets/cdcb6f83-ceea-4005-a2a3-755cc1df2fe3" />

<img width="603" height="522" alt="image" src="https://github.com/user-attachments/assets/9c0c6760-e5a1-4719-bba1-69abf8a63d93" />

Las gráficas usan `msg.topic` como serie y conservan los datos de la última hora
para que no crezcan sin límite.

## 4. Integración con OpenWeatherMap

La integración de OpenWeatherMap (clima exterior y hora local), junto con el control de
actuadores y el sinóptico SCADA, está documentada en una página aparte:

➡️ **[Clima, Control de Actuadores y Sinóptico SCADA](https://github.com/JorgeOteroPailos/control-de-habitaciones/wiki/Clima,-Control-de-Actuadores-y-Sinoptico-SCADA)**


