# 2.6 Versioonihaldus ja lähtekoodi haldamine

## Ülevaade ja motivatsioon

Mõelge [versioonihaldusest](https://en.wikipedia.org/wiki/Version_control) kui koodibaasi kirjesüsteemist. See jäädvustab iga muudatuse, sealhulgas kes, millal ja miks selle tegi, ning laseb paljudel inimestel töötada sama tarkvara kallal üksteist üle kirjutamata. Suure organisatsiooni jaoks on see palju enamat kui varukoopia. See on alus, millele toetuvad koostöö, [pidev integratsioon](https://en.wikipedia.org/wiki/Continuous_integration) (CI), auditeerimine ja väljalaske haldamine. Teie valikud hargnemise, hoidla struktuuri ja commit'ide distsipliini kohta kujundavad, kui kiiresti ja kui turvaliselt meeskond saab liikuda.

Suurte meeskondade jaoks on lähtekoodi haldamine tegelikult koordineerimisprobleem suures mahus. Kui sajad insenerid lükkavad muudatusi ühisesse koodi, vajavad nad strateegiat, mis hoiab ühendamised väikesed, peaharu väljalaskevalmina ja ajaloo loetavana. Pidevalt integreeriv meeskond voolab sujuvalt. Meeskond, kes laseb harudel nädalaid lahkneda, rabeleb ühest integratsioonikriisist teise. Ka hoidla struktuur, üks suur hoidla või mitu, kujundab, kuidas meeskonnad koodi jagavad ja koordineerivad.

Suurettevõtete ja riigiasutuste keskkonnad lisavad veel mõne nõude: jälgitavus, ligipääsu kontroll ja säilitamine. Muudatus võib vajada auditiks sidumist heakskiidetud tööüksusega. Saladused ei tohi kunagi ajalukku sattuda. Ligipääs hoidlale peab austama turbepiire. Siin saavad teie versioonihalduse tavad organisatsiooni kontrolliraamistiku osaks ning viga, näiteks lekkinud saladus või auditeerimatu ajalugu, võib tuua tõsiseid tagajärgi.

## Põhiprintsiibid

- Integreerige väikesi muudatusi sageli; pikk lahknemine on ühendamisvalu juur.
- Hoidke peaharu alati väljalaskevalmina.
- Ajalugu on dokumentatsioon; kirjutage commit'id tulevasele lugejale, kes peab mõistma, miks.
- Ärge kunagi commit'ige saladusi; käsitlege iga ajalukku jõudnud saladust kompromiteerituna.
- Automatiseerige hügieeni jõustamine (konksud, CI kontrollid), mitte ärge toetuge ainult distsipliinile.
- Valige hoidla struktuur (mono või poly) selle järgi, kuidas meeskonnad tegelikult koodi jagavad ja koordineerivad, mitte moe järgi.
- Siduge muudatused nende põhjendusega (tööüksused, piletid või otsused) jälgitavuse jaoks.

## Soovitused

### Eelistage tüvepõhist arendust lühiealiste harudega

Kalduge [tüvepõhise arenduse](https://en.wikipedia.org/wiki/Trunk-based_development) poole: integreerige ühisesse peaharusse sageli, kasutades tundide või päevade, mitte nädalatega mõõdetavaid lühiealisi funktsiooniharusid. Lühikesed harud hoiavad ühendamised väikesed ja integratsiooni pidevana ning see harjumus on tugevalt seotud kõrge tarnesooritusega. Kui töö pole veel valmis, ärge parkige seda pikaealisele harule. Kasutage [funktsioonilippe](https://en.wikipedia.org/wiki/Feature_toggle), käitusaegseid lüliteid, mis peidavad lõpetamata töö, et saaksite selle turvaliselt ühendada. Hoidke pikaealised väljalaskeharud tõelise mitme versiooni toe jaoks ja minge sisse teades, millist hoolduskulu need kannavad.

### Valige hargnemismudel, mis sobib väljalaskerütmiga

Sobitage [hargnemismudel](https://en.wikipedia.org/wiki/Branching_(version_control)) sellega, kuidas te tegelikult väljalaskeid teete. Kui juurutate pidevalt, teenib teid hästi tüvepõhine arendus minimaalse hargnemisega. Kui tarnite klientidele versioonitud väljalaskeid või toetate korraga mitut elavat versiooni, võite vajada väljalaskeharusid ja tagasiportimist. Hoiduge raskekaalulistest paljude pikaealiste harudega mudelitest, kui teie väljalaskemudel neid tõesti ei nõua, sest need paljundavad ühendamise ja hoolduse üldkulu.

### Otsustage monohoidla ja mitme hoidla vahel teadlikult

Haarake [monohoidla](https://en.wikipedia.org/wiki/Monorepo), ühe paljusid projekte hoidva hoidla järele, kui meeskonnad jagavad koodi tihedalt, vajavad aatomseid projektideüleseid muudatusi ning tahavad ühtseid tööriistu ja nähtavust. Vastutasuks aktsepteerite vajadust skaleeritud ehitustööriistade ja ligipääsukontrollide järele. Haarake mitme hoidla (polyrepo), projekti või teenuse kaupa eraldi hoidlate järele, kui meeskonnad ja teenused on tõesti sõltumatud, tahavad eraldatud ligipääsu ja väljalasketsükleid ega vaja aatomseid hoidlateüleseid muudatusi. Vastutasuks aktsepteerite hoidlaid hõlmavate muudatuste koordineerimise kulu. Mõlemad toimivad suures mahus. Pidevat hõõrdumist loob vale valik teie sidususe mustri jaoks.

### Jõustage commit'ide hügieen ja kokkuleppelised commit'id

Nõudke commit'i teateid, mis selgitavad, miks muudatus tehti, mitte ainult mida. Võtke kasutusele tava nagu kokkuleppelised commit'id (conventional commits), et teated oleksid struktureeritud ja masinloetavad, mis laseb automatiseerida muudatuste logisid ja versioneerimist. Hoidke commit'id aatomsed, üks loogiline muudatus igaühes, et ajalugu oleks kahendotsitav ja lihtne tagasi pöörata. Laske konksudel ja CI kontrollidel jõustada teate vorming ja põhihügieen, mitte toetuge mälule.

### Hoidke suured binaarfailid ja genereeritud kood tavaajaloost väljas

Ärge commit'ige suuri binaarvarasid otse põhiajalukku, sest need paisutavad igavesti iga kloonimist. Kasutage selle asemel suurte failide hoidmise mehhanismi või artefaktihoidlat. Reeglina vältige ka genereeritud koodi commit'imist; genereerige see ehitusel. Kui peate tõesti genereeritud artefakti commit'ima, eraldage ja märgistage see selgelt, et see ei reostaks ülevaatusi ja erinevusi.

### Takistage saladustel hoidlasse sattumast

Pange automaatne saladuste skannimine commit'i-eelsetesse konksudesse ja CI-sse, nii et mandaadid blokeeritakse enne maandumist. Andke inseneridele korralik saladuste halduse süsteem, nii et neil pole kunagi vaja mandaati koodi sisse kirjutada. Ja käsitlege iga ajalukku jõudnud saladust kompromiteerituna: vahetage see kohe välja. Kui saladus on lükatud ja kloonitud, on selle ajaloost eemaldamine raske ja ebausaldusväärne.

### Kehtestage ligipääsu kontroll ja jälgitavus

Seadistage ligipääs hoidlale nii, et see austaks turbepiire ja [vähimate privileegide](https://en.wikipedia.org/wiki/Principle_of_least_privilege) põhimõtet. Siduge commit'id või tõmbetaotlused tööüksustega, nii et iga muudatus on jälitatav põhjenduseni, mis aitab nii igapäevast insenerikonteksti kui ka auditit. Kaitske võtmeharusid nõutud kontrollide ja ülevaatustega, nii et miski ei ühine kokkulepitud väravaid läbimata.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused |
|---|---|---|
| Tüvepõhine arendus | Pidev integratsioon; väikesed ühendamised; suur voog | Nõuab funktsioonilippe ja distsipliini; vähem eraldatust |
| Pikaealised funktsiooniharud | Pooleli töö tugev eraldatus | Valusad ühendamised; hilinenud integratsioon; triiv |
| Monohoidla | Aatomsed projektideülesed muudatused; ühised tööriistad; nähtavus | Vajab skaleeritud ehitustööriistu; vaikimisi jäme ligipääsukontroll |
| Mitu hoidlat | Sõltumatud väljalasked; eraldatud ligipääs; lihtsad hoidlapõhised tööriistad | Rasked hoidlateülesed muudatused; versioonide koordineerimise üldkulu |
| Kokkuleppelised commit'id | Automaatsed muudatuste logid ja versioneerimine; järjepidev ajalugu | Tava tuleb ette kokku leppida; vajab jõustamist |

Suur kompromiss on siin integratsiooni sageduse ja eraldatuse vahel. Pikaealised harud tunduvad turvalisemad, sest teie töö seisab omaette, kuid just see eraldatus põhjustab hiljem kalleid ühendamisi ja integratsiooniüllatusi. Tüvepõhine arendus loobub eraldatuse tundest vastutasuks pideva odava integratsiooni eest ja palub kasutada funktsioonilippe ja distsipliini. Monohoidla ja mitme hoidla otsus vahetab projektideülese mugavuse meeskonna sõltumatuse vastu. Valige see, mis vastab sellele, kui tihedalt teie kood on tegelikult seotud.

## Küsimused meeskonnaga arutamiseks

1. **Millised kontrollid peavad läbima, enne kui midagi ühineb teie kaitstud peaharuga, ja kas see peaharu on tõesti alati väljalaskevalmis?** See peatükk käsitleb väljalaskevalmis peaharu põhiprintsiibina ja nimetab antimustriks kaitsmata peaharu, kus katkine või üle vaatamata kood jõuab haruni, millest kõik sõltuvad. Suures meeskonnas blokeerib punane peaharu korraga kõik, nii et nõutav värav on ühine turvaomadus, mitte isiklik. Tooge tõendid: mida harukaitse täna tegelikult jõustab ja kui sageli on peaharu praegu katki. Otsustage nõutud komplekt, läbivad testid, turbeskannimised ja ülevaatus, ning tehke peaharu väljalaskevalmiks poliitikaga, mitte lootusega. See värav laseb paljudel inimestel kartmata pidevalt integreerida.

2. **Kas kokkuleppeliste commit'ide kasutuselevõtt on teie meeskonna jaoks tava üldkulu väärt, arvestades, mida see automatiseerib?** Peatükk soovitab struktureeritud masinloetavaid commit'i teateid just sellepärast, et need lasevad automatiseerida muudatuste logisid ja versioneerimist, ning palub aatomseid commit'e, et ajalugu püsiks kahendotsitav ja tagasipööratav. Kompromiss on päris: maksate tava ette ja vajate jõustamist vastutasuks genereeritud väljalaskemärkmete ja usaldusväärse ajaloo eest. Tooge signaal selle kohta, mida teete täna käsitsi, näiteks muudatuste logide käsitsi kirjutamine või jaht selle järele, milline commit tõi sisse regressiooni. Kui teete sageli väljalaskeid või hooldate mitut versiooni, tasub automaatika tavaliselt end ära; kui lasete väljalaskeid harva, võib piisata kergemast tavast. Laske konksudel ja CI-l vormingut jõustada, et see ei toetuks mälule.

3. **Kas olete aktsepteerinud käituskulu, mida teie hoidla struktuur nõuab, olgu monohoidla tööriistad või hoidlateülene koordineerimine?** See peatükk ütleb, et nii monohoidla kui ka mitu hoidlat toimivad suures mahus ning et pidevat hõõrdumist loob vale valik teie sidususe mustri jaoks. Monohoidla vajab skaleeritud ehitustööriistu ja peenemat ligipääsukontrolli, mitu hoidlat aga muudavad iga hoidlaid hõlmava muudatuse versioonide lahknemise riskiga koordineerimisprojektiks. Tooge konkreetne signaal: kui sageli teie muudatused ületavad projektipiire ja kas ehitus- ja ligipääsutööriistad suudavad praegust struktuuri kanda. Kui projektideülesed aatomsed muudatused on sagedased, investeerige monohoidla tööriistadesse; kui meeskonnad ja teenused on tõesti sõltumatud, aktsepteerige hoidlateülese koordineerimise kulu teadlikult. Mõte on sobitada struktuur sellega, kui tihedalt kood on tegelikult seotud, ja seejärel rahastada struktuuri nõutud tööriistad.

4. **Kui elav mandaat commit'itaks praegu tiheda liiklusega hoidlasse, kui kiiresti te selle tuvastaksite ja kas väljavahetamine on tõesti automaatne, mitte lootus?** See peatükk käsitleb iga ajalukku jõudnud saladust kompromiteerituna ja hoiatab, et hilisem eemaldamine on raske ja ebausaldusväärne, nii et ainsad päris kaitsed on ennetamine ja kiire väljavahetamine. Suure meeskonna puhul risk kuhjub: ühisesse hoidlasse lükatud saladus kloonitakse minutitega kümnetesse masinatesse ja peegeldatakse CI vahemäludesse, nii et aeglane inimlik reaktsioon garanteerib rikkumise. Vastukaaluks on hõõrdumine: agressiivne commit'i-eelne skannimine ja sunnitud väljavahetamine aeglustavad inimesi ja toodavad valepositiivseid, nii et kontrolle tuleb häälestada, mitte välja lülitada. Tooge tõendid: kas saladuste skannimine töötab nii commit'i-eelsetes konksudes kui ka CI-s, keskmine aeg teadaoleva lekke tuvastamiseks ja väljavahetamiseks ning kas inseneridel üldse on saladuste halduse süsteem, mis võtab ära kiusatuse neid koodi kirjutada. Suurettevõtetes ja riigiasutustes siduge see intsidentide protsessi ja säilitamisreeglitega, sest lekkinud mandaat auditeeritavas ajaloos on nii turbe- kui ka vastavussündmus ning reguleerija küsib, kes teadis ja kui kiiresti ta tegutses.

5. **Kas teie harud on tõesti lühiealised ja kui mitte, siis miks pargitakse lõpetamata töö harule, selle asemel et see funktsioonilipu taha peita?** Peatükk toetub tugevalt tüvepõhisele arendusele, sest pikk lahknemine on ühendamisvalu juur, ja pakub funktsioonilippe mehhanismina, mis laseb poolikut tööd turvaliselt ühendada, selle asemel et seda nädalaid eraldada. Suures meeskonnas on see koordineerimise omadus, mitte isiklik eelistus: iga nädalaid elav haru saab reaalsuse eraviisiliseks hargnemiseks, mille keegi peab lõpuks lepitama, ja lepitamise kulu kasvab koosseisuga. Vastukaal on, et funktsioonilippudel on oma kulu, sealhulgas käitusaegne keerukus, kombinatsioonide testimine ja aegunud lipud, mis tuleb eemaldada. Tooge andmed: harude eluea tegelik jaotus, kui sageli integratsioon tekitab konflikte või üllatusi ning mitu pikaealist haru on praegu olemas ja miks. Suure või reguleeritud organisatsiooni puhul lisage väljalaskepilt, sest tõeline mitme versiooni tugi võib õigustada pikaealisi väljalaskeharusid distsiplineeritud tagasiportimisega ja see on teine otsus kui igapäevase funktsioonitöö parkimine peaharust eemal.

6. **Kas iga muudatus teie ajaloos on jälitatav autori ja põhjenduseni õigetes turbepiirides ja kas see peaks auditile vastu?** See peatükk käsitleb ligipääsu kontrolli, vähimaid privileege ja muudatuste sidumist tööüksustega organisatsiooni kontrolliraamistiku osana, mitte valikulise lihvina. Suure meeskonna jaoks muudab jälgitavus läbipaistmatu commit'ide voo millekski, mille üle saab intsidendi või vastavusülevaatuse ajal mõtiskleda, ning ligipääsupiirid takistavad ühel kompromiteeritud kontol jõudmast koodini, mida see ei tohiks kunagi puudutada. Vastukaal on arendajate kiirus: kohustuslikud tööüksuse lingid, peeneteralised õigused ja nõutud ülevaatused lisavad tseremooniat, mida väike kiire meeskond võib mõistlikult vahele jätta. Tooge tõendid: kas kaitstud harud tegelikult nõuavad väidetud kontrolle ja ülevaatusi, kas commit'id päriselt viitavad heakskiidetud tööüksustele ja kuidas ligipääs vastab tänastele päris turbepiiridele. Suurettevõtete ja riiklikus kontekstis siduge see salastatuse, säilitamise ja auditikohustustega, sest auditeerimatu ajalugu või liiga lai ligipääsuõigus saab leiuks, mis võib programmi peatada või akrediteerimise läbi kukutada.

## Sektori vaade

**Idufirma.** Kiirus ja ellujäämine võidavad. Kasutage ühte hoidlat, töötage tüvepõhiselt, ühendage lühiealisi harusid mitu korda päevas ja peitke lõpetamata töö lihtsate funktsioonilippude, mitte pikkade harude taha. Lülitage saladuste skannimine sisse juba esimesest commit'ist, sest avalikus hoidlas lekkinud võti võib uputada firma, kellel pole turbemeeskonda selle ohjamiseks. Jätke keerukad hargnemismudelid ja raske protsess vahele; kaitstud põhiharu ja sisukad commit'i teated on piisav distsipliin kiireks liikumiseks.

**Väikeettevõte.** Kui pole eraldi platvormi- või DevOpsi spetsialisti ja eelarve on kitsas, ostke hallatud vaikeväärtused, mitte ärge ehitage. Majutatud Giti pakkuja annab harukaitse, nõutud ülevaatused ja saladuste skannimise karbist välja, seega toetuge neile, mitte ärge majutage serverit, mida te ei suuda hooldada. Raamistage otsus andmehügieenina: teadke, millised hoidlad hoiavad tundlikku konfiguratsiooni, hoidke mandaadid pakkuja saladuste halduris ja laske platvormil jõustada need vähesed reeglid, mida te tegelikult vajate.

**Suurettevõte.** Raske probleem on järjepidevus paljude meeskondade vahel. Standardige harukaitse, commit'i tavad ja saladuste skannimine organisatsioonilise poliitikana, et rühmad lakkaksid neid uuesti leiutamast, ning tehke monohoidla ja mitme hoidla valik teadlikult sidususe mustri järgi, rahastades selle nõutud skaleeritud ehitustööriistu või hoidlateülest koordineerimist. Suunake muudatused koodi omandi reeglitega õigetele ülevaatajatele, siduge commit'id jälgitavuse jaoks tööüksustega ja käsitlege versioonihalduse hügieeni juhitud kontrollina omanike ja mõõdikutega, mitte individuaalse harjumuse asjana.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad kogu seadistust. Nõudke igalt commit'ilt viidet heakskiidetud tööüksusele, juhtige ligipääsu salastatuse piiride kaupa ning muutke saladuste skannimine ja kohene väljavahetamine dokumenteeritud intsidentide protsessi all kohustuslikuks. Toetage mitut juurutatud versiooni pikaealiste väljalaskeharude ja distsiplineeritud tagasiportimisega, kus kõik asukohad ei saa korraga uuendada, ning hoidke ajalugu auditeeritav ja säilitatuna, et akrediteerimise, teabenõuete ja järelevalve päringutele saaks vastata rabelemata.

## Näited

**Idufirma.** Kolme inimesega idufirma töötab nii harjumusest kui ka vajadusest tüvepõhiselt, ühendades lühiealisi harusid põhiharusse mitu korda päevas ja peites poolikud funktsioonid lihtsate lippude taha. Saladuste skannimine lülitatakse CI-s sisse esimesest commit'ist, sest avalikus hoidlas lekkinud API võti võiks uputada firma, kellel pole turbemeeskonda tagajärgede ohjamiseks. Üks hoidla, kaitstud põhiharu ja sisukad commit'i teated annavad piisavalt distsipliini kiireks liikumiseks, komistamata omaenda ajaloo otsa.

**Suurettevõte.** Suur tehnoloogiafirma käitab monohoidlat sadade teenuste ja ühiste teekidega. Skaleeritud ehitustööriistad ja koodi omandi reeglid suunavad iga muudatuse õigetele ülevaatajatele. Üks commit saab aatomselt uuendada ühist teeki ja kõiki selle tarbijaid korraga, vältides hajutatud hoidlaid vaevavaid versioonide lahknemise probleeme. Tüvepõhine arendus funktsioonilippudega hoiab peaharu väljalaskevalmina ning saladuste skannimine blokeerib mandaadid kogu hoidlas juba commit'imise hetkel.

**Riigisektor.** Riiklik kaitsetööstuse töövõtja järgib ranget jälgitavust. Iga commit peab viitama heakskiidetud tööüksusele. Harukaitse nõuab läbitud turbeskannimisi ja sõltumatut ülevaatust ning ligipääsu juhitakse rangelt salastatuse piiride kaupa. Saladuste skannimine on kohustuslik ja iga paljastatud mandaat käivitab intsidentide protsessi all kohese väljavahetamise. Pikaealised väljalaskeharud toetavad mitut juurutatud versiooni asukohtades, mis ei saa kõik korraga uuendada, koos distsiplineeritud turbeparanduste tagasiportimisega.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Mõistlik lähtekoodi haldamine on peaaegu tasuta kasutusele võtta ja kallis ilma olla. Tüvepõhine arendus ja pidev integratsioon on tarkvara tarne kõrge sooritusega kõige tugevamalt seotud tavade hulgas, mis omakorda korreleerub paremate organisatsiooniliste tulemustega. Puhas jälgitav ajalugu lühendab intsidentide diagnoosimise ja auditite rahuldamise aega ning distsiplineeritud hargnemine säästab teid korduvast, eelarvestamata integratsioonikriiside ja ühendamismaratonide kulust.

Suurim ebasümmeetriline risk on saladused versioonihalduses. Üks lekkinud mandaat võib põhjustada rikkumise, mille kulu varjutab iga tööriistainvesteeringu, ja ajalugu paneb sellised lekked püsima. Nende ennetamine on odav; koristamine mitte. Kehvad struktuurivalikud ilmnevad kroonilise hõõrdumisena: iga hoidlateülene muudatus muutub koordineerimisprojektiks või iga monohoidla ehitus pudelikaelaks. Juhtkonnale põhjendamiseks siduge hargnemisstrateegia tarne mõõdikute ja intsidentide diagnoosimise ajaga ning raamistage saladuste skannimine ja ligipääsu kontroll odavate kontrollidena kalli rikkumise ja auditi riski vastu.

## Antimustrid ja lõksud

- **Pikaealised lahknevad harud:** nädalatepikkune eraldatud töö, mis ühineb valusate riskantsete integratsioonisündmustena.
- **Saladused ajaloos:** koodi sisse kirjutatud mandaadid, mis püsivad kloonides igavesti ja nõuavad paljastumisel väljavahetamist.
- **Suurte binaaride commit'imine põhiajalukku:** paisutab püsivalt iga kloonimist ja aeglustab kõiki toiminguid.
- **Mõttetud commit'i teated:** „fix“, „wip“, „changes“, mis hävitavad ajaloo väärtuse dokumentatsioonina.
- **Genereeritud koodi commit'imine nagu käsitsi kirjutatut:** mürased erinevused, ühendamiskonfliktid ja segadus tõeallika üle.
- **Vale hoidla struktuur sidususe jaoks:** mitu hoidlat tihedalt seotud koodile või monohoidla ilma skaleeritud tööriistadeta.
- **Kaitsmata peaharu:** nõutud kontrolle pole, nii et katkine või üle vaatamata kood jõuab haruni, millest kõik sõltuvad.

## Küpsusmudel

- **Tase 1, algatamine:** juhuslik ja reaktiivne. Hargnemine on improviseeritud, harud elavad nädalaid, commit'i teated ütlevad „fix“ või „wip“, saladuste skannimist pole ja integratsioon rabeleb ühest ühendamiskriisist teise.
- **Tase 2, arendamine:** põhitavad ilmuvad, kuid erinevad meeskonniti. Hargnemismudel ja teadete tavad on kohati olemas, kuid harud elavad ikka liiga kaua, jõustamine on osaline, saladuste skannimine lünklik ja hoidla struktuur on päritud, mitte valitud.
- **Tase 3, standardimine:** tavad on dokumenteeritud ja jõustatud kogu organisatsioonis: tüvepõhine arendus lühikeste harudega, kaitstud ja alati väljalaskevalmis peaharu, jõustatud commit'i tavad, saladuste skannimine nii konksudes kui ka CI-s, vähimate privileegidega ligipääs ning teadlik monohoidla või mitme hoidla valik.
- **Tase 4, juhtimine:** lähtekoodi tavasid mõõdetakse ja juhitakse andmetega. Jälgite harude eluiga, integratsiooni sagedust, peaharu katkemise määra, keskmist aega lekkinud saladuse tuvastamiseks ja väljavahetamiseks ning muudatuste jälgitavust tööüksusteni kokkulepitud lähtetaseme suhtes ning tegutsete, kui numbrid triivivad, mitte ei oota järgmist intsidenti.
- **Tase 5, orkestreerimine:** tavasid täiustatakse pidevalt ja need on lõimitud kogu organisatsioonis. Hargnemine, hoidla struktuur ja tööriistad kohanevad meeskondade ja koodi sidususe muutudes, automatiseerimine jõustab hügieeni otsast lõpuni ning versioonihalduse andmed toidavad tarne, turbe ja riski otsuseid kogu organisatsioonis.

## Arutelumõtted

- Kas teie meeskonna harude eluiga on tõesti lühike ja kui mitte, mis takistab pidevat integratsiooni?
- Kas teie monohoidla või mitme hoidla valik vastab sellele, kui seotud teie kood tegelikult on?
- Kuidas käsitlete täna suuri binaare ja genereeritud artefakte ning mida see teile maksab?
- Mis juhtuks, kui elav mandaat commit'itaks praegu, ja kui kiiresti te selle tuvastaksite ja välja vahetaksite?
- Kui palju commit'i teadete ja jälgitavuse distsipliini tasub teie kontekstis jõustada?
- Kuidas muudavad funktsioonilipud teie hargnemisstrateegiat ja milliseid uusi riske need toovad?

## Põhijäreldused

- Integreerige sageli lühiealiste harudega; pikk lahknemine põhjustab valu, mida see näib vältivat.
- Hoidke peaharu väljalaskevalmina ja nõutud kontrollidega kaitstud.
- Ärge kunagi laske saladustel ajalukku sattuda; skannige automaatselt ja vahetage kohe välja, kui satuvad.
- Valige monohoidla või mitu hoidlat päris sidususe ja koordineerimisvajaduste järgi.
- Käsitlege commit'ide ajalugu dokumentatsioonina sisukate, kokkuleppeliste ja aatomsete commit'idega.

## Viited ja lisalugemine

- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate: The Science of Lean Software and DevOps*
- Jez Humble ja David Farley, *Continuous Delivery*
- Scott Chacon ja Ben Straub, *Pro Git*
- Paul Hammanti jt kirjutised tüvepõhisest arendusest
- Conventional Commits spetsifikatsioon (viitestandardina)
- Martin Fowleri artiklid hargnemismustritest ja pidevast integratsioonist
