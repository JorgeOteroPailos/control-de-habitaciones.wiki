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
| 3 | Calidad del aire y luz | SCD30 (CO₂, temperatura, humedad), BH1750 (luz) | Por decidir |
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
**Responsable:** George Raynnier
**Código:** [carpeta](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/George)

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