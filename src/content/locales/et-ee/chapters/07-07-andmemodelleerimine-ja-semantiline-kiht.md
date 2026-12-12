# 7.7 Andmemodelleerimine ja semantiline kiht

## Ülevaade ja motivatsioon

[Andmemudel](https://en.wikipedia.org/wiki/Data_model) on otsus selle kohta, mida teie andmed tähendavad, tehtud enne, kui otsustate, kus andmed elavad. See nimetab asjad, millest teie ärile korda läheb, atribuudid, mis neid kirjeldavad, ja nendevahelised seosed. Salvestus, indeksid, failivormingud ja päringumootorid tulevad kõik hiljem. See järjekord loeb, sest teie andmete tähendus elab üle iga tehnoloogia, mida nende hoidmiseks kasutate. Laod asendatakse, tabelivormingud muutuvad ning päringumootorid tulevad ja lähevad, kuid „klient“, „tellimus“ ja „aktiivne kasutaja“ peavad tähendama kõigi nende üle sama asja, aastaid.

Väikese meeskonna jaoks on modelleerimine sageli kaudne. Üks insener hoiab kogu skeemi oma peas ja jagatud arusaam „tulust“ püsib, sest on vaid kolm inimest, kes saaksid mitte nõustuda. Suurte arendusorganisatsioonide, ettevõtete ja valitsusasutuste mastaabis see mitteametlikkus kokku kukub täpselt nii, nagu on kirjeldatud peatükis 7.1 (andmestrateegia ja valitsemine). Kümned meeskonnad ehitavad sadu tabeleid, igaühel oma idee sellest, mis on „seanss“ või millal kasutaja loetakse „aktiivseks“. Kaks armatuurlauda näitavad sama nädala kohta kahte erinevat numbrit ja juhtkonna koosolek muutub vaidluseks selle üle, kelle päring on õige, selle asemel et arutada, mida järgmiseks teha. Halb modelleerimine ei teata endast. See ilmub välja kuid hiljem ühitamistööna, ebaõnnestunud auditite ja otsustena, mis on tehtud arvude põhjal, mida keegi kaitsta ei saa.

See peatükk käsitleb selle töö tegemist tahtlikult. See katab kontseptuaalseid, loogilisi ja füüsilisi mudeleid; olem-seos modelleerimist; millal normaliseerida ja millal denormaliseerida; kuidas modelleerimine erineb tehingu- ja analüütiliste töökoormuste puhul; dimensionaalset modelleerimist faktide ja dimensioonidega; ning semantilist kihti, mis hoiab iga ärimõõdiku ühte valitsetud definitsiooni. Tulu ei ole elegants iseenesest. See on, et „aktiivne kasutaja“ ja „tulu“ tähendavad kõikjal ühte asja, nii et teie meeskonnad saavad numbreid usaldada ja liiguvad seetõttu kiiremini.

*Vt ka:* peatükk 3.4 (andmearhitektuur ja salvestus), peatükk 7.3 (analüütika ja ärianalüüs) ja peatükk 11.5 (võtmetulemuse näitajad).

## Põhiprintsiibid

- Otsustage, mida andmed tähendavad, enne kui otsustate, kus need elavad.
- Modelleerige kolmel tasemel: kontseptuaalne (äri), loogiline (struktuur), füüsiline (teostus).
- Normaliseerige õigsuse kaitsmiseks tehingusüsteemides; denormaliseerige tahtlikult analüütilise kiiruse jaoks.
- Sobitage mudel töökoormusega: tehingutel ja analüütikal on vastupidised vajadused.
- Igal ärimõõdikul on täpselt üks valitsetud definitsioon ja see elab semantilises kihis.
- Ühtlustatud dimensioonid lasevad sõltumatutel meeskondadel andmeid ohutult liita ja võrrelda.
- Terasus on disainiotsus, mille teete tahtlikult, mitte päringu juhuslik kõrvalsaadus.
- Mudelid on elavad varad: nimetage need hästi, dokumenteerige need ja hoidke need arendatavad.

## Soovitused

### Modelleerige kolmel tasemel, järjekorras

Töötage tähenduselt väljapoole. Alustage kontseptuaalsest mudelist: olemid, millest teie ärile korda läheb, ja kuidas need on seotud, kirjutatud lihtsas keeles, mida valdkonnaekspert saab kontrollida. „Klient teeb palju tellimusi; tellimus sisaldab palju tellimusridu; iga tellimusrida viitab ühele tootele.“ Ei mingeid võtmeid, tüüpe ega tabeleid veel. Seejärel ehitage loogiline mudel, mis lisab struktuuri: atribuudid, primaar- ja võõrvõtmed, arvukused ja piirangud, ikka sõltumatult mis tahes konkreetsest andmebaasist. [Olem-seos modelleerimine](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model) on siin standardne notatsioon ja olem-seos diagramm on artefakt, mida vaatate üle nii inseneride kui ka äri huvirühmadega. Alles siis looge füüsiline mudel: tegelikud tabelid, veerud, andmetüübid, indeksid, partitsioonid ja salvestuse paigutus teie valitud mootorile. Füüsilisele disainile hüppamine on kõige tavalisem modelleerimisviga, sest see küpsetab tänase tehnoloogiavaliku otsustesse, mis peaksid seda üle elama.

### Normaliseerige tehingusüsteemid, denormaliseerige analüütilised tahtlikult

Tehinguid salvestavate süsteemide jaoks eelistage [andmebaasi normaliseerimist](https://en.wikipedia.org/wiki/Database_normalization). Normaalvormid eemaldavad liiasuse, nii et iga fakt salvestatakse üks kord, mis hoiab ära uuendusanomaaliad ja hoiab kirjutused õigena, kui paljud kasutajad andmeid samaaegselt muudavad. See on õige vaikeväärtus [veebipõhise tehingutöötluse](https://en.wikipedia.org/wiki/Online_transaction_processing) (OLTP) jaoks, kus õigsus samaaegsete kirjutuste all loeb rohkem kui ühegi üksiku analüütilise päringu kiirus. Analüütilistel süsteemidel on vastupidised prioriteedid. Need on lugemisrasked, skaneerivad ja koondavad tohutuid vahemikke ning kümnete normaliseeritud tabelite liitmine päringu ajal on aeglane ja raske arutleda. Seal denormaliseerite tahtlikult, kokku koondades seotud atribuute, nii et päringud on lihtsamad ja kiiremad. Distsipliin on denormaliseerida tahtlikult, dokumenteeritud põhjusega, mitte lasta liiasusel kogemata sisse hiilida. Peatükk 3.4 (andmearhitektuur ja salvestus) käsitleb mootoreid, mis teevad iga mustri toimivaks.

### Kasutage analüütika jaoks dimensionaalset modelleerimist

Analüütiliste töökoormuste jaoks võtke kasutusele [dimensionaalne modelleerimine](https://en.wikipedia.org/wiki/Dimensional_modeling), Ralph Kimballi populariseeritud lähenemine. Te jagate maailma faktideks ja dimensioonideks. Faktitabel hoiab äriprotsessi mõõtmisi: müügi summa, kõne kestus, tarnitud kogus. Dimensioonitabelid hoiavad kirjeldavat konteksti, mille järgi filtreerite ja rühmitate: klient, toode, kauplus, kuupäev. Korraldage üks faktitabel oma dimensioonidega ümbritsetuna ja teil on [tähtskeem](https://en.wikipedia.org/wiki/Star_schema), mida analüütikud on lihtne mõista ja mootoritel kiire päringuid teha. Normaliseerige need dimensioonid alamtabeliteks ja saate lumehelbeskeemi, mis säästab veidi salvestust rohkemate liitmiste ja suurema keerukuse hinnaga; eelistage tähte, kui teil pole konkreetset põhjust. Väga suurte, kõrgelt reguleeritud keskkondade jaoks, kus auditeeritavus ja allika jälgimine domineerivad, modelleerib andmevõlvi lähenemine keskusi, linke ja satelliite, et haarata ajalugu ja päritolu agressiivselt, rohkemate tabelite ja järsema õppimiskõvera hinnaga. Enamik meeskondi peaks alustama Kimballi stiilis tähtedest ja haarama andmevõlvi järele ainult siis, kui auditinõuded seda õigustavad.

### Fikseerige terasus ja käsitlege muutuvaid dimensioone selgesõnaliselt

Enne kui lisate faktitabelisse ühegi veeru, märkige selle terasus: mida täpselt üks rida esindab. „Üks rida tellimuserea kohta.“ „Üks rida kasutaja kohta päevas.“ Terasus on õige mudeli alus, sest iga mõõt ja iga dimensioon kas sobib sellesse terasusse või ei kuulu tabelisse. Terasuste segamine on see, kuidas saate topelt loetud tulu. Seejärel otsustage, kuidas dimensioonid aja jooksul muutuvad. Klient kolib uude linna; kas kirjutate vana väärtuse üle, hoiate täielikku ajalugu või jälgite ainult praegust ja eelmist väärtust? Need on standardsed [aeglaselt muutuva dimensiooni](https://en.wikipedia.org/wiki/Slowly_changing_dimension) mustrid ja vale valimine tähendab, et teie ajaloolised aruanded kirjutavad vaikselt mineviku ümber. Otsustage terasus ja muutusestrateegia ette, kirjutage need mudeli dokumentatsiooni ja hoidke joont ülevaatuses.

### Ehitage üks semantiline kiht iga mõõdiku ainsa definitsioonina

See on soovitus, mis tasub kogu peatüki ära. [Semantiline kiht](https://en.wikipedia.org/wiki/Semantic_layer) asub teie füüsiliste tabelite ja iga neid tarbiva tööriista vahel ning hoiab iga ärimõõdiku ühte valitsetud definitsiooni. „Aktiivne kasutaja“ on määratletud üks kord, koodina, oma täpse loogikaga: millised sündmused loevad, millise akna jooksul, välja arvatud millised sisekontod. „Tulu“ on määratletud üks kord, sealhulgas kuidas käsitletakse tagasimakseid, allahindlusi ja valuutakonversiooni. Iga armatuurlaud, märkmik, aruanne ja pöördETL-töö loeb seda definitsiooni, mitte ei teosta seda uuesti eritellimuspäringus. Kui definitsioon muutub, muutub see ühes kohas ja iga tarbija uuendub koos. See on mehhanism, mis teeb valitsetud mõõdikudefinitsioonid päriseks, mitte sooviks, ja see on otsene teostus sellest, mida peatükk 11.5 (võtmetulemuse näitajad) küsib. Käsitlege mõõdikudefinitsioone versioonitud koodina omanike, ülevaatuse ja testidega, täpselt nagu peatükk 7.1 palub teil käsitleda andmeid tootena.

### Kehtestage konventsioonid, nimetamine ja dokumentatsioon

Järjepidevus on funktsioon. Võtke kasutusele nimekonventsioonid ja jõustage need: konventsioon tabelinimede jaoks, konventsioon võtmete jaoks, standard kuupäevaveergude jaoks, reegel, kuidas märgite fakti versus dimensiooni. Otsustage üks kord, kas kasutate ainsuses või mitmuses olemi nimesid, ja ärge iial segage. Dokumenteerige iga mudel kohas, kust seda kasutavad inimesed otsivad: iga tabeli tähendus, iga fakti terasus, iga mõõdiku definitsioon ja igaühe omanik. Hea nimetamine ja dokumentatsioon on see, mis laseb uuel analüütikul ise teenindada, mitte meeskonda segada, ning see laseb audiitoril jälgida arvu juhatuse slaididelt allikani ilma juhendatud ekskursioonita.

### Hoidke mudelid arendatavad

Teie mudel muutub, seega kavandage muutuseks. Lisage veerge, mitte ärge muutke olemasolevate otstarvet. Kasutage asendusvõtmeid, et allikasüsteemi loomuliku võtme muutus ei lainetaks läbi teie lao. Versioonige mõõdikudefinitsioone ja aegunuks kuulutage need etteteatamisega, mitte muutke neid vaikselt töötavate armatuurlaudade all. Hoidke teisendused versioonihalduses, testituna ja üle vaadatuna, nii et muudatus selles, mida „aktiivne kasutaja“ tähendab, on tõmbetaotlus erinevuse ja kinnitajaga, mitte vaikne redigeerimine BI-tööriistas. Mudel, mida te ei saa ohutult arendada, muutub mudeliks, mille ümber inimesed marsruuti võtavad, ja varjudefinitsioonid on see, kuidas ainus tõeallikas sureb.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused | Parim sobivus |
|---|---|---|---|
| Normaliseeritud (3NF) | Õiged kirjutused, liiasust pole, paindlik | Aeglased analüütilised liitmised, keerulised päringud | OLTP ja operatiivsüsteemid |
| Tähtskeem (Kimball) | Kiire, intuitiivne, analüütikule sõbralik | Mõningane liiasus, ETL hooldada | Enamik analüütikat ja BI-d |
| Lumehelbeskeem | Vähem salvestust, puhtamad dimensioonid | Rohkem liitmisi, rohkem keerukust | Suured, tihedalt valitsetud dimensioonid |
| Andmevõlv | Täielik ajalugu, auditeeritav, agiilsed laadimised | Palju tabeleid, järsk õppimiskõver | Kõrgelt reguleeritud, auditirasked |
| Semantiline kiht mudelite peal | Üks definitsioon kõikjal, tööriistaagnostiline | Ehitus ette, vajab omandit | Mitme meeskonna, mitme tööriistaga organisatsioonid |

Keskne pinge on ühe päringu kiirus versus õigsus ja paindlikkus kogu maastiku üle. Normaliseerimine kaitseb õigsust ja maksab selle eest päringu keerukusega; dimensionaalsed mudelid ostavad päringu kiirust ja selgust ning maksavad selle eest ETL-i ja mõningase hallatud liiasusega. Universaalset võitjat pole, mistõttu sobitate mudeli töökoormusega, mitte ei vali lemmikut. Semantiline kiht lahendab teise pinge, paljude meeskondade ja paljude tööriistade vahel, tehes mõõdiku definitsiooni sõltumatuks neist ühestki. Viga on käsitleda neid ideoloogiliste leeridena. Terve organisatsioon käitab normaliseeritud OLTP-süsteeme, nendest toidetud dimensionaalseid analüütilisi mudeleid ja ühte semantilist kihti nende peal, igaüks teeb tööd, milles on hea.

## Küsimused meeskonnaga arutamiseks

1. **Kui kaks armatuurlauda näitavad sama mõõdiku kohta erinevaid numbreid, kelle definitsioon võidab ja kus see definitsioon füüsiliselt elab?** See küsimus paljastab, kas teil on tegelikult üks tõeallikas või lihtsalt usute, et teil on. Enamikus suurtes meeskondades on aus vastus, et „aktiivne kasutaja“ on määratletud ümber tosinas erinevas päringus ja võitja on see, kes koosolekul kõige valjemini vaidleb. Tooge päris tõendeid: valige üks mõõdik, leidke iga koht, kus seda arvutatakse, ja võrrelge loogikat rida realt. Leiate peaaegu kindlasti vaikseid lahkarvamusi akende, välistuste ja äärejuhtumite osas. Vastus peaks juhtima otsust ehitada semantiline kiht, kus iga mõõdik on määratletud üks kord, ülevaadatud koodina, nii et küsimus lakkab olemast inimeste kohta ja hakkab olema versioonitud artefakti kohta. Kuni selle definitsiooni jaoks pole ühte füüsilist kodu, on iga ühitamine ajutine.

2. **Mis on teie kõige olulisema faktitabeli terasus ja kas kõik ruumis oskavad seda samamoodi öelda?** Terasus on vaikne alus, millele enamik modelleerimisvigu jälgitavad. Kui pool meeskonda ütleb „üks rida tellimuse kohta“ ja teine pool „üks rida tellimuserea kohta“, on teil topelt lugemise viga, mis ootab tulenäitaja aruandes ilmumist. Tooge tegelik tabel ja paluge igaühel kirjeldada ühte rida ühe lausega. Lahkarvamus siin ei ole kommunikatsiooniprobleem, mida silendada; see on disainidefekt, mida parandada enne, kui sellele rohkem mõõte hunnikusse tuleb. Vastus tuleks kirjutada mudeli dokumentatsiooni ja jõustada ülevaatuses, sest kui analüütikud on päringud ehitanud ebaselgele terasusele, levib ebaselgus kiiremini, kui te seda parandada jõuate.

3. **Kuidas see mudel muutust neelab ja mis juhtub eelmise aasta aruannetega, kui definitsioon nihkub?** Iga mudel seisab silmitsi muutuvate allikasüsteemide, muutuvate äriereeglite ja muutuvate mõõdikudefinitsioonidega, seega on päris küsimus, kas muutus on kontrollitud tõmbetaotlus või vaikne redigeerimine, mis kirjutab ajaloo ümber. Tooge hiljutine näide: mõõdik, mille definitsioon muutus, või allikavõti, mis ümber nimetati, ja jälgige, mis juhtus olemasolevate armatuurlaudadega. Kui aeglaselt muutuvat dimensiooni käsitleti üle kirjutades, võisid teie ajaloolised aruanded vaikselt oma mineviku väärtusi muuta, mis on tõsine probleem igaühele, kes teeb trendianalüüsi või reguleeritud aruandlust. Vastus peaks suunama teid asendusvõtmete, versioonitud mõõdikudefinitsioonide, selgesõnaliste muutusestrateegiate ja teisenduste suunas, mida hoitakse versioonihalduses ülevaatusega. Mudel, mida keegi ohutult muuta ei saa, muutub mudeliks, mille inimesed hülgavad.

4. **Millised dimensioonid peavad tähendama sama asja iga meeskonna üle ja kes vastutab nende igaühe omamise eest?** Ühtlustatud dimensioonid on see, mis laseb turundusel, rahandusel ja operatsioonidel oma andmeid liita ja saada võrreldavaid vastuseid, kuid ainult siis, kui „klient“, „toode“, „piirkond“ ja „kuupäev“ kannavad ühte kokkulepitud definitsiooni, mitte privaatset koopiat meeskonna kohta. Konkureeriv tõmme on autonoomia: iga meeskond tahab oma maailma modelleerida oma tempos ja jagatud dimensiooni sundimine aeglustab neid lühiajaliselt, makstes end ära üle maastiku. Tooge kaks või kolm dimensiooni, mis ilmuvad kõige rohkem meeskondadevahelistes aruannetes, loetlege iga ühe iga täna eksisteeriv versioon ja vaadake, kui kaugele nende võtmed ja atribuudid tegelikult lahknevad. Nimetage iga ühtlustatud dimensiooni omanik, sest omanikuta jagatud dimensioon triivib kvartaliga tagasi privaatseteks koopiateks. Ettevõtte ja valitsuse keskkondades, kus ühe osakonna arvu võrreldakse avalikult teisega, on ühtlustamata dimensioon vahe aus võrdluse ja juhusliku valesti vahel, seega otsustage vara, millised dimensioonid on tsentraalselt valitsetud ja millised jäävad kohalikuks.

5. **Kus asub piir teie normaliseeritud tehingusüsteemide ja denormaliseeritud analüütiliste mudelite vahel ja kas iga denormaliseerimine on tahtlik otsus?** Mudeli töökoormusega sobitamine on põhidistsipliin, ometi on piir just seal, kus see hägustub: analüütik denormaliseerib lao tabeli kiiruse jaoks, insener normaliseerib aruandlustabeli harjumusest ja keegi ei kirjutanud üles, kummalegi poolele iga valik kuulub. Pinge on ühe päringu kiirus versus õigsus ja paindlikkus kõige üle ning mõistlikud inimesed jõuavad erinevatele järeldustele sõltuvalt sellest, kas nad omavad kirjutusi või lugemisi. Tooge oma kõige aeglasem analüütiline päring ja kõige kiskuvam tehingutabel ning küsige iga liiasveeru kohta, kas selle liiasus valiti dokumenteeritud põhjusega või hiilis sisse kogemata. Eesmärk on kirjalik reegel selle kohta, millal denormaliseerimine on lubatud ja kes selle kinnitab, mitte puhtuse võistlus. Suurte või reguleeritud organisatsioonide jaoks otsustab see piir ka seda, kus isikuandmeid dubleeritakse, nii et dokumenteerimata denormaliseerimine on nii jõudlusküsimus kui ka andmevalitsemise kokkupuude, mida keegi lõpuks audiitorile selgitama peab.

6. **Kas peaksite semantilise kihi ehitama või ostma ja kes vastutab iga mõõdikudefinitsiooni ajakohasena hoidmise eest, kui see on olemas?** Semantiline kiht annab ühe tõeallika ainult siis, kui seda omatakse ja hooldatakse, seega loeb tööriista valik vähem kui vastus sellele, kes vaatab üle muudatuse selles, mida „tulu“ tähendab, ja kes vastutab, kui definitsioon aegub. Konkureerivad kaalutlused on päris: ehitamine annab teile kontrolli ja sobib teie virnaga, kuid lisab inseneeriakoormuse, samal ajal kui mõõdikutööriista ostmine on kiirem, kuid riskib lukustumisega ja definitsioonikeelega, mida te täielikult ei kontrolli. Tooge oma käputäis kõrgeima panusega mõõdikuid, tööriistad, mis neid täna tarbivad, ja aus lugemine, kas keegi omab neid definitsioone praegu või need lihtsalt eksisteerivad. Otsustage ette, kas definitsioonid elavad versioonitud koodina nimetatud omanike ja testidega, sest semantiline kiht, mida keegi ei hooldä, mädaneb samadeks hajutatud definitsioonideks, mida see pidi asendama. Ettevõtte ja valitsuse aruandluses, kus avalikul armatuurlaual olev mõõdik peab olema jälgitav dokumenteeritud ülevaadatud definitsioonini, on see omand ja võime tõestada arvu päritolu see, mis muudab semantilise kihi mugavusest auditeeritavaks kontrolliks.

## Sektori vaade

**Idufirma.** Modelleerimine võib oodata, kuid definitsioonid mitte. Kahe inseneri ja ilma stardirajata lao ehitamiseks pange üks väike semantiline kiht oma teisendustööriista ja määratlege kaks või kolm mõõdikut, mida teie juhatus tegelikult jälgib, „aktiivne kasutaja“ ja „tulu“, üks kord testitud koodina. Jätke andmevõlv ja keerukad dimensionaalsed skeemid vahele; õhuke täht ja käputäis valitsetud definitsioone ostavad teile järjepidevad numbrid tarnet aeglustamata. Tulu on, et juhatuse ettevalmistus lakkab olemast vaidlus selle üle, kelle päring on õige.

**Väikeettevõte.** Teil pole andmemodelleerijat ega eelarvet mõõdikuplatvormi jaoks, seega toetuge definitsioonidele, mis on ehitatud tööriistadesse, mida juba käitate, ja kirjutage mõned, mis loevad, ühte jagatud dokumenti, mida kõik loevad. Eelistage oma olemasolevasse tarkvarasse põimitud analüütika ostmist lao püstitamisele, mida te mehitada ei saa. Kus modelleerite, hoidke see lihtsana ja nimetage asju järjepidevalt, sest inimene, kes seda järgmisel aastal hooldab, võib olla see, kes ei mäleta, miks „klient“ tähendas kahte asja. Järjepidevus on odavam kui ühitamine.

**Suurettevõte.** Probleem on paljud meeskonnad ja paljud tööriistad, mis triivivad privaatseteks definitsioonideks, seega investeerige ühtlustatud dimensioonidesse, ühte valitsetud semantilisse kihti ja mõõdikudefinitsioonidesse, mida hoitakse versioonitud koodina omanike ja ülevaatusega. Standardiseerige nimetamine, terasuse deklaratsioonid ja aeglaselt muutuva dimensiooni strateegiad üle maastiku, nii et arv ühes tööriistas ühtib sama arvuga teises. Käsitlege semantilist kihti tootena teekaardi ja omava meeskonnaga ning mõõtke, kui palju ühitamisaega see eemaldab. Tulu on usaldatud numbrid üle ärilise ja auditid, mis jälgivad puhtalt juhatuse slaididelt allikani.

**Riigisektor.** Läbipaistvus ja asutustevaheline võrreldavus kujundavad tööd: kanoonilised viiteandmed geograafia ja demograafia jaoks, valitsetud põhinäitajate definitsioonid ning avaldatud metoodika versioonitud väljalasetega, nii et avalikkus saab jälgida iga arvu dokumenteeritud definitsioonini. Hankereeglid võivad nõuda, et teie mudelid ja definitsioonid jääksid teisaldatavaks ja tarnijaneutraalseks, seega vältige ühte patenteeritud tööriista lukustatud semantilist kihti. Hoidke üksikud asutused vabad oma operatiivandmeid modelleerima, samal ajal ühtlustades jagatud dimensioonidega kõike, mida raporteeritakse riiklikult. Avaldatud näitaja, mida ei saa jälgida versioonitud definitsioonini, on vastutuse ebaõnnestumine sama palju kui andmete oma.

## Näited

**Idufirma.** A-seeria ettevõttel oli kolm „aktiivse kasutaja“ definitsiooni, mis elasid kolmes kohas: tooteanalüütika tööriistas, rahanduse arvutustabelis ja investoriesitluses. Numbrid ei ühtinud iial ja iga juhatuse ettevalmistus muutus kiirustamiseks. Kaks inseneri võtsid oma teisendustööriistas kasutusele väikese semantilise kihi, määratledes „aktiivse kasutaja“ ja „igakuise korduva tulu“ üks kord testitud koodina, täpsete akende ja välistustega üles kirjutatult. Iga armatuurlaud loeb nüüd neid definitsioone. Juhatuse ettevalmistuse vaidlus kadus ja uue analüütiku sisseelamine läks nädalast hõimuteadmistest ühe dokumenteeritud mudeli lugemiseni. See ühendub otse distsipliiniga, mida kirjeldab peatükk 7.4 (tooteanalüütika ja eksperimenteerimine), kus „aktiivse“ stabiilne definitsioon teeb eksperimendi tulemused võrreldavaks.

**Suurettevõte.** Ülemaailmne jaemüüja käitas viit ärianalüüsi tööriista üle turunduse, rahanduse, tarneahela, kaubanduse ja kaupluste ning igaüks oli „brutomarginaali“ veidi erinevalt uuesti leiutanud. Nad ehitasid ühe semantilise kihi Kimballi stiilis lao peale ühtlustatud dimensioonidega, nii et „toode“, „kauplus“ ja „kuupäev“ tähendasid sama asja iga faktitabeli ja iga tööriista üle. Iga mõõdik määratleti üks kord ja seda tarbiti kõikjal. Ühitamiskoosolekud, mis sõid kvartalis päevi, kadusid enamjaolt, ja kui rahandus muutis seda, kuidas tagastused marginaali mõjutavad, levis muudatus kõigisse viide tööriista korraga. Ühtlustatud dimensioonid olid see, mis lasi sõltumatutel meeskondadel oma andmeid enesekindlalt, mitte kahtlustusega liita.

**Riigisektor.** Riik vajas võrreldavat aruandlust tervishoiu-, töö- ja haridusasutuste üle, kellest igaüks oli ajalooliselt määratlenud „leibkonna“, „piirkonna“ ja „tööhõive“ omal viisil. Asutustevaheline organ kehtestas jagatud viiteandmed ja standardsed definitsioonid: kanoonilised dimensioonitabelid geograafia ja demograafia jaoks ning valitsetud põhinäitajate definitsioonid, avaldatud metoodika ja versioonitud väljalasetega. Üksikud asutused modelleerivad oma operatiivandmeid, kuid ühtlustuvad jagatud dimensioonide ja definitsioonidega kõige osas, mida raporteeritakse riiklikult. Tulemus on, et ühe asutuse arvu saab teisega ausalt võrrelda ja avalikkus saab jälgida iga avaldatud näitaja dokumenteeritud definitsioonini, toetades peatükis 7.1 käsitletud läbipaistvuskohustusi.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Hea modelleerimise ja semantilise kihi tulu on enamasti tagasi saadud aeg ja ärahoitud viga. Paljudes organisatsioonides veedavad analüütikud suurema osa ajast andmeid leides, vastuolulisi numbreid ühitades ja definitsioone uuesti ehitades, mida teised on juba kirjutanud. Iga mõõdiku ühe valitsetud definitsiooni muudab selle korduva töö ühekordseks investeeringuks. See eemaldab ka terve kategooria kalleid rikkeid: vale number juhatuse slaidil, valesti raporteeritud arv, mis käivitab auditileiu, kvartali pikkune ühitamisprojekt, mis eksisteerib ainult sellepärast, et kaks meeskonda määratlesid „tulu“ erinevalt. Kui definitsioon elab ühes ülevaadatud kohas, lakkavad need rikked suuresti toimumast.

Kulu on päris ja väärt nimetamist. Investeerite ette kontseptuaalsesse ja loogilisse modelleerimisse, semantilise kihi ehitamisse ja täitmisse ning jätkuvasse omandisse, mis hoiab definitsioonid ajakohasena. Omamise kogukulu (TCO) hõlmab tööriistu, modelleerimise ja analüütikainseneeria aega ning valitsemist, mis hoiab mudelit triivimast. Kaaluge seda mittetegemise kulu vastu, mis on suurem, kuid peidetud: see ilmneb dubleeritud torustikena, analüütikutena inimühitamismootoritena ning juhtidena, kes teevad enesekindlaid otsuseid arvude põhjal, mida keegi kaitsta ei saa. Esitage juhtkonnale juhtum nende terminites. Iga mõõdiku üks usaldatud definitsioon on see, mis laseb neil võrrelda üle äri, usaldada armatuurlaudu ja vastata reguleerijatele ilma tuleharjutuseta. Alustage sealt, kus ühitamisvalu on halvim, määratlege need vähesed mõõdikud üks kord ja laske tagasi saadud ajal ülejäänu rahastada.

## Antimustrid ja lõksud

- Otse füüsilistele tabelitele hüppamine, küpsetades tänase tehnoloogia otsustesse, mis peaksid seda üle elama.
- Sama mõõdiku sõltumatu määratlemine igas armatuurlauas, nii et ükski kaks numbrit ei ühti.
- Terasuse jätmine määratlemata, seejärel topelt loetud mõõtude avastamine tulenäitaja aruandes.
- Analüütiliste tabelite denormaliseerimine kogemata dokumenteeritud otsuse asemel.
- Analüütilise lao normaliseerimine, kuni iga päring on kaheteistkümne tabeli liitmine, millest keegi aru ei saa.
- Aeglaselt muutuvate dimensioonide käsitlemine ülekirjutamisega, nii et ajaloolised aruanded kirjutavad vaikselt mineviku ümber.
- Loomulike võtmete kasutamine kõikjal, nii et allikasüsteemi võtme muutus lainetab läbi kogu lao.
- Semantilise kihi ehitamine omanikuta, nii et definitsioonid triivivad ja usaldus kahaneb.
- Mudeli käsitlemine valmis olevana käivitamisel, mitte elava varana, mis peab jääma arendatavaks.

## Küpsusmudel

- **Tase 1, algatamine:** Modelleerimine on kaudne ja reaktiivne. Tabelid kavandab füüsiline-ees see, kes neid vajab. Mõõdikud määratletakse igas aruandes ümber ja numbrid on rutiinselt vastuolus. Terasus on dokumenteerimata ja keegi ei oma definitsioone.
- **Tase 2, arendamine:** Mõned analüütilised tabelid järgivad dimensionaalset mustrit ja käputäiel võtmemõõdikutel on kirjalikud definitsioonid, kuid need elavad vikis ega ole jõustatud. Nimekonventsioonid eksisteerivad paberil. Praktika varieerub meeskonniti ja ühitamine on ikka sage ning käsitsi.
- **Tase 3, standardimine:** Kontseptuaalsed, loogilised ja füüsilised mudelid on eristatud ja üle vaadatud. Semantiline kiht määratleb põhimõõdikud üks kord, versioonitud koodina omanikega. Ühtlustatud dimensioonid lasevad meeskondadel ohutult liita. Terasus ja aeglaselt muutuva dimensiooni strateegiad on dokumenteeritud ja jõustatud ülevaatuses üle organisatsiooni.
- **Tase 4, juhtimine:** Mudelimaastikku mõõdetakse lähtetasemete vastu. Jälgite mõõdikudefinitsioonide katvust (semantilise kihi poolt teenindatud raporteeritud mõõdikute osa), ikka kasutuses olevate dubleeritud või varjudefinitsioonide arvu, kvartalis ühitamisele kulunud tunde ning ülevaatuses versus tootmises tabatud terasuse ja päritolu defektide määra. Definitsioonimuudatused liiguvad läbi ülevaadatud tõmbetaotluste testidega ning värskust, testide läbimise määrasid ja triivi jälgitakse armatuurlaudadel. Kui mõõdik lahkneb või dimensioon lakkab ühtlustumast, toob mõõtmine selle esile enne, kui seda teeb juhatuse koosolek.
- **Tase 5, orkestreerimine:** Igal olulisel mõõdikul on üks valitsetud definitsioon, mida tarbivad kõik tööriistad ja meeskonnad, ning semantiline kiht on lõimitud analüütika, eksperimenteerimise ja reguleeritud aruandlusega. Mudelid on kavandi poolest arendatavad ja pidevalt täiustatud; definitsioone usaldatakse organisatsiooni ulatuses; ühitamistöö on suures osas kadunud. Organisatsioon rutiinselt pensionistab, skoopib uuesti ja ühtlustab uusi dimensioone, kui äri muutub, tasakaalustades mudelimaastikku ümber kohanduva varana.

## Arutelumõtted

1. Valige oma kolm kõige olulisemat mõõdikut. Mitu erinevat definitsiooni igal neist täna teie tööriistades eksisteerib ja mis oleks vaja nende üheks ahendamiseks?
2. Kus on määratlemata terasus põhjustanud päris aruandlusvea ja kui kaua läks märkamiseni?
3. Milliseid teie dimensioone tuleks esmalt meeskondade üle ühtlustada ja kes neid omab?
4. Kas teie mõõdikudefinitsioonid on versioonihalduses ülevaatusega või vaikselt muudetavad BI-tööriistas?
5. Millal kirjutas aeglaselt muutuv dimensioon teie ajaloo viimati ümber, et keegi seda ei märganud, ja kuidas te selle järgmisel korral tabaksite?
6. Kui asendaksite oma lao mootori homme, kui palju teie mudeli tähendusest kolimise üle elaks?

## Põhijäreldused

- Andmemodelleerimine on otsustamine, mida andmed tähendavad, ja see tähendus elab üle iga salvestustehnoloogia, mille valite.
- Modelleerige kolmel tasemel järjekorras: kontseptuaalne, seejärel loogiline, seejärel füüsiline.
- Normaliseerige tehingusüsteemid õigsuse jaoks; denormaliseerige analüütilised tahtlikult kiiruse jaoks.
- Kasutage analüütika jaoks dimensionaalset modelleerimist faktide, dimensioonide ja märgitud terasusega.
- Ehitage üks semantiline kiht, et igal ärimõõdikul oleks kõikjal üks valitsetud definitsioon.
- Ühtlustatud dimensioonid lasevad sõltumatutel meeskondadel oma andmeid enesekindlalt liita ja võrrelda.
- Nimetage hästi, dokumenteerige, kasutage asendusvõtmeid ja versioonige definitsioone, et mudel jääks arendatavaks.

## Viited ja lisalugemine

- Ralph Kimball ja Margy Ross, *The Data Warehouse Toolkit: The Definitive Guide to Dimensional Modelling*.
- Bill Inmon, *Building the Data Warehouse*.
- Dan Linstedt ja Michael Olschimke, *Building a Scalable Data Warehouse with Data Vault 2.0*.
- Peter Chen, "The Entity-Relationship Model: Toward a Unified View of Data," ACM Transactions on Database Systems.
- E. F. Codd, "A Relational Model of Data for Large Shared Data Banks," Communications of the ACM.
- C. J. Date, *An Introduction to Database Systems*.
- Lars Rönnbäck ja kolleegid, kirjutised ankurmodelleerimisest.
- DAMA International, *DAMA-DMBOK: Data Management Body of Knowledge*.
