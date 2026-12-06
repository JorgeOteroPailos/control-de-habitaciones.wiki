# P3 – Cloudlet (Edge Computing)

En esta práctica se rediseña la arquitectura Cloud de la P1 hacia el paradigma **Edge Computing**.
El broker MQTT y Node-RED dejan de ejecutarse en la nube (broker público `test.mosquitto.org` y
GitHub Codespaces) y pasan a un **Cloudlet**: un equipo situado en la misma red local que los
nodos IoT. Así los datos no salen de la red local, la latencia es menor y el sistema no depende
de servicios externos para funcionar.

| | Arquitectura Cloud (P1 y P2) | Arquitectura Edge (P3) |
|---|---|---|
| Broker MQTT | Público: `test.mosquitto.org` | **Mosquitto** privado en el Cloudlet |
| Node-RED | GitHub Codespaces | **Local** en el Cloudlet (`localhost:1880`) |
| Conexión de los nodos | A través de internet | Por la **red local** (WiFi) |
| Dashboard | En la nube | Servido por el Cloudlet |

El Cloudlet es el portátil de **Manuel Estévez** (Ubuntu). Los ficheros del Cloudlet están en la
carpeta [`cloudlet_p3/`](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/cloudlet_p3)
del repositorio:

| Fichero | Contenido |
|---|---|
| `flows.json` | Flujos de Node-RED del Cloudlet (todo el proyecto con el broker local) |
| `package.json` | Módulos de la paleta necesarios (Dashboard 2.0, OpenWeatherMap, SenseHAT Simulator…) |
| `mosquitto_napiot.conf` | Configuración de Mosquitto para aceptar conexiones de los nodos |

---

## 1. Despliegue del Cloudlet

### 1.1 Broker MQTT (Mosquitto)
Mosquitto se instaló como servicio del sistema, de modo que arranca solo al encender el equipo:

    sudo apt install -y mosquitto mosquitto-clients
    sudo systemctl enable mosquitto
    sudo systemctl start mosquitto

Para comprobar su funcionamiento se abrió un suscriptor al topic `test/topic` en un terminal y se
publicó un mensaje desde otro:

<img width="1320" height="727" alt="NAP_P3_Cap1" src="https://github.com/user-attachments/assets/abd6c69a-891b-48c9-a2bc-e3d1825d68d6" />


Por defecto, Mosquitto solo acepta conexiones del propio equipo. Para que los nodos IoT puedan
conectarse se creó el fichero `/etc/mosquitto/conf.d/napiot.conf`:

    listener 1883
    allow_anonymous true

La primera línea indica el puerto en el que escucha el broker y la segunda permite conexiones
externas sin autenticación. Tras crearlo se reinició el servicio con
`sudo systemctl restart mosquitto`. Como Mosquitto ya se ejecuta como servicio, la configuración
se carga desde la carpeta `conf.d`, en lugar de lanzar el broker a mano con `mosquitto -c`, que
daría conflicto con el puerto 1883 ya ocupado por el servicio.

### 1.2 Node-RED en local
Node-RED se instaló con `npm` y se ejecuta sobre la carpeta `datos_nodered` del repositorio, así
que el Cloudlet arranca directamente con todos los flujos del proyecto:

    sudo npm install -g --unsafe-perm node-red
    cd control-de-habitaciones/datos_nodered && npm install && cd ..
    node-red --userDir ./datos_nodered

El editor queda accesible en `http://localhost:1880`, con las pestañas de todo el grupo:

<img width="1315" height="727" alt="NAP_P3_Cap2" src="https://github.com/user-attachments/assets/30fe5e48-973e-402f-ab71-96c7f15a4f60" />


### 1.3 Prueba con SenseHAT Simulator
El nodo SenseHAT Simulator, que no funciona correctamente en la nube, sí funciona en local. Simula
una Raspberry Pi que envía periódicamente temperatura, humedad y presión. Se instaló desde
*Gestionar paleta* y se conectó a un nodo *debug*:

<img width="1155" height="571" alt="NAP_P3_Cap3" src="https://github.com/user-attachments/assets/0af79b6f-57ba-4959-9428-63ed480694d3" />

Desde la interfaz del simulador (*Open Simulator*) se cambió la temperatura a 22 °C, y el cambio
llegó a Node-RED:

<img width="1155" height="571" alt="NAP_P3_Cap4" src="https://github.com/user-attachments/assets/b4224534-284d-405d-826d-bb280c7d7f47" />

### 1.4 Conexión de Node-RED con el broker
Se creó un nodo *mqtt in* suscrito al topic `NAPIoT/P3` en el broker local (`localhost:1883`),
conectado a un nodo *debug*. Para probarlo se publicó un mensaje desde un terminal:

<img width="850" height="130" alt="NAP_P3_Cap5(1)" src="https://github.com/user-attachments/assets/0487e749-ef42-44d0-820c-f73e260d631b" />

El nodo aparece como **conectado** y el mensaje llega a la consola de depuración:

<img width="1152" height="283" alt="NAP_P3_Cap5(2)" src="https://github.com/user-attachments/assets/d658e0d4-06cb-417a-932d-9e920fc88d5c" />


### 1.5 Conexión de los nodos IoT con el Cloudlet
Para pasar el proyecto al Cloudlet solo hicieron falta dos cambios:

- **Node-RED:** la configuración del broker que comparten todos los nodos MQTT del proyecto pasó
  de `test.mosquitto.org` a `localhost`. Como es una única configuración, todos los flujos
  pasaron al broker local a la vez.
- **Nodos ESP32:** en el firmware de cada nodo, la constante `MQTT_HOST` pasó a ser la **IP del
  Cloudlet en la red local** (se obtiene con `hostname -I`). Los topics y el formato de los
  mensajes no cambian respecto a la P2.

Los nodos y el Cloudlet se conectaron a la misma red WiFi, y cada nodo empezó a publicar sus datos
de la **habitación 1** en el broker del Cloudlet. En la pestaña *Lógica hab1* se reciben los
mensajes de todos ellos.

**Nodo 2 – Presencia e iluminación (Federico Mahy):** el nodo publica la presencia en
`roomsenseg3/hab1/sensores`, y llega a Node-RED:

<img width="629" height="90" alt="WhatsApp Image 2026-12-06 at 21 13 42" src="https://github.com/user-attachments/assets/b0e38455-f8c2-47fd-9f39-766931d34e46" />

<img width="1187" height="690" alt="NAP_P3_Presencia" src="https://github.com/user-attachments/assets/efc6f9c7-56ca-47fd-9266-da3c00a88633" />


**Nodo 3 – Calidad del aire y luz (Jorge Otero):** el nodo publica CO₂, temperatura, humedad y luz:

<img width="1183" height="1080" alt="captura-p3-2" src="https://github.com/user-attachments/assets/b7bd4b78-8608-4e73-b995-6ff1c6081341" />

<img width="1187" height="690" alt="NAP_P3_SCD30" src="https://github.com/user-attachments/assets/d212860d-3b4f-4fd0-9dba-7391d4ff4a2d" />


**Nodo 4 – Ventana (George Raynnier) y Nodo 5 – Calefacción y modo (Mohamed Said):** el nodo 4
publica el estado de la ventana y el nodo 5 el del relé y el pulsador:

<img width="1183" height="1080" alt="captura3-mohamed" src="https://github.com/user-attachments/assets/bc14542f-6206-4a40-a7b8-44c47cb443dd" />

<img width="1187" height="690" alt="NAP_P3_Rele_Ventana" src="https://github.com/user-attachments/assets/f32ee70a-5410-468f-8ed1-a7bcf82bdf8c" />

**Nodo 1 – Pantalla (Manuel Estévez):** el nodo recibe desde el Cloudlet las páginas con los datos
de la habitación y publica su estado. La pantalla todavía no está disponible, así que funciona en
**modo simulación**, como en la P2: muestra por el monitor serie las dos líneas de 8 caracteres
que aparecerían en ella.

<img width="1273" height="462" alt="NAP_P3_Pantalla(1)" src="https://github.com/user-attachments/assets/5c962c61-6a26-47b5-9d40-48f2c12d76ea" />

<img width="1770" height="493" alt="NAP_P3_Pantalla(2)" src="https://github.com/user-attachments/assets/82d33bea-c674-4f27-abb2-ddcedb3a2215" />

---

## 2. Dashboard del Cloudlet
El dashboard del proyecto (Dashboard 2.0) se sirve ahora desde el propio Cloudlet en
`http://localhost:1880/dashboard`, y todos sus datos llegan por el broker local.

**Habitación 2 e históricos de temperatura y CO₂:**

<img width="1904" height="885" alt="NAP_P3_Dashboard(1)" src="https://github.com/user-attachments/assets/ee5a9b8d-f850-47bc-bb33-d464c43c12b1" />

**Sinóptico SCADA y clima exterior** (OpenWeatherMap, Santiago de Compostela):

<img width="1893" height="929" alt="Captura desde 2026-12-06 21-49-10" src="https://github.com/user-attachments/assets/766d61be-0847-4889-a0c0-df8610206b1a" />

### Control de los actuadores
El panel **Control de Actuadores** permite elegir la habitación y accionar la luz, la ventana, la
calefacción, el modo y el extractor o toldo. Cada orden se publica por el broker del Cloudlet en el
topic de actuadores de la habitación, y el panel muestra la última orden enviada:

<img width="1904" height="885" alt="NAP_P3_Dashboard(2)" src="https://github.com/user-attachments/assets/8c3d798d-842b-4c5d-a5dd-08d6f0518c01" />

Por ejemplo, al encender la luz de la habitación 1, el nodo 2 recibe la orden desde el Cloudlet y
la ejecuta:

<img width="918" height="95" alt="WhatsApp Image 2026-12-06 at 21 13 43" src="https://github.com/user-attachments/assets/6c317351-88e0-4393-9dc1-ecaa6cacd052" />

> Los indicadores de la tarjeta *Habitación 1* se adaptarán en la siguiente fase para combinar los
> mensajes parciales de cada nodo, ya que ahora varios nodos publican en la misma habitación, cada
> uno con sus propios campos.

---

## 3. Código
- **Cloudlet:** [`cloudlet_p3/`](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/cloudlet_p3),
  con los flujos de Node-RED, las dependencias de la paleta y la configuración de Mosquitto.
- **Firmware de los nodos:** en la carpeta de cada responsable. El único cambio respecto a la P2 es
  la dirección del broker (`MQTT_HOST` = IP del Cloudlet). 