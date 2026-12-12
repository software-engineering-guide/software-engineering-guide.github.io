# 10.8 Küpsusmudelid

## Ülevaade ja motivatsioon

[Küpsusmudel](https://en.wikipedia.org/wiki/Maturity_model) on struktureeritud viis hinnata, kui võimekas ja järjepidev on teie praktika mõnes valdkonnas, ning kirjeldada selle parendamise teed. See määratleb väikese tasemete redeli. Alumisel astmel on töö ad hoc ja reaktiivne. Ülemisel on see mõõdetud, juhitud ja pidevalt optimeeriv. Igal astmel on jälgitavad tunnused, mille vastu saate kontrollida.

Küpsusmudelid muudavad ebamäärase küsimuse („kas me oleme selles head?“) korratavaks vastuseks („me oleme siin tasemel 2, seal tasemel 4 ja see on, mida tase 3 nõuaks“). See käsiraamat kasutab viietasemelist mudelit igas peatükis ja koondab need peatükki 12.4. See peatükk räägib distsipliinist endast: kuidas mudelid töötavad, millal need aitavad ja kuidas need eksitavad.

Põhjus, miks need loevad, on lihtne. Suured organisatsioonid ei saa parandada seda, mida nad ei näe. Kümnete meeskondade üle varieerub võimekus tohutult ja nähtamatult. Mõnel meeskonnal on suurepärane testimine ja nõrk turve; teistel vastupidi. Küpsusmudel annab teile jagatud sõnavara ja ühise mõõdupuu, nii et lüngad muutuvad võrreldavaks, investeeringuid saab prioriseerida ja edenemist saab aja jooksul jälgida, mitte ainult väita. Tuntud näited hõlmavad CMMI-d ([Capability Maturity Model Integration](https://en.wikipedia.org/wiki/Capability_Maturity_Model_Integration), protsessi jaoks), DORA ([DevOps Research and Assessment](https://en.wikipedia.org/wiki/DevOps_Research_and_Assessment)) mudelit (tarkvaratarne jõudlus), OWASP SAMM-i (Software Assurance Maturity Model) ja BSIMM-i (Building Security In Maturity Model) tarkvaraturbe jaoks, TMMi-d (Test Maturity Model integration, testimise jaoks), Agile Fluency mudelit ja andmehalduse küpsusmudeleid, pluss lugematuid sisemisi tulemuskaarte.

Ettevõtte ja eriti valitsuse jaoks kannavad küpsusmudelid erilist kaalu. Valitsuse lepingute sõlmimine on pikka aega kasutanud CMMI hindamistasemeid tarnija kvalifikatsioonina ja raamistikud nagu USA CMMC ([Cybersecurity Maturity Model Certification](https://en.wikipedia.org/wiki/Cybersecurity_Maturity_Model_Certification)) seovad küberturbe küpsuse otse kaitsetöö kõlblikkusega. See annab küpsusmudelitele päris hambad. See loob ka selle peatüki keskse riski: kui tasemest saab värav või siht, optimeerivad inimesed hindamise, mitte aluseks oleva võimekuse jaoks. Hästi kasutatuna on küpsusmudelid peegel. Halvasti kasutatuna on need teater.

## Põhiprintsiibid

- **Küpsus on vahend, mitte eesmärk.** Siht on võimekus ja tulemused, mitte tasemenumber.
- **Hinnake õppimiseks, mitte skoorimiseks.** Aus enesehindamine võidab meelitava hindamise.
- **Kõrgem ei ole alati parem.** Õige siht sõltub riskist, kontekstist ja kulust.
- **Mõõtke valdkonna kaupa, mitte ühe globaalse hindega.** Võimekus on ebaühtlane; üksik number peidab seda.
- **Prioriseerige madalaima küpsuse ja kõrgeima riskiga lüngad esimesena.**
- **Olge ettevaatlik [Goodharti seaduse](https://en.wikipedia.org/wiki/Goodhart%27s_law) suhtes.** Kui tase on siht, lõpetab see võimekuse mõõtmise.
- **Hinnake perioodiliselt uuesti.** Küpsus triivib, kui inimesed, süsteemid ja ohud muutuvad.

## Soovitused

### Valige valdkonna jaoks õige mudel

Sobitage mudel võimekusega, mida soovite parandada, ning eelistage kehtestatud, tõenditel põhinevaid mudeleid väljamõeldud mudelitele, kus need on olemas:

- **Protsess ja tarne:** CMMI (lai protsessiküpsus), DORA võimekusmudel (tarne jõudlus, uuringutel põhinev, peatükk 11.2).
- **Turve:** OWASP SAMM ja BSIMM (tarkvaraturbe praktikad), CMMC (kaitse küberturve).
- **Testimine ja kvaliteet:** TMMi.
- **Agiilne ja töötamisviisid:** Agile Fluency mudel (peatükk 10.7).
- **Andmed:** andmehalduse küpsusmudelid (DMM, DCAM).

Sisemiseks kasutuseks on lihtne neli- või viietasemeline skaala, mida rakendatakse võimekuse kaupa (nagu see käsiraamat teeb), sageli teostatavam kui raske väline raamistik. Hoidke ametlikke, hinnatud mudeleid sinna, kus neid lepinguliselt nõutakse.

### Hinnake ausalt ja võimekuse kaupa

Käitage hindamisi, mis toodavad tõde, mitte mugavust. Kaasake inimesi, kes tööd teevad. Koguge tõendeid, mitte arvamusi. Hinnake iga võimekust eraldi, nii et pilt kajastaks tegelikkust: tugev siin, nõrk seal. Enesehindamine, mida kasutatakse parenduse juhtimiseks, on väärt rohkem kui väline hindamine, mida kasutatakse märgi teenimiseks, sest esimene premeerib ausust ja teine premeerib esitlust. Peatükk 12.4 pakub koondatud enesehindamist üle iga selle käsiraamatu valdkonna; kasutage seda lähteinstrumendina.

### Kasutage küpsust prioriseerimiseks, mitte karistamiseks

Hindamise väljund on prioriseeritud parenduse mahajäämus, mitte süüdistamise aruandekaart. Kombineerige küpsus riskiga. Tase 1 võimekus madala riskiga valdkonnas võib olla korras. Tase 2 võimekus ohutus- või vastavuskriitilises valdkonnas on kiireloomuline. Suunake investeering lünkadesse, kus madal küpsus kohtub kõrge riskiga, ja siduge töö tulemustega (peatükk 11.1), et parandust mõõdetaks tulemuste, mitte redelil ronimise enda pärast.

### Seadke sihttasemed tahtlikult: kõrgem ei ole tasuta

Iga tase ülespoole maksab pingutust ja lisab sageli protsessi raskust. Õige siht on harva „tase 5 kõikjal“. See on tase, kus lisavõimekus ikka õigustab lisakulu selle valdkonna riski jaoks. Reguleeritud ja ohutuskriitilised võimekused võivad tõeliselt vajada ülemisi astmeid ning audit nõuab sageli vähemalt „määratletud“ taset 3. Paljusid teisi teenindatakse hästi tasemel 3 ja kaugemale suruda kuhjaks ainult bürokraatiat. Otsustage sihid võimekuse kaupa ja lõpetage ronimine, kui riskiga kohandatud tulu seda teeb.

### Hoiduge küpsusteatrist

Üks rikkeviis, mis hävitab küpsusmudelite väärtuse, on skoori optimeerimine. Jälgige hindamisi, mis hindavad heldelt, tõendeid, mis on koostatud ainult hindamiseks, või „tase 5“ väiteid, mida tootmisintsidendid ümber lükkavad. Hoidke hindamine seotud jälgitava käitumise ja päris tulemustega. Rotatsioonige hindajaid või kontrollige neid väliselt. Käsitlege kahtlaselt kõrget enesehinnet lõhnana. Hetkel, kui tasemest saab eesmärk, lõpetab mudel teile tõde rääkimise.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| **Ametlikud hinnatud mudelid (CMMI, CMMC)** | Võrreldavad, lepinguliselt tunnustatud, ranged | Kallid; kutsuvad esile mängimist; võivad protsessi luustada |
| **Kerged sisemised tulemuskaardid** | Kiired, teostatavad, madal üldkulu | Vähem võrreldavad väliselt; lihtne kallutada |
| **Tõenditel põhinevad võimekusmudelid (DORA)** | Seotud päris tulemustega; uuringutel põhinevad | Kitsam skoop; vajab päris mõõdikuid |
| **Üksik üldine küpsushinne** | Lihtne edastada | Peidab ebaühtlast võimekust; eksitab |
| **Võimekuse kaupa hindamine** | Täpne, teostatav prioriseerimine | Rohkem pingutust; üksikut pealkirjanumbrit pole |

Keskne pinge on **hindamine peegli versus hindamine sihina**. Sama mudel, mis aitab meeskonnal end selgelt näha, muutub kahjulikuks hetkel, kui tase seotakse tasu, kõlblikkuse või staatusega. Mida rohkem tase loeb, seda rohkem energiat voolab küpsuse näole, mitte sisule.

## Küsimused meeskonnaga arutamiseks

1. **Kas peaksime hoidma ausat sisemist enesehindamist lepinguliselt hinnatud tasemest eraldi ja kes omab kumbagi?** Kui CMMC või CMMI tase väravdab tulu, triivivad hindamine ja tõde lahku, sest energia voolab läbimise, mitte parendamise poole. Suure ettevõtte või valitsuse tarnija jaoks on see lünk koht, kus risk peidab end: läbite auditi ja jääte paljastatuks. Pidage kaht raamatut tahtlikult. Hoidke ametlikku hindamist kõlblikkuse jaoks ja hoidke otsekohest sisemist tulemuskaarti, mille täispuhumise eest ei premeerita kedagi. Nimetage igaühele omanik ja käsitlege mis tahes vahemaad nende vahel uurimise signaalina, mitte millegi, mida katta. Tooge koosolekule hiljutised intsidendid, napid möödapääsemised ja hindamisjärgne lagunemine tõendina selle kohta, milline raamat tõtt räägib.

2. **Kas võtame iga valdkonna jaoks kasutusele kehtestatud tõenditel põhineva mudeli või leiutame oma tulemuskaardi ja kas see on õige otsus?** Kehtestatud mudelid (DORA tarne jaoks, SAMM või BSIMM turbe jaoks, TMMi testimise jaoks) kannavad uuringuid ja välist võrreldavust, mida kodune ruudustik ei suuda tabada. Kerge sisemine nelja taseme skaala on kiirem ja teostatavam ning sageli parem valik sisemiseks juhtimiseks. Lõks on leiutada raske eritellimusel raamistik, millel on kogu ametliku mudeli tseremoonia ja mitte mingit tõendusbaasi. Otsustage valdkonna kaupa: hoidke ametlikke hinnatud mudeleid sinna, kus leping seda nõuab, kasutage tõenditel põhinevaid mudeleid, kus need on olemas ja sobivad, ning hoidke lihtsat võimekuse kaupa skaalat kõige muu jaoks. Tooge valdkondade nimekiri, märkige, millist mudelit igaüks täna kasutab, ja vaidlustage iga väljamõeldud tulemuskaart.

3. **Kes meie hindamisi käitab, kuidas me tabaksime helde hindamise ja kui sageli me uuesti hindame?** Hindamine, mis hindab ennast, meelitab ennast, ja küpsus triivib, kui inimesed, süsteemid ja ohud muutuvad, seega kaheaastane hindamine on sageli väljamõeldis. Rotatsioonige hindajaid või tooge sisse välise mõistlikkuse kontroll ning käsitlege kahtlaselt kõrget enesehinnet lõhnana, mida taga ajada, mitte võiduna, mida tähistada. Seadke uuesti hindamise tempo seotuks sellega, kui kiiresti iga valdkond muutub: turve sagedamini kui näiteks dokumentatsioon. Koguge tõendeid ja kaasake inimesi, kes tööd teevad, mitte kogudes arvamusi juhtidelt. Kui teie vastus on, et üks meeskond hindab ennast kord aastas ilma ristkontrollita, mõõdate mugavust, mitte võimekust.

4. **Millist sihtküpsustaset iga võimekus tegelikult vajab ja kus ainult kõrgemale suruda ostaks meile protsessi raskust?** Kõrgem ei ole tasuta: iga tase ülespoole maksab pingutust ja lisab tavaliselt tseremooniat, seega valmis eesmärk tase 5 kõikjal kurnab piiratud parenduseelarve bürokraatiasse, mida mõned valdkonnad iial tagasi ei tasu. Suure organisatsiooni jaoks varieerub õige siht võimekuse kaupa, sest madala riskiga valdkond tasemel 2 võib olla täiesti ohutu, samal ajal kui ohutus- või vastavuskriitiline valdkond samal tasemel on hädaolukord. Tooge võimekuse kaupa riskihinnang, aus hinnang, mis järgmine aste pingutuses ja protsessis maksab, ja mis tahes auditi või lepingu põrand, sest paljud auditid nõuavad vähemalt määratletud taset 3. Ettevõtte ja valitsuse seadetes vajavad mõned reguleeritud võimekused tõeliselt ülemisi astmeid, samal ajal kui enamikku teenindatakse hästi tasemel 3, seega otsustage sihid tahtlikult, võimekus võimekuse haaval, ja lõpetage ronimine, kui riskiga kohandatud tulu seda teeb.

5. **Kui viimati tõstsime küpsustaset, kas tulemus, mida see pidi kaitsma, tegelikult paranes või liikus ainult skoor?** Tase, mis tõuseb, samal ajal kui intsidendid, ooteaeg või vigade määrad püsivad tasased, on Goodharti seadus tegevuses: kui number muutub sihiks, lõpetab see võimekuse mõõtmise. Suure meeskonna jaoks lipsab see kergesti mööda, sest edukas hindamine tundub edusammuna, isegi kui tootmine räägib teist lugu. Siduge iga võimekuse tase päris tulemusmõõdikuga enne investeerimist, seejärel tooge arutelule enne-ja-pärast tõendid: intsidendid kvartalis, muudatuse ebaõnnestumise määr, taastumisaeg, mida iganes võimekus on olemas parandamiseks. Ettevõtte ja valitsuse portfellides, kus hinnatud tase väravdab kõlblikkust, on lünk ohtlik, sest tase võib tõusta koostatud tõendite põhjal, samal ajal kui aluseks olev praktika vaikselt laguneb, ja esimene tõend selle kohta on rikkumine, katkestus või ebaõnnestunud audit.

6. **Kas edastame ühe pealkirja küpsushinde või võimekuse kaupa pildi ja kas tasemeid seotakse kunagi tasu, järjestuse või meeskonna staatusega?** Üksik üldnumber on juhtkonnale lihtne esitada ja peidab täpselt ebaühtluse, mis loeb, sest tugev tarne võib maskeerida tase 1 turbevõimekust; võimekuse kaupa soojuskaart on rohkem tööd, kuid näitab, kus madal küpsus kohtub kõrge riskiga. Raskem küsimus on, kuidas skoore kasutatakse, sest hetkel, kui tase seotakse meeskonna tasu või järjestusega, sureb aus aruandlus ja energia voolab küpsuse näole, mitte sisule. Tooge soojuskaart ja otsekohene ülevaade igast kohast, kus tase praegu toidab tulemushindamist, eelarveotsust või tarnija tulemuskaarti. Ettevõtete ja valitsuse tarnijate jaoks, kus hinnatud tasemed võivad väravdada tulu ja kõlblikkust, olge selgesõnaline, millised hinded kannavad tagajärgi ja millised on olemas ainult juhtimiseks, sest küpsuspilt, mille täispuhumise eest inimesi premeeritakse, lõpetab tegelikkuse kirjeldamise.

## Sektori vaade

**Idufirma.** Raske hinnatud mudel on üldkulu, mida te lühikese rajaga endale lubada ei saa. Käitage ühetunnine enesehindamine lihtsal skaalal käputäie võimekuse üle, parandage ainult madalaima küpsusega lünk, mis blokeerib midagi konkreetset (näiteks teie esimese ettevõttest kliendi turbeküsimustik), ja jätke ülejäänu rahule. Hindamine peaks maksma pärastlõuna, mitte konsultanti, ja selle väljund on üksik järgmine tegevus, mitte ühtlaselt kõrge skoor, mida te ei vaja ega suuda rahastada.

**Väikeettevõte.** Ilma pühendatud hindaja ja kitsa eelarvega laenake kerge avalik mudel, mitte tellige eritellimusel raamistik: lühike tarne- või turbekontrollnimekiri, mida saate ise hinnata. Käsitlege seda iga-aastase vestlusena selle üle, kus nõrk koht maksaks teile kliendi, mitte püsiva programmina. Hoidke see odav ja otsekohene, sest meelitav skoor, mille eest tarnijale maksite, on väärt vähem kui aus, mille tegite ise pärastlõunaga.

**Suurettevõte.** Väärtus on jagatud võimekuse kaupa tulemuskaart, mida rakendatakse järjepidevalt paljude meeskondade üle, nii et lüngad muutuvad võrreldavaks ja parenduseelarve voolab sinna, kus madal küpsus kohtub kõrge riskiga. Hoiduge kõvasti küpsusteatri vastu, kui tasemed toidavad eelarvet või staatust: rotatsioonige hindajaid või kontrollige neid väliselt ning hallake tulemusi soojuskaardina, mis suunab sillutatud tee investeeringut (peatükk 4.2), mitte liigatabelina, mis järjestab meeskondi ja tapab aus aruandluse.

**Riigisektor.** Küpsustase on siin sageli sõna-sõnalt värav: CMMC kaitsetöö jaoks, CMMI hindamine tarnija kvalifikatsioonina. Täitke nõutav tase päris võimekusega ja hoidke ausat sisemist enesehindamist ametlikust hindamisest eraldi, nii et auditi põrand ei saaks vaikselt laeks. Dokumenteerige tõendeid hindajatele läbipaistvalt ja käsitlege mis tahes vahemaad sertifitseeritud taseme ja päris praktika vahel vastutatava riskina sulgemiseks, mitte paberitööna toimikusse panemiseks.

## Näited

**Idufirma.** Kümne inimesega SaaS-idufirma käitab ühetunnise enesehindamise lihtsa nelja taseme skaala vastu, mis katab tarne, testimise, turbe ja valve. See leiab, et tarne ja testimine on tasemel 3, kuid turve on kinni tasemel 1, mis loeb, sest see on just allkirjastamas oma esimest ettevõttest klienti turbeküsimustikuga. Seega kulutavad asutajad järgmise kuu ainult turbe tõstmisele kaitstava tasemeni 2 ja jätavad ülejäänu rahule, mitte ei aja taga ühtlaselt kõrget skoori, mida nad ei vaja ega suuda veel endale lubada.

**Suurettevõte.** Finantsteenuste firma hindab oma 40 meeskonda kerge võimekuse kaupa tulemuskaardiga (tarne, testimine, turve, jälgitavus, valve). Soojuskaart paljastab, et turbeküpsus jääb kõige rohkem maha seal, kus regulatiivne ekspositsioon on kõrgeim, seega rahastab platvormimeeskond sillutatud tee turbetööriistu (peatükk 4.2) nendele meeskondadele esimesena. Kuna hindamist kasutatakse investeeringu prioriseerimiseks, mitte meeskondade järjestamiseks, raporteerivad juhid ausalt. Aasta hilisem uuesti hindamine näitab päris liikumist ja, mis kõige olulisem, vähem turbeintsidente, mitte ainult kõrgemaid skoore.

**Riigisektor.** Kaitsetöövõtja peab jõudma nõutava CMMC tasemeni, et tööle pakkuda, ja süsteemiintegraator hoiab CMMI hindamist lepingu kvalifikatsioonina. Siin on küpsustase sõna-sõnalt värav tulule. Hästi juhitud versioon käsitleb nõutavat taset päris võimekuse põrandana ja hoiab ausat sisemist enesehindamist ametlikust hindamisest eraldi. Halvasti juhitud versioon koostab hindamiseks tõendeid ja laseb päris praktikal laguneda hindamisele järgneval päeval, läbides auditi, jäädes samal ajal paljastatuks.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Küpsushindamise tulu tuleb **suunatud investeeringust**. Parenduseelarved on piiratud. Pimesi kulutatuna rahastavad need seda, mis on kõige valjem. Küpsushindamine näitab teile, kus võimekus on riski vastu kõige nõrgem, nii et sama kulu ostab rohkem riski vähendamist ja rohkem tulemuste parandamist. Hindamine ise on odav, vaid päevad struktureeritud, tõenditel põhinevat ülevaatust, võrreldes valesti jaotatud parendusprogrammide kuluga või, mis hullem, avastamata võimekuse lüngaga, mis ilmneb rikkumise, katkestuse või ebaõnnestunud auditina.

**Omamise kogukulu** osas on distsipliin odav, kui hoiate seda kerge, ja kallis, kui see kõveneb hindamisbürokraatiaks. Domineeriv peidetud kulu on *küpsusteater*: pingutus, mis on kulutatud küpsuse näo tootmiseks, ei tagasta midagi ja võib maskeerida päris riski, mis on negatiivne ROI. Juhtumi esitamiseks juhtkonnale esitage küpsus riski-ja-investeeringu läätsena, soojuskaardina, mis muudab „parandame kõike“ lauseks „parandame need kolm asja esimesena“, ja eelarvestage selgesõnaliselt kiusatuse vastu ajada tasemeid taga nende endi pärast. Kus tase on lepinguliselt nõutud (CMMC, CMMI), on ROI otsene: see on kõlblikkuse hind ja eesmärk on täita see päris võimekusega, mitte kalli teeskluse abil.

## Antimustrid ja lõksud

- **Tase eesmärgina:** numbri tagaajamine selle võimekuse asemel, mida see peab esindama.
- **Küpsusteater:** hindamiseks tõendite koostamine, samal ajal kui päris praktika laguneb.
- **Üks globaalne hinne:** üksik küpsusskoor, mis peidab ohtlikku ebaühtlust.
- **Kõrgem-on-alati-parem:** iga võimekuse suruminetaseme 5 poole sõltumata riskist või kulust.
- **Hinda üks kord, iial uuesti:** ühekordne hindamine, mida käsitletakse püsiva tõena.
- **Meeskondade järjestamine süüdistamiseks:** küpsuse kasutamine karistamiseks, mis tapab aus aruandluse.
- **Mudeli kummardamine:** raske raamistiku tseremoonia järgimine üle kasulikkuse piiri.
- **Tulemuste ignoreerimine:** redelil ronimine, samal ajal kui tarne, töökindlus või turve ei parane.

## Küpsusmudel

- **Tase 1, algatamine.** Ühist küpsuse mõistet pole; võimekust eeldatakse, see on ebaühtlane ja mõõtmata; mis tahes hindamine on reaktiivne, käivitatud intsidendi või auditinõude, mitte planeerimise poolt.
- **Tase 2, arendamine.** Mõned meeskonnad käitavad ad hoc hindamisi mõne skaala vastu, kuid mudel, tempo ja rangus varieeruvad meeskonniti; tulemusi kasutatakse ebajärjekindlalt ja tõendid on õhukesed, nii et skoorimine näo pärast on alati kohalolev risk.
- **Tase 3, standardimine.** Üks võimekuse kaupa mudel ja hindamistempo on dokumenteeritud ja rakendatud organisatsiooni ulatuses; hindamised on tõenditel põhinevad, kaasavad inimesi, kes tööd teevad, ja toidavad prioriseeritud parenduse mahajäämust, mitte aruandekaarti.
- **Tase 4, juhtimine.** Küpsust mõõdetakse ja kontrollitakse andmetega: iga võimekuse taset jälgitakse lähtetaseme vastu, seotakse tulemusmõõdikuga (intsidendid, ooteaeg, muudatuse ebaõnnestumise määr) ja hinnatakse uuesti kindla tempoga, nii et triiv ja helde hindamine ilmnevad numbritena, mitte arvamustena, ning sihid seatakse tahtlikult valdkonna kaupa riski ja kulu vastu.
- **Tase 5, orkestreerimine.** Hindamine on lõimitud üle organisatsiooni ja pidevalt täiustatud: küpsus, risk ja tulemused juhivad investeeringut ühe kohanduva pildina, sihid tasakaalustatakse ümber, kui ohud ja kontekst nihkuvad, hindajaid rotatsioonitakse või kontrollitakse väliselt iseenesestmõistetavalt ning praktika pensionistab aktiivselt tseremoonia, mis enam oma kulu ei teeni.

## Arutelumõtted

1. Milliseid oma võimekusi te eeldate küpseks olevat ilma tõenditeta?
2. Kus langeb teie madalaim küpsus kokku teie kõrgeima riskiga ja kas sinna teie parenduseelarve läheb?
3. Kas mõni küpsustase teie organisatsioonis on siht või värav? Millist käitumist see on tootnud?
4. Milline on iga võimekuse õige sihttase ja kus lisaks edasi ronimine ainult bürokraatiat?
5. Kas teie meeskonnad raporteeriksid oma küpsust ausalt või karistab viis, kuidas skoore kasutate, ausust?
6. Kui viimati „parandasite küpsust“, kas tulemused tegelikult muutusid?

## Põhijäreldused

- Küpsusmudel hindab võimekust tasemete redeli vastu ja kirjeldab parendamise teed: peegel, mitte trofee.
- Valige kehtestatud, tõenditel põhinevad mudelid valdkonna kaupa (CMMI, DORA, SAMM/BSIMM, CMMC); kerge võimekuse kaupa skaala on sageli kõige teostatavam.
- **Hinnake ausalt, võimekuse kaupa**, ja kasutage tulemusi **riski järgi prioriseerimiseks**, mitte järjestamiseks või süüdistamiseks.
- **Kõrgem ei ole alati parem:** seadke sihttasemed tahtlikult riski ja kulu vastu.
- Olge ettevaatlik **küpsusteatri** ja **Goodharti seaduse** suhtes: tase, millest saab siht, lõpetab võimekuse mõõtmise.
- Vt peatükki 12.4 selle käsiraamatu koondatud küpsuse enesehindamise ja iga peatüki enda küpsusjaotise kohta.

## Viited ja lisalugemine

- CMMI Institute / ISACA, *Capability Maturity Model Integration (CMMI)*.
- Watts Humphrey, *Managing the Software Process* (tarkvaraprotsessi küpsuse algused).
- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate* (võimekuse, mitte küpsustaseme mõtlemine tarne jaoks).
- OWASP, *Software Assurance Maturity Model (SAMM)*; BSIMM (*Building Security In Maturity Model*).
- U.S. Department of Defence, *Cybersecurity Maturity Model Certification (CMMC)*.
- TMMi Foundation, *Test Maturity Model integration*.
- James Shore ja Diana Larsen, *The Agile Fluency Model*.
- Martin Fowler, "Maturity Model" (bliki), nende kasutuste ja kuritarvituste kohta.
