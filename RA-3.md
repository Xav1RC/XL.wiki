Aquest és el resum exhaustiu dels tres materials seleccionats (**IPv4 i configuració de commutadors i encaminadors**, **Adreces de xarxa IPv6** i **Serveis de xarxa**):

---

### **1. Adreçament i configuració en IPv4**

* **Estructura de l'adreça IPv4:** Cada host en una xarxa IP requereix una adreça única per comunicar-se. Les adreces IPv4 consten de **32 bits** (4 bytes) expressats en notació decimal amb punts. Una adreça es divideix en dues parts: el **número de xarxa** i el **número de host**.
* **Màscara de subxarxa i encaminament:** La màscara de subxarxa (també de 32 bits) utilitza uns (`1`) per indicar la porció de xarxa i zeros (`0`) per a la de host. Permet als hosts determinar si un paquet té un destí local (enviament directe) o remot (enviament a través del **gateway** o porta d'enllaç). En una màscara /24 (255.255.255.0) hi ha 254 adreces útils per a hosts.
* **Classes d'adreces i CIDR:** Classificació tradicional amb màscara per defecte:
  * **Classe A:** `1.0.0.0` a `127.255.255.255` (màscara `255.0.0.0` /8).
  * **Classe B:** `128.0.0.0` a `191.255.255.255` (màscara `255.255.0.0` /16).
  * **Classe C:** `192.0.0.0` a `223.255.255.255` (màscara `255.255.255.0` /24).
  * **Classe D** (Multicast) i **Classe E** (Experimental).
  * **CIDR (Classless Interdomain Routing):** Sistema d'adreçament sense classe que especifica la màscara afegint la longitud del prefix (ex. `/24`).
* **Adreces privades i reservades:** Segons la RFC 1918, les adreces privades no s'enruten a Internet i s'utilitzen dins les organitzacions (`10.0.0.0/8`, `172.16.0.0/12` i `192.168.0.0/16`). Altres adreces especials inclouen **Loopback** (`127.0.0.1`) per a proves internes, **APIPA** (`169.254.0.0/16`) quan falla el DHCP i el bloc d'adreces **Bogon** reservades o no assignades.
* **Patrons d'enviament de tràfic:**
  * **Unicast:** Enviament d'un host origen a un sol host destí específic.
  * **Multicast:** Enviament a un grup de hosts (Classe D, adreça MAC `01:00:5e:...`).
  * **Broadcast:** Enviament a tots els hosts de la subxarxa (IP amb tots els bits de host a `1` o `255.255.255.255`, MAC `ff:ff:ff:ff:ff:ff`).
* **Assignació d'adreces i NAT:**
  * **Estàtica:** Configuració manual de la IP, màscara, gateway i DNS.
  * **Dinàmica (DHCP):** Configuració automàtica mitjançant el procés **DORA** (*Discover*, *Offer*, *Request*, *ACK*).
  * **NAT (Network Address Translation):** Tradueix adreces IP privades locals a una adreça IP pública global en el router/gateway per permetre la navegació a Internet i estalviar adreces.

---

### **2. El protocol IPv6 i la seva implementació**

* **Motius del canvi i estructura:** Atès l'esgotament de les adreces IPv4 (32 bits, 4,29 milers de milions), IPv6 introdueix un espai d'adreçament de **128 bits** (\\(3,4 \times 10^{38}\\) adreces). S'expressa en **hexadecimal** (base 16) en 8 grups de 4 dígits separats per dos punts (`x:x:x:x:x:x:x:x`).
* **Regles de simplificació d'adreces:**
  1. **Omissió de zeros inicials:** Es poden reduir els zeros a l'esquerra de cada grup de 4 dígits.
  2. **Omissió de grups de zeros:** Es pot substituir una seqüència contínua de grups de zeros per dos punts dobles (`::`), utilitzat un sol cop per adreça.
* **Mecanismes de transició i coexistència:**
  * **Dual-stack:** Dispositius i routers que executen simultàniament les piles IPv4 i IPv6.
  * **Tunneling:** Transport de paquets IPv6 encapsulats dins de paquets IPv4.
  * **NAT64:** Traducció directa de paquets entre xarxes IPv6 i IPv4.
* **Tipus d'adreces IPv6:**
  * **Unicast Global (GUA):** Adreces públiques úniques a nivell mundial i enrutables a Internet. Estructura: Prefix de ruteig global (48 bits) + ID de subxarxa (16 bits) + ID d'interfície (64 bits).
  * **Link-Local (LLA):** Obligatòries a cada interfície amb IPv6. Només funcionen dins la mateixa subxarxa local i no s'enruten fora d'aquesta. Utilitzen el prefix `FE80::/10`.
  * **Local Única (ULA):** Equivalents a les privades d'IPv4 per a xarxes corporatives (prefix `FC00::/7` o `FD00::/8`).
  * **Loopback:** Adreça `::1` utilitzada per a autoproves.
  * **Multicast:** Envia un paquet a múltiples interfícies. **Elimina el broadcast d'IPv4**. El grup de tots els nodes és `FF02::1`.
  * **Anycast:** Assignada a múltiples dispositius; el paquet s'encamina al node geogràficament o lògicament més proper (molt usat en servidors DNS).
* **Assignació dinàmica d'IPs a IPv6:**
  * **SLAAC (Stateless Address Autoconfiguration):** Els hosts generen la seva IP automàticament a partir dels missatges *Router Advertisement* (RA) de l'encaminador, sense requerir un servidor DHCPv6.
  * **DHCPv6:** Proporciona adreçament i dades addicionals com servidors DNS.
  * **Generació de l'ID d'interfície:** Pot fer-se mitjançant el procés **EUI-64** (que afegeix `FFFE` al mig de la MAC de 48 bits i inverteix el bit U/L) o mitjançant identificadors generats aleatòriament.

---

### **3. Serveis de xarxa, protocols de transport i models en capes**

* **Model Client/Servidor:** Arquitectura on el **client** envia una petició (*request*) i el **servidor** la processa i retorna una resposta (*response*).
* **Protocols de la Capa de Transport (L4):**
  * **TCP (Transmission Control Protocol):** Protocol orientat a connexió, fiable, amb control de flux, retransmissió d'errors i confirmació de recepció (*ACK*). Utilitzat per HTTP, HTTPS, FTP, SMTP, SSH.
  * **UDP (User Datagram Protocol):** Protocol no orientat a connexió, sense confirmacions ni retransmissions, molt més ràpid. Utilitzat en *streaming*, VoIP i DNS.
* **Ports i Sockets:**
  * Les adreces IP identifiquen els hosts, mentre que els **ports** identifiquen l'aplicació o servei intern. Un **socket** és la combinació de la IP i el port d'origen juntament amb la IP i el port de destí.
  * Classificació segons la ICANN: **Ben coneguts** (`0-1023`), **Registrats** (`1024-49151`) i **Privats/Dinàmics** (`49152-65535`).
  * **Ports ben coneguts destacats:**
    * **20/21:** FTP (21 per a control, 20 per a transferència de dades).
    * **22:** SSH (accés remot xifrat i segur).
    * **23:** Telnet (accés remot en text pla, no segur).
    * **25:** SMTP (enviament de correu electrònic).
    * **53:** DNS (resolució de noms).
    * **67/68:** DHCP (67 servidor, 68 client).
    * **80 / 443:** HTTP i HTTPS (navegació web estàndard i xifrada).
    * **110 / 143:** POP3 (descarrega el correu i l'esborra del servidor) i IMAP (manté els missatges sincronitzats al servidor).
* **Serveis d'Aplicació Clau:**
  * **DNS (Domain Name Service):** Tradueix noms de domini amigables a adreces IP mitjançant una estructura jeràrquica (servidors arrel, TLD i servidors locals).
  * **FTP:** Permet la càrrega, descàrrega i gestió de fitxers remots.
  * **Correu electrònic:** Utilitza **MTA** (*Mail Transfer Agent*) per al transport via SMTP i **MDA** (*Mail Delivery Agent*) per al lliurament local.
  * **VoIP i Missatgeria Instantània:** Transmissions de veu digitalitzada sobre paquets IP i esquemes de comunicació P2P o mitjançant servidors de xat.
* **Models de xarxa en capes i Encapsulació:**
  * **Model TCP/IP (4 capes):** Aplicació (L4), Transport (L3), Internet (L2) i Accés a la Xarxa (L1).
  * **Model OSI (7 capes):** Aplicació (L7), Presentació (L6), Sessió (L5), Transport (L4), Xarxa (L3), Enllaç de dades (L2) i Física (L1).
  * **Unitats de Dades del Protocol (PDU):** Les dades de l'aplicació s'encapsulen successivament en **Segments** (Transport), **Paquets/Datagrames** (Xarxa/Internet), **Trames** (Enllaç de dades) i **Bits** (Física). Al receptor es realitza el procés invers de **desencapsulació**.
