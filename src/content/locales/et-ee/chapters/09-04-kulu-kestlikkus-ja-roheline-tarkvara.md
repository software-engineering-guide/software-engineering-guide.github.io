# 9.4 Kulu, kestlikkus ja roheline tarkvara

## Ülevaade ja motivatsioon

Tarkvara töötab füüsilisel taristul, mis tarbib raha, elektrit, vett ja materjale. Suurema osa arvutamise ajaloost olid need kulud kellegi teise probleem: kapitalieelarved peitsid riistvara ja energia oli inseneridele nähtamatu. [Pilvearvutus](https://en.wikipedia.org/wiki/Cloud_computing) muutis seda. See tegi tarbimise peeneteraliseks, nõudmisel ja otse omistatavaks, mis muutis kulu ja üha enam ka süsiniku inseneeriamuredeks. See peatükk katab kaks põimunud distsipliini: **FinOps**, praktika, mis toob finantsvastutuse muutuvale pilvekulutusele, ja **[roheline tarkvara](https://en.wikipedia.org/wiki/Green_computing)**, praktika ehitada süsteeme, mis teevad sama tööd väiksema energiakuluga ja madalama süsinikuheitega. Need kattuvad suuresti, sest tõhus tarkvara on tavaliselt nii odavam kui puhtam.

Suurte meeskondade jaoks on numbrid tohutud. Suure ettevõtte pilvearved võivad ulatuda kümnetesse või sadadesse miljonitesse aastas ja mõned protsendipunktid raiskamist tähendavad päris raha, mis võiks rahastada töötajaid või tooteid. Suurte digitaalsete maastike [süsiniku jalajälg](https://en.wikipedia.org/wiki/Carbon_footprint) on samuti oluline ning organisatsioone survestavad üha enam reguleerijad, investorid, kliendid ja nende endi töötajad seda mõõta ja vähendada. Kui sajad meeskonnad teevad igaüks sõltumatuid otsuseid instantsi suuruste, andmete säilitamise ja arhitektuuri kohta, liituvad väikesed ebatõhusused suurteks kuludeks ja heitkoguseks. Valitsemine, mis teeb kulu ja süsiniku nähtavaks ning vastutatavaks, on hädavajalik mõlema kontrolli all hoidmiseks.

Ettevõtte ja valitsuse asjakohasus on otsene. Avaliku sektori organisatsioonid kulutavad maksumaksja raha ja on üha enam seotud kestlikkusmandaatide ja nullnetoheite kohustustega, seega tõhusa, madala süsinikuheitega töö tõendamine on nii fiskaal- kui poliitikakohustus. Ettevõtted seisavad silmitsi investorite tähelepanuga keskkonnatulemuslikkusele ja konkurentsisurvega marginaalidele. Mõlemas seades on kulu ja kestlikkus liikunud järelmõtetest juhatuse tasandi muredeks. Inseneeriavalikud on kohad, kus need mured lõpuks teostuvad või kaotsi lähevad.

## Põhiprintsiibid

- **Tehke tarbimine nähtavaks.** Te ei saa optimeerida seda, mida te ei näe; kulu ja süsinik peavad olema omistatud meeskondadele ja teenustele, kes neid põhjustavad.
- **Vastutus asub omanikel.** Insenerid, kes ressursse varustavad, peaksid nägema ja omama oma kulu ning süsinikumõju.
- **Tõhusus teenib kulu ja süsinikku koos.** Sama töö tegemine vähemate ressurssidega säästab tavaliselt raha ja heidet samaaegselt.
- **Mõõtke pidevalt õigeks.** Nõudlus muutub, seega tuleb varustamist üle vaadata, mitte seada üks kord ja unustada.
- **Süsinikul on aeg ja koht.** Sama arvutus eraldab rohkem või vähem olenevalt sellest, millal ja kus elektrit toodetakse.
- **Tasakaalustage kolmnurk.** Kulu, jõudlus ja töökindlus kaaluvad teineteise vastu; optimeerige tahtlikult, mitte pimesi.
- **Kavandage tõhusus vara.** Arhitektuurivalikud domineerivad pikaajalist kulu ja süsinikku palju rohkem kui hilise etapi häälestamine.

## Soovitused

### Kehtestage FinOpsi nähtavus, optimeerimine ja vastutus

FinOps kulgeb kolmes iteratiivses faasis. **Teavitage**: ehitage nähtavus märgistuse, jaotuse ja armatuurlaudade kaudu, nii et iga kulu on omistatud meeskonnale, teenusele ja ärieesmärgile ning jagatud kulud jagatakse õiglaselt. **Optimeerige**: kõrvaldage raiskamine (tühjalt seisvad ja orbudeks jäänud ressursid), mõõtke üle varustatud teenused õigeks, võtke kasutusele kohustuspõhised allahindlused, nagu reservatsioonid või säästuplaanid püsiva baaskoormuse jaoks, ning kasutage spot- või ennetatavat mahutavust katkestatava töö jaoks. **Käitage**: põimige kulu tavalisse inseneeriapraktikasse eelarvete, anomaaliahäirete, prognooside ja regulaarsete ülevaatustega. Ennekõike pange kulundmed nende inseneride ette, kes seda loovad. Tehke tõhusus inseneeria, rahanduse ja toote jagatud eesmärgiks, mitte ainult rahandusmureks.

### Ehitage süsinikuteadlikku ja energiatõhusat tarkvara

Süsiniku vähendamisel on kolm hooba. **Energiatõhusus**: kirjutage ja seadistage tarkvara tegema sama tööd vähemate CPU tsüklite, vähema mälu ja vähema andmeliikumisega, paremate algoritmide, vahemällu panemise ja tarbetu arvutuse vältimise kaudu. **Riistvara tõhusus**: kasutage ressursse täielikult kõrgema kasutusmäära, konsolideerimise ja kaasaegse tõhusa riistvara kaudu, sest tühi mahutavus tarbib ikka voolu ja kannab tootmise süsinikku. **Süsinikuteadlikkus**: nihutage paindlikke töökoormusi ajas ja ruumis ajale ja kohale, kus võrk on puhtam, näiteks käitage partiitöid, kui taastuvenergia tootmine on kõrge, või madala süsinikuga elektriga piirkondades. Mõõtke tunnustatud lähenemistega, nagu Software Carbon Intensity spetsifikatsioon. Eelistage pakkujaid ja piirkondi tugevate taastuvenergia kohustuste ja läbipaistva aruandlusega.

### Kavandage kestlikke arhitektuure ja mõõtke õigeks

Arhitektuur määrab kulu ja süsiniku põranda. Eelistage elastseid kavandeid, mis skaleeruvad tegeliku nõudluse järgi ja skaleeruvad nulli, kui on tühjad, nii et te ei maksa iial kasutamata mahutavuse töös hoidmise eest. [Serverita](https://en.wikipedia.org/wiki/Serverless_computing) ja [automaatskaleerimine](https://en.wikipedia.org/wiki/Autoscaling) vähendavad raiskamist hüplike töökoormuste puhul ning hallatud teenused võivad parandada kasutusmäära [mitme rentniku toe](https://en.wikipedia.org/wiki/Multitenancy) kaudu. Mõõtke arvutus, salvestus ja andmebaasid õigeks päris kasutuse vastu, mitte hirmust ülevarustatud. Seadke andmete elutsükli poliitikad, nii et külmad andmed liiguvad odavamatele, madalama energiakuluga tasemetele või kustutatakse. Andmemahu ja võrguedastuse vähendamine lõikab nii salvestuskulu kui bittide liigutamise energia. Käsitlege tõhusust kavandinõudena, mida vaadatakse üle koos jõudluse ja töökindlusega.

### Tasakaalustage kulu, jõudlus ja töökindlus tahtlikult

Kulu, jõudlus ja töökindlus moodustavad kolmnurga. Suruge üht kõvasti ja tavaliselt maksustate teisi: rohkem koondamist ja madalam latentsus maksavad rohkem ning tarbivad sageli rohkem energiat. Tehke need kompromissid selgesõnaliseks ja siduge need ärilise väärtusega. Kasutage SLO-sid ([teenusetaseme eesmärke](https://en.wikipedia.org/wiki/Service-level_objective)), et määratleda, kui palju töökindlust ja jõudlust teenus tegelikult vajab, seejärel varustage selle sihi järgi, mitte kuldage kõike ühtlaselt üle. Mittekriitilised ja sisemised töökoormused saavad aktsepteerida odavamaid, vähem koondatud, süsinikupaindlikumaid konfiguratsioone. Reserveerige premium-varustus sellele, mis seda tõeliselt väärib.

### Valitsege lämmatamata

Pakkuge kaitsepiirdeid, mitte väravaid. Keskpõhised platvormimeeskonnad saavad pakkuda tõhusaid vaikeväärtusi, märgistuse jõustamist, eelarvehäireid ja iseteenindusarmatuurlaudu, jättes igapäevaotsused meeskondadele, kes töökoormusi omavad. Seadke organisatsiooni ulatuses sihid kulutõhususe ja süsiniku vähendamise jaoks, raporteerige edusamme läbipaistvalt ja tähistage kokkuhoidu. Vältige rasket kinnitamisbürokraatiat, mis tarnet aeglustab. Eesmärk on teha tõhus valik lihtsaks vaikeväärtuseks.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| Kohustusallahindlused | Suur kokkuhoid baaskoormusel | Lukustus, risk, kui nõudlus nihkub |
| Spot-/ennetatav mahutavus | Odavaim arvutus, kasutab võrgu ülejääki | Katkestused, lisatud keerukus |
| Agressiivne õigeks mõõtmine | Madalam kulu ja süsinik | Alavarustamise risk tippude all |
| Süsinikuteadlik ajastamine | Madalamad heitkogused | Viivitatud tööd, inseneeriavaev |
| Mitme piirkonna koondamine | Kõrgem töökindlus | Rohkem kulu, energiat ja süsinikku |

Ühendav kompromiss on, et maksimaalne töökindlus ja jõudlus langevad harva kokku minimaalse kulu ja süsinikuga. Koondatud, alati töötavad, madala latentsusega süsteemid on kallid ja energiasöödavad, seega ühtlane kuldamine raiskab nii raha kui heidet töökoormustel, mis seda ei vaja. Distsipliin on mõõta ambitsioon ärilise väärtuse järgi SLO-dega, kulutades premium-ressursse ainult seal, kus need loevad. Kohustusallahindlused ja spot-mahutavus pakuvad päris kokkuhoidu, kuid toovad lukustuse ja katkestusriski, mida peate haldama. Süsinikuteadlik ajastamine säästab heidet, kuid sobib ainult töökoormustele, mis taluvad viivitust või ümberpaigutamist.

## Küsimused meeskonnaga arutamiseks

1. **Milline osa teie pilvekulutusest on täna tegelikult märgistatud ja meeskonnale omistatud?** FinOpsi teavitamisfaas on alus: te ei saa optimeerida seda, mida te ei näe, ja märgistamata, jaotamata kulutus tähendab, et keegi ei oma raiskamist. Tooge arutelule päris katvuse number, mitte püüdlus, ja suurimate märgistamata kirjete loend. Suure organisatsiooni jaoks, kus sajad meeskonnad varustavad sõltumatult, tähendab madal omistamismäär, et jagatud ebatõhusused liituvad nähtamatult miljoniteks. Valitsuse ja ettevõtte seadetes on omistamine ka viis, kuidas kaitsete maksumaksja või aktsionäri kulutust ja kuidas jagate jagatud platvormide õiglase osa kulud. Vastus seab teie esimese käigu: kui katvus on madal, tulevad märgistuse jõustamine ja jaotus enne igasugust õigeks mõõtmist, sest optimeerimine ilma nähtavuseta on aimamine.

2. **Kui suur osa teie baaskoormusest on kaetud kohustusallahindlustega ja mis nende kohustustega juhtub, kui nõudlus nihkub?** Reservatsioonid ja säästuplaanid annavad suurt kokkuhoidu püsival baaskoormusel, kuid need toovad lukustuse, nii et liiga agressiivne ostmine muudab allahindluse kohustuseks, kui toode lõpetatakse või migreeritakse. Tooge numbrid: teie kohustatud katvuse protsent, teie baaskoormuse trend ja töökoormused, mis tõenäoliselt muudavad kuju järgmise aasta jooksul. Distsipliin on kohustuda ainult põrandas, milles olete kindel, et see püsib, katta muutuv kiht nõudmisel või spot-mahutavusega ning vaadata üle, kui nõudlus areneb. Suure ettevõtte jaoks on see rahanduse stiilis otsus päris finantsilise ekspositsiooniga, seega peaksid rahandus ja inseneeria seda koos omama, mitte kumbki pool üksi. Vastus peaks eraldama teie vastupidava baaskoormuse teie ebakindlast nõudlusest ja mõõtma kohustused esimese järgi.

3. **Kui suur osa teie pargist seisab tühjalt ja kas arvestate kaasa ka tootmise sisseehitatud süsinikku või ainult energiat, mida see töötades põletab?** Tühi mahutavus tarbib ikka voolu ja kannab riistvara ehitamiseks juba kulutatud tootmissüsinikku, seega ainult töötamisenergiale keskendumine ülevarustamise ajal jätab märkamata päris osa jalajäljest. Tooge kasutusandmed: keskmine ja tipp, vahe varustatud ja kasutatud vahel ning kus nullini skaleerimine või konsolideerimine on võimalik. Kõrgem kasutusmäär teenib kulu ja süsinikku korraga, mis on selle peatüki läbiv joon, seega on tühi raiskamine puhtaim võit, mis teil on. Nullnetomandaadi all olevate organisatsioonide jaoks eristab aus süsinikumõõt, mis sisaldab sisseehitatud heidet, päris edusamme rohepesust, mis kutsub esile regulatiivse ja mainelise vastureaktsiooni. Vastus peaks sihtima teie madalaima kasutusmääraga töökoormusi konsolideerimiseks, automaatskaleerimiseks või nullini skaleerimiseks ning seadma mõõtmislähenemise, mis ei ignoreeri vaikselt tootmissüsinikku.

4. **Kas teie insenerid näevad oma teenuste kulu ja süsinikku ning kas keegi tegutseb selle põhjal, mida nad näevad?** Nähtavus tasub end ära ainult siis, kui see jõuab inimesteni, kes ressursse varustavad, ja muudab nende käitumist, seega armatuurlaud, mida rahandus vaatab igakuiselt, kuid insenerid iial ei ava, on dekoratsioon, mitte vastutus. Konkureeriv tõmme on päris: platvormimeeskonnad tahavad tsentraalset kontrolli ja puhast aruandlust, samal ajal kui tarnemeeskonnad pahandavad kõike, mis tundub jälgimisena või veel ühe väravana tarnimisel. Tooge tõendid, kes tegelikult kulu- ja süsinikuandmeid vaatab, kui sageli ja kas mõni õigeks mõõtmine või puhastus on sellest viimasel kvartalil järgnenud. Suure organisatsiooni jaoks, kus sajad meeskonnad varustavad sõltumatult, on vahe signaali, mida insenerid omavad, ja aruande, mida nad ignoreerivad, vahel vahe liituva kokkuhoiu ja liituva raiskamise vahel. Ettevõtte ja valitsuse seadetes pange ühikmajandus (kulu ja süsinik päringu, kliendi või juhtumi kohta) omavale meeskonnale ette, sest koondnumber kaitseb eelarvet, kuid ühiku numbrit muudab kavandiotsust.

5. **Millised teie töökoormused on tõeliselt paindlikud ajas või piirkonnas ja mida oleks vaja, et ajastada need sinna, kus võrk on puhtam?** Süsinikuteadlik ajastamine nihutab paindlikku tööd ajale ja kohale, kus elekter on madala süsinikuga, kuid see sobib ainult töödele, mis taluvad viivitust või ümberpaigutamist, seega esimene ülesanne on eraldada tõeliselt edasilükatav partiitöö kõigest kasutajale nähtavast või latentsusega seotust. Kompromiss on, et tööde liigutamine piirkondade vahel või tippvälistele akendele lisab inseneeriavaeva, andmeedastuskulu ja vahel andmeasukoha riski, mis võib kaaluda üles säästetud heite. Tooge kandidaatloend partii- ja analüütikatöödest, nende latentsustaluvus, nende andmeasukoha piirangud ja piirkondade süsinikumahukus, kus saate neid seaduslikult käitada. Ettevõtete jaoks on see tagasihoidlik optimeerimine õigeks mõõtmise peal, seega järjestage see kulualuste järele, mitte enne. Valitsuses võivad andmeasukoha ja suveräänsuse reeglid keelata kodanike andmete liigutamise üle piiride sõltumata võrgu puhtusest, seega on piirkonna valik õiguslik küsimus enne, kui see on süsinikuküsimus.

6. **Milliseid tõhususe ja kestlikkuse sihte olete seadnud ja kas need on kirjutatud nii, et nende saavutamine ei saa vaikselt töökindlust murda?** Sihid keskendavad vaeva, kuid jäme kulu- või süsinikueesmärk kutsub esile vale käitumise: meeskonnad alavarustavad, eemaldavad koondamise või lükkavad tööd edasi viisil, mis vahetab väikese kokkuhoiu suure intsidendi vastu. Pinge on ambitsioonika ülalt-alla numbri, mida juhtkond saab raporteerida, ja alt-üles sihi vahel, mis põhineb iga teenuse tegelikel SLO-del, seega tuleb need kaks ühitada, mitte peale suruda. Tooge oma praegused sihid, lähtetase, mille vastu neid mõõdetakse, ja töökindluse kaitsepiirded, mis takistavad optimeerimist lõikamast seda, mida teenus tõeliselt vajab. Suure organisatsiooni jaoks peavad koondsihid õiglaselt jaotuma meeskondadele, kelle töökoormused erinevad, seega ei tohiks kodanikule suunatud maksete teenus ja sisemine aruandlustöö kanda sama tõhususootust. Ettevõtte ja valitsuse kontekstides, kus kestlikkusnumbrid ilmuvad avalikes avalikustamistes, siduge iga raporteeritud number auditeeritava mõõtmismeetodiga, sest siht, mida te kontrolli all kaitsta ei saa, on kohustus, mitte saavutus.

## Sektori vaade

**Idufirma.** Kulu on stardirada, seega üks pärastlõuna märgistamist ja üks eelarvehäire võivad osta teile veel ühe kuu enne uut kapitali kaasamist. Jätke FinOpsi protsess ja süsinikuarvestus täielikult vahele; lihtsalt jälgige arvet, tapke tühjalt seisvad ressursid ja valige hallatud platvorm, mis skaleerub nulli, nii et maksate koormuse, mitte valmis seisva mahutavuse eest. Teie napim ressurss on inseneride tähelepanu, seega automatiseerige ilmne raiskamine ja liikuge edasi.

**Väikeettevõte.** Teil pole FinOpsi spetsialisti ja kitsas eelarve, seega toetuge kulutööriistadele, mida teie pilvepakkuja juba annab, mitte ostke pühendatud platvormi. Seadke igakuine eelarvehäire, lülitage sisse pakkuja õigeks mõõtmise soovitused ja eelistage hallatud ja serverita teenuseid, mis põimivad operatiivtõhususe hinda. Käsitlege kestlikkust madala süsinikuga piirkonna ja tõhusa vaikeväärtuse valimisena, mitte aruandlusprogrammina, mida peate mehitama.

**Suurettevõte.** Probleem on valitsemine paljude meeskondade üle: järjepidev märgistus, jagatud platvormikulude õiglane jaotus, kohustusallahindluste strateegia, mida koos omavad rahandus ja inseneeria, ning kulu ja süsinik, mis on esile toodud signaalidena, mida iga meeskond näeb. Standardiseerige tõhusad vaikeväärtused ja mõõtmismeetod, nii et sajad sõltumatud varustamisotsused ei liituks raiskamiseks, ning hallake pilvekulutust ja heidet portfellina sihtide, anomaaliahäirete ja läbipaistva aruandlusega, mitte kohalike optimeerimiste hajusana.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad iga valikut. Te kulutate maksumaksja raha ja olete sageli seotud nullnetomandaadiga, seega peate näitama nii fiskaalset ettevaatlikkust kui auditeeritud heitesaavutusi, mis tähendab ausat süsinikumõõtu, mis sisaldab sisseehitatud riistvaraheidet, mitte rohepesu. Andmeasukoha ja suveräänsuse reeglid võivad piirata, milliseid piirkondi saate kasutada sõltumata võrgu puhtusest, ning tõhususe ja heite mõõdikuid võib vaja olla avaldada avalikuks kontrolliks, seega valige mõõtmismeetodid, mida saate auditi all kaitsta.

## Näited

**Idufirma.** Algfaasi idufirma vaatab oma pilvearve kahekordistumist kahe kuuga ega suuda aru saada, miks. Üks asutaja kulutab pärastlõuna iga ressursi märgistamisele funktsiooni järgi ja lülitab sisse lihtsa eelarvehäire. Sildid paljastavad unustatud ettevalmistusklastri ja ülemõõtmelise andmebaasi, mis töötab ööpäev läbi öise töö jaoks. Klastri sulgemine ja töö viimine ajastatud tippvälisele käitamisele väiksemal instantsil lõikab arvet kolmandiku võrra, mis ostab meeskonnale veel kuu stardirada.

**Suurettevõte.** Rahvusvaheline jaemüüja suure, laialivalguva pilvemaastikuga püstitab FinOpsi praktika. See jõustab märgistuse, jaotab iga kulu tooteeskonnale ja toob kulutuse armatuurlaudadele, mida insenerid iga päev näevad. Aastaga eemaldab see tühjalt seisvad ressursid, mõõdab üle varustatud teenused õigeks ja ostab säästuplaanid püsivale baaskoormusele, lõigates pilvekulutust ligikaudu veerandi võrra. Seejärel ajastab see öised analüütika partiitööd käitamiseks madalama süsinikuga piirkondades ja tippvälistel aegadel, vähendades nii kulu kui heidet, ning raporteerib süsinikukokkuhoiu oma aastases kestlikkusaruandes.

**Riigisektor.** Valitsusasutus, mis käitab kodanike teenuseid riikliku nullnetomandaadi all, peab näitama nii fiskaalset ettevaatlikkust maksumaksja rahaga kui edusamme heitesihtide suunas. See mõõdab õigeks ja konsolideerib töökoormusi, seab andmete säilitamise poliitikad, mis viivad harva kasutatud kirjed külma, madala energiakuluga salvestusse, ning valib pilvepiirkonnad, mida toidab kõrge taastuvelektri osakaal. See mõõdab oma peamiste teenuste süsinikumahukust ja avaldab tõhususe ning heite mõõdikud avalikuks vastutuseks. Tõhusad vaikeväärtused ja iseteenindusarmatuurlauad lasevad kümnetel tarnemeeskondadel teha kestlikke valikuid ilma keskse kitsaskohata.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Tulu on siin ebatavaliselt otsene. FinOpsi optimeerimine vähendab distsiplineeritud vaevaga pilvekulutust tavaliselt viiendiku kuni kolmandiku võrra, kokkuhoid, mis läheb otse tulemusridadele või uue töö rahastamiseks. Süsiniku vähendamine kannab üha enam ka rahalist väärtust vältitud süsinikuhinnastamise, kestlikkusnõuetega lepingutele kvalifitseerumise ning vähenenud regulatiivse ja mainelise riski kaudu. Kuna tõhusus langetab kulu ja süsinikku korraga, tasub üks investeering nähtavusse ja õigeks mõõtmisse end ära mõlemas dimensioonis.

Omamise kogukulu peab arvestama kasutuselevõtu kulu: kulu- ja süsinikunähtavuse tööriistad, FinOpsi või platvormipersonal praktika käitamiseks ja inseneeriaaeg õigeks mõõtmiseks ning ümberarhitektuurimiseks. Need on kokkuhoiu kõrval tagasihoidlikud ja kahanevad, kui tõhusad vaikeväärtused põimitakse. Mitte-omaksvõtmise kulu liitub vaikselt: põgenevad pilvearved, mis kasvavad kiiremini kui äri, raiskamine, mis iial pinnale ei tule, sest keegi seda ei oma, ja kasvav regulatiivne, investori- ning mainerisk kestlikkuse osas. Juhtkonnale juhtumi esitamiseks esitage praegune kulutus ja selle kasvutrajektoor, hinnanguline raiskamine ja FinOpsi kasutuselevõtu võrdluskokkuhoid. Seejärel siduge see heite vähendamise ja vastavuse väärtusega. Raamistage kulu ja kestlikkus sama tõhususalgatusena, mida vaadeldakse kahe läätse kaudu, nii et äril ei ole vaja valida raha säästmise ja süsiniku lõikamise vahel.

## Antimustrid ja lõksud

- **Kulu omistamist pole.** Märgistamata, jaotamata kulutus tähendab, et keegi ei oma raiskamist ja keegi ei saa seda optimeerida.
- **Varusta-ja-unusta.** Ressursside ühekordne mõõtmine ja mitte iial ülevaatamine garanteerib triivi ülevarustamisse.
- **Ainult rahanduse FinOps.** Kulu käsitlemine tagakontori murena, mitte inseneeriasignaalina, ebaõnnestub, sest insenerid teevad otsuseid, mis kulutust juhivad.
- **[Rohepesu](https://en.wikipedia.org/wiki/Greenwashing).** Kestlikkuse väitmine ilma mõõtmiseta kutsub esile regulatiivse ja mainelise vastureaktsiooni.
- **Tõhusus töökindluse arvelt.** Nii agressiivne lõikamine, et teenused ebaõnnestuvad koormuse all, vahetab väikese kokkuhoiu suure intsidendi vastu.
- **Sisseehitatud süsiniku ignoreerimine.** Ainult töötamisenergiale keskendumine tühjalt seisva riistvara ülevarustamise ajal jätab märkamata tootmise jalajälje.
- **Bürokraatlikud väravad.** Rasked kinnitusprotsessid kulutuse jaoks aeglustavad tarnet ja tõukavad meeskondi valitsemisest mööda minema.

## Küpsusmudel

**Tase 1, algatamine.** Pilvekulud on igakuisel arvel üllatus. Märgistust, jaotust ega süsinikuteadlikkust ei ole ning varustamine on helde ja harva üle vaadatud. Raiskamine on nähtamatu, sest keegi seda ei oma, ja iga puhastus, mis juhtub, on reaktsioon arve šokile, mitte praktika.

**Tase 2, arendamine.** Põhiline kulunähtavus ja märgistus on olemas ning mõni õigeks mõõtmine ja tühjalt seisvate ressursside puhastamine toimub, kuid katvus ja rangus varieeruvad meeskondade vahel laialt. Mõned rühmad jälgivad oma kulutust ja proovivad madala süsinikuga piirkondi; teised ei tee kumbagi. Kestlikkust tunnistatakse, kuid ei mõõdeta, ja head harjumused sõltuvad üksikisiku algatusest, mitte jagatud ootusest.

**Tase 3, standardimine.** FinOpsi praktika on dokumenteeritud ja rakendatud organisatsiooni ulatuses: märgistus on jõustatud, jagatud kulud jaotatakse kokkulepitud meetodiga ning eelarved, prognoosid ja anomaaliahäired on standardsed. Kohustusallahindlused ja õigeks mõõtmine järgivad määratletud käsiraamatut ning süsinikku mõõdetakse suurte teenuste jaoks tunnustatud meetodiga, nagu Software Carbon Intensity spetsifikatsioon, piirkonna ja ajastamise valikuid arvestatakse järjepidevalt, mitte juhtumi kaupa.

**Tase 4, juhtimine.** Kulu ja süsinikku mõõdetakse ning kontrollitakse lähtetasemete vastu. Meeskonnad jälgivad ühikmajandust (kulu ja süsinik päringu, kliendi või juhtumi kohta), kasutusmäära sealhulgas tühja ja sisseehitatud süsiniku hinnanguid, kohustuskatvust baaskoormuse vastu ja prognoosi täpsust, kõike raporteerituna organisatsiooni sihtide vastu. Anomaaliad käivitavad uurimise, tõhusust ja SLO-järgimist vaadatakse üle koos, nii et optimeerimine ei õõnesta vaikselt töökindlust, ning varustamise jätkamise-või-mitte otsused tehakse nende andmete, mitte intuitsiooni põhjal.

**Tase 5, orkestreerimine.** Kulu ja süsinik on pidevad, omatud inseneeriasignaalid, mis on põimitud igapäevapraktikasse. Tõhusad vaikeväärtused, automatiseeritud õigeks mõõtmine ja süsinikuteadlik ajastamine on norm ning organisatsioon tasakaalustab oma maastikku pidevalt ümber, kui nõudlus, hinnad ja võrgu mahukus nihkuvad. Kulu, jõudlus ja töökindlus kaalutakse tahtlikult SLO-de kaudu, kestlikkusmõõdikud toidavad avalikku ja investoriaruandlust auditeeritavate meetoditega ning praktika kohandub, kui äri, turg ja regulatsioon arenevad.

## Arutelumõtted

- Kes peaks teie organisatsioonis pilvekulu omama: rahandus, keskne FinOpsi meeskond või inseneerimeeskonnad, kes ressursse varustavad?
- Kuidas omistate jagatud platvormikulud õiglaselt paljudele tarbivatele meeskondadele?
- Kus on õige tasakaal kulukokkuhoiu ning töökindluse või jõudluse vahel, mida selle saamiseks ohverdada võite?
- Kuidas mõõdaksite oma teenuste süsiniku jalajälge ja kui palju usaldate saadaolevaid andmeid?
- Millised teie töökoormused on piisavalt paindlikud süsinikuteadlikuks ajastamiseks ajas või piirkonnas?
- Kuidas seate tõhususe ja kestlikkuse sihte, mis meeskondi motiveerivad, ärgitamata riskantset alavarustamist?

## Põhijäreldused

- Pilv muutis kulu ja süsiniku inseneeriamuredeks; nähtavus ja omand on mõlema kontrolli alla saamise alus.
- FinOps töötab kolmes faasis: teavitage (nähtavus), optimeerige (õigeks mõõtmine ja allahindlus) ja käitage (põimimine praktikasse).
- Tõhus tarkvara säästab tavaliselt raha ja süsinikku koos, seega käsitlege neid ühe algatusena kahe läätsega.
- Vähendage süsinikku energiatõhususe, kõrgema riistvara kasutusmäära ja süsinikuteadliku ajastamise kaudu ajas ja kohas.
- Arhitektuur ja õigeks mõõtmine domineerivad pikaajalist kulu ja süsinikku; kavandage elastsust ja nullini skaleerimist.
- Tasakaalustage kulu, jõudlus ja töökindlus tahtlikult SLO-de abil ning valitsege kaitsepiirete, mitte väravatega.

## Viited ja lisalugemine

- J.R. Storment, Mike Fuller, *Cloud FinOps: Collaborative, Real-Time Cloud Financial Management*
- FinOps Foundation, *FinOps Framework* dokumentatsioon
- Green Software Foundation, *Principles of Green Software Engineering* ja *Software Carbon Intensity (SCI) Specification*
- Anne Currie, Sarah Hsu, Sara Bergman, *Building Green Software*
- Adrian Cockcroft, kirjutised pilvetõhususest ja kestlikkusest
- The Shift Project, *Lean ICT: Towards Digital Sobriety*
