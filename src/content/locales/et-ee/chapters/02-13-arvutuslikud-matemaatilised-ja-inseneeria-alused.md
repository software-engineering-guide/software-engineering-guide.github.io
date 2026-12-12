# 2.13 Arvutuslikud, matemaatilised ja inseneeria alused

## Ülevaade ja motivatsioon

Iga raamistiku, keele ja pilveteenuse all asub kestvate teadmiste kiht, mis ei vahetu: kuidas [algoritmid](https://en.wikipedia.org/wiki/Algorithm) käituvad andmete kasvades, kuidas [võrgud](https://en.wikipedia.org/wiki/Computer_network) ja [operatsioonisüsteemid](https://en.wikipedia.org/wiki/Operating_system) tegelikult baite liigutavad, mida tähendab tõestus või tõenäosusjaotus ja kuidas väidet mõõta, mitte lihtsalt kinnitada. *Software Engineering Body of Knowledge* (SWEBOK) nimetab selle aluspõhja jaoks kolm teadmusvaldkonda: arvutuslikud alused, matemaatilised alused ja inseneeria alused. See peatükk ühendab need, sest suures meeskonnas töötavad need koos. Arvutiteadus ütleb, kuidas masinad arvutavad. Matemaatika ütleb, kuidas korrektsuse ja ebakindluse üle täpselt arutleda. Inseneeria ütleb, kuidas muuta see arutlus usaldusväärseks mõõdetavaks praktikaks.

Siin on põhjus, miks see loeb: nende aluste puudumine jääb nähtamatuks kuni hetkeni, mil see on katastroofiline. Funktsioon tarnitakse ja töötab sülearvutil, seejärel variseb mahus, sest keegi ei arutlenud keerukuse üle. Korduskatsete tsükkel võtab sõltuvuse maha, sest keegi ei modelleerinud seda järjekorrana. „Juhuslik“ märgigeneraator osutub ennustatavaks, sest keegi ei mõistnud selle taga olevat arvuteooriat. Meeskond vaidleb nädala selle üle, milline kavand on kiirem, sest keegi ei teinud mõõtmist. Ükski neist riketest ei puuduta puuduvat teeki; need puudutavad puuduvaid aluseid. Raamistikud abstraheerivad masina, kuid ei tühista seda, ja abstraktsioon lekib just koormuse, latentsuse ja vaenulike tingimuste all, millega suured süsteemid silmitsi seisavad.

Suurettevõtete ja riigiasutuste meeskondade jaoks on alused ka see, mis teeb spetsialiseerumise turvaliseks. Suured organisatsioonid jagavad töö esirakenduse, platvormi, andmete, turbe ja SRE (saidi töökindluse inseneeria) erialadeks ning toetuvad üha enam tehisintellekti abilistele, mis genereerivad nõudmisel usutavat koodi. Mõlemad suundumused tõstavad sama riski: keegi meeskonnas ei suuda hinnata, kas lähenemine on mõistlik. Kas genereeritud SQL skaneerib miljard rida? Kas „optimeerimine“ muutis vaikselt asümptootilist kulu? Kas selle aruande statistiline väide on tegelikult sisukas? Ühised alused on ühine keel, mis laseb spetsialistidel üksteise tööd üle vaadata, ülevaatajatel tabada enesekindlalt valet tehisintellekti väljundit ja organisatsioonil hoida oma otsustusvõimet, kui tööriistad muutuvad. See peatükk seostub tarkvara kavandamise (peatükk 2.2), hajussüsteemide (peatükk 3.3), järjekorrateooria (peatükk 11.3), andmearhitektuuri (peatükk 3.4) ning tehisintellekti ja masinõppega (peatükk 6.2), mis kõik rakendavad neid aluseid konkreetsetes valdkondades.

## Põhiprintsiibid

- **Abstraktsioonid lekivad:** teadmine kihist, mis asub kasutatava all, päästab teid, kui see juhtub.
- **Asümptootika otsustab mahu:** erinevus O(n) ja O(n²) vahel on erinevus töötamise ja läbikukkumise vahel kümne miljoni rea juures.
- **Korrektsus on arutlus, mitte õnn:** loogika, invariandid ja tõestuse mõisted on iga töökindla süsteemi aluseks.
- **Ebakindlus on mõõdetav:** tõenäosus ja statistika muudavad „see tundub aeglane“ tõendiks.
- **Mõõtke enne väitmist:** empiiriline meetod eraldab inseneeria arvamusest.
- **Modelleerige enne ehitamist:** väike formaalne mudel on odavam kui suur tootmisrike.
- **Alused elavad raamistikest kauem:** investeerige sellesse, mis on tõsi ka kahekümne aasta pärast.

## Soovitused

### Arvutuslikud alused: tundke abstraktsiooni all olevat masinat

Suures meeskonnas on vaja töist valdamist arvutiteaduse alustes, mis otsustavad, kas tarkvara käitub mahus korrektselt ja tõhusalt.

- **Algoritmid ja [andmestruktuurid](https://en.wikipedia.org/wiki/Data_structure).** Õige struktuuri valik (räsitabel versus puu, massiiv versus ahelloend, õige indeks) on suurima hoovaga jõudlusotsus, mida enamik insenere teeb, ja see tehakse enne mis tahes profileerimist. Saage standardse repertuaariga ladusaks ja teadke, milliseid operatsioone iga struktuur odavaks või kalliks teeb.
- **Arvutuslik keerukus.** [Suure O](https://en.wikipedia.org/wiki/Big_O_notation) arutlus, mis kirjeldab, kuidas algoritmi kulu sisendi kasvades kasvab, on igapäevane tööriist mahus käitumise ennustamiseks sülearvuti käitumise põhjal. Oluline harjumus on küsida iga tsükli ja päringu kohta: „mida see maksab, kui andmed kasvavad?“ Pesastatud tsükkel üle kasutajakirjete on testis korras ja tootmises saatuslik.
- **Operatsioonisüsteemid ja samaaegsus.** Protsessid, lõimed, mälu, ajastamine, failisüsteemid ning [samaaegsuse](https://en.wikipedia.org/wiki/Concurrency_%28computer_science%29) lõksud (võidujooksud, tupikud, konkureerimine) seletavad suure osa raskeid tootmisvigu. Arusaam, mida OS tegelikult teeb, demüstifitseerib latentsuse piike ja ressursside ammendumist.
- **Võrgundus.** Latentsus, ribalaius, paketikadu, TCP versus UDP (töökindel versus kerge transpordiprotokoll), DNS (domeeninimede süsteem, mis lahendab nimed aadressideks), [TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security) (transpordikihi turve, mis krüpteerib ühendused) ja hajussuhtluse tegelikkus on iga teenusekõne aluseks. Klassikalised [hajusarvutuse eksiarvamused](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing) (võrk ei ole töökindel, latentsus ei ole null, ribalaius ei ole lõpmatu) on võrgunduse õppetunnid, mis korduvad peatükis 3.3.
- **[Andmebaasid](https://en.wikipedia.org/wiki/Database).** Päringu planeerimine, indekseerimine, tehingud, isoleerimistasemed ja normaliseerimine otsustavad, kas andmepääs on kiire ja korrektne. Peatükk 3.4 käsitleb andmearhitektuuri; alus on teada, miks puuduv indeks muudab millisekundilise päringu kogu tabeli skaneeringuks.
- **Arvutiarhitektuur.** Vahemälud, mälu hierarhia, protsessori torustikud ja sisend-väljundi kulud seletavad jõudluse üllatusi, mida profileerimine üksi ei seleta. Vahemälusõbralikud pöördusmustrid võivad ületada „nutikaid“ algoritme suurusjärgu võrra.
- **Tehisintellekti ja masinõppe alused ning inimtegur.** Piisav arusaam tehisintellektist ja masinõppest (AI/ML), nimelt mudelitest, treenimisest ja järeldamisest, et neid vastutustundlikult kasutada (peatükk 6.2), pluss piisav alus inimteguris (kasutatavus, kognitiivne koormus, veaohtlikud liidesed), et ehitada tarkvara, mida inimesed saavad tegelikult turvaliselt käitada.

### Matemaatilised alused: arutlege korrektsuse ja ebakindluse üle täpselt

Matemaatika on täpse arutluse keel. Matemaatik olema ei pea, kuid järgmised mõisted on igapäevases inseneeritöös hädavajalikud.

- **Loogika ja tõestus.** Lause- ja predikaatloogika on iga tingimuse, invariandi ja testväite aluseks. Eeltingimuste, järeltingimuste ja invariantide sõnastamine, mis on arutlus selle üle, mis *peab* tõene olema, on see, kuidas kirjutada korrektset samaaegset koodi ja tabada äärejuhtumeid enne, kui intsident need leiab.
- **[Hulgateooria](https://en.wikipedia.org/wiki/Set_theory) ja seosed.** Hulgad, seosed ja funktsioonid on relatsioonmudeli, tüübisüsteemide ning kuuluvuse, unikaalsuse ja vastavuse üle selge mõtlemise matemaatiline selgroog.
- **Graafid.** Sõltuvusgraafid, võrgutopoloogiad, ehitusjärjekorrad, marsruutimine ja sotsiaalsed või organisatsioonilised struktuurid on kõik [graafid](https://en.wikipedia.org/wiki/Graph_theory); läbimise, lühima tee ja tsüklite tuvastamise ideede tundmine on laialt rakendatav.
- **[Lõplikud olekumasinad](https://en.wikipedia.org/wiki/Finite-state_machine).** Protokollid, töövood, kasutajaliidese olekud ja elutsükli haldus modelleeruvad puhtalt olekumasinatena, mis teevad lubamatud olekud esitamatuks ja äärejuhtumid loetletavaks.
- **[Tõenäosus](https://en.wikipedia.org/wiki/Probability) ja [statistika](https://en.wikipedia.org/wiki/Statistics).** Jõudluse protsentiilid, võimsuse planeerimine, [A/B testimine](https://en.wikipedia.org/wiki/A/B_testing) (kahe variandi võrdlemine elava liiklusega, et näha, kumb toimib paremini), töökindluse hinnangud ja masinõpe toetuvad kõik tõenäosusele ja statistikale. Keskmise ja p99 (99. protsentiili ehk peaaegu halvima juhu väärtuse) erinevuse tundmine, dispersiooni mõistmine ja oskus hinnata, kas tulemus on oluline, eraldab päris järeldused mürast. See on ka järjekorrateooria taga olev matemaatika (peatükk 11.3).
- **Krüptograafiaga seotud arvuteooria.** Modulaararitmeetika, algarvud ja diskreetsed logaritmid on kõike turvava [avaliku võtmega krüptograafia](https://en.wikipedia.org/wiki/Public-key_cryptography) alus. Oma krüptot ei tohiks teostada, kuid arusaam, *miks* võtme suurus, juhuslikkus ja algoritmi valik loevad, hoiab teid eemal naiivsetest vigadest, mis turbe murravad.

### Inseneeria alused: muutke arutlus usaldusväärseks praktikaks

Inseneeria alused teevad tarkvaratehnikast *inseneeriadistsipliini*, mitte ainult käsitöö.

- **Empiiriline meetod.** Sõnastage hüpotees, kavandage katse, mõõtke ja laske tõenditel, mitte staažil ega intuitsioonil, küsimus lahendada. Ükskõik, kas võrdlete kaht kavandit, diagnoosite taandarengut või hindate tarnija väidet, mõõtmine on vaidlemisest parem.
- **Mõõtmine.** Määratlege, mida mõõdate ja kuidas, ühikute ja veapiiridega. Halb mõõtmine (eksitavad keskmised, mitteesinduslikud jõudlustestid, valitud käigud) on hullem kui puuduv, sest see peseb arvamuse andmeteks.
- **Tulemuste statistiline analüüs.** Rakendage ülaltoodud tõenäosust ja statistikat päris mõõtmistele: teatage jaotused ja protsentiilid, arvestage dispersiooni ja vältige järeldusi ühe käigu või liiga väikese valimi põhjal.
- **Abstraktsioon ja modelleerimine.** Inseneeria tuumkäik on ehitada lihtsustatud mudel, mis tabab olulise, peidab ebaolulise ja, mis on sama tähtis, teab oma piire. Umbkaudne võimsuse mudel või väike olekumasina diagramm toob kavandi vead esile kaua enne koodi.
- **Standardid.** Inseneeria areneb kokkulepitud standarditele (protokollid, vormingud, liidesed ja tegevusjuhised) toetudes, mitte neid uuesti leiutades. Suurtes ja riiklikes meeskondades on standardid ka see, kuidas sõltumatult ehitatud osad koos töötavad ja kuidas tööd auditeeritakse.
- **[Algpõhjuse analüüs](https://en.wikipedia.org/wiki/Root_cause_analysis).** Kui miski ebaõnnestub, leiab distsiplineeritud algpõhjuse analüüs („viis miksi“, veapuud, süüdistustevabad intsidendijärgsed ülevaatused) aluspõhjuse, mitte lähima sümptomi, nii et parandus peab. Mõelge sellest kui riketele rakendatud empiirilisest meetodist.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| **Investeerida laialt alustesse** | Kestev otsustusvõime; turvalisem spetsialiseerumine ja tehisintellekti kasutus; vähem mahuüllatusi | Aeglasem sisseelamine; maksab aega, mida „tarnimise“ surve tõrjub |
| **Toetuda raamistikele ja abstraktsioonidele** | Kiire tarne; vähem ette teada | Kukub läbi lekke kohal; keegi ei suuda sügavaid probleeme diagnoosida |
| **Formaalne modelleerimine enne ehitamist** | Tabab kavandi vead odavalt; ühine arusaam | Vaev ette; mudelid võivad tegelikkust liigselt lihtsustada |
| **Mõõta empiiriliselt** | Tõenditel põhinevad otsused; lõpetab vaidlused | Nõuab rangust; halb mõõtmine eksitab |
| **Toetuda tehisintellekti genereeritud koodile** | Kiirus; korduvkood hoolitsetud | Usutav, kuid vale väljund vajab tabamiseks aluseid |

Korduv kompromiss on **kiirus praegu versus otsustusvõime hiljem**. Alused aitavad harva *seda* funktsiooni kiiremini tarnida. Küll aga aitavad need meeskonnal teha tuhandete funktsioonide lõikes õigeid otsuseid ja vältida abstraktsioonide varjatud kalleid raskesti diagnoositavaid rikkeid. Siin on lõks: aluste unarusse jätmise kulu on edasilükatud ja hajus, nende õppimise kulu aga kohene ja nähtav. Seega on alused tarne surve all krooniliselt alarahastatud, kuni mahu- või turbeintsident arve sunnib.

## Küsimused meeskonnaga arutamiseks

1. **Kes meie meeskonnas vaatab üle turbetundliku koodi ja kas nad mõistavad, miks võtme suurus ja juhuslikkus tegelikult loevad?** Oma krüptograafiat ei tohiks kunagi ise luua, kuid teeke tuleb siiski valida, võtmeid mõõtu ja juhuslikkust hankida ning igaüks neist on koht, kus enesekindel vale otsus (ennustatav märgigeneraator, tarnija müüdav kodukootud skeem) murrab vaikselt turbe, kuni ründaja selle leiab. Avaliku võtme krüptograafia taga olev arvuteooria (modulaararitmeetika, algarvud, diskreetsed logaritmid) on see, mis laseb ülevaatajal naiivse valiku tagasi lükata, mitte noogutades läbi lasta. Tooge koosolekule päris artefakt: näidake koodi, mis genereerib teie märke või seansivõtmeid, ja küsige, kellel on pädevus öelda, et see on korras. Kui aus vastus on mitte kellelgi, pole lünk puuduv teek ning lahendus on kasvatada või palgata see konkreetne aluspädevus ja suunata turbeprimitiivide otsused kellelegi, kellel see on.

2. **Kas palkame ja edutame alusarutluse põhjal või premeerime raamistike ladusust ja maksame lünga eest hiljem?** Aluste unarusse jätmise kulu on edasilükatud ja hajus, õppimise kulu aga kohene ja nähtav, nii et tarne surve all on need teadmised krooniliselt alarahastatud, kuni mahu- või turbeintsident arve sunnib. Suures meeskonnas, mis jagab töö esirakenduse, platvormi, andmete ja SRE erialadeks ning toetub üha enam usutavat koodi genereerivale tehisintellektile, on ühised alused ühine keel, mis laseb spetsialistidel üksteise tööd üle vaadata ja tabada enesekindlalt valet väljundit. Tooge intervjuu hindamisjuhend ja edutamiskriteeriumid: kas need testivad, kas kandidaat oskab arutleda keerukuse, mõõtmise ja korrektsuse üle, või ainult kas ta tunneb tänavust raamistikku? Vastus peaks ümber kujundama selle, kuidas palkate, juhendate ja kaitsete õppimisaega, sest tehisintellekti toega ajastul on inimese võime mõistlikkust hinnata muutumas napiks väärtuslikuks oskuseks.

3. **Kui kaks inseneri on kavandi jõudluse üle eri meelt, kas mõõdame või anname järele sellele, kes on vanem?** Empiiriline meetod teeb sellest inseneeria, mitte arvamuse: sõnastage hüpotees, tehke katse ja laske tõenditel küsimus lahendada, ükskõik kas võrdlete kaht kavandit, diagnoosite taandarengut või kontrollite tarnija väidet. Lõks suures meeskonnas on, et vaidlused võidab enesekindlus ja auaste ning nädal kaob arutellu, mille mõõtmine oleks tunniga lõpetanud. Tooge hiljutine kavandivaidlus ja küsige, kuidas see tegelikult lahendati: andmete või toa valjuhäälseima järgi? Tegevus on teha mõõtmisest kavandiülevaatuse tavaline osa määratletud ühikute, veapiiride ja jaotustega, mitte üheainsa valitud käiguga, nii et „see tundub kiirem“ asendub p95 või p99 arvuga, mida kogu meeskond saab usaldada.

4. **Kas meie kavandi- ja koodiülevaatus tegelikult küsib „mida see maksab, kui andmed kasvavad?“ või avastame vastuse ainult mahus?** Asümptootiline arutlus on nimekirjas suurima hoovaga igapäevane oskus, sest O(n²) tsükkel on testandmetega nähtamatu ja tootmises saatuslik ning odavaim koht selle tabamiseks on ülevaatus, mitte intsident. Suures meeskonnas konkureeriv surve on läbilase: tähtaja all ülevaatajad kontrollivad stiili ja korrektsust ees oleval näidisel ja küsivad harva, kuidas kood käitub kümne miljoni rea juures. Tooge hiljutine tõmbetaotlus ja lugege see valjusti läbi selle ühe küsimusega igale tsüklile, päringule ja ühendusele, seejärel küsige, kas ülevaatuse kontrollnimekiri või mall seda üldse meelde tuletab. Suurettevõtte või riiklikus süsteemis, kus andmemahud ronivad aastaid ja aeglane päring võib rikkuda teenustaseme lepet või viivitada kodaniku toetust, tehke keerukuse küsimus ülevaatuses kohustuslikuks kirjalikuks väravaks, nii et harjumus ei sõltu sellest, kes juhtus sel päeval üle vaatama.

5. **Kuidas otsustame, kas tehisintellekti genereeritud kood on korrektne, skaleeritav ja turvaline, ja kellel on tegelikult pädevus seda öelda?** Genereeritud koodi on kiire toota ja kerge kriitikavabalt vastu võtta ning see on piisavalt sageli enesekindlalt vale, nii et selle ühendamine aluseid omamata on see, kuidas peened mahu- ja turbedefektid koodibaasi pääsevad. Suure meeskonna pinge on päris: tööriist on olemas inimeste kiirendamiseks ning iga soovituse süvaülevaatuse nõudmine kustutab kasu, seega tuleb otsustada, millised genereeritud koodi kategooriad (turbeprimitiiv, kuuma tee päring, samaaegsuse muudatus) saavad alati eksperdi tähelepanu ja millised võivad läbida kergemate kontrollidega. Tooge näidis hiljuti ühendatud tehisintellekti toel tehtud muudatustest ja küsige igaühe kohta, kes meeskonnas saaks kindlalt öelda, et see on korras, ja kas keegi seda tegelikult tegi. Audiitoritele vastutavas suurettevõtte või riiklikus organisatsioonis nimetage kõrge riskiga kategooriate vastutav ülevaataja ja salvestage, et asjakohase aluspädevusega inimene kinnitas, sest „mudel kirjutas selle“ pole kaitstav vastus, kui genereeritud viga jõuab tootmisse.

6. **Millised meie kõrge riskiga kavandid väärivad enne koodi kirjutamist väikest formaalset mudelit ja kas keegi siin oskab seda ehitada?** Umbkaudne võimsuse hinnang, lubamatud olekud esitamatuks tegev lõplik olekumasin või hulgateoreetiline andmespetsifikatsioon on palju odavamad kui nende ennetatav tootmisrike, kuid modelleerimine on alus, mille meeskonnad tarne surve all esimesena vahele jätavad. Vastukaal on, et mudel on ette tehtav vaev ilma tarnitud funktsioonita, mida näidata, ja liiga keerukas mudel võib eksitada, peites oma piirid, seega on oskus valida väikseim mudel, mis toob päris riski esile. Tooge kaks-kolm halvima kahjustusulatusega kavandit (makse voog, õigustatuse mootor, samaaegsusrohke torustik) ja küsige, kas üheleheküljeline mudel oleks paljastanud äärejuhtumi, millega hiljem tootmises kokku puutusite. Suurettevõtte või riiklikus keskkonnas, kus defekt kannab õiguslikku või avalikku tagajärge, annab väike formaalne mudel järelevalveorganitele ka ülevaadatava artefakti ja kaitstava põhjuse kavandit usaldada, seega käsitlege modelleerimisvõimekust teadlikult ehitatava pädevusena, mitte luksusena.

## Sektori vaade

**Idufirma.** Väikese meeskonna ja lühikese rajaga ei saa endale lubada sügavat riket, mille diagnoosimine võtab päevi, seega säilitage vähesed alusharjumused, mis tasuvad kohe ära: küsige, mida iga päring maksab andmete kasvades, ja mõõtke enne jõudlusväite usaldamist päris protsentiil. Ärge ehitage formaalsete meetodite rangust, mida te ei kasuta, kuid veenduge, et vähemalt üks asutaja oskab arutleda keerukuse ja juhuslikkuse üle, sest ennustatav märgigeneraator või juhuslik kogu tabeli skaneering võib teid uputada enne toote ja turu sobivuse leidmist. Kõige turbetundliku jaoks toetuge hästi analüüsitud standardteekidele, mitte ärge leiutage.

**Väikeettevõte.** Kui pole eraldi spetsialisti ja eelarve on kitsas, käsitlege aluseid ostmise ja ehitamise filtrina: eelistage hallatud andmebaase, majutatud autentimist ja standardset krüptograafiat, et rasked osad oleksid inimestel, kes mõistavad arvuteooriat, mida teil pole aega õppida. Seal, kus te koodi kirjutate, on odavaim kaitse üks ülevaataja, kes küsib mahuküsimuse ja kontrollib, et teatatud arvud on protsentiilid, mitte meelitavad keskmised. Kulutage napp alustele pühendatav tähelepanu käputäiele otsustele (indekseerimine, võtmehaldus, võimsus), kus vale otsus on kallis tagasi pöörata.

**Suurettevõte.** Suures mahus ja paljude meeskondade vahel on alused ühine keel, mis hoiab spetsialiseerumise ja tehisintellekti abi turvalisena, seega standardige ootused: keerukuse arutlus, korraliku statistikaga mõõtmine ja algpõhjuse analüüs kirjalike väravatena kavandi- ja koodiülevaatuses. Juhtimine ja audit saavad otsest kasu, sest dokumenteeritud keerukuse kontroll, salvestatud protsentiilipõhine jõudlustest ja süüdistustevaba intsidendijärgne ülevaatus on just see tõendusmaterjal, mida ülevaatajad ja reguleerijad küsivad. Investeerige juhendamisse ja sisekoolitusse, et teadmised elaksid organisatsioonis, mitte vähestes asendamatutes inimestes.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus teevad alustest nii vastavuse kui ka inseneeria vara. Nõudke standardset hästi analüüsitud krüptograafiat ja lükake tagasi mis tahes tarnija kodukootud skeem, modelleerige õigustatuse ja töövoo loogika lõplike olekumasinatena, et järelevalveorganid saaksid reegleid kontrollida, ning teatage süsteemi avalikkusele põhjendades p95 ja p99 latentsused, mitte keskmised. Kuna lepingud ja auditid nõuavad kaitstavat tõenditel põhinevat kirjet, käsitlege mõõtmist, modelleerimist ja algpõhjuse analüüsi tarnetena, mis teevad süsteemi seletatavaks nii kodanikele kui ka ülevaatajatele.

## Näited

**Idufirma.** Kahe asutajaga analüütika idufirma tarnib armatuurlaua, mis tundub nende käputäie pilootkontodega silmapilkne, kuid seiskub, kui esimene päris klient laadib aasta jagu andmeid. Üks asutaja arutleb keerukuse üle ja märkab indeksita päringut, mis teeb igal lehe laadimisel kogu tabeli skaneeringu, muutes millisekundilise otsingu sekunditeks. Õige indeksi lisamine parandab selle ja kiire p95 latentsuse mõõtmine (mitte keskmise, mis peitis aeglast saba) kinnitab võidu tõendiga, mitte aimdusega. Puuduv alus polnud tööriist, vaid harjumus küsida, mida päring maksab andmete kasvades, ja nad lisasid selle küsimuse oma ühendamiseelsesse kontrollnimekirja.

**Suurettevõte.** Jaemüüja kassateenus läbis kõik testid ja demod ning murdus kampaaniapäeval. Algpõhjuse analüüs leidis O(n²) tsükli, mis võrdles iga ostukorvi kaupa iga kataloogi kampaaniaga: nähtamatu kolme kaubaga testkorvidega, saatuslik päris korvide ja suure kampaaniakogumiga tippkoormusel. Keerukuse üle arutlenud vanem insener asendas selle räsitabeli otsinguga (O(n)) ja väike järjekorramudel (peatükk 11.3) seadis turvalised samaaegsuse piirid. Parandus oli üks andmestruktuuri valik; puuduv alus oli harjumus küsida „mida see maksab andmete kasvades?“ Organisatsioon lisas keerukuse arutluse oma kavandiülevaatuse kontrollnimekirja, nii et küsimus esitatakse enne intsidenti, mitte pärast.

**Riigisektor.** Toetuste asutus, mis moderniseeris pärandsüsteemi, kasutas inseneeria ja matemaatika aluseid teadlikult. Analüütikud modelleerisid õigustatuse töövoo lõpliku olekumasinana, mis tegi lubamatud olekuüleminekud esitamatuks ja paljastas äärejuhtumid, mida vana süsteem oli aastaid ebajärjekindlalt käsitlenud. Nad spetsifitseerisid andmed hulgateoreetiliste seoste abil unikaalsuse ja viidete tervikluse tagamiseks ning valisid standardse hästi analüüsitud krüptograafia, mõistes arvuteooriat piisavalt, et võtmed õigesti mõõtu panna ja tarnija kodukootud skeem tagasi lükata. Kui tekkisid jõudlusküsimused, mõõtsid nad korraliku statistikaga ja teatasid p95/p99 latentsused, mitte keskmised, andes järelevalveorganitele kaitstava tõenditel põhineva põhjuse süsteemi vastu võtta.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Alused tasuvad end ära, ennetades kõige kallimat rikete klassi: neid, mis ilmnevad ainult mahus, koormuse all või rünnaku korral, kui süsteem on juba tootmises ja parandus maksab kõige rohkem. Üks välditud katkestus, üks turbeintsident, mida ei juhtunudki, sest keegi mõistis juhuslikkust ja võtme suurusi, või üks mahu ümberkavandamine, mida polnud vaja, sest õige andmestruktuur valiti ette: igaüks neist tasub aastate alusinvesteeringu tagasi. Tulu pole eelarverida. See on korduvate raskesti diagnoositavate katastroofide puudumine ja järjepidevalt mõistlikke otsuseid tegeva meeskonna olemasolu.

**Omamise kogukulu** poolest on alused ebatavaliselt odavad ülal pidada, sest need on teadmised, mitte tööriistad või litsentsid, ja amortiseeruvad aeglaselt. Suur O, tõenäosus ja empiiriline meetod on täna sama tõesed kui aastakümneid tagasi, erinevalt raamistikest, mis vahetuvad paari aasta tagant. Investeering läheb palkamisse, juhendamisse ja õppimisaja kaitsmisse: nooremate paaritamine vanematega, kes arutlevad keerukuse üle valjusti, süüdistustevabad intsidendijärgsed ülevaatused, mis õpetavad algpõhjuse analüüsi, ning mõõtmise ja modelleerimise tegemine kavandiülevaatuse tavaliseks osaks. Tehisintellekti toega ajastul ROI ilmselt kasvab. Genereeritud koodi on kiire toota ja kerge kriitikavabalt vastu võtta, nii et inimese võime mõistlikkust hinnata (kas see on korrektne, kas see skaleerub, kas see on turvaline?) muutub napiks väärtuslikuks oskuseks. Sageli on odavaim viis kvaliteedi tõstmiseks tõsta tööd üle vaatavate inimeste aluste ladusust.

## Antimustrid ja lõksud

- **Ainult raamistiku teadmised:** ladusus tööriistas ilma arusaamata selle all olevast masinast, nii et keegi ei suuda sügavaid rikkeid diagnoosida.
- **Asümptootika eiramine:** testandmetel töötava ja tootmisandmetel variseva koodi tarnimine, sest keerukust ei kaalutud kunagi.
- **Keskmised tõena:** keskmise latentsuse või ühe jõudlustesti käigu teatamine ja kasutajaid tegelikult kahjustava saba märkamata jätmine.
- **Kodukootud krüptograafia:** turbeprimitiivide leiutamine ilma arvuteoreetilise arusaamata, miks need on murtud.
- **Sümptomi parandamine:** kohese vea lappimine ilma algpõhjuse analüüsita, nii et rike naaseb uues maskeeringus.
- **Kaubalasti optimeerimine:** „optimeerimine“ mõõtmata, mis sageli teeb asjad aeglasemaks või muudab teadmata asümptootilist kulu.
- **Kriitikavaba tehisintellekti vastuvõtmine:** usutava genereeritud koodi ühendamine ilma alusteta, millega hinnata, kas see on korrektne, skaleeritav või turvaline.
- **Alused kui „akadeemiline“:** põhialuste tõrjumine „päris“ töö jaoks ebaolulisena ja seejärel nende puudumise eest tootmises maksmine.

## Küpsusmudel

- **Tase 1 (algatamine):** teadmised on ainult raamistiku sügavused; mahu- ja turberikked üllatavad meeskonda; otsused toetuvad intuitsioonile ja staažile; tehisintellekti väljund võetakse vastu kriitikavabalt ja aluslünki märgatakse alles pärast intsidenti.
- **Tase 2 (arendamine):** mõned vanemad insenerid arutlevad keerukuse, mõõtmise ja korrektsuse üle ning siin-seal ilmuvad head harjumused, kuid teadmised on üksikisikutes silodes, meeskondades ebajärjekindlalt rakendatud ja ülevaatuses mittenõutud.
- **Tase 3 (standardimine):** alusarutlus on dokumenteeritud ja oodatud kogu organisatsioonis: keerukuse ja andmestruktuuri kontrollid, korraliku statistikaga mõõtmine ja algpõhjuse analüüs ilmuvad rutiinselt kavandi- ja koodiülevaatuses, kirjalike kontrollnimekirjade toel, ning on iga meeskonna palkamise ja kasvu ootuste osa.
- **Tase 4 (juhtimine):** organisatsioon mõõdab oma aluste tervist lähtetaseme suhtes. Jälgitakse ülevaatuste katvust keerukuse küsimusega, intsidentide osa, mis jälitatakse tabamata jäänud aluseni (indekseerimata päring, nõrk juhuslikkus, piiramatu tsükkel), protsentiilipõhiseid jõudlusteste varasemate väljalasete suhtes ja tehisintellekti toel tehtud koodi defektide läbilipsamise määra, seejärel tehakse jah-või-ei otsused selle tõendi, mitte arvamuse põhjal.
- **Tase 5 (orkestreerimine):** aluseid täiustatakse pidevalt ja need on organisatsioonis lõimitud. Juhendamine, sisekoolitus ja modelleerimine on tavalised; mõõtmis- ja algpõhjuse andmed toidetakse tagasi standarditesse ja koolitusse; aluseid rakendatakse teadlikult tehisintellekti genereeritud töö hindamisel ning meeskond kohaneb, arutledes esimestest põhimõtetest, kui raamistikud ja abstraktsioonid alt veavad.

## Arutelumõtted

1. Millal viimati lekkis teie meeskonnas abstraktsioon ja kas kellelgi olid alusteadmised selle kiireks diagnoosimiseks?
2. Kas teie kavandi- või koodiülevaatus tegelikult küsib „mida see maksab andmete kasvades?“
3. Kuidas hindate, kas tehisintellekti genereeritud kood on korrektne, skaleeritav ja turvaline, ja kes meeskonnas suudab seda?
4. Kus teatate keskmisi, kui protsentiilid ja dispersioon räägiksid tõelise loo?
5. Milline alus on teie meeskonnas nõrgim (keerukus, tõenäosus ja statistika, võrgundus või empiiriline meetod) ja mida see teile maksaks?
6. Kuidas hoiate alusteadmisi, kui spetsialiseerumine süveneb ja tööriistad muutuvad?

## Põhijäreldused

- Alused on raamistike all olev kestev kiht: arvutiteadus (kuidas masinad arvutavad), matemaatika (kuidas täpselt arutleda) ja inseneeria (kuidas mõõta ja modelleerida).
- **Abstraktsioonid lekivad** ning alusteadmised laseb meeskonnal riket diagnoosida, kui see juhtub, tavaliselt mahus, koormuse all või rünnaku korral.
- **Asümptootiline arutlus** on suurima hoovaga igapäevane oskus: küsige, mida iga tsükkel ja päring maksab andmete kasvades.
- **Tõenäosus, statistika ja empiiriline meetod** muudavad arvamuse tõendiks: mõõtke ja teatage jaotused, mitte ainult keskmised.
- **Modelleerige ja arutlege enne ehitamist:** lõplikud olekumasinad, invariandid ja väikesed võimsuse mudelid tabavad vigu odavalt.
- Alused teevad **spetsialiseerumise ja tehisintellekti abi turvaliseks**, andes meeskonnale ühise otsustusvõime mõistlikkuse hindamiseks; neid on odav ülal pidada ja need amortiseeruvad aeglaselt.

## Viited ja lisalugemine

- IEEE Computer Society, *SWEBOK Guide* (v4): arvutuslike, matemaatiliste ja inseneeria aluste teadmusvaldkonnad.
- Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, Clifford Stein, *Introduction to Algorithms* (CLRS): algoritmid, andmestruktuurid ja keerukus.
- Martin Kleppmann, *Designing Data-Intensive Applications*: andmestruktuurid, andmebaasid, hajutamine ja nende kompromissid mahus.
- Andrew S. Tanenbaum, *Modern Operating Systems* ja *Computer Networks*: operatsioonisüsteemide ja võrgunduse alused.
- Kenneth H. Rosen, *Discrete Mathematics and Its Applications*: loogika, hulgad, graafid ja arvuteooria arvutiteadusele.
- Bruce Schneier, *Applied Cryptography* / Ferguson, Schneier, Kohno, *Cryptography Engineering*: arvuteooria ja krüptograafia praktika.
- Andy Oram ja Greg Wilson (toim), *Making Software: What Really Works, and Why We Believe It*: empiiriline meetod tarkvaratehnikas.
- Peter Deutsch ja James Gosling, „The Eight Fallacies of Distributed Computing“: peatükis 3.3 korduvad võrgunduse eeldused.
- Wikipedia: „Big O notation“, „Finite-state machine“, „Five whys“, „Public-key cryptography“.
