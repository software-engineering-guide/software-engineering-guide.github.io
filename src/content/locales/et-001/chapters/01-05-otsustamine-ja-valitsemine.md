# 1.5 Otsustamine ja valitsemine

## Ülevaade ja motivatsioon

Iga tarkvarasüsteem on tuhandete otsuste summa: milline [andmebaas](https://en.wikipedia.org/wiki/Database), milline arhitektuur, milline teek, kas ehitada või osta, millal võlga võtta ja millal seda tagasi maksta. Valitsemine (governance) on see, kuidas teete neid otsuseid hästi ja järjepidevalt, kaasate õiged inimesed pudelikaelu tekitamata ning säilitate põhjendused, et tulevased meeskonnad ei peaks neid uuesti õppima. Väikeses meeskonnas sünnivad otsused vestluses ja elavad ühises mälus. Suures mahus see mälu aurustub. Inimesed lahkuvad, meeskondi korraldatakse ümber ja kriitilise valiku „miks“ läheb kaduma, jättes järglased valiku ette kas seda veoselaevakultuslikult jäljendada või pimesi välja rebida. Hea valitsemine on masinavärk, mis muudab otsused nähtavaks, teadlikuks ja püsivaks suures ja muutuvas organisatsioonis.

Suurte meeskondade keskne väljakutse on autonoomia ja ühtsuse tasakaalustamine. Kui lükata kõik otsused kesksele nõukogule, saate järjepidevuse, kuid halvavate pudelikaelte ja volitusteta meeskondade hinnaga. Kui lükata kõik otsused alla, saate kiiruse, kuid kaose hinnaga: kokkusobimatud tehnoloogiad, dubleeritud töö ja korduvad vead. Küps vastus pole ei tsentraliseerimine ega anarhia. See on kihiline mudel. Meeskonnad otsustavad enamiku asju kohapeal hästi märgistatud „sillutatud teel“, samas kui kerge ja läbipaistev protsess juhib tõeliselt läbivaid ja raskesti pööratavaid valikuid. Eesmärk on muuta head otsused lihtsaks vaikevalikuks ja kulutada napp valitsemise tähelepanu ainult sinna, kus see tõesti loeb.

Suurettevõtetel ja riigiasutustel on panused suuremad. Nad peavad rahuldama audiitoreid, reguleerijaid ja järelevalveorganeid, kes nõuavad dokumenteeritud ja põhjendatavaid otsuseid. Nad töötavad pikkade ajahorisontidega, kus kehv arhitektuurivalik või haldamata [tehnilise võla](https://en.wikipedia.org/wiki/Technical_debt) kuhi võib neid koormata kümme aastat. Ja nende hanke- ja vastavuskohustused muudavad „ehita või osta“ otsused eriti tagajärjekaks ja raskesti pööratavaks. Selliste organisatsioonide jaoks ei ole distsiplineeritud ja hästi kirjendatud otsustamine bürokraatia bürokraatia pärast. See on riskijuhtimine, institutsionaalne mälu ja vastutuse alus.

## Põhiprintsiibid

- Kirjendage otsused ja nende põhjendused; põhjenduseta otsus on kohustus.
- Lükake otsused madalaimale tasemele, kus on kontekst, selgete kaitsepiirete sees.
- Sobitage protsessi kaal otsuse kaalu ja pööratavusega.
- Eristage pööratavaid („kahesuunaline uks“) ja pöördumatuid („ühesuunaline uks“) otsuseid ning juhtige neid erinevalt.
- Eelistage sillutatud teid ja vaikevalikuid juhtumipõhistele kinnitustele.
- Käsitlege tehnilist võlga juhitud portfellina, mitte varjatava moraalse läbikukkumisena.
- Tehke valitsemine läbipaistvaks; varjatud otsustamine sünnitab usaldamatust ja ümbertegemist.

## Soovitused

### Võtke kasutusele arhitektuuriotsuste kirjed ja sobiva suurusega RFC-protsess

[Arhitektuuriotsuse kirje](https://en.wikipedia.org/wiki/Architectural_decision) (ADR) on lühike muutumatu dokument, mis talletab ühe olulise otsuse: konteksti, kaalutud valikud, tehtud valiku ja tagajärjed. Hoidke ADR-e versioonihalduses koodi kõrval, et põhjendused liiguksid süsteemiga kaasas. Otsuste jaoks, mis vajavad enne tegemist sisendit, kasutage kerget [RFC](https://en.wikipedia.org/wiki/Request_for_Comments)-protsessi (kommentaaride küsimine): saatke ettepanek ringlusse, kutsuge piiratud aja jooksul kommenteerima, seejärel otsustage ja kirjendage. Hoidke mõlemad kerged. Väärtus on mõtlemises ja püsivas kirjes, mitte keerukates mallides. Koos muudavad ADR-id ja RFC-d vaikimisi, unustatud põhjendused otsitavaks institutsionaalseks mäluks.

### Juhtige sillutatud teede, mitte väravavalvurite kaudu

Selle asemel et iga otsust ükshaaval üle vaadata, investeerige „sillutatud teesse“: õnnistatud ja hästi toetatud vaikevalikute komplekt, heaks kiidetud keeled, raamistikud, juurutustorustikud ja mustrid, mida meeskonnad saavad vähese hõõrdumise ja rohke toega kasutusele võtta. Sillutatud teel püsivad meeskonnad vajavad vähe valitsemist, sest turvaline ja nõuetele vastav valik on ühtlasi lihtne. Meeskonnad, kellel on tõeline põhjus sealt lahkuda, võivad seda teha, kuid võtavad endale lisavastutuse ja kerge ülevaatuse. See „kuldse raja“ mudel skaleerub palju paremini kui keskne nõukogu, mis kinnitab kõike, sest nihutab valitsemise juhtumipõhiselt väravavalvelt hästi kavandatud vaikevalikutele.

### Kasutage arhitektuurinõukogusid säästlikult ja läbipaistvalt

Arhitektuurinõukogul või selle vastel on õigustatud roll suurimate, läbivaimate ja kõige pöördumatumate otsuste puhul ning sillutatud teed määravate standardite kehtestamisel. Hoidke selle ulatus kitsas, kriteeriumid avaldatud ning protsess kiire ja nõuandev, mitte kohustuslik pudelikael rutiinsele tööle. Nõukogu ülesanne on hoida sidusust ja jagada teadmisi, mitte kinnitada iga valikut. Kui nõukogust saab järjekord, milles iga projekt peab ootama, on ta läbi kukkunud. Delegeerige jõuliselt ja jätke keskne ülevaatus neile vähestele otsustele, mis seda tõesti väärivad.

### Muutke „ehita, osta või võta kasutusele“ teadlikuks analüüsiks

Iga olulise võimekuse puhul kaaluge kolme teed: ehitada ise, osta kommertstoode või võtta kasutusele [avatud lähtekoodiga](https://en.wikipedia.org/wiki/Open-source_software) lahendus. Ehitage, kui võimekus on tõeline eristaja ja teie missiooni tuum. Ostke või võtke kasutusele ebaoriginaalsed võimekused, mida teised teevad paremini. Arvestage [omamise kogukulu](https://en.wikipedia.org/wiki/Total_cost_of_ownership) (TCO), mitte ainult ostuhinda. Ostmine toob kaasa litsentsi-, integreerimis- ja [lukustumise](https://en.wikipedia.org/wiki/Vendor_lock-in) kulud. Ehitamine toob kaasa lõputu hoolduse ja mehitamise. Avatud lähtekoodi kasutuselevõtt toob kaasa toe ja turvaaukude jälgimise kohustused. Kirjendage otsus ja selle eeldused ADR-ina, et saaksite olude muutudes selle üle vaadata.

### Juhtige tehnilist võlga portfellina

Tehniline võlg ei ole oma olemuselt halb. Mõnikord on selle võtmine kiiremaks tarneks õige otsus. Halb on haldamata, nähtamatu ja unustatud võlg. Pidage olulise võla selget nimekirja. Märkige iga kirje juurde selle tekitatav kulu (jooksev „intress“) ja parandamise kulu. Seejärel juhtige seda nagu finantsportfelli. Makske tagasi kõrge intressiga võlg, mis aeglustab meeskonda iga päev. Taluge madala intressiga võlga stabiilsetes nurkades. Tehke võlaotsused teadlikult, mitte juhuslikult. Eraldage püsiv osa võimsusest võla tagasimaksmiseks, et see ei kasvaks kunagi kriisiks.

### Eristage pööratavaid ja pöördumatuid otsuseid

Mitte kõik otsused ei vääri võrdset kaalumist. Pööratavad „kahesuunalise ukse“ otsused on kergesti tagasi võetavad, seega tehke need kiiresti ja kohapeal, meeskonnas, eelistades tegutsemist. Nende üle piinlemine raiskab aega ja aeglustab õppimist. Pöördumatud või kulukalt tagasivõetavad „ühesuunalise ukse“ otsused, avalik [API](https://en.wikipedia.org/wiki/API)-leping, andmemudel suures mahus, mitmeaastane tarnijakohustus, väärivad aeglast, hoolikat, vanemate osalusega kaalumist ja kirjendatud põhjendust. Otsuste sel viisil liigitamine on üks mõjusamaid valitsemisharjumusi, mis teil on. See suunab napi kontrolli sinna, kus see tasub, ja vabastab ülejäänu.

## Kompromissid: plussid ja miinused

| Valitsemise lähenemine | Plussid | Miinused |
| --- | --- | --- |
| Keskne nõukogu kõigele | Maksimaalne järjepidevus ja järelevalve | Raske pudelikael; võtab meeskondadelt volitused; aeglane |
| Sillutatud tee kohaliku autonoomiaga | Skaleerub, kiire, turvaline vaikevalik, volitab meeskondi | Nõuab eelinvesteeringut platvormi; osa triivib teelt kõrvale |
| Täielik meeskonna autonoomia ilma valitsemiseta | Kiire, tugev omanikutunne | Killustumine, dubleerimine, korduvad vead |
| ADR-id / RFC-d | Püsiv mälu, paremad otsused, läbipaistvus | Kirjutamise üldkulu; hooldamata jättes eiratakse |

| Hankevalik | Plussid | Miinused |
| --- | --- | --- |
| Ehita | Täielik kontroll, sobib täpselt, võib eristada | Püsiv hooldus- ja mehitamiskulu |
| Osta | Kiire, toetatud, keegi teine hooldab | Litsentsikulu, lukustumine, ebatäiuslik sobivus |
| Võta kasutusele (avatud lähtekood) | Pole litsentsitasu, saab uurida, kogukond | Toe ja turbe koorem langeb teile |

Ühendav kompromiss on kontroll kiiruse vastu ja keskne järjepidevus kohaliku autonoomia vastu. Iga valitsemisvalik asub sellel skaalal. Soovitatud hoiak, sillutatud teed pluss pööratavusel põhinev delegeerimine, ostab teadlikult suurema osa autonoomia kiirusest, säilitades olulise järjepidevuse. See teeb seda, muutes ühtse valiku lihtsaks ning jättes raske protsessi haruldaseks pöördumatuks otsuseks.

## Küsimused meeskonnaga arutamiseks

1. **Kes otsustab, kas otsus on ühesuunaline uks, ja kuidas püüate vale liigituse kinni mõlemas suunas?** Otsuste liigitamine pööratavuse järgi on üks mõjusamaid valitsemisharjumusi ja selle väärtus kaob, kui sildid on valed: käsitlege pööratavat valikut pöördumatuna ja uputate selle aruteludesse, käsitlege pöördumatut pööratavana ja tarnite andmemudeli või avaliku API-lepingu, mida ei saa odavalt tagasi võtta. Vastukaaluks on risk, et tööle lähim inimene kaldub kiiruse, keskne nõukogu aga ettevaatuse poole. Tooge arutelule konkreetsed näited: kui palju maksaks iga otsuse tagasipööramine ajas ja rahas ja kes selle kulu kannab. Suurettevõtetes ja riigiasutustes muudavad hankekohustused ja andmed suures mahus paljud eelnevalt pööratavana paistnud valikud ühesuunalisteks usteks. Leppige kokku, kes liigitab, ja kujundage harjumus küsida piirialadel kiiret teist arvamust, et napp kontroll maanduks seal, kus tagasipööramine on tõesti kallis.

2. **Kes omab, rahastab ja mehitab sillutatud teed ja mis hoiab seda mandumast väravavalvuriks?** Sillutatud tee toimib ainult siis, kui õnnistatud vaikevalikud on tõesti hästi toetatud ja alternatiividest lihtsamad, ning see nõuab püsivat investeeringut, mida on kerge alarahastada. Kompromiss on terav: ressursita sillutatud teest saab toeta kohustuste komplekt ehk täpselt see väravavalve, mida mudel pidi asendama, ja meeskonnad hakkavad sellest mööda minema. Tooge tõendeid tee tervise kohta: kasutuselevõtu määrad, kui ajakohased on heaks kiidetud tööriistad, kui kiiresti platvormimeeskond vastab ja kui sageli meeskonnad taotlevad teelt lahkumist. Suurtele ja reguleeritud organisatsioonidele on sillutatud tee ka viis, kuidas nõuetele vastav valik muutub lihtsaks, nii et selle rahastamine on vastavusinvesteering, mitte lihtsalt mugavus. Otsustage selge omanik ja püsiv eelarve ning mõõtke, kas meeskonnad valivad tee, sest see on tõesti lihtsaim.

3. **Kus meeskonnad hiilivad teie valitsemisest mööda ja mida see vari-IT teile ütleb?** Meeskonnad väldivad lubatud rada, kui see on möödahiilimisest valusam, seega on laialt levinud vari-IT pigem hinnang teie valitsemise kujundusele kui distsipliiniprobleem. Kaalutlused on päris: osa möödahiilimisest on hoolimatu, suur osa aga ratsionaalne vältimine nõukogust, millest on saanud mitmenädalane järjekord. Tooge tõendid: millised kinnitused jäetakse vahele, millised mitteametlikud tööriistad on vaikselt levinud ja kui kaua ametlik rada tegelikult aega võtab. Suurettevõtetes ja riigiasutustes on panused suuremad, sest heaks kiitmata tööriistad võivad rikkuda õigusliku kaaluga auditi-, turbe- ja hankekohustusi. Kui muster näitab, et inimesed hiilivad mööda pudelikaelast, on lahenduseks kiirendada ja laiendada sillutatud teed ning kitsendada nõukogu ulatus väheste läbivate pöördumatute otsusteni, mitte lisada kinnitusi.

4. **Kui suur osa meie tarnevõimsusest läheb tegelikult tehnilise võla tagasimaksmisele ja kas me suudame nimetada kõrgeima intressiga kirjed, millele see peaks esmalt suunatama?** Tehniline võlg käitub nagu liitintress, vaikne maks igale tulevasele muudatusele, ja suur organisatsioon võib seda aastaid kanda, enne kui keegi märkab, et süsteemi on muutunud aeglaseks ja hapraks muuta. Vastusurve on järsk: iga võlale kulutatud tund on tund, mida ei kulutata juhtkonnale nähtavatele funktsioonidele, seega on tagasimaksmine esimene, mida tähtaja pingestudes kärbitakse. Tooge arutelule päris tõendid: olulise võla kirjalik nimekiri, aus hinnang iga kirje jooksvale kulule ja parandamise kulule ning tegelik osa hiljutisest võimsusest, mis läks tagasimaksmisele võrreldes uue tööga. Kümneaastaste ajahorisontidega suurettevõtetele ja riigiasutustele sunnib haldamata võlg lõpuks kuluka ümberkirjutamise või auditi leiu, seega käsitlege püsivat tagasimakse eraldist riskijuhtimisena ja otsustage, kes seda graafikute libisemisel kaitseb.

5. **Kui vajame kahe aasta taguse otsuse põhjendust, kas me tegelikult leiame selle ja kas keegi hoiab seda kirjet elus?** Arhitektuuriotsuse kirje kogu väärtus seisneb selles, et põhjendus elab kauem kui otsuse tegijad, ja see väärtus kaob, kui ADR-id kirjutatakse korra, neid ei otsita kunagi ja need triivivad vaikselt aegunuks. Pinge on kirjutamisdistsipliini vahel, mida nõuab konteksti, valikute ja tagajärgede jäädvustamine otsustamise hetkel, ja igapäevase surve vahel lihtsalt tarnida ja edasi liikuda. Tooge arutelule konkreetsed testid: valige kolm olulist hiljutist otsust ja vaadake, kas keegi leiab kirjendatud põhjenduse minutitega, ning kontrollige, kas asendatud ADR-id on sellisena märgitud, mitte ei räägi praeguse praktikaga vaikselt vastu. Suurettevõtetes ja riigiasutustes on see otsitav kirje täpselt see kaitstav tõend, mida audiitorid ja järelevalveorganid nõuavad, seega otsustage, kus ADR-id asuvad, kes neid üle vaatab ja mis teeb otsuse kirjendamiseks piisavalt oluliseks.

6. **Millal me viimati avasime suure „ehita või osta“ otsuse uuesti selle algsete eelduste suhtes ja kas me üldse märkaksime, kui need eeldused aeguvad?** Hankevalikud on kõige kallimate ja raskemini pööratavate otsuste hulgas ning nende taga olevad eeldused (tarnija hinnastamine, teie enda mehitus, avatud lähtekoodiga valiku küpsus) vananevad vaikselt, samal ajal kui otsus jääb paigale külmunuks. Kaalutlused panevad vahetamise pöördumatud kulud ja häiringu kasvava lukustumiskulu, ebatäiusliku sobivuse või enam soovimatu hoolduskoorma vastu. Tooge algne ADR ja selle nimetatud eeldused, praegune omamise kogukulu hinnang iga tee kohta, sealhulgas litsentsimine, integreerimine, mehitus ja väljumiskulu, ning iga märk, hinnamuutus või toe taandumine, et eeldus on nihkunud. Riigi ja reguleeritud ostjate puhul muudavad hankereeglid ja mitmeaastased lepingud need ühesuunalised uksed eriti siduvaks, seega leppige ette kokku päästikud ja rütm, mis sunnivad teadlikku uut otsustamist pimeda pikendamise asemel.

## Sektori vaade

**Idufirma.** Juhtige peaaegu mitte midagi ja toetuge kõvasti kiirusele: pööratavate kahesuunalise ukse valikute puhul otsustage laua taga ja liikuge edasi. Hoidke oma ainus valitsemisharjumus käputäiele ühesuunalistele ustele, tuumandmemudelile või alustarnijale, ja talletage igaüks üheainsa lõiguga, et tulevane meeskonnakaaslane ei peaks seda nullist uuesti vaidlema. Jätke ülevaatusnõukogud ja sillutatud teed täielikult vahele, sest teie suuruses on need üldkulu, mida te ei saa lubada, ja kogu meeskond jagab juba konteksti.

**Väikeettevõte.** Kui koosseisus pole arhitekti, muutke „ehita või osta“ keskseks valitsemisküsimuseks ja vastake sellele omamise kogukulu, mitte eelistuse põhjal. Eelistage vaikimisi hästi toetatud tööriistade ostmist või kasutuselevõttu kõige jaoks, mis pole teie tuumeristaja, sest püsiv hooldus on kulu, mida te kõige vähem kanda suudate. Pidage üht kerget otsuste logi, et teie väheste tagajärjekate valikute põhjendused elaksid üle võtmeisiku lahkumise.

**Suurettevõte.** Teie probleem on tasakaalustada autonoomiat ja ühtsust paljude meeskondade vahel, seega investeerige rahastatud sillutatud teesse ja jätke kitsas kiire arhitektuurinõukogu tõeliselt läbivatele ja pöördumatutele otsustele. Standardige ADR-id, et põhjendustest saaks otsitav institutsionaalne mälu, ning juhtige tehnilist võlga ja hankevalikuid portfellidena püsiva eelarvega. Mõõtke, kas meeskonnad valivad tee, sest see on lihtsaim, ja kahandage iga nõukogu, mis on järjekorraks mandunud.

**Riigisektor.** Dokumenteeritud ja põhjendatavad otsused ei ole siin valikulised: audiitorid ja järelevalveorganid ootavad näha põhjendusi, kaalutud valikuid ja eeldusi iga tagajärjeka valiku taga. Tehke „ehita või osta“ kirjendatud omamise kogukulu analüüsina, järgige hankereegleid, mis piiravad ühe tarnija lukustumist, ja hoidke ADR-e auditivalmis tõendusjäljena. Võtke pikki ajahorisonte tõsiselt, sest täna tehtud andmemudeli või tarnija kohustus võib siduda organisatsiooni kümneks aastaks, seega liigitage see ühesuunaliseks ukseks ja kaaluge vastavalt.

## Näited

**Idufirma.** Nelja inimesega idufirma teeb enamiku otsuseid minutitega ühise laua ääres ja pööratavate kahesuunalise ukse valikute puhul on see kiirus tõeline eelis, nii et nad hoiduvad igasugusest valitsemise üldkulust. Kuid kui nad valivad andmebaasi ja andmemudeli, mida on hiljem valus muuta (ühesuunaline uks), peatuvad nad, et kirjutada ühelõiguline märge: valikud, tehtud valik ja selle eeldused. Aasta hiljem skaleerimispiirideni jõudes säästab see üks märge neid küsimuse nullist uuesti vaidlemisest. Nad juhivad peaaegu mitte midagi ja hoiavad oma ainsa kerge harjumuse neile vähestele otsustele, mida on tõesti kulukas tagasi pöörata.

**Suurettevõte.** Suurettevõtte platvormimeeskonnad olid halvatud arhitektuurinõukogust, mis pidi kinnitama iga tehnoloogiavaliku, tekitades mitmenädalasi järjekordi. Ettevõte korraldas valitsemise ümber sillutatud tee ümber: kureeritud kataloog heaks kiidetud ja täielikult toetatud keeltest, andmehoidlatest ja torustikest, mida meeskonnad said kohe kasutusele võtta. ADR-id kirjendasid iga kõrvalekaldumise otsuse ja ainult teelt väljas valikuid käsitles kiire nõuandev ülevaatus. Nõukogu ulatus kahanes standardite kehtestamisele ja käputäiele tõeliselt läbivatele otsustele. Tarne kiirenes järsult. Järjepidevus tegelikult paranes, sest lihtne rada oli nüüd nõuetele vastav. Ja ADR-ide arhiiv andis organisatsioonile otsitava kirje, miks asju ehitati nii, nagu need olid.

**Riigisektor.** Riigiasutus seisis juhtumihaldusplatvormi puhul suure „ehita või osta“ otsuse ees rangete hanke- ja auditireeglite all. Eelistuse põhjal otsustamise asemel viis ta läbi dokumenteeritud omamise kogukulu analüüsi kolme valiku kohta: kohandatud ehitus, kommertstoote ost ja avatud lähtekoodiga aluse kasutuselevõtt. Kaaluti litsentsimist, integreerimist, pikaajalist hooldust, mehitust ja lukustumist ning otsus koos eeldustega kirjendati ADR-ina. Aastaid hiljem, kui tarnija tingimused muutusid, vaatas asutus selle ADR-i uuesti üle, leidis, et algsed eeldused enam ei kehtinud, ja otsustas uuesti täielikult teades varasemaid põhjendusi, vältides pimedat ja kulukat migratsiooni. Kirjendatud põhjendus oli ühtlasi täpselt see kaitstav tõend, mida audiitorid nõudsid.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Otsused on tarkvaras kõige mõjusam ja kõige vähem nähtav kulu. Üksainus kehv pöördumatu arhitektuuri- või hankevalik võib tuua aastatepikkuse pidurdamise või üheksakohalise heastamiskulu. Selle hea juhtimine, mõned tunnid kaalumist ja kirjalik jälg, maksab sellega võrreldes peaaegu mitte midagi. ADR-ide ja pööratavusel põhineva delegeerimise tasuvus tuleb kahest allikast: kallite vigade vältimisest ühesuunalise ukse otsustes ning raisatud kaalumise ja ümbertegemise vältimisest kõiges muus. Kirjendatud põhjendus kärbib ka korduvat kulu, mis tekib lahendatud küsimuste uuesti vaidlemisest ja meeskondade päritud süsteemide kavatsuse pöördprojekteerimisest.

Tehniline võlg teeb TCO argumendi konkreetseks. Haldamata võlg käitub täpselt nagu liitintress: kasvav maks igale tulevasele muudatusele, kuni süsteemi on praktiliselt võimatu hooldada ja see nõuab kulukat ümberkirjutamist. Võla juhtimine portfellina, püsiva võimsuse eraldisega kõrge intressiga kirjete tagasimaksmiseks, on palju odavam kui lõppkriis. Head valitsemist on odav kasutusele võtta, peamiselt otsuste kirjapanemise distsipliin ja eelinvesteering sillutatud teesse. Selle vahelejätmine on kallis: maksate välditavates ümberkirjutustes, lukustumise üllatustes, auditi läbikukkumistes ja kaotatud institutsionaalses mälus. Juhtkonna veenmiseks sõnastage valitsemine nende keeles: riski vähendamine, välditud ümbertegemine, kiirem tarne sillutatud tee kaudu ja auditivalmis kaitstavus. Näidake, et eesmärk pole rohkem protsessi, vaid paremini sihitud protsess, range kontroll ainult seal, kus tagasipööramine on kulukas, ja hõõrdumiseta kiirus kõikjal mujal.

## Antimustrid ja lõksud

- Dokumenteerimata otsused: põhjendused kaovad hetkel, mil nende tegijad lahkuvad.
- Kinnitusnõukogu pudelikael: keskne organ, mille taga iga projekt peab järjekorras seisma.
- Ühesuurune protsess: tühiste pööratavate otsuste surumine raskest ülevaatusest läbi.
- Analüüsiparalüüs: kergesti pööratavate kahesuunalise ukse otsuste üle piinlemine.
- [Vari-IT](https://en.wikipedia.org/wiki/Shadow_IT): meeskonnad väldivad valitsemist täielikult, sest lubatud rada on liiga valus.
- Nähtamatu tehniline võlg: võlg, mida pole kunagi inventeeritud ega tagasi makstud ja mis vaikselt kasvab.
- Refleks kõik ehitada või kõik osta: hankimine harjumuse, mitte TCO analüüsi järgi.
- Valitsemisteater: dokumendid ja nõukogud, mis on näilisuseks, kuid ei kujunda otsuseid.

## Küpsusmudel

- Tase 1 (algatamine): otsused on juhuslikud ja kirjendamata; valitsemine puudub või on üldine pudelikael; tehniline võlg on nähtamatu ja valikute põhjendused aurustuvad inimeste lahkudes.
- Tase 2 (arendamine): mõned otsused dokumenteeritakse ja on mõningane ülevaatus, kuid tavad on meeskondades ebajärjekindlad ja protsess ei vasta sageli otsuse kaalule ega pööratavusele.
- Tase 3 (standardimine): ADR-id, sillutatud tee, pööratavusel põhinev delegeerimine ja võla inventuur on dokumenteeritud ja jõustatud kogu organisatsioonis, nii et nõuetele vastav valik on lihtne vaikevalik ja põhjendused otsitavad.
- Tase 4 (juhtimine): valitsemist mõõdetakse lähtetaseme suhtes: jälgitakse sillutatud tee kasutuselevõttu, ADR-ide katvust, otsustustsükli aega, võla osa võimsusest ja teelt väljas erandite määra ning võla tagasimaksmise või hanke ülevaatamise otsused käivituvad nende tõendite, mitte kriisi põhjal.
- Tase 5 (orkestreerimine): valitsemist häälestatakse pidevalt ja see on lõimitud tarne ja riski planeerimisega; kontroll on täpselt suunatud pöördumatutele otsustele; võlga ja hankevalikuid tasakaalustatakse aktiivselt portfellidena ning otsustatakse olude muutudes tõendite põhjal uuesti.

## Arutelumõtted

- Kas meie kõige olulisemate hiljutiste otsuste kirjendatud põhjendused on leitavad?
- Kus on meie valitsemine pudelikael ja kus puudub see, kui seda vajatakse?
- Millised meie praegused otsused on ühesuunalised uksed ja kas käsitleme neid nii?
- Kui suur osa meie võimsusest läheb tehnilise võla tagasimaksmisele ja kas sellest piisab?
- Kas meie meeskonnad järgivad sillutatud teed, sest see on tõesti lihtsaim rada, või hiilivad sellest mööda?
- Millal me viimati vaatasime suure „ehita või osta“ otsuse selle algsete eelduste suhtes üle?

## Põhijäreldused

- Kirjendage olulised otsused ja nende põhjendused ADR-idega; tehke põhjendused püsivaks.
- Juhtige sillutatud teede ja vaikevalikute, mitte juhtumipõhise väravavalve kaudu.
- Sobitage protsessi kaal otsuse kaalu ja pööratavusega; delegeerige kahesuunalised uksed, kaaluge ühesuunalisi.
- Analüüsige „ehita, osta või võta kasutusele“ omamise kogukulu alusel ja kirjendage eeldused.
- Juhtige tehnilist võlga selge portfellina püsiva tagasimakse eraldisega.
- Hoidke valitsemine läbipaistev ja kerge; suunake napp kontroll sinna, kus tagasipööramine on kulukas.

## Viited ja lisalugemine

- Michael Nygard, „Documenting Architecture Decisions“ (algne ADR-i muster)
- Gregor Hohpe, „The Software Architect Elevator“ ja „37 Things One Architect Knows“
- Amazoni aktsionärikirjad 1. ja 2. tüüpi (ühe- ja kahesuunalise ukse) otsuste kohta
- Ward Cunningham, algne „tehnilise võla“ metafoor
- Martin Fowler, kirjutised tehnilisest võlast ja evolutsioonilisest arhitektuurist
- Neal Ford, Rebecca Parsons, Patrick Kua, „Building Evolutionary Architectures“
- Nicole Forsgren, Jez Humble, Gene Kim, „Accelerate“ (lõdvalt seotud arhitektuur ja autonoomia)
- ISO/IEC/IEEE 42010 arhitektuuri kirjeldamise kohta
