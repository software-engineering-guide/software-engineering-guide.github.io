# 5.1 UX-i alused

## Ülevaade ja motivatsioon

[Kasutajakogemus](https://en.wikipedia.org/wiki/User_experience) (UX) tähendab inimeste (nende eesmärkide, kontekstide ja piirangute) mõistmist ning seejärel tarkvara kujundamist nii, et see aitaks neil vähima hõõrdumisega õnnestuda. See ei ole kaunistus, mis lõpus peale kantakse. See on töötamisviis, mis algab enne esimest koodirida ja jätkub kaua pärast väljalaset. See peatükk käsitleb uuringuid, modelleerimist ja [disainimõtlemise](https://en.wikipedia.org/wiki/Design_thinking) praktikaid, mis lasevad suurel organisatsioonil teha tooteotsuseid tõendite, mitte oletuste põhjal.

Suurte meeskondade jaoks on UX sama palju koordineerimisprobleem kui käsitöö. Kui kümned meeskonnad tarnivad ühte jagatud toote, kuhjuvad sobimatud mentaalmudelid, dubleeritud voogud ja vastuoluline terminoloogia segaseks tervikuks, mida ükski meeskond ei oma. Jagatud UX-i alus, mis on ehitatud ühistest personadest, kokkulepitud teekonnakaartidest ja dokumenteeritud [infoarhitektuurist](https://en.wikipedia.org/wiki/Information_architecture), annab igale meeskonnale sama kaardi kasutajast, nii et nende eraldi otsused annavad kokku sidusa kogemuse. Ilma selleta optimeerib iga meeskond kohapeal ja toode tervikuna ei anna mõtet.

Ettevõte ja riik tõstavad panuseid. Ettevõtte tarkvaral on sageli vangistatud kasutajad, kes ei saa minema kõndida, seega makstakse halva UX-i eest koolituses, tugipiletites, vigades ja kaotatud tootlikkuses, mitte inimeste lahkumises. Riigi teenused jõuavad sageli kogu avalikkuseni, sealhulgas kriisis olevate inimesteni, vanade seadmete, madala digiusalduse või ilma alternatiivse pakkujata inimesteni. Siin on UX-i kvaliteet õigluse ja kodanikuusalduse küsimus: halvasti kavandatud toetustaotlus võib kelleltki võtta toidu või peavarju, mitte sellepärast, et ta ei vasta tingimustele, vaid sellepärast, et ta ei suutnud vormi lõpetada.

## Põhiprintsiibid

- Kavandage päris inimestele, kes teevad päris ülesandeid päris tingimustes, mitte idealiseeritud kasutajale kiire ühenduse ja täieliku tähelepanuga.
- Uuringud vähendavad riski. Odavaim aeg vale oletus avastada on enne, kui olete selle peale ehitanud.
- Kasutajad ei oska usaldusväärselt öelda, mida nad teevad; jälgige käitumist, mitte ainult väljendatud eelistust.
- Keskenduge tööle, mida kasutaja üritab ära teha, mitte funktsioonile, mida soovite tarnida.
- Järjepidevus on funktsioon: sidus mentaalmudel üle toote vähendab kognitiivset koormust.
- [Ligipääsetavus](https://en.wikipedia.org/wiki/Accessibility) ja kaasatus on hea UX-i osa algusest peale, mitte hilisem vastavusvoor.
- Kvalitatiivsed ja kvantitatiivsed meetodid vastavad erinevatele küsimustele; kasutage mõlemat.
- Väike sagedane uuring võidab harvad raskekaalulised uuringud.

## Soovitused

### Looge pidev segameetodiline uuring

Püüdke kerge, kuid pideva uuringupraktika poole, mitte aeg-ajalt suurte uuringute poole. Intervjuud paljastavad motivatsioone ja mentaalmudeleid. [Kasutatavuse testimine](https://en.wikipedia.org/wiki/Usability_testing) paljastab, kus kavandid lagunevad; viis kuni kaheksa osalejat vooru kohta toob esile enamiku tõsistest probleemidest. Küsitlused mõõdavad hoiakuid mastaabis, kuid ei suuda selgitada „miks“. Analüütika ja instrumenteerimine näitavad, mida inimesed tegelikult teevad üle kogu populatsiooni. Siduge kvalitatiivne meetod (miks) kvantitatiivsega (kui palju), nii et leide nii selgitatakse kui ka mõõdetakse. Ja hoidke uuringuhoidlat, nii et sisenägemused jäävad otsitavaks ja taaskasutatavaks üle meeskondade, mitte ei kao ühe meeskonna slaididele.

### Modelleerige kasutajaid personade, teekonnakaartide ja jobs-to-be-done abil

Ehitage väike komplekt tõenditel põhinevaid personasid, mis jäädvustavad eesmärke, kontekste ja piiranguid, mitte demograafilisi karikatuure. Raamistage vajadusi kui tööd, mis tuleb ära teha (jobs-to-be-done), aluseks olev tulemus, mida kasutaja üritab saavutada, mitte funktsioon („kui ma kaotan töö, tahan kiiresti aru saada, milliseid toetusi mul on õigus saada, et saaksin üüri maksta“). See hoiab fookuse tulemustel, mitte funktsioonidel. Teekonnakaardid kujutavad kogu kogemust üle kanalite ja aja jooksul, tuues esile lüngad ja üleandmised, mida ükski üksik ekraan ei paljasta. Teenuste jaoks, millel on raske tagaplaani operatsioon (kõnekeskused, juhtumikorraldajad, täitmine), kasutage [teenuseplaane](https://en.wikipedia.org/wiki/Service_blueprint), et siduda esiplaani kogemus süsteemide ja töötajatega selle taga.

### Kavandage infoarhitektuur tahtlikult

Infoarhitektuur (IA) on see, kuidas sisu, funktsioone ja navigatsiooni struktureeritakse ja nimetatakse. Kasutage [kaardisorteerimist](https://en.wikipedia.org/wiki/Card_sorting) ja puutestimist, et tuletada see struktuur kasutajate mentaalmudelitest, mitte teie organisatsioonikaardist. Levinud rike suurtes organisatsioonides on sisemiste osakonnapiiride paljastamine ülataseme navigatsioonina. Looge kontrollitud sõnavara, nii et sama mõistet nimetatakse kõikjal samamoodi. [Interaktsioonidisain](https://en.wikipedia.org/wiki/Interaction_design) määratleb seejärel hetkest hetkeni käitumise: olekud, tagasiside, vigadest taastumise ja sammudevahelise voo.

### Rakendage disainimõtlemist pragmaatiliselt

Topeltteemandi mudel (hajutage, siis koondage, et määratleda õige probleem, seejärel hajutage ja koondage, et kavandada õige lahendus) on kasulik raam. Käsitlege seda siiski mõtteviisina, mitte jäiga väravatega protsessina. Praktikas käitage tihedaid ringe: raamistage hüpotees, visandage, testige käputäie kasutajaga ja õppige päevadega. Hoidke raskem avastamine tõeliselt uudsete või kõrge riskiga probleemide jaoks. Ja hoiduge „innovatsiooniteatrist“, kus töötoad toodavad kleepsmärkmeid, kuid mitte tarnitud muudatust.

### Lõimige UX tarnesse

Põimige disainerid ja uurijad tarnemeeskondadesse, mitte käitage eraldi „UX-i osakonda“, mis annab spetsifikatsioone üle müüri. Tehke uuringu leidudest prioritiseerimise püsisisend. Pange UX-i kvaliteediväravad, nagu kasutatavuse lähtetasemed ja ligipääsetavuse kontrollid, valmisoleku definitsiooni. Ja jälgige tulemusmõõdikuid (ülesande edukus, ülesandele kulunud aeg, veamäär, rahulolu) otse oma tarnemõõdikute kõrval.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| Pidev avastusuuring | Tabab probleemid vara, loob jagatud arusaama | Pidev kulu, vajab värbamistorustikku ja oskuslikke töötajaid |
| Raskekaaluline ettetööna uuring | Sügav sisenägemine enne suurt investeeringut | Aeglane, võib viivitada õppimist, mille paljastab ainult tarne |
| Ainult analüütikapõhised otsused | Skaleerub, objektiivne, odav, kui on instrumenteeritud | Selgitab mida, kuid mitte miks; pime mittekasutajatele ja äärejuhtumitele |
| Personad ja teekonnakaardid | Joondavad paljud meeskonnad ühele kasutajamudelile | Aeguvad, võivad muutuda väljamõeldiseks, kui neid andmetega ei värskendata |
| Põimitud disainerid | Kiire tagasiside, jagatud omand | Raskem hoida käsitööd järjepidevana üle paljude meeskondade |

Iga organisatsioon tasakaalustab uuringuinvesteeringut tarnekiirusega. Viga on käsitleda seda kas-või-küsimusena. Viljakas hoiak on proportsionaalne: kulutage rohkem avastamist otsustele, mida on kallis tagasi pöörata (põhi-IA, peamised voogud, platvormivalikud), ja vähem üksikasjadele, mida saate hiljem kergesti muuta. Uuringu kulu on peaaegu alati väike võrreldes vale asja hästi ehitamise kuluga.

## Küsimused meeskonnaga arutamiseks

1. **Kes omab jagatud infoarhitektuuri ja kontrollitud sõnavara ning mis juhtub, kui meeskond tahab kõrvale kalduda?** Mastaabis on kõige levinum rike lasta igal meeskonnal paljastada oma organisatsioonikaardi struktuur ja oma nimed sama mõiste jaoks, nii et tootel on kolm sõna ühe asja kohta ja navigatsioon, mis peegeldab osakondi, mitte kasutajaülesandeid. Otsustage nüüd, kas IA ja sõnavara on tsentraalselt omatud, tuletatud kaardisorteerimisest ja puutestimisest, mitte sisepoliitikast, ning kuidas meeskond muudatust taotleb. See loeb ettevõttes ja riigis rohkem, sest vangistatud kasutajad ei saa minema kõndida, nii et ebajärjekindluse eest makstakse koolituses, tugipiletites ja vigades, mitte vooluses. Tooge praegune dubleeritud terminite ja vastuoluliste voogude nimekiri tõendina. Kui te ei oska omanikku nimetada, on see teie esimene tegevuspunkt.

2. **Milline on meie uuringuosaliste värbamistorustik ja kas see jõuab abistatud digi-, madala usaldusega ja mittedigikasutajateni?** Pidev avastamine töötab ainult siis, kui saate iga nädal päris kasutajate ette, ja kõige raskemini värvatavad inimesed on sageli need, kes teenust kõige rohkem vajavad: kriisis olevad inimesed, vanadel seadmetel või need, kes tavaliselt toetuvad abile. Ainult enesekindlate ühendatud vabatahtlike testimine annab teile meeldiva, kuid vale pildi, eriti avalike teenuste puhul, kus juurdepääsu õiglus on kogu mõte. Leppige kokku, kes värbamist juhib, milliseid stiimuleid pakute ja kuidas jälgite abistatud digiseansse, lisamata haavatava inimese koormust. Tooge oma kolme viimase uuringu osalejate demograafia ja kontrollige seda oma tegeliku kasutajaskonna vastu. Kui see kaldub kergesti ligipääsetavate kasutajate poole, parandage torustik enne, kui leide usaldate.

3. **Millised UX-i kvaliteediväravad kuuluvad meie valmisoleku definitsiooni ja kuidas takistame nende muutumist teatriks?** Disainerite ja uurijate põimimine tasub end ära ainult siis, kui uuring on prioritiseerimise püsisisend ning kui kasutatavuse ja ligipääsetavuse kontrollid tegelikult blokeerivad loo tarnimist, mitte slaididekk, millele kõik noogutavad ja mida ignoreerivad. Valige konkreetsed tulemusmõõdikud, mida jälgite tarnemõõdikute kõrval: ülesande edukus, ülesandele kulunud aeg, veamäär ja rahulolu. Risk on uuring, mida käitatakse juba tehtud otsuste õigustamiseks, seega leppige kokku, kes saab UX-i väravale tuginedes käivitamise vetostada ja milline tõend tühistab juhi arvamuse. Tooge üks hiljutine funktsioon ja küsige, kas selle uuring muutis otsust või ainult kaunistas seda. Kui leiud ei liiguta kunagi teekaarti, on teie väravad kosmeetilised.

4. **Kuidas hoiame oma personad, teekonnakaardid ja IA väljamõeldiseks muutumast, kui neid tootnud uuring on aasta vana?** Jagatud mudelid on see, mis lubab kümnetel meeskondadel kavandada ühe sidusa kogemuse poole, kuid need töötavad ainult seni, kuni need kirjeldavad veel päris kasutajaid, ja hetkel, kui persona muutub artefaktiks, millele inimesed tuginevad vaidluste võitmiseks, mitte tõendite kokkuvõtteks, teeb see aktiivset kahju. Otsustage, kes omab iga mudeli värskendamist, millise rütmiga ja millise andmestiku vastu (värsked intervjuud, analüütika, tugiteemad), ning leppige kokku nähtav „viimati valideeritud“ kuupäev, et aegunud mudelid oleksid ilmsed. Konkureeriv kaalutlus on kulu: kõike pidevalt värskendada on raiskav, seega siduge värskendamise sagedus sellega, kui kiiresti see kasutajaskonna või teekonna osa tegelikult muutub. Tooge oma praeguste peamiste personade päritolu ja küsige, millal igaüks viimati päris kasutaja vastu kontrolliti. Ettevõttes ja riigis, kus vangistatud või avalik kasutajaskond nihkub aeglaselt, kuid tagajärgedega (vananev rahvastik, uus toetus, seadmete üleminek), võib vaikselt aegunud mudel suunata aastatepikkused investeeringud kasutajate poole, keda enam ei ole.

5. **Kus ligipääsetavus meie protsessis elab ja kas saame tõestada, et väljalase vastab sellele enne tarnimist, mitte pärast kaebust?** Ligipääsetavuse käsitlemine hilise vastavusvooruna on nii kõige levinum rike kui ka kõige kallim, sest semantika, fookusjärjekorra ja kontrasti järelpaigaldamine valminud liidesesse maksab palju rohkem kui nende sissekavandamine. Otsustage, millist standardit te endalt nõuate (näiteks WCAG, Web Content Accessibility Guidelines), kas vastavus on blokeeriv värav valmisoleku definitsioonis ja kes vastutab, kui ligipääsmatu funktsioon jõuab tootmisse. Pinge on kiirus versus kaasatus ja tähtaja surve all olevad meeskonnad loobuvad vaikselt kontrollidest, mida ei jõustata. Tooge oma viimane audit, selle taga olev automaatne ja käsitsi katvus ning pärast väljalaset, mitte enne, leitud ligipääsetavuse probleemide arv. Eriti riigi jaoks ei ole see valikuline viisakus: see on sageli õiguslik kohustus ja õigluse küsimus, sest avalik teenus, mis välistab puudega või abistatud digikasutajaid, on ebaõnnestunud oma põhieesmärgis, mitte teisejärgulises.

6. **Kui meie analüütika ja kvalitatiivne uuring on eriarvamusel, kuidas otsustame, kumba uskuda, ja kes vahekohtunikuks on?** Suured organisatsioonid kogunevad nii armatuurlaudu, mis näitavad, mida tuhanded kasutajad teevad, kui ka intervjuusid, mis selgitavad, miks käputäis käitub nii, ning need kaks osutavad rutiinselt vastassuundadesse: voog kõrge lõpetamisega, mis vaikselt inimesi alandab, või funktsioon, mida kasutajad seansides kiidavad, kuid mastaabis iial ei puuduta. Leppige ette kokku, kuidas triangulatsiooni teete, millisele küsimusele iga meetodit usaldatakse vastama (analüütika suuruse ja ulatuse, uuring põhjuse ja tähenduse kohta) ja kellel on volitus otsus langetada, kui need on vastuolus. Risk on valikuline noppimine allikast, mis meeldib juba valitud plaanile. Tooge konkreetne hiljutine lahkarvamus ja käige läbi, kuidas see tegelikult lahendati. Ettevõtte ja avalikes keskkondades on panused teravamad, sest analüütika alahindab süstemaatiliselt just neid inimesi, kes loevad kõige rohkem: mittekasutajad, loobujad ja abitehnoloogiat kasutajad ilmuvad lehtrisse harva, seega võib ainult numbritele toetumine muuta välistatud nähtamatuks.

## Sektori vaade

**Idufirma.** Teil pole uurijat ega aega hoidla jaoks, seega tehke uuringust asutaja harjumus: istuge pärastlõuna viie päris kasutaja kõrval enne järgmise asja ehitamist. Jätke vahele ametlikud personad ja teekonnakaardid; jagatud arusaam ühest tööst, mida te lahendate, värskendatud iganädalase inimeste vaatlemisega, võidab dokumentatsiooni, mida keegi ei hoolda. Teie eelis on, et kogu meeskond saab sisenägemust omandada samal päeval, kui see ilmub, seega kaitske seda kiirust ja hoiduge tseremooniast.

**Väikeettevõte.** Ilma UX-i spetsialisti ja kitsa eelarvega toetuge konventsioonidele, mida teie kasutajad juba tunnevad, mitte leiutage oma, ja ostke tööriistu mõistlike vaikeväärtustega, mitte kavandage voogusid nullist. Tehke odav kõrge väärtusega uuring ise: käputäis kasutatavuse seansse videokõne kaudu ja teie tugipiletite lugemine toovad esile enamiku tõsistest probleemidest. Käsitlege ligipääsetavuse põhitõdesid (kontrast, sildid, klaviatuurijuurdepääs) lauaviljana, mille saate heast komponenditeegist, mitte projektina, mida mehitate.

**Suurettevõte.** Põhiprobleem on sidusus üle paljude meeskondade, seega investeerige jagatud alustesse: omatud personad, hooldatud teekonnakaardid, kontrollitud sõnavara ja dokumenteeritud infoarhitektuur, mille poole meeskonnad kavandavad, mitte ei kavanda selle ümber. Põimige disainerid ja uurijad tarnemeeskondadesse, kuid valitsege käsitööd tsentraalselt, et toode ei killustuks ebajärjekindlateks dialektideks. Rahastage uuringuhoidlat ja kvaliteediväravaid valmisoleku definitsioonis ning jälgige UX-i tulemusmõõdikuid portfellina, et ühegi meeskonna kohalik optimeerimine ei halvendaks tervikut.

**Riigisektor.** Ligipääsetavus ja juurdepääsu õiglus on kohustused, mitte eelistused, seega hoidke väljalaseid avaldatud standardi vastu ja uurige kogu avalikkuse spektriga, sealhulgas abistatud digi-, madala usaldusega ja mittedigikasutajatega. Hanked ja läbipaistvus kujundavad tarnet: avaldage oma disainiprintsiibid ja uuringumeetodid, struktureerige teenused kodanike elusündmuste, mitte sisemiste osakondade ümber ning hoidke testimise tõendeid auditi jaoks. Kuna kasutajatel pole sageli alternatiivset pakkujat, keelab voog, mida nad ei suuda lõpetada, teenuse, seega käsitlege raskeimalt ligipääsetava kasutaja lõpetamist kui edu päris mõõdet.

## Näited

**Idufirma.** Nelja inimesega idufirmal, mis ehitas ajakavatööriista väikestele kliinikutele, oli tugevaid arvamusi selle kohta, mida vastuvõtutöötajad vajasid, kuid mitte tõendeid. Enne rohkemate funktsioonide kirjutamist istusid asutajad igaüks pärastlõuna viie vastuvõtutöötaja kõrval ja vaatasid neid töötamas. Nad õppisid, et päris valu ei olnud broneerimise kiirus, vaid segase kalendrivaate põhjustatud topeltbroneeringud, midagi, mida keegi polnud varasemates müügikõnedes maininud. Toote ümberraamistamine selle ühe töö ümber ning paranduste visandamine ja testimine samade viie inimesega nädala jooksul muutis seiskuva prooviperioodi nende esimesteks maksvateks klientideks.

**Suurettevõte.** Rahvusvaheline pank konsolideeris seitse piirkondlikku sisemist laenude algatamise tööriista üheks platvormiks. Funktsioonikomplektide liitmise asemel viis meeskond läbi teekonna kaardistamise ja teenuseplaanide koostamise kirjutajatega üle piirkondade. Nad leidsid, et „piirkondlikud erinevused“, mida kõik eeldasid, olid enamasti ebajärjekindel terminoloogia ja ekraanide järjekord, mitte tegelikud protsessierinevused. Ühtne IA ja jagatud sõnavara vähendasid märkimisväärselt kirjutajate koolitusaega ja vähendasid töötlemisvigu, sest töötajatel oli nüüd üks mentaalmudel.

**Riigisektor.** Riiklik maksuamet, mis kavandas oma veebipõhist deklareerimisteenust ümber, viis läbi modereeritud kasutatavuse testimise maksumaksjatega eri vanuses, seadmetel ja digiusalduse tasemetel, pluss abistatud digivaatluse inimestest, kes tavaliselt toetuvad abile. Testimine paljastas, et žargoonirohked jaotiste pealkirjad põhjustasid inimeste loobumist või valesti deklareerimist. Sisu ümberraamistamine maksumaksjate jobs-to-be-done ümber ja IA ümberstruktureerimine elusündmuste, mitte sisemiste maksukoodide ümber suurendas eduka iseteeninduse lõpetamist ja vähendas kõnekeskuse mahtu, vähendades otse teenindamise kulu ja parandades samal ajal juurdepääsu õiglust.

## Ärikaalutlused: motivatsioon, ROI ja TCO

UX-i tulu tuleb kolmest hoovast: rohkem edu (rohkem kasutajaid lõpetab väärtuslikke ülesandeid), madalam teenindamise kulu (vähem tugikontakte, vähem koolitust, vähem vigu) ja vähem ümbertööd (valede suundade tabamine enne nende ehitamist). Ettevõtte keskkondades, kus kasutajad on vangistatud, ilmneb tulu tootlikkuse ja vähemate vigadena, mitte konversioonina; mõni sekund tehingu kohta, üle tuhandete töötajate, liitub suureks aastaseks kokkuhoiuks.

Omamise kogukulu peab kaaluma kasutuselevõtu kulu mittekasutuselevõtu kulu vastu. Kasutuselevõtu kulud on kergesti nähtavad: uurijad ja disainerid, osalejate värbamine ja stiimulid, tööriistad ning aeg ajakavas. Mittekasutuselevõtu kulu on suurem, kuid raskemini märgatav: hüljatud tehingud, tugi- ja koolituskoormus, kallid hilised ümberkavandamised, ebaõnnestunud käivitused ning maine- või õiguslik kokkupuude, kui avalikud teenused inimesi välistavad. Kuna need kulud on hajutatud toe-, koolitus- ja operatsioonieelarvetesse, mitte tootereale, alahindab juhtkond neid sageli.

Juhtumi esitamiseks juhtkonnale siduge UX mõõdikutega, mida juhid juba jälgivad: lõpetamise ja konversiooni määrad, tehingu kulu, tugipiletite maht, koolituspäevad ning vea- ja ümbertöö määrad. Käitage väike instrumenteeritud pilootprojekt, mis näitab mõõdetavat enne-ja-pärast, seejärel ekstrapoleerige üle portfelli. Uuringu raamistamine riski vähendamisena pöördumatutel otsustel kipub kõnetama rahandus- ja valitsemisosapooli.

## Antimustrid ja lõksud

- **HiPPO-juhitud disain**: otsused, mis tehakse kõrgeima palgaga isiku arvamuse, mitte tõendite põhjal.
- **Uuringuteater**: uuringud, mida käitatakse juba tehtud otsuste õigustamiseks, leide ignoreeritakse.
- **Personad väljamõeldisena**: leiutatud profiilid, mida iial päris kasutajate vastu ei valideeritud, kasutatakse vaidluste võitmiseks.
- **Organisatsioonikaart kui IA**: navigatsioon, mis peegeldab sisemisi osakondi, mitte kasutajaülesandeid.
- **Suure paugu uuring**: harvad kallid uuringud, mis saabuvad liiga hilja, et midagi muuta.
- **Ainult õnneliku tee testimine**: veaolekute, äärejuhtumite ja stressis kasutajate ignoreerimine.
- **Disain viimase värvikihina**: UX-i kaasamine ainult selleks, et valminud ehitis „kena välja näeks“.
- **Abistatud ja mittedigikasutajate eiramine**: kavandamine ainult enesekindlatele ühendatud kasutajatele.

## Küpsusmudel

**Tase 1: algatamine.** Pühendatud UX-i praktikat pole. Otsused tehakse arvamuse ja kõrgeima palgaga isiku instinkti põhjal. Uuring, kui seda üldse tehakse, on ad hoc ja reaktiivne, käivitatud halvasti läinud käivitamisest. Voogud ja terminoloogia on meeskondade vahel ebajärjekindlad ning keegi ei oma üldist kogemust.

**Tase 2: arendamine.** Mõnel meeskonnal on disainerid ja nad viivad läbi aeg-ajalt kasutatavuse teste ning mõni persona või teekonnakaart eksisteerib, kuid praktika varieerub meeskondade vahel suuresti ja seda ei hooldata. UX-i käsitletakse faasina, mitte pideva distsipliinina, ja seda mööda mindakse sageli ajakava surve all. Hea töö toimub taskutes, kuid ei anna kokku üle toote.

**Tase 3: standardimine.** Pidev segameetodiline uuring toidab prioritiseerimist ning jagatud personad, teekonnakaardid ja kontrollitud sõnavaraga IA on dokumenteeritud ja kasutusel üle meeskondade. UX-i kvaliteediväravad, sealhulgas kasutatavuse lähtetasemed ja ligipääsetavuse kontrollid, asuvad valmisoleku definitsioonis ja on jõustatud kogu organisatsioonis. Otsitav uuringuhoidla hoiab sisenägemused taaskasutatavana, mitte lõksus ühe meeskonna slaididel.

**Tase 4: juhtimine.** Praktikat mõõdetakse lähtetasemete vastu, mitte lihtsalt sooritatakse. Jälgite ülesande edukust, ülesandele kulunud aega, veamäära, rahulolu ja ligipääsetavuse vastavust kokkulepitud mõõdikutena, seate sihte ja jälgite neid väljalasete üle. Uuringuosaliste valimeid kontrollitakse päris kasutajaskonna vastu, et leiud oleksid representatiivsed, kvaliteediväravad teatavad läbimismäärasid, mitte arvamusi, ja uuringu kulu kaalutakse mõõdetud tugikontaktide, koolituse ja ümbertöö vähenemise vastu. Otsused tarnida või hoida põhinevad tõenditel nende lähtetasemete vastu.

**Tase 5: orkestreerimine.** Uuring on pidev, tulemusega seotud ja lõimitud toote-, äri- ja riskiplaneerimisega üle organisatsiooni. Meeskonnad käitavad kontrollitud eksperimente, sulgevad ringi sisenägemusest tarnitud muudatuse ja mõõdetud mõjuni ning pensionile saadavad või ümber piiritlevad kasutajate mudeleid, kui populatsioon ja selle teekonnad nihkuvad. UX-i alus kohandub pidevalt: personad, teekonnad, IA ja standardid värskendatakse tõendite põhjal ning organisatsioon tasakaalustab ümber, kuhu avastamist investeerib, kui pööratavus ja risk muutuvad.

## Arutelumõtted

- Kui palju avastamist on „piisav“ enne suunale pühendumist ja kes otsustab?
- Kuidas hoida personasid ja teekonnakaarte elus, mitte lasta neil muutuda aegunud artefaktideks?
- Kui kvantitatiivne analüütika ja kvalitatiivne uuring on eriarvamusel, millist usaldate ja miks?
- Kuidas peaks suur organisatsioon tasakaalustama keskset UX-i standardit iga meeskonna autonoomiaga?
- Milline on õige viis uurida kriisis olevate inimeste kasutatavaid teenuseid, lisamata nende koormust?
- Kuidas mõõta sellise uuringu ROI-d, mis väldib vea, mida seetõttu iial ei tehtud?

## Põhijäreldused

- UX on töötamisviis algusest peale, mitte kaunistus lõpus.
- Ühendage kvalitatiivsed meetodid (miks) kvantitatiivsete meetoditega (kui palju).
- Modelleerige kasutajaid tõenditel põhinevate personade, teekonnakaartide, jobs-to-be-done ja teenuseplaanidega.
- Struktureerige teavet kasutajate mentaalmudelite, mitte organisatsioonikaardi järgi.
- Käsitlege disainimõtlemist pragmaatilise mõtteviisina tihedate õppimisringidega, mitte jäiga protsessina.
- Uuringu kulu on väike võrreldes vale asja ehitamise kuluga.
- Ettevõttes ja riigis tõlgitakse UX-i kvaliteet otse tootlikkuseks, teenindamise kuluks ja juurdepääsu õiglusks.

## Viited ja lisalugemine

- Don Norman, *The Design of Everyday Things*
- Steve Krug, *Don't Make Me Think*
- Erika Hall, *Just Enough Research*
- Kim Goodwin, *Designing for the Digital Age*
- Louis Rosenfeld, Peter Morville ja Jorge Arango, *Information Architecture: For the Web and Beyond*
- Clayton Christensen jt, *Competing Against Luck* (jobs-to-be-done)
- Alan Cooper, *The Inmates Are Running the Asylum*
- Jakob Nielsen, *Usability Engineering*
- UK Government Digital Service, *Service Manual* ja *Design Principles*
- U.S. General Services Administration, *18F Methods* ja *U.S. Web Design System* uuringujuhised
- Nielsen Norman Group, research method articles and reports
