# 8.1 CI/CD ja tarne

## Ülevaade ja motivatsioon

[Pidev integreerimine](https://en.wikipedia.org/wiki/Continuous_integration) ja [pidev tarne](https://en.wikipedia.org/wiki/Continuous_delivery) (CI/CD) on sidekude koodi kirjutamise ja selle kasutajate ette ohutult panemise vahel. Pidev integreerimine tähendab, et iga muudatus liidetakse sageli jagatud peaharusse, seejärel ehitatakse ja testitakse automaatselt, nii et integreerimisprobleemid ilmnevad minutitega, mitte pika väljalasketsükli lõpus. Pidev tarne tähendab, et iga muudatus, mis torustiku läbib, hoitakse juurutatavas olekus, nii et tootmisse väljalaskmisest saab ärilise otsus, mitte inseneride kiirustamine. [Pidev juurutamine](https://en.wikipedia.org/wiki/Continuous_deployment) läheb ühe sammu kaugemale ja laseb iga läbinud muudatuse automaatselt välja, ilma inimväravata.

Suurte meeskondade jaoks on need eristused tohutult olulised. Kui sajad insenerid commit'ivad kattuvatesse süsteemidesse, kasvab käsitsi integreerimise ja käsitsi testimise kulu mittelineaarselt. Jagatud automatiseeritud torustik on ainus praktiline viis anda paljudele panustajatele kiiret, usaldusväärset tagasisidet ja takistada ühe meeskonna muudatusel vaikselt teise oma rikkumast. Torustikust saab ainus tõeallikas selle kohta, kas tarkvara on terve, ja see jõustab järjepidevust, mida mingi dokumentatsiooni hulk ega head kavatsused mastaabis garanteerida ei suuda.

Ettevõtte ja valitsuse kontekstid lisavad veel ühe mõõtme: auditeeritavuse ja muudatuste kontrolli. Reguleerijad, turvaametnikud ja audiitorid vajavad tõendeid, et muudatusi vaadati üle, testiti ja kinnitati ning et tootmises töötav artefakt on täpselt see, mis ehitati ja kontrolliti. Hästi kavandatud CI/CD torustik muudab need vastavuskohustused paberimajanduse koormast tavalise inseneritöövoo automaatseks kõrvalsaaduseks. Hästi tehtuna muutub tarne korraga kiiremaks ja ohutumaks, mis on tulemus, mis juhtkonnale kõige rohkem korda läheb.

*Vt ka:* peatükk 8.4 (platvormiinseneeria ja arendajakogemus), peatükk 8.5 (testi- ja protsessiautomatiseerimine) ning peatükk 7.4 (tooteanalüütika ja eksperimenteerimine) [funktsioonilippude](https://en.wikipedia.org/wiki/Feature_toggle) (käitusaegsed lülitid, mis eksponeerivad funktsionaalsust kasutajatele ilma uuesti juurutamata) ja eksperimenteerimispraktikate kohta, mida järkjärguline tarne (muudatuse järkjärguline väljalaskmine, jälgides automaatselt selle tervisemõõdikuid) võimaldab.

## Põhiprintsiibid

- Integreerige väikseid muudatusi sageli; pikaealised harud on pideva integreerimise vaenlane.
- Ehitage artefakt üks kord ja edendage identset artefakti läbi iga keskkonna.
- Tehke torustik autoriteetseks väravaks: kui see on roheline, on muudatus tarnitav; kui see on punane, töö peatub, kuni see on parandatud.
- Optimeerige halastamatult kiire tagasiside jaoks, et arendajad püsiksid voos ja defekte tabataks, kuni kontekst on värske.
- Automatiseerige kõik, mida korratakse, sealhulgas testid, turbeskaneeringud, varustamine ja juurutamine.
- Käsitlege torustiku definitsioone versioonihalduses koodina, mis allub ülevaatusele, mitte klõpsatava konsooli konfiguratsioonina.
- Kavandage ohutud, pööratavad väljalasked, et iga juurutust saaks kiiresti tagasi võtta.
- Eraldage juurutamine (koodi paigaldamine) väljalaskest (selle eksponeerimine kasutajatele) funktsioonilippudega.

## Soovitused

### Kavandage torustik kvaliteediväravate jadana

Struktureerige torustik etappideks, mis edenevad odavast ja kiirest kalli ja põhjalikuni: kompileerimine ja ühiktestid esmalt, seejärel integratsioonitestid, turbe- ja litsentsiskaneerimine ning lõpuks juurutamine ettevalmistus- ja tootmiskeskkonda. Iga etapp on värav, mille muudatus peab läbima. Järjestage väravad nii, et kõige kiiremad ja kõige tõenäolisemalt ebaõnnestuvad kontrollid jooksevad esimesena, mis annab arendajatele tagasisidet lühima võimaliku ajaga. Hoidke commit-etapi tagasisideahel kümne minuti sees, kus iganes võimalik. Sellest kaugemal arendajad vahetavad konteksti ja tootlikkus langeb.

### Ehitage üks kord, edendage kõikjale

Tootke ehitusetapis üks muutumatu artefakt ja edendage täpselt seda artefakti läbi testi-, ettevalmistus- ja tootmiskeskkonna. Ärge iial ehitage keskkonna kohta uuesti, sest uuesti ehitamine võib vaikselt tuua sisse erinevusi. Konfiguratsioon, mis keskkonniti varieerub, tuleks süstida juurutamise ajal, mitte küpsetada eraldi ehitustesse. See praktika on ka see, mis laseb teil audiitorile kindlusega öelda, et tootmises olev binaar on see, mis läbis iga värava.

### Tehke torustik poliitika jõustamise punktiks

Kodeerige nõutavad kontrollid (koodiülevaatuse kinnitus, testikatvuse lävendid, turbeskaneerimise tulemused, allkirjastatud commit'id) otse torustikku ja haru kaitse reeglitesse. Käsitsi poliitika, mis elab vikis, saab tähtaja surve all rutiinselt mööda minna. Torustikku kodeeritud poliitikat rakendatakse ühtlaselt ja automaatselt igale muudatusele.

### Hoidke peaharu alati väljalaskevalmis

Kasutage tüvepõhist arendust, mis integreerib kogu töö ühte jagatud harusse vähese või olematu arvu pikaealiste harudega, või kasutage lühiealisi funktsiooniharusid ja toetuge funktsioonilippudele, et peita pooleliolev töö, mitte pikaealistele harudele. See hoiab ühendamise konfliktid väikesena ja hoiab peaharu alati juurutatavas olekus, mis on tõelise pideva tarne eeltingimus.

### Valige juurutusstrateegiad tahtlikult

Sobitage juurutusstrateegia teenuse riski ja plahvatusraadiusega:

- **Veerevad** juurutused asendavad instantse järk-järgult ja on mõistlik vaikeväärtus olekuta teenustele.
- **[Sinine-roheline](https://en.wikipedia.org/wiki/Blue-green_deployment)** hoiab kahte identset keskkonda ja lülitab liikluse korraga ümber, andes kohese tagasipööramistee.
- **Kanaarilinnu** väljalasked suunavad väikese protsendi liiklusest uuele versioonile, jälgivad tervisemõõdikuid ja laienevad ainult siis, kui signaalid on head.
- **Funktsioonilipud** eraldavad väljalaske juurutamisest, lastes teil funktsionaalsust lubada konkreetsetele kasutajatele või kohortidele uuesti juurutamata.

### Võtke kasutusele järkjärguline tarne automatiseeritud tagasipööramisega

Järkjärguline tarne ühendab kanaarilinnu väljalasked mõõdikute, nagu veamäär, viivitus ja küllastus, automatiseeritud analüüsiga. Määratlege objektiivsed tervisekriteeriumid ette, seejärel laske süsteemil nende signaalide põhjal automaatselt edendada või tagasi pöörata. Automatiseeritud tagasipööramine eemaldab inimliku kõhkluse, mis muudab väikese intsidendi suureks.

### Pakkuge väljalaskehaldust ja muudatuste kontrolli reguleeritud keskkondadele

Reguleeritud keskkondades hoidke kerget, kuid päris muudatushalduse kirjet. Jäädvustage automaatselt, kes iga muudatuse kinnitas, millised testid jooksid ja milline artefakt juurutati. Kasutage muudatuste nõuandvaid protsesse tõeliselt kõrge riskiga muudatuste jaoks, kuid reserveerige need nendele juhtudele. Iga rutiinse muudatuse suunamine iganädalase nõukogu kaudu hävitab automatiseerimise väärtuse. Taotlege selle asemel standardseid eelkinnitatud muudatuste tüüpe, mis voolavad torustikust läbi tseremooniata.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused | Parim sobivus |
|---|---|---|---|
| Pidev tarne (käsitsi väljalaskevärav) | Äri kontrollib ajastust; tugev reguleeritud väljalaskeakende jaoks | Nõuab distsipliini peaharu tarnitavana hoidmiseks | Ettevõtted muudatusakendega |
| Pidev juurutamine (täielikult automaatne) | Kiireim tagasiside; väikseimad partiid | Nõuab küpseid teste ja jälgitavust | Kõrge usaldusega, kõrge sagedusega meeskonnad |
| Sinine-roheline | Kohene tagasipööramine; lihtne mentaalmudel | Kahekordistab keskkonnakulu lülitumise ajal | Kriitilised teenused, mis vajavad kiiret tagasipööramist |
| Kanaarilind + järkjärguline tarne | Piirab plahvatusraadiust; andmepõhine | Keeruline ehitada; vajab häid mõõdikuid | Suuremahulised kasutajale suunatud süsteemid |
| Funktsioonilipud | Eraldab juurutamise väljalaskest | Lippude võlg, kui ei puhastata | Meeskonnad, kes tarnivad pooleliolevat tööd ohutult |

Keskne kompromiss on kiirus versus kontroll, kuid see on sageli vale valik. Küps automatiseerimine annab mõlemad: väljalasked on kiiremad, sest need on väiksemad, ja ohutumad, sest iga ühe kontrollitakse ja see on pööratav. Päris kulu on ettemakstav investeering testikatvusse, jälgitavusse ja torustikuinseneeriasse, pluss jätkuv distsipliin neid terve hoida. Organisatsioonid, kes sellelt investeeringult kokku hoiavad, saavad kiiruse ilma ohutuseta, mis on hullem kui aeglane käsitsi protsess.

## Küsimused meeskonnaga arutamiseks

1. **Mis on teie sihtmärk commit-etapi tagasiside ajale ja mis ära lõigatakse, kui komplekt kasvab kümnest minutist välja?** Aeglane commit-etapp tapab vaikselt pideva integreerimise, sest arendajad lõpetavad rohelise ootamise ja hakkavad muudatusi partiidesse koondama. Otsustage number nüüd (see peatükk väidab alla kümne minuti kasuks) ja otsustage mehhanism selle hoidmiseks: paralleelsed töölised, range testipüramiid ja aeglaste integratsioonikontrollide liigutamine hilisemasse etappi. Ettevõtte mastaabis on see platvormiotsus, sest sajad insenerid jagavad sama torustikku ja iga lisaminut korrutub üle iga commit'i. Tooge koosolekule päris andmed: praegune torustiku kestuse p50 ja p95, kümme aeglaseimat testi ning kui sageli inimesed käivitavad uuesti, mitte ei oota. Kui te ei oska sihtmärki nimetada ja numbritega kaitsta, triivib teie torustik partiitöötluse poole, mis kannab CI-kostüümi.

2. **Millist juurutusstrateegiat iga teenus kasutab ja kes selle valiku eest vastutab?** Veerev, sinine-roheline ja kanaarilind ei ole vahetatavad: need vahetavad kulu, tagasipööramise kiirust ja keerukust erinevalt ning õige valik sõltub teenuse plahvatusraadiusest. Sinine-roheline ostab kohese tagasipööramise kahekordistatud keskkonna hinnaga lülitumise ajal, mis on väärt maksesüsteemi jaoks ja raiskav sisemise armatuurlaua jaoks. Kanaarilind piirab kokkupuudet, kuid nõuab häid tervisemõõdikuid ja rohkem torustikuinseneeriat. Suure või reguleeritud maastiku jaoks toodab selle jätmine iga meeskonna harjumuse hooleks ebajärjekindlust, mis ilmneb intsidendi ajal, seega leppige kokku vaikeväärtused teenusetaseme kaupa ja salvestage otsus. Tooge oma teenusekataloog ja märgistage iga teenus selle strateegia, tagasipööramistee ja selle kutse omava inimesega.

3. **Kuidas te tõestate, et tootmises olev artefakt on täpselt see, mis läbis iga värava?** Ehita üks kord ja edenda identset artefakti on kogu mäng auditeeritavuse jaoks ning see läheb katki hetkel, kui keegi ehitab keskkonna kohta uuesti või paikab töötavat kasti. Ettevõtte ja valitsuse keskkondades palub audiitor teil jälgida töötavat binaari tagasi selle commit'i, ülevaatuse ja kinnitusteni ning soovite, et see vastus võtaks sekundeid, mitte nädala. Otsustage, kuidas te seda jõustate: muutumatud artefaktid, allkirjastatud pildid, allkirja kontrollimine juurutamise ajal ja konfiguratsioon, mis süstitakse juurutamisel, mitte küpsetatakse eraldi ehitustesse. Tooge praegused lüngad lauale, näiteks iga etapp, mis ehitab uuesti, iga käsitsi kiirparanduse tee ja iga koht, kus konfiguratsioon artefakti hargnema paneb. Vastus määrab, kas teie vastavustõendid on torustiku kõrvalsaadus või käsitsi kiirustamine enne iga auditit.

4. **Kui peaharu muutub punaseks, mis tegelikult peatub ja kuidas käsitlete ebastabiilseid teste?** Torustik on autoriteetne värav ainult siis, kui punane ehitus tõesti töö peatab, ometi talub paljud organisatsioonid vaikselt katkist peaharu ja vahelduvate rikete tööjääki, mis õpetab arendajaid uuesti käivitama, kuni roheline, ja tarnima rikete peale. Suure meeskonna jaoks see mädanik liitub, sest ühe meeskonna ignoreeritud ebastabiilsus saab kõigi ettekäändeks väravast mööda minna ning usaldust torustiku vastu on palju odavam hoida kui uuesti ehitada. Kaaluge konkureerivaid tõmbeid: range peata-liin reegel kaitseb kvaliteeti, kuid võib blokeerida sadu insenere ühe halva commit'i pärast, samas kui leebe poliitika säilitab läbilaske ja erodeerib väravat. Tooge arutelusse tõendid: teie praegune peaharu punase aja, karantiini pandud või ebastabiilsete testide arv, uuesti käivitamise määr ja kui sageli muudatused liidetakse ebaõnnestuva kontrolli kohal. Ettevõtte ja valitsuse keskkondades nimetage, kes omab ebastabiilsuse sorteerimist ja kellel on volitus liitmisi külmutada, sest värav, mida keegi ei vastuta jõustama, on see, mille audiitorid leiavad olevat rutiinselt tühistatud.

5. **Milline on teie funktsioonilippude elutsükkel ja kes vastutab nende pensionistamise eest?** Lipud on see, mis laseb teil eraldada juurutamise väljalaskest ja peita pooleliolevat tööd, kuid iga lipp on haru teie koodis, mis ise ei puhasta, ja haldamata lipud kogunevad tingimuslikuks keerukuseks, mida keegi ei julge puudutada. Suures maastikus on see võlg ohtlik, sest aegunud lipp võib vaikselt värava taha panna turbeparanduse või lülitada testimata kooditeed tootmisse ning selle loonud inimene on sageli edasi läinud. Tasakaalustage pinget: lipud ostsid teile ohutu, järkjärgulise tarne, seega eesmärk ei ole vähem lippe, vaid distsiplineeritud elutsükkel omaniku, aegumisootuse ja tööriistadega, mis toovad aegunud esile. Tooge praegune inventuur koosolekule: kui palju lippe on elus, kui vana on vanim, millel pole omanikku ja kas mõni pikaealine lipp toimib nüüd püsikonfiguratsioonina, mis kuulub mujale. Reguleeritud keskkondade jaoks lisage, kes võib lippu tootmises muuta ja kas see muudatus logitakse sama rangusega nagu juurutus, sest lipu ümberlülitamine on väljalase isegi siis, kui torustik iial ei jookse.

6. **Kus on piir inimväravaga pideva tarne ja täieliku pideva juurutamise vahel ning kes seab tagasipööramise lävendid?** Pidev tarne hoiab inimese väljalaske ajastuse üle kontrolli, mis sobib seadusjärgsete muudatusakendega ja kõrge plahvatusraadiusega süsteemidega, samas kui pidev juurutamine tarnib iga läbinud muudatuse automaatselt ja nõuab küpseid teste, jälgitavust ja automatiseeritud tagasipööramist ohutuks olemiseks. Suure või reguleeritud organisatsiooni jaoks on vastus harva ühtlane: teie turundussait võib juurutada pidevalt, samal ajal kui teie maksete tuum hoiab dokumenteeritud inimväravat, ja selle joone tõmbamine teenusetaseme kaupa hoiab ära nii tarbetu hõõrdumise kui ka hoolimatu automatiseerimise. Konkureerivad kaalutlused on kiirus ja partii suurus versus kontroll ja auditeeritavus, pluss tervisemõõdikute inseneerikulu, mida automatiseeritud tagasipööramine nõuab. Tooge tõendid: teenuse kohta muudatusrikke määr, keskmine taastumisaeg, praegune väljalaskerütm ja objektiivsed signaalid (veamäär, viivitus, küllastus), mida usaldaksite inimesteta edendama või tagasi pöörama. Valitsuse ja ettevõtte keskkondades siduge iga tase sellega, kes omab tagasipööramise lävendeid ja kes kinnitab mis tahes liikumise väravdatud väljalaskelt täielikule automatiseerimisele, et otsus oleks tahtlik, mitte triivitud.

## Sektori vaade

**Idufirma.** Toetuge hallatud CI/CD-le esimesest päevast: hostitud jooksja, üks torustik, üks muutumatu pilt ja automaatne juurutamine ettevalmistusse liitmisel. Ärge ehitage torustikutaristut, mida peate seejärel hooldama. Funktsioonilipud lasevad kahel või kolmel inseneril pooleliolevat tööd ohutult liita ja tarnida mitu korda päevas ning ühe klõpsuga tootmisjuurutus pluss kiire lipu väljalülitamine on kogu muudatuste kontroll, mida vajate, kuni mastaap sunnib rohkemat.

**Väikeettevõte.** Ilma pühendatud platvormi- või väljalaskeinseneri eelistage torustikku, mille teie lähtekoodi hostija annab (sisseehitatud Actions või samaväärne), ja selle vaikejuurutusstrateegiat kõigele eritellimusele. Raamistage ostmise-versus-ehitamise valik ausalt: hallatud torustik ja hostimisplatvorm sisseehitatud tagasipööramisega maksavad vähem kui eritellimusseadistuse tarbitavad inseneritunnid. Hoidke hädavajalikud, milleks on ehita üks kord, edenda sama artefakti ja lihtne tagasipööramine, ning jätke järkjärgulise tarne masinavärk vahele, kuni maht seda õigustab.

**Suurettevõte.** Põhiprobleem on järjepidevus paljude meeskondade üle: standardiseerige jagatud torustikumall, mis jõustab ülevaatuse, skaneerimise, allkirjastatud muutumatud artefaktid ja juurutusstrateegiad teenusetaseme kaupa, nii et kvaliteet ei varieeru meeskonniti. Käsitlege torustiku definitsioone ülevaadatud koodina, jäädvustage muudatuste kontrolli tõendid automaatselt ning hallake funktsioonilippe ja tagasipööramise lävendeid valitsetud varadena, mitte iga meeskonna privaatse harjumusena. Tulu on kiirem tarne ja auditi tõendid kõrvalsaadusena kvartaalse kiirustamise asemel.

**Riigisektor.** Hankereeglid, seadusjärgsed muudatusaknad ja avalik vastutus kujundavad torustikku. Eelistage tagajärgedega süsteemide jaoks täielikule automatiseerimisele pidevat tarnet dokumenteeritud inimese väljalaskeväravaga, klassifitseerige rutiinne töö eelkinnitatud standardmuudatusteks ja hoidke kohest tagasipööramisteed (sinine-roheline või automatiseeritud kanaarilind) teenustele, millest kodanikud sõltuvad kitsastel iga-aastastel akendel. Veenduge, et torustik registreerib, kes iga muudatuse kinnitas, millised testid jooksid ja milline artefakt juurutati, nii et läbipaistvuse ja auditi kohustused täidab tavaline töövoog, mitte käsitsi paberimajandus.

## Näited

**Idufirma.** Nelja inimesega SaaS-idufirma seab üles ühe GitHub Actions torustiku, mis käitab ühiktestid, ehitab ühe Dockeri pildi ja juurutab seda sama pilti automaatselt ettevalmistusse iga peaharule liitmisel. Tootmisjuurutus on üks klõps ja asutajad toetuvad funktsioonilippudele, et saaksid liita pooleliolevat tööd lipu taha, mitte hoida haru elus nädalaid. Kui halb väljalase libiseb läbi, lülitavad nad lipu sekunditega välja ja parandavad rahulikult, mis hoiab nende pisikese meeskonna mitu korda päevas tarnimas ilma pühendatud operatsioonide inimeseta.

**Suurettevõte.** Ülemaailmne pank konsolideerib kümneid meeskonnapõhiseid Jenkinsi töid standardiseeritud torustikumalliks, mille iga tooteeskond pärib. Mall jõustab staatilise analüüsi, sõltuvuste skaneerimise ning allkirjastatud muutumatu artefakti ja juurutab kanaarilinnu abil automatiseeritud tagasipööramisega, mis on seotud veamäära ja viivituse lävenditega. Kuna sama artefakti edendatakse testist tootmiseni ja iga värav logitakse, saavad panga audiitorid jälgida iga tootmisbinaari tagasi selle commit'i, ülevaatuse ja kinnituseni sekunditega, asendades kvartaalse käsitsi tõendite kogumise harjutuse.

**Riigisektor.** Riiklik maksuamet, mis moderniseerib esitamissüsteemi, võtab kasutusele pideva tarne selgesõnalise inimese väljalaskeväravaga, et saaks austada seadusjärgseid muudatusaknaid esitamishooajal. Rutiinsed muudatused klassifitseeritakse standardseteks eelkinnitatud muudatusteks, mis voolavad automaatselt ettevalmistusse. Tootmisväljalase nõuab ühte dokumenteeritud kinnitust, mille torustik registreerib. Sinine-roheline juurutus annab ametile kohese tagasipööramistee, kui defekt tootmisse jõuab, mis on kriitiline, kui miljonid kodanikud sõltuvad teenusest kitsal iga-aastasel aknal.

## Ärikaalutlused: motivatsioon, ROI ja TCO

CI/CD investeeringu tulu ilmneb vähenenud muudatuste etteaja, madalama muudatusrikke määra ja kiirema taastumisena, kui intsidente toimub: mõõdikud, mida uuringud järjekindlalt seovad nii tarnetulemuslikkuse kui ka organisatsiooniliste tulemustega. Kiiremad, väiksemad väljalasked vähendavad koordineerimise üldkulu, mis tarbib mastaabis inseneeriavõimekust, ja automatiseeritud kontrollimine vähendab kallist, moraali nõrgestavat tööd tootmisdefektide tulekustutamisel.

Omamise kogukulu kaalub kasutuselevõtu kulu mitte-omaksvõtmise kulu vastu. Kasutuselevõtu kulud hõlmavad torustike ehitamist ja hooldamist, testikatvuse kasvatamist ning investeeringut jälgitavusse ja platvormipersonali. Mitte-omaksvõtmise kulu on suurem, kuid vähem nähtav: aeglased käsitsi väljalasked, integreerimisvaev, tootmisintsidendid, mis kahjustavad mainet, ja reguleeritud keskkondades ebaõnnestunud auditid ning parandamine. Juhtkonnale on argument parim raamistada riski vähendamise ja võimekuse mõistes. Automatiseerimine muudab nappi vanemate inseneride aega korduvast väljalasketööst tootetööks, muutes samal ajal katkestused harvemaks ja lühemaks.

## Antimustrid ja lõksud

- **Lumehelbetorustikud.** Iga meeskond ehitab käsitsi ainulaadse torustiku, nii et täiustusi ja parandusi ei saa jagada ja kvaliteet varieerub metsikult.
- **Uuesti ehitamine keskkonna kohta.** Iga etapi jaoks uuesti ehitamine rikub „ehita üks kord“ garantii ja laseb peenetel erinevustel tootmisse jõuda.
- **Ignoreeritud punased ehitused.** Püsivalt katkise peaharu talumine hävitab usalduse torustiku vastu ja normaliseerib rikete peale tarnimise.
- **Lahendamata ebastabiilsed testid.** Vahelduvad rikked õpetavad arendajaid uuesti käivitama, kuni roheline, nurjates värava eesmärgi.
- **Käsitsi kinnitamise teater.** Muudatuste nõuandev nõukogu, mis kõike templiga kinnitab, lisab viivitust ilma ohutust lisamata.
- **Lippude võlg.** Funktsioonilipud, mida iial ei eemaldata, kogunevad hooldamatuks tingimuslikuks keerukuseks.
- **Juurutamine on väljalase.** Nende sidumine tähendab, et iga kasutajale suunatud muudatus nõuab riskantset uuesti juurutamist.

## Küpsusmudel

**Tase 1: algatamine.** Ehitused ja juurutused on suures osas käsitsi, ad hoc ja reaktiivsed. Integreerimine toimub hilja, väljalasked on harvad ja stressirohked, tagasipööramine tähendab vana versiooni käsitsi uuesti juurutamist ja ühist arusaama torustikuväravast pole.

**Tase 2: arendamine.** Automatiseeritud ehitused ja ühiktestid jooksevad igal commit'il, kuid praktikad varieeruvad meeskonniti. Juurutused on skriptitud, kuid ikka käsitsi käivitatud ja jälgitud, mõned keskkonnad on järjepidevad ja artefakte võidakse ikka etapi kohta uuesti ehitada. Kus torustik on olemas, on see sageli lumehelves, mida ei saa jagada.

**Tase 3: standardimine.** Dokumenteeritud, standardiseeritud torustikumalli jõustatakse meeskondade üle. See edendab ühte muutumatut artefakti läbi kõigi keskkondade, rakendab automatiseeritud kvaliteedi- ja turbeväravaid, kodeerib nõutavad kontrollid, nagu ülevaatuse kinnitus ja skaneerimise tulemused, ning jäädvustab muudatuste kirjed automaatselt. Juurutusstrateegiad, nagu kanaarilind või sinine-roheline, valitakse tahtlikult teenusetaseme kaupa.

**Tase 4: juhtimine.** Tarnet mõõdetakse ja kontrollitakse lähtetasemete vastu. Organisatsioon jälgib muudatuste etteaega, juurutuste sagedust, muudatusrikke määra ja keskmist taastumisaega, koos torustiku p50 ja p95 kestuse, ebastabiilsete testide ja uuesti käivitamise määrade ning funktsioonilipu vanusega. Tagasipööramise lävendid seatakse vaadeldud veamäära, viivituse ja küllastuse andmetest, väravaid jõustatakse tõendite, mitte harjumuse põhjal ning igal mõõdikul on omanik, kes tegutseb, kui see sihtmärgist triivib.

**Tase 5: orkestreerimine.** Tarne paraneb pidevalt ja on lõimitud üle organisatsiooni. Järkjärguline tarne automatiseeritud, mõõdikupõhise tagasipööramisega on norm, väljalase on juurutamisest lahti seotud hästi valitsetud lippude kaudu ja vastavustõendid toodetakse automaatselt kõrvalsaadusena. Torustik kohandub, kui maastik muutub, ja tarnemõõdikud toidavad äri- ning riskiplaneerimist, nii et investeering voolab suurima võimendusega parandustesse.

## Arutelumõtted

- Kus on õige piir inimväravaga pideva tarne ja täieliku pideva juurutamise vahel teie kõige kriitilisemate süsteemide jaoks?
- Kuidas hoiate kohustusliku muudatushalduse protsessi mõtestatuna, muutmata seda templiga kinnitamise teatriks?
- Millised objektiivsed tervisemõõdikud peaksid automatiseeritud tagasipööramist juhtima ja kes omab nende lävendeid?
- Kuidas peaksid platvormimeeskonnad tasakaalustama standardiseeritud torustikumalle ebatavaliste nõuetega meeskondade õiguspäraste vajadustega?
- Milline on teie poliitika ja tööriistad funktsioonilippude pensionistamiseks enne, kui need muutuvad võlaks?
- Kuidas mõõdate, kas kiirem tarne tegelikult parandab ärilisi tulemusi, mitte ei tarni lihtsalt rohkem?

## Põhijäreldused

- CI, CD ja pidev juurutamine on eristatud; valige automatiseerimise tase, mis sobib teie riskitaluvuse ja küpsusega.
- Ehitage artefakt üks kord ja edendage identset artefakti läbi iga keskkonna.
- Kavandage torustik järjestatud kvaliteediväravatena, mis on optimeeritud kiire tagasiside jaoks, ja käsitlege seda autoriteetse tarneotsusena.
- Valige juurutusstrateegiad tahtlikult ning võtke kasutusele järkjärguline tarne automatiseeritud tagasipööramisega plahvatusraadiuse piiramiseks.
- Eraldage väljalase juurutamisest funktsioonilippudega ja hallake lippude võlga.
- Reguleeritud keskkondades jäädvustage muudatuste kontrolli tõendid automaatselt, mitte käsitsi paberimajanduse kaudu.

## Viited ja lisalugemine

- Jez Humble ja David Farley, *Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation*.
- Nicole Forsgren, Jez Humble ja Gene Kim, *Accelerate: The Science of Lean Software and DevOps*.
- Gene Kim, Jez Humble, Patrick Debois ja John Willis, *The DevOps Handbook*.
- Gene Kim, Kevin Behr ja George Spafford, *The Phoenix Project*.
- Betsy Beyer, Chris Jones, Jennifer Petoff ja Niall Richard Murphy (toim.), *Site Reliability Engineering*.
- Pete Hodgson, "Feature Toggles (Feature Flags)" (essee).
- ITIL (Information Technology Infrastructure Library), muudatushalduse juhised.
