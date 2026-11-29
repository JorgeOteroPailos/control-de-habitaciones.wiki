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
**Responsable:** Jorge Otero Pailos
**Código:** [Jorge/firmware](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/Jorge/firmware) · Fritzing: [Jorge/fritzing](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/Jorge/fritzing)

Nodo de la **habitación 2** que mide la calidad del aire (CO₂, temperatura y humedad) y la luz
ambiente, y publica las lecturas por MQTT. Es un nodo **solo de sensores**: no tiene actuadores
ni recibe órdenes. Las decisiones que dependen de estos datos, como ventilar cuando sube el CO₂
o encender la luz cuando está oscuro, se toman en Node-RED.

### Diseño en Fritzing

<img width="900" alt="protoboard" src="https://github.com/user-attachments/assets/f3c52381-5f89-46ba-81a2-c5b12374d7e0" />

Los dos sensores se comunican con la placa por **I²C**, un bus de dos líneas (SDA para los datos
y SCL para el reloj) que pueden compartir varios dispositivos. Cada sensor responde a su propia
dirección: **0x61** el SCD30 y **0x23** el BH1750, así que basta con conectar los dos a las
mismas líneas.

| Componente | Pin del componente | Pin de la placa | Notas |
|---|---|---|---|
| SCD30 | VDD | VIN (5 V) | Ver nota sobre la alimentación |
| SCD30 | GND | GND | GND común |
| SCD30 | TX/SCL | SCL (GPIO 2) | Bus I²C |
| SCD30 | RX/SDA | SDA (GPIO 1) | Bus I²C |
| SCD30 | SEL, RDY, PWM | — | Sin conectar (SEL al aire = modo I²C) |
| BH1750 | VCC | 3V3 | |
| BH1750 | GND | GND | GND común |
| BH1750 | SCL | SCL (GPIO 2) | Bus I²C |
| BH1750 | SDA | SDA (GPIO 1) | Bus I²C |
| BH1750 | ADDR | — | Sin conectar (dirección 0x23) |

> En Fritzing se ha usado el modelo **FireBeetle ESP32-E** facilitado en la asignatura. La placa
> real es una **FireBeetle 2 ESP32-S3**, en la que el I²C está en **GPIO 1 (SDA)** y **GPIO 2 (SCL)**.

**Alimentación del SCD30.** El sensor admite de 3,3 a 5,5 V, pero a 3,3 V trabaja en el límite
inferior de su rango. Su lámpara de infrarrojos tiene picos de consumo y, sumados a la caída de
tensión en los contactos de la protoboard, hacían que se bloqueara y dejara la línea SCL a 0, lo
que inutilizaba todo el bus (tampoco respondía el BH1750). Alimentado a 5 V desde VIN funciona de
forma estable; sus líneas I²C siguen trabajando a 3,3 V, así que es compatible con la ESP32.

### Esquemático

<img width="600" alt="esquematico" src="https://github.com/user-attachments/assets/32c65429-6114-4af1-a616-7ed76ace9bce" />

Las dos líneas del bus I²C (SDA y SCL) son comunes a los dos sensores. El SCD30 toma la
alimentación de VIN (5 V) y el BH1750 de 3V3; todos comparten la misma GND.

### PCB

<img width="900" height="837" alt="pcb" src="https://github.com/user-attachments/assets/0126b2f4-10ed-42d7-9e8a-dee8b9e4b0a8" />


Placa de dos caras con las pistas separadas según la comprobación de reglas de diseño (DRC) de
Fritzing, que no da errores.

### Montaje real

<img width="2040" height="1530" alt="montaje2" src="https://github.com/user-attachments/assets/eebc6362-8b4a-4a02-b4e3-0936eb716d9b" />



El nodo está montado en protoboard con los **sensores reales** sobre la **FireBeetle 2 ESP32-S3**;
no hay ninguna parte simulada. Arriba está el SCD30, en el centro el BH1750 y abajo la placa,
alimentada por USB.

Para comprobar el cableado se usó un **escáner I²C** (incluido en
[`Jorge/firmware/i2c_scanner`](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/Jorge/firmware/i2c_scanner)),
que recorre todas las direcciones del bus y muestra las que responden: con el montaje correcto
aparecen 0x23 (BH1750), 0x61 (SCD30) y 0x36 (chip de alimentación de la propia placa). Además
avisa si SDA o SCL se quedan a 0, que es lo que permitió detectar el problema de alimentación
del SCD30.

### Firmware

Los drivers de los dos sensores parten de los de la asignatura *Sistemas Encaixados*, adaptados
de ESP-IDF a la librería `Wire` de Arduino. El MQTT usa las librerías **PubSubClient** y
**ArduinoJson**.

- **`setup()`**: inicia el bus I²C a 50 kHz (el SCD30 admite como máximo 100 kHz), configura los
  dos sensores (el SCD30 en medida continua cada 2 s) y se conecta a la WiFi y al broker.
- **Lectura** cada 2,5 s. El SCD30 acompaña cada dato de un código de comprobación (CRC); si no
  coincide, la lectura se descarta.
- **Publicación** cada 10 s. Si un sensor deja de responder, su campo no se envía, para no
  publicar datos falsos; si el SCD30 lleva más de 15 s sin dar una medida nueva, sus valores se
  dejan de enviar. El BH1750 se vuelve a inicializar solo si se desconecta y reconecta.
- **`loop()`**: si se pierde la conexión con el broker, reintenta cada 5 s sin bloquear el
  programa; la WiFi se reconecta sola.
- Las credenciales de la WiFi van en `secrets.h`, que no se sube al repositorio. Hay una plantilla
  en `secrets.h.example`.

**Monitor serie del nodo:**

```
[MQTT] conectando a test.mosquitto.org como roomsenseg3-hab2-188534... OK
[MQTT] -> roomsenseg3/hab2/sensores {"habitacion":"hab2","nodo":"scd30_bh1750","temperatura":24.2,"humedad":58.8,"co2":1184,"luz":48}
[MQTT] -> roomsenseg3/hab2/sensores {"habitacion":"hab2","nodo":"scd30_bh1750","temperatura":24.2,"humedad":59.1,"co2":1209,"luz":50}
[MQTT] -> roomsenseg3/hab2/sensores {"habitacion":"hab2","nodo":"scd30_bh1750","temperatura":24.2,"humedad":59.3,"co2":1210,"luz":50}
```

### Conexión con Node-RED

| | Topic | Payload |
|---|---|---|
| **Publica** (cada 10 s) | `roomsenseg3/hab2/sensores` | `{"habitacion":"hab2","nodo":"scd30_bh1750","temperatura":24.2,"humedad":58.8,"co2":1476,"luz":48}` |

**Bróker MQTT:** `test.mosquitto.org` (puerto `1883`). El campo `nodo` identifica qué nodo envía
el mensaje, ya que en una misma habitación pueden publicar varios.

El nodo usa las mismas claves que el resto del sistema (`temperatura`, `humedad`, `co2`, `luz`),
así que el dashboard muestra sus datos en los indicadores de la habitación 2 sin cambiar nada.
En Node-RED, los mensajes entran por el nodo **Recibir sensores** (suscrito a
`roomsenseg3/+/sensores`) de la pestaña *P1 - Sensores virtuales*; el nodo **Por habitación**
los envía a **Extraer hab2**, que alimenta los indicadores y las gráficas del dashboard.

**Mensajes recibidos en el nodo Debug *Datos recibidos*:** llega uno cada 10 s con las lecturas
reales del nodo. Para la captura se desactivó el simulador de habitaciones (nodo *Cada 5 s*),
que también publica datos de prueba en la habitación 2.

<img width="1849" alt="debug_nodered" src="https://github.com/user-attachments/assets/ad9ca4bf-1926-472e-a7d1-479a1d61a111" />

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