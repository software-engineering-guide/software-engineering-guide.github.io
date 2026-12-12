# 9.1 Töökindlusinseneeria (SRE)

## Ülevaade ja motivatsioon

[Töökindlusinseneeria](https://en.wikipedia.org/wiki/Site_reliability_engineering) (SRE) rakendab tarkvarainseneeria praktikaid tootmissüsteemide käitamisele. Selle asemel et käsitleda operatsioone käsitsi, piletipõhise tööna, mis on arendusest eraldatud, käsitleb SRE töökindlust inseneeriaprobleemina, mille lahendate koodi, mõõtmise ja selgete teenuseeesmärkidega. Põhiidee, mille Google on populariseerinud, kuid mis on nüüd laialt levinud, on lihtne: inimesed, kes hoiavad süsteeme töös, peaksid kulutama suurema osa oma ajast automatiseerimise ehitamisele ja süsteemide täiustamisele, mitte samade rikete kustutamisele käsitsi ikka ja jälle.

Suurte meeskondade jaoks loeb see, sest mastaap tõstab nii töökindluse väärtust kui ka selle valesti tegemise hinda. Kui üks teenus toetab miljoneid kasutajaid või tuhandeid sisemisi tarbijaid, tähendab tunni pikkune seisak kaotatud tulu, ärajäänud tehinguid ja õõnestatud usaldust. Käsitsi operatsioonid, mis töötavad hästi käputäie serveri puhul, lagunevad sadade teenuste ja [pideva juurutamise](https://en.wikipedia.org/wiki/Continuous_deployment) all. SRE annab teile jagatud keele töökindluse jaoks, viisi teha kompromiss funktsioonide tarnimise ja asjade stabiilsena hoidmise vahel selgesõnaliseks ning viisi seda joont järjepidevalt hoida üle paljude meeskondade.

Ettevõtte ja valitsuse kontekstid lisavad täiendavat kaalu. Reguleeritud tööstused, nagu pangandus, tervishoid ja avalikud teenused, kannavad sageli õiguslikke või lepingulisi käideldavuskohustusi, auditinõudeid ja vähe sallivust katkestuste vastu, mis mõjutavad kodanikke või ohutust. Valitsuse digiteenused avaldavad üha enam oma töökindlussihte ja jõudlusandmeid avalikult. SRE annab teile range, tõenditel põhineva viisi määratleda, mida tähendab „piisavalt töökindel“, seda ausalt mõõta ning kaitsta inseneeriaprioriteete juhtkonna ja järelevalveasutuste ees andmetega, mitte arvamusega.

*Vt ka:* peatükk 9.2 (jälgitavus ja seire), peatükk 9.3 (intsidendihaldus) ja peatükk 3.5 (skaleeritavus, jõudlus ja vastupidavus).

## Põhiprintsiibid

- **Töökindlus on kõige olulisem funktsioon.** Süsteem, mis ei tööta, on väärtusetu, olenemata sellest, kui palju funktsioone sellel on, kuid täiuslik töökindlus ei ole ei saavutatav ega oma kulu väärt.
- **Määratlege töökindlus mõõdetavate eesmärkidega.** Teenusetaseme indikaatorid (SLI-d), eesmärgid (SLO-d) ja lepingud (SLA-d) muudavad ebamäärased ootused numbriteks, milles kõik saavad kokku leppida.
- **100 protsenti on vale siht.** Kasutajad ei erista väga töökindlat süsteemi täiesti töökindlast, seega sihtige „piisavalt töökindlat“ ja kulutage ülejäänud eelarve kiirusele.
- **Veaeelarved joondavad stiimuleid.** Vahe SLO ja 100 protsendi vahel on riskieelarve, mida arendajad ja operaatorid jagavad, asendades vaidlused aritmeetikaga.
- **Tüütu töö on vaenlane.** Korduvat, käsitsi, automatiseeritavat operatiivtööd tuleks mõõta, piirata ja süstemaatiliselt kõrvaldada.
- **Automatiseerige tahtlikult.** Automatiseerimine on viis, kuidas väike meeskond käitab suurt süsteemi; sellesse investeerimine on esmajärgu inseneeriategevus.
- **Süüdistamata õppimine.** Rikkeid käsitletakse võimalustena parandada süsteeme ja protsesse, mitte karistada üksikisikuid.

## Soovitused

### Määratlege SLI-d, SLO-d ja SLA-d tahtlikult

Alustage kasutaja vaatenurgast. **[Teenusetaseme indikaator](https://en.wikipedia.org/wiki/Service-level_indicator)** on teenuse käitumise kvantitatiivne mõõt, näiteks alla 300 millisekundiga serveeritud päringute osa või edukate vastuste murdosa. Valige väike arv SLI-sid, mis tõeliselt peegeldavad kasutajate rahulolu: käideldavus, latentsus, õigsus ja värskus on levinumad. **[Teenusetaseme eesmärk](https://en.wikipedia.org/wiki/Service-level_objective)** on SLI sihtväärtus või vahemik, näiteks „99,9 protsenti päringutest õnnestub libiseva 28-päevase akna jooksul“. **[Teenusetaseme leping](https://en.wikipedia.org/wiki/Service-level_agreement)** on leping tagajärgedega (tagasimaksed, trahvid), mis on seotud lubatud tasemega. Hoidke oma SLO-d rangemana kui SLA-d, nii et saate hoiatuse enne kohustuse rikkumist. Avaldage oma SLO-d, vaadake need üle kord kvartalis ja käsitlege neid elavate dokumentidena, mis karmistuvad või lõdvenevad, kui õpite.

### Võtke kasutusele veaeelarved ja jõustage need

Veaeelarve on `100% miinus SLO`. Kui teie SLO on 99,9 protsenti, on teie eelarve 0,1 protsenti ebatöökindlust akna kohta, ligikaudu 43 minutit kuus. Kulutage seda planeeritud riskile: agressiivsed väljalasked, eksperimendid ja kontrollitud rikketestid. Kui eelarve on terve, saavad meeskonnad kiiresti tarnida. Kui see saab otsa, peaks poliitika automaatselt nihutama prioriteedid töökindlustööle ja peatama riskantsed muudatused, kuni süsteem taastub. Veaeelarve jõud on, et lepite selles ette kokku, nii et see võtab emotsiooni ja poliitika katkestuse hetkest ära.

### Mõõtke ja vähendage tüütut tööd

Tüütu töö on operatiivtöö, mis on käsitsi, korduv, automatiseeritav, taktikaline ja kasvab süsteemiga sammu. Jälgige tüütule tööle kulutatud SRE aja protsenti ja seadke lagi, tavaliselt umbes 50 protsenti, nii et vähemalt pool teie inseneeriajast läheb vastupidavatele täiustustele. Hoidke tüütu töö vähendamise projektide tööjääki, seadke prioriteedid sageduse korrutatud kuluga ja tähistage korduva ülesande hävitamist sama palju kui uue funktsiooni tarnimist. **Automatiseerimismandaat** teeb selle selgesõnaliseks: iga käsitsi protseduur, mida sooritate rohkem kui kindel arv kordi, muutub automatiseerimise või iseteenindustööriistade kandidaadiks.

### Planeerige mahutavust ja prognoosige nõudlust

Modelleerige oodatavat koormust ajalooliste trendide, planeeritud käivituste ja ärihinnangute põhjal. Kombineerige orgaanilise kasvu prognoosid ühekordsete sündmustega, nagu turunduskampaaniad, maksutähtajad või toetuste registreerimisperioodid, mis loevad valitsuses palju. Hoidke varu üle tipu, koormustestige oma eelduste kontrollimiseks ja automatiseerige skaleerimist, kus saate, hoides samal ajal inimese poolt üle vaadatud [mahutavuse plaani](https://en.wikipedia.org/wiki/Capacity_planning) suurte kohustuste jaoks. Jälgige varustamise etteaegu, nii et puudujääk ei tabaks teid kunagi ootamatult.

### Käsitlege töökindlust funktsioonina päris kuluga

Iga lisa „üheksa“ käideldavuses maksab tavaliselt palju rohkem koondamise, testimise ja operatiivse keerukuse osas kui eelmine. Tehke üheksate kulu selgesõnaliseks, nii et tooteomanikud valivad sihi avatud silmadega. Kavandage sujuvaks degradeerumiseks, nii et osalised rikked annavad vähendatud teenuse, mitte täieliku katkestuse. Investeerige koondamisse ja tõrkesiirdesse proportsionaalselt SLO-ga, mitte ühtlaselt iga komponendi üle.

### Valige SRE organisatsioonimudel

Ühte õiget struktuuri ei ole. **Tsentraliseeritud** SRE meeskond annab teile järjepidevuse, sügava ekspertiisi ja jagatud tööriistad, kuid sellest võib saada kitsaskoht või teiste inimeste probleemide mahavisketekoht. **Põimitud** mudel paigutab SRE-d tooteeskondade sisse tihedaks koostööks, kuid riskib ebajärjekindluse ja isolatsiooniga. Paljud suured organisatsioonid kasutavad hübriidi: keskne platvormi- ja standardimeeskond pluss põimitud töökindlusinsenerid selge kaasamismudeliga, mis määratleb, millal teenus kvalifitseerub SRE toele ja millise tootmisvalmiduse latti see esmalt ületama peab.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| Ranged SLO-d (rohkem üheksaid) | Kõrgem kasutajate usaldus, täidab lepinguid | Kasvav kulu, aeglasem funktsioonide tarne |
| Lõdvad SLO-d (vähem üheksaid) | Kiirem tarnimine, madalam kulu | Kasutajate lahkumise ja SLA trahvide risk |
| Tsentraliseeritud SRE | Järjepidevus, jagatud ekspertiis | Kitsaskohad, kaugus tootest |
| Põimitud SRE | Tihe koostöö, kontekst | Ebajärjekindlus, raske mehitada |
| Raske automatiseerimisinvesteering | Skaleerub, vähendab tüütut tööd | Ettemakstav kulu, automatiseerimine võib ise ebaõnnestuda |

Töökindlusinseneeria seisneb tegelikult piiratud ressursside targas kulutamises. Lisaüheksa taga ajamine, mida kasutajad isegi tajuda ei suuda, raiskab raha, mis võiks rahastada funktsioone või alandada hindu. Minge teist teed ja investeerige liiga vähe süsteemi, mille rikked põhjustavad päris kahju, ja see on hooletu. Veaeelarve raamistik eksisteerib just selleks, et teha see kompromiss nähtavaks ja läbiräägitavaks, mitte kaudseks ja vaidlustatavaks. Organisatsioonimudeli kompromiss on sama päris: õige vastus sõltub ettevõtte suurusest, inseneeriaküpsusest ja sellest, kui ühtlased teie teenused on.

## Küsimused meeskonnaga arutamiseks

1. **Milline täpne SLI peegeldab seda, mida teie kasutajad tegelikult tunnevad, ja kas saate näidata, et see ei ole edevusmõõdik?** Valige vale indikaator ja iga armatuurlaud näeb roheline välja, samal ajal kui kasutajad kannatavad, mis on edevus-SLI lõks, mille eest see peatükk hoiatab. Tooge arutelule päris andmeid: mõõtke sama kasutajateekonda päris päringuteelt (sisselogimisest armatuurlauale, kassast kinnituseni), mitte serveri CPU-d või taustasüsteemi tervisekontrolli. Suure meeskonna jaoks levib üks halb SLI: kümned teenused pärivad selle, häired käivituvad vale asja peale ja veaeelarve lakkab midagi tähendamast. Ettevõtte ja valitsuse seadetes, kus SLA kannab tagasimakseid või kodanikumõju, on teie SLI tõend, mida audiitoritele kaitsete, seega peab see jälgima otse kasutajale nähtavale õnnestumisele. Kui te ei saa tõmmata joont numbrilt kasutaja kogemusele, asendage number.

2. **Mida peab teenus tõestama, enne kui teie SRE meeskond selle valvesse võtab, ja kes ütleb ei?** Ilma tootmisvalmiduse latita saab keskne SRE meeskond iga ebastabiilse teenuse mahavisketekohaks ja upub teiste inimeste tehnilisse võlga. Kirjutage üles sisenemiskriteeriumid: omatud SLO, töötavad käsiraamatud, tegutsemist võimaldavad häired, mahutavuse varu ja tõestatud juurutamise-ja-tagasipööramise tee. Suure organisatsiooni jaoks on see kaasamismudel see, mis hoiab töökindlusmeeskonna kitsaskohaks muutumast, mis kõiki aeglustab. Reguleeritud seadetes toimib valmisoleku ülevaatus ka kontrollina, mida saate järelevalveasutustele näidata. Otsustage, kellel on volitus sisseelamisest keelduda, sest latt, mida keegi ei jõusta, ei ole latt, ja vastus muudab, kas SRE skaleerub või variseb päritud valu all kokku.

3. **Kui kaugele ette varustate oma suurimaks etteaimatavaks tipuks ja kas teate oma varustamise etteaega?** Pilveelastsuse eeldamine koheseks ja lõpmatuks kutsub esile puudujääke just tippude ajal, mis loevad kõige rohkem, ja need tipud (maksutähtajad, registreerimisaknad, müügisündmused) on hetked, mil rike on kõige nähtavam ja kallim. Tooge numbrid: ajalooline tippkoormus, prognoositud kasv, kordaja, mille vastu koormustestite, ja päris etteaeg suure reserveeritud mahutavuse või spetsialiseeritud instantside hankimiseks. Valitsuse hooajaliste teenuste jaoks võib tipp olla mitu korda tavakoormusest ja on poliitiliselt vältimatu, seega on nädalaid ette varustamine parem kui lootus, et automaatskaleerimine sammu peab. Vastus peaks seadma konkreetse kalendri: millal koormustestite, millal mahutavuse lukustate ja kes omab otsust jätkata.

4. **Kui teie veaeelarve saab otsa, mis tegelikult juhtub ja kellel on volitus seda jõustada?** Veaeelarve, mille ammendumisel ei tegutseta, on lihtsalt dekoratsioon ja katkestuse hetk on halvim aeg poliitikat nullist läbi rääkida. Konkureeriv tõmme on päris: lubatud käivitus, tulutähtaeg või avalik teadaanne surub kõvasti vastu riskantsete muudatuste külmutamisele. Tooge põlemiskiiruse andmed, ette kokku lepitud poliitika tekst ja kirje viimaste kordade kohta, mil eelarvet rikuti, et näha, kas külmutus tegelikult püsis. Suure meeskonna jaoks joondab eelarve stiimuleid ainult siis, kui iga rühm pärib sama jõustamise, seega otsustage ette, kes kirjutab alla tühistamisele ja kuidas see erand logitakse. Ettevõtte ja valitsuse seadetes, kus SLA kannab trahve või kodanikumõju, muutub tühistamisjälg auditiartefaktiks, seega nimetage vastutav omanik nüüd, mitte improviseerige, kui eelarve on juba kadunud.

5. **Milline osa teie SRE meeskonna nädalast on tüütu töö ja kas see on mõõdetud number või tunne?** Tüütu töö, mida keegi ei loe, laieneb vaikselt, kuni meeskond kulutab kogu aja tulekahjude kustutamisele ja mitte millelegi vastupidavate täiustuste ehitamisele, mis on täpselt lõks, millest SRE põgenema on loodud. Pinge on, et tüütu töö mõõtmine on ise töö ja inseneride kaalutlus tähtaja surve all seista vastu logimisele, kuhu nende tunnid lähevad. Tooge aus valim: nädal või kaks jälgitud aega jagatud tüütu töö definitsiooni vastu (käsitsi, korduv, automatiseeritav, taktikaline ja süsteemiga skaleeruv), pluss automatiseerimisprojektide tööjääk, mis on järjestatud sageduse korrutatud kuluga. Suure organisatsiooni jaoks tähendab 50 protsendi lagi midagi ainult siis, kui seda raporteeritakse ja kaitstakse meeskonniti, seega leppige kokku, kes numbrit üle vaatab ja mis juhtub, kui meeskond seda rikub. Reguleeritud ja valitsuse kontekstides vabastab tüütu töö piiramine napid spetsialistid kontrolli- ja auditi tööks, mida käsitsi operatsioonid välja suruvad, seega käsitlege tüütu töö arvu mahutavuse signaalina, mida juhtkond peaks nägema.

6. **Millist SRE organisatsioonimudelit te käitate ja millised tõendid ütleksid, et see on lakanud sobimast?** Tsentraliseeritud meeskond annab järjepidevuse ja jagatud tööriistad, kuid võib muutuda kitsaskohaks; põimitud mudel annab konteksti, kuid triivib ebajärjekindlusse; hübriid, kuhu suurem osa suuri organisatsioone asub, vajab selget kaasamismudelit, muidu pärib see mõlema nõrkused. Tooge signaalid, mis paljastavad pinge: kui kaua teenused SRE toele ootavad, kui palju töökindluspraktika meeskondade vahel varieerub ja kas põimitud insenerid tunnevad end ametikogukonnast lahutatuna. Õige vastus sõltub ettevõtte suurusest, inseneeriaküpsusest ja sellest, kui ühtlased teie teenused on, seega vaadake see uuesti üle, kui need muutuvad, mitte käsitlege esimest valikut püsivana. Paljude meeskondade ja rangete ühtsusnõuetega ettevõtte või valitsusasutuse jaoks tasakaalustab keskne standardite-ja-platvormi rühm pluss põimitud töökindlusinsenerid tavaliselt järjepidevuse kohaliku kontekstiga, kuid ainult siis, kui kaasamismudel ja tootmisvalmiduse latt on kirja pandud ja keegi neid omab.

## Sektori vaade

**Idufirma.** Käputäie inseneride ja ilma stardirajata pühendatud töökindlusmeeskonnale valige üks SLO kõige olulisemale kasutajateekonnale ja jagage valvet kogu meeskonna vahel. Toetuge oma pilvepakkuja hallatud teenustele ja sisseehitatud seirele, mitte ehitage jälgitavustaristut, ning kirjutage lühikesi järelanalüüse jagatud dokumenti, et parandused jääksid. Kiirus loeb siin rohkem kui protsess: lõdv SLO, mida tegelikult jõustate, võidab keeruka, mida keegi ei jälgi.

**Väikeettevõte.** Ilma spetsialistita töökindlust juhtima käsitlege seda distsipliinina, mille ostate oma platvormi kaudu: hostitud kättesaadavuse seire, hallatud andmebaasid ja olekulehe tööriistad, mitte eritellimusstack. Seadke üks või kaks SLO-d, mis on seotud tehingutega, mis arveid maksavad, ja otsustage ausalt, millised rikked maksaksid teile kliendi. Ostke vastupidavust seal, kus see on odavam kui ehitamine, ja hoidke operatiivkoormus piisavalt kerge, et teie olemasolevad insenerid saaksid seda funktsioonitöö kõrvalt kanda.

**Suurettevõte.** Väljakutse on järjepidevus paljude meeskondade üle: jagatud SLO sõnavara, ühine veaeelarve poliitika ja tootmisvalmiduse latt, mille iga teenus ületab enne, kui SRE selle valvesse võtab. Keskne platvormi-ja-standardite rühm pluss põimitud töökindlusinsenerid hoiab praktika ühtlasena, saamata kitsaskohaks, ning valitsemine vajab veaeelarveid, mida raporteeritakse ja jõustatakse kõikjal samamoodi. Eelarvestage jälgitavustaristu ja automatiseerimisinvesteering selgesõnaliselt ning hallake töökindlust portfellina mõõdikutega, mida juhtkond näeb.

**Riigisektor.** Avalikel teenustel on sageli avaldatud käideldavussihid, seadusest tulenevad kohustused ja auditikohustused, seega muutuvad SLO-d ja veaeelarve otsused kirjeteks, mida kaitsete järelevalveasutuste ees. Hankereeglid võivad piirata, millist seiret ja majutust saate kasutada, ning läbipaistvusootused sunnivad teid avaldama töökindlusandmeid avalikul olekuarmatuurlaual. Planeerige äärmuslikke hooajalisi tippe, nagu maksutähtajad ja toetuste registreerimisaknad, nädalaid ette ning hoidke süüdistamata järelanalüüsi kultuuri, nii et avalikud rikked juhivad süsteemi täiustamist, mitte üksikisiku süüdistamist.

## Näited

**Idufirma.** Kümne inimesega idufirma käitab ühte veebirakendust ja jagab valvet kolme inseneri vahel. Selle asemel et ehitada töökindlusmeeskonda, mida ta endale lubada ei saa, valib see ühe tähendusliku SLO: 99,5 protsenti edu sisselogimisest armatuurlauale voos, mõõdetuna päris kasutajapäringutest. Kui ebastabiilne kolmanda osapoole API hakkab seda eelarvet sööma, kulutab meeskond reede, lisades kordusproovi ja vahemälu, selle asemel et tarnida järgmist funktsiooni, seejärel kirjutab kahe lõiguga järelanalüüsi jagatud dokumenti, et parandus jääks.

**Suurettevõte.** Ülemaailmne maksete ettevõte seab oma tehingu-API-le 99,99 protsendi käideldavuse SLO, mis annab veaeelarve umbes neli minutit kuus. Keskne SRE platvormimeeskond omab jagatud [jälgitavust](https://en.wikipedia.org/wiki/Observability_(software)), intsidenditööriistu ja veaeelarve poliitikat, samal ajal kui põimitud töökindlusinsenerid töötavad iga tooterühma sees. Kui uus pettusetuvastuse funktsioon põletab nädalaga pool kuueelarvet, külmutab ette kokku lepitud poliitika mittekriitilised väljalasked, kuni töökindlustöö taastab varu. Juhid aktsepteerivad seda vaidlusteta, sest nad kinnitasid poliitika ette.

**Riigisektor.** Riiklik maksuamet käitab veebipõhist deklareerimisteenust äärmuslike hooajaliste tippudega aastatähtaja ümber. Selle SRE meeskond prognoosib nõudlust varasematest aastatest pluss rahvastiku- ja poliitikamuudatustest, koormustestib mitu korda üle normaaltipu ja varustab mahutavust nädalaid ette. Avalikud käideldavuse ja lehe latentsuse SLO-d lähevad olekuarmatuurlauale. Süüdistamata [järelanalüüsi](https://en.wikipedia.org/wiki/Postmortem_documentation) kultuur (rikete ülevaatamine süsteemide täiustamiseks, mitte üksikisiku süüdistamiseks) ja automatiseerimismandaat vähendavad kindlalt käsitsi sekkumisi, mis kunagi deklareerimishooaega domineerisid, vabastades töötajad süsteemi täiustama, mitte seda läbi iga tähtaja kasvatama.

## Ärikaalutlused: motivatsioon, ROI ja TCO

SRE tulu tuleb kolmest allikast: vältitud seisak, vähem operatiivtööjõudu ja kiirem ohutu tarne. Suure teenuse seisak võib maksta tuhandeid kuni miljoneid tunnis kaotatud tulus, trahvides ja parandamises, seega tasuvad isegi tagasihoidlikud töökindluse võidud meeskonna kiiresti ära. Tüütu töö vähendamine muudab korduva käsitsi kulu ühekordseks automatiseerimisinvesteeringuks, nii et omamise kogukulu langeb mastaabi kasvades, mitte ei ronib sammu pidades. Veaeelarved lasevad ettevõttel kiiremini tarnida, kui töökindlus on terve, haarates funktsiooniväärtuse, mille liiga ettevaatlikud operatsioonid lauale jätaksid.

Kasutuselevõtu kulu on päris. SRE vajab kvalifitseeritud insenere, jälgitavustaristut ja kultuurimuutust, mis konkureerib funktsioonitähtaegadega. Kuid mitte-omaksvõtmise kulu on mastaabis kõrgem: piiramatu operatiivtööjõud, ettearvamatud katkestused, töötajate läbipõlemine ja lahkumine ning mainekahju, mida on raske kvantifitseerida, kuid lihtne kannatada. Juhtkonnale juhtumi esitamiseks raamistage SRE riskijuhtimisena mõõdetavate tuludega. Esitage intsidentide ja käsitsi operatsioonide praegune kulu, äriliste kohustustega seotud SLO sihid ja prognoositud vähenemine mõlemas. Ankurdage argument veaeelarvele kui valitsemisvahendile, mis annab juhtkonnale hoova töökindluse-versus-kiiruse kompromissi üle.

## Antimustrid ja lõksud

- **SRE kui ümbernimetatud operatsioonid.** Operatsioonimeeskonna ümbernimetamine ilma inseneeriaaja, automatiseerimismandaadi ja vastuseisu volituseta ei muuda midagi.
- **100 protsendi sihtimine.** Täiusliku töökindluse taga ajamine raiskab raha ja blokeerib tarnet kasu nimel, mida kasutajad ei taju.
- **Edevus-SLI-d.** Serveri CPU mõõtmine kasutajale nähtava õnnestumise asemel annab numbreid, mis näevad head välja, samal ajal kui kasutajad kannatavad.
- **Hambutud veaeelarved.** Eelarve, mida ammendumisel kunagi ei jõustata, on lihtsalt dekoratsioon.
- **Tüütu töö ilma mõõtmiseta.** Kui te tüütut tööd ei jälgi, tarbib see vaikselt meeskonna, kuni täiustustööd ei toimu.
- **SRE kui mahavisketekoht.** Tsentraliseeritud meeskonnad, mis pärivad iga ebastabiilse teenuse ilma valmiduse latita, upuvad teiste tehnilisse võlga.
- **Mahutavuse etteaegade ignoreerimine.** Pilveelastsuse eeldamine koheseks ja lõpmatuks kutsub esile puudujääke just tippudel, mis loevad kõige rohkem.

## Küpsusmudel

**Tase 1, algatamine.** Operatsioonid on käsitsi ja reaktiivsed. Ametlikke SLO-sid ei ole, töökindlus on arvamuse küsimus ja samad intsidendid kordduvad, samal ajal kui tulekahjude kustutamine domineerib. Automatiseerimine on juhuslik ja keegi ei oma töökindlust inseneeriamurena.

**Tase 2, arendamine.** Mõnedel teenustel on põhilised SLI-d ja SLO-d ning algelised seire ja häired, kuid praktika varieerub meeskondade vahel laialt. Tüütut tööd tunnistatakse, kuid ei mõõdeta, automatiseerimine on ad hoc ja järelanalüüsid toimuvad ebajärjekindlalt. Töökindlus paraneb taskutes, kus üksikisikud seda suruvad, mitte sellepärast, et organisatsioon seda nõuab.

**Tase 3, standardimine.** SLI-d, SLO-d ja veaeelarve poliitika on dokumenteeritud ja rakendatud järjepidevalt meeskondade üle. Tüütu töö on määratletud ja jälgitud, mahutavuse planeerimine on rutiinne, SRE kaasamismudel tootmisvalmiduse ülevaatustega on olemas ja automatiseerimine on rahastatud töövoog, mitte kõrvalprojekt. Töökindluspraktika on kirja pandud ja jõustatud organisatsiooni ulatuses.

**Tase 4, juhtimine.** Töökindlusprogrammi mõõdetakse ja kontrollitakse andmetega lähtetasemete vastu. Veaeelarve põlemiskiirust, tüütu töö protsenti, SLO saavutamist, keskmist taastumisaega ja varustamise etteaegu jälgitakse mõõdikutena, vaadatakse üle kindla tempoga ja kasutatakse meeskondade sihtides hoidmiseks. Eelarverikkumised käivitavad kokkulepitud külmutuse, mahutavust prognoositakse nõudlusmudelite vastu ning iga jätkamise-või-mitte otsus toetub tõenditele, mitte arvamusele.

**Tase 5, orkestreerimine.** Töökindlusinseneeria on lõimitud üle organisatsiooni ja pidevalt täiustatud. Veaeelarve poliitika on automatiseeritud ja austatud kõikjal, enamik operatsioone on iseteenindusega, mahutavus varustatakse ennetavalt ning töökindlusandmed juhivad kohanduvaid kompromisse kiiruse ja stabiilsuse vahel. Organisatsioon skoopib rutiinselt SLO-sid uuesti, pensionistab tüütut tööd ja tasakaalustab töökindlusinvesteeringut ümber, kui äri- ja riskipilt nihkub.

## Arutelumõtted

- Kuidas peaks organisatsioon seadma oma esimesed SLO-d, kui tal pole ajaloolisi töökindlusandmeid neid ankurdada?
- Kui veaeelarve on ammendatud, kuid suur käivitus on lubatud, kellel on volitus külmutus tühistada ja kuidas see otsus salvestatakse?
- Kas tsentraliseeritud, põimitud või hübriid SRE mudel sobib teie organisatsioonile ja mis käivitaks muutuse?
- Kuidas hindate lisaüheksat käideldavuses versus funktsioonid, mida sama investeering rahastada võiks?
- Mis loetakse teie kontekstis tüütuks tööks ja kus on piir väärtusliku käsitsi otsustusvõime ja kõrvaldatava kordamise vahel?
- Kuidas peaksid töökindlussihid erinema kodanikele suunatud valitsusteenuste ja sisemiste ettevõttetööriistade vahel?

## Põhijäreldused

- SRE rakendab tarkvarainseneeriat operatsioonidele, käsitledes töökindlust mõõdetava, rahastatava funktsioonina.
- SLI-d, SLO-d ja SLA-d muudavad töökindluse arvamusest kokkulepitud numbriteks; hoidke SLO-d rangemana kui SLA-d.
- Veaeelarve joondab arendajaid ja operaatoreid, tehes töökindluse-versus-kiiruse kompromissi selgesõnaliseks ja ette läbiräägituks.
- Mõõtke ja piirake tüütut tööd ning käsitlege automatiseerimist esmajärgu inseneeriana, nii et operatsioonid skaleeruvad alalineaarselt.
- Planeerige mahutavust nõudlusprognoosidest ja austage varustamise etteaegu, eriti hooajaliste tippude puhul.
- Valige SRE organisatsioonimudel tahtlikult ning määratlege selge kaasamise ja tootmisvalmiduse latt.

## Viited ja lisalugemine

- Betsy Beyer, Chris Jones, Jennifer Petoff, Niall Richard Murphy, *Site Reliability Engineering: How Google Runs Production Systems*
- Betsy Beyer, Niall Richard Murphy, David K. Rensin, Kent Kawahara, Stephen Thorne, *The Site Reliability Workbook: Practical Ways to Implement SRE*
- David N. Blank-Edelman (toim.), *Seeking SRE: Conversations About Running Production Systems at Scale*
- Thomas A. Limoncelli, Strata R. Chalup, Christina J. Hogan, *The Practice of Cloud System Administration*
- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate: The Science of Lean Software and DevOps*
