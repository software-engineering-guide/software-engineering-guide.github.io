# 2.11 Tarkvara kvaliteet

## Ülevaade ja motivatsioon

[Tarkvara kvaliteet](https://en.wikipedia.org/wiki/Software_quality) on see, kui hästi süsteem rahuldab väljendatud vajadusi ja mõistlikke ootusi. See tähendab enamat kui toimimist: see tähendab, kas süsteem on töökindel, turvaline, hooldatav, kasutatav, jõudluslik ja aja jooksul eesmärgile sobiv. Kvaliteet on laiem kui testimine. Testimine (peatükk 2.4) on üks defekte paljastav tegevus. Kvaliteet on kogu distsipliin õige asja hästi ehitamisest ja tõendiga teadmisest, et olete seda teinud. Süsteem võib läbida iga testi ja olla siiski madala kvaliteediga, kui see on hooldamatu, ligipääsmatu või sobib halvasti sellega, mida kasutajad tegelikult vajavad.

Suures meeskonnas ei saa kvaliteet elada ühe inimese peas ega ühe meeskonna harjumustes. Sajad insenerid, mitu toodet ja pikaealised süsteemid vajavad ühist kvaliteedi määratlust, selgeid protsesse selle tagamiseks ja mõõtmisi, mis ütlevad, kas see paraneb või halveneb. Ilma selleta saab „kvaliteedist“ ähmane püüdlus, mis kaotab iga vaidluse tähtajaga, ja defekte kuhjub, kuni muutmine muutub aeglaseks ja riskantseks.

Suurettevõtete ja riigiasutuste keskkonnas ronivad panused kõrgemale. Reguleeritud, ohutuskriitilised ja kodanikule suunatud süsteemid peavad kvaliteeti demonstreerima, mitte lihtsalt kinnitama: dokumenteeritud protsessid, jälitatavad tõendid ja sõltumatu verifitseerimine on sageli kohustuslikud. Kehv kvaliteet kannab otsest rahalist, õiguslikku ja mainekulu ning mõnes valdkonnas seab inimesed ohtu. Teadlik kvaliteedidistsipliin, mis on ehitatud mudelitest, protsessidest, mõõtmisest ja kultuurist, on see, mis muudab kvaliteedi õnnetusest juhitud tulemuseks.

## Põhiprintsiibid

- Kvaliteet on eesmärgile sobivus pluss nõuetele vastavus; määratlege mõlemad selgelt.
- Kvaliteet ehitatakse sisse, mitte ei testita sisse; verifitseerimine leiab defekte, ennetamine väldib neid.
- Eristage [kvaliteedi tagamist](https://en.wikipedia.org/wiki/Quality_assurance) (kas protsessid on mõistlikud?) [kvaliteedi kontrollist](https://en.wikipedia.org/wiki/Quality_control) (kas see toode on hea?).
- Verifitseerimine küsib „kas ehitasime õigesti?“; valideerimine küsib „kas ehitasime õige asja?“
- Mõõtke kvaliteeti väikese sisukate mõõdikute komplektiga; käsitlege mõõdikuid signaalidena, mitte sihtidena.
- Defekti kulu tõuseb, mida hiljem see leitakse, seega nihutage kvaliteeditegevused varasemaks.
- Kvaliteet on kogu organisatsiooni ja selle kultuuri omadus, mitte värav lõpus.

## Soovitused

### Võtke kasutusele ühine kvaliteedimudel nagu ISO/IEC 25010

Andke organisatsioonile kvaliteedi ühine sõnavara, võttes kasutusele tunnustatud tootekvaliteedi mudeli. [ISO/IEC 25010](https://en.wikipedia.org/wiki/ISO/IEC_25010) määratleb omadused, sealhulgas funktsionaalne sobivus, jõudluse tõhusus, ühilduvus, kasutatavus, töökindlus, turve, hooldatavus ja porditavus. Kasutage seda kvaliteedi konkreetseks tegemiseks: otsustage iga süsteemi kohta, millised omadused loevad kõige rohkem ja mida „piisavalt hea“ iga puhul tähendab. Need tootekvaliteedi omadused on samad **kvaliteediatribuudid**, mis juhivad arhitektuuri (peatükk 3.1). Kvaliteet ja arhitektuur on ühe mure kaks vaadet, seega laske neil jagada üht prioriteetide nimekirja, mitte kaht konkureerivat.

### Eraldage kvaliteedi tagamine kvaliteedi kontrollist

Käsitlege kvaliteedi tagamist (QA) ja kvaliteedi kontrolli (QC) eraldi, kuid üksteist täiendavate tegevustena. QA on protsessile suunatud ja ennetav: see parandab töö tegemise viisi standardite, ülevaatuste, „valmis“ määratluste ja koolituse kaudu, nii et defektid ilmuvad üldse harvemini. QC on tootele suunatud ja tuvastav: see kontrollib tegelikke töö tulemusi, näiteks testimise, [koodiülevaatuse](https://en.wikipedia.org/wiki/Code_review) ja auditite kaudu, et tabada sisse pääsenud defekte. Küps organisatsioon investeerib mõlemasse, kuid kaldub QA poole, sest defektide ennetamine on odavam kui nende leidmine ja parandamine.

### Käitage selgeid tarkvara kvaliteedijuhtimise protsesse

Tehke kvaliteedist juhitud protsess, mitte vaikne lootus. Olulise töö jaoks kirjutage kvaliteediplaan, mis märgib sihtkvaliteediomadused, tagamise ja kontrolli tegevused, vastuvõtukriteeriumid ja vastutaja. Põimige see juba olemasolevatesse tavadesse: koodiülevaatus (peatükk 2.5) nii kontrollina kui ka teadmiste jagamise viisina, testimisstrateegia (peatükk 2.4) automaatse turvavõrguna ja [staatiline analüüs](https://en.wikipedia.org/wiki/Static_program_analysis) pideva ülevaatusena. Vaadake kvaliteediandmeid korrapäraselt üle ja tegutsege suundumuste, mitte ainult intsidentidele reageerimise põhjal.

### Praktiseerige verifitseerimist ja valideerimist eraldi distsipliinidena

Verifitseerimine kinnitab, et töö tulemused vastavad spetsifikatsioonile, nii et iga etapi õiged sisendid annavad õiged väljundid ülevaatuste, staatilise analüüsi ja nõuete vastu testimise kaudu. Valideerimine kinnitab, et valmis süsteem tõesti rahuldab kasutaja vajadusi ja kavandatud kasutust, kasutajatestide, vastuvõtutestimise, pilootide ja väljatagasiside kaudu. Vaja on mõlemat. Süsteem võib olla korrektne vigase spetsifikatsiooni suhtes (verifitseeritud, kuid mitte kehtiv) või käsitleda päris vajadust, sisaldades samas defekte (kehtiv, kuid verifitseerimata). Reguleeritud keskkondades võib olla nõutud sõltumatu [verifitseerimine ja valideerimine](https://en.wikipedia.org/wiki/Verification_and_validation) (IV&amp;V) arendajatest eraldi osapoole poolt.

### Mõõtke kvaliteeti sisukate mõõdikutega

Valige väike kogum mõõdikuid, mis peegeldavad kvaliteedi tulemusi ja nende tõukajaid, ning jälgige neid aja jooksul. Kasulikud mõõdud on defektitihedus, defektide läbilipsamise määr (tootmises leitud versus enne väljalaset leitud), keskmine aeg tuvastamiseks ja parandamiseks, muudatuste ebaõnnestumise määr, koodi tervise signaalid nagu keerukus ja kordus ning valideerimise signaalid nagu kasutajate teatatud probleemid ja ligipääsetavuse vastavus. Hoiduge edevus- ja manipuleeritavatest mõõdikutest: mõõdik, millest saab siht, lakkab tegelikkust mõõtmast. Siduge numbrid ülevaatustest ja kasutaja tagasisidest saadud kvalitatiivsete signaalidega.

### Iseloomustage ja juhtige defekte süsteemselt

Käsitlege defekte andmetena, mitte ainult kustutatavate tulekahjudena. Liigitage need raskuse, tüübi ja algpõhjuse järgi. Jälgige neid avastamisest lahendamiseni. Otsige mustreid, et saaksite kordumist ennetada. Kasutage tehnikaid nagu [algpõhjuse analüüs](https://en.wikipedia.org/wiki/Root_cause_analysis) ja defektide kategoriseerimine, et eristada ühekordseid vigu süsteemsetest nõrkustest. Toitke õpitu tagasi QA-sse uuendatud standardite, lisatud testide ja paremate ülevaatuste kaudu, et sama defektiklass ei naaseks. Defekt, mis parandatakse põhjust mõistmata, on defekt, mille olete tagasi kutsunud.

### Juhtige kvaliteedi hinda teadlikult

Mõistke kvaliteedi majandust klassikaliste kategooriate kaudu: ennetuskulud (koolitus, standardid, hea kavand, tööriistad), hindamiskulud (ülevaatused, testimine, auditid) ja rikkekulud (sisemine ümbertegemine enne väljalaset pluss kasutajate leitud välised rikked, mis maksavad palju rohkem). Nihutage investeeringut ennetuse ja varajase hindamise poole, sest iga seal kulutatud euro väldib hiljem palju eurosid rikkekulu. Muutke need kulud nähtavaks, et „meil pole kvaliteedi jaoks aega“ oleks nähtav sellisena, mis see on: valik kulutada selle asemel rohkem rikkele.

### Ehitage kvaliteedikultuur

Tehke kvaliteedist kõigi vastutus, mida omavad tarkvara ehitavad meeskonnad, mitte mida antakse üle allavoolu QA osakonnale, mis seda lõpus kontrollib. Juhid peaksid premeerima kvaliteedi tulemusi, tegema defektidest ja peaaegu juhtunud õnnetustest teatamise turvaliseks ning käsitlema kvaliteediandmeid õppevahendina, mitte kaikana. Süüdistustevaba lähenemine defektidele toob probleemid varakult avalikuks. Süüdistav peidab neid, kuni need on kallid.

## Kompromissid: plussid ja miinused

| Tava / valik | Plussid | Miinused |
|---|---|---|
| Ametlik kvaliteedimudel (ISO 25010) | Ühine sõnavara; selged prioriteedid | Üldkulu, kui rakendada dogmaatiliselt |
| Raske kvaliteedi tagamine (ennetus) | Vähem defekte; väiksem kogukulu | Algne investeering; tasu ilmneb aeglaselt |
| Raske kvaliteedi kontroll (ülevaatus) | Tabab läbi lipsavaid defekte | Kallis; leiab defekte hilja |
| Sõltumatu V&amp;V | Kõrge kindlus; objektiivne | Kulukas; aeglasem; võib tunduda vastanduv |
| Rikkad kvaliteedimõõdikud | Nähtavus; varane hoiatus | Manipuleerimise risk; mõõtmise üldkulu |
| Pühendunud QA meeskond | Fookus ja asjatundlikkus | Võib arendajatelt vastutuse ära võtta |
| Meeskonnaomane kvaliteet | Omanikutunne; kiire tagasiside | Nõuab distsipliini ja oskust kogu ulatuses |

Keskne kompromiss on investeering kindluse vastu, mida kujundab ajastus. Ennetus maksab raha praegu, et vältida suuremaid rikkekulusid hiljem. Seega pole majanduslikult õige kvaliteedi tase maksimaalne; see on punkt, kus lisakindluse piirkulu võrdub välditava rikkekuluga. See punkt on ohutuskriitiliste süsteemide puhul kõrge ja väikese panusega sisemiste tööriistade puhul madalam. Teine korduv pinge on omand. Kesksed QA rühmad ehitavad asjatundlikkust, kuid võivad lasta arendajatel vastutuse ära anda. Meeskonnaomane kvaliteet ehitab omanikutunnet, kuid nõuab oskust ja distsipliini kõikjal.

## Küsimused meeskonnaga arutamiseks

1. **Kui sama klassi defekt ilmub kaks korda, kas teeme algpõhjuse analüüsi või lihtsalt parandame selle uuesti?** Põhjust mõistmata parandatud defekt on defekt, mille olete tagasi kutsunud, ning suures meeskonnas võib sama algpõhjus ilmneda paljudes teenustes enne, kui keegi punktid kokku viib. Defektide käsitlemine andmetena (raskuse, tüübi ja põhjuse järgi liigitatuna ning seejärel mustrite otsimiseks kaevandatuna) eristab pidevalt töökindlamaks muutuvat meeskonda sellisest, mis on hõivatud sama vea uuesti parandamisega. Tooge koosolekule defektijälgija ja otsige korduvaid signatuure: mitmel hiljutisel intsidendil on ühine põhjus, millega te pole süsteemselt tegelenud? Vastus peaks toitma ennetust, nii et korduv põhjus viib uuendatud standardi, uue ühise abifunktsiooni, lisatud testi või parema ülevaatuse kontrollnimekirjani, sest nii peatab parandus ühes kohas kogu klassi tagasituleku.

2. **Kas meie meeskonnas on turvaline defektist või peaaegu juhtunud õnnetusest teatada ja mis juhtub inimesega, kes seda teeb?** Kvaliteet on kultuuri omadus ning süüdistustevaba lähenemine toob probleemid varakult avalikuks, samas kui süüdistav peidab neid, kuni need on kallid, mis reguleeritud või kodanikule suunatud süsteemis võib tähendada avalikku riket või trahvi. See loeb kõige rohkem suures mahus, kus riskile lähim insener on sageli noorem ja vaikimise stiimul tugev. Tooge ausad signaalid: kas peaaegu juhtunud õnnetused logitakse ja arutatakse läbi või kaovad need? Kas intsidendijärgsed ülevaatused nimetavad põhjuseid või inimesi? Tegevus on teha kvaliteediandmed õppevahendiks, mitte kaikaks, premeerida probleemide esiletoojaid ja pidada süüdistustevabu ülevaatusi, sest te ei saa ennetada seda, millest meeskond kardab teatada.

3. **Kas valideerimine saab tegelikult väljalaske peatada ja kellel on see volitus, kui tähtaeg ähvardab?** Verifitseerimine (kas ehitasime õigesti?) ja valideerimine (kas ehitasime õige asja?) on eraldi distsipliinid ning valideerimisel on hambad ainult siis, kui läbikukkunud ligipääsetavuse kontroll, läbikukkunud vastuvõtutest või hävitav kasutajauuring saab tarnimist päriselt blokeerida. Suurettevõtetes ja riigiasutustes on see sageli kohustuslik, vahel sõltumatu verifitseerimise ja valideerimise kaudu arendajatest eraldi osapoole poolt, ning „me tarnisime siiski“ pole vastus, mida järelevalveorgan aktsepteerib. Tooge viimased paar väljalaset: kas mõni kvaliteedisignaal on kunagi tegelikult mõne peatanud või annab värav alati kuupäevale järele? Kui valideerimine pole kunagi väljalaset blokeerinud, on see dekoratsioon, ning lahendus on kirjutada vastuvõtukriteeriumid ette kvaliteediplaani, nimetada, kes omab jah-või-ei otsust, ja anda sellele otsusele päris volitus, mis on tarne survest sõltumatu.

4. **Kas me tegelikult teame oma kehva kvaliteedi hinda ja nihutame teadlikult kulu rikkelt ennetusele?** Kehva kvaliteedi hind (COPQ) on sisemisele ümbertegemisele, tootmisintsidentidele, hädaparandustele, tugikoormusele, kaotatud kasutajatele ja trahvidele kaotatud raha ning see on peaaegu alati suurem kui ülevaatustele ja testimisele nähtavalt kulutatu. Suures meeskonnas on rikkekulud laiali intsidentide kanalites, tugijärjekordades ja ümbertegemises, mida keegi ei logi ümbertegemisena, nii et need püsivad nähtamatuna, kuni keegi need kokku liidab. Pinge on, et ennetus maksab raha praegu, eelarvetsüklis, et vältida rikkekulusid, mis maanduvad hiljem ja kellegi teise eelarvele, mis teeb vahetuse lõputu edasilükkamise lihtsaks. Tooge päris arvud: intsidentide arv ja kulu, ümbertegemise tunnid, läbilipsanud defektide määr ning praegune kulujaotus ennetuse, hindamise ja rikke vahel, ning otsustage, kas segu peaks varasemaks nihkuma. Suurettevõtete ja riigiasutuste süsteemides, kus suurem osa eluea kulust langeb pärast esimest väljalaset, pange COPQ eelarvet hoidvate inimeste ette, sest numbrit, mida järelevalveorgan näeb, on palju raskem vahetada kui ähmast üleskutset „kvaliteedile“.

5. **Millised meie kvaliteedimõõdikud on vaikselt sihtideks saanud ja millist käitumist need nüüd veavad?** Mõõdik, millest saab siht, lakkab tegelikkust mõõtmast: jahtige katvuse protsenti ja saate teste, mis on kirjutatud numbri nihutamiseks, mitte defektide tabamiseks. Suures mahus on see ohtlik, sest kümnete meeskondade vahel jagatud pealkirja-armatuurlaud seab stiimulid neile kõigile ja manipuleeritav mõõdik levitab manipuleerimist korraga kõikjale. Vastukaal on, et mõõtmist on ikka vaja, seega pole vastus harva „loobume mõõdikust“, vaid „paarime selle vastusignaaliga ja loeme koos ülevaatustest ja kasutajatelt saadud kvalitatiivsete tõenditega“. Tooge praegune mõõdikute komplekt ja küsige iga puhul, mida saaks surve all olev inimene teha, et seda nihutada kvaliteeti parandamata, ja kas olete seda näinud. Reguleeritud ja kodanikule suunatud keskkonnas olge eriti ettevaatlik vastavusmõõdikutega, mis paistavad rohelised, samal ajal kui aluseks olevat valideerimist (ligipääsetavus, päris kasutaja tulemused) pole kunagi päriselt proovitud, sest audiitor testib lõpuks numbri taga olevat tegelikkust.

6. **Kes omab siin kvaliteeti: koodi kirjutavad meeskonnad või eraldi rühm lõpus ja kumba me tegelikult ressurssidega varustame?** Omand kujundab kõike allavoolu, sest allavoolu QA silo laseb arendajatel vabaneda kirjutatud koodi vastutusest, meeskonnaomane kvaliteet aga ehitab omanikutunnet, nõudes igalt meeskonnalt oskust ja distsipliini. Suures meeskonnas pole see kas-või: jätkusuutlik muster on tavaliselt see, et meeskonnad omavad kvaliteeti koodiülevaatuse ja automaattestide kaudu, väikese kesk rühma toel, mis hooldab standardeid, käitab kvaliteedi tagamist protsessiparandusena ja juhendab, mitte ei kontrolli kvaliteeti lõpus sisse. Tooge aus kaart selle kohta, kus kvaliteeditöö praegu toimub, kes vastutab, kui defekt läbi lipsab, ja kus eelarve ja koosseis tegelikult istuvad võrreldes sellega, kus retoorika järgi kvaliteet elab. Suurettevõtete ja riigiasutuste puhul lisage sõltumatu verifitseerimise ja valideerimise nõue: mõned kindluse režiimid nõuavad eraldi osapoolt, seega otsustage teadlikult, millised kontrollid kuuluvad tarnemeeskondadele ja millised peavad auditi rahuldamiseks jääma sõltumatuks.

## Sektori vaade

**Idufirma.** Kiirus loeb rohkem kui tseremoonia, seega nimetage kaks-kolm kvaliteediomadust, mis teie toodet tegelikult kaitsevad, tavaliselt töökindlus ja hooldatavus, ja laske lihvimisel oodata. Omage kvaliteeti kogu meeskonnas koodiülevaatuse ja tagasihoidliku automaatse testikomplektiga, mitte ärge püstitage eraldi QA rühma, mida te ei saa mehitada. Kui sama klassi viga ilmub kaks korda, kulutage kakskümmend minutit algpõhjusele ja lisage üks ühine abifunktsioon ja test, et ennetus jääks odavaks ja muudatuste ebaõnnestumise määr madalaks, kui liigute kiiresti.

**Väikeettevõte.** Kui pole eraldi kvaliteedispetsialisti ja eelarve on kitsas, toetuge kvaliteedile, mis on ostetud tööriistadesse ja platvormidesse sisse ehitatud, mitte protsessile, mida peate käitama. Tarkvara valides käsitlege tarnija kvaliteeditõendeid ostu osana: turbeseisund, ligipääsetavus, toe reageerimisvõime ja kui sageli nende väljalasked katki lähevad. Jälgige käputäit odavaid ausaid signaale (tootmisintsidendid, kliendi teatatud probleemid, paranduse aeg), mitte keerukat mõõdikute programmi, mida teil pole kedagi hooldada.

**Suurettevõte.** Töö on järjepidevus paljude meeskondade vahel: võtke kasutusele ühine kvaliteedimudel nagu ISO/IEC 25010, eraldage kvaliteedi tagamine (protsess) kvaliteedi kontrollist (toode) ja tehke kvaliteedikulu ülevaatusi, mis nihutavad kulu ennetusele. Hoidke kvaliteet tarnemeeskondade omandis väikese kesk rühma toel, mis hooldab standardeid ja armatuurlaudu defektide läbilipsamise määra, muudatuste ebaõnnestumise määra ja koodi tervise suundumuste kohta. Standardige sõnavara ja väravad, et rühmad lakkaksid kvaliteedipraktikat uuesti leiutamast, jättes meeskondadele ruumi need latid omal viisil ületada.

**Riigisektor.** Hanked, läbipaistvus ja avalik vastutus seavad raami, seega kirjutage kvaliteedinõuded lepingutesse ja nõudke dokumenteeritud jälitatavaid kvaliteeditõendeid, mitte kinnitusi. Oodake sõltumatut verifitseerimist ja valideerimist arendajatest eraldi osapoole poolt, kohustuslikku ligipääsetavuse vastavust ning raskusastme ja algpõhjusega defektikirjeid, mida hoitakse auditiraja osana. Teatage kehva kvaliteedi hinna arvud (ümbertegemine, vaided, teenuse tõrked) järelevalveorganitele ja andke valideerimisele päris volitus blokeerida väljalase, mis veaks alt sellest sõltuvaid kodanikke.

## Näited

**Idufirma.** Viie inimesega idufirma otsustab, et varase toote puhul loevad kvaliteediomadustena töökindlus ja hooldatavus, ning laseb piksli-täpsel lihvimisel oodata. Kvaliteeti omab kogu meeskond: kontrollideks on koodiülevaatus ja tagasihoidlik automaatne testikomplekt ning eraldi QA rühma, kellele defekte üle anda, pole. Kui sama klassi viga ilmub kaks korda, kulutatakse kakskümmend minutit kiirele algpõhjuse uurimisele ja lisatakse üks ühine abifunktsioon pluss test, nii et see lakkab kordumast, selle asemel et iga kord käsitsi uuesti parandada. See väike ennetusharjumus hoiab muudatuste ebaõnnestumise määra madalana, kui nad veel kiiresti liiguvad.

**Suurettevõte.** Suur finantsteenuste firma võtab kvaliteedisõnavaraks ISO/IEC 25010 ja salvestab iga toote jaoks töökindluse, turbe ja hooldatavuse sihttasemed. Meeskonnad omavad kvaliteeti: koodiülevaatus ja automaattestid on torustiku kontrollid, samas kui väike kesk rühm käitab QA-d, hooldades standardeid ja juhendades. Kvaliteedi armatuurlaud jälgib defektide läbilipsamise määra, muudatuste ebaõnnestumise määra ja koodi tervise suundumusi. Defektid liigitatakse ja algpõhjused leitakse ning korduvad põhjused viivad ühiste teekide ja kontrollnimekirjade uuendamiseni. Juhtkond vaatab kvaliteedikulu andmed kvartaalselt üle ja on nihutanud kulu ennetusele, vähendades nii tootmisintsidente kui ka nende parandamise kulu.

**Riigisektor.** Kodanikule suunatud toetuste platvormi tarniv riiklik asutus töötab kindluse režiimi all, mis nõuab dokumenteeritud kvaliteeditõendeid. Käitatakse ametlikku kvaliteedijuhtimise protsessi kvaliteediplaaniga iga väljalaske kohta ning sõltumatut verifitseerimist ja valideerimist arendajatest eraldi meeskonna poolt. Verifitseerimine kontrollib iga töö tulemust poliitikani jälitatud nõuete suhtes. Valideerimine hõlmab ligipääsetavuse vastavustestimist ja kasutajauuringut päris kodanikega ning kumbki võib väljalaske blokeerida. Defekte jälgitakse raskusastme ja algpõhjusega auditiraja osana ning kehva kvaliteedi hinna arvud (ümbertegemine, vaided ja teenuse tõrked) lähevad järelevalveorganitele, et põhjendada jätkuvat investeeringut ennetusse.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Kvaliteedi tasuvus on väiksem omamise kogukulu ja püsiv tarnekiirus. Kvaliteedi hinnal on kaks poolt. Hea kulu, ennetus ja hindamine, on nähtav ja juhitav: kavand, standardid, ülevaatused, testimine ja tööriistad. Kehva kvaliteedi hind (COPQ) on suurem, kuid sageli peidetud: sisemine ümbertegemine, tootmisintsidendid, hädaparandused, klienditugi, kaotatud kasutajad, regulatiivsed trahvid ja mainekahju. Crosby teoseni „Quality Is Free“ ulatuvad uuringud on järjepidevalt leidnud, et kehva kvaliteedi kogukulu varjutab selle ennetamise kulu ning et defektid muutuvad palju kallimaks, mida hiljem need tabate: kavandamisel leitud probleem maksab murdosa samast tootmises leitud probleemist.

Juhtkonna jaoks pole argument „kulutage kvaliteedile rohkem“. See on „kulutage varem, et kokku vähem kulutada“. Kvantifitseerige COPQ omaenda andmetest (intsidentide arv ja kulu, ümbertegemise tunnid, läbilipsanud defektide määr) ja näidake, kuidas ennetus ja varajane hindamine seda langetavad. Siduge kvaliteet ärituludega: töökindlus hoiab kliente, hooldatavus hoiab tulevase muutmise odavana ning turve ja ligipääsetavus hoiavad teid õigusprobleemidest eemal. Pikaealistes ettevõtte ja riiklikes süsteemides, kus suurem osa kulust langeb pärast esimest väljalaset, domineerivad eluea kulus kvaliteedi hooldatavuse ja töökindluse mõõtmed. See teeb varajase kvaliteediinvesteeringu üheks suurima hoovaga otsuseks, mida saate teha.

## Antimustrid ja lõksud

- **Kvaliteet viimase väravana:** kvaliteedi kontrollimine lõpus sisse, selle asemel et seda sisse ehitada, nii et defektid leitakse siis, kui need on kõige kallimad.
- **Testimise segiajamine kvaliteediga:** eeldamine, et testide läbimine tähendab kõrget kvaliteeti, eirates hooldatavust, kasutatavust ja eesmärgile sobivust.
- **QA eraldi silona:** allavoolu meeskond, mis „omab kvaliteeti“, lastes arendajatel vabaneda kirjutatud koodi vastutusest.
- **Mõõdikuteater:** katvuse protsentide või defektide arvu jahtimine sihtidena, mis kutsub manipuleerima ja peidab päris kvaliteeti.
- **Verifitseerimine ilma valideerimiseta:** spetsifikatsiooni korrektne ehitamine, kontrollimata kunagi, kas spetsifikatsioon rahuldab päris vajadusi.
- **Algpõhjuse analüüsi puudumine:** defektide eraldi parandamine süsteemset põhjust käsitlemata, nii et sama klass kordub.
- **Kehva kvaliteedi hinna eiramine:** kvaliteedi käsitlemine puhta kuluna, sest rikkekulud on peidetud ja mõõtmata.

## Küpsusmudel

**Tase 1 (algatamine).** Kvaliteet on määratlemata ja juhuslik. See toetub individuaalsele hoolsusele, seda kontrollitakse peamiselt käsitsi testimisega lõpus ja defekte käsitletakse reaktiivselt, kui need ilmnevad. Ühist mudelit, mõõdikuid ega piiri tagamise ja kontrolli vahel pole.

**Tase 2 (arendamine).** Ilmuvad põhitavad: koodiülevaatus, automaattestid ja defektijälgija. Mõnda kvaliteediandmeid kogutakse, kuid ebaühtlaselt, ja iga meeskond teeb seda omal viisil. Kvaliteeti nähakse endiselt peamiselt testimisena, ennetus on minimaalne, verifitseerimine toimub ja valideerimine on mitteametlik.

**Tase 3 (standardimine).** Organisatsioon võtab kasutusele ühise kvaliteedimudeli (näiteks ISO/IEC 25010), eraldab QA QC-st ja käitab kvaliteediplaanide ja vastuvõtukriteeriumidega kvaliteedijuhtimise protsesse, mis on dokumenteeritud ja meeskondades järjepidevalt rakendatud. Verifitseerimine ja valideerimine on eraldi ja teadlikud ning defektid liigitatakse ja algpõhjused leitakse kokkulepitud skeemi järgi.

**Tase 4 (juhtimine).** Kvaliteeti mõõdetakse ja juhitakse lähtetaseme suhtes. Väikest kogumit sisukaid mõõdikuid jälgitakse ajas (defektitihedus, defektide läbilipsamise määr, keskmine tuvastamise ja parandamise aeg, muudatuste ebaõnnestumise määr ning koodi tervise signaalid nagu keerukus ja kordus) ning kvaliteedikulu kvantifitseeritakse ennetuse, hindamise ja rikke lõikes. Vastuvõtu- ja kvaliteediväravad jõustatakse tõendite, mitte arvamuse põhjal, suundumused vaadatakse üle kindla rütmiga ja valideerimine saab väljalaske päriselt blokeerida.

**Tase 5 (orkestreerimine).** Kvaliteet on pidevalt täiustatud, kultuuriliselt omatud distsipliin, mis on lõimitud äri- ja riskiplaneerimisega. Rõhk on ennetusel, kvaliteedikulu andmed juhivad, kuhu investeering läheb, ja algpõhjuse leiud ennetavad süsteemselt kordumist. Meeskonnad omavad kvaliteeti otsast lõpuni, mõõdikud toidavad pidevat parendust ning organisatsioon kohandab kvaliteedipraktikat toodete, riskide ja regulatsiooni nihkudes. See on kooskõlas peatüki 10.8 küpsusmudelite kõrgemate tasemetega.

## Arutelumõtted

- Millised ISO/IEC 25010 kvaliteediomadused loevad teie süsteemide jaoks kõige rohkem ja mis on iga puhul „piisavalt hea“?
- Kus asub teie organisatsioon ennetuse, hindamise ja rikke kulutuste segus ning kas see peaks nihkuma?
- Kas eristate praktikas verifitseerimist valideerimisest või surute mõlemad „testimiseks“ kokku?
- Kas kvaliteeti omavad tarkvara ehitavad meeskonnad või on see delegeeritud eraldi rühmale ning mis muutuks, kui seda nihutaksite?
- Mis on teie tegelik kehva kvaliteedi hind ja kas suudaksite seda piisavalt hästi mõõta, et äriargument esitada?
- Millised teie kvaliteedimõõdikud on päris signaalid ja millised on muutunud manipuleeritavateks sihtideks?

## Põhijäreldused

- Kvaliteet on laiem kui testimine: see on eesmärgile sobivus pluss vastavus selliste omaduste lõikes nagu töökindlus, turve ja hooldatavus.
- Kasutage ühist kvaliteedimudelit (ISO/IEC 25010), nii et kvaliteediatribuudid on selged ja kooskõlas arhitektuuriga (peatükk 3.1).
- Eraldage kvaliteedi tagamine (ennetus, protsess) kvaliteedi kontrollist (tuvastamine, toode) ja kalduge ennetuse poole.
- Praktiseerige verifitseerimist (ehitas õigesti) ja valideerimist (ehitas õige asja) eraldi distsipliinidena.
- Mõõtke kvaliteeti väheste sisukate mõõdikutega ning iseloomustage defekte raskusastme ja algpõhjuse järgi, et ennetada kordumist.
- Juhtige kvaliteedi hinda: ennetus ja varajane hindamine on palju odavamad kui rike, eriti pikaealistes süsteemides.
- Ehitage süüdistustevaba kvaliteedikultuur, kus meeskonnad omavad kvaliteeti koodiülevaatuse (peatükk 2.5) ja testimisstrateegia (peatükk 2.4) toel.

## Viited ja lisalugemine

- IEEE Computer Society, *SWEBOK Guide (Guide to the Software Engineering Body of Knowledge)*, tarkvara kvaliteedi teadmusvaldkond.
- ISO/IEC 25010, *Systems and software engineering: Systems and software Quality Requirements and Evaluation (SQuaRE): System and software quality models*.
- ISO/IEC 25000 seeria (SQuaRE), *Software product quality requirements and evaluation*.
- Philip B. Crosby, *Quality Is Free: The Art of Making Quality Certain*.
- W. Edwards Deming, *Out of the Crisis*.
- Capers Jones ja Olivier Bonsignour, *The Economics of Software Quality*.
- Gerald Weinberg, *Quality Software Management*.
- ISO/IEC/IEEE 12207, *Systems and software engineering: Software life cycle processes* (kvaliteedi tagamise ning V&amp;V protsessi kontekst).
