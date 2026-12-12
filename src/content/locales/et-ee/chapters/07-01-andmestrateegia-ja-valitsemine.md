# 7.1 Andmestrateegia ja valitsemine

## Ülevaade ja motivatsioon

Andmestrateegia on teie tahtlik plaan käsitleda andmeid varana: kuidas neid toodetakse, kirjeldatakse, omatakse, kaitstakse, jagatakse ja tarbitakse väärtuse loomiseks. [Andmete valitsemine](https://en.wikipedia.org/wiki/Data_governance) on operatsioonisüsteem, mis teeb strateegia tegelikuks: rollid, poliitikad, standardid ja kontrollid, mis hoiavad andmed aja jooksul usaldusväärsed ja vastavana. Väikestes meeskondades on need mured sageli kaudsed, kantud mõne inseneri peades. Suurte arendusorganisatsioonide, ettevõtete ja valitsusasutuste mastaabis see mitteametlikkus laguneb. Sajad meeskonnad toodavad tuhandeid tabeleid. Kümned süsteemid väidavad, et hoiavad „päris“ kliendikirjet. Ja keegi ei oska enesekindlalt öelda, milline number on juhatuse slaididekis või avalikus aruandes õige.

Suurte meeskondade jaoks ei ole halva andmevalitsemise kulu abstraktne. Reguleerijad ootavad tõendatavat päritolu ja kontrolli isiku-, finants- ja terviseandmete üle sellistes režiimides nagu [GDPR](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation) (EL-i isikuandmete kaitse üldmäärus), [HIPAA](https://en.wikipedia.org/wiki/Health_Insurance_Portability_and_Accountability_Act) (USA tervisekindlustuse ülekantavuse ja vastutuse seadus) ning sektoripõhised reeglid. Ettevõtted seisavad silmitsi otsese finantskokkupuutega valesti raporteeritud mõõdikute, ebaõnnestunud auditite ja dubleeritud andmeplatvormidega. Valitsusasutused kannavad lisakohustusi kirjete säilitamise, teabevabaduse juurdepääsu, avaliku vastutuse ja kodanike võrdse kohtlemise osas. Igas neist keskkondadest on andmed, mida te usaldada ei saa, hullemad kui andmeid mitte olla, sest need juhivad enesekindlaid, kuid valesid otsuseid.

Idee, mis juhib edu mastaabis, on lihtne: käsitlege andmeid tootena. Selle asemel et andmed oleksid rakenduste heitgaasi kõrvalsaadus, on igal olulisel andmekogumil omanik, dokumenteeritud liides, kvaliteedigarantiid ja tarbijad, keda kohtletakse klientidena. See peatükk käsitleb seda tootemõtteviisi koos klassikaliste valitsemisdistsipliinidega: haldurlus, kataloogimine, [põhiandmete haldus](https://en.wikipedia.org/wiki/Master_data_management) ja kvaliteet. See käsitleb ka organisatsioonilisi valikuid, mis määravad, milline mudel teie meeskonnale sobib: [andmevõrk](https://en.wikipedia.org/wiki/Data_mesh) (detsentraliseeritud, valdkonna omatud andmed, mis avaldatakse toodetena), andmejärvemaja (laoga sarnane haldus ja valitsemine, mis on kihitatud paindliku [andmejärve](https://en.wikipedia.org/wiki/Data_lake) peale) ja [andmeladu](https://en.wikipedia.org/wiki/Data_warehouse) (valitsetud keskne modelleeritud, päringuvalmis andmete hoidla).

*Vt ka:* peatükk 4.5 (privaatsus ja andmekaitse), peatükk 7.2 (andmeinseneeria) ja peatükk 4.6 (vastavus ja valitsemine).

## Põhiprintsiibid

- Andmed on püsiv vara omanikega, mitte rakenduste äraviskatav kõrvalsaadus.
- Igal olulisel andmekogumil on nimetatud vastutav omanik ja dokumenteeritud leping.
- Valitsemine võimaldab usaldusväärset kasutust; see ei ole bürokraatlik värav, mis ainult ei ütle.
- Iga kriitilise ärikeskse olemi jaoks peaks olema üks autoriteetne allikas.
- Kvaliteet, privaatsus ja päritolu kavandatakse sisse, mitte ei kontrollita sisse tagantjärele.
- Andmete tarbijad on kliendid, kelle vajadused toodet kujundavad.
- Poliitikad kodeeritakse ja jõustatakse automaatselt, kus võimalik, mitte ei jäeta heale tahtele.
- Föderatiivne omand skaleerub paremini kui üks keskne meeskond, kui organisatsioon kasvab.

## Soovitused

### Käsitlege andmeid tootena

Andke igale olulisele andmekogumile tooteomanik, kes vastutab selle kasutuskõlblikkuse eest. Andmetootel on nimi, dokumenteeritud skeem, selle tähenduse ja päritolu kirjeldus, määratletud värskendusrütm ja avaldatud kvaliteediootused. Teie tarbijad peaksid suutma selle leida, mõista ja sellele toetuda, esitamata tootvale meeskonnale ainsatki küsimust. Rakendage sama distsipliini, mida rakendate tarkvara API-dele: versioonimine, aegumisteated, muudatuslogid ja tagasiühilduvus.

### Kehtestage andmelepingud ja SLA-d

Andmeleping on selgesõnaline, masinaga kontrollitav kokkulepe tootja ja selle tarbijate vahel. See katab skeemi, semantika, värskuse, mahu ja lubatud muudatused. Jõustage lepinguid torustikus, et katkestav ülesvoolu muudatus ebaõnnestub kiiresti allikas, mitte ei riku vaikselt allavoolu aruandeid nädalaid hiljem. Siduge lepingud teenusetaseme lepingute ja eesmärkidega. Näiteks „kliendi dimensioon värskendatud kell 06:00 iga päev, 99,5% päevadest, vähem kui 0,1% null-ärivõtmetega“. Avaldage need ja andke rikkumiste korral häire.

### Ehitage haldurlus ja valitsemise operatsioonimudel

Hoidke vastutus täitmisest eraldi. Andmeomanikud (sageli ärijuhid) vastutavad valdkonna eest. Andmehaldurid (valdkonna eksperdid) hooldavad definitsioone, lahendavad kvaliteediprobleeme ja kinnitavad juurdepääsu. Kerge andmevalitsemise nõukogu seab läbivad standardid ja lahendab vaidlusi. Hoidke mudel föderatiivsena: keskne võimaldusmeeskond pakub tööriistu, standardeid ja juhendamist, samal ajal kui valdkonnameeskonnad omavad oma andmeid. See väldib nii täieliku tsentraliseerimise kitsaskohta kui ka valitsemise puudumise kaost.

### Investeerige andmekataloogi ja päritolusse

Otsitav kataloog on teie andmemaastiku sissepääs. See peaks sisaldama ärisõnastikke, tehnilisi skeeme, omandit, tundlikkuse klassifikatsioone, kvaliteediskoore ja otsast lõpuni päritolu allikasüsteemist läbi teisenduste armatuurlaudadeni. Automatiseerige metaandmete kogumine, mitte toetuge käsitsi dokumentatsioonile, mis mädaneb kiiresti. Päritolu on hädavajalik mõjuanalüüsiks, intsidentidele reageerimiseks, auditiks ja regulatiivseteks päringuteks, nagu andmesubjekti juurdepääs ja kustutamine.

### Põhiandmete haldus ja üks tõeallikas

Põhiolemite (klient, kodanik, toode, tarnija, töötaja) jaoks kasutage põhiandmete haldust duplikaatide ja vastuoluliste kirjete ühitamiseks üheks kuldseks kirjeks. Valige arhitektuur (register, konsolideerimine, kooseksisteerimine või tsentraliseeritud) selle põhjal, kui autoriteetne keskus peab olema. Määratlege sobitamise ja ellujäämisreeglid selgesõnaliselt ning tehke need auditeeritavaks. [Üks tõeallikas](https://en.wikipedia.org/wiki/Single_source_of_truth) hoiab ära klassikalise rikke, kus rahandus, müük ja operatsioonid raporteerivad igaüks erinevat tulu.

### Mõõtke andmekvaliteeti üle mõõtmete

Hallake kvaliteeti piki nimetatud mõõtmeid: täpsus, täielikkus, järjepidevus, õigeaegsus, kehtivus ja unikaalsus. Instrumenteerige torustikud automatiseeritud testide ja pideva andmete jälgitavusega (värskuse, mahu, skeemi triivi ja jaotuse kontrollid), et tabada anomaaliaid enne, kui tarbijaid mõjutatakse. Käsitlege andmeintsidente nagu tootmiskatkestusi, tuvastamise, sorteerimise, algpõhjuse analüüsi ja järelanalüüsiga.

### Klassifitseerige, kaitske ja kontrollige juurdepääsu

Klassifitseerige andmed tundlikkuse järgi ja rakendage kontrolle proportsionaalselt: krüpteerimine, maskeerimine, tokeniseerimine, rea- ja veerutaseme turve ning vähimate õigustega juurdepääs, mida regulaarselt üle vaadatakse. Hoidke säilitamis- ja kustutamisgraafikut, mis rahuldab nii minimeerimisnõudeid kui ka kirjete säilitamise õigust. Valitsuse kontekstides ühitage läbipaistvuskohustused privaatsuskaitsega tahtlikult, mitte juhtumi kaupa.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused | Parim sobivus |
|---|---|---|---|
| Tsentraliseeritud valitsemismeeskond | Järjepidevad standardid, selge vastutus | Kitsaskoht, valdkondadest eraldatud | Väikesed või kõrgelt reguleeritud organisatsioonid |
| Föderatiivne valitsemine | Skaleerub, valdkonna ekspertiis, omand | Nõuab tugevaid tööriistu ja kultuuri | Suured mitme valdkonnaga ettevõtted |
| Andmeladu | Küps, valitsetud, jõudlusega SQL | Jäik, kallis struktureerimata andmete jaoks | Stabiilsed BI-rasked töökoormused |
| Andmejärvemaja | Paindlik, ühtne, käsitleb kõiki andmetüüpe | Noorem tööriistastik, valitsemisvaev | Segatud analüütika ja masinõpe |
| Andmevõrk | Valdkonna omand, skaleerub organisatsiooniliselt | Kõrge küpsuse latt, koordineerimiskulu | Väga suured detsentraliseeritud organisatsioonid |

Valitsemine vahetab alati kiirust usalduse vastu. Kerge valitsemine laseb meeskondadel kiiresti liikuda, kuni audit, rikkumine või piinlik valearuanne sunnib kallist arvestust. Raske valitsemine kaitseb usaldust, kuid võib lämmatada eksperimenteerimist ja tõukata meeskondi varjusüsteemide poole. Püsiv vastus on kodeerida valitsemine automatiseeritud iseteenindusliku kaitsepiirdena, et vastavuses tee oleks ka lihtne tee. Arhitektuuriliselt eelistavad laod valitsetud lihtsust, võrk eelistab organisatsioonilist mastaapi ja järvemajad jagavad vahe pooleks. Õige valik järgib teie organisatsiooni struktuuri palju rohkem kui ükski tehniline võrdlusalus.

## Küsimused meeskonnaga arutamiseks

1. **Milline andmearhitektuur (ladu, järvemaja või võrk) tegelikult sobib sellega, kuidas teie organisatsioon on struktureeritud, ja kas olete ausad iga ühe nõutava küpsuse lati suhtes?** Kompromisside tabel teeb selgeks, et see valik järgib organisatsiooni struktuuri, mitte võrdlusaluseid: ladu premeerib stabiilseid BI-rasket töökoormust, järvemaja käsitleb segatud analüütikat ja masinõpet ning võrk skaleerub üle paljude autonoomsete valdkondade, kuid nõuab kõrget küpsust ja tugevaid tööriistu. Suure ettevõtte või valitsusasutuse jaoks, kellel on kümneid valdkondi, toodab võrku hüppamine enne iseteenindusplatvormide ja valitsemiskultuuri olemasolu detsentraliseerimiseks maskeeritud kaost. Tooge konkreetsed signaalid: kui palju valdkondi andmeid toodab, kas keskmeeskonnad on juba kitsaskoht ja kas valdkonnameeskondadel on oskus ning stiimul tooteid omada. Kui teil täna föderatiivseid tööriistu pole, võib aus vastus olla valitsetud ladu või järvemaja nüüd ja võrk hiljem. Valige mudel, mida teie inimesed tegelikult käitada saavad, seejärel investeerige küpsusse, mida järgmine mudel vajab.

2. **Kas saate täna kustutustaotlust otsast lõpuni täita ja kas teie päritolu tõestab, kuhu iga isikukirje koopia läks?** GDPR-i ja sarnaste režiimide all on andmesubjekti kustutamis- või juurdepääsutaotlus õiguslik kohustus kõvade tähtaegadega ning andmete laialdane kopeerimine päritolu jälgimata teeb selle rahuldamise võimatuks. Suured meeskonnad lasevad andmeid rutiinselt laiali turgudesse, väljavõtetesse, vahemällu ja arvutustabelitesse, seega on päris küsimus, kas saate jälgida ja jõuda iga koopiani, mitte kas saate originaali kustutada. Tooge tõendeid: valige üks päris klient või kodanik ja proovige loetleda iga koht, kus nende andmed elavad. Kui te ei saa, on see lünk nii vastavusrisk kui ka rikkumise plahvatusraadiuse probleem. Vastus peaks juhtima investeeringuid automatiseeritud päritolu ja karmimate kontrollide suunas kontrollimatu kopeerimise üle, sest vastavuses tee tuleb ehitada enne, kui taotlus saabub.

3. **Kas teie valitsemine on lihtne tee või värav, mille ümber inimesed marsruuti võtavad, ja kus on varjusüsteemid, mis seda tõestavad?** Peatüki püsiv vastus on kodeerida valitsemine automatiseeritud iseteenindusliku kaitsepiirdena, et vastavuses tee on ka kiireim tee, sest raske käsitsi valitsemine tõukab meeskondi varjuarvutustabelite ja valitsemata koopiate poole. Ettevõtete ja asutuste jaoks on varjusüsteemid kohad, kus sünnivad rikkumised, valed numbrid ja ebaõnnestunud auditid, just seetõttu, et keegi neid ei jälgi. Tooge konkreetne inventuur: millised meeskonnad hoiavad oma koopiaid, millised aruanded mööduvad kataloogist ja kus inimesed ütlevad, et ametlik protsess on liiga aeglane. Iga varjusüsteem on signaal, et valitsetud tee maksab rohkem kui kõrvalpõige. Parandage hõõrdumist, mitte andke välja veel üks poliitika, nii et sertifitseeritud andmete ja lepingute kasutamine oleks tõeliselt lihtsam kui nende ümber minek.

4. **Milline kriitiline ärikeskne olem vajab kõige rohkem ühte autoriteetset allikat ja kes nimeliselt vastutab täna selle kuldse kirje eest?** Põhiandmete haldus on olemas, et peatada rahandus, müük ja operatsioonid raporteerimast igaüks erinevat klienti või erinevat tulunumbrit, ja mastaabis muudab ühe autoriteetse allika puudumine iga valdkondadevahelise numbri vaidluseks. Konkureerivad kaalutlused on, kui autoriteetne keskus peab olema (register, konsolideerimine, kooseksisteerimine või täielikult tsentraliseeritud) ja kui palju sobitamise ning ellujäämise loogikat olete valmis ehitama ja auditeerima, sest raskem keskus maksab rohkem, kuid lahendab rohkem konflikte. Tooge olemid, mis esinevad kõige rohkem aruannetes (klient, kodanik, toode, tarnija, töötaja), arv, mitu süsteemi väidab iga ühe jaoks hoidvat päris kirjet, ja sobitamisreeglid, mida täna kasutate, kui üldse. Panga või riikliku asutuse jaoks nimetage vastutav omanik ja ellujäämisreeglid selgesõnaliselt, sest reguleerija, kes jälgib arvu avalikust aruandest allikani, küsib, kes otsustas, milline duplikaat võitis, ja „keegi“ ei ole vastus, mis auditi üle elab.

5. **Kuidas te teate, et kriitiline andmekogum on kasutuskõlblik, enne kui tarbija avastab, et see on katki?** Ebaküpsetes maastikes leiab kvaliteeti analüütik, kelle armatuurlaud katki läheb, või juht, kelle juhatuse number on vale, mis on kõige kallim võimalik tuvastuspunkt. Pinge on kvaliteedi instrumenteerimise kulu (testid, värskuse ja mahu kontrollid, jaotuse ja skeemi triivi jälgimine nimetatud mõõtmete nagu täpsus, täielikkus ja kehtivus üle) ja ennetatud intsidentide kulu vahel ning meeskonnad alainvesteerivad rutiinselt, sest rikked jäävad nähtamatuks, kuni muutuvad katastroofiliseks. Tooge kolm viimast andmeintsidenti, kuidas need tuvastati ja kui kaua need jooksid enne, kui keegi märkas, pluss kvaliteedi SLA-d, mida te tegelikult täna avaldate ja mille kohta häireid annate. Ettevõtte ja valitsuse aruandluse jaoks siduge iga kriitiline andmeprodukt selgesõnaliste kvaliteedilävedega ja käsitlege rikkumist nagu tootmiskatkestust sorteerimise ja järelanalüüsiga, sest vale arv regulatiivses esildises või avalikus statistikas kannab õiguslikku ja mainekulu, mis kääbusse jätab jälgimisarve.

6. **Kas teie valitsemine on tõeliselt föderatiivne valdkonna omandiga või keskne meeskond, kes vastutab andmete eest, mida ta ei mõista?** Peatükk väidab, et föderatiivne omand keskse võimaldamisega skaleerub seal, kus puhas tsentraliseerimine tekitab kitsaskoha ja puhas detsentraliseerimine laskub kaosesse, ometi väidavad paljud organisatsioonid föderatsiooni, samal ajal kui väike keskne meeskond jääb nominaalselt vastutavaks tuhandete tabelite eest, mille kohta tal valdkonnateadmisi pole. Konkureeriv tõmme on päris: keskmeeskonnad annavad järjepidevuse ja ühe vastutaja, samas kui valdkonna omand annab ekspertiisi ja vastutuse, kuid nõuab, et äriomanikud aktsepteeriksid vastutust, mida nad ei pruugi tahta. Tooge aus kaart sellest, kes vastutab versus kes tegelikult hooldab definitsioone ja lahendab kvaliteediprobleeme teie parimates valdkondades, ning kas haldureil on volitus ja aeg, mida roll nõuab. Suures ettevõttes või asutuses kontrollige, et omand asub inimestel, kellel on nii valdkonnateadmised kui ka mandaat ei öelda, sest volituseta keskmeeskonnale määratud valitsemine toodab poliitikaid, mida keegi ei järgi, ja nõukogu, mis midagi ei lahenda.

## Sektori vaade

**Idufirma.** Kiirus ja ellujäämine võidavad protsessi. Nimetage üks omanik iga põhiandmekogumi jaoks ja tehke üks hoidla ühtseks tõeallikaks olemitele nagu „aktiivne klient“ ning jätke kataloogid, nõukogud ja võrk täielikult vahele. Ühelehekülje leping teie käputäie kriitiliste tabelite jaoks (skeem, värskendusaeg, üks kvaliteediootus) lõpetab „kelle number on õige“ vaidluse pärastlõunaga. Toetuge valitsemisele, mis on juba teie lattu ehitatud, mitte mehitage funktsiooni, mida te endale lubada ei saa.

**Väikeettevõte.** Ilma pühendatud andmespetsialisti ja kitsa eelarveta käsitlege valitsemist andmehügieenina, mitte platvormiprojektina: teadke, milliseid isikuandmeid hoiate, kus need elavad ja kellel on lubatud neid puudutada. Eelistage hallatud ladu või BI-tööriista, mis pakub päritolu, juurdepääsukontrolli ja säilitamist karbist välja, nii et ostate valitsemise manustatuna tööriistadesse, mida te juba käitate, selle asemel et seda ehitada. Jätke mis tahes kohandatud torustik ühe andmekogumi jaoks, mis tõeliselt äri juhib.

**Suurettevõte.** Mastaabis üle paljude meeskondade on töö föderatiivne omand keskse võimaldamisega: jagatud kataloog automatiseeritud päritoluga, jõustatud andmelepingud, põhiandmed põhiolemite jaoks ja kvaliteedi SLA-d, mida mõõdetakse lähtetasemete vastu. Kodeerige valitsemine iseteenindusliku kaitsepiirdena, et vastavuses tee on ka kiire tee, ning hallake andmeid toodete portfellina nimetatud omanikega. Nii saavad audiitorid jälgida iga arvu aruandest allikani ja rühmad lõpetavad samade torustike ja definitsioonide uuesti leiutamise.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad iga valiku. Käsitlege avaldatud näitajaid andmetoodetena dokumenteeritud metoodika, versioonitud väljalasete ja kvaliteediväravatega ning ühitage teabevabaduse ja avaandmete kohustused privaatsuse ning minimeerimisega tahtlikult, mitte juhtumi kaupa. Nõudke tarnijate lepingutes andmete teisaldatavust ja päritolu avalikustamist lukustuse vältimiseks, hoidke kaitstavat säilitamis- ja kustutamisgraafikut ning laske haldurnõukogul hoida jagatud definitsioone, et „leibkond“ või „töötus“ tähendab sama iga osakonna üle.

## Näited

**Idufirma.** Seemnefaasi SaaS-ettevõte leidis, et selle arveldustabel, müügitööriist ja tootearvuti andmebaas raporteerisid igaüks erinevat klientide arvu ja keegi ei osanud öelda, milline oli investoriuuenduseks õige. Nelja inimese meeskond nimetas ühe omaniku iga põhiandmekogumi jaoks, tegi lao „aktiivse kliendi“ ühtseks allikaks ja kirjutas ühelehekülje lepingu, mis kirjeldas skeemi ja igapäevast värskendusaega. See võttis pärastlõuna ja lõpetas iganädalase vaidluse selle üle, kelle numbrit usaldada.

**Suurettevõte.** Rahvusvaheline pank konsolideeris kümneid vastuolulisi kliendikirjeid oma jaepanganduse, laenamise ja varahalduse üksuste vahel põhiandmete halduse keskuseks ellujäämisreeglite ja kuldse kirjega. Iga valdkond avaldas andmetooteid lepingute ja värskuse SLA-dega, mis ilmusid keskses kataloogis päritoluga. Regulatiivse aruandluse aeg langes järsult, sest audiitorid said nüüd jälgida iga arvu aruandest allikani. Pank pensionis ka mitu üleliigset aruandlusplatvormi.

**Riigisektor.** Riiklik statistikaamet käsitleb oma avaldatud näitajaid andmetoodetena dokumenteeritud metoodika, versioonitud väljalasete ja rangete kvaliteediväravatega. Haldurnõukogu ühitab definitsioone osakondade vahel, nii et „töötus“ või „leibkond“ tähendab kõikjal sama. Klassifikatsioon ja kontrollitud juurdepääs kaitsevad vastajate konfidentsiaalsust, samal ajal kui avalik kataloog toetab läbipaistvust ja teabevabaduse kohustusi.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Andmevalitsemise motivatsioon on riski vähendamine ja väärtuse loomine ligikaudu võrdsetes osades. Riski poolel hõlmavad ennetatud kulud regulatiivseid trahve, rikkumise vastutust, ebaõnnestunud auditeid ja valede numbrite avaldamise mainekahju. Väärtuse poolel kiirendavad usaldusväärsed leitavad andmed iga allavoolu analüütika- ja masinõppepüüdlust, vähendavad dubleeritud torustikke ja lühendavad aega küsimusest vastuseni.

Kasutuselevõtu kulu on päris: kataloogi- ja kvaliteeditööriistad, haldurite ja omanike aeg ning organisatsiooniline muutus omandi püsima panemiseks. Kaaluge omamise kogukulu (TCO) mitte-omaksvõtmise kulu vastu, mis on tavaliselt suurem, lihtsalt peidetud. Mõõtmata jätmisel ilmneb see kulu analüütikutena, kes veedavad suurema osa ajast andmeid leides ja puhastades, meeskondadena, kes ehitavad samu torustikke uuesti, ning juhtidena, kes teevad otsuseid arvude põhjal, mida keegi kaitsta ei saa. Esitage juhtkonnale juhtum nende keeles: valitsemine muudab andmed piiramatu miinusega kohustusest liituva tuluga varaks ja see on usaldusväärse tehisintellekti eeltingimus. Alustage sealt, kus valu ja regulatiivne kokkupuude on suurim, et saaksite väärtust kiiresti näidata.

## Antimustrid ja lõksud

- Valitsemine komitee kaudu ilma automatiseerimiseta, toodab poliitikaid, mida keegi ei järgi.
- Kõige korraga kataloogimine selle asemel, et kataloogida andmekogumid, mis tegelikult loevad.
- Põhiandmete projektid, mis keedavad ookeani ega tarni kunagi kuldset kirjet.
- [Andmekvaliteedi](https://en.wikipedia.org/wiki/Data_quality) käsitlemine ühekordse puhastusena, mitte pideva jälgitavusena.
- Omand määratud keskmeeskonnale, kellel puudub valdkonnateadmine või volitus.
- Lepingud dokumenteeritud vikides, kuid mitte jõustatud torustikes.
- Andmete laialdane kopeerimine päritolu jälgimata, mis teeb kustutustaotlused täitmatuks.
- Tööriista ostmine ja seda strateegiaks nimetamine; tööriistad ilma operatsioonimudelita ebaõnnestuvad.

## Küpsusmudel

1. Algatamine: Andmed on dokumenteerimata ja omanikuta, käsitletud ad hoc ja reaktiivselt. Definitsioonid on meeskondade vahel vastuolulised. Kvaliteeti avastavad tarbijad, kui aruanded katki lähevad. Kataloogi ega päritolu pole.
2. Arendamine: Ilmuvad põhipraktikad, kuid need on meeskondade vahel ebajärjekindlad. Mõnel andmekogumil on omanikud ja dokumentatsioon ning eksisteerib osaline kataloog. Kvaliteedikontrollid on käsitsi ja reaktiivsed. Valitsemispoliitika on kirjutatud, kuid nõrgalt ja ebaühtlaselt jõustatud.
3. Standardimine: Omand, lepingud ja SLA-d on dokumenteeritud ja jõustatud organisatsiooni ulatuses. Kriitilistel andmetoodetel on nimetatud omanikud; kataloog automatiseeritud päritoluga katab võtmevaldkonnad; põhiandmed eksisteerivad põhiolemite jaoks; valitsemine on föderatiivne keskse võimaldamisega ja rakendatud järjepidevalt, mitte meeskonna kaupa.
4. Juhtimine: Maastikku mõõdetakse ja kontrollitakse lähtetasemete vastu. Kvaliteedi mõõtmeid (täpsus, täielikkus, õigeaegsus, kehtivus, unikaalsus) jälgitakse avaldatud SLA sihtmärkide vastu; lepingurikkumise määrad, päritolu ja kataloogi katvus, värskus ning aeg kustutustaotluse täitmiseni raporteeritakse armatuurlaudadel; jälgitavus annab häire skeemi triivi ja mahu anomaaliate korral; intsidendid saavad sorteerimise, algpõhjuse analüüsi ja järelanalüüsi; juurdepääsu ja jätka-või-peata otsused toetuvad lähtetasemete vastu mõõdikutele, mitte arvamusele.
5. Orkestreerimine: Valitsemist täiustatakse pidevalt ja see on lõimitud üle organisatsiooni. Andmed-tootena on valdkondade üle norm; lepinguid jõustatakse automaatselt ja katkestavad muudatused ebaõnnestuvad kiiresti; iseteenindusliku kaitsepiirded kodeerivad poliitikat; kvaliteet ja päritolu toidavad proaktiivset riskihaldust; definitsioone usaldatakse ettevõtte ulatuses ja need toetavad reguleeritud aruandlust ning tehisintellekti. Organisatsioon tasakaalustab rutiinselt omandit ümber, pensionib üleliigseid platvorme ja kohandab valitsemist, kui äri ja regulatsioon nihkuvad.

## Arutelumõtted

- Millist teie ärikeskset olemit on kõige kiireloomulisemalt vaja ühe tõeallikaga ja miks on see täna killustatud?
- Kus oleksid jõustatud andmelepingud hiljutise intsidendi ära hoidnud?
- Kas teie organisatsioon on struktureeritud föderatiivse omandi jaoks või sobiks tsentraliseerimine praegu paremini?
- Kuidas ühitada valitsuse läbipaistvuskohustused privaatsuse ja minimeerimisega?
- Kui suur osa teie analüütikute ajast kulub andmete leidmisele ja puhastamisele ning mis oleks selle poolitamine väärt?
- Kes nimeliselt vastutab teie kõige olulisema andmekogumi eest ja kas ta teab seda?

## Põhijäreldused

- Käsitlege andmeid tootena omanike, lepingute ja SLA-dega, mitte rakenduste heitgaasina.
- Föderatiivne valitsemine keskse võimaldamisega skaleerub paremini kui puhas tsentraliseerimine.
- Kataloog automatiseeritud päritoluga on sissepääs usaldusväärsesse andmemaastikku.
- Kehtestage põhiolemite jaoks üks tõeallikas põhiandmete halduse kaudu.
- Hallake kvaliteeti pidevalt nimetatud mõõtmete üle jälgitavuse ja intsidentidele reageerimisega.
- Kodeerige valitsemine automatiseeritud kaitsepiirdena, et vastavuses tee oleks lihtne tee.
- Valige ladu, järvemaja või võrk, et see sobiks teie organisatsiooniga, mitte hype'iga.

## Viited ja lisalugemine

- DAMA International, "DAMA-DMBOK: Data Management Body of Knowledge."
- Zhamak Dehghani, "Data Mesh: Delivering Data-Driven Value at Scale."
- Ralph Kimball ja Margy Ross, "The Data Warehouse Toolkit."
- Piethein Strengholt, "Data Management at Scale."
- David Loshin, "Master Data Management."
- Chad Sanderson ja kolleegid, kirjutised andmelepingutest.
- ISO/IEC 38505, "Governance of data."
- ISO 8000, "Data quality" standardisari.
