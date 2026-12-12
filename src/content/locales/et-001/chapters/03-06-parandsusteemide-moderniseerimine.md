# 3.6 Pärandsüsteemide moderniseerimine

## Ülevaade ja motivatsioon

[Pärandsüsteemid](https://en.wikipedia.org/wiki/Legacy_system) on süsteemid, mis hoiavad maailma käimas. Pangandussüsteemide põhipearaamatud, maksu- ja toetuste mootorid, lennuliikluse ja kaitsesüsteemid, kindlustuspoliiside haldus ning riigiregistrid, millest ühiskonnad sõltuvad, on sageli aastakümneid vanad. Paljud on kirjutatud [COBOLis](https://en.wikipedia.org/wiki/COBOL) (Common Business-Oriented Language) või muudes vanemates tehnoloogiates ning need töötlevad endiselt enamikku kriitilistest tehingutest. „Pärand“ ei ole solvang. See tähendab, et süsteem on piisavalt väärtuslik, et ellu jääda, piisavalt kriitiline, et rike on katastroofiline, ja piisavalt vana, et selle ohutu muutmine on raske. Pärandsüsteemide moderniseerimine on distsipliin nende süsteemide parandamiseks, migreerimiseks või asendamiseks, rikkumata olulisi teenuseid, mida need pakuvad.

See on ebaproportsionaalselt ettevõtete ja riigiasutuste probleem ning just siin juhtuvad suurimad ja kõige avalikumad IT-rikked. Tohutu osa maailma suurtest tehingutest puutub endiselt kokku [suurarvuti](https://en.wikipedia.org/wiki/Mainframe_computer) süsteemidega. Suur osa suurte institutsioonide tootmiskoodist on vanemates keeltes, mida hooldab vananev ja kahanev spetsialistide hulk. Riigid kannavad kõige raskemat koormat: aastakümnete jooksul kodeeritud seadusest tulenevad kohustused, hanke- ja eelarvetsüklid, mis ületavad valitsuste eluea, ning kodanikuteenused, mida ei saa katkestada. Domineeriv risk ei ole see, et need süsteemid on vanad, sest paljud töötavad suurepäraselt. Risk on, et nende hooldamise teadmised lähevad pensionile, platvormid on üha kallimad ja piiratumad ning kiusatus „lihtsalt ümber kirjutada“ viib valdkonna ajaloo mõne kõige kallima rikkeni.

See peatükk käsitleb järkjärgulisi moderniseerimismustreid, mis tegelikult toimivad (kägistaja-viigipuu ja hargnemine abstraktsiooni kaudu), kuidas hinnata ja prioriseerida pärandriski, suurarvuti- ja COBOL-omandi haldamist, [andmete migratsiooni](https://en.wikipedia.org/wiki/Data_migration) ja paralleelkäitamise distsipliini ning eelkõige seda, kuidas vastu panna suure ümberkirjutuse kiusatusele. Keskne veendumus on, et edukas moderniseerimine on peaaegu alati järkjärguline, tõenditel põhinev ja pidevalt väärtust tarniv. See ei ole kunagi mitmeaastane suur pauk.

## Põhiprintsiibid

- **Pärand tähendab väärtuslikku ja fundamentaalset, mitte lihtsalt vana.** Austage seda, mida süsteem teeb, enne kui sellele puutute; see kodeerib aastakümnete rasket tööd ärireegleid.
- **Järkjärguline võidab suure pauku, peaaegu alati.** Asendage tükk-tükilt stabiilse liidese taga; tarnige väärtust pidevalt ja hoidke risk väike.
- **Suur ümberkirjutus on vaikimisi rikkerežiim.** Täielikud ümberkirjutused ületavad rutiinselt eelarve ja aja, jäävad lubadusele alla ja tühistatakse; suhtuge sellesse tungi sügava kahtlusega.
- **Te ei saa moderniseerida seda, mida te ei mõista.** [Pöördprojekteerige](https://en.wikipedia.org/wiki/Reverse_engineering) ja dokumenteerige käitumine (sealhulgas dokumenteerimata reeglid), enne kui selle asendate.
- **Andmete migratsioon on koht, kus projektid surevad.** Andmed on vanemad, mustemad ja põimunumad, kui keegi ootab; planeerige see esmaklassilise vaevana.
- **Käitage vana ja uut paralleelselt, et ehitada usaldust.** Paralleelkäitamine ja võrdlemine tabavad lahknevused enne üleminekut.
- **Prioriseerige riski ja väärtuse, mitte vanuse järgi.** Moderniseerige kõigepealt kõige riskantsem ja väärtuslikum, mitte lihtsalt kõige vanem.
- **Hoidke tuled põlemas, kui vahetate mootorit.** Teenus peab kogu aeg tööl püsima; kriitiliste kodaniku- või finantssüsteemide puhul pole vastuvõetavat katkestust.

## Soovitused

### Moderniseerige järk-järgult kägistaja-viigipuu mustriga

**Kägistaja-viigipuu** (nimetatud viinapuu järgi, mis kasvab ümber puu ja asendab selle järk-järgult) on turvalise moderniseerimise tööhobune. Pange pärandsüsteemi ette marsruutimiskiht (API lüüs, fassaad või puhverserver). Seejärel ehitage võimekus-võimekuse haaval asendus kaasaegsesse süsteemi ja suunake see osa liiklusest sinna, jättes ülejäänu pärandsüsteemi. Aja jooksul uus süsteem kasvab ja vana kahaneb, kuni selle saab pensionile saata. See tarnib väärtust pidevalt, hoiab iga muudatuse väikese ja pööratavana, väldib riskantset üleminekut ning laseb teil igal hetkel peatuda või ümber prioriseerida. See on suure paugu vastand. Pärandsüsteem töötab edasi ja teenib oma leiba, kuni te seda selle ümber asendate.

### Kasutage sisemiste õmbluste jaoks hargnemist abstraktsiooni kaudu

Kus peate asendama komponendi, millest paljud süsteemi osad sõltuvad, kasutage **hargnemist abstraktsiooni kaudu**. Tooge olemasoleva teostuse kohale sisse abstraktsioonikiht (liides), migreerige kutsujad sõltuma abstraktsioonist, ehitage uus teostus sama abstraktsiooni taha, lülitage üle (sageli [funktsioonilipu](https://en.wikipedia.org/wiki/Feature_toggle) taga, järk-järgult) ja eemaldage lõpuks vana teostus. See laseb suure komponendi asendada järk-järgult arenduse põhiliinil ilma pikaealise harudeta, hoides süsteemi kogu aeg väljalaskmiseks valmis. See sobib loomulikult kokku kägistaja-viigipuuga: fassaad käsitleb välised õmblused, hargnemine abstraktsiooni kaudu sisemised.

### Hinnake ja prioriseerige pärandriski teadlikult

Enne moderniseerimist koostage omandi selge inventuur ja riskihinnang. Hinnake iga süsteemi ärikriitilisuse, tehnilise riski (vananemine, toetamata platvormid, turbe kokkupuude), muutmissageduse ja, otsustavalt, **teadmusriski** (mitu inimest suudab seda veel hooldada ja kui lähedal nad pensionile on) järgi. Kandke süsteemid riski-versus-väärtuse ruudustikule. Prioriseerige moderniseerimiseks see, mis on nii suure riski kui ka suure väärtusega. Kaaluge stabiilsete, vähe muutuvate, hästi mõistetud süsteemide rahule jätmist, isegi kui need on vanad, sest töötav süsteem, mida keegi ei pea muutma, ei ole hädaolukord. See hindamine muudab „kõik on vana ja hirmutav“ kaitstavaks, järjestatud teekaardiks.

### Hoolitsege suurarvuti ja COBOLi omandi eest, mitte ainult asendage seda

Mitte iga suurarvuti- või COBOL-süsteem ei peaks ega saa lähitulevikus turvaliselt asendatud olla. Lähiaja prioriteet on sageli **hoolitsemine**: jäädvustage teadmised enne, kui need pensionile lähevad. Dokumenteerige ärireeglid, mida kood kodeerib (suur osa on dokumenteerimata ja asendamatu), investeerige automaattestidesse, mis kinnitavad praegust käitumist, et tulevane muutus oleks turvaline, värvake ja koolitage hooldajaid ristiti ning moderniseerige ümbritsevaid tarnetavasid (lähtekoodi haldus, [pidev lõimimine](https://en.wikipedia.org/wiki/Continuous_integration) (CI), automaattestimine) isegi kui tuum jääb paigale. Kus te moderniseerite, eelistage esimese sammuna pärandvõimekuste avamist kaasaegsete API-de kaudu (kapseldamine). Suhtuge COBOLi automaatsesse tõlkimisse kaasaegsesse keelde ettevaatlikult, sest see toodab koodi, mis töötab, kuid sageli taasloob truult arusaamatu loogika. Napim ressurss on mõistmine, mitte arvutusvõimsus.

### Käsitlege andmete migratsiooni ja paralleelkäitamist projekti tuumana

Enamiku moderniseerimispingutuste raskeim ja riskantsem osa on **andmed**. Need on mahukad, kehva ja ebajärjekindla kvaliteediga ning täis aastakümnete jooksul kogunenud dokumenteerimata tähendust. Profileerige ja puhastage need, vastendage vana skeem uuega selgesõnaliselt ning ehitage korratav automatiseeritud migratsioon täieliku kooskõlastamisega (arvud, kontrollsummad, ärikogusummad), et saaksite tõestada, et midagi ei kadunud ega muutunud. Vähendage ülemineku riski **paralleelkäitamisega**: käitage vana ja uut süsteemi kõrvuti samade sisenditega ja võrrelge väljundeid, kuni uus süsteem vastab vanale teie usalduslävendi piires. Alles siis minge üle ja säilitage tagasipööramise võime. Tõeliselt kriitiliste süsteemide puhul migreerige ja minge üle viiludena, mitte korraga.

### Hallake suure ümberkirjutuse kiusatust

Instinkt visata segane vana süsteem minema ja ehitada puhas uus nullist on tugev ning suurte kriitiliste süsteemide puhul peaaegu alati vale. Täielikud ümberkirjutused alahindavad „koleda“ koodi peidetud väärtust (äärejuhud, regulatiivsed reeglid, veaga ühilduvad käitumised, millest päris kasutajad sõltuvad), võtavad palju kauem kui prognoositud, ei tarni väärtust enne lõppu ja tühistatakse sageli pärast tohutut kulutust. Võtke vaikimisi järkjärguline moderniseerimine. Hoidke ümberkirjutused juhtudeks, kus platvorm on tõesti jätkusuutmatu ja järkjärgulised teed on ammendatud. Isegi siis jaotage ümberkirjutus sõltumatult tarnitavateks osadeks kägistaja mustri kaudu, mitte ühe suure pauguga väljalaskeks. Kui juhtkond nõuab täielikku ümberkirjutust, nõudke küsimust: millist väärtust tarnitakse esimese kolme kuuga ja mis juhtub, kui programm poolel teel peatatakse?

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| Kägistaja-viigipuu (järkjärguline) | Pidev väärtus, väike risk, pööratav, hoiab teenuse töös | Pikem üldine ajakava, tuleb käitada kahte süsteemi paralleelselt, lõimimise üldkulu |
| Suur pauk ümberkirjutus | Puhas leht, pärandpiiranguid uues koodis pole | Väga kõrge rikkemäär, väärtust pole enne lõppu, tohutu kulu, ärireeglid kaovad |
| Kapseldamine (API-dega ümbritsemine) | Kiire, väikese riskiga, moderniseerib juurdepääsu tuuma puutumata | Tuum jääb pärandiks; lükkab edasi, mitte ei lahenda aluseks olevat riski |
| Jätmine nii nagu on (hoolitsemine) | Projektiriski pole; lühiajaliselt odavaim | Teadmus- ja platvormirisk jätkavad kogunemist; lõpuks sunnitud tegevus |

Põhiline kompromiss on ümberkujundamise kiirus versus rikke risk ja pärandsüsteemide moderniseerimine on valdkond, kus see vahetus on kõige ühepoolsem. „Kiire, puhas“ suure pauguga ümberkirjutus on miraaž, mis toodab korduvalt kõige aeglasema ja kalleima tulemuse: tühistatud programmi ja ikka moderniseerimata süsteemi. Järkjärgulised lähenemised tunduvad aeglasemad ja nõuavad kahe süsteemi paralleelset käitamist, kuid tarnivad väärtust kogu aeg, hoiavad riski väikese ja pööratavana ning on empiiriliselt usaldusväärne tee. Tõeline otsustusküsimus on stabiilse pärandsüsteemi veidi kauem hooldamise ja järkjärgulise asendamise alustamise vahel. Laske sellel valikul juhtida riskitrajektooril, eriti teadmusriskil, mitte ebamugavusel vana tehnoloogia ees.

## Küsimused meeskonnaga arutamiseks

1. **Kas teil on koht, kuhu panna marsruutimiskiht pärandsüsteemi ette, ja kui ei, siis mis oleks selle loomiseks vaja?** Kägistaja-viigipuu sõltub õmblusest: API lüüs, fassaad või puhverserver, mille kaudu saab ühe võimekuse korraga uuele teostusele suunata. Paljudel vanadel süsteemidel sellist õmblust pole, nii et esimene moderniseerimise juurdekasv on sageli lihtsalt pealtkuulamispunkti ehitamine ja seda tööd on lihtne alahinnata. Tooge praegune lõimimiskaart ja küsige, kus saaks liiklust võimekuse kaupa pealt kuulata ilma suure pauguga üleminekuta. Kui kuskil ei saa, võib alguskäik hoopis olla hargnemine abstraktsiooni kaudu sisemisel õmblusel. Ilma marsruutimiskihita pole järkjärgulist teed, mis on täpselt see, kuidas organisatsioonid tagasi ümberkirjutuse poole surutakse, mis tavaliselt ebaõnnestub.

2. **Kas olete oma omandi tegelikult riski-versus-väärtuse ruudustikule kandnud või juhib teie teekaarti see, milline süsteem tundub kõige vanem?** Peatükk nõuab, et moderniseerite esmalt kõrge riski ja suure väärtusega ning jätate teadlikult rahule stabiilsed, vähe muutuvad, hästi mõistetud süsteemid isegi siis, kui need on iidsed. Ilma selgesõnalise ruudustikuta voolab tähelepanu valjeima kaebuse või kõige vähem moodsa tehnoloogia poole ning tõelised ajapommid (kriitiline süsteem kahe pensionile lähedase hooldajaga) ootavad. Hinnake iga süsteemi ärikriitilisuse, tehnilise riski, muutmissageduse ja teadmusriski järgi, seejärel järjestage paremast ülanurgast. Tooge see ruudustik koosolekule ühise kaardina. Teadmusriskile väärib suurimat kaalu, sest see on ainus sisend, mis läheb ainult hullemaks ja mida ei saa tagasi osta, kui inimesed on lahkunud.

3. **Kui lähete üle, kuidas tõestate, et ainsatki kirjet ei kadunud ega muudetud, ja kes selle tõendi kinnitab?** Andmete migratsioon on koht, kus need projektid surevad, ja usaldus tuleb kooskõlastamisest: ridade arv, kontrollsummad ja äri kontrollkogusummad, mis vanas ja uues kokku langevad, pluss paralleelkäitamine, mis võrdleb väljundeid samadel sisenditel, kuni need ühtivad kõrge läveni. Toetuste või pearaamatu süsteemi puhul tähendab lahknevus alamakstud kodanikku või kaotatud senti, seega peab tõend rahuldama audiitorit, mitte ainult inseneri. Otsustage nüüd, milliseid kogusummasid kooskõlastate, milline usaldusläve käivitab ülemineku ja kui kaua käitate vana ja uut paralleelselt. Hoidke tagasipööramine kogu aeg saadaval ja minge üle viiludena, mitte korraga. Lahknevused, mida paralleelkäitamisel leiate, on tavaliselt dokumenteerimata pärandreeglid, mida peate säilitama, seega käsitlege igaüht avastusena, mitte ainult defektina.

4. **Millised teie pärandsüsteemid te hoiate ja millised aktiivselt asendate ning kes otsustas, kumb on kumb?** Peatükk tõmbab teadliku joone kohapeal stabiliseerimist väärt süsteemide (reeglite dokumenteerimine, iseloomustustestide lisamine, hooldajate ristkoolitus) ja järkjärgulist asendamist väärt süsteemide vahele ning need kaks nõuavad väga erinevat rahastust ja personali. Suure organisatsiooni jaoks on oht triiv: süsteem, mida nimetatakse „hoiame esialgu“, muutub vaikselt „hoiame igavesti“, kuni viimane hooldaja pensionile läheb ja valik tehakse teie eest kriisis. Vastukaalud on hoolduskulu ja platvormi vananemine ühel pool ning asendamise risk ja häiring teisel ning teadmusrisk peaks kaalu kallutama, sest see ainult halveneb. Tooge riski-versus-väärtuse ruudustik, iga süsteemi hooldajate arv ja pensionile jäämise horisont ning selgesõnaline omanik hoia-või-asenda otsusele. Ettevõtte ja riigi omandites nimetage iga süsteemi jaoks ülevaatuse rütm ja vastutav ametnik, sest klassifikatsioon, mida keegi uuesti ei vaata, on otsus, mida keegi ei tee.

5. **Kui juhtkond küsib täielikku ümberkirjutust, mis on teie püsiv vastus ja kas suudate näidata, mida järkjärguline tee esimese kolme kuuga tarnib?** Suur pauk ümberkirjutus on vaikimisi rikkerežiim, kuid seda rahastatakse ikka, sest puhast lehte on lihtne müüa ja kägistaja-viigipuud mitte. Suur meeskond vajab harjutatud vastust, et vaidlus võidetaks tõenditega, mitte sellega, kes ruumis on kõige vanem. Tõeline pinge on, et mõned platvormid on tõesti jätkusuutmatud ja ümberkirjutus on põhjendatud, seega vastus ei saa olla üldine keeldumine: see peab kaaluma, kas järkjärgulised õmblused veel eksisteerivad, vana platvormi elus hoidmise tegeliku kulu vastu. Tooge väärtus, mida järkjärguline esimene juurdekasv tarniks, võrreldavate ümberkirjutuste ajalooline rikkemäär ja iga pakutud ümberkirjutuse jaotus sõltumatult tarnitavateks osadeks. Riigis, kus tühistatud mitmeaastane programm põletab avalikku raha kõigi silme all, nõudke, et iga ümberkirjutus tarniks väärtust vara ja elaks üle poolel teel peatamise ilma täieliku kaotuseta.

6. **Kuidas jäädvustate oma vanimasse koodi lukustatud ärireeglid enne, kui inimesed, kes neid mõistavad, on läinud?** Suur osa pärandsüsteemi väärtusest on dokumenteerimata käitumine, mille on kogunud aastakümnete äärejuhud, regulatsioonid ja veaga ühilduvad parandused, ning see elab kahaneva pensionile minevate spetsialistide hulga peas, mitte ühes kirjalikus kirjes. Suurele organisatsioonile on see ainus risk, mida ei saa tagasi osta, kui inimesed on lahkunud, seega väärib see rahastust enne nähtavamat platvormitööd. Vastupull on, et teadmuse jäädvustamine (dokumenteerimine, iseloomustustestid, pöördprojekteerimine, ristkoolitus) tundub üldkuluna, mis midagi ei tarni, mistõttu see ongi edasi lükatud. Tooge inventuur, kes kannab kriitilist teadmust, kui lähedal nad lahkumisele on ja mis testikatvus kinnitab täna praegust käitumist. Reguleeritud ja avalikus keskkonnas käsitlege vanasse koodi kodeeritud seadusest tulenevaid reegleid vastavusvarana: nende vaikne kaotamine ei ole tehniline võlg, see on õiguslik kokkupuude.

## Sektori vaade

**Idufirma.** Teie pärand on teie enda kiirustades tehtud MVP, mitte suurarvuti: prototüüp, mis nüüd kannab tulu ja mida kõik kardavad puutuda. Ärge kirjutage seda ümber. Mähkige kõige hirmutavam moodul puhta liidese taha, lisage iseloomustustestid selle käitumise kinnitamiseks ja lõigake funktsionaalsus järk-järgult välja, nii et iga väike väljalase tarnib väärtust ja vähendab riski. Teil pole nullist ehitamiseks stardirada, seega on valikuvõimalus olulisem kui elegants.

**Väikeettevõte.** Teil pole moderniseerimismeeskonda ja eelarve on kitsas, seega on praktiline käik tavaliselt hoida töötav süsteem töötamas: jäädvustage, mida ainus seda mõistev inimene teab, viige see lähtekoodihaldusse paari automaattestiga ja toetuge tarnijale või pakendatud tootele, mitte eritellimusliku ümberehitusele. Raamistage otsus ostmise versus ehitamise kaudu ja eelistage ostmist, kui võimekus on hüviskaup. Kulutage oma piiratud vaev ainsale süsteemile, mille rike peataks ettevõtte, mitte sellele, mis lihtsalt tundub kõige vanem.

**Suurettevõte.** Probleem on portfelli mastaap: kümned süsteemid, paljud meeskonnad ja omandiülene teadmusrisk. Tehke ühine riski-versus-väärtuse hindamine, standardige järkjärgulised mustrid (kägistaja-viigipuu ja hargnemine abstraktsiooni kaudu) ning käsitlege andmete migratsiooni ja paralleelkäitamist esmaklassiliste distsipliinidena kooskõlastamisega, mida kõik usaldavad. Valitsege moderniseerimist pideva portfellina riskitrajektoori vastu, mitte kangelaslike projektide hajutusena, ning eelarvestage hoolitsus ja teadmuse jäädvustamine selgesõnaliselt, et ükski kriitiline süsteem ei sõltuks ühest pensionile minevast hooldajast.

**Riigisektor.** Aastakümnete jooksul kodeeritud seadusest tulenevad kohustused, hankereeglid ja kodanikuteenused, mida ei saa katkestada, teevad suure pauguga asendamise eriti ohtlikuks. Eelistage järkjärgulist kägistaja-viigipuu migratsiooni viilude kaupa üleminekuga, tõestage kooskõlastamise ja pika paralleelkäitamisega, et ainsatki kodaniku kirjet ei kaotatud ega valesti arvutatud, ning hoidke tagasipööramine kogu aeg saadaval. Hange peaks nõudma andmete porditavust ja ärireeglite avalikustamist, mitte läbipaistmatut tõlkimist, ning iga mitmeaastane programm peab tarnima auditeeritavat väärtust vara ja elama üle avaliku kontrolli, kui see poolel teel peatatakse.

## Näited

**Idufirma.** Kolmeaastase idufirma algsest MVP-st on saanud omaette pärand: kiirustades tehtud prototüüp, mis nüüd käsitleb päris tulu ja mida kõik kardavad puutuda. Ümberkirjutuse asemel mähib meeskond halvima mooduli puhta liidese taha, lisab iseloomustustestid selle praeguse käitumise kinnitamiseks ja viib funktsionaalsuse sellest paari kuu jooksul tükk-tükilt välja. Iga väike väljalase tarnib väärtust ja kahandab hirmutavat osa, nii et idufirma saab hooldatava süsteemi, panustamata ettevõtet nullist ümberehitusele, mida ta endale lubada ei saa.

**Suurettevõte.** Suur kindlustaja käitab poliisihaldust suurarvuti COBOL-süsteemis, mis on töökindel, kuid kallis muuta ja mida hooldab käputäis pensionile lähenevaid insenere. Ümberkirjutuse asemel mähib kindlustaja suurarvuti kaasaegsete API-dega ja rakendab kägistaja-viigipuud: uued pakkumise-ja-ostmise ning iseteeninduse võimekused ehitatakse kaasaegsele platvormile ja suunatakse fassaadi kaudu, samal ajal kui põhipoliisikirjed jäävad suurarvutisse. Paralleelselt dokumenteerib meeskond ärireegleid ja lisab COBOLi ümber [iseloomustustestid](https://en.wikipedia.org/wiki/Characterization_test). Mitme aasta jooksul liigub võimekus võimekuse järel suurarvutist välja, iga väljalase tarnib väärtust, kuni ülejäänud tuuma saab pensionile saata kindlustaja tingimustel, mitte kriisis.

**Riigisektor.** Sotsiaalkindlustusamet peab moderniseerima aastakümneid vana toetuste arvutamise süsteemi, mis maksab miljonitele kodanikele ja mida ei tohi katkestada ega valesti maksta. Pärast võrreldavate ebaõnnestunud programmide uurimist lükkab see suure pauguga asendamise tagasi. Selle asemel profileerib ja puhastab see andmed, ehitab automatiseeritud migratsiooni täieliku kooskõlastamisega kontrollkogusummade vastu ja käitab uut toetuste mootorit mitu kuud paralleelselt vanaga, andes mõlemale samad taotlused ja võrreldes iga arvutust, uurides iga lahknevust (mis sageli paljastab dokumenteerimata pärandreegleid, mida tuleb säilitada). Alles kui uus süsteem vastab vanale väga kõrge usaldusega, läheb see üle toetuseliigi kaupa, säilitades tagasipööramise kogu aeg. Kägistaja fassaad laseb kodanikel näha üleminekul ühte pidevat teenust.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Pärandsüsteemide moderniseerimisel on ebatavaline äriargument, sest suurim kulu on sageli *tegevusetuse* kulu ja suurim risk on moderniseerimisprojekt ise. Moderniseerimata jätmise kasvavad kulud on konkreetsed: kasvav hooldus ja litsentsimine vananevatel platvormidel, üha napimad ja kallimad spetsialistid, võimetus kiiresti uute regulatiivsete või teenusenõuetega kaasas käia ning kasvav kokkupuude katastroofilise rikkega, kui kedagi, kes süsteemi mõistaks, enam pole. Selle vastu on moderniseerimise kulu kõrge ja suure pauguna tehtuna kannab see tõeliselt suurt rikketõenäosust. Just seepärast loeb järkjärguline lähenemine ROI jaoks: see muudab ühe suure panuse väikeste seeriaks, millest igaüks toob väärtust tagasi ja mille saab peatada.

Esitage juhtkonnale argument valiku ümberraamistamisega. Küsimus ei ole „moderniseerida või mitte“. See on „moderniseerida järk-järgult nüüd või maksta eskaleeruvaid hoolduskulusid ja seista silmitsi sunnitud, suurema riskiga moderniseerimisega hiljem kriisis“. Kvantifitseerige status quo TCO (platvormi- ja litsentsikulud, napi oskuse preemia, taastamatu katkestuse riskiga kaalutud kulu) ja võrrelge seda etapiviisilise programmiga, mis vähendab riski ja kulu iga juurdekasvuga, hoides samal ajal teenuse töös. Otsustavalt nõudke, et iga pakutud ümberkirjutus oleks struktureeritud väärtust vara ja sageli tarnima. Programm, mis ei tarni kolm aastat midagi ja mille saab tühistada täieliku kaotusega, ei ole investeering; see on hasartmäng. Tugevaim ROI argument kägistaja lähenemise kasuks on valikuvõimalus: väärtus tarnitakse pidevalt ja organisatsioon saab igal hetkel kurssi kohandada.

## Antimustrid ja lõksud

- **Suur pauk ümberkirjutus.** Mitmeaastane kõik-või-mitte-midagi asendamine, mis ei tarni väärtust enne lõppu ja tühistatakse sageli suure kuluga.
- **Ümberkirjutamine mõistmata.** Koodi asendamine, mille ärireegleid pole kunagi dokumenteeritud, vaikselt äärejuhtude mahajätmine, millest päris kasutajad ja seadused sõltuvad.
- **Andmete alahindamine.** Andmete migratsiooni käsitlemine järelmõttena, kui see on projekti raskeim ja riskantsem osa.
- **Paralleelkäitamise vahelejätmine.** Uuele süsteemile üleminek ilma paralleelse võrdluseta, lahknevuste avastamine alles pärast seda, kui need mõjutavad päris inimesi.
- **Automaattõlge lahendusena.** COBOLi masintõlkimine kaasaegsesse keelde ja uskumine, et töö on tehtud, toodetes arusaamatut koodi, mis taasloob vana loogika sõna-sõnalt.
- **Moderniseerimine vanuse, mitte riski järgi.** Vaeva kulutamine vanadele, kuid stabiilsetele süsteemidele, samal ajal kui suure riski ja suure muutmissagedusega süsteemid ootavad.
- **Teadmuse kaotamine.** Viimaste hooldajate pensionile laskmine ärireegleid jäädvustamata ja iseloomustustesti lisamata.
- **Tagasipööramise puudumine.** Üleminek ilma tagasiteeta, kui uus süsteem käitub päris koormuse ja päris andmetega valesti.

## Küpsusmudel

- **Tase 1: algatamine.** Pärandsüsteeme kardetakse ja need on külmutatud; muutust väldetakse. Inventuuri ega riskihinnangut pole. Moderniseerimine, kui seda üldse üritatakse, on juhuslik kõik-või-mitte-midagi ümberkirjutus, mida ajab frustratsioon. Teadmus elab mõnes pensionile minevas peas, midagi pole kirja pandud.
- **Tase 2: arendamine.** Mõnel meeskonnal on inventuur ja ligikaudne arusaam riskist ning paar pärandsüsteemi on juurdepääsuks API-dega mähitud. Järkjärgulised mustrid on teada, kuid rakendatud ebaühtlaselt ja mõtlemine triivib ikka suure pauguga ümberkirjutuste poole. Andmete migratsiooni üritatakse, kuid alahinnatakse, ning praktika varieerub meeskonniti tohutult.
- **Tase 3: standardimine.** Süsteemid on prioriseeritud riski ja väärtuse järgi dokumenteeritud organisatsiooniülese meetodi alusel. Järkjärgulised mustrid (kägistaja-viigipuu, hargnemine abstraktsiooni kaudu) on jõustatud vaikeväärtus ja iga moderniseerimine järgib standardset käsiraamatut. Andmete migratsioon on planeeritud, kooskõlastatud vaev paralleelkäitamisega enne üleminekut ning teadmuse jäädvustamine ja iseloomustustestid on nõutav, mitte valikuline praktika.
- **Tase 4: juhtimine.** Moderniseerimist mõõdetakse ja juhitakse andmetega. Omandil on lähtetasemed: hooldajate arv ja pensionile jäämise horisont süsteemi kohta, iseloomustustestide katvus, migratsiooni kooskõlastamise läbimismäärad, paralleelkäitamise lahknevuste arv ja väärtus juurdekasvu kohta, kõik jälgitud sihtide suhtes. Hoia-või-asenda otsused ja ülemineku jätka-või-peata otsused tehakse selle tõendi põhjal ning süsteem, mis triivib üle oma teadmusriski läve, käivitab tegutsemise, mitte ei oota kriisi.
- **Tase 5: orkestreerimine.** Moderniseerimine on pidev, lõimitud ärilise ja riskiplaneerimisega ning kohanduv. Portfelli tasakaalustatakse ümber riskitrajektoori (eriti teadmusriski) nihkudes, järkjärguline asendamine on rutiinne ja draamavaba, iga juurdekasv tarnib väärtust ja on pööratav ning organisatsioon juhib tempot teadlikult. Iga migratsiooni õppetunnid toituvad tagasi ühisesse käsiraamatusse, nii et kogu omand paraneb aja jooksul.

## Arutelumõtted

1. Mitu inimest suudab teie kriitilisimat pärandsüsteemi veel hooldada ja kui lähedal nad lahkumisele on?
2. Kus ahvatleb teid suure pauguga ümberkirjutus ja millist väärtust võiks järkjärguline lähenemine selle asemel esimese kolme kuuga tarnida?
3. Kui hästi on teie vanimates süsteemides olevad ärireeglid dokumenteeritud ja mis neist saab, kui kood asendatakse?
4. Kas olete profileerinud andmeid, mida peaksite migreerima, ja kas teate, kui määrdunud ja põimunud need tegelikult on?
5. Millistele vanadele, kuid stabiilsetele süsteemidele kulutate moderniseerimisenergiat, mille võiksite turvaliselt rahule jätta?
6. Kas suudaksite oma uut süsteemi vanaga paralleelselt käitada ja tõestada, et need ühtivad, enne kui üle lähete?

## Põhijäreldused

- Pärand tähendab väärtuslikku ja fundamentaalset; austage ja mõistke süsteemi enne selle muutmist.
- Moderniseerige järk-järgult kägistaja-viigipuu ja hargnemisega abstraktsiooni kaudu, tarnides väärtust pidevalt ja hoides iga muudatuse väikese ja pööratavana.
- Käsitlege suurt pauku ümberkirjutust vaikimisi rikkerežiimina; hoidke see tõeliselt jätkusuutmatute platvormide jaoks ja isegi siis jaotage see.
- Prioriseerige riski ja väärtuse (eriti teadmusriski), mitte vanuse järgi; mõnda vana süsteemi on parem hooldada, mitte asendada.
- Andmete migratsioon ja paralleelkäitamine on vaeva süda; profileerige, kooskõlastage, käitage paralleelselt ja säilitage tagasipööramine.
- Tugevaim äriargument on valikuvõimalus: järkjärguline moderniseerimine muudab ühe suure riskantse panuse paljudeks väikesteks väärtust tagastavateks.

## Viited ja lisalugemine

- Michael Feathers, *Working Effectively with Legacy Code*
- Martin Fowler, „StranglerFigApplication“ ja „BranchByAbstraction“
- Sam Newman, *Monolith to Microservices*
- Nicholas Carr / tööstusuuringud suurarvuti ja COBOLi sõltuvuse kohta (kontekst pärandomandite mastaabi kohta)
- Robert Annett, *Working with Legacy Systems*
- Eric Evans, *Domain-Driven Design* (korruptsioonivastane kiht)
- Gregor Hohpe, *Enterprise Integration Patterns* ja *The Software Architect Elevator*
- Standish Group *CHAOS Report* (tõendid suurte projektide ja ümberkirjutuste rikkemäärade kohta)
