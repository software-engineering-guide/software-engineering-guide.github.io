# 2.2 Tarkvara kavandamise põhimõtted

## Ülevaade ja motivatsioon

Tarkvara kavandamise põhimõtted on rusikareeglid koodi paigutamiseks nii, et seda saaks aja jooksul mõista, muuta ja laiendada. Need hõlmavad nimelisi lühendeid ([SOLID](https://en.wikipedia.org/wiki/SOLID) viie [objektorienteeritud](https://en.wikipedia.org/wiki/Object-oriented_programming) kavandamise põhimõtte jaoks, [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) ehk ära korda ennast, [KISS](https://en.wikipedia.org/wiki/KISS_principle) ehk hoia lihtsana, [YAGNI](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it) ehk sul pole seda vaja), struktuurimõisteid ([sidusus](https://en.wikipedia.org/wiki/Coupling_(computer_programming)), [kooskõla](https://en.wikipedia.org/wiki/Cohesion_(computer_science)), [vastutuste eraldamine](https://en.wikipedia.org/wiki/Separation_of_concerns)), kataloogitud [kavandamismustreid](https://en.wikipedia.org/wiki/Software_design_pattern), kõrgema taseme modelleerimise lähenemisi nagu [valdkonnapõhine disain](https://en.wikipedia.org/wiki/Domain-driven_design) (tarkvara modelleerimine ärivaldkonna keeles) ning valikut objektorienteeritud, [funktsionaalse](https://en.wikipedia.org/wiki/Functional_programming) ja [andmekeskse](https://en.wikipedia.org/wiki/Data-oriented_design) stiili vahel. Ükski neist pole seadus. Need on kokkusurutud kogemus ja neid tuleb rakendada otsustusvõimega.

Suurte meeskondade jaoks on ühiste põhimõtete väärtus koordineerimine. Kui sajad insenerid töötavad sama süsteemi kallal, vajavad nad kavandamisaruteludeks ühist sõnavara ja ühiseid vaikeväärtusi, et sõltumatult kirjutatud moodulid sobiksid kokku. Hea kavand laseb paljudel inimestel muuta süsteemi paralleelselt ilma pidevate kokkupõrgeteta. See hoiab süsteemi ka muudetavana kümne aasta pärast, mis on suurettevõtete ja riigiasutuste süsteemide tavaline eluiga, kaua pärast algsete autorite ametiaega.

Kriitiline oskus pole põhimõtete päheõppimine. See on teadmine, millal igaüks neist teid eksitab. Igal põhimõttel on rikkerežiim: DRY võib toota vale abstraktsiooni, SOLID võib toota tarbetut kaudsust, YAGNI võib näljutada laiendatavust, mida te tõesti vajate. See peatükk käsitleb põhimõtteid rakendusalaga tööriistadena ning rõhutab sidusust ja kooskõla kui sügavamaid omadusi, mida lühendid püüavad teenida.

## Põhiprintsiibid

- Juhtige esmalt sidusust ja kooskõla; enamik nimelisi põhimõtteid on kaudsed viisid nende kahe omaduse parandamiseks.
- Optimeerige muutuseks: hea kavand minimeerib nende muudatuste kulu, mida te tegelikult tegema peate.
- Eelistage kõige lihtsamat praegu toimivat kavandit, kuid hoidke piirid seal, kus muutus on tõenäoline.
- Kordus on odavam kui vale abstraktsioon; oodake, kuni muster on selge.
- Tehke sõltuvused selgeks ja suunake need stabiilsete asjade poole.
- Modelleerige valdkonda valdkonna keeles; joondage tarkvara piirid äripiiridega.
- Valige paradigmad probleemi, mitte ideoloogia järgi; enamik suuri süsteeme on pragmaatiliselt segatud.

## Soovitused

### Kasutage SOLID-it objektiivina, mitte kontrollnimekirjana

Rakendage ühe vastutuse põhimõtet moodulite kooskõlas hoidmiseks, sõltuvuse inversiooni sõltuvuste suunamiseks abstraktsioonidele seal, kus piir on tõesti olemas, ning avatud-suletud põhimõtet seal, kus laienduskohad on päris. Ärge tootke liideseid, tehaseid ja kihte lihtsalt lühendi rahuldamiseks, kui realisatsioone on ainult üks ja teist pole silmapiiril. Kaudsusel on hind ja te maksate seda iga lugemisega.

### Rakendage DRY-d teadmisele, mitte tekstile

DRY tähendab ühe autoriteetse *teadmise* mitte dubleerimist. See ei tähenda ainult sarnase välimusega ridade kõrvaldamist. Kaks sarnaselt välja nägevat koodijuppi, mis muutuvad eri põhjustel, peaksid jääma eraldi. Eelistage veidi kordust enneaegsele ühisele abstraktsioonile, mis seob omavahel seoseta asju. Eraldage abstraktsioon siis, kui päris muster on ilmnenud kaks või kolm korda.

### Laske KISS-il ja YAGNI-l spekulatsioonile vastu panna

Ehitage nõuete järgi, mis teil on, mitte kujutlete. Vältige spekulatiivset üldistust, näiteks konfigureeritavaid raamistikke, pluginasüsteeme ja laienduskohti, mida keegi pole küsinud. Vastukaaluks on mõni paindlikkus tõesti odavam sisse ehitada varakult, näiteks stabiilne liides või puhas õmblus. YAGNI argumenteerib spekulatiivse *teostuse*, mitte läbimõeldud piiride vastu.

### Kavandage selgelt madala sidususe ja tugeva kooskõla jaoks

Pange iga moodul tegema üht hästi määratletud asja (kooskõla) ning sõltuma võimalikult vähestest teistest moodulitest kitsaste liideste kaudu (madal sidusus). Kavandit üle vaadates küsige, millised muudatused levivad üle moodulite piiride. Need lained on sidususe tõeline mõõt. Vastutuste eraldamine on sama mõte kihtidele ja läbivatele muredele rakendatuna.

### Kasutage kavandamismustreid sõnavarana ja rakendage antimustreid hoiatustena

Mustrid on korduvate lahenduste kasulikud ühised nimed. Haarake mustri järele siis, kui probleem sellele tegelikult vastab. Ärge suruge mustreid peale, et paista rafineeritud, sest mustritest pungil kood on sageli ülekonstrueerimise märk. Õppige levinud [antimustreid](https://en.wikipedia.org/wiki/Anti-pattern) (jumalobjektid, sobimatud aneemilised mudelid, suured mudapallid, hajutatud monoliidid) diagnostiliste siltidena.

### Võtke valdkonnapõhine disain kasutusele, kus valdkond on keerukas

Rikaste ärireeglitega süsteemides kasutage DDD taktikalisi ja strateegilisi tööriistu: valdkonnaekspertidega jagatud kõikjalolevat keelt, piiritletud kontekste, mis lõikavad süsteemi sõltumatult modelleeritavateks tükkideks, ja kontekstikaarte, mis kirjeldavad, kuidas need tükid suhestuvad. Piiritletud kontekstid on eriti väärtuslikud ettevõtte mastaabis, sest need joondavad meeskonna omandi mudeli piiridega. DDD on lihtsate [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) (loo, loe, uuenda, kustuta) süsteemide jaoks liiast.

### Valige paradigmad sobivuse järgi

Kasutage objektorientatsiooni olekuga käitumise kapseldamiseks ja valdkondade modelleerimiseks. Kasutage funktsionaalset stiili teisenduste, samaaegsuse ja ennustatavuse jaoks [muutumatuse](https://en.wikipedia.org/wiki/Immutable_object) kaudu. Kasutage andmekeskset kavandamist seal, kus domineerivad jõudlus ja vahemälu käitumine. Suured süsteemid segavad kõiki kolme. Tehke valik komponendi kaupa ja hoidke stiilide piirid puhtad.

## Kompromissid: plussid ja miinused

| Põhimõte / lähenemine | Hästi rakendatuna | Rikkerežiim |
|---|---|---|
| SOLID | Selged õmblused seal, kus muutus toimub; testitavad üksused | Liideste ja kihtide paljunemine; kasutu kaudsus |
| DRY | Päris teadmise üks tõeallikas | Vale abstraktsioon, mis seob seoseta koodi |
| KISS / YAGNI | Saledad, mõistetavad süsteemid | Alakavandatud õmblused; vajaliku paindlikkuse kallis tagantjärele lisamine |
| Kavandamismustrid | Ühine sõnavara; tõestatud struktuurid | Mustrite lastikultus; juhuslik keerukus |
| Valdkonnapõhine disain | Joondatud mudelid ja meeskonnad; taltsutatud keerukus | Raske tseremoonia lihtsates valdkondades; valesti paigutatud kontekstipiirid |
| Funktsionaalne / muutumatu | Ennustatavus; turvalisem samaaegsus | Kohmakas sobivus olemuslikult olekuga probleemidele; jõudluse üllatused |

Korduv pinge on alakavandamise ja ülekavandamise vahel. Alakavandatud süsteemid koguvad sidusust ja muutuvad jäigaks. Ülekavandatud süsteemid upuvad abstraktsiooni, mida keegi peab mõistma ja hooldama. Vastus pole fikseeritud punkt. See on distsipliin: lükake otsused edasi, kuni teil on piisavalt teavet, hoides samal ajal õmblused, mis lasevad meelt muuta.

## Küsimused meeskonnaga arutamiseks

1. **Mis on teie konkreetne lävi ühise abstraktsiooni eraldamiseks ja kuidas takistate DRY-d tootmast valet?** See peatükk ütleb otse, et kordus on odavam kui vale abstraktsioon ja et enne eraldamist tuleks oodata, kuni muster on ilmnenud kaks või kolm korda. Suures meeskonnas on oht, et keegi toob kaks sarnast koodijuppi üle meeskonnapiiride ühisesse moodulisse ja seejärel levib iga ühe kutsuja tulevane muudatus teisele. Tooge signaal, kas duplikaadid muutuvad samal põhjusel või lihtsalt näevad praegu sarnased välja. Leppige kokku kolme reegel ja nõudke, et kandidaatabstraktsioon oleks enne kutsujate sidumist tegelikult koos muutunud. See üks kokkulepe hoiab ära sidususe klassi, mida on kallis lahti harutada, kui paljud meeskonnad sellest sõltuvad.

2. **Kuidas teete sidususe ja kooskõla kavandamise ülevaatuses nähtavaks, selle asemel et jätta need kõhutunde hooleks?** Põhiprintsiibid seavad sidususe ja kooskõla igast lühendist kõrgemale ning määratlevad sidususe muudatustena, mis levivad üle mooduli piiride. Intuitsioon ei skaleeru sadade inseneride peale, kellest igaüks näeb ainult oma nurka süsteemist. Tooge tõendid, mida masin saab toota: sõltuvusgraafikud ja koosmuutumise andmed, mis näitavad, milliseid mooduleid samades commit'ides pidevalt koos muudetakse. Lisage selge ülevaatuse küsimus, mis küsib, milliseid mooduli piire muudatus sunnib teid ületama. Kui kaks moodulit muutuvad alati koos, on see märk kas need ühendada või parandada nendevaheline piir.

3. **Kus on teie süsteemides piir piisavalt rikka valdkonna, mis õigustab valdkonnapõhist disaini, ja lihtsa CRUD rakenduse vahel, kus see on liiast?** Peatükk soovitab DDD piiritletud kontekste just sellepärast, et need joondavad meeskonna omandi mudeli piiridega, ning hoiatab, et DDD on lihtsate loo-loe-uuenda-kustuta süsteemide jaoks liiast ja taandub päris modelleerimiseta tseremooniaks. Kummas tahes suunas eksimine on kulukas: raske DDD õhukeses valdkonnas matab lihtsa rakenduse tseremooniasse, samas kui laialivalguv ühine mudel paljude meeskondade vahel sunnib pidevat meeskondadevahelist koordineerimist. Tooge signaalid, mis tegelikult otsustavad: ärireeglite tihedus ja see, kui paljudel meeskondadel on vaja tükke sõltumatult omada. Reserveerige strateegiline masinavärk keerukale tuumale ja laske lihtsatel servadel lihtsaks jääda. See hoiab teid eemal nii DDD teatrist kui ka suurest mudapallist.

4. **Millal on abstraktsioon, liides või kavandamismuster oma lisatava kaudsuse väärt ja kellel on volitus nimetada kavandit ülekonstrueerituks?** See peatükk ütleb sõnaselgelt, et kaudsusel on hind, mida maksate iga lugemisega, ja et liideste, tehaste ja kihtide tootmine SOLID-i rahuldamiseks või rafineerituna paistmiseks on rikkerežiim. Suures meeskonnas töötab surve vastupidises suunas: ülevaatajad lasevad lisaabstraktsiooni läbi, sest see näeb distsiplineeritud välja, ja keegi ei taha olla see, kes vaidleb väiksema struktuuri eest. Vastukaal on päris, sest mõned õmblused teenivad oma koha tõesti välja ja nende hilisem eemaldamine on kallis. Tooge arutelule konkreetsed tõendid: mitu realisatsiooni liidesel täna tegelikult on, kui sageli on laienduskoht kunagi paindunud ja mitu faili peab lugeja avama ühe koodiraja jälgimiseks. Leppige kokku, et üks realisatsioon ilma teist silmapiiril on vaikimisi põhjus see sisse tuua, ja nimetage, kes tohib kavandit ülekonstrueerituks nimetada, ilma et see kõlaks solvanguna. Suurettevõtete ja riigiasutuste süsteemides, mis elavad oma autoritest kümme aastat kauem, on põhjendamatu kaudsus maks, mida iga tulevane hooldaja maksab, seega käsitlege küsimust „mida see abstraktsioon meile annab“ püsiva ülevaatuse küsimusena, mitte isikliku väljakutsena.

5. **Kuidas otsustate, millist paradigmat iga komponent kasutab, objektorienteeritud, funktsionaalset või andmekeskset, ja kuidas hoiate nende piirid puhtad?** Peatükk väidab, et suured süsteemid on pragmaatiliselt segatud ja et valida tuleks komponendi kaupa sobivuse järgi, kasutades objektorientatsiooni olekuga valdkondade jaoks, funktsionaalset stiili teisenduste ja samaaegsuse jaoks ning andmekeskset kavandamist seal, kus domineerivad jõudlus ja vahemälu käitumine. Juhtimata jäetuna saab paradigma valikust see, kes moodulit esimesena kirjutas, ning muudetav olek lekib sellesse, mis peaks olema puhtad teisendused, või funktsionaalne purism võitleb olemuslikult olekuga probleemiga. Tooge tõendid selle kohta, kus teie päris valu asub: millised komponendid on peidetud oleku tõttu raskesti testitavad, millised kuumad rajad on vahemäluga piiratud ja kus praegune stiil sunnib kohmakaid kõrvalteid. Otsustage iga kihi vaikeparadigma teadlikult ja pange kirja, kuhu stiilide õmblused langevad, et funktsionaalne tuum ja imperatiivne serv ei voolaks teineteisesse. Reguleeritud või riiklikus süsteemis, kus arvutus peab olema antud perioodi kohta auditeeritav ja taasesitatav, on muutumatu funktsionaalne tuum sageli vastavusnõue, mitte maitse, ja see piirang peaks piiri juhtima, mitte sellele järgnema.

6. **Kuidas hoiate need põhimõtted dogmaks kivistumast ja kuhu salvestate kavandamisotsuse taga oleva põhjenduse, et tulevane meeskond saaks selle uuesti läbi vaadata?** Igal selle peatüki põhimõttel on rakendusala ja rikkerežiim ning kogu raamistus käsitleb neid tööriistadena, mida rakendada otsustusvõimega, mitte jõustatavate seadustena. Suures meeskonnas muutub põhimõte vaikselt reegliks: DRY keelab igasuguse korduse, SOLID nõuab igale klassile liidest ja pragmaatilised erandid blokeeritakse ülevaatusel inimeste poolt, kes tsiteerivad lühendit, mitte tulemust. Pinge on, et mõni järjepidevus aitab tõesti sadadel inseneridel koordineerida, nii et iga põhimõtet ei saa lihtsalt valikuliseks kuulutada. Tooge näited, kus põhimõtte sõna-sõnaline järgimine andis halvema kavandi, ja tooge otsuste kirjed, kui neid on, mis selgitavad, miks antud piir või abstraktsioon olemas on. Leppige kokku, et põhimõtted on vaikeväärtused, millest insener võib kirja pandud põhjusega kõrvale kalduda, ning jäädvustage olulised kavandamisvalikud lühikeses arhitektuuriotsuse kirjes, et järgmine meeskond päriks põhjenduse, mitte ainult koodi. Suurettevõtete ja avaliku sektori süsteemides, kus algsed autorid on ammu läinud ja auditid küsivad, miks süsteem on just sellise kujuga, on see kirjalik rada vahe kavandi vahel, mida tulevased meeskonnad saavad turvaliselt muuta, ja sellise vahel, mida nad kardavad puudutada.

## Sektori vaade

**Idufirma.** Eelistage kõige lihtsamat tarnitavat kavandit ja hoidke üht hästi tükeldatud moodulit, kuni päris teine kasutusjuht sunnib õmblust. Teie napim ressurss on inseneride tähelepanu, seega on enneaegsed liidesed, kihid ja spekulatiivsed raamistikud puhas kulu. Järgige enne mis tahes ühise abstraktsiooni eraldamist kolme reeglit ja laske YAGNI-l tappa laienduskohad, mida keegi pole veel küsinud.

**Väikeettevõte.** Kui pole eraldi arhitekti ja eelarve on kitsas, toetuge ostetud raamistikesse ja teekidesse juba sisse ehitatud kavandile, mitte ärge leiutage oma mustreid. Reserveerige kohandatud kavandamispingutus käputäiele reeglitele, mis on tõesti teie äri, ja hoidke kõik muu tavapärane, et lepinguline või uus töötaja saaks seda lugeda. Veidi kordust, mida mõistate, lööb nutikat abstraktsiooni, mida suudab hooldada ainult selle autor.

**Suurettevõte.** Ühiste põhimõtete tasu on koordineerimine paljude meeskondade vahel: ühine sõnavara kavandamise ülevaatuseks ja piiritletud kontekstid, mis joondavad mudeli piirid meeskonna omandiga, nii et rühmad arenevad sõltumatult. Juhtige sidusust ja kooskõla selgelt sõltuvus- ja koosmuutumise andmetega ning salvestage olulised kavandamisotsused, et süsteemid püsiksid muudetavad kaua pärast autorite edasiliikumist. Kaitske võrdselt nii meeskondi siduva vale abstraktsiooni kui ka iga lugejat maksustava ülekonstrueerimise eest.

**Riigisektor.** Auditeeritavus ja taasesitatavus määravad sageli kavandi. Muutumatu funktsionaalne tuum laseb ajaloolist arvutust antud perioodi kohta täpselt taasesitada, mida peidetud muudetava olekuga puntrasse läinud objektigraaf ei suuda garanteerida. Eelistage kontekstipiiridel ühiste tabelite asemel selgeid avaldatud lepinguid ning hoidke kavand ja selle otsuste kirjed arusaadavana audiitoritele ja meeskonnale, kes pärib süsteemi kümne aasta pärast.

## Näited

**Idufirma.** Kolme inseneriga idufirma, mis ehitab oma esimest toodet, paneb vastu soovile jagada iga funktsioon liideste ja tehaste kihtideks, hoides üht hästi tükeldatud moodulit, kuni ilmneb päris teine kasutusjuht. Kui sama loogika ilmub kolmandat korda registreerumise ja arvelduse voogudes, eraldavad nad ühe väikese ühise funktsiooni, mitte spekulatiivse raamistiku. See hoiab koodibaasi piisavalt väikese, et igaüks suudab selle peas hoida, ning vähesed õmblused, mille nad tõmbavad, langevad sinna, kus toode muutub kõige tõenäolisemalt.

**Suurettevõte.** Suur kindlustusplatvorm modelleerib poliisi, kahjukäsitlust ja arveldust eraldi piiritletud kontekstidena, millest igaühte omab pühendunud meeskond oma andmemudeli ja teenuse piiriga. Kus kontekstid kohtuvad, näiteks kui kahjunõue viitab poliisile, suhtlevad nad selgete avaldatud lepingute, mitte ühiste andmebaasitabelite kaudu. See laseb kolmel meeskonnal sõltumatult areneda ja kõikjalolev keel hoiab vestlused kindlustusandjate ja aktuaaridega täpsed. Varasem versioon jagas üht laialivalguvat mudelit ja iga muudatus nõudis meeskondadevahelist koordineerimist.

**Riigisektor.** Riiklik maksutöötlussüsteem eelistab oma arvutusmootoris teadlikult andmekeskset funktsionaalset tuuma. Maksureegleid väljendatakse puhaste teisendustena muutumatute sisendkirjete üle, mis teeb need auditeeritavaks, testitavaks ja antud maksuaasta kohta taasesitatavaks. Imperatiivsed olekuga osad (töövoog, teavitused) hoitakse servades. Audiitorid saavad osutada konkreetsele reegli versioonile ja taasesitada iga ajaloolise arvutuse täpselt, mis on õiguslik nõue, mida peidetud muudetava olekuga puntrasse läinud objektigraaf ei suudaks garanteerida.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Kavandi kvaliteet on investeering süsteemi *muudetavusse* ja muudetavus domineerib omamise kogukulus. Suurem osa süsteemi kulust langeb pärast esimest väljalaset muutmisele ja laiendamisele. Hästi kavandatud süsteemid hoiavad muutuse kulu aja jooksul enam-vähem ühtlasena. Kehvasti kavandatud süsteemides ronib iga muudatuse kulu, kuni süsteem muutub tegelikult muutmatuks ja tuleb ümber kirjutada, mis on kõige kallim tulemus.

Kasutuselevõtu kulu on peamiselt oskus ja ülevaatuse distsipliin: põhimõtete õpetamine ja kavandamisaja ette kulutamine. Mittekasutuselevõtu kulu on [tehnilise võla](https://en.wikipedia.org/wiki/Technical_debt) aeglane kuhjumine, langev tarnekiirus, tõusev defektide määr ja lõpuks kallid ümberkirjutamised. Juhtkonnale põhjendamiseks siduge kavandamise distsipliin tarne ennustatavuse ja ümberkirjutamisprogrammide vältimisega ning jälgige eelnäitajaid, nagu muudatuste ebaõnnestumise määr ja võrreldavate funktsioonide teostamise aeg läbi aja. Hoiduge ka vastupidise rikke eest: üleinvesteerimine kavandisse ebakindlate tulevikute nimel hävitab samuti väärtust. Seega on argument *kohase* kavandi poolt, kalibreeritud selle järgi, kui tõenäoline ja kallis on tulevane muutus.

## Antimustrid ja lõksud

- **Spekulatiivne üldisus:** laiendatavuse ehitamine kujuteldavatele nõuetele, mis kunagi ei saabu.
- **Vale abstraktsioon:** seoseta koodi sundimine koos DRY rahuldamiseks, luues sidususe, mis on halvem kui kordus.
- **Mustrite lastikultus:** kavandamismustrite rakendamine nende endi pärast, lisades kasutu kaudsuse.
- **Aneemilised või jumalobjektid:** käitumiseta mudelid või kõike tegevad objektid; mõlemad annavad märku valesti paigutatud vastutustest.
- **Hajutatud monoliit:** füüsiliselt jagatud, kuid endiselt tihedalt seotud teenused, mis ühendavad mõlema lähenemise kulud.
- **Suur mudapall:** tajutava struktuurita; iga muudatus riskib kõigega.
- **DDD teater:** sõnavara ja kaustastruktuuri ülevõtmine ilma valdkonna modelleerimiseta, mis annab sellele väärtuse.

## Küpsusmudel

- **Tase 1, algatamine:** kavand on juhuslik ja reaktiivne; sidusus kuhjub kontrollimatult; põhimõtted on tundmatud või neid kasutatakse loosungitena ning abstraktsioonid ilmuvad või kaovad üksikisiku harjumuse järgi.
- **Tase 2, arendamine:** meeskonnad tunnevad põhimõtteid ja rakendavad neid, kuid ebajärjekindlalt ja sageli dogmaatiliselt; mõned rühmad juhivad sidusust ja kooskõla teadlikult, teised mitte ning organisatsioonis puudub ühine sõnavara.
- **Tase 3, standardimine:** ühine kavandamise sõnavara, abstraktsioonide eraldamise kolme reegel, sidususe ja kooskõla analüüs ning meeskondadega joondatud piiritletud kontekstid on dokumenteeritud ja oodatavad kogu organisatsioonis ning rakendatakse järjepidevalt kavandamise ülevaatusel, mitte ei jäeta individuaalse maitse hooleks.
- **Tase 4, juhtimine:** kavandi tervist mõõdetakse lähtetaseme suhtes: sidususe ja koosmuutumise andmeid, muudatuste ebaõnnestumise määra ja võrreldavate funktsioonide teostamise aega jälgitakse ajas, nii et abstraktsioone ja piire lisatakse, hoitakse või eemaldatakse tõendite põhjal ning ülekonstrueerimine ja vale abstraktsioon tabatakse andmetega, mitte arvamusega.
- **Tase 5, orkestreerimine:** kavandamise distsipliin on lõimitud tarne ja riskiplaneerimisega kogu organisatsioonis; põhimõtteid rakendatakse nüansiga ja teadaolevate rikkerežiimidega; paradigma ja piiride valikud on teadlikud ja neid vaadatakse pidevalt uuesti läbi ning organisatsioon refaktoorib, piiritleb ümber ja lõpetab abstraktsioone rutiinselt, kui valdkond ja tõendid nihkuvad.

## Arutelumõtted

- Kuidas eristada vajalikku õmblust spekulatiivsest üldisusest enne, kui teil on tulevane nõue?
- Millal on DRY viinud teie meeskonna vale abstraktsioonini ja kuidas te selle ära tundsite?
- Kuhu peaksid langema piiritletud kontekstide piirid ja kui tihedalt peaksid need peegeldama organisatsiooniskeemi?
- Kui palju kavandamist peaks teie kontekstis eelnema koodile ja kuidas te otsuseid salvestate?
- Millised teie süsteemi osad saaksid kasu funktsionaalsemast või andmekesksemast stiilist?
- Kuidas hoida kavandamise põhimõtted kivistumast dogmaks, mis seisab pragmaatiliste erandite vastu?

## Põhijäreldused

- Sidusus ja kooskõla on omadused, mis loevad; lühendid on vahendid nende eesmärkide saavutamiseks.
- Igal põhimõttel on rikkerežiim; teadke, millal igaüks eksitab.
- Eelistage veidi kordust enneaegsele või valele abstraktsioonile.
- Kasutage DDD-d ja piiritletud kontekste keerukate valdkondade joondamiseks meeskonna omandiga.
- Valige paradigmad sobivuse järgi; suured süsteemid on pragmaatiliselt segatud.
- Kavandage muudatuste jaoks, mida te tegelikult vajate, vältides nii ala- kui ka ülekavandamist.

## Viited ja lisalugemine

- Robert C. Martin, *Clean Architecture* ja *Agile Software Development, Principles, Patterns, and Practices*
- Eric Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software*
- Vaughn Vernon, *Implementing Domain-Driven Design*
- Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides, *Design Patterns: Elements of Reusable Object-Oriented Software*
- Martin Fowler, *Refactoring: Improving the Design of Existing Code* ja *Patterns of Enterprise Application Architecture*
- David L. Parnas, *On the Criteria to Be Used in Decomposing Systems into Modules*
- Sandi Metz, *Practical Object-Oriented Design*
