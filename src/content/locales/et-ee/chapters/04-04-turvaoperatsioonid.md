# 4.4 Turvaoperatsioonid

## Ülevaade ja motivatsioon

Ennetus on vajalik, kuid see ei ole kunagi piisav. Otsustavad vastased, uudsed haavatavused ja lihtne inimlik viga tähendavad, et mõned ohud lipsavad teie kaitsest mööda. Turvaoperatsioonid on distsipliin neid kiiresti leida, hästi reageerida ja õpitu tugevamasse kaitsesse tagasi suunata. See on vahe minutitega tõkestatud intsidendi ja sellise vahel, mis mädaneb kuid, enne kui keegi märkab.

Suures organisatsioonis peavad turvaoperatsioonid töötama mastaabis ja kiirusega. Tuhanded teenused genereerivad ookeane logisid. Iga nädal avalikustatakse sadu uusi haavatavusi. Juurutamine ei peatu kunagi. Käsitsi käsitööoperatsioonid lihtsalt ei suuda sammu pidada. Vastus on põimida turve tarnetorustikku ([DevSecOps](https://en.wikipedia.org/wiki/DevSecOps)), automatiseerida avastamine ja reageerimine ning ehitada lihas intsidente rahulikult käsitleda, kui need tabavad. Riigi jaoks kannavad turvaoperatsioonid ka seadusjärgseid kohustusi: kohustuslikud intsidendist teatamise tähtajad, koordineeritud haavatavuse avalikustamine ja kriminalistika rangus, mis peab vastu õiguslikule kontrollile.

See peatükk käsitleb turbe lõimimist torustikku, haavatavuste haldamist ja paikamist, intsidentidele reageerimist ja kriminalistika läbiviimist, avastamise käitamist [SIEM](https://en.wikipedia.org/wiki/Security_information_and_event_management)-i ja SOAR-i kaudu ning kaitse valideerimist punase ja lilla meeskonna ning [läbiviimistestimise](https://en.wikipedia.org/wiki/Penetration_test) kaudu.

## Põhiprintsiibid

- **Automatiseerige rutiin.** Masinad käsitlevad skannimist, korrelatsiooni ja korduvat reageerimist, et inimesed saaksid keskenduda otsustusvõimele.
- **Nihutage turve torustikku.** Testimine ja väravad elavad [CI/CD-s](https://en.wikipedia.org/wiki/CI/CD) (pidev integreerimine ja pidev tarne), andes kiire tagasiside seal, kus insenerid juba töötavad.
- **Eeldage rikkumist ja valmistuge.** Harjutage intsidendile reageerimist enne, kui seda vajate; intsident ei ole aeg improviseerida.
- **Mõõtke ja vähendage aega.** Keskmine avastamise aeg ja keskmine reageerimise aeg on mõõdikud, mis kõige rohkem loevad.
- **Süüdistamatu õppimine.** Iga intsident ja napilt möödaminek saab õppetunniks, mis süsteemi kõvendab, mitte otsinguks, keda karistada.
- **Valideerige kaitset vastandlikult.** Testige oma turvet nii, nagu päris ründajad seda teeksid, ja parandage seejärel leitu.
- **Avastamisinseneeria on toode.** Käsitlege avastusi koodina: versioonihaldusega, testitud ja pidevalt parandatud.

## Soovitused

### Ehitage DevSecOps torustikku

Lõimige automatiseeritud turbetestimine otse pidevasse integreerimisse ja tarnesse, et tagasiside jõuaks inseneridele minutitega:

- **[SAST](https://en.wikipedia.org/wiki/Static_application_security_testing)** (staatiline rakenduse turbetestimine) analüüsib lähtekoodi haavatavate mustrite suhtes selle kommitimisel.
- **[DAST](https://en.wikipedia.org/wiki/Dynamic_application_security_testing)** (dünaamiline rakenduse turbetestimine) uurib töötavat rakendust ärakasutatavate vigade suhtes.
- **SCA** (tarkvara koostisanalüüs) märgib teadaolevalt haavatavad sõltuvused.
- **IaC skannimine** kontrollib taristu-koodi ebaturvaliste konfiguratsioonide suhtes enne nende juurutamist.
- **Saladuste skannimine** blokeerib mandaatide sattumise hoidlasse.

Häälestage neid tööriistu halastamatult valepositiivsete kontrollimiseks. Skanner, mis hunti hüüab, jäetakse tähelepanuta. Seadke riskipõhised väravad: blokeerige kõrge raskusastmega kõrge kindlusega leidudel ja jälgige ülejäänuid tarnet peatamata. Te tahate kiiret usaldatavat signaali, mitte müraseina.

### Hallake haavatavusi ja paikake süstemaatiliselt

Pidev haavatavuste voog nõuab süstemaatilist prioriseeritud protsessi, mitte uut paanikat iga pealkirjaga.

- Hoidke täpset varade inventuuri, et teaksite, mida mis tahes antud haavatavus võiks mõjutada.
- Prioriseerige parandamist päris riski järgi: kombineerige raskusaste, ärakasutatavus (kas seda kasutatakse looduses ära?), kokkupuude ja vara kriitilisus, mitte paikake ainult toorskoori järgi.
- Määratlege ja jõustage **parandamise SLA-d** (teenustaseme lepingud) raskusastme taseme järgi ning mõõtke järgimist.
- Automatiseerige paikamist, kus saate seda turvaliselt teha, eriti taristu ja sõltuvuste puhul.
- Käitage **koordineeritud haavatavuse avalikustamise** programmi selge vastuvõtukanaliga ja, kus sobib, [veapreemiaga](https://en.wikipedia.org/wiki/Bug_bounty_program), et välised teadlased saaksid vigadest vastutustundlikult teatada, selle asemel et neid avalikult maha kallata.

### Valmistuge intsidendile reageerimiseks ja viige see läbi

Kui intsident tabab, on harjutatud protsess väärt rohkem kui ükski tööriist.

- Hoidke **intsidendile reageerimise plaani** määratletud rollidega (intsidendi juht, kommunikatsioonijuht, uurijad), raskusastme klassifikatsioonide ja eskalatsiooniradadega.
- Looge selged faasid: **ettevalmistus, avastamine ja analüüs, tõkestamine, kõrvaldamine, taastamine ja intsidendijärgne ülevaatus.**
- Säilitage tõendeid õigesti **[kriminalistika](https://en.wikipedia.org/wiki/Digital_forensics)** jaoks: jäädvustage logid, mälu ja kettapildid dokumenteeritud hoiuahelaga, et leiud peaksid õiguslikult vastu ja analüüs oleks usaldusväärne.
- Planeerige **rikkumisest teatamine** ette: kes teavitab kliente, reguleerijaid ja avalikkust, millise ajakavaga, õigusliku ja PR kaasatusega. Regulatiivsed kellad (sageli 72 tundi või vähem) hakkavad tiksuma avastamisel.
- Käitage korrapäraselt **lauaharjutusi**, et meeskond teaks plaani enne päris kriisi, ning viige läbi süüdistamatuid intsidendijärgseid ülevaatusi, mis toodavad konkreetseid parandusi.

### Käitage avastamist SIEM-i ja SOAR-iga ning projekteerige avastusi

Tooge oma turbesignaalid kokku ja tegutsege nende põhjal mastaabis.

- Kasutage **SIEM-i** (Security Information and Event Management), et koondada ja korreleerida logisid ja sündmusi üle vara, tuues esile kahtlaseid mustreid.
- Kasutage **SOAR-i** (Security Orchestration, Automation, and Response), et automatiseerida sorteerimise ja reageerimise stsenaariume: hoiatuste rikastamine, hostide isoleerimine, mandaatide keelamine ja juhtumite avamine ilma inimest ootamata rutiinsete sammude jaoks.
- Praktiseerige **avastamisinseneeriat**: käsitlege avastusreegleid versioonitud testitud koodina, mis on joondatud raamistikuga nagu [MITRE ATT&CK](https://en.wikipedia.org/wiki/MITRE_ATT%26CK), mõõtke nende tõelisi ja valepositiivseid määrasid ning parandage pidevalt päris vastase tehnikate katvust.
- Tagage põhjalik rikkumiskindel logimine üle rakenduste ja taristu; te ei saa avastada seda, mida te ei logi.

### Valideerige kaitset punase ja lilla meeskonna ning läbiviimistestimisega

Kaitse testimine nii, nagu ründaja seda teeks, on ainus viis teada, et see tegelikult töötab.

- **Läbiviimistestimine** annab keskendunud hetkepõhise hinnangu konkreetsetele süsteemidele, sageli vastavuse jaoks.
- **[Punane meeskond](https://en.wikipedia.org/wiki/Red_team)** simuleerib realistlikku vastast, kes taotleb eesmärke üle teie keskkonna, testides avastamist ja reageerimist lisaks ennetusele.
- **Lilla meeskond** toob ründajad (punased) ja kaitsjad (sinised) koostööks kokku, nii et iga simuleeritud rünnak parandab kohe avastusi ja kontrolle, muutes harjutuse püsivaks võimekuseks.
- Suunake kõik leiud tagasi avastamisinseneeriasse, parandamisse ja koolitusse.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| Blokeerivad torustikuväravad | Peatab teadaolevad probleemid tarnimisest | Hõõrdumine, valepositiivsed frustreerivad meeskondi |
| Mitteblokeeriv skannimine | Madal hõõrdumine, kiire tarne | Probleemid võivad tarnida; vajab distsipliini parandamiseks |
| Sisemine SOC | Sügav kontekst, täielik kontroll | Kallis, raske 24/7 mehitada |
| Hallatud avastus/reageerimine | 24/7 katvus, ekspertiis käepärast | Vähem konteksti, tarnijasõltuvus |
| Automatiseeritud paikamine | Kiire, sulgeb aknad kiiresti | Katkestavate muudatuste risk |
| Sagedane punase meeskonna töö | Realistlik valideerimine, leiab päris lüngad | Kulukas, ressursimahukas |
| Veapreemia programm | Rahvahulga avastus, hea katvus | Sorteerimiskoormus, väljamaksete kulu, müra |

Põhipinge on kiirus versus kindlustunne ning katvus versus kulu. Blokeerivad väravad ja automatiseeritud paikamine maksimeerivad kindlustunnet, kuid lisavad hõõrdumist ja riski. Mitteblokeerivad lähenemised liiguvad kiiremini, kuid sõltuvad järeletegevusest. Ööpäevaringne avastamine on mastaabis hädavajalik, kuid kallis sisemiselt ehitada, mis lükkab paljud organisatsioonid hübriidmudelite poole. Jätkusuutlik tee automatiseerib kõrge kindlusega rutiini, hoiab inimtähelepanu tõelise otsustusvõime jaoks ja jätkab tasakaalu häälestamist mõõdetud tulemuste, mitte hirmu abil.

## Küsimused meeskonnaga arutamiseks

1. **Millised on teie parandamise SLA-d raskusastme järgi ja mis neid tegelikult jõustab?** Pidev haavatavuste voog vajab süstemaatilist prioriseeritud protsessi, mitte uut paanikat iga pealkirjaga, ja SLA-d raskusastme taseme järgi on viis, kuidas sammu hoida. Otsustage oma kellad (näiteks kriitilised päevades, kõrged nädalates) ja, sama oluline, kuidas mõõdate järgimist ja kes vastutab, kui tähtaeg libiseb. Prioriseerige päris riski järgi, kombineerides raskusastet ärakasutatavusega looduses, kokkupuutega ja vara kriitilisusega, mitte paikake ainult toor-CVSS skoori järgi. Tooge oma praegune avatud leidude mahajäämus vanuse ja raskusastme järgi sorteeritult, sest paigata jäetud kriitilised, mis istuvad üle oma akna, on tõend, mis loeb. Kui SLA-l pole jõustamist ega omanikku, on see soov ja skannimine ilma parandamiseta ehitab ainult auditivõlga ja vale turvatunnet.

2. **Kui intsident tabab kell 2 öösel, kes on intsidendi juht ja kui kiiresti regulatiivne kell käivitub?** Harjutatud protsess on väärt rohkem kui ükski tööriist, seega vajate nimetatud rolle (intsidendi juht, kommunikatsioonijuht, uurijad), määratletud raskusastmeid ja eskalatsiooniradu kirja pandud enne kriisi. Regulatiivsed kellad kestavad sageli 72 tundi või vähem ja algavad avastamisel, seega otsustage ette, kes teavitab kliente, reguleerijaid ja avalikkust, ning kinnitage, et õigus- ja PR-meeskond on kaasatud. Kriminalistiliste tõendite säilitamine dokumenteeritud hoiuahelaga peab toimuma enne, kui keegi kompromiteeritud hosti uuesti ehitab, vastasel juhul kaotate võime mõista või tõestada, mis juhtus. Tooge oma viimase lauaharjutuse kuupäev, sest kui see oli ammu või mitte kunagi, on teie plaan testimata. Riigi meeskondade jaoks teevad seadusjärgsed aruandlustähtajad selle mittevalikuliseks, seega harjutage teavitamise rada, mitte ainult tehnilist reageerimist.

3. **Milliseid rutiinseid reageerimistoiminguid lubate SOAR-il teha ilma inimese kaasamiseta?** Automatiseerimine on jõu korrutaja, mis laseb kitsal meeskonnal katta suurt vara, ja mõõdik, mis loeb, on keskmine reageerimise aeg, mida automatiseeritud stsenaariumid võivad tundidelt minutitele vähendada. Otsustage, milliseid kõrge kindlusega toiminguid (hosti isoleerimine, mandaadi tühistamine, juhtumi avamine) usaldate automaatselt käitama ja millised vajavad esmalt inimlikku otsustusvõimet. Risk on valepositiivne, mis käivitab häiriva toimingu, seega siduge automatiseerimine avastuse kvaliteediga ja häälestage halastamatult, sest süsteem, mis hunti hüüab, lülitatakse välja. Tooge oma praegune hoiatuste maht ja valepositiivsete määr, sest need numbrid ütlevad, millised stsenaariumid on täna turvalised automatiseerida. Kui iga reageerimissamm ootab inimest, ei pea te sammu mastaabis ja viibeaeg, mis juhib rikkumiskulu, jääb kõrgeks.

4. **Millised torustiku leiud blokeerivad väljalaske, millised ainult jälgitakse ja kes hoiab valepositiivsete määra piisavalt madalal, et insenerid väravat ikka usaldaksid?** Skanner, mis hunti hüüab, jäetakse tähelepanuta ja kui insenerid väravasse usu kaotavad, lobitavad nad selle eemaldamise poole, seega DevSecOps-i väärtus toetub signaali kvaliteedile, mitte toorkatvusele. Pinge on päris: blokeerige liiga vähesel ja haavatav kood tarnib; blokeerige liiga paljul ja lisate hõõrdumist, aeglustate tarnet ja põletate heatahtlikkust. Tooge iga skanneri (SAST, DAST, SCA, IaC ja saladuste skannimine) tõeliste ja valepositiivsete määrad, kui sageli meeskonnad väravat tühistavad või summutavad ning leidude vanus, mida ainult jälgite, kuid ei paranda. Sadu torustikke käitava ettevõtte või riigiasutuse jaoks seadke blokeeri-versus-jälgi poliitika keskselt ja häälestage seda andmetega, sest väravad, mis erinevad meeskonniti meelevaldselt, tekitavad nii auditilünki kui ka tunde, et turve on kapriisne.

5. **Kui kindlad olete, et teie avastused katavad ikka tehnikaid, mida päris ründaja kasutaks, ja kes omab neid testitud versioonitud koodina?** Avastused lagunevad vaikselt, kui teie keskkond ja teie vastased arenevad, nii et reeglikomplekt, mis tundus eelmisel aastal põhjalik, võib katvuse kaotada kaua enne, kui intsident lõpuks lünga paljastab. Avastuste käsitlemine koodina, versioonihaldusega, testitud ja kaardistatud raamistikule nagu MITRE ATT&CK, eristab inseneeriapraktikat vananenud hoiatuste hunnikust, ometi konkureerib see samade napi analüütiku aja pärast kui elav sorteerimine. Tooge oma praegune ATT&CK katvuskaart, oma parimate avastuste mõõdetud tõeliste ja valepositiivsete määr ning oma viimase lilla meeskonna harjutuse tulemused, kuna koostööl põhinev punane-ja-sinine testimine on kiireim viis tõestada, millised avastused tegelikult käivituvad. Ettevõtte ja riigi keskkondades, kus raamistik võib olla kohustuslik, siduge iga avastus nimetatud omaniku ja ülevaatuse rütmiga, sest katvus, mida keegi ei hooldata, on katvus, mille kaotamise avastate alles pärast rikkumist.

6. **Kas ehitate avastuse ja reageerimise sisemiselt, ostate hallatud avastuse ja reageerimise või segate kahte ning kas olete hinnastanud, mis päris ööpäevaringne katvus maksab?** Viibeaeg juhib rikkumiskulu, nii et katmata tunnid (ööd, nädalavahetused, pühad) on täpselt see, kui avastamata sissetungija teeb kõige rohkem kahju, ometi on 24/7 turbeoperatsioonide keskuse sisemine mehitamine kallis ja raske jätkusuutlikuna hoida. Vahetus on kontekst ja kontroll versus kulu ja katvuse saavutamise kiirus: sisemine meeskond tunneb teie vara sügavalt, kuid on aeglane ja kallis ehitada, samas kui hallatud pakkuja annab ööpäevaringselt kohese ekspertiisi õhukesema konteksti ja tarnijasõltuvuse hinnaga. Tooge oma praegused katvustunnid, oma keskmine avastamise ja reageerimise aeg väljaspool tööaega, oma hoiatuste maht ja aus lugemine, kas saate värvata ja hoida analüütikuid, keda ise käitatav keskus vajab. Riigi ja reguleeritud ettevõtete puhul kaaluge andmete asukohta, isikkoosseisu volitust ja seadusjärgseid aruandluskohustusi, mida pakkuja peab suutma täita, ning kinnitage, et leping säilitab kriminalistilise ranguse ja hoiuahela, mida õiguslikud menetlused nõuavad.

## Sektori vaade

**Idufirma.** Kiirus ja ellujäämine on kõigepealt, seega ostke turvet kõrvalproduktina juba käitatavatest tööriistadest, mitte mehitage operatsioone. Ühendage tasuta skannerid CI-ga, et blokeerida saladuste lekked ja teadaolevalt haavatavad sõltuvused kommitimise ajal, edastage logid odavale hallatud teenusele käputäie suure väärtusega hoiatustega ja kirjutage ühelehekülgne intsidendiplaan (kellele helistada, kuidas mandaate pöörata, tehke hetktõmmis enne ümberehitamist), enne kui seda iial vajate. Teie napim ressurss on inseneeria tähelepanu, seega automatiseerige rutiin ja pange vastu turbeoperatsioonide keskuse püstitamisele, mida te ei suuda käimas hoida.

**Väikeettevõte.** Pühendatud turbespetsialisti ja kitsa eelarveta toetuge hallatud avastusele ja reageerimisele ning oma platvormidesse juba sisseehitatud turbefunktsioonidele. Käsitlege paikamist ja varade inventuuri kõrgeima mõjuga harjumustena: teadke, mida käitate, hoidke see ajakohasena ja jõustage lihtne parandamise tähtaeg raskusastme järgi. Eelistage tarnijaid, kes käsitlevad ööpäevaringset seiret, koordineeritud avalikustamise vastuvõttu ja kriminalistilist jäädvustamist teie eest, ning harjutage ühte asja, mida te ei saa välja anda, milleks on otsustamine, kes intsidendi välja kuulutab ja kes räägib klientidega.

**Suurettevõte.** Väljakutse on järjepidevus üle paljude meeskondade ja sadade torustike: jagatud blokeeri-versus-jälgi värava poliitika, kogu organisatsioonis jõustatud parandamise SLA-d, SIEM ja SOAR platvorm mõõdetud avastustega ning lilla meeskonna töö, mis muudab iga harjutuse uueks katvuseks. Hallake turvaoperatsioone portfellina armatuurlaudadega keskmise avastamise ja reageerimise aja, SLA järgimise ja avastuse täpsuse kohta ning otsustage teadlikult, kus sisemine sügavus võidab hallatud mastaabi. Eelarvestage sorteerimise ja häälestamise inimliku järelevalve kulu selgesõnaliselt, sest automatiseerimine nihutab vaeva, mitte ei eemalda seda.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad iga valiku. Seadusjärgsed intsidendist teatamise tähtajad ja koordineeritud haavatavuse avalikustamine on kohustused, mitte valikud, seega harjutage riiklikule asutusele teavitamise rada sama hoolikalt kui tehnilist reageerimist ning säilitage kriminalistilisi tõendeid hoiuahela all, mis peab vastu õiguslikule kontrollile. Eelistage lepinguid, mis hoiavad avastusloogika ja andmed kaasaskantavatena, nõudke, et iga hallatud pakkuja täidaks asukoha ja volituse nõuded, ning oodake, et punase meeskonna hindamised ja pidev skannimine toidavad volitusprotsessi, mida avalikkus saab usaldada.

## Näited

**Idufirma.** Idufirma ilma turbeoperatsioonide keskuseta ühendab tasuta skannerid oma CI torustikuga, nii et saladuste lekked ja teadaolevalt haavatavad sõltuvused tabatakse kommitimise ajal, blokeerides ainult kõrge kindlusega leidudel, et kaks inseneri ei upuks mürasse. Nad kirjutavad ühelehekülgse intsidendiplaani enne, kui seda vajavad: kellele helistada, kuidas mandaate pöörata ning teha kompromiteeritud hostist hetktõmmis enne ümberehitamist, et saaksid teada, mis juhtus. Nad edastavad logid odavale hallatud teenusele ja seavad mõned hoiatused sündmustele, mis tegelikult rikkumisele viitaksid, nii et probleem ilmneb tundidega, mitte kuudega, mis kulub kogemata märkamiseks.

**Suurettevõte.** Teenusena tarkvara ettevõte käitab SAST-i, SCA-d, IaC-d ja saladuste skannimist igas torustikus, blokeerides ainult kõrge raskusastmega kõrge kindlusega leidudel ning jälgides ülejäänuid armatuurlaual parandamise SLA-dega. SIEM toidab SOAR platvormi, mis isoleerib automaatselt hoste ja tühistab mandaate kõrge kindlusega hoiatuste peale, vähendades keskmist reageerimise aega tundidelt minutitele. Kvartaalsed lilla meeskonna harjutused MITRE ATT&CK tehnikate vastu genereerivad otse uusi avastusreegleid, sulgedes pidevalt katvuslünki.

**Riigisektor.** Föderaalne amet käitab turbeoperatsioonide keskust (SOC), mille kohustuslik intsidendist teatamine riiklikule küberasutusele toimub seadusjärgsete tähtaegade jooksul. See käitab koordineeritud haavatavuse avalikustamise programmi avaliku vastuvõtukanaliga, nagu poliitika nõuab, ja säilitab kriminalistilisi tõendeid rangete hoiuahela menetluste all, mis sobivad õiguslikeks menetlusteks. Iga-aastased punase meeskonna hindamised ja pidev haavatavuste skannimine toidavad ameti jätkuvat volitust ja selle riskipõhiseid parandamise SLA-sid.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Peaaegu kõik turvaoperatsioonide juhtumi kohta taandub viibeajale: mida kauem ründaja avastamata jääb, seda rohkem rikkumine maksab. Uuringud näitavad järjekindlalt, et kiiresti tõkestatud intsidendid maksavad dramaatiliselt vähem kui need, mis venivad kuid. Omamise kogukulu hõlmab tööriistu (SIEM, SOAR, skannerid), isikkoosseisu või hallatud teenuseid avastamiseks ja reageerimiseks ning aega intsidendiprotsesside ehitamiseks ja harjutamiseks. Selle vastu seisab investeerimata jätmise kulu: hilja avastatud rikkumine, mis levib üle süsteemide, tõmmates regulatiivseid trahve, kohustuslikke teavitusi, kohtuvaidlusi ja mainekahju, kõik süvendatud harjutamata reageerimise kaosest.

ROI tuleb kiiremast avastamisest ja reageerimisest, automatiseerimisest, mis laseb kitsal meeskonnal katta suurt vara, ja ennetuse parandustest, mida iga intsident ja harjutus tagasi toidab. DevSecOps tasub end eriti ära, tabades probleeme torustikus, kus need on odavad, mitte tootmises, kus need on kallid ja avalikud. Juhtumi esitamisel juhtkonnale pange numbrid oma praegusele keskmisele avastamise ja reageerimise ajale, näidake, kuidas need seostuvad viibeaja ja kuluga, ning raamistage automatiseerimist jõu korrutajana, mis väldib peaarvu kasvatamist vara kasvuga sammu pidades. Riigi jaoks rõhutage, et seadusjärgsed aruandlus- ja avalikustamiskohustused teevad küpsed operatsioonid mittevalikuliseks.

## Antimustrid ja lõksud

- **Hoiatusväsimus.** Nii palju hoiatusi, et analüütikud lülituvad välja ja jätavad päris mööda.
- **Skannimine ilma parandamiseta.** Leidude genereerimine, mida keegi ei paranda, tekitades vale turvatunde ja auditivõla.
- **Intsidendiplaani puudumine.** Kriisi ajal improviseerimine, raisates kriitilisi minuteid ja valesti käsitledes tõendeid.
- **Tõendite hävitamine.** Kompromiteeritud hosti uuesti ehitamine enne kriminalistika jäädvustamist, kaotades võime mõista või tõestada, mis juhtus.
- **Süüdistuskultuur ülevaatustes.** Reageerijate karistamine, nii et järgmine intsident peidetakse või käsitletakse kaitsvalt.
- **Ainult vastavuse läbiviimistestimine.** Üks iga-aastane test audiitori rahuldamiseks, leidudega, mida eiratakse järgmise aastani.
- **Blokeerivad väravad suure valepositiivsete määraga.** Usalduse kulutamine, kuni insenerid nõuavad väravate täielikku eemaldamist.
- **Avastused, mida seatakse ja unustatakse.** Reeglid, mis lagunevad keskkonna ja vastaste arenedes, kaotades vaikselt katvuse.

## Küpsusmudel

**Tase 1: algatamine.** Turvaoperatsioonid on ad hoc ja reaktiivsed. Turbetestimine on käsitsi ja harv ning keskset logimist või SIEM-i pole. Intsidendiplaani pole, nii et reageerimine improviseeritakse hetkel. Paikamine toimub ainult siis, kui pealkiri seda sunnib, ja kaitset ei testita kunagi vastandlikult.

**Tase 2: arendamine.** Ilmuvad põhipraktikad, kuid need on meeskonniti ebajärjekindlad. Mõnes torustikus töötavad skannerid, teistes mitte, ja keskne logimine eksisteerib lappidena. Põhiline intsidendiplaan on dokumenteeritud, kuid harva harjutatud, paikamine järgib lõdvaid ajakavasid ja iga-aastane läbiviimistest rahuldab vastavust, midagi eriti muutmata. Katvus ja rangus sõltuvad sellest, kelle meeskonnalt küsite.

**Tase 3: standardimine.** Praktikad on dokumenteeritud ja jõustatud kogu organisatsioonis. Täielikku DevSecOps skannimist riskipõhiste väravatega rakendatakse järjepidevalt, SIEM korreleerib sündmusi ja algsed SOAR stsenaariumid töötavad. Intsidendile reageerimist harjutatakse lauaharjutuste ja süüdistamatute ülevaatustega, parandamise SLA-d raskusastme järgi on jõustatud nimetatud omanikega ning koordineeritud haavatavuse avalikustamine ja korrapärane punase meeskonna töö on norm, mitte erand.

**Tase 4: juhtimine.** Operatsioone mõõdetakse ja juhitakse lähtetasemete suhtes. Keskmist avastamise ja reageerimise aega, SLA järgimist raskusastme taseme järgi, skannimise katvust, avastuste tõelisi ja valepositiivseid määrasid ning viibeaega jälgitakse armatuurlaudadel ja vaadatakse üle rütmiga. Avastustel on mõõdetud täpsus ja saagis, kaardistatud MITRE ATT&CK-le, automatiseerimisotsused on väravdatud valepositiivsete andmetega, mitte lootusega, ja mõõdik, mis triivib üle oma lähtetaseme, käivitab määratletud reaktsiooni, selle asemel et märkamatuks jääda.

**Tase 5: orkestreerimine.** Turvaoperatsioone parandatakse pidevalt, need on lõimitud kogu organisatsioonis ja kohanduvad. Avastamisinseneeria, lilla meeskonna töö, parandamine ja intsidendi ülevaatus toidavad ühte ringi, mis kohandub uute vastase tehnikatega, kui need ilmuvad. Automatiseeritud stsenaariumid käsitlevad rutiini üle kogu vara, nii et inimesed keskenduvad otsustusvõimele, turvet planeeritakse tarne ja riskiga koos ning iga intsident ja harjutus kõvendab mõõdetavalt süsteemi, samal ajal kui põhimõõdikud jätkavad langemist.

## Arutelumõtted

1. Millised torustiku leiud peaksid väljalaske blokeerima ja millised peaksid olema lihtsalt jälgitud?
2. Ehitada sisemine SOC, kasutada hallatud avastust ja reageerimist või segada kahte, ja miks?
3. Kuidas hoida avastusreegleid lagunemast, kui teie keskkond areneb?
4. Kui agressiivselt peaks paikamist automatiseerima, arvestades katkestavate muudatuste riski?
5. Milline näeb välja tõeliselt süüdistamatu intsidendijärgne ülevaatus teie kultuuris?
6. Kuidas mõõta, kas punase ja lilla meeskonna töö tegelikult parandab teie kaitset?

## Põhijäreldused

- Ennetus ebaõnnestub lõpuks; operatsioonid on olemas kiireks avastamiseks ja reageerimiseks.
- Põimige SAST, DAST, SCA, IaC ja saladuste skannimine torustikku riskipõhiste väravatega.
- Prioriseerige paikamist päris ärakasutatavuse ja vara kriitilisuse järgi, jõustatud SLA-de all.
- Harjutage intsidendile reageerimist, säilitage kriminalistilisi tõendeid ja planeerige rikkumisest teatamine ette.
- Kasutage SIEM-i ja SOAR-i korreleerimiseks ja automatiseerimiseks; käsitlege avastusi projekteeritud testitud koodina.
- Valideerige kaitset läbiviimistestimise, punase meeskonna ja koostööl põhineva lilla meeskonnaga.
- Viibeaeg juhib rikkumiskulu, seega on keskmine avastamise ja reageerimise aeg mõõdikud, mis loevad.

## Viited ja lisalugemine

- National Institute of Standards and Technology, *SP 800-61: Computer Security Incident Handling Guide*
- National Institute of Standards and Technology, *SP 800-40: Guide to Enterprise Patch Management*
- MITRE, *ATT&CK Framework*
- Anton Chuvakin jt, *Logging and Log Management* / SIEM kirjandus
- Jim Bird, *DevOpsSec: Securing Software through Continuous Delivery*
- Richard Bejtlich, *The Practice of Network Security Monitoring*
- FIRST, *Coordinated Vulnerability Disclosure* juhised ja *CVSS* spetsifikatsioon
