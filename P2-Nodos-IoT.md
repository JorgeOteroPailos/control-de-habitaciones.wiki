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
**Responsable:** Manuel Estévez
**Código:** [Manuel/nodo1_pantalla](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/Manuel/nodo1_pantalla) · Fritzing: [Manuel/fritzing](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/Manuel/fritzing) · Flujos de Node-RED: pestaña *P2 Nodo 1 Pantalla* en [datos_nodered/flows.json](https://github.com/JorgeOteroPailos/control-de-habitaciones/blob/main/datos_nodered/flows.json)

Nodo de la **habitación 1** con la pantalla local del sistema. Es un nodo **solo de actuadores**:
no toma decisiones, muestra el texto que le envía Node-RED y publica su estado para confirmar
lo que está mostrando.

### Componentes
- **Pantalla LCD 0802** del kit (Project 47): 8 columnas × 2 filas, retroiluminación azul, interfaz paralela de 14 pines (conector de 2 × 7), alimentación a 5 V.

La pantalla se controla en **modo de 4 bits**: solo se usan RS, E y DB4–DB7, y RW va a GND porque
la pantalla únicamente recibe datos. Así, aunque la LCD funcione a 5 V, nunca envía señales al
ESP32 (3,3 V), y el controlador de la pantalla reconoce 3,3 V como nivel alto.

### Diseño en Fritzing
<img width="900" alt="nodo1_pantalla_breadboard" src="https://github.com/user-attachments/assets/c4693d1a-e23b-424a-92c6-958f55a7dfb3" />

### Esquemático
<img width="900" alt="nodo1_pantalla_esquematico" src="https://github.com/user-attachments/assets/d55f3ebe-301a-480f-ad1c-4d0fdb0bb5fb" />

### PCB
<img width="700" alt="nodo1_pantalla_pcb" src="https://github.com/user-attachments/assets/285acc5f-bee8-45f3-b645-6f6e37a18afa" />

Placa de dos caras (pistas naranjas en la cara superior y amarillas en la inferior), sin errores
en la comprobación de reglas de diseño (DRC) de Fritzing.

### Conexiones
En Fritzing se ha usado el modelo **FireBeetle ESP32-E** facilitado en la asignatura. La placa
real es una **FireBeetle 2 ESP32-S3**, por lo que el firmware usa los pines de la última columna:

| Pin LCD | Función | ESP32-E (Fritzing) | ESP32-S3 (montaje real) |
|---|---|---|---|
| 2 | VDD (5 V) | VIN | VCC |
| 1, 5 | VSS, RW (GND) | GND | GND |
| 3 | V0 (contraste) | Pata central del potenciómetro | GND |
| 4 | RS | GPIO 25 | GPIO 38 (D3) |
| 6 | E | GPIO 26 | GPIO 18 (D6) |
| 11 | DB4 | GPIO 16 | GPIO 9 (D7) |
| 12 | DB5 | GPIO 17 | GPIO 12 (D12) |
| 13 | DB6 | GPIO 18 | GPIO 13 (D11) |
| 14 | DB7 | GPIO 19 | GPIO 17 (SCK) |

En el diseño de Fritzing se usó una LCD de 16 pines con un potenciómetro para el contraste. La
pantalla real tiene 14 pines (sin los pines 15 y 16 de la retroiluminación, que va alimentada por
el propio módulo) y no necesita potenciómetro: V0 va directamente a GND.

En la ESP32-S3 se han evitado los GPIO 19 y 20 (USB), 21 (LED de la placa), 47 (botón de la placa) y 1 y 2 (I²C).

### Montaje real
El nodo está montado con la **pantalla LCD 0802 real** sobre la **FireBeetle 2 ESP32-S3**, con las
conexiones de la tabla anterior. Ya no hay ninguna parte simulada: con `#define USAR_LCD_REAL 1`
el firmware escribe directamente en la pantalla. La comunicación MQTT es la misma que en la
simulación, así que no hizo falta cambiar nada en Node-RED.

Al conectarse al broker, el nodo recibe el último texto publicado en su topic (que se guarda con
*retain*), lo muestra en la pantalla y lo confirma en su topic de estado. En este caso es una de
las páginas con los datos de la habitación que envía Node-RED (`Temp` / `22.8 C`):

<img width="600" alt="WhatsApp Image 2026-12-13 at 22 50 20" src="https://github.com/user-attachments/assets/392a3106-a271-4c4c-92e3-336aa601f7e7" />


**Diferencias respecto a lo previsto:**
- La pantalla recibida tiene **14 pines en un conector de 2 × 7**, en lugar de 16 pines en una
  fila, así que la posición física de cada pin es distinta a la del diseño de Fritzing. Las
  conexiones a la ESP32 y el firmware no cambian.
- **No hizo falta el potenciómetro** de contraste: con V0 conectado a GND el texto se lee
  correctamente. Las celdas vacías se ven ligeramente marcadas porque el contraste es el máximo.
- La pantalla **tiene que alimentarse a 5 V** (pin VCC de la placa). Conectada a 3,3 V se enciende
  la retroiluminación, pero no hay contraste suficiente para ver los caracteres. Con 5 V funciona
  sin problemas con las señales de 3,3 V del ESP32, sin adaptador de niveles.

### Firmware
- **Configuración** al principio del archivo: WiFi, broker, topics, pines y tamaño de la pantalla.
  Cambiar la habitación o los pines es cambiar una constante.
- **`#define USAR_LCD_REAL`**: con `0` simula la pantalla por el monitor serie; con `1` usa la LCD
  real. Solo cambian las funciones `pantallaInit()` y `pantallaMostrar()`.
- **`callback()`**: recibe el texto, lo separa en dos líneas por el carácter `\n`, las recorta a
  8 caracteres y las muestra.
- **`publicarEstado()`**: cada 10 s, y cada vez que cambia el texto, publica un JSON con
  `online`, `rssi`, `uptime_s` y el texto que se está mostrando.
- **Last Will**: si el nodo se desconecta, el broker publica automáticamente `online: false`.

### Conexión con Node-RED
| | Topic | Payload |
|---|---|---|
| **Se suscribe** | `roomsenseg3/hab1/actuadores/pantalla` | Texto de las dos líneas separadas por `\n`, por ejemplo `"Hola\nManuel"` |
| **Publica** (cada 10 s y al cambiar) | `roomsenseg3/nodos/pantalla/estado` | `{"nodo":"pantalla","online":true,"rssi":-51,"uptime_s":80,"texto":"Hola \| Manuel"}` |

**Bróker MQTT:** `test.mosquitto.org` (puerto `1883`). Las órdenes se publican con *retain*, así
que si el nodo se reinicia recibe al momento el último texto.

Toda la parte de Node-RED del nodo está en la pestaña **P2 Nodo 1 Pantalla**:

<img width="700" alt="nodo1_flujo_paginas" src="https://github.com/user-attachments/assets/3ff62915-14de-47f7-8ab2-e2eadc4e9d52" />

- **Estado pantalla → Debug estado pantalla:** recibe el estado que publica el nodo.
- **Entrada mensaje pantalla → Formatear mensaje → Enviar a pantalla:** control manual desde el dashboard.
- **Sensores hab2 → Paginas pantalla (datos hab2) → Enviar a pantalla:** muestra en la pantalla los datos de la habitación.

**Publicación del estado:** monitor serie del nodo y mensaje recibido en el nodo Debug de Node-RED.

<img width="800" alt="Captura desde 2026-11-25 21-51-30" src="https://github.com/user-attachments/assets/3835e5c2-ce37-40ec-a942-2459f23e2e2b" />

<img width="900" alt="Captura desde 2026-11-25 21-51-55" src="https://github.com/user-attachments/assets/870f27b4-dcc1-4e97-85da-4a5f8f1fb515" />

Al desconectar la placa, el broker publica el *Last Will* del nodo y Node-RED recibe `online: false`:

<img width="600" alt="Captura desde 2026-11-25 21-53-08" src="https://github.com/user-attachments/assets/8c8415a4-5b96-4e65-8a38-7dee5900b55f" />

### Control desde el dashboard
En la tarjeta **Nodo 1 – Pantalla** del dashboard se escribe el mensaje, separando las dos líneas
con `|`. El nodo *Formatear mensaje* lo convierte y lo publica en el topic de la pantalla.

<img width="900" alt="Cap5" src="https://github.com/user-attachments/assets/fa9d0eb8-f172-4ee5-8c9c-91f0913147ae" />

El nodo recibe la orden y la muestra en la pantalla:

<img width="700" alt="Cap7" src="https://github.com/user-attachments/assets/d28bc558-0756-4690-bbd2-df725b5737bb" />

Y confirma por su topic de estado el texto que está mostrando:

<img width="900" alt="Cap4" src="https://github.com/user-attachments/assets/c8e861d5-b1fc-436a-801c-a5ee888c3cc0" />

### Datos de la habitación en la pantalla
Como en 8 columnas no caben todos los datos a la vez, Node-RED (nodo *Paginas pantalla*) envía
una página distinta con cada lectura que llega de la habitación 2: temperatura, humedad, CO₂ y
luz. Son los datos del nodo 3 (SCD30 + BH1750). La función guarda los últimos valores recibidos,
así que funciona aunque cada nodo publique solo sus propios campos.

<img width="900" alt="nodo1_monitor_paginas" src="https://github.com/user-attachments/assets/532dfdd2-b6e4-49bb-98aa-2ce0250cd6c9" />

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
| Sensor PIR | SIG | D11 (GPIO 13)| Entrada digital: `HIGH` = presencia detectada |
| Sensor PIR | GND | GND | GND común |
| Módulo LED (luz de la habitación) | S | D10 (GPIO 14) | Salida digital; el módulo incluye su propio transistor y resistencias |
| Módulo LED (luz de la habitación) | + / − | VIN / GND | |
| Conector de alimentación | + / − | VIN / GND | Alimentación externa del nodo |

> En Fritzing se ha usado el modelo **FireBeetle ESP32-E** facilitado en la asignatura, donde D10 y
> D11 son los GPIO 17 y 16. La placa real es una **FireBeetle 2 ESP32-S3**, en la que D10 es el
> GPIO 14 y D11 el GPIO 13.

### Esquemático
<img width="1401" alt="Nodo2esquematico" src="https://github.com/user-attachments/assets/45cc3008-c293-48d5-8085-8b1654d1efb3" />


### PCB
<img width="900" alt="Nodo2PCB" src="https://github.com/user-attachments/assets/fe31426b-e244-425c-8dad-9371a9e1949d" />


Placa de dos caras: las pistas en naranja van por la cara superior y las amarillas por la inferior.

### Montaje real

<img width="800" alt="Nodo2MontajeReal" src="https://github.com/user-attachments/assets/bb0acf0f-f4d9-4fe6-ba1c-36d71a435c3f">


El nodo está montado en protoboard con los **componentes reales** sobre la **FireBeetle 2 ESP32-S3**;
ya no hay ninguna parte simulada. A la izquierda están el sensor PIR y el módulo LED de 3 W, unidos
con cables a los pines de la placa, y a la derecha la placa, alimentada por USB.

Con `#define SIMULAR 0` el firmware lee el PIR y acciona el LED reales. Se conectó todo y
funciona correctamente:

- **PIR:** detecta la presencia y el nodo la publica cada 5 s en `roomsenseg3/hab1/sensores`.
- **Luz:** al recibir la orden `ON` de Node-RED, ya sea desde el dashboard o desde la lógica
  automática de la habitación, el LED se enciende, y se apaga con `OFF`.
- **Comunicación MQTT:** es la misma que en la simulación, así que no hizo falta cambiar nada
  en Node-RED.

Luz encendida tras recibir la orden de Node-RED:

<img width="800" alt="Nodo2LuzEncendida" src="https://github.com/user-attachments/assets/7aab4aab-290e-470b-8c3b-e5ad0d8a2368">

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

<img width="800" alt="montaje2" src="https://github.com/user-attachments/assets/eebc6362-8b4a-4a02-b4e3-0936eb716d9b" />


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
<img width="900" height="600" alt="Nodo_George1" src="https://github.com/user-attachments/assets/9e0aefe0-508e-4ce6-bc12-886179786ed4" />

* **Actuadores y sensores integrados:**
  * **Microservo 9G** (accionamiento de ventana) conectado al pin PWM **`D2` (`GPIO 3`)** y alimentado a `5V` (`VCC`).
  * **Sensor de efecto Hall** (fin de carrera magnético de confirmación de cierre) conectado a **`D3` (`GPIO 38`)** con resistencia `INPUT_PULLUP` interna.
  * **LEDs de modelado / carga:** LED indicador de luz de habitación en **`D5` (`GPIO 7`)** y LED indicador de calefacción en **`D6` (`GPIO 16`)**, más el **LED azul integrado (`D13` / `GPIO 21`)** como monitor de actividad del motor en tiempo real.
* **Arquitectura modular del firmware:** Implementado mediante directivas de preprocesador (`#define USAR_...`) y máquina de estados no bloqueante (`millis()`), permitiendo activar o desincorporar sensores y actuadores individualmente sin detener el bucle MQTT ni afectar al resto de módulos.

* **Microcontrolador:** DFRobot FireBeetle 2 ESP32-S3 (V1.0).
<img width="500" height="400" alt="PinOut FIREBEETLE 2 ESP32S3" src="https://github.com/user-attachments/assets/b38f014d-4426-4e12-9333-2b9b5a8e9f94" />

### Esquemático
<img width="600" height="500" alt="Esquematico_Nodo_George1" src="https://github.com/user-attachments/assets/540e1347-3042-485b-8286-4b62eee655bf" />

| Componente | Pin del componente | Pin FireBeetle 2 ESP32-S3 | Configuración / Notas |
| :--- | :--- | :---: | :--- |
| **Microservo 9G** | Señal PWM (Naranja) | **`D2` (`GPIO 3`)** | PWM 50 Hz (`ESP32Servo`), `VCC` a `5V`, `GND` común |
| **Sensor Efecto Hall** | Señal Digital (`DO`) | **`D3` (`GPIO 38`)** | `INPUT_PULLUP` (`LOW` = imán detectado / ventana cerrada) |
| **Luz habitación (LED)** | Ánodo (`+`) | **`D5` (`GPIO 7`)** | Salida digital (`OUTPUT`) con resistencia de `220 Ω` a `GND` |
| **Calefacción (LED)** | Ánodo (`+`) | **`D6` (`GPIO 16`)** | Salida digital (`OUTPUT`) con resistencia de `220 Ω` a `GND` |
| **LED Estado Integrado** | LED azul placa | **`D13` (`GPIO 21`)** | Parpadea durante el recorrido del servo; fijo en `ABIERTA` |

### PCB
<img width="600" height="500" alt="PCB_Nodo_George" src="https://github.com/user-attachments/assets/2547e9e2-135d-47bf-8efd-8f4f05db8923" />

### Montaje prototipo en **protoboard** 
* Sobre la placa **DFRobot FireBeetle 2 ESP32-S3** con resistencias limitadoras de `220 Ω` para las etapas de salida y bus común de alimentación (`3V3`, `5V` y `GND`), listo para migración a placa perforada o PCB.


<img width="600" height="500" alt="20261213_142745" src="https://github.com/user-attachments/assets/0eb9a4cf-cac5-47ad-90d9-b3070f8c24be" />

### Montaje real.
* **Control en lazo cerrado (Servo + Sensor Hall):** Al recibir la orden de cierre por MQTT, el microservo avanza progresivamente **mientras el sensor Hall no confirme presencia magnética (`HIGH`)**. En el instante en que el imán alcanza el sensor (`LOW`), el firmware detiene el motor al momento para evitar sobreesfuerzos mecánicos y publica la confirmación hacia Node-RED.
* **Pruebas en vivo:** Verificado el accionamiento bidireccional entre el **Dashboard 2.0 y la placa física. Se aprecia encendido de indicadores de luz/calefacción y monitorización del recorrido de apertura y cierre de ventana.


https://github.com/user-attachments/assets/f4c7aef4-b274-48f9-9aa1-f6be0ec1fbe4

### Pruebas de comunicación terminal serial.

<img width="600" height="500" alt="20261213_143101" src="https://github.com/user-attachments/assets/123ddb61-350d-433b-8ba0-bcceb1d91c6e" />

Led amarillo actuador de iluminación, led rojo sobre el protoboard actuador de calefacción, microservo 9G y final de carrera con el sensor Hall.Estas señales actuadoras pueden activarse o desactivarse en funcion de los requerimientos y adecuarse a cualquier ambiente o recinto (ver codigo firmware). 
El led verde de la placa FireBeetle2 indica actividad del servo (apertura y cierre de ventana).

### Conexión con Node-RED
***Bróker MQTT:** `test.mosquitto.org` (Puerto `1883`).
* **Suscripción (Órdenes desde Dashboard):**
  * **Tópico:** `roomsenseg3/hab1/actuadores` *(configurable para `hab1`–`hab5` mediante la constante `HABITACION`)*.
  * **Payload JSON recibido:**
    ```json
    { "habitacion": "hab1", "actuador": "ventana", "valor": "ABIERTA" }
    ```
*(También procesa `"actuador": "luz"` y `"actuador": "clima"` con valores `"ON"` / `"OFF"`).* 
 
<img width="700" height="400" alt="bugs_nodo4" src="https://github.com/user-attachments/assets/cde52706-c24a-40ba-9ca7-56c228c4510f" />
<img width="700" height="600" alt="graf_mqtt" src="https://github.com/user-attachments/assets/0a5c3a6f-0641-4bb4-9485-b309fdb061e1" />
 

* **Publicación (Telemetría y confirmación de estado real):**
  * **Tópico:** `roomsenseg3/hab1/sensores`
  * **Payload JSON enviado cada 5 s y ante cambios de estado:**
    ```json
    { "habitacion": "hab1", "ventana": "CERRADA", "angulo": 0, "luz": "ON", "calefaccion": "OFF" }
    ```

<img width="600" height="400" alt="Telemetria_Nodo4" src="https://github.com/user-attachments/assets/2f0b9e3a-ec77-4671-b059-8e3367cf2cfe" />

### Nota: **Código de programación del Nodo (firmware)** [carpeta George/hardware](https://github.com/JorgeOteroPailos/control-de-habitaciones/blob/main/George/hardware/nodo_hab1_firebeetle.ino)
---
## Nodo 5 – Calefacción y modo
**Responsable:** Mohamed Said
**Código:** [Mohamed/nodo5_calefaccion](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/Mohamed/nodo5_calefaccion) · Fritzing: [Mohamed/fritzing](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/Mohamed/fritzing) · Flujos de Node-RED: [datos_nodered/flows.json](https://github.com/JorgeOteroPailos/control-de-habitaciones/blob/main/datos_nodered/flows.json)

Nodo de la **habitación 1** que controla la calefacción mediante un módulo de relé y lee un pulsador. No toma decisiones: publica el estado del pulsador y ejecuta las órdenes de calefacción que recibe de Node-RED.

### Diseño en Fritzing
![Breadboard](https://github.com/JorgeOteroPailos/control-de-habitaciones/blob/main/Mohamed/fritzing/nodo5_breadboard.png?raw=true)

En Fritzing se ha usado el modelo **FireBeetle ESP32-E** facilitado en la asignatura. La placa real es una **FireBeetle 2 ESP32-S3**, por lo que la última columna indica los pines del montaje real.

| Componente | Pin del componente | Pin ESP32-E (Fritzing) | Pin ESP32-S3 (montaje real) |
|---|---|---|---|
| Módulo de relé (WeMos D1 mini Relay Shield) | 5V | VIN | VCC |
| Módulo de relé | G | GND | GND |
| Módulo de relé | D1 (control) | GPIO 13 | GPIO 3 |
| Pulsador | pata 1 | GPIO 4 | GPIO 38 |
| Pulsador | pata 2 | GND | GND |

### Esquemático
![Esquemático](https://github.com/JorgeOteroPailos/control-de-habitaciones/blob/main/Mohamed/fritzing/nodo5_esquematico.png?raw=true)

### PCB
![PCB](https://github.com/JorgeOteroPailos/control-de-habitaciones/blob/main/Mohamed/fritzing/nodo5_pcb.png?raw=true)

Placa de dos caras, sin errores en la comprobación de reglas de diseño (DRC) de Fritzing.

### Montaje real
Todavía no se dispone de los componentes, por lo que, de acuerdo con el profesor, el nodo funciona en **modo simulación** sobre la placa real **FireBeetle 2 ESP32-S3**:

- **Pulsador:** alterna cada minuto entre `false` y `true`.
- **Relé:** en lugar de activar el relé, se escribe por el monitor serie la acción que se realizaría (`[SIM] Calefaccion -> ON` / `OFF`).

La comunicación MQTT con Node-RED es real. Cuando llegue el hardware basta con poner `#define SIMULAR 0` en el firmware, y se añadirán aquí las fotos del montaje.

**Monitor serie del nodo:** publica su estado cada 10 s y reacciona a las órdenes de calefacción.

![Monitor serie del nodo 5](https://github.com/JorgeOteroPailos/control-de-habitaciones/blob/main/Mohamed/fritzing/Screenshot%202026-05-25%20182106.png?raw=true)

### Firmware
- **Configuración** al principio del archivo: WiFi, broker, habitación y pines. Los topics se generan a partir de la habitación, así que el mismo código vale para cualquier habitación.
- **`#define SIMULAR`**: con `1` simula el pulsador y el relé; con `0` usa los componentes reales. Solo cambian las funciones `leerPulsador()` y `aplicarRele()`.
- **`callback()`**: recibe las órdenes JSON del topic de actuadores y solo atiende las de calefacción (`"actuador":"clima"` o `"calefaccion"`), con valor `ON` / `OFF`.
- **`loop()`**: si se pierde la conexión con el broker, reintenta cada 5 s; publica el estado cada 10 s y al instante cuando cambia el pulsador.

### Conexión con Node-RED
**Bróker MQTT:** `test.mosquitto.org` (puerto `1883`).

| | Topic | Payload |
|---|---|---|
| **Publica** (cada 10 s y al cambiar el pulsador) | `roomsenseg3/hab1/sensores` | `{"habitacion":"hab1","nodo":"rele_pulsador","pulsador":false,"rele":"OFF"}` |
| **Se suscribe** | `roomsenseg3/hab1/actuadores` | `{"habitacion":"hab1","actuador":"clima","valor":"ON"}` / `"OFF"` |

Por el topic de actuadores llegan también las órdenes de luz y ventana de la habitación 1; el nodo solo atiende las de calefacción.

### Flujo de Node-RED
Toda la parte de Node-RED del nodo está en su propia pestaña:

![Flujo de Node-RED del nodo 5](https://github.com/JorgeOteroPailos/control-de-habitaciones/blob/main/Mohamed/fritzing/d.png?raw=true)

- **Calefacción (ui-switch) → Enrutar MQTT → Publicar Orden:** el interruptor del dashboard se convierte en el JSON `{"habitacion":"hab1","actuador":"clima","valor":"ON"/"OFF"}` y se publica en `roomsenseg3/hab1/actuadores`. La habitación viene del desplegable *Habitación* (nodo *Guardar hab*).
- **Confirmación Nodo → Formatear → Última Orden:** el nodo está suscrito a `roomsenseg3/hab1/sensores`, filtra los mensajes con `"nodo":"rele_pulsador"` y muestra en el dashboard el estado del relé y del pulsador. El nodo *debug 1* enseña el mensaje completo.
- **Confirmación Nodo → Pulsador → Modo → Modo:** cada pulsación del botón (flanco de `false` a `true`) cambia el selector de modo del sistema, de modo que el pulsador tiene efecto real en Node-RED.

### Control desde el dashboard
Al activar *Calefacción* en el dashboard, el nodo recibe la orden y activa el relé (en simulación lo escribe por el monitor serie), y confirma el nuevo estado por su topic de sensores.