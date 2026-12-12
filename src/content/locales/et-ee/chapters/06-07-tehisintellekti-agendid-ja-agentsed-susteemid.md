# 6.7 Tehisintellekti agendid ja agentsed süsteemid

## Ülevaade ja motivatsioon

**Tehisintellekti agent** on [suur keelemudel](https://en.wikipedia.org/wiki/Large_language_model) (LLM), mis on mähitud tsüklisse: sellele antakse eesmärk, see saab kutsuda tööriistu, see hoiab mingit mälu tehtu kohta ja see otsustab ise oma järgmise sammu, kuni eesmärk on täidetud või see loobub. See tsükkel on kogu erinevus agendi ja peatüki 6.3 lihtsate viip-vastus-kutsete vahel. Üksik kutse vastab küsimusele. Agent loeb oma e-kirja, otsib andmebaasist, avab pileti, kontrollib tulemust ja proovib uuesti. Mudel ei toodagi enam lihtsalt teksti; see valib tegevusi teie süsteemides.

See nihe muudab inseneeriaprobleemi. Kui mudel kirjutab ainult sõnu, on halb väljund halb lause. Kui mudel juhib tööriistu, võib halb väljund saata vale sõnumi, kustutada kirje või liigutada raha. Seega mõistetakse [intelligentset agenti](https://en.wikipedia.org/wiki/Intelligent_agent) kõige paremini usaldamatu planeerijana usaldatud süsteemi sees ning enamik teie tööst läheb selle piiramisele, mida see planeerija tohib teha. See peatükk ehitab otse peatüki 6.3 LLM-alustele, peatüki 6.5 usalduse ja vastutuse muredele ning peatüki 6.6 platvormipraktikatele.

Suurte meeskondade jaoks on panused sama palju organisatsioonilised kui tehnilised. Ettevõtted tahavad agente ühendada päris sisemiste süsteemidega (piletisüsteem, rahandus, kliendikirjed), mis tähendab, et agendid pärivad päris juurdepääsukontrollid ja päris muudatushalduse kohustused. Valitsus lisab avaliku vastutuse: autonoomne tegevus, mis mõjutab kodanikku, peab olema selgitatav, järelevalve all ja tagantjärele auditeeritav. Muster on võimas. Distsipliinita juurutatuna on see kiire viis vigu automatiseerida.

## Põhiprintsiibid

- Agent on mudel pluss tsükkel, tööriistad, mälu ja eesmärk. Risk elab tsüklis, mitte proosas.
- Piirake autonoomia ülesandega. Andke väikseim vabadus, mis töö ära teeb.
- Eelistage fikseeritud töövoogu, kui sammud on teada. Haarake lahtise autonoomia järele ainult siis, kui need pole.
- Käsitlege iga tööriista ründepinnana ja andke sellele vähimad õigused, millega see töötada saab.
- Pange inimene tsüklisse tagajärgedega või pöördumatute tegevuste jaoks ja tehke tagasipööramine odavaks.
- Hinnake ülesande edu, mitte seda, kuidas transkriptsioon loeb.
- Jälgige iga käiku. Tegevus, mida te rekonstrueerida ei saa, on tegevus, mida te valitseda ei saa.
- Lihtsaim kavand, mis töötab, on tavaliselt õige. Sageli see ei ole üldse agent.

## Soovitused

### Alustage töövoost, lisage autonoomiat ainult seal, kus peate

Kõige tavalisem viga on autonoomse agendi järele haaramine, kui fikseeritud torustik oleks piisanud. Kui te sammud juba teate (ekstraheeri väljad, valideeri need, otsi kirje, koosta vastus), kirjutage see orkestreeritud töövoona, kus mudel täidab konkreetseid pesasid. Autonoomia teenib oma koha, kui tee tõesti ei saa olla ette määratud, näiteks lahtise otsaga uuring või sortimine üle paljude võimalike tööriistade. Piirake autonoomia ülesandega: seadke sammude arvule ülempiir, piirake tööriistade komplekt sellega, mida see eesmärk vajab, ja seadke selge peatumistingimus. Hea reegel on anda mudelile täpselt nii palju vabadust, kui probleem nõuab, ja mitte kraadi rohkem.

### Tehke tööriistakasutus põhivõimekuseks ja tehke see ohutuks

Tööriistakasutus (nimetatud ka funktsioonikutsumiseks) on see, mis muudab mudeli agendiks. Määratlege iga tööriist täpse skeemiga, valideerige iga argument, mille mudel annab, ja rakendage [vähimate õiguste printsiipi](https://en.wikipedia.org/wiki/Principle_of_least_privilege): ainult lugemisega aruandlusagent saab ainult lugemisega mandaadid, mitte kunagi kirjutusjuurdepääsu, mida see võiks väärkasutada. Käitage tööriistu [liivakastis](https://en.wikipedia.org/wiki/Sandbox_(computer_security)), et halb kutse ei ulatuks oma kahjustusulatusest kaugemale. Eelistage paljusid kitsaid ühe otstarbega tööriistu mõnele laiale, sest kitsast tööriista on lihtsam arutada, õigustada ja auditeerida. See on sama vaoshoitus, mida peatükk 6.3 LLM-i tööriistakasutuse jaoks nõuab, tehtud keskseks.

### Kasutage selgesõnalisi arutlus- ja planeerimismustreid

Agendid töötavad paremini, kui nende mõtlemine on struktureeritud. Arutle-ja-tegutse mustris (populariseeritud ReAct-uuringu poolt) vahelduvad mudel olukorra üle arutlemine ja tegevuse tegemine, siis vaatleb tulemust enne uuesti arutlemist. Raskemate eesmärkide jaoks laske mudelil esmalt planeerida (jaotada alamülesanneteks) ja seejärel täita, et saaksite plaani üle vaadata ja isegi kinnitada enne mis tahes tööriista käivitamist. Hoidke need tsüklid jälgitavad ja katkestatavad. Plaan, mida saate lugeda, on plaan, mida saate peatada.

### Hoidke inimesed tsüklis tagajärgedega tegevuste jaoks

Otsustage tööriista ja tegevuse kaupa, kas mudel võib üksi tegutseda või peab esmalt küsima. Pööratavad madala panusega tegevused (otsimine, kavandamine) võivad jooksa järelevalveta. Tagajärgedega või pöördumatud (väliste sõnumite saatmine, raha liigutamine, tootmisandmete muutmine, kodaniku juhtumi otsustamine) vajavad [inimese tsüklis](https://en.wikipedia.org/wiki/Human-in-the-loop) väravat päris volitusega ei öelda. Kavandage pööratavust, kus saate: eelistage muudatuse lavastamist selle kinnitamisele ning tehke tagasivõtmine esmajärgu funktsiooniks, nii et eksitud tegevus maksab minuteid, mitte intsidenti.

### Käsitlege turvamudelit vastasseisu kontekstis

Agendid laiendavad peatükis 4.2 kirjeldatud ründepinda. Peamine oht on [viiba süstimine](https://en.wikipedia.org/wiki/Prompt_injection): pahatahtlikud juhised, mis on peidetud veebilehele, dokumenti või e-kirja, mida agent loeb ja järgib. Tihedalt seotud on [segadusse aetud asetäitja probleem](https://en.wikipedia.org/wiki/Confused_deputy_problem), kus ründaja petab privilegeeritud agenti oma seaduslikku juurdepääsu väärkasutama, näiteks andmeid lekitama tööriista kaudu, mida agendil on lubatud kutsuda. Eeldage, et mis tahes sisu, mida agent vastu võtab, võib olla vaenulik. Eraldage usaldatud juhised usaldamatutest andmetest, piirake tööriistu, et kaaperdatud agent ei jõuaks tundlike süsteemideni, ja ärge iial laske toorel mudeli väljundil käivitada pöördumatut tegevust ilma valideerimiseta.

### Hinnake ülesande edu ja testige regressioonidega mittedeterminismi

Hinnake agente selle järgi, kas nad täidavad ülesande, mitte selle järgi, kas transkriptsioon kõlab nutikalt. Ehitage hindamiskomplekt representatiivsetest eesmärkidest kontrollitavate edukriteeriumidega (kas pilet sai õige prioriteedi, kas tagasimakse vastas poliitikale) ja käitage seda iga viiba, mudeli või tööriista muudatuse korral. Kuna agendid on mittedeterministlikud, tõestab üksik käik vähe: käitage iga juhtumit mitu korda ja jälgige edukuse määra, mitte läbi- või kukkumist. See laiendab peatükkide 6.3 ja 6.2 (masinõppe inseneeria ja MLOps) võrguühenduseta ja võrgus hindamise distsipliini süsteemidele, mille väljund on tegevuste jada.

### Instrumenteerige käike jälgitavuse, kulu ja rikkekäsitluse jaoks

Te ei saa valitseda seda, mida te ei näe. Jälgige iga agendi käiku otsast lõpuni (peatükk 6.6): eesmärk, iga arutlussamm, iga tööriistakutse argumentide ja tulemusega, kulutatud tokenid ja lõpptulemus. See jälgimine on korraga teie silur, teie auditijälg ja teie kulumõõtur. Seadke kõvad eelarved sammudele, ajale ja kulutustele, sest agent, mis tsüklit teeb, võib põletada viivitust ja raha kiiresti. Käsitlege rikkeid selgesõnaliselt: proovige mmööduvaid tööriistavigu taas tagasilöögiga, kuid tuvastage tsüklid, kus mudel kordab ebaõnnestuvat tegevust, ja ebaõnnestuge ohutult, mitte vehkige.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused | Parim, kui |
|---|---|---|---|
| Fikseeritud töövoog (mudel täidab pesasid) | Ennustatav, odav, lihtne testida ja auditeerida | Jäik; läheb katki ettenägematutel radadel | Sammud on ette teada |
| Autonoomne üksik agent | Paindlik; käsitleb lahtise otsaga eesmärke | Raskem kontrollida, hinnata ja piirata | Teed ei saa ette määrata |
| Mitme agendi orkestreerimine | Paralleelsus; spetsialiseeritud rollid | Koordineerimiskulu, liituvad vead, suurem kulu | Ülesanne tõesti jaguneb sõltumatuteks osadeks |
| Järelevalveta tegevus | Kiire, vähe hõõrdumist | Vead täidetakse ilma kontrollita | Tegevused on pööratavad ja madala panusega |
| Inimese tsüklis värav | Ohutus, vastutus, pööratavus | Aeglasem; vajab ülevaatajate mahtu | Tegevused on tagajärgedega või pöördumatud |

Keskne pinge on autonoomia versus kontroll. Rohkem autonoomiat käsitleb rohkem olukordi, kuid nõuab rohkem kaitsepiirdeid, rohkem hindamist ja rohkem raha ning see ebaõnnestub viisidel, mida on raskem ennustada. Mitme agendi kavandid ahvatlevad meeskondi elegantsiga, kuid iga lisaagent lisab koordineerimiskulu ja veel ühe koha, kus väike viga võib liituda valeks tulemuseks. Lahendage pinge, alustades väikseima autonoomiaga, mis probleemi lahendab, ja lisades vabadust ainult siis, kui konkreetne ülesanne sunnib, alati paaritatuna vastava kaitsepiirdega.

## Küsimused meeskonnaga arutamiseks

1. **Kas see funktsioon tegelikult vajab agenti või oleks fikseeritud töövoog ohutum ja odavam?** Autonoomia on võluv, kuid enamikul töödel on teadaolevad sammud, mida orkestreeritud torustik käsitleb palju väiksema riskiga. Suure meeskonna jaoks tähendab vaikimisi agentide kasutamine, et iga rühm võtab enda peale hindamise, jälgimise ja turbe koormused, mida lihtsam kavand väldiks. Tooge konkreetne ülesanne ja küsige, kas selle sammud saab ette määrata; kui saab, on agent tõenäoliselt üleinseneerimine. Jätke lahtine autonoomia eesmärkidele, kus tee tõesti juhtumi kaupa varieerub. Vastus peaks suunama enamiku funktsioone töövoo poole ja jätma väikese tahtliku komplekti tõeliste agentidena.

2. **Iga tööriista kohta, mida meie agent saab kutsuda, mis on halvim asi, mida kaaperdatud agent sellega teha võiks, ja mis seda takistab?** Viiba süstimine ja segadusse aetud asetäitja rünnakud pöörduvad agendi enda seadusliku juurdepääsu teie vastu, seega on õige lääts vastasseisu oma (peatükk 4.2). Inventeerige iga tööriist, selle õiguste ulatus ja kas vastuvõetud sisu kaudu smugeldatud pahatahtlik juhis võiks selleni jõuda. Ettevõtete jaoks, kes ühendavad agente sisemiste süsteemidega, on see koht, kus vähimad õigused, liivakast ja inimväravad pöördumatutele tegevustele muutuvad päris. Tooge tööriistade nimekiri ja mandaadid, mida iga hoiab. Kui mis tahes tagajärgedega tegevus on kättesaadav ilma valideerimise või inimkontrollita, on see esimene asi, mis parandada.

3. **Kuidas me teaksime, et agendi edukuse määr langes, arvestades, et iga käik näeb usutav välja?** Agendid on mittedeterministlikud, seega transkriptsioon, mis loeb hästi, võib siiski olla teinud vale tegevuse ning üks roheline käik ei tõesta midagi. Küsige, kas teil on eesmärkide hindamiskomplekt kontrollitavate tulemustega, käitatud paljudes kordustes juhtumi kohta, et toota edukuse määr, mitte üksik läbipääs. Kõrge panusega või avalike juurutuste jaoks arutage, kuidas käikude jäljed lasevad teil täpselt rekonstrueerida, mis juhtus, kui midagi valesti läheb (peatükid 6.5 ja 6.6). Kui teie ainus signaal on kasutajate kaebused, olete juba liiga hilja. Vastus peaks rahastama hindamisraamistikku enne mastaapi, mitte pärast intsidenti.

4. **Millised selle agendi tegevused on tõeliselt pöördumatud, kellel on volitus neid kinnitada ja kas meil on ülevaatajate maht selle värava mehitamiseks?** Kiusatus on lasta mudelil kõikjal järelevalveta tegutseda, kuid inimvärav on päris ainult siis, kui nimetatud isik, kellel on volitus ei öelda, on kättesaadav, kui agent küsib. Suure meeskonna jaoks muutub kinnitusjärjekord, mida keegi ei oma, vaikselt pitseriks ja teie kavandatud ohutus aurustub mahu all. Tooge täielik nimekiri tegevustest, mida agent teha saab, märkige iga pööratav või pöördumatu ja hinnake madala kindlusega juhtumite igapäevane maht, mis maanduks ülevaatajale. Kaaluge värava hõõrdumist ja personalikulu vs järelevalveta vea kahjustusulatust ning eelistage pöördumatu tegevuse ümberkavandamist lavastatuks, tagasivõetavaks selle asemel, et lisada veel üks ülevaataja. Ettevõtte ja valitsuse keskkondades siduge iga tagajärgedega tegevus vastutava ametniku ja muudatushalduse kirjega, sest autonoomne tegevus, mis mõjutab kodanikku või klienti ja mida ükski inimene ei kinnitanud, on täpselt see rike, mille audit leiab.

5. **Kas jõuame mitme agendi kavandini, sest ülesanne tõesti jaguneb, või sellepärast, et see näeb elegantne välja?** Töö jaotamine spetsialiseeritud agentide vahel on võluv, kuid iga lisaagent lisab koordineerimiskulu ja veel ühe koha, kus väike viga liitub valeks tulemuseks. Suure organisatsiooni jaoks ei ole kulu ainult kulutus ja viivitus: mitme agendi süsteemi on palju raskem jälgida, hinnata ja selle üle arutleda, kui see ebaõnnestub, nii et valitsemiskoormus korrutub iga lisatud rolliga. Tooge ülesanne ja näidake konkreetselt, millised osad jooksevad sõltumatult ja paralleelselt, siis võrrelge mitme agendi versiooni mõõdetud edukuse määra ja kulu ühe agendiga samal hindamiskomplektil. Kui üks agent võidab või viigistab, on elegantne kavand üleinseneerimine. Reguleeritud või avalike juurutuste jaoks pidage meeles, et iga agent ahelas on veel üks komponent, mida järelevalveorgan peab saama kontrollida, seega on lisastruktuur, mida te õigustada ei saa, lisakohustus.

6. **Millised on agendi sammude, aja ja kulutuste kõvad eelarved ja kuidas tsüklis olev agent tabataks enne, kui see kulu või viivitust üles ajab?** Agent, mis kordab ebaõnnestuvat tegevust, võib raha ja aega hoiatamata põletada, seega on piiramatu autonoomia nii finantsrisk kui ka ohutusrisk. Suure meeskonna jaoks, kes käitab palju agente, võib üksik väärkäituv tsükkel tõsta pilvearve või ammendada kiirusepiirangu, mis nälgutab iga teist töökoormust, mis teeb käigu kohta ülempiirid jagatud operatiivseks mureks, mitte ühe meeskonna probleemiks. Tooge iga agendi praegused sammude, aja ja tokenite eelarved, häired, mis käivituvad, kui käik neid ületab, ja tsüklituvastus, mis ebaõnnestub ohutult, mitte ei vehi. Kaaluge kitsaid eelarveid, mis võivad seaduslikult raske ülesande katkestada, lõdvade vastu, mis lasevad kulul põgeneda. Ettevõtte ja valitsuse keskkondades, kus kulutusi tuleb prognoosida ja põhjendada, on agent, mille kulu on piiramatu, kuluartikkel, mida te eelarveülevaatuses ega auditis kaitsta ei saa.

## Sektori vaade

**Idufirma.** Tarnige üks kitsas agent, mis puudutab teie põhiväärtust, majutatud mudelil, väikseima tööriistakomplektiga, mis töö ära teeb, ning kõva ülempiiriga sammudele ja kulutustele. Seiske vastu mitme agendi demole: teie napp inseneeriatähelepanu on paremini kulutatud ühe agendi autonoomia piiramisele ja selle käikude jälgimisele kui rollide koordineerimisele, mida te hooldada ei suuda. Hoidke iga tagajärgedega tegevus ühe „kavanda, ära iial saada“ värava taga, nii et viga maksab klõpsu tagasivõtmiseks, mitte intsidenti.

**Väikeettevõte.** Teil pole kedagi, kes käitaks hindamisraamistikku või liivakasti, seega eelistage agente, mis on manustatud tööriistadesse, mida te juba usaldate, ja lülitage sisse ainult autonoomia, mida saate silmaga jälgida. Käsitlege iga agenti, mis saab teie nimel saata, maksta või kustutada, millegina, mille hoiate välja lülitatuna, kuni inimene iga tegevust kinnitab, sest vale automatiseeritud sõnum kliendile maksab teile suhte. Eelistage tarnijaid, kes näitavad teile, mida agent tegi, ja lasevad automatiseerimise välja lülitada.

**Suurettevõte.** Probleem on agentide valitsemine üle paljude meeskondade: jagatud mustrid autonoomia piiramiseks, vähimate õigustega tööriistamandaadid, liivakast, inimese tsüklis väravad ja otsast lõpuni jälgimine, et ükski rühm ei leiutaks kaitsepiirdeid uuesti. Ühendage agendid sisemiste süsteemidega samade juurdepääsukontrollide all, mida inimene hoiaks, väravdage pöördumatuid tegevusi nimetatud kinnitajate ja muudatushalduse taga ning hallake portfelli edukuse määra mõõdikute, käigu kohta eelarvete ja vastasseisu süstimistestimisega. Standardiseerige jälgimise ja hindamise kiht, et iga agendi käitumist saaks rekonstrueerida ja auditeerida.

**Riigisektor.** Hange, läbipaistvus ja avalik vastutus piiravad iga valikut. Hoidke agendid faktide kogumise ja kavandamise juures ning jätke iga kodanikku mõjutav otsus vastutavale inimesele, sest vastutust avaliku sektori otsuse eest ei saa mudelile delegeerida. Logige iga käik, et järelevalveorgan näeks, milliseid allikaid konsulteeriti ja mida tehti, nõudke tarnijatelt agendi tööriistade ja piirangute avalikustamist ning tõestage vastasseisu hindamiskomplektiga, et agent keeldub tegutsemast väljaspool oma piiratud volitusi.

## Näited

**Idufirma.** Viie inimesega analüütikaidufirma ehitab toe sorteerimisagendi. See loeb sissetuleva pileti, otsib dokumentatsioonist ja kas koostab vastuse või suunab pileti inimesele ning see on kogu tööriistakomplekt. Mandaadid on ainult lugemine pluss üks „loo kavand“ tegevus, mis iial ei saada, ilma et inimene saatmist klõpsaks. Iga käik jäljendatakse, et asutajad näeksid, miks pilet suunati sinna, kuhu see suunati, ja öine hindamiskomplekt viiekümnest päris piletist käitab agenti viis korda igaühe jaoks, et jälgida suunamise täpsuse määra. Kui konkurendi nutikas mitme agendi demo kiusab, jäävad nad ühe agendi juurde, sest nende ülesanne ei jagune.

**Suurettevõte.** Pank ehitab agendi, mis aitab operatsioonitöötajatel ebaõnnestunud makseid ühitada. See integreerub sisemiste süsteemidega samade juurdepääsukontrollide all, mida inimametnikul on, antud vähimate õigustega teenusemandaatide kaudu, mis on piiritletud ainult ühitamisele. Agent võib vabalt uurida (lugeda pearaamatuid, otsida tehinguajalugu), kuid iga tegevus, mis liigutab raha või redigeerib kirjet, lavastatakse ja nõuab nimetatud inimkinnitajat, rahuldades muudatushaldust. Vastuvõetud dokumente käsitletakse usaldamatuna viiba süstimise nüristamiseks, tööriistad jooksevad liivakastis ja iga käik jälgitakse otsast lõpuni auditi jaoks. Võrguühenduseta hindamiskomplekt väravdab iga mudeli või viiba muudatust ning käigu kohta eelarved piiravad samme ja kulutusi, nii et tsüklis agent ei saa kulu ega viivitust üles ajada.

**Riigisektor.** Toetuste asutus pilootib agenti, et aidata juhtumikorraldajatel koostada nõude fakte: kirjete tõmbamine, õiguskõlblikkuse reeglite kontrollimine ja kokkuvõtte kavandamine. Asutus tõmbab kõva joone: agent kogub ja kavandab, kuid inimene juhtumikorraldaja teeb ja omab iga otsuse, mis kodanikku mõjutab, sest vastutust avaliku sektori otsuste eest ei saa mudelile delegeerida (peatükk 6.5). Iga käik logitakse täielikult, näidates, milliseid allikaid konsulteeriti ja mida kavandati, et järelevalveorgan saaks mis tahes juhtumit auditeerida. Autonoomia on tahtlikult piiratud lugemise ja kavandamisega, tööriistad on vähimate õigustega ja liivakastis ning vastasseisu hindamiskomplekt kinnitab, et agent keeldub tegutsemast kaugemale faktide kogumisest.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Agendid toovad tulu, automatiseerides mitmesammulist tööd, mis varem vajas inimest süsteemide vahel klõpsama: sorteerimine, ühitamine, uuring ja rutiinsed operatsioonid. Väärtus ilmneb tööna, mis lõpetatakse ilma inimeseta igas sammus, kiirematest tsükliaegadest ja otsustusmahukate ülesannete jaoks vabastatud personalist. Kuna agendid ehitavad olemasolevatele LLM-idele ja tööriistadele, on tööprototüübini jõudmise aeg lühike, mistõttu meeskonnad üleehitavadki.

Omamise kogukulu on koht, kus agendid erinevad lihtsatest LLM-funktsioonidest. Lisaks järeldamiskulule maksate tööriistaintegratsioonide, liivakasti ja õiguste torusüsteemi, hindamisraamistiku, jälgimise ja jälgitavuse virna (peatükk 6.6) ning inimülevaatajate eest, kes kinnitusväravaid mehitavad. Tsüklis või halvasti piiratud agent lisab muutuva kulu, mis võib hoiatamata hüpata, seega on eelarved sammudele ja kulutustele osa kavandist, mitte järelmõte. Mitte-omaksvõtmise kulu on aeglasemad operatsioonid ja käsitsi vaev, mida teie konkurendid automatiseerivad. Hooletu omaksvõtmise kulu on autonoomne tegevus, mis saadab vale sõnumi, lekitab andmeid või teeb vastutamatu otsuse. Esitage juhtkonnale juhtum, paaritades ühe konkreetse automatiseerimissihi konkreetse plaaniga kaitsepiirete, hindamise ja inimjärelevalve jaoks ning olles aus, et kaitsepiirded on suurem osa kulust.

## Antimustrid ja lõksud

- **Agent, kui töövoog oleks piisanud.** Autonoomia täieliku riski võtmine ülesande puhul, mille sammud olid teada.
- **Ülelaiad tööriistad ja mandaadid.** Üks „tee kõike“ tööriist kitsaste vähimate õigustega asemel.
- **Viiba süstimise pimedus.** Usaldamatu sisu etteandmine agendile, kes hoiab päris õigusi.
- **Inimväravat pole pöördumatutele tegevustele.** Mudelil lubamine saata, maksta või kustutada ilma kontrollita.
- **Mitme agendi teater.** Lihtsa ülesande jaotamine agentide vahel, koordineerimiskulu maksmine ilma kasuta.
- **Tundepõhine hindamine.** Hindamine selle järgi, kuidas transkriptsioon loeb, mitte ülesande edukuse määra järgi.
- **Piiramatud tsüklid.** Ülempiiri pole sammudele, ajale ega kulutustele, nii et kinni jäänud agent põletab raha ja viivitust.
- **Jälgimata käigud.** Kirjet agendi tehtu kohta pole, nii et te ei saa siluda, auditeerida ega vastutada.

## Küpsusmudel

- **Tase 1, algatamine:** Agendid prototüübitakse ad hoc laia tööriistajuurdepääsu ja piirideta. Edu hinnatakse demodega, reaktiivselt, pärast millegi katkiminekut. Hindamiskomplekti, jälgimist ega inimväravat tagajärgedega tegevustel pole.
- **Tase 2, arendamine:** Mõnel agendil on piiratud tsüklid ja vähimate õigustega tööriistad ning põhijälgimine eksisteerib, kuid praktika varieerub meeskonniti. Käsitsi hindamiskomplekt tabab jämedaid regressioone mõnes projektis, samal ajal kui teistel pole ühtegi. Inimkinnitus kaitseb kõige ilmsemaid pöördumatuid tegevusi, kuid katvus on ebaühtlane ja dokumenteerimata.
- **Tase 3, standardimine:** Jagatud mustrid reguleerivad autonoomiat, tööriistaõigusi, liivakasti ja inimese tsüklis väravaid, dokumenteeritud ja jõustatud iga meeskonna üle. Iga tagajärgedega tegevus on väravdatud või valideeritud, agente jälgitakse otsast lõpuni ning automatiseeritud hindamiskomplekt edukuse määra skoorimisega jookseb igal muudatusel. Viiba süstimist käsitletakse püsiva ohuna määratletud vastusega.
- **Tase 4, juhtimine:** Agentide portfelli mõõdetakse ja kontrollitakse lähtetasemete vastu. Ülesande kohta edukuse määra, viiba süstimise kaitse läbimise määra, käigu kohta kulu ja sammude arvu, inimkinnituse viivitust ning tsükli või rikke intsidente jälgitakse mõõdikutena; tagasipööramise ja tapmise läved on jõustatud selle tõendi, mitte kaebuste põhjal. Käigu kohta eelarveid sammudele, ajale ja kulutustele seiratakse ning regressioon mis tahes mõõdikus käivitab tegevuse enne mastaapi, mitte pärast intsidenti.
- **Tase 5, orkestreerimine:** Autonoomia on sobitatud ülesande riskiga poliitika alusel ja seda kohandatakse pidevalt, kui tulemused saabuvad. Pidev võrguühenduseta ja võrgus hindamine seob agendi käitumise ärituludega ning organisatsioon pensionib, piiritleb ümber või annab uued õigused agentidele rutiinselt, kui riskipilt nihkub. Jälgimine, kulueelarved ja auditijäljed on ühtlased üle portfelli; süstimise ja segadusse aetud asetäitja kaitseid testitakse vastasseisus; vastutus autonoomsete tegevuste eest on selge ja auditeeritav.

## Arutelumõtted

1. Millistest teie praegustest LLM-funktsioonidest on vaikselt saanud agendid ja kas igaühe autonoomia on tahtlikult piiratud?
2. Mis on iga agendi tööriista puhul odavaim viis, kuidas ründaja saab seda süstitud sisu kaudu väärkasutada, ja mis seda takistab?
3. Kus olete valinud mitme agendi kavandid ja kas saate näidata, et koordineerimiskulu tasus end ära võrreldes ühe agendiga?
4. Millised agendi tegevused on tõeliselt pöördumatud ja kas igaüht neist saaks ümber kavandada pööratavaks või lavastatuks?
5. Kui agent teeks homme kahjuliku tegevuse, kas suudaksite täpselt rekonstrueerida, mida see tegi ja kes vastutas?

## Põhijäreldused

- Agent on LLM tsüklis tööriistade, mälu ja eesmärgiga. Risk elab tsüklis ja tööriistades, mitte tekstis.
- Eelistage fikseeritud töövoogu, kui sammud on teada; jätke autonoomia tõeliselt lahtise otsaga eesmärkidele ja piirake seda tihedalt.
- Tööriistakasutus on põhivõimekus. Andke igale tööriistale vähimad õigused, valideeritud skeem ja liivakast.
- Väravdage tagajärgedega ja pöördumatud tegevused inimese taga, kellel on päris volitus, ja kavandage odavat tagasipööramist.
- Käsitlege agente vastasseisu kontekstis: kaitske end viiba süstimise ja segadusse aetud asetäitja kuritarvituse vastu (peatükk 4.2).
- Hinnake ülesande edukuse määra üle paljude käikude ja jälgige iga käiku silumise, kulukontrolli ja auditi jaoks (peatükid 6.5 ja 6.6).
- Sageli on õige vastus mitte agenti üldse ehitada.

## Viited ja lisalugemine

- Shunyu Yao jt, *ReAct: Synergising Reasoning and Acting in Language Models*.
- Timo Schick jt, *Toolformer: Language Models Can Teach Themselves to Use Tools*.
- Anthropic, *Building Effective Agents* (inseneeriajuhised töövoogude versus agentide kohta).
- OWASP Foundation, *OWASP Top 10 for Large Language Model Applications* (sealhulgas viiba süstimine ja ülemäärane agentsus).
- Simon Willison, kirjutised viiba süstimisest ja tehisintellekti agentide „lethal trifecta“ kohta.
- Norman Hardy, *The Confused Deputy* (segadusse aetud asetäitja probleemi klassikaline sõnastus).
- Chip Huyen, *AI Engineering: Building Applications with Foundation Models*.
- Stuart Russell ja Peter Norvig, *Artificial Intelligence: A Modern Approach* (intelligentsed agendid ja ratsionaalne tegutsemine).
