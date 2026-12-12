# 2.12 Tarkvaramudelid ja -meetodid

## Ülevaade ja motivatsioon

Tarkvaramudel on süsteemi teadlik lihtsustus, mis on ehitatud konkreetsele küsimusele vastamiseks. Meetod on distsiplineeritud viis tarkvara tootmiseks, sealhulgas teel kasutatavad mudelid. Koos moodustavad need Software Engineering Body of Knowledge'i (SWEBOK) teadmusvaldkonna, sest need on mõttetööriistad, millega süsteemi üle enne, ajal ja pärast ehitamist mõtiskletakse. UML ([Unified Modelling Language](https://en.wikipedia.org/wiki/Unified_Modeling_Language)) klassidiagramm, [olemi-seose diagramm](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model) (ERD), [olekumasin](https://en.wikipedia.org/wiki/Finite-state_machine), [formaalne spetsifikatsioon](https://en.wikipedia.org/wiki/Formal_specification) ja äravisatav prototüüp on kõik mudelid. [Koskmudel](https://en.wikipedia.org/wiki/Waterfall_model), [prototüüpimine](https://en.wikipedia.org/wiki/Software_prototyping), formaalne arendus ja [agiilne](https://en.wikipedia.org/wiki/Agile_software_development) on kõik meetodid.

Miks üldse mudelitega vaeva näha? Sest inimese töömälu on väike ja tarkvarasüsteemid on suured. Keegi ei suuda saja tuhande realist süsteemi peas hoida, seega joonistame pilte ja kirjutame abstraktsioone, mis näitavad korraga üht tahku: andmeid, juhtimisvoogu, olekuid, vastasmõjusid. Mudel ei ole kunagi mõeldud koodile truu olema; see on mõeldud otsuse jaoks sobivaks. Hea mudel näitab täpselt seda, mida millegi otsustamiseks vaja on, ja peidab kõik muu.

Suurtes meeskondades on päris panused koordineerimine ja suhtlus. Kui sajad insenerid, arhitektid, analüütikud ja audiitorid töötavad ühe süsteemi kallal, on ühised mudelid ühine pinnas, kus nad kavandit, nõudeid ja riske läbi räägivad. Seega mõelge modelleerimisest kui tööriistast, millel on teha töö. See tasub end ära, kui mudel on odavam kui viga, mida see ennetab. See muutub raiskamiseks, kui joonistate seda iseenda pärast, hoiate kaua pärast vananemist või täiustate üle otsuse, mida see pidi teenima. Modelleerimine on tihedalt seotud tarkvaranõuete (peatükk 2.8), kavandamise põhimõtete (peatükk 2.2), arhitektuuri ja selle märgisüsteemide nagu C4 ja arc42 (peatükk 3.1) ning agiilsete tööviisidega (peatükk 10.7).

## Põhiprintsiibid

- Igal mudelil on eesmärk; kui te ei suuda nimetada otsust, mida mudel teavitab, ärge seda joonistage.
- Abstraheerimine on modelleerimise tuumtegevus: lisage, mis eesmärgi jaoks loeb, jätke muu välja.
- Järjepidevus loeb mudelite sees ja vahel; vastuolulised mudelid on halvemad kui puuduvad.
- Mudelid on esmalt suhtlusartefaktid; nende lugejaskond määrab märgisüsteemi ja detailsuse.
- Eelistage kergeimat mudelit, mis küsimusele vastab; täiustamisel on kandmiskulu.
- Mudel on täpselt nii hea kui selle analüüs; kontrollimata mudel on testimata eeldus.
- Valige meetod vastavalt probleemi ebakindlusele, riskile ja rikke tagajärgedele.

## Soovitused

### Modelleerige abstraktsiooni, eesmärgi ja järjepidevusega

Alustage iga mudelit eesmärgi ja lugejaskonna nimetamisest. Seejärel abstraheerige halastamatult selle eesmärgi suunas: võidujooksu lahendamiseks mõeldud järgnevusdiagramm peaks näitama ajastust ja sõnumeid, mitte iga välja. Hoidke mudelid omavahel järjepidevad, nii et ERD olemid, klassidiagrammi klassid ja nõuete nimisõnad ühtivad, ja järjepidevad reaalsusega, mis tähendab, et uuendate või kustutate mudeli, kui süsteem edasi liigub. Vananenud mudel, mida inimesed usaldavad, on oht. Vananenud mudel, mida kõik eiravad, on raiskamine, mis ikka maksab tähelepanu.

### Valige küsimusele vastav struktuuri- või käitumismudel

Kasutage struktuurimudeleid näitamaks, millest süsteem koosneb ja kuidas osad suhestuvad: klassidiagrammid, komponendidiagrammid ja olemi-seose diagrammid andmestruktuuri jaoks. Kasutage käitumismudeleid näitamaks, mida süsteem ajas teeb: olekumasinad sisuka elutsükliga objektidele, järgnevusdiagrammid komponentideülestele vastasmõjudele ning tegevusdiagrammid töövoogudele ja äriprotsessidele. Valige üks märgisüsteem, mis toob ees oleva otsuse nähtavale. Enamik süsteeme vajab vaid käputäit diagrammitüüpe, valikuliselt joonistatuna, mitte kogu UML kataloogi kõigele rakendatuna.

### Analüüsige mudeleid, mitte ainult ärge joonistage neid

Mudel teenib oma koha välja analüüsi, mitte ainult joonistamise kaudu. Kontrollige olekumasinat kättesaamatute olekute, puuduvate üleminekute ja tupiku suhtes. Kontrollige ERD-d normaliseerimisprobleemide ja orvuks jäänud seoste suhtes. Käige järgnevusdiagramm nõuete vastu läbi, et leida puuduvad veateed. Vaadake mudelid üle valdkonnaekspertidega, kes märkavad, mis on valesti. Ning kui rikke kulu on suur, haarake tööriistatoega analüüsi (mudelikontrollijad, järjepidevuse kontrollijad, simulatsioon) järele, mitte silma järele hindamist.

### Rakendage vaikimisi heuristilisi meetodeid

Suurem osa tarkvarast ehitatakse heuristiliste meetoditega: kogemusel põhinevad iteratiivsed lähenemised, mis kasutavad mudeleid mitteametlikult ja hindavad tulemusi ootuste, mitte tõestuste järgi. Enamiku äri- ja riiklike süsteemide jaoks on see täpselt õige: nõuded arenevad ja defekt on tavaliselt parandatav. Heuristilised meetodid sobivad loomulikult agiilsega (peatükk 10.7): modelleerige just niipalju, et meeskond joonduks, siis ehitage ja õppige.

### Reserveerige formaalsed meetodid suurte tagajärgedega tuumadele

[Formaalsed meetodid](https://en.wikipedia.org/wiki/Formal_methods) väljendavad spetsifikatsioone matemaatikas ning kasutavad verifitseerimist, olgu tõestuse või ammendava [mudelikontrolliga](https://en.wikipedia.org/wiki/Model_checking), omaduste kindlakstegemiseks. Need maksavad päris oskust ja aega ning tasuvad end just seal, kus rike on katastroofiline või pöördumatu: ohutuskriitiline juhtimine, krüptograafilised protokollid, finantsarvelduse tuumad jms. Rakendage neid väikesele kriitilisele tuumale, mitte kogu süsteemile. Märkige, et formaalne spetsifikatsioon üksi, isegi ilma täieliku tõestuseta, lisab sageli väärtust lihtsalt sellega, et sunnib täpsust.

### Kasutage prototüüpimist ebakindluse kõrvaldamiseks

Kui nõuded või teostatavus on ebaselged, ehitage õppimiseks prototüüp ja otsustage seejärel teadlikult, kas seda arendada või kõrvale visata. Äravisatavad prototüübid uurivad küsimust odavalt ja kustutatakse seejärel. Evolutsioonilised prototüübid muutuvad tooteks ja peavad olema ehitatud tootmisstandardite järgi. Klassikaline rike on lasta äravisataval prototüübil kogemata tootmisse libiseda. Seega nimetage prototüübi tüüp enne selle ehitamist.

### Sobitage meetod riski, mitte moega

Valige meetodid probleemi ebakindluse ja rikke tagajärgede järgi. Suur ebakindlus soosib prototüüpimist ja agiilset iteratsiooni. Suured tagajärjed soosivad formaalset analüüsi ja ranget verifitseerimist. Mõlemat vajav süsteem vajab kriitilist formaalset tuuma muidu agiilses ümbrises. Mida iganes teete, ärge võtke meetodit kasutusele lihtsalt selle prestiiži pärast või sellepärast, et tarnija seda müüb.

## Kompromissid: plussid ja miinused

| Mudel või meetod | Hästi rakendatuna | Rikkerežiim |
|---|---|---|
| Struktuurimudelid (UML, ERD) | Ühine pilt osadest ja andmetest | Diagrammide laialivalgumine; triiv koodist |
| Käitumismudelid (olek, järgnevus, tegevus) | Toovad esile ajastuse, olekud ja äärejuhtumid | Üledetailsed diagrammid, mida keegi ei loe |
| Heuristilised meetodid | Kiired, paindlikud, sobivad enamikule süsteemidest | Distsiplineerimata; peidetud eeldused |
| Formaalsed meetodid | Tõestatavad omadused kriitilistele tuumadele | Suur kulu; kogu süsteemile valesti rakendatud |
| Prototüüpimine | Odav õppimine; kõrvaldab riski varakult | Äravisatav kood edutatakse tootmisse |
| Agiilsed meetodid | Kohaneb muutuvate nõuetega | Jätab raskete probleemide jaoks vajaliku modelleerimise vahele |

Korduv pinge on ranguse ja kiiruse vahel. Liiga vähe modelleerimist tarnib peidetud eeldused tootmisse. Liiga palju modelleerimist põletab pingutust diagrammidele, mis ei teavita kunagi otsust ja mädanevad hetkel, mil kood muutub. Fikseeritud doosi, mis selle lahendaks, pole; on ainult proportsionaalsuse reegel: investeerige mudelisse või meetodisse võrdeliselt ebakindlusega, mille see lahendab, ja valesti otsustamise kuluga. Maksete mootor ja turunduse mikrosait väärivad erinevat kohtlemist.

## Küsimused meeskonnaga arutamiseks

1. **Kas me analüüsime oma mudeleid või lihtsalt joonistame need ja liigume edasi?** Mudel teenib oma koha välja analüüsi, mitte olemasolu kaudu: olekumasin, mida te kunagi ei kontrolli kättesaamatute olekute või puuduvate üleminekute suhtes, on diagrammiks riietatud testimata eeldus. Suures meeskonnas peituvad seal päris defektid, sest usutava välimusega pilti usaldatakse just siis, kui keegi pole seda nõuete vastu läbi käinud puuduva veatee või orvuks jäänud seose leidmiseks. Tooge koosolekule oluliseim käitumismudel ja proovige seda murda: milline üleminek on määratlemata, millisel olekul pole väljapääsu, millisel järgnevusel pole ajalõppu? Kui rikke kulu on suur, peaks vastus lükkama teid tööriistatoega analüüsi (mudelikontrollijad, järjepidevuse kontrollijad, simulatsioon), mitte silma järele hindamise poole, sest kriitilise tuuma modelleerimise kogu põhjus on leida viga tahvlil, mitte tootmises.

2. **Kui kaks meie mudelit on vastuolus, kumb võidab ja kes vastuolu märkab?** Järjepidevus loeb mudelite sees ja vahel ning vastuolulised mudelid on halvemad kui puuduvad, sest inimesed tegutsevad mõlema järgi. Suures süsteemis triivivad andmemudeli olemid, kavandi klassid ja nõuete nimisõnad vaikselt lahku, kui eri meeskonnad uuendavad eri artefakte, ning esimene märk on sageli tootmisviga, kus kaks komponenti olid asja olemuses eri meelt. Tooge näide: võtke tuumikmõiste ja kontrollige, kas ERD, kood ja nõuded tegelikult ühtivad selle kuju ja elutsükli osas. Kui ei, otsustage, milline artefakt on autoriteetne ja kes vastutab teiste sammus hoidmise eest, ning olge valmis mudelit kustutama, selle asemel et lasta vananenul meeskonnale edasi valetada.

3. **Milline meie süsteemi tuum, kui see on vale, kaotab päris raha või kahjustab kedagi ja kas see saab väärilist rangust?** Selle peatüki keskne käik on sobitada meetod riskiga: heuristilised ja agiilsed meetodid parandatavale enamusele, formaalne spetsifikatsioon ja verifitseerimine väikesele suurte tagajärgedega tuumale ning odav prototüüpimine tõeliselt ebakindlale. Rikkerežiimid on sümmeetrilised ja mõlemad kallid: formaalsete meetodite rakendamine turunduse mikrosaidile põletab raha ning arveldusmootori või õigustatuse reeglistiku käsitlemine tavalise agiilse tööna kutsub katastroofilise pöördumatu defekti. Tooge süsteemi kaart ja märkige, kus viga on katastroofiline ja kus parandatav ning kus nõuded on kindlad ja kus teadmata. Vastus peaks koondama modelleerimisinvesteeringu sinna, kus on raha ja mitmetähenduslikkus, ja hoidma seda selgelt mujalt tagasi, nii et kriitiline formaalne tuum saab istuda muidu agiilses ümbrises, ilma et kumbki meetod teise territooriumile lekiks.

4. **Kui palju me enne koodi kirjutamist modelleerime ja kas see doos muutub vastavalt ees olevale ebakindlusele?** Suur eelkavandamine ja kavandamise täielik puudumine on mõlemad rikkerežiimid ning õige doos asub nende vahel, seda juhib see, kui palju ebakindlust mudel tegelikult kõrvaldab. Suures meeskonnas töötab surve mõlemas suunas: juhtimisprotsess võib nõuda täielikku diagrammide komplekti enne mis tahes koodi, lukustades otsused, mis on tehtud kõige väiksema teabega, samas kui tarne surve võib sundida meeskonda jätma vahele ainsa olekumasina, mis oleks tabanud kalli äärejuhtumi. Tooge viimased kaks projekti ja sorteerige toodetud mudelid nendeks, mis teavitasid päris otsust, ja nendeks, mis joonistati ainult sellepärast, et mall neid küsis. Suurettevõtete ja riiklikes programmides, kus faasivärav või heakskiitnõukogu nõuab sageli dokumente ette, tulge valmis argumenteerima riski jälgiva modelleerimise, mitte fikseeritud tarnenimekirja poolt, nii et maksete tuum saab oma ranguse ja sisemine aruandlustööriist ei upu diagrammidesse, mida keegi ei loe.

5. **Kas oleme kokku leppinud ühise märgisüsteemi ja mudelite ühe kodu või leiutab iga meeskond oma?** Mudelid on esmalt suhtlusartefaktid ning nende väärtus variseb, kui ühe meeskonna tööriistaga joonistatud olekumasinat ei saa selle pärinud meeskond lugeda, leida ega usaldada. Sadade inseneride puhul on vastukaalud päris: nõutav märgisüsteem ja hoidla ostavad järjepidevuse ja leitavuse, kuid sunnivad peale õppimiskulu ja võivad lükata inimesi raskekaaluliste tööriistade poole, kui tahvlist tehtud foto teeniks. Tooge näiteid, kus mudel tegelikult elas (viki, diagrammitööriist, slaidikomplekt, kellegi sülearvuti) ja küsige, kes suudaks selle kuus kuud hiljem leida ja mõista. Suurettevõtete ja reguleeritud keskkonnas teritab seda audit: audiitor, kes ei leia praegust andmemudelit või ei suuda jälitada otsust dokumenteeritud olekumasinani, peab süsteemi dokumenteerimata, seega leppige kokku väike ühine märgisüsteem ja püsiv asukoht ning aktsepteerige kerget jäädvustamist tseremoonia asemel seal, kus tagajärjed on väikesed.

6. **Kas enne prototüübi ehitamist otsustame teadlikult, kas see on äravisatav või evolutsiooniline, ja kas hoiame end selle valiku juures?** Klassikaline kallis rike on äravisatav prototüüp, mis vaikselt tootmisse libiseb, sest see demonstreeris hästi ja keegi ei nimetanud tüüpi ette. Pinge on päris: äravisatavad prototüübid ostavad odavaima õppimise ja tuleks kustutada, evolutsioonilised aga muutuvad tooteks ja peavad olema esimesest reast ehitatud tootmisstandardite järgi ning nende segiajamine kas raiskab ümbertegemist või tarnib habrast koodi rolli, mille jaoks seda kunagi ei ehitatud. Tooge hiljutine prototüüp ja küsige, mis otsustati enne selle ehitamist, kellel oli volitus seda edutada või ära visata ja kas see otsus elas tarne surve üle. Riiklikus ja muus vastutavas keskkonnas, kus kodanikule suunatud süsteem kannab läbipaistvus- ja töökindluskohustusi, käsitlege juhuslikku edutamist kontrolli rikkena: fikseerige prototüübi saatus ette ning tehke eduka äravisatava prototüübi kõrvaleheitmisest tähistatav tulemus, mitte välditav raiskamine.

## Sektori vaade

**Idufirma.** Modelleerige tahvlil, pildistage see ja liikuge edasi. Napim ressurss on inseneride tähelepanu, seega haarake mudeli järele ainult siis, kui see on odavam kui viga, mida see ennetab: tellimuse olekumasin enne arvelduse äärejuhtumite kodeerimist, mitte kogu UML kataloog tootele, mis võib järgmisel kuul suunda muuta. Püsige heuristilised ja agiilsed, hoidke formaalsed meetodid täielikult laualt maas ning käsitlege iga prototüüpi äravisatavana, kui te teadlikult teisiti ei otsusta.

**Väikeettevõte.** Tõenäoliselt pole teil kedagi, kelle töö oleks formaalne modelleerimine, seega toetuge ostetud tööriistadesse ja raamistikesse juba sisse ehitatud mudelitele, mitte ärge püstitage oma modelleerimistava. Raamistage vähesed joonistatavad mudelid konkreetsete otsuste ümber: lihtne andmemudeli visand, et kokku leppida, milliseid kliendiandmeid hoiate, olekudiagramm ühele töövoole, mille katkiminek kaotab teile kliendi. Eelistage tõestatud andmemudeliga ostetud toodet oma ehitamisele ja dokumenteerimisele ning hoidke joonistatu piisavalt kerge, et üks inimene saaks seda hooldada.

**Suurettevõte.** Tuumprobleem on koordineerimine paljude meeskondade vahel, seega saavad ühised mudelid ühiseks pinnaks: kokkulepitud andmemudel, järjepidev märgisüsteem ja kodu, kus ERD-d, C4 diagrammid ja olekumasinad on leitavad ja usaldatud. Standardige väike märgisüsteem ja jõustage järjepidevust, et nõuete, kavandi ja andmebaasi olemid meeskondade vahel lahku ei triiviks. Reserveerige formaalne spetsifikatsioon ja mudelikontroll suurte tagajärgedega tuumadele (arveldus, kooskõlastamine, ligipääsu kontroll), rahastage selle nõutud spetsialisti oskust ja hoidke auditirada igast dokumenteeritud mudelist otsuseni, mida see õigustas.

**Riigisektor.** Seadusega kehtestatud reeglid peavad olema jälitatavad õigusaktini, mis on koht, kus formaalne spetsifikatsioon teenib oma kulu: spetsifitseerige õigustatuse või hindamise loogika täpselt, verifitseerige võtmeomadused ja laske audiitoritel jälitada iga tulemus selle loonud reegli juurde. Hanked lisavad oma kaalu, sest dokumendid ja mudelid on sageli lepingulised tarned, seega leppige kokku, millised mudelid tõeliselt kannavad otsust, mitte ei ole toodetud ainult kontrollnimekirja rahuldamiseks. Avaldage lihtkeelsed kirjeldused sellest, kuidas oluliste tagajärgedega süsteemid töötavad, ja kasutage äravisatavat prototüüpimist, et testida kodanikule suunatud andmete vastuvõttu päris kasutajatega enne tootmisehitusele pühendumist.

## Näited

**Idufirma.** Väike idufirma, mis ehitab tellimusarvelduse toodet, visandab enne koodi kirjutamist tahvlile tellimuse elutsükli (prooviperiood, aktiivne, tähtaja ületanud, tühistatud, taasaktiveeritud) olekumasinana. Diagrammi läbi käies märgatakse, et pole kunagi määratletud, mis juhtub, kui tähtaja ületanud konto makse lõpuks laekub, mis on äärejuhtum, mis oleks jätnud päris kliendid limbosse. See viieminutiline mudel säästab tootmispeavalu ja nad pildistavad selle, selle asemel et hooldada raskekaalulist diagrammitööriista. Kõikjal mujal püsitakse agiilsena ja modelleeritakse just niipalju, kui on vaja joondumiseks, sest selles mahus on defekt parandatav ja formaalsed meetodid oleksid puhas kulu.

**Suurettevõte.** Ülemaailmne pank ehitab uue makseplatvormi. Meeskond kasutab olemi-seose diagrammi ühise andmemudeli kokkuleppimiseks kontode, pearaamatu ja sõnumivahetuse meeskondade vahel ning C4 diagramme (peatükk 3.1), et näidata, kuidas teenused kokku sobivad. Tehingu elutsükkel (ootel, kinnitatud, arveldatud, tühistatud, vaidlustatud) modelleeritakse selge olekumasinana ja analüüs näitab, et puudub osalise tühistamise üleminek. Lünk parandatakse tahvlil, mitte tootmises. Järgnevusdiagrammid käivad arveldusvoo nõuete (peatükk 2.8) vastu läbi, et tuua esile puuduvad ajalõpu ja korduskatse teed. Igapäevane tarne on agiilne, kuid tuumne kooskõlastamise algoritm, kus viga tähendab päris raha kaotust, saab formaalse spetsifikatsiooni ja mudelikontrolli enne teostust. Modelleerimine koondub sinna, kus on raha ja mitmetähenduslikkus, ning on mujal kerge.

**Riigisektor.** Riiklik maksuamet moderniseerib toetuste hindamist. Kuna õigustatuse reeglid on seadusega kehtestatud ja auditeeritud, kirjutab meeskond reeglite formaalse spetsifikatsiooni puhaste teisendustena ja verifitseerib võtmeomadused, näiteks et ükski taotleja pole korraga õigustatud ja õigustamata ning iga juhtum jõuab otsuseni, nii et audiitorid saavad tulemused õigusaktideni tagasi jälitada. Formaalse tuuma kõrval ehitab meeskond kodanikule suunatud vastuvõtuvormi äravisatava prototüübi päris kasutajatega testimiseks. Selgub, et mitmeetapiline viisard vähendab vigu, seejärel visatakse prototüüp ära ja vastuvõtt ehitatakse tootmisstandarditele uuesti. Tegevusdiagrammid dokumenteerivad menetleja otsast lõpuni protsessi koolituseks ja auditiks. Suurte tagajärgedega reeglid saavad formaalse ranguse; ebakindel kasutajakogemus saab odava prototüüpimise; kumbagi meetodit ei rakendata teise kohal.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Modelleerimise tasuvus tuleb defektide varasemast leidmisest, kus nende parandamine on palju odavam. Tahvlil leitud vastuolu maksab minuteid. Sama vastuolu tootmises võib maksta katkestuse, ümbertegemise programmi või reguleeritud valdkondades õigusliku vastutuse. Mudelid alandavad ka omamise kogukulu, teenides püsiva suhtlusvahendina. Autoritest kauem elavat süsteemi, mis on ettevõtetes ja riigiasutustes tavaline juhtum, on palju odavam hooldada, kui selle andmemudel, olekumasinad ja võtmevood on täpselt dokumenteeritud.

Kulud on päris ja neid tuleb kaaluda. Mudelite ehitamine võtab aega, hea ehitamine oskust ja ajakohasena hoidmine pidevat vaeva; formaalsed meetodid lisavad spetsialisti tööd. Tasuvuspunkti määravad ebakindlus ja tagajärjed. Kus mõlemad on väikesed, hävitab raske modelleerimine väärtust ja agiilsed heuristikad võidavad. Kus kumbki on suur, tasub sihitud modelleerimine ja kriitilise tuuma puhul formaalne verifitseerimine end mitmekordselt ära, ennetades kallist rikete klassi. Juhtkonnale põhjendamiseks siduge modelleerimisinvesteering konkreetsete kõrvaldatud riskidega ja pikaealiste süsteemide hooldatavusega. Ning jälgige, kas mudeleid tegelikult kasutatakse, sest kasutamata mudel on puhas kulu.

## Antimustrid ja lõksud

- **Modelleerimine iseenda pärast:** diagrammide tootmine, sest protsess nõuab, mitte sellepärast, et need teavitaksid otsust.
- **Vananenud mudelite usaldamine tõena:** diagrammid, mis enam koodile ei vasta, kuid millele ikka toetutakse.
- **Suur eelkavandamine:** ammendavad mudelid enne mis tahes koodi, mis lukustavad kõige väiksema teabega tehtud otsused.
- **Diagrammide laialivalgumine:** iga UML tüüpi rakendatakse ühtlaselt, uputades vähesed kasulikud vaated mürasse.
- **Formaalsed meetodid kõikjal:** kalli verifitseerimise rakendamine koodile, kus rikke tagajärg seda ei õigusta.
- **Prototüübi juhuslik edutamine:** äravisatav prototüüp tarnitakse vaikselt tootena.
- **Märgisüsteem sisu üle:** vaidlemine UML korrektsuse üle, selle asemel et küsida, kas mudel vastab küsimusele.

## Küpsusmudel

- **Tase 1 (algatamine):** modelleerimine on juhuslik või puudub ja puhtalt reaktiivne; meetodit ei nimetata; kui mudeleid üldse joonistatakse, on need ebajärjekindlad, analüüsimata ja hüljatakse kohe koosoleku lõppedes.
- **Tase 2 (arendamine):** mõned meeskonnad joonistavad levinud diagramme ja järgivad nimetatud meetodit, kuid praktika on organisatsioonis ebaühtlane: mudeleid toodetakse sageli tseremoniaalselt, need triivivad koodist ja neid analüüsitakse defektide suhtes harva.
- **Tase 3 (standardimine):** ühine märgisüsteem, dokumenteeritud meetodi valiku juhend ja järjepidevuse reeglid on määratletud ja jõustatud kogu organisatsioonis; mudelid valitakse eesmärgi järgi, hoitakse süsteemiga sammus, vaadatakse defektide suhtes üle ja meetod sobitatakse iga probleemi riskiga.
- **Tase 4 (juhtimine):** modelleerimist mõõdetakse ja juhitakse lähtetaseme suhtes; meeskonnad jälgivad, mitu defekti analüüs enne teostust tabab, kui kaugele mudelid koodist triivivad, kas iga mudelit tegelikult päris otsuse jaoks kasutati, ning säästetud ümbertegemist ja tsükliaega määratletud lähtetaseme suhtes; meetodi valik kalibreeritakse mõõdetud ebakindluse ja tagajärgede järgi ning kriitilised tuumad verifitseeritakse formaalselt kokkulepitud katvuse sihtide suhtes.
- **Tase 5 (orkestreerimine):** modelleerimist ja meetodi valikut täiustatakse pidevalt ja need on lõimitud tarne ja riskiplaneerimisega kogu organisatsioonis; investeering kohaneb ebakindluse ja tagajärgede nihkudes, mudeleid hoitakse rutiinselt ajakohasena, lõpetatakse või süvendatakse tõendite põhjal ning formaalsed, heuristilised ja prototüüpimismeetodid kombineeritakse nii, et igaüks on täpselt seal, kus see end ära tasub.

## Arutelumõtted

- Millised mudelid teavitasid viimases projektis päris otsust ja millised joonistati ainult sellepärast, et protsess nõudis?
- Kus teie süsteemides tasuks formaalne spetsifikatsioon end ära ja kus oleks see raiskamine?
- Kuidas otsustate, kas prototüüp on äravisatav või evolutsiooniline, ja kas jõustate seda otsust?
- Kuidas hoiate mudelid koodiga sünkroonis triivimast või aktsepteerite, et mõned tuleks selle asemel kustutada?
- Kui palju modelleerimist enne koodi on teie kontekstis õige ja kuidas see muutub ebakindlusega?
- Milline käitumismudel (olek, järgnevus või tegevus) oleks tabanud teie viimase tootmisintsidendi?

## Põhijäreldused

- Mudel on eesmärgipärane abstraktsioon; kui te ei suuda nimetada otsust, mida see teavitab, ärge seda joonistage.
- Sobitage struktuuri- ja käitumismudelid konkreetse küsimusega ning hoidke need järjepidevad ja ajakohased.
- Analüüsige mudeleid; kontrollimata mudel on testimata eeldus.
- Heuristilised ja agiilsed meetodid sobivad enamikule süsteemidest; reserveerige formaalsed meetodid suurte tagajärgedega tuumadele.
- Kasutage prototüüpe ebakindluse kõrvaldamiseks ja otsustage ette, kas need on äravisatavad või evolutsioonilised.
- Investeerige modelleerimisse võrdeliselt ebakindlusega, mille see lahendab, ja valesti otsustamise kuluga.

## Viited ja lisalugemine

- IEEE Computer Society, *SWEBOK Guide (Software Engineering Body of Knowledge), Version 4.0*, tarkvaratehnika mudelite ja meetodite teadmusvaldkond
- Martin Fowler, *UML Distilled: A Brief Guide to the Standard Object Modelling Language*
- Grady Booch, James Rumbaugh, Ivar Jacobson, *The Unified Modelling Language User Guide*
- Frederick P. Brooks, *The Mythical Man-Month* ja *No Silver Bullet: Essence and Accident in Software Engineering*
- Daniel Jackson, *Software Abstractions: Logic, Language, and Analysis* (modelleerimiskeel Alloy)
- Leslie Lamport, *Specifying Systems* (TLA+)
- Simon Brown, *Software Architecture for Developers* (C4 mudel)
- David Harel, *Statecharts: A Visual Formalism for Complex Systems*
