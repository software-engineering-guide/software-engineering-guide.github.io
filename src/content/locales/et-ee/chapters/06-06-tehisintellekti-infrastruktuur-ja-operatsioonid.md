# 6.6 Tehisintellekti infrastruktuur ja operatsioonid

## Ülevaade ja motivatsioon

Tehisintellekti infrastruktuur ja operatsioonid on distsipliin, mis varustab, ajastab ja käitab spetsialiseeritud arvutus-, salvestus- ja teenindussüsteeme, mida tehisintellekti töökoormused nõuavad, tehes seda kulutõhusalt, töökindlalt ja jälgitavalt. Kaasaegset tehisintellekti on kallis käitada. Suurte mudelite treenimine ja teenindamine nõuab napte kiirendeid ([GPU-d](https://en.wikipedia.org/wiki/Graphics_processing_unit) ja [TPU-d](https://en.wikipedia.org/wiki/Tensor_Processing_Unit)), suure ribalaiusega võrke, suuremahulist vektorsalvestust otsingu jaoks (andmete indekseerimine arvuliste vektoritena, et sarnaseid üksusi saaks kiiresti leida) ja teenindavaid kihte, mis on häälestatud viivituse ja läbilaske jaoks. Selle infrastruktuuri õigeks tegemine on erinevus tehisintellekti vahel, mis skaleerub jätkusuutlikult, ja tehisintellekti vahel, mis tarbib vaikselt eelarvet, andes vähem kui lubab.

Suurte meeskondade jaoks on põhiprobleemid mastaap, nappus ja kulu. Kiirendid on piiratud ja kallid, seega loevad ajastamine ja kasutusaste tohutult. Jõudeolevad GPU-d on põletatud raha ja halvasti partiidesse jaotatud järeldamine korrutab kulu päringu kohta. Otsingurasked rakendused vajavad [vektorandmebaase](https://en.wikipedia.org/wiki/Vector_database), mis püsivad kasvades kiired. Generatiivse tehisintellekti rakendused vajavad viibaversioonimist, hindamistorustikke ja jälgitavust (mida mõnikord nimetatakse LLMOps'iks), et turvaliselt käitada ja aja jooksul paraneda. Ilma jagatud infrastruktuuri ja operatiivse distsipliinita peab iga meeskond samu lahinguid ja kulud kasvavad spiraalselt.

Valitsus ja reguleeritud organisatsioonid lisavad nõudeid andmesuveräänsuse, turbe ja ennustatava kulutamise ümber. Nad võivad vajada kohapealset või suveräänse pilve juurutust, et tundlikud andmed ja mudelid ei lahkuks kontrollitud piiridest. Nad peavad prognoosima ja põhjendama infrastruktuurikulutusi ning täitma turva- ja kättesaadavusstandardeid. Tehisintellekti infrastruktuuriotsused kannavad nendes keskkondades mitmeaastaseid tagajärgi, seega tehke need hanke, turbe ja väljumisega silmas pidades.

## Põhiprintsiibid

- Käsitlege kiirendi arvutust napi kalli ressursina, mida ajastada ja kasutada, mitte varuda.
- Optimeerige kulu kasuliku töö ühiku kohta, mitte toorest mahtu.
- Sobitage mudelid ja riistvara ülesandega; suurim valik on harva kõige kulutõhusam.
- Kavandage teenindamine viivituse ja läbilaske jaoks, partiidesse jaotamise ja vahemällu salvestamisega esmajärgu tehnikatena.
- Tehke tehisintellektisüsteemid jälgitavaks: jälgige kulu, viivitust, kvaliteeti ja vigu pidevalt.
- Versioonige ja hinnake viipasid ja mudeleid sama rangusega kui koodi.
- Planeerige teisaldatavust ja vältige lukustust infrastruktuuri- ja teenindusvalikutes.

## Soovitused

### Planeerige ja kontrollige kiirendi arvutust

Prognoosige treeningu ja järeldamise nõudlust eraldi, sest neil on erinevad kujud. Treening on purskeline ja ajastatav; järeldamine on pidev ja viivituse suhtes tundlik. Kasutage ajastajaid ja kvoote napide GPU-de ja TPU-de jagamiseks üle meeskondade, prioritiseerige töökoormusi ja tõstke kasutusastet. Mõõtke kasutusastet ja käsitlege kroonilist jõudeolekut parandatava probleemina. Segage reserveeritud mahtu baaskoormuse jaoks nõudmisel või spot-mahuga puhangute jaoks, et kulu kontrolli all hoida. Kaaluge, kas odavamad või väiksemad kiirendid või CPU-järeldamine kergete mudelite jaoks oleks piisav. Valige pilve, kohapealse ja hübriidi vahel kulu põhjal teie mastaabis, andmesuveräänsuse vajaduste ja puhangumustrite põhjal ning hoidke väljumistee.

### Ehitage otsingutaristu: lõimingud ja vektorandmebaasid

Otsinguga täiendatud rakenduste jaoks looge taristu [lõimingute](https://en.wikipedia.org/wiki/Word_embedding) (arvulised vektoresitused, mis paigutavad sarnased üksused lähestikku) genereerimiseks ja nende salvestamiseks vektorandmebaasi, mis toetab kiiret [ligikaudset lähima naabri otsingut](https://en.wikipedia.org/wiki/Nearest_neighbor_search) (kõige sarnasemate vektorite leidmine ilma iga ühte ammendavalt võrdlemata) teie mastaabis. Planeerige kolme asja: lõimingute genereerimise kulu ja viivitus, indeksi värskus dokumentide muutudes ja indeksite järjepidevana hoidmise operatiivne koormus. Hinnake, kas pühendatud vektorandmebaas, olemasoleva andmebaasi vektorivõimeline laiendus või hallatud teenus sobib kõige paremini teie mastaabi ja lukustustaluvusega. Jälgige otsingu viivitust ja saagist, sest otsingu kvaliteet määrab otseselt rakenduse kvaliteedi.

### Optimeerige mudeli teenindamist: partiidesse jaotamine, vahemälu ja viivitus

Teenindamine on koht, kus otsustatakse järeldamiskulu ja kasutajakogemus. Kasutage **partiidesse jaotamist** mitme päringu koos töötlemiseks ja kiirendi läbilaske tõstmiseks, tasakaalustades partii suurust viivitusega. Kasutage **vahemälu** agressiivselt: salvestage vahemällu identsed või semantiliselt sarnased päringud, salvestage lõimingud vahemällu ja kasutage viiba või prefiksi vahemälu seal, kus platvorm seda toetab, et vältida jagatud konteksti ümberarvutamist. Seadke selged viivitussihid ja mõõtke sabaviivitust, mitte ainult keskmisi. Suunake päringud sobiva suurusega mudelitele: väike mudel lihtsate juhtumite jaoks, suurem ainult vajadusel. Skaleerige teenindamist nõudlusega automaatselt ja koormustestige enne käivitamist, et teaksite oma mahtu ja kulukõverat.

### Praktiseerige LLMOps'i: viibaversioonimine, hindamistorustikud ja jälgitavus

Käsitlege viipasid versioonitud artefaktidena lähtekoodihalduses, ülevaatuse ja tagasipööramise võimalusega. Ehitage hindamistorustikud, mis käitavad võrguühenduseta testkomplekte automaatselt, kui viiped või mudelid muutuvad, et tabada regressioone enne väljalaset. Instrumenteerige tootmist põhjalikult: logige sisendeid, väljundeid, viivitust, tokenikasutust, kulu ja vigu, valimi ja privaatsuskaitsemeetmetega. Jälgige võrgus kvaliteedisignaale ja kasutajate tagasisidet. See jälgitavus laseb teil tabada halvenemist, kontrollida kulu, siluda rikkeid ja süsteeme turvaliselt täiustada: generatiivse tehisintellekti operatiivne selgroog tootmises.

### Hallake kulu halastamatult ja jälgitavalt

Omistage tehisintellekti kulutused meeskondadele ja kasutusjuhtudele, et kulu oleks nähtav ja omatud. Seadke eelarved ja häired, jälgige kulu päringu ja tulemuse kohta ning vaadake suurimad kulutegurid regulaarselt üle. Tõmmake hoobasid, mis teil on: mudeli õige suuruse valik, vahemällu salvestamine, partiidesse jaotamine, viiba ja konteksti kärpimine ning odavaima juurutuse valimine, mis nõuded täidab. Tehisintellekti kulud võivad kasutusega skaleeruda üllatavatel viisidel, seega on pidev kulude jälgitavus hädavajalik ebameeldivate üllatuste vältimiseks.

## Kompromissid: plussid ja miinused

| Otsus | Valik A | Valik B | Kompromiss |
|---|---|---|---|
| Arvutuse asukoht | Pilv | Kohapealne | Elastsus ja madal eelkulu versus kontroll, suveräänsus ja püsiseisundi majandus |
| Maht | Reserveeritud | Nõudmisel/spot | Ennustatav kulu versus paindlikkus ja katkestusrisk |
| Partii suurus | Suured partiid | Väikesed partiid | Läbilase ja kulu versus viivitus |
| Mudeli suurus | Suur mudel | Väike mudel | Kvaliteet versus kulu ja kiirus |
| Vektorhoidla | Pühendatud andmebaas | Olemasoleva andmebaasi laiendus | Jõudlus mastaabis versus lihtsus ja vähem süsteeme |
| Vahemällu salvestamine | Agressiivne | Minimaalne | Madalam kulu ja viivitus versus värskus ja keerukus |

Domineeriv kompromiss on kulu versus viivitus ja kvaliteet. Partiidesse jaotamine, vahemällu salvestamine ja väiksemad mudelid vähendavad kulu, kuid võivad lisada viivitust või vähendada kvaliteeti. Õige tasakaal sõltub teie rakenduse taluvusest. Kohapealne versus pilv vahetab kontrolli ja püsiseisundi majandust elastsuse ja madala kohustuse vastu, otsus, mida kujundavad tugevalt andmesuveräänsuse vajadused ja mastaap.

## Küsimused meeskonnaga arutamiseks

1. **Milline on meie kulu kasuliku tulemuse kohta täna ja milline hoob liigutaks seda kõige rohkem?** Toorvõimsus ja päringu kohta keskmised peidavad numbri, mis loeb: mida maksab ühe päris väärtusühiku tarnimine ja kuidas see kasutusega skaleerub. Suure meeskonna jaoks on vahe optimeeritud ja optimeerimata juurutuse vahel sageli mitmekordne kulutustes, seega muudab see küsimus ebamäärase mure arve pärast järjestatud paranduste nimekirjaks. Tooge praegune kulu omistamine meeskonna ja kasutusjuhu kaupa, päringu ja tulemuse kohta trendid ning suurimad kulutegurid. Arutage hoobasid tasuvuse järjekorras: mudeli õige suuruse valik, vahemällu salvestamine (sealhulgas prefiksi ja semantiline vahemälu), partiidesse jaotamine ning viiba või konteksti kärpimine. Valitsuses lisage surve mitmeaastaseid kulutusi prognoosida ja põhjendada. Vastus peaks andma igale peamisele kuluteguri omaniku ja hoova, mitte õlakehituse.

2. **Kui meie praegune järeldamispakkuja kahekordistaks hinna või langeks homme välja, kui kiiresti saaksime üle minna?** Vaikset lukustust on lihtne ehitada ja valus põgeneda ning teenindusvirnad on koht, kus see end kõige sügavamalt peidab. Ettevõtete ja eriti valitsuse jaoks on teisaldatavus hanke- ja järjepidevusnõue, mitte kena lisa. Tooge oma arhitektuur: kas mudelid asuvad sisemise liidese taga, kas viiped ja hindamiskomplektid on teisaldatavad ja kui palju pakkujapõhisest teenindamiskäitumisest sõltute. Signaal, mida jälgida, on, kas keegi on kunagi käitanud teie hindamiskomplekti teise pakkuja või teise juurutuse sihtmärgi vastu. Kui üleminek võtaks kuid ja nõuaks põhiteede ümberkirjutamist, käsitlege seda kavandidefektina, mis tuleb praegu lahendada, kuna suveräänsed ja kohapealsed valikud võivad muutuda kohustuslikuks vähese etteteatamisega.

3. **Milline on meie kiirendi kasutusaste praegu ja kui palju põletavad jõudeolevad GPU-d ja partiidesse jaotamata järeldamine?** Kiirendid on napid ja kallid, seega tühjendavad krooniline jõudeolek ja päringu kaupa teenindamine vaikselt eelarveid, mis võiksid rahastada rohkem võimekust. Suure organisatsiooni jaoks, kes jagab GPU-sid meeskondade vahel, toob see küsimus esile, kas ajastamine, kvoodid ja prioriteedid tegelikult hoiavad kasutusastet kõrgel või on norm varutud alakasutatud riistvara. Tooge päris kasutusastme numbrid, oma partiidesse jaotamise ja vahemällu salvestamise hoiak ning sabaviivituse mõõtmised, mitte ainult keskmised, sest kasutajad tunnevad aeglast saba. Arutage, kas treeningu ja järeldamise nõudlust prognoositakse eraldi, arvestades nende erinevaid kujusid, ja kas väiksem mudel või CPU-järeldamine oleks kergete juhtumite jaoks piisav. Vastus peaks osutama konkreetsele jõudeolevale mahule tagasi nõudmiseks ja konkreetsetele päringutele partiidesse jaotamiseks või sobiva suurusega mudelile suunamiseks.

4. **Kui viiba või mudeli muudatus tarnitakse, mis takistab vaikse kvaliteedi või kulu regressiooni kasutajateni jõudmist?** Teenindusvirn võib viivituse ja tööaja poolest tervena näida, samal ajal kui vastused, mida see tagastab, vaikselt halvenevad või uus viip kahekordistab tokenikasutust päringu kohta. Suure meeskonna jaoks, kus paljud rühmad redigeerivad viipasid ja vahetavad mudeleid sõltumatult, on väravdamata muudatus ootav tootmisintsident ja plahvatusraadius kasvab iga jagatud platvormil oleva meeskonnaga. Tooge oma hindamiskatvus: millistel viipadel ja mudelitel on võrguühenduseta testkomplektid, kas need komplektid jooksevad igal muudatusel automaatselt, millised kvaliteedi ja kulu läved väljalaset väravdavad ja kui kiiresti saate tagasi pöörata. Arutage, kas viiped elavad lähtekoodihalduses ülevaatusega või saab keegi ikka käsitsi elavat süsteemiviipa muuta. Ettevõtte ja valitsuse keskkondades siduge iga muudatus auditijälje ja nimetatud kinnitajaga, sest reguleerija, kes küsib „kes seda muutis ja mida te testisite“, vajab vastust, mis on salvestatud, mitte meelde jäetud.

5. **Kuidas otsustame pilve, kohapealse ja suveräänse juurutuse vahel ja kas oleme hinnastanud päris püsiseisundi majanduse, mitte pilootprojekti?** Arvutuse asukoha valik seab teie kulukõvera, andmesuveräänsuse hoiaku ja väljumisvõimalused aastateks, ometi tehakse see sageli pilootprojekti pilvearve põhjal, mis ei näe mastaabis tootmisega sarnane välja. Suure organisatsiooni jaoks on elastne pilvemaht odav alustada ja võib saada suurimaks üksikuks reaks, kui järeldamine jookseb pidevalt, samal ajal kui kohapealne vahetab madala kohustuse kontrolli ja püsiseisundi majanduse vastu. Tooge prognoositud treeningu ja järeldamise mahud, tasuvuspunkt, kus reserveeritud või omatud riistvara võidab nõudmisel mahu, oma andmete asukoha ja turbe piirangud ning puhangumustrid, mis räägivad hübriidi kasuks. Valitsuse ja reguleeritud keskkondades kaaluge suveräänse pilve või kohapealse nõudeid, mis võivad muutuda kohustuslikuks vähese etteteatamisega, ja kinnitage, et arhitektuur hoiab mudelid sisemise liidese taga, nii et sunnitud kolimine ei kirjuta põhiteid ümber.

6. **Kas me tegelikult omame oma tehisintellekti kulutusi ja kas iga meeskond näeb kulu, mida see juhib, ja saab selle eest vastata?** Tehisintellekti kulu skaleerub kasutusega viisil, mis inimesi üllatab, ja ilma omistamiseta maandub arve ühe läbipaistmatu numbrina, mille vähendamise eest ükski meeskond vastutust ei tunne. Suures organisatsioonis on kulu, mida keegi ei oma, kulu, mida keegi ei optimeeri, seega on küsimus, kas kulutused on märgendatud meeskondadele ja kasutusjuhtudele eelarvete, häirete ja tulemuse kohta trendidega või avastatakse alles siis, kui rahandus eskaleerib. Tooge oma kulu omistamise mudel, suurimad tegurid meeskonna kaupa ja hoovad, mida iga omanik kontrollib: õige suuruse valik, vahemällu salvestamine, partiidesse jaotamine ja konteksti kärpimine. Ettevõtte ja valitsuse eelarvete jaoks lisage mitmeaastaste infrastruktuurikulutuste prognoosimise ja põhjendamise distsipliin, sest avalik asutus, kes ei suuda oma arvutusarvet rida realt selgitada, näeb vaeva selle kaitsmisega ülevaatuses.

## Sektori vaade

**Idufirma.** Ärge omage taristut, mida saate vältida. Kutsuge majutatud järeldamise API-d, suunake lihtsad päringud väikesele odavale mudelile ja jätke suurem keerukate juhtumite jaoks ning salvestage vahemällu agressiivselt, et korduvad viiped ei maksaks midagi. Kasutage hallatud vektorandmebaasi, mitte oma käitamist, hoidke viiped gitis lühikese hindamisskriptiga enne iga muudatust ja logige kulu päringu kohta, et põgenev arve ilmneks enne, kui see haiget teeb. Teie nappim ressurss on inseneeriatähelepanu, seega ostke käitatavus ja hoidke vahetamine odavana.

**Väikeettevõte.** Ilma platvormimeeskonnata käsitlege teenindamist, otsingut ja jälgitavust asjadena, mida ostate tööriistade sees, mida te juba kasutate, mitte süsteemidena, mida mehitate. Eelistage hallatud järeldamist ja hallatud vektorotsingut läbipaistva ennustatava hinnastamisega ning seadke esimesest päevast kõva kulutuse ülempiir ja arvehäire. Raamistage otsus ausalt ostmine versus ehitamine: GPU-de või vektorindeksi käitamine tasub end harva ära teie mahu juures ja väike mudel majutatud API taga täidab tavaliselt vajaduse murdosa vaevaga.

**Suurettevõte.** Probleem on jagatud sillutatud tee platvorm üle paljude meeskondade: koondatud kiirendid ajastajate, kvootide ja prioriteetidega kasutusastme tõstmiseks, standardne partiidesse jaotamine ja vahemällu salvestamine, sobiva suurusega marsruutijad ning kulu omistatud igale meeskonnale ja kasutusjuhule. Väravdage viiba ja mudeli muudatusi automatiseeritud hindamiskomplektidega, standardiseerige liidesekiht, et pakkujad ja juurutuse sihtmärgid püsiksid vahetatavad, ning hallake kulu tulemuse kohta esmajärgu mõõdikuna, mitte laske igal rühmal leiutada kalleid alakasutatud taristut.

**Riigisektor.** Andmesuveräänsus, turve ja ennustatav kulu kujundavad iga valiku. Eelistage kohapealset või suveräänse pilve juurutust, et tundlikud andmed ja mudelid jääksid kontrollitud piiridesse, ajastage napid GPU-d osakondade vahel kvootidega, mida saate hankes põhjendada, ja prognoosige mahtu mitmeaastaste kulutuste rida realt kaitsmiseks. Versioonige ja hinnake viipasid ja mudeleid salvestatud auditijäljega, hoidke põhjalikku jälgitavust kulu ja kvaliteedi üle ning hoidke mudelid sisemise liidese taga, nii et sunnitud kolimine uuele pakkujale või suveräänsele platvormile teid ei jäta.

## Näited

**Idufirma.** Väike idufirma, mis käitab tehisintellekti kirjutamisfunktsiooni, hoidis oma arve mõistlikuna ilma ühtegi GPU-d omamata. See kutsus majutatud järeldamise API-d, suunas lihtsad päringud odavamale väikesele mudelile ja salvestas suurema keerukate juhtumite jaoks ning salvestas vahemällu vastused korduvatele viipadele. See hoidis oma viipasid gitis lühikese hindamisskriptiga, mis jooksis enne iga muudatust, kasutas otsingu jaoks hallatud vektorandmebaasi, et mitte ühtegi käitada, ja logis kulu päringu kohta, et asutajad näeksid kulutuste tõusu enne, kui see üllatuseks muutus.

**Suurettevõte.** Meediaettevõte, mis käitab kõrge liiklusega LLM-funktsiooni, vähendas järeldamiskulu märkimisväärselt. See suunas lihtsad päringud väikesele mudelile ja jättis suurema mudeli keerukate jaoks. See salvestas vahemällu vastused korduvatele päringutele ja lubas prefiksi vahemälu oma jagatud süsteemiviiba jaoks. See käitas GPU-sid läbi jagatud ajastaja, et hoida kasutusaste kõrge, versioonis kõik viiped gitis automatiseeritud hindamiskomplektiga, mis väravdas muudatusi, ja instrumenteeris kulu päringu kohta, nii et iga tootemeeskond omas oma kulutusi.

**Riigisektor.** Riiklik asutus rangete andmesuveräänsuse reeglitega juurutas oma tehisintellektisüsteemid kohapeal, et tundlikud andmed ja mudelid ei lahkuks kunagi selle kontrollitud keskkonnast. See ajastas napid GPU-d osakondade vahel kvootide ja prioriteetidega, prognoosis mahtu mitmeaastase hanke põhjendamiseks ja ehitas vektorotsingu platvormi otsinguks üle ametlike dokumentide. Viiped ja mudelid versioniti ja hinnati enne väljalaset. Põhjalik jälgitavus jälgis kulu ja kvaliteeti ning arhitektuur hoidis mudelid sisemise liidese taga, et säilitada väljumistee ja vältida lukustust.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Distsiplineeritud tehisintellekti infrastruktuuri motivatsioon on lihtne. Tehisintellekt mastaabis on kulukas ja vahe optimeeritud ja optimeerimata juurutuse vahel on sageli mitmekordne kulutustes. ROI tuleb kõrgemast kiirendi kasutusastmest, madalamast kulust päringu kohta partiidesse jaotamise ja vahemällu salvestamise kaudu, sobiva suurusega mudelitest ja üleprovisioneerimise vältimisest. Jälgitavus ja hindamistorustikud tasuvad end ära, vältides kalleid intsidente ja võimaldades turvalist iteratsiooni.

Omamise kogukulu hõlmab kiirendi arvutust (suurim rida paljude töökoormuste jaoks), vektorsalvestust, teenindustaristut, võrgundust ning platvormi- ja operatsioonipersonali selle käitamiseks. Kaaluge seda mitteinvesteerimise kulu vastu: põgenevad järeldamisarved, kehv viivitus, mis õõnestab omaksvõttu, ja võimetus skaleerida. Valitsuse jaoks lisage suveräänsuse- või turbenõuete täitmata jätmise kulu. Esitage juhtkonnale juhtum, näidates kulu tulemuse kohta trende ja sillutatud tee platvormi, mis laseb paljudel meeskondadel tehisintellekti tõhusalt juurutada, mitte laske igaühel ehitada kallist alakasutatud taristut.

## Antimustrid ja lõksud

- **Jõudeolevad kiirendid.** Napide GPU-de pühendamine meeskondadele, kes jätavad need alakasutatuks.
- **Partiidesse jaotamist ega vahemälu pole.** Iga päringu eraldi teenindamine ja jagatud konteksti ümberarvutamine.
- **Suurim mudel vaikimisi.** Kalli mudeli kasutamine, kus väike teeks töö ära.
- **Kulupimedus.** Omistamist, eelarveid ega päringu kohta kulu nähtavust pole enne arve saabumist.
- **Versioonimata viiped.** Viipade muutmine tootmises ilma versioonimise või hindamisväravata.
- **Sabaviivituse hooletusse jätmine.** Keskmise viivituse optimeerimine, samal ajal kui kasutajad kannatavad aeglase saba käes.
- **Vaikne lukustus.** Sügav ehitamine ühe pakkuja teenindusvirnale ilma teisaldatavuseta.

## Küpsusmudel

1. **Algatamine.** Ad hoc GPU jaotus, mis reageerib sellele, kes kõige valjemini küsib, partiidesse jaotamist ega vahemälu pole, kulu nähtavust pole enne arve saabumist, viiped redigeeritakse otse ja versioonimata, minimaalne jälgimine.
2. **Arendamine.** Mõned meeskonnad võtavad kasutusele jagatud ajastamise, vahemälu ja versioonihalduses viiped, kuid praktika on organisatsioonis ebajärjekindel: üks rühm jaotab partiidesse ja hindab, samal ajal kui teine teenindab ikka iga päringut eraldi ja muudab viipasid käsitsi.
3. **Standardimine.** Dokumenteeritud sillutatud tee platvorm on jõustatud organisatsiooni ulatuses: jagatud ajastamine kvootide ja prioriteetidega, standardne partiidesse jaotamine, vahemällu salvestamine ja õige suuruse valik, vektortaristu otsinguks, automatiseeritud hindamistorustikud, mis väravdavad iga viiba või mudeli muudatust, ning kulu omistamine meeskondadele ja kasutusjuhtudele.
4. **Juhtimine.** Platvormi mõõdetakse ja kontrollitakse lähtetasemete vastu: kiirendi kasutusastet, kulu kasuliku tulemuse kohta, sabaviivitust, otsingu saagist ja muudatuse kohta kvaliteedi regressioone jälgitakse häirete ja lävedega, kulu omab iga meeskond ning muudatuse jätka-või-peata otsustatakse tõendite, mitte intuitsiooni põhjal.
5. **Orkestreerimine.** Taristu paraneb pidevalt ja kohandub: marsruutimine, partiidesse jaotamine ja skaleerimine häälestavad end elavate kulu- ja kvaliteedisignaalide järgi, maht tasakaalustatakse ümber meeskondade vahel ning pilve, kohapealse ja suveräänsete sihtmärkide vahel, kui nõudlus ja piirangud nihkuvad, teisaldatavust harjutatakse ning taristuplaneerimine on lõimitud toote, turbe ja hankega.

## Arutelumõtted

- Kuidas tõsta kiirendi kasutusastet, nälgutamata prioriteetseid töökoormusi?
- Kus on õige partiidesse jaotamise ja vahemällu salvestamise tasakaal teie viivitusnõuete jaoks?
- Millal õigustab kohapealne või suveräänne juurutus oma kulu pilve ees?
- Kuidas omistada ja kontrollida tehisintellekti kulutusi üle paljude meeskondade?
- Mis peaks viiba või mudeli muudatuse tootmisse jõudmist väravdama?
- Kuidas hoida teenindustaristu piisavalt teisaldatavana, et pakkujaid vahetada?

## Põhijäreldused

- Kiirendid on napid ja kallid; ajastage, jagage ja kasutage neid tahtlikult.
- Partiidesse jaotamine, vahemällu salvestamine ja mudeli õige suuruse valik on peamised hoovad kulu ja viivituse jaoks.
- Otsingurakendused vajavad hästi käitatud lõimingu- ja vektorotsingutaristut.
- LLMOps (viibaversioonimine, hindamistorustikud ja jälgitavus) on generatiivse tehisintellekti operatiivne selgroog.
- Hallake kulu jälgitavalt ja säilitage teisaldatavus lukustuse vältimiseks.

## Viited ja lisalugemine

- Chip Huyen, *Designing Machine Learning Systems*.
- Google, *Site Reliability Engineering* (Beyer, Jones, Petoff ja Murphy, toimetajad).
- Jared Kaplan jt, *Scaling Laws for Neural Language Models*.
- Reza Yazdani Aminabadi jt, *DeepSpeed Inference: Enabling Efficient Inference of Transformer Models at Unprecedented Scale*.
- Woosuk Kwon jt, *Efficient Memory Management for Large Language Model Serving with PagedAttention* (vLLM).
- Andriy Burkov, *Machine Learning Engineering*.
