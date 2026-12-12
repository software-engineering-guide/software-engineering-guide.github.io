# 8.5 Testi- ja protsessiautomatiseerimine

## Ülevaade ja motivatsioon

Testi- ja protsessiautomatiseerimine on praktika, mis asendab korduvat käsitsi inseneri- ja operatiivtööd töökindlate, masinaga täidetavate töövoogudega. Testimise poolel tähendab see [testiautomatiseerimist](https://en.wikipedia.org/wiki/Test_automation): automatiseeritud testikomplekte, mis jooksevad pidevalt õigsuse, jõudluse ja turbe kontrollimiseks. Protsessi poolel ulatub see tarkvara tarne ja operatsioonide ümbritseva masinavärgini: vastavustõendite kogumine, operatiivkäsiraamatute täitmine, teadaolevate probleemide parandamine ning valitsemis-, turbe- ja kulukontrollide jõustamine. Ühendav idee on lihtne. Kõik, mida tehakse korduvalt ja ennustatavalt, tuleks kodeerida, et see jookseks järjepidevalt, kiiresti ja ilma inimliku tüütu tööta.

Suurte meeskondade jaoks on automatiseerimine ainus viis hoida kvaliteeti ja kontrolli mastaabi all kokku kukkumast. Käsitsi testimine ei suuda sammu pidada sadade inseneridega, kes teevad tuhandeid muudatusi. Sellest saab kitsaskoht ja selle katvus muutub ebajärjekindlaks ja ebausaldusväärseks. Ka käsitsi operatiivprotseduurid kannatavad. Teenuse taaskäivitamine, mandaadi rotatsioon ja auditi tõendite kogumine muutuvad kõik aeglaseks ja veaohtlikuks, kui väsinud inimesed teevad neid surve all üle suure maastiku. Selle töö automatiseerimine muudab tulemused korratavaks. See vabastab ka kogenud insenerid keskenduma otsustusvõimet nõudvatele probleemidele, mis tõeliselt vajavad inimlikku sisenägemust.

Ettevõtte ja valitsuse kontekstides on automatiseerimine ka võti vastavuse jätkusuutlikuks muutmisel. Reguleeritud organisatsioonid peavad pidevalt tõendama, et kontrollid on paigas ja tõendid kogutud. Selle käsitsi tegemine on kallis, aeglane ja lünkadele kalduv. Tõendite kogumise ja kontrollide jõustamise automatiseerimine muudab vastavuse perioodilisest tuleharjutusest süsteemi pidevaks, kontrollitavaks omaduseks. See „vastavus koodina“ lähenemine nii vähendab kulu kui ka tugevdab tagatist, mida audiitorid ja reguleerijad nõuavad.

## Põhiprintsiibid

- Automatiseerige töö, mis on korduv, ennustatav ja reeglipõhine; reserveerige inimvaev otsustusvõime jaoks.
- Tehke automatiseeritud testid kiireks, töökindlaks ja deterministlikuks, muidu neid ignoreeritakse.
- Käitage teste paralleelselt ja nihutage need varasemaks, et tagasiside püsiks kiire, kui komplekt kasvab.
- Kodeerige operatiivprotseduurid [käsiraamat](https://en.wikipedia.org/wiki/Runbook)-koodina, nii et need on versioonitud, testitavad ja täidetavad.
- Eelistage hästi lõimitud automatiseerimist habrastele skriptidele, mis kinnituvad süsteemidele väljastpoolt.
- Genereerige vastavustõendid automaatselt tavaliste töövoogude kõrvalsaadusena.
- Hoidke inimene ahelas kõrge riskiga tegevuste jaoks; automatiseerige esmalt ohutu ja rutiinne.

## Soovitused

### Ehitage kiire, töökindel, paralleelne testitaristu

Testikomplekt on väärtuslik ainult siis, kui insenerid seda usaldavad ja see tagastab tagasisidet kiiresti. Investeerige testitaristusse, mis käitab komplekte paralleelselt paljudel töölistel, nii et kogu seinakella aeg püsib madalana isegi siis, kui testide arv kasvab tuhandeteni. Struktureerige komplekt püramiidina: palju kiireid [ühiktestid](https://en.wikipedia.org/wiki/Unit_testing), vähem integratsiooniteste ja väike arv otsast lõpuni teste. Siis saabub enamik tagasisidet sekunditega. Kõrvaldage halastamatult ebastabiilsed testid. Vahelduvalt ebaõnnestuv test on hullem kui testi mitteolemine, sest see õpetab inseneridele rikkeid ignoreerima. Pakkuge ajutisi, nõudmisel keskkondi, nii et integratsiooni- ja otsast lõpuni testid jooksevad realistliku, isoleeritud taristu vastu.

### Automatiseerige väljalase, vastavus ja tõendite kogumine

Laiendage automatiseerimist testimisest kaugemale väljalaske ja vastavuse töövoogu. Laske torustikul automaatselt toota artefakte, mida audiitorid vajavad: kirjed selle kohta, kes muudatuse kinnitas, millised testid jooksid ja läbisid, mida turbeskaneerimised leidsid ja milline artefakt täpselt juurutati. Käsitlege kontrolle koodina, nii et nõutavad kontrollid jõustatakse ühtlaselt ja nende tulemused logitakse. See „vastavus koodina“ muudab tõendite kogumise käsitsi kiirustamisest enne auditit pidevaks, alati ajakohaseks kirjeks. See teeb ka süsteemi vastavusseisundi jälgitavaks igal hetkel.

### Võtke kasutusele ChatOps ja käsiraamatud koodina

Kodeerige operatiivprotseduurid täidetavate käsiraamatutena, mida hoitakse versioonihalduses, mitte proosadokumentidena, mis aeguvad. Kus protseduur on ohutu ja hästi mõistetud, ühendage see automatiseerimisega, mis saab seda nõudmisel käitada. ChatOps toob need operatsioonid jagatud vestlusliidesesse, nii et operaatorid käivitavad ja jälgivad automatiseeritud tegevusi läbipaistvas, koostööpõhises, logitud vestluses. See teeb operatsioonid nähtavaks kogu meeskonnale ja loob automaatse kirje tehtu kohta. See alandab ka vähemkogenud inseneride kaitset protseduuride ohutuks käitamiseks, sest automatiseerimine kodeerib õiged sammud.

### Teostage automatiseeritud parandamist ettevaatlikult

Hästi mõistetud, korduvate probleemide jaoks ehitage automatiseeritud parandus, mis tuvastab seisundi ja rakendab teadaoleva parenduse, näiteks ebaõnnestunud protsessi taaskäivitamine, koormuse all skaleerimine ülespoole, täis ketta puhastamine või komponendi tõrkesiire. Alustage madala riski, kõrge usaldusega paranduste. Nõudke inimese kinnitust kõigele, millel on oluline plahvatusraadius. Automatiseeritud parandus vähendab keskmist taastumisaega ja kõrvaldab korduva häirevälsuse. Kuid see peab olema ehitatud kindlale tuvastamisele ja sisaldama kaitsemeetmeid, sest automatiseerimine, mis tegutseb valesignaali põhjal, võib intsidenti võimendada. Logige iga automatiseeritud tegevus, et operaatorid säilitaksid täieliku nähtavuse ja saaksid sekkuda.

### Paigutage robotprotsesside automatiseerimine (RPA) õigesti

[Robotprotsesside automatiseerimine](https://en.wikipedia.org/wiki/Robotic_process_automation) juhib olemasolevaid kasutajaliideseid ja rakendusi ülesannete automatiseerimiseks, jäljendades klõpse ja klahvivajutusi, mida inimene sooritaks. RPA-l on õiguspärane koht sillana pärand- või kolmanda osapoole süsteemidele, mis ei eksponeeri API-t ja mida ei saa muul viisil lõimida. Kasutage seda pragmaatiliselt sellistel juhtudel, kuid teadke selle piire. Kasutajaliidesepõhine automatiseerimine on olemuslikult habras: see läheb katki, kui liides muutub, ja see ei lahenda aluseks olevat lõimimise puudumist. Kus on olemas korralik API või lõiming, eelistage seda. Käsitlege RPA-d taktikalise ajutise lahendusena, mitte strateegilise alusena, ja planeerige selle asendamist, kui süsteemid moderniseeruvad.

### Automatiseerige valitsemise, turbe ja kulu kontrollid

Kodeerige organisatsioonilised kontrollid automatiseeritud kontrollidena, mis jooksevad pidevalt: poliitika koodina taristu kaitsepiirete jaoks, automatiseeritud turbeskaneerimine torustikes ning kulu anomaaliate ja tühjalt seisvate ressursside automatiseeritud tuvastamine. Valitsemise automatiseerimine teeb kontrollid ühtlaseks ja mööda mineku vastuvõetamatuks ning see skaleerub muudatuste mahule, mida käsitsi ülevaatus iial katta ei suudaks. Sama lähenemine, mis jõustab turbepoliitika, saab märkida põgeneva pilvearve või puuduva nõutava sildi. Valitsemine nihkub perioodiliselt käsitsi auditilt pidevale automatiseeritud kaitsepiirdele.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused | Parim sobivus |
|---|---|---|---|
| Lai automatiseeritud testimine | Kiire, järjepidev tagasiside; võimaldab muutust | Ehitus- ja hoolduskulu; ebastabiilsuse risk | Kõik meeskonnad mastaabis |
| Vastavus koodina | Pidev, auditivalmis tõend | Ettemakstav inseneeria kontrollide kodeerimiseks | Reguleeritud organisatsioonid |
| Käsiraamatud koodina + ChatOps | Korratavad, nähtavad, logitud operatsioonid | Vaev kodeerida ja hooldada | Meeskonnad päris operatsioonikoormusega |
| Automatiseeritud parandus | Kiirem taastumine; vähem tüütut tööd | Risk, kui tuvastamine on vale | Hästi mõistetud korduvad probleemid |
| RPA (kasutajaliidese automatiseerimine) | Sillab süsteemid ilma API-ta | Habras; maskeerib lõimimislüngad | Pärandsüsteemid ajutise lahendusena |
| Automatiseeritud valitsemine | Ühtlased, mööda minema võimatud kontrollid | Poliitika koostamise ja häälestamise vaev | Suured, valitsetud maastikud |

Keskne kompromiss on ettemakstav investeering versus jätkuv tüütu töö ja risk. Automatiseerimine maksab alati vaeva ehitada ja hooldada. Halvasti ehitatud automatiseerimine, olgu see ebastabiilsed testid, habras RPA või halbade signaalide poolt käivitatud parandus, võib olla hullem kui mitte ühtegi, sest see erodeerib usaldust või võimendab rikkeid. Distsipliin on kolmekordne: automatiseerige tõeliselt korratav ja töökindel, investeerige selle automatiseerimise usaldusväärseks tegemisse ning hoidke inimesi ahelas seal, kus otsustusvõime või kõrge risk seda nõuab. Hästi tehtuna tasub automatiseerimine end mitu korda tagasi. Hooletult tehtuna muutub see ise kohustuseks.

## Küsimused meeskonnaga arutamiseks

1. **Kas teie integratsiooni- ja otsast lõpuni testid jooksevad realistlike, ajutiste keskkondade vastu või jagatud ettevalmistuskasti vastu, mille pärast kõik võitlevad?** Nõudmisel isoleeritud keskkonnad tõmbetaotluse kohta lasevad integratsiooni- ja otsast lõpuni testidel realistlikku taristut proovile panna, ilma et meeskonnad teineteist blokeeriksid või jagatud olekut saastaksid. Üksik jagatud ettevalmistuskeskkond muutub kitsaskohaks ja ebastabiilsete, järjekorrast sõltuvate rikete allikaks, kui rohkem meeskondi sellele kuhjub. Otsustage, kas saate ajutisi keskkondi püstitada, mis need maksavad ja millised testid neid tõeliselt vajavad versus kiiret mälusisest asendajat. Tooge andmeid: kui sageli ettevalmistus on vaidluse all, kui paljud rikked jälgitavad jagatud keskkonna häirimisele ja integratsioonikihi praegune seinakella aeg. Vastus kujundab nii teie testide töökindlust kui ka seda, kui kiiresti püramiidi ülemised kihid tagasisidet tagastavad.

2. **Kas operatiivprotseduurid on kodeeritud käsiraamatutena koodina ja esitatud ChatOpsi kaudu või elavad need ikka proosana, mis aegub?** Kodeeritud, versioonihalduses käsiraamatud on testitavad ja täidetavad ning nende käitamine jagatud vestlusliidese kaudu teeb iga tegevuse nähtavaks ja automaatselt logituks. See alandab vähemkogenud valveinseneri kaitset ohutuks tegutsemiseks, sest automatiseerimine kodeerib õiged sammud, mitte ei toetu hõimuteadmisele. Otsustage, millised protseduurid on piisavalt ohutud ja hästi mõistetud, et need esmalt ühendada, ja kuidas hoiate inimese suutlikuna sekkuda. Suure maastiku jaoks teenib see läbipaistvus ka auditikirjena selle kohta, kes mida ja millal tegi. Tooge oma praegused käsiraamatud, märkige, millised on aegunud, ja tuvastage kaks või kolm kõige sagedamini käitatud protseduuri, mida esmalt kodeerida.

3. **Millised turbeskaneerimised ja poliitikakontrollid teie torustikus blokeerivad liitmise ja millised ainult hoiatavad?** Automatiseeritud valitsemist tasub ehitada ainult siis, kui kontrollid on mööda minema võimatud, sest kontroll, mis ainult hoiatab, saab tähtaja surve all ignoreeritud täpselt nagu vikipoliitika. Otsustage kontrolli kaupa, mis blokeerib ja mis hoiatab: kriitiline haavatavus või puuduv krüpteerimissilt tõenäoliselt blokeerib, samal ajal kui madalama tõsidusega stiilileid võib hoiatada. Mastaabis on see viis, kuidas jõustate turbe- ja kulukaitsepiirdeid ühtlaselt üle muudatuste mahu, mida käsitsi ülevaatus iial katta ei suudaks. Tooge oma praegune kontrollide inventuur ja märkige igaüks blokeerivaks või soovituslikuks, seejärel arutage valepositiivsete määra, sest mürarikas blokeeriv kontroll õpetab inimesi erandeid nõudma. Joon blokeerimise ja hoiatamise vahel on koht, kus teie valitsemisel kas on hambad või ei ole.

4. **Milliseid automatiseeritud parandusi oleme valmis laskma tegutseda ilma, et inimene esmalt kinnitaks, ja milline on plahvatusraadius, kui tuvastamine on vale?** Automatiseeritud parandus vähendab taastumisaega ja häirevälsust, kuid valesignaali poolt käivitatud parandus võib muuta väikese luksatuse täielikuks katkestuseks, seega on otsus, mis jookseb järelevalveta, riskiotsus, mitte mugavus. Kaaluge konkureerivaid tõmbeid: järelevalveta tegevus on kiireim, kuid riskantseim, samal ajal kui inimese kinnitus on ohutum, kuid toob tagasi viivituse ja tüütu töö, mida te kõrvaldada püüdsite. Tooge kandidaatparandused, mis on järjestatud sageduse ja halvima juhtumi plahvatusraadiuse järgi, iga paranduse taga oleva tuvastamise ajalooline valepositiivsete määr ja kas iga tegevus on logitud ning pööratav. Suure ettevõtte või valitsuse maastiku jaoks lisage ametlik muudatusvolitus ja tagasipööramisplaan kõigele, mis puudutab tootmisandmeid või kodanikele suunatud teenuseid, sest automaatparandus, mida ei saa auditeerida ega tagasi võtta, on see, mille reguleerija sunnib teid välja lülitama.

5. **Kuidas rahastame ja määrame omandi oma automatiseerimise hooldamiseks, et see ei laguneks kohustuseks?** Testid, käsiraamatud, poliitikakontrollid ja RPA robotid mädanevad kõik, kui nende ümber olevad süsteemid muutuvad, ja hooletusse jäetud automatiseerimine on hullem kui mitte ühtegi: aegunud käsiraamat annab kriisis valeusalduse ja katkine RPA robot jätab vaikselt töö kõrvale. Pinge on, et hooldus konkureerib funktsioonitööga samade inseneride pärast ja on nähtamatu, kuni miski katki läheb, nii et see on esimene asi, mis tähtaja surve all ära lõigatakse. Tooge automatiseerimisvarade praegune inventuur, ebastabiilsete testide ja katkiste robotite tööjääk ning aus hinnang inseneritundidele, mis juba hoolduseks kuluvad, versus eelarvestatud. Ettevõtte või valitsuse keskkonnas nimetage iga kriitilise automatiseerimise vastutav omanik ja rahastage selle hooldust selgesõnalise eelarverea abil, sest audiitorid ja intsidendiülevaated küsivad, kes vastutas, kui hooldamata kontroll vaikselt ebaõnnestus.

6. **Iga pärandsüsteemi kohta, mida automatiseerime RPA-ga, milline on konkreetne plaan ja päästik selle RPA pensionistamiseks päris lõimimise kasuks?** RPA on õiguspärane sild süsteemidele, mis ei eksponeeri API-t, kuid sild ilma väljumisplaanita kõveneb vaikselt püsivaks, habraks taristuks, mis läheb katki iga kasutajaliidese muudatuse korral ja kinnistab just selle lõimimislünga, mida see pidi ületama. Kompromiss on päris: RPA annab väärtust kiiresti ja odavalt nüüd, samal ajal kui korralik API lõiming maksab ette rohkem, kuid on vastupidav, seega distsipliin on käsitleda RPA-d kuupäevastatud laenuna, mitte ostuna. Tooge tootmises olevate RPA robotite loetelu, süsteemid, millest iga sõltub, kui sageli iga katki läheb ja kas aluseks oleva süsteemi moderniseerimis- või lõimimispingutus on tegelikult rahastatud ja ajastatud. Aastakümneid vanu tuumrakendusi kandvate ettevõtte- ja valitsusmaastike jaoks siduge iga RPA robot nimetatud moderniseerimise vaheetapiga, sest RPA, mis on vaikselt muutunud kriitiliseks ilma pensionistamiskuupäevata, on tehniline võlg, mis liitub iga aasta, mil liides, mida see kraabib, muutub.

## Sektori vaade

**Idufirma.** Kahe või kolme inseneriga ja ilma ajata taristu ehitamiseks hoidke väikest, kiiret testipüramiidi, mis jookseb paari minutiga igal muudatusel, ja käsitlege iga ebastabiilset testi päris veana, mida parandada või kustutada samal nädalal. Jätke raske vastavustööriistastik ja poliitika koodina, mida te veel ei vaja, vahele ning kodeerige ainult oma kaks või kolm kõige sagedamini käitatud operatiivparandust lihtsate skriptidena, mis käivitatakse vestlusest. Automatiseerige seda, mis kõrvaldab igapäevase tüütu töö, ja vastupanege valitsemismasinavärgi ehitamisele, enne kui teil on valitsemisprobleem.

**Väikeettevõte.** Ilma pühendatud testi- või platvormispetsialistita toetuge automatiseerimisele, mis on ehitatud tööriistadesse, mille eest juba maksate: CI-teenuse sisseehitatud testijooksjad, selle skaneerimislisandid ja hallatud keskkonnad, mitte eritellimustestitaristu ehitus. Raamistage ostmise-versus-ehitamise valik hoolduse ümber, mida saate realistlikult säilitada, sest nutikas eritellimustorustik, mida keegi hooldada ei saa, on halvem tulemus kui lihtsam hostitud. Kasutage RPA-d napilt ja ainult seal, kus tarnija tööriist sillab süsteemi, mida te muul viisil lõimida ei saa.

**Suurettevõte.** Paljude meeskondade üle on eesmärk ühtlased, mööda minema võimatud kontrollid mastaabis, mida käsitsi ülevaatus katta ei suuda: jagatud paralleelne testitaristu ajutiste keskkondadega, poliitika koodina kaitsepiirded ja vastavustõendid, mis genereeritakse automaatselt iga torustikujooksu pealt. Standardiseerige liidesed, et meeskonnad taaskasutaksid parandus- ja käsiraamatutööriistu, mitte leiutaks igaüks habraid skripte uuesti, ning hallake automatiseerimist omatud, rahastatud portfellina selgete hooldiseelarvetega. Jälgige, et kontrolli, mis ühes meeskonnas ainult hoiatab, ei käsitleta teises blokeerivana, sest ebajärjekindel jõustamine õõnestab tagatist, mille eest maksate.

**Riigisektor.** Hankereeglid, läbipaistvuskohustused ja pideva seire mandaadid teevad vastavuse koodina peaaegu hädavajalikuks: iga torustikujooks peaks registreerima kontrollitud kontrollid, sooritatud skaneerimised ja antud kinnitused rikkumiskindla, auditivalmis tõendina. Eelistage avatud teisaldatavat automatiseerimist patenteeritud lukustusele, et tulevane leping saaks liikuda teisele tarnijale, ja hoidke inimene vastutavana mis tahes parenduse eest, mis puudutab kodanikele suunatud teenuseid. Kus aastakümneid vana süsteem sunnib RPA-d, dokumenteerige see tahtliku ajutise sillana avaliku moderniseerimisplaaniga ning hoidke valitsemiskontrollid kohustusliku turbebaasi juures igal muudatusel.

## Näited

**Idufirma.** Seitsme inimesega idufirma hoiab kõhna testipüramiidi, mis koosneb enamjaolt kiiretest ühiktestidest pluss mõnest integratsioonitestist, mis kõik jooksevad paralleelselt, nii et täielik komplekt lõpeb alla kolme minuti igal tõmbetaotlusel. Kui test hakkab ebastabiilseks muutuma, käsitlevad nad seda päris veana ja parandavad või kustutavad selle samal nädalal, sest nii väikese meeskonna jaoks erodeeriks üksainus ignoreeritud punane ehitus usaldust kogu komplekti vastu. Nad kodeerivad ka oma kaks kõige tavalisemat operatiivparandust, kinni jäänud töölise taaskäivitamine ja täis ketta puhastamine, väikeste skriptidena, mis käivitatakse Slackist, nii et kes iganes valves on, saab neid ohutult käitada, kutsumata ainsat inseneri, kes need kirjutas.

**Suurettevõte.** Suur e-kaubandusettevõte käitab kümneid tuhandeid teste sisaldavat testikomplekti, mis on paralleelselt jaotatud töölisteparki, nii et täielik komplekt lõpeb minutitega. Ajutised keskkonnad kerkivad tõmbetaotluse kohta realistliku integratsioonitestimise jaoks. Operatsioonid jooksevad ChatOpsi kaudu: valveinsenerid käivitavad vestlusest kodeeritud käsiraamatuid ning tavalised rikked, nagu ülekoormatud teenus, parandatakse automaatselt, kusjuures tegevus logitakse ülevaatuseks. Torustik kogub turbeskaneerimise ja kinnituse tõendid automaatselt, nii et aastaaudit toetub alati ajakohasele kirjele, mitte käsitsi tõendite otsingule.

**Riigisektor.** Avalik asutus, mis allub rangetele pideva seire nõuetele, teostab vastavust koodina. Iga torustikujooks registreerib kontrollitud kontrollid, sooritatud skaneerimised ja antud kinnitused, tootes rikkumiskindlaid tõendeid, mis rahuldavad audiitoreid nõudmisel. Kuna üks selle tuumsüsteemidest on aastakümneid vana rakendus ilma API-ta, kasutab asutus RPA-d tahtliku sillana andmesisestuse automatiseerimiseks sellesse, samal ajal kui moderniseerimispingutus edeneb, selgesõnalise plaaniga RPA pensionistada, kui korralik lõiming on olemas. Automatiseeritud valitsemiskontrollid jõustavad kohustusliku turbebaasi igal taristumuudatusel.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Testi- ja protsessiautomatiseerimise ROI ilmneb tagasi saadud inseneriaja, kiirema ja ohutuma tarne, kiirema intsidendist taastumise ning dramaatiliselt madalama vastavuskuluna. Automatiseeritud testimine võimaldab kiiret, enesekindlat muutust, mis toetab tarnetulemuslikkust. Automatiseeritud operatsioonid ja parandus vähendavad tüütut tööd ja seisakut, mis kurnavad meeskondi ja eelarveid. Vastavus koodina võib muuta auditi nädalatest käsitsi ettevalmistusest rutiinseks päringuks, kokkuhoid, mis on nii rahaline kui ka mainealane.

TCO võrdlus kaalub automatiseerimise ehitamise ja hooldamise päris, jätkuvat kulu automatiseerimata jätmise kulu vastu. Käsitsi testimine ja operatsioonid ei maksa pelgalt kulutatud tunde. Need maksavad ka defekte, mis põgenevad, intsidente, mis veavad pikaks, audiite, mis tarbivad spetsialistipersonali, ja korduvat tüütut tööd tegevate inseneride läbipõlemist. Juhtkonnale on argument otsekohene: automatiseerimine muudab korduva operatiivkulu ja riski ühekordseks-pluss-hoolduseks investeeringuks, mis skaleerub, ja see teeb kvaliteedi ning vastavuse pidevaks, mitte episoodiliseks. Üks hoiatus väärib otsekohest ütlemist. Automatiseerimist tuleb hooldada ja usaldada; rahastamata, hooletusse jäetud automatiseerimine laguneb kohustuseks.

## Antimustrid ja lõksud

- **Talutud ebastabiilsed testid.** Vahelduvad rikked hävitavad usalduse ja õpetavad inseneridele punaseid tulemusi ignoreerima.
- **Katkise protsessi automatiseerimine.** Halva töövoo automatiseerimine paneb segaduse lihtsalt kiiremini juhtuma; parandage esmalt protsess.
- **RPA strateegiana.** Habrale kasutajaliidese automatiseerimisele kui püsivale lahendusele toetumine maskeerib ja kinnistab lõimimislünki.
- **Parandus ilma kindla tuvastamiseta.** Halbade signaalide poolt käivitatud automatiseeritud parandused võivad intsidenti võimendada.
- **Käsiraamatud aegunud proosana.** Protseduurid, mis elavad aegunud dokumentides, annavad kriisis valeusalduse.
- **Vastavustõendite käsitsi kogumine.** Perioodilised käsitsi tõendite otsingud on kallid ja jätavad lüngad auditite vahele.
- **Inimest pole ahelas kõrge riskiga tegevuste jaoks.** Ohtlike operatsioonide täielik automatiseerimine eemaldab otsustusvõime, mis katastroofe ära hoiab.

## Küpsusmudel

**Tase 1, algatamine.** Testimine ja operatsioonid on suures osas käsitsi ja reaktiivsed. Katvus on ad hoc, protseduurid elavad inimeste peades või aegunud dokumentides, parandus toimub intsidentide ajal käsitsi ja vastavustõendid koostatakse kiirustades enne iga auditit.

**Tase 2, arendamine.** Automatiseeritud testid on olemas, kuid on aeglased, ebastabiilsed või jooksevad ebajärjekindlalt ning praktikad varieeruvad meeskondade vahel laialt. Mõned operatiivskriptid ja käsiraamatud eksisteerivad taskutes, kuid parandus on ikka käsitsi ja valitsemist jõustatakse perioodilise ülevaatuse, mitte pidevate kontrollidega.

**Tase 3, standardimine.** Kiire, paralleelne, töökindel testitaristu on dokumenteeritud organisatsiooni ulatuses standard. Käsiraamatud koodina ja ChatOps on üldkasutuses, vastavustõendid genereeritakse automaatselt torustikujooksudest ning valitsemiskontrollid jooksevad jõustatud automatiseeritud kontrollidena, mida rakendatakse järjepidevalt meeskondade üle.

**Tase 4, juhtimine.** Automatiseerimist ennast mõõdetakse ja kontrollitakse lähtetasemete vastu. Jälgite ebastabiilsete testide määra, komplekti seinakella aega, automaatselt parandatud intsidentide keskmist taastumisaega, automatiseeritud tõenditega kontrollide osa ja valepositiivsete määrasid blokeerivatel kontrollidel ning hoiate iga mõõdikut kokkulepitud sihi juures. Paranduse ja katvuse otsuseid juhivad need andmed ning iga automatiseeritud tegevus logitakse, nii et trendid ja regressioonid on nähtavad, mitte aimatud.

**Tase 5, orkestreerimine.** Automatiseerimist täiustatakse pidevalt ja see on lõimitud üle organisatsiooni. Automatiseeritud parandus käsitleb rutiinseid intsidente tõestatud kaitsemeetmetega, vastavus on pidev ja alati auditivalmis ning test-, operatsiooni- ja valitsemistööriistastik kohandub, kui süsteemid muutuvad, RPA sildu aktiivselt pensionistades, kui lõimimised küpsevad. Inimesed keskenduvad otsustusvõimele, samal ajal kui masinad käsitlevad korratavat, ja kogu süsteem tasakaalustub tõendite põhjal ümber.

## Arutelumõtted

- Millised operatiivprotseduurid on ohutud täielikult automatiseerida ja millised peavad hoidma inimese ahelas?
- Kuidas hoiate suurt testikomplekti kiire ja ebastabiilsusest vabana, kui see kasvab?
- Kus on RPA õigustatud sild teie pärandsüsteemidele ja milline on plaan selle pensionistamiseks?
- Milliseid kontrolle võiksite esmalt käsitsi auditilt pidevale vastavusele koodina teisendada?
- Kuidas ehitate usaldust automatiseeritud paranduse vastu, riskimata võimendatud intsidentidega?
- Kuidas rahastate jätkuvat hooldust, mida automatiseerimine nõuab, et see ei laguneks kohustuseks?

## Põhijäreldused

- Automatiseerige korduv, ennustatav ja reeglipõhine; reserveerige inimvaev otsustusvõimele ja kõrge riskiga otsustele.
- Tehke automatiseeritud testid kiireks, paralleelseks ja töökindlaks ning kõrvaldage ebastabiilsus halastamatult.
- Kodeerige operatsioonid käsiraamatutena koodina ja esitage need ChatOpsi kaudu nähtavuse ja kirje jaoks.
- Genereerige vastavustõendid automaatselt, et auditid toetuksid pidevale, ajakohasele kirjele.
- Kasutage RPA-d ainult tahtliku, ajutise sillana süsteemidele, millel pole API-t, ja planeerige selle pensionistamist.
- Jõustage valitsemis-, turbe- ja kulukontrolle pideva automatiseeritud kontrollina, inimestega, kes jälgivad riskantseid tegevusi.

## Viited ja lisalugemine

- Lisa Crispin ja Janet Gregory, *Agile Testing: A Practical Guide for Testers and Agile Teams*.
- Jez Humble ja David Farley, *Continuous Delivery*.
- Betsy Beyer, Chris Jones, Jennifer Petoff ja Niall Richard Murphy (toim.), *Site Reliability Engineering* (vt tüütu töö kõrvaldamise peatükki).
- Gene Kim, Jez Humble, Patrick Debois ja John Willis, *The DevOps Handbook*.
- Nicole Forsgren, Jez Humble ja Gene Kim, *Accelerate*.
- NIST Special Publication 800-53 ja 800-137 (pidev seire).
- Open Policy Agent dokumentatsioon (poliitika koodina).
