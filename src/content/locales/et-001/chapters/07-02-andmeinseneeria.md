# 7.2 Andmeinseneeria

## Ülevaade ja motivatsioon

[Andmeinseneeria](https://en.wikipedia.org/wiki/Data_engineering) on distsipliin, mis ehitab ja käitab torustikke ja platvorme, mis liigutavad andmeid sealt, kus need toodetakse, sinna, kus need väärtust loovad. See katab vastuvõtu allikasüsteemidest, teisenduse puhastesse ja modelleeritud vormidesse, salvestuse kulutõhusates vormingutes, kogu voo orkestreerimise ja töökindluse praktikad, mis hoiavad kõike usaldusväärsena. Kui andmestrateegia otsustab, millised andmed peaksid olemas olema ja kes neid omab, siis andmeinseneeria on torusüsteem ja masinavärk, mis paneb need voolama.

Suurte meeskondade jaoks on see distsipliin aluseline. Analüütika, [ärianalüüs](https://en.wikipedia.org/wiki/Business_intelligence), tooteeksperimendid, [masinõpe](https://en.wikipedia.org/wiki/Machine_learning) ja regulatiivne aruandlus asuvad kõik andmetorustike allavoolu. Kui need torustikud on habras, aeglased või läbipaistmatud, kannatab iga sõltuv funktsioon. Armatuurlauad näitavad aegunud numbreid. Mudelid treenitakse riknenud tunnustel. Audiitorid ei saa rekonstrueerida, kuidas arv toodeti. Ettevõtte ja valitsuse mastaabis töötlevad torustikud miljardeid kirjeid üle paljude allikasüsteemide ja üksik vaikne rike võib suruda valesid andmeid otsustesse, maksetesse või avalikku statistikasse.

Valdkond on kasvanud eritellimusskriptidest ja monoliitsetest [ETL-i (ekstrakti, teisenda, laadi)](https://en.wikipedia.org/wiki/Extract,_transform,_load) tööriistadest kaasaegseks andmevirnaks: modulaarsed, suures osas SQL-põhised komponendid vastuvõtu, teisenduse, orkestreerimise ja salvestuse jaoks, ühendatud avatud vormingutega. See modulaarsus on nii kingitus kui ka lõks. See laseb teil koostada parimad tööriistad, kuid ilma inseneridistsipliinita toodab see dokumenteerimata testimata tööde hajutust. See peatükk käsitleb praktikaid, mis hoiavad torustikud idempotentsed, testitavad, jälgitavad ja taskukohased mastaabis.

## Põhiprintsiibid

- Torustikud on tarkvara ja väärivad versioonihaldust, testimist, ülevaatust ja CI/CD-d.
- Eelistage idempotentseid, reprodutseeritavaid teisendusi, mida saab ohutult uuesti käitada.
- Tehke andmevood jälgitavaks: värskust, mahtu, skeemi ja kvaliteeti jälgitakse.
- Modelleerige andmeid tarbijate jaoks tahtlikult, mitte kallake toortabeleid.
- Valige partii või voogedastus tegelike viivitusvajaduste põhjal, mitte uudsuse pärast.
- Optimeerige salvestusvormingut, partitsioneerimist ja arvutuskulu esmajärgu muredena.
- Eraldage vastuvõtt, teisendus ja teenindamine, et iga saaks sõltumatult areneda.
- Ebaõnnestuge valjult ja vara; katkine torustik on ohutum kui vaikselt valed andmed.

## Soovitused

### Valige ETL või ELT tahtlikult

ETL teisendab andmeid enne sihtkohta laadimist. [ELT (ekstrakti, laadi, teisenda)](https://en.wikipedia.org/wiki/Extract,_load,_transform) laadib esmalt toorandmed ja teisendab need võimsas laos või järvemajas. Kaasaegsed pilveplatvormid on teinud ELT-st vaikeväärtuse, sest salvestus on odav ja arvutus elastne ning toorandmete hoidmine laseb teil uuesti töödelda, kui loogika muutub või ilmnevad vead. Eelistage ELT-d analüütika töökoormuste jaoks: maandage toored muutumatud andmed, seejärel ehitage nende peale kihilised teisendused. Jätke laadimiseelne teisendus juhtudeks, kus privaatsus, kulu või lepingulised piirangud nõuavad andmete puhastamist või filtreerimist enne nende maandumist.

### Kavandage partii- ja voogedastustorustikud nende viivitusvajaduste jaoks

Enamikku analüütikavajadusi teenindavad hästi ajastatud partiitorustikud, mida on lihtsam arutada, testida ja tagantjärele täita. Haarake voogedastuse järele ainult siis, kui äri tõesti vajab madala viivitusega andmeid: pettuse tuvastamine, operatiivne häire, reaalajas personaliseerimine. Voogedastus lisab päris keerukust järjekorra, täpselt-ühe-korra semantika, hilja saabuvate andmete ja oleku haldamise ümber. Kus vajate mõlemat, kaaluge arhitektuure, mis ühendavad partii ja voogedastuse loogika, mitte hooldage kahte lahknevat koodibaasi. Olge aus oma viivitusnõuete suhtes. „Reaalajas“ on sageli läbimõtlemata soov, mis kahekordistab teie kulu.

### Orkestreerige selgesõnaliste sõltuvustega

Kasutage orkestreerijat torustike väljendamiseks ülesannete [suunatud atsükliliste graafidena (DAG)](https://en.wikipedia.org/wiki/Directed_acyclic_graph) selgesõnaliste sõltuvuste, korduskatsete ja ajastusega. See annab teile nähtavuse selle kohta, mis jooksis, mis ebaõnnestus ja mis on blokeeritud, pluss võime deterministlikult tagantjärele täita ja uuesti käitada. Põhjendage sõltuvusi andmete kättesaadavusel, mitte ainult kellaajal, nii et allavoolu tööd ootavad ülesvoolu andmeid, mitte ei käivitu oletuse peale. Hoidke orkestreerimisloogika versioonihalduses ja käsitlege DAG-i muudatusi nagu koodimuudatusi.

### Modelleerige andmeid tarbimiseks

Toortabelid on analüütikutele harva sobivad. Rakendage [dimensionaalset modelleerimist](https://en.wikipedia.org/wiki/Dimensional_modeling), mis korraldab faktid ja ühtlustatud dimensioonid [tähtskeemides](https://en.wikipedia.org/wiki/Star_schema), kus vajate valitsetud, taaskasutatavat iseteenindusanalüütikat. Laiad denormaliseeritud tabelid („üks suur tabel“) võivad teatud päringumustrite jaoks paremini toimida ja on mõnele tarbijale lihtsamad, dubleerimise ja paindlikkuse hinnaga. Kihistage oma teisendused: toor lavastuskiht, puhastatud ja ühtlustatud tuumkiht ning tarbijale suunatud turud. See eraldamine laseb teil parandada loogikat ühes kohas ja laseb tarbijatel sõltuda stabiilsetest liidestest.

### Tehke torustikud idempotentseks ja testitavaks

Kavandage teisendused nii, et nende uuesti käitamine toodab sama tulemuse, mitte ei dubleeri ega riku andmeid, näiteks kasutades deterministlikke upserte, mis on võtmega seotud äriidentifikaatoritega, ja partitsiooni ülekirjutamise mustreid. Kirjutage teste mitmel tasemel: ühiktestid teisendusloogika jaoks, skeemitestid ja andmetestid, mis väidavad ootusi nagu unikaalsus, mitte-null võtmed, viiteterviklikkus ja aktsepteeritud väärtusvahemikud. Käitage neid CI-s, nii et halb muudatus tabatakse enne tootmisandmeteni jõudmist.

### Instrumenteerige jälgitavus ja töökindlus

Jälgige andmete tervise nelja põhisignaali: värskus (kas see on ajakohane), maht (kas ridade arv on oodatud vahemikus), skeem (kas struktuur on ootamatult muutunud) ja jaotus (kas väärtused on anomaalselt triivinud). Andke rikkumiste korral häire ja suunake need omavale meeskonnale. Hoidke käsiraamatuid, valverotatsioone ja süüdistusvabu järelanalüüse andmeintsidentide jaoks, täpselt nagu teenuste jaoks. Jälgige päritolu, nii et kui miski katki läheb, näete allavoolu mõju kohe.

### Optimeerige salvestust ja kulu

Kasutage veerupõhiseid avatud vorminguid, nagu Parquet, või avatud tabelivorminguid, mis toetavad skeemi arengut, ajas rändamist ja tõhusaid uuendusi. Partitsioneerige andmed veergude järgi, mille põhjal kõige rohkem filtreerite, tavaliselt kuupäev, ja vältige pisikeste failide paljunemist tihendamisega. Eraldage kuumad ja külmad andmed astmelise salvestuse ja elutsükli poliitikatega. Jälgige arvutuskulu torustiku ja päringu kohta. Põgenevad kulud tulevad tavaliselt täisskaneeringutest, puuduvatest partitsioonidest ja piiramatust ümbertöötlusest. Käsitlege kulu mõõdikuna omanikega, mitte üllatusena kuuarvel.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused | Parim sobivus |
|---|---|---|---|
| ELT (teisenda kohapeal) | Hoiab toorandmed, odav salvestus, ümbertöödeldav | Suur salvestusjalajälg, vaja valitsemist | Pilveanalüütika |
| ETL (teisenda enne laadimist) | Kontrollib kulu, filtreerib tundlikud andmed vara | Kaotab toorandmed, raskem ümber töödelda | Reguleeritud või piiratud laadimised |
| Partii | Lihtne, testitav, lihtne tagantjärele täita | Kõrgem viivitus | Enamik analüütikat |
| Voogedastus | Madal viivitus, reaalajas reaktsioon | Keeruline, kallis, raske testida | Pettus, operatiivne häire |
| Tähtskeem | Valitsetud, taaskasutatav, iseteenindusele sõbralik | Modelleerimisvaev ette | Jagatud BI |
| Lai tabel | Kiire teadaolevatele päringutele, lihtne | Dubleerimine, vähem paindlik | Kitsas suure jõudlusega kasutus |

Domineeriv kompromiss on lihtsus versus viivitus ja paindlikkus. Partii ja ELT kihiliste tähtskeemidega annavad teile testitava, tagantjärele täidetava, hästi mõistetava süsteemi, mis teenindab enamikku vajadusi taskukohaselt. Voogedastus, reaalaeg ja kõrgelt denormaliseeritud kavandid ostavad kiirust ja konkreetset jõudlust, kuid kõrge operatiivse keerukuse ja testimisraskuse hinnaga. Võtke keerukus omaks ainult seal, kus konkreetne ärinõue selle eest maksab, ja hoidke lihtsat teed oma vaikeväärtusena.

## Küsimused meeskonnaga arutamiseks

1. **Kas olete tahtlikult valinud ELT ETL-i asemel ja kas hoiate toored muutumatud andmed, et saaksite ümber töödelda, kui loogika muutub või vead ilmnevad?** Peatüki vaikeväärtus on ELT: maandage toorandmed odavalt, seejärel ehitage kihilised teisendused, sest toorandmete hoidmine laseb teil kõike uuesti käitada, kui reegel muutub või viga ilmneb nädalaid hiljem. Toorandmete kustutamine välistab selle võimaluse ja on tavaline valus lõks. ETL-i konkureeriv juhtum on päris reguleeritud või piiratud laadimistes, kus privaatsus, kulu või lepingu tingimused nõuavad filtreerimist või maskeerimist enne andmete maandumist. Tooge tõendeid: kui sageli olete pidanud ajalugu ümber töötlema ja mis see maksis, kui te ei saanud? Valitsuse või ettevõtte torustiku jaoks, mis peab jälgima iga arvu allikani, on muutumatud toorkirjed ka auditeeritavuse nõue, seega kujundab vastus nii teie salvestuspoliitikat kui ka õiguslikku kaitstavust.

2. **Milliseid nelja andmetervise signaali te tegelikult jälgite ja kellele antakse häire, kui üks katki läheb?** Peatükk nimetab nelja jälgimist väärivat signaali: värskus, maht, skeem ja jaotus. Paljud meeskonnad ei jälgi ühtegi ja saavad rikked teada juhilt, kes vahib aegunud armatuurlauda, mis on halvim võimalik detektor. Ettevõtte ja valitsuse mastaabis võib üksik vaikne rike suruda valesid andmeid maksetesse, aruannetesse või avalikku statistikasse, seega mõõdetakse hilise tuvastamise kulu usalduses ja rahas, mitte ainult ümbertöös. Tooge oma päris keskmine tuvastamisaeg ja selle inimese nimi, kes praegu intsidendid esimesena leiab. Kui vastus on „tarbija“, vajate häiret, mis on suunatud omavale meeskonnale, pluss käsiraamatuid ja süüdistusvabu järelanalüüse, käsitledes andmeintsidente täpselt nagu teenusekatkestusi.

3. **Kas teie analüütikud tarbivad modelleeritud testitud turge või kallate neile toortabeleid ja nimetate seda iseteeninduseks?** Peatükk on otsekohene: toortabelid on analüütikutele harva sobivad ning teisenduste kihistamine toor lavastuskihiks, ühtlustatud tuumaks ja tarbijale suunatud turgudeks laseb teil parandada loogikat üks kord ja anda tarbijatele stabiilsed liidesed. Konkureeriv tõmme on kiirus, sest modelleerimine tähtskeemide või tahtlike laiade tabelitega maksab ette vaeva ja on kiusatus see vahele jätta. Kuid toorandmete kallamine surub modelleerimiskulu iga analüütiku peale korduvalt, toites lahknevaid numbreid ja raisatud tunde. Tooge signaal: kui suur osa analüütikute ajast läheb toorandmete ümberkujundamisele ja mitu meeskonda on sama liitmist uuesti ehitanud. Kui number on kõrge, investeerige ühtlustatud tuumkihti, et tarbijad sõltuksid testitud taaskasutatavatest liidestest, mitte leiutaksid neid uuesti.

4. **Kus „reaalaeg“ tõesti oma kulu teenib ja kus on see läbimõtlemata soov, mis vaikselt kahekordistab teie operatiivset koormust?** Peatüki vaikeväärtus on ajastatud partii, mida on lihtsam arutada, testida ja tagantjärele täita, kusjuures voogedastus on reserveeritud juhtudeks, kus äri tõesti vajab madalat viivitust, näiteks pettuse tuvastamine või operatiivne häire. Konkureeriv tõmme on prestiiž ja ebamäärased huvirühma taotlused „elavate“ andmete jaoks, mis kõlavad planeerimiskoosolekul odavalt ja muutuvad tootmises kalliks, sest voogedastus toob kaasa järjekorra, täpselt-ühe-korra semantika, hilja saabuvad andmed ja oleku halduse, pluss teise koodibaasi, mida partiiloogikaga sammu hoida. Tooge arutelusse tõendid: iga voogedastustorustiku jaoks, mida käitate või pakute, nimetage otsus, mida see toidab, ja viivitus, mida see otsus tegelikult talub, mõõdetuna minutites või tundides, mitte omadussõnades. Suure ettevõtte või valitsuse platvormi jaoks lisage iga reaalajas tee valve ja testimiskulu, sest voogedastustorustik, mida keegi ei saa testida ega ööpäevaringselt mehitada, on töökindluse kohustus, mis on funktsioonina maskeeritud, ning aus vastus kukutab „reaalaja“ nõude sageli tagasi tunnipõhiseks partiiks, mis teenindab sama otsust.

5. **Milliseid teie torustikke ei saaks täna ohutult uuesti käitada ja mida oleks vaja iga teisenduse idempotentseks tegemiseks?** Peatükk nõuab idempotentseid reprodutseeritavaid teisendusi, kasutades deterministlikke upserte, mis on võtmega seotud äriidentifikaatoritega, ja partitsiooni ülekirjutamise mustreid, nii et uuesti käitamine toodab sama tulemuse, mitte ei dubleeri ega riku andmeid. Konkureeriv surve on tarnekiirus, sest naiivne ainult-lisamise töö tarnib kiiremini kui kavandatud uuesti käitatav, ja selle otsetee kulu jääb peidetuks, kuni rike sunnib osalist uuesti käitamist kell 2 öösel ja keegi loeb tulu topelt. Tooge konkreetne inventuur: loetlege tööd, mis rikuksid andmeid, kui neid rikkepunktist uuesti käitada, ja hinnake halvima plahvatusraadius. Ettevõtte ja valitsuse mastaabis, kus üksik vaikne rike võib suruda valesid andmeid maksetesse, aruannetesse või avalikku statistikasse, ei ole mitteidempotentne töötlus pelgalt ebamugav, see õõnestab auditeeritavust, mis laseb teil perioodi pärast reegli muutust uuesti töödelda ja siiski jälgida iga arvu allikani, seega on töö rahastamine uuesti käitamise ohutuks tegemiseks kontrolli küsimus, mitte ainult korrastatuse küsimus.

6. **Kas teate, mida iga torustiku käitamine maksab, kes seda numbrit omab ja kui suur osa teie pilvearvest tuleb täisskaneeringutest ja puuduvatest partitsioonidest?** Peatükk käsitleb salvestusvormingut, partitsioneerimist ja arvutuskulu esmajärgu muredena omanikega, hoiatades, et põgenevad kulud tulevad tavaliselt täisskaneeringutest, puuduvatest partitsioonidest ja piiramatust ümbertöötlusest. Konkureeriv kaalutlus on, et kulutöö tundub vähem kiireloomuline kui funktsioonide tarnimine, seega lükatakse see edasi, kuni kuuarve muutub üllatuseks ja rahandus hakkab küsima küsimusi, millele inseneeria vastata ei saa. Tooge tõendid: torustiku ja päringu kohta kulutused, täitmata partitsioonidest tuleva kulu osa ja tihendamist vajavate pisikeste failide arv. Suure organisatsiooni jaoks, mis käitab miljardeid kirjeid üle paljude allikasüsteemide, kasvab omanikuta pilvearve ilma ühegi meeskonna vastutust tundmata ja valitsuse keskkondades tuleb avalikku kulutust rida realt põhjendada, seega muudab arvutuskulu omistamine nimetatud omanikule jälgitava mõõdikuga läbipaistmatu kulu hallatuks ja paljastab sageli kokkuhoiu, mis on piisavalt suur järgmise platvormiinvesteeringu rahastamiseks.

## Sektori vaade

**Idufirma.** Kiirus võidab arhitektuuri. Ühendage vastuvõtt hallatud konnektoriga, ehitage käputäis versioonihalduses teisendusi ja käitage neid kerge orkestreerijaga, mis proovib uuesti ja täidab tagantjärele ise, selle asemel et käsitsi kirjutada cron-töid, mis öösel vaikselt katki lähevad. Hoidke iga mudel idempotentsena esimesest commit'ist ja lisage mõned odavad testid null-võtmete ja ridade arvu jaoks, et halb allika muudatus ebaõnnestuks CI-s, mitte ei ilmuks asutaja esmaspäevases armatuurlauas. Ärge seadke üles voogedastust ega eritellimusplatvormi: teie nappim ressurss on inseneeriatähelepanu.

**Väikeettevõte.** Ilma pühendatud andmeinseneri eelistage integreeritud virna ostmist selle kokku panemisele. Hallatud ELT-teenus pluss pilveladu annab teile konnektorid, ajastuse ja salvestuse ilma platvormimeeskonnata nende hooldamiseks. Raamistage valik andmehügieenina, mitte torustikuprojektina: teadke, millised allikasüsteemid teie aruandeid toidavad, hoidke toorandmeid, et vale arvu saaks jälgida ja ümber töödelda, ning valige tööriistad, mille kulud on ennustatavad, et täistabelskaneerimine ei lõhuks kuueelarvet.

**Suurettevõte.** Probleem on järjepidevus üle paljude meeskondade ja miljardite kirjete paljudest allikasüsteemidest. Standardiseerige ELT muster, kihiline lavastus-tuum-turg mudel ja neli andmetervise signaali, et rühmad lõpetaksid habraste torustike uuesti leiutamise. Jõustage andmetestid ja CI igal mudelil, omistage arvutuskulu omavatele meeskondadele ja viige andmeintsidendid läbi sama valve, käsiraamatu ja süüdistusvaba järelanalüüsi distsipliiniga, mida kasutate teenuste jaoks, nii et vaikne rike ei jõua iial märkamatult armatuurlauale.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad torustikku. Maandage muutumatuid toorkirjeid auditeeritavuse jaoks, teisendage need kihilistes testitud etappides ja hoidke täielikku päritolu, et audiitor saaks jälgida iga avaldatud arvu tagasi selle allikadokumentideni, mis on sageli õiguslik nõue. Idempotentne töötlus laseb teil esildist või aruandeperioodi ohutult uuesti töödelda, kui reegel muutub, ning avatud vormingute ja teisaldatava teisenduskoodi eelistamine hoiab teid mitmeaastase lepingu jooksul ühe tarnija külge lukustumast.

## Näited

**Idufirma.** Kümne inimesega analüütikaidufirma oli kasvatanud cron-tööde keerise, mis öösel vaikselt katki läks ja mõnikord ridu topelt lugesid, kui insener ühe käsitsi uuesti käivitas. Meeskond liikus hallatud konnektorile vastuvõtu jaoks, teisenduste raamistikule versioonihalduses mudelite jaoks ja kergele orkestreerijale, mis proovib uuesti ja täidab tagantjärele ise. Nad tegid iga mudeli idempotentseks ja lisasid käputäie teste null-võtmete ja ridade arvu jaoks, nii et halb allika muudatus ebaõnnestub nüüd CI-s, mitte ei ilmu asutaja esmaspäevases armatuurlauas.

**Suurettevõte.** Ülemaailmne jaemüüja asendas sadu käsitsi kirjutatud ekstraktiskripte ELT-virnaga. Hallatud konnektorid maandavad toored allikaandmed, teisenduste raamistik ehitab testitud versioonihalduses mudeleid järvemajas ja orkestreerija haldab sõltuvusi korduskatsete ja tagantjärele täitmisega. Andmetestid tabavad allikasüsteemide skeemi triivi enne armatuurlaudadeni jõudmist. Partitsioneeritud veerupõhine salvestus vähendas päringukulu märkimisväärselt, parandades samal ajal värskust päevaselt tunnipõhiseks.

**Riigisektor.** Maksuamet võtab vastu esildisi ja kolmanda osapoole andmeid valitsetud torustiku kaudu, mis maandab muutumatuid toorkirjeid auditeeritavuse jaoks, seejärel teisendab need kihilistes testitud etappides. Idempotentne töötlus laseb neil esildise perioodi ohutult uuesti töödelda, kui reegel muutub. Täielik päritolu laseb audiitoritel jälgida iga arvutatud arvu tagasi allikadokumentideni, mis on avaliku vastutuse õiguslik nõue.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Distsiplineeritud andmeinseneeria ROI tuleb töökindlusest, kiirusest ja kulukontrollist. Töökindlad torustikud tähendavad, et otsused ja aruanded toetuvad usaldusväärsetele andmetele, nii et väldite valede numbrite kallist ümbertööd ja mainekahju. Modulaarsed testitud torustikud lasevad meeskondadel uusi andmetooteid kiiremini tarnida, liitudes iga allavoolu analüütika- ja masinõppeinvesteeringu väärtusega. Salvestuse ja arvutuse optimeerimine vähendab otse pilvearvet, sageli suurte varudega, kui partitsioneerimine ja päringumustrid on parandatud.

Kasutuselevõtu kulu hõlmab platvormitööriistu, inseneeriaaega testitud modulaarsete torustike ehitamiseks ja distsipliini andmeid tarkvarana käsitleda. Kaaluge seda mitte-omaksvõtmise kulu vastu: habrad eritellimustööd, mida mõistab ainult nende autor, vaikne andmete riknemine, mille avastavad juhid, paisuv pilvekulu täistabeli skaneeringutest ja analüütikud, kes ootavad andmeid blokeerituna. Juhtkonnale raamistage andmeinseneeria kui alus, mis teeb analüütika, BI ja tehisintellekti usaldusväärseks ja taskukohaseks. Alainvesteerige siin ja piirate tulu igalt andmealgatuselt selle kohal.

## Antimustrid ja lõksud

- Torustikud ehitatud ühekordsete skriptidena ilma versioonihalduse, testide või ülevaatuseta.
- Mitteidempotentsed tööd, mis dubleerivad või rikuvad andmeid, kui rikke järel uuesti käitada.
- Voogedastuse omaksvõtmine prestiiži pärast, kui partii oleks viivitusnõude täitnud.
- Toortabelite kallamine analüütikutele ja selle iseteeninduseks nimetamine.
- Jälgitavuse puudumine, nii et rikked avastavad allavoolu tarbijad.
- Partitsioneerimise ja failisuuruse ignoreerimine, kuni pilvearve plahvatab.
- Vastuvõtu, teisenduse ja teenindamise sidumine, nii et miski ei saa ohutult muutuda.
- Toorandmete kustutamine, mis teeb ümbertöötlemise võimatuks, kui loogika muutub.

## Küpsusmudel

1. Algatamine: Ad hoc skriptid ja käsitsi käigud, ilma testide või jälgimiseta. Rikked avastavad allavoolu tarbijad, tööd ei ole ohutult uuesti käitatavad ja pilvekulud on haldamata ja omistamata.
2. Arendamine: Mõned meeskonnad on võtnud kasutusele orkestreerija ja pannud põhiteisendused versioonihaldusse, kuid praktika on organisatsioonis ebajärjekindel. Aeg-ajalt eksisteerivad testid, idempotentsus on lünklik ja katkised torustikud tähendavad ikka reaktiivset tulekustutamist.
3. Standardimine: ELT kihilise lavastus-tuum-turg mudeliga, testitud ja versioonihalduses, on dokumenteeritud standard, mida rakendatakse meeskondade üle. Orkestreeritud sõltuvused korduskatsete ja tagantjärele täitmisega, CI-s jooksvad andmetestid ning jagatud konventsioonid tähtskeemi modelleerimiseks ja partitsioneerimiseks on jõustatud organisatsiooni ulatuses, mitte jäetud igale rühmale.
4. Juhtimine: Platvormi mõõdetakse ja kontrollitakse. Värskust, mahtu, skeemi ja jaotust jälgitakse häiretega, mis on suunatud omavatele meeskondadele, ning torustiku SLA-sid, keskmist tuvastamisaega, andmekvaliteedi läbimise määrasid ning torustiku ja päringu kohta arvutuskulu jälgitakse lähtetasemete vastu. Tagasipööramise ja tapmise läved on jõustatud tõendite põhjal ning kulul ja töökindlusel on nimetatud omanikud, keda hoitakse sihtide juures.
5. Orkestreerimine: Torustikke käsitletakse täielikult tarkvarana CI/CD, andmelepingute ja automatiseeritud anomaaliate tuvastamisega, mis tabab triivi enne tarbijaid. Partii ja voogedastuse loogika on ühendatud, kus viivitus tõesti tasub, platvormi täiustatakse pidevalt ja see on iseteenindusega ning maht, salvestusastmed ja kulu tasakaalustatakse kohanduvalt ümber, kui töökoormused nihkuvad, nii et uued andmetooted tarnitakse kiiresti stabiilsel alusel.

## Arutelumõtted

- Kus teie virnas „reaalaeg“ tegelikult oma kulu teenib ja kus on see soovmõtlemine?
- Milliseid torustikke ei saaks täna ohutult uuesti käitada ja mida oleks vaja selle parandamiseks?
- Kui suur osa teie pilvearvest tuleb täisskaneeringutest ja puuduvatest partitsioonidest?
- Kas teie analüütikud tarbivad modelleeritud turge või toortabeleid ja mis see neile maksab?
- Milline on teie keskmine andmeintsidendi tuvastamisaeg ja kes selle esimesena leiab?
- Kas partii ja voogedastuse loogika ühendamine vähendaks teie hoolduskoormust või lisaks riski?

## Põhijäreldused

- Käsitlege torustikke tarkvarana: versioonihaldus, testid, ülevaatus, CI/CD ja jälgitavus.
- Eelistage ELT-d kihiliste testitud mudelitega; hoidke toorandmeid ümbertöötlemiseks.
- Valige vaikimisi partii ja voogedastus ainult seal, kus viivitus tõesti tasub.
- Tehke teisendused idempotentseks, et uuesti käitamised oleksid ohutud.
- Modelleerige andmed tarbijate jaoks tähtskeemide või tahtlike laiade tabelitega.
- Jälgige värskust, mahtu, skeemi ja jaotust ning käsitlege andmeintsidente nagu katkestusi.
- Optimeerige salvestusvorminguid, partitsioneerimist ja arvutuskulu esmajärgu muredena.

## Viited ja lisalugemine

- Joe Reis ja Matt Housley, "Fundamentals of Data Engineering."
- Ralph Kimball ja Margy Ross, "The Data Warehouse Toolkit."
- Martin Kleppmann, "Designing Data-Intensive Applications."
- Bill Inmon, "Building the Data Warehouse."
- James Densmore, "Data Pipelines Pocket Reference."
- Nathan Marz ja James Warren, "Big Data" (Lambda arhitektuur).
- Barr Moses ja kolleegid, "Data Quality Fundamentals" (andmete jälgitavus).
