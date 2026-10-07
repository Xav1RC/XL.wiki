### **1. Hardware del PC i la seva relació amb les xarxes**

* **Estructura i classes d'ordinadors:** Els equips informàtics es componen de **hardware** (components físics com la CPU, la placa mare, la memòria RAM i la targeta de xarxa o NIC), el **sistema operatiu** que gestiona aquests recursos, i les **aplicacions** (locals o de xarxa). Segons la seva funció, els ordinadors es classifiquen en equips d'usuari (ordinadors de sobretaula, portàtils, estacions de treball o *workstations*) i **servidors** (dissenyats en formats de torre, bastidor/rack o *blade*, així com ordinadors centrals o *mainframes* per a grans corporacions), els quals compten amb components redundants i capacitat per atendre múltiples peticions de xarxa.
* **Representació i mesura de dades:** La informació s'emmagatzema internament en format binari utilitzant **bits** (0 o 1) i **bytes** (grups de 8 bits), emprant codificacions com l'**ASCII** per representar caràcters. La capacitat s'organitza en potències de 2 (KiloByte, MegaByte, GigaByte, TeraByte).
* **Mitjans de transmissió i connexió:** Les dades viatgen mitjançant **polsos elèctrics** (cables metàl·lics), **polsos lluminosos** (fibra òptica) o **ones de ràdio** (tecnologia sense fils). Per connectar un equip a la xarxa s'utilitzen targetes de xarxa (**NIC** internes o externes via USB/ExpressCard), **mòdems**, **punts d'accés (AP)**, **extensors Wi-Fi** o dispositius **PLC** (que aprofiten la xarxa elèctrica).

---

### **2. Sistemes operatius i configuració de xarxa**

* **Funció del sistema operatiu:** Actua com a intermediari o "traductor" entre les aplicacions d'usuari i el hardware. Els sistemes operatius de xarxa (**NOS**) permeten compartir recursos locals com si estiguessin connectats directament a l'equip.
* **Configuració IP:** Per operar en una xarxa, qualsevol dispositiu necessita tres paràmetres fonamentals:  
  - L'**adreça IP** (identificador únic a la xarxa local)  
  - La **màscara de subxarxa** (que delimita la xarxa a la qual pertany)  
  - La **porta d'enllaç per defecte** o *gateway* (per accedir a xarxes exteriors com Internet).
* **Tipus d'adreçament:** L'adreça IP es pot assignar de manera **manual (estàtica)**, on l'administrador la fixa permanentment, o de manera **automàtica (dinàmica)** a través d'un servidor **DHCP**, que assigna i gestiona un conjunt d'adreces de forma escalable.
* **Denominació i manteniment:** Els equips s'identifiquen mitjançant noms únics que han de reflectir-ne la funció i la ubicació (per exemple, `Aula02_PC_13`) per facilitar l'administració i el manteniment. Per garantir la seguretat, és imprescindible mantenir el sistema operatiu actualitzat amb **pegats de seguretat** per corregir vulnerabilitats.

---

### **3. Connexió a la xarxa local i comunicació Ethernet**

* **Conceptes i rols de xarxa:** Les xarxes actuals evolucionen cap a **xarxes convergents**, que integren veu, vídeo i dades en una mateixa infraestructura. S'abasten des d'entorns domèstics i petita oficina (**SOHO**) fins a entorns empresarials. Els equips poden actuar com a **servidors** (ofereixen serveis) o **clients** (sol·liciten informació), o combinar ambdós rols en arquitectura **peer-to-peer (P2P)** o xarxes entre parells.
* **Topologies i regles de comunicació:** Les xarxes es planifiquen mitjançant **mapes físics** (ubicació real d'equips, cables i armaris) i **mapes lògics** (noms, adreces IP i grups). La comunicació està regida per **protocols** que defineixen la codificació, el format, l'encapsulació, la mida dels paquets, la temporalització (control de flux i col·lisions) i els patrons d'enviament (**Unicast**, **Multicast** i **Broadcast**).
* **Capa d'accés i Ethernet:** **Ethernet** és l'estàndard de facto per a xarxes cablejades. Cada interfície de xarxa s'identifica de forma unívoca mitjançant l'**adreça MAC** (adreça física de Capa 2). En la capa d'accés, els **switches** reenvien els paquets únicament al port del destinatari utilitzant la seva **taula de MACs**, superant les col·lisions dels antics **hubs**. El protocol **ARP** s'encarrega de traduir adreces IP a adreces MAC dins de la mateixa LAN mitjançant peticions de *broadcast*.

---

### **4. Capa de distribució, enrutament i planificació**

* **Capa de distribució i routers:** Quan la xarxa creix, es divideix en subxarxes interconnectades per **routers** (encaminadors). Els routers llegeixen la IP de destí i utilitzen **taules d'enrutament** per enviar el paquet cap a la xarxa corresponent, contenint els missatges de *broadcast* i afegint seguretat (firewall) i agrupament lògic per departaments.
* **Tràfic local vs. remot:** Si la IP de destí està a la xarxa local, l'enviament es fa directament a la MAC del host; si està en una xarxa remota, el missatge s'envia a la MAC del **gateway per defecte**.
* **Planificació i disseny:** La instal·lació d'una LAN requereix analitzar necessitats d'ús, condicions ambientals (temperatura, humitat, preses de corrent) i dissenyar les topologies físiques i lògiques abans de la compra d'equips. És recomanable crear i provar **prototips** (com amb *Packet Tracer*) i registrar una **línia de base** de rendiment per detectar anomalies futures. En entorns domèstics/SOHO s'utilitzen **dispositius multifunció** que integren router, switch i punt d'accés Wi-Fi en un sol equip.

---

### **5. Connexió a Internet a través d'un ISP**

* **Infraestructura global d'Internet:** Internet és una xarxa de xarxes interconnectades globalment mitjançant fibra òptica, enllaços satel·litals (com Starlink), comunicacions sense fils i cableat telefònic. Els **Proveïdors de Serveis d'Internet (ISP)** faciliten aquest accés des de **Punts de Presència (POP)** i s'interconnecten entre ells en Punts d'Intercanvi (**IXP** o punts neutres) i mitjançant cables submarins.
* **Tecnologies d'accés i connexió:** Les opcions per connectar-se a l'ISP inclouen línies telefòniques (RTB/DSL), cable, fibra òptica, línies dedicades (T1 per a grans empreses) o connexió satel·litària. El **mòdem** demodula i modula els senyals analògics/digitals (sovint integrat dins el router de l'usuari). Les connexions poden esser **asimètriques** (més velocitat de descàrrega que de càrrega, habituals en l'àmbit domèstic) o **simètriques** (mateixa velocitat en ambdós sentits, per a servidors o entorns professionals).
* **Serveis i operació dels ISP:** A més de la connexió, els ISP ofereixen correu, allotjament web (*hosting*), emmagatzematge, telefonia IP i seguretat. El tràfic es monitoritza des de la Central d'Operacions de Xarxa (**NOC**). Per comprovar la connectivitat i el temps de resposta extrem a extrem s'utilitza l'eina **ping**, mentre que **traceroute** mostra cadascun dels salts (routers) pels quals passa el paquet IP. Als NOC i grans instal·lacions d'ISP es fan servir equips d'alta capacitat (com **DSLAM** o **CMTS**) així com sistemes d'alimentació ininterrompuda (**SAI/UPS**) i climatització per garantir un funcionament continu.

🌐  Un recull gràfic generat per IA:  
[RA1_Fonaments_de_Xarxes_i_Connectivitat.pptx](https://github.com/user-attachments/files/33105832/RA1_Fonaments_de_Xarxes_i_Connectivitat.pptx)
