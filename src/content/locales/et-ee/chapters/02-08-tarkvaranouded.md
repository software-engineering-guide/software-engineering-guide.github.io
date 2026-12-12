# 2.8 Tarkvaranõuded

## Ülevaade ja motivatsioon

[Tarkvaranõue](https://en.wikipedia.org/wiki/Software_requirements) on avaldus võimekuse või tingimuse kohta, mida süsteem peab pakkuma, rahuldama või omama, et olla huvirühmadele vastuvõetav. [Nõuete inseneeria](https://en.wikipedia.org/wiki/Requirements_engineering), distsiplineeritud töö nende avalduste väljaselgitamisel, analüüsimisel, spetsifitseerimisel, valideerimisel ja haldamisel, asub väärtusahela alguses. Kõik allavoolu, arhitektuurist koodini ja [vastuvõtutestimiseni](https://en.wikipedia.org/wiki/Acceptance_testing), on katse nõudeid rahuldada. Kui nõuded on valed, mittetäielikud või mitmetähenduslikud, on kogu vale asja õigeks ehitamisele kulunud vaev puhas raiskamine ja see on kõige kallim raiskamine, sest avastate selle kõige hiljem. [Software Engineering Body of Knowledge](https://en.wikipedia.org/wiki/Software_Engineering_Body_of_Knowledge) (SWEBOK) tarkvaranõuete teadmusvaldkond käsitleb seda päris inseneridistsipliinina, mitte päris töö kantseleiliku sissejuhatusena.

Suurte meeskondade jaoks on nõuded ühine arusaam, mis laseb paljudel inimestel ehitada üht sidusat süsteemi. Üks arendaja suudab kavatsust peas hoida; sajad inimesed paljudes meeskondades mitte. Nõuetest saab leping nende vahel, kes võimekust vajavad, ja nende vahel, kes seda ehitavad, alus töö jagamiseks meeskondade vahel ja mõõdupuu, mille järgi otsustada, millal midagi on „valmis“. Need seostuvad otse avastamisega (peatükk 11.1), kus probleemid ja võimalused pinnale tõusevad; kasutajakogemuse alustega (peatükk 5.1), kus mõistetakse kasutaja vajadusi; API-de ja liideste kavandamisega (peatükk 2.3), kus liidese kohustused fikseeritakse; arhitektuuri ja kvaliteediatribuutidega (peatükk 3.1), kus mittefunktsionaalsed nõuded juhivad struktuuri; ning projektijuhtimisega (peatükk 10.6), kus ulatust, kulu ja ajakava nende ümber planeeritakse.

Suurettevõtete ja riigiasutuste keskkonnas kannavad nõuded õiguslikku, lepingulist ja ohutuse kaalu. Reguleeritud süsteem peab näitama, et iga nõutud kohustus (ligipääsetavus, privaatsus, turve, dokumentide säilitamine, finantskontroll) on jäädvustatud nõudena, teostatud ja tõendiga kontrollitud. Riigihanked ehitatakse sageli nõuete spetsifikatsiooni ümber ning makse, audit ja sertifitseerimine sõltuvad kõik iga nõude jälitamisest tõendini, et see täideti. Siin on nõuded enamat kui hea tava: need on vastutuse selgroog.

## Põhiprintsiibid

- Nõue väljendab vajadust või piirangut, mitte lahendust; see ütleb mida ja miks, mitte kuidas.
- Iga nõue peab olema vajalik, ühemõtteline, kontrollitav, teostatav ja jälitatav.
- Nõuded avastatakse ja räägitakse läbi huvirühmadega, mitte ei leiutata eraldatult.
- Mittefunktsionaalsed nõuded ja piirangud kujundavad arhitektuuri sama palju kui funktsionaalsus.
- Nõuded arenevad; juhtige muutust teadlikult, mitte ärge külmutage ega eirake seda.
- Jälgitavus, vajadusest nõudeni, kavandini, testini ja tõendini, on vastutuse sidekude.
- Õige formaalsuse tase sõltub riskist, mahust ja regulatiivsest kontekstist, mitte harjumusest.

## Soovitused

### Määratlege nõuded selgelt ja liigitage need

Nimetage kategooriad sihipäraselt. **[Funktsionaalsed nõuded](https://en.wikipedia.org/wiki/Functional_requirement)** ütlevad, mida süsteem peab tegema: käitumised, teisendused ja teenused, mida see pakub. **[Mittefunktsionaalsed nõuded](https://en.wikipedia.org/wiki/Non-functional_requirement)** (kvaliteediatribuudid) ütlevad, kui hästi see peab neid tegema: jõudlus, kättesaadavus, turve, kasutatavus, ligipääsetavus, hooldatavus ja muu; need seostuvad tihedalt arhitektuuriga (peatükk 3.1). **Piirangud** on lahenduse vaidlustamatud piirid: nõutud tehnoloogiad, standardid, eelarved, õigusnormid või liidesed olemasolevate süsteemidega. Eraldage ka **ärinõuded** (miks organisatsioon süsteemi tahab) **kasutajanõuetest** (mida kasutajad peavad saavutama) ja **süsteeminõuetest** (mida tarkvara peab seetõttu tegema). Hägustage need tasemed kokku ja ulatuse segadus ei lase end oodata.

### Selgitage nõuded välja päris allikatest, mitte eeldustest

Väljaselgitamine on aktiivne avastamine. Hankige nõuded huvirühmadelt intervjuude, töötubade, vaatluste, [prototüüpide](https://en.wikipedia.org/wiki/Software_prototyping) ning olemasolevate süsteemide ja dokumentide analüüsi kaudu. Otsige üles iga asjakohane huvirühm, sealhulgas kergesti tähelepanuta jäävad: käitajad, audiitorid, tugitöötajad ja inimesed, keda süsteem mõjutab, kuid kes seda kunagi otse ei kasuta. Siduge väljaselgitamine avastamise torustikuga (peatükk 11.1) ja kasutajakogemuse uuringuga (peatükk 5.1), nii et väljendatud soovid oleksid jälitatavad aluseks olevate vajadusteni. Salvestage iga nõude allikas ja põhjendus, sest teadmine, miks nõue olemas on, on just see, mis laseb seda hiljem turvaliselt muuta.

### Analüüsige, rääkige läbi ja seadke prioriteete

Toored väljaselgitatud vajadused on omavahel vastuolus, kattuvad ja liituvad rohkemaks, kui on teostatav. Analüüs on viis neid lepitada: liigitage nõuded, märgake konflikte, kaaluge teostatavust ja riski ning rääkige prioriteedid huvirühmadega läbi. Seadke prioriteedid avalikult, näiteks peab/peaks/võiks eristustega või väärtuse-ja-kulu järjestusega, et aja nappuses kärbiksite õiget ulatust. Ning modelleerige nõudeid seal, kus mudel lisab selgust: protsessivood, olekudiagrammid, andmemudelid ja liidese määratlused toovad esile lünki, mida proosa peidab.

### Spetsifitseerige õigel formaalsuse tasemel

Pange nõuded kirja vormis, mis sobib riski ja lugejaskonnaga. Suure kindlusnõudega riiklik süsteem võib õigustada ametlikku spetsifikatsiooni, mis on struktureeritud standardi nagu IEEE 29148 järgi; kiiresti liikuv tootemeeskond võib jäädvustada nõuded [kasutajalugudena](https://en.wikipedia.org/wiki/User_story) vastuvõtukriteeriumidega mahus (backlog). Mõlemal juhul peaks iga nõue olema aatomne, kontrollitav ja vaba libedatest sõnadest nagu „kiire“, „kasutajasõbralik“ või „jne“. Lisage vastuvõtukriteeriumid, nii et määratlete nõude kontrollimise viisi samal hetkel, kui selle kirjutate. Ning hoidke üht autoriteetset allikat, mitte ärge laske nõuetel hajuda e-kirjadesse, piletitesse ja slaididele.

### Valideerige enne ehitamist

Valideerimine kinnitab, et spetsifitseeritud nõuded on õiged ja ühtivad. Vaadake need huvirühmadega üle, käige läbi stsenaariumid ning kus saate, kasutage prototüüpe abstraktsete avalduste konkreetseks tegemiseks. Valideerimine on odavam kui mis tahes hilisem parandus: nõuete ülevaatuses tabatud defekt maksab murdosa sama defekti maksumusest tootmises.

### Hallake nõudeid ja hoidke jälgitavust

Nõuded muutuvad. Teie töö on seda muutust ohjata, mitte sellele vastu seista. Seadke sisse muudatusprotsess: kaaluge enne vastuvõtmist iga kavandatud muudatuse mõju, kulu ja allavoolu tagajärgi. Fikseerige nõuete lähtetase kokkulepitud punktides ja versioneerige need. Hoidke **[kahesuunalist jälgitavust](https://en.wikipedia.org/wiki/Requirements_traceability)**, mis seob iga nõude edasi kavandi, koodi ja testideni ning tagasi vajaduseni, millest see tuli. Jälgitavus vastab kahele küsimusele, mille järgi suured meeskonnad elavad: kui see vajadus muutub, mida see mõjutab; ja selle tarnitud funktsiooni puhul, milline vajadus seda õigustas? Reguleeritud kontekstis laiendage jälge kuni vastuvõtutõenditeni (testitulemused, auditikirjed, kooskõlastused), et saaksite vastavust tõendada, mitte lihtsalt kinnitada.

### Kohandage agiilse ja plaanipõhise kontekstiga

Plaanipõhistes ja reguleeritud programmides spetsifitseeritakse ja fikseeritakse nõuded üsna vara, ametliku muudatuste ohjamisega. Agiilses kontekstis elavad nõuded prioriseeritud areneva mahuna, mida täpsustatakse vahetult enne teostust ja valideeritakse pidevalt töötava tarkvara kaudu. Aluseks olevad tegevused on mõlemas samad; erinevad ainult ajastus, formaalsus ja artefaktid. Suured organisatsioonid segavad neid kaht sageli: stabiilsed suure kindlusnõudega kohustused spetsifitseeritakse ja jälitatakse ametlikult, tootekäitumist aga täpsustatakse iteratiivselt. Valige tasakaal riski, mitte ideoloogia järgi.

## Kompromissid: plussid ja miinused

| Lähenemine | Parim kasutus | Plussid | Miinused |
|---|---|---|---|
| Ametlik eelspetsifikatsioon | Suure kindlusnõudega, reguleeritud, fikseeritud ulatusega lepingud | Tugev jälgitavus; selge vastuvõtu alus; auditeeritav | Aeglane muuta; risk enne õppimist üle spetsifitseerida |
| Agiilne maht (backlog) | Arenevad tooted kaasatud huvirühmadega | Kiire tagasiside; kohaneb õppimisega; vähem raiskamist ehitamata ulatusel | Nõrgem pikaajaline jälgitavus; raskem auditeerida ja lepingustada |
| Hübriid (ametlikud piirangud + agiilne käitumine) | Segakohustustega ettevõtted | Rangus seal, kus loeb, paindlikkus mujal | Nõuab otsustust, mis osad on millised |

Keskne pinge on stabiilsuse ja õppimise vahel. Nõuete varajane fikseerimine ostab teile kindla vastuvõtu aluse ja auditeeritavuse, kuid maksab võime kohaneda ehitamise ajal õpituga. Nende edasilükkamine ostab kohanemisvõime, kuid maksab pikaajalise jälgitavuse ja lepingulise selguse. Rohkem nõuete inseneeriasse investeerimine vahetab ka lähiaja kiiruse hilisema väiksema ümbertegemise vastu: vahetus, mis tasub end, kui süsteemi maht, pikaealisus ja rikke tagajärjed kasvavad. Suurimad projektid ja kõige reguleeritumad asuvad kindlalt suure investeeringu poolel. Väikese panusega sisemine tööriist mitte.

## Küsimused meeskonnaga arutamiseks

1. **Kes loeb meie suurima riskiga süsteemi huvirühmaks ja keda me jätame vastuvõtuni välja?** Suures programmis pole vahelejäetud harva ilmsed kasutajad: need on käitajad, kes ajavad asja kell kolm öösel, audiitorid, kes peavad selle sertifitseerima, tugitöötajad, kes võtavad rikkeid vastu, ja mõjutatud mittekasutajad, kes kunagi sisse ei logi, kuid kelle andmeid te hoiate. Jätke nad vahele ja avastate nende nõuded kõige kallimal hetkel, vastuvõtul või pärast reguleerija küsimist. Tooge koosolekule konkreetne huvirühmade kaart ja pange see proovile: iga nõutud kohustuse (ligipääsetavus, privaatsus, dokumentide säilitamine, turve) kohta nimetage inimene, kes seda omab, ja nõue, mis selle jäädvustab. Kui te ei suuda omanikku nimetada, olete leidnud lünga ja lahendus on lisada see huvirühm väljaselgitamisse kohe, mitte sobitada tema vajadused hiljem fikseeritud arhitektuuri.

2. **Kui nõue muutub, kas suudame vastata, mida see mõjutab, enne muudatuse heakskiitmist?** See on praktiline test, kas teie kahesuunaline jälgitavus on päris või dekoratiivne. Suures või reguleeritud süsteemis võib üks reeglimuudatus levida kavandisse, koodi, testidesse ja vastuvõtutõenditesse ning selle pimesi heakskiitmine on viis tarnida vastavana näiv süsteem, mis vaikselt rikub varem rahuldatud reeglit. Tooge hiljutine muudatustaotlus ja proovige seda koosolekul edasi jälitada: kui selleks kulub pärastlõuna arheoloogiat, ei tee jälgitavus oma tööd. Vastus peaks ümber kujundama muudatusprotsessi, nii et mõju hindamine oleks kiire päring elava jälje vastu, mitte käsitsi jaht, ning lähtetasemed ja versioneerimine annaksid stabiilse punkti, mille vastu muuta.

3. **Kus elab meie nõuete üks autoriteetne allikas ja kui palju tõde on sellest väljaspool laiali?** Nõuete laialivalgumine (päris spetsifikatsioon elab e-kirjades, piletites, slaididel ja kellegi mälus) on üks levinumaid rikkeid suurtes meeskondades ning see on saatuslik auditeeritavates süsteemides, kus peate näitama, mis kokku lepiti. Otsustage valjult, milline kirjesüsteem on kanooniline, ja käsitlege mujal väidetut mustandina, kuni see sinna koos allika ja põhjendusega maandub. Tooge tõendid: loendage, mitu hiljutist ulatuse vaidlust taandus kahele inimesele, kes tsiteerisid eri „lõplikke“ versioone. Kui arv on suurem kui null, on tegevus koondada üheks allikaks ja kirjutada üles iga nõude põhjendus, sest teadmine, miks nõue olemas on, on just see, mis laseb seda hiljem turvaliselt muuta või loobuda.

4. **Kas meie mittefunktsionaalsed nõuded jäädvustatakse piisavalt vara, et arhitektuuri juhtida, või avastame neid jätkuvalt pärast struktuuri fikseerimist?** Jõudluse, kättesaadavuse, turbe ja ligipääsetavuse kohustused kujundavad arhitektuuri rohkem kui enamik funktsioone ning suures programmis on need nõuded, mis kõige sagedamini liiga hilja pinnale tõusevad, kui neid rahuldama pidav struktuur on juba betooni valatud. Vastassuunaline tõmme on päris: funktsionaalset käitumist küsivad huvirühmad valjult ja see demonstreerib hästi, samas kui nõue „alla sekundiline vastus tippkoormusel“ või „WCAG ligipääsetavuse vastavus“ on nähtamatu, kuni seda rikutakse. Tooge suurima riskiga süsteemi praegune mittefunktsionaalsete nõuete nimekiri, ajahetk, mil igaüks kirjutati, ja kas arhitektuur (peatükk 3.1) sai need selgete tõukajatena või tuletas ise. Suurettevõtetes ja riigiasutustes lisage nõutud kvaliteedikohustused (krüpteerimine, dokumentide säilitamine, ligipääsetavuse seadus) ja kontrollige, et igaüks on kirja pandud mõõdetav nõue, mis antakse kavandamisele, mitte eeldus, sest kvaliteediatribuudi tagantjärele lisamine pärast vastuvõttu on koht, kus eelarved ja ajakavad vaikselt surevad.

5. **Milline formaalsuse tase on iga meie omandis süsteemi jaoks õige ja kas valime selle riski või harjumuse järgi?** Ühes suures organisatsioonis töötab tavaliselt süsteemide spekter, alates äravisatavast sisemisest tööriistast kuni elu- või ohutuskriitilise reguleeritud platvormini, ning ühe tseremoonia rakendamine kõigile kas matab väikese riskiga töö paberitesse või jätab suure riskiga töö alaspetsifitseerituks. Pinge on ametliku eelspetsifikatsiooni auditeeritavuse ja kindla vastuvõtu aluse ning areneva mahu kiire tagasiside ja väiksema raiskamise vahel ning aus vastus on enamikule ettevõtetele teadlik segu: vormistage ja jälitage stabiilsed suure kindlusnõudega kohustused, täpsustades tootekäitumist iteratiivselt. Tooge lühike süsteemide inventuur järjestatuna rikke tagajärgede, regulatiivse riski ja muutumise määra järgi ning nimetage igaühe kohta tegelikult kasutatav formaalsus ja riski õigustatud formaalsus. Hankemenetluse ja standardi nagu IEEE 29148 külge ankurdatud riiklikus programmis dikteerib formaalsuse osalt leping, nii et arutelu teema on, kus saab agiilset täpsustamist peale kihistada, lõhkumata jälgitavust, millest audit sõltub.

6. **Kas iga nõue meie suurima riskiga süsteemis on kontrollitav ja kas igaüks kannab vastuvõtukriteeriume, mis kirjutati samal hetkel kui nõue?** Nõue, mida te ei saa kontrollida, pole nõue, vaid soov, ja libedad sõnad nagu „kiire“, „turvaline“ või „kasutajasõbralik“ läbivad ülevaatuse just seetõttu, et keegi ei saa neid läbi kukutada. Suure meeskonna jaoks loeb see kahekordselt: kontrollimatud nõuded tekitavad vastuvõtul ulatuse vaidlusi ja muudavad võimatuks öelda, millal funktsioon on tõesti valmis. Vastukaal on kiirus, sest igale nõudele mõõdetava kriteeriumi ja kontrollimeetodi lisamine on algul aeglasem kui proosa kirjutamine, kuid see on odavaim kaitse kallima hilise ümbertegemise vastu. Tooge näidis hiljutistest nõuetest ja testige igaüht lihtsa latiga: kas see on aatomne, mõõdetav ja nimetab, kuidas seda kontrollitakse. Reguleeritud ja riiklikus kontekstis laiendage testi tõenditele: nõuet ilma jälitatud ja läbitud vastuvõtutõendita ei peeta tarnituks, ükskõik mida tarkvara näib tegevat, nii et vastuvõtukriteeriumid on vastavuse kirje seeme, mille peate lõpuks esitama.

## Sektori vaade

**Idufirma.** Pisikese meeskonna ja napi rahavaruga hoidke nõuded nii kerged, kui pääsete: kasutajalood vastuvõtukriteeriumidega ühes ühises mahus, mitte spetsifikatsioonidokument. Distsipliin, mis tasub end isegi siin, on päris kasutajatega rääkimine enne ehitamist ning iga loo allika ja põhjenduse salvestamine, nii et nädal, mille oleksite vale funktsiooni ehitamisele kulutanud, on säästetud nädal. Jätke ametlik jälgitavus vahele, kuid ärge kunagi jätke vahele vestlust, mis ütleb, milline on päris vajadus.

**Väikeettevõte.** Tõenäoliselt pole teil ärianalüütikut ega nõuete spetsialisti, nii et töö langeb sellele, kes on kliendile kõige lähemal, ja domineerib ostmise ja ehitamise küsimus. Raamistage nõuded lühikese prioriseeritud nimekirjana vajalikest tulemustest ning kasutage seda valmistööriistade hindamiseks, mitte eritellimusel ehituse spetsifitseerimiseks. Olge range aluseks oleva vajaduse eraldamisel tarnija funktsioonide loetelust, sest nõue „meil on vaja toodet X“ sulgeb vaikselt odavamad võimalused, mis oleksid päris vajaduse rahuldanud.

**Suurettevõte.** Maht muudab nõuded lepinguks, mis laseb paljudel meeskondadel ehitada üht sidusat süsteemi, seega on prioriteediks järjepidevalt rakendatav standardprotsess: määratletud kategooriad, kahesuunaline jälgitavus vajadusest testini, üks autoriteetne allikas ja lähtetasemetega ohjatud muutus. Eraldage selgelt äri-, kasutaja- ja süsteeminõuded ning andke mittefunktsionaalsed nõuded arhitektuurile tõukajatena, et ulatus ja kvaliteedikohustused ei hajuks meeskondade vahele. Segage stabiilsete suure kindlusnõudega kohustuste ametlikku spetsifitseerimist tootekäitumise agiilse täpsustamisega ning juhtige tasakaalu riski, mitte mis tahes ühe meeskonna eelistuse järgi.

**Riigisektor.** Hankereeglid ehitavad sageli kogu lepingu nõuete spetsifikatsiooni ümber, mis on tihti struktureeritud standardi nagu IEEE 29148 järgi, seega on täpsus ja täielikkus lepingulised, mitte valikulised. Hoidke nõuete jälgitavusmaatriksit, mis seob iga nõude kavandi, testijuhtumite ja vastuvõtutõenditega, sest tarnija makse, audit ja käitusluba sõltuvad kõik tõendatud katvusest. Läbipaistvus ja avalik vastutus tõstavad lävendit veelgi: ligipääsetavuse, privaatsuse ja dokumentide säilitamise nõutud kohustused peavad igaüks ilmuma selge kontrollitava nõudena ning nõue ilma jälitatud läbitud tõendita pole lihtsalt tarnitud.

## Näited

**Idufirma.** Nelja inimesega idufirma, mis ehitab ajaplaneerimise rakendust, jäädvustab nõuded kasutajalugudena vastuvõtukriteeriumidega ühises mahus, mitte ametliku spetsifikatsioonina. Enne kalendrite sünkroonimise funktsiooni kirjutamist kulutab asutaja pärastlõuna viie võimaliku kliendiga rääkimisele ja saab teada, et päris vajadus on topeltbroneeringute vältimine kahe tööriista vahel, mitte sünkroonimine, mida eeldati. See üks vestlus raamistab loo ümber ja säästab nädala vale asja ehitamist. Isegi selles mahus kirjutavad nad üles iga loo allika ja põhjenduse, nii et prioriteetide nihkudes saavad nad ulatust loobuda või ümber teha, vaidlemata uuesti, miks see olemas oli.

**Suurettevõte.** Rahvusvaheline pank asendab oma laenude väljastamise platvormi. Nõuete meeskond eraldab ärinõuded (vähendada heakskiitmise aega, täita laenuregulatsioone), kasutajanõuded (laenuametnikud peavad võrdlema pakkumisi ühes vaates) ja süsteeminõuded (platvorm peab integreeruma kolme tuumsüsteemiga). Mittefunktsionaalsed nõuded (alla sekundiline vastus tavapäringutele, 99,95% kättesaadavus, isikuandmete krüpteerimine) jäädvustatakse selgelt ja antakse arhitektuurile (peatükk 3.1) tõukajatena. Iga nõue on jälitatud mahu kaudu automaatsete vastuvõtutestideni. Kui reguleerija küsib, kuidas konkreetne laenureegel jõustatakse, järgib meeskond lihtsalt jälge reeglist selle kontrolliva testini.

**Riigisektor.** Riiklik asutus hangib ametliku hankemenetluse kaudu toetuste õigustatuse süsteemi. Leping ankurdatakse IEEE 29148 järgi struktureeritud nõuete spetsifikatsiooniga, mis katab funktsionaalsed õigustatuse reeglid, nõutud ligipääsetavuse vastavuse, privaatsuse ja dokumentide säilitamise piirangud ning turbekontrollid. Nõuete jälgitavusmaatriks seob iga nõude kavandielementide, testijuhtumite ja vastuvõtutõenditega. Nii tarnija maksed kui ka käitusluba (ametlik heakskiit süsteemi tootmises käitamiseks) sõltuvad tõendatud katvusest. Nõuet ilma jälitatud ja läbitud vastuvõtutõendita ei peeta lihtsalt tarnituks, ükskõik mida tarkvara näib tegevat.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Nõuete inseneeria majanduslik argument toetub hilise defektide parandamise kulule. Valdkonna uuringud leiavad järjepidevalt, et nõuete defektid on projektide ebaõnnestumise levinumate ja kallimate põhjuste hulgas ning et defekti parandamise kulu ronib suurusjärkude kaupa nõuete faasist tootmiseni. Seega on nõuete selgitamisele ja valideerimisele kulutatud raha tegelikult hoob: tagasihoidlik investeering vara säästab teid vale asja ehitamisest, testimisest ja käitamisest.

Nõuete omamise kogukulu hõlmab pidevat väljaselgitamise, spetsifitseerimise, tööriistade ja muudatuste halduse vaeva kogu süsteemi eluea jooksul; see pole ühekordne kulu. Selle vastas seisab kehvade nõuete kulu: ümbertegemine, ulatuse vaidlused, ajakava ületamine, läbikukkunud vastuvõtt, lepingulised trahvid ning reguleeritud keskkonnas trahvid või loa kaotus. Juhtkonna jaoks raamistage nõuete küpsus riski vähendamise ja ennustatavusena. Jälgige nõuete kõikumist, defektide päritolu ja valideeritud vajaduseni jälitatava tarnitud töö osakaalu ning siduge need projektijuhtimise prognoosimisega (peatükk 10.6). Tasuvus ei ilmu funktsioonina. See ilmub rikete ja ümbertegemisena, mida kunagi ei juhtunud.

## Antimustrid ja lõksud

- **Nõueteks maskeeritud lahendused:** valitud tehnoloogia või ekraanipaigutuse spetsifitseerimine aluseks oleva vajaduse asemel, mis sulgeb paremad võimalused.
- **Mitmetähenduslik keel:** „kiire“, „turvaline“, „intuitiivne“ ilma mõõdetava kriteeriumita, mis teeb nõude kontrollimatuks.
- **[Kullatamine](https://en.wikipedia.org/wiki/Gold_plating_(software_engineering)):** nõuete jäädvustamine, mida ükski huvirühm tegelikult ei vaja, mis paisutab ulatust ja kulu.
- **Puuduvad mittefunktsionaalsed nõuded:** jõudluse, turbe või ligipääsetavuse kohustuste avastamine alles pärast arhitektuuri fikseerimist.
- **Nõuete laialivalgumine:** tõde on laiali e-kirjades, piletites ja slaididel ilma autoriteetse allikata.
- **Külmutatud või ohjamata muutus:** kas igasuguse muutuse keelamine või iga muutuse vastuvõtmine ilma mõju hindamata.
- **Jälgitavuse puudumine:** suutmatus vastata, mida muudatus mõjutab või miks funktsioon olemas on, saatuslik auditeeritavates süsteemides.
- **Analüüsiparalüüs:** lõputu spetsifitseerimine, mis lükkab edasi töötavast tarkvarast õppimise.
- **Eiratud huvirühmad:** käitajad, audiitorid ja mõjutatud mittekasutajad jäetakse vastuvõtuni välja.

## Küpsusmudel

- **Tase 1, algatamine.** Nõuded on kaudsed või suulised, jäädvustatud ebajärjekindlalt ja reaktiivselt. Ulatuse vaidlused ja ümbertegemine on tavalised; jälgitavust, vastuvõtukriteeriume ega määratletud protsessi pole.
- **Tase 2, arendamine.** Mõned meeskonnad panevad nõuded kirja ja jälgivad neid projekti kaupa, põhilise prioriseerimise ja juhusliku muudatuste käsitlusega. Tavad on olemas, kuid erinevad meeskonniti ja inimeseti, nii et kategooriad, formaalsus ja kvaliteet on organisatsioonis ebajärjekindlad.
- **Tase 3, standardimine.** Standardne nõuete protsess on dokumenteeritud ja jõustatud kogu organisatsioonis: määratletud kategooriad, väljaselgitamise ja valideerimise tavad, autorluse hetkel lisatavad vastuvõtukriteeriumid, üks autoriteetne allikas ja kahesuunaline jälgitavus vajadusest testini, kohandatud järjepidevalt agiilse või plaanipõhise kontekstiga.
- **Tase 4, juhtimine.** Protsessi mõõdetakse ja juhitakse andmetega. Nõuete kõikumist, defektide päritolu, jälgitavuse katvust ja valideeritud vajaduseni jälitatava tarnitud töö osakaalu jälgitakse lähtetaseme suhtes; jälgitavus ulatub vastuvõtutõendite ja vastavuseni; nõuete mõõdikud toidavad projekti prognoosimist (peatükk 10.6), nii et muudatuste ja kvaliteedi otsused toetuvad tõenditele, mitte arvamusele.
- **Tase 5, orkestreerimine.** Nõuete tava täiustatakse pidevalt ja see on lõimitud kogu organisatsioonis. Formaalsust häälestatakse kohanevalt riski ja tulemuste järgi, väljaselgitamise ja jälgitavuse tööriistad seostuvad avastamise, arhitektuuri ja tarnega ning organisatsioon kasutab omaenda mõõtmisajalugu korduvate nõuete defektide ennetamiseks enne, kui need koodi jõuavad.

## Arutelumõtted

- Kuidas eristada päris nõuet enneaegsest lahendusest, kui vanem huvirühm esitab selle lahendusena?
- Milline nõuete formaalsuse tase on õige teie suurima riskiga süsteemile ja milline väikseima riskiga süsteemile ning kes otsustab?
- Kuidas hoida kahesuunaline jälgitavus ajakohasena kiiresti liikuvas agiilses mahus, ilma et sellest saaks bürokraatlik üldkulu?
- Millised mittefunktsionaalsed nõuded avastatakse teie organisatsioonis kõige sagedamini liiga hilja ja miks?
- Mis on reguleeritud programmis piisav vastuvõtutõend, et nõue täideti?
- Kuidas peaksid tehisaru abil väljaselgitamise ja spetsifitseerimise tööriistad muutma teie nõuete tava ja milliseid uusi riske need toovad?

## Põhijäreldused

- Nõuded väljendavad vajadusi ja piiranguid, mitte lahendusi; need peavad olema vajalikud, ühemõttelised, kontrollitavad ja jälitatavad.
- Eraldage funktsionaalsed, mittefunktsionaalsed ja piirangunõuded ning äri-, kasutaja- ja süsteemitase.
- Selgitage välja päris huvirühmadelt, analüüsige ja seadke prioriteete, spetsifitseerige sobival formaalsusel, valideerige enne ehitamist ja hallake muutust.
- Kahesuunaline jälgitavus vajadusest vastuvõtutõendini on vastutuse selgroog, eriti reguleeritud keskkonnas.
- Agiilne ja plaanipõhine kontekst jagavad samu tegevusi; need erinevad ajastuses, formaalsuses ja artefaktides, seega valige riski järgi.
- Kehvade nõuete kulu makstakse hilja ja korrutatult; varajane investeerimine on hoob ümbertegemise ja läbikukkunud vastuvõtu vastu.

## Viited ja lisalugemine

- IEEE ja ISO/IEC, *Guide to the Software Engineering Body of Knowledge (SWEBOK)*, tarkvaranõuete teadmusvaldkond
- Karl Wiegers ja Joy Beatty, *Software Requirements*
- ISO/IEC/IEEE 29148, *Systems and software engineering: Life cycle processes: Requirements engineering*
- Suzanne Robertson ja James Robertson, *Mastering the Requirements Process*
- Dean Leffingwell, *Agile Software Requirements*
- Mike Cohn, *User Stories Applied*
- Ian Sommerville, *Software Engineering* (nõuete inseneeria peatükid)
