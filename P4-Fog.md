# P4 – Fog Computing

En esta práctica se añade a la arquitectura un **nodo Fog**: una **Raspberry Pi 4** que actúa como
broker MQTT principal del sistema. El Cloudlet de la P3 (portátil) pasa a ser el **broker de
respaldo**, y los nodos IoT cambian a él automáticamente si el Fog deja de responder.

| Capa | Equipo | Función |
|---|---|---|
| Nodos IoT | ESP32 (FireBeetle 2 ESP32-S3) | Sensores y actuadores de cada habitación |
| **Fog** | **Raspberry Pi 4** (`roomsense-fog`, IP fija `172.20.10.12`) | **Broker MQTT principal** (Mosquitto) |
| Cloudlet | Portátil (Ubuntu) | Broker de respaldo, Node-RED y dashboard |

El Fog lo ha montado **Manuel Estévez**. Los ficheros de configuración están en
[`fog_p4/`](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/fog_p4):

| Fichero | Equipo | Contenido |
|---|---|---|
| `mosquitto_napiot.conf` | Raspberry Pi (Fog) | Broker escuchando en el puerto 1883 para los nodos |
| `bridge-fog_cloudlet.conf` | Portátil (Cloudlet) | Puente MQTT entre el Cloudlet y el Fog |

---

## 1. Puesta en marcha de la Raspberry Pi

### 1.1 Sistema operativo
Se instaló **Raspberry Pi OS Lite (64 bits)**, sin escritorio, en la microSD con Raspberry Pi Imager.
Esta versión del sistema se configura con **cloud-init** en el primer arranque, así que el
usuario, el nombre del equipo (`roomsense-fog`), la zona horaria, el SSH y la red WiFi se
definieron en los ficheros `user-data` y `network-config` de la partición de arranque.

La Raspberry se administra en remoto por **SSH** desde el portátil, sin monitor ni teclado. Tras el
primer arranque se comprobó que estaba conectada a la red y con acceso a internet:

<img width="700" alt="Raspberry(1)" src="https://github.com/user-attachments/assets/b36d7081-b16c-4368-a40f-ce038326e1fb" />


### 1.2 Broker MQTT (Mosquitto)
Se instaló Mosquitto como servicio, para que arranque automáticamente con la Raspberry:

    sudo apt install -y mosquitto mosquitto-clients
    sudo systemctl enable mosquitto

Para que los nodos IoT puedan conectarse, se añadió el fichero `/etc/mosquitto/conf.d/napiot.conf`
(el mismo que en el Cloudlet):

    listener 1883
    allow_anonymous true

El broker queda activo y escuchando conexiones de cualquier equipo (`0.0.0.0:1883`):

<img width="800" alt="Raspberry(2)" src="https://github.com/user-attachments/assets/d4bd92fd-9184-4985-8550-5d2029dcce26" />


### 1.3 IP fija
Los nodos se conectan al Fog por su IP, así que esta no puede cambiar. Con NetworkManager se fijó
la dirección **`172.20.10.12`**, alta dentro del rango de la red para no coincidir con las que se
asignan automáticamente:

    sudo nmcli con mod "netplan-wlan0-iPhone de Manuel Amigo" ipv4.method manual \
      ipv4.addresses 172.20.10.12/28 ipv4.gateway 172.20.10.1 ipv4.dns 172.20.10.1
    sudo nmcli con up "netplan-wlan0-iPhone de Manuel Amigo"

<img width="900" alt="Raspberry(3)" src="https://github.com/user-attachments/assets/fdbba549-7e39-43b8-9a45-6131aa333aab" />

Comprobación de la IP fija (método `manual`) y de la conexión a internet:

<img width="800" alt="Raspberry(5)" src="https://github.com/user-attachments/assets/517a7661-bcf6-4a04-91ec-2320d93dbd17" />

Además, se desactivó la configuración de red de cloud-init para que no pueda sobrescribir la IP
fija en futuros arranques:

    echo "network: {config: disabled}" | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg

### 1.4 Prueba desde otro equipo
Desde el portátil se publicó un mensaje en el Fog y se recibió con un suscriptor, también en el
Fog. Es la misma conexión que harán los nodos ESP32:

<img width="900" alt="Raspberry(6)" src="https://github.com/user-attachments/assets/6541aa4f-3997-4bf0-af5b-7bad21f0f673" />

### 1.5 Arranque autónomo
Tras reiniciar la Raspberry, sin hacer nada más, conserva su IP fija y el broker vuelve a estar
activo y escuchando. El Fog funciona cada vez que se enciende:

<img width="800" alt="Raspberry(8)" src="https://github.com/user-attachments/assets/1cfcb5ea-1417-485f-9808-9ec6ae019112" />

---

## 2. Puente MQTT entre el Cloudlet y el Fog
Ahora los nodos publican en el **Fog**, pero Node-RED se ejecuta en el **Cloudlet** y lee del broker
local. Para que los datos lleguen al dashboard, y las órdenes del dashboard a los nodos, se
configuró un **puente (bridge) de Mosquitto** en el Cloudlet, en
`/etc/mosquitto/conf.d/bridge-fog.conf`:

    connection fog
    address 172.20.10.12:1883
    topic roomsenseg3/# both 0
    cleansession true
    restart_timeout 5

El broker del Cloudlet se conecta al del Fog y copia en **ambos sentidos** todos los mensajes del
proyecto (`roomsenseg3/#`). Así Node-RED no cambia (sigue usando `localhost`) y recibe los datos
tanto si los nodos están conectados al Fog como al Cloudlet. Si el Fog se cae, el puente se
reconecta solo cada 5 s.

Un mensaje publicado en el Fog llega al broker del Cloudlet:

<img width="900" alt="Raspberry(9)" src="https://github.com/user-attachments/assets/ac51793b-b5d4-4f9c-b5ff-cb735f88a68b" />

Y en sentido contrario, un mensaje publicado en el Cloudlet llega al Fog:

<img width="900" alt="Raspberry(10)_final" src="https://github.com/user-attachments/assets/bb6b7eb2-b020-46cc-a367-016f8447ad2f" />

---

## 3. Fog principal y Cloudlet de respaldo
El firmware del nodo 2 (Federico Mahy,
[`nodo2FirmwareFogCloudlet`](https://github.com/JorgeOteroPailos/control-de-habitaciones/tree/main/Federico%20Mahy/nodo2FirmwareFogCloudlet))
se conecta primero al Fog y, si no responde, al Cloudlet. Estando en el Cloudlet, comprueba cada
30 s si el Fog ha vuelto y, en ese caso, regresa a él. Se probó contra el Fog de la Raspberry, con
el nodo en modo simulación.

### 3.1 Nodo conectado al Fog
El nodo publica la presencia en el Fog y, gracias al puente, los datos llegan a Node-RED en el
Cloudlet:

<img width="700" alt="Captura desde 2026-12-12 17-52-22" src="https://github.com/user-attachments/assets/ed32e7f3-790f-44cc-9239-febcbceb0166" />


<img width="500" alt="Captura desde 2026-12-12 17-52-08" src="https://github.com/user-attachments/assets/8e83cfa7-d2e6-46ca-8bea-bbdf473292cb" />


### 3.2 Caída del Fog
Se detuvo el broker de la Raspberry para simular una caída del Fog:

<img width="600" alt="Captura desde 2026-12-12 17-53-54" src="https://github.com/user-attachments/assets/4017a75c-799a-4b84-8e82-5298ae8a0f78" />

El nodo detecta que el broker ha caído, no consigue conectar con el Fog (`estado -2`) y se
conecta al Cloudlet en pocos segundos. Node-RED sigue recibiendo los datos sin interrupción:

<img width="800" alt="Captura desde 2026-12-12 17-54-06" src="https://github.com/user-attachments/assets/7ade2b33-7147-4bc0-a4e7-288eee0e49de" />

<img width="500" alt="Captura desde 2026-12-12 17-54-21" src="https://github.com/user-attachments/assets/5236b9fb-083e-469b-b1c5-936e177c0107" />

### 3.3 Recuperación del Fog
Al volver a arrancar el broker de la Raspberry, el nodo detecta que el Fog responde y vuelve a él:

<img width="600" alt="Captura desde 2026-12-12 17-54-50" src="https://github.com/user-attachments/assets/25484b6f-2a4b-4762-980d-098cc6a33ee0" />

<img width="800" alt="Captura desde 2026-12-12 17-55-07" src="https://github.com/user-attachments/assets/e3def3b7-eb3a-4e48-8b5c-1df14b1655fd" />

Justo después de volver al Fog, el nodo recibe una orden de luz desde Node-RED (`luz = ON`): las
órdenes también llegan a través del Fog y el puente. Node-RED sigue recibiendo los datos del nodo:

<img width="500" alt="Captura desde 2026-12-12 17-55-29" src="https://github.com/user-attachments/assets/893c33bb-b7f8-47c5-979b-82b9c5fec92d" />

---

## 4. Montaje
<img width="500" alt="WhatsApp Image 2026-12-13 at 21 06 22" src="https://github.com/user-attachments/assets/1c318e6b-653b-4fb3-9a46-bc9690ac75a1" />

Raspberry Pi 4 en su caja, alimentada por USB-C y conectada por WiFi a la red de los nodos. El LED
rojo indica alimentación. Se administra por SSH desde el Cloudlet, sin monitor ni teclado.