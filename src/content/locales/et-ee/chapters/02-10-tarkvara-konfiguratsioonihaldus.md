# 2.10 Tarkvara konfiguratsioonihaldus

## Ülevaade ja motivatsioon

[Tarkvara konfiguratsioonihaldus](https://en.wikipedia.org/wiki/Software_configuration_management) (SCM) on distsipliin, mis tuvastab tarkvarasüsteemi komponendid, juhib nende muutumist, salvestab iga muudatuse seisu ja kontrollib, et ehitatu ja tarnitu vastab kavandatule. See vastab küsimusele, mis kõlab lihtsalt, kuid muutub mahus raskeks: mis täpselt on selles väljalaskes, kuidas see sinna sai ja kes selle heaks kiitis? [SWEBOK](https://en.wikipedia.org/wiki/Software_Engineering_Body_of_Knowledge) käsitleb SCM-i alusena teadmusvaldkonnana selgel põhjusel: iga muu inseneritegevus vajab stabiilset teadaolevat konfiguratsiooni, mille vastu töötada.

Suures meeskonnas on SCM sidekude, mis hoiab tuhandeid liikuvaid osi sidusana. Lähtekood, teegid, konteineripildid, taristu määratlused, konfiguratsiooniandmed, dokumentatsioon ja testiartefaktid muutuvad kõik oma rütmis ning tarnitud süsteem on neist kõigist konkreetsete versioonide üks konkreetne kombinatsioon. Ilma teadliku konfiguratsioonihalduseta on see kombinatsioon teadmata ja seda ei saa taasesitada. Te ei saa varasemat väljalaset uuesti luua, defekti selle põhjustanud muudatuseni jälitada ega kindlalt öelda, mis tootmises töötab.

Suurettevõtete ja riigiasutuste keskkonnad tõstavad panuseid. Reguleeritud ja avaliku sektori programmid peavad näitama, et muudatused olid volitatud, üle vaadatud ja salvestatud; et tarnitud ehitus on jälitatav heakskiidetud nõueteni ja lähtekoodini; ja et miski ei sisenenud süsteemi ohjamata. Siin on SCM sama palju tõendite süsteem kui inseneeria oma. [Versioonihaldus](https://en.wikipedia.org/wiki/Version_control) (peatükk 2.6) haldab lähtekoodi ajalugu; SCM juhib kogu konfiguratsiooni ja selle muutumise ohjatud protsessi. See on tihedalt seotud [taristu kui koodiga](https://en.wikipedia.org/wiki/Infrastructure_as_code) (peatükk 8.2), tarnetorustikega (peatükk 8.1) ning auditi ja kindlusega (peatükk 10.2).

## Põhiprintsiibid

- Kõik, mis määrab süsteemi käitumise, on ohjatud [konfiguratsiooniüksus](https://en.wikipedia.org/wiki/Configuration_item), mitte ainult lähtekood.
- [Lähtetase (baseline)](https://en.wikipedia.org/wiki/Baseline_(configuration_management)) on teadaolev kokkulepitud võrdluspunkt; muudatusi tehakse lähtetasemete suhtes teadlikult, mitte juhuslikult.
- Muutust ohjatakse ja salvestatakse, mitte ei takistata; eesmärk on volitatud jälitatav muutus.
- Seisundi arvestus tähendab, et saate alati vastata, mis konfiguratsioonis on ja milline on selle muudatuste ajalugu.
- Auditid kontrollivad, et ehitatud ja tarnitud süsteem vastab salvestatud konfiguratsioonile ja heakskiidetud nõuetele.
- Taasesitatavus on vaidlustamatu: iga avaldatud versiooni peab saama ohjatud sisenditest uuesti ehitada.
- Automatiseerige tuvastamine, salvestamine ja kontrollimine; käsitsi raamatupidamine ei skaleeru ega ela auditit üle.

## Soovitused

### Määratlege SCM protsess ja määrake omand

Kirjutage SCM plaan, mis ütleb, mis on konfiguratsiooni ohjamise all, kuidas üksusi tuvastatakse, kuidas muudatusi kavandatakse ja heaks kiidetakse ning kuidas seisundit salvestatakse ja auditeeritakse. Määrake selge omand, näiteks konfiguratsioonihaldur või vastutav meeskond, et SCM poleks kõigi töö ja seetõttu mitte kellegi oma. Skaleerige protsess riski järgi: väike sisemine tööriist vajab kerget ohjamist, ohutuskriitiline või reguleeritud süsteem aga ametlikke nõukogusid ja kirjeid. Ankurdage plaan tunnustatud standardisse nagu IEEE 828, et audiitorid ja partnerid saaksid seda järgida.

### Tuvastage konfiguratsiooniüksused ja kehtestage lähtetasemed

Loetlege süsteemi käitumist määravad konfiguratsiooniüksused: lähtekood, sõltuvused, ehitusskriptid, konteineripildid, taristu määratlused, konfiguratsiooniandmed, skeemid ja võtmedokumendid. Andke igaühele stabiilne identifikaator ja versioneerimisskeem. Seadke lähtetasemed sisukates punktides (avaldatud versioon, heakskiidetud nõuete komplekt, sertifitseeritud ehitus), et teil oleks kokkulepitud võrdluspunkt, mille suhtes muuta ja mille juurde naasta. Lähtetase on muutumatu: kui olete selle kuulutanud, ei redigeeri te seda. Te ainult asendate selle uue lähtetasemega, mis on loodud muudatusprotsessi kaudu.

### Ohjake muutust määratletud protsessi ja kohaste nõukogude kaudu

Suunake ohjatud üksuste muudatused mööda määratletud teed: ettepanek, mõju hindamine, heakskiit, teostus ja kontrollimine. Kõrgema riskiga üksuste puhul kasutage [muudatuste ohjamise nõukogu](https://en.wikipedia.org/wiki/Change_control_board) (CCB), mis kaalub kulu, riski ja ajakava enne muudatuse volitamist. Mõõtke nõukogu õigeks: kerge automaatne värav rutiinseteks koodimuudatusteks ja ametlik ristfunktsionaalne CCB muudatusteks, mis puudutavad lähtetasemeid, liideseid või reguleeritud käitumist. Salvestage iga otsus ja selle põhjendus ning siduge olulised konfiguratsiooniotsused otsuste kirjetega (peatükk 1.6), et põhjendus säiliks.

### Hoidke konfiguratsiooni seisundi arvestust

Pidage täpset päritavat kirjet iga konfiguratsiooniüksuse kohta: selle praegune versioon, millisesse lähtetasemesse see kuulub ja millised muudatustaotlused sellele on rakendatud. See seisundi arvestus laseb teil igal hetkel vastata, mida väljalase sisaldab ja kuidas see sinna sai. Genereerige kirje automaatselt oma kirjetööriistadest (versioonihaldus, torustik, artefaktihoidla), mitte ärge hoidke paralleelset arvutustabelit, mis triivib reaalsusest. See kirje on jälgitavuse selgroog nõudest muudatuse, ehituse ja juurutuseni.

### Viige läbi konfiguratsiooniauditeid

Kontrollige regulaarse ajakava järgi kaht asja. Funktsionaalne konfiguratsiooniaudit kinnitab, et konfiguratsioon toimib nõuetes ettenähtud viisil. Füüsiline konfiguratsiooniaudit kinnitab, et tarnitud artefaktid vastavad salvestatud konfiguratsioonile: et ehitus tuli salvestatud lähtekoodist ja sõltuvustest ega sisalda midagi seletamatut. Automatiseerige sellest nii palju kui saate: [taasesitatavad ehitused](https://en.wikipedia.org/wiki/Reproducible_builds), artefaktide kontrollsummad, tarkvara komponentide nimekirjad (SBOM) ja päritolutõendid muudavad auditeerimise käsitsi ülevaatusest pidevaks kontrolliks.

### Juhtige väljalaskeid ja tarnet ohjatud sündmustena

Käsitlege väljalaset konkreetse tuvastatud lähtetasemena, mis tarnitakse korratava protsessi kaudu. Versioneerige väljalasked selgelt, koostage manifest või komponentide nimekiri, mis kirjeldab täpselt, mis on kaasas, ja salvestage seos väljalaskest lähtekoodi redaktsiooni ja juurutatud artefaktini. Allkirjastage avaldatud artefaktid ja arvutage neile kontrollsummad, et igaüks allavoolu saaks nende terviklikkust kontrollida. Siduge väljalaske haldamine tarnetorustikuga (peatükk 8.1), nii et edutamine keskkondade vahel oleks samuti ohjatud, salvestatud ja tagasipööratav.

### Valige ja lõimige SCM tööriistad

Toetuge tööriistadele, mis automatiseerivad tuvastamist, ohjamist, arvestust ja auditit, mitte ärge lootke ainult distsipliinile: versioonihaldus lähtekoodile, artefaktide ja piltide registrid binaaridele, muutumatu torustik ehitustele, taristu kui kood keskkondadele ning sõltuvuste ja SBOM tööriistad päritolule. Ühendage need, nii et üks muudatus voolaks jälitatavalt commit'ist juurutatud väljalaskeni. Te püüate saavutada tööriistaketti, kus konfiguratsiooni kirje on töö tegemise kõrvalsaadus, mitte eraldi kantseleilik kohustus.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused |
|---|---|---|
| Ametlikud muudatuste ohjamise nõukogud | Tugev volitus ja auditirada; riski kaalutakse enne muudatust | Aeglasem läbilase; üldkulu, kui rakendada rutiinsetele muudatustele |
| Kerged automaatsed väravad | Kiire voog; väike üldkulu; skaleerub paljudele muudatustele | Nõrgem kõrge riskiga lähtetasemetele; vähem kaalutlemist |
| Ranged muutumatud lähtetasemed | Taasesitatavad auditeeritavad võrdluspunktid | Nõuab distsipliini ja tööriistu; liiga kasutades hõõrdumine |
| Automaatne seisundi arvestus | Täpne alati ajakohane kirje; auditivalmis | Algne investeering tööriistadesse ja lõimimisse |
| Käsitsi konfiguratsioonikirjed | Lihtne alustada; tööriistu pole vaja | Triivib reaalsusest; kukub läbi mahus ja auditi all |

Keskne kompromiss on kontroll voo vastu. Raske muudatuste ohjamine annab tugeva kindluse, kuid aeglustab tarnet. Kerge ohjamine voolab kiiresti, kuid nõrgestab jälgitavust. Vastus pole valida üks globaalselt; vastus on astmestada ohjamine riski järgi: automatiseerida rutiinsed muudatused kiirete väravate kaudu ja reserveerida ametlikud nõukogud ja muutumatud lähtetasemed üksustele, kus volitus ja auditeeritavus tõesti loevad. Teine kompromiss on algne tööriistainvesteering püsiva kantseleiliku kulu ja auditiriski vastu. Automaatne arvestus maksab rohkem üles seada ja palju vähem koos elada.

## Küsimused meeskonnaga arutamiseks

1. **Mis täpselt kuulub meie konfiguratsiooniüksuste nimekirja ja kes otsustab, kui ilmub midagi uut?** SCM toimib ainult siis, kui ohjatud üksuste nimekiri vastab sellele, mis käitumist tegelikult määrab, ning suures süsteemis on see kogum suurem, kui enamik meeskondi arvab: lähtekood, sõltuvused, ehitusskriptid, konteineripildid, taristu määratlused, skeemid, funktsioonilipud ja konfiguratsiooniandmed, mis vaikselt muudavad tarkvara tegevust. Kui keegi nimekirja ei oma, see vananeb ning üksus, mis teid tootmises maha võttis, osutub ainsaks, mida keegi ei mõelnud ohjata. Tooge koosolekule praegune inventuur ja otsige sellest puuduvaid käitumist määravaid üksusi. Määrake vastutav omanik (konfiguratsioonihaldur või nimeline meeskond), nii et uue üksuse lisamine on teadlik otsus, mitte juhus, sest SCM, mis on kõigi töö, pole kellegi oma.

2. **Kas suudame tõestada, et juurutatud artefakt tuli sellest lähtekoodist ja torustikust, millest arvame, ja kas see tõend elaks üle võltsimise?** Taasesitatavus ja jälgitavus on SCM kogu mõte ning küsimuse teravam versioon on, kas suudate siduda töötava binaari konkreetse commit'i ja ehituskäiguga tõenditega, mitte kinnitusega. Reguleeritud või väärtuslikus süsteemis on see ka teie tarneahela kaitse: allkirjastatud päritolutõendid, artefaktide kontrollsummad ja tarkvara komponentide nimekiri muudavad „oleme üsna kindlad“ millekski, mida audiitor või intsidendile reageerija saab kontrollida. Tooge viimane väljalase ja proovige seda juurutatud artefaktist tagasi käia heakskiidetud muudatuseni. Kui mõni hüpe on käsitsi väide, mitte salvestatud kontrollitav seos, on see koht, kus ründaja või aus eksimus saab midagi märkamatult sisse libistada, ning selle sulgemine tähendab allkirjastamise ja päritolu sidumist torustikuga, nii et kirje on tarne kõrvalsaadus.

3. **Kas keegi saab täna väljalaset kohapeal redigeerida ja mida see teeks meie võimega seda usaldada?** Lähtetase on kasulik ainult siis, kui see on muutumatu: hetkel, mil „väljalaset“ saab tagantjärele redigeerida, ei saa te seda enam taasesitada ega võrdluspunktina usaldada ning iga allavoolu audit muutub arheoloogiaks. Klassikaline rike on otse tootmises redigeeritud konfiguratsioon või vaikselt nihutatud silt, mis on just see otsetee, mis tundub kahjutu ja muudab väljalaske hiljem võimatuks taastada. Tooge koosolekule aus vastus: kellel on ligipääs juurutatud lähtetaseme muutmiseks muudatusprotsessist mööda ja kas see on juhtunud? Lahendus on teha lähtetasemed tõeliselt muutumatuks ning suunata iga muudatus läbi ettepaneku, mõju hindamise, heakskiidu ja kontrollimise, astmestades rangust nii, et rutiinsed muudatused voolavad kiiretest automaatväravatest, lähtetaseme ja reguleeritud muudatused aga lähevad nõukokku.

4. **Kas meie konfiguratsiooni seisundi arvestus genereeritakse automaatselt kirjetööriistadest või hooldatakse käsitsi ja kui kaugele on see tegelikult juurutatust triivinud?** Seisundi arvestus on kirje, mis laseb igal hetkel vastata, mida väljalase sisaldab ja kuidas see sinna sai, ning suures süsteemis on see kirje usaldusväärne ainult siis, kui see tekib tööst, mitte ei trükita paralleelsesse arvutustabelisse. Vastassuunaline tõmme on, et käsitsi peetav register tundub odav ja paindlik alustada, samas kui selle automatiseerimine tähendab versioonihalduse, torustiku ja artefaktihoidla lõimimist, nii et kirjest saab tarne kõrvalsaadus. Tooge register, millele täna toetute, valige juhuslikult kolm hiljutist väljalaset ja kontrollige, kas salvestatud versioonid, lähtetasemed ja rakendatud muudatustaotlused vastavad sellele, mida tööriistad ütlevad tarnituks. Suurettevõtte või riikliku programmi jaoks pole reaalsusest lahknev seisundikirje korrastamise probleem, vaid ootel auditileid, sest audiitor, kes leiab ühe lünga, lakkab usaldamast kogu arvestust ja palub selle käsitsi taastada.

5. **Kas meie muudatuste ohjamine on riski järgi astmestatud või valitseb sama tseremoonia tase iga muudatust sõltumata sellest, mida see puudutab?** Kontroll ja voog tõmbavad vastassuunas: ametlik muudatuste ohjamise nõukogu kaalub kulu, riski ja ajakava enne volitamist, kuid selle tseremoonia rakendamine rutiinsele koodinokitsemisele lisab ainult viivitust, samas kui ühise lähtetaseme või reguleeritud maksevoo lükkamine läbi kiire automaatvärava eemaldab kaalutlemise just seal, kus seda vaja on. Rikkerežiimid on sümmeetrilised: ühtlane raskus, millest inimesed õpivad mööda minema, või ühtlane lõtvus, mis laseb kõrge riskiga muudatuse uurimata läbi. Tooge näidis eelmise kvartali muudatustest, sorteeritud selle järgi, mida igaüks puudutas, ja kontrollige, kas saadud rangus vastas tegelikult riskile. Reguleeritud või avaliku sektori keskkonnas nimetage, millised üksuste klassid peavad jõudma ristfunktsionaalsesse nõukokku ja millised võivad voolata automaatväravate kaudu, ning salvestage see astmestus selgelt, sest „me kasutame otsustusvõimet“ pole kontroll, mida audiitor või järelevalveorgan saab kontrollida.

6. **Millal viisime viimati läbi funktsionaalse ja füüsilise konfiguratsiooniauditi ning kui palju tõenditest oleks elav kirje, mitte rekonstruktsioon?** Funktsionaalne konfiguratsiooniaudit kinnitab, et süsteem toimib nõuetes ettenähtud viisil, ja füüsiline konfiguratsiooniaudit kinnitab, et tarnitud artefaktid vastavad salvestatud konfiguratsioonile ega sisalda midagi seletamatut; jätke need vahele ja usaldate, et lähtetasemed ja seisundi arvestus on ausad, kunagi kontrollimata. Pinge on kulu: käsitsi auditid on aeglased ja valusad, mis on just põhjus, miks meeskonnad neid edasi lükkavad, ning väljapääs on automatiseerida kontrollid taasesitatavate ehituste, artefaktide kontrollsummade, komponentide nimekirjade ja päritolutõenditega, et kontrollimine muutuks pidevaks. Tooge viimane väljalase ja proovige kohapeal koostada jälg nõudest muudatuse, ehituse ja juurutuseni ning tõend artefaktist lähtekoodini. Suurettevõtete ja riiklike programmide puhul nõuavad sertifitseerimine ja järelevalve just seda tõendite rada, seega on aus küsimus, kas homsele auditile vastataks juba olemasolevate kirjete või arheoloogiaharjutuse põhjal, mida te ei saa endale lubada.

## Sektori vaade

**Idufirma.** Hoidke SCM kerge, kuid päris. Pange lähtekood, taristu määratlused ja konfiguratsiooniandmed versioonihaldusse ning tehke igast väljalaskest ühe torustiku toodetud märgistatud ehitus, mitte käsitsi kokku pandud artefakt. Jätke muudatuste ohjamise nõukogud ja ametlikud lähtetasemed vahele, mis on teie suuruses liiast, kuid ärge kunagi laske kellelgi redigeerida konfiguratsiooni otse tootmises, sest just see üks otsetee muudab väljalaske võimatuks taasesitada, kui klient järgmisel teisipäeval vea leiab.

**Väikeettevõte.** Kui pole konfiguratsioonihaldurit ja eelarve on kitsas, toetuge tööriistadele, mis annavad SCM peaaegu tasuta: majutatud versioonihalduse platvorm, selle sisseehitatud torustik ja artefaktihoidla, nii et konfiguratsiooni kirje on kõrvalsaadus, mitte töö, mida peate mehitama. Ostke see võimekus juba makstud tööriistadesse sisseehitatuna, mitte ärge ehitage kohandatud protsessi. Kulutage napp tähelepanu kahele kõige olulisemale harjumusele, taasesitatavatele märgistatud väljalasetele ja käitumist muutva konfiguratsiooni hoidmisele eemal käsitsi tootmisredigeerimisest.

**Suurettevõte.** Probleem on järjepidevus paljude meeskondade vahel: ühine SCM plaan, ühine konfiguratsiooniüksuste taksonoomia, astmestatud muudatuste ohjamine ning versioonihaldusest, artefaktihoidlast ja torustikust automaatselt genereeritud seisundi arvestus. Reserveerige ametlikud muudatuste ohjamise nõukogud ja muutumatud lähtetasemed ühisplatvormi ja reguleeritud voogudele, laske rutiinsetel muudatustel voolata automaatväravate kaudu ning standardige allkirjastatud päritolu ja SBOM-id, nii et iga meeskonna väljalase on jälitatav ja iga audiitor saab pärida elavat kirjet, mitte tellida rekonstruktsiooni.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad protsessi. Järgige ametlikku SCM plaani, mis on joondatud tunnustatud standardiga nagu IEEE 828, seadke lähtetasemed lepingulistes vahe-eesmärkides ja suunake iga ohjatud lähtetaseme muudatus läbi nõukogu, mis salvestab mõju, otsuse ja põhjenduse. Nõudke, et tarnitud artefaktid oleksid ohjatud sisenditest taasesitatavad, kontrollsummadega varustatud ja otsast otsani jälitatavad heakskiidetud nõudest tarnitud ehituseni, sest just seda dokumenteeritud tõendite rada nõuavad sertifitseerimine, audit ja avalik järelevalve.

## Näited

**Idufirma.** Kuue inimesega idufirma hoiab SCM kerge, kuid päris: lähtekood, taristu määratlused ja konfiguratsiooniandmed elavad kõik versioonihalduses ning iga väljalase on sama torustiku toodetud märgistatud versioonitud ehitus, mitte käsitsi kokku pandud. Kui klient teatab veast, mis ilmnes eelmisel teisipäeval, jälitavad nad juurutatud artefakti minutitega täpse commit'ini, selle asemel et oletada. Muudatuste ohjamise nõukogud ja ametlikud lähtetasemed jäetakse vahele, sest need oleksid selles suuruses liiast, kuid kellelgi ei lubata redigeerida konfiguratsiooni otse tootmises, sest just see üks otsetee muudab väljalaske hiljem võimatuks taasesitada.

**Suurettevõte.** Suur finantsteenuste firma paneb kõik juurutatavad artefaktid, taristu määratlused ja konfiguratsiooniandmed konfiguratsiooni ohjamise alla. Iga väljalase on muutumatu versioonitud lähtetase genereeritud tarkvara komponentide nimekirjaga ning iga juurutatud artefakt kannab allkirjastatud päritolutõendit, mis seob selle konkreetse lähtekoodi redaktsiooni ja torustikukäiguga. Rutiinsed rakenduse muudatused voolavad torustiku automaatväravate kaudu, ühisplatvormi lähtetasemete või reguleeritud maksevoogude muudatused aga lähevad muudatuste ohjamise nõukokku. Seisundi arvestus genereeritakse automaatselt versioonihaldusest, artefaktihoidlast ja torustikust, nii et audiitorid pärivad elavat kirjet, mitte ei palu rekonstruktsiooni.

**Riigisektor.** Kaitseprogramm järgib IEEE 828-ga joondatud ametlikku SCM plaani. Konfiguratsiooniüksused loetletakse ja neile seatakse lähtetasemed lepingulistes vahe-eesmärkides ning muudatuste ohjamise nõukogu volitab iga ohjatud lähtetaseme muudatuse, salvestades mõju, otsuse ja põhjenduse. Funktsionaalsed konfiguratsiooniauditid kinnitavad, et tarnitud süsteem vastab ettenähtud nõuetele, ja füüsilised konfiguratsiooniauditid, et tarnitud artefaktid vastavad täpselt salvestatud konfiguratsioonile. Väljalasked on ohjatud sisenditest taasesitatavad, kontrollsummadega ja otsast otsani jälitatavad heakskiidetud nõudest muudatustaotluse kaudu tarnitud ehituseni, mis on just see tõendite rada, mida sertifitseerimine ja järelevalve nõuavad.

## Ärikaalutlused: motivatsioon, ROI ja TCO

SCM on olemas riski ja kulu ohjamiseks süsteemi eluea jooksul. Tasuvus tuleb taasesitatavusest ja jälgitavusest: saate uuesti luua iga väljalaske, jälitada defekte neid põhjustanud muudatusteni ja vastata auditiküsimustele kirjete, mitte arheoloogia põhjal. See kahandab intsidentide diagnoosimise aega, vähendab auditite kulu ja kestust ning hoiab ära kalli rikete klassi, kus keegi ei oska öelda, mis töötab või kuidas seda uuesti ehitada.

Omamise kogukulu eelistab automatiseerimist. Käsitsi konfiguratsioonikirjed on odavad alustada ja püsivalt kallid hooldada ning kukuvad läbi just siis, kui neid kõige rohkem vajate, intsidendi või auditi ajal, sest on reaalsusest triivinud. Automaatne tuvastamine, arvestus ja audit maksavad algul rohkem, kuid muudavad konfiguratsiooni kirje tarnetorustiku peaaegu tasuta kõrvalsaaduseks. Juhtkonnale põhjendamiseks raamistage SCM kontrollina, mis teeb väljalasked taasesitatavaks ja muudatused auditeeritavaks, ning kaaluge seda taasesitamatute väljalasete, venivate auditite ja ohjamata muutuse vastavusriski kulu vastu.

## Antimustrid ja lõksud

- **Konfiguratsioon hõimuteadmisena:** väljalaske tõeline sisu elab ainult inseneri peas, mitte üheski kirjes.
- **Muudetavad lähtetasemed:** „väljalaset“ redigeeritakse kohapeal, nii et seda ei saa enam taasesitada ega võrdluspunktina usaldada.
- **Ohjamata konfiguratsiooniandmed:** kood on versioonihalduses, kuid selle käitumist muutvat konfiguratsiooni redigeeritakse juhuslikult tootmises.
- **Muudatuste ohjamise teater:** nõukogu, mis löö kõigele templi, lisades viivitust ilma päris uurimiseta.
- **Käsitsi seisundi arvestus:** versioonide arvutustabel, mis lahkneb vaikselt tegelikult juurutatust.
- **Taasesitamatud ehitused:** väljalasked, mida ei saa ohjatud sisenditest uuesti ehitada, nii et auditid ja ümberehitused muutuvad oletamiseks.
- **Jälitamatud väljalasked:** puudub seos juurutatud artefaktist tagasi lähtekoodi redaktsiooni, muudatustaotluse ja heakskiiduni.

## Küpsusmudel

- **Tase 1 (algatamine):** SCM on juhuslik ja reaktiivne. Ohjatakse ainult lähtekoodi; väljalasked pannakse kokku käsitsi; lähtetasemeid, usaldusväärset kirjet juurutatu kohta ega viisi varasema ehituse taasesitamiseks pole.
- **Tase 2 (arendamine):** põhitavad on olemas, kuid erinevad meeskonniti. Mõned süsteemid määratlevad konfiguratsiooniüksused ja muudatusprotsessi ning versioneerivad väljalasked, lähtetasemeid on siin-seal, kuid kirjed on osalt käsitsi ja ohjamise rangus on organisatsioonis ebajärjekindel.
- **Tase 3 (standardimine):** tavad on dokumenteeritud ja jõustatud kogu organisatsioonis. Kehtestatud ja suuresti automatiseeritud on ühine konfiguratsiooniüksuste taksonoomia, muutumatud lähtetasemed, astmestatud muudatuste ohjamine ja seisundi arvestus; väljalasked on taasesitatavad ja jälitatavad ning auditeid toetavad tööriistad, mitte mälu.
- **Tase 4 (juhtimine):** SCM-i mõõdetakse ja juhitakse andmetega. Taasesitatavuse määra, jälgitavuse katvust nõudest juurutatud artefaktini, muudatuse läbimisaega iga ohjamisastme kaudu, konfiguratsiooni triivi intsidente ja auditileide jälgitakse lähtetasemete ja sihtide suhtes. Kõrvalekalded käivitavad korrigeerimise ja iga jah-või-ei otsus toetub sellele tõendile, mitte kinnitusele.
- **Tase 5 (orkestreerimine):** SCM-i täiustatakse pidevalt ja see on lõimitud kogu organisatsioonis. Täielikult automatiseeritud ja pidevalt kontrollitud taasesitatavate ehituste, SBOM-ide, päritolutõendite ja elava seisundi arvestusega protsess on põimitud tarnesse, turbesse ja auditisse ning kohaneb riski ja tarne tulemuste nihkudes, lõpetades ja piiritledes kontrolle tõendite põhjal.

## Arutelumõtted

- Kas saate täna oma viimast väljalaset täpselt ohjatud sisenditest taasesitada ja kui kaua see võtaks?
- Millised konfiguratsiooniüksused määravad käitumist, kuid pole tegelikult ohjamise all, eriti konfiguratsiooniandmed ja taristu?
- Kas teie muudatuste ohjamine on riski järgi astmestatud või lisab see kõikjal ühtlast üldkulu või ühtlast lõtvust?
- Kus elab teie konfiguratsiooni kirje ja kui kaugele on see tegelikult juurutatust triivinud?
- Millised tõendid saaksite homme auditil esitada ja kui palju neist oleks rekonstruktsioon, mitte kirje?
- Kuidas muudavad taasesitatavad ehitused, SBOM-id ja päritolu seda, mida auditid saavad automaatselt kontrollida?

## Põhijäreldused

- SCM juhib kogu konfiguratsiooni (kood, sõltuvused, taristu ja konfiguratsiooniandmed), mitte ainult lähtekoodi.
- Lähtetasemed on muutumatud võrdluspunktid; muutus volitatakse ja salvestatakse nende suhtes, mitte ei takistata.
- Seisundi arvestus peab laskma igal hetkel vastata, mida väljalase sisaldab ja kuidas see sinna sai.
- Auditid kontrollivad, et ehitatu ja tarnitu vastab salvestatud konfiguratsioonile ja heakskiidetud nõuetele.
- Astmestage ohjamine riski järgi ning automatiseerige tuvastamine, arvestus ja audit, et kirje oleks tarne kõrvalsaadus.

## Viited ja lisalugemine

- IEEE Computer Society, *SWEBOK Guide (Guide to the Software Engineering Body of Knowledge)*, tarkvara konfiguratsioonihalduse teadmusvaldkond
- IEEE Std 828, *Standard for Configuration Management in Systems and Software Engineering*
- ISO/IEC/IEEE 12207, *Systems and software engineering: Software life cycle processes* (konfiguratsioonihalduse protsess)
- Jez Humble ja David Farley, *Continuous Delivery*
- Bob Aiello ja Leslie Sachs, *Configuration Management Best Practices: Practical Methods that Work in the Real World*
- NIST juhised tarkvara tarneahela turbe, tarkvara komponentide nimekirjade (SBOM) ja artefaktide päritolu kohta
- CNCF ja avatud standardid ehituse päritolu ja tõendite kohta (viiteraamistikena)
