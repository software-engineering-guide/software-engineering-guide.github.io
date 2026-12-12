# 10.7 Agiilne

## Ülevaade ja motivatsioon

[Agiilne](https://en.wikipedia.org/wiki/Agile_software_development) on mõtteviis tarkvara (ja väärtuse) tarnimiseks iteratiivselt, järkjärgult ja tihedas koostöös inimestega, kes seda kasutavad. Kodifitseeritud 2001. aasta *Manifestis agiilse tarkvaraarenduse kohta*, mõistetakse seda kõige paremini mitte protsessina, vaid **väärtuste ja põhimõtete** kogumina: eelistage indiviide ja suhtlust, töötavat tarkvara, koostööd kliendiga ja muutustele reageerimist plaanirohkete, lepinguriohkete, dokumentatsioonirohkete vaikeväärtuste ees, mis olid enne. Raamistikud nagu [Scrum](https://en.wikipedia.org/wiki/Scrum_(software_development)), [Kanban](https://en.wikipedia.org/wiki/Kanban_(development)) ja [äärmuslik programmeerimine](https://en.wikipedia.org/wiki/Extreme_programming) (XP) on selle mõtteviisi *teostused*. Need on kasulikud lähtepunktid, kuid mitte mõtteviis ise. See peatükk täiendab peatükki 1.4 (töötamisviisid, mis annab meetoditest laia ülevaate), minnes sügavale just Agiilse juurde.

Agiilset ajab sama jõud, mis animeerib avastus- ja tarnetorustikke (peatükid 11.1–11.2): tarkvara nõudeid *avastatakse*, neid ei teata ette täielikult, ja maailm muutub kiiremini, kui pikk plaan suudab neelata. Suure paugu, kõik-planeeri-kõigepealt tarne toodab korduvalt süsteeme, mis on hilinenud, eelarvet ületanud ja, mis kõige hullem, valed, sest kogu õppimine saabub lõpus, kui tegutseda on kõige kallim. Agiilse põhiline panus on lihtne: lühikesed tsüklid päris, töötava tarkvara ehitamisest ja päris tagasiside saamisest võidavad pikki spekulatsioonitsükleid. Hästi tehtuna vähendab see riski pidevalt, mitte ei lükka seda edasi.

Suurte meeskondade, ettevõtete ja valitsuse jaoks on Agiilne nii võimas kui sageli moonutatud. Ettevõtted võtavad selle kasutusele sadade meeskondade üle ja taandavad selle sageli rituaaliks („me teeme nüüd päevakoosolekuid“), muutmata, kuidas otsuseid tehakse või kuidas väärtust mõõdetakse. Valitsus on Agiilse tahtlikult omaks võtnud, sest iteratiivne, kasutajakeskne tarne vähendab näidatavalt suurte avalike programmide riski: U.S. Digital Service ja selle *Digital Services Playbook*, Ühendkuningriigi Government Digital Service ja Service Standard ning agiilsed hankereformid tekkisid osaliselt vastuseks kõrge profiiliga [koskmudeli](https://en.wikipedia.org/wiki/Waterfall_model) ebaõnnestumistele. Auhind on päris. Nii on ka „agiilne ainult nime poolest“ rikkeviis.

## Põhiprintsiibid

- **Väärtustage Manifesti nelja väärtust** (inimesed, töötav tarkvara, koostöö ja reageerimisvõime) protsessiartefaktide ees.
- **Tarnige töötavat tarkvara sageli** väikeste järkudena; töötav tarkvara on edenemise peamine mõõdik.
- **Võtke muutus vastu**, isegi hilja; kohanemisvõime on omadus, mitte rike.
- **Ehitage ümber motiveeritud, volitatud, isekorralduvate meeskondade.**
- **Tehke pidevalt koostööd kasutajate ja sidusrühmadega.**
- **Mõelge tagasi ja parandage** regulaarse tempoga.
- **Hoidke inimlikku tempot** ja tehnilist tipptaset: kiirus ilma oskuseta variseb kokku.

## Soovitused

### Ankurdage väärtustele ja põhimõtetele, mitte tseremooniatele

Kõige olulisem Agiilse soovitus on alustada *miks*-ist. Meeskond, kes peab päevakoosolekut, sprindi ülevaadet ja tagasivaadet, kuid ikka kohustub fikseeritud skoobile fikseeritud kuupäeval, peidab halvad uudised ega muuda iial plaani, ei ole agiilne. See on koskmudel koosolekutega. Kasutage kaheteistkümmet põhimõtet tõelise agiilsuse kontrollnimekirjana. Kas tarnite töötavat tarkvara sageli? Kas saate järgmisel iteratsioonil muutust vastu võtta? Kas meeskond otsustab, *kuidas* tööd teha? Kas klient on tegelikult ahelas? Kui tseremooniad ei tooda neid tulemusi, parandage tulemusi, mitte tseremooniaid.

### Valige raamistik lähtepunktina, mitte religioonina

Valige raamistik, mis töö jaoks sobib, ja kohandage seda:

- **Scrum:** ajapiiratud sprindid, prioriseeritud mahajäämus ja määratletud rollid (tooteomanik, scrum master, arendajad). Hea funktsioonide tarnimiseks selge tooteomanikuga; nõrk, kui töö on tugevalt katkestustepõhine.
- **Kanban:** pidev voog selgesõnaliste pooleliolevate tööde piirangute ja tõmbesüsteemiga. Hea toe, operatsioonide ja ettearvamatu saabumise jaoks (ning otseselt maandatud voo- ja järjekorrateoorias, vt peatükke 11.2, 11.3). Pooleliolevate tööde piiramine lühendab ooteaega ([Little'i seadus](https://en.wikipedia.org/wiki/Little%27s_law)).
- **Äärmuslik programmeerimine (XP):** inseneeriapraktikad, sealhulgas [testidest juhitud arendus](https://en.wikipedia.org/wiki/Test-driven_development), [paaristöö](https://en.wikipedia.org/wiki/Pair_programming), [pidev integreerimine](https://en.wikipedia.org/wiki/Continuous_integration), refaktoreerimine, väikesed väljalasked. Tehniline selgroog, mis teeb iga raamistiku jätkusuutlikuks.
- **Scrumban** ja segud: pragmaatilised kombinatsioonid, milleni paljud küpsed meeskonnad koonduvad.

Raamistikud on tellingud. Hoidke seda, mis aitab, jätke see, mis ei aita, ja ärge iial laske „raamistik ütleb nii“ üle kirjutada „põhimõtted ütlevad miks“.

### Nõudke tehnilist tipptaset

Agiilne ilma inseneeridistsipliinita laguneb kiiresti hooldamatu koodi kiireks tootmiseks, „tumedaks scrumiks“, kus meeskonnad sprindivad end vigade ja [tehnilise võla](https://en.wikipedia.org/wiki/Technical_debt) tõrvaauku. XP praktikad ei ole valikulised lisad. Pidev integreerimine (peatükk 8.1), automaattestimine (peatükk 2.4), refaktoreerimine, tüvepõhine arendus (peatükk 2.6) ja puhas kavand (peatükk 2.2) on need, mis lasevad meeskonnal tarkvara odavalt muutma jätkata, mis ongi kogu agiilsuse eeldus. Jätkusuutlik tempo loeb samal põhjusel: läbipõlenud meeskonnad ei suuda hoida kvaliteeti ega reageerimisvõimet.

### Skaleerige ettevaatlikult ja eelistage de-skaleerimist

Skaleerimisraamistikud, nagu SAFe (Scaled Agile Framework), LeSS, Nexus ja Scrum@Scale, koordineerivad paljusid meeskondi ühiste eesmärkide poole. Need võivad aidata, kuid kannavad hoiatust (kajastades peatükki 1.4): rasked skaleerimisraamistikud toovad sageli tagasi just selle käsu-ja-kontrolli, plaanirohke üldkulu, mida Agiilne pidi eemaldama. Enne suure raamistiku kasutuselevõttu proovige *de-skaleerimist*. Korraldage end ümber sõltumatute, vooga joondatud meeskondade selge omandi ja minimaalsete meeskondadevaheliste sõltuvustega (peatükk 1.2), nii et vajate esiteks vähem koordineerimismehhanisme. Kus koordineerimine on tõeliselt vajalik, lisage kõige kergem struktuur, mis töötab, ja siduge see tulemustega (OKR-id, eesmärgid ja võtmetulemused, peatükk 11.1), mitte väljundiga.

### Tehke agiilsus päriseks ettevõttes ja valitsuses

Kohanduv tarne ja institutsionaalsed piirangud saavad koos eksisteerida, kuid see nõuab tahtlikku kavandamist:

- **Hübriidne valitsemine:** kohanduv tarnetuum ennustava rahastuse/vastavuse kesta sees (peatükk 10.6), nii et iteratsioon rahuldab järelevalvet, mitte ei võitle sellega.
- **Agiilne hange:** modulaarsed, tulemuspõhised lepingud ja lühemad järgud ühe fikseeritud skoobiga megalepingu asemel; siin avaliku sektori Agiilne kõige sagedamini õnnestub või ebaõnnestub.
- **Vastavus käigu pealt:** ehitage audit, ligipääsetavus (peatükk 5.3) ja turve (peatükk 4.1) järku sisse automatiseerimise ja sobivusfunktsioonide kaudu (automaatsed kontrollid, mis pidevalt verifitseerivad arhitektuurseid ja kvaliteediomadusi; peatükid 8.5, 1.6), mitte hilise värava kaudu.
- **Päris kasutajajuurdepääs:** raskeim ja kõige olulisem. Meeskonnad vajavad tõelist kontakti kodanike või klientidega, mida hanke- ja turbereeglid sageli takistavad.

### Parandage pidevalt ja mõelge seda tõsiselt

Tagasivaade on Agiilse parenduse mootor ja see on väärtusetu, kui see ei too muutust. Käitage tagasivaateid, mis genereerivad väikese arvu konkreetseid, omatud tegevusi, ja tegelikult lõpetage need enne järgmist. Mõõtke tulemusi (kas muudatus liigutas võtmetulemust? vt peatükki 11.1) ja voogu (kas ooteajad lühenevad? vt peatükke 11.2, 11.3). Ärge mõõtke kiirust (velocity): see on mahutavuse signaal, mis muutub valeks hetkel, kui kasutate seda tootlikkuse sihina.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| **Agiilne (kohanduv)** | Kiire tagasiside; neelab muutust; varane, pidev väärtus | Raskem fikseerida skoopi/kulu ette; nõuab kaasatud klienti ja distsipliini |
| **Koskmudel (ennustav)** | Ennustatav skoop; lepingu-/auditisõbralik | Hiline tagasiside; suure paugu risk; halb sobivus ebakindlate nõuetega |
| **Scrum** | Tempo, rollid, fookus; laialt mõistetud | Tseremoonia üldkulu; vaevleb katkestustepõhise tööga |
| **Kanban** | Voog, WIP-piirangud, paindlik; suurepärane operatsioonidele | Vähem struktuuri; vajab distsipliini piirangute hoidmiseks |
| **Raske skaleerimine (SAFe)** | Koordineerib paljusid meeskondi; tuttav suurtele organisatsioonidele | Võib tuua tagasi käsu-ja-kontrolli; tseremooniarohke |
| **De-skaleerimine / meeskonna autonoomia** | Vähem koordineerimise üldkulu; kiiremad meeskonnad | Nõuab madalat seotust ja tugevat platvormi/omandit |

Määrav pinge on **kohanemisvõime versus ennustatavus** ja klassikaline valesti lugemine on, et Agiilne tähendab „ilma plaanita“. Seda see ei tähenda. See tähendab pidevat planeerimist ja kohustumist *tulemuste ja tempo* osas, lastes *skoobil* painduda. Teine korduv lõks on käsitleda Agiilset *ainult* protsessina (tseremooniad) või *ainult* inseneeriana (XP). See vajab mõlemat.

## Küsimused meeskonnaga arutamiseks

1. **Kas teie ettevõtte või valitsuse kontekstis on teie lepingud modulaarsed ja tulemuspõhised või on tarne lukustatud ühe fikseeritud skoobiga megalepingu sisse?** Agiilne hange on koht, kus avaliku sektori agiilsus kõige sagedamini õnnestub või ebaõnnestub, sest üksainus fikseeritud hinnaga, fikseeritud skoobiga leping sunnib koskmudelit olenemata sellest, kuidas tarnemeeskonnad oma koosolekuid nimetavad. Modulaarsed, tulemuspõhised lepingud lühemate järkudega lasevad skoobil painduda väärtusliku tuumani fikseeritud rahastuse sees, mis on täpselt muster kaasaegsete avaliku sektori õnnestumiste taga ja vastumürk varasematele suure paugu ebaõnnestumistele. Tooge tõendid: vaadake oma praeguseid lepinguid ja küsige, kas tarnijale makstakse näidatud töötava tarkvara eest või aastaid tagasi allkirjastatud fikseeritud skoobi eest. Vastus peaks kujundama, kuidas oma järgmist hanget struktureerite, palju rohkem kui see, millise raamistiku teie meeskonnad sisemiselt kasutusele võtavad. Te ei saa olla tarnes kohanduv, kui teie leping nõuab kauget, kõik-või-mitte-midagi kasutuselevõttu.

2. **Kas audit, ligipääsetavus ja turve on ehitatud igasse järku automatiseerimisega või kinnitatud hilise väravana?** Vastavus käigu pealt on see, mis lubab kohanduval tarnel institutsionaalsete piirangutega koos eksisteerida: ehitage kontrollid järku automatiseerimise ja sobivusfunktsioonide kaudu, mitte säästke neid väljalaskeeelseks kiirustamiseks. Hiline vastavusvärav toob tagasi suure paugu riski, mida Agiilne on olemas eemaldamiseks, sest kallid probleemid ilmnevad lõpus, kui neid on kõige raskem parandada. Tooge tõendid: oma viimase järgu puhul kontrollige, kas ligipääsetavust, turvet ja auditi tõendeid verifitseeriti automaatselt torustikus või lükati käsitsi ülevaatusele enne käivitust. Vastus peaks suruma need omadused pidevatesse automaatsetesse kontrollidesse, nii et järelevalvet rahuldab ehitamise toiming, mitte eraldi faas. See hoiab ka reguleeritud programmi ausana auditite vahel, mitte ainult nädalatel enne ühte.

3. **Kuidas te teaksite, kas teie meeskonnad sprindivad tehnilisse võlga ja mis kaitseb jätkusuutlikku tempot käivitussurve all?** Agiilne ilma inseneeridistsipliinita laguneb tumedaks scrumiks, kus meeskonnad sprindivad kiiresti vigade ja hooldamatu koodi tõrvaauku, ning läbipõlenud meeskonnad ei suuda hoida kvaliteeti ega reageerimisvõimet. XP praktikad (pidev integreerimine, automaattestimine, refaktoreerimine, tüvepõhine arendus) on need, mis lasevad meeskonnal tarkvara odavalt muutma jätkata, mis ongi kogu agiilsuse eeldus, seega need ei ole valikulised lisad, mida maha müüa, kui kuupäev kerkib. Tooge tõendid: jälgige, kas ooteajad lühenevad või pikenevad, kas vigade määrad tõusevad ja kas meeskond töötab vaikselt pikemaid tunde iga sprindi tabamiseks. Vastus peaks tegema tehnilise tipptaseme ja inimliku tempo vaieldamatuks, sest kiirus, mis on ostetud oskuse ohverdamisega, variseb kokku mõne iteratsiooniga. Mõõtke voogu ja tulemusi, iial kiirust sihina, sest hetk, mil teete mahutavuse signaali tootlikkuse eesmärgiks, muutub see valeks.

4. **Kas enne raske skaleerimisraamistiku järele haaramist olete proovinud vähendada meeskondadevahelisi sõltuvusi, mis loovad koordineerimise vajaduse esiteks?** See loeb suure organisatsiooni jaoks kõige rohkem, sest refleks, kui paljud meeskonnad peavad koos tarnima, on osta raamistik nagu SAFe, LeSS või Scrum@Scale, ja raske skaleerimismehhanism toob sageli salaja tagasi käsu-ja-kontrolli, plaanirohke üldkulu, mida Agiilne on olemas eemaldamiseks. Konkureeriv kaalutlus on päris: mõni koordineerimine on tõeliselt vajalik ning de-skaleerimine sõltumatuteks, vooga joondatud meeskondadeks nõuab madalat seotust, selget omandit ja piisavalt küpset platvormi, et meeskonnad saaksid ise teenindada, mida teil veel ei pruugi olla. Tooge arutelule tõendid: kaardistage tegelikud sõltuvused, mis sunnivad meeskondi üksteist ootama, ja küsige, mitu neist elaks üle meeskonnapiiride ja teenuseomandi tahtliku ümberkavandamise. Ettevõtte ja valitsuse programmides, kus kümnete meeskondade organisatsioonikaart on tavaline, on aus küsimus, kas lisate koordineerimisstruktuuri, et kompenseerida arhitektuuri ja meeskonnakavandit, mida võiksite selle asemel lihtsustada, nii et vajate üldse vähem koordineerimist.

5. **Kas teie meeskondadel on tõeline, korduv kontakt kodanike või klientidega, kelle jaoks nad ehitavad, või saabub tagasiside vahendajate kaudu filtreeritult?** Kliendikoostöö on üks Manifesti neljast väärtusest ja iteratsioonid, millel puudub päris kasutajakontakt, optimeerivad vaikselt vale asja, mis on kõige kallim rike, mida Agiilne peaks ennetama. Pinge on, et otsest juurdepääsu on mastaabis raske korraldada ja seda takistavad sageli just need hanke-, privaatsus- ja turbereeglid, mida suured ja avalikud organisatsioonid peavad austama, seega lihtne tee on asendada vahendaja: ärianalüütik, sidusrühmade komitee või eelmise kvartali uuringuslaid. Tooge tõendid: oma viimaste järkude puhul lugege, mitu valideeriti päris kasutajaga, kes tarkvara tegelikult kasutas, ja mitu toetus kellegi arvamusele selle kohta, mida kasutajad tahavad. Valitsusteenuse puhul lisage, kas teie kasutatavuse testimine jõudis kõige enam mõjutatud inimesteni, sealhulgas abitehnoloogia kasutajate ja madala digiusaldusega inimesteni, sest avalik teenus, mis töötab ainult enesekindlale enamusele, on oma vastutuskohustuse täitmata jätnud, isegi kui iga tseremoonia käis ajakava järgi.

6. **Kas teie meeskondi rahastatakse ja juhitakse tulemuste ja tempo ümber või fikseeritud skoobi ümber, mis sunnib vaikselt koskmudelit tseremooniate taha?** See on vahe tõelise agiilsuse ja võlts-agiilse vahel ning see otsustatakse meeskonnast kõrgemal, selles, kuidas raha vabastatakse ja kuidas edu raporteeritakse, mitte selles, kas päevakoosolekuid peetakse. Konkureeriv tõmme on, et rahandus-, portfelli- ja järelevalvefunktsioonid on ehitatud kinnitama fikseeritud skoopi fikseeritud eelarve vastu aastaid ette ning palve rahastada tulemust paindliku skoobiga tundub kontrolli kaotusena, millele nad vastu panevad. Tooge tõendid: jälgige, kuidas praegust algatust rahastati ja mille kohta see raporteerib, ning kontrollige, kas meeskondi mõõdetakse tarnitud tulemuste ja voo põhjal või lugude punktide ja kaua tagasi allkirjastatud skoobi järgimise põhjal. Ettevõtte ja valitsuse seadetes siduge see otse rahastuse ja vastavuse kestaga (peatükk 10.6): kui raha on kohustatud kauge, kõik-või-mitte-midagi kasutuselevõtu jaoks, ei saa meeskonnad olla kohanduvad, olenemata sellest, kui ustavalt nad rituaale sooritavad, ja parandus kuulub valitsemismudelile, mitte tarnemeeskondadele.

## Sektori vaade

**Idufirma.** Elage väärtusi ja jätke raamistikuvaidlus vahele. Tarnige iga nädal päris kasutajatele töötav viil, istuge asutajatele ja varastele klientidele piisavalt lähedal, et tagasiside saabuks iga päev, ning võtke suunamuutus vastu hetkel, kui tõendid ütlevad, et praegune panus on vale. Teie napim ressurss on inseneeria tähelepanu, seega kaitske tehnilist tipptaset (pidev integreerimine, automaattestid, tüvepõhine arendus) isegi käivitussurve all, sest see distsipliin hoiab teid võimelisena järgmisel nädalal odavalt suunda muutma.

**Väikeettevõte.** Ilma agiilse treenerita ja kitsa eelarvega käsitlege Agiilset käputäie harjumusena, mitte transformatsiooniprogrammina, mida mehitate: lühike iganädalane tsükkel, nähtav tahvel pooleliolevate tööde piirangutega ja üks konkreetne parandus iga nädal, mille te tegelikult lõpetate. Toetuge Kanbanile, mis vajab vähe tseremooniat ja sobib katkestustepõhise tööga, ning võtke kasutusele praktikad, mis on juba ostetud tööriistadesse sisse ehitatud, selle asemel et seada üles raske protsess. Hinnake pingutust selle järgi, kas tarnite klientidele kasulikku tarkvara sagedamini, mitte selle järgi, kui lähedalt te Scrumi jäljendate.

**Suurettevõte.** Probleem on paljude meeskondade koordineerimine käsu-ja-kontrolli tagasi toomata. Eelistage de-skaleerimist, see tähendab meeskondadevaheliste sõltuvuste vähendamist vooga joondatud meeskonnakavandi ja kindla platvormi kaudu, enne kui võtate kasutusele raske skaleerimisraamistiku. Rahastage ja juhtige tulemuste (OKR-id) ja tempo, mitte fikseeritud aastase skoobi ja lugude punktide ümber, tehke XP-stiilis inseneeriapraktikad vaieldamatuks üle meeskondade ning hallake tarnet portfellina voomõõdikute ja tulemusmõõdikutega, nii et rühmad paranevad tõenditel, mitte rituaalil.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad iga valikut. Struktureerige modulaarsed, tulemuspõhised lepingud lühemate järkudega ühe fikseeritud skoobiga megalepingu asemel, sest agiilne hange on koht, kus avaliku sektori agiilsus kõige sagedamini õnnestub või ebaõnnestub. Ehitage audit, ligipääsetavus ja turve igasse järku automatiseerimisega, nii et järelevalvet rahuldab ehitamise toiming, avaldage edenemine ja avaliku väärtuse tõendid järelevalveasutustele ning võidelge iga iteratsiooni jaoks päris juurdepääsu eest kodanikele (sealhulgas abitehnoloogia kasutajatele), sest see on piirang, mis kõige sagedamini läbirääkimistel ära kaob.

## Näited

**Idufirma.** Viie inimesega idufirma jätab tseremooniavaidluse vahele ja elab Agiilse väärtusi otse. See tarnib iga nädal päris kasutajatele töötava viilu, istub asutajatele ja varastele klientidele piisavalt lähedal, et tagasiside saabub iga päev, ning võtab suunamuutuse järgmisel nädalal vastu, kui tõendid ütlevad, et praegune panus on vale. Meeskond keeldub vahetamast tehnilist tipptaset kiiruse vastu, seega on pidev integreerimine, automaattestid ja tüvepõhine arendus vaieldamatud isegi käivitussurve all, ja iga reede tagasivaade toodab ühe konkreetse muudatuse, mille meeskond tegelikult lõpetab enne järgmist. See ei jälgi iial kiirust sihina, mõõtes selle asemel, kas tarnitud töö liigutas aktiveerimist ja kas ooteajad lühenevad.

**Suurettevõte.** Telekomi 60-meeskonnaline transformatsioon „teeb algul Scrumi“, kuid parandust ei näe. Meeskonnad saavad ikka fikseeritud aastase skoobi ja raporteerivad kiirusest. Lähtestus keskendub uuesti põhimõtetele: kvartaalsed OKR-id asendavad funktsioonimandaate, meeskonnad korraldatakse ümber meeskondadevaheliste sõltuvuste vähendamiseks (de-skaleerimine) ning XP praktikad (CI, TDD, tüvepõhine arendus) tehakse vaieldamatuks. Ooteajad lühenevad, vead vähenevad ja, mis kõige olulisem, äri hakkab mõõtma tulemusi, mitte lugude punkte, ühendades agiilse tarne avastustorustikuga (peatükk 11.1).

**Riigisektor.** Digiteenuse meeskond ehitab kodanikele suunatud toetustaotluse uuesti ümber, kasutades Agiilset hübriidse valitsemise kestas: kahenädalased järgud, mis tarnivad töötavat, kasutajatega testitud tarkvara; ligipääsetavus ja turve ehitatud igasse järku; ning modulaarne hange, mis asendab ühe fikseeritud hinnaga lepingu. Päris kasutatavuse testimine kodanikega (sealhulgas abitehnoloogia kasutajatega) iga iteratsioon tabab probleeme, mille vana koskmudeli protsess oleks tarninud. Programm tarnib kasutatava teenuse vara ja näitab järelevalveasutustele mõõdetavat avalikku väärtust. See on muster kaasaegsete avaliku sektori õnnestumiste taga ja vastumürk varasematele suure paugu ebaõnnestumistele.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Agiilse tulu tuleb **riski vähendamisest ja kiiremast väärtuse realiseerimisest**. Töötava tarkvara varase ja sagedase tarnimisega muudavad meeskonnad ebakindluse pidevalt tõenditeks, tabades vale-asi ja see-ei-tööta rikked, kui need on odavad, mitte kauges, kallis kasutuselevõtus. Kaasaegse tarne taga olev uuring (DORA, [DevOps Research and Assessment](https://en.wikipedia.org/wiki/DevOps_Research_and_Assessment), leiud peatükis 11.2) näitab, et praktikad, mida Agiilne propageerib (väikesed partiid, sagedased väljalasked, kiire tagasiside, tehniline tipptase), korreleeruvad parema tarne *ja* stabiilsuse *ja* organisatsiooni jõudlusega. Varased järgud hakkavad ka väärtust varem tagasi tooma, parandades ROI ajastust ja kogusuurust võrreldes suure paugu väljalasega, mis ei tooda midagi kuni lõpuni.

[Omamise kogukulu](https://en.wikipedia.org/wiki/Total_cost_of_ownership) osas alandab Agiilne muutmise kulu süsteemi eluea jooksul, tingimusel et inseneeridistsipliin on päris. Selle domineeriv risk on *võlts-agiilne*: tseremoonia ilma põhimõtte või oskuseta, mis lisab koosolekute üldkulu, tarnides samal ajal mitte ühtegi kasu, ja võib olla hullem kui aus koskmudel. Seega on äriloo tingimuslik. ROI on kõrge, kui võtate Agiilse kasutusele mõtteviisi-pluss-inseneeriana, ja ligikaudu null (või negatiivne), kui võtate selle kasutusele rituaalina. Esitage juhtumit juhtkonnale, raamistades Agiilset pideva riski vähendamise ja tulemuste mõõtmisena, mitte „kiiremaks minemisena“, ning nõudes, et investeering hõlmaks tehnilisi praktikaid, mitte ainult uusi koosolekuid.

## Antimustrid ja lõksud

- **Võlts / lasti-kultuse agiilne:** tseremooniaid sooritatakse, samal ajal kui otsused, rahastus ja mõtteviis jäävad koskmudeliks.
- **Kiirus tootlikkusena:** mahutavuse hinnangu muutmine sihiks, mis rikub seda ([Goodharti seadus](https://en.wikipedia.org/wiki/Goodhart%27s_law)).
- **Tume scrum:** sprintimine ilma tehnilise tipptasemeta hooldamatusse, vigu täis koodi.
- **Tagasivaated ilma muutuseta:** mõtisklus, mis ei too lõpetatud tegevusi.
- **Fikseeritud skoop *ja* kuupäev *ja* kulu:** selle nimetamine agiilseks, samal ajal kui kvaliteet vaikselt survet neelab.
- **Puuduv klient:** päris kasutajatagasisidet pole, seega iteratsioonid optimeerivad vale asja.
- **Raamistiku kummardamine:** „SAFe/Scrum ütleb nii“ kirjutab üle põhimõtted ja meeskonna otsustusvõime.
- **Skaleerimine enne de-skaleerimist:** raskete koordineerimisraamistike lisamine sõltuvuste vähendamise asemel.

## Küpsusmudel

- **Tase 1, algatamine.** Koskmudel või ad hoc tarne; suure paugu väljalasked; töö on reaktiivne ja plaanirohke, iteratiivset tagasisidet pole ja ühist arusaama, miks Agiilne võiks aidata.
- **Tase 2, arendamine.** Mõned meeskonnad võtavad kasutusele agiilsed tseremooniad (päevakoosolekud, sprindid, tagasivaated), kuid praktika on organisatsioonis ebajärjekindel: mõtteviis ja inseneeridistsipliin jäävad rituaalidest maha, kiirust käsitletakse väljundina ja skoop on ikka ette fikseeritud.
- **Tase 3, standardimine.** Väärtused ja põhimõtted juhivad tegelikult tööd organisatsiooni ulatuses, dokumenteeritud ja oodatud iga meeskonnalt: XP-stiilis tehniline tipptase (CI, automaattestimine, refaktoreerimine, tüvepõhine arendus) on standardpraktika, meeskonnad korraldavad end ise, kliendid on iga iteratsioon kaasatud ja tagasivaated toodavad konkreetset, lõpetatud muutust.
- **Tase 4, juhtimine.** Tarnet mõõdetakse ja kontrollitakse lähtetasemete vastu: meeskonnad jälgivad ooteaega, juurutamise sagedust, muudatuse ebaõnnestumise määra ja vigade väljapääsu määra (DORA-stiilis voo- ja stabiilsusmõõdikud), koos võtmetulemustega seotud tulemusmõõdikutega, ning võrdlevad iga teadaoleva lähtetasemega. Tagasivaate tegevusi jälgitakse lõpetamiseni, jätkusuutliku tempo signaale, nagu ületunnid ja läbipõlemine, jälgitakse ning kiirust ei kasutata iial tootlikkuse sihina. Jätkamise-või-mitte otsused põhinevad sellel tõendusel, mitte arvamusel.
- **Tase 5, orkestreerimine.** Kohanduv tarne on lõimitud äri- ja riskiplaneerimisega üle organisatsiooni: tulemused (OKR-id) juhivad rahastust ja tempot, madala sõltuvusega meeskonnakavand (de-skaleerimine) minimeerib koordineerimise üldkulu ning hübriidne valitsemine rahuldab järelevalvet tarnet aeglustamata. Pidev parandus on kultuuriline, mitte tseremoniaalne, ning organisatsioon rutiinselt muudab skoopi, meeskondi ja tasakaalustab portfelli ümber, kui tõendid ja riskipilt nihkuvad.

## Arutelumõtted

1. Hinnake oma meeskonda kaheteistkümne agiilse põhimõtte vastu: kus olete agiilne tseremoonias, kuid mitte sisus?
2. Kas kiirust kasutatakse teie meeskonnas prognoosina või sihina ja mida see on käitumisega teinud?
3. Millised XP tehnilised praktikad puuduvad ja kuidas nende puudumine ilmneb vigade või aeglase muutusena?
4. Kas enne skaleerimisraamistiku kasutuselevõttu võiksite selle asemel meeskondadevahelisi sõltuvusi vähendada?
5. Mis täpselt takistab teie kontekstis iga iteratsioon päris kasutajajuurdepääsu ja kuidas saaksite selle eemaldada?
6. Milline oli viimane konkreetne muutus, mille tagasivaade tegelikult tootis?

## Põhijäreldused

- Agiilne on **väärtuste ja põhimõtete mõtteviis**, mitte tseremooniate kogum; raamistikud on lähtepunktid, mitte eesmärk.
- Tarnige **töötavat tarkvara sageli**, võtke muutus vastu ja volitage **isekorralduvaid meeskondi**.
- **Tehniline tipptase (XP praktikad) on vaieldamatu.** Agiilsus ilma selleta muutub kiireks lagunemiseks.
- **Skaleerige ettevaatlikult; eelistage de-skaleerimist.** Vähendage sõltuvusi enne koordineerimisraamistike lisamist.
- Ettevõttes/valitsuses ühendage **kohanduv tarne hübriidse valitsemise ja agiilse hankega** ning võidelge päris kasutajajuurdepääsu eest.
- ROI on **pidev riski vähendamine ja varasem väärtus**, kuid ainult siis, kui Agiilne on päris, mitte rituaal. Vt peatükke 1.4, 11.1, 11.2, 10.6 ja 11.3.

## Viited ja lisalugemine

- Kent Beck jt, *Manifesto for Agile Software Development* ja selle kaksteist põhimõtet (agilemanifesto.org, 2001).
- Ken Schwaber ja Jeff Sutherland, *The Scrum Guide*.
- Kent Beck, *Extreme Programming Explained: Embrace Change*.
- David J. Anderson, *Kanban: Successful Evolutionary Change for Your Technology Business*.
- Mike Cohn, *User Stories Applied* ja *Succeeding with Agile*.
- Jeff Patton, *User Story Mapping*.
- Stephen Denning, *The Age of Agile*.
- Matthew Skelton ja Manuel Pais, *Team Topologies* (meeskonnakavand ja de-skaleerimine).
- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate* (tõendid agiilsete/DevOpsi praktikate kohta).
- U.S. Digital Service, *Digital Services Playbook*; UK Government, *Government Service Standard*.
