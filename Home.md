!
# Baxu Anplifikadorea


## AURKIBIDEA

### 1. SARRERA
### 2. HELBURUA
### 3. MUNTAI PROZEDURA
### 3.1 Anplifikagailua
### 3.1.1 anplifikagailuaren plaka
### 3.1.2 xafla eta egurraren eraikuntza
### 3.2 PedalShield
### 4.FUNTZIONAMENDU MEMORIA
### 4.1 Anplifikagailua
### 4.2 PedalShield
### 5. MARTXAN JARTZEA ETA DOITZEA
### 5.1 Anplifikagailua
### 5.1.1 balbulen konprobaketa
### 5.1.2 zirkuituaren konprobaketa piztuta
### 5.2 PedalShield
### 6. MATXURAK
### 6.1 Anplifikagailuan
### 6.1.1 egurrarekin eta xaflarekin lanean
### 6.1.2 interneteko eskemarekin
### 6.1.3 zirkuituarekin lanean 
### 6.2 PedalShield
### 7. AURREKONTUA
### 8. KONKLUSIOAK/ONDORIOAK
### 9. ERREFERENTZIAK 

# 1. SARRERA

 Gu MoDeMe taldea gara, eta Jon Morillo, Jon De La Fuente eta Yerai Merchan osatzen dugu, eta erronka honen helburua Baxu Amplifikadore bat burutzean datza. Honek ezaugarri batzuk izan behar zituen egiteko, eta hoietako batzuk balbulaz osatuta egotea, kanpoko karkasa egurrezkoa izan behar zela baita ere.
Baxu anplifikadoreaz gain, baxurako PedalShield bat ere egin dugu. Pedal hau sakatzean baxuari, programatu diozun efektua egingo du. Efektu mota asko izan daitezke, delay, distortion, echo eta tremolo adibidez.

# 2. HELBURUA

 Amplifikadore honen helburu nagusia, baxuak amplifikatzean datza, nahiz eta gaur egun egindako bat izan. Gero beste helburu batzuk baditu, hauetako bat “vintage” edo zaharra balitz bezala jartzea eta hau balbulekin eta egurrarekin egingo dugu. Baina nahiz eta helburu batzuk izan adibidez balbulak zirkuituaren arabera doazte, batzuk handiak eta beste batzuk txikiagoak, eta txikiak sensibilitate asko dute eta horregatik ezin dute joan transformadore handiaren ondoan, eta horregatik jarri ditugu balbulak alde batean eta beste izkinean transformadore handia jarri dugu.
Baita ere baxuari efektuak sortzen dizkion PedalShield bat.

# 3. MONTAIAREN PROZEDURA

 Hemen gure amplifikagailuaren eta PedalShieldaren muntaia azalduko dugu.

## 3.1 Anplifikagailua

 Anplifikagailuaren zatian, bi muntai egin ditugu; bat, plakaren eraikuntza eta bi, xaflaren eta egurraren erainkuntza.

## 3.1.1 Anplifikagailuaren plaka

 Lehenik eta behin “Fender Bassman 5F6 (Tweed)” eskema erreferentziaz artu dugu gure plaka egiteko, bahina aldaketa batzuk egin ditugu.
Lehenengo aldaketa sarrera batekin egitea izan da, horretarako Bright kanal kendu dugu eta horrekin hortikan 12AY7 balbuletara joaten diren konexioak, eta bere ordez 180k-ko erresistentzia bat jarri dugu tentsio erorketa berdina izateko, eta gainera Normal kanalean sarrera batekin jarri dugu eta switch batekin aukeratzeko inpedantzia altua edo baxua.

Beste aldaketa bat, bozgorailuen konexioa izan da, eredutzat hartu dugun eskeman seriean konektatuta daude eta irteera 4 Ω-koa izan behar da. Guk ditugun 4 bozgoragailuak 4 Ω-ekoak direnez, 2 bozgoragailu seriean jarriko ditugu, eta beste biak baita ere, baina paraleloki beste bozgoragailuekin (4+4=8Ω, 8/2=4Ω).

Hurrengo pausua Proteus programan ISIS eskema egin behar da, lehengo 3 plaketan egitea erabaki genuen, baina denborarekin plaka batean egin genuen konprobaketak egiteko orduan matxurak errezago aurkitzeko, kontuz potentziometroak, led-a, sarrera, irteeraa, elikatzea eta etengailu guztiak txasiseko kanpoaldean daudela, beraz plakan pinak jarri behar dira eta behar duten kableekin txasisera konektatu behar dira.

Behin plaka osoa egitean, eskemarekin konprobatu behar da elementu eta pistak ondo dauden, ondoren “Gerber” artxiboak (bottom cooper, top silk, drill top-bot eta Mechanical 1)  gorde behar dira eta Circuit Cam programan denak jarri behar dira LMD artxibo batean.

Plakaren neurriak jakitean txasisa aluminiozko xafla batekin antolatzen hasiko gara, azalpena 3.1.2 puntuan dago

Ondoren LMD artxibo hori LPKF makinan sartu behar da “Board Master” programa bitartez eta inprimatu.

Inprimitu ondoren elementu guztiak (kondentsagailuak, erresistentziak eta pinak) soldatu behar dira eta konprobatu eskemarekin elementu guztiak behar duten elementu desberdinekin ondo konektatuta daudela.

Zihurtatzean plaka ondo konektatuta dagoela, pinetako kable guztiak egin behar dira, horretarako lehengo transformadorean behar ditugun kableei “espadin hembra” konektoreak soldatu behar dira plakara konektatzeko, eta es ditugunak erabiliko funda termorretraktila jarri behar dira kontaktua ez egiteko.

Hurrengo kableak balbuletara joaten direnak izango dira errezenak direlako egiteko eta soldatzeko, horretarako kablearen tamaina neurtu behar da jakiteko ondo iristen den pinetik balbulara, ondoren kablearen punta batean “espadin hembra” konektorea soldatu behar da pinean ondo sartzeko eta beste aldean balbulako pin zuzenean. 

Balbula guztiak ondo soldatuta egotean, etengailu guztiak, led-a eta elikatzeko konektorea konektatuko ditugu balbuletan egin dugun pasuuak jarraituz alde batean “espadin hembra” eta bestean etengailuan, led-ean edo elikatzeko konektorean soldatzen.

Ondoren potentziometroak soldatu behar dira audiko kable berezi batzuekin, non 2 kable (urdina eta txuria) eta malla (masa) batez estalita daude mangera batean, guk txuria potentziometroko lehengo pinera konektatu dugu, urdina bigarrenara eta masa hirugarren pinera.

Azken aurreneko pausua sarrera konektatzea izango da, horretarako puente bat egin behar da 4. eta 3. pinen artean eta beste bat 2. eta masa artean, orduan beste audiorako kable berezi batekin konektatu behar da non bakarrik kable bat dago mallaz estalita, eta malla masarako erabili eta kablea seinalerako.

Azkeneko pausua irteera konektatzea da, baina paralelo erresistentzia bat 4Ω-koa izan behar da (bozgoragailua simulatu behar dutelako zirkuituan karga bat egoteko), horretarako sarrera bezala konektatu behar da baina 2. pinaren eta masaren artean lehen aipatutako erresistentzia konektatu behar da. 

## 3.1.2 Xafla eta egurraren eraikuntza

 Lehenik eta behin egurraren eraikuntza egin dugu, baina hori egiteko funtsezkoa da krokis edo eskema antzeko bat egitea ondo egongo legoke beti, eta hori egin dugu guk, dena zentimetro zehatzetan.

!https://drive.google.com/open?id=1s0Cm6bjaeqxS2T9dSUO_Y_ZKAIMO7Esb(FOTO)

 Goikoa, hau da, angeluzuzen itxurakoa, egurren neurriak eta nola joango litzateke suposatu genuen. Baina hau egiteko kontuan izan genuen egurraren zabalera 1,8cm-koa dela , orduan behin datu horiek jakinda, krokisa egiten hasi ginen.

Kontuan izan genuen baita ere 6 balbulak eta transformadoreak, lehenengo hasi ginen eskema 8 balbulekin, baina azkenean sarrerako 2 balbula kendu genituen zirkuitutik, baina tamaina baita ere kontuan izan behar genuen, eta horretarako beste krokis edo eskema bat egin genuen, bai xafla zenbat neurtu behar zuen eta baita ere balbulak eta transformadoreen tamaina jakiteko, gero xafla mozteko eta bertan jartzeko.

Gero goiko partea bukatu dugu, xafla dihoan lekua, baita ere neurriekin, eta gero marko bat jarri diogu metakrilatoz osatuta, honen funtzioa da balbulak ikustea baina inork ez ikutzea.

FOTO

FOTO

Beheko aldean, bozgorailuen kutxa egin dugu, egin baino lehen aldeak bat egiten
zutela ikusi behar genuen, gero gaizki ez jartzeko, eta orrian bezala, egurrei zenbakiak jarri dizkiogu, gero xaflak orria ikusita errazago aurkitzeko eta jartzeko, baina egurra jarri baino lehen zulo batzuk egin behar genituen, zehazki 4, laukizuzen formakoak, aldameneko egurrei, bi eskulekuak jartzeko.

(FOTO)

Behin hau eginda, bozgorailuak dihoazten xafla hartu genuen, eta lehenengo guk egingo genituen lau zuloak, baina Don Boscoko irakasle bat, Demetrio izenekoa esan zigun berak zeukala materiala egiteko eta egin zigun, baina bozgorailuak sartzerakoan ez ziren sartzen, eta kalatzeko serrarekin handiagoak egin genituen zuloak eta gero lixatu genituen.

(FOTO)

Azkenean lixatzen eta mozten egon eta gero eta denbora guztian neurtzen egon eta gero handiegia ez egiteko, hau izan zen emaitza.

(FOTO)

Behin hau bukatuta marko bat sortu dugu, lau egur zatirekin gero bozgorailuak estaltzeko eta horrela dotoreago geratzeko, eta gero Tolex jarri diogu, amplifikagailuentzat tela bat da. Eta grapekin jarri dugu.

(FOTO)

Lehenengo orrialdea atzeko partetik xaflaren neurriak ditu, eta hau egin dugu transformadoreen eta balbulen neurketak begiratuz.

(FOTO)

Behin hau eginda, kontuan izan behar genuen xaflaren beheko partean plaka konponenteekin, kableak eta transformadore handiaren zati bat beheko aldetik badihoala, eta neurtzen hasi ginen eta erabaki genuen 5 cm-ko altuera jartzea, eta horrela geratu zaigu.

(FOTO)

Baina xafla tolestu baino lehen zuloak egin genituen, eta zuloak egiteko arkatz batekin markatu genituen, eta gero broka batekin zuloak egin begiratuz  ea zebateko zabalera zeukaten, hau oso garrantzitsua da, guri bi alditan broka atera zaigu biraka zegoenean  eta hau izan da zabalera oso handia zeukalako eta mahai taladroak zeukan heltzeko pintzak ez zuen jasaten zabalera handiegia eta orduan txikiago bat hartu izan behar genuen eta borobilak egiten hasi ginen guk nahi genuen diametroa emateko.

Gero transformadore handiarentzako brokarekin egin genituen borobilak lau izkinetan eta behin hori eginda, kalatzeko serrarekin ertzetatik pasa genuen laukizuzen bat egiteko, eta hor trasformagailua sartzeko, eta zentimetro bat kanporago beste lau zulo txiki egin ditugu, horiek hiru transformagailuaren  torlojuentzat dira, ez mugitzeko eta fijo mantentzeko. Eta balbulentzak berdina egin dugu, hau da, bi zulo alde bakoitzean balbularen soportea jartzeko bi torlojuekin, gero aurreko partean zulo gehiago egin genituen Led, Switchak eta potentziometroak, hauen zuloa bakarrik egin behar da, bi azkoinez(tuerca) daudelako jarrita ez mugitzeko, eta Led-a edo “SuperLed” gu deitzen diogun bezala kola beroarekin jarri dugu  ez genuelako aurkitu arandelarik diametroa handiegia delako, horrez gain baita ere guk eskatu genen Leda ez zen Led bat, kaputxoi bat bakarrik zen, eta orduan Led txiki txuri bat jarri dugu.
Behin dena jarrita eta montatuta, horrela geratu da aurreko partea.

Izenak ere jarri ditugu “Dimo” tresnarekin, horrela ordenatuagoa geratzen da. 

(FOTO)

Gero baita ere, goiko aldean balbulentzat dena jarri eta gero horrela geratu zaigu. Balbulak kaputxoiak eraman behar dute bai edo bai, kaputxoi hori konexioak dituelako beheko aldetikan. Eta txikientzako goiko aldetikan beste kaputxoi bat jarriko diogu transformadoretikan guztiz babestuta egoteko.

(FOTO)

Balbulen, zirkuituaren eta trasformadorearen xafla jarri baino lehen horrela geratu da.

(FOTO)

## 3.1 PedalShield

Eman beharreko lehen urratsa proteusen eskema egitea da. Eskema ElectroSmash-etik atarata dago. Lau zatitan dago banatuta eskema: sarreratik baxuaren seinalea sartzen da; irteeratik baxuaren seinalea ateratzen da, baina efekturen batekin ala efekturik gabe atera daiteke; elikatze iturria MAX1044 erabiltzen duena eta erabiltzaileen interfazea.

(FOTO)

Hurrengo urratsa, behin proteusa eginda daukazula, PCB-arekin hasiko zara. Arduino Due-aren PCB-a deskargatu dezakezu internetetik, eta arduinora konektatzen diren konektoreak erabili. Switch batzuentzat eta jackentzat aztarnak sortu behar dira bere neurriekin, kalibrea erabiliz. Neurriak hazbetetan hartuko dira. PCB-a errazago egiteko egindako pedal bat hartu eta konponenteak PCB-an bere tokian joan ipintzen. 

(FOTO)

PCB-a bukatuta dagoenean eta inprimatzeko prestatuko duzu, proteusen “Generate Gerber” emanez. CircuitCam-en Bottom Copper, Top Copper, Mechanical eta Dril TOP-BOT pasako da. Dena prestatuta dagoenean isolatuko da pista, soldaketa errazago egiteko eta zirkuitu laburrak saihesteko.

Behin PCB plaka egina daukazula, konponente txikiak soldatzen hasiko zara, zentrutik kanpoalderuntz joanez. Eta bukatzeko switch eta jack-ak soldatuko dira.
Bukatzeko PCB-a arduinora konektatuko duzu eta erabiltzeko prest egongo da.


# 4. FUNTZINAMENDU MEMORIA

## 4.1 Anplifikagailua

## 4.2 PedalShield

Pedal honi baxutik ateratzen den seinalea sarrerarako erabiltzen den jackean sartzen da. Seinale hori bi modutan atera daiteke PedalShield-atik, efekturen batekin ala sartu den moduan bezala. Bi modu horiek switch baten bidez aukeratzen dugu. Switch-a sakatzean zirkuitua itxiko da eta seinalea zirkuitu osoa zeharkatuko du, guk arduinoari programatu diogun efektua ipiniz; aldiz, switch-a sakatuta ez badago zubi bat dago sarrerako seinalea zuzenean irteerako jackera eramaten duena efekturik gabe ipiniz.

# 5. MARTXAN JARTZEA ETA DOIKETAK

## 5.1 Anplifikagailua

Behin anplifikagailuaren plaka eta aluminiozko plaka bukatutaa daude, dena ondo egina konprobatu behar da, horretarako lehengo gauza egin behar dena kondentsagailuak ondo polarizatuta dauden konprobatu behar da,

## 5.1.1 Balbulen konprobaketa

Lehengo konprobaketa balbulak ondo kableatuak dauden begiratu behar da, horretarako polimetroarekin kontinuidadea begiratu behar pin guztiak behar den lekuetara joaten diren, eta behin ondo dauden linea bakoitza polimetroarekin zenbat erresistentzia daukan eta konprobatu eskemarekin balore berdina ematen duen.

Lehengo rektifikadoreko balbula (Balbula 6) konprobatu behar da, balbula honetan bakarrik kontinuidadea begiratu behar da erresistentziarik ez daudelako.

Hurrengo balbula 12AY7 balbula (Balbula 1) konprobatu behar da, hau egiteko polimetroarekin Ω-ko eskalan jarri behar da, balbula 1-ko lehengo pinetik balbula 6-ko 8. pinera paraleloan jarriz eta 114.7Ω atera behar da, kontuan izan behar da “bobina de choke” erresistentzia egiten duela (105Ω gure kasuan). Ondoren balbula 1-ko 3. pinean jarri behar da polimetroko punta bat eta beste balbula 6-ko pin berdinean utzi, eta 194.7Ω eman behar du eta ondoren balbula 6-ko polimetroko pina masan jarri eta 820Ω eman behar du, balbula honekin bukatzeko polimetroko punta bat sarreran jarri eta bestea balbula masan, kontuan izan behar da inpedantziako etengailua, lehengo Low moduan neurtuko dugu, beraz 134Ω eman behar du 2 erresistentzia 64Ω-koak serien daudelako eta konturatu ginen high moduan gaizki egin genuela eskema beraz ez du balio egindako etengailua High moduan badago.


Ondorengo begiratuko dugun balbulbula 12AX7 darlington (balbula 2) moduan dagoen balbula konprobatuko dugu. Horretarako lehengo balbula horren lehenengo pina neurtu behar da polimetroaren pin bat jarriz eta polimetroko beste pina standby etengailuan eta 114K7Ω balorea eman behar du, eta balbula horren 7. pina paraleloan dago balore berdina izan behar du. Hurrengo pina konprobatu behar dena 2. izango da, orduan polimetroko pin bat balbulako pin horretan jarri beharko da eta bestea C2.-ko 2 pinean pinean, eta “Volume” potentziometroa maximora mugituz 1270kΩ eman behhar du. Ondorengo pina 3. konprobatuko dugu, beraz, polimetroko pina balbulako 3.pinean jarri behar da eta polimetroko beste pina masan jarri eta bakarrik 820Ω eman behar du. Beste konprobaketa 6.pina da, horretarako polimetroko pina balbulako 6. pinean jarri behar da eta polimetroko beste pina stanby-ko pinean eta 14K7Ω. Balbula honetan azkeneko konprobazioa 8. pina izango da, eta polimetroa pin horretatik masara jarri behar da eta 100KΩ  eman du.

Hurrengo balbula 12AX7 ispiluan (balbula 3) dagoen balbula izango da, orduan standby-tik lehenengo pinera polimetroa paralelo jarri behar da eta 86K7Ω balorea izan behar du, ondoren 6. pina konprobatu dugu leku berdinera doalako polimetroa(standby-era) eta erresistentzien balorea 104K7 izan behar du, hurrengo konprobaketak egiteko polimetroa C puntuan utzi behar da,  eta beste pina balbulako pin 2, 3, 7 eta 8 puntuetan jarri beharko dugu, eta baloreak 1037KΩ izan behar da pin 2 eta 7-etarako eta 3-8 pinetarako 37K470Ω izan behar da.

Balbuletako azkeneko koprobazioa balbulak 4 eta 6 izango dira,lehengo kontinuidadea dagoela konprobatu behar da balbulako 3. pin bakoitza irteerako transformadoreakin (B4P3-A1urdinarekin eta B5P3-A2marroiarekin), hauek batera konprobatuko ditugu ispiluan daudelako eta leku berdinetatik konprobatu behar direlako, jarraitzeko polimetroa Standby puntutik balbula 4 eta 5-eko pin 4-eatan jarri behar dira eta 470Ω eman behar dute, ondoren polimetroa lekuz aldatu behar da eta diodoaren anodo pinean eta beste polimetroko punta balbula 4 eta 5-eko 5. pinetan eta 235KΩ eman behar dute, eta azkenik konprobatu behar da balbula bakoitzako 8. pina masarekin kontinuidadea ematen dutenik. 

## 5.1.2 Zirkuituaren konprobaketa piztuta

### KONTUZ, 325-450V-ko tentsio zuzena dago zirkuituan zehar, beraz kontu handiz konprobatu behar da.

Lehenik eta behin bakarrik balbula 1, 2, 3 eta 6 jarri behar dira, eta piztu standby etengailua sakatu gabe, eta ikusi heaterrak eta led-a pizten diten, behin hori ondo egitean polimetroko punta bat masa jarri behar da eta bestea balbulako 8. piean tentsioa konprobatzeko eta 440V inguru eman digu

Ondoren balbulak berotzean, Standby sakatu behar anplifikadore etapak elikatzeko, eta polimetroarekin neurtu balbuletako tentsio altuko pinak (1. balbulan 1. pina,2. balbulan 1, 7 eta 6. pinak eta 3. balbulan 1 eta 6 pinak).

Behin konprobatzea zirkuitu osoa ondo elikatuta dagoen,uhin sortzailearekin sarreratik seinalea sartu behar da eta seinalea egiten duen bidea zirkuituan konprobatu behar da testerrarekin eta manuala konprobatuz, Preamp (balbula 1), Volyage amp 1 (balbula 2) eta Voltage amp 2 (balbula 3).

## 5.2 PedalShield

Pedalarekin hasteko konponente guztiak ondo ipinita dauden konprobatuko da, hau da, erresistentzia bakoitza bere tokian, kondentsadoreak ondo polarizatuta dauden… 
Hurrengo urratsa zirkuitu laburrak dauden konprobatzea izango da, polimetroa erabiliz, soldaketak egiterako orduan zirkuitu laburrak egin daitezkelako edo pistak gaizki eginak egon daitezkelako.
Azkenik baxutik datorren seinalea sarrerako jack-era eramango dugu eta irteeratik anplifikagailura. Dena piztu eta frogatuko da.

# 6. MATXURAK

## 6.1 Anplifikagailuan

## 6.1.1 Egurra eta xaflekin lanean

Egurran zenbait matxura txiki izan ditugu proiektuan zehar, eta hauek izan dira.

Lehenik eta behin, txikienetik hasita, egurra eskatzerakoan, Maderas Portura joan ginen eskaera egiteko eta planoekin joan ginen. Egunak pasa eta deitzen genuen eta esaten ziguten ez zutela bukatu oraindikan, eta egun batean deitu eta bazeukatela prest baina zenbait mozketa egiteko makina egoki ez zutela, orduan zenbait egurretan guk egin izan behar genituen, eta lehen esan bezala Demetrio lagundu zigun bozgorailuen zuloak baina guk hobetu izan behar geituen. Maderas Portu bozgorailuetan ezin zutela egin zuloak esan ziguten, zuloak oso elkar zeudelako eta egurra mozteko erabiltzen duten bentosa ez zuen ondo mijatzen pieza, eta goiko parteko markoa baita ere guk egin behar izan genuen.

Gero baita ere metakrilatoa mozten kalatzeko xerrarekin apurtu zitzaigun, eta azkenean zizailarekin ahal genuen bezala moztu dugu eta gero lijatu dugu izkinetatik.

Baita ere xaflan zulo gehiegi egin geniten materiala gaizki ipintzeagatik eta orduan xafa zati bat jarri genuen gainetin sarrerako bi erresisten behetik, baina gero ikusterakoan pentsatu dugu hobeto geratu dela.

Eta azkenik eta txikiena, egurrak montatzerako orduan zenbait egur gaizki kolokatu genituen,baina hau bakarrik torlojuak kentzea da, eta egurrak bere lekuan jarri eta berri torlojuak jartzea.

## 6.1.2 Interneteko eskemarekin

Anplifikagailua bukatzean balio batzuk oso arraro ematen zuten, eta soinua ez zuen asko anplifikatzen, beraz konprobazio asko eginez konturatu ginen artu genuen eskema gaiizki zegoela eta 2 erresistentzia inportanteak zirenak falta zirela.

## 6.1.3 Zirkuituarekin lanean

Behin plaka guztia egina zegoela, neurketak egiten hasi ginen eta zirudien ondo zegoela, baina konektatzerakoan eta piztekoan, ondo zegoela zirudien, baina balbulak berotzen utzi genuen, eta bost minutu pasa zirenean bat batean leherketa bat egon zen, eta ez genekien zer lehertu zen, eta deskonektatu genuen dena, eta ikusi genuen 8 μFkondentsadorea izan zela, eta izan zela soldatzeko orduan alderantziz soldatu egin genuela, eta orduan beste bi kondentsadore eskatu genituen ez genekielako aldamenekoa lehertu egin zen edo ez, eta 3 egun itsaron behar izan genuen  materiala iritsi harte, eta berriz soldatu.

Beste  aldetik, kondentsadorea aldatu eta gero, neurketekin jarraitu genuen, eta hurrengoan, berriz piztu genuen eta orain fusible bat leheru zen, fusible hau 0,2 Amperiokoa zen, baina hau zokalo batean zegoen eta orduan beste batengatik aldatzea zen bakarrik.

## 6.2 PedalShieldekin lanean

Lehen matxura LPKF-a pista bat gaizki egin duela izan da, hau da, pista bat egiterako orduan ez zuen nahikoa isolatu eta pista masarekin kontaktuan zegoen.
Bigarren matxura erresistentzia bateko pin bat soldatu gabe uztea izan da.
Beste matxura bat bi txip elkar aldatuta zeudela tokiz izan da, MAX1044 apurtuz.
Azkenik switch-a matxuratuta zegoen eta ez zuen bere lana ondo egiten, switch-a aldatzean PedalShield-a funtzionatu du.

# 7. AURREKONTUA

Amplifikagailu honek aurrekontu handiegia dauka eta material asko sartzen da, horregatik oso garrantsitzua da aurrekontu bat egitea material bakoitza zenbateko balio daukan jakiteko.


PRODUKTUA
ERREFERENTZIA
UNITATEAK
TOTALA
Output transf. 2x 6L6GC/5881 for 2,4 and 8 Ohm
018343
1
112,50€ 
Choke 4H, 105 Ohm, for Fender®, Boogie® etc.Mains Transf. for Fender Tweed 
125C1A
1
24€ 
Bassman, Pro Amp, Bandmaster,Twin 5E8, Super 5F4 
8087
1
124,5€ 
Jensen P10R 10'' 25W 4 Ohm<ZJ0504
LJEP10R-4
4
299,80€ 
EH 12AY7 / 6072A Electro Harmonix /Russia 
NN007
1
16,40€ 
EH 12AX7EH / ECC83 Elektro Harmon/ Russia
NN095
2
29€ 
6L6GC-STR
NN211
4
60,80€ 
GZ34/5AR4-CZ TAD PREMIUM SELECTED
RT521
1
26,50€ 
Octal 8-PIN socket, Ceramic, PC moun
S8CPC
3
5,85€ 
9-PIN / Noval socket, Ceramic, white
S9PC
3
2,85€ 
0,100uF 600V TAD/Sprague Orange D
V-100600
4
12,20€ 
22uF @ 500V 16x32mm axial capacit 105°C
V-22500
4
11€ 
0,022uF 600V TAD/Sprague Orange Drop
V-22600
5
10,25€ 
250uF @ 25V 16x27mm BIPOLAR axi capacitor, 105°
V-25025BP
1
2,40€ 
0,047uF 600V TAD/Sprague Orange D
V-47600
1
2,50€ 
8uF @ 475V 13x25mm electrolytic capacitor, axial, 105°C
V-8475
3
5,40€ 
100pF 500V Silver Mica Cap
V-M100


1
0,95€ 
250pF 500V Silver Mica Cap
V-M250
1
1,25€ 
50pF 500V Silver Mica Cap
V-M50
1
0,90€ 
A1M LOG ALPHA Pot
Z-A1M


3
8,25€ 







B250k LIN ALPHA Pots
Z-B250K


1
2,75€
B25k LIN ALPHA Pots
Z-B25K


1
2,75€ 
B5k LIN ALPHA Pots
Z-B5K


1
2,75€ 
Resistor, 470 Ohm, 1 
Z-RCC470/1W


2
1,90€ 
NN211 matching in PAIRS, price per PAI
NN211|MA-STD-MP


2
14,40€ 
UPS Standard
FR-3
1
26€ 
Marshall handle, black for Cabinets


MRV7-METAL
2
33,80€
Black leatherette handle incl. T-nuts and screws


FGLHD-B
1
15,80€
Marshall Grey Basket Weave fretcloth / grill cloth, width x height = 100x90cm*


MGCBW-100
1
24,80€
Octal socket, Ceramic, solder lugs, one-piece with fixed mounting plate


S8C-1
5
9,75€
Noval socket, Ceramic, with skirt and shield


S9CS
3
4,80€
Carbon Comp. Resistor 82k Ohm, 1/2 Watt, 10pc pack


Z-RCC82KX10
1
3,90€
FedEx Economy


FR-FDX-1
1
17,50€
EH 12AX7EH / ECC83 Elektro Harmonix / Russia


NN095
2
29€


8uF @ 475V 13x25mm electrolytic capacitor, axial, 105°C


V-8475
2
3,60€


0,047uF 600V TAD/Sprague Orange Drop


V-47600
1
2,50€


Marshall/Boogie Style Rubber Amp Feet ,with inserted metal disk


MHFL
4
5€


FedEx International Priority


FR-FDX-P-1
1
29,50€






GUZTIRA
987,80€


Gero, egurrak Maderas Portu eskatu genituen eta faktura 53, 60€ koa izan da.

PedalShield-aren prezioa 52.24€-koa da (https://shop.electrosmash.com/product/pedalshield-due-kit/ ). Webgune honetan erostean, konponenteak gain, PCB plaka eta txasisa ere ekartzen du.

Aurrekontu guztia egin eta gero, guk ateratzen dugun prezio estimatua 1.143,64€ koa izango litzateke(50€ ko mano de obra).

# 8. ONDORIOAK/KONKLUSIOAK

Proiektu hau egin eta gero ateratzen ditugun konklusioak zenbait dira:

Lehengoa  da, proteusean egiten dugun zirkuitua, berdin da amplifikagailua izatea edo pedala izatea, garrantzitsuena da denbora pasatzea hauek egiten, baina asko ezta ere eta batez ere kontzentrazio maximoa izatea, edozein lerdotasunean gaizki egin dezakezulako, eta behin dena eginda ez litzateke gustuko izango ohartzea zerbait gaizki eginda dagoela eta berriz hasieratik hastea.

Bigarrena, eta ez inportanztia gutxiagokoa, material aproposa edukitzea da, hau da, hasi baino lehen lista bat egitea zer material behar degun egin dugunarentzako, hau efikazagoa da eta importanteago denbora asko aurrezten dela, eta bai azken proiektu honetan eta bai beste guztietan denbora aprobetsatzea gauza importanteenetariko bat da, eta hau esaten dugu guk bizi izan degulako, eta honena izango litzateke azkenengo asteetan denbora soberan  izatea neurtzeko eta doiketak egiteko eta zerbait gaizki eongo balitz aldatzeko eta berriz neurtzeko denbora izatea.

Eta hirugarrena eta azkena, behin dena bukatu eta gero, probatu baino lehen guztiak bezala, oso inportantea da zirkuitu guztia neurtzea eta ez uztea ezta izkina bat, hau esaten dugu, tonteria batengatik proiektua puskatu daitekeelako, eta puskatu ez gero edo zati bat adibidez, prest egon behar gara alternatibak bilatzeko, beti gauzak guk planeatuta dauzkagun bezala ez dira aterako.

# 9. ERREFERENTZIAK

Gauza gehienak Tube Amp Doctor orrialdetikan eskatu ditugu, hau denda online bat da elektronikan oinarrituta.
https://www.tubeampdoctor.com/

Fender Bassman 5F6 (Tweed) PDF-a erabili dugu erreferentziaz anplifikagailua muntatzeko.
https://robrobinette.com/images/Guitar/Bassman/Fender_Bassman_5F6-A_Circuit_Kuehnel.pdf












