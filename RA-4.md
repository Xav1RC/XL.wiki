Aquest és el resum exhaustiu i detallat dels tres materials seleccionats (**Routers i enrutament**, **Tecnologies sense fils** i **Switchos i VLANs**):

---

### **1. Routers i enrutament (RA 4.1)**

* **Funció de l'encaminador i diferència amb el commutador:**
  * **Commutador (Switch):** Dispositiu de **capa 2** (Enllaç de dades) que interconnecta equips dins de la mateixa xarxa local (LAN). Utilitza una **taula de MACs** per enviar els paquets únicament al port de destinació, eliminant les col·lisions característiques dels antics *hubs*.
  * **Encaminador (Router):** Dispositiu de **capa 3** (Xarxa) dissenyat per interconnectar diferents subxarxes o xarxes (com connectar una LAN a Internet) i dirigir el tràfic segons les adreces IP. Cada interfície del router pertany a una xarxa diferent i té la seva pròpia adreça IP.
* **Procés de reexpedició de paquets:**
  * Quan un equip envia dades a un destinatari fora de la seva subxarxa local, transmet el paquet a la seva **porta d'enllaç per defecte** (*default gateway*).
  * En rebre el paquet IP encapsulat en una trama Ethernet, el router l'extreu, en modifica el camp **TTL** (*Time to Live*) i el torna a encapsular en una nova trama Ethernet adreçada al següent salt o al destí final.
* **Taula de rutes i els seus paràmetres:**
  * La **taula de rutes** associa les adreces de xarxa de destí amb la IP del següent salt (*next hop*).
  * **Ruta per defecte (`0.0.0.0/0`):** Permet enviar qualsevol paquet amb un destí no especificat explicitament a la taula cap a una IP concreta (habitualment la sortida cap a Internet).
  * **Mètrica (pes):** Valor que indica el cost o retard per arribar a la xarxa de destí. Es calcula segons el nombre de salts (en el protocol **RIP**) o la velocitat/amplada de banda de la línia (en **OSPF**). Sempre es tria la ruta amb la mètrica més baixa.
  * **Distància administrativa:** Mesura la fiabilitat de la font d'informació de la ruta per triar la millor opció quan es reben rutes cap al mateix destí des de diferents orígens. Les rutes estàtiques tenen valor 1 (màxima confiança), OSPF té 110 i RIP té 120.
* **Tipus d'encaminament:**
  * **Estàtic:** Les rutes s'introdueixen manualment per l'administrador. És senzill i indicat per a xarxes molt petites o per definir la ruta per defecte, però no s'adapta automàticament a les fallades.
  * **Dinàmic:** Els routers utilitzen protocols per intercanviar informació automàticament sobre les xarxes a l'abast i construir la taula de rutes. S'adapta a fallades buscant rutes alternatives.
  * **Protocols dinàmics en LAN:** Els més estesos són **RIPv2** (que inclou la màscara de xarxa, a diferència de RIPv1 que la deduïa per classes) i **OSPF**.
* **Configuració pràctica:**
  * **Cisco (Packet Tracer):** Permet assignar IPs a interfícies, afegir rutes estàtiques (`ip route ...`) o publicar xarxes per RIP.
  * **MikroTik (WinBox):** Les rutes es gestionen des de `IP -> Routes` i el protocol RIP es configura afegint les xarxes a `Routing -> RIP -> Networks`.

---

### **2. Tecnologies sense fils (RA 4.2)**

* **Fonaments de la comunicació sense fils:**
  * Utilitza **ones electromagnètic/radiofreqüència (RF)** i **infrarojos (IR)** com a mitjà de transmissió. La radiofreqüència pot travessar obstacles, cobrir grans distàncies i assolir altes velocitats.
  * **Espectre de ràdio:** Es divideix en zones llicenciades (com la telefonia mòbil) i **bandes no llicenciades** utilitzades per la majoria de xarxes sense fils (com 2.4 GHz, 5 GHz i 6 GHz).
* **Avantatges i limitacions:**
  * **Avantatges:** Mobilitat, escalabilitat, flexibilitat, reducció de costos d'instal·lació i facilitat d'ampliació.
  * **Limitacions:** Susceptible a **interferències** d'altres dispositius (microones, telèfons sense fils) per operar en bandes lliures, riscos de seguretat (el mitjà és obert) i una velocitat/fiabilitat inferior a les xarxes cablejades.
* **Tipus de xarxes sense fils:**
  * **WPAN:** Xarxes d'àrea personal (Bluetooth, IR).
  * **WLAN:** Xarxes d'àrea local sense fils basades en els estàndards **IEEE 802.11** (Wi-Fi).
  * **WWAN:** Xarxes d'àrea extensa (telefonia mòbil GSM, 4G, 5G o enllaços per satèl·lit).
* **Evolució dels estàndards IEEE 802.11 (Wi-Fi):**
  * **802.11b:** Banda de 2.4 GHz, velocitat màxima d'11 Mbps.
  * **802.11a:** Banda de 5 GHz, fins a 54 Mbps (incompatible amb 2.4 GHz).
  * **802.11g:** Banda de 2.4 GHz, fins a 54 Mbps (compatible amb 802.11b).
  * **802.11n (Wi-Fi 4):** Operació en 2.4 GHz i 5 GHz, fins a 600 Mbps, permet la combinació de canals.
  * **802.11ac (Wi-Fi 5):** Banda de 5 GHz, fins a 3.2–6.9 Gbps.
  * **802.11ax (Wi-Fi 6 / 6E):** Bandes de 2.4, 5 i 6 GHz, fins a 9.6 Gbps.
  * **802.11be (Wi-Fi 7):** Bandes de 2.4, 5 i 6 GHz, velocitats de fins a 46 Gbps.
  * La **Wi-Fi Alliance** és l'organització encarregada de certificar la interoperabilitat dels equips entre diferents fabricants.
* **Components i topologies WLAN:**
  * **Clients (STA / Station):** Dispositius finals amb targeta NIC sense fils.
  * **Punt d'Accés (AP):** Dispositiu que fa de pont entre la xarxa sense fils (802.11) i la LAN cablejada (802.3 Ethernet).
  * **Topologia Ad-hoc:** Connexió directa *peer-to-peer* entre clients sense AP.
  * **Mode Infraestructura:** Controlat per un AP que gestiona les comunicacions de la seva cel·la o **BSS** (*Basic Service Set*).
  * **ESS (*Extended Service Set*):** Unió de múltiples BSS connectats per un sistema de distribució per ampliar la cobertura compartint el mateix **SSID**. Les cel·les adjacents s'han de solapar un **10%** per permetre el *roaming*.
  * **SSID:** Identificador alfanumèric de 32 caràcters que defineix la WLAN.
  * **Antenes:** Direccionals (concentren la potència) o Omnidireccionals (emeten en totes direccions).
* **Canals i control d'accés al medi:**
  * **Canals:** Divisions de l'espectre. En la banda de 2.4 GHz (canals 1 al 13 a Europa), cal utilitzar canals separats per 5 números (com els canals **1, 6 i 11**) en cel·les adjacents per evitar el solapament.
  * **CSMA/CA:** Mètode d'accés amb detecció de portadora i evitació de col·lisions que realitza una reserva del canal abans de transmetre.
  * **Mecanisme RTS / CTS / ACK:** Soluciona el problema de la "estació oculta". El client envia un **RTS** (*Request to Send*), l'AP respon amb un **CTS** (*Clear to Send*) a tots els nodes i, en completar la recepció, emet un **ACK** (*Acknowledgement*).
* **Seguretat en WLAN:**
  * **Amenaces:** *War Driving*, *War Walking*, *Rogue APs* (punts d'accés no autoritzats), *Evil Twin* o la captura passiva de paquets.
  * **Mesures bàsiques (insuficients per si soles):** Ocultar l'SSID (*desactivar SSID broadcast*) i el **filtrat per adreces MAC** (fàcilment clonable per atacants).
  * **Autenticació:** Oberta (pública), **PSK** (*Pre-shared key*, mateixa clau per a tots) o **EAP** (autenticació bidireccional per usuari/contrasenya mitjançant un servidor **RADIUS**).
  * **Xifrat de dades:**
    * **WEP:** Obsolet i extremadament vulnerable a atacs.
    * **WPA / WPA2 / WPA3:** Protocols segurs que generen claus dinàmiques per a cada connexió.

---

### **3. Switchos i VLANs (RA 4.3)**

* **Concepte i avantatges de les VLANs:**
  * **VLAN (*Virtual LAN*):** Divisió lògica d'una xarxa física en diverses subxarxes independents a **capa 2** (Ethernet) sense necessitat de duplicar el hardware físic. Els ordinadors de diferents VLANs estan aïllats i no es poden veure directament a capa 2.
  * **Avantatges principals:**
    * **Seguretat:** Segmentació del tràfic per departaments.
    * **Estalvi de costos:** Permet aprofitar tots els ports d'un switch de 24 ports per a diferents xarxes sense comprar un switch físic per a cadascuna.
    * **Millora del rendiment:** Redueix la mida dels dominis de *broadcast* (els missatges de difusió només arriben als membre de la mateixa VLAN).
    * **Priorització del tràfic (QoS):** Permet assignar diferents prioritats segons el tipus de dades (veu, vídeo, dades).
* **Paràmetres i identificació:**
  * **VID (*VLAN ID*):** Identificador numèric de 12 bits amb valors entre l'**1 i el 4094** (el 0 i el 4095 estan reservats).
  * **Nom:** Etiqueta per facilitar la gestió de l'administrador.
  * **VLAN per defecte:** Sol ser la **VLAN 1**, assignada inicialment a tots els ports del switch.
  * **VLAN administrativa:** VLAN específica reservada per accedir a la configuració dels dispositius de xarxa.
* **Tipus de ports i enllaços:**
  * **Ports d'accés (*Untagged*):** Ports on es connecten dispositius finals (PCs, impressores). Només poden pertànyer a una única VLAN i el tràfic hi circula sense etiquetar.
  * **Ports troncals (*Tagged / Trunk*):** Ports que interconnecten switches entre si o switches amb encaminadors. Permeten el pas de tràfic de múltiples VLANs i les dades hi circulen etiquetades.
  * **VLAN Nativa:** Defineix a quina VLAN pertany el tràfic que viatja *sense etiquetar* per un port troncal. Permet connectar switches no gestionables o dispositius antics a la xarxa.
* **Etiquetatge de trames (Estàndard IEEE 802.1Q):**
  * Per circular per un enllaç troncal, es modifica la trama Ethernet afegint una capçalera de **4 bytes** (amb el codi EtherType `0x8100`) desprès de la MAC d'origen.
  * **Camps de l'etiqueta 802.1Q:**
    * **VID (12 bits):** Identificador de la VLAN.
    * **PCP (3 bits):** Indica la prioritat de la trama.
    * **DEI (1 bit):** Indica si la trama es pot descartar en cas de congestió.
  * L'etiquetatge augmenta la mida màxima permassa de la trama Ethernet de 1.518 a **1.522 bytes**.
* **Encaminament entre VLANs (*Inter-VLAN Routing*):**
  * Com que les VLANs estan aïllades a capa 2, cal un router (o un switch de capa 3) per comunicar-les.
  * **Opció 1 (Una interfície física per VLAN):** Es connecta un cable des del switch al router per a cada VLAN. És senzill però consumeix molts ports.
  * **Opció 2 (Enllaç troncal / *Router-on-a-Stick*):** S'utilitza un únic enllaç troncal connectat al router. Al router se li configuren **subinterfícies virtuals** (una per a cada VLAN) associades al seu corresponent VID i amb una adreça IP pròpia.
* **Consideracions de disseny:**
  * Canviar la VLAN d'administració a un número diferent de l'1 per motius de seguretat.
  * No deixar cap dispositiu connectat a VLANs no utilitzades.
  * Assegurar que tots els servidors d'un grup pertanyin a la mateixa VLAN per localitzar el tràfic.

---
