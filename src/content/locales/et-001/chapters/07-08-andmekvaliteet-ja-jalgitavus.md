# 7.8 Andmekvaliteet ja jälgitavus

## Ülevaade ja motivatsioon

[Andmekvaliteet](https://en.wikipedia.org/wiki/Data_quality) on kasutuskõlblikkus: määr, mil andmed teenindavad otsuseid, tooteid ja aruandeid, mis neist sõltuvad. Andmekogum ei ole abstraktselt hea ega halb. See on piisavalt hea eesmärgi jaoks või ei ole. Kliendi aadress, mis sobib turundusloenduseks, võib olla õigusliku teate jaoks kõlbmatu. See raamistus loeb, sest see viib vestluse küsimuselt „kas meie andmed on täiuslikud“ (iial) küsimuseni „kas meie andmed sobivad selleks, mida me nendega teha kavatseme“ (vastatav ja testitav). Klassikalised mõõtmed on täpsus, täielikkus, järjepidevus, õigeaegsus, kehtivus ja unikaalsus ning enamik päris probleeme taandub ühele neist.

Siin on ebamugav tõde suurte meeskondade jaoks: halvad andmed on hullemad kui andmeid mitte olla. Kui andmeid pole, te teate seda ja liigute edasi sobiva ettevaatusega. Kui teil on valed andmed, mis näevad õiged välja, tegutsete nende põhjal valeusaldusega. Halvad andmed rikuvad vaikselt. Need voolavad armatuurlauda, mida juht usaldab, [masinõppe](https://en.wikipedia.org/wiki/Machine_learning) mudelisse, mis nende peal treenib ja kodeerib nende vead, ja otsustesse, mida keegi ei mõtle kahtluse alla seada, sest number oli seal ekraanil olemas. Kahju on hajus ja hilinenud, mis on just see, miks see on kallis. Selleks ajaks, kui keegi märkab, on vale number juba tsiteeritud juhatuse slaidil, regulatiivses esildises või avalikus statistikas.

Andmete jälgitavus on distsipliin, mis tabab selle enne, kui teie tarbijad seda teevad. See on otsene paralleel tarkvara jälgitavuse ja telemeetriaga (peatükk 9.2): sama instinkt, mis käsib teil jälgida päringu viivitust ja veamäärasid, käsib jälgida andmete värskust, mahtu, skeemi ja jaotust. See peatükk toetub andmestrateegiale ja valitsemisele (peatükk 7.1) ning andmeinseneeriale (peatükk 7.2) ja toidab andmemodelleerimist ning semantilist kihti (peatükk 7.7) ja vastutustundlikku ning usaldusväärset tehisintellekti (peatükk 6.5). Ettevõtete jaoks, kes ühitavad paljusid allikasüsteeme, ja valitsuste jaoks, kes avaldavad seadusjärgset statistikat, on andmete töökindluse käsitlemine inseneeriaprobleemina omanike ja teenusetasemetega vahe usalduse ja väga avaliku parandusteate vahel.

## Põhiprintsiibid

- Andmekvaliteet on kasutuskõlblikkus, mitte täiuslikkus; määratlege see eesmärgi vastu.
- Halvad andmed on hullemad kui andmeid mitte olla, sest need rikuvad otsuseid vaikselt.
- Testige andmeid nagu testite koodi: väited, ootused ja skeemikontrollid torustikus.
- Lepingud tootjate ja tarbijate vahel teevad ootused selgesõnaliseks ja jõustatavaks.
- Jälgige värskust, mahtu, skeemi ja jaotust samamoodi, nagu jälgite teenuseid.
- Päritolu muudab „midagi on valesti“ lauseks „siin on, mis läks katki ja mida see mõjutab“.
- Käsitlege andmeintsidente nagu tootmisintsidente omanike, tõsiduse ja teenusetasemetega.
- Tuvastage probleeme seal, kus need sisenevad, mitte kolm kihti allavoolu armatuurlauas.

## Soovitused

### Määratlege kvaliteet mõõtmete kaupa ja mõõtke seda

Ebamäärased kvaliteedieesmärgid toodavad ebamääraseid tulemusi. Jaotage kvaliteet mõõdetavateks mõõtmeteks ja lisage igaühele konkreetsed kontrollid. Täpsus küsib, kas väärtused peegeldavad tegelikkust (kas see salvestatud tulu ühtib allika pearaamatuga). Täielikkus küsib, kas oodatud kirjed ja väljad on olemas (kas mõni päev puudub, kas nõutavad veerud on null). Järjepidevus küsib, kas sama fakt ühtib süsteemide vahel (kas kliendiarv rahanduses ühtib arvuga laos). Õigeaegsus küsib, kas andmed saabuvad piisavalt vara, et olla kasulikud (kas eilsed andmed on valmis enne hommikust aruannet). Kehtivus küsib, kas väärtused vastavad reeglitele ja vormingutele (kas kõik valuutakoodid on päris, kas kuupäevad on vahemikus). Unikaalsus küsib, kas olemid esinevad üks kord (kas on dubleeritud tellimusi, mis summat paisutavad). Valige mõõtmed, mis iga andmekogumi jaoks loevad, seadke lävendid ja jälgige neid aja jooksul. Kvaliteet, mida te ei mõõda, on kvaliteet, mille kohta te aimate.

### Testige torustikke väidete ja ootustega

Andmed väärivad sama testimisrangust kui rakenduskood. Kasutage [andmete valideerimist](https://en.wikipedia.org/wiki/Data_validation) igas etapis: väiteteadlikud testid, mis ebaõnnestuvad torustikus, kui invariant rikutakse, ja ootusepõhised testid, mis deklareerivad, milline on tabeli jaoks „normaalne“, ning märgivad kõrvalekaldeid. Väitke, et primaarvõtmed on unikaalsed ja mitte-null, et võõrvõtmed lahenduvad, et kategoorilised veerud sisaldavad ainult aktsepteeritud väärtusi, et numbrilised veerud jäävad usutavatesse vahemikesse ja et ridade arv maandub oodatud vahemikku. Lisage skeemikontrollid, mis ebaõnnestuvad valjult, kui veerg lisatakse, kustutatakse, nimetatakse ümber või muudetakse tüüpi ülesvoolu. Käitage neid kontrolle pidevas integreerimises, nii et halb teisendus tabatakse enne liitmist, ja käitage neid uuesti tootmises elavate andmete vastu, nii et halb allikas tabatakse enne tarbijateni jõudmist. Eesmärk on ebaõnnestuda vara ja valjult, sest katkine torustik on ohutum kui vaikselt vale.

### Kehtestage andmelepingud tootjate ja tarbijate vahel

Enamik andmekvaliteedi intsidente algab ülesvoolu, kui tootev meeskond muudab skeemi, semantilist tähendust või väärtuste konventsiooni teadmata, kes sellest sõltub. [Andmeleping](https://en.wikipedia.org/wiki/Data_contract) parandab selle, tehes liidese selgesõnaliseks: skeem, iga välja semantika, lubatud väärtused, värskusegarantiid ja muudatuste tegemise protsess. Tootja kohustub lepingu täitmiseks, tarbija ehitab selle vastu ja katkestav muudatus nõuab versioonimist ja etteteatamist, mitte vaikset üllatust esmaspäeval. Jõustage lepinguid mehaaniliselt, kus saate, valideerides sissetulevaid andmeid lepingu vastu piiril ning keeldudes rikkumistest või panes need karantiini. Lepingud muudavad kaudse habras sõltuvuse selgesõnaliseks läbiräägitud sõltuvuseks. Need teevad nähtavaks ka omandi, mis on mastaabis pool lahingut.

### Jälgige andmete jälgitavuse nelja signaali

Andmete jälgitavus vaatab nelja signaali, otseses paralleelis sellega, kuidas jälgite töötavat teenust (peatükk 9.2). Värskus: kas andmed on nii värsked, kui nad peaksid olema, või on torustik seiskunud. Maht: kas ridade arv on oodatud vahemikus või saabus tabel pooltühjana või topeltlaaditult. Skeem: kas struktuur on ootamatult muutunud. Jaotus: kas väärtused ise on triivinud, nii et veerg, mis oli 2 protsenti null, on äkki 40 protsenti null, või keskmine on nihkunud viisil, mis annab märku ülesvoolu veast. Instrumenteerige need signaalid oma olulistel tabelitel, õppige nende normaalseid mustreid ja andke rikkumiste korral häire. Nii asendate „juht märkas, et armatuurlaud nägi vale välja“ lausega „omav meeskond sai rikke hetkel kutse“. Halvim võimalik andmeprobleemi detektor on allavoolu inimene, kes numbrit usaldab.

### Lisage anomaaliate tuvastamine, kuid häälestage seda häirevälsuse vastu

Staatilised lävendid tabavad ilmsed rikked. Peenema triivi jaoks lisage kihina [anomaaliate tuvastamine](https://en.wikipedia.org/wiki/Anomaly_detection), mis õpib iga mõõdiku normaalse hooajalise mustri ja märgib statistiliselt ebatavalisi kõrvalekaldeid, nii et tabate aeglase lekke enne, kui see muutub üleujutuseks. Olge selle suhtes distsiplineeritud. Mürarikkad anomaaliahäired õpetavad inimesi häireid ignoreerima, mis on hullem kui häireid mitte olla. Alustage oma kõrgeima väärtusega tabelitest, andke häire ainult asjade kohta, mille põhjal inimene peaks tegutsema, suunake iga häire nimetatud omanikule ja häälestage halastamatult. Häire, mille põhjal keegi ei tegutse, on teie seire viga, mitte funktsioon.

### Jälgige päritolu mõjuanalüüsiks ja algpõhjuseks

Kui miski läheb katki, loevad kaks küsimust kohe: mis selle põhjustas ja mida see mõjutab. [Andmete päritolu](https://en.wikipedia.org/wiki/Data_lineage) vastab mõlemale, kaardistades, kuidas andmed voolavad allikast läbi iga teisenduse iga allavoolu tabeli, armatuurlaua ja mudelini. Algpõhjuse jaoks jälgite halva arvu tagasi ülesvoolu teisenduseni või allikani, mis selle sisse tõi. Mõjuanalüüsi jaoks jälgite edasi, et näha iga tarbijat, keda halb laadimine puudutas, et saaksite neid teavitada ja kahju karantiini panna enne, kui see levib. Jäädvustage päritolu automaatselt oma teisendus- ja orkestreerimistööriistadest, mitte hooldage diagrammi käsitsi, sest käsitsi joonistatud diagramm on joonistamisele järgneval päeval vale. Paljude allikatega ettevõtetes avaldage päritolu andmekataloogi, et iga tarbija saaks näha, kust väli tuli, ja seda vastavalt usaldada.

### Käsitlege andmeintsidente nagu tootmisintsidente

Praktikad, mis hoiavad teenused töökindlatena, kehtivad otse andmetele. Andke igale olulisele andmekogumile omanik. Määratlege tõsidustasemed „andmete seisakule“, perioodidele, mil andmed puuduvad, on valed või hilised. Seadke teenusetasemed: värskuse sihid, vastuvõetav veaeelarve ning sihtaeg tuvastamiseks ja lahendamiseks. Pange andmete valverotatsioonid kõige kriitilisemate torustike taha, kirjutage käsiraamatuid ja viige läbi süüdistusvabu järelanalüüse pärast intsidente, et sama rike ei korduks. Kui maksetabel on hiline või avalik mõõdik on vale, on see intsident ja väärib sama tõsidust kui katkestus. See on kultuuriline nihe, mis teeb kogu tööriistastiku tasuvaks.

### Profileerige ja ühitage pidevalt

Profileerimine tähendab oma andmete kuju rutiinset uurimist: väärtuste jaotused, nullimäärad, arvukus, minimaalne ja maksimaalne ning vormingumustrid. See toob esile probleeme, mida te ei mõelnud väita, ja ütleb teile, milline „normaalne“ välja näeb, et saaksite seada häid ootusi. Ühitamine tähendab kontrollimist, et sõltumatud allikad ühtivad: kas lao kogusumma ühtib kirjesüsteemi allikaga, kas osade summa on võrdne tervikuga. Automatiseerige ühitamine kriitiliste süsteemide vahel ja andke lahknemise korral häire, sest ühitamise katkestus on sageli varaseim ja selgeim signaal, et midagi ülesvoolu läks valesti.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused | Parim sobivus |
|---|---|---|---|
| Väitetestid (range rike) | Peatab halvad andmed külmalt, selged invariandid | Võib blokeerida torustikke väikeste probleemide pärast | Kriitilised võtmed, viiteterviklikkus |
| Ootustestid (pehme märge) | Tabab triivi, vähem habras | Vajab häälestamist, saab ignoreerida | Jaotused, mahuvahemikud |
| Andmelepingud | Hoiab ära ülesvoolu üllatused, selge omand | Koordineerimise ja valitsemise üldkulu | Meeskondadevahelised tootja- või tarbijapiirid |
| Anomaaliate tuvastamine | Tabab peent ettenägematut triivi | Häirevälsus, valepositiivsed | Kõrge väärtusega tabelid, hooajalised mõõdikud |
| Käsitsi pistelised kontrollid | Odav alustada, tööriistu pole | Ei skaleeru, jätab vaiksed vead märkamata | Ainult väga varane etapp |
| Täielik jälgitavusplatvorm | Lai katvus, päritolu, häired | Kulu, seadistus, veel üks süsteem käitada | Palju allikaid, reguleeritud aruandlus |

Keskne pinge on katvus versus müra. Ärge instrumenteerige midagi ja probleemid jõuavad esmalt teie tarbijateni, mis hävitab usalduse. Instrumenteerige kõik juuksekarva-päästikuga häiretega ja uputate oma meeskonna valepositiividesse, kuni nad vaigistavad kanali, mis samuti laseb probleemidel tarbijateni jõuda. Lahendage see, järjestades oma andmed plahvatusraadiuse järgi. Tabelid, mis toidavad juhatuse mõõdikuid, kliendile suunatud tooteid, regulatiivseid aruandeid ja masinõppemudeleid, saavad täieliku kohtlemise: lepingud, kõvad väited, jälgitavus ja valveomand. Uurimuslike tabelite pikk saba saab kerge profileerimise. Kulutage oma töökindluse eelarve sinna, kus valed andmed kõige rohkem haiget teeksid, ja olge kõikjal mujal tahtlikult kokkuhoidlik.

## Küsimused meeskonnaga arutamiseks

1. **Kui halvad andmed jõuavad tootmisse, kes saab sellest esimesena teada ja kuidas?** See on teie andmete töökindluse kõige paljastavam küsimus, sest aus vastus on tavaliselt „tarbija, juhuslikult“. Kui analüütik, juht või klient on teie tuvastussüsteem, mõõdetakse teie keskmist tuvastamisaega päevades ja teie usaldusväärsus saab iga kord hoobi. Alternatiiv on instrumenteerimine, mis kutsub omava meeskonna rikkekohas, enne kui halb number levib. Tooge päris numbrid: mitu teie viimasest kümnest andmeintsidendist tabas seire versus teatas allavoolu inimene ja kui kaua igaüks avastamata püsis. Vastus ütleb teile, kas teil on jälgitavus või ainult lootus, ning see peaks otse juhtima, kuhu esmalt värskuse, mahu, skeemi ja jaotuse kontrollidesse investeerite.

2. **Millistel andmekogumitel on omanik, leping ja teenustase ning millised on orvud?** Mastaabis taanduvad enamik andmekvaliteedi rikkeid omanikuta liidesele: tootev meeskond muutis midagi ilma aimamata, kes sellest sõltus, sest ükski leping seda ei öelnud. Omand on alus, mis teeb võimalikuks lepingud, häirete marsruudid ja intsidentidele reageerimise, ning orbkogumid on see, kus elab vaikne riknemine. Käige läbi oma kõige olulisemad tabelid ja küsige igaühe kohta, kes vastutab, milleks tootja on kohustunud ning millist värskust ja täpsust tarbijatele lubatakse. Tooge oma päritolu: tabelid suurima allavoolu plahvatusraadiusega on need, mis seda kõige rohkem vajavad, ja sageli need, millel see puudub. Vahe „olulise“ ja „omatud“ vahel on teie järgmise kvartali prioriteetide nimekiri.

3. **Mis on andmekvaliteedi intsidendi tegelik kulu meile ja kas käsitleme seda vastavalt?** Meeskonnad alainvesteerivad andmekvaliteeti, sest halbade andmete kulu on hajus ja hilinenud, nii et see ei ilmu kunagi reana, samal ajal kui kvaliteeditööriistade ehitamise kulu on konkreetne ja vahetu. Raamistage see ümber, hinnastades päris intsidendi otsast lõpuni: vale otsus, ümbertöö, inseneritunnid, mis kulusid algpõhjuse jälgimisele ilma päritolu abita, kahanenud usaldus, mis paneb inimesi vaikselt oma varjuandmekogumeid uuesti ehitama, ja reguleeritud või avalikes keskkondades parandusteade ja selle mainekahju. Tooge konkreetne näide viimase aasta jooksul ja liitke see ausalt kokku. Kui üksik vaikne rike makse- või avaliku statistika torustikus võiks maksta rohkem kui aasta jälgitavustööriistu, kirjutab äriline põhjendus end ise ja vestlus nihkub küsimuselt, kas investeerida, küsimusele, kuhu.

4. **Kas oleme oma andmekogumid plahvatusraadiuse järgi järjestanud ja kas meie seireinvesteering tegelikult seda järjestust järgib?** Keskne rikkerežiim mastaabis on töökindluse vaeva ühtlane kulutamine, nii et uurimuslik tabel, mida keegi ei usalda, saab sama tähelepanu kui see, mis toidab juhatuse mõõdikuid, samal ajal kui juuksekarva-päästikuga häire madala väärtusega tabelil õpetab inimesi vaigistama kanalit, mis kannab ka kriitilist kutset. Te ei saa kõike instrumenteerida müras uppumata ja te ei saa midagi instrumenteerida laskmata probleemidel esmalt tarbijateni jõuda, seega on päris otsus, kuhu läheb täielik kohtlemine (lepingud, kõvad väited, jälgitavus ja valveomand) ja kus piisab kergest profileerimisest. Tooge tabelite inventuur, märgistatud selle järgi, mis neist sõltub: juhatuse mõõdikud, kliendile suunatud tooted, regulatiivsed aruanded ja masinõppemudelid, seejärel võrrelge seda järjestust sellega, kus teie kontrollid ja häired täna tegelikult asuvad. Paljusid allikaid ühitava ettevõtte või seadusjärgseid arve avaldava valitsuse jaoks kuuluvad õigusliku või avaliku kokkupuutega tabelid nimekirja tippu ning iga vahe „kõige rohkem haiget teeks, kui vale“ ja „kõige rohkem jälgitud“ vahel on prioriseerimisviga, mida parandada nüüd.

5. **Millised masinõppemudelid ja analüütika otsustavad andmete põhjal, mida me iial ei valideeri, ja milliseid vigu need võivad vaikselt kodeerida?** Armatuurlaud näitab valet numbrit ühele inimesele, kes võib selle kahtluse alla seada, kuid mudel treenib valedel tunnustel ja kodeerib need vead igasse ennustusse, mida see teeb, mastaabis ja läbipaistmatuses, mis teeb kahju palju raskemini märgatavaks või tagasipööratavaks. Konkureeriv surve on kiirus: andmeteaduse meeskonnad tahavad uute tunnustega kiiresti liikuda ja valideerimise, lepingute ning värskusegarantiide lisamine igale sisendile tundub hõõrdumisena, kuni mudel vaikselt halveneb, sest ülesvoolu veerg triivis. Tooge oma tootmismudelite ja analüütika inventuur, andmekogumid, mida igaüks tarbib, ning aus märge, millistel neist sisenditest on testid, lepingud ja jälgitavus versus millised on kaitsmata. Ettevõtte või valitsuse keskkonnas, kus mudel mõjutab krediidi-, toetuste või jõustamisotsuseid, saab valideerimata treeningandmetest auditi- ja õigluskohustus kvaliteediriski peale, seega peaks küsimusel, millised sisendid mudeli väljalaske värava taha panevad, olema omanik ja dokumenteeritud vastus (peatükk 6.5).

6. **Kui kvaliteediviga ilmneb nädalaid pärast fakti, kas saame tegelikult ümber töödelda ja ühitada või oleme juba hävitanud selle, mida vajaksime?** Paljud kvaliteedirikked on laadimise ajal nähtamatud ja muutuvad selgeks alles hiljem, kui ühitamise katkestus või kahtlane trend ajendab kedagi vaatama, ning selleks ajaks sõltub selle puhtalt parandamise võime valikutest, mille tegite palju varem: kas hoidsite muutumatuid toorkirjeid, kas sõltumatuid allikaid saab ühitada ja kas päritolu laseb teil halva arvu jälgida selle algupärani. Pinge on kulu ja lihtsus versus reprodutseeritavus, sest toorandmete säilitamine ja pidev süsteemidevaheline ühitamine ei ole tasuta ning on kiusatus toorsisendid kustutada, kui teisendatud tabelid näevad õiged välja. Tooge oma toorandmete säilitamise ja muutumatuse poliitika, loetelu kriitilistest süsteemipaaridest, mida automaatselt ühitate, ja päris näide veast, millest te kas said või ei saanud ümbertöötlemisega välja. Valitsusasutuse jaoks, mis on seadusjärgselt kohustatud jälgima mis tahes avaldatud arvu tagasi allikakirjeteni, või ettevõtte jaoks, kes seisab silmitsi regulatiivse ümberesitamisega, ei ole muutumatud toorandmed ja automatiseeritud ühitamine valikuline hügieen, vaid mehhanism, mis teeb parandusest kaitstava.

## Sektori vaade

**Idufirma.** Kiirus ja usaldus loevad rohkem kui katvus. Pange käputäis kergeid teste oma teisendustööriista (unikaalsus ja mitte-null võtmetel, aktsepteeritud väärtused veergudel, mis kannavad tähendust, ridade arvu vahemik allika kohta) ning lisage värskuse ja mahu jälgimine ainult vähestele tabelitele, mis toidavad teie ettevõtte mõõdikuid. Suunake iga häire ühele kanalile, mida üks insener omab, ja vastustage jälgitavusplatvormi ostmist enne, kui teil on tabelid või meeskond, mis seda õigustaks. Eesmärk on märgata valesti märgitud välja enne, kui see paisutab numbri, mida asutajad tsiteerivad, mitte kõike instrumenteerida.

**Väikeettevõte.** Ilma andmeinseneri ja kitsa eelarveta toetuge kvaliteediomadustele, mis on juba ehitatud lattu, BI-tööriista või SaaS-platvormidesse, mille eest maksate, mitte seadke üles eraldi virna. Keskendage oma vaev käputäiele numbritele, mis tegelikult otsuseid juhivad (tulu, torustik, laojääk), kontrollige neid regulaarse rütmiga sõltumatu allika vastu ja käsitlege tarnija värskuse ja skeemi häireid piisavana, kui need olemas on. Kvaliteedi ostmine põimituna tööriistadesse, mida juba käitate, võidab torustiku ehitamise, mida pole kellelgi hooldada.

**Suurettevõte.** Probleem on töökindlus üle paljude meeskondade ja tuhandete tabelite, seega standardiseerige liides: andmelepingud igal tootja piiril, jälgitavusplatvorm, mis vaatab värskust, mahtu, skeemi ja jaotust, ning päritolu avaldatud kataloogi mõjuanalüüsiks. Järjestage andmekogumid plahvatusraadiuse järgi, pange anomaaliate tuvastamine ja valveomand kõrge väärtusega tabelitele ning viige andmeintsidendid läbi sama tõsiduse ja järelanalüüsi protsessiga nagu teenusekatkestused. Teenusetasemed regulatiivseid aruandeid ja juhtide armatuurlaudu toitvatel torustikel muudavad andmete töökindluse püüdlusest mõõdetud valitsetud kohustuseks.

**Riigisektor.** Seadusjärgne täpsus ja avalik vastutus seavad lati: maandage muutumatud toored küsitlus- ja halduskirjed, teisendage need kihilistes testitud etappides ning ühitage allikakogusummade vastu igas etapis. Hoidke täielikku päritolu, et mis tahes avaldatud arvu saaks auditi jaoks allikakirjeteni jälgida, ning väravdage iga väljalase kehtivuse, täielikkuse ja järjepidevuse valideerimisega eelnevate perioodide vastu. Tööriistade hange peaks nõudma läbipaistvust ja andmete teisaldatavust ning vale avalik statistika tuleb käsitleda tõsise intsidendina sama raskusega, mida avalik usaldus ametlike arvude vastu nõuab.

## Näited

**Idufirma.** Kahekümne inimesega ettevõte käitab oma turuletoomise laol, mida toidavad tootesündmused ja maksete pakkuja. Varakult paisutas valesti märgitud valuutaväli vaikselt raporteeritud tulu kaks nädalat, enne kui keegi märkas, mis raputas meeskonna usaldust iga armatuurlaua vastu. Nad reageerisid kerge testide komplektiga oma teisendustööriistas: unikaalsus ja mitte-null võtmetel, aktsepteeritud väärtuste kontrollid valuuta- ja olekuveergudel ning ridade arvu vahemik allika kohta. Nad lisasid põhilise värskuse ja mahu jälgimise käputäiele tabelitele, mis toidavad ettevõtte mõõdikuid, suunatuna ühele Slacki kanalile, mida üks insener omab. See on tagasihoidlik, kuid tabab rikkeid, mis loevad, ja asutajad usaldavad numbreid jälle.

**Suurettevõte.** Rahvusvaheline pank ühitab kliendi- ja tehinguandmeid kümnete allikasüsteemide vahel valitsetud laoks, mis toidab regulatiivseid aruandeid, riskimudeleid ja juhtide armatuurlaudu. See käitab andmelepinguid igal tootja piiril, nii et ülesvoolu skeemimuudatus on versioonitud ja läbi räägitud, mitte tarbijatele kaela surutud. Jälgitavusplatvorm jälgib värskust, mahtu, skeemi ja jaotust tuhandetel tabelitel, anomaaliate tuvastamisega kõrge väärtusega tabelitel ning päritolu on avaldatud andmekataloogi mõjuanalüüsiks. Andmeintsidendid järgivad sama tõsiduse ja valve protsessi nagu teenusekatkestused, teenusetasemetega regulatiivseid esildisi toitvatel torustikel. Kui allikasüsteem triivib, saab omav meeskond kutse ja mõjutatud allavoolu aruanded on teada minutitega, mitte ei avasta neid reguleerija.

**Riigisektor.** Riiklik statistikaamet avaldab majandusnäitajaid, mida turud, poliitikakujundajad ja avalikkus peavad autoriteetseks, seega on täpsus seadusjärgne kohustus ja iga avaldatud arv peab olema auditeeritav. Selle torustikud maandavad muutumatud toored küsitlus- ja halduskirjed, seejärel teisendavad need kihilistes testitud etappides ühitamisega allikakogusummade vastu igas etapis. Täielik päritolu laseb analüütikutel jälgida iga avaldatud arvu allikakirjeteni, mis on nii kvaliteeditööriist kui ka õiguslik nõue. Enne väljalaskmist läbivad arvud kehtivuse, täielikkuse ja järjepidevuse valideerimisväravad eelnevate perioodide vastu ning iga anomaalia uuritakse ja dokumenteeritakse, mitte ei avaldata. Vale avalik statistika on tõsine intsident, seega käsitleb amet andmete seisakut raskusega, mida avalik usaldus nõuab.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Andmekvaliteedi ja jälgitavuse tulu tuleb säilitatud usaldusest, lühendatud intsidentidest ja ärahoitud halbadest otsustest. Usaldusväärsed andmed on alus, mis paneb iga allavoolu investeeringu analüütikasse, ärianalüüsi ja tehisintellekti tegelikult tasuma, sest mudel või armatuurlaud on vaid nii hea kui andmed selle all. Kui kvaliteedikontrollid tabavad halva laadimise piiril, väldite palju suuremat kulu, et vale number jõuab otsuseni, kliendini või esildiseni. Päritolu ahendab algpõhjuse uurimise päevadest käsitsi jälgimisest minutiteks, mis on puhas tagasi saadud inseneeriaaeg. Jälgitavus kahandab keskmise tuvastamisaja „kui tarbija kaebab“ pealt „kui torustik ebaõnnestub“ peale, mis on koht, kus enamik usalduskahjust väldetakse.

Omamise kogukulu hõlmab testimise, jälgitavuse ja kataloogimise tööriistu, pluss inseneeriaega torustike instrumenteerimiseks ja organisatsioonilist tööd omanike määramiseks ning lepingute kirjutamiseks. See on päris, kuid kaaluge seda mittetegemise kulu vastu: vaikne riknemine, mille avastavad juhid, masinõppemudelid, mis on treenitud halbadel tunnustel ja kodeerivad vigu mastaabis, analüütikud, kes vaikselt ehitavad varjuandmekogumeid uuesti, sest nad enam ametlikke ei usalda, ning reguleeritud või avalikes keskkondades parandusteated, mis kahjustavad usaldusväärsust aastaid. Juhtkonnale raamistage andmekvaliteeti kui kindlustust igale andmepõhisele otsusele, mida organisatsioon teeb. Preemia on tagasihoidlik ja ennustatav. Kindlustamata kahju, üks kõrgetasemeline vale number, ei ole.

## Antimustrid ja lõksud

- Andmekvaliteedi käsitlemine ühekordse puhastusprojektina jätkuva inseneripraktika asemel.
- Rikete avastamine allavoolu tarbijatelt, mitte seirest rikkekohas.
- Andmekogumi omand puudub, nii et keegi ei vastuta, kui miski katki läheb, ja kedagi ei kutsuta.
- Tootjad muudavad skeeme või semantikat ilma lepinguta, rikkudes vaikselt iga tarbija.
- Anomaaliahäired nii mürarikkad, et meeskond vaigistab kanali ja jätab päris intsidendi märkamata.
- Valideerimata andmete söötmine otse masinõppemudelitesse, kodeerides vigu mastaabis (peatükk 6.5).
- Päritolu hooldamine käsitsi joonistatud diagrammina, mis on joonistamisele järgneval päeval vale.
- Täiusliku andmete taga ajamine kõikjal selle asemel, et taotleda kasutuskõlbulikku kvaliteeti tabelitel, mis loevad.
- Toorandmete kustutamine, nii et te ei saa ümber töödelda ega ühitada, kui kvaliteediviga hiljem ilmneb.

## Küpsusmudel

- **Tase 1, algatamine:** Kvaliteet ei ole kellegi töö. Probleemid leiavad tarbijad, tavaliselt pärast seda, kui vale number on aruandesse jõudnud. Teste, seiret ega omandit pole. Parandused on käsitsi tulekustutamine ja samad rikked kordavad end.
- **Tase 2, arendamine:** Mõned meeskonnad lisavad põhitestid oma kriitilistele tabelitele (võtmed, nullid, aktsepteeritud väärtused) ja natuke värskuse ning mahu jälgimist andmekogumitele, mis neile kõige rohkem korda lähevad. Praktikad töötavad seal, kus need on, kuid katvus ja rangus varieeruvad meeskonniti, midagi ei ole standardiseeritud ja intsidente käsitletakse ikka reaktiivselt.
- **Tase 3, standardimine:** Kvaliteedi mõõtmed on määratletud lävenditega ja samad ootused kehtivad meeskondade üle, mitte ei sõltu sellest, kes torustiku ehitas. Andmelepingud valitsevad olulisi tootja piire, jälgitavus katab värskust, mahtu, skeemi ja jaotust olulistel tabelitel ning päritolu toetab mõjuanalüüsi. Igal olulisel andmekogumil on nimetatud omanik ja andmeintsidendid järgivad dokumenteeritud tõsiduse ja reageerimise protsessi organisatsiooni ulatuses.
- **Tase 4, juhtimine:** Kvaliteeti ja töökindlust mõõdetakse ja kontrollitakse lähtetasemete vastu. Andmete seisakut jälgitakse päris mõõdikutega: keskmine tuvastamisaeg, keskmine lahendamisaeg, värskus ja täpsus kokkulepitud teenusetasemete vastu ning veaeelarved, mida andmekogum võib kulutada, enne kui see käivitab tegevuse. Ühitamiskatkestuste määrasid, testide läbimise määrasid ja anomaaliate valepositiivsete määrasid trendistatakse aja jooksul, häireid häälestatakse nende numbrite, mitte aimdusega, ning andmete väljalaske jätka-või-peata otsused tehakse mõõdetud kvaliteedi põhjal lähtetaseme vastu, mitte lootusel.
- **Tase 5, orkestreerimine:** Kvaliteet ja jälgitavus on läbiv, automatiseeritud ja kohanduv. Anomaaliate tuvastamine tabab peent triivi, lepinguid jõustatakse mehaaniliselt ning päritolu jäädvustatakse automaatselt ja avaldatakse kataloogis. Andmetel on teenusetasemed ja valveomand nagu tootmisteenustel, ühitamine jookseb pidevalt ning süüdistusvabad järelanalüüsid toidavad andmete seisaku püsivat vähendamist. Kvaliteet on lõimitud andmevalitsemise, masinõppe ja ärilise planeerimisega ning organisatsioon skoopib lävendeid, katvust ja omandit pidevalt uuesti, kui andmemaastik nihkub.

## Arutelumõtted

1. Millised teie tabelitest põhjustaksid kõige rohkem kahju, kui need oleksid nädala jooksul vaikselt valed, ja kas need on need, mida kõige rohkem jälgite?
2. Kus oleks andmeleping hoidnud ära teie viimase ülesvoolu põhjustatud intsidendi ja miks seda polnud?
3. Kui palju inseneeriaega võtab tüüpiline algpõhjuse uurimine täna ja kui palju säästaks automatiseeritud päritolu?
4. Kas mõni teie masinõppemudelitest treenib andmetel, mida te ei valideeri, ja milliseid vigu need võivad kodeerida?
5. Kas teie häired on piisavalt häälestatud, et inimesed tegutsevad iga häire põhjal, või on keegi kanali vaigistanud?
6. Milliseid värskuse ja täpsuse teenusetasemeid teie kõige olulisemad tarbijad tegelikult allkirjastaksid ja kas saaksite neid täna täita?

## Põhijäreldused

- Andmekvaliteet on kasutuskõlblikkus üle täpsuse, täielikkuse, järjepidevuse, õigeaegsuse, kehtivuse ja unikaalsuse.
- Halvad andmed on hullemad kui andmeid mitte olla, sest need rikuvad otsuseid ja mudeleid vaikselt.
- Testige andmeid nagu koodi: väite- ja ootustestid pluss skeemikontrollid, CI-s ja tootmises.
- Kasutage andmelepinguid, et teha tootja ja tarbija ootused selgesõnaliseks ja jõustatavaks.
- Jälgige värskust, mahtu, skeemi ja jaotust, paralleelselt tarkvara jälgitavusega (peatükk 9.2).
- Jäädvustage päritolu kiireks algpõhjuseks ja mõjuanalüüsiks ning avaldage see tarbijatele.
- Käsitlege andmeintsidente nagu tootmisintsidente omanike, tõsiduse ja teenusetasemetega.
- Instrumenteerige seal, kus valed andmed kõige rohkem haiget teevad; taotlege kasutuskõlblikku kvaliteeti, mitte täiuslikkust kõikjal.

## Viited ja lisalugemine

- Barr Moses, Lior Gavish ja Molly Vorwerck, "Data Quality Fundamentals."
- Jacek Majchrzak, Sven Balnojan ja Marian Siwiak, "Data Contracts."
- Danette McGilvray, "Executing Data Quality Projects."
- Thomas C. Redman, "Data Driven: Profiting from Your Most Important Business Asset."
- Laura Sebastian-Coleman, "Measuring Data Quality for Ongoing Improvement."
- Joe Reis ja Matt Housley, "Fundamentals of Data Engineering."
- DAMA International, "DAMA-DMBOK: Data Management Body of Knowledge."
- ISO/IEC 25012, "Data quality model."
