# 11.2 Tarnetorustik

## Ülevaade ja motivatsioon

Tarnetorustik on töövoog, mis muudab valideeritud idee töötavaks tarkvaraks kasutajate käes (usaldusväärselt, korratavalt ja mõõdetavalt) ning söödab seejärel saadud tulemusandmed tagasi avastusse (peatükk 11.1). See on industrialiseeritud tee koodi commit'ist tootmismuudatuseni mõõdetud mõjuni kasutajatele ja ärile. Kui avastus vastab küsimusele *mida ja miks*, siis tarne vastab küsimusele *kuidas me seda ohutult tarnime, kui kiiresti ja kas see tegelikult töötas*.

See peatükk on tahtlikult integreeriv. Mehaanika elab üksikasjalikult mujal: testimisstrateegia (peatükk 2.4), testi- ja protsessiautomatiseerimine (peatükk 8.5), [pidev integreerimine](https://en.wikipedia.org/wiki/Continuous_integration) ja [pidev tarne](https://en.wikipedia.org/wiki/Continuous_delivery) (CI/CD) ning juurutusstrateegiad (peatükk 8.1), taristu koodina (peatükk 8.2), usaldusväärsus ja SLO-d (teenusetaseme eesmärgid, peatükk 9.1) ning eksperimenteerimine (peatükk 7.4). Siin koondame need üheks otsast lõpuni torustikuks ja, mis kõige tähtsam, lisame **tulemusmõõdikud**, mis ütlevad, kas kogu masin toodab väärtust, mitte ainult väljalaskeid.

Suurte meeskondade jaoks on tarnetorustik inseneeria tõhususe kõrgeima hoovaga investeering. Aastakümne uuringud, kõige silmapaistvamalt DORA ([DevOps Research and Assessment](https://en.wikipedia.org/wiki/DevOps_Research_and_Assessment)) programm, mis on kokku võetud raamatus *Accelerate*, näitavad, et meeskonnad kiirete, automatiseeritud, madala riskiga tarnetorustikega edestavad nii läbilaskevõimes *kui* stabiilsuses *kui* organisatsioonilistes tulemustes. Vana usk, et kiirus ja ohutus on üksteise vastu kompromissis, on empiiriliselt vale. Ettevõtetes on tugev torustik see, mis laseb sadadel inseneridel integreeruda liitmiskaosesse varisemata ja käsitsi väljalasketeatrisse. Valitsuses asendab see suure tseremooniaga, kvartaalsed, kõik-või-mitte-midagi „suure pauguga“ väljalasked (ajalooliselt ebaõnnestunud programmide juhtiv põhjus) väikeste, tagasipööratavate, auditeeritavate muudatustega, mis rahuldavad muudatuste kontrolli kohustusi automatiseerimise *kaudu*, mitte selle kiuste.

## Põhiprintsiibid

- **Automatiseerige kõik korratav.** Käsitsi sammud on aeglased, vigaaltid ja auditeerimatud.
- **Väikesed partiid, sagedased väljalasked.** Väikesi muudatusi on lihtsam üle vaadata, testida, tarnida ja tagasi pöörata.
- **Ehitage kvaliteet sisse.** Kiired, automatiseeritud testid ja väravad tabavad vead enne tootmist, mitte pärast.
- **Eraldage juurutamine väljalaskest.** Tarnige kood pimedas; lülitage funktsioonid lippudega sisse, kui valmis.
- **Tehke kõik tagasipööratavaks.** Kiire tagasipööramine ja progressiivne ekspositsioon muudavad juurutamise panusest eksperimendiks.
- **Torustik on tõeallikas.** Kui see ei ole versioonihalduses ja torustikus, siis seda ei juhtunud.
- **Mõõtke tulemusi, mitte ainult väljundeid.** Juurutuste arv on väljund; liikunud mõõdik on tulemus.

## Soovitused

### Automatiseerige testikomplekt ja kasutage seda väravana

Testiautomatiseerimine on alus, mis teeb kiire tarne ohutuks. Rakendage tasakaalustatud, enamasti automatiseeritud testiportfelli (peatükk 2.4): palju kiireid ühiktestid, vähem integratsiooni- ja lepingutesti, väike arv otsast lõpuni teste, pluss automatiseeritud turbe- (SAST/DAST/SCA: staatiline, dünaamiline ja tarkvara koostise analüüs), juurdepääsetavuse- ja jõudluskontrollid. Käitage neid torustikus **kvaliteediväravatena**, nii et ükski muudatus ei jõua tootmisse läbimata. Hoidke komplekt kiire ja usaldusväärne: aeglane või tuikav komplekt saab möödutud, mis õõnestab selle eesmärki (peatükk 8.5). Eesmärk on, et torustik annaks arendajale selge läbitud/ebaõnnestunud signaali minutite jooksul pärast commit'i.

### Praktiseerige pidevat integreerimist ja pidevat tarnet

**Pidev integreerimine (CI):** iga arendaja liidab väikesi muudatusi põhiharuga sageli (ideaalis iga päev), iga liitmine käivitab automatiseeritud ehituse ja testikäituse. Seda toetab kõige paremini pagasikupõhine arendus (peatükk 2.6), mis hoiab harud lühiealisena ja integreerimise pidevana. **Pidev tarne (CD):** iga muudatus, mis torustikust läbi saab, on *alati väljalaskeolekus* ja seda saab nõudmisel juurutada. **Pidev juurutamine** läheb sammu kaugemale: iga läbiv muudatus juurutatakse tootmisse automaatselt. Valige oma riskiprofiilile sobiv automatiseerimise tase; reguleeritud keskkonnad võivad peatuda pideval tarnel kontrollitud edutamissammuga (peatükk 8.1), kuid peaksid ikka automatiseerima kõik selle väravani.

### Juurutage ohutult progressiivsete strateegiatega

Eraldage **juurutamine** (kood töötab tootmises) **väljalaskest** (kasutajad kogevad muudatust) ja eksponeerige muudatusi järk-järgult:

- **[Funktsioonilipud](https://en.wikipedia.org/wiki/Feature_toggle)** lasevad teil koodi pimedas juurutada ja segmentidele nõudmisel välja lasta ning kohe tagasi pöörata ümberlülitamisega.
- **Kanaarilinnu väljalasked** suunavad väikese protsendi liiklusest uuele versioonile, jälgides tervisemõõdikuid enne laiendamist.
- **Sinine-roheline juurutamine** hoiab kaht keskkonda ja lülitab liikluse aatomiliselt, kohese tagasipööramisega.
- **Veerev juurutamine** asendab instantse järk-järgult.
- **Progressiivne tarne** ühendab lipud, kanaarilinnud ja automatiseeritud analüüsi, et edutada või tagasi pöörata elavate signaalide põhjal.

Siduge iga strateegia automatiseeritud tagasipööramisega, mille käivitavad SLO rikkumised või veaeelarve põlemine (kiirus, millega rikked tarbivad lubatud ebausaldusväärsuse eelarvet; peatükk 9.1). Mehaanika kohta vt peatükki 8.1.

### Instrumenteerige tulemusmõõdikud: mõõtke torustikku ja mõju

Tarnetorustik, mis tarnib kiiresti, kuid tarnib valesti asja, on kiire raiskamine. Mõõtke kolmel tasemel:

1. **Tarnevoog, neli DORA mõõdikut:**
   - *Juurutamise sagedus:* kui sageli te tootmisse välja laskete.
   - *Muudatuste [läbimisaeg](https://en.wikipedia.org/wiki/Lead_time):* commit tootmiseni.
   - *Muudatuste ebaõnnestumise määr:* väljalaskete protsent, mis põhjustavad halvenemise.
   - *Ebaõnnestunud juurutuse taastumisaeg:* kui kiiresti te teenuse taastate (varem MTTR, keskmine taastumisaeg).
   Eliitesinejad juurutavad nõudmisel, läbimisaegadega alla tunni, madalate ebaõnnestumismääradega ja taastumisega minutitega. Lisage väärtusahela mõtlemisest **voomõõdikud** (tsükliaeg, [pooleli olev töö](https://en.wikipedia.org/wiki/Work_in_process), voo tõhusus), et näha, kus töö ootab.

2. **Usaldusväärsus ja kvaliteet, SLI-d ja SLO-d** (teenusetaseme indikaatorid ja eesmärgid; peatükk 9.1): kas teenus täidab oma usaldusväärsuse sihte ja kvaliteediatribuutide kohustusi (peatükk 11.1) pärast iga muudatust?

3. **Äri- ja kasutajatulemused** (peatükid 7.3–7.4): kas muudatus liigutas võtmetulemusi ja KPI-sid, mille avastus määratles? Siin kohtub väljalase eksperimendiga: tarnige lipu taga, mõõtke kontrolli vastu ja hoidke ainult seda, mis võidab.

### Sulgege tsükkel tagasi avastusse

Tarnetorustiku viimane tegu ei ole juurutamine; see on **tõend**. Tulemusmõõdikud (kas aktiveerimine tõusis, kas maksmisaeg langes, kas tugipiletid vähenesid) voolavad tagasi avastustorustikku (peatükk 11.1) järgmise panuste vooru alusena. Kui avastus ja tarne on selle tagasisidetsükliga ühendatud, muutub organisatsioon õppivaks süsteemiks: hüpoteesid tarnitakse, mõõdetakse ning kas skaleeritakse või pööratakse tagasi, pidevalt.

### Tehke tarne auditeeritavaks ja valitsetuks

Ettevõtte ja valitsuse keskkonnas käsitlege torustikku ennast vastavuskontrollina. Kuna iga muudatus voolab läbi versioonihalduse ja automatiseeritud torustiku, saate muutumatu auditijälje „tasuta“: kes mida muutis, millised testid ja kinnitused seda väravana kontrollisid ja millal see juurutati. Kodeerige ülesannete lahusus, nõutud ülevaatused ja poliitikakontrollid **poliitikana koodina** (valitsemisreeglid väljendatud masin-jõustatavas, versioonihaldusega vormis; peatükk 8.2), nii et muudatuste kontrolli jõustatakse automaatselt ja tõendatakse pidevalt (peatükid 4.6 ja 10.2), mitte ei rekonstrueerita käsitsi enne auditit.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| **Pidev juurutamine (automaatselt tootmisse)** | Kiireim tagasiside; väikseimad partiid; vähim käsitsi tüütut tööd | Nõuab küpseid teste, seiret, tagasipööramist; raske reguleeritud väravates |
| **Pidev tarne käsitsi edutamisega** | Inim-/vastavuskontrollipunkt; auditisõbralik | Aeglasem; risk väravas muudatusi kuhjata |
| **Funktsioonilipud** | Juurutamise/väljalaske lahusus; kohene tagasipööramine; sihtimine | Lipuvõlg ja kombinatoorne keerukus, kui ei kärbita |
| **Kanaarilind / progressiivne tarne** | Piirab plahvatusraadiust; andmepõhine edutamine | Vajab tugevat jälgitavust ja liikluse haldust |
| **Sinine-roheline** | Kohene lülitus ja tagasipööramine | Kahekordistab keskkonnakulu; olekuga/andmemigratsioonid on keerulised |
| **Raske käsitsi väljalaskeprotsess** | Tundub kontrollitud; audiitoritele tuttav | Aeglane, vigaaltid, taasesitamatu, praktikas halvasti auditeeritud |

Ajalooline kompromissiusk, *minge kiiremini ja te lõhute rohkem*, on peamine, mis tuleb pensionile saata. Tõendid näitavad, et praktikad, mis kiirust suurendavad (automatiseerimine, väikesed partiid, kiired testid, tagasipööratavus), on *samad* praktikad, mis suurendavad stabiilsust. Päris kompromissid on **investeeringu ja kontrolli granulaarsuse** kohta, mitte kiiruse versus ohutuse kohta.

## Küsimused meeskonnaga arutamiseks

1. **Milline on teie tegelik riskiprofiil ja kas see õigustab peatumist pideva tarne juures pideva juurutamise asemel?** Automatiseerimise taseme valimine on päris otsus, mitte vaikeväärtus. Pidev juurutamine annab kiireima tagasiside ja väikseimad partiid, kuid nõuab küpseid teste, tugevat jälgitavust ja kohest tagasipööramist, seega võib reguleeritud kontekst ratsionaalselt peatuda kontrollitud edutamisväravas. Tooge tõendeid: teie muudatuste ebaõnnestumise määr, teie taastumisaeg ja teie testikomplekti usaldusväärsus, sest need ütlevad teile, kas automaatselt tootmisse on täna ohutu. Ettevõtte ja valitsuse jaoks automatiseerige kõik väravani ja tehke värav ise poliitikaks koodina, nii et inimsamm lisab kontrolli ilma käsitsi tüütut tööd lisamata. Kui te ei saa veel torustikku usaldada halva muudatuse tabamiseks, investeerige väravatesse ja jälgitavusse enne lüliti ümberlülitamist.

2. **Kas teie torustik suudab toota auditi tõendeid, mida regulaator küsiks, ilma et keegi neid käsitsi rekonstrueeriks?** Käsitlege torustikku ennast vastavuskontrollina. Iga muudatus peaks kandma muutumatut jälge sellest, kes mida muutis, millised testid ja kinnitused seda väravana kontrollisid ja millal see juurutati, loodud automaatselt. Ettevõttes ja valitsuses kodeerige ülesannete lahusus ja nõutud ülevaatused poliitikana koodina, nii et muudatuste kontrolli jõustatakse ja tõendatakse pidevalt, mitte ei koostata paanikas enne auditit. Signaal, mida tuua: valige hiljutine tootmismuudatus ja proovige selle täielikku kinnituste-ja-testide jälge viie minutiga toota. Kui te ei suuda, maksate käsitsi auditi ettevalmistuse eest ja kannate riski, mille automatiseerimine eemaldaks.

3. **Kui väljalase hakkab tootmises halvenema, mis käivitab tagasipööramise ja kas see on automaatne?** Tagasipööratavus on see, mis teeb kiiruse ratsionaalseks, mitte hoolimatuks, seega väärib tagasipööramise käivitaja selgesõnalist kavandamist. Otsustage, kas SLO rikkumine või veaeelarve põlemine pöörab automaatselt tagasi või peab inimene märkama, otsustama ja tegutsema, samal ajal kui kasutajad kannatavad. Tooge oma viimased intsidendid ja mõõtke vahe „mõõdik hakkas halvenema“ ja „muudatus tagasi pööratud“ vahel; see vahe on teie päris plahvatusraadius. Suurte meeskondade jaoks, kes tarnivad mitu korda päevas, käsitsi tagasipööramine ei skaleeru ja lipud pluss kanaarilinnu analüüs lasevad teil edutada või tagasi pöörata elavatel signaalidel. Kui teie vastus on „keegi saab teate ja mõtleb välja“, käsitlete iga juurutust pöördumatu panusena.

4. **Kui tarnite funktsiooni, kas mõõdate, kas see tegelikult liigutas mõõdikut, mida see pidi liigutama, või loete juurutuse ja liigute edasi?** Torustik, mis tarnib kiiresti, kuid ei kontrolli iial mõju, on kiire raiskamine ja vahe väljundi ja tulemuse vahel on see, kus enamik tarneinvesteeringut vaikselt lekib. Suure organisatsiooni jaoks teeb sadu väljalaskeid nädalas ahvatlevaks käsitleda juurutuse sagedust tulemustabelina, kuid sagedus mõõdab liikumist, mitte väärtust; konkureeriv tõmme on, et tulemuste mõõtmine maksab instrumenteerimist, kontrollrühma ja distsipliini jätta kaotav funktsioon välja lülitatuks. Tooge viimased paar tarnitud funktsiooni ja iga kohta sihtmõõdik, mille avastus määratles, mõõdetud enne-ja-pärast ning mida tegite, kui see ei liikunud. Ettevõtte ja valitsuse portfellides nimetage, kes vaatab tulemusi fikseeritud tempol üle ja kellel on volitus pensionile saata funktsioon, mis tarniti, kuid iial end ära ei tasunud, sest muudatus, mille mõõtmise eest keegi ei vastuta, on muudatus, mille keegi iial välja ei lülita. Aus test on, kas suudate osutada funktsioonile, mille tagasi pöörasite, *sest* tõendid ütlesid, et see kaotas.

5. **Kui kaua teie torustik arendajale läbitud/ebaõnnestunud signaali annab ja kas nad usaldavad teste piisavalt, et neid mitte mööda minna?** Tagasiside kiirus ja usaldus komplekti vastu on see, mis teeb kvaliteediväravad tegelikult väravateks, mitte möödutuks, ja mõlemad erodeeruvad vaikselt, kui koodibaas kasvab. Suure meeskonna jaoks õpetab komplekt, mis võtab nelikümmend minutit või tuigub üks käitus kümnest, sadu insenere liitma punasel, keelama kontrolle või käitama uuesti kuni roheliseni, mis eemaldab vaikselt ohutuse, mis kiiruse õigustas; konkureerivad kaalutlused on testide katvus ja realistlikkus versus tagasiside kiirus ja stabiilsus ning kummagi liiga tugev surumine õõnestab teist. Tooge praegune torustiku kestus, tuikavate uuesti käituste määr ja mis tahes tõendid väravate vahelejätmisest või mitteblokeerivaks märkimisest. Ettevõtte ja valitsuse kontekstides, kus need väravad kannavad ka SAST-i, DAST-i ja poliitikakontrolle, mis vastavust rahuldavad, on möödutud värav nii kvaliteediriski kui auditilõhe, seega mõõtke, kas värav on tõeliselt kohustuslik või ainult nõuandev. Kui arendajad ei oska sõnastada, miks nad rohelist ehitust usaldavad, on värav dekoratsioon.

6. **Kes omab tarnetee järjepidevuse hoidmist meeskondade vahel ja funktsioonilipu võla kärpimist või taasleiutab iga meeskond oma torustiku?** Kui organisatsioon kasvab, kas tarne koondub jagatud sillutatud teele või killustub kümneteks kohandatud torustikeks kokkusobimatute väravate, ebaühtlaste auditijälgede ja lippudega, mis elavad oma eesmärgist üle. Pinge on päris: keskne sillutatud tee annab järjepidevuse, valitsemise ja mastaabisäästu, kuid mandaat, mis ignoreerib meeskonna tõelisi piiranguid, kasvatab varjutorustikke ja pahameelt, seega peab sillutatud tee olema piisavalt hea, et meeskonnad liituvad vabatahtlikult. Tooge inventuur, mitu erinevat torustikku täna olemas on, kuidas lipu loomist ja eemaldamist valitsetakse ning kui palju läbimisaeg ja auditikvaliteet teie parimate ja halvimate meeskondade vahel varieeruvad. Ettevõtte ja valitsuse keskkonnas lisage vastavuse nurk: ebajärjekindlad torustikud tähendavad, et ülesannete lahususe ja muudatuste kontrolli tõendeid tõestatakse igas meeskonnas erinevalt (või üldse mitte) ning üksik auditeeritud sillutatud tee poliitikaga koodina muudab selle meeskonna kaupa hasartmängust organisatsiooniliseks garantiiks. Kui keegi ei oma aegunud lippude eemaldamist, muudab kombinatoorne võlg lõpuks süsteemi testimatuks.

## Sektori vaade

**Idufirma.** Kiirus on ellujäämine, seega ostke oma torustik, mitte ehitage seda: ühendage pagasikupõhine arendus majutatud CI jooksjaga, kontrollige iga liitmist kiirete ühiktestide ja turbeskaneerimisega ning juurutage otse tootmisse majutatud funktsiooniliputeenuse taga. Jätke platvormimeeskond ja kohandatud tööriistad vahele; teie napim ressurss on inseneeria tähelepanu ja torustik, mida üks generalist saab hooldada, võidab keerulise, mida keegi parandada ei jõua. Jälgige nelja DORA mõõdikut lihtsal töölaual esimesest päevast, et õppida oma voogu varakult ja saaksite näidata investoritele, et tarnite iga päev ilma katki tegemata.

**Väikeettevõte.** Ilma pühendatud väljalaskeinseneri ja kitsa eelarvega käsitlege tarnet millegina, mille koostate hallatud teenustest, mitte süsteemina, mida mehitate: hallatud CI/CD, majutatud lipuvahend ja pilveplatvorm, mis käsitleb väljaviimist ja tagasipööramist teie eest. Vastake kiusatusele ehitada kohandatud torustiku taristut, mida te hooldada ei saa, ja hoidke tee piisavalt lihtne, et igaüks, kes on valves, saab sellest surve all aru. Eelistage tööriistu, mis teevad progressiivse tarne ja ühe klõpsuga tagasipööramise karbist kättesaadavaks, sest need on võimekused, mis muudavad hirmutava reedese juurutuse rutiinseks.

**Suurettevõte.** Põhiprobleem on järjepidevus paljude meeskondade vahel: toetatud sillutatud tee torustik automatiseeritud test-, turbe- ja poliitika-koodina väravatega, millega meeskonnad liituvad, mitte ei taasleiuta. Standardiseerige liides, et DORA ja SLO mõõdikud oleksid organisatsioonis võrreldavad, eelarvestage platvormivõimekus, mis sillutatud teed hooldab, selgesõnaliselt ning hallake funktsioonilippe ja läbimisaja regressioone valitsetud varadena, mitte meeskonna kaupa folkloorina. Valitsemine ja audit sõidavad kaasa automaatselt, kui iga muudatus voolab läbi sama versioonihaldusega, väravatega tee.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad torustikku, seega eelistage pidevat tarnet, mis peatub automatiseeritud edutamisväravas, mis jõustab ülesannete lahusust ja nõutud kinnitusi poliitikana koodina. Tehke torustik ise vastavuskontrolliks: iga muudatus kannab muutumatut auditijälge, mis rahuldab muudatuste kontrolli ja tegutsemisloa kohustusi ilma käsitsi rekonstrueerimiseta. Asendage suure tseremooniaga „suure pauguga“ väljalasked väikeste, tagasipööratavate, lahutatud muudatustega, et saaksite avalikku voogu ühes piirkonnas piloteerida, mõõta vea- ja lõpuleviimise määrasid ning minutitega tagasi pöörata, kui see halveneb.

## Näited

**Idufirma.** Kolme inseneri meeskond, mis tarnib B2B analüütikatööriista, alustab käsitsi juurutamisega reedeti pärastlõunal, mis tähendab hirmutavat väljalaset kord nädalas ja nädalavahetust hirmu. Pärastlõunaga ühendavad nad pagasikupõhise arenduse GitHub Actions torustikuga: kiired ühiktestid, linter ja turbeskaneerimine kontrollivad iga liitmist ning läbiv ehitus juurutatakse otse tootmisse LaunchDarkly lippude taga. Juurutuse sagedus hüppab nädalaselt mitu korda päevas ja kuna iga uus funktsioon tarnitakse pimedas ning lülitub esmalt sisse ühele sõbralikule kliendile, tabatakse katkine CSV eksport ja lülitatakse minutitega välja, selle asemel et saada esmaspäevaseks intsidendiks. Nad jälgivad nelja DORA mõõdikut lihtsal töölaual, et näidata investoritele, et meeskond tarnib iga päev ilma katki tegemata.

**Suurettevõte.** Globaalne kindlustaja koondab 40 meeskonda jagatud sillutatud tee torustikule (toetatud, eelintegreeritud vaiketööriistakomplekt, millega meeskonnad liituvad; peatükk 8.4): pagasikupõhine arendus, automatiseeritud test- ja turbeväravad ning kanaarilinnu juurutamine automaatse tagasipööramisega SLO rikkumisel. Juurutuse sagedus tõuseb kuust mitme korrani päevas; läbimisaeg langeb kuuelt nädalalt alla päeva; muudatuste ebaõnnestumise määr langeb, sest partiid on väikesed ja väravad automatiseeritud. Otsustavalt tarnitakse tootefunktsioonid nüüd lippude taga ja neid mõõdetakse kontrollide vastu, nii et kindlustaja saab seostada iga väljalaske selle mõjuga hinnapakkumise lõpuleviimise määrale, ühendades tarnetorustiku otse peatüki 11.1 avastuse poole võtmetulemustega.

**Riigisektor.** Avalik asutus asendab kvartaalsed „suure pauguga“ väljalasked (igaüks nädalavahetus käsitsi samme ja sage katkestuste allikas) pideva tarne torustikuga, mis peatub automatiseeritud edutamisväravas, mis jõustab ülesannete lahusust ja nõutud kinnitusi poliitikana koodina. Iga muudatus kannab muutumatut auditijälge, mis rahuldab asutuse muudatuste kontrolli ja ATO (authority to operate, tegutsemisluba) kohustusi (peatükk 4.6). Väljalasked muutuvad väikeseks, sageliks ja tagasipööratavaks; taastumisaeg langeb päevadelt minutitele; ja kuna juurutamine on väljalaskest lippude kaudu lahutatud, saab asutus piloteerida uut toetusvoogu ühes piirkonnas enne üleriigilist väljaviimist, mõõtes lõpuleviimise ja vea määrasid enne kohustumist.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Tarnetorustiku investeeringu tulu on tarkvaras üks kõige paremini tõendatud. Kiirem läbimisaeg ja kõrgem juurutuse sagedus tähendavad, et ideed jõuavad kasutajateni (ja hakkavad väärtust tagastama või saavad parandatud) varem. Madalam muudatuste ebaõnnestumise määr ja kiirem taastumine tähendavad vähem seisakuid, vähem tulekustutamist ning vähem maine- ja regulatiivset kahju. DORA uuring seob need võimekused parema äri- ja organisatsioonilise tulemuslikkusega, mitte ainult inseneeria mugavusega. Liituv efekt loeb: meeskond, kes tarnib ja õpib iga päev, itereerib 20–30× sagedamini kui see, kes tarnib kuus, ja see õppimiskiirus on toote eluea jooksul otsustav.

**[Omamise kogukulu](https://en.wikipedia.org/wiki/Total_cost_of_ownership)** osas nihutab automatiseerimine kulu püsivast käsitsi tüütust tööst ühekordse-pluss-hoolduse torustikuinvesteeringule. Käsitsi väljalase tarbib vanemate inseneride tunde iga kord, skaleerub halvasti ja toodab nõrku auditi tõendeid. Automatiseeritud torustik amortiseerib selle kulu, seejärel *vähendab* seda, kui maht kasvab, toodetes samal ajal pidevalt tugevamaid tõendeid. Tagasipööratavus alandab rikke enda kulu: kui iga muudatuse saab sekunditega tagasi pöörata, kuivab halva juurutuse oodatav kulu kokku, mis teeb kiiresti liikumise ratsionaalseks, mitte hoolimatuks.

Juhtumi esitamiseks juhtkonnale mõõtke praegune lähtetase nelja DORA mõõdikuga ja väljalaske kohta kulunud käsitsi tundidega, seejärel kvantifitseerige eemaldatud tüütu töö ja vältitud seisak. Kasutuselevõtu kulu on päris, nimelt torustiku inseneeria, testiinvesteering ja platvormi/sillutatud tee võimekus (peatükk 8.4), kuid *mitte*-investeerimise kulu makstakse pidevalt aeglases tagasisides, väljalaskepäeva riskis, inseneride läbipõlemises ja auditivalus. Otsustav argument on avastuse seos: kiire, mõõdetud tarnetorustik on see, mis teeb avastustorustiku valideeritud panused tootmises tegelikult testitavaks.

## Antimustrid ja lõksud

- **Väljundi, mitte tulemuse mõõtmine:** juurutuste arvu tähistamine, samal ajal kui sihtmõõdikud seisavad lamedalt.
- **Aeglased või tuikavad testikomplektid:** väravad, mida arendajad õpivad ignoreerima või mööduma.
- **Suure pauguga, harvad väljalasked:** suured partiid, mis on riskantsed, raskesti siluvad ja raskesti tagasipööratavad.
- **Juurutamine ja väljalase segi aetud:** funktsioonilippe pole, nii et iga juurutus on pöördumatu kasutajale nähtav panus.
- **Käsitsi väljalasketeater:** käsitsi käitatud kontrollnimekirjad, mis on aeglased, ebajärjekindlad ja halvasti auditeeritud.
- **Automatiseeritud torustik, jälgitavust pole:** kiire tarnimine ilma võimeta regressioone tuvastada või diagnoosida.
- **Funktsioonilipuvõlg:** lippe iial ei eemaldata, kuhjudes testimatuks kombinatoorseks keerukuseks.
- **DORA mõõdikutega manipuleerimine:** juurutuste tükeldamine sageduse täitmiseks voo parandamise asemel.
- **Tagasisidetsüklit pole:** tulemusi iial ei mõõdeta, nii et tarne iial järgmist avastustsüklit ei informeeri.

## Küpsusmudel

- **Tase 1, algatamine:** Käsitsi, harvad, suure tseremooniaga väljalasked; testimine enamasti käsitsi ja käsitsi käitatud; edu mõõdetakse kui „see tarniti“; tagasipööramised on valusad ja improviseeritud; jagatud arusaama, kuidas tarne peaks töötama, pole.
- **Tase 2, arendamine:** Mõned meeskonnad seavad üles CI automatiseeritud ehituste ja mõne testiga; väljalasked on ajastatud; põhiseire on olemas; praktikad varieeruvad meeskonniti ja DORA mõõdikuid veel ei jälgita, seega on tarne taskutes parem, kuid organisatsioonis ebajärjekindel.
- **Tase 3, standardimine:** Dokumenteeritud sillutatud tee torustik on jõustatud organisatsiooni ulatuses: pidev tarne automatiseeritud test- ja turbeväravatega, progressiivne juurutamine tagasipööramisega ja ülesannete lahusus jõustatud poliitikana koodina. Torustik annab muutumatu auditijälje ja iga meeskond järgib sama versioonihaldusega teed, mitte kohandatud teed.
- **Tase 4, juhtimine:** Torustikku mõõdetakse ja kontrollitakse lähtetasemete vastu. Nelja DORA mõõdikut (juurutuse sagedus, läbimisaeg, muudatuste ebaõnnestumise määr, taastumisaeg), SLO saavutamist, veaeelarve põlemist ja voomõõdikuid, nagu tsükliaeg ja pooleli olev töö, jälgitakse sihtide vastu ning väravad ja tagasipööramised käivituvad mõõdetud läviväärtustel, mitte otsustusvõimel. Lipuvõlga, tuikavate testide määrasid ja läbimisaja regressioone jälgitakse ning iga mine/ära mine otsus tehakse tõenditel.
- **Tase 5, orkestreerimine:** Tarnet täiustatakse pidevalt ja see on lõimitud avastuse ja riskiplaneerimisega. Pidev juurutamine töötab seal, kus sobiv, progressiivse tarne ja automatiseeritud tagasipööramisega; funktsioonid tarnitakse mõõdetud eksperimentidena, mille tulemusmõõdikud looopivad tagasi järgmisse panuste vooru; eliit-DORA tulemuslikkust säilitatakse meeskondade vahel sillutatud tee kaudu; ning organisatsioon kohanduvalt häälestab väravaid, läviväärtusi ja võimekust ümber, kui koormus, risk ja tootesegu nihkuvad.

## Arutelumõtted

1. Millised on teie praegused neli DORA mõõdikut ja kus on suurim kitsaskoht teie commit'ist tootmiseni voos?
2. Kas suudate täna juurutamist väljalaskest eraldada? Kui ei, mida muudaksid funktsioonilipud teie riskis?
3. Kui kaua teie testikomplekt aega võtab ja kas arendajad usaldavad seda piisavalt, et seda mitte mööda minna?
4. Kui tarnisite oma viimase funktsiooni, kas mõõtsite, kas see liigutas mõõdikut, mida see pidi liigutama?
5. Reguleeritud kontekstis, kas teie muudatuste kontroll aeglustab tarnet *või* jõustatakse seda automaatselt läbi torustiku?
6. Millised teie koodibaasi funktsioonilipud oleks pidanud kuid tagasi eemaldama?

## Põhijäreldused

- Tarnetorustik muudab valideeritud ideed töötavaks, mõõdetud tarkvaraks ja söödab tulemused tagasi avastusse (peatükk 11.1).
- Automatiseerige kogu tee: kiired **testiväravad**, **CI/CD** ja **taristu koodina**, torustik kui tõeallikas.
- **Eraldage juurutamine väljalaskest** ja kasutage progressiivseid strateegiaid (lipud, kanaarilind, sinine-roheline) automatiseeritud tagasipööramisega.
- Mõõtke kolmel tasemel: **DORA/voo** mõõdikud, **usaldusväärsus/SLO-d** ja **äri-/kasutajatulemused**.
- Kiirus ja stabiilsus on **täiendid**, mitte kompromissid: praktikad, mis toovad ühe, toovad ka teise.
- Torustik on ka **vastavuskontroll**: automatiseerimine annab muutumatu, pideva auditijälje.
- ROI on kiire, hästi tõendatud (DORA) ja liituv; mitte-investeerimise peamine kulu makstakse pidevalt.

## Viited ja lisalugemine

- *Accelerate: The Science of Lean Software and DevOps*, Nicole Forsgren, Jez Humble, Gene Kim (DORA mõõdikud ja tõendid).
- *Continuous Delivery*, Jez Humble ja David Farley (alustekst).
- *The DevOps Handbook*, Kim, Humble, Debois, Willis.
- *The Phoenix Project*, Gene Kim, Kevin Behr, George Spafford (jutustus voost).
- *Site Reliability Engineering*, Beyer, Jones, Petoff, Murphy, toim. (SLI-d/SLO-d, veaeelarved).
- *Team Topologies*, Matthew Skelton ja Manuel Pais (sillutatud teed ja tarnemeeskonna disain).
- *Feature Flags / progressive delivery*, Pete Hodgsoni ja LaunchDarkly/Split kogukondade kirjutised.
- Google DORA, *Accelerate State of DevOps* aruanded (iga-aastased).
- Kim, Gene, *The Unicorn Project* (arendajakogemuse vaade voole).
- Reinertsen, Donald, *The Principles of Product Development Flow* (partii suurus, järjekorrad, voo majandus).
