# 6.5 Vastutustundlik ja usaldusväärne tehisintellekt

## Ülevaade ja motivatsioon

Vastutustundlik ja usaldusväärne tehisintellekt on praktika, mis ehitab ja käitab tehisintellektisüsteeme, mis on õiglased, läbipaistvad, vastutavad, ohutud ja privaatsust austavad. See tähendab ka võimet näidata seda kõike mõjutatud inimestele ja reguleerijatele. Kui tehisintellekt võtab üle otsused, mis kujundavad inimeste elu (töölevõtt, laenamine, toetuste õigus), ei ole küsimus enam ainult „kas see töötab?“, vaid „kas see on õige ja kas me saame seda põhjendada?“. Süsteem, mis on keskmiselt täpne, võib siiski olla alarühma suhtes ebaõiglane, mõjutatud inimesele seletamatu või väärkasutuse korral ohtlik. Usaldus teenitakse nende mõõtmetega tahtlikult tegelemisega, mitte lootusega, et need ise korda saavad.

Suurte meeskondade jaoks ei saa vastutustundlik tehisintellekt olla ühe inimese töö ega märkeruut lõpus. Põimige see sellesse, kuidas süsteeme kavandate, hindate, juurutate ja valitsete, selge omandi ja eskalatsiooniga. Mastaabis mõjutavad väikesed eelarvamused ja lüngad järelevalves paljusid inimesi. Üks kõrge profiiliga rike võib kahjustada teie mainet ja kutsuda esile regulatsiooni. Valitsemisraamistikud on olemas just seetõttu, et ad hoc head kavatsused ei skaleeru.

Valitsus ja reguleeritud organisatsioonid seisavad silmitsi siduvate kohustustega. Tärkav õigus, näiteks [EL-i tehisintellekti määrus](https://en.wikipedia.org/wiki/Artificial_Intelligence_Act), kehtestab riskiga astmestatud nõudeid. Standardid nagu NIST-i tehisintellekti riskihalduse raamistik ja ISO/IEC 42001 annavad teile struktureeritud viisid nende täitmiseks. Avalik-õiguslikud asutused peavad vältima ebaseaduslikku diskrimineerimist, pakkuma teid automatiseeritud otsuste vaidlustamiseks ja olema läbipaistvad selles, kuidas tehisintellekti avaliku võimu teostamisel kasutatakse. Vastutustundlik tehisintellekt on nendes keskkondades nii eetiline kohustus kui ka õiguslik vajadus.

*Vt ka:* peatükk 6.1 (tehisintellekti strateegia ja valmisolek), peatükk 10.5 (eetika, vastutus ja avalik huvi) ja peatükk 4.5 (privaatsus ja andmekaitse).

## Põhiprintsiibid

- Õiglus on kavandieesmärk, mida mõõta ja hallata, mitte eeldada.
- Tehisintellekti otsustest mõjutatud inimesed väärivad selgitust ja teed nende vaidlustamiseks.
- Vastutus lasub inimestel ja organisatsioonil, mitte iial mudelil.
- Privaatsus ja ohutus tuleb sisse inseneerida, sealhulgas kaitse väärkasutuse ja kuritarvitamise vastu.
- Valitsemine peaks järgima tunnustatud raamistikke, et see oleks kaitstav ja auditeeritav.
- Inimjärelevalve peab olema sisuline, päris volitusega tühistada ja peatada.
- Arvestage tehisintellekti laiemaid kulusid, sealhulgas selle keskkonnajalajälge.

## Soovitused

### Tuvastage ja leevendage eelarvamust ning ebaõiglust

Määratlege, mida õiglus teie kontekstis tähendab. On mitu, mõnikord vastuolulist matemaatilist definitsiooni ja õige sõltub otsusest ja seadusest. Testige mudeleid erineva jõudluse suhtes üle kaitstud ja haavatavate rühmade, kasutades representatiivseid andmeid. Tehke seda enne juurutamist ja jätkake pärast, sest [eelarvamus](https://en.wikipedia.org/wiki/Algorithmic_bias) võib tekkida, kui populatsioonid nihkuvad. Leevendage parema andmestiku, ümberkaalumise, piirangute või süsteemi kasutamise muutmise kaudu ning dokumenteerige kompromissid, mille aktsepteerisite. Kaitstud tunnuse eemaldamine ei eemalda eelarvamust, sest asendustunnused jäävad. Käsitlege õiglust pideva mõõtmise ja haldamise distsipliinina, mitte ühekordse klaarimisena.

### Pakkuge selgitatavust, tõlgendatavust ja läbipaistvust

Sobitage selgituse tase panuste ja publikuga. Tagajärgedega otsuste puhul andke mõjutatud inimestele selge lihtkeelne põhjus, millest nad aru saavad ja mille põhjal tegutseda. Sisemise valitsemise jaoks hoidke piisavalt tehnilist [tõlgendatavust](https://en.wikipedia.org/wiki/Explainable_artificial_intelligence), et süsteemi siluda ja kaitsta. Eelistage olemuslikult tõlgendatavaid mudeleid seal, kus panused on kõrged ja tõlgendatavus saavutatav. Kus keerulised mudelid on vajalikud, kasutage selgitustehnikaid, olles ausad nende piirangute suhtes. Olge läbipaistev selle suhtes, millal tehisintellekti üldse kasutatakse, eriti suhtluses avalikkusega.

### Valitsege tunnustatud raamistikega

Võtke omaks struktureeritud valitsemislähenemine, mitte leiutage oma. **NIST-i tehisintellekti riskihalduse raamistik** korraldab töö tehisintellekti riski valitsemise, kaardistamise, mõõtmise ja haldamise ümber. **EL-i tehisintellekti määrus** klassifitseerib süsteemid riski järgi ja kehtestab vastavalt kohustusi, kõrge riskiga kasutuste puhul rangete nõuetega. **ISO/IEC 42001** määratleb tehisintellekti juhtimissüsteemi, mida saab auditeerida ja sertifitseerida. Kaardistage oma süsteemid nendele raamistikele. Hoidke dokumentatsiooni, näiteks mudeli- ja andmekaarte (standardiseeritud kokkuvõtted mudeli või andmekogumi eesmärgist, jõudlusest ja piirangutest). Käitage riskihindamisi enne juurutamist ja hoidke tehisintellektisüsteemide inventuuri koos nende riskitasemete ja omanikega. Hea valitsemine määrab selged rollid, otsustusõigused ja eskalatsiooniteed.

### Tagage inimjärelevalve, vastutus ja edasikaebus

Hoidke inimene sisuliselt tagajärgedega otsuste üle kontrollis, päris volituse ja teabega, mida on vaja süsteemi tühistamiseks, mitte pitseriga. Määrake selge vastutus: nimetage omanik, kes vastutab iga süsteemi käitumise eest. Andke automatiseeritud otsustest mõjutatud inimestele õigus selgitusele ja toimiv protsess edasikaebuseks inimesele, kes saab tulemust muuta. Logige otsuseid ja nende alust, et saaksite edasikaebusi ja auditeid õiglaselt ja kiiresti käsitleda.

### Kaitske privaatsust, ohutust ja väärkasutuse vastu

Minimeerige isikuandmeid, mida kogute ja kasutate, looge õiguslik alus ning rakendage kaasatud tundlikkusele sobivaid privaatsustehnikaid. [Punase meeskonna](https://en.wikipedia.org/wiki/Red_team) harjutused süsteemidele enne ja pärast juurutamist, et leida viise, kuidas neid saab manipuleerida, kaitsest läbi murda või väärkasutada kahju tekitamiseks, ning parandage leitu. Ehitage kaitsemeetmed kahjuliku sisu genereerimise, tundlike andmete lekkimise või kuritarvituse võimaldamise vastu. Planeerige intsidente: jälgimine, reageerimine ja avalikustamine. Kaaluge [kahesugust kasutust](https://en.wikipedia.org/wiki/Dual-use_technology) (sama võimekus teenib nii kasulikke kui kahjulikke eesmärke) ja allavoolu väärkasutust, mitte ainult ettenähtud kasutust.

### Arvestage keskkonnakulu

Suurte mudelite treenimine ja teenindamine tarbivad märkimisväärselt energiat ja vett. Mõõtke ja raporteerige suuremate tehisintellekti töökoormuste jalajälge. Eelistage tõhusaid mudeleid ja riistvara, kus need vajaduse täidavad. Sobitage mudelite suurus ülesandega, mitte vaikimisi suurima valimisega, ja arvestage keskkonnakulu arhitektuuri- ja hankeotsustes.

## Kompromissid: plussid ja miinused

| Pinge | Üks külg | Teine külg |
|---|---|---|
| Täpsus vs õiglus | Kõrgeim keskmine täpsus | Õiglased tulemused üle rühmade |
| Jõudlus vs tõlgendatavus | Keerulised võimsad mudelid | Selgitatavad kaitstavad mudelid |
| Automatiseerimine vs järelevalve | Tõhusus ja mastaap | Inimkontroll ja vastutus |
| Andmete kasulikkus vs privaatsus | Rikkamad mudelid rohkematest andmetest | Andmete minimeerimine ja kaitse |
| Võimekus vs ohutus | Lai avatud funktsionaalsus | Piiratud kaitstud käitumine |
| Kiirus vs valitsemine | Kiire juurutamine | Põhjalik ülevaatus ja dokumentatsioon |

Tasuta lõunat on harva. Õigluse parandamine võib maksta osa täpsusest. Tõlgendatavus võib maksta osa jõudlusest. Valitsemine maksab aega. Vastutustundlik tee on teha need kompromissid teadlikult, dokumenteerida need ja valida mõjutatud inimeste ja kaitstavuse kasuks, kui panused on kõrged. Valitsemise raamistamine innovatsiooni pidurina on vale dihhotoomia. Haldamata tehisintellekti risk on ise oht jätkuvale innovatsioonile.

## Küsimused meeskonnaga arutamiseks

1. **Milliseid meie juurutatud tehisintellektisüsteeme klassifitseeriks EL-i tehisintellekti määrus kõrge riskiga ja kas täidame neid kohustusi täna?** Riskiga astmestatud õigus on nüüd siduv, mitte hüpoteetiline, ja süsteem, mis otsustab töölevõtu, laenamise või toetuste õiguse üle, võib kanda rangeid nõudeid, mida te juba rikute. Suure organisatsiooni jaoks sunnib see küsimus ausat inventuuri, mitte mugavat eeldust, et valitsemine on „korras“. Tooge oma tehisintellektisüsteemide nimekiri nende riskitasemete ja omanikega, kaardistatuna EL-i tehisintellekti määruse, NIST-i tehisintellekti riskihalduse raamistiku ja ISO/IEC 42001 vastu, kus asjakohane. Signaal, mida jälgida, on iga tagajärgedega süsteem ilma riskiklassifikatsiooni, mõjuhinnangu ja mudeli- või andmekaardita. Avaliku võimu teostavate avalik-õiguslike asutuste jaoks ei ole puuduvad kohustused mahajäämus, vaid õiguslik kokkupuude ning vastus peaks käivitama hindamised ja dokumentatsiooni, mida need süsteemid nõuavad.

2. **Kui üks meie mudelitest kellegi tagasi lükkab, kas see inimene saab lihtkeelse põhjuse ja jõuab inimeseni, kes saab tulemuse tegelikult tühistada?** Õigus selgitusele ja toimiv edasikaebus on see, mis eraldab vastutustundliku tehisintellekti mustast kastist, mis kahjustab inimesi ilma abita. Keskmiselt mõõdetud õiglus võib siiski üksikisikule läbi kukkuda ja pärast juurutamist valitud tõlgendatavus on tavaliselt teater. Tooge konkreetne juurutatud otsus ja jälgige seda: põhjus, mille mõjutatud inimene saab, edasikaebuskanal ning kas inimesel teisel pool on päris volitus ja logitud alus tühistamiseks. Valitsuse ja reguleeritud keskkondades on edasikaebuse tee sageli õiguslik nõue, mitte viisakus. Kui põhjus on arusaamatu või edasikaebus viib pitserini, on see lünk, mis tuleb parandada enne järgmist väljalaset.

3. **Kes on üks nimetatud isik, kes vastutab, kui mudel kahju tekitab, ja kas tal on päris volitus see peatada?** Vastutus lasub inimestel ja organisatsioonil, mitte iial mudelil, kuid see põhimõte on tühi, kuni iga süsteemi külge on kinnitatud nimi ja see isik saab tegelikult pistiku välja tõmmata. Suure meeskonna jaoks tähendab hajus omand, et kui ilmneb õigluse rike või kaitsest läbimurre, eeldab igaüks, et keegi teine jälgib. Tooge oma omandikaart, eskalatsiooniteed ja tõendid, et järelevalve on sisuline: kas nimetatud omanik saab teabe ja võimu süsteemi tühistada või peatada, või ainult noogutada? Arutage, kuidas punase meeskonnaga harjutate väärkasutust ja kuritarvitamist, mida te pole veel ette kujutanud, sest ainult ettenähtud kasutuse testimine jätab märkamata rikked, mis jõuavad pealkirjadesse. Vastus ei tohiks jätta ühtegi tagajärgedega süsteemi ilma vastutava omanikuta, kes saab selle peatada.

4. **Millise õigluse definitsiooni valisime iga tagajärgedega mudeli jaoks, kes selle kinnitas ja kas meie alarühmamõõdikud tootmises tegelikult peavad?** Õiglusel on mitu matemaatilist definitsiooni, mis on omavahel vastuolus, nii et mudel, mis rahuldab võrdseid valepositiivseid määrasid, võib rikkuda võrdseid tulemusi, ja definitsiooni valimine on väärtushinnang, mida ei tohiks jätta sellele, kes treeningutsükli kirjutas. Suure meeskonna jaoks peidab läbimõtlemata vaikeväärtus valiku koodi sisse ja paneb iga allavoolu rühma pärima otsuse, mida keegi ei arutanud. Tooge õigluse mõõdik, mille optimeerisite, kaitstud ja haavatavad rühmad, mille üle testisite, representatiivsed andmed, mida kasutasite, ja triiv, mida olete pärast käivitamist näinud, sest kaitstud tunnuse eemaldamine jätab asendustunnused, mis hoiavad eelarvamuse elus. Ettevõtte ja valitsuse keskkondades nimetage isik, kellel on volitus õigluse kompromiss vastu võtta, ja salvestage see, sest reguleerija või ombudsman küsib, kes otsustas, et see õigluse definitsioon oli õige inimestele, kellelt keelati laen, toetus või töö. Kui pärast juurutamist ei jälgita ühtegi alarühmamõõdikut, käsitlege mudelit mõõtmata, mitte õiglasena.

5. **Kui vähe isikuandmeid saab iga süsteem kasutada ja kas oleme seda punase meeskonnaga harjutanud väärkasutuse ja kahese kasutuse suhtes, millele me pigem ei mõtleks?** Privaatsus ja ohutus tuleb sisse inseneerida ning odavaim viis nii rikkeriski kui ka kuritarvituse pinna vähendamiseks on koguda ja säilitada vähem andmeid, ometi koguvad meeskonnad rutiinselt sisendeid „igaks juhuks, kui need hiljem aitavad“. Suure organisatsiooni jaoks on iga lisaväli õigusliku aluse küsimus, säilitamiskohustus ja suurem auhind ründajale või kaitsest läbimurdele. Tooge iga süsteemi andmeinventuur ja õiguslik alus, punase meeskonna harjutuse tulemused manipuleerimise, lekke ja kahjuliku genereerimise kohta ning aus nimekiri kahese kasutuse võimekustest, kus sama funktsioon, mis aitab seaduslikku kasutajat, aitab ka kedagi, kes tegutseb pahauskselt. Reguleeritud ja avalikes kontekstides siduge see oma intsidendiplaaniga: jälgimine, reageerimine ja avalikustamine, sest avalik asutus, mis lekitab tundlikke andmeid või tarnib kaitsest läbimurretavat süsteemi, seisab silmitsi seadusjärgsete kohustustega, mitte lihtsalt piinlikkusega. Kui punase meeskonna harjutus kunagi kasutas ainult ettenähtud teed, olete testinud demo, mitte süsteemi.

6. **Kas mõõdame ja omame oma suuremate tehisintellekti töökoormuste keskkonnajalajälge või on „kasuta suurimat mudelit“ hinnastamata vaikeväärtus?** Suurte mudelite treenimine ja teenindamine tarbivad päris energiat ja vett ning vaikimisi suurima mudeli kasutamine ülesannete jaoks, mida väiksem käsitleks, muudab inseneeria otsetee korduvaks kuluks, mida organisatsioon iial armatuurlaual ei näe. Suure meeskonna jaoks, kes käitab palju töökoormusi, liituvad väikesed kutse kohta ebatõhusused jalajäljeks, millest saab hanke- ja aruandluskohustus, kui avalikustamisootused karmistuvad. Tooge oma kõige raskemate töökoormuste mõõdetud jalajälg, mudelisuuruste võrdlus täpsusega, mida ülesanne tegelikult vajab, ning riistvara ja teenindamise valikud, mida võiksite õigesti mõõtu sobitada. Ettevõtte ja valitsuse keskkondades siduge see jätkusuutlikkuse kohustuste ja hankekriteeriumidega, sest avalik-õiguslikud asutused peavad üha enam raporteerima keskkonnamõju ja põhjendama kulutusi ning mõõtmata jalajälg on arv, mida teilt ühel päeval küsitakse ja mida te esitada ei saa. Otsustage, kas keskkonnakulu on mudeli valiku ametlik sisend, või tunnistage, et täna see ei ole.

## Sektori vaade

**Idufirma.** Te ei saa mehitada valitsemisnõukogu, seega tehke kerge versioon, mis siiski loeb. Valige tõlgendatavad mudelid seal, kus otsus on tagajärgedega, kirjutage ühelehekülje mudelikaart, testige erinevate tulemuste suhtes rühmades, mida mõõta saate, ja logige otsuseid, et saaksite õiglust kasvades uuesti üle vaadata. Andke igale kahjulikule otsusele lihtne põhjus ja tee inimeseni. Selle vahelejätmine ei ole kiirus, see on kohustus, mida te endale lubada ei saa, kui üks ebaõiglane otsus jõuab ajakirjandusse või reguleerijani.

**Väikeettevõte.** Ilma pühendatud spetsialistita käsitlege vastutustundlikku tehisintellekti ostuküsimusena: eelistage tarnijaid, kes dokumenteerivad õigluse testimist, avalikustavad mudeli- ja andmekaarte ning lasevad teil klientidele avalikustada, kui tehisintellekti kasutatakse. Teadke, milliseid isikuandmeid teie tööriistad koguvad ja kas teil on õiguslik alus neid kasutada. Kus vale automatiseeritud vastus võib klienti kahjustada, hoidke inimene tsüklis, mitte usaldage tööriista, mida te kontrollida ega selgitada ei saa.

**Suurettevõte.** Ülesanne on valitsemine mastaabis üle paljude meeskondade: kaardistage iga süsteem NIST-i tehisintellekti riskihalduse raamistiku, EL-i tehisintellekti määruse ja ISO/IEC 42001 vastu, hoidke inventuuri riskitasemete ja nimetatud omanikega ning nõudke õigluse, ohutuse ja privaatsuse testimist enne ja pärast käivitamist. Standardiseerige mudeli- ja andmekaardid, punase meeskonna harjutused ja edasikaebuse protsessid, et rühmad lõpetaksid nende uuesti leiutamise. Eelarvestage valitsemise, järelevalve ja tõlgendatavuse kulud selgesõnaliselt ning käsitlege haldamata tehisintellekti riski ohuna tegutsemisloale.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad iga valiku. Avaldage lihtkeelne läbipaistvusteade, viige enne juurutamist läbi mõjuhinnang ja hoidke sisuline inimotsustus iga kodanikku mõjutava tegevuse puhul, toimiva edasikaebuse teega. Nõudke, et tarnijad avalikustaksid mudeli piirangud ja annaksid andmete teisaldatavuse, vältige ebaseaduslikku diskrimineerimist, nimetage iga süsteemi eest vastutav ametnik ja raporteerige suuremate töökoormuste keskkonnajalajälge.

## Näited

**Idufirma.** Väike laenuidufirma, mis ehitas varast krediidiskoorimise funktsiooni, ei saanud mehitada valitsemisnõukogu, seega tegi see kerge versiooni, mis siiski loeb. Kaks asutajat kinnitasid mudeli koos, testisid seda erinevate tulemuste suhtes rühmades, mida nad mõõta said, ja kirjutasid lühikese ühelehekülje mudelikaardi, mis kattis selle andmeid, piiranguid ja teadaolevaid riske. Nad valisid lihtsama, tõlgendatavama mudeli, et saaksid anda igale tagasilükatud taotlejale lihtsa põhjuse ja tee inimülevaatuseni, ning logisid otsuseid, et saaksid õiglust kasvades uuesti üle vaadata.

**Suurettevõte.** Pank, mis juurutas krediidimudelit, lõi tehisintellekti valitsemisnõukogu, kaardistas mudeli kõrge riskiga kategooriasse ja nõudis õigluse testimist demograafiliste rühmade üle enne ja pärast käivitamist. See dokumenteeris mudeli mudelikaardis. See andis tagasilükatud taotlejatele lihtkeelse põhjuse ja edasikaebuse inimmerkantiilide poole ning harjutas süsteemi punase meeskonnaga manipuleerimise vastu. See valis veidi vähem täpse, kuid tõlgendatavama mudeli, sest pidi iga otsust reguleerijatele selgitama ja kaitsma.

**Riigisektor.** Avalik asutus, mis kasutas tehisintellekti inspektsiooniressursside jaotamise abistamiseks, joondas oma programmi NIST-i tehisintellekti riskihalduse raamistikuga ja kohaldatava tehisintellekti õiguse asjakohaste sätetega. See avaldas läbipaistvusteate, mis kirjeldas süsteemi toimimist ja selle kaitsemeetmeid. See viis enne juurutamist läbi mõjuhinnangu, hoidis sisulise inimotsustuse iga kodanikku mõjutava tegevuse puhul ja pakkus edasikaebuse protsessi. Õiglust jälgiti pidevalt, töökoormuse keskkonnakulu raporteeriti ja vastutav ametnik nimetati süsteemi eest vastutavaks.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Vastutustundlik tehisintellekt kaitseb väärtust sama palju kui loob. ROI on suuresti vältitud kulu: vähem diskrimineerimisnõudeid, regulatiivseid trahve ja mainekatastroofe; sujuvamad auditid; ja suurem kasutajate ja avalikkuse usaldus, mis juhib omaksvõttu. Usaldusväärsed süsteemid on ka vastupidavamad, sest distsipliin, mis toodab õiglust ja ohutust, toodab ka paremat inseneeriat.

Omamise kogukulu sisaldab valitsemispersonali, õigluse ja ohutuse testimist, dokumentatsiooni, punase meeskonna harjutusi, järelevalveprotsesse ja jõudlust, mis mõnikord vahetatakse tõlgendatavuse või õigluse vastu. Kaaluge seda mitteinvesteerimise kulu vastu: õiguslik vastutus, sunnitud sulgemised, kaotatud avalik usaldus ja valitsemise tagantjärele paigaldamise palju kõrgem kulu pärast ebaõnnestumist. Reguleeritud kontekstides on vastutustundliku tehisintellekti investeering üha enam vaieldamatu. Esitage juhtkonnale juhtum, raamistades seda riskihalduse ja tegutsemisloana: eeltingimus tehisintellekti mastaabis juurutamiseks üldse.

## Antimustrid ja lõksud

- **Õiglus väljajätmise kaudu.** Eeldus, et mudel on õiglane, sest see ignoreerib kaitstud tunnuseid.
- **Selgitatavuse teater.** Selgituste tootmine, mis ei peegelda tegelikult, kuidas otsuseid tehakse.
- **Pitserjärelevalve.** Nominaalne inimülevaatus ilma päris volituse või teabeta tühistamiseks.
- **Valitsemine järelmõttena.** Dokumentatsiooni ja ülevaatuse külge keeramine pärast kavandamist ja juurutamist.
- **Edasikaebuse teed pole.** Mõjutatud inimeste jätmine ilma viisita automatiseeritud otsust vaidlustada.
- **Väärkasutuse eiramine.** Ainult ettenähtud kasutuse testimine ja kaitsest läbimurrete ning kuritarvituse märkamata jätmine.
- **Jalajälje pimedus.** Vaikimisi suurima mudeli kasutamine ilma keskkonnakulu arvestamata.

## Küpsusmudel

1. **Algatamine.** Õigluse testimist, selgitusi ega valitsemist pole; vastutus on määratlemata; eelarvamus, väärkasutus ja privaatsusprobleemid ilmnevad alles pärast kahju ning tehisintellektisüsteemide või nende riskide inventuuri pole.
2. **Arendamine.** Mõni eelarvamuse testimine, mudelikaardid ja punase meeskonna harjutused toimuvad üksikutel süsteemidel, kuid praktika on meeskondade vahel ebajärjekindel; järelevalve on ad hoc; raamistikud nagu NIST-i tehisintellekti riskihalduse raamistik ja EL-i tehisintellekti määrus on teada, kuid ainult osaliselt omaks võetud.
3. **Standardimine.** Valitsemine on dokumenteeritud ja jõustatud organisatsiooni ulatuses: süsteemid on kaardistatud tunnustatud raamistikele ja ISO/IEC 42001-le, igaühel on riskitase ja nimetatud omanik ning õigluse, ohutuse ja privaatsuse testimine, mudeli- ja andmekaardid, edasikaebuse teed ja punase meeskonna harjutused kõrge riskiga süsteemidele on nõutud, mitte valikulised.
4. **Juhtimine.** Programmi mõõdetakse ja kontrollitakse andmetega: alarühmade õigluse mõõdikuid, ohutuse ja kaitsest läbimurde leide, edasikaebuste mahtu ja tühistamismäärasid, järelevalve tühistamise määrasid ja töökoormuse jalajälge jälgitakse lähtetasemete ja lävede vastu; triiv ja erinevad tulemused käivitavad määratletud tegevuse; jätka-või-peata otsused toetuvad tõenditele, mitte kinnitustele.
5. **Orkestreerimine.** Vastutustundlik tehisintellekt on pidevalt täiustatud ja lõimitud üle organisatsiooni: õigluse, ohutuse ja väärkasutuse jälgimine jookseb tootmises, valitsemine on tarnesse ehitatud, keskkonnakulu on mudeli valiku ametlik sisend ning organisatsioon kohandab oma kontrolle, kui õigus, risk ja võimekus nihkuvad, vastutusega, mida omab igaüks, mitte üks meeskond.

## Arutelumõtted

- Milline õigluse definitsioon kehtib antud otsuse puhul ja kes otsustab?
- Kui palju täpsust või jõudlust on vastuvõetav õigluse või tõlgendatavuse vastu vahetada?
- Mis teeb inimjärelevalve sisuliseks, mitte pitseriks?
- Kuidas peaks automatiseeritud otsuste edasikaebusi kavandama, et need oleksid õiglased ja õigeaegsed?
- Kuidas harjutada punase meeskonnaga väärkasutust, mida te pole veel ette kujutanud?
- Kas keskkonnakulu peaks mõjutama mudeli valikut ja kuidas te seda kaaluksite?

## Põhijäreldused

- Usaldusväärne tehisintellekt on õiglane, selgitatav, vastutav, ohutu ja privaatsust austav, kavandi järgi.
- Õiglus ja ohutus on pideva mõõtmise ja haldamise distsipliinid, mitte ühekordsed kontrollid.
- Joondage valitsemine NIST-i tehisintellekti riskihalduse raamistiku, EL-i tehisintellekti määruse ja ISO/IEC 42001-ga, et olla kaitstav ja auditeeritav.
- Hoidke sisuline inimjärelevalve, selge vastutus ja päris õigus edasi kaevata.
- Inseneerige privaatsust ja väärkasutuse vastu ning arvestage keskkonnakulu.

## Viited ja lisalugemine

- National Institute of Standards and Technology, *AI Risk Management Framework (AI RMF 1.0)*.
- European Union, *Artificial Intelligence Act (Regulation on Artificial Intelligence)*.
- ISO/IEC 42001, *Information technology, Artificial intelligence, Management system*.
- Solon Barocas, Moritz Hardt ja Arvind Narayanan, *Fairness and Machine Learning: Limitations and Opportunities*.
- Christoph Molnar, *Interpretable Machine Learning*.
- Cathy O'Neil, *Weapons of Maths Destruction*.
- Emma Strubell, Ananya Ganesh ja Andrew McCallum, *Energy and Policy Considerations for Deep Learning in NLP*.
