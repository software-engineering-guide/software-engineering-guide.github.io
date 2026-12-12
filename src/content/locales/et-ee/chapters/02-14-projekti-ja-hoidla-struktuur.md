# 2.14 Projekti ja hoidla struktuur

## Ülevaade ja motivatsioon

Projekti ja hoidla struktuur on koodibaasi füüsiline korraldus: kaustad, failid ja nimetamiskokkulepped, mis määravad, kus mingi asi elab. *Hoidla* (inglise keeles repository, sageli lühendatult „repo“) on [versioonihaldusega](https://en.wikipedia.org/wiki/Version_control) konteiner, mis hoiab projekti faile ja nende ajalugu. *Projekt*, vahel mitut seotud komponenti koondades nimetatud *lahenduseks*, on ehitatava tarkvara loogiline üksus. Struktuur on kaart, millega tarkvara leida, mõista ja muuta.

Väikeses meeskonnas suudab üks inimene kogu paigutust peas hoida. Suures meeskonnas, kus on sadu või tuhandeid insenere, sagedased liikumised meeskondade vahel ning tulevad ja lähevad töövõtjad, nõuab iga erinevalt korraldatud hoidla uue kognitiivse maksu. Kui avate võõra repo, peaksite oskama ära arvata, kus on lähtekood, testid, dokumentatsioon ja juurutuse konfiguratsioon, ilma juhendit lugemata. Kui iga repo vastab neile küsimustele samamoodi, on liikuvus odav ja sisseelamine kiire. Kui iga repo on omamoodi lumehelves, muutub iga kontekstivahetus väikeseks uurimisprojektiks.

Suurettevõtete ja riigiasutuste keskkonnas on järjepidev struktuur ka kontrolli ja kindluse küsimus. Audiitorid, turbeülevaatajad ja pikaajalised hooldajad, kes töötavad sageli aastaid pärast algsete autorite lahkumist, peavad usaldusväärselt leidma spetsifikatsioonidokumendid, litsentsifailid, turbepoliitikad ja ehitusmääratlused. Ennustatav paigutus laseb ka automaatsetel tööriistadel (skannerid, sõltuvuste analüsaatorid, vastavuskontrollid) töötada ühtemoodi kogu süsteemiportfellis. Seega käsitleb see peatükk struktuuri kokkuleppena, mille otsustate ühe korra ja rakendate kõikjal. See on tihedalt seotud kodeerimisstandardite ja stiili (peatükk 2.1), versioonihalduse ja lähtekoodi haldamise (peatükk 2.6) ning dokumentatsiooniga (peatükk 2.7).

## Põhiprintsiibid

- Järgige *[vähima üllatuse printsiipi](https://en.wikipedia.org/wiki/Principle_of_least_astonishment)*: paigutus peaks vastama sellele, mida kogenud insener ootaks, nii et midagi ei pea pähe õppima.
- Järjepidevus hoidlate vahel võidab kohaliku nutikuse; kõikjal piisavalt ühtlane struktuur on väärt rohkem kui ühes kohas täiuslik struktuur.
- [README](https://en.wikipedia.org/wiki/README) on välisuks; uustulnuk peaks end ainult selle põhjal orienteerima.
- Tehke struktuur nimede kaudu ennast kirjeldavaks, nii et kaustad ja failid kuulutavad oma eesmärki.
- Jõustage struktuur karkassi ja mallidega, mitte tahtejõu ja ülevaatuse kommentaaridega.
- Eraldage mured füüsiliselt: lähtekood, testid, dokumendid, ehitus ja juurutus kuuluvad eraldi ennustatavatesse kohtadesse.
- Korraldage sõltuvused nii, et need voolaksid ühes suunas, stabiilsetest tuumadest muutlike servade poole.

## Soovitused

### Võtke kasutusele järjepidev ülataseme paigutus

Määratlege standardne ülataseme kaustade kogum, mida iga hoidla kasutab, kus kohaldatav, ja dokumenteerige, milleks igaüks on. Levinud tarnijaneutraalne kokkulepe sisaldab: lähtekoodikausta (sageli `src`) tootmiskoodile; testikausta (sageli `test` või `tests`) automaattestidele; `docs` kausta dokumentatsioonile; `build` kausta ehitusmääratlustele ja väljunditele; `deploy` kausta juurutusele ja *[taristule kui koodile](https://en.wikipedia.org/wiki/Infrastructure_as_code)* (serverite, võrkude ja teenuste masinloetavad määratlused, käsitletud peatükis 8.2); `scripts` kausta automatiseerimisele ja arendaja tööriistadele; `examples` kausta käivitatavatele näidistele; ning `spec` või `specification` kausta nõuetele ja kavandi spetsifikatsioonidele. Mitte iga repo ei vaja iga kausta, kuid kus mure on olemas, peaks see elama oodatud kohas oodatud nimega.

### Tehke README-st sisenemispunkt

Nõudke hoidla juurkaustas README-faili ühe kanoonilise alguspunktina. See peaks ütlema, mis projekt on, kuidas seda ehitada ja käitada, kuidas teste käivitada, kust leida sügavamat dokumentatsiooni, kes seda omab ja kuidas panustada. README pole kogu dokumentatsiooni komplekt; see on indeks, mis viitab ülejäänule (peatükk 2.7). Käsitlege puuduvat või vananenud README-d defektina, sest see on esimene, mida iga uus insener, audiitor või lõimija loeb.

### Standardige redaktori ja konfiguratsioonifailid

Pange ühine redaktori ja tööriistade konfiguratsioon hoidlasse, et iga panustaja saaks automaatselt järjepideva käitumise. `.editorconfig` fail (lihtne redaktorist sõltumatu fail, mis määratleb tühikute, taanete ja reavahetuste reeglid) hoiab põhivorminduse ühtlasena eri redaktorites ja operatsioonisüsteemides. Lisage versioonihaldussüsteemi eiramisfail (nii et ehitusväljundeid ja kohalikke artefakte kunagi ei commit'ita) koos peatükis 2.1 kirjeldatud ühiste vormindaja ja linteri konfiguratsioonidega. Need failid teevad hoidla kokkulepped aktiivseks, mitte ainult dokumenteerituks.

### Määratlege nimetamise ja kaustade kokkulepped

Leppige kokku kaustade ja failide nimetamise kokkulepped (suur- ja väiketähed, eraldajad, ainsus versus mitmus ning nõutavad järelliited nagu teste tähistavad) ja rakendage neid ühtlaselt. Nimed peaksid avaldama kavatsust ja vastama organisatsioonis mujal kasutatavale valdkonnasõnavarale. Eesmärk on lihtne: tee peaks tähendust edasi andma, nii et kausta või faili nime lugemine ütleb, mis selle sees on, seda avamata.

### Korraldage kihid ja sõltuvused teadlikult

Struktureerige koodibaas nii, et arhitektuurikihid paistaksid kaustapaigutuses ja sõltuvused voolaksid ühes mõistlikus suunas. Kõrgema taseme poliitika ei tohiks sõltuda madala taseme detailist. Ühine stabiilne kood peaks olema seal, kuhu paljud moodulid ulatuvad tsükleid loomata. Kui teete kihistuse füüsiliseks, kataloogipuus peegelduvaks, austavad insenerid seda tõenäolisemalt ning rikkumised on ülevaatusel ja automaatsetes sõltuvuskontrollides kergem märgata.

### Jõustage struktuur karkassi ja mallidega

Pakkuge *[karkassi](https://en.wikipedia.org/wiki/Scaffold_%28programming%29)* (scaffolding), lähteprojekti automaatset genereerimist, nii et uued hoidlad algavad juba korrektselt. *Mall* ehk *cookiecutter* (parameetritega projektiskelett, mis genereerib mõne küsimuse vastustest valmis hoidla) kodeerib standardpaigutuse, README, konfiguratsioonifailid ja [pideva lõimimise](https://en.wikipedia.org/wiki/Continuous_integration) (CI) seadistuse ühte kohta. Kui insenerid loovad uusi teenuseid ühisest mallist, saab järjepidevusest püüdluse asemel vaikeväärtus ja malli täiustused jõuavad tulevastesse projektidesse.

### Hoidke struktuur paljude hoidlate lõikes mahus järjepidev

Käsitlege paigutust ennast juhitud standardina: hooldatuna keskselt nagu iga muu inseneristandard (peatükk 1.7) ja versioonituna nagu kood (peatükk 2.6). Avaldage see, andke seda teostavad mallid ja lubage kõrvalekaldeid ainult dokumenteeritud erandiprotsessi kaudu, et „standard“ säilitaks tähenduse. Portfelli mahus tuleb peaaegu kogu struktuuri väärtus selle ühtlusest hoidlate vahel, nii et triiv on põhirisk, mida juhtida.

### Laske struktuuril teavitada monorepo ja mitme hoidla valikut

Siduge struktuur peatükis 2.6 käsitletud hoidlapiiri otsusega. *[Monorepo](https://en.wikipedia.org/wiki/Monorepo)* (üks hoidla, mis hoiab palju projekte) vajab selget sisemist kokkulepet projektide ja nende ühise koodi eraldamiseks, et ühtne puu püsiks navigeeritav. *Mitme hoidla* lähenemine (palju väikesi hoidlaid, üks projekti või teenuse kohta) vajab tugevat hoidlateülest järjepidevust, et iga repo tunduks tuttav, kuigi see seisab eraldi. Kummalgi juhul hoiab dokumenteeritud mallitud struktuur navigeerimise ennustatavana. Piirivalik muudab, kus kokkulepet rakendate, mitte seda, kas vajate.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused |
|---|---|---|
| Range organisatsiooniülene standardpaigutus | Kohene tuttavlikkus; liikuvad insenerid; ühtsed tööriistad | Aeg-ajalt kehv sobivus ebatavalistele projektidele; vajab juhtimist |
| Meeskonnapõhine paigutusvabadus | Kohalik optimeerimine; suur autonoomia | Killustatus; kulukas kontekstivahetus; ebajärjekindlad tööriistad |
| Karkass ja mallid | Vaikimisi korrektsed repod; muudatused levivad | Mallide hooldus; genereeritud repode triivi risk |
| Sügav kihiline kaustahierarhia | Selge struktuur; selged piirid | Navigeerimise üldkulu; pikad teed; üleinseneerimise risk |
| Lame madal paigutus | Kerge sirvida; vähe tseremooniat | Kehv eraldus; laguneb projekti kasvades |

Domineeriv kompromiss on ühtlus autonoomia vastu. Üks standardpaigutus eemaldab hõõrdumise paljudel koodibaaside vahel liikuvatel inseneridel selle hinnaga, et aeg-ajalt ei mahu projekti vajadused korralikult vormi. Suures organisatsioonis kaalub tuttavlikkuse ühine kasu peaaegu alati selle kohaliku kaotuse üle. Seepärast on soovitatud hoiak tugev vaikestandard pluss dokumenteeritud eranditee (peatükk 1.7), mitte jäik ühtlus ega juhtimata vabadus. Teisejärguline kompromiss on sügavus lihtsuse vastu: piisavalt struktuuri päris murede eraldamiseks, kuid mitte nii palju, et navigeerimine muutub matkaks läbi tühjade kaustade.

## Küsimused meeskonnaga arutamiseks

1. **Kui insener liigub meie võõrasse reposse, kui kaua läheb, kuni leitakse testid, juurutuse konfiguratsioon ja omanik?** See on navigeerimismaks, mida struktuur on olemas kõrvaldama, ning portfelli mahus makstakse seda tuhandeid kordi aastas väikeste kogustena, mis liituvad tõsiseks kaotatud inseneeriaajaks. Vähima üllatuse printsiibi mõte on, et kogenud insener suudab juhendit lugemata ära arvata, kus elavad lähtekood, testid, dokumendid ja juurutus, seega on aus test, kas see oletus õnnestub teie repodes. Tooge koosolekule päris arv: mõõtke aega, kui orienteerute kahes-kolmes võõras sisemises hoidlas, või võtke sisseelamise andmed selle kohta, kui kaua uutel liitujatel läheb esimese muudatuseni. Kui vastus mõõdetakse uurimispäevades, mitte äratundmise minutites, olete lumehelves-repode kulu kvantifitseerinud ja see õigustab ühekordset investeeringut igas repos jagatud standardpaigutusse.

2. **Kas meie arhitektuurikihid paistavad kaustapuus või peituvad sõltuvustsüklid lameda paigutuse sees?** Struktuur on enamat kui leitavus: kui teete kihistuse füüsiliseks, austavad insenerid seda ning ülevaatajad ja automaatsed sõltuvuskontrollid märkavad rikkumisi, lame hunnik aga laseb sobimatul sidususel ja tsüklitel märkamatult sisse hiilida, kuni muutmine muutub ohtlikuks. Suures pikaealises süsteemis hoiab see ära, et kõrgema taseme poliitika vaikselt sõltuks madala taseme detailist, ning see on just selline erosioon, mida on odav ennetada ja kallis lahti harutada. Tooge sõltuvusgraaf või tehke kiire kontroll: kas on tsükleid ja kas midagi stabiilset sõltub millestki muutlikust? Vastus peaks lükkama teid peegeldama kihte kataloogides ja lisama automaatsed sõltuvussuuna kontrollid, nii et piirid on puus nähtavad ja torustikus jõustatud, mitte elavad ainult kellegi vaimses mudelis.

3. **Kas meie uued hoidlad algavad mallist korrektselt või toetume vikilehele ja headele kavatsustele?** Karkassiga jõustatud struktuur on vaikeväärtus; dokumendis kirjeldatud struktuur triivib, sest tegelikkus järgib seda, mis genereerib repod, mitte seda, mida leht ütleb, milline peaks olema. Suure või reguleeritud organisatsiooni jaoks on see ka kindluse küsimus: kui iga repo genereeritakse ühisest mallist, leiavad turbeskannerid, sõltuvuste analüsaatorid ja audiitorid litsentsi, turbepoliitika, spetsifikatsiooni ja ehitusmääratluse iga kord samast kohast, tarnijate ja aastate lõikes. Tooge tõendid: mitu hiljutist repot loodi standardmallist ja mitu käsitsi kokku panduna ning kui kaugele on mallitud neist triivinud? Tegevus on teha mallist ainus lihtne viis hoidla alustamiseks, juhtida seda versioonitud standardina dokumenteeritud eranditeega ja tuvastada triiv automaatselt, sest peaaegu kogu struktuuri väärtus elab ühtluses.

4. **Kas oleme otsustanud, kas meie standard katab monorepo või palju eraldi hoidlaid, ja kas sama kokkulepe tegelikult kehtib mõlemal pool seda piiri?** Hoidlapiiri valik muudab, kus kokkulepet rakendate, mitte seda, kas vajate, ning vale valik tähendab üht hiigelpuud, kus keegi ei navigeeri, või laialivalgunud reposid, millest igaüks tundub võõras. Monorepo vajab selget sisemist kokkulepet projektide ja ühise koodi eraldamiseks, et üks puu püsiks navigeeritav, mitme hoidla lähenemine aga tugevat reposidülest järjepidevust, et iga eraldiseisev repo tunduks ikka tuttav. Tooge praegune inventuur: mitu hoidlat teil on, kuidas ühine kood eraldatakse monorepos ja ajastatud test, kas insener leiab projekti suurest puust sama kiiresti kui eraldi repost. Suurettevõtte või riikliku programmi jaoks, kus eri tarnijad tarnivad eraldi hoidlaid, otsustage teadlikult, millised kokkuleppe osad on universaalsed ja millised piiripõhised, sest audiitorid ja platvormitööriistad peavad töötama ühtemoodi, ükskõik kas kood saabub ühe puuna või viiekümnena.

5. **Kes omab meie struktuuristandardit ja mis tegelikult juhtub, kui projekt tõeliselt sinna ei mahu?** Portfelli mahus tuleb peaaegu kogu struktuuri väärtus ühtlusest, seega on päris riskid omanikuta mädanev standard ja nii ähmane eranditee, et iga meeskond leiutab vaikselt oma paigutuse. Pinge on jäiga ühtluse vahel, mis ei sobi ühelegi ebatavalisele projektile, ja juhtimata vabaduse vahel, mis killustab kõike, ning terve vastus on tugev vaikeväärtus pluss dokumenteeritud auditeeritav erandiprotsess, mida juhib nimeline omanik ja mis on versioonitud nagu kood. Tooge tõendid: kas on üks vastutav omanik, muutuste logiga versioonitud standardidokument, antud erandite ja nende põhjuste logi ning arv dokumenteerimata kõrvalekaldeid, mida loodusest leiate. Suurettevõtete ja riigiasutuste keskkonnas on keegi salvestamata erand kontrollilünk, seega siduge iga kõrvalekalle kirjaliku põhjenduse ja ülevaatuse kuupäevaga ning veenduge, et paigutust nõudvad hankelepingud nimetavad ka, kes võib sellest kõrvalekaldumist heaks kiita.

6. **Kas meie README ja hoidlasse pandud konfiguratsioonifailid teevad kokkulepped aktiivseks või on need dekoratsioon?** README on välisuks ning sisse pandud `.editorconfig`, eiramisfail ja linteri konfiguratsioon on see, mis teeb kokkulepped isejõustuvaks, kuid need on esimesed vananevad asjad ja viimased, mida keegi märkab, kuni audiitor või uus liituja ei saa projekti ehitada. Pinge on ajakohasena püsiva lahja README ja triiviva põhjaliku vahel ning inimeste korrektse vormindamise usaldamise ja ühise konfiguratsiooniga automaatse jõustamise vahel. Tooge näidis: võtke viis repot ja kontrollige, mitu README-d ütleb tegelikult, mis projekt on, kuidas seda ehitada, testida ja käitada ning kes seda omab, ning mitmel on ühised konfiguratsioonifailid, mitte lootmine individuaalsetele harjumustele. Suure või reguleeritud organisatsiooni jaoks, kus lõimijad, turbeülevaatajad ja pikaajalised hooldajad loevad README-d enne kõike muud, käsitlege puuduvat või vananenud välisust omanikuga defektina ja kontrollige konfiguratsioonifailide olemasolu automaatselt, et vastavus ei sõltuks heast tahtest.

## Sektori vaade

**Idufirma.** Kiirus võidab, seega leppige esimese repo jaoks kokku üks lihtne piisavalt lame paigutus (src, test, docs, scripts, täidetud README, `.editorconfig` ja eiramisfailid) ning salvestage see samal pärastlõunal kerge mallina. Genereerige teine teenus sellest, et mõlemad repod tunduksid tuttavad ja uus töövõtja elaks sisse tundidega, mitte lumehelvest pöördprojekteerides. Hoiduge sügavatest hierarhiatest ja raskest juhtimisest, mida te veel ei vaja; kogu tulu siin on see, et kaks asutajat ja töövõtja jagavad üht kaarti.

**Väikeettevõte.** Kui pole platvormispetsialisti ja eelarve on kitsas, võtke kasutusele paigutuskokkulepe, mida teie keel või raamistik juba eeldab, mitte ärge leiutage oma, et valmistööriistad ja uus töötaja saabuksid sellega juba tuttavana. Ostke karkass (raamistiku generaator või cookiecutter mall), mitte ärge ehitage oma, ja kulutage napp vaev täidetud README ajakohasena hoidmisele. See README on odavaim kindlustus päevaks, mil ainus paigutust tundnud inimene edasi liigub.

**Suurettevõte.** Paljude meeskondade ja sadade hoidlate lõikes on eesmärk ühtlus: avaldage versioonitud struktuuristandard, genereerige iga uus teenus ühistest mallidest, tuvastage triiv automaatselt ja lubage kõrvalekaldeid ainult dokumenteeritud erandiprotsessi kaudu. Kuna iga repo näeb välja samasugune, on uude meeskonda määratud insener tundidega produktiivne ning portfelliülesed turbe- ja sõltuvusskannerid leiavad litsentsi, turbepoliitika ja ehitusmääratluse iga kord samast kohast. Eelarvestage mallide hooldus ja triivi tuvastamine selgelt, sest see ülalpidamine hoiab standardi mahus tähendusrikkana.

**Riigisektor.** Hanked, läbipaistvus ja pikaajaline vastutus kujundavad paigutust, seega nõudke tarnestandardites ühist struktuuri, mis seob iga tarnija. Nõudke `specification` kausta, mis seob koodi heakskiidetud nõuetega, juurkaustas litsentsi- ja turbepoliitika faili ning `deploy` kausta, mis hoiab taristu kui koodi määratlusi, nii et audiitorid leiavad vastavusartefaktid igas süsteemis ühtemoodi. Kuna eri tarnijate töövõtjad järgivad kõik üht kaarti, maksab hooldus pärast lepingu lõppu palju vähem ja avalikkus saab kaitstava kontrollitava raja nõudest töötava koodini.

## Näited

**Idufirma.** Kolme inimesega idufirma lepib esimese repo jaoks kokku lihtsa standardpaigutuse (src, test, docs, scripts, täidetud README, .editorconfig ja eiramisfailid) ning salvestab selle kerge mallina. Kui kuu hiljem püsti pannakse teine teenus, genereeritakse see mallist, nii et mõlemad repod tunduvad juba tuttavad ja uus töövõtja elab sisse pärastlõunaga. Hoidutakse sügavatest kaustahierarhiatest, mida veel ei vajata, ja puu hoitakse piisavalt lame, et ühe pilguga sirvida. Kulu oli üks pärastlõuna seadistamist ja see säästab lumehelveste laialivalgumisest, mis muidu muudaks iga tulevase repo väikeseks uurimisprojektiks.

**Suurettevõte.** Rahvusvaheline jaemüüja käitab sadu teenuseid mitmes keeles. Platvormimeeskond avaldab versioonitud hoidlastruktuuri standardi ja seda teostavad projektimallid. Iga uus teenus genereeritakse mallist, nii et see saabub standardsete `src`, `test`, `docs`, `deploy` ja `scripts` kaustade, täidetud README, `.editorconfig` faili, eiramisfailide ja töötava CI torustikuga. Kuna iga repo näeb välja samasugune, on uude meeskonda määratud insener tundidega produktiivne ning organisatsiooniülesed turbe- ja sõltuvusskannerid töötavad ühtlaselt, sest leiavad faile alati oodatud kohast.

**Riigisektor.** Pärandsüsteeme moderniseeriv riiklik asutus nõuab ühist hoidlapaigutust oma tarnestandardite osana kõigilt tarnijatelt. Iga hoidla peab sisaldama `specification` kausta, mis seob koodi heakskiidetud nõuetega, dokumenteeritud README-d, juurkaustas litsentsi- ja turbepoliitika faili ning `deploy` kausta taristu kui koodi määratlustega (peatükk 8.2). Kuna eri tarnijate töövõtjad järgivad sama struktuuri, saavad asutuse audiitorid vastavusartefaktid leida igas süsteemis ühtemoodi ning pikaajaline hooldus pärast lepingu lõppu maksab palju vähem, sest saabuvad hooldajad tunnevad kaarti juba.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Struktuuristandardi kasutuselevõtu kulu on valdavalt ühekordne: paigutuses kokkuleppimine, mallide ehitamine ja kokkuleppe dokumenteerimine. Korduv kulu on väike, koondunud mallide hooldamisse ja erandite juhtimisse. Standardi *puudumise* kulu on korduv ja liituv: iga võõra repo avav insener maksab navigeerimismaksu, iga sisseelamine kulgeb aeglasemalt ja automaatsed tööriistad tuleb repo kaupa seadistada, sest miski pole oodatud kohas. Suures organisatsioonis paljunevad need väikesed hõõrdumised tõsisteks inseneeriaaja kaotusteks.

Tulu ilmneb kiirema sisseelamise, odavama meeskondadevahelise liikuvuse, portfelliüleste tööriistade parema signaali ja reguleeritud keskkondades väiksema auditi- ja pikaajalise hoolduse kuluna, sest artefaktid on alati leitavad. *Omamise kogukulu* (TCO, süsteemi ehitamise, käitamise ja hooldamise täielik eluea kulu) langeb kõige rohkem pikaealistes süsteemides, kus ennustatavast struktuurist kasu saavad hooldajad pole tavaliselt selle loonud autorid. Juhtkonnale põhjendamiseks raamistage struktuur odava suure hoovaga standardina, mis parandab arendajate tootlikkust ja auditivalmidust, ning pange tänase ebajärjekindluse kulule arv, kasutades sisseelamise aja andmeid ja võõrastes hoidlates asjade otsimisele kulutatud vaeva.

## Antimustrid ja lõksud

- **Lumehelves-hoidla:** iga repo korraldatud erinevalt, nii et igaüht tuleb nullist uuesti õppida.
- **Puuduv või vananenud README:** välisuks puudub ja uustulnukad peavad pöördprojekteerima, kuidas projekti ehitada ja käitada.
- **Struktuur dokumendina, mitte mallina:** vikileht kirjeldab standardpaigutust, kuid miski seda ei genereeri ega jõusta, nii et tegelikkus triivib sellest eemale.
- **Malli triiv:** mallist genereeritud hoidlad lahknevad aja jooksul ja malli täiustused ei jõua kunagi nendeni.
- **Üleinseneeritud hierarhia:** sügavad pea tühjade kaustade pesad, mis lisavad tseremooniat navigeerimist aitamata.
- **Segatud mured:** lähtekood, testid, ehitusväljundid ja saladused segamini ilma selge eralduseta.
- **Sisse commit'itud ehitusväljundid ja kohalikud artefaktid:** genereeritud failid sisse pandud, sest eiramisreegleid ei seatud kunagi, reostades ajaloo ja erinevused.
- **Lameda struktuuri varjatud kihirikkumised:** füüsilisi piire pole, nii et sõltuvustsüklid ja sobimatu sidusus hiilivad märkamatult sisse.

## Küpsusmudel

- **Tase 1 (algatamine):** iga hoidla korraldavad autorid juhuslikult, reageerides hetkevajadusele; paigutused erinevad laialt; README-d puuduvad või pole usaldusväärsed; uustulnukale tuleb iga repo käsitsi läbi näidata.
- **Tase 2 (arendamine):** põhikokkulepped on mitteametlikult olemas ja paljud repod sarnanevad; mõnel meeskonnal on oma lähtepaigutus; kuid autoriteetset standardit ega ühist karkassi pole ning struktuur triivib märgatavalt meeskondade vahel.
- **Tase 3 (standardimine):** dokumenteeritud versioonitud struktuuristandard on jõustatud kogu organisatsioonis; uued hoidlad genereeritakse ühistest mallidest, mis kannavad standardpaigutust, README-d, konfiguratsioonifaile ja CI-d; kõrvalekalded lähevad läbi dokumenteeritud erandiprotsessi, mitte ei juhtu vaikselt.
- **Tase 4 (juhtimine):** standardile vastavust mõõdetakse ja juhitakse andmetega: automaatsed kontrollid teatavad, mis osa repodest vastab paigutusele, kui kaugele mallitud repod on triivinud, README täielikkuse ja sõltuvussuuna rikkumised, kõik lähtetasemete suhtes; sisseelamise ja navigeerimise ajad mõõdetakse; erandid logitakse ja vaadatakse üle ning malli muudatused kiidetakse heaks tõendite, mitte arvamuse põhjal.
- **Tase 5 (orkestreerimine):** struktuuri täiustatakse pidevalt ja see on kohanev: malli täiustused levivad automaatselt olemasolevatesse hoidlatesse, struktuuri juhtimine on lõimitud turbe, vastavuse ja platvormitööriistadega ning standard areneb teadlikult, kui keeled, arhitektuurid ja portfell nihkuvad, hoides ühtluse kõrgel, samal ajal kui organisatsioon ümber muutub.

## Arutelumõtted

- Millised ülataseme kaustad peaksid teie organisatsioonis olema tõeliselt universaalsed ja millised valikulised?
- Kuidas hoiate mallist genereeritud hoidlad ajaga sellest eemale triivimast?
- Kus on piir kasuliku kihilise hierarhia ja üleinseneeritud kaustatseremoonia vahel?
- Kuidas peaks teie struktuuristandard erinema, kui üldse, monorepo ja mitme hoidla lähenemise vahel?
- Mis on õige erandiprotsess projektile, mille tõelised vajadused ei mahu standardpaigutusse?
- Kui palju teie struktuurist saab automaatselt kontrollida ja mis toetub endiselt inimese ülevaatusele?
- Kes omab struktuuristandardit ja selle malle ning kuidas muudatusi ette pannakse ja juurutatakse?

## Põhijäreldused

- Korraldage iga hoidla nii, et iga insener saaks navigeerida mis tahes koodibaasis ootuste järgi, järgides vähima üllatuse printsiipi.
- Võtke kasutusele järjepidev ülataseme paigutus (lähtekood, testid, dokumendid, ehitus, juurutus, skriptid, näidised, spetsifikatsioon) ja tehke README-st sisenemispunkt.
- Pange redaktori ja tööriistade konfiguratsioon (näiteks `.editorconfig`) hoidlasse, et kokkulepped oleksid aktiivsed, mitte ainult kirjas.
- Jõustage struktuur karkassi ja mallidega, et uued hoidlad oleksid vaikimisi korrektsed.
- Mahus on väärtus ühtluses: juhtige standardit, hallake triivi ja lubage kõrvalekaldeid ainult dokumenteeritud erandiga.

## Viited ja lisalugemine

- Robert C. Martin, *Clean Architecture: A Craftsman's Guide to Software Structure and Design*
- Steve McConnell, *Code Complete: A Practical Handbook of Software Construction*
- Andrew Hunt ja David Thomas, *The Pragmatic Programmer*
- Titus Winters, Tom Manshreck ja Hyrum Wright (toim), *Software Engineering at Google*
- Scott Chacon ja Ben Straub, *Pro Git*
- EditorConfigi projekti dokumentatsioon (redaktori konfiguratsiooni viitestandardina)
