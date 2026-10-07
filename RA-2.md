Aquest resum integra la informació de les dues fonts seleccionades (**Ra2.1_Cables i connectors** i **Ra2.2 Instal·lació d'una xarxa**):

---

### **1. Mitjans de transmissió i tipus de cablejat (Ra2.1)**

* **Importància del cablejat físic:** El mitjà físic és el component més crític de la infraestructura i la font més habitual d'incidències a la xarxa.
* **Classificació dels cables segons el mitjà:**
  * **Metàl·lics (coure):** Transmeten la informació mitjançant polsos elèctrics. Inclouen el cable de parell trenat i el cable coaxial.
  * **Fibra òptica:** Fabricada de vidre o plàstic, transmet la informació mitjançant polsos de llum.
* **Cables de parell trenat:**
  * **Estructura i protecció:** Compostos normalment per 4 parells de fils de coure trenats entre si per cancel·lar o reduir les interferències electromagnètiques (EMI) i el soroll o acoblament entre parells (*crosstalk* o diafonia).
  * **Categories principals:** Mesuren la qualitat i capacitat del cable: Cat 3 (telefonia), Cat 5 (100 Mbps), Cat 5e i Cat 6 (1 Gbps), Cat 6a (10 Gbps), Cat 7 (10 Gbps blindat) i Cat 8 (25-40 Gbps en centres de dades).
  * **Tipus segons el blindatge:**
    * **UTP (*Unshielded Twisted Pair*):** Sense blindatge addicional, és el més econòmic i utilitzat en xarxes locals.
    * **STP / ScTP (*Shielded Twisted Pair*):** Incorpora un blindatge metàl·lic (en parells o global) per protegir el senyal en entorns amb alt soroll elèctric.
  * **Esquemes de cablejat (Codis de colors):** Regits per estàndards internacionals (ANSI/TIA/EIA, IEEE):
    * **T568A:** Verd-blanc, verd, taronja-blanc, blau, blau-blanc, taronja, marró-blanc, marró.
    * **T568B:** Taronja-blanc, taronja, verd-blanc, blau, blau-blanc, verd, marró-blanc, marró.
  * **Tipus de cables segons la configuració dels extrems:**
    * **Directe (*Straight-Through*):** Utilitza el mateix esquema (T568A o T568B) a tots dos extrems. Serveix per interconnectar dispositius diferents (PC a switch, switch a router).
    * **Creuat (*Crossover*):** Combina T568A en un extrem i T568B en l'altre. S'utilitzava tradicionalment per connectar dispositius similars (PC a PC, switch a switch). Actualment, la majoria d'equips negocien la connexió automàticament (*Auto-MDIX*).
    * **Consola (*Rollover*):** Propietari de Cisco, s'utilitza per connectar un ordinador al port de consola d'un encaminador o commutador per a la seva configuració inicial.
  * **Terminació i connectors:** Utilitzen connectors **RJ-45 mascles**. En grimpar, cal destrenar el mínim de cable possible per evitar problemes de diafonia.
* **Cable coaxial:**
  * format per un nucli de coure central aïllat i protegit per una malla conductora.
  * Ofereix bona resistència al soroll, però és més car i complex d'instal·lar. Utilitza connectors BNC o de Tipus F.
  * Tot i estar obsolet en LANs tradicionals, s'utilitza en xarxes de televisió o en solucions com **EKOAX** / **CoaxData** per injectar paquets IP sobre el cablejat de TV existent en comunitats o hotels.
* **Fibra òptica:**
  * És completament immune a les interferències electromagnètiques (EMI).
  * S'utilitza com a *backbone* de dades d'alta velocitat i per a connexions a Internet de llarga distància.
  * **Multimode:** Més econòmica, utilitza fonts de llum LED i múltiples raigs simultanis; indicada per a distàncies d'fins a 2 km.
  * **Monomode:** Més cara, utilitza emissions làser i un sol raig de llum; permet cobrir grans distàncies (de 3 km a centenars de quilòmetres).
* **Comprovació, eines i diagnòstic de cablejat:**
  * **Procés de verificació:** Primer es fa una inspecció visual i posteriorment s'utilitza un analitzador de cables.
  * **Comprovadors/Analitzadors bàsics:** Detecten errors de continuïtat, circuits oberts (fil trencat o mal inserit), curtcircuits (fils en contacte), inversions de parells, parells dividits i mapa de cablejat (*wiremap*).
  * **Certificadors de cable:** Equips d'alta gamma que analitzen la línia, mesuren paràmetres com l'atenuació i la diafonia (*NEXT*), i generen informes oficials per a la documentació de la instal·lació.

---

### **2. Planificació i instal·lació de la xarxa: Cablejat Estructurat (Ra2.2)**

* **Fases del projecte d'instal·lació:**
  1. **Recopilació de requisits:** Identificació de necessitats.
  2. **Selecció i disseny:** Elecció d'equips, cablejat, disseny d'opcions i proves de prototips.
  3. **Implementació:** Execució del muntatge reservant un marge de temps per a incidències.
  4. **Operació:** Entrada de la xarxa en producció.
  5. **Revisió i reavaluació:** Fase fonamental per comparar l'experiència d'usuari i el cost real respecte als objectius inicials, a més de documentar el sistema.
* **Espais físics i sales de telecomunicacions:**
  * **MDF (*Main Distribution Facility*):** Sala o armari de distribució principal on es concentren els equips centrals (switches, routers, APs) i sovint el punt de connexió (POP) de l'ISP.
  * **IDF (*Intermediate Distribution Facility*):** Armaris de distribució intermedis connectats a l'MDF per donar servei a zones o plantes específiques.
  * **Condicions de l'entorn:** La sala ha de comptar amb seguretat física, climatització i sistemes d'alimentació ininterrompuda (UPS/SAI).
* **Components del cablejat estructurat:**
  * **Rosetes (paret):** Caixes fixes a l'àrea de treball on es connecten els ordinadors. Se solen comprar de manera modular (caixa, marc i connector femella o *keystone*) per poder substituir només la peça malmesa en cas d'avaria.
  * **Armaris Rack:** Armaris estandarditzats per organitzar l'electrònica i els panells. L'alçada dels equips es mesura en **Unitats de Rack (U)**, on **1U = 1,75 polzades (4,445 cm)**.
  * **Panells de connexió (*Patch Panels*):** Ubicats als racks, centralitzen les connexions RJ-45 femella que vénen de les rosetes. Actualment s'utilitzen panells modulars que permeten afegir connectors *keystone* individualment segons les necessitats.
  * **Fuetons / Latiguillos (*Patch Cords*):** Cables curts i flexibles per connectar els equips a les rosetes o els switches als *patch panels*. Es recomana utilitzar-los sempre de fàbrica.
* **Estructura i límits de distància en cablejat UTP:**
  * **Ordre de connexió:** Ordinador \\(\rightarrow\\) Fuetó \\(\rightarrow\\) Roseta \\(\rightarrow\\) Cable fix (horitzontal) \\(\rightarrow\\) *Patch Panel* \\(\rightarrow\\) Fuetó \\(\rightarrow\\) Switch/Router.
  * **Límit dels 100 metres:** En xarxes de coure (100 Mbps / 1 Gbps), la distància total del canal no pot superar els **100 metres**:
    * **Enllaç permanent (cable fix):** Màxim **90 metres**.
    * **Cables de parxejat (fuetons):** Màxim **10 metres** en total (sumant el de l'àrea de treball i el de l'armari de telecomunicacions).
* **Arquitectura de cablejat en instal·lacions complexes:**
  * **Cablejat horitzontal:** Connecta l'àrea de treball (rosetes) amb l'armari de comunicacions (IDF o MDF) de la seva àrea.
  * **Cablejat vertical o *Backbone*:** Interconnecta els diferents armaris de comunicacions (IDFs) amb el switch central situat a la sala d'equips o MDF, habitualment utilitzant fibra òptica.
  * **Sistemes d'etiquetatge i documentació:** Tots els elements (switches, routers, armaris, panells, ports i cables) han d'estar identificats de manera unívoca seguint estàndards com l'**ANSI/TIA-606-D** (per exemple, codis com `A2.P1.03` per indicar l'Armari 2, Patch Panel 1, Port 03) per tal de garantir un manteniment eficient.

---

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Aquí teniu les taules comparatives del cablejat de xarxa basades en els materials seleccionats:</p>
<h3><strong>1. Categories de cable de parell trenat (Ethernet)</strong></h3>

Categoria | Velocitat màxima | Freqüència / Amplada de banda | Cas d'ús / Aplicació principal
-- | -- | -- | --
Cat 3 | 10 Mbps | - | Línies telefòniques tradicionals.
Cat 5 | 100 Mbps | 100 MHz | Instal·lacions antigues o entorns llegats (legacy).
Cat 5e | 1 Gbps | 100 MHz | Xarxes domèstiques i oficines bàsiques.
Cat 6 | 1 Gbps (fins a 10 Gbps en 55 m) | 250 MHz | Xarxes corporatives i d'empresa.
Cat 6a | 10 Gbps | 500 MHz | Xarxes àrea local (LAN) d'alt rendiment.
Cat 7 | 10 Gbps | 600 MHz | Entorns blindats (ScTP) i zones propenses a interferències (EMI).
Cat 8 | 25 – 40 Gbps | 2000 MHz | Centres de dades i sistemes preparats per al futur.


<p>🔌 Et gustaria explorar els detalls sobre els esquemes de de colors (T568A i T568B) o la normativa de connectors per completar el tema?</p></body></html><!--EndFragment-->
</body>
</html>