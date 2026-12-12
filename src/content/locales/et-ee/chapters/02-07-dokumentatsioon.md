# 2.7 Dokumentatsioon

## Ülevaade ja motivatsioon

[Dokumentatsioon](https://en.wikipedia.org/wiki/Software_documentation) on kirjalik teadmine, mis laseb inimestel tarkvara kasutada, käitada ja muuta, ilma et nad peaksid arusaama ainult koodist kokku panema. Sellel on palju žanre: kuidas alustada, kuidas ülesannet täita, kuidas süsteem on üles ehitatud, kuidas intsidendile reageerida, mida [API](https://en.wikipedia.org/wiki/API) vastu võtab ja tagastab. Igaüks teenib erinevat lugejat erineva vajadusega. Hea dokumentatsioon pole valikuline. See on vahe suure organisatsiooni peale skaleeruva teadmise ja vaid mõne inimese peas elava teadmise vahel.

Suurte meeskondade jaoks on dokumentatsioon parim kaitse võtmeisiku riski vastu (oht, mis tekib, kui kriitiline teadmine on vaid ühel või mõnel inimesel) ja kiireim viis uustulnukate sisseelamiseks. Kui sajad insenerid sõltuvad süsteemidest, mida nad ei ehitanud, ja inimesed liituvad, liiguvad ja lahkuvad kogu aeg, saab organisatsioon toimida ainult siis, kui teadmine on kirja pandud ja kergesti leitav. Dokumenteerimata süsteemid muutuvad habrasteks: neid saavad turvaliselt muuta vaid autorid ja kui autorid lahkuvad, kaotab organisatsioon võime oma tarkvara hooldada. See on üks levinumaid ja kallimaid rikkeid suures mahus.

Suurettevõtete ja riigiasutuste kontekstid tõstavad panuseid veelgi. Süsteemid elavad kaua, nii et dokumentatsioon peab teenima hooldajaid aastaid, isegi aastakümneid pärast algse meeskonna lahkumist. Regulatiivsed ja auditi režiimid nõuavad sageli konkreetseid dokumente kontrolli tõendina: arhitektuurikirjed, [käitusjuhendid](https://en.wikipedia.org/wiki/Runbook) (samm-sammulised käitus- ja intsidendile reageerimise protseduurid) ja otsuste logid. Tarnijate vahel üle antavad avaliku sektori süsteemid toetuvad teadmise kandmisel üle lepingupiiride täielikult dokumentatsioonile. Samas on dokumentatsioon kurikuulsalt aldis mädanema, nii et päris väljakutse on hoida see tarkvara muutudes täpsena.

## Põhiprintsiibid

- Kirjutage konkreetsele lugejale konkreetse vajadusega; eri dokumentatsiooni liigid teenivad eri eesmärke.
- Hoidke dokumentatsioon koodi lähedal ja käsitlege seda koodina (docs-as-code).
- Täpsus lööb täielikkust; väike hulk usaldusväärset dokumentatsiooni lööb suurt hulka vale.
- Genereerige, mida saab genereerida; ärge hooldage käsitsi seda, mida tööriist suudab tõeallikast toota.
- Võidelge dokumentatsiooni mädanemisega aktiivselt; vananenud dokumendid on halvemad kui puuduvad, sest need eksitavad.
- Tehke dokumentatsioon leitavaks; leidmatu teadmine on sisuliselt puuduv.
- Salvestage otsused ja nende põhjendus, mitte ainult praegune seis.

## Soovitused

### Võtke kasutusele docs-as-code

Hoidke dokumentatsiooni [versioonihalduses](https://en.wikipedia.org/wiki/Version_control) otse kirjeldatava koodi kõrval, kirjutage see lihttekstilise märgistusega ja vaadake üle sama tõmbetaotluse protsessi kaudu. See hoiab selle versioonituna, ülevaadatavana ja koodi lähedal, nii et mõlemat saab koos uuendada. Avaldage see automaatse torustiku kaudu, et uusim versioon oleks alati saadaval. Dokumentide käsitlemine koodina toob sama distsipliini, mis hoiab koodi usaldusväärsena: ülevaatus, ajalugu ja automatiseerimine.

### Struktureerige sisu Diátaxise raamistikuga

Korraldage dokumentatsioon neljaks eraldi liigiks, sest nende segamine ei teeni hästi ühtki lugejat: õpetused (õppimisele suunatud, uustulnukatele), juhendid (ülesandele suunatud, konkreetse eesmärgi jaoks), viide (teabele suunatud, täpne ja täielik) ja selgitus (mõistmisele suunatud, miks ja kontekst). Hoidke need eraldi ning kõike on lihtsam kirjutada, navigeerida ja hooldada, sest igal lehel on üks selge töö ja üks selge lugejaskond.

### Hooldage hädavajalikke käitusdokumente

Andke igale hoidlale selge [README](https://en.wikipedia.org/wiki/README) välisuksena: mis see on, kuidas seda ehitada ja käitada ning kuhu edasi minna. Kirjutage käitusülesannete ja intsidendile reageerimise jaoks käitusjuhendid, et igaüks valves saaks tegutseda, mitte ainult eksperdid. Hoidke arhitektuuri dokumentatsiooni, mis selgitab süsteemi struktuuri ja põhikomponente. Ning pakkuge sisseelamise dokumentatsiooni, mis teeb uue inseneri kiiresti tootlikuks. Need on dokumendid, mida igatsete kõige rohkem, kui neid pole.

### Genereerige API dokumendid ja muudatuste logid tõeallikast

Genereerige API viitedokumentatsioon masinloetavast lepingust või koodi annotatsioonidest, nii et see ei saa tegelikust liidesest triivida. Hoidke [muudatuste logi](https://en.wikipedia.org/wiki/Changelog), ideaaljuhul genereerituna struktureeritud commit'idest või väljalaskemärkmetest, et tarbijad näeksid, mis versioonide vahel muutus. Nende automatiseerimine võtab teilt ära kõige mädanemisaldis käsitsi hooldatava dokumentatsiooni ja hoiab selle usaldusväärsena.

### Salvestage arhitektuuriotsused

Jäädvustage olulised arhitektuuri ja kavandamise otsused kergete kuupäevastatud kirjetena, mis märgivad konteksti, otsuse ja selle tagajärjed. Need otsuste kirjed säilitavad põhjenduse, mis muidu kaoks, nii et tulevased hooldajad näevad, miks süsteem on selline, nagu on, selle asemel et seda kahtluse alla seada või vanu vigu korrata. Need tasuvad end eriti suurettevõtete ja riigiasutuste süsteemide pika eluea jooksul.

### Võidelge dokumentatsiooni mädanemisega teadlikult

Käsitlege vananenud dokumentatsiooni defektina. Uuendage dokumente samas muudatuses, mis muudab käitumist, ja tehke sellest ülevaatuse ootus. Määrake omand, nii et igal olulisel dokumendil on keegi, kes selle eest vastutab. Vaadake väärtusliku dokumentatsiooni täpsus aeg-ajalt üle, kärpige aegunut ja eemaldage või märgistage selgelt kõik, mida enam ei usalda. Kõige vähem mädaneb elav dokumentatsioon: süsteemist genereeritud või selle vastu testitud.

### Investeerige teadmushaldusse ja leitavusse

Tehke dokumentatsioon leitavaks hea otsingu, selge navigatsiooni ja teadaoleva kodu kaudu, et inimesed leiaksid vajaliku ilma kelleltki küsimata. Ärge laske sel killustuda liiga paljude ühendamata vikide ja tööriistade vahel. Ning jäädvustage [vaikiv teadmine](https://en.wikipedia.org/wiki/Tacit_knowledge), vestluslõimedes ja inimeste peades elav mitteametlik arusaam, püsivasse leitavasse vormi, enne kui see käest libiseb.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| Docs-as-code | Versioonitud, ülevaadatav, koodi lähedal; vähe mädanemist | Nõuab inseneri distsipliini; vähem sõbralik mittetehnilistele autoritele |
| Viki / teadmusbaas | Lihtne redigeerida; kõigile kättesaadav | Triivib koodist; killustub; mädaneb vaikselt |
| Genereeritud dokumendid (API, muudatuste logi) | Alati täpne; vähene hooldus | Piiratud sellega, mida allikas väljendab; vajab tööriistu |
| Käsitsi kirjutatud selgitus | Rikas kontekst ja põhjendus, mida masinad ei suuda toota | Töömahukas; aldis vananema |
| Diátaxise struktuur | Selge eesmärk lehe kohta; lihtsam navigeerida ja hooldada | Struktureerimisvaev ette; nõuab autori distsipliini |

Keskne kompromiss on vaev täpsuse ja püsivuse vastu. Odavaim kirjutada dokumentatsioon, kiire vikileht, on ka kõige aldim mädanema ja killustuma. Kõige püsivam dokumentatsioon, allikast genereeritud või koodina üle vaadatud, maksab ette rohkem distsipliini, kuid püsib usaldusväärne. Hea rusikareegel: genereerige, mida saate, hoidke ülejäänu koodi lähedal ja vaadake üle nagu koodi ning säästke töömahukas käsitsi kirjutatud selgitus põhjenduse jaoks, mida saavad anda ainult inimesed.

## Küsimused meeskonnaga arutamiseks

1. **Kas teie dokumendid on eraldatud lugeja vajaduse järgi või on õpetused, viide ja selgitus ühel lehel segamini?** See peatükk soovitab Diátaxise jaotust õpetusteks, juhenditeks, viiteks ja selgituseks ning loetleb liikide segamise antimustrina, mis ei teeni hästi ühtki lugejat. Suures mahus vajavad süsteemi õppiv uustulnuk ja täpset fakti jahtiv valveinsener eri lehti ning üks segatud leht aeglustab mõlemat. Tooge signaal: valige enim külastatud dokumendid ja kontrollige, kas igal on üks selge töö ja üks selge lugejaskond. Struktureerige halvimad rikkujad eraldi liikideks, nii et igat lehte on lihtsam kirjutada, navigeerida ja ajakohasena hoida. See struktuur on see, mis teeb dokumentatsiooni organisatsiooni kasvades hooldatavaks.

2. **Kas te jäädvustate olulised arhitektuuriotsused koos põhjendusega või ainult praeguse seisu?** Peatükk soovitab kergeid kuupäevastatud otsuste kirjeid, mis märgivad konteksti, otsuse ja tagajärjed, ning märgib, et need tasuvad end kõige rohkem suurettevõtete ja riigiasutuste süsteemide pikkade eluigade jooksul. Ilma nendeta ei näe hooldaja aastaid hiljem, miks süsteem on selline, nagu on, nii et ta seab kahtluse alla mõistlikud valikud või kordab vanu vigu. Tooge konkreetse signaalina hiljutine raske otsus, mille põhjendus elab nüüd ainult vestluslõimes või kellegi mälus. Võtke kasutusele lühike otsuste kirje vorming ja tehke selle kirjutamine iga olulise kavandimuudatuse osaks. Põhjendus on just see teadmine, mida saavad anda ainult inimesed ja mis kirja panemata kõige kiiremini mädaneb.

3. **Kas iga valveinsener saab intsidendile reageerida ainult teie käitusjuhendite põhjal, ilma süsteemi ehitajale helistamata?** See peatükk nimetab käitusjuhendeid hädavajalikuks käitusdokumendiks, et igaüks valves saaks tegutseda, mitte ainult eksperdid, ning kirjeldab riiklikku meeskonda, kes sai süsteemi pärida ainult sellepärast, et käitusjuhendid kandsid teadmise üle lepingupiiri. Võtmeisiku risk on rike, mille vastu see kaitseb: kui ainus ekspert on kättesaamatu või läinud, muudab dokumenteerimata taastamisprotseduur rutiinse intsidendi katkestuseks. Tooge tõendid: võtke hiljutine intsident ja kontrollige, kas käitusjuhend üksi oleks selle lahendanud. Kirjutage ja testige käitusjuhendid protseduuride jaoks, mida inimesed kardavad, ja käsitlege käitusjuhendit, mis ei suuda iseseisvalt püsida, defektina. See on vahe kella kahe öösel taastumise ja kella kahe öösel eskaleerimise vahel.

4. **Millised teie API viited ja muudatuste logid genereeritakse tõeallikast ja milliseid hooldatakse veel käsitsi ja need triivivad vaikselt?** See peatükk käsib genereerida viitedokumentatsiooni masinloetavast lepingust või koodi annotatsioonidest, et see ei saaks tegelikust liidesest lahkneda, ning loetleb genereeritava sisu käsitsi hooldamise antimustrina. Suure meeskonna jaoks on tegelikust liidesest mahajääv käsitsi kirjutatud API dokument halvem kui puudumine: iga tarbija, kes seda usaldab, kirjutab katkise integratsiooni ja rike ilmneb kaugel vananenud lehest, mis selle põhjustas. Tooge konkreetne signaal: võtke käputäis enim kasutatud liideseid ja võrrelge avaldatud viidet päris lepinguga, et näha, kui kaugele igaüks on triivinud. Kus leiate triivi, siduge viide ehitusega, nii et see genereeritakse igal muudatusel uuesti, ja pensionile saatke käsitsi peetud koopia. Suurettevõtetes ja riigiasutustes, kus liideseid tarbitakse üle meeskondade, tarnijate ja lepingupiiride, mida te ei näe, on autoriteetne genereeritud viide sageli ainus asi, mis hoiab integreerijaid väljamõeldise vastu ehitamast.

5. **Kes omab iga väärtuslikku dokumenti ja kuidas märkaksite täna, kui mõni on vananenud?** Peatükk käsitleb vananenud dokumentatsiooni defektina ja hoiatab, et omanikuta dokumendid mädanevad, sest nende uuendamine pole kellegi töö, samal ajal kui praegustena esitatud vananenud dokumendid hävitavad usalduse kogu dokumentatsiooni vastu. Suures mahus pole oht üksik vale leht, vaid enesekindluse aeglane erosioon: kui lugejad saavad aegunud juhistest kõrvetada, lakkavad nad usaldamast kogu korpust ja hakkavad jälle inimesi katkestama. Tooge kriitilisemate dokumentide omandikaart ja aus vastus, kuidas mädanemine tuvastatakse, olgu ülevaatuse rütmi, genereerimise, süsteemi vastu testimise või puhta õnne kaudu. Määrake igale olulisele dokumendile nimeline omanik ja eelistage elavat dokumentatsiooni, mis on genereeritud või testitud, nii et vananemine ilmneb mehaaniliselt, mitte piinlikkust tundva lugeja kaudu. Suurettevõtete ja riigiasutuste süsteemides, mis elavad oma algsetest meeskondadest kauem, on omanikuta dokumentatsioon kohustus, mille eest audiitor või pärija tarnija lõpuks teilt tasu küsib.

6. **Kui leitav on teie dokumentatsioon ja kui palju kriitilist teadmist elab endiselt ainult vestluslõimedes ja inimeste peades?** See peatükk ütleb, et leidmatu teadmine on sisuliselt puuduv, hoiatab dokumentide killustamise eest liiga paljude ühendamata vikide ja tööriistade vahel ning kutsub jäädvustama vaikiva teadmise püsivasse leitavasse vormi enne, kui see käest libiseb. Suures organisatsioonis avastatakse, küsitakse ja vastatakse sama fakti sageli sada korda uuesti, sest keegi ei leia, kuhu see juba kirjutati, ja iga lahkumine viib uksest välja asendamatu konteksti. Tooge tõendid: loendage, mitut eraldi dokumentatsiooni kodu hooldate, proovige leida kolm olulist fakti ainult otsinguga ja märkige, kus päris vastused osutusid elavat kellegi mälus või maetud sõnumis. Koondage teadaoleva kodu poole päris otsingu ja selge navigatsiooniga ning tehke vaikiva teadmise jäädvustamine rutiinseks töö osaks, mitte kangelaslikuks päästeoperatsiooniks. Avaliku sektori ja tugevalt allhankelistes kontekstides, kus süsteemid liiguvad tarnijate ja meeskondade vahel lepinguga, on leitav kirjalik teadmine ainus, mis üleandmise üle elab.

## Sektori vaade

**Idufirma.** Käputäie inseneride ja varuta rahaga dokumenteerige ainult see, mida kella kahene katkestus või uus töötaja tegelikult vajaks: päris README iga teenuse kohta, üks testitud käitusjuhend juurutamise ja taastamise protseduuri jaoks, mida kõik kardavad, ja mõned kuupäevastatud märkmed otsuste kohta, mille muidu unustaksite. Genereerige API dokumendid lepingust, et te neid kunagi käsitsi ei hooldaks. Hoiduge dokumentatsiooniplatvormi ehitamisest; versioonitud märgistusfailide kaust koodi kõrval on piisav, kuni tunnete päris valu.

**Väikeettevõte.** Kui pole tehnilist kirjutajat ja eelarve on kitsas, toetuge dokumentatsioonile, mida tööriistad juba genereerivad, ja kergele docs-as-code'ile, mitte mehitatud programmile. Raamistage valik ostmise ja ehitamisena: eelistage platvorme, mis toodavad ise ajakohast viidet ja otsitavat teadmusbaasi, käsitsi hooldatava viki asemel. Kulutage napp vaev kahele-kolmele dokumendile, mille puudumine peataks äri, ja laske valel või puuduval lehel olla päästik omandi parandamiseks.

**Suurettevõte.** Paljude meeskondade puhul on probleemiks järjepidevus ja leitavus: ühine docs-as-code torustik, ühine struktuur nagu Diátaxis, genereeritud API viited ja muudatuste logid ning kõikjal samamoodi rakendatavad otsuste kirjed, nii et teadmine ei killustu kümnetesse vikidesse. Määrake igale väärtuslikule dokumendile omand ja mõõtke täpsust, mitte ainult olemasolu. Käsitlege arhitektuurikirjeid, käitusjuhendeid ja otsuste logisid auditi tõendina ning standardige, kuidas need toodetakse, et kontrolliülevaatus leiaks dokumenteeritud kaitstava raja, mitte rabelemise.

**Riigisektor.** Hankereeglid ja avalik vastutus teevad dokumentatsioonist tarne, mitte viisakuse. Kirjutage arhitektuuri dokumentatsioon, käitusjuhendid ja otsuste kirjed lepingutesse nõutud artefaktidena, mille täpsus vaadatakse üle, et teadmine elaks tarnija vahetuse üle ja süsteemi saaks käitada igaüks, kes selle pärib. Nõudke, et iga volitatud käitaja suudaks intsidendile reageerida ainult käitusjuhendi põhjal, ja pidage otsuste logisid läbipaistva avaliku kirjena, miks valikud tehti. Õhuke dokumentatsioon pole siin eraviisiline ebamugavus; sellest saab maksumaksja rahastatud kallis pöördprojekteerimine.

## Näited

**Idufirma.** Viie inimesega idufirma kirjutab iga teenuse jaoks päris README ja lühikese käitusjuhendi ühele juurutamise ja taastamise protseduurile, mida kõik kardavad, nii et kella kahene katkestus ei sõltu ainsa süsteemi tundva asutaja äratamisest. API dokumendid genereeritakse lepingust, mitte ei kirjutata käsitsi, ja tehakse mõned kuupäevastatud märkmed, miks valiti oma andmebaas ja autentimise lähenemine. See jääb kergeks, kuid tähendab, et kuues ja seitsmes töötaja elavad sisse dokumentide põhjal, mitte kõiki katkestades.

**Suurettevõte.** Suur tarkvarafirma hoiab kogu dokumentatsiooni samades hoidlates koodiga, märgistuses kirjutatuna ja tõmbetaotlustes üle vaadatuna otse kirjeldatavate muudatuste kõrval. API viited genereeritakse teenuse lepingutest, nii et need ei triivi kunagi. Muudatuste logid genereeritakse struktureeritud commit'idest ja arhitektuuriotsuste kirjed säilitavad suurte valikute põhjenduse. Avaldatud dokumentatsioonisait ehitub automaatselt igal ühendamisel. Uued insenerid saavad kiiresti tootlikuks, sest sisseelamisjuhendid ja käitusjuhendid on ajakohased ja leitavad, ning valveinsenerid toetuvad käitusjuhenditele, mitte ei helista algsetele autoritele.

**Riigisektor.** Riiklik asutus pärib süsteemi lahkuvalt töövõtjalt, sõltudes teadmise kandmisel üle lepingupiiri täielikult dokumentatsioonist. Kuna eelmine tarnija hooldas arhitektuuri dokumentatsiooni, käitusjuhendeid ja otsuste kirjeid nõutud tarnetena, saab uus meeskond süsteemi käitada ja muuta ilma algsete autoriteta. Kus dokumentatsioon oli õhuke, seisab asutus silmitsi kalli pöördprojekteerimisega. See kogemus viib uue poliitikani: dokumentatsioon on lepinguline tarne, mille täpsus vaadatakse üle, mitte käsitleta järelmõttena, ning käitusjuhendid peavad laskma igal volitatud käitajal intsidentidele reageerida.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Dokumentatsioon tasub end lühema sisseelamisaja, väiksema võtmeisiku riski, kiirema intsidendile reageerimise ja väiksema muudatuste kuluna süsteemi eluea jooksul. Uued insenerid jõuavad tootlikkuseni päevade, mitte nädalatega, valvetöötajad lahendavad intsidendid käitusjuhendist, mitte eskaleerimisega, hooldajad muudavad süsteemi enesekindlalt aastaid pärast ehitamist: need on suured korduvad säästud, mis kuhjuvad suure organisatsiooni ja süsteemi pika eluea jooksul.

Mida dokumentatsioon maksab? Kirjutamise ja hooldamise vaeva. Mida maksab *mittedokumenteerimine*? Maksate pidevalt: aeglases sisseelamises, korduvates küsimustes, võtmeisiku pudelikaeltes, aeglasemas intsidendist taastumises ja äärmusel süsteemides, mida keegi ei saa turvaliselt muuta, mis sunnib kalleid ümberkirjutamisi või pöördprojekteerimist. Tarnija vahetuse ja auditi stsenaariumides võib puuduv dokumentatsioon kanda otseseid lepingulisi ja vastavuskulusid. Juhtkonnale põhjendamiseks pange numbrid sisseelamisajale, intsidendile reageerimise ajale ja sellele, kui palju kriitilist teadmist istub üksikutes peades. Seejärel raamistage docs-as-code ja genereerimine viisidena saada püsiv dokumentatsioon ilma vastava hoolduskoormata. Ning rõhutage, et ebatäpne dokumentatsioon on kohustus, nii et investeering peab hõlmama selle ajakohasena hoidmist.

## Antimustrid ja lõksud

- **Praegusena esitatud vananenud dokumentatsioon:** eksitab lugejaid ja hävitab usalduse kogu dokumentatsiooni vastu.
- **Üks-kord-kirjutatav viki:** lehed, mis luuakse ja mida kunagi ei uuendata, triivivad vaikselt reaalsusest.
- **Dokumentatsiooni killustamine:** teadmine on laiali paljude tööriistade ja vikide vahel, nii et midagi ei leita.
- **Dokumentatsiooni liikide segamine:** õpetused, viide ja selgitus ühel lehel segamini, mis ei teeni hästi ühtki lugejat.
- **Genereeritava sisu käsitsi hooldamine:** käsitsi kirjutatud API dokumendid, mis paratamatult lahknevad tegelikust liidesest.
- **Hõimuteadmine:** kriitiline arusaam hoitud ainult inimeste peades ja vestlusajaloos, kaob nende lahkumisel.
- **Dokumentatsioon järelmõttena:** kirjutatud lõpus, kui üldse, mitte muudatuse kõrval.
- **Omandi puudumine:** vastutava omanikuta dokumendid mädanevad, sest nende uuendamine pole kellegi töö.

## Küpsusmudel

- **Tase 1, algatamine.** Dokumentatsioon on hõre, laialipillatud ja vananenud ning teadmine elab inimeste peades. Olemasolev kirjutati üks kord ja pole seda enam puudutatud, nii et katkestus või lahkumine tähendab süsteemi pöördprojekteerimist.
- **Tase 2, arendamine.** Võtmedokumendid on olemas, näiteks README-d ja mõned käitusjuhendid, kuid neid hooldatakse ebajärjekindlalt ja on raske leida. Mõned meeskonnad dokumenteerivad hästi, teised vaevalt üldse ning puudub ühine ootus, mida hoidla peaks kandma või kus see peaks elama.
- **Tase 3, standardimine.** Docs-as-code on norm kogu organisatsioonis: ühine struktuur nagu Diátaxis, genereeritud API viited ja muudatuste logid, otsuste kirjed ning ülevaatuse ootus, et dokumendid muutuvad koos kirjeldatava koodiga. Igal väärtuslikul dokumendil on nimeline omanik ja on üks teadaolev kodu päris otsinguga.
- **Tase 4, juhtimine.** Dokumentatsiooni mõõdetakse, mitte ei piirduta olemasoluga. Jälgite hädavajalike dokumentide katvust, dokumentide muudatuste määra koodi muudatuste määra suhtes, sisseelamise aega, intsidentide lahendamist ainult käitusjuhenditest ja värskust määratletud vananemise läve suhtes ning vaatate need mõõdikud lähtetaseme vastu üle. Mädanemine tabatakse mehaaniliselt genereerimise, süsteemi vastu testide ning linkide ja täpsuse kontrollide kaudu ning vananenud lehed märgistatakse või kärbitakse tõendite, mitte juhuse põhjal.
- **Tase 5, orkestreerimine.** Dokumentatsiooni täiustatakse pidevalt ja see on lõimitud kogu organisatsioonis: elav, suuresti genereeritud või süsteemi vastu testitud, omatud, leitav ja kohanev. Mõõdikud toidavad tagasi sinna, kuhu investeerite, vaikiv teadmine jäädvustatakse rutiinse töö osana ning korpust tasakaalustatakse ja kärbitakse aktiivselt süsteemide, meeskondade ja lugejate muutudes.

## Arutelumõtted

- Milline dokumentatsioon, kui see homme kaoks, teeks teie organisatsioonile kõige rohkem haiget ja kas see praegu on olemas ja püsib ajakohane?
- Kuidas teha dokumentatsiooni uuendamine koodi muutmise loomulikuks osaks, mitte eraldi kohustuseks?
- Kus saab käsitsi kirjutatud dokumentatsiooni asendada tõeallikaga seotud genereeritud dokumentatsiooniga?
- Kuidas mõõdate, kas teie dokumentatsioon on täpne ja kasutatud, mitte lihtsalt olemas?
- Kuidas peaksid tehisaru assistendid muutma seda, kuidas dokumentatsiooni kirjutate, hooldate ja otsite, ning kus võivad need tuua sisse usutava, kuid vale sisu?
- Kuidas jäädvustada vaikiv teadmine enne, kui seda hoidvad inimesed lahkuvad?

## Põhijäreldused

- Käsitlege dokumentatsiooni koodina: versioonitud, üle vaadatud, allika lähedal ja automaatselt avaldatud.
- Struktureerige sisu lugeja vajaduse järgi õpetuste, juhendite, viite ja selgituse abil.
- Hooldage väärtuslikke põhidokumente: README-d, käitusjuhendid, arhitektuuri dokumendid, sisseelamine ja otsuste kirjed.
- Genereerige API dokumendid ja muudatuste logid, et need ei saaks tõeallikast triivida.
- Võidelge mädanemisega omandi, ülevaatuse ootuste ja kärpimisega; ebatäpne dokumentatsioon on halvem kui puudumine.

## Viited ja lisalugemine

- Daniele Procida, dokumentatsiooniraamistik *Diátaxis*
- Andrew Etter, *Modern Technical Writing*
- Anne Gentle, *Docs Like Code*
- Google, *Developer Documentation Style Guide* ja Season of Docsi juhised (viitenäidetena)
- Michael Nygard, *Documenting Architecture Decisions* (arhitektuuriotsuste kirjed)
- Andrew Hunt ja David Thomas, *The Pragmatic Programmer* (teadmisest ja dokumentatsioonist)
- *Keep a Changelog* (viitetavana)
