# 1.7 Insenerstandardid ja erandid

## Ülevaade ja motivatsioon

**Insenerstandard** on dokumenteeritud ja kokkulepitud reegel selle kohta, kuidas tööd tehakse. Näiteks „kõik teenused peavad pakkuma tervisekontrolli otspunkti“ või „kõik avalikud veebilehed peavad vastama **[WCAG](https://en.wikipedia.org/wiki/Web_Content_Accessibility_Guidelines) (Web Content Accessibility Guidelines) 2.2 tasemele AA**“. Standard pole soovitus ega pelk tava. See on kohustus, mille organisatsioon endale võtab, ideaalis selline, mida saab kontrollida. See peatükk käsitleb standardite täielikku elutsüklit, seda, kuidas suur organisatsioon **koostab, avaldab, võtab kasutusele, jõustab ja arendab** neid, ning, mis sama oluline, kuidas ta käsitleb juhtumeid, mis õigustatult nende alt välja jäävad, juhitud **erandiprotsessi** (ka **vabastusprotsess**) kaudu: dokumenteeritud ja tähtajaline luba standardist nimetatud põhjusel kõrvale kalduda.

Motivatsioon on selles, et suures mahus lakkavad mitteametlikud normid töötamast. Kui viis inseneri jagavad ühte ruumi, levib „nii me siin teeme“ vestluse ja osmoosi teel. Kui viis tuhat inseneri on jaotunud kümnete meeskondade, kolme ajavööndi ja kümne aasta kaadrivoolavuse vahel, killustub see vaikimisi teadmine sadadeks kokkusobimatuteks kohalikeks harjumusteks. Standardite abil kirjutate vaevaga saadud õppetunnid üks kord üles, nii et iga meeskond pärib need, selle asemel et õppida igaüht uuesti läbi omaenda katkestuse. Need vähendavad [kognitiivset koormust](https://en.wikipedia.org/wiki/Cognitive_load), muudavad [koodiülevaatused](https://en.wikipedia.org/wiki/Code_review) sisu, mitte stiili aruteluks, lasevad inimestel meeskondade vahel liikuda ning annavad audiitoritele ja reguleerijatele midagi konkreetset hinnata.

Kuid standarditel on oma läbikukkumisviis: jäikus. Standard, mis erandeid ei luba, blokeerib varem või hiljem õigustatud töö: uuringuprototüübi, tarnija piirangu, tõeliselt uudse juhtumi, mida autorid ei osanud ette kujutada. Meeskonnad kas seiskuvad või, mis veel halvem, hakkavad standardit vaikselt eirama, mis õõnestab *iga* standardi usaldusväärsust. Ravim on vana ütlus „erand kinnitab reeglit“. Nähtav ja põhimõtteline erandiprotsess hoiab standardid nii usaldusväärsed kui ka inimlikud. See peatükk toetub otsustamisele ja valitsemisele (peatükk 1.5) ning otsuste kirjetele (peatükk 1.6) ja toidab otse kodeerimisstandardeid ja stiili (peatükk 2.1), kontrollnimekirju (peatükk 12.2) ja malle (peatükk 12.3).

## Põhiprintsiibid

- **Standard nimetab tulemuse ja annab põhjuse.** Reegel pluss põhjendus; ilma *miks*-ita ei oska inimesed hinnata, millal see tegelikult kehtib.
- **Kui seda ei saa kontrollida, pole see veel standard.** Eelistage kontrollitavaid väiteid püüdlustele.
- **Standardid on elavad dokumendid.** Need on versioonitud, omanikuga, dateeritud ja muudetavad, mitte kivisse raiutud ja hüljatud.
- **Automatiseerige jõustamine, kus saate; jätke inimülevaatus otsustust nõudvaks.** Masinad kontrollivad mehaanilist, inimesed tähenduslikku.
- **Kõrvalekalded on ootuspärased, mitte häbiväärsed, kuid peavad olema nähtavad.** Aus vabastus lööb alati vaikset mittevastavust.
- **Andke igale erandile tähtaeg.** Püsiv erand on standardi defekt; tooge see välja ja parandage standard.
- **Sõnad ja näited žargooni ja käskude asemel.** Inimesed järgivad standardeid, mida nad mõistavad ja saavad eeskujuks võtta.

## Soovitused

### Kirjutage selged, kontrollitavad ja põhjendatud standardid

Hea standard on lühike, iseseisev, ennustatava kujuga dokument, nii et lugejad teavad, kust otsida. Võtke kasutusele üks **standardi mall** (peatükk 12.3) ja kasutage seda kõikjal. Hädavajalikud osad on:

- **Pealkiri ja tunnus:** püsiv nimi ja viitenumber tsiteerimiseks.
- **Staatus:** mustand, kehtiv, asendatud või kasutusest võetud, koos kuupäevaga.
- **Reegel:** sõnastatud tulemusena, selgelt ja ühemõtteliselt („peab“, „peaks“, „võib“, kasutatud teadlikult, **RFC 2119** nõuete võtmesõnade tavade järgi).
- **Põhjendus:** *miks* see reegel olemas on; millist kulu või riski see ennetab.
- **Näited:** üks vastav ja üks mittevastav näide; konkreetne lööb abstraktset.
- **Kuidas kontrollitakse:** automaattest, linteri reegel või ülevaatuse samm, mis seda kinnitab.
- **Omanik ja ülevaatuse kuupäev:** kes seda hooldab ja millal järgmine kord üle vaadatakse.

Põhjenduse ja „kuidas kontrollitakse“ väljad eraldavad päris standardi soovist. Kui te ei oska öelda, miks reegel olemas on, küsige, kas see peaks olema. Kui te ei oska öelda, kuidas vastavust kontrollitakse, rakendatakse reeglit ebajärjekindlalt ja seda hakatakse vihkama.

### Siduge iga standard hea tava kontrollnimekirjaga

Standard määratleb sihtkoha. **Hea tava kontrollnimekiri**, lühike järjestatud loetelu konkreetsetest sammudest või kinnitatavatest punktidest, aitab inimestel sinna jõuda ja lubab neil enne ülevaatust ennast kontrollida. Avaliku sektori inseneri käsiraamatud kasutavad seda mustrit laialdaselt. **[NHS Wales](https://en.wikipedia.org/wiki/NHS_Wales)** ja **Digital Health and Care Wales (DHCW)** avaldavad insenerstandardeid koos praktiliste kontrollnimekirjadega ning **[Ühendkuningriigi valitsuse digiteenus](https://en.wikipedia.org/wiki/Government_Digital_Service) (GDS)** seob oma teenusestandardi (Service Standard) ja tehnoloogia tegevusjuhise teenusekäsiraamatu praktiliste juhistega. Kontrollnimekiri teeb standardi kasutatavaks: „Kas olete lisanud ligipääsetavuse auditi? Kas olete testinud ekraanilugejaga? Kas olete katnud ainult klaviatuuriga navigeerimise?“ Kontrollnimekirja mustri leiate täielikult peatükist 12.2.

### Avaldage standardid seal, kus inimesed juba töötavad, ja hoidke need leitavad

Hoidke standardeid **[versioonihalduses](https://en.wikipedia.org/wiki/Version_control)** (lähtekoodihoidlas) Markdownina, renderdatuna otsitavale siseveebile, et saada ajalugu, ülevaatus tõmbetaotluste kaudu ja võrdlused tasuta, sama argument nagu otsuste kirjete puhul (peatükk 1.6). Üks kataloog, üks mall, üks otsingukast. Esiletoomine loeb sama palju kui hoidmine. Linkige asjakohane standard tõmbetaotluse mallist, linteri veateatest ja teenuse karkassist, et õige reegel ilmuks töö hetkel, mitte ei seisaks kaustas, mida keegi ei külasta.

### Jõustage esmalt automatiseerimisega, seejärel inimülevaatusega

Standardit saab jõustada kahel viisil ja küpsed organisatsioonid kasutavad teadlikult mõlemat:

- **Automaatne jõustamine:** [linterid](https://en.wikipedia.org/wiki/Lint_(software)), vormindajad, [staatiline analüüs](https://en.wikipedia.org/wiki/Static_program_analysis), poliitika koodina (näiteks **Open Policy Agent (OPA)**), **[pideva integratsiooni](https://en.wikipedia.org/wiki/Continuous_integration) (CI)** väravad ja **arhitektuuri sobivusfunktsioonid** (automaattestid, mis kinnitavad, et kavandi omadus kehtib endiselt). Automatiseerimine on järjepidev, väsimatu, kohene ja vaieldamatu, mistõttu sobib see ideaalselt standardite mehaanilisele enamusele (vormindus, nimetamine, sõltuvusreeglid, kohustuslikud metaandmed).
- **Inimülevaatus:** koodiülevaatus, arhitektuurinõukogud ja turbeülevaatus, mis on reserveeritud sellele, mida masinad hinnata ei suuda: kas abstraktsioon on mõistlik, kas kompromiss on tark, kas standardi *kavatsus* on täidetud isegi siis, kui selle sõnastus on kohmakas.

Rusikareegel: **automatiseerige kontrollitav ja kulutage napp inimtähelepanu otsustustele.** Iga standard, mille saate ülevaatusest CI-sse viia, vabastab ülevaatajad mõtlema seda, mida suudavad mõelda ainult nemad.

### Juhtige kõrvalekaldeid dokumenteeritud erandi- ehk vabastusprotsessiga

Ükski standard ei sobi igaks juhuks, seega kavandage tagavaraväljapääs teadlikult. Hea erandiprotsess täpsustab:

- **Kes võib vabastuse anda:** nimetatud vastutav instants, proportsionaalne riskiga (tehniline juht väikese panusega stiilikõrvalekalde puhul; arhitektuuri- või turbenõukogu turvameetmest vabastamisel). See seostub otse peatüki 1.5 valitsemismudeliga.
- **Mida tuleb kirjendada:** standard, millest kõrvale kaldutakse, konkreetne põhjus, ulatus, kompenseerivad meetmed või leevendused ja aktsepteeritud risk. Talletage see otsuse kirjena (peatükk 1.6), et põhjendus säiliks.
- **Kohustuslik aegumine:** iga vabastus on **tähtajaline**, selge lõppkuupäevaga. See on kõige olulisem reegel: see hoiab ära, et ajutine erand muutuks vaikselt püsivaks poliitikaks.
- **Perioodiline ülevaatus:** omanik vaatab avatud vabastused regulaarselt üle ja kas uuendab neid värske põhjendusega, sulgeb need, kui töö vastab, või, kui sama erand kordub, käsitleb seda tõendina, et *standard ise* on vale, ja muudab seda.

See viimane punkt on ütluse „erand kinnitab reeglit“ süda. Püsiv vabastuste voog ühe standardi vastu pole distsipliini läbikukkumine. Need on andmed. Need ütlevad, et standard on valesti kalibreeritud, ja lahenduseks on standardit edasi arendada, mitte erandeid jagada.

### Käsitlege standardeid elavate dokumentidena selge omandiga

Andke igale standardile **omanik** (roll, mitte lihtsalt isik), kes vastutab selle ajakohasena hoidmise eest, ja **ülevaatusrütm** (vähemalt kord aastas). Pakkuge kerget teed, mille kaudu igaüks saab tõmbetaotluse või **[RFC](https://en.wikipedia.org/wiki/Request_for_Comments)** (kommentaaride küsimine), enne kasutuselevõttu tagasisideks ringlusse saadetava kirjaliku ettepaneku abil muudatust pakkuda. Versioonige standardeid, võtke need selgelt kasutusest ja teatage muudatustest. Standardite kataloog, mida kunagi ei muudeta, mädaneb folklooriks, mida inimesed tsiteerivad valikuliselt ja usaldavad vähe.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused |
|---|---|---|
| **Palju üksikasjalikke standardeid** | Järjepidevus, lihtne sisseelamine, auditivalmidus | Jäikus; hoolduskoorem; võib praktikast ette joosta |
| **Vähe üldisi standardeid** | Paindlik; vähe hooldust | Ebajärjepidevus; rohkem uuesti vaidlemist meeskonniti |
| **Automaatne jõustamine** | Järjepidev, kohene, väsimatu, skaleeruv | Alginvesteering; valepositiivid; pime kavatsusele |
| **Inimülevaatusega jõustamine** | Hindab kavatsust ja nüansse | Aeglane, ebajärjepidev, suures mahus pudelikael |
| **Range, erandeid pole** | Lihtne sõnum; pole midagi manipuleerida | Blokeerib õigustatud töö; viib vaikse mittevastavuseni |
| **Juhitud erandiprotsess** | Hoiab standardid usaldusväärsed ja inimlikud | Nõuab valitsemist, kirjeid ja järeltegevust |

Põhiline pinge on **järjepidevus paindlikkuse vastu**. Standard on olemas, et eemaldada varieeruvus; erandiprotsess on olemas, et lubada tõeliselt põhjendatud varieeruvus. Kui kalduda liiga jäikuse poole, hiilivad inimesed standarditest mööda. Kui liiga lõtvuse poole, ei tähenda standardid midagi. Erandiprotsess on rõhuventiil, mis laseb hoida kindlat joont *ja* jääda tegelikkuse suhtes ausaks.

## Küsimused meeskonnaga arutamiseks

1. **Mitu standardit on teie mahus õige arv ja kas teie omad triivivad jäikuse või ebajärjepidevuse poole?** Kataloog ise on kompromiss: paljud üksikasjalikud standardid ostavad järjepidevuse, lihtsa sisseelamise ja auditivalmiduse jäikuse ja hoolduskoorma hinnaga, vähesed üldised standardid püsivad paindlikud, kuid lasevad igal meeskonnal samu küsimusi uuesti vaielda. Suurettevõtte või riigiasutuse jaoks sõltub õige suurus sellest, kui palju varieeruvust te tegelikult taluda suudate võrreldes sellega, kui palju audiitorid ja sisseelamine vajavad fikseerimist. Tooge tõendid: mitu kehtivat standardit teil on, mitu vaadati viimasel aastal üle ja kui sageli meeskonnad vaidlevad uuesti asju, mille standard oleks võinud lahendada. Praktikast ette jooksev kataloog muutub folklooriks ja liiga õhuke kataloog lükkab kulu igale meeskonnale. Otsustage teadlikult, mis väärib standardit, ja kärpige need, mis enam oma koha eest ei maksa.

2. **Kus läbib standardi täht automaatselt, samal ajal kui selle kavatsust vaikselt rikutakse, ja kuidas te seda tabate?** Automatiseerimine on järjepidev, väsimatu ja kavatsusele pime, mis tähendab, et linter või poliitikakontroll võib minna roheliseks, kuigi päris eesmärk (mõistlik abstraktsioon, tark kompromiss, tõeliselt ligipääsetav leht) jääb saavutamata. Rusikareegel on automatiseerida kontrollitav ja kulutada napp inimülevaatus otsustustele ning raske on kokku leppida, millistel standarditel on kavatsus, mida ükski CI värav kinnitada ei suuda. Tooge näited: standardid, mida inimesed täidavad täht-tähelt, õõnestades eesmärki, näiteks tervisekontrolli otspunkt, mis teatab tervisest, kuigi teenus on katki, või kood, mis läbib vormindaja, kuid hägustab mõtet. Reguleeritud keskkondades loeb kavatsus enim turva- ja ohutusmeetmete puhul, kus roheline linnuke võib varjata päris riski. Otsustage, millistele standarditele jääb inimülevaataja just kavatsuse hindamiseks, ja sõnastage need standardid tulemuse ümber, nii et masin ja ülevaataja sihiksid sama märki.

3. **Kes omab vabastusest standardini viivat tagasisideahelat ja millal sunnib korduv erand reeglit muutma?** Ühe standardi vastu tulev püsiv vabastuste voog on andmed, mitte distsipliinitus, ja signaal läheb raisku, kui keegi ei vastuta selle lugemise ja tegutsemise eest. Vastukaaluks on, et standardi muutmine on päris töö, seega on lihtsam vabastusi edasi tembeldada kui parandada nende all olevat valesti kalibreeritud reeglit. Tooge numbrid: millised standardid tekitavad kõige rohkem erandeid, kas vabastused on tegelikult tähtajalised ja regulaarselt üle vaadatud ning mitu neist on vaikselt püsivaks muutunud. Suurettevõtete ja riigiasutuste ohutus- ja turvakriitiliste standardite puhul peab vabastus kirjendama kompenseerivad meetmed, leevenduse, aktsepteeritud riski ja kindla aegumise, muidu muutub ajutine kõrvalekalle dokumenteerimata poliitikaks, mis tuleb päevavalgele järgmisel auditil. Määrake omanik avatud vabastusi üle vaatama, seadke lävi, mille juures korduvad erandid käivitavad standardi muutmise, ja käsitlege püsivat erandit parandatava standardi defektina.

4. **Kas õige standard ilmub töö hetkel või elab see kaustas, mida keegi ei ava?** Standardit, mida keegi ei leia, jõustatakse õnne peal ja suures mahus pole enamik mittevastavusest trots, vaid teadmatus: insener ei teadnud, et reegel on olemas, või ei leidnud seda õigel ajal üles. Vastukaaluks on pingutus, sest standardi toomine tõmbetaotluse malli, linteri veateatesse ja teenuse karkassi nõuab päris integratsioonitööd, mida üks keskne sait ei nõua. Tooge tõendeid leitavuse kohta: kuidas insenerid standardeid tegelikult leiavad, kas uus töötaja leiab oma ülesannet reguleeriva ligipääsetavuse või turbe reegli alla minutiga ja kui sageli viitavad ülevaatajad standardile, mida autor lihtsalt polnud näinud. Suurettevõttes või riigiasutuses küsivad audiitorid üha sagedamini mitte ainult, kas standard eksisteerib, vaid kas see edastati ja oli otsustamise hetkel kättesaadav, seega käsitlege esiletoomist standardi osana, mitte järelmõttena, ja mõõtke, kas inimesed jõuavad reeglini, kui nad seda vajavad.

5. **Kes omab iga kehtivat standardit, millal seda viimati üle vaadati ja kuidas märkaksite neid, mis on vaikselt folklooriks mädanenud?** Standardid lagunevad vaikselt: kolm aastat tagasi raamistikule kirjutatud reegel, mida te enam ei kasuta, istub endiselt kataloogis, tsiteeritud valikuliselt ja vähe usaldatud, kiskudes alla veel õigete standardite usaldusväärsust. Suure organisatsiooni jaoks on omandiõiguse kulu ülevaatusrütm ise, mis tundub üldkuluna, kuni katkestus või audit paljastab, et standard ei vasta enam tegelikkusele. Tooge arutelule numbrid: mitmel standardil on nimetatud omanik (roll, mitte lihtsalt lahkunud isik), mitu vaadati viimasel aastal üle, mitu on ametlikult kasutusest võetud võrreldes lihtsalt aegunutega ning milliseid tsiteeritakse enim ja vähim. Suurettevõtetes ja riigiasutustes ootab audiitor, et iga standard on versioonitud, dateeritud ja tõestatavalt ajakohane, seega leppige kokku minimaalne ülevaatusrütm, määrake igale standardile vastutav omanik ja võtke kasutusest need, mis enam oma koha eest ei maksa, enne kui nad õõnestavad usaldust ülejäänute vastu.

6. **Kas vabastuse andmise õigus on tegelikult proportsionaalne vabastatava standardi riskiga?** Stiilikõrvalekalle ja turvameetmest kõrvalekalle pole sama otsus, kuid paljud organisatsioonid kas suunavad mõlemad raskekaalulisele nõukogule (mis seiskab õigustatud töö) või lasevad mõlemad läbi ühe tehnilise juhi (mis laseb tõsise riski aktsepteerida kellelgi, kellel pole selleks volitust). Pinge on kiiruse ja vastutuse vahel: liiga suur kinnitushõõrdumine viib vaikse mittevastavuseni, liiga väike aga tähendab, et tagajärjekad kõrvalekalded lehvitatakse vestluslõimes läbi. Tooge standardite ja nende kinnitusinstantside kaart ning valim hiljuti antud vabastusi ja kontrollige, kas keegi vabastas ohutus- või turvakriitilise meetme ilma vastava nõukogu, kompenseeriva meetme, leevenduse ja kirjendatud riski aktsepteerimiseta. Suurettevõtetele ja riigiasutustele on see ülesannete lahususe küsimus, mida reguleerijad otseselt uurivad, seega siduge iga standardite klass riskiga proportsionaalse nimetatud instantsiga ja veenduge, et riski aktsepteerija vastutab tagajärgede eest päriselt.

## Sektori vaade

**Idufirma.** Hoidke kataloog pisikesena: kirjutage üles ainult käputäis reegleid, mille puudumine teile tõesti haiget teeks, näiteks vormindaja seadistus, tervisekontrolli nõue ja klaviatuuriga navigeeritavad lehed, ning jõustage igaüht linteri või CI kontrolliga, mitte ülevaatuskoosolekuga. Jätke vabastusnõukogu täielikult vahele; dateeritud TODO koodis ja üherealine märkus tõmbetaotluses on selles mahus täiesti hea tähtajaline erand. Teie kõige napim ressurss on inseneride tähelepanu, seega hoiduge standardite koostamisest probleemidele, mida teil veel pole.

**Väikeettevõte.** Kui pole eraldi standardite omanikku ja eelarve on kitsas, ostke standardid, mitte ärge neid ehitage: võtke kasutusele avaldatud lähtealused, näiteks Ühendkuningriigi GDS-i teenusestandard, OWASP turbejuhised või raamistiku soovitatud linteri reeglid, ja toetuge tööriistadesse ja majutatud CI-sse juba sisse ehitatud kontrollidele. Hoidke üks lühike lehekülg kohalikke reegleid vähestele asjadele, mis on tõesti teile omased. Kes iganes juhib inseneritööd, annab ja kirjendab erandid piletis koos aegumiskuupäevaga, et ka kerge protsess püsiks aus.

**Suurettevõte.** Töö on valitsemine paljude meeskondade üle: üks kataloog, üks mall, iga standardi põhjendus ja näited ning poliitika koodina, mis lõhub torustiku mehaanilise enamuse puhul. Viige läbi vabastusprotsessi, mille kinnitusinstants on riskiga proportsionaalne, andke igale erandile tähtaeg, vaadake avatud vabastused regulaarselt üle ja kaevandage korduvaid vabastusi signaalina, et standard vajab muutmist. Mõõtke automaatselt jõustatavate standardite osa ning avatud vabastuste mahtu ja vanust ja teatage mõlemad valitsemisfunktsioonile, et standardid püsiksid juhitud süsteemina, mitte surnuaiana.

**Riigisektor.** Avaldage insenerstandardid avalikult DHCW ja GDS-i traditsioonis ning siduge igaüks kontrollnimekirjaga, mille meeskonnad täidavad enne teenuse hindamist, nii et vastavus on avalikkusele ja järelevalveorganitele nähtav. Määrake nimetatud vastutav vanemomanik tagajärjekate vabastuste instantsiks ja nõudke, et iga erand kirjendaks konkreetse kriteeriumi, kompenseeriva meetme või ajutise leevenduse, heastamiskava ja kindla aegumise. Hanke- ja läbipaistvusreeglid tähendavad, et nii standardid kui ka kõrvalekalded saavad avaliku kirje osaks, seega käsitlege auditeeritavust ja jälgitavust algusest peale kavandamisnõuetena.

## Näited

**Idufirma.** Seitsme inimesega idufirma hoiab täpselt kolme kirjalikku standardit (ühine vormindaja seadistus, tervisekontrolli otspunkti nõue ja „kõik avalikud lehed peavad olema klaviatuuriga navigeeritavad“), igaüht jõustab linter või CI kontroll, mitte ülevaatuskoosolek. Kui üks insener peab tarnima äravisatava prototüübi, mis rikub tervisekontrolli reeglit, pole vabastusnõukogu: ta jätab koodi dateeritud TODO ja tõmbetaotlusesse üherealise märkuse, miks ja millal ta selle parandab. See on tähtajaline erand idufirma mahus, aus ja nähtav ilma protsessi üldkuluta. Kolm kontrolli tasuvad end ära, hoides koodiülevaatuse sisus, mitte stiilis.

**Suurettevõte.** Ülemaailmne pank peab sisemist insenerikäsiraamatut ligikaudu neljakümne kehtiva standardiga, igaüks ühes mallis põhjenduse, näidete ja lingitud hea tava kontrollnimekirjaga. Umbes 70% jõustatakse automaatselt: vormindus, sõltuvuspoliitika, kohustuslikud teenuse metaandmed ja turvameetmed, mis on kodeeritud poliitikana koodina ja lõhuvad CI torustiku. Maksemeeskond peab tarnima andmebaasil, mis ei toeta veel kohustuslikku krüpteerimisfunktsiooni. Väljalaske blokeerimise asemel esitavad nad vabastuse taotluse, milles nimetavad standardi, kompenseeriva meetme (rakenduskihi [krüpteerimine](https://en.wikipedia.org/wiki/Encryption)) ja 90-päevase aegumise. Turbenõukogu annab selle ja kirjendab. Üheksakümne päeva pärast leitakse ülevaatusel, et platvorm toetab funktsiooni nüüd natiivselt, ja vabastus suletakse. Standard pidas, töö tarniti ja kõrvalekalle on järgmisel auditil täielikult jälgitav.

**Riigisektor.** DHCW ja GDS-i lähenemise eeskujul toimiv riiklik terviseamet avaldab oma insenerstandardid avalikult, igaüks seotud kontrollnimekirjaga, mille meeskonnad täidavad enne teenuse hindamist. Ligipääsetavus WCAG 2.2 AA tasemel on range standard, mida jõustab CI-s automaatne audit ja lisaks käsitsi hindamine. Üks pärand kliiniline süsteem ei saa kohe üht ligipääsetavuse kriteeriumi täita, riskimata patsiendiohutuse seisukohalt kriitilise funktsiooniga. Meeskond taotleb tähtajalist erandit. Nimetatud vastutav vanemomanik annab selle ja kirjendab konkreetse kriteeriumi, ajutise leevenduse (abistatud ligipääsu telefoniliin), heastamiskava ja kuuekuulise aegumise, luues täpselt selle jälgitava ja ülevaadatava tõendi, mida järelevalveorganid nõuavad (peatükid 4.6, 10.4).

## Ärikaalutlused: motivatsioon, ROI ja TCO

Standard maksab selle kirjutamise, kontrolli automatiseerimise ja hooldamise aja. Tasu makstakse iga kord, kui kontroll käivitub, ja iga kord, kui insener ei pea peatuma ja vaidlema lahendatud küsimuse üle. Standardid muudavad korduva hajutatud otsustuskulu ühekordseks koostamiskuluks, sama majandus nagu otsuste kirjetel (peatükk 1.6), võimendatuna, sest standard reguleerib tuhandeid tulevasi juhtumeid, mitte üht möödunud valikut.

**Omamise kogukulu (TCO)**, süsteemi ehitamise, käitamise ja hooldamise kogu eluea kulu, seisukohalt vähendavad standardid suurimaid kuluridu: sisseelamist (uued töötajad pärivad järjepidevuse, selle asemel et seda pöördprojekteerida), hooldust (ühtlast koodi on odavam muuta) ja kindlustamist (auditid on odavamad, kui vastavus on masinkontrollitav ja kõrvalekalded juba dokumenteeritud). Erandiprotsess kaitseb seda tasuvust peamise ohu eest: standardite mandumise eest eiratud folklooriks. Usaldusväärne vabastusprotsess hoiab standardid usaldatud ja usaldatud standardeid inimesed tegelikult järgivad. Selle kõige vahelejätmise kulu on igal armatuurlaual nähtamatu. See avaldub aeglase sisseelamise, ebaühtlase kvaliteedi ja auditi leidudena ning kasvab iga uue meeskonna ja iga lahkumisega.

## Antimustrid ja lõksud

- **Reeglid ilma põhjenduseta:** standard, mida keegi ei mõista, on standard, mida keegi ei saa õigesti rakendada ega ausalt vaidlustada.
- **Püüdluslikud, kontrollimatud standardid:** „kood peaks olema hooldatav“ on väärtus, mitte standard; seda ei saa jõustada ega vaidlustada.
- **Erandiprotsessi puudumine:** sunnib valele valikule õigustatud töö blokeerimise ja vaikse mittevastavuse talumise vahel.
- **Püsivad erandid:** aegumiseta vabastused, mis muutuvad vaikselt tegelikuks dokumenteerimata poliitikaks.
- **Vabastused ilma kirjeteta:** koridoris või vestluslõimes antud kõrvalekalded, mis on järgmisele auditile ja järgmisele insenerile nähtamatud.
- **Signaali eiramine:** sama erandi korduv andmine, selle asemel et lugeda seda tõendina, et standard vajab muutmist.
- **Jõustamine näägutamisega:** ülevaatajatele lootmine, et nad püüaksid kinni selle, mida linter peaks, raisates otsustust mehaanilisele.
- **Standardite surnuaed:** kataloog, mis on kirjutatud üks kord, kellegi omandis, kunagi üle vaatamata, valikuliselt tsiteeritud ja vähestele usaldusväärne.
- **Žargooni väravavalve:** standardid, mis on kirjutatud autoritele, mitte lugejatele, ilma eeskujuks võetavate näideteta.

## Küpsusmudel

- **Tase 1 (algatamine):** standardid on vaneminseneride peades elav hõimuteadmine, rakendatud reaktiivselt. Jõustamine on juhuslik näägutamine koodiülevaatuses; kõrvalekalded on nähtamatud; „kuidas me seda teeme“ erineb meeskonniti ja selle järgi, kes muudatust üle vaatas.
- **Tase 2 (arendamine):** mõned standardid on kirja pandud ebaühtlastes vormingutes ja laialipillatud kohtades ning kasutuselevõtt erineb meeskonniti suuresti. Jõustamine on enamasti käsitsi. Erandid sünnivad mitteametlikult, ilma kirjete ja aegumiskuupäevadeta.
- **Tase 3 (standardimine):** üks kataloog, üks mall, iga standardi põhjendus ja näited ning hea tava kontrollnimekirjad, rakendatud meeskondades järjepidevalt. Automaatne jõustamine mehaanilise enamuse jaoks. Dokumenteeritud erandiprotsess nimetatud kinnitajate, kirjendatud põhjenduse ja tähtajaliste vabastustega.
- **Tase 4 (juhtimine):** standardite süsteemi mõõdetakse lähtetaseme suhtes. Jälgite automaatselt ja inimülevaatusega jõustatavate standardite osa, vabastuste mahtu standardi kohta, sulgemisaega ja avatuna aegunud vabastuste arvu ning teatate neist valitsemisfunktsioonile. Kinnitusõigus on riskiga proportsionaalne ja auditeeritud; ülevaatusrütmi ja aegumist jõustatakse tõendite, mitte hea tahte põhjal; standard, mille vabastuste määr ületab kokkulepitud läve, märgitakse muutmiseks.
- **Tase 5 (orkestreerimine):** standardid ilmuvad töö hetkel ja neid jõustavad poliitika koodina ja sobivusfunktsioonid. Vabastusi kaevandatakse signaalina, nii et korduvad erandid viivad pidevalt standardite arenemiseni, ja kataloogi tasakaalustatakse praktika nihkudes. Standardid, kontrollnimekirjad ja vabastused on üks kohanev elav süsteem, mis on lõimitud sisseelamisse, tarnesse ja auditisse.

## Arutelumõtted

1. Milliseid oma standardeid saate sõnastada kontrollitava reegli *ja* selge põhjendusega ja millised on tegelikult vaid püüdlused?
2. Kui suur osa teie standarditest jõustatakse automaatselt ja kui suur ülevaataja märkamise kaudu? Mis oleks vaja, et viia veel kümme CI-sse?
3. Kus kõrvalekalded täna juhtuvad ja kas te üldse teaksite? Kas need on kirjendatud ja tähtajalised või vaiksed?
4. Kellel on lubatud anda vabastus teie kõige ohutus- või turvakriitilisemast standardist ja kas see volitus on riskiga proportsionaalne?
5. Vaadake oma enim vabastatud standardit. Kas see on distsipliiniprobleem või on standard lihtsalt vale?
6. Millal iga kehtivat standardit viimati üle vaadati ja kes seda omab? Millised on vaikselt folklooriks muutunud?

## Põhijäreldused

- Insenerstandard on **tulemusena sõnastatud reegel põhjenduse, näidete ja kontrollimise viisiga**: kui seda ei saa kontrollida, pole see veel standard.
- Siduge iga standard **hea tava kontrollnimekirjaga**, et inimesed saaksid ennast kontrollida, järgides avaliku sektori käsiraamatute mustrit (NHS Wales / DHCW, Ühendkuningriigi GDS).
- Hoidke standardeid **versioonihalduses**, hoidke need **elavad** nimetatud omanike ja ülevaatuskuupäevadega ning tooge need esile töö hetkel.
- **Automatiseerige kontrollitav** linterite, poliitika koodina ja sobivusfunktsioonidega; jätke **inimülevaatus** otsustustele.
- Juhtige kõrvalekaldeid **dokumenteeritud tähtajalise erandi- ehk vabastusprotsessiga**: nimetatud kinnitaja, kirjendatud põhjendus, kohustuslik aegumine ja perioodiline ülevaatus.
- Korduv erand on **signaal standardit parandada**, mitte lihtsalt vabastusi edasi anda: „erand kinnitab reeglit“. Vaadake peatükke 1.5 (valitsemine), 1.6 (otsuste kirjed), 2.1 (kodeerimisstandardid), 12.2 (kontrollnimekirjad) ja 12.3 (mallid).

## Viited ja lisalugemine

- UK Government Digital Service, *Government Service Standard*, *Technology Code of Practice* ja *GOV.UK Service Manual*.
- NHS Digital / NHS England, *Service Standard* ja insenerijuhised.
- Digital Health and Care Wales (DHCW) / NHS Wales, avaldatud insenerstandardid ja hea tava kontrollnimekirjad.
- Scott Bradner, *RFC 2119: Key Words for Use in RFCs to Indicate Requirement Levels* (IETF, 1997).
- World Wide Web Consortium (W3C), *Web Content Accessibility Guidelines (WCAG) 2.2*.
- Neal Ford, Rebecca Parsons ja Patrick Kua, *Building Evolutionary Architectures* (sobivusfunktsioonid automatiseeritud valitsemisena).
- Torin Sandall jt, *Open Policy Agent* dokumentatsioon (poliitika koodina).
- GitLab, *The GitLab Handbook*: avalik näide elavatest, versioonihalduses olevatest organisatsiooni standarditest.
- Google, *Software Engineering at Google* (Winters, Manshreck, Wright): standardid, loetavus ja automaatne jõustamine suures mahus.
- Atul Gawande, *The Checklist Manifesto*: argument kontrollnimekirjade poolt professionaalse praktikana.
