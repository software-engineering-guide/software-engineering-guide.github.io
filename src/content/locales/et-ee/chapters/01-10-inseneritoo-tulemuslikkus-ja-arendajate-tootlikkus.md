# 1.10 Inseneritöö tulemuslikkus ja arendajate tootlikkus

## Ülevaade ja motivatsioon

Iga suure tarkvaraorganisatsiooni juht küsib lõpuks mingis variandis sama küsimuse: kas me muutume tarkvara ehitamises paremaks ja kuidas me seda teaksime? See peatükk räägib sellele ausalt vastamisest. **Inseneritöö tulemuslikkus** on see, kui hästi organisatsioon muudab inseneripingutuse väärtuslikuks ja töökindlaks tarkvaraks. **Arendajate tootlikkus** on selle individuaalne ja meeskondlik pool: kui palju kasulikku väljundit arendaja suudab toota ja kui suure osa tema ajast ja tähelepanust töökeskkond talle tagasi annab, selle asemel et ära võtta.

Häda algab hetkel, mil keegi püüab seda üheks numbriks taandada. Loendage koodiridu ja inimesed kirjutavad rohkem koodi. Loendage loopunkte ja hinnangud paisuvad. Loendage commit'e, tõmbetaotlusi või laua taga veedetud tunde ja premeerite liikumist edenemise asemel. Teadmustöötaja tootlikkus ei ole detailide loendus. Arendaja, kes kustutab kümme tuhat rida surnud koodi või kulutab päeva paaristööle, et meeskonnakaaslane väldiks tootmiskatkestust, on teinud suurepärast tööd, mida ükski naiivne mõõdik ei taba. Aus vastus küsimusele „kui tootlikud me oleme?“ on mitmemõõtmeline ning käsitleb arendaja töökogemust päris, mitte pehme signaalina.

See loeb skaleerimisel rohkem, mitte vähem. Kümnete meeskondadega suurettevõttes korrutuvad väikesed hõõrdumised (aeglane ehitus, ebastabiilne testikomplekt, kahepäevane keskkonna ootamine) sadade inseneride peale tohutuks kaotatud võimsuseks. Riigisektoris, kus väljundil pole turuhinda, on oht „väljundteater“: mõõdetakse toodetud dokumente või suletud pileteid, samal ajal kui avalik väärtus jääb mõõtmata. Selle peatüki eesmärk on aidata teil mõõta ja parandada inseneriorganisatsiooni tulemuslikkust ning arendajate igapäevast kogemust ilma manipuleerimise, jälgimise või inimeste omavahelise järjestamiseta.

## Põhiprintsiibid

- **Tootlikkus on mitmemõõtmeline.** Ükski üksik number ei taba seda. Iga mõõdik, mida pakutakse *ainsa* mõõduna, on vale.
- **Mõõtke hõõrdumise eemaldamiseks, mitte inimeste järjestamiseks.** Mõõtmise objekt on süsteem, mitte üksikisik.
- **Trianguleerige.** Ühendage see, kuidas arendajad tööd tajuvad, sellega, mida süsteemid tegelikult kirjendavad.
- **Arendaja kogemus on andmed.** Tagasisideahelad, kognitiivne koormus ja voog on mõõdetavad ja väärivad parandamist.
- **Eeldage, et iga mõõdikuga manipuleeritakse.** Kavandage Goodharti seaduse vastu mitme mõõtme ja ausa kavatsusega.
- **Siduge tulemustega, ettevaatlikult.** Tulemuslikkus peaks viima ärilise väärtuseni, muutumata rikkuvaks sihiks.

## Soovitused

### Lükake tagasi ühe mõõdiku lõks

Esimene distsipliin on keeldumine nimetada ühte numbrit tootlikkuseks. Koodiread, commit'ide arv, loopunktide [kiirus](https://en.wikipedia.org/wiki/Velocity_(software_development)) ja logitud tunnid jagavad saatuslikku viga: need mõõdavad tegevust, mitte väärtust, ja tegevust on tühiasi paisutada. See on [Goodharti seadus](https://en.wikipedia.org/wiki/Goodhart%27s_law) tegevuses: põhimõte, et kui mõõdust saab siht, lakkab ta olemast hea mõõt. Kiirus leiutati meeskonna enda prognoosiabiks; hetkel, mil juht võrdleb ühe meeskonna punkte teise omadega, skaleerivad meeskonnad vaikselt hinnanguid ümber ja number muutub mõttetuks. Kui keegi nõuab ühtainsat tootlikkuse põhinäitajat, käsitlege seda taotlusena, mida tuleb ümber kujundada, mitte täita. Pakkuge selle asemel väike tasakaalustatud komplekt ja selgitage, miks üks number eksitaks.

### Kasutage SPACE-i, et mõõdetavat struktureerida

**SPACE-raamistik** annab viis mõõdet, mida tasub koos hoida: **S**atisfaction and well-being (rahulolu ja heaolu), **P**erformance (sooritus), **A**ctivity (tegevus), **C**ommunication and collaboration (suhtlus ja koostöö) ning **E**fficiency and flow (tõhusus ja voog). SPACE-i mõte on, et peaksite valima vähemalt mõned mõõtmed, mitte kunagi ainult ühe ega kõik samast kategooriast. Tegevusmõõdikud (commit'id, juurutused) on ahvatlevad, sest neid on lihtne koguda, kuid üksinda need moonutavad. Siduge need rahulolu ja soorituse signaaliga, et ühtki mõõdet ei saaks manipuleerida ilma, et teised selle paljastaksid. Meeskond, mis tarnib rohkem juurutusi, samal ajal kui rahulolu kukub ja muudatuste ebaõnnestumise määr tõuseb, ei ole tootlikum ja tasakaalustatud komplekt näitab seda kohe.

### Käsitlege arendajakogemust tagasisideahelate, kognitiivse koormuse ja vooga

**Arendajakogemus (DevEx)** on see, kuidas tundub siin inseneritööd teha, ja see on konkreetsem, kui kõlab. See toetub kolmele asjale, mida saate mõõta ja parandada. **Tagasisideahelad** on aeg, mille arendaja ootab, et teada saada, kas midagi töötas: kohalik ehitusaeg, testikomplekti kestus, koodiülevaatuse läbimisaeg, juurutusaeg. Aeglased ahelad sunnivad konteksti vahetama ja jõude ootama. **[Kognitiivne koormus](https://en.wikipedia.org/wiki/Cognitive_load)**, ülesande nõutav vaimne kogupingutus, kasvab, kui arendaja peab lihtsa muudatuse tegemiseks žongleerima liiga paljude tööriistade, dokumenteerimata süsteemide ja puntras sõltuvustega. **[Voog](https://en.wikipedia.org/wiki/Flow_(psychology))** on keskendunud ja tootliku süvenemise seisund, mille hävitavad killustunud kalendrid ja pidevad katkestused. Kui lühendate tagasisideahelat, eemaldate mõiste, mida arendaja pidi peas hoidma, või kaitsete keskendumisaja plokki, olete parandanud tootlikkust viisil, mida ükski tegevusloendus ei registreeriks. See on sama arendajakogemuse mure, mida platvormitehnika teenib sillutatud teede ja iseteeninduse kaudu (peatükk 8.4).

### Trianguleerige tajusid süsteemimõõdikutega

Ükski andmeallikas ei ole üksi usaldusväärne, seega ühendage kaks liiki. **Tajuandmed** tulevad arendajatelt endilt **arendajakogemuse küsitluse** kaudu: korrapärane, enamasti anonüümne küsimustik, mis küsib, kui kindlalt nad tarnivad, kus aega kaotavad ja mis neid ärritab. **Süsteemiandmed** tulevad tööriistadest: torustike ajastus, ülevaatuse viivitus, intsidentide sagedus. Kumbki parandab teist. Küsitlused tabavad valu, mida mõõteriistad ei näe, näiteks demoraliseeriv valvekorra rotatsioon või kardetud pärandteenus. Süsteemimõõdikud tabavad probleeme, millega inimesed on harjunud ja millest enam ei teata. Kui küsitlus ütleb, et ehitused on valusad, ja torustiku andmed kinnitavad viieteistminutilist mediaanehitust, on teil prioriseeritud ja kaitstav investeering. Korraldage küsitlust ühtlases rütmis, hoidke see lühike ja sulgege alati ahel, näidates, mis selle tõttu muutus.

### Kasutage DORA-t tarnesignaalina, mitte edetabelina

Neli **[DevOps Research and Assessment](https://en.wikipedia.org/wiki/DevOps_Research_and_Assessment) (DORA)** mõõdikut (juurutussagedus, muudatuste läbimisaeg, muudatuste ebaõnnestumise määr ja teenuse taastamise aeg) on tugev, uuringutel põhinev pilt teie tarnevõimekusest, sidudes kiiruse stabiilsusega, nii et kumbagi ei ohverdata teise nimel. Peatükk 11.5 käsitleb neid põhjalikult ja peatükk 11.2 tarnetorustikku, mida need mõõdavad; kasutage neid seal. Siin on juhis, kuidas neid hoida. Käsitlege DORA-t meeskonnataseme tervisesignaalina, mis näitab, kas tarnesüsteem paraneb, mitte tulemustabelina meeskondade või inimeste järjestamiseks. Hetkel, mil DORA numbrid ilmuvad kellegi tulemushindamisse, hakkavad meeskonnad juurutusi tükeldama sageduse paisutamiseks ja intsidente peitma, et kaitsta ebaõnnestumise määra, ning signaal sureb.

### Mõõtke süsteemi, ärge kunagi jälgige üksikisikut

See on piir, mida ei tohi ületada. Koondage mõõdikud meeskonna ja organisatsiooni tasandile ning kasutage neid hõõrdumise leidmiseks ja eemaldamiseks. Ärge ehitage armatuurlaudu, mis järjestavad arendajaid commit'ide, tundide või „tootlikkuse skooride“ järgi, ja ärge laske individuaalsel telemeetrial toita palka ega edutamist. Jälgimine hävitab psühholoogilise turvalisuse ja usalduse, millele tõhus inseneritöö toetub, ning õpetab inimesi optimeerima mõõdikut töö asemel. Individuaalne areng ja hindamine kuuluvad eraldi inimlikesse mehhanismidesse, karjääriredelitesse ja juhi vestlustesse (peatükk 1.3). Tulemuslikkuse mõõtmine küsib „mis aeglustab meie meeskondi?“, mitte kunagi „kes on meie aeglaseim insener?“.

### Rünnake otseselt rutiinset käsitööd ja hõõrdumist

Kui näete, kuhu aeg lekib, andke see tagasi. Suur osa tulemuslikkust piiravast on **rutiinne käsitöö (toil)**: käsitsi tehtav korduv, automatiseeritav töö, mis kasvab koos mahuga ega loo püsivat väärtust (peatükk 9.1). Aeglased ülevaatused on samuti hõõrdumine, nii et koodiülevaatuse sujuvamaks muutmine (peatükk 2.5) väiksemate muudatuste ja selgete ootustega lühendab tuumtagasisideahelat. Sillutatud teed ja iseteeninduslikud platvormid (peatükk 8.4) eemaldavad korraga terveid ootamise ja kognitiivse koormuse kategooriaid. Eraldage eelarvet ka [tehnilise võla](https://en.wikipedia.org/wiki/Technical_debt) vastu, kunagiste otseteede kuhjunud kulu, mis maksustab iga tulevast muudatust, sest koodibaas, mida keegi ei saa turvaliselt muuta, on kõige sügavam tootlikkuse neeluauk.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
| --- | --- | --- |
| Üks tootlikkuse mõõdik (koodiread, kiirus, commit'id) | Odav, lihtne, üks number juhtidele | Manipuleeritakse kohe; mõõdab tegevust, mitte väärtust; õõnestab usaldust |
| SPACE-laadne tasakaalustatud komplekt | Vastupidav manipuleerimisele; peegeldab tegelikkust | Rohkem kogumisvaeva; raskem ühte numbrisse kokku võtta |
| DevEx küsitlus (tajupõhine) | Tabab tunnetatud valu, mida mõõteriistad ei näe | Subjektiivne; ausana püsimiseks on vaja usaldust ja järeltegevust |
| Süsteemimõõdikud (DORA, torustiku ajad) | Objektiivsed, pidevad, kogumis raske võltsida | Pimedad moraali ja konteksti suhtes; ohtlikud, kui rakendada üksikisikutele |
| Mõlema triangulatsioon | Kumbki allikas parandab teist; vastupidav | Nõuab investeeringut tööriistadesse ja küsitlusdistsipliini |

Keskne pinge on rangus aususe vastu. Üht numbrit on lihtne teatada ja lihtne rikkuda; rikkalik mitmemõõtmeline pilt on aus, kuid hõivatud juhile raskem edasi anda. Lahendage see, valides väikese tasakaalustatud komplekti (mõned SPACE-i mõõtmed pluss küsitlus pluss DORA tarne näitajana), teatades suundumusi, mitte hetktõmmiseid, ja öeldes selgelt, et numbrid on süsteemi parandamiseks, mitte inimestele hinnete panemiseks. Kui juhtkond tahab „ühte diagrammi“, andke neile mõne üksteist täiendava signaali suundumus ja tõrjuge kiusatus need vale liitnäitajaks kokku suruda.

## Küsimused meeskonnaga arutamiseks

1. **Kui juht nõuaks homme üht tootlikkuse numbrit, mida te talle annaksite?** See küsimus paljastab, kas organisatsioon mõistab lõksu. Aus vastus on, et ükski number pole turvaline ja teie ülesanne on kujundada taotlus ümber väikeseks tasakaalustatud komplektiks, mis peab manipuleerimisele vastu. Tooge juba raporteeritavad mõõdikud ja küsige igaühe kohta: „kuidas nutikas ja küüniline meeskond seda paremat tööd tegemata paisutaks?“ Kui vastus on lihtne, on mõõdik ohtlik hetkel, mil sellest saab siht. Arutage, mida pakuksite selle asemel ja kuidas selgitaksite juhtkonnale, miks üks number eksitaks nad vale asja optimeerima. Selle vestluse kvaliteet ennustab, kas mõõtmine aitab teid või rikub.

2. **Milline on teie aeglaseim tagasisideahel ja mida see teile iga päev maksab?** Tagasisideahelates lekib tootlikkus vaikselt: viieteistminutiline ehitus, kahepäevane ülevaatuse ootamine, ebastabiilne testikomplekt, mis õõnestab usaldust iga rohelise linnukese vastu. Tooge päris numbrid arendajakogemuse küsitlusest ja torustiku mõõteriistadest ning vaadake, kas tajutud valu ja mõõdetud viivitus kattuvad. Hinnake päevakulu, korrutades ooteaja arendajate arvu ja sagedusega, ning investeeringu põhjendus tekib tavaliselt iseenesest. Otsustage, millist ahelat esmalt lühendada ja kes paranduse eest vastutab. Meeskond, kes ei suuda oma aeglaseimat ahelat nimetada, pole veel kõige olulisemat mõõtma hakanud.

3. **Kus teie mõõtmine ähvardab tunduda jälgimisena ja kuidas te seda ära hoiate?** Vahe süsteemi mõõtmise ja inimeste jälgimise vahel on vahe usalduse ja hirmu vahel ning seda on lihtne märkamatult ületada. Käige läbi iga armatuurlaud ja aruanne ja küsige, kas mõni neist võiks järjestada üksikisikut või toita tulemushindamist. Otsustage sõnaselgelt, mis jääb koondatuks, mis anonüümseks ja mis on keelatud, ning öelge see mõõdetavatele meeskondadele avalikult. Suurettevõtetes ja riigiasutustes, kus järelevalve ja auditisurve on tugev, on kiusatus üksikisikuteni süveneda pidev, seega peab kaitsepiire olema väljendatud põhimõte, mitte lootus. Kui arendajad usuvad, et numbreid kasutatakse nende vastu, optimeerivad nad numbreid ja tõde kaob.

4. **Kui me viimati küsisime arendajatelt, kuidas töö tundub, mis selle tõttu muutus ja kas nad üldse said teada?** Küsitlus, mis ei too nähtavat tegevust, õpetab arendajaid lakkama ausalt vastamast, nii et teine vaikne küsitlus saab vähem ja ilmetumaid vastuseid kui esimene ning instrument, millele te toetute, laguneb just siis, kui seda skaleerite. Suures organisatsioonis kuhjub raiskamine: sajad inimesed kulutavad aega hõõrdumisest teatamisele, aruanne ringleb ja midagi ei tarnita. Tooge viimase küsitluse kolm peamist leidu, igaühe vallandatud konkreetne töö ja see, kuidas te tulemuse tõstatajatele tagasi teatasite. Kaaluge tõmmet kõige valjema kaebuse ja kõige levinuma kaebuse vahel, sest need on sageli eri probleemid. Suurettevõtetes ja riigiasutustes, kus küsitlusväsimus ja konsultatsioonide ülekoormus on juba suur, käsitlege ahela sulgemist valitsemiskohustusena: nimetage vastuse omanik, avaldage, mis muutus, ja aktsepteerige, et vastamata küsitlus on halvem kui küsitluse puudumine.

5. **Kuidas me võrdleksime meeskondi, ehitamata edetabelit, mis karistab ausust?** Suurte organisatsioonide juhid tahavad loomulikult teada, millised meeskonnad õitsevad ja millised on kinni, kuid meeskondade järjestamine toore kiiruse, juurutussageduse või DORA numbrite järgi eirab, et range regulatsiooni all maksemeeskond ja uue projekti prototüübimeeskond elavad eri maailmades. Vastukaal on päris: teil on vaja märgata hädas meeskondi ja levitada toimivat, kuid hetkel, mil võrdlusest saab tulemustabel, skaleerivad meeskonnad hinnanguid ümber, peidavad intsidente ja tükeldavad juurutusi oma positsiooni kaitseks. Tooge konkreetsed näited sellest, kuidas meeskondade kontekstid teie organisatsioonis erinevad, koos ettepanekuga võrrelda iga meeskonda tema enda ajalise trajektooriga, mitte naabritega. Suurettevõtetes ja riigiasutustes, kus auditi ja järelevalve surve lükkab tugevalt meeskondadevahelise järjestamise poole, leppige ette kokku, mida tohib võrrelda, mida loetakse ainult meeskonnapõhise suundumusena ja kellel on volitus ebaõiglane võrdlus keelata.

6. **Kuidas siduda tulemuslikkus päris tulemustega, muutmata tarnemõõdikut rikkuvaks sihiks?** Tulemuslikkus, mis kunagi väärtuseni ei vii, paistab juhtkonnale nabaimetlemisena, kuid hetkel, mil tarnesignaalist, näiteks läbimisajast või juurutussagedusest, saab tulemushindamise eesmärk, optimeerivad meeskonnad numbrit ja hülgavad tulemuse, mida see pidi asendama. Suure organisatsiooni jaoks on pinge terav, sest juhid tahavad puhast joont inseneripingutusest äritulemusteni, aus joon aga on segane ja hilinemisega. Tooge praegused tulemusmõõdikud, tarnesignaalid, mida nendega seoksite, ja selge ülevaade sellest, kuidas igaühega saaks manipuleerida, kui sellest saaks siht. Kaaluge tõmmet lihtsa loo vahel, mida juhtkond saab edasi jutustada, ja moonutustele vastupidava tõetruu pildi vahel. Riigiasutuses või turuväliseses sisemises platvormis, kus väärtust ankurdavat tulu pole, olge valmis määratlema tulemused teenuse töökindluse, paranduste tsükliaja ja avaliku kasuna, mitte toore tegevusena, ning kaitsma seda valikut järelevalveorganite ees, kes võivad eelistada lihtsamini loendatavaid artefakte.

## Sektori vaade

**Idufirma.** Käputäie inseneride ja napi rahavaruga jätke armatuurlauad täielikult vahele ja mõõtke kaht kõige kiiremini muutuvat asja: kümne küsimusega arendajakogemuse küsitlus ja põhilised torustiku ajad. Teie suurim tootlikkusrisk on aeglane või ebastabiilne testikomplekt ja pidev konteksti vahetamine, seega leidke halvim tagasisideahel, lühendage seda ja liikuge edasi. Ärge püstitage mõõtmisprogrammi, mida teil pole kedagi käitada, sest üks aus vestlus sellest, kuhu päev lekib, lööb iga tööriista, mida peaksite seejärel hooldama.

**Väikeettevõte.** Kui pole mõõtmise spetsialisti ja eelarve on kitsas, toetuge sellele, mida olemasolevad tööriistad juba kirjendavad: ehitusajad, ülevaatuse viivitus ja intsidentide arv juba makstud süsteemidest. Ostke kerge küsitlustööriist, mitte ärge ehitage, ja tõrjuge tarnija pakkumine individuaalse tootlikkuse armatuurlauale, mis maksab teile usalduse, mida te ei saa raisata. Raamistage kogu ettevõtmine hõõrdumise eemaldamisena väikeses meeskonnas, mis ei saa endale lubada kellegi päeva raiskamist.

**Suurettevõte.** Kümnete meeskondade puhul on auhinnaks tagasivõidetud võimsus suures mahus ja ohuks keskne armatuurlaud, mis vaikselt libiseb inimeste järjestamisse. Standardige tasakaalustatud programm (kvartaalne DevEx küsitlus, mõned SPACE-i mõõtmed ja DORA meeskonnapõhise tarnesuundumusena) ning juhtige seda nii, et individuaalset telemeetriat ei koguta kunagi. Võrrelge iga meeskonda tema enda trajektooriga, põhjendage platvormiinvesteeringut (peatükk 8.4) andmetes ilmneva hõõrdumisega ja andke ühele vastutavale omanikule volitus keelata iga mõõdik, mis muutuks edetabeliks.

**Riigisektor.** Kui väljundil pole turuhinda ja järelevalvesurve on tugev, on tõmme väljundteatri poole (dokumentide ja suletud piletite loendamine) pidev ning tõmme auditi all nimeliste isikute jälgimise poole veelgi tugevam. Mõõtke selle asemel tulemusi ja tarnevõimekust: kui kiiresti teenus paranduse tarnib, kui töökindel see on ning kuidas töötajad ja lepinglised tööd anonüümse küsitluse kaudu kogevad. Mõõtke ametnikke ja lepingulisi samal süsteemitaseme alusel, avaldage, milleks mõõtmine on, ja olge valmis seadusandjale põhjendama, et meeskonnapõhine tarnesuundumus on avaliku väärtuse ausam pilt kui ükski individuaalne skoor.

## Näited

**Idufirma.** Kahekümne inimesega idufirma märkab, et tarne on aeglustunud, kuigi kõik on hõivatud. Tootlikkuse armatuurlaua paigaldamise asemel korraldab inseneride juht kümne küsimusega DevEx küsitluse ja võtab põhilised torustiku ajad. Küsitlus ja andmed kattuvad: testikomplekt võtab kakskümmend kaks minutit ja kukub juhuslikult läbi, nii et inimesed koondavad muudatusi ja vahetavad oodates konteksti. Meeskond kulutab kaks nädalat ebastabiilsete testide parandamisele ja komplekti paralleelistamisele, lühendades selle neljale minutile. Juurutussagedus tõuseb iseenesest, rahulolu hüppab järgmises küsitluses ja selleks ei järjestatud ega hinnatud kedagi.

**Suurettevõte.** Neljakümne insenerimeeskonnaga pank tahab põhjendada jätkuvat investeeringut sisemisse platvormi. Platvormirühm võtab kasutusele tasakaalustatud mõõtmisprogrammi: kvartaalne DevEx küsitlus kõigis meeskondades, SPACE-laadsed signaalid ja DORA mõõdikud meeskonnatasemel tarne tervise suundumusena (peatükk 11.5). Otsustavalt võrreldakse meeskondi õiglaselt, võrreldes igaüht tema enda ajalise trajektooriga, mitte üksteisega, sest kontekstid erinevad metsikult. Andmed näitavad, et sillutatud teel (peatükk 8.4) olevad meeskonnad viivad uued insenerid sisse päevadega, mitte nädalatega, ja teatavad palju väiksemast kognitiivsest koormusest. See tõend, raamistatud sadade arendajate peale tagasivõidetud võimsusena, rahastab platvormi veel ühe aasta. Individuaalset telemeetriat teadlikult ei koguta.

**Riigisektor.** Föderaalne digiteenuste amet peab näitama seadusandjale, et inseneeria kulutused loovad väärtust, keskkonnas, kus väljundil pole turuhinda. Amet lükkab väljundteatri (dokumentide või suletud piletite loendamine) tagasi ning mõõdab tulemusi ja tarnevõimekust: kui kiiresti teenused paranduse tarnivad, kui töökindlad need on ning kuidas tööjõud ja lepinglised tööd anonüümse küsitluse kaudu kogevad. DORA-laadsed tarnesignaalid näitavad, kas moderniseerimine tegelikult parandab läbilaset ja stabiilsust, sidudes need avalike tulemustega, mitte toore tegevusega (peatükk 11.5). Kuna mõõtmine ei järjesta kunagi üksikisikuid ning lepinglisi ja ametnikke mõõdetakse samal süsteemitaseme alusel, väldib amet jälgimise ja moraali probleeme, mis sellised ettevõtmised põhja viivad, ja annab järelevalveorganitele ausa pildi väärtusest.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Tulemuslikkuse mõõtmise ja parandamise tasuvus on tagasivõidetud võimsus ning suures mahus on numbrid suured. Väikesed hõõrdumised korrutuvad suures organisatsioonis: kümneminutiline ehitus, mida sada inseneri tabab mitu korda päevas, on aastas tuhandeid inseneritunde ootamist. Lühendage seda ahelat ja olete lisanud märkimisväärse võimsuse kedagi värbamata. Peamine tasuvus on siin sama mis platvormitehnikas (peatükk 8.4): kallis inseneriaeg suunatakse ootamiselt ja rutiinselt käsitöölt väärtuslikule tööle.

Omamise kogukulu on mõõdukas, kuid päris. Maksate küsitlustööriistade ja nende käitamise distsipliini, torustike instrumenteerimise ning juhtimise tähelepanu eest suundumuste lugemisel ja nende järgi tegutsemisel. Suurem oht tasuvusele on mõõtmise halb tegemine. Üksainus manipuleeritud mõõdik või jälgimisprogramm võib anda negatiivse tulu: kuudepikkune numbri optimeerimine, samal ajal kui päris tulemused seisavad, pluss usalduse õõnestamine, mis teeb iga tulevase muutuse raskemaks. Mõõtmata jätmise kulu on hajus ja tohutu: hõõrdumine ja rutiinne töö kuhjuvad nähtamatult, vaneminsenerid põlevad läbi välditava raiskamise tõttu ja juhtkond ei oska öelda, kas investeeringud aitavad. Esitage juhtkonnale argument hoova ja aususena: väike, usaldatud ja tasakaalustatud mõõtmisprogramm, mis leiab, kus suur tööjõud aega kaotab, ja tasub end mitmekordselt hetkel, mil tegutsete esimese leiu põhjal.

## Antimustrid ja lõksud

- **Üks tootlikkuse mõõdik.** Iga üksiku numbriga (koodiread, kiirus, commit'id, tunnid) manipuleeritakse päevast, mil sellest saab siht.
- **Üksikisikute järjestamine.** Edetabelid ja individuaalsed „tootlikkuse skoorid“ hävitavad usalduse ja õpetavad mõõdikut optimeerima.
- **Mõõtmine jälgimisena.** Peen individuaalne telemeetria, mis toidab hindamisi, õõnestab psühholoogilist turvalisust, mida tõhus töö vajab.
- **Küsitlused ilma järeltegevuseta.** Küsida, kuidas töö tundub, ja siis midagi muutmata jätta õpetab lakkama ausalt vastamast.
- **Meeskondade toornumbrite võrdlemine.** Kontekstid erinevad; meeskondadevahelised kiiruse või DORA võrdlused karistavad ausust ja premeerivad manipuleerimist.
- **Väljundteater.** Toodetud artefaktide (dokumendid, piletid, tarnitud funktsioonid) loendamine, samal ajal kui päris tulemused jäävad mõõtmata, levinud seal, kus turuhinda pole.
- **DORA tulemushindamisel.** Hetkel, mil tarnemõõdikud hindavad inimesi, peidavad meeskonnad intsidente ja tükeldavad juurutusi ning signaal sureb.

## Küpsusmudel

- **Tase 1, algatamine:** tootlikkust hinnatakse kõhutunde või ühe manipuleeritava mõõdiku järgi, näiteks koodiread, kiirus või tunnid. Mõõtmine on juhuslik ja reaktiivne, hõõrdumine nähtamatu, kaebused anekdootlikud ja keegi ei oska öelda, kas organisatsioon paraneb.
- **Tase 2, arendamine:** mõned meeskonnad võtavad kasutusele põhitavad: mõned mõõdikud, sageli tegevusloendused, ja aeg-ajalt arendajakogemuse küsitlus. Tavad on meeskonniti ebajärjekindlad, andmeid kogutakse, kuid harva kasutatakse, toored meeskondadevahelised võrdlused hiilivad sisse ja puudub ühine põhimõte, mis kaitseks üksikisikuid järjestamise eest.
- **Tase 3, standardimine:** tasakaalustatud mõõtmisprogramm on dokumenteeritud ja rakendatud kogu organisatsioonis, kasutades SPACE-laadseid mõõtmeid, korrapärast DevEx küsitlust ja DORA-t tarnesignaalina (peatükk 11.5). Mõõdikud koondatakse poliitika järgi meeskondadele, üksikisikuid ei järjestata kunagi ja leiud viivad konkreetse tööni tagasisideahelate lühendamiseks ja rutiinse töö vähendamiseks (peatükk 9.1).
- **Tase 4, juhtimine:** programmi mõõdetakse ja juhitakse lähtetaseme suhtes. Tagasisideahelate ajad, küsitluse skoorid ja DORA suundumused kannavad kokkulepitud sihte ja neid jälgitakse ajas; iga meeskonda võrreldakse tema enda trajektooriga, mitte naabritega; platvormi ja rutiinse töö vähendamise investeeringuid põhjendatakse enne-ja-pärast andmetega tagasivõidetud võimsuse kohta ning iga signaali halvenemine käivitab ülevaatuse, mitte ei jää märkamata.
- **Tase 5, orkestreerimine:** mõõtmine on usaldatud, rutiinne ja kohanev. Taju- ja süsteemiandmeid trianguleeritakse, suundumused toidavad pidevat parendust, hõõrdumist ja kognitiivset koormust jahitakse ja eemaldatakse aktiivselt, mõõtmiskomplekti ennast muudetakse organisatsiooni muutudes ning tulemuslikkus on lõimitud äri- ja avalike tulemustega, laskmata ühelgi mõõdikul muutuda rikkuvaks sihiks.

## Arutelumõtted

1. Millist teie praegust mõõdikut saaks küüniline meeskond paisutada paremat tööd tegemata ja millega te selle asendaksite?
2. Kui saaksite lühendada täpselt ühte tagasisideahelat kogu organisatsioonis, milline tooks kõige rohkem võimsust tagasi?
3. Kuidas võrrelda paljusid meeskondi õiglaselt, kui kontekstid erinevad, loomata edetabelit, mis karistab ausust?
4. Kus on piir süsteemi mõõtmise ja üksikisiku jälgimise vahel ning kellel on teie organisatsioonis volitus seda jõustada?
5. Keskkonnas, kus väljundil pole turuhinda, näiteks riigiasutuses või sisemises platvormis, kuidas mõõta päris väärtust, mitte tegevust?
6. Mida te näitaksite arendajale tõestuseks, et selle kvartali küsitlus midagi muutis?

## Põhijäreldused

- Inseneride tootlikkus on mitmemõõtmeline. Lükake tagasi iga üksik number (koodiread, kiirus, commit'id, tunnid) *ainsa* mõõduna, sest Goodharti seadus tagab, et sellega manipuleeritakse.
- Kasutage **SPACE-raamistikku** (rahulolu ja heaolu, sooritus, tegevus, suhtlus ja koostöö, tõhusus ja voog), et hoida mitu mõõdet koos, nii et ühtki ei saaks üksinda manipuleerida.
- **Arendajakogemus** taandub tagasisideahelatele, kognitiivsele koormusele ja voole. Ahelate lühendamine ja koormuse eemaldamine on päris tootlikkus, mida tegevusloendused kunagi ei näita.
- **Trianguleerige** DevEx küsitluse tajuandmeid tööriistade süsteemiandmetega; kumbki parandab teist.
- Käsitlege **DORA** mõõdikuid meeskonnataseme tarnesignaalina, mitte edetabelina; nende põhjalik käsitlus on peatükis 11.5 ja torustik peatükis 11.2.
- Mõõtke **süsteemi**, mitte kunagi üksikisikut. Koondage meeskondadele, hoidke hindamine peatüki 1.3 eraldi inimlikes kanalites ja ärge laske mõõtmisel muutuda jälgimiseks.
- Kulutage tagasivõidetud aeg rutiinse töö vähendamisele (peatükk 9.1), koodiülevaatuse kiirendamisele (peatükk 2.5) ja teede sillutamisele (peatükk 8.4). Siduge tulemuslikkus äritulemustega, laskmata ühelgi mõõdikul muutuda rikkuvaks sihiks.

## Viited ja lisalugemine

- Nicole Forsgren, Margaret-Anne Storey, Chandra Maddila, Thomas Zimmermann, Brian Houck ja Jenna Butler, „The SPACE of Developer Productivity“ (*ACM Queue*, 2021): mitmemõõtmeline raamistik.
- Abi Noda, Margaret-Anne Storey, Nicole Forsgren ja Michaela Greiler, „DevEx: What Actually Drives Productivity“ (*ACM Queue*, 2023): tagasisideahelad, kognitiivne koormus ja voog.
- Nicole Forsgren, Jez Humble ja Gene Kim, *Accelerate: The Science of Lean Software and DevOps* (DORA mõõdikud ja nende uurimisalus).
- DORA, *Accelerate State of DevOps Report* (igal aastal): nelja mõõdiku taga olev jätkuv uurimisprogramm.
- Betsy Beyer, Chris Jones, Jennifer Petoff ja Niall Richard Murphy, toim, *Site Reliability Engineering* (rutiinne töö ja selle kõrvaldamine).
- Matthew Skelton ja Manuel Pais, *Team Topologies* (kognitiivne koormus esmajärgulise kavandamismurena).
- Mihaly Csikszentmihalyi, *Flow: The Psychology of Optimal Experience* (vooseisundi algallikas).
- Tom DeMarco ja Timothy Lister, *Peopleware: Productive Projects and Teams* (keskendumine, katkestused ja tootlikkuse inimlik pool).
- Goodhart, C. A. E., „Problems of Monetary Management: The UK Experience“ (1975): Goodharti seaduse algallikas; vaadake ka Marilyn Strathern'i laialt tsiteeritud sõnastust.
- USA valitsuse aruandlusamet (GAO), tulemuslikkuse mõõtmise juhised: väärtuse mõõtmine turuvälistes avaliku sektori keskkondades.
