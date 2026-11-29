# P2 – Nodos IoT

## Organización de los nodos

La idea inicial era montar un único nodo por habitación con todos los sensores y actuadores,
pero una sola ESP32 no tiene pines suficientes para todos los componentes y el montaje sería
poco manejable. Por eso, en esta fase el sistema se reparte en **5 nodos ESP32**, cada uno con
una función concreta:

| Nodo | Función | Componentes | Responsable |
|---|---|---|---|
| 1 | Pantalla | Pantalla LCD | Manuel Estévez |
| 2 | Presencia e iluminación | Sensor PIR, LED de 3 W | Federico Mahy |
| 3 | Calidad del aire y luz | SCD30 (CO₂, temperatura, humedad), BH1750 (luz) | Jorge Otero |
| 4 | Ventana | Servomotor SG90, sensor de efecto Hall | George Raynnier |
| 5 | Calefacción y modo | Módulo de relé (calefacción), pulsador | Mohamed Said |

Más adelante se podrán agrupar nodos, por ejemplo dos habitaciones que compartan una pantalla.

## Funcionamiento de los nodos

Toda la lógica de control (cuándo ventilar, calefactar o encender la luz) está en Node-RED.
Las ESP32 no procesan los datos; cada nodo solo:

- **Publica** por MQTT las lecturas de sus sensores.
- **Se suscribe** a los topics de sus actuadores y **actúa** cuando recibe una orden.

El código está pensado para que sea fácil cambiar qué sensor o actuador va en cada ESP32.

Mientras no esté disponible el hardware, los sensores se simulan con valores fijos y los
actuadores escriben por el monitor serie la acción que realizarían. Al llegar el hardware real
solo hay que sustituir esas funciones.

El código de cada nodo está en la carpeta de su responsable en el repositorio.

---

## Nodo 1 – Pantalla
**Responsable:** 
**Código:** [carpeta](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/)

### Diseño en Fritzing
<!-- Captura de la vista protoboard -->

### Esquemático
<!-- Captura de la vista esquemático -->

### PCB
<!-- Captura de la vista PCB -->

### Montaje real
<!-- Fotos del nodo montado -->

### Conexión con Node-RED
<!-- Topics MQTT que usa y captura del nodo Debug recibiendo/enviando datos -->

---

## Nodo 2 – Presencia e iluminación
**Responsable:** Federico Mahy
**Código:** [Federico Mahy/nodo2Firmware](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/Federico%20Mahy/nodo2Firmware) · Flujos de Node-RED: [datos_nodered/flows.json](https://github.com/JorgeOteroPailos/control-de-habitaciones/blob/main/datos_nodered/flows.json)

Nodo de la **habitación 1** que detecta la presencia con un sensor PIR y controla la luz de la
habitación. No toma decisiones por sí mismo: publica la presencia y ejecuta las órdenes de luz
que recibe de Node-RED.

### Diseño en Fritzing

<img width="1939" alt="Nodo2Proto" src="https://github.com/user-attachments/assets/3c68f643-1e9c-4ca6-affc-fb6a39b6487e" />

| Componente | Pin del componente | Pin de la placa | Notas |
|---|---|---|---|
| Sensor PIR | VDD | VIN (5 V) | Alimentado desde la entrada de alimentación externa |
| Sensor PIR | SIG | GPIO 17 | Entrada digital: `HIGH` = presencia detectada |
| Sensor PIR | GND | GND | GND común |
| Módulo LED (luz de la habitación) | S | GPIO 16 | Salida digital; el módulo incluye su propio transistor y resistencias |
| Módulo LED (luz de la habitación) | + / − | VIN / GND | |
| Conector de alimentación | + / − | VIN / GND | Alimentación externa del nodo |

> En Fritzing se ha usado el modelo **FireBeetle ESP32-E** facilitado en la asignatura. La placa
> real es una **FireBeetle 2 ESP32-S3**, por lo que la numeración de los pines se ajustará en el
> montaje final.

### Esquemático
<img width="1401" alt="Nodo2esquematico" src="https://github.com/user-attachments/assets/45cc3008-c293-48d5-8085-8b1654d1efb3" />


### PCB
<img width="900" alt="Nodo2PCB" src="https://github.com/user-attachments/assets/fe31426b-e244-425c-8dad-9371a9e1949d" />


Placa de dos caras: las pistas en naranja van por la cara superior y las amarillas por la inferior.

### Montaje real
Todavía no se dispone de los componentes, por lo que, de acuerdo con el profesor, el nodo
funciona en **modo simulación** sobre la placa real **FireBeetle 2 ESP32-S3**:

- **PIR:** la presencia alterna cada minuto entre `false` y `true`.
- **Luz:** en lugar de encender el LED, se escribe por el monitor serie la acción que se
  realizaría (`[SIM] Luz -> ENCENDIDA` / `APAGADA`).

La comunicación MQTT con Node-RED es real. Cuando lleguen los componentes basta con poner
`#define SIMULAR 0` en el firmware, y se añadirán aquí las fotos del montaje.

### Firmware
El código está organizado para que sea fácil pasar de la simulación al hardware real:

- **Configuración** al principio del archivo: WiFi, broker, habitación y pines. Los topics se
  generan a partir de la habitación, así que el mismo código vale para cualquier habitación.
- **`#define SIMULAR`**: con `1` simula el PIR y la luz; con `0` usa los componentes reales.
  Solo cambian las funciones `leerPresencia()` y `aplicarLuz()`.
- **`setup()`**: inicia el monitor serie y los periféricos, y se conecta a la WiFi y al broker.
- **`loop()`**: comprueba la conexión y, si se ha perdido, reintenta cada 5 s sin bloquear el
  programa. Si todo va bien, publica la presencia cada 5 s y aplica al momento las órdenes de
  luz recibidas.

### Conexión con Node-RED
| | Topic | Payload |
|---|---|---|
| **Publica** (cada 5 s) | `roomsenseg3/hab1/sensores` | `{"habitacion":"hab1","presencia":true}` |
| **Se suscribe** | `roomsenseg3/hab1/actuadores` | `{"habitacion":"hab1","actuador":"luz","valor":"ON"}` / `"OFF"` |

Por el topic de actuadores llegan también las órdenes de ventana y calefacción de la habitación 1;
el nodo solo atiende las que tienen `"actuador": "luz"`.

**Publicación de la presencia:** monitor serie del nodo y mensaje recibido en el nodo Debug de Node-RED.

<img width="767" alt="monitorSerial" src="https://github.com/user-attachments/assets/db7cb478-272d-4fc7-89ea-0571965d5174" />


<img width="574" alt="debug" src="https://github.com/user-attachments/assets/b403398a-a8df-4cf3-959f-82531917df66" />


**Control de la luz desde el dashboard:** al activar *Luz habitación* en el panel *Control de
Actuadores* (Habitación 1), el nodo recibe la orden y enciende la luz.

<img width="1915" alt="PrenderLuz" src="https://github.com/user-attachments/assets/131a4f96-cdd1-46d0-8604-00c9bad8aded" />


**Apagado de la luz:**

<img width="1919" alt="Apagarluz" src="https://github.com/user-attachments/assets/13218b71-3c56-4da6-833e-de962452aefd" />


### Encendido automático por presencia
En Node-RED, la pestaña **Lógica hab1** controla la luz automáticamente:

- **Enciende** la luz cuando la habitación pasa de estar vacía a tener a alguien.
- **Apaga** la luz cuando pasan **10 minutos** sin detectar a nadie.
- Si alguien enciende la luz a mano desde el dashboard, los 10 minutos cuentan desde ese momento.

Un nodo `inject` comprueba el tiempo cada 30 s, para que la luz se apague aunque el nodo deje de
publicar. La lógica escucha también el topic de actuadores, así sabe si la luz está encendida
aunque se haya encendido desde el dashboard.

<img width="899" alt="LogicaNodeRed" src="https://github.com/user-attachments/assets/672f61b1-372e-4457-9408-1ae5a4b8221a" />

---

## Nodo 3 – Calidad del aire y luz
**Responsable:** 
**Código:** [carpeta](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/)

### Diseño en Fritzing
<img width="1755" height="1045" alt="protoboard" src="https://github.com/user-attachments/assets/f3c52381-5f89-46ba-81a2-c5b12374d7e0" />


### Esquemático
<img width="817" height="1122" alt="esquematico" src="https://github.com/user-attachments/assets/32c65429-6114-4af1-a616-7ed76ace9bce" />

### PCB
<img width="1755" height="1045" alt="protoboard" src="https://github.com/user-attachments/assets/ba7aca1d-1b75-40e4-87de-64beedd97c87" />

### Montaje real
<img width="1530" height="2040" alt="montaje" src="https://github.com/user-attachments/assets/d573178f-7461-4f3e-9cc5-153aa14bd883" />

### Conexión con Node-RED
<img width="1849" height="958" alt="debug_nodered" src="https://github.com/user-attachments/assets/ad9ca4bf-1926-472e-a7d1-479a1d61a111" />

---

## Nodo 4 – Ventana
**Responsable:** George Raynnier Cardozo M.
**Código:** [carpeta](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/George/)
### Diseño en Fritzing
<img width="800" height="500" alt="Nodo_George1" src="https://github.com/user-attachments/assets/9e0aefe0-508e-4ce6-bc12-886179786ed4" />

* **Actuadores y sensores integrados:**
  * **Servomotor SG90** (accionamiento de ventana) conectado al pin PWM **`D2` (`GPIO 3`)** y alimentado a `5V` (`VCC`).
  * **Sensor de efecto Hall** (fin de carrera magnético de confirmación de cierre) conectado a **`D3` (`GPIO 38`)** con resistencia `INPUT_PULLUP` interna.
  * **LEDs de modelado / carga:** LED indicador de luz de habitación en **`D5` (`GPIO 7`)** y LED indicador de calefacción en **`D6` (`GPIO 16`)**, más el **LED azul integrado (`D13` / `GPIO 21`)** como monitor de actividad del motor en tiempo real.
* **Arquitectura modular del firmware:** Implementado mediante directivas de preprocesador (`#define USAR_...`) y máquina de estados no bloqueante (`millis()`), permitiendo activar o desincorporar sensores y actuadores individualmente sin detener el bucle MQTT ni afectar al resto de módulos.

* **Microcontrolador:** DFRobot FireBeetle 2 ESP32-S3 (V1.0).
<img width="400" height="300" alt="PinOut FIREBEETLE 2 ESP32S3" src="https://github.com/user-attachments/assets/b38f014d-4426-4e12-9333-2b9b5a8e9f94" />

### Esquemático
<img width="600" height="500" alt="Esquematico_Nodo_George1" src="https://github.com/user-attachments/assets/540e1347-3042-485b-8286-4b62eee655bf" />

| Componente | Pin del componente | Pin FireBeetle 2 ESP32-S3 | Configuración / Notas |
| :--- | :--- | :---: | :--- |
| **Servomotor SG90** | Señal PWM (Naranja) | **`D2` (`GPIO 3`)** | PWM 50 Hz (`ESP32Servo`), `VCC` a `5V`, `GND` común |
| **Sensor Efecto Hall** | Señal Digital (`DO`) | **`D3` (`GPIO 38`)** | `INPUT_PULLUP` (`LOW` = imán detectado / ventana cerrada) |
| **Luz habitación (LED)** | Ánodo (`+`) | **`D5` (`GPIO 7`)** | Salida digital (`OUTPUT`) con resistencia de `220 Ω` a `GND` |
| **Calefacción (LED)** | Ánodo (`+`) | **`D6` (`GPIO 16`)** | Salida digital (`OUTPUT`) con resistencia de `220 Ω` a `GND` |
| **LED Estado Integrado** | LED azul placa | **`D13` (`GPIO 21`)** | Parpadea durante el recorrido del servo; fijo en `ABIERTA` |

### PCB
<img width="600" height="500" alt="PCB_Nodo_George" src="https://github.com/user-attachments/assets/2547e9e2-135d-47bf-8efd-8f4f05db8923" />

* Montaje prototipo en **protoboard** sobre la placa **DFRobot FireBeetle 2 ESP32-S3** con resistencias limitadoras de `220 Ω` para las etapas de salida y bus común de alimentación (`3V3`, `5V` y `GND`), listo para migración a placa perforada o PCB.

### Montaje real (La salida del servo SG90 y entrada del sensor Hall simuladas por falta de componentes)
* **Control en lazo cerrado (Servo + Sensor Hall):** Al recibir la orden de cierre por MQTT, el servomotor avanza progresivamente **mientras el sensor Hall no confirme presencia magnética (`HIGH`)**. En el instante en que el imán alcanza el sensor (`LOW`), el firmware detiene el motor al momento para evitar sobreesfuerzos mecánicos y publica la confirmación hacia Node-RED.
* **Pruebas en vivo:** Verificado el accionamiento bidireccional entre el **Dashboard 2.0 y la placa física (encendido de indicadores de luz/calefacción y monitorización del recorrido de apertura y cierre de ventana).

<img width="600" height="500" alt="20261128_201240" src="https://github.com/user-attachments/assets/ec1855e4-3beb-44b7-a67b-866ca460dc9b" />

### Pruebas de funcionamiento, conexión y comunicación.
Led amarillo iluminación, led rojo sobre el protoboard calefacción.( Se pueden desincorporar estas señales, es solo para prueba de bidireccionalidad) 

<img width="600" height="500" alt="20261128_202422" src="https://github.com/user-attachments/assets/361e6f8d-7369-4377-b940-af2ed5dbc3af" />

El led verde de la placa FireBeetle2 indica actividad del servo (apertura y cierre de ventana).
<img width="600" height="400" alt="20261128_202500" src="https://github.com/user-attachments/assets/96e0feaa-29ae-42c3-8df8-e6e1f1e67a8c" />
<img width="600" height="200" alt="Monitor_Nodo" src="https://github.com/user-attachments/assets/d1abd2c1-559f-41b5-9e35-850533955a01" />

### Conexión con Node-RED
***Bróker MQTT:** `test.mosquitto.org` (Puerto `1883`).
* **Suscripción (Órdenes desde Dashboard):**
  * **Tópico:** `roomsenseg3/hab1/actuadores` *(configurable para `hab1`–`hab5` mediante la constante `HABITACION`)*.
  * **Payload JSON recibido:**
    ```json
    { "habitacion": "hab1", "actuador": "ventana", "valor": "ABIERTA" }
    ```
    *(También procesa `"actuador": "luz"` y `"actuador": "clima"` con valores `"ON"` / `"OFF"`).*
* **Publicación (Telemetría y confirmación de estado real):**
  * **Tópico:** `roomsenseg3/hab1/sensores`
  * **Payload JSON enviado cada 5 s y ante cambios de estado:**
    ```json
    { "habitacion": "hab1", "ventana": "CERRADA", "angulo": 0, "luz": "ON", "calefaccion": "OFF" }
    ```
<img width="300" height="300" alt="graf_mqtt" src="https://github.com/user-attachments/assets/0a5c3a6f-0641-4bb4-9485-b309fdb061e1" />

### Nota: **Código de programación del Nodo** [carpeta George/hardware](https://github.com/JorgeOteroPailos/control-de-habitaciones/blob/main/George/hardware/nodo_hab1_firebeetle.ino)
---

## Nodo 5 – Calefacción y modo
**Responsable:** Mohamed Said
**Código:** [carpeta](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/Mohamed)

### Diseño en Fritzing
<!-- Captura de la vista protoboard -->

### Esquemático
<!-- Captura de la vista esquemático -->

### PCB
<!-- Captura de la vista PCB -->

### Montaje real
<!-- Fotos del nodo montado -->

### Conexión con Node-RED
<!-- Topics MQTT que usa y captura del nodo Debug recibiendo/enviando datos -->