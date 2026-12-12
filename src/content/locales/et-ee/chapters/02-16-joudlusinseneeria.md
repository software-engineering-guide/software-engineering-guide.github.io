# 2.16 Jõudlusinseneeria

## Ülevaade ja motivatsioon

Jõudlusinseneeria on käsitöö teha kood piisavalt kiireks, teadlikult, mõõtmise, mitte instinkti abil. See peatükk töötab koodi ja komponentide tasandil: funktsioonid, tsüklid, andmestruktuurid, päringud, mälueraldised ja see, kuidas üks teenus oma aega kulutab. See on kaaslane peatükile 3.5, mis käsitleb jõudlust süsteemi tasandil (väljaskaleerimine, koormusjaotus, võimsus ja vastupidavus). Kui süsteem on aeglane, küsib peatükk 3.5, mitu masinat on vaja; see peatükk küsib, miks üks masin üldse nii palju tööd teeb. Tavaliselt on vaja mõlemat ja koodi tasandi vaade on koht, kus üllatavalt palju kulu ja latentsust tegelikult peitub.

Suurtele meeskondadele loeb see distsipliin, sest jõudlus laguneb vaikselt. Ükski commit ei tee teenust aeglaseks, kuid tuhat väikest, millest igaüks lisab andmebaasikutse või piiramata tsükli, teevad. Ilma ühise meetodita jõudluse mõõtmiseks, eelarvestamiseks ja väravate seadmiseks avastate mädaniku alles siis, kui klient kaebab või käivitamine sulab. Meetod muudab jõudluse kangelaslikust tulekahju kustutamisest tavaliseks omaduseks, mida kaitsete.

Suurettevõtetele on jõudlus raha: kiirem kood tähendab vähem masinaid, väiksemaid pilvearveid ja võimet täita latentsuse [teenustaseme lepet](https://en.wikipedia.org/wiki/Service-level_agreement) (SLA) ilma üle varumata. Riigiasutustele on jõudlus ligipääs: vanas telefonis nõrga mobiiliühenduse kaudu laadiv leht on erinevus kodaniku toetustaotluse lõpuleviimise ja loobumise vahel. Avalikud süsteemid vajavad ka taasesitatavaid jõudlustestide tõendeid, sest hanke- ja järelevalveorganid paluvad arvud tõestada, mitte ainult kinnitada.

## Põhiprintsiibid

- **Mõõtke enne optimeerimist.** Pudelikael pole peaaegu kunagi seal, kus arvate. Profileerige, siis tegutsege.
- **Vältige enneaegset optimeerimist.** Donald Knuthi hoiatus kehtib: mittelugeva koodi optimeerimine maksab selgust ja ei osta midagi.
- **Määratlege „piisavalt kiire“ arvuna.** Sihi ja protsentiiliga jõudluseelarve muudab arvamuse läbis või kukkus.
- **Keskmised valetavad; protsentiilid räägivad tõtt.** Kasutajad tunnevad saba (p99), mitte keskmist.
- **Algoritmilised võidud ületavad mikrohäälestuse.** Parem keerukusklass jookseb ette igasugusest konstantteguri nutikusest.
- **Latentsus ja läbilaskevõime on erinevad eesmärgid.** Ühe parandamine võib teist halvendada; teadke, kumba ostate.
- **Testige jõudlust ausalt või üldse mitte.** Soojendus, dispersioon ja esinduslik koormus eraldavad päris arvud väljamõeldisest.
- **Seadke jõudlusele värav CI-s, jälgige seda tootmises.** Enne ühendamist tabatud taandarengud on odavad; kasutajate tabatud kallid.

## Soovitused

### Mõõtke kõigepealt ja profileerige enne, kui puudutate rida

Selle valdkonna vanim reegel on kõige rohkem eiratud: leidke pudelikael enne optimeerimist. Haarake [profileerija](https://en.wikipedia.org/wiki/Profiling_(computer_programming)) järele, tööriista järele, mis valimiga või instrumenteerides näitab, kus töötav programm aega ja mälu kulutab. Profileerige protsessorit (millised funktsioonid põletavad tsükleid), mälu ja eraldusi (mida eraldatakse ja kui sageli, sest eralduste vool veab prügikoristuse pause) ning sisendit-väljundit (ketta, võrgu või andmebaasi ootele kulunud aeg). [Leekgraafik](https://en.wikipedia.org/wiki/Flame_graph), virnastatud visualiseering, kus iga kast on funktsioon ja selle laius on kulunud aeg, teeb domineeriva kulu ühe pilguga ilmseks: otsige laiimaid kaste, mitte sügavaimaid virnu. Optimeerige kõigepealt suurim kulu, mõõtke uuesti ja lõpetage, kui jõuate eelarveni. See seostub peatüki 9.2 jälgitavuse tavadega, sest tootmisprofiil võidab iga sülearvutilt tehtud oletuse.

Hoiduge ka vastupidisest veast. Knuthi täielik rida ütleb, et enneaegne optimeerimine on paljude hädade juur, ja ta mõtles seda väikeste ebatõhususte kohta, mis ahvatlevad ohverdama loetavat koodi kujuteldava kiiruse nimel. Kirjutage kõigepealt selge versioon, mõõtke ja optimeerige ainult koodi, mille profileerija süüdistab.

### Määratlege jõudluseelarvetega, mida „piisavalt kiire“ tähendab

Kiirus pole voorus abstraktselt; see on siht, mille te kas tabate või mööda lasete. Seadke **jõudluseelarve**: konkreetne piir nagu „ostu vormistamise p99 latentsus alla 300 ms“ või „see lõpp-punkt eraldab päringu kohta alla 1 MB“. Siduge see millegagi, mida kasutajad või äri tunnevad, ja väljendage **protsentiilina**, mitte keskmisena, sest keskmine peidab aeglase saba, kus elavad päris kasutajad. Kui 1% päringutest võtab 5 sekundit, võib keskmine paista korras, samal ajal kui sisukas osa kliente kannatab. Eelarved annavad meeskonnale ühise vaieldamatu „valmis“ määratluse ja joone, mida taandareng nähtavalt ületab.

### Haarake algoritmilise tõhususe järele enne mikrooptimeerimist

Suurimad ja odavaimad võidud tulevad [algoritmilisest tõhususest](https://en.wikipedia.org/wiki/Algorithmic_efficiency) ehk sellest, kuidas töö kasvab sisendi kasvades, kirjeldatuna [suure O notatsiooniga](https://en.wikipedia.org/wiki/Big_O_notation) (viis kasvukiiruse klassifitseerimiseks, nii et O(n log n) sorteerimine skaleerub palju paremini kui O(n ruudus)). Pesastatud tsükkel, mis on kümne elemendi juures nähtamatu, muutub kümne tuhande juures katastroofiks. Enne kuuma funktsiooni käsitsi häälestamist küsige, kas see teeb põhimõtteliselt liiga palju tööd: juhuslik N+1 päring, lineaarne skaneering, mis peaks olema räsiotsing, või korduv töö, mida saaks meelde jätta. See seostub peatüki 2.13 algoritmiliste alustega. Ükski konstantteguri häälestus ei päästa valet keerukusklassi.

### Eristage latentsust läbilaskevõimest ja austage saba

**Latentsus** on aeg, mille üks operatsioon võtab; **läbilaskevõime** on, mitu operatsiooni lõpeb ajaühikus. Need pole sama eesmärk ja ühe optimeerimine võib teist kahjustada. Pakettimine parandab läbilaskevõimet, kuid lisab latentsust paketi esimesele elemendile; paralleelsete töötajate lisamine tõstab läbilaskevõimet, kuid võib konkureerimise kaudu halvendada saba latentsust. Otsustage, kumba kasutajad tegelikult vajavad. Ja jälgige alati saba: p95 ja p99 latentsust, aeglaseimaid 5% ja 1% päringutest, sest suures mahus teeb kasutaja palju päringuid ja tabab saba sageli. Teatage protsentiile, häirige nende põhjal ja eelarvestage neid.

### Teadke paralleelsuse piire

Paralleliseerides pidage meeles [Amdahli seadust](https://en.wikipedia.org/wiki/Amdahl%27s_law): protsessorite lisamise kiirendust piirab töö osa, mis peab käima järjestikku. Kui 10% tööst on olemuslikult järjestikune, ei vii ükski tuumade arv teid üle 10-kordse kiirenduse. Samaaegsus (töö struktureerimine nii, et ülesanded saavad iseseisvalt edeneda) ja paralleelsus (nende tegelik üheaegne täitmine) lisavad päris keerukust, võidujooksudest koordineerimise üldkuluni. Mõõtke järjestikune osa enne, kui eeldate, et rohkem lõimi päästab teid, ja olge aus, et lihtsaim korrektne versioon on sageli piisavalt kiire.

### Kasutage vahemälu ja andmete lokaalsust ning austage nende hinda

[Vahemälu](https://en.wikipedia.org/wiki/Cache_(computing)), kiire hoidla hiljutistele või kallilt arvutatud tulemustele, on võimsaim jõudlustööriist ja ka ohtlikuim. Phil Karltoni terav märkus, et arvutiteaduses on kaks rasket probleemi, vahemälu tühistamine ja asjade nimetamine, on hoiatus: aegunud vahemälu annab valesid vastuseid ja tühistamise loogikas sigivad peened vead. Kasutage vahemälu teadlikult, seadke aegumised ja teadke oma korrektsuse lugu enne tabamuse määra optimeerimist. Madalaimal tasemel kasutab [viidete lokaalsus](https://en.wikipedia.org/wiki/Locality_of_reference), koos kasutatavate andmete hoidmine mälus lähestikku, ära protsessori vahemälu hierarhiat ja võib teha koodi mitu korda kiiremaks ilma algoritmilise muudatuseta, muutes vahemälu möödalaskmised tabamusteks. Seepärast võidavad külgnevad massiivid viitadejälitusstruktuurid. See ristub peatüki 3.4 andmepaigutuse valikutega.

### Testige jõudlust ausalt ja umbusaldage mikroteste

Valetav jõudlustest on halvem kui puuduv, sest annab vale kindluse. Soojendage enne mõõtmist, et mõõdaksite püsiseisundi käitumist, mitte ühekordset käivitamist ja täppiskompileerimist. Käivitage palju kordi ja teatage dispersioon, mitte üks õnnelik arv. Kasutage esinduslikku koormust realistlike andmemahtude ja jaotustega, sest mikrotest mängusisendil mõõdab sageli kompilaatori võimet teie test kustutada, mitte koodi tegelikku kiirust. Hoiduge klassikalistest lõksudest: väärtus, mille optimeerija tõestab kasutamata ja eemaldab, tsükkel, mille käituskeskkond välja tõstab, või vahemälu, mis on testis soe ja tootmises külm. Kahtluse korral mõõtke kogu tee, mitte eraldatud funktsiooni.

### Seadke jõudlusele värav CI-s ja jälgige seda tootmises

Tehke jõudlusest omadus, mida torustik kaitseb. Lisage jõudlustestid peatüki 2.4 strateegiasse regressioonivärvadega, mis kukutavad ehituse, kui võtmetest või eelarve halveneb üle läve. See tabab aeglase hiilimise enne ühendamist. Seejärel sulgege tsükkel tootmises peatüki 9.2 telemeetriaga: jälgige päris latentsuse protsentiile, eralduste määrasid ja aeglaseid päringuid eelarvete suhtes, sest tootmisliiklus leiab juhtumid, mida teie testid kunagi ette ei kujutanud.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| Optimeerida kohe intuitsiooni järgi | Tundub produktiivne; aeg-ajalt õnnelik võit | Häälestab tavaliselt valet koodi; lisab keerukust ilma kasuta |
| Kõigepealt mõõta, siis optimeerida | Sihib päris pudelikaela; tõenditel põhinev | Nõuab tööriistu ja distsipliini; alustamine aeglasem |
| Vahemälu | Suured latentsuse ja läbilaskevõime võidud | Tühistamisvead; aegunud andmed; mälukulu |
| Rohkem paralleelsust | Suurem läbilaskevõime paralleelsel tööl | Amdahli lagi; konkureerimine; samaaegsusvead |
| Mikrooptimeerimine | Pigistab konstanttegureid | Väike lagi; kahjustab loetavust; sageli müra |
| Algoritmiline parandus | Võidud skaleeruvad sisendi suurusega | Nõuab analüüsi; vahel suurem ümberkirjutus |
| CI jõudlusväravad | Peatab taandarengud vara ja odavalt | Ebastabiilsed testid õõnestavad usaldust; vajab stabiilset keskkonda |

Keskne pinge on vaev tasu vastu ja lahendus on mõõtmine. Jõudlustöö tulu väheneb järsult: esimene profiilil põhinev parandus võib latentsuse poolitada, kümnes koorida protsendi, kahekordistades koodi keerukust. Lahendate selle, keeldudes optimeerimast ilma arvuta käes ja tabatava eelarveta. Mõõtke, et leida tegemist väärt parandus, ja lõpetage hetkel, mil olete eelarve alla saanud, mitte kiiruse pärast edasi tormamata.

## Küsimused meeskonnaga arutamiseks

1. **Kas teil on kriitiliste teede jaoks kirjalik jõudluseelarve ja kas see on väljendatud protsentiilina?** Paljudel meeskondadel on ähmane tunne, et asjad peaksid olema „kiired“, kuid puudub arv, mille vastu keegi saaks läbi kukkuda, mis tähendab, et jõudlus pole kellegi töö, kuni see katki läheb. Eelarve nagu „p99 alla 300 ms“ teeb sihi konkreetseks, annab ülevaatajatele midagi jõustada ja muudab taandarengu nähtavaks sündmuseks, mitte aeglaseks libisemiseks. See loeb kõige rohkem suurtes meeskondades, kus latentsus hiilib sisse paljude käte kaudu ja ükski autor ei näe liituvat kulu. Tooge praegused latentsusandmed ja küsige, kas teatate keskmisi, mis meelitavad, või protsentiile, mis räägivad tõtt. Kui te ei oska öelda arvuna, mida „piisavalt kiire“ tähendab, on see esimene parandatav asi.

2. **Kui viimati midagi optimeerisite, kas profileerija ütles, kuhu vaadata, või oletasite?** Pudelikael on tuntult kuskil mujal, kui kogenud insenerid ootavad, ning vale koodi häälestamisele kulunud aeg on kaotatud kaks korda, töös ja lisatud keerukuses. Kõigepealt profileeriv kultuur kulutab vaeva seal, kus see tasub, ja jätab selge koodi rahule. Paluge meeskonnal meenutada kolme viimast jõudlusparandust ja kas igaüks algas mõõtmisest või aimdusest. Kaaluge, kas saate profileerida tootmises või realistlikus lavastuskeskkonnas, sest sülearvuti profiil võib rängalt eksitada. Vastus näitab, kas teie jõudlustöö on inseneeria või pärimus.

3. **Mis takistab täna jõudluse taandarengul tootmisse jõudmast?** Kasvavas meeskonnas on aus vastus sageli „kliendi kaebus“, mis tähendab, et kasutajad on teie regressioonitest. CI värav, mis kukutab ehituse jõudlustesti või eelarve halvenemisel, tabab probleemi, kuni parandamine on odav ja autor mäletab veel muudatust. Arutage, kas testid on piisavalt stabiilsed värava jaoks, sest hunti karjuvat ebastabiilset jõudlustesti eiratakse või lülitatakse välja. Rääkige ka sellest, mida tootmises jälgite, sest mõned taandarengud ilmuvad ainult päris liikluse ja andmetega. Eesmärk on teha jõudlusest omadus, mida süsteem kaitseb automaatselt, mitte mida intsidendis uuesti avastate.

4. **Kas optimeerite igal kriitilisel teel latentsust või läbilaskevõimet ja kas keegi on selle valiku kirja pannud?** Need on erinevad eesmärgid, mis tõmbavad vastassuunas: pakettimine ja paralleelsed töötajad tõstavad läbilaskevõimet, kuid võivad üksikpäringutele latentsust lisada, nii et instinkti järgi optimeeriv meeskond ostab sageli vale telje ja paneb kasutajad ootama, et säästa masinaaega, millest kellelgi puudu polnud. Suures meeskonnas oht paljuneb, sest üks rühm häälestab ühist teenust massiläbilaskele, teine aga sõltub sellest interaktiivse latentsuse osas ning kumbki ei tea teise sihti. Tooge iga tee tegelik kasutusmuster (interaktiivne päring versus taustapakett), praegune protsentiili latentsus ja vajalik püsiv läbilaskevõime ning otsustage telg selgelt, mitte ärge laske vaikeväärtusel tekkida. SLA all oleva ettevõtte või riikliku süsteemi puhul nimetage, millise mõõdiku vastu lepe on kirjutatud, sest mõõtmata telje optimeerimine võib rikkuda lepingu, samal ajal kui armatuurlauad paistavad terved.

5. **Kuidas teate, et teie jõudlustestid mõõdavad päris tööd, mitte ei kustuta optimeerija testi?** Valetav test on halvem kui puuduv, sest annab meeskonnale vale kindluse ja siis läheb taandareng siiski läbi. Meeskonnad teatavad rutiinselt üheainsa õnneliku arvu külmalt käigult mängusisendil, mis mõõdab käivitamist, täppiskompileerimist ja kompilaatori võimet kasutamata koodi eemaldada, mitte kasutajate tegelikult kohatavat käitumist. Tooge näidistest ja uurige seda: kas see soojendab, käivitab palju kordi, teatab dispersiooni, kasutab esinduslikke andmemahte ja jaotusi ning takistab surnud koodi kõrvaldamist oma tulemusele. Konkureeriv tõmme on, et ausaid teste on aeglasem kirjutada ja käitada kui kiireid mikroteste, seega leppige kokku, kus on odavad lähendused vastuvõetavad ja kus nõuate rangust. Avalikus või reguleeritud keskkonnas, kus hanke- ja järelevalveorganid paluvad arve taasesitada, jäädvustage tulemuse kõrval seade, koormus ja keskkond, et väidet saaks kontrollida, mitte ainult kinnitada.

6. **Kui jõudlustöö konkureerib funktsioonidega samade inseneride pärast, kuidas otsustate ja kellel on eelarvevolitus?** Jõudluse tulu väheneb järsult, nii et esimene profiilil põhinev parandus võib latentsuse poolitada ja kümnes koorida protsendi kahekordse koodi keerukuse hinnaga, ning reeglita võidab valjuhäälseim või lähim tähtaeg. Vastukaalud on päris: parandamata jõudlusvõlg liitub vaikselt ja muutub tagantjärele lisamiseks kallimaks, kuid eelarve ületamise jahtimine näljutab teekaarti ja lisab tulevast tööd aeglustavat keerukust. Tooge iga kriitilise tee eelarve praegune seis, praeguse olukorra hinnanguline kulu masinates või kaotatud konversioonis ja järgmise optimeerimise piirtasu, nii et kompromiss tehakse tõendite, mitte surve põhjal. Suure ettevõtte või riikliku programmi puhul nimetage, kes omab jõudluseelarvet ja kes saab selle vastu inseneeriaaega kulutada, sest siht, mille kaitsmise eest keegi ei vastuta, erodeerub vaikselt.

## Sektori vaade

**Idufirma.** Tarnekiirus võidab protsessi, seega hoiduge ümberkirjutustest ja suurejoonelistest jõudlusraamistikest. Veetke üks pärastlõuna profileerijaga teel, mille üle kasutajad tegelikult kurdavad, parandage suurim kulu (sageli N+1 päring või juhuslik lineaarne skaneering) ja lisage CI-sse üks kerge protsentiilieelarve, et võit ei saaks vaikselt taandareneda. Hoidke süvaoptimeerimine hetkeks, mil päris arv, mitte aimdus, ütleb, et kood on liiga aeglane.

**Väikeettevõte.** Kui pole jõudlusspetsialisti ja eelarve on kitsas, toetuge juba makstud tööriistadele: käituskeskkonna profileerijale, majutuse armatuurlaua latentsuse protsentiilidele ja andmebaasi sisseehitatud päringuanalüsaatorile. Seadke üks-kaks selget eelarvet, mis on seotud millegagi, mida kliendid tunnevad, nagu lehe laadimise või ostu vormistamise aeg, ja käsitlege rikkumist signaalina osta kiirem tase või parandada halvim päring, mitte käivitada häälestusprojekti, mida te ei saa mehitada.

**Suurettevõte.** Masinapargi mahus on jõudlus otsene kulu, seega juhtige seda ühise distsipliinina: standardsed profileerimistööriistad, ärimõõdikutega seotud protsentiilieelarved ja järjepidevalt rakendatud CI regressiooniväravad, et ühegi meeskonna aeglane hiilimine ei paisutaks kogu pilvearvet. Jälgige teenuste lõikes latentsust, eraldusi ja läbilaskevõimet lähtetasemete suhtes ning hoidke taasesitatavaid jõudlustestide tõendeid, sest 30% protsessori vähenemine suurel pargil on korduv sääst, mida tasub auditeerida ja kaitsta SLA trahvide eest.

**Riigisektor.** Jõudlus on ligipääsu garantii: vanas telefonis nõrga ühenduse kaudu laadiv leht otsustab, kas kodanik viib toetustaotluse lõpule. Seadke selged eelarved realistlike madala võimsusega seadmete ja piiratud võrkude suhtes ning avaldage taasesitatavad jõudlustestide tulemused, mis jäädvustavad seadme, võrgu ja koormuse, et hanke- ja järelevalveorganid saaksid arve kontrollida, mitte neid usu peale võtta. Eelistage läbipaistvat auditeeritavat mõõtmist tarnija kinnitustele ja nõudke tarnijatelt samu taasesitatavaid tõendeid.

## Näited

**Idufirma.** Väike SaaS meeskond märkab, et armatuurlaud tundub loid, ja on kiusatud see kiiremas raamistikus uuesti kirjutama. Selle asemel veedetakse pärastlõuna profileerija ja leekgraafikuga, mis näitab, et 70% päringu ajast on üks lõpp-punkt, mis teeb andmebaasipäringu iga rea kohta, klassikaline N+1 muster. See asendatakse ühe pakettpäringuga, latentsus langeb 1,2 sekundilt 90 millisekundile ja kergesse CI jõudlustesti lisatakse p99 eelarve 200 ms, et parandus ei saaks vaikselt taandareneda. Ümberkirjutust pole, üks pärastlõuna, kümnekordne võit.

**Suurettevõte.** Jaemüügiplatvorm käitab tuhandeid eksemplare ja pilvearves domineerib üks soovitusteenus. Profileerimiskampaania leiab raske eralduste voolu, mis põhjustab sagedasi prügikoristuse pause, ja kehva tabamuse määraga vahemälu. Andmestruktuuride häälestamine lokaalsuse jaoks ja vahemälu võtmete parandamine lõikab päringu protsessorikulu 40%, mis laseb meeskonnal käitada sama liiklust 40% vähemal masinal. Sääst tasub inseneeriavaeva nädalatega ning aeg-ajalt rikutud p99 latentsuse SLA püsib nüüd mugavalt, vältides lepingulisi trahve.

**Riigisektor.** Riiklik maksuamet peab teenindama kodanikke vanadel seadmetel ja aeglastel maapiirkonna ühendustel. Meeskond seab selge eelarve: deklaratsiooni leht peab muutuma interaktiivseks alla 3 sekundiga madala võimsusega telefonis piiratud 3G profiiliga. Lehte profileeritakse, interaktiivsust blokeerivat tööd kärbitakse ja avaldatakse taasesitatavad jõudlustestide tulemused, mis jäädvustavad seadme, võrgu ja koormuse, et järelevalveorganid ja ligipääsetavuse audiitorid saaksid väidet kontrollida, mitte usu peale võtta. Jõudlus pole siin kuluhoob, vaid ligipääsu garantii, mis hoiab teenuse kõigile kasutatavana.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Jõudlusinseneeria tasuvus ilmneb kolmes raamatupidamises. Esimene on taristukulu: kiirem kood teeb sama tööd vähematel masinatel ja suure pargi puhul on 30% protsessori vähenemine otsene korduv sääst, mis varjutab ühekordse inseneeriavaeva. Teine on tulu ja rahulolu: latentsus korreleerub konversiooni, loobumise ja kasutajate usaldusega, nii et saba lühendamine on kasvuhoob, mitte ainult hügieeniülesanne. Kolmas on välditud risk: SLA rikkumine kannab trahve ja koormuse all sulav käivitamine mainekahju ja tulekahjude kustutamise kulu.

Omamise kogukulu on tagasihoidlik ja koondub algusesse. Investeerite profileerimistööriistadesse, stabiilsesse jõudlustestide keskkonda ja CI väravatesse, pluss distsipliini eelarveid kirjutada ja profiile lugeda. Suurem varjatud kulu on alternatiiv: jõudlusvõlg liitub vaikselt ning aeglasesse süsteemi pärast käivitamist kiiruse tagantjärele lisamine on palju kallim kui selle pidev kaitsmine. Esitage juhtkonnale argument nende omaenda ühikutes. Tõlkige latentsus konversiooni või kodanike lõpetamise määradeks, protsessor kuiseks pilvekuluks ja regressioonivärav välditud intsidentideks. Tugevaim argument on, et jõudlust on odav commit'i kaupa kaitsta ja laastavalt kallis pärast mädanemist taastada.

## Antimustrid ja lõksud

- **Optimeerimine profileerimata.** Koodi häälestamine, mis pole pudelikael, samal ajal kui päris kulu jääb puutumata.
- **Enneaegne optimeerimine.** Selguse ohverdamine kujuteldava kiiruse nimel, mida profileerija poleks kunagi märganud.
- **Keskmiste teatamine.** Valusa saba peitmine mugava keskmise taha; kasutajad tunnevad p99-t, mitte keskmist.
- **Mikrotestide teater.** Arvud mängukoormusest, mille optimeerija poolenisti kustutas, ilma soojenduse ja dispersiooni teatamiseta.
- **Vahemälu ilma tühistamise loota.** Tabamuse määra jahtimine, serveerides aegunud või valesid andmeid.
- **Eeldus, et rohkem lõimi aitab.** Amdahli seaduse ja järjestikuse osa eiramine ning seejärel konkureerimisse uppumine.
- **Regressioonivärava puudumine.** Kasutajatel lastakse olla jõudlustest, sest miski CI-s ei valva eelarvet.
- **Vale telje optimeerimine.** Läbilaskevõime ostmine pakettimisega, kui kasutajad vajasid väikest latentsust, või vastupidi.

## Küpsusmudel

- **Tase 1, algatamine:** jõudlusega tegeletakse ainult siis, kui midagi katki läheb. Eelarveid, profileerimise harjumust ega jõudlusteste pole. Optimeerimine on intuitsioonil põhinev oletamine ja ainsad teatatavad mõõdikud on keskmised.
- **Tase 2, arendamine:** mõned meeskonnad profileerivad intsidentide ajal ja hoiavad paari jõudlustesti, kuid praktika on ebajärjekindel ja sõltub üksikisikute entusiasmist. Eelarveid on mitteametlikult ühel-kahel kriitilisel teel ja protsentiilid ilmuvad mõnel armatuurlaual, kuid miski ei väravda taandarengut enne tarnimist ja iga meeskond leiutab lähenemise uuesti.
- **Tase 3, standardimine:** kriitilistel teedel on kirjalikud protsentiilieelarved ja profileerimine on dokumenteeritud oodatav esimene samm enne optimeerimist. CI sisaldab regressiooniväravatega jõudlusteste, ausa testimise reeglid (soojendus, dispersioon, esinduslikud andmed) on kirja pandud ja jõustatud kogu organisatsioonis ning iga meeskond järgib sama meetodit, mitte oma.
- **Tase 4, juhtimine:** organisatsioon mõõdab jõudlust juhitud omadusena. Latentsuse protsentiile, läbilaskevõimet, eralduste määra ja aeglaste päringute arvu jälgitakse selgete lähtetasemete suhtes tootmises ja CI-s, taandarenguid kvantifitseeritakse lävede, mitte vaidluse põhjal ning eelarved on seotud ärimõõdikutega nagu konversioon või pilvekulu, nii et rikkumine käivitab andmetel põhineva otsuse. Jõudlustestide tõendid on taasesitatavad ja jäädvustatud koos seadme, koormuse ja keskkonnaga auditi jaoks.
- **Tase 5, orkestreerimine:** jõudlust täiustatakse pidevalt ja see on organisatsioonis lõimitud. Eelarved, profileerimine, aus testimine ja leekgraafikute analüüs on rutiinsed oskused, regressiooniväravad on stabiilsed ja usaldatud ning tootmise ja CI andmed sulgevad tsükli automaatselt. Organisatsioon kohandab eelarveid liikluse, riistvara ja äriprioriteetide nihkudes, tasakaalustab pingutust suurima tasuga teede suunas ja kaitseb jõudlust püsiva omadusena, mitte perioodilise kampaaniana.

## Arutelumõtted

1. Millistel kriitilistel teedel on täna kirjalik protsentiilipõhine eelarve ja millised on kaitstud ainult lootusega?
2. Millal profileerija teid viimati üllatas ja mida see õpetas selle kohta, kus eeldate aega kuluvat?
3. Kas teie jõudlustestid soojendavad, teatavad dispersiooni ja kasutavad esinduslikke andmeid või mõõdavad nad optimeerijat?
4. Kus kulutate masinaid, et katta koodi, mida profileerimiskampaania saaks odavamaks teha?
5. Mis on teie kõige paralleelsema koormuse järjestikune osa ja kas Amdahli seadus piirab jahitud kiirendust?
6. Kui kaaslane ühendaks muudatuse, mis kahekordistaks p99 latentsuse, kui kaua läheks, kuni keegi märkab, ja kuidas?

## Põhijäreldused

- Mõõtke enne optimeerimist; pudelikael on harva seal, kus arvate, ja enneaegne optimeerimine maksab selgust ilma kasuta.
- Määratlege „piisavalt kiire“ protsentiilieelarvena, sest keskmised peidavad saba, kus elavad päris kasutajad.
- Eelistage algoritmilisi võite (parem suure O klass) mikrohäälestusele ja teadke, kas vajate latentsust või läbilaskevõimet.
- Austage paralleelsuse piire (Amdahli seadus) ja vahemälu ohte (tühistamine ja aegumine).
- Testige ausalt soojenduse, dispersiooni ja esinduslike koormustega ning umbusaldage mikroteste.
- Seadke jõudlusele värav CI-s (peatükk 2.4) ja jälgige seda tootmises (peatükk 9.2); täiendage peatüki 3.5 süsteemi tasandi vaadet.
- Jõudlus on ettevõtetele kulu, valitsustele ligipääs ning seda on odav pidevalt kaitsta, kuid kallis tagantjärele lisada.

## Viited ja lisalugemine

- Brendan Gregg, *Systems Performance: Enterprise and the Cloud* (profileerimine, leekgraafikud ja meetod).
- Brendan Gregg, *BPF Performance Tools* (praktiline jälgitavus ja profileerimine Linuxis).
- Donald E. Knuth, „Structured Programming with go to Statements“ (*ACM Computing Surveys*, 1974): enneaegse optimeerimise tarkusetera allikas.
- Donald E. Knuth, *The Art of Computer Programming* (algoritmiline analüüs ja keerukus).
- Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest ja Clifford Stein, *Introduction to Algorithms* (suur O ja algoritmiline tõhusus).
- Gene M. Amdahl, „Validity of the Single Processor Approach to Achieving Large-Scale Computing Capabilities“ (1967): Amdahli seaduse päritolu.
- Ulrich Drepper, „What Every Programmer Should Know About Memory“ (mälu hierarhia ja andmete lokaalsus).
- Martin Kleppmann, *Designing Data-Intensive Applications* (latentsus, läbilaskevõime ja saba käitumine süsteemides).
- Aleksey Shipilev, „JMH and the pitfalls of microbenchmarking“ (aus testimise tava hallatud käituskeskkondades).
- Ilya Grigorik, *High Performance Browser Networking* (kliendipoolne ja võrgu jõudlus väikese ribalaiusega kasutajatele).
