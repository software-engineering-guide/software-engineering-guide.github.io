# 9.5 Katastroofitaaste ja talitluspidevus

## Ülevaade ja motivatsioon

Varem või hiljem võtab midagi, mida te ei planeerinud, süsteemi maha: kogu piirkonna hõlmav pilvekatkestus, valesti sisestatud `DROP TABLE`, üleujutus andmekeskuses, lunavara plahvatus või tarnija, kes üleöö kaob. Küsimus ei ole iial selles, kas häire saabub, vaid kui kiiresti taastute ja kui palju selle käigus kaotate. See peatükk räägib halvaks päevaks valmisolemisest enne selle saabumist.

Sellele valmisolekule vastab kaks distsipliini ja need ei ole sama asi. [Talitluspidevuse planeerimine](https://en.wikipedia.org/wiki/Business_continuity_planning) (BCP) hoiab kogu organisatsiooni häire läbi toimimas: inimesed, kontorid, side, palgaarvestus ja kriitilised äriprotsessid, mille peale kliendid toetuvad. [Katastroofitaaste](https://en.wikipedia.org/wiki/Disaster_recovery) (DR) on kitsam, tehniline töö IT-süsteemide ja andmete taastamiseks pärast nende ebaõnnestumist. Pidevus on eesmärk; taaste on üks vahenditest. Te võite taastada iga serveri ja ikkagi klientidele alt vedada, kui keegi ei teadnud, kellel on luba katastroofi välja kuulutada või kuidas neid kätte saada. See peatükk käsitleb DR-i inseneeriapraktikana ja BCP-d ärilise raamistikuna, mida see teenib.

Suurte meeskondade jaoks skaleeruvad panused teiega. Ettevõttel on regulatiivsed taastekohustused, mitme piirkonna jalajäljed ja kontsentratsioonirisk käputäies tarnijates. Valitsusel on õiguslik kohustus säilitada kodanike jaoks hädavajalikke funktsioone, mis on kodifitseeritud tegevuspidevusena. Mõlemad tegutsevad järelevalve all, kus testimata plaan on kohustus, mille avastate halvimal võimalikul hetkel. Taaste on koht, kus töökindlus (peatükk 9.1) ja intsidendile reageerimine (peatükk 9.3) kohtuvad raskema küsimusega, kuidas üle elada rikkeid, mida te kavandamisega ära hoida ei saa.

## Põhiprintsiibid

- **Pidevus on laiem kui taaste.** Serverite taastamine ei ole sama mis äri töös hoidmine.
- **Kaks numbrit juhivad kõike.** Taastumisaja eesmärk (RTO) ja taastepunkti eesmärk (RPO), seatud äri mõju põhjal, mõõdavad iga otsuse.
- **Testimata varukoopia ei ole varukoopia.** Taaste, mida te iial sooritanud ei ole, on lootus, mitte võimekus.
- **Eeldage, et varukoopia on sihtmärk.** Lunavara jahib esmalt teie varukoopiaid, seega hoidke koopiad muutumatuna ja võrguühenduseta.
- **Ehitage uuesti koodist, mitte mälust.** Kui te ei saa taristut lähtekoodist uuesti luua, ei saa te seda töökindlalt taastada.
- **Kaardistage, millest sõltute.** Te taastute ainult nii kiiresti kui teie aeglaseim ülesvoolu sõltuvus.
- **Mõõtke taastet nagu iga teist süsteemi.** Tegelik RTO ja RPO päris harjutustest, mitte numbrid, mille slaidile kirjutasite.

## Soovitused

### Seadke RTO ja RPO äritegevuse mõjuanalüüsist

Iga taastamisotsus põlvneb kahest numbrist, seega saage need esmalt õigeks. **Taastumisaja eesmärk (RTO)** on, kui kaua süsteem võib maas olla, enne kui kahju muutub vastuvõetamatuks. **Taastepunkti eesmärk (RPO)** on, kui palju andmeid te endale lubada saate kaotada, mõõdetuna viimase hea koopia vanusena, millele saate taastada. Maksetegevuse pearaamat võib nõuda minutite RTO-d ja nullilähedast RPO-d; sisemine analüütika armatuurlaud võib kummagi puhul taluda päeva. Te ei saa neid inseneerias seada. Tuletage need [äritegevuse mõjuanalüüsist](https://en.wikipedia.org/wiki/Business_impact_analysis) (BIA), mis järjestab äriprotsessid nende häirete kulu järgi ja jälgib igaühe tagasi süsteemideni ja andmeteni, mida see vajab. Karmimad eesmärgid maksavad rohkem, seega on BIA see, mis takistab teil kuldamast triviaalset teenust ja alakaitsmast kriitilist.

### Tehke varukoopiad õigesti: 3-2-1 reegel, muutumatus ja testimine

Varukoopiad on põrand iga taastestrateegia all ja enamik organisatsioone teeb neid halvemini, kui arvavad. Järgige [varukoopia](https://en.wikipedia.org/wiki/Backup) distsipliini, mida tuntakse **3-2-1 reeglina**: hoidke vähemalt kolme koopiat oma andmetest, kahel erineval andmekandjal või süsteemil, ühe koopiaga väljaspool kohta. Kaasaegsed ohud lisavad kaks nõuet. Hoidke vähemalt üks koopia **muutumatuna** (ühekordselt kirjutatav, kustutamatu säilitusaknaks) ja ideaalis **võrguühenduseta või õhkvahega eraldatuna**, sest lunavara krüpteerib või kustutab nüüd tahtlikult ligipääsetavad varukoopiad enne, kui end teatavaks teeb. Ennekõike testige taastet ajakava järgi. Testimata varukoopia ei ole varukoopia, see on testimata eeldus ja rikked, mida harjutuses leiate (rikutud arhiivid, puuduvad krüpteerimisvõtmed, vale köite varukoopiad), on täpselt need, mis oleksid teid päris sündmuses lõpetanud.

### Valige DR-strateegia kulu-versus-kiiruse spektril

DR-strateegiad vahetavad raha taastekiiruse vastu ja te peaksite valima süsteemi kaupa selle RTO ja RPO põhjal, mitte ostma ühte taset kõigele. Neli mustrit ankurdavad spektrit. **Varukoopia ja taastamine** on odavaim ja aeglaseim: ehitate katastroofi tabades varukoopiatest uuesti, RTO tundidest päevadeni. **Märgutuli** hoiab minimaalse tuuma (andmebaasid replikeeruvad, põhikonfiguratsioon paigas) soojana, kuid vähendatud mahus, valmis laienema. **Soe ooterežiim** käitab täieliku kuhja väiksemat alati töötavat koopiat, mida tõrkesiirde korral skaleerite üles, lõigates RTO minutiteni. **Mitme asukoha aktiiv-aktiiv** käitab täismahtu kahes või enamas asukohas, mis teenindavad elavat liiklust, andes nullilähedase RTO kõrgeima kulu ja keerukusega. Sobitage tase numbriga, mille äri heaks kiitis, ning ärge makske aktiiv-aktiiv hindu süsteemi eest, mis talub märgutuld.

### Replitseerige andmeid konsistentsi kompromissi silmas pidades

Taastekiirus sõltub sellest, kui värsked on teie ooteandmed, ja siin pärite [hajussüsteemide](https://en.wikipedia.org/wiki/Distributed_computing) (peatükk 3.3) rasked probleemid. **Sünkroonne replikatsioon** kinnitab iga kirje teises asukohas enne selle kinnitamist, andes nullilähedase RPO lisatud kirjutuslatentsuse ja kauguse kõva piiri hinnaga. **Asünkroonne replikatsioon** kinnitab kohapeal ja saadab muudatused pärast, seega on see kiire ja geograafiliselt paindlik, kuid jätab replikatsioonihilistuse akna, mille tõrkesiirde korral kaotate. Vaba valikut ei ole: tugevam konsistents maksab latentsust, nõrgem konsistents maksab andmeid. Otsustage andmehoidla kaupa selle RPO põhjal ja teadke oma tüüpilist replikatsioonihilistust, sest see hilistus on teie tegelik RPO halval päeval, mitte number kavandidokumendis.

### Ehitage uuesti koodist taristu koodina abil

Te ei saa töökindlalt taastada keskkonda, mille varustasite käsitsi, sest keegi ei mäleta iga klõpsu. Määratlege oma keskkonnad [taristuna koodina](https://en.wikipedia.org/wiki/Infrastructure_as_code) (peatükk 8.2), nii et terve kuhja saab uuesti luua versioonihalduses lähtekoodist teadaolevalt heas olekus. See muudab taaste arheoloogiaprojektist korratavaks torustikujooksuks, hoiab teie ooteregiooni ausana (see triivib vähem, kui mõlemad on ehitatud samast koodist) ja annab teile puhta viisi taastetaristu püstitamiseks värskel kontol või piirkonnas pärast kompromiteerimist. Hoidke kood, saladuste viited ja käsiraamatud kohas, mis elab üle teie esmase keskkonna kaotuse.

### Kaardistage sõltuvused enne, kui neid vajate

Süsteemid ebaõnnestuvad võrgustikes, mitte isolatsioonis, ja taaste takerdub sõltuvusse, mille unustasite. Kaardistage, mida iga kriitiline süsteem toimimiseks vajab: ülesvoolu teenused, DNS, identiteet ja autentimine, sertifitseerimisasutused, sõnumijärjekorrad ning kolmanda osapoole API-d ja SaaS-pakkujad. Märkige taastejärjekord, sest rakenduse üles toomine enne selle andmebaasi või identiteedipakkujat toodab lihtsalt teise katkestuse. Pöörake erilist tähelepanu välistele tarnijatele, sest teie taaste on piiratud nende omaga ja teil ei pruugi selle üle nähtavust olla. See kaardistamine seostub otse vastupidavuse ja sujuva degradeerumisega (peatükk 3.5): mida vähem kõvu sõltuvusi süsteemil on, seda kiiremini see tagasi tuleb.

### Testige taastet praktikana, mitte sündmusena

DR-plaan, mida te pole harjutanud, on ilukirjandus. Ehitage testide redel. **Lauaharjutus** viib meeskonna paberil läbi stsenaariumi, et leida lüngad rollides, otsustes ja suhtluses. **Mänguööpäev** süstib päris kontrollitud rikke elavasarnasesse keskkonda. **Täielik tõrkesiirde harjutus** tegelikult lülitub taastekohale ja töötab sellel. Käitage neid tempoga, rotatsiooniga stsenaariume (sealhulgas võtmeisiku või tarnija kaotus) ja mõõtke tulemust: jäädvustage **tegelik RTO ja RPO**, mille saavutasite, ja võrrelge neid sihiga. Vahe mõõdetud ja lubatud taaste vahel on kõige ausam töökindlusmõõdik, mida omate, ja selle sulgemine on kogu harjutuse mõte.

### Planeerige küberoaaste eraldi stsenaariumina

Lunavara ja hävitavad küberrünnakud murravad tavalise DR-i eeldused, seega käsitlege neid eraldi. Loodusõnnetuses on teie andmed kuskil mujal terved; [lunavara](https://en.wikipedia.org/wiki/Ransomware) sündmuses on teie andmed ja sageli ka varukoopiad relv ning teie taastekeskkond võib ise olla kompromiteeritud. Planeerige **puhasruumi taaste**: isoleeritud, usaldatud keskkond, kus taastate muutumatutest koopiatest, skaneerite sissetungi ja ehitate identiteedi ning mandaadid uuesti üles enne, kui midagi uuesti ühendate. Teage, milline varukoopia on teie viimane teadaolevalt puhas punkt, ja oodake, et selle leidmine võtab kohtuekspertiisi aega, mida teie tavaline RTO iial ei eelarvestanud. Siin teenivad muutumatud, võrguühenduseta koopiad oma kulu ära ja see seostub tihedalt intsidendihalduse (peatükk 9.3) ning rikkumiste käsitlemise vastavus- ja valitsemiskohustustega (peatükk 4.6).

## Kompromissid: plussid ja miinused

| DR-strateegia | Plussid | Miinused |
|---|---|---|
| Varukoopia ja taastamine | Odavaim; lihtne; madal jooksev kulu | Aeglane RTO (tunnid kuni päevad); suurem RPO |
| Märgutuli | Madal kulu; põhiandmed soojad ja valmis | Käsitsi üles skaleerimine; taaste võtab ikka päris aega |
| Soe ooterežiim | Kiire RTO (minutid); täielik kuhi tõestatud | Teise töötava keskkonna jooksev kulu |
| Mitme asukoha aktiiv-aktiiv | Nullilähedane RTO; ühe asukoha rikkeid pole | Kõrgeim kulu ja keerukus; konsistents on raske |
| Sünkroonne replikatsioon | RPO nullilähedane | Kirjutuslatentsus; kaugusega piiratud; tihedam sidumine |
| Asünkroonne replikatsioon | Kiire, paindlik, geograafiliselt vaba | Andmekao aken võrdne replikatsioonihilistusega |

Keskne pinge on, et taastekiirus ja andmete värskus maksavad mõlemad raha ja keerukust ning kumbki ei ole tasuta ühelgi tasemel. Lahendage see süsteemi, mitte organisatsiooni kaupa: laske äritegevuse mõjuanalüüsil määrata igale kriitilisele süsteemile RTO ja RPO, seejärel ostke täpselt strateegia, mis seda täidab. Aktiiv-aktiiv raha kulutamine aruandlustööriistale näljutab pearaamatut, mis seda tõeliselt vajas, ja vastupidine on hooletus. Distsipliin on sobitada kulutus numbriga, mida äri omab, ja vaadata see sobitus üle, kui süsteemide tähtsus muutub.

## Küsimused meeskonnaga arutamiseks

1. **Millised on teie iga kriitilise süsteemi RTO ja RPO ning kes ärist need heaks kiitis?** Kui insenerid mõtlesid need numbrid üksi välja, on need aimdused ja aimdusi rahastatakse kas liiga heldelt või üldse mitte. Taastumisaja ja taastepunkti eesmärgid peaksid tulenema äritegevuse mõjuanalüüsist, mis järjestab protsessid nende häirete kulu järgi, nii et pearaamat saab minutid ja sisemine viki saab päeva. Tooge oma praegune tasemejaotus ja küsige, kas iga äriprotsessi eest vastutav inimene tegelikult aktsepteeriks andmekadu ja seisakut, mille jaoks olete kavandanud. Suures organisatsioonis hoiab see vestlus ära kalli vea kaitsta kõike võrdselt, mis ei kaitse midagi hästi. Kui keegi väljaspool inseneeriat ei oska numbreid nimetada, ei ole teil veel eesmärke, teil on lootused.

2. **Millal viimati sooritasite päris taaste ja kas mõõtsite tegeliku RTO ja RPO, mille saavutasite?** Varukoopia, mida te pole iial taastanud, on testimata eeldus ja rikkeviisid, mis teid tapavad (rikutud arhiivid, kadunud krüpteerimisvõtmed, vale köite hetktõmmis, sõltuvus, mis üles ei tule), tulevad esile ainult siis, kui proovite. Tooge oma viimase täieliku tõrkesiirde harjutuse kuupäev ja tulemus, mitte viimane lauaharjutus, ning vahe saavutatud taaste ja lubatud taaste vahel. Suure meeskonna jaoks ei tõesta ühe süsteemi üks edukas taaste teisi, seega küsige, milline osa kriitilistest süsteemidest on viimase aasta jooksul otsast lõpuni taastatud. Mõõdetud vahe on teie kõige ausam töökindlusnumber ja kui te ei saa seda nimetada, on teie plaan ilukirjandus, kuni tõestatakse vastupidist.

3. **Kui lunavara krüpteeriks täna öösel teie tootmise ja jõuaks teie varukoopiateni, milline on teie viimane teadaolevalt puhas koopia ja kus te uuesti ehitaksite?** Tavaline katastroofitaaste eeldab, et teie andmed on kuskil mujal turvalised, ja hävitav küberrünnak murrab just selle eelduse, tehes teie andmed ja varukoopiad relvaks. Küsige, kas vähemalt üks varukoopia on muutumatu ja võrguühenduseta, kuidas tuvastaksite viimase puhta taastepunkti ja kust tuleks usaldatud puhasruumikeskkond, kui tootmine ise on kompromiteeritud. See stsenaarium vajab kohtuekspertiisi aega, mida teie tavaline RTO iial ei eelarvestanud, seega tooge aus hinnang, kui kaua puhta punkti leidmine tegelikult aega võtab. Ettevõtte ja valitsuse meeskondade jaoks on see ka vastavussündmus (peatükk 4.6), kus rikkumisteavituse kellad jooksevad paralleelselt. Kui vastus on „taastaksime viimase varukoopia“, ei ole te selleks üldse planeerinud.

4. **Milline teie süsteemidest maksab taastetaseme eest, mida selle äritegevuse mõjuanalüüs ei õigusta, ja milline on ohtlikult alakaitstud?** Taastekiirus ja andmete värskus maksavad mõlemad raha igal tasemel, seega kas kõikehõlmav poliitika raiskab aktiiv-aktiiv eelarvet aruandlustööriistale või näljutab pearaamatut, mis seda tõeliselt vajas. Konkureeriv tõmme on päris: üks standardtase on paljudele meeskondadele palju lihtsam käitada, samal ajal kui süsteemi kaupa tasemeks jaotamine sobitab kulu väärtusega, kuid nõuab pidevat kureerimist, kui süsteemi tähtsus nihkub. Tooge iga kriitilise süsteemi praegune DR-strateegia, selle sihitud RTO ja RPO, selle ooterežiimi ja replikatsiooni igakuine kulu ning kuupäev, mil tasemejaotust viimati värske mõjuanalüüsi vastu üle vaadati. Ettevõtte või valitsuse seades korrutab mittesobiv tase end piirkondade üle ja audit palub teil põhjendada nii raha, mida kulutate, kui ekspositsiooni, mille aktsepteerite, seega on selgitamata aktiiv-aktiiv arve ja kaitsmata kriitiline teenus võrdselt raske kaitsta.

5. **Kas te tõepoolest teate oma kriitiliste süsteemide taastejärjekorda ja kui kaugele teie taaste sõltub tarnijatest, keda te testida ei saa?** Süsteemid ebaõnnestuvad võrgustikes, mitte isolatsioonis, ja taaste takerdub sõltuvusse, mida keegi ei kaardistanud: tooge rakendus üles enne selle andmebaasi, identiteedipakkujat või DNS-i ja toodate lihtsalt teise katkestuse. Sõltuvuste kaardistamine on tüütu ja kaart aegub, kuid alternatiiv on taastejärjekorra avastamine elavalt tõrkesiirde ajal ning kontsentratsioonirisk käputäies SaaS-pakkujates jääb nähtamatuks, kuni nad kõik koos ebaõnnestuvad ja piiravad teie taaste nende omaga. Tooge praegune sõltuvuskaart, dokumenteeritud taastejärjestus ja väliste tarnijate loend nende ettenähtud taastekohustustega ning kas olete kunagi mõnda neist valideerinud. Suure või avaliku organisatsiooni jaoks on tarnija pidevus ja kontsentratsioonirisk üha enam hanke- ja regulatiivne mure, seega kuuluvad need taastekohustused lepingusse auditeeritaval kujul, mitte tarnija turundusse.

6. **Kui taastaksite täna öösel iga serveri, kas äri tegelikult töötaks edasi ja kellel on volitus katastroof välja kuulutada?** Katastroofitaaste taastab IT, kuid talitluspidevus hoiab organisatsiooni toimimas: inimesed, side, palgaarvestus ja otsused, mis sõltuvad sellest, et kellelgi on volitus neid teha. Te võite taastada iga süsteemi ja ikkagi klientidele alt vedada, kui keegi ei teadnud, kes saab katastroofi välja kuulutada või kuidas personali kätte saada, kui tavalised kanalid on samuti maas. Inseneeria omab taastet, kuid pidevus hõlmab rajatisi, personali, suhtlust ja juhtkonna järjepidevust ning need õmblused osakondade vahel on täpselt see, kus plaan vaikselt mädaneb. Tooge väljakuulutamise volitus ja eskaleerimisahel, varusuhtlusplaan, nimetatud järeltulijad ja alternatiivsed rajatised ning kuupäev, mil ärikülg (mitte ainult IT) plaani viimati harjutas. Valitsusel on õiguslik tegevuspidevuse kohustus nimetatud järeltulijate ja hädavajalike funktsioonidega ning ettevõtetel on regulatiivsed pidevuskohustused, seega hinnatakse mõlemat selle põhjal, kas äri elab halva päeva üle, mitte ainult serverid.

## Sektori vaade

**Idufirma.** Pisikese meeskonna ja vähese stardirajaga ei saa te endale lubada kuuma teist piirkonda, seega olge tahtlik odavate osade osas, mis teid ikkagi päästavad. Seadke üks aus taastetase, järgige 3-2-1 reeglit automatiseeritud hetktõmmiste ja vähemalt ühe muutumatu koopiaga, mida teie enda administraatorid kustutada ei saa, ning hoidke kogu keskkond taristuna koodina, et saaksite lähtekoodist uuesti ehitada. Jätke keerukas plaan vahele ja käitage selle asemel iga kvartal üks päris taaste kraapimiskeskkonda, sest üksainus ajastatud harjutus õpetab teile rohkem kui kaust, mida keegi ei loe.

**Väikeettevõte.** Ilma pühendatud pidevusspetsialisti ja kitsa eelarvega käsitlege taastet millegina, mille ostate, mitte ehitate. Toetuge oma pilvepakkuja hallatud varukoopiale, hetktõmmistele ja piirkondadevahelisele replikatsioonile, mitte püstitage eritellimus-DR-taristut, ning valige tarnijaid, kelle varukoopiad on muutumatud ja kelle taasteprotsessi saate ise käitada. Raamistage kogu harjutus kahe küsimuse ümber, millele saate vastata ilma spetsialistita: kui palju andmeid võime kaotada ja kui kaua võime maas olla, ning tõestage, et üks taaste töötab, enne kui sellele toetute.

**Suurettevõte.** Mastaabis on probleem portfelli valitsemine paljude meeskondade üle: äritegevuse mõjuanalüüs, mis annab igale teenusele RTO ja RPO, taastestrateegiad, mis on tasemeteks jaotatud varukoopiast ja taastamisest kuni aktiiv-aktiivini, ning keskne vaade ülesvoolu ja tarnijasõltuvustele, sealhulgas kontsentratsiooniriskile. Eelarvestage ooterežiimi, replikatsiooni ja muutumatute koopiate kulud selgesõnaliselt, käitage reguleerija poolt kinnitatud täielikke tõrkesiirdeid tempoga ning mõõtke tegelikku taastet sihi vastu jälgitava töökindlusmõõdikuna. Hoidke küberoaaset eraldi programmina muutumatute hoidlakoopiate ja puhasruumi käsiraamatuga, mida testitakse loodusõnnetuse harjutustest sõltumatult.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad iga valikut ning pidevus on sageli õiguslik kohustus, mitte eelistus. Ehitage tegevuspidevuse programm, mis tuvastab hädavajalikud funktsioonid, järjestab nende taastamise ning nimetab järeltulijad ja alternatiivsed rajatised, nii et otsused ei takerdu volitatud isiku puudumise tõttu, ja joondage see tunnustatud juhistega, nagu NIST SP 800-34 FISMA kohustuste toetuseks. Hoidke õhkvahega eraldatud varukoopiaid, määratlege taristu koodina taastamiseks alternatiivses piirkonnas ning käitage iga-aastast täielikku harjutust pluss lunavara lauaharjutusi, mille mõõdetud tulemusi raporteerite järelevalveasutustele tõendina, et hädavajalikud teenused ellu jäävad.

## Näited

**Idufirma.** Kaheteistkümne inimesega SaaS-ettevõte ei saa endale lubada kuuma teist piirkonda, seega on tahtlik odavate osade osas. See seab ühe aus taseme: RTO neli tundi, RPO viisteist minutit kliendiandmebaasile. See järgib 3-2-1 reeglit automatiseeritud hetktõmmistega, ühe koopiaga, mis on replikeeritud teise pilvepiirkonda, ja ühe muutumatu koopiaga lukustatud säilitusaknaga, mida selle enda administraatorid kustutada ei saa. Kogu selle keskkond on taristu koodina (peatükk 8.2), nii et see saab lähtekoodist värske kuhja püstitada. Kord kvartalis käitab see reedeti pärastlõunal päris taaste kraapimiskeskkonda, mõõdab aega ja esitab lühikese märkme. Esimene harjutus võttis üheksa tundi ja leidis puuduva migratsioonisammu; parandus on põhjus, miks järgmine võttis kolm.

**Suurettevõte.** Rahvusvaheline pank tegutseb regulatiivsete taastenõuete all, mis nõuavad kriitiliste teenuste testitud pidevust. See käitab oma põhipangaplatvormi jaoks sooja ooterežiimi teises piirkonnas, sünkroonse replikatsiooniga metropaari sees nullilähedase RPO jaoks ja asünkroonse replikatsiooniga kaugele piirkonda piirkondliku katastroofi üleelamiseks. Äritegevuse mõjuanalüüs annab igale teenusele RTO ja RPO ning keskne meeskond kaardistab ülesvoolu sõltuvused, sealhulgas kaks SaaS-pakkujat, mis on märgitud kontsentratsiooniriskiks. Kaks korda aastas sooritab see täieliku reguleerija poolt kinnitatud tõrkesiirde, mõõdab tegelikku sihi vastu ja toidab lüngad järgmisse tsüklisse. Eraldi küberoaaste programm hoiab muutumatuid hoidlakoopiaid ja puhasruumi käsiraamatut, mida testitakse loodusõnnetuse harjutustest sõltumatult.

**Riigisektor.** Riiklik toetusi jagav amet hoiab tegevuspidevuse (COOP) programmi, mis on ehitatud selle hädavajalike funktsioonide säilitamiseks mis tahes häire ajal. Järgides [tegevuspidevuse](https://en.wikipedia.org/wiki/Continuity_of_Operations) praktikat ja NIST SP 800-34 ootejuhiseid, mis toetavad selle FISMA kohustusi, tuvastab see hädavajalikud funktsioonid, järjestab nende taastamise ning nimetab järeltulijad ja alternatiivsed rajatised, nii et otsused ei takerdu volitatud isiku puudumise tõttu. Kodanikele suunatud süsteemidel on dokumenteeritud RTO ja RPO, varukoopiad järgivad 3-2-1 reeglit õhkvahega eraldatud koopiatega ning taristu on määratletud koodina uuesti ehitamiseks alternatiivses piirkonnas. Iga-aastane täielik harjutus pluss lunavara stsenaariumi lauaharjutused testivad plaani mõõdetud taaste vastu ja tulemused raporteeritakse järelevalveasutustele tõendina, et hädavajalikud teenused halva päeva üle elavad.

## Ärikaalutlused: motivatsioon, ROI ja TCO

DR-i ja pidevuse tulu on vältitud katastroof, mida on tõeliselt raske hinnata, kuni seda vaja on, ja valusalt konkreetne, kui seda vaja on. Raamistage see riskijuhtimisena: häire eeldatav kulu on selle tõenäosus korrutatud mõjuga ja suure organisatsiooni jaoks ulatub mõju kaotatud tulust seisakutunni kohta regulatiivsete trahvide, rikkumisteavituse kulude ja mainekahjuni, mis katkestuse üle elab. Üksainus taastamatu lunavara sündmus on lõpetanud ettevõtteid ja avalikus sektoris viinud hädavajalikud kodanike teenused nädalateks võrguühenduseta. Selle vastu on testitud taastevõimekuse kulu tagasihoidlik ja teada.

Omamise kogukulu (TCO) on päris ja jätkuv: ooterežiimi taristu, replikatsiooni ribalaius, varukoopiate salvestus (korrutatuna muutumatute ja võrguühenduseta koopiatega) ning inseneeriaaeg automatiseerimise ehitamiseks ja harjutuste käitamiseks. Just seetõttu jagate tasemeteks RTO ja RPO järgi, selle asemel et osta aktiiv-aktiiv kõikjale, nii et kulutus jälgib iga süsteemi väärtust, mitte kõikehõlmavat poliitikat. Juhtkonnale juhtumi esitamiseks tõlkige plaan nende keelde: siin on seisak ja andmekadu, mille me täna üle elada suudame, siin on vahe meie sihtideni, siin on, mis selle sulgemine maksab, ja siin on ekspositsioon, kui me seda ei tee. Veenvaim artefakt on mõõdetud harjutus, sest taaste, mida olete demonstreerinud, on number, mida juhtkond saab usaldada, ja testimata plaan on varaks maskeeritud kohustus.

## Antimustrid ja lõksud

- **Testimata varukoopiad.** Taaste, mida te pole iial sooritanud, on lootus; harjutus on koht, kus leiate riknemise, puuduva võtme ja vale köite.
- **Tootmisest ligipääsetavad varukoopiad.** Kui lunavara saab teie varukoopiaid krüpteerida või kustutada, on teil üks koopia, mitte kolm. Hoidke üks muutumatuna ja võrguühenduseta.
- **Üks RTO ja RPO kõigele.** Kõikehõlmavad tasemed ülekaitsevad triviaalset ja alakaitsevad kriitilist; jagage tasemeteks äritegevuse mõjuanalüüsist.
- **DR-i ja BCP segiajamine.** Iga serveri taastamine, kui keegi ei tea, kes katastroofi välja kuulutab või kuidas personali kätte saada, on taastatud süsteem ja ebaõnnestunud äri.
- **Käsitsi ehitatud taastekeskkonnad.** Taristu, mida te koodist uuesti ehitada ei saa, triivib ja triivi avastatakse tõrkesiirde keskel.
- **Ignoreeritud sõltuvused.** Rakenduse taastamine enne selle andmebaasi, identiteedipakkujat või DNS-i toodab lihtsalt teise katkestuse.
- **Plaani mädanemine.** Kaust, mis on kirjutatud üks kord ja iial harjutamata, kirjeldab süsteemi, mida enam ei eksisteeri.
- **Tarnija pimedad kohad.** Teie taaste on piiratud teie kriitiliste tarnijate taastega ja kontsentratsioonirisk on nähtamatu, kuni nad koos ebaõnnestuvad.

## Küpsusmudel

- **Tase 1, algatamine:** Taaste on ad hoc ja reaktiivne. Varukoopiad võivad joosta, kuid taastet ei testita. Kokkulepitud RTO-d ega RPO-d, äritegevuse mõjuanalüüsi ei ole ja taaste improviseeritakse intsidendi ajal. Tõsine andmekadu või lunavara sündmus oleks tõenäoliselt taastamatu.
- **Tase 2, arendamine:** Põhipraktikad on olemas, kuid need on meeskondade vahel ebajärjekindlad. Mõnedel kriitilistel süsteemidel on 3-2-1 reeglit järgivad varukoopiad ja dokumenteeritud RTO ning RPO kõige olulisematele teenustele ning põhiline DR-plaan on olemas, taastet testitakse aeg-ajalt. Katvus on osaline, sõltuvusi ei ole kaardistatud, harjutused on ad hoc ja ühe meeskonna distsipliin ei tähenda järgmise oma.
- **Tase 3, standardimine:** Taastepraktika on dokumenteeritud ja jõustatud organisatsiooni ulatuses. Äritegevuse mõjuanalüüs juhib tasemeteks jaotatud RTO-d ja RPO-d üle süsteemide, taastestrateegiad on nende tasemetega sobitatud, keskkonnad on taristu koodina, sõltuvused ja taastejärjekord on kaardistatud ning ajastatud harjutused (lauaharjutus, mänguööpäev ja tõrkesiire) jooksevad määratletud tempoga. Küberoaaste plaan muutumatute, võrguühenduseta koopiatega on dokumenteeritud ja rakendatud järjepidevalt, mitte jäetud üksikutele meeskondadele.
- **Tase 4, juhtimine:** Taastet mõõdetakse ja kontrollitakse lähtetasemete vastu. Iga harjutus jäädvustab saavutatud tegeliku RTO ja RPO ning jälgib vahet sihiga ning mõõdikud, nagu taaste edukuse määr, kriitiliste süsteemide osa, mis on viimase aasta jooksul otsast lõpuni taastatud, varukoopiate katvus ja muutumatus ning jälgitud replikatsioonihilistus tegeliku RPO-na, raporteeritakse armatuurlaudadel. Kõrvalekalded käivitavad tegevuse, tasemejaotust tuletatakse andmetest uuesti selle kohta, kuidas süsteeme tegelikult kasutatakse, ning jätkamise-või-mitte otsused toetuvad tõenditele, mitte slaidile kirjutatud numbritele.
- **Tase 5, orkestreerimine:** Taastet täiustatakse pidevalt, see on lõimitud üle organisatsiooni ja kohanduv. Tõrkesiirdet ja küberoaaste puhasruumi taastet harjutatakse rutiinselt, tarnija- ja kontsentratsiooniriski hallatakse aktiivselt ning pidevus on lõimitud töökindluse (peatükk 9.1) ja intsidendile reageerimisega (peatükk 9.3), nii et organisatsioon taastub etteaimatavalt rikketest, mida ta pole iial näinud, ja skoopib oma taasteasendi uuesti, kui süsteemimaastik ja ohupilt nihkuvad.

## Arutelumõtted

1. Milline teie kriitilistest süsteemidest ei ole iial otsast lõpuni taastatud ja mida oleks vaja, et tõestada, et see saab olla?
2. Kui kaotaksite oma esmase pilvepiirkonna terveks päevaks, millised äriprotsessid peatuvad ja millises järjekorras toote süsteemid tagasi?
3. Kui palju teie taastest sõltub tarnijatest, kelle enda taastet te näha ega testida ei saa?
4. Kus maksate taastetaseme eest, mida äritegevuse mõjuanalüüs ei õigusta, ja kus alakaitsete?
5. Kui teie varukoopiad oleksid täna öösel ligipääsetavad ja krüpteeritud, milline on teie tõeline viimane teadaolevalt puhas taastepunkt?
6. Milline on aus vahe teie lubatud RTO ja RPO ning nende vahel, mille teie viimane harjutus tegelikult saavutas?

## Põhijäreldused

- **Pidevus on eesmärk; taaste on vahend.** Talitluspidevuse planeerimine hoiab organisatsiooni töös; katastroofitaaste taastab IT-süsteemid, millest see sõltub.
- **RTO ja RPO juhivad kõike** ning mõlemad tulevad äritegevuse mõjuanalüüsist, mitte inseneeria aimdustest. Jagage süsteemid tasemeteks, mitte kaitske kõiki võrdselt.
- **Testimata varukoopia ei ole varukoopia.** Järgige 3-2-1 reeglit, hoidke vähemalt üks muutumatu ja võrguühenduseta koopia lunavara vastu ning testige taastet ajakava järgi.
- **Sobitage DR-strateegia numbriga:** varukoopia ja taastamine, märgutuli, soe ooterežiim või aktiiv-aktiiv, valitud iga süsteemi RTO ja RPO järgi.
- **Replikatsioon vahetab konsistentsi värskuse vastu** (peatükk 3.3); teie tegelik RPO on teie replikatsioonihilistus, mitte teie kavandidokument.
- **Ehitage uuesti koodist** taristuga koodina (peatükk 8.2) ja kaardistage oma sõltuvused enne, kui neid vajate.
- **Testige lauaharjutuste, mänguööpäevade ja täielike tõrkesiirde harjutustega** ning mõõtke tegelikku versus sihitud RTO-d ja RPO-d.
- **Planeerige küberoaaset eraldi** puhasruumi taastega ning siduge kogu praktika töökindluse (peatükk 9.1), intsidendile reageerimise (peatükk 9.3) ja vastavusega (peatükk 4.6).

## Viited ja lisalugemine

- ISO 22301, *Security and resilience: Business continuity management systems: Requirements* (talitluspidevuse rahvusvaheline standard).
- National Institute of Standards and Technology, *SP 800-34 Rev. 1: Contingency Planning Guide for Federal Information Systems* (RTO, RPO ja taastestrateegiad valitsussüsteemide jaoks).
- National Institute of Standards and Technology, *SP 800-61 Rev. 2: Computer Security Incident Handling Guide* (intsidentide ja küberoaaste käsitlemine).
- U.S. Federal Emergency Management Agency, *Continuity Guidance Circular* ja föderaalne COOP-juhend (hädavajalikud funktsioonid ja tegevuspidevus).
- Federal Financial Institutions Examination Council (FFIEC), *Business Continuity Management* brošüür (finantsasutuste regulatiivsed taasteootused).
- Betsy Beyer, Chris Jones, Jennifer Petoff, Niall Richard Murphy (toim.), *Site Reliability Engineering: How Google Runs Production Systems* (töökindlus ja katastroofitestimine).
- Kelly Shortridge ja Aaron Rinehart, *Security Chaos Engineering* (rikke ja taaste tahtlik harjutamine).
- Cybersecurity and Infrastructure Security Agency (CISA), *#StopRansomware Guide* (lunavara ennetus- ja taastepraktika).
