# 10.10 Tarkvarainseneeria majandus

## Ülevaade ja motivatsioon

Tarkvarainseneeria majandus on distsipliin, mis teeb inseneeriaotsuseid väärtuse ja kulu terminites, ebakindluse all, aja jooksul. See on arutluskäik, mis vastab küsimustele, mida juhtkond tegelikult esitab. Kas see on ehitamist väärt? Milline neist kolmest võimalusest annab parima tulu? Mis maksab meile selle süsteemi omamine järgmisel kümnendil, mitte ainult selle tarnimine sel kvartalil? Kas peaksime selle [tehnilise võla](https://en.wikipedia.org/wiki/Technical_debt) nüüd tasuma või edasi lükkama ja intressi maksma? Iga teekaart, hange, platvormiinvesteering ja moderniseerimisprogramm on põhjas majanduslik argument. See peatükk nimetab distsipliini, mis teeb need argumendid selgeks, võrreldavaks ja kaitstavaks.

Üksiku meeskonna jaoks võib majanduslik arutlus jääda mitteametlikuks, sest vale otsuse kulu on väike ja parandatakse kiiresti. Ettevõtte või valitsusorganisatsiooni jaoks on panused suured, raha on teiste inimeste oma ja otsuseid uurivad rahandus, audiitorid ja avalikkus. Programm, mis näib odav, sest keegi luges ainult ehituskulu ja ignoreeris aastaid käitamist, litsentsimist, tuge ja lõplikku asendamist, ületab oma eelarve süngelt usaldusväärselt. Ettepanekut, mis lubab tulu, kuid ei sõnasta kunagi oma eeldusi, ei saa vaidlustada, võrrelda ega vastutusele võtta. Tarkvarainseneeria majandus annab teile jagatud, kvantitatiivse keele, et napp kapital voolaks tööle, mis loob kõige rohkem väärtust.

See peatükk on selle käsiraamatu läbivalt kasutatava [investeeringutulu](https://en.wikipedia.org/wiki/Return_on_investment) (ROI) ja [omamise kogukulu](https://en.wikipedia.org/wiki/Total_cost_of_ownership) (TCO) arutluse analüütiline selgroog. Portfelli- ja programmijuhtimine (peatükk 10.1) otsustab, *mida* rahastada; see peatükk pakub majanduslikku meetodit, *kuidas* otsustada. See seostub hankega (peatükk 10.3), kus need arvutused õigustavad ehita-versus-osta ja lepingu valikuid; kulu, FinOpsi (finantsoperatsioonid, st pilve- ja käitusaegse kulutuse distsiplineeritud juhtimine) ja rohelise tarkvaraga (peatükk 9.4), mis muudab käitamiskulu majanduse operatiivseks praktikaks; avastustorustiku ja tulemustega (peatükk 11.1), kus väärtushüpoteese kujundatakse ja testitakse; tehnilise võlaga otsustamises ja valitsemises (peatükk 1.5); ning tarkvara hooldusega (peatükk 3.7), kuhu omamise kulu pikk saba tegelikult maandub.

## Põhiprintsiibid

- **Väärtus ja kulu on mõlemad hinnangud.** Käsitlege iga numbrit vahemikuna eeldustega, mitte faktina. Aus ebakindlus võidab vale täpsuse.
- **Rahal on ajaväärtus.** Dollar täna on väärt rohkem kui dollar järgmisel aastal; diskonteerige tulevased rahavood enne võimaluste võrdlemist.
- **Otsustage omamise kogukulu, mitte ostuhinna põhjal.** Ehitus on sissemakse; käitamine, tugi ja säilitamine on hüpoteek.
- **Otsuse jaoks loevad ainult tulevased kulud ja tulud.** [Uppunud kulud](https://en.wikipedia.org/wiki/Sunk_cost) on kadunud; ignoreerige neid, kui valite, mida järgmisena teha.
- **Igal valikul on [alternatiivkulu](https://en.wikipedia.org/wiki/Opportunity_cost).** Asjakohane võrdlus on alati sama raha, inimeste ja aja parim alternatiivne kasutus.
- **Viivitusel on hind.** [Viivituse hind](https://en.wikipedia.org/wiki/Cost_of_delay), väärtus, millest loobutakse, kui otsus või tarne ootab, on sageli mudeli suurim ja enim ignoreeritud number.
- **Tehke äriloo ümberlükatavaks.** Sõnastage eeldused nii selgelt, et tegelikkus saab hiljem need õigeks või valeks tõestada.

## Soovitused

### Toetage otsuseid majanduse alustel

Ehitage jagatud sõnavara enne, kui ehitate arvutustabeleid. Eristage *väärtust* (kasu, mida sidusrühm saab) *kulust* (mis tarbitakse selle tootmiseks) ja väljendage mõlemat *rahavoogudena*, raha liikumisena sisse või välja kindlatel aegadel. Kuna maksed järgmisel aastal on väärt vähem kui täna, rakendage *[raha ajaväärtust](https://en.wikipedia.org/wiki/Time_value_of_money)*: diskonteerige tulevased rahavood nüüdisväärtusele, kasutades diskontomäära, mis kajastab teie [kapitali hinda](https://en.wikipedia.org/wiki/Cost_of_capital) või ametlikku määra. *Ettepanek* on siis konkureerivate võimaluste rahavoogude struktureeritud võrdlus määratletud horisondil. Nõudke, et iga oluline ettepanek sõnastaks oma horisondi, diskontomäära ja eeldused ühel lehel, nii et ülevaatajad vaidlevad sisu üle, mitte ei pööra matemaatikat tagurpidi.

### Otsustage selgesõnaliselt ebakindluse ja riski all

Tarkvaraotsuseid tehakse puuduliku teabega. Teisiti teeselda on viga. Modelleerige ebakindlust, mitte peitke seda. Kasutage kolme punkti hinnanguid (optimistlik, tõenäoline, pessimistlik) üksikute numbrite asemel ja arvutage *[eeldatav väärtus](https://en.wikipedia.org/wiki/Expected_value)*, kaaludes tulemusi nende tõenäosusega. Tagajärgedega valikute puhul käitage [tundlikkusanalüüsi](https://en.wikipedia.org/wiki/Sensitivity_analysis): muutke kahte või kolme sisendit, mis kõige rohkem loevad, ja vaadake, kas soovitus pöördub. Eristage *riski* (kvantifitseeritavad tõenäosused) sügavast *ebakindlusest* (teadmata tõenäosused) ning eelistage võimalusi, mis säilitavad paindlikkust, kui ebakindlus on kõrge. Etapiviisiline kohustus, mis lubab teil peatuda, suunda muuta või panust kahekordistada pärast õppimist, on sageli väärt rohkem kui odavam kõik-või-mitte-midagi panus.

### Sobitage otsustusmeetod kasumit taotlevate ja avalike kontekstidega

Kasumit taotlevad organisatsioonid optimeerivad tavaliselt finantstulu, kasutades [nüüdisväärtust](https://en.wikipedia.org/wiki/Net_present_value), ROI-d ja tasuvusaega, kapitali hinna vastu. Mittetulundus- ja avaliku sektori asutused optimeerivad missiooni väärtust, teenuse tulemusi, võrdsust ja avaliku raha haldurlust ning nad ei saa iga kasu taandada tulule. Kasutage mõlemas keskkonnas sama analüütilist aparaati, kuid valige eesmärgifunktsioon ausalt. Valitsuses on [kulu-tulu](https://en.wikipedia.org/wiki/Cost%E2%80%93benefit_analysis) ja kulutõhususe analüüs, ametlikud diskontomäärad ja kogu eluea kulude arvestus sageli kohustuslikud. Monetiseerige seda, mida saab monetiseerida, ja ülejäänu puhul kasutage selgeid, dokumenteeritud mittefinantskriteeriume, mitte smugeldage neid sisse kohandustegurina. Mõlemas maailmas on distsipliin sama: tehke eesmärk ja kompromissid nähtavaks.

### Hinnake kulu enam kui ühe meetodiga

Ükski üksik hindamislähenemine ei ole üksi usaldusväärne, seega triangulatsioon. Kombineerige *analoogia* (võrdlus sarnase varasema tööga), *eksperdiarvamus* (struktureeritud sisend kogenud inseneridelt, nt wideband Delphi või planeerimispoker), *dekompositsioon* (jaotage töö ja koondage hinnangud alt-üles) ja *parameetrilised mudelid* (valemipõhised, nagu [COCOMO II](https://en.wikipedia.org/wiki/COCOMO), kalibreeritud teie andmetele). Kus teil on empiiriline läbilaskevõime, eelistage ajaloolisi voo andmeid spekulatiivsele mõõtmisele. Väljendage hinnanguid alati vahemikena usaldusega, hinnake uuesti, kui õpite, ja eraldage *pingutuse* hinnang *kuupäeva* kohustusest. Nende kahe segamine on viis, kuidas hinnangutest saavad murtud lubadused.

### Arvutage TCO, ROI, NPV ja tasuvusaega järjepidevalt

Võtke kasutusele väike, standardne tööriistakomplekt ja rakendage seda ühtlaselt, et võimalusi saaks portfelli üle võrrelda. *Omamise kogukulu* summeerib kõik kulud kogu eluea jooksul: ehitus, juurutamine, litsents, käitamine, tugi, turve ja pensionistamine. *ROI* väljendab netokasu protsendina kulust. *Nüüdisväärtus (NPV)* diskonteerib iga tulevase rahavoo tänasele ja summeerib need; positiivne NPV tähendab, et võimalus loob väärtust teie diskontomääral. *[Tasuvusaeg](https://en.wikipedia.org/wiki/Payback_period)* on aeg algse väljaminekute tagasi teenimiseks. See on lihtne ja intuitiivne, kuid pime kõige suhtes pärast tasakaalupunkti ja raha ajaväärtuse suhtes, seega kasutage seda ainult koos NPV-ga. Standardiseerige horisont ja diskontomäär üle võrreldavate võimaluste, muidu on võrdlus mõttetu.

### Hinnake tehnilist võlga ja viivituse hinda

Tehke kaks tavaliselt nähtamatut kulu selgeks. *Tehniline võlg* käitub nagu finantsvõlg: kiirteed laenavad kiirust praegu ja võtavad intressi hiljem, aeglasema tarne, rohkemate vigade ja kõrgema käitamiskuluna. Hinnake intressi, kui palju võlg igat tulevast väljalaset maksustab, nii et valik see tekitada või tasuda muutub majanduslikuks, mitte moraalseks otsuseks (vt peatükke 1.5 ja 3.7). *Viivituse hind* on väärtus, mis kaob iga ajaühiku eest, mil väärtuslik asi hilineb. Selle kvantifitseerimine muudab ähmased „me peaksime kiirustama“ instinktid päris prioriseerimiseks, kõige otsesemalt Weighted-Shortest-Job-First järjestamise kaudu. Meeskonnad, kes viivitust hindavad, lõpetavad kasutusmäära optimeerimise ja hakkavad väärtust optimeerima.

### Väärtustage immateriaalset ja ehitage äriloo

Paljud suurimad kasud vastanduvad puhtale dollarinumbrile: vähenenud risk, parem turbepositsioon, arendaja tootlikkus, brändiusaldus, missiooni tulemused, valikuvõimalus. Teeselda, et need on null, kallutab iga otsuse käegakatsutava poole. Väärtustage need ikkagi. Monetiseerige proksidega, kus see on usutav (vältitud rikkumise kulu, säästetud tunnid korda koormatud määr). Kus te ei saa, hinnake neid selgesõnaliselt nimetatud kriteeriumide vastu ja kandke neid finantsmudeli kõrval. Koondage tervik *äriloona*: probleem, kaalutud võimalused (sealhulgas mitte-midagi-tegemine), kulud ja kasud horisondil, peamised eeldused ja riskid, soovitus ning mõõdikud, mille põhjal hiljem hindate, kas see töötas. Hoidke see elavana ja vaadake see tegelike näitajate vastu üle, et teie organisatsioon õpiks paremini hindama.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| Üksikasjalik kvantitatiivne modelleerimine (NPV, TCO) | Range, võrreldav, auditeeritav; sunnib eeldused päevavalgele | Aeganõudev; vale täpsus, kui sisendid on nõrgad; võib välistada mõõtmata |
| Kerged heuristikad (tasuvusaeg, viivituse hind) | Kiired, intuitiivsed, lihtne edastada | Ignoreerib ajaväärtust või pika saba kulusid; jäme suurte kohustuste jaoks |
| Üksiku numbri hinnangud | Lihtsad, otsustavad, lihtne ümber planeerida | Peidavad ebakindlust; muutuvad valedeks lubadusteks; karistavad ausust |
| Vahemikud ja eeldatav väärtus | Aus riski suhtes; toetab etapiviisilisi otsuseid | Raskem edastada; võib tunduda põiklevana sidusrühmadele, kes tahavad ühte numbrit |
| Immateriaalse monetiseerimine proksidega | Hoiab suured kasud mudelis; võimaldab kompromisse | Proksid on vaidlustatavad; risk toota mugavaid numbreid |
| Täielik kogu eluea TCO analüüs | Ennetab ehita-odavalt-käita-kalliselt üllatusi | Nõuab käitamiskulu andmeid, mida paljudel meeskondadel varakult pole |

Korduv pinge on range ja kiiruse vahel. Raske finantsmodelleerimine parandab suuri, pöördumatuid, kalleid otsuseid, kuid on raisatud, isegi kahjulik, väikestel, tagasipööratavatel, kus see lihtsalt pesab ette määratud vastuse arvutustabeli autoriteediga puhtaks. Küpsed organisatsioonid kohandavad analüüsi panuste suurusega: ühelehekülgne viivituse hinna argument rutiinse funktsiooni jaoks, täielik NPV-ja-TCO äriloo mitmeaastase platvormi või hanke jaoks. Teine pinge on täpsuse ja aususe vahel. Üksik enesekindel number on lihtsam tegutsemiseks, kuid sageli vale. Vahemik on tõene, kuid raskem kohustuda. Lahendus on otsustada vahemike ja eeldatava väärtusega, seejärel kohustuda etapiviisilistesse järkudesse, nii et säilitate võimaluse kurssi parandada, kui tõendid saabuvad.

## Küsimused meeskonnaga arutamiseks

1. **Kas eraldame pingutuse hinnangu kuupäeva kohustusest ja kas triangulatsioonime hinnanguid, mitte ei usalda ühte numbrit?** Üksik enesekindel number on lihtne ümber planeerida ja sageli vale ning hetkel, kui vahemikupõhine pingutuse hinnang kõveneb fikseeritud kuupäevaks, karistatakse ausust ja hinnang muutub murtud lubaduseks. Triangulatsioon: kombineerige analoogia, eksperdiarvamus, dekompositsioon ja ajalooline läbilaskevõime ning eelistage päris voo andmeid spekulatiivsele mõõtmisele. Väljendage hinnanguid vahemikena usaldusega ja hinnake uuesti, kui õpite. Suure programmi jaoks rahanduse ja auditi uurimise all on see vahe kaitstava prognoosi ja numbri vahel, mida keegi vaidlustada ei saa. Tooge hiljutine hinnang, mis libises, ja küsige, kas see oli pingutuse hinnang, mida hallati kalendrisse.

2. **Kas hindame viivituse hinda ja kasutame seda töö järjestamiseks või optimeerime ikka kasutusmäära?** Viivituse hind, väärtus, mis kaob iga ajaühiku eest, mil väärtuslik asi hilineb, on sageli mudeli suurim ja enim ignoreeritud number. Meeskonnad, kes seda iial ei hinda, optimeerivad kõigi hõivatuna hoidmist, mis vaikselt nälgitab kõige väärtuslikumat tööd. Kvantifitseerige see ja järjestage Weighted-Shortest-Job-First abil, nii et töö, mis kaotab ootamisega kõige rohkem väärtust, läheb esimesena. See korraldab teekaardid ümber ja raamistab „me peaksime kiirustama“ päris prioriseerimisena. Tooge kaks või kolm käimasolevat algatust ja hinnake, mida igaüks viivituse nädala kohta maksab; kui te ei suuda, on see lünk, mida sulgeda.

3. **Kas meie äriloo otsustavad kogu eluea TCO põhjal mitte-midagi-tegemise lähtetaseme vastu ja kas rangus on sobitatud panustega?** Ehitus on sissemakse; käitamine, litsentsimine, tugi ja lõplik asendamine on hüpoteek ning programm, mis loeb ainult ehituskulu, ületab oma eelarve süngelt usaldusväärselt. Iga tõsine ettepanek peaks võrdlema võimalusi (sealhulgas mitte-midagi-tegemist) standardsel horisondil jagatud diskontomääral ja sõnastama oma eeldused ühel lehel, nii et ülevaatajad vaidlevad sisu, mitte aritmeetika üle. Kohandage pingutus: ühelehekülgne viivituse hinna argument rutiinse funktsiooni jaoks, täielik NPV-ja-TCO juhtum mitmeaastase platvormi või hanke jaoks. Raske modelleerimine väikesel, tagasipööratavalt otsusel lihtsalt pesab ette määratud vastuse arvutustabeli autoriteediga puhtaks. Tooge hiljutine otsus ja küsige, kas käitamiskulu, mitte kleebishind seda juhtis.

4. **Millist diskontomäära kasutame võimaluste võrdlemiseks aja jooksul ja kas oleme testinud, kas soovitus elab üle teise määra?** Raha ajaväärtus tähendab, et dollar viiendal aastal ei ole dollar täna, ometi jätavad paljud ettepanekud diskonteerimise täielikult vahele või matavad määra, milles keegi pole kokku leppinud. Standardiseerige üks määr ja üks horisont üle võrreldavate võimaluste, muidu on võrdlus aritmeetika, mis on riietatud arusaamaks. Konkureeriv kaalutlus on, et määr ise on vaidlustatav: liiga madal ja meelitate kaugeletulevaid megaprojekte, liiga kõrge ja nälgitate investeeringuid, mis tasuvad aeglaselt. Tooge kasutatud määr, kust see tuli (teie kapitali hind või ametlik avaldatud määr) ja tundlikkusanalüüs, mis näitab, mis määral soovitus pöördub. Ettevõtte rahanduse ja eriti valitsuse jaoks on määr sageli kohustuslik, näiteks ametlik hindamismäär, ja dokumenteerimata või ebajärjekindel määr on täpselt see, mida audiitor esimesena vaidlustab.

5. **Kui algatus alatoimib, kas otsustame eeldatava tulevase väärtuse põhjal ja ignoreerime juba kulutatut ning kas oleme rahastuse struktureerinud nii, et saame tegelikult peatuda?** Uppunud kulud on kadunud, kuid need avaldavad võimsat tõmmet: meeskonnad kaitsevad ebaõnnestuvaid pingutusi juba sisse valatud raha, mitte alles oleva väärtuse põhjal. Konkureeriv surve on päris, sest peatumine tundub raiskamise tunnistamisena ja kannab poliitilist kulu, seega tuleb distsipliin ehitada rahastamisse, mitte jätta seda sellele, kuidas keegi hetkel end tunneb. Eelistage etapiviisilisi kohustusi, mis on iseseisvalt väärtuslikud ja lasevad peatuda, suunda muuta või panust kahekordistada pärast iga järku, ühe pöördumatu panuse asemel. Tooge käimasolev pingutus, mis on maha jäänud, lõpetamiseks jäänud kulu võrreldes eeldatava allesoleva kasuga ja punkt, kus järgmine rahastusvärav langeb. Ettevõtte või valitsuse portfellis nimetage, kellel on volitus programm peatada ja kas rahastuse struktuur annab neile päris otsustuspunkti, sest kohustus ilma väravata on kohustus, mida keegi peatada ei saa.

6. **Kas oleme oma eesmärgifunktsiooni osas ausad ja kas väärtustame immateriaalset selgesõnaliselt, mitte ei käsitle seda nullina?** Mõned suurimad kasud, vähenenud risk, turbepositsioon, arendaja tootlikkus, missiooni tulemused ja valikuvõimalus, vastanduvad puhtale dollarinumbrile ning teeselda, et need on null, kallutab iga otsuse käegakatsutava ja lühiajalise poole. Konkureeriv risk on vastupidine viga: mugava numbri tootmine ja oletuse riietamine vale täpsusega. Otsustage tahtlikult, milliseid kasusid monetiseerite usutavate proksidega (vältitud rikkumine, säästetud tunnid korda koormatud määr) ja milliseid hindate nimetatud mittefinantskriteeriumide vastu, mida kantakse mudeli kõrval. Tooge hiljutine otsus, kus immateriaalne loeb, ja küsige, kas seda hinnati, skoorati või vaikselt maha jäeti. Avaliku sektori asutuse jaoks on see veel teravam: missiooni väärtust, võrdsust ja avaliku raha haldurlust ei saa kõiki tuluks taandada, seega valige eesmärgifunktsioon avalikult ja dokumenteerige mittefinantskriteeriumid, mitte smugeldage neid sisse kohandustegurina.

## Sektori vaade

**Idufirma.** Üheksa kuu rajaga on domineeriv majanduslik number viivituse hind: iga nädal, mille teie vähesed insenerid põhitootest eemal veedavad, on tulu ja õppimine edasi lükatud. Hoidke analüüs ühel lehel ja eelistage kaubavõimekuse ostmist ehitamise asemel, et napp inseneeria tähelepanu jääks eristajale. Jätke keerulised NPV mudelid vahele; ligikaudne kogu eluea võrdlus ja kõva kulupiir on piisavad, et tabada ehita-odavalt-käita-kalliselt lõksu enne, kui see hammustab.

**Väikeettevõte.** Teil pole finantsanalüütikut, seega hoidke meetod lihtne ja aus: võrrelge iga võimaluse omamise täiskulu, tellimus pluss selle tarbitud töötunnid, mitte-midagi-tegemisega. Ehita-versus-osta otsus soosib peaaegu alati ostmist, sest süsteem, mida te hooldada ei saa, muutub eelarvestamata käitamiskuluks, mis vaikselt kasvab. Hinnake investeeringuid lühikese, intuitiivse tasuvusaja, mitte diskonteeritud mudelite põhjal ja jälgige kohakohast hinnakujundust, mis näib odav, kuni skaleerite.

**Suurettevõte.** Väljakutse on võrreldavus paljude meeskondade ja pika portfelli üle: standardiseerige üks diskontomäär, üks horisont ja üks tööriistakomplekt (NPV, TCO, viivituse hind), et konkureerivaid ettepanekuid saaks samal alusel järjestada. Hinnake tehnilise võla intressi ja viivituse hinda selgesõnaliselt, sest skaalal ületavad need pealkirja ehituskulud. Tehke äriloo elavateks dokumentideks, mida vaadatakse tegelike näitajate vastu üle, nii et hindamise täpsus paraneb ning rahandus ja audit näevad, miks kapital voolas sinna, kuhu see voolas.

**Riigisektor.** Kulu-tulu analüüs, ametlik diskontomäär ja kogu eluea kulude arvestus on sageli kohustuslikud ning eesmärk on avalik väärtus, mitte tulu, seega monetiseerige seda, mida usutavalt saate, ja hinnake ülejäänut selgete, avaldatud kriteeriumide vastu. Sõnastage iga eeldus avalikult mitte-midagi-tegemise lähtetaseme vastu, sest audiitorid ja avalikkus testivad neid. Struktureerige rahastus iseseisvalt väärtuslikeks järkudeks, nii et iga etapi kasud realiseeritakse ja mõõdetakse enne järgmise kohustumist ning nii et programmi saab peatada, jättes uppunud avaliku raha hätta jätmata.

## Näited

**Idufirma.** Kuue inimesega idufirma üheksa kuu rajaga vaidleb, kas ehitada oma arveldussüsteem või maksta majutatud süsteemi eest. Ühel lehel võrdlevad asutajad kahte võimalust kaheksateistkümne kuu horisondil: ehitus näib paberil odavam, kuid maksab ette kolm inseneri-kuud ja viivituse hind (tulu, mis lükkub edasi, kui need insenerid põhitoodet ei tarni) ületab tellimustasu mitmekordselt. Nad ostavad majutatud arvelduse, kaitsevad oma napi inseneeriaaja eristaja jaoks ja vaatavad otsuse üle ainult siis, kui hinnakujundus või maht matemaatikat muudab.

**Suurettevõte.** Jaemüüja kaalub oma e-kaubanduse pinu ümberplatvormimist versus olemasoleva paikamise jätkamist. Inseneeria-ja-rahanduse meeskond ehitab viieaastase mudeli ettevõtte diskontomääral, võrreldes kolme võimalust (mitte-midagi-tegemine, järkjärguline refaktoreerimine ja täielik ümberplatvormimine) TCO põhjal üle ehituse, pilve käitamiskulu, litsentsimise ja toe. Nad kvantifitseerivad status quo tehnilise võla intressi (tõusvad intsidendimäärad ja aeglustuv väljalasketempo) ja funktsioonide viivituse hinna, mida vana pinu toetada ei saa. Ümberplatvormimine näitab kõrgemat ettemaksukulu, kuid positiivset NPV-d kolmandaks aastaks ja madalamat käitamiskulu pärast seda. Tundlikkusanalüüs kinnitab, et soovitus peab, kui pilvehinnad ei tõuse järsult. Nad rahastavad selle etappidena, mis on seotud vahe-eesmärkidega, mitte ühe pöördumatu kohustusena.

**Riigisektor.** Asutus, mis moderniseerib toetuste süsteemi, peab esitama kulu-tulu analüüsi, kasutades ametlikku diskontomäära ja kogu eluea kulude arvestust. Kuna peamised kasud on missiooni tulemused (kiirem, täpsem, võrdsem teenus), monetiseerib meeskond seda, mida usutavalt saab (vähenenud kõnekeskuse koormus, vähem ekslikke makseid, vältitud pettus), ja hindab ülejäänut selgete avaliku väärtuse kriteeriumide vastu, mitte ei leiuta dollarinumbreid. Äriloo esitab mitte-midagi-tegemise lähtetaseme, sõnastab oma eeldused avalikult auditi jaoks ja struktureerib rahastuse iseseisvalt väärtuslikeks järkudeks, nii et iga etapi kasud realiseeritakse ja mõõdetakse enne järgmise kohustumist.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Tarkvarainseneeria majanduse praktiseerimise tulu on parem kapitali jaotus: raha, inimesed ja aeg voolavad tööle, mis loob kõige rohkem väärtust. Mehhanism on kolmekordne. Esiteks vältitud raiskamine: ettepanekud, mis ei läbi ausat NPV või TCO testi, lükatakse tagasi enne, kui need tarbivad aastate kulu. Teiseks parem järjestamine: viivituse hinna hindamine viib kõige väärtuslikuma töö ettepoole, liitudes tulusid üle portfelli. Kolmandaks vähem kalleid üllatusi: kogu eluea kulude arvestus ennetab klassikalist viga rahastada odavat ehitust ja saada varitsetud kalli käitamise poolt.

Praktika kulu on tagasihoidlik: analüütiku aeg mudelite ehitamiseks, distsipliin eeldusi sõnastada ja kultuuritöö, et juhid otsustaksid diskonteeritud, kogu eluea numbrite, mitte pealkirjahindade põhjal. *Mittepraktiseerimise* kulu on suurem, kuid hajus. Te ülehindate süstemaatiliselt käegakatsutavat ja lühiajalist, alahindate võlga ja viivitust ning avastate käitamiskulud alles pärast seda, kui need on vältimatud. Raamistage distsipliin juhtkonnale kvaliteedikontrollina iga teise investeerimisotsuse kohal. See ei lisa uut kulurida nii palju kui teeb iga olemasoleva kulurea vastutatavaks. Üks vältitud madala väärtusega programm või üks täpne TCO prognoos, mis ennetab käitamiskulu lõhkemist, tasub kogu praktika kordades ära.

## Antimustrid ja lõksud

- **Ostuhind kogukuluna.** Otsustamine ehitus- või litsentsitasu põhjal, ignoreerides aastaid käitamist, tuge ja lõplikku asendamist.
- **Uppunud kulu kohustus.** Ebaõnnestuva pingutuse jätkamine juba kulutatud raha, mitte eeldatava tulevase väärtuse tõttu.
- **Täpsusteater.** Kümnekohalised arvutustabelid, mis on ehitatud oletatud sisenditele, andes valeautoriteeti ette määratud järeldusele.
- **Raha ajaväärtuse ignoreerimine.** Lähiaja ja kaugema tuleviku rahavoogude võrdlemine, justkui dollar viiendal aastal võrdub dollariga täna.
- **Immateriaalne kui null.** Riski, turbe, tootlikkuse ja missiooni väärtuse välistamine, sest neid on raske hinnastada, kallutades iga otsuse mõõdetava poole.
- **Hinnang lubadusena.** Vahemikupõhise pingutuse hinnangu käsitlemine fikseeritud kuupäeva kohustusena, seejärel kalendri järgi haldamine.
- **Hindamata tehniline võlg.** Kiirteede võtmine ilma intressi arvestamata, kuni tarnet liituv maks muutub kriisiks.
- **Viivituse hinna pimedus.** Meeskonna kasutusmäära ja ühikukulu optimeerimine, ignoreerides palju suuremat hilinemisest kaotatud väärtust.

## Küpsusmudel

**Tase 1 (algatamine).** Otsuseid õigustatakse pealkirjahinna ja sisetunde põhjal, reaktiivselt ja juhtumi kaupa. Diskonteerimist, TCO-d ega sõnastatud eeldusi pole. Hinnangud on üksikud numbrid, mida käsitletakse lubadustena. Tehniline võlg ja viivituse hind on igas mudelis nähtamatud.

**Tase 2 (arendamine).** Suuremad investeeringud kannavad ligikaudset äriloo mõne kulu ja kasuga ning mõningaid käitamiskulusid arvestatakse. Ilmub lihtne tasuvusaeg või ROI, kuid raha ajaväärtust ja kogu eluea kulude arvestust rakendatakse ebaühtlaselt ja need varieeruvad meeskonniti. Hinnangud kannavad vahel vahemikke, kuigi praktika on ebajärjekindel.

**Tase 3 (standardimine).** Standardne majanduslik tööriistakomplekt (NPV, TCO, ROI, viivituse hind) jagatud diskontomäära ja horisondiga on dokumenteeritud ja rakendatud järjepidevalt üle portfelli. Ebakindlust modelleeritakse vahemike ja eeldatava väärtusega. Tehnilist võlga hinnatakse ja prioriseeritakse. Äriloo võrdlevad mitte-midagi-tegemise lähtetaset, sõnastavad oma eeldused ja on auditeeritavad.

**Tase 4 (juhtimine).** Prognoose mõõdetakse tegelike näitajate vastu ja kontrollitakse andmetega. Hindamise täpsust, realiseeritud ROI-d, käitamiskulu versus projektsiooni ja viivituse hinna tulemusi jälgitakse lähtetasemete vastu ning oluline hälve käivitab ülevaatuse. Äriloo kannavad määratletud edumõõdikuid ja lõpetamiskriteeriume, mida jõustatakse tõendite, mitte sentimendi põhjal, ning diskontomäära ja tundlikkuse eeldusi valideeritakse ajalooliste tulemuste vastu, nii et numbreid kontrollitakse, mitte ainult ei toodeta.

**Tase 5 (orkestreerimine).** Majanduslik arutlus on pidev, kalibreeritud ja lõimitud portfelli, hanke ja riskiplaneerimisega. Äriloo on elavad dokumendid, mida vaadatakse üle, kui tõendid saabuvad, ja hindamise täpsus paraneb aja jooksul, sest tulemused toidavad tagasi. Viivituse hind juhib järjestamist, immateriaalset väärtustatakse selgesõnaliselt ja etapiviisiline rahastus säilitab valikuvõimaluse, nii et organisatsioon kohanduvalt tasakaalustab kapitali ümber tööle, mis loob kõige rohkem väärtust, kui tingimused nihkuvad.

## Arutelumõtted

- Kui palju finantsrangust tasub rakendada tagasipööratavale, madala kuluga otsusele, enne kui analüüs maksab rohkem kui otsus?
- Millist diskontomäära peaks teie organisatsioon kasutama ja kui palju soovitus muutub, kui seda varieerite?
- Millal on immateriaalse monetiseerimine tõeline arusaam ja millal mugava numbri tootmine?
- Kuidas hinnata tehnilise võla intressi piisavalt veenvalt, et juhtkond rahastaks selle tagasimaksmist?
- Kuidas kaaluda avaliku sektori kontekstis võrdsust ja missiooni tulemusi, mis vastanduvad monetiseerimisele, puhtamate finantstuludega võimaluste vastu?
- Kas äriloo tuleks tegelike näitajate vastu üle vaadata ja kes vastutab, kui realiseeritud väärtus prognoosist erineb?

## Põhijäreldused

- Tarkvarainseneeria majandus teeb väärtuse-ja-kulu kompromissid selgeks, võrreldavaks ja kaitstavaks: see on selles käsiraamatus läbivalt kasutatava ROI ja TCO arutluse analüütiline selgroog.
- Otsustage omamise kogukulu põhjal kogu eluea jooksul, mitte ostuhinna põhjal, ja diskonteerige tulevased rahavood, et raha ajaväärtust austataks.
- Käsitlege hinnanguid vahemikena ebakindluse all, triangulatsioonige kulu mitme meetodiga ja ärge iial laske pingutuse hinnangul kõveneda fikseeritud kuupäeva lubaduseks.
- Hinnake tavaliselt nähtamatuid kulusid, tehnilist võlga intressina ja viivituse hinda loobutud väärtusena, sest need on sageli mudeli suurimad numbrid.
- Väärtustage immateriaalset selgesõnaliselt, mitte käsitlege seda nullina, ja valige kasumit taotlev või avalik eesmärgifunktsioon ausalt.
- Ehitage elavaid äriloosid, mis sõnastavad eeldused ja võimalused, sealhulgas mitte-midagi-tegemise, kohandage rangus panustega ja vaadake prognoose tegelike näitajate vastu üle, et organisatsioon õpiks paremini hindama.

## Viited ja lisalugemine

- Barry W. Boehm, *Software Engineering Economics*
- Barry W. Boehm jt, *Software Cost Estimation with COCOMO II*
- IEEE Computer Society, *SWEBOK Guide* (Software Engineering Economics knowledge area)
- Donald G. Reinertsen, *The Principles of Product Development Flow* (viivituse hind, WSJF)
- Steve McConnell, *Software Estimation: Demystifying the Black Art*
- Douglas W. Hubbard, *How to Measure Anything: Finding the Value of Intangibles in Business*
- Ward Cunningham, "The WyCash Portfolio Management System" (tehnilise võla metafoor)
- Philippe Kruchten, Robert Nord ja Ipek Ozkaya, *Managing Technical Debt*
- Mark Schwartz, *The Art of Business Value* ja *A Seat at the Table*
- U.S. Office of Management and Budget, Circular A-94 (juhised ja diskontomäärad kulu-tulu analüüsiks)
- HM Treasury, *The Green Book: Central Government Guidance on Appraisal and Evaluation*
