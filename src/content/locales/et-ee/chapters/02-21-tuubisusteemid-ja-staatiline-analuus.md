# 2.21 Tüübisüsteemid ja staatiline analüüs

## Ülevaade ja motivatsioon

Enamik defekte tabatakse hilja, käitusajal, testi, kasutaja või intsidendi poolt. Terve nende klass ei pea kunagi nii kaugele jõudma. [Tüübisüsteem](https://en.wikipedia.org/wiki/Type_system) ja hea [staatilise programmianalüüsi](https://en.wikipedia.org/wiki/Static_program_analysis) tööriist loevad koodi enne selle käitamist ja tõestavad, et teatud vead ei saa juhtuda: string seal, kus nõutakse arvu, nulli lahtiviitamine, muutuja lugemine enne kirjutamist, käsitlemata juhtum. See peatükk räägib korrektsuse nihutamisest vasakule, rea kirjutamise hetkele lähemale, kus parandus maksab sekundeid, mitte lehekülge intsidendi ülevaates.

Staatiline analüüs on iga tehnika, mis uurib lähte- või kompileeritud koodi seda täitmata. Tüübikontroll on kõige levinum vorm, kuid perekonda kuuluvad ka lintrid (tööriistad, mis märgistavad stiili- ja korrektsusmustreid), andmevoo analüsaatorid ja kaugemas otsas formaalne verifitseerimine. Ühine lubadus on garantiiklass, mille saate igal ehitusel tasuta, igavesti, ilma kirjutatava testi ja meeles peetava ülevaatajata. See lubadus on põhjus, miks see distsipliin istub kodeerimisstandardite (peatükk 2.1), tarkvara kavandamise põhimõtete (peatükk 2.2) ja testimisstrateegia (peatükk 2.4) kõrval: see on veel üks automaatne viis teha suur koodibaas turvaliselt muudetavaks.

Suurtele meeskondadele väärtus liitub. Kui sajad insenerid puutuvad ühist süsteemi, on tüübisignatuur leping, mida kompilaator jõustab igaühele neist, ja torustikus olev kontrollija on ülevaataja, kes ei väsi ega eelista kedagi. Suurettevõtte keskkonnas lõikab see sisseelamise ja lõimimise kulu, sest tüübid dokumenteerivad kavatsuse ja analüsaatorid tabavad uustulnukate vead. Riiklikes ja muudes suure panusega süsteemides, kus vale vastus võib keelata toetuse või paljastada andmed, on masinkontrollitud garantiid tõendid: need näitavad audiitorile, et terved rikkekategooriad on konstruktsiooni poolest võimatud, mitte lihtsalt testimata. See seostub otse tarkvara kvaliteedi (peatükk 2.11) ja rakenduste turbega (peatükk 4.2).

## Põhiprintsiibid

- Nihutage korrektsus vasakule: tabage rike kirjutamise ajal, mitte tootmises.
- Eelistage masina kontrollitavaid garantiisid inimeste meeles peetavatele kokkulepetele.
- Kodeerige kavatsus tüüpidesse, nii et lubamatuid olekuid ei saaks üldse esitada.
- Võtke tüübid dünaamilises koodis kasutusele järk-järgult; kõike või mitte midagi pole vaja.
- Käsitlege hoiatusi vigadena ja keerake lähtetaset ainult paranemise suunas.
- Käitage samu analüsaatoreid redaktoris ja torustikus samade reeglitega.
- Hallake valepositiivseid distsiplineeritud, põhjendatud ja ülevaadatava vaigistamisega.

## Soovitused

### Valige staatiline või dünaamiline tüüpimine avatud silmadega

Staatiliselt tüübitud keeles kontrollitakse tüüpe enne programmi käitamist; [dünaamiliselt tüübitud](https://en.wikipedia.org/wiki/Dynamic_programming_language) keeles kontrollitakse neid käitamise ajal, kui üldse. Kumbki pole universaalselt õige ja aus raamistus on garantiide vahetamine paindlikkuse vastu. Staatiline tüüpimine ostab masinkontrollitud lepingud, usaldatava refaktoreerimise ja tööriistad (automaatlõpetamine, turvaline ümbernimetamine, definitsiooni juurde hüppamine), mis teavad, mis asjad on. Dünaamiline tüüpimine ostab kiire prototüüpimise, napisõnalise koodi ja vähese tseremoonia, mis sobib skriptidele ja uurivale tööle. Mida suurem, pikaealisem ja suurema panusega süsteem, seda rohkem tasub staatiline pool, sest kogu koodibaasi refaktoreerimise ja käitusaja tüübivea kulu kasvavad mõlemad mahuga.

Olge täpne teise, ristuva telje osas: tugev versus nõrk tüüpimine. Tugevalt tüübitud keel keeldub vaikselt sobimatuid tüüpe teisendamast (arvu liitmine stringile tõstab vea); nõrgalt tüübitud teisendab vaikselt, tekitades üllatusi nagu `"3" + 4`, mis annab midagi, mida te ei kavatsenud. Keel võib olla staatiline ja nõrk või dünaamiline ja tugev. Keelt hinnates küsige mõlemad küsimused eraldi, sest „tugev“ on sageli see, mida inimesed tegelikult mõtlevad, kui ütlevad „tüübitud“.

### Toetuge tüübituletusele, et tüübid püsiksid odavad

Levinud vastuväide staatilisele tüüpimisele on müra, mis tuleb igale reale tüübi kirjutamisest. [Tüübituletus](https://en.wikipedia.org/wiki/Type_inference) eemaldab enamiku sellest kulust: kompilaator tuletab tüübid kontekstist, nii et annoteerite piirid (funktsioonisignatuurid, avalikud liidesed) ja lasete sisemuse tuletada. Tänapäevased keeled tuletavad agressiivselt, andes staatilise kontrolli turvalisuse suure osa dünaamilise koodi lühidusega. Võtke kasutusele majareegel, mis annoteerib osad, millele lugeja lepinguna toetub, eksporditud funktsioonid ja avalikud tüübid, ning jätab kohalikud muutujad tuletamisele. See hoiab signatuurid ausana ja isedokumenteerivana, säästes sisemust risust, ja seostub peatüki 2.1 loetavuse eesmärkidega.

### Tehke lubamatud olekud esitamatuks

Praktilise tüübikavandamise võimsaim idee on kujundada tüübid nii, et vale olekut ei saaks kirja panna. Kui tellimus on kas „mustand“ ilma makseta või „esitatud“ maksega, ärge modelleerige seda ühe struktuurina nullitavate väljadega, kus mustand võiks kogemata kanda makset ja esitatud tellimus mitte ühtki. Modelleerige see [summatüübina](https://en.wikipedia.org/wiki/Tagged_union) (nimetatakse ka märgistatud ühendiks või variandiks): väärtus, mis on täpselt üks fikseeritud kujude kogumist, igaüks oma andmetega. Nüüd lubamatuid kombinatsioone ei eksisteeri ja väärtust käsitlev kood peab arvestama iga juhtumiga või kompilaator kaebab. See muudab käitusaja „ei tohiks kunagi juhtuda“ kompileerimisaja „ei saa juhtuda“, mis on kogu mõte.

Sama instinkt juhib mitut igapäevast tööriista. Kasutage fikseeritud olekute kogumi jaoks maagilise stringi asemel loendustüüpi. Mähkige valideeritud väärtus eraldi tüüpi (`EmailAddress`, mitte palja stringina), nii et „valideerimata sisend“ ja „valideeritud e-posti aadress“ on eri tüübid, mida kompilaator lahus hoiab. See on veakäsitluse (peatükk 2.20) piirivalideerimise distsipliini väljendus tüübisüsteemis: valideerige serval üks kord, teisendage garantiid kodeerivaks tüübiks ja laske sisemusel seda usaldada.

### Võtke nullitavust ja geneerikuid tõsiselt

[Nullviit](https://en.wikipedia.org/wiki/Null_pointer), mille leiutaja nimetas seda oma „miljardidollariliseks veaks“, on levinuim viis, kuidas staatiline tüübisüsteem varem valetas: stringina tüübitud väärtus võis salaja olla null ja te saite sellest teada kokkujooksmisega. Tänapäevased tüübisüsteemid parandavad selle, tehes nullitavuse selgeks. Väärtus on kas `String`, mis pole kunagi null, või `Option`/`Maybe`/nullitav tüüp, mille peate enne kasutamist lahti pakkima, ning kompilaator sunnib tühja juhtumit käsitlema. Kui keel pakub mittenullitavaid tüüpe või valikulist tüüpi, kasutage neid kõikjal ja käsitlege paljast nullitavat koodilõhnana. See eemaldab terve perekonna tootmise kokkujooksmisi.

[Geneerikud](https://en.wikipedia.org/wiki/Generic_programming), nimetatud ka parameetriliseks polümorfismiks, lasevad kirjutada koodi, mis töötab paljude tüüpidega tüübiturvalisusest loobumata: `List<T>` on mingi konkreetse tüübi `T` loend, kontrollitud kompileerimisajal, mitte tüüpimata asjade loend, mida teisendate ja loodate parimat. Haarake geneerikute järele, et ehitada taaskasutatavaid konteinereid, funktsioone ja abstraktsioone, mis jäävad tugevalt tüübitud. Summatüüpide, mittenullitavate tüüpide ja geneerikute paarimine on see, mis laseb tänapäevasel tüübisüsteemil väljendada päris valdkonnareegleid, mitte ainult märgistada primitiive.

### Võtke tüübid olemasolevas dünaamilises koodis kasutusele järk-järgult

Dünaamilist koodibaasi ei pea tüüpimise kasude saamiseks ümber kirjutama. [Järkjärguline tüüpimine](https://en.wikipedia.org/wiki/Gradual_typing) laseb tüübitud ja tüüpimata koodil koos eksisteerida, nii et lisate tüüpe järk-järgult sinna, kus need kõige rohkem tasuvad. Paljud ökosüsteemid toetavad seda nüüd otse: Pythonis tüübivihjed, mida kontrollib eraldi tüübikontrollija, tüübitud ülemhulk, mis kompileerub dünaamiliseks keeleks, või olemasoleva käituskeskkonna peale kihistatud tüübiannotatsioonid. Alustage piiridest ja kõige kriitilisematest moodulitest (rahakood, turbekood, andmemudel), lülitage kontrollija sisse lubavas režiimis ja pingutage ajas. Lisage reegel, et uus kood peab olema tüübitud, kuigi vana kood alles järele jõuab. Mõne kvartaliga võib suur tüüpimata koodibaas jõuda punktini, kus enamik muudatusi on tüübikontrollitud, ja kõige olulisemad osad on kaetud esimesena.

### Käitage lintreid, tüübikontrollijaid ja sügavamaid analüsaatoreid koos

Tüübikontroll on üks kiht; lisage teised. [Linter](https://en.wikipedia.org/wiki/Lint_(software)) tabab kahtlasi mustreid, mida tüübikontrollija eirab: alati tõene omistamine, kasutamata muutuja, läbikukkumine switch-lauses, kunagi sulgemata ressurss. Sügavamad analüsaatorid arutlevad programmi käitumise üle. [Andmevoo analüüs](https://en.wikipedia.org/wiki/Data-flow_analysis) jälgib, kuidas väärtused koodis liiguvad, et vastata küsimustele nagu „kas seda muutujat kasutatakse kunagi enne omistamist“ või „kas see failikäepide võib veateel lekkida“. Paljud neist tööriistadest on ehitatud [abstraktsele interpretatsioonile](https://en.wikipedia.org/wiki/Abstract_interpretation), tehnikale, mis käitab programmi abstraktselt võimalike väärtuste hulkade peal (näiteks täpsete arvude asemel „positiivne“, „null“ või „negatiivne“), et tõestada omadusi korraga kõigi täitmiste kohta, ühtki üksikut käitamata.

Mõned analüsaatorid istuvad turbetööriistade kõrval. Staatiline rakenduste turbetestimine (SAST) skaneerib lähtekoodi haavatavuse mustrite, nagu süstimine, ebaturvaline deserialiseerimine või ohtlikku väljundisse jõudvad määrdunud andmed, suhtes ja jagab siin kirjeldatud andmevoo masinavärki; käsitlege seda selle perekonna osana ja kooskõlastage rakenduste turbega (peatükk 4.2). Praktiline soovitus on kihiline komplekt: kiire linter stiili ja ilmsete vigade jaoks, tüübikontrollija lepingute jaoks ning üks või mitu sügavamat analüsaatorit valdkonnale olulisteks omadusteks. Konfigureerige need versioonihaldusega failidest, et reeglid oleksid kõigile samad.

### Käsitlege hoiatusi vigadena ja keerake lähtetaset

Hoiatust, mis ehitust ei kukuta, eiratakse. Kui logi täitub sadade talutud hoiatustega, ei loe neid keegi ja oluline peitub müras. Võtke kasutusele poliitika, mis käsitleb hoiatusi vigadena, nii et uus hoiatus lõhub ehituse ja parandatakse hetkel, mil see on odavaim. Tuhandete olemasolevate hoiatustega pärandkoodibaasis ei saa seda lülitit üleöö keerata, seega kasutage põrklingi (ratchet): salvestage praegune arv lähtetasemena, blokeerige iga seda suurendav muudatus ja viige see ajas alla. Lähtetase saab ainult langeda. See laseb range reegli sisse lülitada täna ilma suure eelkoristuseta, tagades samas, et olukord ei halvene kunagi ja paraneb pidevalt.

### Ühendage analüüs redaktorite ja CI-ga kiire tagasisidega

Staatiline analüüs tasub kõige rohkem, kui tagasiside on kohene. Käitage samad kontrollid redaktoris [Language Server Protocol](https://en.wikipedia.org/wiki/Language_Server_Protocol) või samaväärse kaudu, nii et arendaja näeb viga trükkides, juba enne salvestamist. Seejärel käitage sama reeglistik pidevas lõimimises (CI), nii et miski ei ühine läbimata, sidudes selle peatüki 8.1 torustikuga. Need kaks peavad ühtima: kui redaktor on leebe ja CI range või vastupidi, kaotavad inimesed usalduse mõlema vastu. Hoidke analüüs igal muudatusel käitamiseks piisavalt kiire, vahemälustage tulemused ja analüüsige võimalusel ainult muutunut, et kontrollija oleks abi, mitte maks. Kui redaktor ja torustik jõustavad samad reeglid samamoodi, lakkab standard olemast unustatav dokument ja saab keskkonna omaduseks.

### Reserveerige formaalne verifitseerimine seda väärivale koodile

Spektri kaugemas otsas on [formaalne verifitseerimine](https://en.wikipedia.org/wiki/Formal_verification): matemaatiline tõestus, et programm rahuldab täpse spetsifikatsiooni, mitte lihtsalt läbib teste. Tehnikad ulatuvad mudelikontrollist (süsteemi olekute ammendav uurimine) teoreemide tõestamise ja sõltuvate tüüpideni (tüübid, mis on piisavalt väljendusrikkad täielike spetsifikatsioonide kodeerimiseks). See on sügavaim saadaolev garantii ja kalleim toota, nii et see teenib oma koha ainult seal, kus defekt on katastroofiline või sertifitseerimine seda nõuab: krüptoteegid, lennujuhtimise kood, hüperviisor, kriitiline protokoll. Enamikule tarkvarast on õige investeering tugevad tüübid pluss head analüsaatorid, mis tabavad suurema osa kasust murdosa hinnaga. Teadke, et formaalsed meetodid (tutvustatud peatükis 2.12) on olemas ja kus jookseb piir, et haarata nende järele teadlikult harva komponendi puhul, mis neid vajab.

### Hoidke vaigistamine ausana

Ükski analüsaator pole täiuslik ja distsipliin, mis eraldab usaldatud tööriista eiratavast, on see, kuidas selle vigu käsitlete. Iga tõsine tööriist laseb leiu vaigistada. Nõudke, et iga vaigistus oleks kitsas (üks rida või üks leid, mitte kunagi terve fail või reegel), kannaks kommentaaris põhjust ja oleks ülevaatuses nähtav nagu iga muu kood. Faili tipus olev üldine väljalülitamine on viis, kuidas katvus vaikselt mädaneb. Auditeerige vaigistusi perioodiliselt ja käsitlege nende kasvavat hunnikut signaalina, et reegel on valesti kalibreeritud või koodis on päris probleem, mida keegi peidab. Aus vaigistamine hoiab tööriista usaldusväärsena; vaikne pühkiv vaigistamine muudab selle teatriks.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| Staatiline tüüpimine | Masinkontrollitud lepingud; turvaline refaktoreerimine; rikkad tööriistad | Rohkem tseremooniat ette; aeglasem varane prototüüpimine |
| Dünaamiline tüüpimine | Kiire kirjutada; paindlik; vähe tseremooniat | Tüübivead ilmnevad käitusajal; refaktoreerimine riskantne |
| Tüübituletus | Turvalisus lühidusega; vähem annotatsioonimüra | Ülekasutatuna võivad tuletatud tüübid varjata kavatsust |
| Järkjärguline tüüpimine | Järkjärguline kasutuselevõtt; kriitiline kood esimesena | Tüüpimata servad lekivad; osalised garantiid |
| Lintrid ja andmevoo analüüs | Tabavad vigu, mida tüübid ei märka; odavad käitada | Valepositiivsed; seadistamata müra |
| Hoiatused vigadena põrklingiga | Uued probleemid blokeeritud; lähtetase ainult paraneb | Võib tunduda takistav; vajab vaigistamise poliitikat |
| Formaalne verifitseerimine | Tugevaim garantii; tõestab omadused kõigi sisendite jaoks | Kallis, spetsialiseeritud; harva õigustatud |

Korduv pinge on garantiid versus hõõrdumine. Iga samm rangema tüüpimise ja sügavama analüüsi suunas ostab teile veaklassi, mis muutub võimatuks, ja iga samm lisab tseremooniat, tööriista käitusaega ja aeg-ajalt valepositiivse, mis maksab arendajale minuteid. Lahendage see panuste ja eluea järgi. Ühekordne skript või uurimisharjutus tahab kerget kiiret dünaamilist otsa. Maksete pearaamat, õiguste kontroll või süsteem, mida riik käitab viisteist aastat, tahab tugevaid tüüpe, kihilisi analüsaatoreid, hoiatusi vigadena ja kõige ohtlikuma tuuma jaoks ehk formaalset tõestust. Sobitage rangus eksimise hinnaga ning laske tuletusel ja järkjärgulisel kasutuselevõtul hoida hõõrdumine taskukohasena.

## Küsimused meeskonnaga arutamiseks

1. **Kus meie koodibaasis oleks tüübisüsteem ennetanud viimaseid paari tootmisintsidenti ja kas me teame?** Enamik meeskondi vaidleb tüüpimise üle abstraktselt, kui tõendid istuvad nende oma intsidentide ajaloos. Võtke viimased kümme või kakskümmend tootmisdefekti ja sorteerige: mitu oli null seal, kus oodati väärtust, vale kuju üle piiri, käsitlemata juhtum, stringina tüübitud väärtus, mis triivis? Just neid rikkeid tabavad tüübikontrollija ja linter tasuta. Kui suur osa intsidentidest on selles kastis, on teil konkreetne rahas väljendatav põhjendus tugevamale tüüpimisele moodulites, kus need juhtusid. Kui peaaegu mitte ükski, elavad vead mujal (loogika, samaaegsus, nõuded) ja raskem tüüpimine ei pruugi olla suurima väärtusega käik. Kummalgi juhul asendate arvamuse andmetega.

2. **Kui võtaksime kasutusele järkjärgulise tüüpimise, kust alustaksime ja mida tähendaks „piisavalt valmis“?** Kontrollija sisselülitamine suures dünaamilises koodibaasis on programm, mitte lüliti klõps, ja järjestus otsustab, kas see õnnestub või takerdub. Arutage, millised moodulid kannavad kõige rohkem riski (raha, autentimine, tuumandmemudel) ja väärivad seega tüüpe esimesena ning millised on piisavalt stabiilsed ja väikese panusega, et praegu tüüpimata jätta. Leppige kokku reegel uue koodi jaoks (tüübitud esimesest päevast), et tüüpimata pind lakkaks kasvamast, kui kallate mahajäämust. Määratlege siht: ehk iga avaliku funktsiooni signatuur tüübitud, iga piir valideeritud tüübiks, kontrollija ranges režiimis kriitilistel pakettidel. Ilma määratletud finišijooneta muutub järkjärguline tüüpimine igaveseks ja poolikuks, mis on mõlema maailma halvim.

3. **Mis on meie poliitika, kui staatiline analüsaator eksib, ja kas see hoiab tööriista usaldusväärsena?** Iga analüsaator toodab valepositiivseid ja nende käsitlemine otsustab, kas tööriist püsib kasulikuna või lülitatakse frustratsioonis välja. Rääkige läbi konkreetsed juhtumid: kui leid on päris valepositiivne, kas vaigistus on kitsas, põhjendusega kommenteeritud ja ülevaatuses nähtav või lülitab keegi kogu reegli kogu hoidlas välja? Vaadake praeguseid vaigistusi: mitu neid on, kas neil on põhjendused ja millal neid viimati auditeeriti? Selgitamata laiade vaigistuste hunnik tähendab, et katvus on vaikselt õõnes. Eesmärk on ühine jõustatud distsipliin, mis hoiab analüsaatori usaldusväärsena, nii et leide usaldatakse ja nende järgi tegutsetakse, mitte refleksiivselt vaigistatakse.

4. **Millised keeled ja analüsaatorid me standardime ja kuidas hoiame ühe reeglistiku, kui meie pinu killustub meeskondade vahel?** Kui sajad insenerid töötavad mitmes keeles, hävitab iga meeskonna triivimine oma kontrollija, oma lintimisreeglite ja oma ranguse seadete poole vaikselt garantii, sest ühes hoidlas jõustatud leping on järgmises ainult soovitus. Konkureeriv tõmme on päris: kesk standardimine annab liikuvad insenerid ja ühtsed auditi tõendid, kuid keskusest peale surutud reeglistik võib võidelda keele idioomidega või aeglustada meeskonda, kellel oli oma konfiguratsiooniks head põhjused. Tooge tootmises olevate keelte inventuur, iga meeskonna käitatavad analüsaatorid ja versioonid ning nende reeglistike erinevus, et triiv oleks nähtav, mitte oletatud. Suurettevõtte või riigiasutuse keskkonnas siduge vastus hanke ja auditiga: üks versioonihaldusega konfiguratsioon, mida iga hoidla pärib, laseb audiitoril kinnitada, et samad kontrollid jooksid kõikjal, ja takistab tarnijal koodi tarnimast nõrgemate reeglite all kui need, mida teie oma töötajad peavad täitma.

5. **Kui kiire on meie analüüs ja millal hakkavad inimesed sellest mööda minema?** Kontrollija on garantii ainult siis, kui see jookseb igal muudatusel, ja hetkel, mil see muudab redigeerimise-ehitamise tsükli valusaks, õpivad insenerid seda vahele jätma, kohapeal välja lülitama või ühendama punasena ja lubama hiljem parandada. Pinge on sügavus versus kiirus: sügavam andmevoo- või turbeläbimine leiab vigu, mida kiire linter ei märka, kuid kui täiskomplekt võtab kakskümmend minutit, lakkavad inimesed seda ootamast ja kontroll, mida keegi ei oota, ei kaitse midagi. Tooge arutelule päris arvud: redaktori tagasiside latentsus, analüüsietapi CI seinakella aeg, vahemälu tabamuse määr, kui sageli ühendatakse ehitusi vahele jäetud või ülekirjutatud kontrollidega ja kui suur osa käigust on järkjärguline versus täielik. Suures või avalikus organisatsioonis lisage arvutusarve ja läbilaskekulu, sest masinapargi mahus on aeglane kohustuslik analüüsietapp korraga nii eelarverida kui ka järjekord, mis viivitab iga väljalaset, ning aus lahendus on tavaliselt järkjärguline analüüs ja vahemälu, mitte reeglite vaikne lõdvendamine.

6. **Millist masinkontrollitud tõendit saame audiitorile tegelikult esitada ja milliseid kriitilisi invariante see katab?** Reguleeritud ja suure panusega süsteemides on tüüpimise ja staatilise analüüsi mõte tõestatav tõend, et terved rikkeklassid on konstruktsiooni poolest võimatud, lisaks ennetatavatele igapäevastele vigadele, ja see väide on väärtusetu, kui te ei saa näidata, milliseid invariante ja kus jõustatakse. Kompromiss on ulatus versus kulu: rohkema tõestamine (mittenullitavus kõikjal, summatüübid igale seaduslikule olekule, tuumarvutuse formaalne verifitseerimine) ostab tugevama tõendi, kuid iga ranguse samm üles maksab annotatsioonivaeva, spetsialisti aega ja ehituse keerukust, mida madala panusega koodil ei pruugi vaja olla. Tooge turvakriitiliste moodulite kaart ja iga praegu kantavad garantiid, avatud vaigistuste nimekiri põhjendustega ning kõik lüngad, kus kriitilist reeglit jõustab kokkulepe, mitte kompilaator. Riikliku või reguleeritud ettevõtte puhul raamistage see sertifitseerimistõendina: audiitor peaks suutma jälitada nõutava omaduse masinkontrollitud tüübi või tõestuseni ja näha vaigistuse logi, mis dokumenteerib iga erandi, nii et vastavus toetub tööriistaketi genereeritud artefaktidele, mitte tagantjärele käsitsi ülevaatusele.

## Sektori vaade

**Idufirma.** Kiirus võidab, seega haarake odavaima turvalisuse järele, mis teid ei aeglusta: tugevalt tüübitud keel või lubavas režiimis tüübikontrollija pluss kiire linter redaktoris, ja tüüpige raha- ja autentimiskood esimesena. Jätke formaalne verifitseerimine ja süvandmevoo komplektid täielikult vahele; need maksavad aega, mida teil pole. Varane tasu, mida tahate, on refaktoreerimine, mida saate usaldada kümne tuhande rea juures, seega lülitage kontrollija sisse enne, kui koodibaas on taltsutamiseks liiga suur.

**Väikeettevõte.** Kui pole staatilise analüüsi spetsialisti, eelistage keelt ja tööriistaketti, kus head vaikeväärtused on sisse ehitatud, mitte komplekti, mida peate häälestama ja hoidma. Ostke IDE-sse ja majutatud CI-sse sisse ehitatud analüüs, selle asemel et püstitada oma platvorm, ja hoidke reeglistik kogukonna standardi lähedal, et töövõtja või uus töötaja tunneks selle ära. Käsitlege hoiatusi vigadena ja väikest tüübitud tuuma suurima hoovaga käikudena, mida piiratud eelarve lubab.

**Suurettevõte.** Töö on valitsemine paljude meeskondade vahel: üks versioonihaldusega konfiguratsioon, mida iga hoidla pärib, samad reeglid redaktoris ja torustikus ning põrklingiga lähtetase, et ühegi meeskonna katvus ei saaks vaikselt langeda. Standardige analüsaatorid, jälgige tüübikatvust ja vaigistuste arvu portfellimõõdikutena ning auditeerige vaigistusi kindla rütmiga, et masinkontrollitud garantiid püsiksid piisavalt ühtsed, et audiitor saaks neile toetuda. Eelarvestage ühist konfiguratsiooni omav platvormimeeskond, sest järjepidevus tuhandete inseneride vahel ei hoia end ise üleval.

**Riigisektor.** Domineerivad hanked, läbipaistvus ja pikad eluead. Nõudke lepingutes, et tarnijad täidaksid samu analüüsireegleid kui teie oma töötajad ja annaksid konfiguratsiooni ja vaigistuste logid üle tarnetena, et garantii elaks üle tarnija vahetuse. Eelistage õigustatuse ja maksete loogika puhul masinkontrollitud tõendeid käsitsi kindlusele, reserveerige formaalne verifitseerimine arvutustele, mille rike keelaks toetuse ebaseaduslikult, ja hoidke iga vaigistus auditiks dokumenteeritud kogu kümnendi või rohkema vältel, mil süsteem töötab.

## Näited

**Idufirma.** Kuue inimesega idufirma ehitab toote kiiruse pärast dünaamilises keeles, mis teenib hästi, kuni kümne tuhande rea juures hakkab refaktoreerimine tekitama käitusaja tüübivigu, mis leitakse alles tootmises. Võetakse kasutusele järkjärguline tüüpimine: tüübikontrollija lülitatakse sisse lubavas režiimis, tüübivihjed lisatakse kõigepealt tuumandmemudelile ja maksekoodile ning seatakse reegel, et kõik uued moodulid on täielikult tüübitud. Kontrollija ja linter ühendatakse redaktori ja CI-ga sama konfiguratsiooniga, uusi hoiatusi käsitletakse vigadena ja olemasolevaid keeratakse alla. Kahe kvartaliga kaovad sobimatute kujude kokkujooksmised, refaktoreerimine lakkab hirmutamast ja uue töötaja automaatlõpetamine tõesti teab, mida iga funktsioon tagastab. Investeering maksis paar insenerinädalat ja eemaldas korduva kliendile suunatud vigade allika.

**Suurettevõte.** Ülemaailmne pank standardib staatilise analüüsi tuhandete inseneride vahel. Iga hoidla pärib ühise konfiguratsiooni: tüübikontrollija ranges režiimis, linter, andmevoo analüsaator ja turbemustrite SAST-skanner, mis kõik jooksevad redaktoris ja on torustikus jõustatud, nii et miski ei ühine läbimata. Valdkonnatüübid teevad raha liigutavas koodis lubamatud olekud esitamatuks: postitatud tehing ja ootel tehing on eri tüübid, valuutad on tüübitud, nii et dollareid ei saa eurodele liita, ja valideeritud sisendid on toorsisenditest eraldi tüübid. Hoiatused on vead ja iga meeskonna lähtetase saab ainult langeda. Vaigistused nõuavad põhjendust ja neid auditeeritakse kvartaalselt. Kuna garantiid on masinkontrollitud ja ühtsed, näevad audiitorid, et terved rikkeklassid on konstruktsiooni poolest võimatud, ja insenerid liiguvad kindlalt võõraste teenuste vahel.

**Riigisektor.** Riiklik maksuamet moderniseerib toetuste arvutamise süsteemi, mis peab olema aastaid korrektne ja seletatav. Tuumne õigustatuse loogika kirjutatakse tugevalt tüübitud keeles, kus valdkonnamudel kodeerib reeglid: taotleja staatus on iga seaduslikku juhtumit kattev summatüüp, rahasummad on eraldi tüüp, mida ei saa loendustega segi ajada, ja ühtki puududa võivat väärtust ei jäeta paljana nullitavaks. Staatiline analüüs jookseb CI-s väravana ja kõige turvakriitilisemat arvutusmoodulit kontrollitakse lisaks formaalsete meetoditega, et tõestada võtmeinvariantide kehtivus kõigi sisendite jaoks, rahuldades sertifitseerimisnõuded. Iga vaigistus dokumenteeritakse auditiks. Kui algsed autorid edasi liiguvad, pärivad järeltulijad koodi, mille lepinguid kompilaator jõustab, nii et nad saavad seda turvaliselt muuta kümnend hiljem.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Tüüpimise ja staatilise analüüsi tasuvus on nihe selles, kus defektide eest maksate. Redaktoris tüübikontrollija tabatud rike maksab sekundeid; sama tootmises tabatud rike maksab intsidendi, uurimise, võimaliku kliendikahju ja regulatiivse leiu. Defektide majanduse uuringud näitavad järjepidevalt, et kulu tõuseb suurusjärgu võrra igas etapis, mille viga üle elab, kirjutamisest ülevaatuse, testimise ja tootmiseni. Staatiline analüüs nihutab terve defektikategooria odavaimale etapile, igal ehitusel, ilma defektikohase tööta. See on fikseeritud, valdavalt ühekordne seadistuskulu, mis ostab piiramatu voo ennetatud defekte, mis on inseneerias lähedal parimale hoovale.

Kulud on päris, kuid tagasihoidlikud ja koonduvad algusesse. Valite ja seadistate tööriistad, maksate annotatsioonidena veidi tseremooniat (mida tuletus pehmendab), kulutate inseneriaega järkjärgulise tüüpimise kasutuselevõtule pärandkoodis ja aktsepteerite aeg-ajalt valepositiivseid. Selle vastu kaaluge alternatiivi omamise kogukulu: iga tootmisse jõudev tüübikujuline viga, iga välditud riskantne refaktoreerimine, sest miski ei taga korrektsust, iga aeglane sisseelamine, sest kood ei dokumenteeri oma lepinguid, ja reguleeritud keskkondades iga audit, mis tuleb rahuldada käsitsi ülevaatuse, mitte masinkontrollitud tõenditega. Juhtkonnale põhjendamiseks siduge see mõõdikutega, mida nad juba jälgivad: muudatuste ebaõnnestumise määr, defektide läbilipsamise määr, keskmine taastumisaeg ning ennetatavate tüübi- ja nullivigadele omistatavate intsidentide osa. Graafik, mis inimesi veenab, on teie oma intsidentide ajalugu sorteerituna selle järgi, kas kontrollija oleks selle tabanud.

## Antimustrid ja lõksud

- **Põgenemisluuk harjumusena:** teisendamine `any`-ks, `dynamic`-uks või tüüpimata vasteks kontrollija vaigistamiseks, mis kustutab garantii just seal, kus seda kõige rohkem vajasite.
- **Kõik stringidena:** paljaste stringide ja tüüpimata kaartide edastamine üle piiride, selle asemel et modelleerida olekud päris tüüpidena, nii et kompilaator ei saa aidata.
- **Vaikimisi nullitav:** väärtuste nullitavaks jätmine, kui keel pakub mittenullitavaid ja valikulisi tüüpe, säilitades miljardidollarilise vea.
- **Hoiatused, mis ei kuku kunagi:** tuhanded talutud hoiatused, milles oluline on nähtamatu, sest miski ei lõhu kunagi ehitust.
- **Redaktor ja CI on eri meelt:** kohapeal leebe ja torustikus range või vastupidi, nii et arendajad umbusaldavad mõlemat ja ühendamised üllatavad.
- **Üldine vaigistamine:** terve reegli või faili väljalülitamine ühe põhjendatud leiu asemel, mis õõnestab katvust vaikselt.
- **Analüüsiteater:** tööriistade käitamine, mille leide keegi ei loe ega tegutse nende järgi, nii et aruanded kuhjuvad ja väärtus on null.
- **Kõik-või-mitte-midagi tüüpimine:** alustamisest keeldumine, sest kõike ei saa korraga tüüpida, loobudes suurest kasust, mis tuleks kriitilise koodi esmalt tüüpimisest.
- **Verifitseerimine kõikjal:** formaalsete meetodite järele haaramine tavalisel koodil, kulutades napp spetsialisti vaeva seal, kus oleks piisanud tugevatest tüüpidest.

## Küpsusmudel

- **Tase 1, algatamine:** tüüpimine ja analüüs on juhuslikud ja arendajapõhised. Dünaamilisel koodil pole kontrollijat või staatiline keel jookseb eiratud hoiatustega. Tüübikujulised vead (nullid, valed kujud, käsitlemata juhtumid) jõuavad regulaarselt tootmisse ja refaktoreerimist kardetakse, sest miski ei kontrolli korrektsust.
- **Tase 2, arendamine:** linter ja asjakohasel juhul tüübikontrollija jooksevad mõnes projektis, kuid reeglid erinevad meeskondades, hoiatused ei kukuta ehitust ning põgenemisluugid ja laiad vaigistused on tavalised. Mõningane kasu realiseerub, kuid katvus on ebajärjekindel ja usaldus tööriistade vastu laiguline.
- **Tase 3, standardimine:** ühine versioonihaldusega konfiguratsioon jõustab tüübikontrolli ja lintimise redaktoris ja CI-s samade reeglitega kogu organisatsioonis. Hoiatused on vead põrklingiga lähtetasemega, nullitavust ja summatüüpe kasutatakse lubamatute olekute esitamatuks tegemiseks piiridel ning iga vaigistus nõuab dokumenteeritud ülevaadatavat põhjendust.
- **Tase 4, juhtimine:** analüüsi mõõdetakse ja juhitakse lähtetasemete suhtes. Kriitiliste moodulite tüübikatvust, hoiatuste arvu, valepositiivsete määra, vaigistuste arvu ja kontrollija tabanud tootmisintsidentide osa jälgitakse selgete sihtide suhtes. Mõõdikud väravdavad muudatusi: raha- ja autentimiskoodi katvus ei tohi langeda, tõusev valepositiivsete määr käivitab reegli ümberkalibreerimise ning armatuurlauad näitavad, kas garantiid tegelikult kehtivad, mitte pole ainult seadistatud.
- **Tase 5, orkestreerimine:** analüüsi täiustatakse pidevalt ja see on organisatsioonis lõimitud. Järkjärguline tüüpimine on jõudnud kriitilistesse moodulitesse, andmevoo- ja turbeanalüsaatorid jooksevad rutiinselt, reeglid kohanevad keelte ja ohtude arenedes ning formaalset verifitseerimist rakendatakse teadlikult vähestele komponentidele, mille rike oleks katastroofiline. Tööriistad, mõõdikud ja reeglistik toidavad tagasi kavandisse, palkamisse ja hankesse, nii et kogu organisatsioon muutub püsivalt turvalisemini muudetavaks.

## Arutelumõtted

1. Millised hiljutised tootmisvead oleks tüübikontrollija või linter tabanud ja mis osa kogumahust need moodustavad?
2. Kus teie valdkonnamudelis saaks summatüüp või valideeritud mähistüüp muuta käitusaja „ei tohiks kunagi juhtuda“ kompileerimisaja „ei saa juhtuda“?
3. Kui muudaksite homme hoiatused vigadeks, mitu lõhuks ehituse ning milline lähtetase ja põrklink laseks poliitika vastu võtta ilma koristusristisõjata?
4. Kas teie redaktor ja torustik käitavad täpselt samu reegleid ja kuidas arendaja saaks teada, kui need oleksid lahku triivinud?
5. Mitu vaigistust elab praegu koodibaasis, mitmel on põhjendus ja millal neid viimati auditeeriti?
6. Kas süsteemis on komponent, mille rike on piisavalt katastroofiline, et õigustada formaalset verifitseerimist, ja kuidas te teaksite?

## Põhijäreldused

- Staatiline tüüpimine ja analüüs nihutavad terve defektiklassi odavaimale parandamise hetkele: koodi kirjutamisel, igal ehitusel, ilma defektikohase tööta.
- Eelistage masina kontrollitavaid garantiisid inimeste meeles peetavatele kokkulepetele ja kodeerige kavatsus tüüpidesse, nii et lubamatuid olekuid ei saaks üldse esitada.
- Kõike või mitte midagi pole vaja: järkjärguline tüüpimine laseb katta kõigepealt kriitilise koodi (raha, autentimine, andmemudel), kui ülejäänu järele jõuab.
- Käsitlege hoiatusi vigadena põrklingiga lähtetasemega, käitage redaktoris ja CI-s samu reegleid ning hoidke vaigistamine kitsana, põhjendatuna ja auditeeritavana.
- Sobitage rangus panustega: tugevad tüübid pluss kihilised analüsaatorid enamiku süsteemide jaoks ja formaalne verifitseerimine harvale komponendile, mille rike on katastroofiline.

## Viited ja lisalugemine

- Benjamin C. Pierce, *Types and Programming Languages*
- Simon Peyton Jones (toim), *The Implementation of Functional Programming Languages*
- Flemming Nielson, Hanne Riis Nielson ja Chris Hankin, *Principles of Program Analysis*
- Patrick Cousot ja Radhia Cousot, „Abstract Interpretation: A Unified Lattice Model for Static Analysis of Programs by Construction or Approximation of Fixpoints“
- Scott Wlaschin, *Domain Modelling Made Functional*
- Steve McConnell, *Code Complete: A Practical Handbook of Software Construction*
- Michael Barr ja MISRA konsortsium, *MISRA C: Guidelines for the Use of the C Language in Critical Systems*
- Al Bessey jt, „A Few Billion Lines of Code Later: Using Static Analysis to Find Bugs in the Real World“, Communications of the ACM
