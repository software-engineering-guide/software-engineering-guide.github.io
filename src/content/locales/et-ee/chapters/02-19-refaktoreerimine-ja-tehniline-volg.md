# 2.19 Refaktoreerimine ja tehniline võlg

## Ülevaade ja motivatsioon

[Refaktoreerimine](https://en.wikipedia.org/wiki/Code_refactoring) on koodi sisemise struktuuri muutmine ilma selle väljastpoolt nähtavat tegevust muutmata. Nimetate muutuja ümber, jagate pika funktsiooni, eraldate klassi, harutate tingimuste puntra millekski, mida lugeja suudab jälgida, ja programm käitub täpselt nagu enne. See viimane osa ongi kogu distsipliin. Refaktoreerimine on määratluse poolest käitumist säilitav ning hetkel, mil te ka käitumist muudate, ei refaktoreeri te enam, vaid teete kaht riskantset asja korraga ja peidate kummagi teise taha. See peatükk käsitleb neid teadlikult eraldi tegudena, sest nende segiajamine on koht, kus enamik refaktoreerimisest läheb valesti.

Suures meeskonnas loeb see rohkem kui üksikarendaja jaoks, sest kood, mida koristate, on kood, mida sajad teised inimesed loevad, millest sõltuvad ja mida kardavad puudutada. Refaktoreerimine on see, kuidas ühine koodibaas püsib aastate ja personalivahetuse üle elamiskõlblik. See seostub otse tarkvara konstrueerimisega (peatükk 2.9), kus määratakse igapäevase kodeerimise kvaliteet, ja testimisstrateegiaga (peatükk 2.4), mis on turvavõrk, mis üldse refaktoreerimise turvaliseks teeb. See seostub ka raskema küsimusega [tehnilisest võlast](https://en.wikipedia.org/wiki/Technical_debt): otseteede, vananevate kavandite ja edasi lükatud koristamise kogunenud kulu, mis teeb iga tulevase muudatuse aeglasemaks. Refaktoreerimine on peamine viis selle võla tasumiseks, seega kuuluvad need kaks teemat ühte peatükki.

Suurettevõtete ja riigiasutuste keskkonnas panused tõusevad. Need süsteemid on pikaealised, sageli aastakümneid vanad ning sageli auditi ja muudatuste ohjamise režiimide all, mis käsitlevad iga koodimuudatust juhitud sündmusena. Kodanike toetuste süsteemi ei saa lihtsalt pika nädalavahetuse jooksul ümber kirjutada; moderniseerite seda väikeste pööratavate tõenditel põhinevate sammudega, mida distsiplineeritud refaktoreerimine just annabki. Selle töö koordineerimine paljude meeskondade ja pikaealiste süsteemide vahel (peatükk 10.4) on suuremahulise inseneeria üks määravaid väljakutseid ning selle ebaõnnestumine on see, kuidas organisatsioonid jäävad kinni, suutmata muuta tarkvara, mida nad enam ei mõista.

## Põhiprintsiibid

- Refaktoreerimine säilitab käitumise; kui muudate seda, mida kood teeb, on see eraldi muudatus, tehtud eraldi.
- Usaldusväärne testikomplekt on turvalise refaktoreerimise eeltingimus, mitte valikuline lisa.
- Töötage väikeste nimeliste pööratavate sammudega ja hoidke kood iga järel töötavana.
- Tehke tehniline võlg nähtavaks ja jälgitavaks, siis rahastage tasumist püsiva võimsusena, mitte kangelaslikkusega.
- Refaktoreerige koodi, mida juba muudate, kus koristamine teenib oma koha välja.
- Mitte kogu võlg pole tasumist väärt; stabiilse, harva puudutatava või peagi lõpetatava koodi võib rahule jätta.
- Mõõtke sisemist kvaliteeti otsustuse teavitamiseks, mitte kunagi manipuleeritava sihina.

## Soovitused

### Hoidke refaktoreerimine ja käitumise muutmine rangelt lahus

Otsustage enne alustamist, kumba teete, ja ärge kunagi hägustage neid ühes commit'is. Refaktoreerides peavad enne läbinud testid läbima ka pärast, muutmata, sest jälgitav käitumine pole liikunud. Käitumist muutes tehke seda eraldi commit'ina oma testidega. Põhjus on praktiline: kui segatud muudatus midagi lõhub, ei saa te öelda, kas vea tõi sisse ümberstruktureerimine või käitumise muudatus, ja koodiülevaatusel (peatükk 2.5) ei saa ülevaataja kummagi poole üle puhtalt arutleda. Toimiv harjumus on Martin Fowleri kahe mütsi reegel: kannate alati kas refaktoreerimise mütsi või funktsiooni mütsi, teate kumba ja vahetate teadlikult. Eraldi commit'id teevad ka [versioonihalduse](https://en.wikipedia.org/wiki/Version_control) ajaloo loetavaks, nii et riket poolitav insener saab puhtad refaktoreerimise commit'id kindlalt vahele jätta.

### Rajage enne ümberstruktureerimist usaldusväärne turvavõrk

Testideta refaktoreerimine on lihtsalt redigeerimine ja lootmine. Enne millegi olulise ümberstruktureerimist on vaja komplekti, mida usaldate, et see tabaks käitumise muutuse, kui selle põhjustate, mis on testimisstrateegia (peatükk 2.4) tuumargument. Juba hea katvusega koodi puhul käivitage testid, refaktoreerige väikeste sammudega ja käivitage need iga sammu järel uuesti. Testideta pärandkoodi puhul on aus käik kirjutada kõigepealt [iseloomustavad testid](https://en.wikipedia.org/wiki/Characterization_test). Iseloomustav test ei väida, mida kood peaks tegema; see jäädvustab, mida kood tegelikult praegu teeb, ka selle veidrused, nii et iga käitumise muutus ilmneb läbikukkuva testina. Michael Feathers populariseeris selle lähenemise just selleks olukorraks, milles suured organisatsioonid elavad: kood, mis töötab, loeb ja millel pole teste. Kui praegune käitumine on kinnitatud, saate selle all turvaliselt refaktoreerida ja alles siis käitumist selle peal muuta.

### Õppige koodilõhnu ära tundma ja rakendage väikeseid nimelisi refaktoreeringuid

[Koodilõhn](https://en.wikipedia.org/wiki/Code_smell) on pinnapealne märk, et selle all võib miski tähelepanu vajada: liiga pikaks kasvanud funktsioon, liiga palju teadev klass, korduv loogika, pikk parameetrite loend, nimed, mis valetavad oma tegevuse kohta. Lõhn on vihje, mitte otsus, seega uurige seda, mitte ärge kuuletuge pimesi. Vastus on väike nimeline refaktoreering Fowleri kataloogist: funktsiooni eraldamine (Extract Function), muutuja ümbernimetamine (Rename Variable), meetodi teisaldamine (Move Method), tingimuslause asendamine polümorfismiga (Replace Conditional with Polymorphism) ja kümneid veel. Nimeliste käikude kasutamise väärtus on, et igaüks on väike, mõistetav, mehaaniliselt turvaline ja sageli otse IDE toetatud. Suured parendused koostate paljudest väikestest usaldusväärsetest sammudest, hoides koodi kogu aeg rohelisena, selle asemel et teha üks suur hüpe, mida te ei saa kontrollida.

### Eelistage juhuslikku refaktoreerimist ja reserveerige kampaaniad päris struktuuriliseks vajaduseks

Suurem osa refaktoreerimisest peaks olema juhuslik, põimitud juba tehtavasse töösse. Skaudipoisi reegel võtab selle kokku: jätke kood veidi puhtamaks, kui selle leidsite. Kui puudutate faili funktsiooni lisamiseks või vea parandamiseks, mõistate seda nurka juba ning väikesed koristused seal liituvad ajas, vajamata kellegi luba ega eraldi eelarvet. Planeeritud refaktoreerimiskampaaniad, kus meeskond peatab funktsioonide töö suure ala ümberstruktureerimiseks, on vahel vajalikud, kuid need on kallid, raske ajakavasse tootesurve vastu mahutada ja riskantsed, kui ala on halvasti testitud. Reserveerige kampaaniad struktuurilistele probleemidele, milleni juhuslik koristamine ei ulatu, ja põhjendage tõenditega makstava muutmiskulu kohta. Eelistage väikeste koristuste püsivat tilkumist; see on vastupidavam kui aeg-ajalt kangelaslik ümberkirjutus.

### Kasutage suure struktuurimuutuse jaoks kägistaja-viigipuu mustrit

Kui tervet alamsüsteemi on vaja asendada, ärge proovige suure pauguga ümberkirjutust, mis jookseb aasta ja ühendatakse lõpus; nii moderniseerimisprojektid surevad. Kasutage [kägistaja-viigipuu mustrit](https://en.wikipedia.org/wiki/Strangler_fig_pattern) (strangler fig), mille Martin Fowler nimetas puu ümber kasvava ja seda järk-järgult asendava väändtaime järgi. Panete vana süsteemi ette fassaadi, suunate korraga ühe funktsionaalsuse viilu selle fassaadi taha uuele koodile, kontrollite seda tootmises ja kordate, kuni vana süsteem on täielikult ümbritsetud ja eemaldatav. Iga viil on väike, tarnitav ja pööratav, nii et risk püsib piiratud ja väärtus saabub pidevalt. Lähedane sugulane, hargnemine abstraktsiooni kaudu (branch by abstraction), teeb sama ühe koodibaasi sees: lisate asendatava asja kohale abstraktsioonikihi, ehitate selle taha uue teostuse, kuni mõlemad eksisteerivad koos, viite tarbijad järk-järgult üle ja kustutate vana teostuse, kui miski sellest enam ei sõltu. Mõlemad lasevad [pärandsüsteemil](https://en.wikipedia.org/wiki/Legacy_system) areneda elusana, mis on ainus moderniseerimise liik, mida enamik suuri organisatsioone tegelikult endale lubada saab.

### Käsitlege tehnilist võlga portfellina ja tehke see nähtavaks

Võla metafoor, mille lõi Ward Cunningham, eraldab kaks asja: põhiosa (segane kood või otsetee ise) ja intressi (lisavaev, mida iga tulevane muudatus selle tõttu maksab). Mitte kogu võlg pole võrdne. Fowleri kvadrant sorteerib selle kahel teljel: teadlik versus tahtmatu ja ettevaatlik versus hoolimatu. Ettevaatlik-teadlik võlg („tarnime nüüd ja koristame järgmises sprindis ning teame hinda“) on õigustatud äriotsus. Hoolimatu-tahtmatu võlg („mis on kavandimuster?“) on lihtsalt kahju. Juhtimistöö, mis seostub otsustamise ja valitsemisega (peatükk 1.5) ja selle võla kui portfelli käsitlusega, on teha võlg nähtavaks, et selle üle saaks arutleda: jälgige olulisi üksusi seal, kus töö elab, märgistage kood ja salvestage makstav intress, nii et tasumine konkureerib võimsuse eest tõendite, mitte valjuima kaebaja põhjal. Võlga, mida te ei näe, ei saa juhtida.

### Rahastage tasumist püsiva võimsusena, mitte kangelaslikkusega

Rikkerežiim on käsitleda koristamist millegina, mida teete „kui asjad rahunevad“, mis ei juhtu kunagi. Püsiv muster on fikseeritud kaitstud tasumisvõimsus: selge viil igast tsüklist või püsiv kokkulepe, et koristamine sõidab kaasa samas piirkonnas tehtava funktsiooni tööga. Mis ei toimi, on perioodiline kangelaslik sprint, kus keegi põletab nädalavahetuse kõige parandamiseks, sest see on jätkusuutmatu, üle vaatamata ja tavaliselt tühistab end. Püsiv võimsus hoiab intressimaksed madalal ja väldib tõusu-languse tsüklit, kus võlg kuhjub, kuni kriis sunnib kalli ümberkirjutuse. See on sama palju juhtimise pühendumus kui inseneeriatava ja kuulub sellesse, kuidas planeerite tarkvara hooldust (peatükk 3.7) süsteemi eluea jooksul.

### Mõõtke sisemist kvaliteeti, kuid ärge laske mõõdul saada sihiks

Sisemist kvaliteeti saab mõõta signaalidega nagu [tsüklomaatiline keerukus](https://en.wikipedia.org/wiki/Cyclomatic_complexity) (funktsiooni läbivate sõltumatute teede arv), kordus, testide katvus, muudatuste ebaõnnestumise määr ja kui kaua võtavad muudatused kahtlustatavates piirkondades. Need arvud on kasulikud võla koondumiskoha leidmiseks ja suundumuse jälgimiseks ajas. Oht on Goodharti seadus: kui mõõdust saab siht, lakkab see mõõtmast midagi päris. Kohustage katvuse arv ja saate teste, mis ei väida midagi; premeerige madalaid keerukuse skoore ja saate rohkemate funktsioonide vahele määritud loogika mõõdiku vältimiseks. Kasutage mõõdikuid vestluste alustamiseks ja kuumade kohtade leidmiseks ning ärge kunagi ühendage kvaliteedimõõdikut väravaga, mida inimestel on põhjus manipuleerida.

### Teadke, millal mitte refaktoreerida

Refaktoreerimine on investeering ja mõni kood ei maksa seda kunagi tagasi. Kui moodul on stabiilne, harva puudutatud ja piisavalt hästi mõistetud, et muuta seda harvadel kordadel, mil peate, on selle koristamine vaev intressi eest, mida te ei maksnud. Kui kood on määratud lõpetamisele, on selle refaktoreerimine millegi lihvimine, mille kohe ära viskate. Distsipliin on kulutada koristamiseelarve seal, kus muutmine on sagedane ja valus, mis on koht, kus intressi vähendamine tegelikult liitub, ja jätta vaiksed nurgad rahule.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
| --- | --- | --- |
| Juhuslik refaktoreerimine (skaudipoisi reegel) | Odav, pidev, eraldi eelarvet pole, liitub ajas | Ebaühtlane katvus; kuumad failid paranevad, külmad mädanevad |
| Planeeritud refaktoreerimiskampaania | Parandab struktuurilised probleemid, milleni koristamine ei ulatu | Kallis; konkureerib funktsioonidega; riskantne ilma heade testideta |
| Kägistaja-viigipuu / hargnemine abstraktsiooni kaudu | Järkjärguline, pööratav, hoiab süsteemi töös, piirab riski | Paberil ümberkirjutusest aeglasem; lõpetamine vajab distsipliini |
| Suure pauguga ümberkirjutus | Puhas leht; pärandpiiranguid pole | Suur ebaõnnestumise määr; pikk tee väärtuseni; käitumise lüngad |
| Teadlik ettevaatlik võlg | Tarnib väärtust nüüd; selge planeeritud tasu | Muutub hoolimatuks, kui tasu ei jõua kunagi ajakavva |
| Mõõdikutega väravdatud kvaliteet | Objektiivne, nähtav, tabab triivi vara | Kutsub manipuleerima; karistab nüansse; võib halvendada päris kvaliteeti |

Keskne pinge on kiirus praegu versus muudetavus hiljem ja see on päris. Otsetee tarnimine võib olla õige otsus, kui tähtaeg on ehtne ja võlg on ettevaatlik ning jälgitud. Viga on teeselda, et võlg on tasuta, või lasta sel nähtamatult koguneda, kuni süsteem on muutmiseks liiga kallis. Lahendage see, tehes vahetuse iga kord selgeks: nimetage võlg, hinnake intress, otsustage teadlikult ja salvestage otsus, et tasumist saaks ajakavva panna, mitte unustada. Teadlikult laenav ja püsivalt maksev meeskond püsib aastaid kiire; pimesi laenav meeskond jahvatab peatumiseni.

## Küsimused meeskonnaga arutamiseks

1. **Kuidas hoiame refaktoreerimise ja käitumise muutmise samasse commit'i imbumast ja kas ülevaatus seda tegelikult jõustab?** See on kogu peatüki alusdistsipliin ja tähtaja surve all kõige sagedamini rikutav, sest tundub tõhus „koristada see ära, kui juba siin olen“ ja tarnida kõik koos. Kulu maandub hiljem: kui segatud commit lõhub tootmise, ei suuda keegi öelda, kas põhjustas selle ümberstruktureerimine või funktsioon, ja ajaloo poolitamine pole enam usaldusväärne. Tooge käputäis hiljutisi tõmbetaotlusi ja kontrollige ausalt, mitu segas kaks mütsi. Vastukaal on hõõrdumine, sest töö jagamine eraldi commit'ideks on veidi rohkem vaeva ette. Vastus peaks kujundama commit'ide kokkuleppeid ja ülevaatuse kontrollnimekirja.

2. **Kus on meie tehniline võlg, kui palju intressi selle eest maksame ja kes otsustab, mida tasutakse?** Enamik meeskondi ei oska sellele vastata, mis ongi tegelik probleem, sest nähtamatut võlga juhib see, kes kõige valjemini kaebab, mitte see, kus kulu tegelikult on. Nähtavaks tegemine tähendab oluliste üksuste jälgimist, koodi märgistamist ja tõendite kogumist selle kohta, millised piirkonnad teevad muudatused aeglaseks ja veaohtlikuks. Konkureeriv tõmme on, et iga tasumisele kulutatud tund pole kulutatud funktsioonidele, seega peab otsus olema portfelliotsus juhtkonnaga, seotuna sellega, kuidas inseneeritööd valitsete (peatükk 1.5). Tooge muudatuste ebaõnnestumise andmed ja failide nimekiri, mida kõik puudutada kardavad. Vastus peaks muutuma kaitstud püsivaks tasumisvõimsuseks, mitte ähmaseks kavatsuseks koristada, kui asjad rahunevad.

3. **Milliseid koodibaasi osi ei tohiks me teadlikult refaktoreerida ja kuidas me teaksime?** Kõige refaktoreerimine on sama palju läbikukkumine kui mitte midagi refaktoreerida, sest stabiilse, harva puudutatud või peagi lõpetatava koodi koristamisele kulutatud vaev on intress laenu eest, mida te ei võlgnenud. Otsus on päris: moodul võib näida inetu ja olla siiski vale koht investeerida, kui keegi seda kunagi ei muuda. Tooge muutmissageduse andmed koos keerukuse signaalidega, sest suure voolavuse ja suure keerukuse ristumiskoht on see, kus koristamine liitub, madala voolavusega koodi on aga tavaliselt parem rahule jätta. Konkureeriv risk on, et „jätame selle“ muutub ettekäändeks mitte kunagi midagi rasket puudutada. Vastus peaks andma selge lühinimekirja investeeringut väärt kuumadest kohtadest ja loa vaiksed nurgad tähelepanuta jätta.

4. **Kas me tegelikult usaldame testikomplekti piisavalt, et refaktoreerida koodi, mida kõige rohkem muuta tuleb, ja kus peaksime kõigepealt kirjutama iseloomustavaid teste?** Turvavõrk, mida te ei usalda, muudab refaktoreerimise redigeerimiseks ja lootmiseks ning suures meeskonnas on hirmsaim kood tavaliselt vähimtestitud kood, mis on just see koht, kus koristamine tasuks end kõige rohkem. Tooge kuumade kohtade katvuse ja muudatuste ebaõnnestumise andmed ning olge aus, millised kriitilised moodulid ei annaks mingit hoiatust, kui ümberstruktureerimine muudaks käitumist. Vastukaal on, et pärandkoodile iseloomustavate testide kirjutamine on aeglane, lihtne töö, mis ei tarni funktsiooni, seega on kerge seda lõputult edasi lükata. Auditi ja muudatuste ohjamise all olevates ettevõtte ja riiklikes süsteemides on need kinnitatud testid ka tõend, et muudatus säilitas käitumise, seega on nende rahastamine korraga turva- ja vastavusmeede; vastus peaks nimetama, millised piirkonnad saavad testiraamistiku enne, kui keegi neid puudutab.

5. **Kui alamsüsteemi on tõeliselt vaja asendada, kuidas otsustame järkjärgulise kägistaja-viigipuu lähenemise ja ümberkirjutuse vahel ning kellel on volitus öelda ümberkirjutusele ei?** Suure pauguga ümberkirjutus on laual kõige ahvatlevam ja kõige veaohtlikum variant, sest puhas leht näib paberil alati odavam kui vanade piirangutega elamine. Suurele organisatsioonile hoiab järkjärguline tee (fassaad, üks viil korraga, tootmises kontrollitud) süsteemi elus ja piirab riski, kuid see on aeglasem, nõuab lõpetamiseks distsipliini ja konkureerib uue alguse isuga. Tooge alamsüsteemi muutmissageduse kaart, aus hinnang, kui kaua ümberkirjutus kestaks enne väärtuse andmist, ja käitumise lüngad, mida paralleelne ümberkirjutus peaks sulgema. Riiklikes ja reguleeritud keskkondades elab auditi all harva üle mitmeaastane ümberkirjutus, mis ühendatakse lõpus, seega peaks vastus vaikimisi olema kägistaja-viigipuu või hargnemine abstraktsiooni kaudu ning käsitlema iga ümberkirjutust erandina, mida tuleb tõenditega põhjendada.

6. **Kuidas kasutame sisemise kvaliteedi mõõdikuid võla koondumiskoha leidmiseks, laskmata arvul saada manipuleeritavaks sihiks?** Mõõdikud nagu keerukus, kordus, katvus ja muudatuste ebaõnnestumise määr on ainus viis, kuidas suur organisatsioon näeb koodi, mida ükski inimene üksi ei loe, ometi hetkel, mil üks on ühendatud värava või tulemushindamisega, võtab Goodharti seadus üle ja arv lakkab midagi päris mõõtmast. Tooge näiteid, kus mõõdik juba käitumist veab, ja küsige, kas see alustab vestlusi või premeerib vaikselt teste, mis ei väida midagi, ja funktsioonide vahel määritud loogikat läve vältimiseks. Konkureeriv tõmme on, et juhtkond tahab lihtsat armatuurlaua arvu ja „kasutage otsustusvõimet“ on raskem müüa kui rohelist riba. Suurettevõtte ja riigiasutuse kontekstis, kus mõõdikud toidavad valitsemisaruandlust, olge selge, et kvaliteedisignaalid teavitavad investeeringut ja leiavad kuumi kohti, kuid ei väravda kunagi inimesi; vastus peaks tõmbama kindla piiri õppimiseks mõõtmise ja kohtumõistmiseks mõõtmise vahele.

## Sektori vaade

**Idufirma.** Käputäie inseneride ja varurajata refaktoreerige ainult juhuslikult: kandke commit'i kohta üht mütsi, et ajalugu püsiks poolitatav, ja hoidke lühikest ausat nimekirja teadlikult võetud otseteedest. Ärge käivitage koristuskampaaniaid ega lihvige stabiilseid mooduleid; kulutage napp tähelepanu ühele failile, mida kõik kardavad, ja kirjutage iseloomustavaid teste ainult seal, kus muudatus teid tegelikult hirmutab. Teadlik nähtav võlg on selles etapis korras; hoolimatu nähtamatu võlg on see, mis teid tapab.

**Väikeettevõte.** Kui pole eraldi platvormi- ega tööriistaspetsialisti ja eelarve on kitsas, toetuge sellele, mida IDE ja keele ökosüsteem tasuta annavad: automaatsed ümbernimetamise ja eraldamise käigud, linter ja põhiline katvussignaal. Käsitlege enamikku võlast millegina, mida haldate tavalise töö käigus, mitte millegina, mille parandamiseks palkate konsultandi, ning eelistage hästi hooldatud teekide ostmist oma ehitamisele ja seejärel refaktoreerimisele. Reserveerige harv tasuline pingutus ühele süsteemile, mille aeglus maksab teile otse kliente.

**Suurettevõte.** Paljude meeskondade vahel on probleem portfelli valitsemine: ühine võlaregister, kuumade kohtade järjepidev märgistamine muutmissageduse ja keerukuse järgi ning kaitstud viil iga meeskonna võimsusest tasumiseks, nii et koristamine lakkab vaikimisi funktsioonidele kaotamast. Standardige kahe mütsi distsipliin ja iseloomustavate testide praktika, et iga meeskondade vahel liikuv insener leiaks samad reeglid, ning kasutage kägistaja-viigipuud ja hargnemist abstraktsiooni kaudu rühmade vahel koordineeritud struktuurimuutuseks. Hoidke kvaliteedimõõdikud informatiivsed, et need leiaksid võla ilma tulemushindamisel manipuleerimata.

**Riigisektor.** Pikaealised süsteemid range auditi ja muudatuste ohjamise all teevad distsiplineeritud refaktoreerimisest vastavuse, mitte ainult inseneeria vara: ümberstruktureerimise rangelt eraldi hoidmine käitumise muutmisest laseb audiitoritel näha täpselt, millised commit'id muutsid käitumist ja millised ainult koristasid. Hankimise ja läbipaistvuse reeglid soosivad väikeseid pööratavaid tõenditel põhinevaid samme suure pauguga ümberkirjutuste asemel, seega eelistage vaikimisi kägistaja-viigipuud koos käitumise säilimist dokumenteerivate iseloomustavate testidega. Tehke võlaregistrist ja selle tasumisplaanist süsteemi hoolduskirje osa, et järelevalveorganid saaksid nõutava jälgitavuse.

## Näited

**Idufirma.** Kuue inimesega idufirma tarnib kiiresti ja teab, et võtab võlga, seega teeb kaht odavat asja hästi. Iga tõmbetaotlus kannab üht mütsi: refaktoreerimise commit'id on eraldi funktsiooni commit'idest, mis hoiab ajaloo poolitatavana ka suure kiiruse juures. Ja peetakse lühikest ausat nimekirja teadlikult võetud otseteedest, igaühe juures ühe rea märkus selle intressi kohta. Kui makse moodulist saab fail, mida kõik kardavad, teeb see nimekiri koos muudatuste ebaõnnestumise ajalooga põhjenduse kulutada kaks päeva puhtama piiri eraldamiseks. Kirjutatakse praeguse käitumise kinnitamiseks iseloomustavaid teste, refaktoreeritakse selle all IDE ümbernimetamise ja eraldamise käikudega ega puudutata kunagi stabiilseid mooduleid, mida keegi ei muuda. Kantav võlg on teadlik ja nähtav, nii et see ei muutu kunagi hoolimatuks.

**Suurettevõte.** Ülemaailmne logistikaettevõte käitab viisteist aastat vana tellimuste süsteemi, mida paljud meeskonnad muudavad iga nädal. Ümberkirjutuse asemel võetakse kasutusele kägistaja-viigipuu muster: monoliidi ees istub fassaad ja üks piiritletud võimekus korraga suunatakse selle taga uutele teenustele, mida kontrollitakse tootmises enne järgmise viilu algust. Selle koordineerimine meeskondade ja pikaealise süsteemi vahel (peatükk 10.4) on raske osa, seega peetakse ühist võlaregistrit, märgistatakse kuumad kohad muutmissageduse ja keerukuse järgi ning reserveeritakse fikseeritud viil iga meeskonna võimsusest tasumiseks. Sisemise kvaliteedi mõõdikud teavitavad, kuhu vaadata, kuid ei väravda kunagi kellegi tulemushindamist, mis hoiab arvud ausana. Kahe aasta jooksul kahaneb monoliit püsivalt ja ükski muudatus ei sea kunagi ohtu kogu süsteemi.

**Riigisektor.** Riiklik maksuamet peab moderniseerima aastakümneid vana hindamisplatvormi range auditi ja muudatuste ohjamise reeglite all, kus iga koodimuudatus on juhitud tõenditel põhinev sündmus. Suure pauguga ümberkirjutus on võimatu, seega kasutatakse hargnemist abstraktsiooni kaudu: pärandarvutusmootori kohale lisatakse abstraktsioonikiht, selle taha ehitatakse uus teostus ja tarbijad viiakse üle üks maksureegel korraga, iga migratsioon dokumenteeritud väikese pööratava muudatusena iseloomustavate testidega, mis tõestavad, et käitumine ei muutu. Kuna refaktoreerimine hoitakse rangelt lahus igast seadusandlikust käitumise muutusest, näevad audiitorid täpselt, millised commit'id muutsid käitumist ja millised ainult struktureerisid ümber. Võlaregister ja selle tasumisplaan saavad süsteemi hoolduskirje osaks (peatükk 3.7), andes järelevalveorganitele nõutava jälgitavuse.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Refaktoreerimise ja võla tasumise tasu on püsiv võime muuta tarkvara odavalt ning enamiku süsteemide eluea kulu suurem osa on hooldus, seega siin otsustatakse suuresti omamise kogukulu. Tehnilise võla intressi makstakse valuutas, mida juhtkond juba jälgib: aeglasem tarne, suurem muudatuste ebaõnnestumise määr, pikem intsidentidest taastumine ja insenerid, kes väldivad hirmsaimat koodi. Kui teete võla nähtavaks ja rahastate tasumist püsivalt, alandate iga tulevase muudatuse kulu kõige olulisemates piirkondades ja väldite tõusu-languse mustrit, kus hooletusse jäetud võlg sunnib kalli hädaümberkirjutuse.

Kasutusele võtmise kulu on tagasihoidlik ja valdavalt kultuuriline: kehtestage kahe mütsi distsipliin, ehitage turvavõrk seal, kus peate refaktoreerima, pidage võlaregistrit ja kaitske tasumiseks püsivat võimsuse viilu. Hooletuse kulu liitub vaikselt. Intress koguneb igal muudatusel, kuni kiirus variseb ja organisatsioon leiab end kinni jäänuna, suutmata turvaliselt muuta süsteemi, mida enam ei mõisteta, mis on kõige kallim tulemus. Juhtkonnale põhjendamiseks siduge võlg otse tarnemõõdikutega, mis neile juba korda lähevad, ning raamistage tasumine mõõdetava tasuga portfelliotsusena, mitte inseneride aja küsimisena koristamiseks.

## Antimustrid ja lõksud

- **Refaktoreerimise segamine käitumise muutmisega:** üks commit teeb mõlemat, nii et riket ei saa omistada ja ajalugu muutub ebausaldusväärseks.
- **Refaktoreerimine ilma turvavõrguta:** testimata koodi ümberstruktureerimine ja lootmine, mis on usu peale redigeerimine.
- **Suure pauguga ümberkirjutus:** töötava süsteemi asendamine korraga, suure ebaõnnestumise määraga ja pika väärtuseni jõudmise ajaga muster.
- **Refaktoreerimine kangelasliku nädalavahetusena:** üle vaatamata jätkusuutmatu koristus, mis tühistab end püsiva võimsuse asemel.
- **Nähtamatu võlg:** otseteed, mida keegi ei jälgi, nii et tasumist veab kaebuste maht, mitte tegelik kulu.
- **Kvaliteedimõõdikutega manipuleerimine:** katvuse või keerukuse sihi tabamine, samal ajal kui päris kvaliteet langeb, sest mõõdust sai siht.
- **Vale koodi refaktoreerimine:** stabiilsete või peagi lõpetatavate moodulite lihvimine, samal ajal kui tõelised kuumad kohad maksavad edasi.
- **Igavene refaktoreerimine:** lõputu ümberstruktureerimine, mis ei tarni kunagi väärtust, mitte kunagi koristamise peegelpilt.

## Küpsusmudel

- **Tase 1, algatamine:** refaktoreerimine on juhuslik ja reaktiivne, sageli segatud käitumise muutmisega samas commit'is. Usaldusväärset turvavõrku pole, tehniline võlg on nähtamatu ja jälgimata ning koristamine toimub ainult aeg-ajalt kangelaslikes puhangutes või üldse mitte.
- **Tase 2, arendamine:** mõned meeskonnad eraldavad refaktoreerimise käitumise muutmisest ja toetuvad testidele, kus need on, ning nimelised refaktoreeringud ja iseloomustavad testid ilmuvad siin-seal. Praktika on meeskondades ebajärjekindel, võlast räägitakse ja vahel logitakse ning tasumine konkureerib juhuslikult funktsioonidega ja tavaliselt kaotab.
- **Tase 3, standardimine:** kahe mütsi distsipliin, pärandkoodi iseloomustavad testid ja väikesed nimelised refaktoreeringud on dokumenteeritud ja oodatud kogu organisatsioonis. Võlga jälgitakse ühises registris, mis eraldab põhiosa intressist, ning kaitstud tasumisvõimsus planeeritakse igas tsüklis ja jõustatakse ülevaatuses.
- **Tase 4, juhtimine:** võlga ja koristamist mõõdetakse ja juhitakse andmetega lähtetasemete suhtes. Muutmissagedust ja keerukust jälgitakse kuumade kohtade leidmiseks, muudatuste ebaõnnestumise määra ja muutmise läbimisaega vaadatakse refaktoreeritud piirkondades ning salvestatakse iga olulise üksuse makstav intress, nii et tasumisotsused toetuvad tõenditele ja lõpetada-või-investeerida otsused tehakse suundumuste, mitte kaebuste mahu põhjal. Kvaliteedisignaalid teavitavad investeeringut, olemata ühendatud manipuleeritavate väravatega.
- **Tase 5, orkestreerimine:** võlga juhitakse pidevalt tasakaalustatud portfellina, mis on lõimitud toote ja hoolduse planeerimisega kogu organisatsioonis. Struktuurimuutus kasutab rutiinselt meeskondade vahel koordineeritud kägistaja-viigipuud ja hargnemist abstraktsiooni kaudu, tasumine on pidev ja sobitatud kohtadega, kus muutmine on sagedane ja valus, ning praktika kohaneb süsteemi ja selle riskipildi nihkudes, nii et pikaealine kood püsib aastakümneid muudetav.

## Arutelumõtted

1. Mis on meeskonna tegelik jõustatud reegel refaktoreerimise ja käitumise muutmise lahus hoidmiseks ning kus see tähtaja surve all laguneb?
2. Kuidas otsustate tõenditega, milline kood väärib koristamist ja millise on parem rahule jätta?
3. Kus lasevad iseloomustavad testid teil turvaliselt refaktoreerida pärandpiirkonda, mida praegu väldite?
4. Kuidas näeks välja järgmise suure moderniseerimise kägistaja-viigipuu lähenemine ja millise fassaadi või abstraktsiooni lisaksite kõigepealt?
5. Kes omab tehnilise võla registrit ja kuidas võidab tasumine tegelikult funktsioonide töö vastu võimsuse?

## Põhijäreldused

- Refaktoreerimine säilitab käitumise; hoidke see rangelt lahus käitumise muutmisest, eraldi commit'ides.
- Usaldusväärne testikomplekt on turvalise refaktoreerimise eeltingimus ja iseloomustavad testid annavad pärandkoodile selle.
- Töötage väikeste nimeliste pööratavate sammudega, eelistage juhuslikku koristust ja kasutage suureks struktuurimuutuseks kägistaja-viigipuud või hargnemist abstraktsiooni kaudu.
- Tehke tehniline võlg nähtavaks, eraldage põhiosa intressist ja rahastage tasumist püsiva võimsusena, mitte kangelaslikkusega.
- Mõõtke sisemist kvaliteeti otsustuse juhtimiseks, mitte kunagi manipuleeritava sihina, ning ärge refaktoreerige stabiilset või lõpetamisele määratud koodi.

## Viited ja lisalugemine

- Martin Fowler, *Refactoring: Improving the Design of Existing Code*, teine väljaanne
- Michael Feathers, *Working Effectively with Legacy Code*
- Ward Cunningham, *The WyCash Portfolio Management System* (OOPSLA 1992 kogemusaruanne, võla metafoori päritolu)
- Martin Fowler, „TechnicalDebtQuadrant“ ja „StranglerFigApplication“ (martinfowler.com)
- Kent Beck, *Tidy First? A Personal Exercise in Empirical Software Design*
- Steve McConnell, *Code Complete: A Practical Handbook of Software Construction*
- Robert C. Martin, *Clean Code: A Handbook of Agile Software Craftsmanship*
