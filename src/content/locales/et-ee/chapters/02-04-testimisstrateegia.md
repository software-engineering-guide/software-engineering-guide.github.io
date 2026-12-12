# 2.4 Testimisstrateegia

## Ülevaade ja motivatsioon

[Testimis](https://en.wikipedia.org/wiki/Software_testing)strateegia on teadlik valikute kogum selle kohta, mida testida, millisel tasemel, kui automaatselt ja millise kindlusega, et meeskond saaks koodi kiiresti muuta seda lõhkumata. Testid on see, mis laseb suurel organisatsioonil sageli ja turvaliselt juurutada. Need kodeerivad oodatud käitumise, püüavad regressioone ja annavad inseneridele julguse [refaktoorida](https://en.wikipedia.org/wiki/Code_refactoring). Ilma sidusa strateegiata läheb testimine kipub ühte kahest halvast suunast: puudub (hirmust juhitud aeglane arendus) või on paisunud (tuhanded aeglased ebastabiilsed testid, mida keegi ei usalda).

Suure meeskonna jaoks loeb strateegia rohkem kui mis tahes üksik test. Sajad insenerid, kes töötavad ühises koodibaasis, vajavad kiiret ja usaldusväärset turvavõrku. Ilma selleta on iga muudatus riskantne ja iga väljalase muutub käsitsi katsumuseks. Testid toimivad ka kavandatud käitumise käivitatava dokumentatsioonina, mis on hindamatu, kui algsed autorid on edasi liikunud. Strateegia otsustab, kas teie testikomplekt on tarnet kiirendav vara või allapoole tõmbav kohustus.

Suurettevõtete ja riigiasutuste kontekstis kannab testimine lisakaalu. Regulatsioonid võivad nõuda dokumenteeritud testkatvust ja tõendeid. Ohutuskriitilised ja kodanikule suunatud süsteemid nõuavad suurt kindlust. Ligipääsetavuse ja turbe testimine võib olla seadusega nõutud. Seega peab strateegia tasakaalustama kiirust, kindlust, kulu ja vastavust ning käsitlema katvust signaalina, mitte manipuleeritava sihina.

## Põhiprintsiibid

- Testige, et saada julgust muuta, mitte numbrit tabada.
- Eelistage kiireid, usaldusväärseid ja eraldatud teste. Aeglased või ebastabiilsed testid õõnestavad usaldust, mis komplekti kasulikuks teeb.
- Lükake testid madalaimale tasemele, mis annab päris kindluse, ja hoidke aeglased laiad testid tõelisele integratsiooniriskile.
- Ebastabiilne test on katkine test. Käsitlege ebastabiilsust esmajärgulise defektina.
- Katvus on signaal, mitte eesmärk. Triviaalse koodi suur katvus tõestab vähe.
- Testige käitumist ja lepinguid, mitte teostuse detaile, et testid elaksid refaktoorimise üle.
- Muutke mittefunktsionaalne testimine (ligipääsetavus, jõudlus, turve) strateegia osaks, mitte järelmõtteks.

## Soovitused

### Kasutage vaikimisi testipüramiidi ja tundke selle kriitikat

Eelistage vaikimisi palju kiireid [ühikteste](https://en.wikipedia.org/wiki/Unit_testing), vähem [integratsiooniteste](https://en.wikipedia.org/wiki/Integration_testing) ja väikest arvu otsast otsani teste, sest kulu ja haprus kasvavad ulatuse kasvades. Tundke ka kriitikat: kuju peaks järgima teie arhitektuuri, mitte dogmat. Teenusterohke süsteem võib vajada suuremat integratsioonikihti („testimise karikas“) ja päris eesmärk on kindlus kulu- ja kiiruseühiku kohta, mitte kindel siluett. Mida iganes teete, vältige tagurpidi püramiidi, kus on enamasti aeglased otsast otsani testid.

### Võtke TDD, BDD ja spetsifikatsioonipõhine arendus kasutusele seal, kus need aitavad

Kasutage [testipõhist arendust](https://en.wikipedia.org/wiki/Test-driven_development) (TDD) kavandi juhtimiseks ja testitavuse tagamiseks, eriti keeruka loogika puhul. See on kavandamise distsipliin sama palju kui testimise oma. Kasutage [käitumispõhist arendust](https://en.wikipedia.org/wiki/Behavior-driven_development) (BDD) testide väljendamiseks huvirühmadega jagatud valdkonnakeeles, mis on väärtuslik vastuvõtukriteeriumite jaoks reguleeritud või nõuderohketes keskkondades. Spetsifikatsioonipõhine arendus läheb sammu edasi: see käsitleb käivitatavat spetsifikatsiooni (näidetena väljendatud kokkulepitud käitumist) ühe tõeallikana, mis nii juhib teostust kui ka kontrollib seda. See särab seal, kus nõuded peavad olema jälitatavad vastuvõtutõenditeni, nagu riiklikes ja reguleeritud programmides. Kõigi kolmega on seotud **[vasakule nihutatud testimine](https://en.wikipedia.org/wiki/Shift-left_testing)**: verifitseerimise nihutamine elutsüklis võimalikult varakuks, testide kirjutamine koodi kõrvale või ette ja nende pidev käivitamine, et tabada defektid siis, kui nende parandamine on odavaim, mitte hilistes testifaasides või tootmises. Ükski neist pole kõikjal kohustuslik. Rakendage neid seal, kus need lisavad selgust.

### Rakendage väärtuslikule koodile edasijõudnud tehnikaid

Kasutage omaduspõhist testimist, et kontrollida invariante paljude genereeritud sisendite üle ja tabada äärejuhtumid, mida näidispõhised testid ei märka. Kasutage [fuzz-testimist](https://en.wikipedia.org/wiki/Fuzzing) parseritel ja ebausaldusväärse sisendi piiridel, et leida krahhe ja turbevigu. Kasutage [mutatsioonitestimist](https://en.wikipedia.org/wiki/Mutation_testing), et mõõta, kas teie testid tegelikult tuvastavad sisestatud vigu, mis on palju parem kvaliteedisignaal kui toores katvus. Kasutage hetktõmmise testimist jadastatud väljundi jaoks mõõdukalt ja hoiduge hetktõmmiste pimesi uuesti kinnitamise lõksust.

### Juhtige testandmeid ja kasutage sünteetilisi andmeid

Tehke testid deterministlikuks ohjatud eraldatud testandmetega ja vältige ühiseid muudetavaid fikstuure, mis seovad teste omavahel. Genereerige [sünteetilisi andmeid](https://en.wikipedia.org/wiki/Synthetic_data), mis peegeldavad tootmise omadusi, paljastamata päris isikuandmeid, mis on hädavajalik, kui privaatsusreeglid keelavad tootmisandmeid testkeskkondades kasutada. Pakkuge tehaseid või ehitajaid, et iga test saaks konstrueerida täpselt vajalikud andmed.

### Käsitlege ebastabiilseid teste defektidena

Tuvastage ebastabiilsus automaatselt, viige ebastabiilsed testid blokeerivalt teelt kõrvale ning parandage või kustutage need tähtajaks. Juhuslikult ebaõnnestuv komplekt õpetab insenere rikkeid eirama, mis hävitab kogu selle väärtuse. Jälgige ebastabiilsuse määra ja tehke töökindlus testikomplekti enda selgeks kvaliteedimõõdikuks.

### Kasutage katvust signaalina ja lisage mittefunktsionaalne testimine

Mõõtke katvust testimata alade leidmiseks, kuid ärge muutke seda kõvaks sihiks, mis kutsub manipuleerima väidetevabade testidega. Täiendage seda sügavuse jaoks mutatsioonitestimisega. Ehitage torustikku sisse ligipääsetavuse testimine (automaatsed kontrollid pluss käsitsi auditid), jõudluse testimine (koormuse ja viivituse lähtetasemed regressiooni tuvastamisega) ning turbe testimine (sõltuvuste skannimine, [staatiline analüüs](https://en.wikipedia.org/wiki/Static_program_analysis) ja dünaamiline testimine).

## Kompromissid: plussid ja miinused

| Testi liik / tava | Plussid | Miinused |
|---|---|---|
| Ühiktestid | Kiired, täpsed, odavad, stabiilsed | Ei tabata integratsiooni- ja süsteemitaseme vigu |
| Integratsioonitestid | Tabavad liideste ja ühenduste defektid | Aeglasemad; rohkem seadistust; hapramad |
| Otsast otsani testid | Suurim kindlus päris käitumises | Aeglased, ebastabiilsed, kallid hooldada |
| TDD | Parem kavand, tagatud testitavus | Õppimiskõver; tundub alguses aeglane |
| Omaduspõhine testimine | Leiab äärejuhtumid, kodeerib invariandid | Nõuab omadustes mõtlemist; raskem kirjutada |
| Mutatsioonitestimine | Testide tõhususe tõeline mõõt | Arvutuslikult kallis; aeglane käivitada |
| Kõrge katvuse siht | Toob esile testimata koodi | Manipuleeritav; võib innustada väheväärtuslikke teste |

Keskne kompromiss on kindlus kiiruse ja kulu vastu. Laiemad testid annavad rohkem kindlust, kuid töötavad aeglasemalt ja lähevad sagedamini katki. Kitsamad testid on kiired ja stabiilsed, kuid ei tabata süsteemitaseme defekte. Õige segu maksimeerib kindluse tagasiside sekundi kohta ja hooldustunni kohta. Ületestimine on päris rikkerežiim: paisunud komplekt ülearustest, aeglastest ja haprastest testidest võib maksta rohkem kui vead, mida see ennetab.

## Küsimused meeskonnaga arutamiseks

1. **Millised mittefunktsionaalsed testid, ligipääsetavus, jõudlus ja turve, peaksid väljalaset blokeerima ja millised ainult teatama?** See peatükk väidab, et mittefunktsionaalne testimine kuulub strateegiasse, mitte järelmõttena, ning märgib, et ligipääsetavus võib olla seadusega nõutud ja turbe testimine võib olla käitusloa tõendite osa. Suure või kodanikule suunatud süsteemi puhul aeglustab blokeeriv värav tarnet, kuid tootmises leitud ligipääsetavuse või turbe defekt kannab parandamise, maine ja õiguslikku kulu, mis varjutab testi oma. Tooge signaalid, mis selle otsustavad: teie regulatiivne risk, kas süsteem on kodanikule suunatud ja kui sageli need defektid praegu tootmisse pääsevad. Muutke seadusega nõutud kontrollid blokeerivaks ja laske väiksema riskiga kontrollidel teatada koos suundumusega, et värav peegeldaks päris riski, mitte dogmat. Vastus määrab otse, mida saab ühendada ja mida mitte.

2. **Kas seate väravaks kõva katvuse protsendi ja kui jah, siis mis takistab insenere sellega väidetevabade testidega manipuleerimast?** Peatükk on kindel, et katvus on signaal, mitte eesmärk, et triviaalse koodi suur katvus tõestab vähe ja et kõva siht kutsub manipuleerima. Üks suurele organisatsioonile peale surutud number toodab usaldusväärselt teste, mis käivitavad koodi midagi väitmata, mis tõstab mõõdikut ja langetab päris kindlust. Tooge arutelule parem signaal: mutatsioonitestimise skoor teie väärtuslikematel moodulitel, mis mõõdab, kas testid tegelikult tuvastavad sisestatud vigu. Kasutage katvust testimata alade leidmiseks ja mutatsioonitestimist sügavuse jaoks ning hoiduge kummagi muutmisest sihiks, mida juhtkond eraldiseisvalt jälgib. Otsustage, kus number tõesti aitab ja kus see kutsub ainult teatrit.

3. **Milline on teie poliitika, kui testikomplekt kasvab nii aeglaseks, et insenerid ei jõua oodata?** Selle peatüki keskne kompromiss on kindlus kiiruse ja kulu vastu ning see nimetab ületestimist päris rikkerežiimiks, kus paisunud, ülearune ja aeglane komplekt maksab rohkem kui vead, mida see ennetab. Suures meeskonnas on komplekti tööaeg ühine maks, mida makstakse iga muudatusega, ja komplekt, millest inimesed õpivad mööda minema, kaotab kogu väärtuse. Tooge tõendid: CI kogu kestus, aeglaseimad testid ja kui palju ülearust otsast otsani katvust dubleerib odavamaid ühikteste. Lükake testid madalaimale tasemele, mis annab päris kindluse, paralleelistage ja kustutage ülearused aeglased testid tähtajaks. Eesmärk on optimeerida kindlust tagasiside sekundi kohta, mitte testide toorarvu.

4. **Kui test muutub ebastabiilseks, kes seda omab, kui kiiresti tuleb see parandada või kustutada ja mis seda tähtaega jõustab?** See peatükk käsitleb ebastabiilset testi katkise testina, esmajärgulise defektina, sest juhuslikult ebaõnnestuv komplekt õpetab suurt meeskonda punaseid ehitusi eirama ja hävitab vaikselt turvavõrgu, millest kõik sõltuvad. Vastusurve on päris: ebastabiilse testi karantiini panemine vabastab tarne täna, kuid riskib päris vahelduva vea varjamisega, samal ajal kui selle peale blokeerimine seiskab sadu insenere rikke tõttu, mis võib olla puhas müra. Tooge tõendid, mis selle lahendavad: praegune ebastabiilsuse määr, kui kaua testid karantiinis seisavad, enne kui keegi neid puudutab, ja kui palju karantiini pandud teste peitis päris defekti. Määrake igale karantiini pandud testile omanik, seadke kõva tähtaeg parandamiseks või kustutamiseks ning jälgige töökindlust komplekti enda selge mõõdikuna. Suurettevõtetes ja riigiasutustes, kus roheline ehitus on väljalaske tõendite osa, on juhtimata karantiinikuhi ka auditikohustus, sest tarnite signaali põhjal, mida olete eraviisiliselt nõustunud usaldamata jätma.

5. **Kas teil on lubatud kasutada testkeskkondades tootmisandmeid ja kui mitte, siis kuidas genereerite sünteetilisi andmeid, mis on piisavalt tõepärased päris defektide tabamiseks?** Peatükk ütleb otse, et privaatsusreeglid keelavad sageli päris isikuandmed testis ja et sünteetilised andmed peavad peegeldama tootmise omadusi, muidu annavad testid vale kindluse. Suure organisatsiooni jaoks on pinge tõepärasuse ja vastavuse vahel: tootmisandmed tabavad sasised äärejuhtumid, mida sünteetilised ei taba, kuid iga koopia paljundab teie riski ja kohustusi. Tooge üksikasjad: millised andmekogud kannavad isiku- või reguleeritud andmeid, mida teie privaatsuse ja andmete asukoha reeglid tegelikult nõuavad ja kui hästi praegused fikstuurid taastoodavad tootmises nähtud jaotusi ja äärejuhtumeid. Standardige tehased või ehitajad, et iga test konstrueeriks täpselt vajalikud andmed, ja investeerige sünteetilisse genereerimisse, mis vastab päris demograafilistele ja mahujaotustele. Riiklikes ja reguleeritud programmides pole kodanikuandmete kasutamine testkeskkonnas otsetee, vaid teatamiskohustusega rikkumine, nii et andmestrateegia tuleb lahendada enne esimese keskkonna püstitamist.

6. **Kus peaks TDD, BDD või spetsifikatsioonipõhine arendus olema oodatud, mitte valikuline, ja kes otsustab?** See peatükk esitab need distsipliinidena, mida rakendada seal, kus need lisavad selgust, mitte iga koodirea kohustustena, kuid suur meeskond saab kasu ühisest vaikeväärtusest, et praktika ei killustuks meeskonniti. Kompromiss on kavandi ja jälgitavuse kasude (käivitatavad spetsifikatsioonid, mida poliitikaeksperdid saavad üle vaadata, testid, mis elavad refaktoorimise üle) ning päris õppimiskõvera ja algse aegluse vahel, mis muudab üldise nõude vastupidise mõjuga. Tooge tõendid ulatuse määramiseks: millised moodulid kannavad keerukat loogikat või kõrget muudatuste ebaõnnestumise määra, kus vastuvõtukriteeriumid peavad olema jälitatavad nõueteni ja kuidas neid tavasid juba rakendavad meeskonnad teatavad kiirusest ja defektide määrast. Reserveerige ootus keerukale loogikale ja nõuderohketele aladele ning laske lihtsamal koodil ise valida. Reguleeritud ja riiklikes programmides, kus tarkvara peab olema jälitatav seaduseni, mida see rakendab, on spetsifikatsioonipõhine arendus käivitatavate vastuvõtutõenditega vähem eelistus kui tee käitusloani, seega nimetage selgelt, kus see on nõutud.

## Sektori vaade

**Idufirma.** Pisike meeskond ei saa kvaliteeditagamist mehitada, seega pange komplekt oma kohta välja teenima: kiired ühiktestid igal commit'il pluss paar otsast otsani testi ühe teel, mis maksab arved, ja mitte midagi, mida te ei hoolda. Jätke katvuse sihid vahele ja testige loogikat, mille lõhkumist kõige rohkem kardate, et saaksite tarnida mitu korda päevas ilma käsitsi regressioonikäiguta. Parandage ebastabiilne test samal päeval, sest selles faasis on komplekt, mida meeskond õpib eirama, halvem kui komplekti puudumine.

**Väikeettevõte.** Kui pole eraldi testiinseneri ja eelarve on kitsas, toetuge testimisele, mis on sisse ehitatud juba käitatavatesse raamistikesse ja tööriistadesse, mitte eritellimusel rakmele, mida te ei suuda toetada. Seadke prioriteediks käputäis kontrolle, mis kaitsevad tulu ja kliendi usaldust, ning kasutage majutatud CI-d, et te ei hooldaks ise ehitustaristut. Eelistage ligipääsetavuse ja turbe skannimise ostmist teenusena ehitamisele, sest üks tabamata defekt võib maksta rohkem kui aasta tööriista.

**Suurettevõte.** Paljude meeskondade puhul on strateegia probleem järjepidevus: ühine püramiidi vaikeväärtus, automaatne ebastabiilsete testide karantiin ja mittefunktsionaalsed väravad, mis tähendavad kõikjal sama, nii et roheline ehitus on usaldusväärne, kes iganes selle tootis. Eelarvestage komplekti tööaeg ühise maksuna ja paralleelistage agressiivselt, sest CI kogu kestust maksab iga insener iga muudatusega. Juhtige katvuse ja mutatsiooniskoore selge omandiga portfellisignaalidena, mitte numbritena, mida juhtkond eraldiseisvalt jälgib.

**Riigisektor.** Hanked ja järelevalve muudavad testimise tõendiks, mitte ainult insenerihügieeniks. Väljendage õigustatuse ja poliitika reeglid käivitatavate spetsifikatsioonidena, mille valdkonnaeksperdid üle vaatavad, et saaksite jälitada tarkvara seaduseni, mida see rakendab, ning muutke ligipääsetavuse ja turbe testimine blokeerivaks, sest need on seadusega nõutud ja osa käitusloa tõenditest. Kasutage päris jaotustele vastavaid sünteetilisi andmeid, sest kodanikuandmed testkeskkonnas on teatamiskohustusega rikkumine, ning hoidke testiartefaktid auditeeritavad, et väline ülevaataja saaks täpselt kinnitada, mida kontrolliti.

## Näited

**Idufirma.** Viie inimesega idufirma ei saa endale lubada kvaliteeditagamise meeskonda, seega toetub see kiirele ühiktestikomplektile, mis käivitub igal commit'il, pluss paarile otsast otsani testile, mis katavad registreerumisest kassani ulatuva tee, mis maksab arved. Asutajad jätavad ammendava katvuse vahele ja testivad selle asemel loogikat, mille lõhkumist kõige rohkem kardavad, mis laseb neil tarnida mitu korda päevas ilma käsitsi regressioonikäiguta. Kui ebastabiilne test hakkab juhuslikult ebaõnnestuma, parandavad nad selle samal päeval, sest komplekt, mida meeskond õpib eirama, on halvem kui komplekti puudumine faasis, kus usaldus on kõik.

**Suurettevõte.** Suur e-kaubanduse platvorm hooldab tuhandeid kiireid ühikteste, mis käivituvad igal commit'il minutitega, keskendunud integratsioonitestide komplekti makse ja laoseisu piiride ümber ning väikest otsast otsani testide komplekti kriitiliste kassateekondade jaoks. Ebastabiilsed otsast otsani testid pannakse automaatselt karantiini ja määratakse parandamiseks. Kuna insenerid usaldavad komplekti, juurutavad nad mitu korda päevas, olles kindlad, et punane ehitus tähendab päris probleemi.

**Riigisektor.** Regulatiivse järelevalve all töötav riiklik toetuste süsteem kasutab BDD-d, et väljendada õigustatuse reeglid käivitatavate spetsifikatsioonidena, mille poliitikaeksperdid üle vaatavad, mis annab jälitatavad tõendid, et tarkvara rakendab seadust. Kasutatakse päris demograafilistele jaotustele vastavaid sünteetilisi andmeid, sest privaatsusreeglid keelavad kodanikuandmed testkeskkondades. Ligipääsetavuse testimine on kohustuslik ja blokeerib väljalaske, sest teenust peavad saama kasutada kõik kodanikud. Turbe testimine on osa käitusloa (ATO) tõenditest, mis on ametlik heakskiit süsteemi tootmises käitamiseks.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Testimise tasuvus on võime muuta tarkvara kiiresti ja turvaliselt, mis on püsiva tarnekiiruse alus. Usaldusväärne automaatne komplekt asendab aeglase ja kalli käsitsi [regressioonitestimise](https://en.wikipedia.org/wiki/Regression_testing) ning tabab defektid siis, kui nende parandamine on odavaim, enne väljalaset, mitte tootmises. Reguleeritud või kodanikule suunatud süsteemis varjutab tootmisdefekti kulu (parandamine, maine ja võimalik õiguslik risk) testide kulu, mis oleksid selle tabanud.

Kasutuselevõtu kulu on päris: kirjutate ja hooldate teste ning ehitate [pideva integratsiooni](https://en.wikipedia.org/wiki/Continuous_integration) (CI) taristu. Kuid testimata jätmise kulu on suurem ja kuhjub: hirmust juhitud arendus, mis aeglustub roomamiseni, sagedased regressioonid ja käsitsi väljalaskeprotsessid, mis ei skaleeru. Ka ületestimisel on hind, seega argument on hästi kavandatud strateegia poolt, mitte maksimaalse testide arvu poolt. Juhtkonnale põhjendamiseks siduge komplekt juurutussageduse, muudatuste ebaõnnestumise määra ja keskmise taastumisajaga ning kvantifitseerige käsitsi testimise vaev, mida see asendab, ja tootmisintsidendid, mida see ennetab.

## Antimustrid ja lõksud

- **Jäätisekoonuse testimine:** enamasti aeglased otsast otsani testid õhukese ühiktestide aluse peal; aeglane, ebastabiilne, kallis.
- **Katvus sihina:** protsendi tagaajamine väidetevabade või triviaalsete testidega, mis ei tõesta midagi.
- **Teostuse detailide testimine:** sisemusega seotud testid, mis lähevad katki iga refaktoorimisega ja pärsivad muutmist.
- **Talutud ebastabiilsus:** juhuslikud rikked, mis õpetavad meeskonda punaseid ehitusi eirama.
- **Ühised muudetavad testandmed:** testid, mis segavad üksteist ja ebaõnnestuvad ettearvamatult.
- **Tootmisandmete kasutamine testis:** ootel privaatsuse ja vastavuse rikkumine.
- **Vahele jäetud mittefunktsionaalne testimine:** ligipääsetavus, jõudlus ja turve avastatakse alles tootmises.
- **Usaldamata komplekt:** nii ebausaldusväärne, et insenerid käivitavad seda rutiinselt uuesti või lähevad mööda, mis tühistab selle eesmärgi.

## Küpsusmudel

- **Tase 1, algatamine:** testimine on käsitsi ja reaktiivne; automaatne katvus on minimaalne; regressioonid on sagedased ja tabatakse hilja, sageli kasutajate, mitte komplekti poolt.
- **Tase 2, arendamine:** automaatsed ühik- ja mõned integratsioonitestid on olemas, kuid komplekt on aeglane või ebastabiilne, usaldus madal ja praktika erineb meeskonniti laialt.
- **Tase 3, standardimine:** tasakaalustatud, kiire ja usaldusväärne komplekt väravdab iga muudatust; dokumenteeritud püramiidi vaikeväärtus, ebastabiilsete testide poliitika ja mittefunktsionaalne testimine (ligipääsetavus, jõudlus, turve) on meeskondades järjepidevalt jõustatud.
- **Tase 4, juhtimine:** komplekti tervist mõõdetakse ja juhitakse lähtetaseme suhtes; ebastabiilsuse määra, CI kogu kestust, väärtuslike moodulite mutatsiooniskoori ja läbi lipsanud defektide määra jälgitakse ja vaadatakse üle; katvus on üks signaal mitme seas ja väravad käivituvad tõendite, mitte arvamuse põhjal.
- **Tase 5, orkestreerimine:** edasijõudnud tehnikad (omaduspõhine, mutatsioon, fuzz) on suunatud väärtuslikule koodile; testimine on lõimitud tarne mõõdikutega nagu juurutussagedus, muudatuste ebaõnnestumise määr ja keskmine taastumisaeg; organisatsioon kujundab komplekti pidevalt ümber vastavalt arhitektuurile ja riskile, lõpetades ülearused testid ja investeerides sinna, kus tõendid näitavad, et defektid ikka veel pääsevad läbi.

## Arutelumõtted

- Millise kuju teie testide jaotus tegelikult võtab ja kas see sobib teie arhitektuuri ja riskiga?
- Kuidas otsustate, millal koodijupp õigustab omaduspõhist või mutatsioonitestimist näidistestide asemel?
- Milline on teie poliitika ebastabiilsete testide suhtes ja kas seda tegelikult jõustatakse?
- Kuidas genereerida realistlikke sünteetilisi andmeid, lekitamata tundlikku teavet?
- Kus katvus teid tõesti aitab ja kus sellega on manipuleeritud?
- Kuidas tuleks tehisaru genereeritud teste üle vaadata, et need lisaksid kindlust, mitte müra?

## Põhijäreldused

- Testige, et saada julgust muuta; optimeerige kindlust kiiruse- ja kuluühiku kohta.
- Kasutage püramiidi vaikeväärtusena, kuid kujundage testimine arhitektuuri järgi.
- Käsitlege ebastabiilseid teste defektidena ja katvust signaalina, mitte sihina.
- Rakendage edasijõudnud tehnikaid seal, kus väärtus õigustab kulu.
- Lisage strateegiasse ligipääsetavuse, jõudluse ja turbe testimine ning kasutage privaatsuse kaitseks sünteetilisi andmeid.

## Viited ja lisalugemine

- Kent Beck, *Test-Driven Development: By Example*
- Lisa Crispin ja Janet Gregory, *Agile Testing: A Practical Guide for Testers and Agile Teams*
- Gerard Meszaros, *xUnit Test Patterns: Refactoring Test Code*
- Michael Feathers, *Working Effectively with Legacy Code*
- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate: The Science of Lean Software and DevOps*
- Martin Fowleri artiklid testipüramiidist ja testimisega seotud mustritest
