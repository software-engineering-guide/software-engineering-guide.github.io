# 10.6 Projektijuhtimine

## Ülevaade ja motivatsioon

[Projektijuhtimine](https://en.wikipedia.org/wiki/Project_management) on distsipliin, mis muudab kavatsuse piirangute all tarnitud tulemusteks. Koordineerite inimesi, skoopi, ajakava, kulu, riski ja kvaliteeti nii, et töö tegelikult lõpeb ja tarnib väärtust. Tarkvaras suhtutakse sellesse sageli kahtlusega, seostades seda raskete plaanide ja [Gantti diagrammidega](https://en.wikipedia.org/wiki/Gantt_chart), mida tegelikkus ignoreerib. Kuid aluseks olev vajadus ei kao iial. Keegi peab hoolitsema, et õige töö toimuks õiges järjekorras, sõltuvusi hallataks, riskid ilmneksid vara ja [sidusrühmad](https://en.wikipedia.org/wiki/Project_stakeholder) teaksid, mida oodata. Küsimus ei ole *kas* projekte juhtida, vaid *kui kergelt ja kohanduvalt* seda teha, täites samal ajal oma kohustusi.

Miks seda selgesõnaliselt käsitleda? Tarkvaraprojektid ebaõnnestuvad murettekitava sagedusega ja ebaõnnestuvad palju sagedamini juhtimispõhjustel kui puhtalt tehnilistel: ebaselge skoop, haldamata sõltuvused, käsitlemata risk, puuduvad sidusrühmad ja täpsete pikaajaliste hinnangute fantaasia. Suured programmid on eriti haavatavad: paljude meeskondade, tarnijate ja mitme kvartali horisontidega liituvad väikesed koordineerimisvead. Hea projektijuhtimine on suuresti praktika, kuidas anda kohustusi ausalt, jaotada tööd mõistlikult ja luua kiiret tagasisidet, et probleemid ilmneksid siis, kui neid on veel odav parandada.

Ettevõtte ja valitsuse kontekstid tõstavad panuseid ja muudavad piiranguid. Ettevõtted haldavad põimuvate algatuste portfelle strateegia ja eelarvetsüklite vastu (peatükk 10.1). Valitsused lisavad hankereeglid, mitmeaastased assigneeringud, töövõtjate haldamise ja avaliku vastutuse. Seal on ajalooline vaikeväärtus (suured, fikseeritud skoobiga [koskmudeli](https://en.wikipedia.org/wiki/Waterfall_model) lepingud) pika kirje kallitest, nähtavatest ebaõnnestumistest. See peatükk katab alused, mis kehtivad üle ennustavate, kohanduvate ja hübriidsete lähenemiste. Peatükk 10.7 (Agiilne) läheb sügavale kohanduva tarne juurde ja peatükk 10.1 katab portfelli- ja programmijuhtimise üksiku projekti kohal.

## Põhiprintsiibid

- **Juhtige tulemusi, mitte tegevust.** Valmis tähendab tarnitud väärtust, mitte suletud ülesandeid.
- **Jaotage ja järjestage.** Väike, järjestatud, sõltuvusi arvestav töö võidab suure paugu plaane.
- **Hinnangud on vahemikud, mitte lubadused.** Edastage ebakindlust ausalt.
- **Tooge risk esile varakult ja pidevalt.** Odavaim probleem on see, mis tabatakse esimesena.
- **Sobitage meetod tööga.** Ennustav, kohanduv või hübriidne: sobitage ebakindluse ja piirangutega.
- **Tehke staatus läbipaistvaks.** Nähtav voog võidab rahustavad aruanded.
- **Sidusrühmad on osa meeskonnast.** Kliendi puudumine on projektirisk.

## Soovitused

### Valige ennustav, kohanduv või hübriidne tahtlikult

Universaalselt õiget tarnemudelit pole; on sobivus meetodi ja konteksti vahel:

- **Ennustav (plaanipõhine, „koskmudel“):** skoop fikseeritud ette, seejärel tuletatakse ajakava ja kulu. Sobib tööle, millel on tõeliselt stabiilsed, hästi mõistetud nõuded ja kõvad välised piirangud (regulatiivne sertifitseerimine, füüsiline integratsioon). Selle rikkeviis on teeselda, et tarkvaranõuded on stabiilsed, kui need ei ole.
- **Kohanduv ([agiilne](https://en.wikipedia.org/wiki/Agile_software_development)):** skoop paindub; aeg ja kulu on fikseeritud lühikestes iteratsioonides, mis tarnivad töötavat tarkvara ja neelavad õppimist. Sobib enamikule toote- ja digiteenuse tööle, kus nõuded avastatakse (peatükid 11.1, 10.7).
- **Hübriidne:** kohanduv tuum ennustava valitsemiskesta sees, levinud ja sageli õige ettevõttes ja valitsuses, kus rahastus, vastavus ja lepingute sõlmimine nõuavad vahe-eesmärke ja auditit, samal ajal kui tarne saab kasu iteratsioonist.

Raamistikud nagu [PMBOK](https://en.wikipedia.org/wiki/Project_Management_Body_of_Knowledge) (Project Management Body of Knowledge, [Project Management Institute](https://en.wikipedia.org/wiki/Project_Management_Institute)'ilt) ja [PRINCE2](https://en.wikipedia.org/wiki/PRINCE2) (PRojects IN Controlled Environments) kodifitseerivad ennustavat ja hübriidset praktikat. Mõte on laenata nende distsipliini (rollid, risk, etapivärvad), importimata tseremooniat, mida töö ei vaja.

### Hallake skoopi kolmikpiirangu vastu

Skoop, ajakava ja kulu liiguvad koos, piiratud kvaliteediga: klassikaline [„raudne kolmnurk“](https://en.wikipedia.org/wiki/Project_management_triangle). Te ei saa fikseerida kõiki kolme ja lisada skoopi tasuta. Midagi annab järele ning teisiti teeselda on viis, kuidas [surmamarsid](https://en.wikipedia.org/wiki/Death_march_(project_management)) algavad. Tehke kompromissid selgeks ja otsustage, *milline* muutuja paindub. Kohanduvad meetodid fikseerivad aja ja kulu ning painutavad skoopi. Fikseeritud hinnaga lepingud fikseerivad skoobi ja kulu ning tegelikkuses painutavad kvaliteeti või ajakava, kui te neid ei halda. Kontrollige [skoobi roomamist](https://en.wikipedia.org/wiki/Scope_creep) kerge muudatusprotsessiga (peatükk 12.3) ja eelistage *väärtusliku tuumani kärpimist* kõige edasilükkamisele.

### Hinnake ausalt, vahemikes ja prognoosige uuesti

Hindamine on koht, kus projektid kõige sagedamini iseendale valetavad. Käsitlege hinnanguid tõenäosuslike vahemikena, mitte üksikute numbritena, ja laiendage neid kaugete, halvasti mõistetud tööde jaoks (["ebakindluse koonus"](https://en.wikipedia.org/wiki/Cone_of_Uncertainty)). Eelistage suhtelisi ja empiirilisi meetodeid: ajalooline läbilaskevõime ja tsükliaeg (peatükid 11.2, 11.3) prognoosivad paremini kui kangelaslikud alt-üles oletused. Kus saate, asendage hindamine *mõõtmisega*. Meeskond, kes sulgeb 8 asja nädalas, vajab 40 asja jaoks umbes 5 nädalat, sõltumata lugude punktidest ([Little'i seadus](https://en.wikipedia.org/wiki/Little%27s_law) jälle: läbilaskevõime ja pooleli olev töö, mitte hinnangud, seavad tarneaja). Prognoosige pidevalt uuesti, kui tegelikkus saabub. Plaani, mis iial ei muutu, ei hallata.

### Hallake sõltuvusi ja kriitilist rada

Skaalal ei ole domineeriv risk harva ühe meeskonna kiirus. See on *sõltuvused meeskondade ja tarnijate vahel*. Kaardistage need selgesõnaliselt, tuvastage [kriitiline rada](https://en.wikipedia.org/wiki/Critical_path_method) (jada, mis määrab varaseima lõpu) ja ründage pikimaid ning riskantseimaid sõltuvusi esimesena. Vähendage seotust, kus saate (eemaldatud sõltuvus on väärt rohkem kui jälgitud sõltuvus) ja kasutage selgeid liideseid ning lepinguid, et meeskonnad saaksid paralleelselt edasi liikuda (peatükid 1.2, 2.3). Meeskondadevaheliste programmide puhul võidab regulaarne sõltuvuste ja riski sünkroniseerimine aruande, mida keegi ei loe.

### Käitage elavat riskiregistrit

Riskijuhtimine on kõrgeima hoovaga projektijuhtimise tegevus ja kõige sagedamini vahele jäetud. Hoidke lihtsat, elavat **[riskiregistrit](https://en.wikipedia.org/wiki/Risk_register)**: iga risk oma tõenäosuse, mõju, omaniku ja leevendamise või hädaolukorra plaaniga (peatükk 12.3). Vaadake seda regulaarselt üle, pensionistage riskid, mis on möödunud, ja lisage uusi, kui need tekivad. Eristage riske (võivad juhtuda) probleemidest (juba toimuvad) ja otsustest (peatükk 1.6). Eesmärk ei ole dokument. See on harjumus ette vaadata, nii et ootate probleeme ette, mitte ei avasta neid tähtajal.

### Kaasake sidusrühmi ja suhelge läbipaistvalt

Enamik „üllatusi“ projektirikkeid oli varakult nähtav kellelegi, keda ei kuulatud. Tuvastage sidusrühmad, mõistke nende muresid ja hoidke neid tõeliselt kaasatuna. Kliendi puudumine on ise tipprisk. Suhelge staatust *läbipaistva voo* (nähtavad tahvlid, kogunemisdiagrammid, demonstreeritud töötav tarkvara) kaudu, mitte roheline-kollane-punane aruannetega, mis premeerivad optimismi. Eskaleerige ausalt ja vara. Hästi juhitud projekt paneb halvad uudised kiiresti liikuma.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| **Ennustav / koskmudel** | Ennustatav skoop ja kulu; lepingu- ja auditisõbralik | Halb sobivus ebakindlate nõuetega; hiline tagasiside; suure paugu risk |
| **Kohanduv / agiilne** | Kiire tagasiside; neelab muutust; varane väärtus | Raskem fikseerida skoopi/kulu ette; vajab kaasatud klienti |
| **Hübriidne** | Iteratsioon valitsemise sees; sobib ettevõttele/valitsusele | Pinge tempode vahel; võib pärida mõlema üldkulud |
| **Üksikasjalikud ette hinnangud** | Mugavus planeerijatele ja rahastajatele | Täpselt vale; kallis toota; vananevad kiiresti |
| **Empiiriline prognoosimine (voomõõdikud)** | Maandatud, iseparanev | Vajab ajalugu ja distsipliini; näib vähem „kindel“ |
| **Raske risk-/protsessitseremoonia** | Põhjalik; hea kõrge panusega programmidele | Aeglustab väikeseid meeskondi; võib muutuda märkeruudu täitmiseks |

Keskne pinge on **ennustatavus versus kohanemisvõime**. Rahastajad, lepingud ja auditid tahavad kindlaid kohustusi. Ebakindel tarkvaratöö vajab ruumi õppimiseks. Lahendage see nii, nagu Agiilne (peatükk 10.7): kohustuge kindlalt tulemuste ja tähtaegade osas, lastes skoobil painduda, ning kasutage hübriidset valitsemist järelevalve rahuldamiseks tarnet külmutamata.

## Küsimused meeskonnaga arutamiseks

1. **Kuidas mähite kohanduvad tarnemeeskonnad ennustavasse valitsemiskesta, pärimata mõlema üldkulu?** Hübriid on levinud ja sageli õige ettevõttes ja valitsuses, kus rahastustsüklid, vastavus ja lepingute sõlmimine nõuavad vahe-eesmärke ja auditit, samal ajal kui tarne saab kasu iteratsioonist. Risk on päris: halvasti kavandatud hübriid pärib korraga koskmudeli raske dokumentatsiooni ja agiilse tseremooniad ning meeskonnad tunnevad kahe tempo omavahelist võitlust. Tooge tõendid: kaardistage, kuhu teie rahastusväravad, vastavuse kontrollpunktid ja lepingu vahe-eesmärgid tegelikult langevad, ning kontrollige, kas igaüks nõuab dokumenti, mida tarnetöö muidu ei tooda. Vastus peaks laskma iteratsioonil rahuldada järelevalvet, mitte sellega võidelda, söötes demonstreeritud töötavaid järke ja elavat riskiregistrit valitsemisrütmi, mitte peatudes eraldi aruannete koostamiseks. Laenake raamistiku nagu PRINCE2 distsipliini, importimata tseremooniat, mida töö ei vaja.

2. **Kas teie projekti staatus on läbipaistev voog või roheline-kollane-punane aruanded, mis premeerivad optimismi?** Enamik üllatusrikkeid oli varakult nähtav kellelegi, keda ei kuulatud, ja arbuusi staatus (väljast roheline, seest punane) on viis, kuidas ausad halvad uudised jäävad tähtajani maetuks. Asendage rahustavad aruanded nähtavate tahvlite, kogunemisdiagrammide ja demonstreeritud töötava tarkvaraga ning tehke vara eskaleerimine turvaliseks teoks, mitte karjääririsk. Tooge tõendid: vaadake oma viimast probleemset projekti ja küsige, millal esimene hoiatusmärk oli olemas versus millal juhtkond sellest kuulis. Kliendi puudumine on ise tipprisk, seega kontrollige, kas kaasatud sidusrühm on tõeliselt ahelas või ehitate enesekindlalt vale suunas. Hästi juhitud projekt paneb halvad uudised kiiresti liikuma ja parandus on sama palju kultuuriline kui tööriistapõhine.

3. **Kas teate minimaalset väärtuslikku tuuma, milleni te kärbiksite, kui ajakava ja kulu lõpetaksid liikumise?** Skoop, ajakava ja kulu liiguvad koos, piiratud kvaliteediga, ja kui rahastajad fikseerivad kõik kolm, muutub kvaliteet vaikseks vabastusklapiks ja surmamarsid algavad. Kohanduvad meetodid fikseerivad aja ja kulu ning painutavad skoopi, mis töötab ainult siis, kui olete juba otsustanud, milline viil tarnib päris väärtust ja millised funktsioonid on läbiräägitavad. Tooge tõendid: kas oma praeguse väljalaske jaoks oskate nimetada tuuma, mis peab tarnitama, ja nimekirja, mida kärbiksite esimesena, või käsitletakse iga funktsiooni vaikselt kohustuslikuna? Vastus peaks laskma teil kärpida väärtusliku tuumani, mitte lükata kõike edasi, ja see peaks olema lahendatud enne surve saabumist, mitte improviseeritud tähtajal. Kontrollige ülejäänut kerge muudatusprotsessiga, et skoobi roomamine ei sööks marginaali, millele lootsite.

4. **Milline meeskondadevaheline sõltuvus on teie kriitilisel real praegu ja kes omab selle eemaldamist või riski vähendamist?** Skaalal ei ole domineeriv oht harva ühe meeskonna kiirus; see on sõltuvuste jada meeskondade ja tarnijate vahel, mis seab varaseima võimaliku lõpu. Kui keegi ei oska nimetada praegust kriitilise raja sõltuvust, haldate kohalikku edenemist, samal ajal kui see, mis tegelikult teie kuupäeva juhib, triivib jälgimata. Tooge tõendid: sõltuvuskaart, mis näitab, millised üleandmised millistele toidavad, kus jookseb pikim ahel ja millised lülid on veel ehitamata või lepingu poolest blokeeritud, pluss nimetatud omanik iga riskantse lüli jaoks. Eesmärk on rünnata pikimaid ja riskantseimaid sõltuvusi esimesena ning eemaldada seotust, kus saate, sest kustutatud sõltuvus on väärt rohkem kui jälgitud sõltuvus. Ettevõtte ja valitsuse programmides ületavad raskeimad lülid sageli tarnija või asutuse piire, seega nimetage vastutav omanik mõlemal poolel ja kinnitage, et leping lubab neil tegutseda, muidu jääb sõltuvus lahendamata, kuni see muutub avalikuks viivituseks.

5. **Kuidas prognoosite uuesti, kui tegelikkus saabub, ja kui kiiresti muutub libisemine nähtavaks inimestele, kes tööd rahastavad?** Plaani, mis iial ei muutu, ei hallata; seda kaitstakse, ja üksiku numbriga kuupäev, mida kaitstakse üle tõendite, on viis, kuidas projektid vaikuses libisevad kuni tähtajani. Asendage hindamine mõõtmisega, kus saate, prognoosides ajaloolise läbilaskevõime ja tsükliaja põhjal, mitte kangelaslike alt-üles oletuste põhjal, ning laiendage vahemikku kaugete, halvasti mõistetud tööde jaoks. Tooge tõendid: teie tegelik iganädalane lõpetamise määr, praegune mahajäämuse suurus ja neist tulenev prognoositud lõpp, võrreldes kuupäevaga, mida juhtkond praegu usub. Vastus peaks andma rahastajatele ausa, kitsenava projektsiooni, mida nad iga tsükkel näevad, mitte fikseeritud kuupäeva, mis peab kuni kokku kukub. Valitsuses ja muudes assigneeringutega seotud seadetes lubab varakult esile tulev libisemisprognoos skoopi muuta või lähtetaset uuendada reeglite piires, samal ajal kui peidetud libisemine muutub järelevalverikkeks ja pealkirjaks.

6. **Mis on kõige kergem protsess, mis ikka täidab teie tõelisi kohustusi, ja kus on tseremoonia riski vähendamisest lahti rebenenud?** Nii alajuhtimisel kui ülejuhtimisel on päris kulu: kaos, ümbertegemine ja märkamata sõltuvused ühel pool ning märkeruudu täitmine, mis aeglustab tarnet riski vähendamata, teisel pool. Pinge on, et audit, vastavus ja lepingutingimused kehtestavad päris nõuded, ometi kipuvad meeskonnad hoidma iga rituaali kaua pärast seda, kui see lõpetas oma koha teenimise. Tooge tõendid: iga korduva aruande, värava ja koosoleku puhul nimetage konkreetne kohustus või risk, mida see käsitleb, ja märkige kõik, mida keegi kummagi külge jälgida ei oska. Vastus peaks laskma teil pensionistada tseremoonia, mis toodab ainult kinnitust, säilitades samal ajal artefaktid, mis rahuldavad päris audiitorit või rahastajat. Ettevõtte ja valitsuse kontekstides kaardistage iga tseremoonia nimetatud assigneeringu, hanke või regulatiivse reegliga, mida see teenindab, et saaksite kaitsta ülejäänu kärpimist järelevalve ees, mitte arvata, mida vastavus nõuab.

## Sektori vaade

**Idufirma.** Juhtige peaaegu ilma tseremooniata, kuid päris distsipliiniga. Jaotage väljalase väikesteks järjestatud viiludeks, kohustuge käivituskuupäeva osas, lastes skoobil painduda väärtusliku tuumani, ja pakkuge asutajatele vahemikku üksiku kuupäeva asemel, prognoosides igal nädalal uuesti selle põhjal, mitu viilu te tegelikult sulgete. Kümnerealine riskiregister jagatud dokumendis, mis nimetab ühe sõltuvuse, mis võiks kuupäeva uputada, omaniku ja varuplaaniga, on väärt rohkem kui ükski tööriist, sest teie napim ressurss on tähelepanu ja hilja märgatud libisemine võib ettevõtte lõpetada.

**Väikeettevõte.** Teil pole projektijuhti ja vähe varu, seega toetuge tööriistadele, mida te juba käitate, mitte seadke üles valitsemiskontorit. Jälgige tööd ühel nähtaval tahvlil, hoidke lühikest elavat riskiloendit ja eelistage ajakava- või piletitoote ostmist protsessi nullist ehitamisele. Otsustage ette, milline üksik funktsioon peab tarnitama, et väljalase oleks tegemist väärt, sest kui ajakava pingestub, pole teil vabu inimesi skoobi üle hetkes läbirääkimiseks.

**Suurettevõte.** Probleem on koordineerimine paljude meeskondade, tarnijate ja rahastustsüklite üle. Mähkige kohanduvad meeskonnad ennustavasse valitsemiskesta, söötke demonstreeritud järke ja elavat riskiregistrit vahe-eesmärkide rütmi, mitte koostage eraldi aruandeid, ning hoidke meeskondadevahelist sõltuvuskaarti, et kriitilist rada hallataks, mitte ei avastataks. Standardiseerige vahemikupõhised, empiiriliselt uuesti prognoositud hinnangud üle portfelli, et juhtkond võrdleb projekte ausate, kitsenevate projektsioonide, mitte optimistlike fikseeritud kuupäevade põhjal.

**Riigisektor.** Hankereeglid, mitmeaastased assigneeringud ja avalik vastutus kujundavad iga valikut. Eelistage modulaarseid, tulemuspõhiseid järke, mis tarnitakse kohanduvalt valitsemisraamistiku all, mis rahuldab assigneeringuid ja järelevalvet, ühe fikseeritud hinnaga, fikseeritud skoobiga koskmudeli lepingu asemel kauge kasutuselevõtuga. Elav riskiregister ja läbipaistvad, demonstreeritud järgud annavad audiitoritele ja seadusandjatele päris nähtavuse, ja skoobi painutamine väärtusliku tuumani fikseeritud rahastuse sees lubab teil tarnida kasuliku võimekuse vara, mitte riskida kõigega ühe kuupäeva peale.

## Näited

**Idufirma.** Seitsme inimesega idufirma, kes kiirustab oma esimest tasulist toodet tarnima, juhib projekti peaaegu ilma tseremooniata, kuid päris distsipliiniga. See jaotab väljalaske väikesteks järjestatud viiludeks, kohustub käivituskuupäeva osas, lastes skoobil painduda väärtusliku tuumani, mitte lubades iga funktsiooni, ning pakub asutajatele vahemikku üksiku kuupäeva asemel, prognoosides igal nädalal uuesti selle põhjal, mitu viilu meeskond tegelikult sulgeb. Kümnerealine riskiregister jagatud dokumendis nimetab ühe sõltuvuse, mis võiks kuupäeva uputada, lõpetamata makseintegratsiooni, omaniku ja varuplaaniga, nii et suurimat ohtu jälgitakse, mitte ei avastata tähtajal.

**Suurettevõte.** Pank, mis asendab oma laenualgatusplatvormi, käitab hübriidprogrammi: ennustav kest kvartaalsete rahastuse vahe-eesmärkide ja vastavusväravatega, mähkides kohanduvaid meeskondi, mis tarnivad töötavaid järke iga kahe nädala tagant. Meeskondadevaheline sõltuvuskaart paljastab, et jagatud identiteediteenus on kriitilisel real. Seega järjestab programm selle esimeseks ja vähendab selle riski, vältides hilist kaskaadi. Hinnangud väljendatakse vahemikena ja prognoositakse igakuiselt uuesti tegeliku läbilaskevõime põhjal, nii et juhtkond näeb ausat, kitsenevat projektsiooni, mitte fikseeritud kuupäeva, mis vaikselt libiseb.

**Riigisektor.** Asutus loobub ühest fikseeritud hinnaga, fikseeritud skoobiga koskmudeli lepingust (muster, mis on mitme avaliku ebaõnnestumise taga) modulaarse hanke kasuks: väiksemad, tulemuspõhised järgud, mis tarnitakse kohanduvalt valitsemisraamistiku all, mis rahuldab assigneeringuid ja järelevalvet. Elav riskiregister ja läbipaistvad, demonstreeritud järgud annavad audiitoritele ja seadusandjatele päris nähtavuse. Kuna skoop paindub väärtusliku tuumani fikseeritud rahastuse sees, saab programm tarnida kasuliku võimekuse vara, mitte riskida kõigega ühe kauge kasutuselevõtu peale (peatükid 10.1, 10.3).

## Ärikaalutlused: motivatsioon, ROI ja TCO

Hea projektijuhtimise tulu domineerib **vältitud ebaõnnestumine**. Suured tarkvaraprojektid on palju tõenäolisemalt hilinenud, eelarvet ületanud või tühistatud kui algset fikseeritud plaani täitnud ja kaotused on tohutud: uppunud kulu, pluss kaotatud väärtus, pluss valitsuses avalik ja poliitiline kahju. Siinsed distsipliinid (aus hindamine, sõltuvuste haldamine, varajane riskitöö, kaasatud sidusrühmad ja kohanduv skoop) on täpselt need, mis viivad projekti ebaõnnestumise kõverast eemale. Isegi tagasihoidlik vähendus suure ületamise või tühistamise tõenäosuses ületab projekti hea juhtimise kulu.

**Omamise kogukulu** osas alandab kerge, kohanduv juhtimine kulu töö eluea jooksul. Kiire tagasiside tabab kalleid vigu vara. Järkjärguline tarne hakkab väärtust tagasi tooma varem, mis parandab ROI ajastust. Läbipaistev voog vähendab aruandluse üldkulu, mida raske valitsemine kehtestab. Nii *ala*juhtimisel (kaos, ümbertegemine, märkamata sõltuvused) kui *üle*juhtimisel (tseremoonia, mis aeglustab tarnet) on päris kulu. Eesmärk on kõige kergem protsess, mis täidab teie tegelikke kohustusi. Esitage juhtumit juhtkonnale, kontrastides hiljutise probleemse projekti täielikult koormatud kulu riskiregistri, sõltuvuskaardi ja aus vahemikupõhise prognoosi peaaegu nullkuluga.

## Antimustrid ja lõksud

- **Kõik fikseeritud plaanid:** skoop, ajakava ja kulu kõik lukustatud, kvaliteet vaikse vabastusklapina.
- **Hinnangud lubadustena:** üksiku numbriga kuupäevi käsitletakse kohustustena ja kaitstakse üle tõendite.
- **Sõltuvuste ignoreerimine:** iga meeskonna kiiruse haldamine, samal ajal kui meeskondadevaheline kriitiline rada libiseb.
- **Riskiregistri teater:** dokument, mis luuakse üks kord ja iial uuesti ei vaadata.
- **Arbuusi staatus:** väljast roheline, seest punane; optimismi premeeritakse ausa asemel.
- **Puuduv klient:** kaasatud sidusrühma pole, seega ehitatakse vale asi enesekindlalt.
- **Suure paugu tarne:** kõik integreeritakse ja lastakse välja lõpus, maksimeerides riski (vastandada peatükiga 11.2).
- **Protsess protsessi enda pärast:** tseremoonia ja aruanded, mis tarbivad pingutust riski vähendamata.

## Küpsusmudel

- **Tase 1 (algatamine):** Projektid jooksevad kangelastegudel ja lootusel; skoopi, riski ja sõltuvusi hallatakse ad hoc, kui üldse; hinnangud on üksikud numbrid, mida kaitstakse üle tõendite; üllatused saabuvad tähtajal.
- **Tase 2 (arendamine):** Põhiplaneerimine, staatuseraportid ja riskiloend on olemas mõnel projektil, kuid mitte teistel; tarnemeetod valitakse harjumuse, mitte sobivuse järgi; hindamine ja sõltuvuste jälgimine varieeruvad meeskonniti, nii et praktika on organisatsioonis ebajärjekindel.
- **Tase 3 (standardimine):** Dokumenteeritud lähenemine on jõustatud organisatsiooni ulatuses: tarnemeetod valitakse töö järgi, skoopi hallatakse kolmikpiirangu vastu, elav riskiregister ja sõltuvuskaart on oodatud igal projektil ning hinnangud on vahemikupõhised ja prognoositakse uuesti kaasatud sidusrühmadega.
- **Tase 4 (juhtimine):** Tarnet mõõdetakse ja kontrollitakse lähtetasemete vastu. Läbilaskevõimet, tsükliaega, prognoosi täpsust, sõltuvuse ja riski sulgemise määrasid ning ajakava ja kulu hälvet jälgitakse projekti kaupa ja koondatakse üle portfelli; projektsioonid on empiirilised ja kitsenevad; libisemised ilmnevad vara ja käivitavad skoobi muutmise või lähtetaseme uuendamise tõendite, mitte optimismi põhjal.
- **Tase 5 (orkestreerimine):** Projektijuhtimine on lõimitud portfelli, rahastuse ja riskiplaneerimisega ning pidevalt täiustatud. Hübriidne valitsemine rahuldab järelevalvet tarnet aeglustamata, meeskondadevahelisi ja tarnijatevahelisi sõltuvusi hallatakse ennetavalt, tagasivaated toidavad mõõdetud muutust praktikasse ning organisatsioon kohandab oma meetodeid ja tasakaalustab tööd ümber, kui piirangud ja prioriteedid nihkuvad.

## Arutelumõtted

1. Millist tarnemeetodit (ennustav, kohanduv, hübriidne) iga teie praegune algatus tegelikult vajab ja kas see vastab sellele, mida kasutate?
2. Kui viimati kohustusite kuupäeva osas, kas see oli vahemik või üksik number ja kuidas see ootusi kujundas?
3. Milline on teie meeskondade vahel praegu kriitilise raja sõltuvus ja kes omab selle riski vähendamist?
4. Kas teie riskiregister on elav harjumus või ühekordne dokument?
5. Kus kvaliteet vaikselt survet neelab, kui skoop, ajakava ja kulu on kõik fikseeritud?
6. Kuidas teie prognoosid muutuksid, kui asendaksite hindamise mõõdetud läbilaskevõimega?

## Põhijäreldused

- Projektijuhtimine muudab kavatsuse tarnitud tulemusteks skoobi-ajakava-kulu-kvaliteedi piirangu all.
- **Sobitage meetod tööga:** ennustav, kohanduv või hübriidne, ja eelistage hübriidset valitsemist ettevõttes/valitsuses.
- Käsitlege **hinnanguid vahemikena**, prognoosige uuesti **empiiriliste voomõõdikute** põhjal ja ärge laske üksiku numbriga kuupäevadel muutuda valedeks.
- **Sõltuvused ja risk** on skaalal domineerivad rikkeviisid: kaardistage ja hallake mõlemat pidevalt.
- Hoidke **sidusrühmad kaasatud** ja staatus **läbipaistev**; pange halvad uudised kiiresti liikuma.
- ROI on vältitud ebaõnnestumine; kõige kergem protsess, mis täidab teie kohustusi, võidab. Vt peatükke 10.7 (Agiilne), 10.1 (portfelli- ja programmijuhtimine), 11.2 (tarne) ja 11.3 (järjekorrateooria).

## Viited ja lisalugemine

- Project Management Institute, *A Guide to the Project Management Body of Knowledge (PMBOK Guide)*.
- AXELOS, *Managing Successful Projects with PRINCE2*.
- Frederick Brooks, *The Mythical Man-Month* (miks inimeste lisamine hilinenud projektile teeb selle veel hilisemaks).
- Tom DeMarco ja Timothy Lister, *Peopleware* ja *Waltzing with Bears* (riskijuhtimine).
- Steve McConnell, *Software Estimation: Demystifying the Black Art*.
- Daniel Vacanti, *Actionable Agile Metrics for Predictability* (empiiriline prognoosimine).
- Standish Group, *CHAOS Report* (tarkvaraprojektide tulemused, lugege kriitiliselt).
- U.S. Digital Service, *Digital Services Playbook*; UK Government, *Government Service Standard* (kaasaegne avaliku sektori tarne).
- Bent Flyvbjerg ja Dan Gardner, *How Big Things Get Done* (megaprojektide tarne).
