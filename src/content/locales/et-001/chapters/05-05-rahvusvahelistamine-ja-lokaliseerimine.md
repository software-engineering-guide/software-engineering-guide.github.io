# 5.5 Rahvusvahelistamine ja lokaliseerimine

## Ülevaade ja motivatsioon

[Rahvusvahelistamine](https://en.wikipedia.org/wiki/Internationalization_and_localization) (i18n) on inseneritöö, mis ehitab tarkvara nii, et seda saab kohandada mis tahes keelele, piirkonnale ja kultuurile ilma koodi muutmata. Lokaliseerimine (l10n) on töö, mis järgneb: toote tegelik kohandamine konkreetsele lokaadile teksti tõlkimise, kuupäevade ja numbrite vormindamise, paigutuse kohandamise ja kultuuriliste ootuste arvestamisega. Need kaks on erinevad. Rahvusvahelistamine tehakse üks kord, arhitektuuris. Lokaliseerimine tehakse palju kordi, sisus. Saage arhitektuur ette õigeks ja iga lokaliseerimine on odav. Saage see valesti ja igaühest saab valulik veaohtlik järelpaigaldus.

Suurte meeskondade jaoks on i18n alusarhitektuuri otsus. See puudutab iga kihti: andmete salvestamist, stringide käsitlemist, paigutust ja sisutorustikke. Kui te ei kehtesta seda vara ja ei jõusta jagatud teekide ning lint-reeglitega, kodeerivad meeskonnad inglise stringe kõvasti, ühendavad tõlgitud fragmente ja eeldavad ladina kirja. See võlg tuleb lahti harutada enne, kui toode saab siseneda ühelegi uuele turule. Jagatud i18n raamistik ja lokaliseerimise töövoog lasevad kümnetel meeskondadel tarnida toodet paljudes keeltes, ilma et igaüks leiutaks torustiku uuesti.

Ettevõtte ja riigi asjakohasus on otsene. Rahvusvahelised ettevõtted peavad teenindama kliente ja töötajaid üle riikide, keelte ja regulatiivsete režiimide. Valitsused peavad teenindama keeleliselt mitmekesiseid populatsioone. Paljud riigid on ametlikult mitmekeelsed ja paljud on seadusega kohustatud pakkuma teenuseid mitmes keeles, sealhulgas [paremalt vasakule](https://en.wikipedia.org/wiki/Bidirectional_text) kirjutatavates kirjades ning põlisrahvaste või vähemuskeeltes. Avalike teenuste jaoks on keelepääs õigluse ja õiguse küsimus: kodanik, kes ei oska ainsat saadaolevat keelt lugeda, on teenusest tegelikult ilma jäetud.

## Põhiprintsiibid

- Rahvusvahelistage arhitektuur üks kord; lokaliseerige sisu palju kordi.
- Ärge iial kodeerige kasutajale nähtavat teksti kõvasti; viige kõik stringid hallatud ressurssidesse.
- Kasutage [Unicode'i](https://en.wikipedia.org/wiki/Unicode) (UTF-8) kõikjal; eeldage, et tekst võib olla mis tahes kirjas.
- Ärge iial ühendage tõlgitud fragmente; grammatika ja sõnajärg erinevad keelte vahel.
- Planeerige teksti laienemist, paremalt vasakule kirju ning keerukaid mitmuse- ja soo reegleid.
- Vormindage kuupäevi, numbreid, valuutasid ja nimesid lokaadi, mitte koodi järgi.
- Eraldage tõlgitav sisu koodist, et tõlkijad ei puuduta iial lähtekoodi.
- Lokaliseerimine on kultuuriline, mitte ainult keeleline: värvid, pildid ja näited loevad.

## Soovitused

### Ehitage usaldusväärne rahvusvahelistamise arhitektuur

Salvestage ja töödelge kogu teksti Unicode'ina (UTF-8) otsast lõpuni (andmebaas, API-d ja UI), et iga kiri oleks esitatav. Viige iga kasutajale nähtav string ressursifailidesse või sõnumikataloogi, mis on võtmega identifikaatori järgi, mitte iial koodi ega märgistusse põimitud. Esitage lokaat keele pluss piirkonnana (ja kirjana, kus vaja), et saaksite eristada näiteks ühe keele variante üle riikide. Hoidke vormindusloogika hästi testitud rahvusvahelistamise teegis, mitte kirjutage kuupäeva, numbri ja valuuta vormindust ise. Salvestage andmeid neutraalsetes üheselt mõistetavates vormides (UTC ajatemplid, ISO riigi- ja valuutakoodid, baasühikud) ja vormindage ainult esituskihis.

### Käsitlege keele keerukust õigesti

Ärge eeldage teksti pikkust; jätke helde ruum, sest tõlked on tavaliselt palju pikemad kui inglise keeles, ja kavandage paigutused, mis voolavad ümber, mitte ei kärbi ega kattu. Toetage kahesuunalisi (paremalt vasakule) kirju, kasutades loogilisi, mitte füüsilisi paigutusomadusi, ja peegeldades liidest, kus see on sobiv. Kasutage lokaadi mitmuse reegleid oma i18n teegi kaudu (keeltel on ühest kuuni mitmuse vormi) naiivse ainsuse/mitmuse loogika asemel. Käsitlege sugu ja grammatilist kooskõla, kus keel seda nõuab. Ärge iial ehitage lauseid ühendamisega; kasutage täielikke parameetriseeritud sõnumimalle, et tõlkijad kontrolliksid sõnajärge.

### Looge lokaliseerimise töövoog ja tõlkehaldus

Käsitlege lokaliseerimist pideva torustikuna, mitte väljalaskeeelse partiina. Eraldage stringid automaatselt, saatke need [tõlkehaldussüsteemi](https://en.wikipedia.org/wiki/Translation_management_system) ja tõmmake valmis tõlked tagasi, ideaalis CI-ga integreeritult, et uued stringid märgitakse ja lokaliseeritud versioonid püsivad sünkroonis. Andke tõlkijatele kontekst: ekraanipildid, kirjeldused, märgipiirangud ning sõnastik ja stiilijuht keele kohta, et terminoloogia ja toon püsiksid järjepidevana. Kasutage [tõlkemälu](https://en.wikipedia.org/wiki/Translation_memory), et varasemat tööd taaskasutada ja kulu vähendada. Otsustage tahtlikult, kus [masintõlge](https://en.wikipedia.org/wiki/Machine_translation) on vastuvõetav (madala riskiga, suure mahuga sisu) ja kus on nõutud inimtõlge ja ülevaatus (õiguslik, meditsiiniline, ohutus, brändi jaoks kriitiline). [Pseudolokaliseerige](https://en.wikipedia.org/wiki/Pseudolocalization) vara, asendades stringid pikendatud aktsendiga kohatäidetega, et tabada kõvasti kodeeritud stringe, kärpimist ja kodeerimisvigu enne päris tõlke algust.

### Lokaliseerige vorminguid, kultuuri ja sisu, mitte ainult sõnu

Vormindage kuupäevi, kellaaegu, numbreid, valuutasid, aadresse, telefoninumbreid ja nimesid lokaadi järgi, austades kohalikke konventsioone (kuupäevajärjekord, kümnend- ja grupeerimiseraldajad, valuuta paigutus, nimejärjekord). Kohandage pildid, ikoonid, värvid, näited ja metafoorid kohaliku kultuurilise tähendusega, sest sümbolitel ja värvidel on kultuuriti erinevad konnotatsioonid. Arvestage kohalike õiguslike ja regulatiivsete sisuerinevustega. Eristage globaalset järjepidevust (bränd, põhifunktsionaalsus) regionaalsest kohandamisest (sisu, näited, vastavus) ja otsustage selgesõnaliselt, millised elemendid on fikseeritud ja millised paindlikud.

### Valitsege i18n-i kui jagatud taristut

Pakkuge jagatud i18n teeki, stringide väljaviimise lint-reegleid ja standardset lokaadi lahendamise mehhanismi, et meeskonnad ei saaks kogemata teksti kõvasti kodeerida. Looge lokaliseerimistorustiku ja sõnastike omand. Testige mitmes lokaadis CI-s, sealhulgas paremalt vasakule lokaadis ja pika teksti pseudolokaadis, et regressioonid tabataks automaatselt.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| Rahvusvahelistage esimesest päevast | Odav turuletulek hiljem, pole järelpaigaldust | Ettetööna kulu, isegi enne teise lokaadi vajadust |
| Järelpaigaldage i18n hiljem | Lükkab kulu edasi, kui globaalne vajadus on ebakindel | Väga kallis ja riskantne kõvasti kodeeritud eelduste lahti harutamine |
| Inimtõlge | Kõrge kvaliteet, kultuuriliselt täpne | Aeglasem ja kulukam |
| Masintõlge | Kiire, odav, skaleerub tohutule mahule | Kvaliteedi ja täpsuse risk; ei sobi kõrge panusega sisule |
| Pidev lokaliseerimistorustik | Lokaadid püsivad sünkroonis, pole käivituse kiirustamist | Tööriistade ja protsessi investeering |
| Sügav kultuuriline kohandamine piirkonna kaupa | Parem kohalik sobivus ja usaldus | Rohkem sisuvariante ehitada ja hooldada |

Keskne kompromiss on, millal rahvusvahelistamisse investeerida. I18n järelpaigaldamine tootesse, mis on täis kõvasti kodeeritud, ühendatud, ladina kirja eeldavat koodi, on üks kallimaid tehnilise võla tagasimaksmise vorme. Mis tahes organisatsiooni jaoks, millel on usutavad rahvusvahelised või mitmekeelsed ambitsioonid, mis hõlmab sisuliselt kõiki suuri ettevõtteid ja mitmekeelseid valitsusi, on arhitektuuri varane rahvusvahelistamine palju odavam kui järelpaigaldus, kuigi tasu on edasi lükatud.

## Küsimused meeskonnaga arutamiseks

1. **Kas jõustame stringide väljaviimist lint-reeglitega ja kas pseudolokaliseerimine töötab CI-s enne mis tahes päris tõlget?** Võlg, mis teeb rahvusvahelistamise kalliks (kõvasti kodeeritud inglise stringid, ühendatud lausefragmendid, ladina kirja eeldused), kogunevad vaikselt, kui tööriistad seda kommiitimisel ei peata. Lint-reeglid, mis lipustavad kõvasti kodeeritud kasutajateksti, pluss pika teksti aktsendiga pseudolokaat CI-s tabavad kärpimist, kattumist ja kodeerimisvigu, kui need on odavad parandada. See on see, mis lubab kümnetel meeskondadel tarnida ühte toodet paljudes keeltes, ilma et igaüks leiutaks torustiku uuesti või harutaks eeldusi hiljem tähtaja all lahti. Tooge otsing kõvasti kodeeritud stringide jaoks ja küsige, kas mõni meeskond võiks täna kogemata ühe tarnida. Kui miski torustikus seda ei tabaks, on see lünk, mis tuleb esmalt sulgeda.

2. **Kus me salvestame kanoonilisi andmeid ja kas vormindamine on piiratud esituskihiga?** Ajatemplite salvestamine UTC-na, riikide ja valuutade ISO-koodidena ning summade baasühikutes tähendab, et iga lokaat saab need servas õigesti vormindada, samas kui andmekihti küpsetatud vormindusloogika toodab vigu, mida on valus lahti harutada. Leppige kokku, et kuupäevi, numbreid, valuutasid, aadresse ja nimesid vormindatakse ainult esituses, hästi testitud teegi kaudu, mitte käsitsi kirjutatud koodiga. See loeb rahvusvaheliste ettevõtete ja mitmekeelsete valitsuste jaoks, kus kodanik peab nägema õiget kuupäevajärjekorda, kümnenderaldajaid ja nimejärjekorda oma konventsioonis. Tooge näide väärtusest, mida teie süsteem salvestab juba vormindatuna, ja jälgige, mis läheb katki, kui uus lokaat vajab seda teisiti. Kui andmed ja esitus on põimunud, otsustage, kuidas te need enne lokaatide lisamist lahti harute.

3. **Kus täpselt on masintõlge vastuvõetav ja kuidas hoitakse meie lokaliseerimistorustik pidevana, mitte partiipõhisena?** Masintõlge on kiire ja odav madala riskiga suure mahuga sisu jaoks, kuid ei sobi õigusliku, meditsiinilise, ohutus- või brändi jaoks kriitilise teksti jaoks, kus väärtõlge põhjustab päris kahju, seega peab piir olema selgesõnaline poliitika, mitte meeskonnapõhine oletus. Sama moodi garanteerib lokaliseerimise käsitlemine väljalaskeeelse partiina tõlkekiirustamise, samal ajal kui stringide automaatne eraldamine ja sünkroniseerimine tõlkehaldussüsteemi kaudu hoiab iga lokaadi ajakohasena. Otsustage, kes omab torustikku, sõnastikke ja inimülevaatuse väravat kõrge panusega stringide jaoks. Tooge hiljutine väljalase ja küsige, kui kaua selle uued stringid igas keeles ilmumiseks aega võtsid. Kui lokaadid triivivad väljalasete vahel sünkroonist välja, on teie torustik varjatud partiipõhine.

4. **Kas testime paremalt vasakule lokaati ja pika teksti pseudolokaati automaatselt või eeldame vaikselt ladina kirju ja inglise pikkusega paigutusi?** Kahesuunaline (paremalt vasakule) tugi ja teksti laienemine on eeldused, mis uuel turul kõige nähtavamalt katki lähevad: peegeldamata peegeldatud liidesed ja nupud, mis kärbivad, kui saksa või soome keel jookseb nelikümmend protsenti pikemaks kui inglise. Konkureeriv tõmme on kiirus, sest loogilistele, mitte füüsilistele paigutusomadustele ehitamine ja aktsendiga pseudolokaadi ühendamine pideva integreerimisega (CI) maksab vaeva enne, kui ükski päris klient seda vajab. Tooge ekraanipilt oma kõige hõivatumatest ekraanidest, mis on renderdatud paremalt vasakule lokaadis ja pikendatud pseudolokaadis, ning lugege kokku kattuvused, kärbitud sildid ja kinni jäänud nooled. Rahvusvahelise ettevõtte või valitsuse jaoks, mis on seaduslikult kohustatud teenindama paremalt vasakule või vähemuskeelt, ei ole paigutus, mis ei suuda peegeldada, kosmeetiline viga, vaid turg või seadusjärgne kohustus, mida te ei saa ilma ümberehituseta täita.

5. **Millised osad tootest on globaalselt fikseeritud ja millised paindlikud piirkonna järgi ning kellel on volitus otsustada?** Lokaliseerimine on kultuuriline, mitte ainult keeleline, nii et värvid, pildid, näited, auväärsused ja isegi pakutavad funktsioonid võivad turu järgi erineda, kuid iga lubatud regionaalne variant on veel üks artefakt, mida ehitada, tõlkida, üle vaadata ja hooldada igavesti. Pinge on kohaliku sobivuse, mis loob usaldust ja konversiooni, ning järjepidevuse vahel, mis hoiab brändi sidusana ja hoolduskoormuse piiratuna. Tooge konkreetne nimekiri sellest, mida pakutud uus lokaat tõlgitud stringidest kaugemale muudaks, ja hinnake iga variandi pidev hooldus, mitte ainult selle esimene ehitus. Suures ettevõttes vajab see otsus nimetatud omanikku, et regionaalsed meeskonnad ei saaks toodet ad hoc hargnema panna, ja riigis peab see austama õiguslikke ja ligipääsetavuse sisureegleid, mis jurisdiktsiooniti erinevad ja pole valikulised.

6. **Millistele lokaatidele me tegelikult pühendume, kuidas hoiame terminoloogia nende vahel järjepidevana ja millised tõendid seda nimekirja juhivad?** Keele lisamist on lihtne lubada ja kallis säilitada, sest igaüks vajab sõnastikku, stiilijuhti, inimülevaatust kõrge panusega stringidele ning õiget mitmuse ja soo käsitlust, mida naiivne ainsuse-või-mitmuse loogika enamikus keeltes valesti teeb. Konkureerivad kaalutlused on ulatus versus kulu: halvasti teenindatud turg või populatsioon võib olla hullem kui üldse mitte teenindatu. Tooge iga kandidaatlokaadi taga olev populatsioon või tulu, mitmuse reegli ja vormindamise katvus, mida teie teek selle jaoks pakub, ja kes selle sõnastikku omab. Rahvusvahelise ettevõtte jaoks on ajendiks adresseeritav turg ja toe kulu keele kohta, samas kui valitsuse jaoks on see õiguslik keelepääsu kohustus ja õiglus, mida kvantifitseerib elanike arv, kes saavad tehinguid teha ainult selles keeles.

## Sektori vaade

**Idufirma.** Tehke odavad arhitektuurivalikud esimesel päeval ja peatuge seal: UTF-8 otsast lõpuni, iga kasutajale nähtav string sõnumikataloogis ning kuupäevad, numbrid ja valuutad vormindatud lokaaditeadliku teegi kaudu. Need ei maksa peaaegu midagi, kuni tarnite ühes keeles, ja säästavad ümberkirjutuse, kui teie esimene suur klient soovib teist. Ärge püstitage tõlketorustikku ega toetage lokaate, mille eest keegi veel ei maksa; hoidke uks lahti, mitte kogu maja sisustatud.

**Väikeettevõte.** Ilma rahvusvahelistamise spetsialisti ja kitsa eelarvega toetuge oma raamistikus juba olevatele i18n funktsioonidele ja hostitud tõlkehalduse teenusele, mitte ehitage ise torustikke. Kasutage masintõlget madala riskiga suure mahuga sisu jaoks ja makske inimtõlke eest ainult seal, kus viga läheks maksma kliendi või rikuks reegleid, nagu õiguslik, ohutus- või arvelduse tekst. Pühenduge lokaadile ainult siis, kui konkreetne turg selgelt õigustab pidevat tõlke- ja ülevaatuskulu.

**Suurettevõte.** Probleem on valitsemine üle paljude meeskondade: jagatud i18n teek, lint-reeglid, mis lükkavad tagasi kõvasti kodeeritud stringid, pidev lokaliseerimistorustik tõlkemälu ja keelekohaste sõnastikega ning mitme lokaadi CI, mis sisaldab paremalt vasakule ja pika teksti pseudolokaati. Käitage lokaliseerimist jagatud taristuna selge omanikuga, et rühmad lõpetaksid torustiku taasleiutamise või sünkroonist välja triivimise. Mõõtke keelekatvust, lokaliseerimise kvaliteeti ja uue lokaadi käivitamise aega ning hallake lokaadiportfelli nende numbrite vastu, mitte käivitage turge ad hoc.

**Riigisektor.** Keelepääs on sageli õiguslik kohustus, hõlmates ametlikke keeli, paremalt vasakule kirju ning põlisrahvaste või vähemuskeeli, nii et läbipaistvus ja õiglus kujundavad iga valiku. Ehitage jagatud i18n raamistik ja tõlketöövoog üle asutuste, nõudke inimülevaatust õigusliku ja ohutusterminoloogia jaoks ning avaldage sõnastikud, et terminid püsiksid teenuste vahel järjepidevad. Hanked peaksid nõudma lepingutes lokaadi, paremalt vasakule ja ligipääsetavuse tuge ning igas keeles teenindatud populatsioon on mõõdik, mis õigustab kulutust avalikkuse ees.

## Näited

**Idufirma.** Väike idufirma, mis tarnis ainult inglise keeles, tegi esimesel päeval siiski mõned odavad arhitektuurivalikud: UTF-8 kõikjal, iga kasutajale nähtav string tõmmatud sõnumikataloogi kõvasti kodeerimise asemel ning kuupäevad ja valuutad vormindatud lokaaditeadliku teegi kaudu. See maksis neile peaaegu mitte midagi, kuni neil oli üks keel. Aasta hiljem, kui nende suurim väljavaade palus prantsuse ja saksa versiooni, oli nende lokaatide lisamine enamasti töövõtjale antud tõlkeharjutus, mitte ümberkirjutus, ja nad sulgesid tehingu nädalatega, mitte ei lükanud seda edasi kvartaliks inseneeriatööks.

**Suurettevõte.** Ülemaailmne e-kaubanduse ettevõte rahvusvahelistas oma platvormi vara: UTF-8 kõikjal, väljaviidud stringid, lokaaditeadlik vormindusteek ning pidev lokaliseerimistorustik tõlkemälu ja keelekohaste sõnastikega. Uuele turule sisenemine sai suures osas sisuharjutuseks (tõlgi, vaata üle, kohanda pildid), mitte inseneriprojektiks, lastes ettevõttel käivitada uusi lokaate nädalatega. Loogilistele paigutusomadustele ehitatud paremalt vasakule tugi tähendas, et araabia ja heebrea turud nõudsid vähe uut UI-tööd.

**Riigisektor.** Riigivalitsus, mis oli seaduslikult kohustatud pakkuma teenuseid mitmes ametlikus keeles, sealhulgas paremalt vasakule kirjas ja vähemuskeeltes, ehitas jagatud i18n raamistiku ja tõlketöövoo, mida kasutati üle asutuste. Pseudolokaliseerimine CI-s tabas kõvasti kodeeritud stringe ja kärpimist enne käivitamist; jagatud sõnastik hoidis õigusterminoloogia teenuste ja keelte vahel järjepidevana. Kodanikud saavad lõpetada maksu-, tervise- ja toetustehinguid oma keeles õige kuupäeva, numbri ja nime vormindusega, täites keelepääsu seaduse ning parandades õiglust mittevähemuskeeli kõnelejatele.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Rahvusvahelistamise ROI on turu juurdepääs ja kiirus. Hästi rahvusvahelistatud toode saab siseneda uutesse riikidesse ja keeleturgudele kiiresti ja odavalt, muutes iga uue lokaadi järkjärguliseks tuluks või kodanikuulatuseks, mitte suureks projektiks. Lokaliseerimise kvaliteet juhib konversiooni, usaldust ja toe kulu igal turul: kasutajad teevad rohkem tehinguid ja võtavad toega vähem ühendust, kui toode räägib nende keelt õigesti ja austab nende konventsioone.

TCO osas on kasutuselevõtu kulu rahvusvahelistamiseks vajalik ettetööna inseneeria pluss pidev tõlke- ja torustikukulu. Mittekasutuselevõtu kulu on kallis järelpaigaldus: kõvasti kodeeritud stringide, ühendamise, kodeerimisvigade ja paigutuseelduste lahti harutamine üle kogu koodibaasi, sageli turu või õigusnõudega määratud tähtaja all. Halval lokaliseerimisel on ka varjatud kulud: kaotatud müük halvasti teenindatud turgudel, segaste vormingute toekoormus ning õiguslik või mainekahju valesti tõlgitud kõrge panusega sisust. Pidev lokaliseerimine väldib kalleid väljalaskeeelseid tõlkekiirustamisi.

Juhtumi esitamiseks juhtkonnale raamistage rahvusvahelistamist kui optsiooni tulevastele turgudele. See on tagasihoidlik ettetööna investeering, mis langetab dramaatiliselt iga tulevase turule sisenemise kulu ja aega. Riigi jaoks on ajendiks õiguslik keelepääsu kohustus ja õiglus, mida kvantifitseerib igas keeles teenindatud populatsioon.

## Antimustrid ja lõksud

- **Kõvasti kodeeritud stringid**: kasutajatekst, mis on koodi sisse küpsetatud, sundides lokaadipõhiseid koodimuudatusi.
- **Stringide ühendamine**: lausete ehitamine fragmentidest, mis rikub grammatikat ja sõnajärge.
- **Mitte-Unicode'i eeldused**: kodeerimisvead, [mojibake](https://en.wikipedia.org/wiki/Mojibake) (segiläinud märgikodeeringutest tingitud moonutatud tekst) ja võimetus kirju esitada.
- **Inglise teksti pikkuse eeldamine**: paigutused, mis tõlkimisel kärbivad või kattuvad.
- **Paremalt vasakule eiramine**: füüsilise vasak/parem paigutuse kasutamine, mis ei suuda peegeldada.
- **Naiivne mitmuse käsitlus**: ainsuse/mitmuse loogika, mis on enamikus keeltes vale.
- **Lokaadi suhtes pime vormindus**: kõvasti kodeeritud kuupäeva, numbri ja valuuta vormingud.
- **Tõlkimine ilma kontekstita**: tõlkijad arvavad tähendust, tekitades vigu.
- **Partiipõhine viimase hetke lokaliseerimine**: väljalaskeeelne kiirustamine pideva torustiku asemel.
- **Kultuuriline tooni kurtus**: pildid, värvid või näited, mis kohapeal solvavad või segadusse ajavad.

## Küpsusmudel

**Tase 1: algatamine.** Üks keel, kõvasti kodeeritud stringid, mitte-Unicode'i eeldused ja ühendamisega ehitatud tekst. Rahvusvahelistamine on reaktiivne: iga uus lokaat tähendab koodi muutmist ning kodeerimis- ja paigutusvead leitakse kogemata tootmises.

**Tase 2: arendamine.** Mõned stringid on välja viidud ja Unicode'i kasutatakse kohati, kuid praktika on meeskondade vahel ebajärjekindel. Lokaliseerimine on käsitsi, partiipõhine, väljalaskeeelne pingutus ning vormindust, mitmuse käsitlust ja paremalt vasakule tuge käsitletakse erinevalt (või üldse mitte) meeskonnast meeskonda.

**Tase 3: standardimine.** Jagatud i18n arhitektuur ja lokaaditeadlik vormindusteek on dokumenteeritud jõustatud standard kogu organisatsioonis. Stringide väljaviimist kontrollivad lint-reeglid, tõlkehaldussüsteem ja pidev torustik on paigas sõnastike ja tõlkemäluga ning pseudolokaliseerimine pluss mitme lokaadi testimine (sealhulgas paremalt vasakule ja pika teksti lokaat) töötab CI-s.

**Tase 4: juhtimine.** Lokaliseerimisprogrammi mõõdetakse ja kontrollitakse lähtetasemete vastu. Meeskonnad jälgivad keelekatvust, lokaliseerimise kvaliteeti ja veamäärasid, stringide sünkroonimise viivitust kommiidist tõlgitud väljalaskeni, väljalase kohta tabatud kärpimis- ja paremalt vasakule renderdusvigu, tõlkekulu lokaadi kohta ja uue lokaadi käivitamise aega ning need mõõdikud väravdavad väljalaseid ja juhivad, kuhu investeerida inimülevaatust versus masintõlget.

**Tase 5: orkestreerimine.** Rahvusvahelistamist ja lokaliseerimist parandatakse pidevalt ja need on lõimitud üle organisatsiooni. Lokaliseerimine on pidev, masin- ja inimtõlget valitakse tahtlikult sisuklassi kaupa ja kultuuriline kohandamine on süstemaatiline. Organisatsioon lisab, pensionile saadab ja piiritleb lokaate ümber vastusena turu- ja õiglustõenditele ning uued lokaadid käivituvad kiiresti kõrge kvaliteediga ilma järelpaigalduseta.

## Arutelumõtted

- Kui vara peaks toode rahvusvahelistuma, kui rahvusvaheline nõudlus on ebakindel?
- Kus on masintõlge vastuvõetav ja kus peavad inimesed üle vaatama?
- Kuidas hoida terminoloogia järjepidevana üle paljude keelte ja meeskondade?
- Kui palju regionaalset kultuurilist kohandamist on lisatud variandihoolduse väärt?
- Kuidas tuleks paremalt vasakule ja vähemuskeelte tuge prioriseerida ja testida?
- Kuidas anda tõlkijatele piisavalt konteksti torustikku aeglustamata?

## Põhijäreldused

- Rahvusvahelistage arhitektuur üks kord; lokaliseerige sisu palju kordi.
- Kasutage Unicode'i kõikjal, viige kõik stringid välja ja ärge iial ühendage tõlkeid.
- Planeerige teksti laienemist, paremalt vasakule kirju ning lokaadipõhiseid mitmuse- ja vormindusreegleid.
- Käitage pidevat lokaliseerimistorustikku tõlkemälu, sõnastike ja kontekstiga.
- Pseudolokaliseerige vara CI-s, et tabada i18n vigu enne päris tõlget.
- Lokaliseerimine on kultuuriline, mitte ainult keeleline.
- Varane rahvusvahelistamine on palju odavam kui järelpaigaldus; riigi jaoks on see õiguslik õigluse nõue.

## Viited ja lisalugemine

- The Unicode Consortium, *The Unicode Standard* ja Common Locale Data Repository (CLDR)
- W3C Internationalisation (i18n) Activity, tehnikad ja parimad tavad
- Richard Ishida, W3C internationalisation articles and tutorials
- Bert Esselink, *A Practical Guide to Localisation*
- John Yunker, *Beyond Borders: Web Globalisation Strategies*
- Unicode Technical Standard #35 (locale data markup) ja ICU teegi dokumentatsioon
- IETF BCP 47 keelesildid
- Valitsuse mitmekeelse teenuse ja keelepääsu juhised
- Nielsen Norman Group ja W3C artiklid RTL-i, teksti laienemise ja lokaliseerimise UX-i kohta
