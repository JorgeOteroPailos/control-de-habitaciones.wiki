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
**Código:** [carpeta](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/Federico%20Mahy)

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

## Nodo 3 – Calidad del aire y luz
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
<!-- Topics MQTT que usa y captura del nodo Debug recibiendo datos -->

---

## Nodo 4 – Ventana
**Responsable:** George Raynnier Cardozo M.
**Código:** [carpeta](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/George/)
### Diseño en Fritzing
<img width="600" height="400" alt="Nodo_George1" src="https://github.com/user-attachments/assets/9e0aefe0-508e-4ce6-bc12-886179786ed4" />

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

* Montaje prototipo en **protoboard** sobre la placa **DFRobot FireBeetle 2 ESP32-S3** con resistencias limitadoras de `220 Ω` para las etapas de salida y bus común de alimentación (`3V3`, `5V` y `GND`), listo para migración a placa perforada o PCB dedicada.

### Montaje real
* **Control en lazo cerrado (Servo + Sensor Hall):** Al recibir la orden de cierre por MQTT, el servomotor avanza progresivamente **mientras el sensor Hall no confirme presencia magnética (`HIGH`)**. En el instante en que el imán alcanza el sensor (`LOW`), el firmware detiene el motor al momento para evitar sobreesfuerzos mecánicos y publica la confirmación hacia Node-RED.
* **Pruebas en vivo:** Verificado el accionamiento bidireccional entre el **Dashboard 2.0 / Sinóptico SCADA** y la placa física (encendido de indicadores de luz/calefacción y monitorización del recorrido de apertura y cierre de ventana).

### Pruebas de funcionamiento, conexión y comunicación.
    Led amarillo iluminación, led rojo sobre el protoboard calefacción. 
<img width="800" height="500" alt="20261127_205613" src="https://github.com/user-attachments/assets/9cc6f80d-1361-435e-9c6f-91bd1c36f57c" />

    El Led verde de la placa FireBeetle2 indica actividad del servo (apertura y cierre de ventana).
<img width="800" height="500" alt="20261127_205455" src="https://github.com/user-attachments/assets/7b4fc3ce-f7ca-41a0-b94f-f37d27d0859a" />

### Conexión con Node-RED
* **Bróker MQTT:** `test.mosquitto.org` (Puerto `1883`).
* **Suscripción (Órdenes desde Dashboard / Sinóptico SCADA):**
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