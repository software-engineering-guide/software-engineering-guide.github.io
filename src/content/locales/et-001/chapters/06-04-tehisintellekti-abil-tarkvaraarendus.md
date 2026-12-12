# 6.4 Tehisintellekti abil tarkvaraarendus

## Ülevaade ja motivatsioon

Tehisintellekti kodeerimisabilised suudavad nüüd genereerida koodi, lõpetada funktsioone, kirjutada teste, selgitada tundmatuid süsteeme ja aidata teil [refaktoreerida](https://en.wikipedia.org/wiki/Code_refactoring). Hästi kasutatuna kiirendavad need rutiinset tööd. Need alandavad barjääri tundmatutesse keeltesse ja raamistikesse. Need võtavad tüüpkoodilt rutiini.

Halvasti kasutatuna põhjustavad need päris kahju. Need võivad uputada koodibaasi usutavalt välja nägeva, kuid peenelt vale koodiga. Need võivad tuua sisse turvaauke, luua litsentsimiskokkupuudet ja õõnestada nende inseneride oskusi, kes neile toetuvad. Tehisintellekti abil arendus on korraga päris tootlikkuse tööriist ja päris risk. Erinevus peitub peaaegu täielikult selle ümber oleva inseneridistsipliinis.

Suurte meeskondade jaoks on väljakutse järjepidevus ja ohutus mastaabis. Kui sajad arendajad kasutavad tehisintellekti abilisi, liituvad väikesed individuaalsed harjumused organisatsiooni tulemusteks. Kui kõik aktsepteerivad soovitusi kriitikata, tõusevad ülevaatuskoormus ja defektimäärad. Kui annate selged normid, head vaikeseaded ja tugeva verifitseerimise, tõstavad samad tööriistad läbilaset kvaliteeti langetamata. Tootlikkuse lugu on ka nüansirikkam, kui tarnijate väited vihjavad. Päris kasud varieeruvad ülesande järgi laialt ning naiivne mõõtmine, näiteks aktsepteeritud soovituste lugemine, eksitab teid.

Ettevõtte ja valitsuse keskkonnad lisavad teravamaid piiranguid. Koodi, mis puudutab reguleeritud süsteeme, käsitleb tundlikke andmeid või käitab kriitilist taristut, ei saa usaldada ainult sellepärast, et selle tootis tehisintellekt. Litsentsi päritolu loeb, kui genereeritud kood võib kajastada treeningandmeid piiravate litsentside all. Mõned organisatsioonid peavad hoidma lähtekoodi kohapeal ja ei saa seda üldse välistesse teenustesse saata. Selgete jõustatavate normide seadmine tehisintellekti abi jaoks on nüüd osa vastutustundlikust inseneerijuhtimisest. Saadaolevate abiliste seas on Anthropicu Claude'i mudelitele ehitatud tööriistad üks juhtiv valik teiste kõrval; allolevad praktikad kehtivad, millise iganes te omaks võtate.

*Vt ka:* peatükk 2.5 (koodiülevaatus ja koostöö), peatükk 2.4 (testimisstrateegia) ja peatükk 6.5 (vastutustundlik ja usaldusväärne tehisintellekt).

## Põhiprintsiibid

- Insener, mitte abiline, vastutab iga commit'itud rea eest.
- Tehisintellekti genereeritud kood on kavand, mida üle vaadata ja verifitseerida, mitte kunagi valmis toode, mida usaldada.
- Verifitseerimise vaev peaks skaleeruma koodi riskiga, mitte sellega, kui enesekindel väljund välja näeb.
- Mõõtke tootlikkust tulemustega, mis loevad (tarnitud väärtus, kvaliteet, tsükliaeg), mitte soovituste arvuga.
- Kaitske end genereeritud koodi kaudu sisse toodud turva- ja litsentsimisriskide vastu.
- Säilitage ja kasvatage inimliku inseneeria oskust; ärge laske abilistel seda õõnestada.
- Olge läbipaistev selle suhtes, kus ja kuidas tehisintellekti abi kasutatakse.

## Soovitused

### Kasutage tehisintellektiga paarisprogrammeerimist kavandamise ja uurimise tööriistana

Suunake abilised ülesannetele, kus need säravad ja vead on odavad tabada: tüüpkood, testide karkass, vormingu teisendused, tundmatu koodi selgitamine ja lähenemiste uurimine. Käsitlege nende väljundit esimese kavandina. Püsige juhiistmel. Lugege, mõistke ja redigeerige iga soovitust, mitte aktsepteerige autopiloodil. Tundmatutes valdkondades kasutage abilist õppimiseks, kuid kontrollige selle väiteid autoriteetse dokumentatsiooni vastu. Abilised võivad leiutada API-sid ja väärkirjeldada käitumist täieliku enesekindlusega.

### Vaadake tehisintellekti genereeritud kood üle, testige ja verifitseerige see usaldamatu sisendina

Andke tehisintellekti genereeritud koodile sama põhjalik kontroll, mida annaksite uue meeskonnaliikme koodile, või rohkem. Inimülevaataja peaks seda piisavalt hästi mõistma, et seda selgitada ja hooldada. „Tehisintellekt kirjutas selle“ ei ole iial vastuvõetav vastus küsimusele „miks see töötab?“. Nõudke teste ja olge valvas tehisintellekti genereeritud testide suhtes, mis lihtsalt väidavad praegust käitumist, mitte kavandatud käitumist. Käitage [staatilist analüüsi](https://en.wikipedia.org/wiki/Static_program_analysis), turbeskaneerimist ja sõltuvuste kontrolle. Kõrge riskiga koodi (autentimine, [krüptograafia](https://en.wikipedia.org/wiki/Cryptography), finantsloogika, ohutussüsteemid) puhul käsitlege tehisintellekti väljundit lähtepunktina, mis nõuab eksperdi inimverifitseerimist, mitte iial autoriteetsena.

### Mõõtke tootlikkust ausalt ja seadke realistlikud ootused

Jätke vahele edevusmõõdikud nagu aktsepteerimismäär või genereeritud read. Vaadake selle asemel tarne- ja kvaliteedisignaale aja jooksul: tsükliaeg, muudatuse ebaõnnestumise määr, defekti läbipääsu määr ja arendajate teatatud tõhusus. Kasud on päris, kuid ebaühtlased: mõne ülesande jaoks suured, teiste jaoks tühised või negatiivsed. Aeg, mis säästetakse koodi kirjutamisel, võib uuesti kaduda selle ülevaatamisel ja silumisel. Seadke juhtkonnaga ootused vastavalt, et investeering toetuks tõenditele, mitte hypele, ning et meeskondi ei survestataks iial aktsepteerima ohtlikke soovitusi lihtsalt mõõdiku täitmiseks.

### Hallake turva- ja litsentsimisriske

Skaneerige genereeritud koodi haavatavuste ja ebaturvaliste mustrite suhtes. Abilised võivad treeningandmetest ebaturvalisi idioome reprodutseerida. Ärge iial kleepige saladusi, mandaate ega tundlikke andmeid välistesse teenustesse saadetavatesse viipadesse. Eelistage tööriistu, mis vastavad teie andmekäsitlusnõuetele, sealhulgas kohapealset või privaatset juurutust, kus lähtekood ei tohi keskkonnast lahkuda. Käsitlege ka litsentsimist. Genereeritud kood võib sarnaneda litsentsitud treeningandmetele, seega kasutage tööriistu ja poliitikaid, mis seda riski vähendavad, hoidke päritolu, kus saate, ja suunake kõik kahtlane õigusülevaatusse. Jälgige sõltuvuste päritolu, mida abiline soovitab, sest see võib soovitada hüljatud või pahatahtlikke pakette.

### Seadke meeskonnanormid, avalikustamine ja oskuste hoidmine

Avaldage selge juhend selle kohta, millal ja kuidas tehisintellekti abi võib kasutada, milliseid andmeid ei tohi iial jagada ja millist verifitseerimist iga riskitase nõuab. Julgustage läbipaistvust tehisintellekti abil tehtud panuste kohta seal, kus see loeb ülevaatuse ja vastutuse jaoks. Hoidke inimoskusi tahtlikult teravana. Veenduge, et insenerid, eriti juuniorid, õpivad ikka põhitõdesid, mitte ei allhanki oma arusaamist. Rotatsioonis inimesi läbi töö, mis ehitab sügavat ekspertiisi, ja käsitlege ülemäärast toetumist meeskonna võimekuse päris pikaajalise riskina.

## Kompromissid: plussid ja miinused

| Mõõde | Tehisintellekti abi kasu | Tehisintellekti abi risk |
|---|---|---|
| Kiirus | Kiirem tüüpkood ja kavandamine | Aeg kaotatud vale koodi ülevaatamisele |
| Sisseelamine | Lihtsam sissepääs uutesse keeltesse/raamistikesse | Pealiskaudne arusaam, leiutatud API-d |
| Kvaliteet | Rohkem teste, kiiremad refaktoreerimised | Usutav, kuid peenelt vale kood |
| Turve | Võib soovitada parandusi ja skaneerimist | Võib tuua sisse haavatavusi |
| Oskused | Vabastab aega kõrgema väärtusega tööks | Õõnestab põhitõdesid, kui üle kasutada |
| Litsentsimine | Levinud mustrite kiirem taaskasutus | Päritolu ja litsentsi kokkupuude |

Keskne kompromiss on kiirus versus verifitseerimine. Tehisintellekt nihutab vaeva kirjutamiselt ülevaatamisele. Netokasu sõltub sellest, kas teie ülevaatus- ja verifitseerimispraktikad on piisavalt tugevad, et tabada seda, mida abiline valesti saab. Nõrk ülevaatus viib kvaliteedi languseni. Tugev ülevaatus ja selged normid püüavad kasu kinni.

## Küsimused meeskonnaga arutamiseks

1. **Millised osad meie koodibaasist on tehisintellekti abile täielikult keelatud ja kuidas seda piiri jõustame?** Ühtlane usaldus on lõks: sama kerge kontrolli rakendamine autentimisele, krüptograafiale, finantsloogikale ja ohutussüsteemidele nagu tüüpkoodile on see, kuidas peened enesekindlad vead jõuavad kriitilistele radadele. Suure meeskonna jaoks muudab välistatud või ainult eksperdiülevaatusega moodulite selgesõnaline nimekiri individuaalse otsustuse organisatsiooniliseks kaitsemeetmeks. Tooge oma koodibaasi riskikaart, oma praegune poliitika (kui on) ja kuidas te tegelikult takistaksite genereeritud koodil piiratud moodulisse jõudmast: torustiku kontrollid, omandireeglid või ülevaatusvärawad. Kaitse-, reguleeritud ja ohutuskriitilistes keskkondades peaksid mõned moodulid tehisintellekti abi täielikult välistama. Vastus peaks skaleerima verifitseerimise vaeva koodi riskiga, mitte iial sellega, kui enesekindel väljund välja näeb.

2. **Millised on meie päris muudatuse ebaõnnestumise ja defekti läbipääsu trendid pärast abiliste kasutuselevõttu ja kas mõõdame neid või arvame?** Tarnijate tootlikkuse väited ja aktsepteerimismäärade arvud on edevusmõõdikud, mis eksitavad, sest aeg, mis säästetakse koodi kirjutamisel, võib uuesti kaduda ülevaatamisel ja silumisel. Et juhtkond saaks investeerida tõendite, mitte hype'i põhjal, vajate tarne- ja kvaliteedisignaale aja jooksul: tsükliaeg, muudatuse ebaõnnestumise määr, defekti läbipääsu määr ja arendajate teatatud tõhusus. Tooge mis tahes päris numbrid, mis teil on, ja olge aus, kus teil neid pole. Risk, mida jälgida, on meeskonnad, keda survestatakse aktsepteerima ohtlikke soovitusi lihtsalt mõõdiku täitmiseks. Vastus peaks asendama soovituste arvud tulemusmõõdikutega ning seadma ootused, et kasud on päris, kuid ebaühtlased, mõne ülesande jaoks suured ja teiste jaoks negatiivsed.

3. **Kui genereeritud kood kajastab piiravalt litsentsitud treeningandmeid või toob sisse riskantse sõltuvuse, kes selle tabab ja millal?** Genereeritud kood võib sarnaneda litsentsitud materjalile või soovitada hüljatud või pahatahtlikke pakette ning see kokkupuude maandub teie tootes, olenemata sellest, kas keegi märkas. Ettevõtete ja valitsuse jaoks kannavad litsentsi päritolu ja tarneahela risk õiguslikku kaalu, mida „tehisintellekt kirjutas selle“ õlakehitus üle ei ela. Tooge oma praegune saladuste skaneerimine, litsentsikontrollid ja sõltuvuste päritolu jälgimine ning tehke kindlaks, kus torustikus igaüks jookseb. Arutage, mis suunab kahtlase koodi õigusülevaatusse ja kes selle otsuse omab. Kui saladusi saab kleepida välistesse tööriistadesse või kontrollimata pakette saab kontrollita liita, sulgege need lüngad enne, kui skaleerite abilise kasutust üle meeskonna.

4. **Kuidas hoiame inimesed, eriti juuniorid, õppimas põhitõdesid, mitte allhankimas oma arusaamist abilisele?** Oskuste atroofia on aeglane risk, mis iial ei ilmne selle kvartali kiiruses, siis ilmneb aastaid hiljem meeskonnana, kes ei suuda siluda, kavandada ega üle vaadata ilma viibata. Suure organisatsiooni jaoks on konkureeriv tõmme päris: abilised lasevad juunioritel inseneridel täna kiiremini tarnida ja surve täita tarne-eesmärke võitleb sügava ekspertiisi ehitamise aeglasema töö vastu. Tooge tõendeid selle kohta, kuidas teie inimesed tegelikult kasvavad: milline osa juunioritest suudab selgitada koodi, mille nad liitsid, kui palju abita probleemilahendust teie sisseelamine ikka nõuab ja kas ülevaatused tabavad pealiskaudset arusaama või lihtsalt pitseerivad töötava väljundi. Rotatsioonis inimesi tahtlikult läbi töö, mis ehitab meisterlikkust, ja käsitlege ülemäärast toetumist võimekuse riskina, mitte isikliku läbikukkumisena. Valitsuses ja pikaealistes kriitilistes süsteemides võib tööjõud vajada süsteemide ehitamist ja verifitseerimist aastakümneid ilma tarnija tööriistadeta, seega on koolitustee, mis garanteerib otsese põhitõdede õppimise, järjepidevuse nõue, mitte kena lisa.

5. **Milliseid abilisi meil tegelikult lubatakse kasutada, arvestades, kus meie lähtekood ja andmed peavad püsima, ja kuidas takistame saladuse jõudmist viibasse?** Andmekäsitluspiirangud otsustavad tööriista enne tootlikkust: abiline, mis voogedastab teie lähtekoodi välisele teenusele, võib olla otse diskvalifitseeritud, olenemata selle võimekusest. Suure meeskonna jaoks on pinge parima majutatud tööriista mugavuse ja nõude vahel, et varaline kood, mandaadid ja tundlikud andmed ei lahku teie piirist. Tooge oma andmeklassifikatsiooni kaart, juurutusvõimalused, mida iga kandidaattööriist pakub (majutatud, privaatne, kohapealne), ja konkreetsed kontrollid, mis hoiavad saladused viipadest eemal: commit-eelne skaneerimine, viibafiltreerimine ja inseneride koolitus. Otsustage, millised tööriistad on lubatud millistele koodiklassidele, ja tehke piir jõustatavaks, mitte nõuandvaks. Reguleeritud, kaitse- ja salastatud keskkondades võib kohapealne või õhuvaba juurutus olla ainus seaduslik valik ning lähtekoodi saatmine mis tahes välisele teenusele peab olema keelatud ja tehniliselt blokeeritud, mitte lihtsalt heidutatud.

6. **Kuidas muudame hajutatud individuaalsed harjumused järjepidevateks organisatsiooni normideks ja kes omab poliitikat, kui tööriistad arenevad?** Kui sajad arendajad improviseerivad igaüks oma lähenemist, liituvad väikesed harjumused organisatsiooni tulemusteks ja ebajärjekindel verifitseerimine on koht, kus defektid ja kokkupuude libisevad läbi. Konkureeriv kaalutlus on autonoomia: meeskonnad pahandavad rasket tsentraalset mandaati, kuid vaba-kõigile toodab ebaühtlast kvaliteeti ja jagatud kaitsemeedet pole. Tooge oma praegune juhend (kui on), tõendid selle kohta, kui ühtlaselt seda järgitakse, ja ettepanek heade vaikeseadete torustikku ehitamiseks, et ohutu tee oleks lihtne tee. Nimetage omanik, kes hoiab poliitika ajakohasena, kui abilised muutuvad iga paari kuu tagant, ja avalikustamisnorm, et ülevaatajad teaksid, millal tehisintellekti abi panust kujundas. Ettevõtte või avaliku asutuse jaoks siduge normid auditi ja vastutusega: dokumenteeritud jõustatud standard, mida audiitor saab kontrollida, võidab rahvapraktika, mis varieerub meeskonniti ja kaob, kui võtmeisik lahkub.

## Sektori vaade

**Idufirma.** Käputäie inseneride ja kasvuruumita, mida raisata, toetuge majutatud abilistele tüüpkoodi, testide ja tundmatute raamistike jaoks ning laske neil rutiinset tööd kiirendada. Hoidke üks vaieldamatu reegel: inimene, kes muudatust mõistab, vaatab üle iga liitmise, sest peen vale rida viieinimese koodibaasis ei saa kuhugi peituda ja pole kedagi teist, kes selle tabaks. Lisage vara saladuste skanner ja litsentsikontroll; need on odavad ja hoiavad ära kalleid vigu, mida te hiljem puhastada ei saa endale lubada.

**Väikeettevõte.** Teil tõenäoliselt pole turbespetsialisti ja eelarve on kitsas, seega eelistage abilisi, mis on manustatud tööriistadesse, mida te juba usaldate, eritellimusseadistuse asemel, mida peate hooldama. Raamistage risk lihtsas keeles: ärge iial kleepige kliendiandmeid ega mandaate välisesse viibasse ning käsitlege arveldust või autentimist puudutavat genereeritud koodi kavandina, mida verifitseerida, mitte valmis vastusena. Valige tarnijad, kelle andmekäsitluse tingimusi te tegelikult lugeda saate ja kelle tehisintellekti funktsioone saate välja lülitada, kui need halvasti käituvad.

**Suurettevõte.** Probleem on järjepidevus ja ohutus üle paljude meeskondade: jagatud normid riskitaseme järgi, kohustuslik ülevaatus ja skaneerimine torustikus ning ausad tarne- ja kvaliteedimõõdikud aktsepteerimisarvude asemel. Standardiseerige tööriistavalikud ja juurutusmudel, et varaline kood püsiks teie piiri sees, eelarvestage ülevaatuse ja parandamise kulu, mille abilised ülevaatajatele nihutavad, ning välistage või väravdage kõrge riskiga moodulid selgesõnaliselt. Hallake tehisintellekti abi valitsetud võimekusena omanikuga, mitte individuaalsete harjumuste hajutusena.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad iga valiku. Eelistage kohapealset või privaatset juurutust, kus lähtekood ja tundlikud andmed ei tohi keskkonnast lahkuda, keelake koodi saatmine välistesse teenustesse ja nõudke tehisintellekti abil tehtud panuste avalikustamist, et otsused püsiksid auditeeritavad. Kohustage turva- ja litsentsiskaneerimist kogu genereeritud koodil, välistage tehisintellekti abi ohutuskriitilistest ja salastatud moodulitest ning hoidke koolitustee, mis tagab, et avalik tööjõud suudab ehitada ja verifitseerida süsteeme ilma tarnija tööriistadeta nende omatavate süsteemide pika eluea jooksul.

## Näited

**Idufirma.** Kuue inseneriga SaaS-idufirma võttis tehisintellekti kodeerimisabilised kasutusele, et rutiinse tööga kiiremini liikuda. See toetus neile tüüpkoodi, testide ja tundmatu raamistikukoodi jaoks, kuid hoidis kindlat reeglit, et inimene, kes muudatust mõistis, pidi iga tõmbetaotluse üle vaatama, ning lisas torustikku saladuste skanneri ja litsentsikontrolli. Arveldus- ja autentimiskoodi jaoks käsitlesid insenerid tehisintellekti väljundit toore kavandina, mida verifitseerida rida realt, mitte usaldada. Nad jälgisid tsükliaega ja läbipääsenud defekte, mitte ei lugenud aktsepteeritud soovitusi, ja hoidsid kasud, laskmata kvaliteedil libiseda.

**Suurettevõte.** Suur e-kaubanduse ettevõte viis tehisintellekti kodeerimisabilised välja kaitsepiiretega. See keelas saladused viipades. See nõudis inimülevaatust, kusjuures ülevaatajalt oodati koodi mõistmist. See lisas torustikku turbeskaneerimise ja valis privaatse juurutuse, et varaline kood ei lahkuks kunagi keskkonnast. See mõõtis mõju tsükliaja ja muudatuse ebaõnnestumise määra kaudu, mitte aktsepteerimisarvude. See leidis kindlaid kasusid tüüpkoodil ja testidel, kuid nõudis maksekoodi jaoks eksperdiülevaatust, kus see käsitles tehisintellekti väljundit usaldamatuna.

**Riigisektor.** Kaitsetarkvara organisatsioon lubas tehisintellekti abi ainult kohapealse tööriista kaudu, mis hoidis salastatud ja tundliku koodi oma piiri sees. See keelas lähtekoodi saatmise mis tahes välisele teenusele. See nõudis tehisintellekti abil tehtud panuste avalikustamist koodiülevaatuses ja kohustas turva- ja litsentsiskaneerimist kogu genereeritud koodil. See välistas tehisintellekti abi täielikult teatud ohutuskriitilistest moodulitest. Juuniorinsenerid järgisid koolitusteed, mis tagas, et nad õppisid põhitõdesid otse, nii et tööjõud ei kaotaks võimet ehitada ja verifitseerida süsteeme ilma abita.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Motivatsioon on kiirem tarne ja vähem rutiini, et teie napp inseneriatalent saaks keskenduda kavandile, otsustusvõimele ja rasketele probleemidele. ROI ilmneb lühenenud tsükliajana sobivate ülesannete jaoks ja paranenud arendajakogemusena, kuid ainult seal, kus verifitseerimine hoiab kvaliteedi kõrgel. Naiivsed ROI väited, mis põhinevad soovituste arvul, on eksitavad ja te peaksite need tagasi lükkama.

Omamise kogukulu sisaldab tööriistade litsentsimist, turvalist või kohapealset juurutust, turva- ja litsentsiskaneerimist ning tehisintellekti väljundi ülevaatamise ja parandamise sageli alahinnatud kulu. *Mitte*-omaksvõtmise kulu on konkurentsivõime: kaaslased võivad tarnida kiiremini ja meelitada talente, kes ootavad kaasaegseid tööriistu. Hooletu omaksvõtmise kulu on kvaliteedi erosioon, turvaintsidendid ja õiguslik kokkupuude. Esitage juhtkonnale juhtum pilootprojektiga, mis mõõdab päris tarne- ja kvaliteeditulemusi, koos konkreetse plaaniga normide, verifitseerimise ja andmekaitse jaoks.

## Antimustrid ja lõksud

- **Autopiloodi aktsepteerimine.** Soovituste commit'imine neid lugemata või mõistmata.
- **Edevusmõõdikud.** Edu hindamine aktsepteerimismäära või genereeritud ridade järgi.
- **Saladused viipades.** Mandaatide või tundlike andmete kleepimine välistesse tööriistadesse.
- **Tehisintellekti testide usaldamine.** Genereeritud testide aktsepteerimine, mis lukustavad praeguse käitumise, mitte kavandatud käitumise.
- **Päritolu eiramine.** Litsentsi ja sõltuvuste riskide tähelepanuta jätmine genereeritud koodis.
- **Oskuste atroofia.** Juunioritel arusaama allhankimise lubamine ja põhitõdede iial õppimata jätmine.
- **Ühtlane usaldus.** Sama madala kontrolli rakendamine ohutuskriitilisele koodile nagu tüüpkoodile.

## Küpsusmudel

1. **Algatamine.** Üksikisikud kasutavad abilisi ad hoc ja reaktiivselt; poliitikat ega mõõtmist pole; saladused ja intellektuaalomand on ohus ning genereeritud kood liidetakse sellise kontrolliga, mida iga inimene juhuslikult rakendab.
2. **Arendamine.** Põhiline kasutusjuhend ja andmereeglid on olemas ning mõni turbeskaneerimine jookseb, kuid praktika on meeskondade vahel ebajärjekindel: verifitseerimise sügavus varieerub inimese järgi, tootlikkuse väited on anekdootlikud ja kõrge riskiga koodi ei väravdata usaldusväärselt.
3. **Standardimine.** Normid riskitaseme järgi on dokumenteeritud ja jõustatud organisatsiooni ulatuses: kohustuslik inimülevaatus, turva- ja litsentsiskaneerimine torustikus, turvaline või kohapealne juurutus, kus nõutud, avalikustamispraktikad ja selgesõnaline nimekiri välistatud või ainult eksperdiülevaatusega moodulitest.
4. **Juhtimine.** Praktikat mõõdetakse ja kontrollitakse lähtetasemete vastu: tsükliaega, muudatuse ebaõnnestumise määra ja defekti läbipääsu määra jälgitakse enne ja pärast kasutuselevõttu, ülevaatuse ja parandamise kulu kvantifitseeritakse, saladuste lekke ja litsentsi kokkupuute intsidente loetakse ning jätka-või-peata otsused tööriistade ja laienemise kohta toetuvad sellele tõendile, mitte tarnijate väidetele.
5. **Orkestreerimine.** Tehisintellekti abi on pidevalt täiustatud ja lõimitud üle organisatsiooni: verifitseerimine on torustikku ehitatud vaiketeena, oskuste arendus on tahtlik ja jälgitav, poliitika kohandub, kui tööriistad muutuvad iga paari kuu tagant, ning organisatsioon hindab, asendab ja piiritleb abilisi rutiinselt ümber, kui tõendid ja riskipilt nihkuvad.

## Arutelumõtted

- Kuidas peaksid verifitseerimisnõuded erinema tüüpkoodi ja ohutuskriitilise koodi vahel?
- Millised tootlikkuse mõõdikud peegeldavad teie kontekstis tegelikult tehisintellekti abi väärtust?
- Millal, kui üldse, peaks tehisintellekti abil tehtud panused avalikustama?
- Kuidas vältida oskuste erosiooni, eriti juuniorinseneride puhul?
- Millised andmekäsitluspiirangud reguleerivad, milliseid tööriistu võite kasutada?
- Kuidas hallata genereeritud koodist tulenevat litsentsimise ja päritolu riski?

## Põhijäreldused

- Insener jääb vastutavaks; tehisintellekti väljund on usaldamatu kavand, mida verifitseerida.
- Skaleerige verifitseerimine riskiga ja iial ärge usaldage ohutuskriitilist tehisintellekti koodi ilma eksperdiülevaatuseta.
- Mõõtke päris tarne- ja kvaliteeditulemusi, mitte soovituste arvu.
- Kaitske end turva-, andmelekke- ja litsentsimisriskide vastu poliitika ja tööriistadega.
- Seadke selged normid ja säilitage tahtlikult inimlik inseneerioskus.

## Viited ja lisalugemine

- Nicole Forsgren, Jez Humble ja Gene Kim, *Accelerate: The Science of Lean Software and DevOps*.
- Andrew Ng, *Machine Learning Yearning* (realistlike ootuste ja mõõtmise kohta).
- OWASP Foundation, *OWASP Top 10 for Large Language Model Applications*.
- Peter Naur, *Programming as Theory Building* (arusaamise versus koodiartefaktide kohta).
- Titus Winters, Tom Manshreck ja Hyrum Wright, *Software Engineering at Google*.
- GitClear ja seotud tööstusuuringud tehisintellekti abil kirjutatud koodi kvaliteeditrendide kohta.
