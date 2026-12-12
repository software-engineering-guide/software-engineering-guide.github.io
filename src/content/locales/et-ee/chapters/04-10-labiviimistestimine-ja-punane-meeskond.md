# 4.10 Läbiviimistestimine ja punane meeskond

## Ülevaade ja motivatsioon

Te võite ehitada iga kontrolli, mida teie ohumudel nõuab, ja ikka mitte teada, kas need töötavad. Dokumentatsioon ütleb, et tulemüür blokeerib selle pordi, koodiülevaatus ütleb, et sisend on valideeritud, poliitika ütleb, et vähimad õigused on jõustatud. Ründav turve on viis välja selgitada, kas midagi sellest on tõsi, kui motiveeritud ründaja sellele peale surub. See peatükk räägib oma süsteemide tahtlikust ründamisest, volituse all, et leida nõrkused enne, kui päris vastane seda teeb.

Distsipliin kulgeb spektril. Kerges otsas asub [haavatavuste skannimine](https://en.wikipedia.org/wiki/Vulnerability_scanner): automaatsed tööriistad, mis sondeerivad teadaolevaid vigu ja valekonfiguratsioone. Keskel asub [läbiviimistestimine](https://en.wikipedia.org/wiki/Penetration_test): oskuslik inimene, kes aheldab nõrkusi, et tõestada ärakasutatavust määratletud sihtmärgi vastu. Kaugemas otsas asub [punane meeskond](https://en.wikipedia.org/wiki/Red_team): eesmärgipõhine kampaania, mis jäljendab päris vastast üle inimeste, protsessi ja tehnoloogia ning testib teie võimet tuvastada ja reageerida, mitte ainult takistada. Igaüks vastab erinevale küsimusele ja nende segamini ajamine on kõige levinum viis, kuidas organisatsioonid raha raiskavad ja end valekindlustundega lohutavad.

See peatükk asub tahtlikult oma naabritest eraldi. Peatükk 4.4 käsitleb turbeoperatsioone: kaitsvat seirepoolt, mis ohte jälgib ja neile reageerib. See peatükk on ründav vastaspool, mis testib, kas see kaitse tegelikult töötab. Peatükk 4.9 käsitleb turvalist tarkvaraarenduse elutsüklit, kus turvalisus on ehitatud sisse sellesse, kuidas kood kavandatakse ja tarnitakse; ründav testimine valideerib selle elutsükli toodangut väljastpoolt. See toetub ka peatüki 4.1 alustele ja kultuurile ning peatüki 4.2 rakenduse turbe praktikatele.

Suurte ettevõtete jaoks on ründav testimine nii riski vähendamise tööriist kui ka regulatiivne kohustus. Maksetöötlejatel, pankadel ja tervishoiuteenuse osutajatel on selged testimisnõuded. Riigi jaoks ulatuvad panused riigi julgeoleku ja avaliku usalduseni: vastased siin on hästi ressursseeritud rahvusriigid ning süsteemid, mida nad sihivad, käitavad valimisi, toetusi ja kriitilist taristut. Mõlemas keskkonnas ei tule väärtus aruandest, vaid sellest, mida te parandate ja kui palju kiiremini õpite tuvastama järgmist sissetungi.

## Põhiprintsiibid

- Sobitage töö küsimusega: skannimine, läbiviimistestimine ja punane meeskond vastavad erinevatele asjadele.
- Hankige kirjalik volitus ja selged kaasatuse reeglid enne, kui keegi süsteemi puudutab.
- Leiud on väärtusetud, kuni need on parandatud ja uuesti testitud; jälgige neid nagu mis tahes muud tööd.
- Punane meeskond on olemas selleks, et muuta sinine meeskond paremaks, mitte et võita.
- Jäljendage päris vastaseid ja nende võtteid, mitte üldisi kontrollnimekirju.
- Mõõtke tuvastamist ja reageerimist, mitte ainult leitud haavatavuste arvu.
- Hoiduge teatrist: läbimiseks ulatuse järgi kärbitud töö näeb muljetavaldav välja ja ei tõesta midagi.

## Soovitused

### Mõistke ründava turbe spektrit

Alustage sellest, et nimetate, mida te ostate. Haavatavuste skannimine on lai, automatiseeritud ja odav; käitage seda pidevalt oma vara vastu, et tabada teadaolevaid [Common Vulnerabilities and Exposures](https://en.wikipedia.org/wiki/Common_Vulnerabilities_and_Exposures) (CVE-sid) ja valekonfiguratsioone. See toodab mahtu ja valepositiivseid ning ei oska öelda, kas viga on kontekstis tõesti ärakasutatav. Läbiviimistestimine paneb oskusliku testija määratletud sihtmärgi vastu fikseeritud aknaks, aheldades nõrkusi, et näidata päris mõju: see skanneri leid koos selle nõrga õigusega annab domeeniadministraatori. See vastab küsimusele „kas seda konkreetset asja saab murda ja kui halvasti“.

Punane meeskond vastab suuremale küsimusele: „kui otsustav vastane meid sihiks võtaks, kas me märkaksime ja kas suudaksime teda peatada“. See on eesmärgile suunatud (eksfiltreeri see andmekogum, jõua selle juhtimissüsteemini), katab kogu ründepinna, sealhulgas inimesed ja füüsilise juurdepääsu, ning seda käitatakse tavaliselt kaitsjaid hoiatamata. [Lilla meeskond](https://en.wikipedia.org/wiki/Red_team#Purple_team) kukutab müüri: punane ja sinine töötavad koos samas ruumis, ründaja käitab võtet ja kaitsja vaatab, kas tema tööriistad selle tabavad, häälestades tuvastusi reaalajas. Lilla meeskond annab sageli rohkem kaitsvat paranemist dollari kohta kui salajane punane meeskond, sest iga tegevus muutub õppehetkeks.

### Valige must, hall või valge kast tahtlikult

See, kui palju te testijale ütlete, kujundab seda, mida te õpite. Musta kasti testimine annab neile ainult sihtmärgi, simuleerides välist ründajat ilma sisemiste teadmisteta; see on realistlik, kuid aeglane ning testijad võivad kulutada kogu eelarve luurele, millele päris vastane kuluks kuid. Valge kasti testimine annab üle lähtekoodi, arhitektuuridiagrammid ja mandaadid, lastes testijal minna sügavale ja katta saadaoleva aja jooksul rohkem maad. Hall kast asub nende vahel: veidi teadmisi, mõned mandaadid, jäljendades ründajat, kes on kodutööd teinud, või pahatahtlikku sisemist osalist.

Enamiku rakenduste testimise puhul annab hall või valge kast parema tulu, sest te maksate analüüsi sügavuse eest, mitte selle eest, et testija teie alamvõrgu paigutust uuesti avastaks. Varuge must kast juhuks, kui avastamisfaasi realism ise on see, mida soovite testida, näiteks mõõtes, kui palju saab võõras teie avalikust jalajäljest teada. Olge selgesõnaline selle suhtes, millist te tellite, sest musta kasti aruanne, mis leiab vähe, võib tähendada, et olete turvaline, või võib tähendada, et testijal sai perimeetril aeg otsa.

### Piiritlege hoolikalt ja kirjutage kaasatuse reeglid

Ulatus on koht, kus tööd õnnestuvad või ebaõnnestuvad. [Kaasatuse reeglite](https://en.wikipedia.org/wiki/Rules_of_engagement) dokument määratleb, mis on piirides ja mis mitte, millised võtted on lubatud, testimise akna, kaetud süsteemid ja võrgud, andmekäsitluse nõuded ning hädakontaktid mõlemal poolel. See nimetab tootmissüsteemid, mis on piiridest väljas või nõuavad ettevaatust, seab reegli peatumiseks, kui testija leiab midagi aktiivselt ohtlikku, ja määratleb, mis juhtub, kui nad komistavad päris ründaja tegevuse või tõeliselt tundlike andmete otsa.

Kirjutage üles eskalatsioonitee ja „vabasta vanglast“ kiri: volitus, mida testija saab esitada, kui turbetöötajad või õiguskaitse teda töö keskel vaidlustavad. Leppige ette kokku, kuidas leide salvestatakse ja edastatakse, sest läbiviimistesti aruanne on kaart sellest, kuidas teid rikkuda, ja seda tuleb vastavalt kaitsta. Kitsas ulatus annab sügavaid leide väikesel pinnal; lai ulatus annab pealiskaudse katvuse suurele. Valige tahtlikult ja ärge kunagi laske ulatusel töö keskel vaikselt laieneda ilma uue volituseta.

### Käsitlege volitust joonena testimise ja kuriteo vahel

Üks tegu, mis eraldab läbiviimistestijat kurjategijast, on volitus. Süsteemidele juurdepääs, millele teil luba pole, on kuritegu seaduste alusel nagu USA-s [Computer Fraud and Abuse Act](https://en.wikipedia.org/wiki/Computer_Fraud_and_Abuse_Act) ja samaväärsed mujal ning head kavatsused pole kaitse. Volitus peab tulema kirjalikult kelleltki, kellel on tegelik õigus seda anda, katma täpselt ulatuses olevad süsteemid ja võtted ning olema allkirjastatud enne töö algust.

Kolmanda osapoole süsteemid muudavad selle keerulisemaks. Teie pilvepakkujal, teie teenusena tarkvara tarnijatel ja mis tahes jagatud taristul võivad olla oma testimispoliitikad ning te ei saa volitada rünnakut varade vastu, mida te ei oma. Kontrollige pakkuja reegleid, taotlege luba, kus nõutud, ja hoidke testimine oma üürnikuruumi sees. Sotsiaalne manipuleerimine, mis sihib töötajaid, tõstatab eetilisi ja õiguslikke küsimusi nõusoleku ja psühholoogilise kahju kohta, mille üle peate ette mõtlema. Kahtluse korral kaasake õigusnõustaja; vestluse kulu on tühine volitamata juurdepääsu intsidendi kulu kõrval.

### Kaaluge sisemisi meeskondi kolmandate osapoolte testijate vastu

Sisemine punane meeskond tunneb teie keskkonda, loob suhteid kaitsjatega ja saab testida pidevalt, mitte iga-aastaste puhangutena. See tuttavlikkus on ka piirang: nad jagavad teie pimealasid ja organisatsioonilisi eeldusi ning nende sõltumatust saab kahtluse alla seada, kui nad aru annavad samale juhtkonnale kui süsteemid, mida nad testivad. Kolmanda osapoole firmad toovad värsked silmad, spetsialiseeritud oskused ja sõltumatuse, mida audiitorid ja reguleerijad sageli nõuavad, kuid nad käivituvad aeglaselt, maksavad töö kohta rohkem ja lahkuvad, kui aruanne on üle antud.

Enamik küpseid programme kasutab mõlemat. Sisemised meeskonnad käsitlevad pidevat vastase jäljendamist, tuvastuste häälestamist ja sügavat keskkonnateadmist, mis teeb lilla meeskonna produktiivseks. Välised firmad annavad perioodilist sõltumatut valideerimist, täidavad standardite nagu PCI DSS sõltumatuse nõudeid ja sondeerivad alasid, mida teie enda inimesed on lõpetanud nägemast. Mida iganes te kasutate, nõudke, et testijad oleksid kvalifitseeritud: sertifikaadid nagu OSCP (Offensive Security Certified Professional) ja tõestatud kogemus loevad rohkem kui lihvitud müügiettekanne.

### Käitage veapreemiaid ja koordineeritud avalikustamist

[Veapreemia](https://en.wikipedia.org/wiki/Bug_bounty_program) programm kutsub väliseid teadlasi leidma ja teatama haavatavustest tunnustuse ja tasu vastu. See annab teile pideva rahvahulgast hangitud testimise üle oskuste valiku, mida te iial korraga palgata ei saaks, ja te maksate ainult päris leidude eest. See ei asenda struktureeritud läbiviimistestimist, sest teadlased jälitavad seda, mis tasub, ja võivad ignoreerida terveid kategooriaid, kuid see on võimas täiendus, mis toob esile loovaid rünnakuid.

Enne tasulise preemia käitamist vajate [koordineeritud haavatavuse avalikustamise](https://en.wikipedia.org/wiki/Coordinated_vulnerability_disclosure) poliitikat: avaldatud lihtsasti leitavat viisi, kuidas igaüks saab turbeprobleemist turvaliselt teatada, kohustust mitte jälitada heauskseid teadlasi õiguslikult, määratletud vastamisaegu ja sisemist protsessi sissetulevate leidude triaažiks ja parandamiseks. Security.txt fail ja selge teavitusaadress on miinimum. Riigiasutused nõuavad üha enam avalikele süsteemidele haavatavuste avalikustamise poliitikaid ning kanali puudumine ei takista teadlastel vigu leidmast; see takistab neid ainult teile turvaliselt ütlemast.

### Kasutage eeldatud rikkumist ja vastase jäljendamist

Ainult perimeetri testimine eeldab, et ründaja alustab väljast, kuid päris rikkumised algavad sageli andmepüügiga saadud mandaadi või juba sees oleva kompromiteeritud sülearvutiga. [Eeldatud rikkumise](https://en.wikipedia.org/wiki/Breach_and_attack_simulation) harjutus alustab testijat tugipunktiga, näiteks tavatöötaja juurdepääsuga, ja küsib, kui kaugele nad sealt jõuavad. See testib otse teie sisemist segmenteerimist, tuvastust ja kahjustusulatuse kontrolle, mitte ei pane kõike ühe perimeetri peale, mis ületatakse lõpuks. See on tavaliselt parem punase meeskonna aja kasutus kui nende vaatamine, kuidas nad karastatud serva vastu vaeva näevad.

Põhjendage kampaania päris vastase käitumisega, kasutades [MITRE ATT&CK](https://en.wikipedia.org/wiki/MITRE_ATT%26CK), avalikku teadmistebaasi taktikatest ja võtetest, mida ründajad tegelikult kasutavad, korrastatud esialgsest juurdepääsust eksfiltratsioonini. Vastase jäljendamine valib ohuosalise, kes teadaolevalt sihib teie sektorit, taastoodab nende dokumenteeritud võtteid ja testib, kas te tuvastate ja peatate iga sammu. See on palju kasulikum kui üldine rünnak, sest see kaardistab teie kaitsed konkreetsete vastaste vastu, kellega silmitsi seisate, ja toodab leide, mida teie ohuluure saab prioriseerida.

### Suunake leiud sinisele meeskonnale ja tuvastusinseneerias

Ründe mõte on parem kaitse. Iga punase meeskonna tegevus on võimalus küsida: kas meie tööriistad genereerisid signaali, kas keegi nägi seda ja kas nad reageerisid õigesti. Käitage töid nii, et iga võte kaardistub tuvastusele, mis teil on, mis tuleb ehitada või mis tuleb häälestada. See on tuvastusinseneeria: ründaja käitumise muutmine töökindlateks hoiatusteks ja see on koht, kus punase meeskonna väärtus liitub. Leid „meid ei tuvastatud külgsuunalise liikumise ajal“ peaks muutuma uueks tuvastusreegliks, mida testitakse võtte uuesti käitamisega.

Lauaharjutused laiendavad seda otsustamisele. Koguge inimesed, kes päris intsidendile reageeriksid, ja käige läbi realistlik stsenaarium paberil: kes kuulutab intsidendi välja, kes räägib juristiga, kes otsustab süsteemi võrgust maha võtta. Lauaharjutused on odavad, toovad esile lüngad rollides ja suhtluses, mida tehnilised testid maha jätavad, ning valmistavad ette inimesi, kes loevad kõige rohkem, kui peatüki 9.3 intsidendihaldus käivitub. Siduge tehniline punane meeskond regulaarsete lauaharjutustega, et nii teie tööriistu kui ka inimesi harjutataks.

### Jälgige parandamist ja testige uuesti

Haavatavuste aruanne, mille peale keegi ei tegutse, on kohustus, sest te käitate nüüd teadlikult viga, mida audiitor saab tsiteerida. Suunake iga leid oma tavalisse töö jälgimise süsteemi omaniku, tõsiduse ja riskiga seotud tähtajaga. Kriitilised leiud saavad hädaravi; madalamad liituvad mahajäämusega ausa prioriteediga. Mõõdik, mis loeb, on parandamise aeg, mitte aruandmise aeg.

Uuesti testimine sulgeb ringi. Pärast parenduse tarnimist kinnitab testija (või automaatne kontroll), et haavatavus on tegelikult kadunud ja et parandus ei avanud uut auku. Ilma uuesti testimiseta on „parandatud“ lootus, mitte fakt, ja paljud leiud kordavad, sest parandus oli puudulik või regressioon tõi need tagasi. Standardid nagu PCI DSS nõuavad seda ringi selgesõnaliselt. Ehitage uuesti testimine töö lepingusse, et see ei oleks unustatud järelmõte.

## Kompromissid: plussid ja miinused

| Lähenemine | Parim | Plussid | Miinused |
|---|---|---|---|
| Haavatavuste skannimine | Teadaolevate vigade pidev katvus | Odav, lai, automatiseeritud, sage | Mürarikas; ei saa tõestada ärakasutatavust |
| Läbiviimistestimine | Mõju tõestamine määratletud sihtmärgil | Sügav, inimlik sisenägemine; päris ärakasutusahelad | Hetkepõhine; kitsalt piiritletud; kulukas |
| Punane meeskond | Tuvastamise ja reageerimise testimine | Realistlik; harjutab inimesi ja protsessi | Kallis; aeglane; vajab küpset sinist meeskonda |
| Lilla meeskond | Tuvastuste kiire parandamine | Kõrge õppimine dollari kohta; koostööl põhinev | Vähem realistlik; vajab mõlemat meeskonda saadaval |
| Veapreemia | Pidev rahvahulgast leidmine | Maksa leiu eest; mitmekesised oskused | Ebaühtlane katvus; triaažikoormus; vajab protsessi |

Keskne pinge on realism versus õppimiskiirus. Salajane punane meeskond on kõige realistlikum test, mida te saate käitada, kuid selle õppetunnid saabuvad aeglaselt ja alles pärast täielikku kampaaniat ning ebaküps sinine meeskond õpib vähe vaikselt lüüa saamisest. Lilla meeskond ohverdab üllatuse, et maksimeerida, kui kiiresti kaitsjad paranevad. Teine pinge on laius versus sügavus: skannimine katab kõike pealiskaudselt, samal ajal kui läbiviimistest katab kitsa riba sügavalt. Küpsed programmid kihistavad need, mitte ei vali ühte, käitades pidevat skannimist perioodilise sügava testimise all ja aeg-ajalt täisulatusega punase meeskonna kampaaniaid. Vale käik on osta üksainus iga-aastane läbiviimistest, panna aruanne kausta ja kuulutada probleem lahendatuks.

## Küsimused meeskonnaga arutamiseks

1. **Kui tellime ründavat testimist, kas oleme selged, millist küsimust me tegelikult küsime, ja kas töö vastab sellele?** Paljud organisatsioonid ostavad „läbiviimistesti“ ja saavad haavatavuste skannimise inimese kirjutatud kokkuvõttega, seejärel usuvad, et on oma kaitseid testinud, kui nad on kontrollinud ainult teadaolevaid vigu. Teised tellivad punase meeskonna, kui nende tuvastusvõime on nii ebaküps, et harjutus tõestab ainult seda, mida kõik juba teadsid. Tooge oma kolme viimase töö ulatused ja tulemuseks olnud aruanded ning küsige, kas igaüks vastas küsimusele, millele vastust vajasite: teadaolevate haavatavuste katvus, konkreetse sihtmärgi ärakasutatavus või võime tuvastada ja sissetungile reageerida. Vastus peaks kujundama tahtliku segu skannimisest, läbiviimistestimisest ning punasest või lillast meeskonnast, mis sobib teie küpsusega.

2. **Mis juhtub leiuga pärast aruande saabumist ja kuidas tõestaksime, et see parandati?** Ründava turbe väärtus on täielikult parandamises, ometi mõõdavad paljud programmid edu aruande suuruse, mitte riski kahanemise järgi. Jälgige päris leidu oma viimasest tööst: kes seda omas, kuidas seda funktsioonitööga võrreldes prioriseeriti, millal see parandati ja kas keegi kinnitas, et parandus tegelikult töötas. Kui te ei suuda seda rada esitada, genereerib teie testimine teadmisi, millele te ei tegutse, mis on hullem kui mitte teadmine, sest nüüd olete teadlikult paljastatud. Selle arutelu väljund peaks olema jälgitav parandamise töövoog omanike, riskipõhiste tähtaegade ja kohustusliku uuesti testimisega, mis on ehitatud igasse lepingusse.

3. **Kas meie punane meeskond teeb meie sinise meeskonna paremaks või peab see lihtsalt skoori?** Punane meeskond, mis tähistab tuvastamata võite ja kogub oma võtteid, on meelelahutuslik ja kasutu. Suhe peaks olema koostööl põhinev vastandliku pinna all: iga võte, mis jääb tuvastamata, peaks muutuma uueks tuvastusreegliks, iga edukas tee peaks andma teavet segmenteerimisele ja kaks meeskonda peaksid koos järelkoosolekut pidama. Küsige oma kaitsjatelt, mida nad viimasest punase meeskonna tööst õppisid ja kas mõni konkreetne tuvastus või kontroll selle tulemusel muutus. Kui aus vastus on mitte midagi, maksate teatri eest ja peaksite nihkuma lilla meeskonna ja vastase jäljendamise poole, mis on selgesõnaliselt seotud tuvastusinseneeriaga.

4. **Kas meil on enne järgmist tööd kirjalik volitus igale ulatuses olevale varale, sealhulgas neile, mida me ei oma?** Volitus on joon läbiviimistesti ja arvutikuriteo intsidendi vahel ning suures organisatsioonis ei asu süsteemid, mida testija puudutab, harva ühe omandipiiri sees: need hõlmavad pilveüürnikke, teenusena tarkvara platvorme, hallatud võrke ja jagatud taristut, mida partner või tarnija kontrollib. Konkureeriv surve on kiirus, sest allkirjastatud loa ja pakkuja testimispoliitikate jälitamine on aeglane ning kiusatus see vahele jätta, kui tähtaeg läheneb. Tooge kaatluse reeglite mustand, varade inventuur iga süsteemi vastu nimetatud omanikuga, asjakohased pilve- ja tarnijatestimise poliitikad ning allkirjastatud volituskiri, mida testija saab esitada, kui teda töö keskel vaidlustatakse. Ettevõtte ja riigi töö jaoks on kokkupuude terav: volitamata sondeerimine jagatud platvormi vastu võib rikkuda lepinguid, käivitada regulatiivse aruandluse või, riigiasutuse jaoks, muutuda pealkirjaks sellest, et valitsus ründas süsteeme, mida tal polnud õigust puudutada, seega peaks õigusnõustaja enne alustamist heaks kiitma.

5. **Kas investeerime sisemisse punasesse meeskonda, välistesse firmadesse või mõlemasse ja kas see jaotus vastab sellele, mida tegelikult vajame?** See on ehita-versus-osta otsus päris raha ja mitmeaastaste tagajärgedega: sisemine meeskond maksab palku ja tööriistu ning annab pideva vastase jäljendamise ja sügava keskkonnateadmise, samal ajal kui välised firmad maksavad töö kohta rohkem, kuid toovad värsked silmad, spetsialiseeritud oskused ja sõltumatuse, mida audiitorid ja reguleerijad nõuavad. Pinge on, et iga katab teise pimeala, seega nende käsitlemine asendajatena, mitte täiendajatena jätab tavaliselt lünga. Tooge oma praegune kulutus igale, tööd tegevate inimeste sertifikaadid ja tõestatud saavutused, tööde rütm ja sõltumatuse nõuded, mida teie standardid seavad. Reguleeritud ettevõttes võivad PCI DSS ja sarnased režiimid sundida välist sõltumatut testimist sõltumata sellest, kui hea on teie sisemine meeskond; riigis teevad hankereeglid ja vajadus näidata kaugust hindamises enne tegutsemisluba sageli akrediteeritud kolmanda osapoole kohustuslikuks, mitte valikuliseks.

6. **Kas meil on turvaline kanal, kuhu välised teadlased saavad haavatavustest teatada, ja kas oleme valmis käsitlema seda, mis sisse tuleb?** Suurt avalikkusele suunatud organisatsiooni sondeerivad teadlased juba, olenemata sellest, kas see neid kutsub, ja ainus küsimus on, kas nad saavad teile turvaliselt öelda või on sunnitud avaldama või müüma, mida nad leiavad. Konkureeriv kaalutlus on valmidus: koordineeritud avalikustamise poliitika või tasulise veapreemia avamine genereerib sissetulevaid aruandeid ja triaažikoormuse ning programm, mis maksab leidude eest, mida see iial ei paranda, on hullem kui mitte ühtegi. Tooge oma praegune security.txt fail ja teavitusaadress, kui neid on, oma vastuvõtu- ja triaažiprotsess, vastamisajad, mida saate ausalt lubada, ja mahajäämuse maht saabuva parandamiseks. Riigiasutuste jaoks on haavatavuste avalikustamise poliitika avalikel süsteemidel üha enam direktiiv, mitte viisakus, ja ettevõtete jaoks on hästi käitatud preemia nii loovate leidude allikas kui ka küpsuse tõend kliendi hoolsuskontrolli ajal, seega on otsus vähem selle kohta, kas kanal olla, kui selle kohta, kas teil on isikkoosseisu seda austada.

## Sektori vaade

**Idufirma.** Te ei saa endale lubada sisemist punast meeskonda, seega kihistage odavat katvust. Ühendage haavatavuste skannimine oma juurutustorustikku, et tabada teadaolevaid sõltuvuste vigu igal ehitusel, avaldage security.txt fail ja lihtne koordineeritud avalikustamise poliitika, et teadlased teieni jõuaksid, ning tellige üksainus hall kasti läbiviimistest hea mainega firmalt enne oma esimest ettevõttetehingut, jälgides iga leidu kinnitatud paranduseni. Kiirus loeb rohkem kui lai programm: valige üks test, mis vabastab müügi või sulgeb teie suurima riski, ja jätke ülejäänu vahele, kuni kasvate.

**Väikeettevõte.** Ilma turbespetsialistita töötajaskonnas ja kitsa eelarvega ostke, mitte ehitage. Kasutage hallatud skannimisteenust ja palgake väline läbiviimistesti firma tagasihoidliku rütmiga, mitte püstitage ühtegi sisemist võimekust, ning tagage, et teie leping sisaldab uuesti testimist, et „parandatud“ oleks tõestatud, mitte eeldatud. Teie suurima väärtusega ja madalaima kuluga käik on avaldatud viis, kuidas igaüks saab vigadest teatada, pluss distsipliin kiiresti paikamiseks, sest enamik teie suuruses ettevõtte päris maailma kompromiteerimisi tuleb teadaolevate paikamata nõrkuste kaudu.

**Suurettevõte.** Mastaabis on väljakutse valitsemine paljude meeskondade üle. Käitage pidevat skannimist perioodiliste sõltumatute väliste läbiviimistestide all, mis täidavad standardeid nagu PCI DSS, hoidke sisemist punast meeskonda pidevaks vastase jäljendamiseks ja lilla meeskonna tööks ning hallake parandamist jälgitava portfellina omanike, riskipõhiste tähtaegade ja kohustusliku uuesti testimisega. Suunake iga tuvastamata võte tuvastusinseneeriasse ning tootke auditi tõendeid, katvust, ajakavasid ja sulgemismäärasid, mida vastavus ja teie juhatus ootavad.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad kogu programmi. Hoidke haavatavuste avalikustamise poliitikat avalikel süsteemidel, nagu direktiivid üha enam nõuavad, kasutage akrediteeritud sõltumatuid hindajaid läbiviimistestimiseks, mis väravdab süsteemi tegutsemisloa, ning modelleerige vastase jäljendamist konkreetsetele rahvusriigi osalejatele, keda teie luurepartnerid lipustavad. Käsitlege volitust, ulatust ja andmekäsitlust lisarangusega, sest süsteemid käitavad valimisi, toetusi ja kriitilist taristut, ning tehke uuesti testimine eeltingimuseks mis tahes süsteemi elus hoidmiseks.

## Näited

**Idufirma.** Kahekümne inimesega fintech-idufirma ei saa endale lubada sisemist punast meeskonda, seega kihistab see seda, mida suudab. Automatiseeritud haavatavuste skannimine töötab igal juurutusel selle torustikus, tabades teadaolevaid sõltuvuste vigu vara. See avaldab security.txt faili ja lihtsa koordineeritud avalikustamise poliitika, seejärel avab tagasihoidliku veapreemia avalikul platvormil, kui toode stabiliseerub, makstes päris teadlastele päris vigade eest. Enne oma esimese ettevõttekliendi allkirjastamist tellib see hea mainega firmalt rakenduse halli kasti läbiviimistesti, jälgib iga leidu sulgemiseni oma tavalises probleemijälgijas ja maksab uuesti testimise eest, et parandusi kinnitada. See kihistatud lähenemine annab usutava turbekatvuse kuluga, mida idufirma suudab kanda, ja läbiviimistesti aruandest saab tõend, mida saab jagada kliendi hoolsuskontrolli ajal.

**Suurettevõte.** Rahvusvaheline jaemüüja, mis töötleb kaardimakseid, peab täitma PCI DSS-i, mis nõuab nii sisemist kui ka välist läbiviimistestimist vähemalt kord aastas ja pärast olulisi muudatusi, pluss segmenteerimise testimist tõestamaks, et kaardiomaniku keskkond on isoleeritud. See käitab pidevat skannimist tuhandete varade üle, tellib sõltumatuid väliseid läbiviimistestid standardi täitmiseks ja hoiab sisemist punast meeskonda, mis viib läbi eeldatud rikkumise harjutusi, mis põhinevad MITRE ATT&CK-il jaemüüki teadaolevalt sihtivate ohuosaliste vastu. Punane meeskond töötab tihedalt peatüki 4.4 turbeoperatsioonide funktsiooniga: iga tuvastamata võte muutub tuvastusinseneeria pileteks ja kvartaalsed lilla meeskonna seansid häälestavad hoiatusi. Parandamist jälgitakse riskipõhiste tähtaegadega ja kogu programm toodab auditi tõendeid, mida peatüki 4.6 vastavus nõuab.

**Riigisektor.** Riiklik amet, mis käitab kodanike toetussüsteeme, seisab silmitsi rahvusriigi vastastega ja avaliku mandaadiga kaitsta tundlikke isikuandmeid. See hoiab haavatavuste avalikustamise poliitikat kõigil avalikel süsteemidel, nagu valitsuse direktiivid üha enam nõuavad, andes teadlastele turvalise kanali vigadest teatamiseks. Sõltumatud kolmanda osapoole hindajad viivad läbi läbiviimistestid osana volitusprotsessist enne mis tahes süsteemi käivitamist ja pidev seire sisaldab pidevat skannimist. Amet käitab vastase jäljendamist, mis on modelleeritud konkreetsetele ohurühmadele, mida selle luurepartnerid lipustavad, ja regulaarsed lauaharjutused harjutavad intsidendile reageerimist ja õiguslikku koordineerimist, mida päris rikkumine nõuaks. Leiud toidavad ametlikku parandusprogrammi kohustuslike ajakavadega ja uuesti testimine on eeltingimus süsteemi tegutsemisloa hoidmiseks.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Ründava turbe tulu on rikkumine, mida te ei kannatanud. Tõsine andmerikkumine maksab miljoneid otseses reageerimises, regulatiivsetes trahvides, õiguslikus vastutuses, kliendivoolavuses ja mainekahjus ning kõige kallim tegur on see, kui kaua sissetung tuvastamata jääb. Punane ja lilla meeskond ründavad seda numbrit otse, vähendades vahet kompromiteerimise ja tuvastamise vahel. Läbiviimistest, mis leiab ärakasutatava tee teie kliendiandmebaasini, parandatud enne, kui ründaja selle leiab, tasub kogu programmi mitu korda ära ühes välditud intsidendis.

On ka kõvasid ajureid. PCI DSS kohustab läbiviimistestimist igaühele, kes käsitleb kaardiandmeid. Raamistikud ja riigi volitusrežiimid nõuavad sõltumatut hindamist enne tegevust ja selle ajal. Ettevõttekliendid nõuavad hiljutisi läbiviimistesti aruandeid lepingute tingimusena. Neil juhtudel ei ole testimine valikuline ja küsimus on ainult, kas te ammutate päris turbeväärtust rahast, mille peate niikuinii kulutama.

Omamise kogukulu hõlmab enamat kui töötasu. Eelarvestage sisemise meeskonna tööriistu ja isikkoosseisu, kui selle ehitate, veapreemia triaažikoormust ja eelkõige parandustööd, mida leiud genereerivad, kus päris kulu maandub. Programm, mis tellib teste, kuid alarahastab parandamist, on halvim mõlemast maailmast: see maksab halbade uudiste eest ja siis maksab uuesti, kui ignoreeritud leidu ära kasutatakse. Juhtumi esitamiseks juhtkonnale siduge testimine mõõdikutega, mida nad jälgivad: keskmine tuvastamise aeg, keskmine parandamise aeg, suletud auditileiud ja riski vähenemine teie kõige kriitilisematel varadel.

## Antimustrid ja lõksud

- **Skannimine ümbernimetatud:** haavatavuste skannimise müümine läbiviimistestina, tööriista väljundi esitamine ilma inimliku valideerimise või ärakasutusahelate aheldamiseta.
- **Aruanne ja unustamine:** tulemi käsitlemine eesmärgina, leidude kausta panemine ja parandamise või uuesti testimise mitte jälgimine.
- **Piiritlemine läbimiseks:** töö kitsendamine nii, et süsteemid, mis kõige tõenäolisemalt ebaõnnestuvad, on mugavalt piiridest väljas, andes puhta aruande, mis ei tähenda midagi.
- **Punane meeskond kui tulemustabel:** vastandlik meeskond, mis kogub võtteid ja tähistab võite, selle asemel et kaitsjaid paremaks teha.
- **Ebaküpse sinise meeskonna salajane testimine:** salajase punase meeskonna käitamine enne, kui teil on mingit tuvastusvõimet, nii et harjutus tõestab ainult seda, mida te juba teadsite.
- **Volituse puudumine või ebamäärane ulatus:** töö alustamine ilma kirjaliku loata või ulatuse libisemine süsteemidesse, mida te ei oma, kutsudes esile õigusliku katastroofi.
- **Perimeetri obsessioon:** ainult välise serva testimine, ignoreerides eeldatud rikkumise reaalsust, et ründajad alustavad seest.
- **Avalikustamiskanali eiramine:** turvalise viisi puudumine, kuidas välised teadlased saaksid vigadest teatada, nii et nad avaldavad avalikult või müüvad.
- **Teatrimõõdikud:** leitud haavatavuste lugemine, mitte vähendatud riski, parandatud tuvastust ja lühenenud parandamise aega.

## Küpsusmudel

- **Tase 1, algatamine:** Testimine on aeg-ajalt ja reaktiivne, sageli üksainus iga-aastane läbiviimistest märkeruudu täitmiseks või käivitatud alles pärast intsidenti. Aruanded pannakse kausta vähese järeltegevusega, parandamine on jälgimata, avalikustamiskanalit pole ning päris sissetungi tuvastamine on testimata ja tõenäoliselt puudub.
- **Tase 2, arendamine:** Haavatavuste skannimine ja läbiviimistestimine eksisteerivad, kuid on meeskondade vahel ebajärjekindlad, mõned rühmad skannivad pidevalt ja teised üldse mitte. Leiud jäädvustatakse kuhugi, kuigi omanikud ja tähtajad on lünklikud, uuesti testimine on ad hoc ning koordineeritud avalikustamise kanal võib mõne süsteemi jaoks olemas olla, kuid mitte kogu vara jaoks.
- **Tase 3, standardimine:** Ründav testimine on dokumenteeritud programm, mis on kogu organisatsioonis jõustatud, mitte sündmus. Skannimine töötab pidevalt ajastatud läbiviimistestide all, mis tellitakse määratletud rütmiga ja pärast suuri muudatusi, kaasatuse reeglid ja volitus on standardpraktika, iga leid jälgitakse sulgemiseni omaniku ja riskipõhise tähtajaga, uuesti testimine on kohustuslik ning koordineeritud avalikustamise poliitika katab kõik avalikud süsteemid.
- **Tase 4, juhtimine:** Programmi mõõdetakse ja kontrollitakse lähtetasemete vastu. Jälgite keskmist tuvastamise aega ja keskmist parandamise aega, punase meeskonna võtete protsenti, mis tootsid signaali, tuvastuskatvust MITRE ATT&CK võtete suhtes, mis on teie sektoriga seotud, leidude kordumise määrasid ja avalikustamise vastamisaegu ning hoiate iga mõõdikut sihi vastu ja tegutsete, kui see triivib. Eeldatud rikkumise harjutused ja vastase jäljendamine on rutiin, punane meeskond tegutseb pidevalt, leiud toidavad tuvastusinseneeriat ning jätka-või-peata otsused põhinevad tõenditel, mitte arvamusel.
- **Tase 5, orkestreerimine:** Punane ja lilla meeskond on lõimitud üle organisatsiooni ja kohanduvad. Iga võte kaardistub testitud tuvastusele, vastase jäljendamine jälgib konkreetseid ohuosalisi, kes teie sektorit praegu sihivad, kui luure nihkub, ning programm täiustab pidevalt oma ulatust, võtteid ja mõõdikuid, kui õpib. Ründav testimine, turbeoperatsioonid, tuvastusinseneeria ja intsidendile reageerimine töötavad ühe ringina, mis mõõdetavalt vähendab vahet kompromiteerimise ja tuvastamise vahel aja jooksul.

## Arutelumõtted

1. Kui päris ründaja saaks täna tavatöötaja tugipunkti, kui kaugele nad jõuaksid enne, kui keegi märkab, ja kuidas te seda teate?
2. Millised teie viimastest töödest olid tõeliselt realistlikud ja millised olid piiritletud nii, et tõenäolised ebaõnnestumised olid mugavalt piiridest väljas?
3. Mitu teie eelmise testi leidu on endiselt lahti ja mida see ütleb selle kohta, kas testimine või parandamine on teie päris kitsaskoht?
4. Kas välistel teadlastel on turvaline ilmne viis haavatavusest teatada ja mis juhtub, kui aruanne saabub?
5. Millal teie intsidendile reageerijad viimati rikkumist paberil harjutasid ja kas lauaharjutus tõi esile lüngad, mille tehnilised testid maha jätsid?
6. Kas mõõdate leitud haavatavusi või mõõdate parandatud tuvastust ja vähendatud riski?

## Põhijäreldused

- Ründav turve on spekter: skannimine leiab teadaolevaid vigu, läbiviimistestimine tõestab ärakasutatavust ja punane meeskond testib tuvastamist ning reageerimist. Sobitage töö küsimusega.
- Kirjalik volitus ja selged kaasatuse reeglid on joon turbetestimise ja kuriteo vahel; ärge neid kunagi vahele jätke, eriti süsteemidel, mida te täielikult ei oma.
- Väärtus on parandamises ja uuesti testimises, mitte aruandes. Jälgige iga leidu omaniku, riskipõhise tähtaja ja kinnitatud paranduse abil.
- Punane meeskond on olemas selleks, et muuta sinine meeskond paremaks. Suunake leiud tuvastusinseneeriasse, eelistage lillat meeskonda ja eeldatud rikkumise harjutusi ning põhjendage kampaaniaid päris vastase võtetega MITRE ATT&CK kaudu.
- Mõõtke tuvastamist ja reageerimist, mitte ainult haavatavuste arvu, ning hoiduge töödest, mis on piiritletud läbimiseks ja annavad mugavust ilma turvalisuseta.

## Viited ja lisalugemine

- Georgia Weidman, *Penetration Testing: A Hands-On Introduction to Hacking*
- Peter Kim, *The Hacker Playbook 3: Practical Guide to Penetration Testing*
- Jim O'Gorman, Devon Kearns ja Mati Aharoni, *Metasploit: The Penetration Tester's Guide*
- Joe Vest ja James Tubberville, *Red Team Development and Operations: A Practical Guide*
- MITRE, *MITRE ATT&CK* framework and knowledge base
- Payment Card Industry Security Standards Council, *PCI DSS Requirements and Testing Procedures* ja *Penetration Testing Guidance*
- National Institute of Standards and Technology, *NIST SP 800-115: Technical Guide to Information Security Testing and Assessment*
- Dafydd Stuttard ja Marcus Pinto, *The Web Application Hacker's Handbook*
