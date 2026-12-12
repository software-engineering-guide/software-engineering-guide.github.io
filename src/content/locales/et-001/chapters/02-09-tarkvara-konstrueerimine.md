# 2.9 Tarkvara konstrueerimine

## Ülevaade ja motivatsioon

[Tarkvara konstrueerimine](https://en.wikipedia.org/wiki/Software_construction) on koht, kus kavandist saab töötav kood. See on kodeerimise, verifitseerimise, [ühiktestimise](https://en.wikipedia.org/wiki/Unit_testing), [integratsioonitestimise](https://en.wikipedia.org/wiki/Integration_testing) ja [silumise](https://en.wikipedia.org/wiki/Debugging) detailne töö. [Software Engineering Body of Knowledge](https://en.wikipedia.org/wiki/Software_Engineering_Body_of_Knowledge) (SWEBOK) juhend käsitleb konstrueerimist omaette teadmusvaldkonnana ja põhjusega: siin toimub suurem osa teie igapäevatööst. Rida rea haaval tehtud valikud (kuidas keerukust ohjata, vigu käsitleda, kui loetavaks asjad jätta) otsustavad, kas süsteemi saab aastaid mõista, muuta ja usaldada.

Suures meeskonnas on konstrueerimine rühmatöö, mitte üksiktöö. Sajad insenerid kirjutavad ühisesse koodibaasi, mis elab kauem kui kellegi aeg meeskonnas. Seega pole latt „kas see töötab täna minu masinas“. See on „kas võõras saab seda viie aasta pärast turvaliselt muuta“. Konstrueerimine seostub ülespoole nõuetega (peatükk 2.8) ja kavandamisega (peatükk 2.2), mis ütlevad, mida ehitada ja milline on selle kuju. Külgsuunas seostub see kodeerimisstandardite (peatükk 2.1), testimise (peatükk 2.4) ja koodiülevaatusega (peatükk 2.5), mis kujundavad, kuidas tööd väljendatakse, kontrollitakse ja uuritakse. Hea konstrueerimine muudab mõistliku kavandi hooldatavaks varaks. Kehv konstrueerimine muudab isegi hea kavandi kohustuseks.

Suurettevõtete ja riigiasutuste keskkonnas kannab konstrueerimine lisakaalu. Need süsteemid on pikaealised, tugevalt reguleeritud ja sageli ohutus- või kodanikukriitilised. [Kaitsev programmeerimine](https://en.wikipedia.org/wiki/Defensive_programming), distsiplineeritud veakäsitlus ja ilmselgelt korrektne kood pole siin meeldivused; need on kindluse, auditi ja järjepidevuse nõuded üle aastakümnete ja personalivahetuse. Eesmärk on kood, mis edastab oma kavatsuse, peab vastu rikkele ja on kontrollitav. Kood, mis lihtsalt töötab, ei ole piisav.

## Põhiprintsiibid

- Minimeerige keerukust üle kõige; suuremahulise konstrueerimise peamine vaenlane on kood, mida keegi ei suuda täielikult mõista.
- Ennetage muutust; konstrueerige nii, et tõenäolised tulevased muudatused oleksid lokaliseeritud ja odavad.
- Konstrueerige kontrollimiseks; kirjutage koodi, mille korrektsust on testide, ülevaatuse ja arutluse abil lihtne kontrollida.
- Taaskasutage teadlikult; ehitage usaldatud olemasolevatele komponentidele, mitte ärge leiutage uuesti, kuid vältige sidumist valede abstraktsioonidega.
- Järgige standardeid; koodibaasi järjepidevus vähendab iga tulevase muudatuse kognitiivset kulu.
- Käsitlege vigu ja kehtetuid olekuid selgelt; tehke rikkerežiimid nähtavaks, mitte vaikseks.
- Hoidke kood loetav; konstrueerimine on esmalt suhtlus tulevaste hooldajatega ja alles teisena kompilaatoriga.

## Soovitused

### Minimeerige keerukust peamise distsipliinina

Tehke keerukuse, nii olemusliku kui ka juhusliku, vähendamine oma keskseks eesmärgiks. Kirjutage väikesi ühe otstarbega funktsioone ja mooduleid. Eelistage selgeid nimesid nutikatele trikkidele. Hoidke pesastus madal ja juhtimisvoog lineaarne. Lokaliseerige otsused, nii et ühe koodijupi mõistmine ei sunni kogu süsteemi peas hoidma. Keerukus on see, mis teeb suured koodibaasid aeglaselt muudetavaks ja puudutamiseks ohtlikuks, seega kaaluge iga valikut selle järgi, kas see lisab või eemaldab keerukust. Rakendage peatüki 2.2 kavandamise põhimõtteid ka väikeses mastaabis: tugev kooskõla, madal sidusus ja selge [vastutuste eraldamine](https://en.wikipedia.org/wiki/Separation_of_concerns) loevad ühes funktsioonis sama palju kui arhitektuuris.

### Konstrueerige muutmiseks ja kontrollimiseks

Mõelge ette kõige tõenäolisematele muudatustele (uued ärireeglid, integratsioonid, regulatsioonid) ja eraldage need stabiilsete liideste taha, nii et muutus püsib lokaalne. Samal ajal kirjutage kergesti kontrollitavat koodi: võimaluse korral [puhtaid funktsioone](https://en.wikipedia.org/wiki/Pure_function) (samad sisendid annavad alati sama väljundi ilma kõrvalmõjudeta), minimaalset peidetud olekut ja selgeks tehtud sõltuvusi, et testid saaksid neid asendada. Raskesti testitav kood on tavaliselt raskesti mõistetav ja muudetav kood. Testitavus (peatükk 2.4) on kavandi signaal, mitte pelgalt kvaliteeditagamise mure.

### Taaskasutage teadlikult ja standardige

Haarake enne aluseks oleva loogika ümberkirjutamist hästi hooldatud usaldatud teekide ja sisemiste komponentide järele ning kasutage neid selgete liideste kaudu (peatükk 2.3). Ehitage taaskasutatavaid komponente ainult siis, kui olemas on päris teine kasutusjuht, sest liiga vara üldistamine on ise keerukuse vorm. Rakendage organisatsiooni kodeerimisstandardeid ja stiili (peatükk 2.1) ühtselt, ideaaljuhul automaatsete vormindajate ja [linteritega](https://en.wikipedia.org/wiki/Lint_(software)) jõustatult, nii et kogu koodibaas loetakse nagu kirjutaks seda üks hoolikas autor.

### Programmeerige kaitsvalt otsustusvõimega

Valideerige sisendid usalduspiiridel (välised päringud, faili- ja võrgu sisend-väljund, kasutaja sisend) ja käsitlege neid piire ületavaid andmeid vaenulikena, kuni pole tõestatud vastupidist. Hästi testitud mooduli sees aga ärge lämmatage iga rida ülearuste kontrollidega, mis peidavad loogika ja suruvad maha päris rikkeid. Reegel on lihtne: kaitske piiridel, usaldage nende sees. Kasutage [väiteid](https://en.wikipedia.org/wiki/Assertion_(software_development)) invariantide dokumenteerimiseks ja jõustamiseks, mis ei tohiks korrektses programmis kunagi olla väärad. Kasutage [erandeid](https://en.wikipedia.org/wiki/Exception_handling) ja veakäsitlust tingimuste jaoks, mis võivad käitusajal õiguspäraselt juhtuda. Hoidke need kaks eraldi: väited valvavad programmeerija eeldusi, veakäsitlus juhib oodatud riket.

### Käsitlege vigu selgelt ja ebaõnnestuge turvaliselt

Otsustage iga vea puhul teadlikult, mida teha: taastuda, uuesti proovida, edasi levitada või kiiresti ebaõnnestuda. Ärge kunagi neelake erandit vaikselt ega eirake tagastatud viga; maha surutud rike naaseb hiljem salapärase defektina. Hoidke veateadetes ja logides konteksti, et rikkeid saaks diagnoosida. Ohutus- ja kodanikukriitilistes süsteemides ebaõnnestuge turvalisse teadaolevasse olekusse, mitte ärge jätkake rikutud olekus. Andke veateele sama palju mõtet kui õnnelikule teele, sest tootmises võidetakse või kaotatakse usaldus just veateel.

### Ehitage kvaliteet sisse konstrueerimise ajal

Kvaliteet ehitatakse sisse, mitte ei kontrollita tagantjärele sisse. Kirjutage ühiktestid koodi kõrval, käitage pidevalt [staatilist analüüsi](https://en.wikipedia.org/wiki/Static_program_analysis) ja lintereid ning hoidke funktsioonid piisavalt väikesed, et nende üle saaks mõtiskleda. Kasutage iseenesest selgeid nimesid ja struktuuri, nii et kommentaarid saavad selgitada miks, mitte mida. [Refaktoorige](https://en.wikipedia.org/wiki/Code_refactoring) käigu pealt, et kood püsiks elamiskõlblik. Koodiülevaatus (peatükk 2.5) on inimlik tagavara, kuid suurem osa kvaliteedist peab seal olema enne ülevaatuse algust.

### Valige ja standardige konstrueerimistööriistad

Standardige tööriistakomplekt (kompilaatorid, ehitussüsteemid, vormindajad, linterid, staatilised analüsaatorid, silurid, sõltuvuste haldurid ja IDE konfiguratsioonid), nii et iga insener töötab järjepidevas taasesitatavas keskkonnas. Siduge need tööriistad torustikuga, et kvaliteedikontrollid ei oleks valikulised. Tooge tehisaru abil kodeerimise tööriistad sisse teadlikult ja käsitlege nende väljundit mustandina, mis peab läbima samad standardid, ülevaatuse ja testid nagu iga muu kood.

## Kompromissid: plussid ja miinused

| Tava | Plussid | Miinused |
|---|---|---|
| Agressiivne keerukuse minimeerimine | Loetav, muudetav, vähe defekte | Võib tunduda aeglane; vale rakendamine riskib üleabstraheerimisega |
| Ulatuslikud kaitsvad kontrollid | Tabab halvad olekud varakult, tugevad piirid | Risustab loogikat; liialdatuna võib peita päris vigu |
| Väited invariantide jaoks | Dokumenteerib ja jõustab eeldused | Mõnes tootmisehituses välja lülitatud; pole veakäsitlus |
| Teekide ulatuslik taaskasutus | Vähem omatavat koodi; kiirem tarne | Sõltuvusrisk, sidusus, tarneahela risk |
| Ranged standardid ja lintimine | Ühtne vähese hõõrdumisega koodibaas | Algne seadistus; võib üksikisikutele tunduda jäik |
| Testitavuse jaoks konstrueerimine | Kontrollitav ja muudetav kood | Võib lisada kaudsust, mida mõned näevad tseremooniana |

Konstrueerimise keskne kompromiss on lühiajaline kiirus pikaajalise muudetavuse vastu. Nurkade lõikamine (veakäsitluse vahelejätmine, keerukuse talumine, standardite eiramine) tundub hetkel kiirem ja on süsteemi eluea jooksul peaaegu alati kallim. Vastupidine rike on ülekonstrueerimine: liiga palju kaitsvust, spekulatiivset abstraktsiooni ja üldisust, mida keegi ei vaja. Osav konstrueerimine elab keskel: nii lihtne kui võimalik, nii kaitsev, kui piirid nõuavad, ja mitte rohkem.

## Küsimused meeskonnaga arutamiseks

1. **Mis on meie ühine konkreetne määratlus „liiga keeruline“ ja kus me seda enne ühendamist jõustame?** „Minimeerige keerukust“ on konstrueerimise keskne distsipliin, kuid loosungina kaotab see iga vaidluse tähtajaga. Suures meeskonnas, kus sajad inimesed kirjutavad ühte koodibaasi, peab keerukus olema mõõdetav, seega leppige kokku signaalides, mille järgi päriselt tegutsete: funktsiooni pikkus, pesastuse sügavus, tsüklomaatiline keerukus ja see, mitut asja lugeja peab ühe muudatuse mõistmiseks peas hoidma. Tooge koosolekule halvim rikkuja ja küsige, kas praegune ülevaatus oleks selle tabanud. Vastus peaks muutuma torustiku väravaks või ülevaatuse kontrollnimekirja punktiks, sest tööriistaga jõustatud lävi on väärt rohkem kui tahtejõuga jõustatud põhimõte ning säästab järgmist töötajat aeglaselt kuhjuvast koodist, mida keegi ei saa turvaliselt puudutada.

2. **Kas tootmises käituvad meie veateed nii, nagu kavandasime, ja millal me viimati üht sihipäraselt proovisime?** Konstrueerimise nõu ütleb anda veateele sama palju mõtet kui õnnelikule teele, kuid veatee on tavaliselt kõige vähem testitud kood, mis teil on, ning kodanikukriitilises või ohutuskriitilises süsteemis võidetakse või kaotatakse usaldus just seal. Maha surutud erand või eiratud tagastuskood saab nädalaid hiljem salapäraseks defektiks ja „ebaõnnestu turvalisse olekusse“ on lubadus, mida te ei saa pidada, kui pole kunagi näinud seda juhtumas. Tooge intsidentide ajalugu: mitu varasemat katkestust viis neelatud vea või testimata taastamisteeni? Tegevus on testida riket teadlikult (süstida keeldutud kaart, ajalõpp, vigane sisend) ja nõuda, et iga viga käsitletaks, logitaks kontekstiga või levitataks edasi, mitte kunagi ei jäetaks vaikselt maha.

3. **Milliseid meie koodibaasi osi on raske testida ja mida see raskus kavandi kohta ütleb?** Testimisele vastu seisev kood on peaaegu alati kood, mis peidab olekut, on seotud valede sõltuvustega või teeb liiga palju, seega on testitavus kavandi signaal, mitte kvaliteeditagamise järelmõte. Pikaealises ettevõtte süsteemis loeb see, sest moodulid, mida on täna valus testida, on need, mida võõras kardab viie aasta pärast muuta. Tooge klass või teenus, mille testide kirjutamist meeskond kardab, ja küsige, miks: kas olek on peidetud, kas sõltuvusi on võimatu asendada, kas funktsioon teeb kolme tööd? Vastus peaks viima refaktoorimiseni puhaste funktsioonide, selgete sõltuvuste ja väikeste ühe otstarbega üksuste poole, sest koodi kontrollitavaks tegemine on sama töö, mis selle mõistetavaks ja odavalt muudetavaks tegemine.

4. **Millal taaskasutame välist teeki ja millal ehitame võimekuse ise ning kes omab võetavat tarneahela riski?** Usaldatud teegi järele haaramine on kiirem kui aluseks oleva loogika uuesti leiutamine, kuid iga lisatud sõltuvus on kood, mida te ei kontrolli, ei saa kergesti auditeerida ja peate parandama samal päeval, kui see kompromiteeritakse. Suures meeskonnas on oht, et sada inseneri tõmbavad igaüks oma transitiivseid sõltuvusi, kuni keegi ei oska öelda, mida koodibaas tegelikult käitab. Tooge sõltuvuste inventuur ja küsige kolm konkreetset asja: mitu teeki on hooldamata, mitu kannab teadaolevaid haavatavusi ja mitu mähib piisavalt lihtsat loogikat, et seda ise omada. Vastukaal on päris, sest oma krüptograafia või kuupäevakäsitluse kirjutamine on peaaegu alati halvem kui lahingus proovitud teek, nii et eesmärk on teadlik taaskasutuspoliitika, mitte üldine vältimine. Suurettevõtetes ja riigiasutustes lisage hanke- ja litsentsivastavuse nurk, sest kontrollimata sõltuvus võib kanda teie kohustustega kokkusobimatut litsentsi või päritolu, mida ükski audiitor ei aktsepteeri.

5. **Kuidas hoiame tehisaru genereeritud koodi samade konstrueerimisstandardite all nagu inimese kirjutatut ja kas suudame neid vajaduse korral eristada?** Tehisaru kodeerimisassistendid toodavad kiiresti usutavaid mustandeid ja kiusatus on pidada nende väljundit valmis, sest see kompileerub ja näeb idiomaatiline välja. Peatüki reegel on, et genereeritud kood läbib sama ülevaatuse, testid ja standardid nagu kõik muu, ning suur meeskond peab selle reegli muutma toimivaks, mitte püüdluseks. Tooge näiteid hiljuti tarnitud tehisaru abil tehtud muudatustest ja küsige, kas igaüks kandis teste, läbis staatilise analüüsi ja kas esitanud inimene seda tõesti mõistis või lasti see usalduse peale läbi. Vastusurve on kiirus, sest need assistendid on päriselt tootlikud ja iga soovituse roomamiseni aeglustamine viskab kasu minema. Reguleeritud ja riiklikus kontekstis lisage päritolu ja vastutuse nurk, sest võib-olla peate kinnitama, kes vastutab koodirea eest ja kas genereeritud fragment kannab litsentsi- või autoriõiguse küsimust, millele te ei suuda vastata.

6. **Kas meie konstrueerimise tööriistakomplekt on tegelikult standarditud ja torustikus jõustatud või töötavad üksikisikud ikka ühildumatute seadistustega?** Ühine vormindaja, linteri, staatilise analüsaatori, ehitussüsteemi ja sõltuvuste halduri komplekt laseb inseneril enesekindlalt liikuda tundmatute teenuste vahel, sest kood loetakse ühe häälena ja kontrollid on kõikjal identsed. Kui see triivib, leiutab iga meeskond oma konfiguratsiooni, ülevaatuse aeg kulub stiili üle vaidlemisele ja defektid, mille ühe meeskonna analüsaator oleks tabanud, libisevad teise omas läbi. Tooge nende hoidlate nimekiri, mis ei käivita standardkontrolle iga commit'iga, ja küsige, miks igaüks loobus. Pinge on, et üksainus nõutav seadistus võib tunduda jäik tõesti erinevate vajadustega meeskondadele, seega otsustage, kus ühtsus on hõõrdumist väärt ja kus dokumenteeritud erand on korras. Suurettevõtte või avaliku asutuse puhul siduge see taasesitatavuse ja auditiga, sest ehitust, mida te ei suuda ohjatud tööriistakomplektist bait baidilt taasesitada, ei saa te aastaid hiljem hindaja ees kaitsta.

## Sektori vaade

**Idufirma.** Kiirus võidab, seega pange esimesel päeval paika ühine vormindaja ja linter, valideerige sisendid oma ainsal välispiiril ja hoidke sisemine kood puhas, mitte iga rea peal kaitsev. Jätke spekulatiivne abstraktsioon ja raske protsess vahele: kahe-kolme inseneriga hoiab kogu meeskond koodibaasi peas ja päris risk on keerukus, mis elab sellest ühisest mälust kauem. Toetuge aluseks olevas usaldatud teekidele, et kirjutaksite nii vähe koodi, kui suudate hästi omada.

**Väikeettevõte.** Kui pole eraldi ehitusinseneri ja eelarve on kitsas, eelistage tavasid, mida olemasolevad tööriistad jõustavad tasuta: keelega kaasas olev vormindaja ja linter, mõistlikud vaikeväärtused ja väike reeglistik, mida igaüks mäletab. Ostke või võtke kasutusele hästi hooldatud teegid, mitte ärge ehitage taristut, mida teil pole inimesi hooldada. Kulutage piiratud distsipliin kahele asjale, mis hooletusse jätmisel kõige rohkem haiget teevad: sisendi valideerimine piiril ja viga mitte kunagi vaikselt neelamine.

**Suurettevõte.** Kui sajad insenerid kirjutavad ühisesse koodi, on prioriteediks ühtsus ja jõustamine: standardne torustikuga seotud tööriistakomplekt, staatilise analüüsi väravad ja kõikjal rakendatavad piiri valideerimise reeglid, nii et inimesed liiguvad teenuste vahel enesekindlalt. Juhtige sõltuvuste ja tarneahela riski valitsetava protsessina, mitte meeskonnapõhise improvisatsioonina, ning kasutage väiteid valdkonna invariantide kodeerimiseks, mis peavad kehtima kõigis meeskondades. Käsitlege konstrueerimisstandardeid aluspinnana, mis hoiab koodibaasi elamiskõlblikuna üle aastakümnete ja personalivahetuse.

**Riigisektor.** Pikaealised kodanikukriitilised süsteemid teevad distsiplineeritud konstrueerimisest kindluse ja vastutuse küsimuse. Eraldage muutlikud reeglid, näiteks seadusandlus, stabiilsete liideste taha, et muutus püsiks lokaalne ja nõueteni jälitatav, ebaõnnestuge turvalistesse teadaolevatesse olekutesse, mitte ärge jätkake rikutud olekus, ning tarnige iga moodul testidega, mis on ka auditi tõend. Hanke- ja läbipaistvuskohustused tähendavad, et tööriistakomplekt, sõltuvused ja veakäsitlus tuleb dokumenteerida piisavalt hästi, et aastaid hiljem saabuv ametnik või väline audiitor saaks kontrollida, et kood on korrektne.

## Näited

**Idufirma.** Kolme inseneriga idufirma seob esimesel päeval ühise vormindaja ja linteri ning käivitab need igal commit'il, nii et koodibaas loetakse ühe häälena ka siis, kui lisatakse lepinglisi. Sisendid valideeritakse API piiril ja kõike väljastpoolt käsitletakse vaenulikuna, kuid sisemine loogika hoitakse puhas, mitte lämmatatuna ülearustesse kontrollidesse. Kui makse veebikonks hakkab ebaõnnestuma, on parandus kiire, sest ühtki erandit pole kunagi vaikselt neelatud ja veateade kannab piisavalt konteksti, et osutada otse põhjusele. Kogu seadistus võttis pärastlõuna ja säästis neid aeglaselt kuhjuvast keerukusest, mis oleks teinud järgmise töötaja esimese nädala õnnetuks.

**Suurettevõte.** Ülemaailmne maksefirma jõustab sadade inseneride üle ühise tööriistakomplekti: automaatne vormindamine ja lintimine igal commit'il, staatilise analüüsi väravad torustikus ning reegel, et kõik välised sisendid valideeritakse teenuste piiridel. Valdkonna loogika kasutab väiteid selliste invariantide jõustamiseks nagu „pearaamatu kirje on alati tasakaalus“, samas kui käitusaja tingimusi, näiteks keeldutud kaarti, käsitletakse selgete logitud tulemustena. Kuna standardid on ühtsed ja vigu ei neelata kunagi vaikselt, liiguvad insenerid tundmatute teenuste vahel enesekindlalt ja tootmisintsidente saab diagnoosida otse logidest.

**Riigisektor.** Riiklik maksuamet ehitab pikaealist hindamissüsteemi, mis peaks muutuva seadusandluse all aastakümneid töötama. Konstrueerimine eraldab iga maksureegli stabiilse liidese taha, nii et iga-aastased seadusandlikud muudatused püsivad lokaalsed ja jälitatavad nõueteni (peatükk 2.8). Kaitsev valideerimine valvab iga kodanikule suunatud sisendit. Veateed ebaõnnestuvad turvalisse olekusse, mis ei väljasta kunagi vaikselt ebaõiget hinnangut. Iga moodul tarnitakse ühiktestidega auditi tõendina. Kuna konstrueerimine on standarditud ja hästi dokumenteeritud, saavad uued ametnikud turvaliselt hooldada ammu lahkunud eelkäijate kirjutatud koodi.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Distsiplineeritud konstrueerimise tasuvus on püsiv võime muuta tarkvara odavalt ja turvaliselt ning seal otsustatakse suurem osa süsteemi omamise kogukulust. Tarkvara majanduse uuringud näitavad järjepidevalt, et suurem osa süsteemi eluea kulust on hooldus ja hoolduse kulu määrab, kui mõistetav ja muudetav on kood. Keerukuse minimeerimine, vigade selge käsitlemine ja standardite järgimine alandavad otse iga tulevase muudatuse ja iga tootmisintsidendi kulu.

Kasutuselevõtu kulu on tagasihoidlik ja suuresti algne: seadke standardid, siduge linterid ja analüsaatorid ning kujundage harjumus kirjutada kontrollitavat kaitsvat koodi. Hooletuse kulu seevastu kuhjub. Keerukus ladestub koodiks, mida on aeglane muuta ja riskantne puudutada. Vaiksed vead muutuvad kalliteks tootmisintsidentideks. Ebajärjekindel stiil paljundab iga ülevaatuse ja sisseelamise vaeva. Juhtkonnale põhjendamiseks siduge konstrueerimise kvaliteet muudatuste ebaõnnestumise määra, keskmise taastumisaja, defektide läbilipsamise määra ja sisseelamise ajaga, mida kõike konstrueerimise distsipliin otse parandab.

## Antimustrid ja lõksud

- **Keerukuse hiilimine:** nutika, sügavalt pesastatud või laialivalguva koodi kuhjumine, kuni keegi seda ei mõista.
- **Vigade vaikne neelamine:** tühjad catch-plokid ja eiratud tagastuskoodid, mis muudavad rikked tulevasteks mõistatusteks.
- **Kaitsva programmeerimise liialdus:** kõikjal ülearused kontrollid, mis matavad loogika ja peidavad päris defekte.
- **Väidete segiajamine veakäsitlusega:** väidete kasutamine käitusaja tingimusteks või erandite kasutamine programmeerija invariantideks.
- **Kopeeri-kleebi konstrueerimine:** loogika dubleerimine taaskasutamise asemel, nii et parandused tuleb teha paljudes kohtades.
- **Spekulatiivne üldisus:** abstraktsioonide ja konfigureeritavuse ehitamine vajadustele, mis kunagi ei saabu.
- **Standardite eiramine:** iga insener kodeerib omal viisil, mis paljundab koodibaasi kognitiivset koormust.
- **Testimata konstrueerimine:** koodi kirjutamine ilma kaasnevate testideta, kontrollimise edasilükkamine faasi, mida kunagi ei tule.

## Küpsusmudel

- **Tase 1 (algatamine):** konstrueerimine on juhuslik ja reaktiivne; keerukus ja veakäsitlus erinevad üksikisikuti; standardeid on vähe ja vaiksed rikked on tavalised.
- **Tase 2 (arendamine):** kodeerimisstandardid, vormindajad ja linterid on olemas ning põhiline veakäsitlus ja ühiktestimine on oodatud, kuid praktika on ebajärjekindel ja iga meeskond rakendab seda erinevalt.
- **Tase 3 (standardimine):** keerukuse minimeerimine, piiri valideerimine, selge veakäsitlus ja testitavus on dokumenteeritud ja jõustatud kogu organisatsioonis, torustikus ja ülevaatusel, nii et kogu koodibaas loetakse nagu kirjutaks seda üks hoolikas autor.
- **Tase 4 (juhtimine):** konstrueerimise kvaliteeti mõõdetakse lähtetaseme suhtes; meeskond jälgib tsüklomaatilist keerukust, defektide läbilipsamise määra, muudatuste ebaõnnestumise määra, veateede testkatvust ja koodiülevaatuse leide ning tegutseb suundumuste, mitte arvamuste põhjal.
- **Tase 5 (orkestreerimine):** konstrueerimist täiustatakse pidevalt ja see on lõimitud kogu organisatsioonis; kaitsvad mustrid, standardid ja mõõdikud toidavad tagasi refaktoorimist ja tööriistu; tehisaru abil töötavad tööriistad läbivad samad kvaliteediväravad ning tava kohaneb keelte, regulatsioonide ja riskide muutudes.

## Arutelumõtted

- Kus kuhjub teie koodibaasis kõige rohkem juhuslikku keerukust ja millised konstrueerimisharjumused seda loovad?
- Milline on teie meeskonna tegelik reegel selle kohta, kus sisendid valideerida ja kus neid usaldada?
- Kas teie insenerid eristavad väiteid veakäsitlusest ja kas see eristus on järjepidev?
- Kui palju teie kvaliteedist ehitatakse sisse konstrueerimise ajal ja kui palju tabatakse hiljem ülevaatusel või testimisel?
- Kuidas otsustate tarneahela riski arvestades, millal teeki taaskasutada ja millal ehitada?
- Kuidas peaks tehisaru genereeritud koodi hoidma samade konstrueerimisstandardite all nagu inimese kirjutatut?

## Põhijäreldused

- Konstrueerimine on koht, kus kavandist saab hooldatav kood; keerukuse minimeerimine on selle keskne distsipliin.
- Konstrueerige muutmiseks ja kontrollimiseks: testitav ja muudetav kood on mõistetav kood.
- Kaitske usalduspiiridel, usaldage nende sees ja ärge kunagi neelake vigu vaikselt.
- Kasutage väiteid invariantideks ja veakäsitlust oodatud käitusaja tingimusteks; ärge neid segi ajage.
- Standardige tööriistad ja stiil, taaskasutage teadlikult ja ehitage kvaliteet sisse, mitte ei kontrolli tagantjärele.

## Viited ja lisalugemine

- IEEE Computer Society, *SWEBOK Guide (Guide to the Software Engineering Body of Knowledge)*, tarkvara konstrueerimise teadmusvaldkond
- Steve McConnell, *Code Complete: A Practical Handbook of Software Construction*
- Robert C. Martin, *Clean Code: A Handbook of Agile Software Craftsmanship*
- Andrew Hunt ja David Thomas, *The Pragmatic Programmer*
- Martin Fowler, *Refactoring: Improving the Design of Existing Code*
- John Ousterhout, *A Philosophy of Software Design*
