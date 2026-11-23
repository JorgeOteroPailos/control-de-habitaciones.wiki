# Módulos de Clima Exterior, Control Unificado de Actuadores y Sinóptico SCADA (5 Ambientes)

**Responsable:** George Cardozo 
**Flujos asociados:** `P2 Clima George`, `P3 Actuadores George` y `P4 Ambientes 4-5 y SCADA` (integrados en `datos_nodered/flows.json`)  
**Bróker MQTT:** `test.mosquitto.org` (Puerto `1883` — Nodo unificado `Mosquitto público`)

---

## 1. Descripción General de la Implementación

Se han desarrollado e integrado en **Node-RED (Dashboard 2.0)** tres módulos clave que amplían la arquitectura de **RoomSense** de 3 a **5 ambientes**, incorporando meteorología exterior real, un panel maestro unificado para el control remoto de actuadores y una interfaz gráfica interactiva de supervisión (**Sinóptico SCADA**).

---

## 2. Arquitectura e Integración de Flujos

### A. Monitorización Meteorológica Exterior y Reloj (`P2 Clima George`)
* **Fuente de datos reales:** Integración con la API de **OpenWeatherMap** configurada para **Santiago de Compostela (ES)**, obteniendo en tiempo real temperatura exterior (`°C`), humedad relativa (`%`) y descripción del estado meteorológico.
* **Visualización en Dashboard:** Representación mediante galgas gráficas (`ui-gauge`) y tarjetas de estado en el grupo *Exterior Clima Santiago de Compostela*, acompañadas de un reloj digital en tiempo real (`hora Europa/Madrid`).
* **Enlace entre pestañas y persistencia:** Mediante nodos `link out` / `link in` y variables de contexto (`flow.set('ultimo_clima')`), el estado meteorológico exterior se inyecta directamente en el plano SCADA y se recupera automáticamente al recargar la página (`ui-event`) sin esperar al siguiente ciclo de consulta de la API.

#### Flujo en Node-RED
El nodo `openweathermap in` consulta el tiempo actual de Santiago de Compostela y reparte la
respuesta a tres nodos `change` (temperatura, humedad y estado del cielo), que alimentan el
dashboard. La misma respuesta se envía también al sinóptico SCADA.

<img width="808" height="350" alt="Foto1" src="https://github.com/user-attachments/assets/9924eb77-63a7-425c-be35-91364437695e" />

#### Configuración del nodo
Consulta del tiempo actual (*current*) por coordenadas de Santiago de Compostela
(42.8805, −8.5457), con las descripciones en español. La API key se guarda en las
credenciales del nodo.

<img width="491" height="454" alt="Foto2" src="https://github.com/user-attachments/assets/10fd0fd7-fc4c-432c-a06e-f561cf39e695" />

#### Respuesta de la API
Mensaje recibido de OpenWeatherMap en la consola de depuración. Los campos que se usan son
`tempc` (temperatura en °C), `humidity` (humedad en %) y `detail` (estado del cielo).

<img width="761" height="523" alt="foto3" src="https://github.com/user-attachments/assets/2da3dedf-8244-453e-b0d0-d7d88f019d15" />

#### Resultado en el dashboard
Tarjeta **Exterior Clima Santiago de Compostela** con los datos en tiempo real y la hora local.

<img width="950" height="371" alt="Foto4" src="https://github.com/user-attachments/assets/771a42df-9336-4857-b783-4620aabfe103" />

---

### B. Control Maestro Unificado de Actuadores (`P3 Actuadores George`)
Para evitar la duplicidad de interruptores individuales por estancia, se diseñó un **panel único centralizado** (*Control de Actuadores*) capaz de gobernar los **5 ambientes** desde una sola tarjeta:
* **Selector de Estancia (`ui-dropdown`):** Permite elegir entre `Ambiente 1 (hab1)`, `Ambiente 2 (hab2)`, `Ambiente 3 (hab3)`, `Ambiente 4 (Pasillo / hab4)` y `Ambiente 5 (Terraza / hab5)`, almacenando la selección activa en contexto de flujo (`flow.set('hab_activa')`).
* **Controles Polivalentes (`ui-switch`):**
  * **Luz Principal (`ON` / `OFF`)**
  * **Ventana (`ABIERTA` / `CERRADA`)**
  * **Persiana (`SUBIDA` / `BAJADA`)**
  * **Climatización (`ON` / `OFF`)**
  * **Extractor / Toldo (`auxiliar`):** Interruptor inteligente que traduce dinámicamente la orden a `extractor` (`ON`/`OFF`) cuando está seleccionado el Pasillo (`hab4`), o a `toldo` (`ABIERTO`/`CERRADO`) cuando está seleccionada la Terraza (`hab5`).
* **Enrutamiento y Retroalimentación MQTT:** El nodo función `Enrutar MQTT` construye dinámicamente el tópico `roomsenseg3/<hab>/actuadores` con carga útil en formato JSON (`{"habitacion": "...", "actuador": "...", "valor": "..."}`), publicando en el bróker compartido y mostrando la confirmación en vivo en el indicador *Última orden MQTT*.

---

### C. Nuevos Ambientes (4 y 5) y Sinóptico SCADA Interactivo (`P4 Ambientes 4-5 y SCADA`)
* **Ampliación a 5 Ambientes:**
  * **Ambiente 4 (Pasillo):** Simulación periódica (cada 5 s) de sensor de presencia (`Ocupado` / `Libre`) y nivel de iluminación interior (`lx`), publicados en `roomsenseg3/hab4/sensores`.
  * **Ambiente 5 (Terraza Exterior):** Simulación periódica de sensor de lluvia (`Seco` / `Lluvia`) e índice ultravioleta (`UV`), publicados en `roomsenseg3/hab5/sensores` y combinados con los datos reales de OpenWeatherMap.
* **Plano Sinóptico SCADA (`ui-template` con SVG + Vue.js):**
  * Suscripción global mediante comodín MQTT (`roomsenseg3/+/+`) al bróker unificado **`Mosquitto público`**, centralizando en un único plano arquitectónico los datos de las 3 habitaciones de sensores virtuales y los 2 nuevos ambientes.
  * **Bidireccionalidad (Control desde el plano):** Cada estancia del plano SVG incorpora elementos interactivos clicables (bombillas, hojas de ventana, persianas, clima, extractor y toldo) que envían comandos MQTT directos y actualizan su estado visual (`ON`/`OFF`, abierto/cerrado, color e iconos) en tiempo real.

---

## 3. Estructura de Tópicos MQTT Integrados

| Tópico MQTT | Dirección | Formato Payload | Descripción |
| :--- | :---: | :--- | :--- |
| `roomsenseg3/hab1..3/sensores` | Suscripción | JSON (`temp`, `hum`, `co2`, `lux`) | Telemetría de habitaciones 1 a 3 en el SCADA |
| `roomsenseg3/hab4/sensores` | Pub / Sub | JSON (`presencia`, `luz_lux`) | Telemetría del Pasillo (Ambiente 4) |
| `roomsenseg3/hab5/sensores` | Pub / Sub | JSON (`lluvia`, `uv`) | Telemetría de la Terraza (Ambiente 5) |
| `roomsenseg3/hab1..5/actuadores` | Pub / Sub | JSON (`habitacion`, `actuador`, `valor`) | Órdenes de control desde el mando único o el plano SCADA |

---

## 4. Cómo Ejecutar el Sistema Completo

1. Arrancar Node-RED apuntando al directorio compartido del repositorio:
   ```bash
   node-red -u datos_nodered
   ```
2. Abrir la interfaz del **Dashboard 2.0** (`/dashboard`).
3. Seleccionar cualquiera de los **5 ambientes** en *Control de Actuadores* o pulsar directamente sobre los iconos del **Sinóptico SCADA** para verificar la actualización bidireccional en tiempo real.
