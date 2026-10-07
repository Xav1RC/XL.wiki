Aquest és el resum del material seleccionat (**Bloc3-Ra5 Resolució de problemes de xarxa**):

---

### **1. El procés de resolució de problemes (Troubleshooting)**

* **Definició i metodologia:** La resolució de problemes és el procés d'identificar, localitzar i corregir les fallades detectades en una xarxa. Segueix un itinerari estructurat: definir el problema, recopilar fets, avaluar possibilitats de manera sistemàtica, desenvolupar i implementar un pla d'actuació, i observar els resultats (desfent els canvis si no funcionen).
* **Recopilació d'informació:** Cal verificar sempre la fallada, ja que les descripcions dels usuaris finals poden no ser precises o exactes. S'ha de recollir informació dels usuaris afectats, dels equips (marca, model, firmware, configuració i registres) i de la xarxa (topologia i canvis recents).
* **Documentació:** Registre imprescindible de tots els passos realitzats i resultats obtinguts (encara que no hagin funcionat) per servir de referència en futures incidències.

---

### **2. Tècniques i enfocaments de diagnòstic**

* **Enfocaments estructurats (per capes de protocol):**
  * **Dalt a baix (*Top-Down*):** Comença a la capa d'aplicació i baixa fins a la física; és adequada quan el problema sembla aïllat en una aplicació o host concret.
  * **Baix a dalt (*Bottom-Up*):** Comença a la capa física i va pujant; ideal per a fallades de hardware, cables o indicadors LED.
  * **Divideix i venceràs (*Divide and Conquer*):** Inicia el diagnòstic a la capa on se sospita que hi ha la fallada i es desplaça cap amunt o cap avall.
* **Enfocaments basats en l'experiència:**
  * **Prova i error:** S'aplica directament la solució més probable segons l'experiència del tècnic; és ràpida en situacions urgents, però si falla s'ha de passar a un mètode estructurat.
  * **Substitució:** Reemplaça un component o fitxer de configuració sospitós per un que estigui en bon estat.

---

### **3. Detecció de problemes físics, cablejat i indicadors LED**

* **Ús dels sentits:** Diagnòstic mitjançant la vista (cables desconnectats o en ports incorrectes, connectors malmesos, LEDs d'error), l'olfacte (components cremats), el tacte (sobreescalfament) i l'oïda (sorolls de ventiladors o xispas).
* **Estat dels indicadors LED:**
  * **Alimentació:** Verd continu indica funcionament correcte; si està apagat, hi ha una fallada elèctrica.
  * **Estat:** Verd per a funcionament normal, taronja per a errors corregibles de software i vermell per a fallades greus de hardware.
  * **Activitat/Enllaç:** Parpelleja quan hi ha tràfic de dades; verd fix indica connexió sense tràfic; taronja s'usa per a ajustos i apagat indica port desconnectat.
* **Errors comuns de cablejat:** Ús de tipus de cable inadequat (recte/creuat), terminació incorrecta (incompliment d'estàndards 568A/568B), destrenat excessiu (que genera diafonia), connectors desprotegits o longituds superiors als límits permessos.

---

### **4. Eines de programari i comandes CLI de diagnòstic**

* **`ipconfig` / `ifconfig`:** Mostra l'adreça IP, la màscara i el *gateway*. La variant `ipconfig /all` afegeix l'adreça MAC, servidors DNS i detalls de DHCP. Permet alliberar (`/release`) i renovar (`/renew`) la configuració IP.
* **`ping`:** Comprova la connectivitat enviant paquets eco ICMP. Si el *ping* a la IP té èxit però falla pel nom, indica una fallada de DNS; si falla a la IP local, s'ha de comprovar el *gateway* per determinar si el problema és intern o extern.
* **`tracert` / `traceroute`:** Identifica la ruta i cada router (salt) per on passa el paquet, localitzant on es perden o retarden les dades. Es pot usar amb paràmetres com `-d` (Windows) o `-n` (UNIX) per evitar la resolució inversa de DNS i accelerar el procés.
* **`netstat`:** Mostra les connexions xarxa actives i ports oberts locals i remots. Útil per identificar serveis caiguts o possibles amenaces de seguretat.
* **`nslookup`:** Permet consultar la resolució de noms directament al servidor DNS.
* **Altres comandes:** `arp -a` per revisar la taula de direccions MAC i detectar situacions com *ARP spoofing*.

---

### **5. Resolució de problemes en xarxes sense fils (WLAN) i DHCP**

* **Radiofreqüència (RF):** La intensitat decreix amb la distància i és vulnerable a interferències externes, obstacles físics o saturació per excés de clients per canal.
* **Associació i autenticació:** Cal verificar que l'SSID coincideixi exactament (és sensible a majúscules/minúscules) i que les claus de xifrat i autenticació siguin idèntiques entre l'AP i el client.
* **DHCP i sortir a Internet:** Cal comprovar que la taula de clients del servidor DHCP coincideixi amb les dades de l'equip. Si els equips locals es veuen entre ells però no tenen sortida a Internet, cal revisar la connexió del router ISR amb l'ISP, les credencials d'accés i les regles dels tallafocs.

---

### **6. Suport tècnic, eines de gestió i documentació**

* **Nivells de suport IT:**
  * **Nivell 0:** Autoservei, fòrums i preguntes freqüents (FAQ).
  * **Nivell 1:** Atenció inicial i incidències bàsiques (contrasenyes, impressores, correu).
  * **Nivell 2:** Diagnòstic tècnic avançat de xarxes i servidors.
  * **Nivell 3:** Incidències crítiques, gestió d'infraestructura i especialistes *senior*.
* **Documentació de xarxa:** Cal disposar de la línia base de rendiment (registrada en situació d'operació òptima), esquemes d'adreçament i mapes de topologia.
* **Sistemes de *ticketing* i monitorització:** Organització del flux de treball mitjançant eines de gestió (com GLPI, osTicket, Zammad o taulers Kanban) i eines de monitorització per a un manteniment proactiu.

Material generat per IA  
[Vídeo](https://youtu.be/cOEewaCKm5c)
