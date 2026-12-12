# 8.7 Ehitussüsteemid ja artefaktide haldus

## Ülevaade ja motivatsioon

Ehitus on koht, kus teie lähtekoodist saab midagi, mida saab tarnida. Iga peatüki 8.1 torustik algab siit: enne kui saate midagi testida, skaneerida, juurutada või edutada, peab ehitussüsteem muutma lähtefailide puu konkreetseks artefaktiks, kompileeritud binaarfailiks, paketiks, konteineripildiks või staatiliste varade komplektiks. Kui see esimene samm on aeglane, ebastabiilne või reprodutseerimatu, pärib iga järgnev samm kahju. Ehitus, mis annab kahes masinas erineva väljundi, õõnestab iga testi, mida jooksutate, ja iga kinnitust, mida kogute, sest asi, mille te üle vaatasite, ei ole tõestatavalt see, mida tarnite.

See peatükk räägib sellest esimesest sammust ja selle väljundist: ehitussüsteemist, mis artefakte konstrueerib, ja artefaktide haldusest, mis neid salvestab, versioonib, turvab ja edutab. See on tahtlikult kitsam kui peatükk 8.1, mis katab täieliku pideva integreerimise ja pideva tarne (CI/CD) torustiku. Siin on teema ehitus ise ja artefaktid, mida see väljastab. See täiendab peatükki 2.10 tarkvara konfiguratsioonihalduse kohta, mis reguleerib, kuidas jälgite ja kontrollite sisendeid, ja peatükki 2.18 sõltuvuste ja tarneahela halduse kohta, mis reguleerib kolmanda osapoole koodi, mille sisse tõmbate. Ehitus on koht, kus need sisendid kohtuvad: teie lähtekood, teie sõltuvused ja teie konfiguratsioon koonduvad üheks muutumatuks väljundiks.

Suurte meeskondade jaoks on panused konkreetsed. Kui sajad insenerid ootavad mitme minuti pikkuseid ehitusi mitu korda päevas, ületab kogutud kaotatud aeg peaaegu iga muu inseneerikulu. Kui artefaktid on muutuvad, jälgimata või keskkonna kaupa uuesti ehitatud, kaotate võime enesekindlalt öelda, mis tootmises töötab. Ettevõtte ja valitsuse seadetes ei ole see jälgitavus valikuline. Audiitorid ja turbeametnikud vajavad tõendeid, et tootmises olev binaarfail tuli üle vaadatud lähtekoodist, ehitatud usaldatud süsteemi poolt, salvestatud hoiuahelaga. Distsiplineeritud ehitus- ja artefaktipraktika muudab selle tõendi tavatöö kõrvalsaaduseks, mitte kiirustamiseks enne iga auditit.

## Põhiprintsiibid

- Ehitus on tarne esimene samm: käsitlege selle kiirust ja õigsust tootmismuredena.
- Püüdke reprodutseeritavate ja, kus teostatav, hermeetiliste ehituste poole: samad sisendid, sama väljund, iga kord.
- Ehitage artefakt üks kord, seejärel edutage täpselt seda artefakti üle keskkondade.
- Tehke artefaktid muutumatuks ja sisuga adresseeritavaks ning versioonige neid tähenduslikult.
- Hoidke artefakte hallatud hoidlas säilitamise, juurdepääsukontrolli ja päritoluga.
- Kasutage vahemälu agressiivselt, kuid käsitlege vahemälu turbepiirina, mitte ainult kiirustrikina.
- Jäädvustage päritolu, allkirjad ja komponentide loend ehitamise ajal, mitte tagantjärele.

## Soovitused

### Käsitlege ehitust tarne esimese sammuna

Teie ehitussüsteem on tootmistaristu ja peaksite seda nii rahastama ning hooldama. Artefakti kiire, õige konstrueerimine on alus, millel CI/CD (peatükk 8.1) toetub. Kui meeskonnad käsitlevad ehitust järelmõttena, hunnikuna kestaskripte, mida keegi ei oma, maksavad nad selle eest ebastabiilsete torustike, salapäraste „töötab minu masinas“ defektide ja aeglase tagasisidega, mis erodeerib kogu 11. osas kirjeldatud inseneeriavoo. Andke ehitusele omanik, definitsioon, mida hoitakse versioonihalduses koodi kõrval (peatükk 2.14 hoidla struktuuri kohta), ja sama ülevaatuse distsipliin nagu mis tahes muul kriitilisel süsteemil.

### Tehke ehitused reprodutseeritavaks ja, kus saate, hermeetiliseks

[Reprodutseeritav ehitus](https://en.wikipedia.org/wiki/Reproducible_builds) toodab samast lähtekoodist bitt-bitilt identse väljundi, nii et igaüks saab sõltumatult uuesti ehitada ja kontrollida, et artefakt vastab oma lähtekoodile. See on omadus, mis laseb teil usaldada, et binaarfaili ei ole pärast sissekannet kuni juurutamiseni mingil moel muudetud. Sinna jõudmine tähendab mittedeterminismi allikate kõrvaldamist: manustatud ajatemplid, absoluutsed failiteed, ehitusjärjekorra juhuslikkus ja võrgutõmbed, mille tulemused ajas triivivad.

Hermeetiline ehitus läheb kaugemale, deklareerides iga sisendi ette ja töötades isoleeritud keskkonnas, mis ei pääse ligi võrgule ega hosti ümbritsevale olekule. Ehitusse ei satu midagi peale deklareeritu: kinnitatud tööriistaketi versioonid, kinnitatud sõltuvused, selgesõnalised lähtefailid. Hermeetilisus on see, mis teeb reprodutseeritavuse töökindlaks, mitte õnnelikuks. Täielikul hermeetilisusel on päris kulu tööriistades ja distsipliinis, seega käsitlege seda suunana, mitte binaarsena. Isegi osaline edasiminek, kompilaatori versiooni kinnitamine, sõltuvuste müümine või lukustamine, ajatemplite eemaldamine, ostab teile suurema osa usaldusest murdosa vaevaga.

### Lahendage sõltuvused deterministlikult lukufailidega

Iga ehitus tõmbab sisse kolmanda osapoole koodi ja see, kuidas te selle lahendate, otsustab, kas teie ehitus on deterministlik. [Lukufail](https://en.wikipedia.org/wiki/Lock_file) salvestab iga otsese ja transitiivse sõltuvuse täpse lahendatud versiooni ja krüptograafilise räsi, nii et kuude pärast tehtud ehitus lahendub täpselt samale graafile. Sisestage lukufail, käsitlege selle muudatusi ülevaadatavate sündmustena ja kontrollige räsisid igal tõmbel, nii et muudetud ülesvoolu pakett ei saaks märkamatult sisse lipsata. See on peatüki 2.18 tarneahela distsipliini ehitusaja nägu. Ilma lukufailita ei ütle „eile ehitus õnnestus“ teile midagi selle kohta, mida see täna ehitab, sest ujuv versioonivahemik võib vaikselt tõmmata uue väljalaske või ründaja võib avaldada pahatahtliku.

### Kasutage inkrementaalseid ehitusi ja vahemälu, kohapeal ja kaugelt

Keegi ei peaks uuesti ehitama seda, mis ei ole muutunud. Inkrementaalsed ehitused jälgivad, millised sisendid toidavad milliseid väljundeid, ja ehitavad uuesti ainult muudatusest mõjutatud osad. Ehitusvahemälu salvestab eelneva töö väljundid nende sisendite räsi järgi, nii et muutumatu siht tõmmatakse, mitte ei arvutata uuesti. Kohalik vahemälu kiirendab ühe arendaja tsüklit; kaug- või hajus ehitusvahemälu jagab tulemusi kogu meeskonna ja CI-pargi vahel, nii et esimene inimene, kes antud sisendi ehitab, maksab kulu ja kõik teised saavad vahemälutabamuse. Suures monorepos on see vahe kümneminutilise ja kümnesekundilise ehituse vahel.

Tulu on arendaja tagasiside kiirus, mis on üks kõrgeima võimendusega investeeringuid, mida saate teha. Kiire, õige tagasiside hoiab insenerid voos ja lühendab tsüklit koodi kirjutamise ja selle töötamise teadmise vahel. Valvake vahemälu õigsust hoolikalt, kuid: vahemäluvõti, mis jätab välja päris sisendi (keskkonnamuutuja, tööriista versioon), toodab aegunud tulemusi, mida on tüütu siluda. Vahemälu on sama usaldusväärne kui selle sisendi räsimise täielikkus.

### Valige ehitustööriistad, mis sobivad teie mastaabiga

Ehitustööriistad asuvad spektril. Kerges otsas modelleerivad [Make](https://en.wikipedia.org/wiki/Make_(software)) ja keelenatiivsed tööriistad lihtsat sõltuvusgraafi ja piisavad ühe teenuse või väikese hoidla jaoks. Keskel lisavad ökosüsteemi tööriistad, nagu Gradle ja Maven Java maailmas või Go, Rusti ja JavaScripti standardsed tööriistaketid, sõltuvuste lahendamise ja konventsioonid. Raskes otsas modelleerivad graafipõhised süsteemid, nagu [Bazel](https://en.wikipedia.org/wiki/Bazel_(software)) ja sarnased monorepo ehitustööriistad, kogu ehituse peeneteralise, hermeetilise sihtide [suunatud atsüklilise graafina](https://en.wikipedia.org/wiki/Directed_acyclic_graph), mis võimaldab täpset inkrementaalsust, kaugvahemälu ja kaugtäitmist üle suure koodibaasi.

Raskem tööriistastik tasub end ära, kui teil on palju üksteisest sõltuvaid projekte, suur monorepo (peatükk 2.14) või ehitusajad, mis meeskondi pidurdavad. See maksab päris investeeringu: järsem õppimiskõver, migratsioonivaev ja pühendatud meeskond ehitusdefinitsioonide hooldamiseks. Ärge võtke Bazeli-klassi tööriistastikku kasutusele, sest see on moes. Võtke see kasutusele, kui teie ehitusgraaf on piisavalt suur, et peeneteraline vahemälu ja paralleelsus taastavad rohkem inseneriaega, kui tööriist käitamiseks maksab. Enamiku väikeste ja keskmiste süsteemide jaoks on kuldne kesktee hea ökosüsteemi tööriist kaugvahemäluga.

### Hoidke artefakte hallatud hoidlas

Kui olete artefakti ehitanud, vajab see kodu. [Artefaktihoidla](https://en.wikipedia.org/wiki/Software_repository) (ka register) salvestab teie pakette, konteineripilte ja binaarfaile versioonimise, juurdepääsukontrolli ja metaandmetega. See on teie lähtehoidla vaste: lähtekood sisse, artefaktid välja, mõlemad hallatud. Hea hoidla annab teile ühe usaldatud koha sisemiste artefaktide avaldamiseks ja hankimiseks, vahendab ja vahemällu paneb välised, nii et te ei pöördu igal ehitusel avaliku interneti poole, ning registreerib, kes mida ja millal avaldas. Konteineripiltidel on oma registrikonventsioonid ja teistel paketitüüpidel oma, kuid distsipliin on sama: miski ei tööta tootmises, mis ei tulnud hallatud, juurdepääsukontrollitud hoidlast.

### Versioonige artefakte ning tehke need muutumatuks ja sisuga adresseeritavaks

Andke igale artefaktile tähenduslik versioon. [Semantiline versioonimine](https://en.wikipedia.org/wiki/Software_versioning) (major.minor.patch) teavitab tarbijaid muudatuse olemusest: major-tõus annab märku purunevast muudatusest, minor lisab ühilduvaid funktsioone, patch parandab vigu. Inimloetava versiooni kõrval tuvastage iga artefakt selle sisu krüptograafilise räsiga, nii et see on sisuga adresseeritav. Sisuaadress, mida sageli nimetatakse digestiks, on sõrmejälg, mis muutub, kui muutub üks bait, mis laseb teil viidata täpsele artefaktile üheselt ja tuvastada mis tahes rikkumist.

Tehke avaldatud artefaktid muutumatuks: kui versioon on avaldatud, ei muutu see iial. Erinevate baitide uuesti avaldamine sama versiooni all on tarneahela oht ja silumise õudusunenägu, sest kaks inimest võivad hoida „versiooni 1.4.2“ ja neil on erinev tarkvara. Muutuvad sildid, nagu „latest“, on inimestele mugavad, kuid peavad kõige olulisema jaoks alati lahenduma kindlale muutumatule digestile, mille salvestate. Juurutage digesti, mitte ujuva sildi järgi, nii et see, mida testisite, on tõestatavalt see, mida käitate.

### Ehitage üks kord, edutage kõikjale

Ehitage artefakt üks kord, seejärel liigutage sama artefakti läbi oma keskkondade: arendus, ettevalmistus, tootmine. See „ehita üks kord, edutage kõikjale“ reegel on artefaktihalduse kõige olulisem praktika. Kui ehitate keskkonna kaupa uuesti, olete visanud minema oma garantii, et testitud artefakt on juurutatud artefakt, sest iga uuesti ehitamine võib tõmmata erineva sõltuvuse või jooksta pisut erineval masinal. Edutamine on metaandmete operatsioon: märgite juba ehitatud, juba testitud digesti järgmise keskkonna jaoks kinnitatuks ja seadistate selle selle keskkonna jaoks väliseks viidud konfiguratsiooni kaudu (peatükk 2.10), mitte uuesti ehitades. See hoiab binaarfaili konstantsena ja konfiguratsiooni muutujana, mis on täpselt eristus, mida soovite nii töökindluse kui auditeeritavuse jaoks.

### Jäädvustage päritolu, allkirjastage artefakte ja genereerige SBOM

Ehitamise ajal salvestage, kust artefakt tuli, ja tõestage, et seda ei ole muudetud. Päritolu on allkirjastatud väide selle kohta, kuidas artefakt ehitati: milline lähtekoodi sissekanne, milline ehitaja, millised sisendid. Artefakti allkirjastamine laseb tarbijatel kontrollida autentsust ja terviklikkust enne selle käitamist ning allkirjade kontrollimine juurutamise ajal sulgeb ringi. [Tarkvara komponentide loend](https://en.wikipedia.org/wiki/Software_supply_chain) (SBOM), artefakti sees olevate komponentide ja sõltuvuste täielik inventuur, laseb teil vastata „kas me oleme mõjutatud?“ minutitega, kui avalikustatakse uus haavatavus, selle asemel et kulutada päevi ehituslogides sorimisele.

Raamistikud nagu SLSA (Supply-chain Levels for Software Artifacts) annavad teile astmelise mudeli ehitusaegseks terviklikuseks: kõrgemad tasemed nõuavad hermeetilisi, isoleeritud ehitusi ja võltsimatut päritolu. Genereerige see kõik ehituses, kus teave on autoriteetne ja odav koguda, mitte rekonstrueerige tagantjärele, kui see on kallis ja ebausaldusväärne. See töö teenib otseselt peatüki 4.9 turvalise tarkvaraarenduse elutsüklit ja peatüki 2.18 tarneahela muresid.

### Turvake vahemälu ning hallake säilitamist ja kulu

Jagatud ehitusvahemälu on jagatud usalduspiir. Kui ründaja saab kirjutada mürgitatud kande, käitab iga tarbija, kes selle tõmbab, kompromiteeritud koodi ja kiirusefekt muutub ründepinnaks. Kaitske vahemälu autentimisega, piirake kirjutusõigust kitsalt (sageli ainult usaldatud CI, mitte iial arendajate sülearvutid) ja veenduge, et vahemäluvõtmed räsivad iga päris sisendi, nii et mürgitatud või aegunud kanne ei saa esineda õiguspärasena. Käsitlege vahemälu mürgitamist päris ohumudelina, eriti meeskondade vahel jagatud kaugvahemälude jaoks.

Artefaktid kuhjavad ka kulu. Konteineripildid ja ehitusväljundid on suured ning piiramatu register kasvab, kuni salvestusarved ja aeglased otsingud probleemi esile sunnivad. Määratlege säilitamispoliitikad: hoidke iga tootmisse edutatud artefakt ja kõik, millele töötav süsteem viitab, aegutage vanu arenduse ja tõmbetaotluse ehitusi automaatselt ning salvestage, mida kustutasite. Eesmärk on hoidla, mis hoiab seda, mida vajate reprodutseeritavuse ja auditi jaoks, vabanedes müra küljest, kuluga, mille te teadlikult valite, mitte sellise, mis teid üllatab.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| Raske graafiehitustööriist (Bazeli-klass) | Peeneteraline inkrementaalsus, kaugvahemälu ja -täitmine, skaleerub tohutute monorepodeni | Järsk õppimiskõver, migratsioonikulu, vajab pühendatud ehitusmeeskonda |
| Kerge ehitustööriist (Make, natiivne) | Lihtne, madal üldkulu, kiire kasutusele võtta | Kehv inkrementaalsus ja vahemälu mastaabis, nõrk hermeetilisus |
| Kaug-/hajus ehitusvahemälu | Jagatud tulemused, dramaatilised kiirendused üle pargi | Vahemälu mürgitamise pind, õigsus sõltub sisendi täielikust räsimisest |
| Täielikult hermeetilised ehitused | Töökindel reprodutseeritavus, tugev päritolu | Päris tööriistade ja distsipliini kulu, raskemad kohalikud töövood |
| Ehita üks kord, edutage kõikjale | Testitud artefakt võrdub tarnitud artefaktiga, puhas auditijälg | Nõuab väliseks viidud konfiguratsiooni ja distsiplineeritud edutamist |
| Muutumatud, sisuga adresseeritavad artefaktid | Rikkumist näitavad, ühesed viited | Vähem mugav kui ujuvad sildid, rohkem salvestust hallata |
| Pikk artefaktide säilitamine | Täielik reprodutseeritavus ja auditiajalugu | Salvestuskulu, aeglasemad otsingud ilma puhastuspoliitikata |

Korduv pinge on kiiruse ja usalduse vahel. Vahemälu, jagatud ehituspargid ja ujuvad sildid teevad ehitused kiiremaks ja mugavamaks ning igaüks neist, hooletult kasutatuna, nõrgendab teie võimet öelda täpselt, mida ehitasite, ja tõestada, et seda ei ole muudetud. Lahendage see, tehes usaldusväärse tee kiireks teeks. Täielik sisendräsi teeb vahemälu nii kiireks kui õigeks. Digesti järgi juurutamine on sama kiire kui sildi järgi juurutamine ja palju ohutum. SBOM-i genereerimine ehituses maksab sekundeid ja säästab päevi. Teil on harva vaja valida kiiruse ja terviklikkuse vahel, kui kavandate terviklikkuse kiirele teele algusest peale.

## Küsimused meeskonnaga arutamiseks

1. **Kas saame täna ehitada uuesti eelmise kvartali tootmisartefakti ja saada samad baidid ning kui mitte, mis puudub?** See on teie ehitusdistsipliini teravaim test, sest reprodutseeritavus sõltub kinnitatud tööriistaketist, lukustatud sõltuvustest ja kõrvaldatud mittedeterminismist, mis kõik töötavad koos. Valige konkreetne artefakt, mis tarniti paar kuud tagasi, ja proovige see tegelikult salvestatud lähtekoodi sissekandest uuesti ehitada. See, mida katsest õpite, on väärtuslikum kui ükski poliitikadokument: võib-olla ujus sõltuvusvahemik, võib-olla kompilaatori versiooni ei kinnitatud iial, võib-olla on ajatempel sisse küpsetatud. Lüngad, mida leiate, on teie reprodutseeritavuse tööjääk ja nende sulgemine on see, mis laseb teil usaldada, et asi, mida auditeerisite, on asi, mida käitate, mis loeb tohutult reguleeritud ja valitsuse seadetes, kus see hoiuahel on õiguslik nõue.

2. **Kas ehitame iga artefakti üks kord ja edutame seda või ehitame keskkonna kaupa uuesti ja kuidas tõestaksime, kumb?** Paljud meeskonnad usuvad, et nad edutavad üht artefakti, kuid avastavad, kui lähemalt vaadata, et ettevalmistus ja tootmine käivitavad kumbki värske ehituse peenelt erinevate sisenditega. Jälgige üht päris väljalaset sissekandest tootmiseni ja kinnitage, kas täpselt sama digest liikus läbi iga keskkonna või toodeti teel uusi baite. Kui leiate uuesti ehitusi, olete leidnud koha, kus teie testimisgarantiid on nõrgemad, kui arvasite, sest testitud artefakt ja juurutatud artefakt ei ole tõestatavalt identsed. Parandus, konfiguratsiooni väliseks viimine, nii et binaarfail püsib konstantsena, samal ajal kui seaded varieeruvad, tasub end ära nii töökindluses kui palju puhtamas auditiloos.

3. **Kui kriitiline haavatavus kuulutataks homme välja levinud teegis, kui kiiresti saaksime loetleda iga artefakti, mis seda sisaldab?** See küsimus testib, kas teie ehitusaegne päritolu ja SBOM-praktika on päris või püüdlik. Kui laialt kasutatud komponent osutub ärakasutatavaks, on organisatsioonid, kes taastuvad tundidega, need, mis genereerivad komponentide loendi ehitamise ajal ja salvestavad selle iga artefaktiga; need, kes taastuvad nädalatega, otsivad ehituslogidest ja küsitlevad insenere. Käige stsenaarium konkreetselt läbi teegiga, millest te tegelikult sõltute, ja mõõtke, kui kaua vastus täna aega võtaks. Lõhe selle aja ja „minutite“ vahel on otsene mõõt teie tarneahela ekspositsioonist ning see seostub otse peatüki 4.9 turvalise arenduselutsükli tööga.

4. **Kui palju inseneriaega meie ehitused iga päev maksavad ja mis on äriline põhjendus nende kiiremaks tegemiseks?** Ehituse latentsus on maks, mida iga insener maksab igal muudatusel, ja suure meeskonna mastaabis on kogusumma lihtne alahinnata, sest ükski üksik ootamine ei tundu kallis. Kokkulepe seda mõõta muudab ebamäärase kaebuse numbriks, mida saate kaaluda kaugvahemälu, parema inkrementaalsuse või raskema ehitustööriistastiku kulu vastu. Tooge oma mediaan- ja halvima juhtumi kohalikud ja CI ehitusajad, ehituste arv päevas ja aus hinnang, kui sageli aeglane ehitus tõukab kellegi voost kontekstivahetusse. Konkureeriv kaalutlus on, et kiiremad ehitused ei ole tasuta: kaugvahemälu ja hajustäitmine lisavad taristut käitamiseks ja turvamiseks ning raskem tööriistastik lisab hoolduse meeskonna. Ettevõtte või valitsuse organisatsiooni jaoks lugege aeglase tagasiside läbilaskevõime ja moraali kulu paljude meeskondade üle, mis tavaliselt ületab taristuarve ja on täpselt see raamistus, mida juhtkond juba rahastab.

5. **Kes saab meie jagatud ehitusvahemällu kirjutada ja mis takistab mürgitatud kandel tootmisse jõudmast?** Jagatud vahemälu vahetab kiiruse võidu uue usalduspiiri vastu ja sama mehhanism, mis laseb ühe insineri tulemusel teenindada kogu parki, laseb ühel rikutud või pahatahtlikul kandel kompromiteerida kõiki, kes selle tõmbavad. Suure meeskonna jaoks on plahvatusraadius kogu organisatsioon, seega väärib see tahtlikku otsust, mitte seda, mis iganes tööriista vaikeväärtused juhtuvad olema. Tooge loend, kes ja mis hoiab igale vahemälule kirjutusõigust, kas kirjutused on piiratud usaldatud CI-ga, mitte arendajate sülearvutitega, ja kas teie vahemäluvõtmed räsivad iga päris sisendi, nii et aegunud või mürgitatud kanne ei saa esineda õiguspärasena. Pinge on, et kõige karmimad kontrollid aeglustavad mugavat teed, kus arendajad suruvad vahemälukandeid oma masinatest. Ettevõtte ja valitsuse seadetes käsitlege vahemälu mürgitamist selgesõnalise ohuna oma tarneahela mudelis ja nõudke samu juurdepääsukontrolle, logimist ja ülevaatust, mida rakendate mis tahes muule tootmissüsteemile, mis saab väljalasse koodi süstida.

6. **Millisel hetkel õigustab meie ehitusgraaf raskemat tööriistastikku ja kuidas me teame, et oleme selle ületanud?** Valik kerge ökosüsteemi tööriista ja graafipõhise süsteemi, nagu Bazel, vahel on selle valdkonna kallimaid ja raskesti tagasipööratavaid otsuseid, sest suure koodibaasi migreerimine peeneteralistele ehitusdefinitsioonidele maksab kuid ja pühendatud meeskonna. Läve ette otsustamine hoiab teid kas võtmast kasutusele keerukust, mida te ei vaja, sest see on moes, või klammerdumast kerge tööriista külge kaua pärast seda, kui teie ehitusajad igat meeskonda pidurdavad. Tooge oma ehitusgraafi suurus ja omavahelised sõltuvused, praegused ehituse ja vahemälutabamuse mõõdikud ning realistlik hinnang migratsiooni ja jätkuva hoolduse kulule inseneriaja vastu, mille tööriist taastaks. Konkureeriv tõmme on, et raske tööriistastik pakub täpset inkrementaalsust ja kaugtäitmist, millega miski muu mastaabis ei võrdu, kuid ainult siis, kui teie graaf on tõeliselt piisavalt suur selle tagasi maksmiseks. Suure ettevõtte või asutuse jaoks kaaluge ka, kas tööriista hermeetilisus ja päritoluga garantiid aitavad rahuldada audiidi ja tarneahela nõudeid, mis võib nihutada arvutust üle toore kiiruse.

## Sektori vaade

**Idufirma.** Pisikese meeskonna ja ilma stardirajata ehitustaristu jaoks hoidke see kergena: kasutage keelenatiivseid ehitustööriistu, võtke lukufailid kasutusele esimesest päevast ja juurutage konteineripilte digesti, mitte „latest“ sildi järgi, sest need harjumused maksavad peaaegu mitte midagi ja säästavad teid hiljem tervest klassist „töötab minu masinas“ valust. Vastupanege rasketele graafiehitustööriistadele; teie napim ressurss on inseneride tähelepanu. Kaugehitusvahemälu on üks uuendus, mille järele tasub haarata, kui ehitused hakkavad ulatuma üle mõne minuti.

**Väikeettevõte.** Ilma pühendatud ehitusinseneri toetuge hallatud teenustele, mitte käitage oma artefaktitaristut: hostitud register ja teie CI-pakkuja sisseehitatud vahemälu annavad teile versioonimise, säilitamise ja juurdepääsukontrolli ilma platvormimeeskonnata. Raamistage valik ostmine ehitamise asemel, seadke automaatne aegumispoliitika, et salvestuskulud püsiksid ennustatavad, ja veenduge, et põhitõed on paigas, lukustatud sõltuvused ja muutumatud, digestiga kinnitatud juurutused, sest need kaitsevad teid isegi siis, kui keegi torustikku täiskohaga ei jälgi.

**Suurettevõte.** Paljude meeskondade üle on probleem järjepidevus: jagatud, omatud ehitusplatvorm, ühine artefaktihoidla ja jõustatud standardid lukufailide, allkirjastamise, SBOM-ide ja ehita-üks-kord-edutage jaoks, nii et ükski rühm ei leiuta uuesti ebausaldusväärset torustikku. Investeerige kaugvahemällu ja, kus ehitusgraaf seda õigustab, graafipõhisesse tööriistastikku ning käsitlege vahemälu valitsetud usalduspiirina piiratud kirjutusõiguse ja auditilogimisega. Hallake artefakte kontrollitud maastikuna säilitamispoliitikate ja päritoluga, nii et iga tootmiskomponent jälgitakse nõudmisel tagasi üle vaadatud lähtekoodini.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus teevad ehitusaegse terviklikkuse vastavusnõudeks, mitte kenaks lisaks. Joondage torustik astmelise raamistikuga, nagu SLSA, käitage ehitusi isoleeritud, võrgupiiratud keskkondades kinnitatud tööriistaketist, ja vahendage kolmanda osapoole sõltuvusi sisemise hoidla kaudu, mis skaneerib ja kinnitab need enne kasutamist. Salvestage allkirjastatud SBOM-id ja päritolu muutumatult aastateks, mida kirjete säilitamise õigus nõuab, juurutage ainult allkirjastatud, digestiga tuvastatud artefakte ja olge valmis tunnistama audiitoritele ja avalikkusele, et tootmises olev tarkvara on täpselt see, mis vaadati üle ja kinnitati.

## Näited

**Idufirma.** Viieteistkümne inimesega idufirma, mis käitab väikest monorepot, alustab keelenatiivsete ehitustööriistade ja kiire tagasisidega, mis on nende mastaabis õige valik. Kasvades hiilivad ehitusajad üle viie minuti ja insenerid hakkavad ootamise ajal kontekste vahetama. Selle asemel, et hüpata raske graafiehitustööriista juurde, lisavad nad kaugehitusvahemälu, mida jagatakse arendajate masinate ja CI vahel, mis lõikab enamiku ehitusi sekunditele, sest muutumatud sihid tõmmatakse, mitte ei ehitata uuesti. Nad võtavad kasutusele lukufailid iga keele jaoks, juurutavad konteineripilte digesti, mitte „latest“ sildi järgi, ja lülitavad sisse tõmbetaotluse pildiehituste automaatse aegumise, et nende registriarve püsiks lame. Kogu pingutus võtab paar nädalat ja ostab tagasi tunde inseneriaega iga päev.

**Suurettevõte.** Ülemaailmne finantsteenuste ettevõte käitab suurt monorepot sadade inseneride üle ja võtab kasutusele graafipõhise ehitussüsteemi kaugvahemälu ja kaugtäitmisega, sest nende mastaabis taastab peeneteraline inkrementaalsus palju rohkem inseneriaega, kui ehitusmeeskond maksab. Iga artefakt ehitatakse hermeetiliselt isoleeritud keskkonnas, allkirjastatakse ja avaldatakse hallatud registrisse manustatud SBOM-i ja allkirjastatud päritoluga. Juurutused toimuvad sisu digesti järgi ja poliitikamootor keeldub käitamast pilti, mille allkiri ei kontrolli. Artefakte edutatakse, mitte iial uuesti ei ehitata, ettevalmistusest tootmisse, nii et binaarfail, mis testimise läbis, on tõestatavalt see, mis teenindab kliente. Kui audiitorid paluvad tootmiskomponent tagasi jälgida üle vaadatud lähtekoodini, on hoiuahel päring, mitte uurimine.

**Riigisektor.** Riiklik maksuamet, mis oma süsteeme moderniseerib, käsitleb ehitusaegset tarneahela terviklikkust vastavusnõudena, joondades oma torustiku astmelise raamistikuga nagu SLSA. Ehitused jooksevad isoleeritud, võrgupiiratud keskkondades kinnitatud tööriistaketist ja lukustatud sõltuvustega, nii et väljund on reprodutseeritav ja sõltumatult kontrollitav. Iga artefakt kannab allkirjastatud SBOM-i ja päritolu, mis salvestatakse muutumatult aastateks, et rahuldada kirjete säilitamise õigust. Kolmanda osapoole sõltuvusi vahendatakse sisemise hoidla kaudu, mis skaneerib ja kinnitab need enne, kui ükski ehitus neid kasutada saab, hoides kontrollimata koodi võrgust täielikult väljas. Kuna amet juurutab ainult allkirjastatud, edutatud artefakte, mis on identifitseeritud digesti järgi, saab see tunnistada reguleerijatele ja avalikkusele, et tarkvara, mis töötleb kodanike deklaratsioone, on täpselt see, mis vaadati üle ja kinnitati.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Ehitus- ja artefaktidistsipliini tulu ilmneb esmalt tagasi saadud inseneriajana. Aeglased ehitused maksustavad iga inseneri igal muudatusel ja kulu liitub suure organisatsiooni üle: minutite lõikamine ehituselt, mis jookseb tuhandeid kordi päevas, taastab aastas inimaastaid ja, raskemini kvantifitseeritavalt, kuid sama päris, hoiab insenerid voos, mitte kontekstivahetuses. Kaugvahemälu ja hea inkrementaalsus tasuvad end sageli ära nädalatega. Reprodutseeritavad, edutatud-üks-kord artefaktid vähendavad tervet klassi „ettevalmistuses töötas“ intsidente, alandades muudatuse rikkemäära ja keskmist taastumisaega, tarnemõõdikuid, mida juhid juba jälgivad.

Suurem, vähem nähtav tulu on riski vähendamine. Allkirjastatud artefaktid, SBOM-id ja päritolu muudavad tarneahela intsidendi mitmenädalasest hädaolukorrast piiritletud, tundidepikkuseks reageerimiseks ning need muudavad auditid tuleharjutusest päringuks. Reguleeritud ja valitsuse kontekstides on see jälgitavus tegutsemise eeltingimus, seega ei ole investeering valikuline, vaid struktuurne. Omamise kogukulu jookseb teisele poole, kui seda tähelepanuta jätate: muutuvad artefaktid ja reprodutseerimatud ehitused kuhjuvad maastikuks, mida keegi täielikult arvestada ei suuda, salvestus kasvab ilma säilitamispoliitikata piiramatult ning iga audit ja iga intsident maksab rohkem, kui peaks. Juhtkonnale juhtumi esitamiseks siduge ehituskiirus inseneeria läbilaskevõimega ja artefaktide terviklikkus auditikulu ja rikkumise ekspositsiooniga, mida mõlemat nad juba rahastavad.

## Antimustrid ja lõksud

- **Uuesti ehitamine keskkonna kaupa:** värskete baitide tootmine ettevalmistuse ja tootmise jaoks, visates minema garantii, et testitud artefakt on juurutatud artefakt.
- **Juurutamine ujuva sildiga:** „latest“ või muutuva sildi käitamine muutumatu digesti asemel, nii et käitatav on ettearvamatu ja jälgimatu.
- **Lukufaili puudumine:** ujuvad versioonivahemikud, mis lasevad ehitusel ajas vaikselt tõmmata erinevaid või pahatahtlikke sõltuvusi.
- **Mittetäielikud vahemäluvõtmed:** päris sisendi väljajätmine vahemäluvõtmest, tootes aegunud tulemusi, mis raiskavad päevi silumist.
- **Turvamata jagatud vahemälu:** usaldamatute kirjutajate lubamine kaugvahemälu mürgitada, nii et tarbijad tõmbavad ja käitavad kompromiteeritud väljundeid.
- **Mittedeterministlikud ehitused:** manustatud ajatemplid, absoluutsed teed ja kinnitamata tööriistad, mis panevad väljundi varieeruma ja nurjavad kontrollimise.
- **Raske tööriistastiku enneaegne kasutuselevõtt:** Bazeli-klassi keerukuse võtmine enne, kui ehitusgraaf on piisavalt suur seda õigustama.
- **SBOM ja päritolu järelmõttena:** tarneahela metaandmete rekonstrueerimine pärast ehitust, kui see on kallis ja ebausaldusväärne, selle asemel et genereerida need ehituses.
- **Piiramatu säilitamine:** vanade artefaktide mitte aegumine, kuni salvestuskulu ja aeglased otsingud sunnivad paanilist puhastust.

## Küpsusmudel

- **Tase 1, algatamine:** Ehitused on ad hoc skriptid, mida keegi ei oma, sageli käitatud arendajate masinatest. Väljund on mittedeterministlik, sõltuvused ujuvad ilma lukufailideta, artefakte ehitatakse keskkonna kaupa uuesti ja juurutatakse muutuva sildi järgi ning jagatud vahemälu, allkirjastamist ega komponentide loendit pole.
- **Tase 2, arendamine:** Mõned meeskonnad on viinud ehitused CI-sse sisestatud definitsioonist ja võtnud kasutusele lukufailid, kuid praktika on organisatsiooni üle ebajärjekindel. Artefaktid võivad maanduda hallatud hoidlas põhilise versioonimisega ning kohalik või lihtne kaugvahemälu kiirendab levinud ehitusi, kuid uuesti ehitused keskkonna kaupa ikka toimuvad ja päritolu on lünklik.
- **Tase 3, standardimine:** Reprodutseeritavad, suures osas hermeetilised ehitused on dokumenteeritud ja jõustatud organisatsiooni ulatuses kinnitatud tööriistaketi ja jagatud kaugvahemäluga, mille võtmed räsivad kõiki päris sisendeid. Artefaktid on muutumatud, sisuga adresseeritavad, semantiliselt versioonitud, ehitatud üks kord ja edutatud kõikjale, allkirjastatud ja tarnitud SBOM-iga. Vahemälu juurdepääs on kontrollitud ja säilitamispoliitikaid rakendatakse meeskondade üle järjepidevalt.
- **Tase 4, juhtimine:** Ehitusmaastikku mõõdetakse ja kontrollitakse lähtetasemete vastu. Ehitusaegu, vahemälutabamuse määrasid, arendaja tagasiside aega ja salvestuskulu jälgitakse selgesõnaliste sihtidega, regressioonid käivitavad tegevuse ning allkirja ja päritolu kontrolli jõustatakse juurutamise ajal, nii et ebaõnnestunud kontroll blokeerib väljalaske. Ehitusaegset tarneahela terviklikkust hinnatakse astmelise raamistiku, nagu SLSA, vastu ja numbrid juhivad, kuhu järgmisena investeerida.
- **Tase 5, orkestreerimine:** Ehituse, vahemälu, artefakti ja tarneahela praktikat täiustatakse pidevalt ja see on lõimitud üle organisatsiooni. Tööriistastik, säilitamine ja turbehoiak kohanduvad, kui õpite intsidentidest ja auditeist, kaugtäitmist ja vahemälu häälestatakse koodibaasi arenedes ning ehitusaegne terviklikkus on põimitud laiemasse turvalise arenduse elutsüklisse, mitte tagantjärele külge kruvitud.

## Arutelumõtted

1. Milline on teie praegune mediaan- ja halvima juhtumi kohalik ehitusaeg ja mida kaugvahemälu kummagi jaoks teeks?
2. Millised teie artefaktidest juurutatakse täna muutuva sildi järgi ja mida oleks vaja, et juurutada igaüks digesti järgi?
3. Kus õigustab teie ehitusgraaf raskemat tööriistastikku ja kus maksaks see tööriistastik rohkem, kui säästaks?
4. Kes saab kirjutada teie jagatud ehitusvahemällu ja mis takistab mürgitatud kandel tootmisse jõudmast?
5. Kas saate toota allkirjastatud SBOM-i viimase asja kohta, mille tarnisite, ja kui mitte, mis on väikseim samm selle suunas?
6. Milline on teie ehitusartefaktide säilitamispoliitika ja mida salvestus teile täna maksab versus see, mida see peaks?

## Põhijäreldused

- Ehitus on tarne esimene samm: rahastage selle kiirust ja õigsust tootmismuredena, sest kõik allavoolu pärib selle vead.
- Tehke ehitused reprodutseeritavaks ja, kus teostatav, hermeetiliseks, kinnitatud tööriistaketi ja lukufailidega, nii et artefakt, mida auditeerite, on tõestatavalt see, mida tarnite.
- Kasutage vahemälu ja ehitage inkrementaalselt, kohapeal ja kaugelt, kuid räsige iga päris sisend ja turvake vahemälu, sest jagatud vahemälu on jagatud usalduspiir.
- Ehitage iga artefakt üks kord, tehke see muutumatuks ja sisuga adresseeritavaks, versioonige seda tähenduslikult ja edutage täpselt seda artefakti üle keskkondade.
- Genereerige päritolu, allkirjad ja SBOM ehitamise ajal ning hoidke artefakte säilitamise ja juurdepääsukontrolliga, muutes tarneahela terviklikkuse ja auditivalmiduse tavatöö kõrvalsaaduseks.

## Viited ja lisalugemine

- Jez Humble ja David Farley, *Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation*
- Nicole Forsgren, Jez Humble ja Gene Kim, *Accelerate: The Science of Lean Software and DevOps*
- Titus Winters, Tom Manshreck ja Hyrum Wright (toim.), *Software Engineering at Google: Lessons Learned from Programming Over Time*
- Betsy Beyer, Chris Jones, Jennifer Petoff ja Niall Richard Murphy (toim.), *Site Reliability Engineering: How Google Runs Production Systems*
- Peter Smith, *Software Build Systems: Principles and Experience*
- The Open Source Security Foundation, *SLSA: Supply-chain Levels for Software Artifacts* (spetsifikatsioon)
- National Institute of Standards and Technology, *Secure Software Development Framework (SSDF), SP 800-218*
- Tom Preston-Werner, *Semantic Versioning Specification (SemVer)*
