# 7.4 Tooteanalüütika ja eksperimenteerimine

## Ülevaade ja motivatsioon

Tooteanalüütika on praktika mõista, kuidas inimesed toodet tegelikult kasutavad, jäädvustades ja analüüsides nende käitumist: milliseid funktsioone nad puudutavad, kus nad õnnestuvad, kus nad ära kukuvad ja mis neid tagasi toob. Eksperimenteerimine on distsipliin kehtestada põhjus ja tagajärg kontrollitud katsetega, kõige sagedamini [A/B-testidega](https://en.wikipedia.org/wiki/A/B_testing) (kahe variandi randomiseeritud otsevõrdlused), et hindaksite tootemuudatusi nende tegeliku mõju, mitte arvamuse ega intuitsiooni järgi. Koos viivad need tooteotsused „me arvame“ juurest „me teame“ juurde või vähemalt „me mõõtsime“ juurde.

Suurte meeskondade jaoks on need praktikad otsustavad. Kui kümned meeskonnad tarnivad muudatusi tootele, mida kasutavad miljonid, toodab suunamata intuitsioon muudatuste voo, mille netomõju keegi mõõta ei saa, ja kõige valjem hääl võidab vaidlusi, mida andmed peaksid lahendama. Ettevõtted kasutavad eksperimenteerimist tulu ja konversiooni kaitsmiseks mastaabis, tabades kahjulikke muudatusi enne täielikku väljalaskmist. Valitsuse digiteenused kasutavad üha enam samu meetodeid oluliste teenuste kasutuselevõtu ja lõpuleviimise parandamiseks (toetuste taotlused, maksude esitamine, litsentside uuendamine), kus väike paranemine lõpuleviimise määras tähendab suuri võite kodanike tulemustes ja vähendatud kõnekeskuse koormust.

Tooteanalüütika väärtus sõltub täielikult instrumenteerimise kvaliteedist ja analüüsi rangusest. Lohakas sündmuste jälgimine toodab andmeid, mida keegi ei usalda. Halvasti läbi viidud eksperimendid toodavad enesekindlaid, kuid valesid järeldusi. Ja kuna need andmed on käitumuslikud ja sageli isiklikud, peate neid koguma privaatsust austaval, nõusolekut teadval viisil, mis on paljudes jurisdiktsioonides õiguslik nõue ja kõikjal eetiline kohustus. See peatükk käsitleb instrumenteerimist, põhilisi käitumuslikke analüüse, rangeid eksperimente, oluliste mõõdikute valimist ja kõige selle tegemist lugupidavalt.

## Põhiprintsiibid

- Instrumenteerige tahtlikult dokumenteeritud jälgimiskava ja järjepideva taksonoomiaga.
- Eelistage põhjuslike küsimuste puhul kontrollitud eksperimente arvamusele.
- Statistiline rangus ei ole läbiräägitav; alavõimsusega või piilutud testid eksitavad.
- Ankurdage põhitähtmõõdikule, mis on seotud tõelise väärtusega, mitte edevusnumbritele.
- Mõõtke [säilitamist](https://en.wikipedia.org/wiki/Customer_retention) ja kaasatust, mitte ainult hankimist.
- Koguge vähim vajalik käitumuslik andmestik selge nõusolekuga.
- Käsitlege instrumenteerimist tootena omanike ja kvaliteedikontrollidega.
- Negatiivne või lame eksperimenditulemus on väärtuslik leid, mitte ebaõnnestumine.

## Soovitused

### Instrumenteerige jälgimiskava ja taksonoomiaga

Enne sündmuste lisamist kavandage jälgimiskava: sündmused, mida jäädvustate, nende omadused, nimekonventsioonid ja küsimused, millele igaüks vastab. Jõustage järjepidev taksonoomia (stabiilne nimeskeem sündmustele ja omadustele), et andmed jääksid meeskondade ja aja lõikes analüüsitavaks. Käsitlege jälgimiskava valitsetud skeemina: versioonige seda, vaadake muudatused üle ja valideerige sündmusi selle vastu, et tabada väärvormis või ootamatud sündmused vastuvõtul, mitte avastada neid kuude pärast lünkadena. Ilma selle distsipliinita muutuvad tooteandmed kasutuks segaduseks ebajärjekindlatest, dubleeritud ja dokumenteerimata sündmustest.

### Analüüsige lehtreid, kohorte, säilitamist ja kaasatust

Kasutage lehtreid, et näha, kus kasutajad võtmevoogudes ära kukuvad, ning sihtida parandusi. Kasutage [kohortanalüüsi](https://en.wikipedia.org/wiki/Cohort_analysis) rühmade võrdlemiseks, mis on määratletud sellega, millal nad liitusid või mida nad tegid, mis paljastab, kas muudatused tegelikult parandavad käitumist aja jooksul. Mõõtke säilitamist (kas kasutajad tulevad tagasi), sest hankimine ilma säilitamiseta on lekkiv ämber. Iseloomustage kaasatust ausalt, mõtestatud aktiivse kasutaja definitsioonidega, mitte meelitavate arvudega. Need analüüsid, mis põhinevad puhtal instrumenteerimisel, ütlevad teile, mis tootes tegelikult toimub.

### Viige läbi rangeid eksperimente

Põhjuslike küsimuste jaoks viige läbi kontrollitud eksperimente: määrake kasutajad juhuslikult variantidele ja võrrelge tulemusi. Rangus nõuab mitut distsipliini. Arvutage enne alustamist piisava [statistilise võimsuse](https://en.wikipedia.org/wiki/Power_%28statistics%29) jaoks vajalik valimi suurus ja kestus. Ärge lõpetage vara lihtsalt sellepärast, et tulemus näeb välja oluline: piilumine täidab valepositiivsete arvu. Määratlege oma esmane mõõdik ja hüpotees ette, et vältida kalapüüki mis tahes olulise tulemuse järele paljude mõõdikute üle. Kontrollige, et randomiseerimine on terve ja et kaitsepiirde mõõdikuid (jõudlus, tulu, kaebused) ei kahjustata. Kasutage eksperimenteerimisplatvormi määramise, analüüsi ja kaitsepiirete standardimiseks, nii et iga meeskond viib läbi terveid teste, mitte ei leiuta statistikat halvasti uuesti.

### Valige põhitähtmõõdik ja vältige edevusmõõdikuid

Valige üks põhitähtmõõdik, mis haarab põhiväärtuse, mida teie toode kasutajatele annab, ja mis annab kasvades märku tõelisest edust, mitte edevusnumbri, mis tõuseb ilma vastava väärtuseta. Registreeritud kasutajate koguarv, toored lehevaatamised ja kumulatiivsed allalaadimised on klassikalised edevusmõõdikud: need lähevad ainult ülespoole ja peegeldavad harva tervist. Eelistage mõõdikuid, mis on seotud toimetatud ja säilinud väärtusega, ning ümbritsege põhitähte väikese sisendmõõdikute komplektiga, mida meeskonnad tegelikult mõjutada saavad. Hoiduge puhverdamast asendajat nii kõvasti, et kahjustate tegelikku eesmärki.

### Austage privaatsust ja nõusolekut

Käitumuslikud andmed on isikuandmed. Koguge ainult seda, mida vajate määratletud eesmärgiks, hankige ja austage nõusolekut, nagu seadus nõuab, ning andke kasutajatele läbipaistvus ja kontroll. Eelistage koondatud ja pseudonümiseeritud analüüsi, kus see piisab, minimeerige säilitamist ning rakendage sama valitsemist, klassifitseerimist ja juurdepääsukontrolle nagu mis tahes tundlikule andmekogumile. Privaatsuse austamine teeb enamat kui täidab režiime nagu [GDPR](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation) (EL-i isikuandmete kaitse üldmäärus): see hoiab alles kasutajate usalduse, millest toode sõltub. Kavandage analüütika nii, et kasutaja, kes jälgimisest keeldub, saab ikkagi töötava toote.

### Käsitlege instrumenteerimist ja eksperimente toodetena

Andke instrumenteerimisele omanik, kes vastutab selle kvaliteedi, katvuse ja dokumentatsiooni eest, ning jälgige katkiseid või puuduvaid sündmusi nagu jälgite torustikke. Ehitage eksperimenteerimiskultuur jagatud platvormi, eksperimendikavandi ülevaatuse ja varasemate tulemuste hoidlaga, et organisatsioon õpiks kumulatiivselt, mitte ei kordaks teste ja unustaks tulemusi.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused | Parim sobivus |
|---|---|---|---|
| Tihe instrumenteerimine | Rikkalik käitumuslik sisenägemus | Kulu, privaatsuse kokkupuude, müra | Andmepõhised tooted |
| Minimaalne instrumenteerimine | Odav, madal privaatsusrisk | Pimealad, nõrk analüüs | Varased või madala riskiga tooted |
| A/B-eksperimenteerimine | Põhjuslik kindlus, kaitseb mõõdikuid | Vajab liiklust, aega, rangust | Suure liiklusega tooted |
| Tarni-ja-vaatle | Kiire, liikluslävi puudub | Segavad tegurid, põhjuslikkust pole | Väikese liiklusega või pööratavad muudatused |
| Põhitähe fookus | Joondus, selged prioriteedid | Liigsoodustab, mängimise risk | Enamik tooemeeskondi |
| Palju KPI-sid | Nüansid | Hajus fookus, vastuolulised eesmärgid | Küpsed analüütikaorganisatsioonid |

Keskne kompromiss on kiirus versus kindlus, vahendatuna liiklusega. Eksperimendid annavad põhjusliku kindluse, kuid need vajavad piisavalt kasutajaid ja piisavalt kannatlikkust statistilise võimsuse saavutamiseks. Väikese liiklusega funktsioonide või selgelt pööratavate muudatuste jaoks võib distsiplineeritud tarni-ja-vaatle olla pragmaatiline. Instrumenteerimine vahetab sisenägemust kulu ja privaatsuse kokkupuute vastu, seega koguge eesmärgipäraselt, mitte kogunege varuks. Ja põhitähtmõõdik vahetab nüansid joonduse vastu: võimas fookuse jaoks, ohtlik, kui seda mängitakse, seega siduge see kaitsepiiretega.

## Küsimused meeskonnaga arutamiseks

1. **Kes omab teie jälgimiskava ja kas valideerite sündmusi selle vastu vastuvõtul, nii et väärvormis andmed ebaõnnestuvad kiiresti, mitte ei ilmu lünkadena kuude pärast?** Peatükk käsitleb jälgimiskava valitsetud skeemina: versioonitud, üle vaadatud ja valideeritud, järjepideva taksonoomiaga, et andmed jääksid meeskondade ja aja lõikes analüüsitavaks. Ilma selle distsipliinita laguneb tooteandmestik kasutuks segaduseks ebajärjekindlatest, dubleeritud ja dokumenteerimata sündmustest ning avastate augud alles siis, kui proovite küsimusele vastata. Toote jaoks, mida puudutavad kümned meeskonnad ja miljonid kasutajad, tähendab omanikuta jälgimiskava, et iga meeskond nimetab sündmusi erinevalt ja ükski meeskondadevaheline analüüs ei pea. Tooge tõendeid: valige üks võtmelehter ja kontrollige, kas selle sündmused on dokumenteeritud ja järjepidevalt nimetatud. Kui omand on ebaselge, määrake see ja jälgige katkiseid või puuduvaid sündmusi nagu jälgite torustikke.

2. **Kas kõik teie meeskonnad viivad eksperimente läbi jagatud platvormi kaudu võimsusarvutuste ja kaitsepiiretega või leiutab igaüks statistika halvasti uuesti?** Peatükk on otsekohene, et rangus ei ole läbiräägitav: arvutage enne alustamist piisava statistilise võimsuse jaoks valimi suurus ja kestus, määratlege esmane mõõdik ja hüpotees ette, ärge piiluge ja lõpetage vara ning jälgige kaitsepiirde mõõdikuid, nagu jõudlus, tulu ja kaebused. Jagatud eksperimenteerimisplatvorm standardib määramise, analüüsi ja kaitsepiirded, nii et iga meeskond viib läbi terveid teste, mitte ei piilu iga meeskond, kuni miski näib oluline. Suure liiklusega ettevõtte toodete jaoks võib üksainus ärahoitud halb väljalase (ümberkujundus, mis vaikselt säilitamist kahjustas) kogu programmi ära tasuda. Tooge signaal: kas meeskonnad arvutavad praegu võimsust või lõpetavad, kui tulemus näeb hea välja? Kui viimane, on lahendus ühine platvorm ja kavandi ülevaatus.

3. **Kuidas teie toode töötab kasutajale, kes jälgimisest keeldub, ja kas kogute ainult vähimat käitumuslikku andmestikku määratletud eesmärgi jaoks?** Peatükk käsitleb käitumuslikke andmeid isikuandmetena: koguge ainult seda, mida määratletud eesmärk vajab, hankige ja austage nõusolekut, nagu seadus nõuab, minimeerige säilitamist ning rakendage sama klassifitseerimist ja juurdepääsukontrolle nagu mis tahes tundlikule andmekogumile. Selle austamine hoiab alles kasutajate usalduse, millest toode sõltub, ja GDPR-i ning sarnaste režiimide all on see õiguslik nõue, mitte viisakus. Konkureeriv surve on tung instrumenteerida tihedalt rikkalikuma sisenägemuse jaoks, mis tõstab kulu, müra ja privaatsuse kokkupuudet. Tooge tõendeid: loetlege, mida kogute, ja siduge iga sündmus küsimusega, millele see vastab, seejärel kontrollige, et jälgimisest keeldumine annab ikkagi töötava toote. Kui mõnel kogumisel pole eesmärki või see rikub kogemust, lõigake see ära ja kavandage analüütika sujuvalt taanduma kasutajatele, kes loobuvad.

4. **Milline üksainus põhitähtmõõdik haarab väärtuse, mida teie toode annab, ja kuidas takistate meeskondadel asendajat mängimast, kuni tegelik eesmärk kannatab?** Põhitähtmõõdik joondab paljud meeskonnad ühele edu definitsioonile, ometi hoiatab peatükk, et liiga kõvasti optimeeritud asendaja võib kahjustada eesmärki, mida see pidi esindama, ja et edevusnumbrid, nagu registreeritud kasutajate koguarv või kumulatiivsed allalaadimised, ainult ronivad, peegeldamata tervist. Suure organisatsiooni jaoks, kus kümned meeskonnad taotlevad igaüks oma sihte, toodab ebaselge või mängitav põhitäht kohalikke võite, mis summeeruvad ilma tegeliku paranemiseta, või hullem, vaikset kahju, mida keegi ei märka. Tooge praegune põhitähe kandidaat, väike sisendmõõdikute komplekt, mida meeskonnad tegelikult mõjutada saavad, ja kaitsepiirded, mis mängimise tabaksid, seejärel testige iga raporteeritud mõõdikut küsides, kas see võiks tõusta, samal ajal kui kasutajatel läheb halvemini. Ettevõtte ja valitsuse keskkondades, kus pealkirjamõõdik võib juhtida eelarvet ja avalikku aruandlust, siduge põhitäht säilinud väärtuse või lõpuleviidud tulemuse definitsiooniga, et keegi ei saaks seda puhuda registreerumisi või klikke taga ajades, mis kunagi ei konverteeru.

5. **Väikese liiklusega funktsioonide puhul, kus on aus piir distsiplineeritud tarni-ja-vaatle ja täieliku kontrollitud eksperimendi vahel ning kes otsustab?** Eksperimendid annavad põhjusliku kindluse, kuid need vajavad piisavalt kasutajaid ja piisavalt kannatlikkust statistilise võimsuse saavutamiseks ning alavõimsusega testi sundimine õhukese liiklusega voole põletab nädalaid, et toota tulemus, mis ei suuda tuvastada efekti, mida see taotleb. Konkureeriv risk on, et tarni-ja-vaatle on segavate teguritega ja ei tõesta põhjuslikkuse kohta midagi, nii et selle käsitlemine eksperimendiga samaväärsena lubab meeskondadel nõuda võite, mis olid tegelikult hooajalisus või samaaegne muudatus. Tooge vaadeldava voo liiklus- ja konversioonimaht, minimaalne tuvastatav efekt, mis teile korda läheb, ning muudatuse pööratavus, seejärel leppige kokku reegel: eksperimenteeri üle liiklusläve, tarni-ja-vaatle selgete kaitsepiiretega selle all. Tulu kaitsvate ettevõtte toodete ja valitsusteenuste jaoks, kus regressioon kahjustab kodanikke, nimetage, kellel on volitus eksperimendist loobuda, ning nõudke, et pööratavad muudatused jääksid tõeliselt pööratavaks, et halba tarni-ja-vaatle saaks kiiresti tagasi tõmmata.

6. **Kas salvestate negatiivsed ja lamedad eksperimenditulemused jagatud hoidlasse või avastab organisatsioon samu ummikuid korduvalt uuesti?** Peatükk on selgesõnaline, et lame või negatiivne tulemus on väärtuslik tõend, mitte ebaõnnestumine, ometi aurustub ilma otsitava tulemushoidlata õppetund ja teine meeskond käitab aasta hiljem sama kaotava testi uuesti. Suure organisatsiooni jaoks see liitub, sest kumulatiivne õppimine on eksperimenteerimiskultuuri kogu tulu ja see tekib ainult siis, kui eksperimendikavandid ja tulemused on kirja pandud, kust järgmine meeskond need leiab. Tooge eelmisel kvartalil läbi viidud eksperimentide arv, mitu tulemust on dokumenteeritud ja leitavad ning kas keegi tegelikult kontrollib hoidlat enne uue testi kavandamist. Ettevõtte ja valitsuse keskkondades teenindab püsiv kirje ka auditit ja vastutust, näidates, et otsus põhines tõenditel, mitte arvamusel, ja andes ülevaatajatele kaitstava jälje, kui avalikkusele suunatud muudatus kahtluse alla seatakse.

## Sektori vaade

**Idufirma.** Kirjutage ühelehekülje jälgimiskava oma aktiveerimise ja esimese seansi sündmuste jaoks enne mis tahes muu lisamist, et varaseimad andmed jääksid puhtaks, kui meeskond kasvab. Reserveerige päris A/B-testid oma suurima mahuga vooluks ja kasutage mujal hoolikat tarni-ja-vaatle, ostke hallatud analüütika- ja eksperimenteerimistööriist, mitte ehitage seda, ning hoidke ühe põhitähtmõõdiku juures, nagu aktiveerimine. Koguge ainult sündmusi, mis vastavad elavale küsimusele, et te ei maksaks salvestuskulu ega privaatsusriski andmete eest, mida te iial ei loe.

**Väikeettevõte.** Ilma pühendatud analüütiku ja kitsa eelarveta toetuge analüütikale, mis on ehitatud tööriistadesse, mida juba käitate, ning käsitlege eksperimenteerimist aeg-ajalt toimuva suure väärtusega harjutusena, mitte alalise programmina. Valik on tavaliselt ostmine ehitamise asemel: põimitud lehtri ja kohordi vaade võidab eritellimustorustiku, mida te hooldada ei saa. Keskendage vähesed testid, mida läbi viite, ühele voole, mis tulu juhib, ning käsitlege nõusolekut lihtsalt ja ausalt, nii et klient, kes jälgimisest keeldub, saab ikkagi töötava toote.

**Suurettevõte.** Mastaabis üle paljude meeskondade on probleem valitsemine: versioonitud jälgimiskava, mida valideeritakse vastuvõtul, jagatud eksperimenteerimisplatvorm, mis standardib määramist, võimsusarvutusi ja kaitsepiirdeid, ning tulemushoidla, et meeskonnad õpiksid kumulatiivselt, mitte ei kordaks teste. Andke instrumenteerimisele nimetatud omanik, keda jälgitakse nagu torustikku, leppige kokku üks põhitähtmõõdik, mida ümbritsevad mõjutatavad sisendid, ning rakendage käitumuslikele andmetele sama andmeklassifikatsiooni ja juurdepääsukontrolle nagu mis tahes tundlikule andmekogumile, auditijälgedega tagajärgedega väljalaskeotsuste jaoks.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad iga valiku. Koguge vähim käitumuslik andmestik määratletud eesmärgiks, hankige ja austage nõusolekut ning avaldage lihtsas keeles, mida jälgite ja miks, andes inimestele töötava teenuse, kui nad keelduvad. Viige läbi kontrollitud eksperimente vormi sõnastuse ja paigutuse üle oluliste teenuste lõpuleviimise tõstmiseks, hoidke iga testi kohta dokumenteeritud kaitstavat kirjet auditi jaoks ja nõudke igalt analüütikatarnijalt oma andmekäsitluse avalikustamist ja teisaldatavuse andmist, et vältida lukustumist.

## Näited

**Idufirma.** Väike tarbijarakendus kirjutas lühikese dokumenteeritud jälgimiskava oma registreerumise ja esimese seansi sündmuste jaoks enne uue analüütika lisamist, nii et andmed jäid puhtaks, kui meeskond kasvas. Lehter näitas, et enamik uusi kasutajaid kukkus ära konto kinnitamise sammus, ja lihtne A/B-test selgema sõnastusega tõstis esimese nädala säilitamist. Tagasihoidliku liiklusega meeskond viis eksperimente läbi ainult oma suurima mahuga voogudel ja kasutas väiksemate muudatuste jaoks hoolikat tarni-ja-vaatle, hoides aktiveerimist oma põhitähtmõõdikuna.

**Suurettevõte.** Tellimuspõhine voogedastusteenus instrumenteerib valitsetud jälgimiskava ja laseb iga olulise muudatuse läbi eksperimenteerimisplatvormi ette määratletud mõõdikute, võimsusarvutuste ja kaitsepiiretega taasesituse jõudlusele ja lahkumisele. Ümberkujundatud sisseelamisvoog nägi ülevaadetes parem välja, kuid kontrollitud test näitas, et see vähendas esimese nädala säilitamist, nii et meeskond pööras selle tagasi enne laia väljalaskmist, päästmine, mis on platvormi kulust palju väärtuslikum.

**Riigisektor.** Digiteenuste amet instrumenteerib oma toetuste taotlusvoo privaatsust austava, nõusolekut teadva jälgimiskavaga ja viib läbi kontrollitud eksperimente vormi sõnastuse ja paigutuse üle. Lehtri analüüs paljastas konkreetse sammu, kus kolmandik taotlejaid loobus. Eksperiment selgema juhisega suurendas lõpuleviimist märkimisväärselt, vähendades nii pooleli jäänud taotlusi kui ka kõnekeskuse mahtu, kogudes samal ajal ainult vähimat vajalikku käitumuslikku andmestikku.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Tooteanalüütika ja eksperimenteerimise ROI ilmneb otse tulemustes: kõrgem konversioon, säilitamine ja lõpuleviimine ning, otsustavalt, kahjulike muudatuste tarnimise vältimise kulu. Eksperimenteerimine on üks väheseid praktikaid, mis kvantifitseerib oma väärtuse ise, sest iga test raporteerib tõusu või kaotuse, mille see ära hoidis. Hea instrumenteerimine korrutab iga tooteotsuse tulu, asendades aimdused tõenditega, ja põhitähtmõõdik joondab paljud meeskonnad sama edu definitsiooni juurde.

Kasutuselevõtu kulu hõlmab analüütika- ja eksperimenteerimistööriistu, inseneeriavaeva hästi instrumenteerimiseks, analüütilist oskust testide rangeks läbiviimiseks ja privaatsusprogrammi üldkulu nõusoleku jaoks. Kaaluge seda mitte-omaksvõtmise kulu vastu: tarnitakse muudatusi, mille mõju on teadmata, võidetakse vaidlusi staaži, mitte tõendite abil, aetakse taga edevusmõõdikuid, mis meelitavad, samal ajal kui toode seisab, ja regulatiivne kokkupuude hooletust andmekogumisest. Juhtkonnale on pakkumine see, et eksperimenteerimine muudab tootearenduse mõõdetavaks, isekorrigeeruvaks protsessiks ja et esimene ärahoitud halb väljalase tasub sageli kogu programmi ära.

## Antimustrid ja lõksud

- Sündmuste lisamine ilma jälgimiskavata, mis toodab ebajärjekindlaid, kasutuid andmeid.
- Eksperimentide piilumine ja lõpetamine, kui need näevad olulised välja, täites valepositiivseid.
- Paljude mõõdikute testimine ja pidutsemine selle üle, mis juhuslikult olulisena ilmub.
- Alavõimsusega testide läbiviimine, mis ei suuda tuvastada efekti, mida nad taotlevad.
- Edevusmõõdikute optimeerimine, mis tõusevad, peegeldamata tõelist väärtust.
- Asendajamõõdiku mängimine nii kõvasti, et tõeline eesmärk kannatab.
- Käitumuslike andmete varumine ilma nõusoleku või määratletud eesmärgita.
- Negatiivsete tulemuste logimata jätmine, nii et organisatsioon kordab ebaõnnestunud teste.

## Küpsusmudel

1. **Algatamine.** Instrumenteerimine on hõre või ebajärjekindel, otsused tehakse arvamuse ja staaži põhjal, eksperimente ei toimu ja raporteeritakse edevusmõõdikuid nagu registreerumiste koguarv. Nõusolekut käsitletakse hooletult.
2. **Arendamine.** Mõnda sündmust jälgitakse, kuid taksonoomia triivib meeskondade vahel. Aeg-ajalt toimuvad ad hoc A/B-testid ilma võimsusarvutusteta, lehtreid ja säilitamist vaadatakse mitteametlikult ning põhitähtmõõdikut on pakutud, kuid see pole veel sisse juurdunud.
3. **Standardimine.** Valitsetud jälgimiskava ja järjepidev taksonoomia on dokumenteeritud, versioonitud ja valideeritud vastuvõtul üle iga meeskonna. Lehtreid, kohorte ja säilitamist analüüsitakse rutiinselt, eksperimendid jooksevad jagatud platvormil ette määratletud mõõdikute, võimsusarvutuste ja kaitsepiiretega ning privaatsust ja nõusolekut käsitletakse korralikult organisatsiooni ulatuses.
4. **Juhtimine.** Praktikat mõõdetakse lähtetasemete vastu: instrumenteerimise katvust ja sündmuskvaliteedi veamäärasid jälgitakse, eksperimendi kiirust ja testiga väravdatud väljalaskete osa raporteeritakse, kaitsepiirde rikkumisi ja piilumist tabatakse automaatselt ning põhitähtmõõdikut ja selle sisendmõõdikuid jälgitakse selgesõnaliste tapmislävedega. Andmekvaliteeti ja privaatsusvastavust auditeeritakse kindla rütmiga, mitte ei eeldata.
5. **Orkestreerimine.** Eksperimenteerimine on vaikeväärtus iga olulise muudatuse jaoks, instrumenteerimist omatakse ja jälgitakse nagu torustikku ning jagatud tulemushoidla, mis sisaldab negatiivseid ja lamedaid tulemusi, laseb organisatsioonil kumulatiivselt õppida ja ummikuid pensionistada. Analüütika on lõimitud toote- ja riskiplaneerimisega, privaatsust austav kavandi poolest ning mõõdikute komplekti skoopitakse pidevalt uuesti, kui toode, turg ja regulatsioonid nihkuvad.

## Arutelumõtted

- Milline on teie toote tõeline põhitähtmõõdik ja kas kõik on selles kokku leppinud?
- Millised teie raporteeritud mõõdikutest on edevusnumbrid, mis lähevad ainult ülespoole?
- Kas teie meeskonnad arvutavad enne eksperimentide läbiviimist statistilist võimsust või piilavad ja lõpetavad?
- Kus on teie instrumenteerimisel pimealad, mis peidavad kasutaja valu?
- Kuidas hoiate analüütika privaatsust austavana, õppides siiski, mida vajate?
- Väikese liiklusega funktsioonide puhul, millal on tarni-ja-vaatle vastuvõetav versus täielik eksperiment?

## Põhijäreldused

- Instrumenteerige tahtlikult valitsetud jälgimiskava ja järjepideva taksonoomiaga.
- Analüüsige lehtreid, kohorte, säilitamist ja kaasatust, mitte ainult hankimist.
- Viige läbi rangeid eksperimente: võimsusarvutused, ette määratletud mõõdikud, piilumist pole.
- Ankurdage põhitähtmõõdikule, mis on seotud tõelise väärtusega, ja kaitske end edevusmõõdikute vastu.
- Koguge vähim käitumuslik andmestik selge nõusoleku ja tugeva valitsemisega.
- Käsitlege instrumenteerimist tootena ja ehitage kumulatiivne eksperimenteerimiskultuur.
- Lame või negatiivne eksperimenditulemus on väärtuslik tõend, mitte ebaõnnestumine.

## Viited ja lisalugemine

- Ron Kohavi, Diane Tang ja Ya Xu, "Trustworthy Online Controlled Experiments."
- Alistair Croll ja Benjamin Yoskovitz, "Lean Analytics."
- Eric Ries, "The Lean Startup."
- Avinash Kaushik, "Web Analytics 2.0."
- Georgi Georgiev, "Statistical Methods in Online A/B Testing."
- Regulation (EU) 2016/679, General Data Protection Regulation (GDPR).
- Douglas W. Hubbard, "How to Measure Anything."
