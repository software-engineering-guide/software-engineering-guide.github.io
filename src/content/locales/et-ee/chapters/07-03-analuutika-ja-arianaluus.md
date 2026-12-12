# 7.3 Analüütika ja ärianalüüs

## Ülevaade ja motivatsioon

Analüütika ja ärianalüüs muudavad valitsetud, inseneeritud andmed arusaamaks ja tegevuseks. [Ärianalüüs](https://en.wikipedia.org/wiki/Business_intelligence) (BI) tähendab traditsiooniliselt aruandlust, armatuurlaudu ja iseteenindustööriistu, mis lasevad inimestel näha, mis ärisse toimub. Analüütika on laiem praktika küsida ja vastata küsimustele andmetega, alates minevikku lihtsatest kirjeldustest kuni mudeliteni, mis soovitavad, mida järgmiseks teha. Koos on need viis, kuidas organisatsioon end näeb.

Suurte meeskondade jaoks on see kiht koht, kus andmed kas teenivad oma koha või muutuvad segaduse allikaks. Kui tuhanded töötajad saavad ise aruandeid ehitada, ei ole risk liiga vähene teave, vaid liiga palju vastuolulist teavet: kolm armatuurlauda näitavad kolme erinevat tulunumbrit, igaüks kaitstav, ükski autoriteetne. Ettevõtted elavad ja surevad juhatuse slaidide ja regulatiivsete esildiste numbritega. Valitsusasutused raporteerivad seadusandjatele, järelevalveasutustele ja avalikkusele. Mõlemas on mõõdik, mis tähendab erinevatele inimestele erinevat, kohustus. Diagramm, mis eksitab, isegi süütult, võib juhtida kalleid valesid otsuseid või õõnestada avalikku usaldust.

Võtmeidee selle taltsutamiseks mastaabis on [semantiline kiht](https://en.wikipedia.org/wiki/Semantic_layer): valitsetud keskne mõõdikute ja dimensioonide definitsioon, millest iga tööriist ja aruanne tõmbab, nii et „aktiivne klient“ või „kuutulu“ arvutatakse kõikjal ühel kokkulepitud viisil. Selle idee ümber asuvad ausa visualiseerimise, tahtliku armatuurlaua disaini ja hajutuse haldamise distsipliinid, mida iseteenindus paratamatult toodab. See peatükk näitab, kuidas anda inimestele lai juurdepääs andmetele, loobumata ühest tõeversioonist.

## Põhiprintsiibid

- Igal olulisel mõõdikul peaks olema üks valitsetud definitsioon, mida kasutatakse kõikjal.
- Sobitage analüütika tüüp küsimusega: kirjelda, diagnoosi, prognoosi või ettekirjuta.
- Iseteenindus on võimas, kuid peab olema valitsetud mõõdikute hajutuse vältimiseks.
- Diagrammid peavad olema ausad; eesmärk on arusaam, mitte veenmine moonutuse kaudu.
- Armatuurlauad peaksid juhtima otsuseid, mitte ainult andmeid kuvama.
- Sertifitseerige usaldusväärne sisu, et tarbijad teaksid, millele toetuda.
- Kureerige ja pensionistage; rohkem armatuurlaudu ei tähenda rohkem sisenägemust.
- Põimige analüütika sinna, kus otsuseid tehakse, mitte ainult eraldi BI-portaali.

## Soovitused

### Mõistke nelja analüütikatüüpi

Kirjeldav analüütika raporteerib, mis juhtus. Diagnostiline analüütika selgitab, miks see juhtus. [Prognoosiv analüütika](https://en.wikipedia.org/wiki/Predictive_analytics) prognoosib, mis tõenäoliselt juhtub. [Ettekirjutav analüütika](https://en.wikipedia.org/wiki/Prescriptive_analytics) soovitab, mida selle vastu teha. Enamik organisatsioone investeerib üle kirjeldavatesse armatuurlaudadesse ja alainvesteerib diagnoosi ja tegevusse. Lükake oma tööd sellel redelil tahtlikult ülespoole. Siduge iga oluline mõõdik võimega põhjustesse süveneda ning ühendage prognoosid konkreetsete otsuste ja sekkumistega. Nii muudab analüütika käitumist, mitte ainult ei kirjelda seda.

### Ehitage semantiline kiht ja valitsege mõõdikuid

Määratlege mõõdikud ja dimensioonid üks kord keskses semantilises kihis ning laske igal BI-tööriistal, märkmikul ja põimitud aruandel arvutada nende definitsioonide põhjal. See tapab klassikalise lahknevate numbrite probleemi. See muudab ka mõõdikuloogika versioonihalduses olevaks, testitavaks ja ülevaadatavaks. Valitsege mõõdikuid nagu API-t: igal sertifitseeritud mõõdikul on omanik, selge definitsioon ja muudatuslogi. Hoidke sertifitseeritud mõõdikud eksperimentaalsetest eraldi, et tarbijad teaksid, mis on autoriteetne.

### Võimaldage iseteenindust kaitsepiirete sees

Andke analüütikutele ja ärikasutajatele iseteenindusjuurdepääs andmete uurimiseks. Keskmised BI-meeskonnad ei saa vastata igale küsimusele ja kitsaskohad lihtsalt tõukavad inimesi arvutustabelite poole. Kuid pakkuge kaitsepiirdeid: kureeritud sertifitseeritud andmekogumid, semantiline kiht järjepidevate mõõdikute jaoks, mallid ja koolitus. Eesmärk on lihtne: tehke lihtne tee valitsetud definitsioone kasutavaks. Märgistage sisu tasemed (sertifitseeritud, meeskonna toetatud ja isiklik), et uurimisvabadus ei maskeeruks ametlikuks tõeks.

### Kavandage armatuurlauad otsuste jaoks

Alustage iga armatuurlauda otsusest, mida see toetab, ja publikust, kes selle teeb. Juhtige vähestest mõõdikutest, mis loevad. Pakkuge konteksti (sihid, trendid, võrdlused), et numbrid oleksid tõlgendatavad, ja võimaldage süvitsiminekut diagnoosimiseks. Vastupanege kiusatusele toppida iga saadaolev diagramm ühele lehele. Armatuurlaud, mis vastab küsimusele „kas oleme graafikus ja kui mitte, kuhu vaadata?“, on palju väärtuslikum kui see, mis näitab viitkümmend mõõdikut, mille põhjal keegi ei tegutse.

### Praktiseerige ausat andmete visualiseerimist

Valige diagrammitüübid, mis andmetele sobivad: jooned ajas toimuvate trendide jaoks, tulbad kategooriate vahelisteks võrdlusteks. Vältige sektordiagramme kõige jaoks peale paari lõigu. Alustage tulpdiagrammi telgi nullist, hoidke skaalad järjepidevatena ja vältige topelttelgi, mis toodavad valekorrelatsioone. Kasutage värvi eesmärgipäraselt ja ligipääsetavalt, mitte dekoratiivselt. Märgistage selgelt ja näidake ebakindlust seal, kus see loeb. Test on lihtne: kas teadlik vaataja jõuaks samale järeldusele, mida andmed toetavad, või on disain tõuganud ta teisele?

### Kureerige sisu ja võitlege hajutusega

Iseteenindus ilma kureerimiseta toodab tuhandeid aegunud, dubleeritud ja hüljatud armatuurlaudu. Võtke kasutusele elutsükli haldus: jälgige kasutust, arhiveerige kasutamata sisu, eemaldage duplikaadid ja sertifitseerige perioodiliselt ülejäänu uuesti. Tehke sertifitseeritud kataloog hõlpsasti leitavaks, et inimesed kasutaksid usaldusväärset sisu uuesti, mitte ehitaksid seda uuesti. Väiksem komplekt usaldusväärseid, hästi hooldatud armatuurlaudu on parem kui laialivalguv surnuaed.

### Põimige analüütika ja operatiivaruandlus

Mitte kogu analüütika ei kuulu eraldi portaali. Põimige asjakohased mõõdikud ja aruanded otse operatiivrakendustesse, kus inimesed juba töötavad, näiteks CRM ([kliendisuhete haldus](https://en.wikipedia.org/wiki/Customer_relationship_management) süsteem), juhtumihaldussüsteem või piletitööriist, nii et sisenägemus jõuab otsustuspunkti. Operatiivaruandluse jaoks, millel on ranged viivituse või vormingu nõuded (arved, väljavõtted, regulatiivsed esildised), kasutage sihtotstarbelist aruandlust. Ärge venitage interaktiivseid armatuurlaudu tööks, millele nad halvasti sobivad.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused | Parim sobivus |
|---|---|---|---|
| Tsentraliseeritud BI-meeskond | Järjepidev, valitsetud, kvaliteedikontrolliga | Kitsaskoht, aeglane reageerima | Reguleeritud aruandlus |
| Iseteeninduslik BI | Kiire, skaleeruv, annab kasutajatele jõudu | Hajutus, ebajärjekindlad mõõdikud | Lai uurimine |
| Semantiline kiht | Üks tõde, taaskasutatav, valitsetud | Modelleerimine ja hooldus ette | Iga organisatsioon üle väikese mastaabi |
| Põimitud analüütika | Sisenägemus otsustuspunktis | Inseneerikulu, raskem valitseda | Operatiivsed töövood |
| Rikkalikud armatuurlauad | Põhjalik vaade | Ülekoormav, madal tegutsemismäär | Harva ideaalne |
| Fokusseeritud armatuurlauad | Juhib otsuseid | Nõuab toimetuslikku distsipliini | Enamik kasutusjuhtumeid |

Põhipinge on juurdepääs versus järjepidevus. BI lukustamine keskmeeskonda tagab järjepidevad numbrid, kuid näljutab organisatsiooni õigeaegsetest vastustest ja kasvatab varjuarvutustabeleid. Täielik iseteenindus annab kõigile jõudu, kuid korrutab vastuolulisi mõõdikuid ja aegunud sisu. Te ei pea poolt valima. Ühendage lai iseteenindusjuurdepääs valitsetud semantilise kihi ja sertifitseerimisega, nii et inimesed on vabad uurima, samal ajal kui olulised numbrid jäävad üheks ja usaldusväärseks.

## Küsimused meeskonnaga arutamiseks

1. **Kas olete investeerinud semantilisse kihti ja kas valitsete iga sertifitseeritud mõõdikut nagu API-t omaniku, definitsiooni ja muudatuslogiga?** Peatüki keskne idee on üks valitsetud definitsioon iga mõõdiku jaoks, mille põhjal iga tööriist, märkmik ja põimitud aruanne arvutab, mis tapab klassikalise probleemi, kus kolm armatuurlauda näitavad kolme tulunumbrit. Ettevõtete jaoks, mille juhatuse slaidid ja regulatiivsed esildised sõltuvad ühest arvust, ja asutuste jaoks, kelle avalikud väljalasked peavad sisemiste numbritega ühtima, on lahknev mõõdik otsene kohustus. Kompromiss on päris: semantiline kiht vajab modelleerimist ette ja pidevat hooldust. Tooge tõendeid: lugege kokku, mitu definitsiooni teie kõige olulisemal mõõdikul täna on ja mis ühitamine analüütikute tundides praegu maksab. Kui arv on suurem kui üks, tasub semantiline kiht end ära ja mõõdikute valitsemine omanike ja muudatuslogidega hoiab selle aja jooksul ühena.

2. **Kus on piir iseteenindusliku vabaduse ja mõõdikute hajutuse vahel ning millised kaitsepiirded hoiavad lihtsa tee valitsetuna?** Peatükk väidab, et te ei peaks valima lukustatud keskse BI ja piiramatu iseteeninduse vahel: keskmeeskonnad muutuvad kitsaskohtadeks, mis tõukavad inimesi arvutustabelite poole, samal ajal kui täielik iseteenindus korrutab vastuolulisi mõõdikuid ja aegunud armatuurlaudu. Lahendus on lai juurdepääs sertifitseeritud andmekogumite, semantilise kihi, mallide ja selgete sisutasemete (sertifitseeritud, meeskonna toetatud, isiklik) peal, et uurimine ei maskeeruks ametlikuks tõeks. Tooge konkreetsed signaalid: mitu armatuurlauda on olemas, mitut neist tegelikult kasutatakse ja kas tarbijad oskavad usaldusväärset sisu eksperimentidest eristada. Kui inimesed ei oska, peaksid sertifitseerimine ja elutsükli haldus (kasutuse jälgimine, kasutamata sisu arhiveerimine, ülejäänu uuesti sertifitseerimine) saama alaliseks praktikaks, sest väiksem usaldusväärne komplekt on parem kui laialivalguv surnuaed.

3. **Kas teie diagrammid on piisavalt ausad, et kontrolli üle elada, ja kes kontrollib, et disain toetab järeldust, mida andmed tegelikult õigustavad?** Peatükk seab selge testi: kas teadlik vaataja jõuaks samale järeldusele, mida andmed toetavad, või on disain teda mujale tõuganud? Kärbitud teljed, topelttelgi, mis toodavad valekorrelatsiooni, ja 3D-sektordiagrammid on nimetatud lõksud. Kodanikele suunatud valitsuse väljalasete ja reguleeritud esildiste jaoks õõnestab süütult eksitav diagramm avalikku usaldust või kutsub esile järelduse, seega on ausus siin valitsemismure, mitte ainult maitse. Tooge näide, kus diagramm teie organisatsioonis oma publikut eksitas, ja otsustage, kas vajate visualiseerimisstandardeid (nullist algavad tulpteljed, järjepidevad skaalad, näidatud ebakindlus), mida jõustatakse avaldatud sisul. Vastus peaks seadma ülevaatuse ootused kõigele, mis majast väljub.

4. **Millised teie armatuurlaudadest tegelikult muudavad otsust ja mis on teie kriteerium sellise pensionistamiseks, mis seda ei tee?** Peatükk nõuab, et armatuurlaud algaks otsusest, mida see toetab, ometi kogub enamik suuri organisatsioone edevusarmatuurlaudu, mida vaadatakse ja mille põhjal kunagi ei tegutseta, ning neid peetakse ekslikult andmepõhiseks kultuuriks. See loeb mastaabis, sest igal armatuurlaual on peidetud kulu: seda tuleb hooldada, selle mõõdikud semantilise kihiga ühtlasena hoida ja selle olemasolu lahjendab tähelepanu aruannetelt, mis tegutsemist tõesti juhivad. Konkureeriv tõmme on see, et inimesed tunnevad end rohkema nähtavusega turvalisemalt ja ükski meeskond ei armasta oma armatuurlaua arhiveerimist. Tooge kasutustelemeetria (kes iga armatuurlaua avab, kui sageli ja kas sellele järgneb mingi allavoolu tegevus) ja ausalt loetelu otsustest, mida teie parimad armatuurlauad peaksid teavitama. Ettevõtete jaoks toidab see portfelli kureerimist ja litsentsikulu kontrolli; valitsusasutuse jaoks vastab see ka järelevalveküsimustele, kas aruandluskulutus toodab mõõdetavat operatiivväärtust, mitte ekraane, mida keegi ei loe.

5. **Kas investeerite üle mineviku kirjeldamisse, kui väärtus on diagnoosis, prognoosis ja ettekirjutuses, ja mis viiks ühe võtmemõõdiku sellel redelil ülespoole?** Peatükk raamistab neli analüütikatüüpi (kirjeldav, diagnostiline, prognoosiv, ettekirjutav) ja hoiatab, et enamik organisatsioone kuhjab kirjeldavaid armatuurlaudu, samal ajal kui alainvesteerib diagnoosi ja tegevusse, mis tulemusi tegelikult muudavad. Suure meeskonna jaoks tähendab kirjelduses kinnijäämine, et analüütikud veedavad oma aega üle raporteerides seda, mida kõik juba teavad, samal ajal kui raskem küsimus, miks see juhtus ja mida edasi teha, jääb vastamata. Pinge on selles, et diagnostiline ja prognoosiv töö vajab sügavamat andmeinseneeriat, mudelivalitsemist ja analüütiku oskust, seega on lihtsam rahastada veel üht armatuurlauda. Tooge oma analüütikapingutuse praegune jaotus nelja tüübi vahel ja üks mõõdik, kus põhjustesse süvenemine või prognoosimine muudaks tõendatavalt otsust. Ettevõttes seob see analüütika marginaali ja riskiga; avalikus asutuses peavad prognoosiv ja ettekirjutav töö (näiteks teenuse nõudluse prognoosimine) kandma ka selgitatavuse ja õigluse kaitsemeetmeid, enne kui see kodanikke puudutavaid otsuseid teavitab.

6. **Kus peab sisenägemus saabuma tööriistadesse, milles inimesed juba töötavad, ja kus peaksite armatuurlaua asemel kasutama sihtotstarbelist operatiivaruandlust?** Peatükk eristab interaktiivset BI-d põimitud analüütikast ja sihtotstarbelisest operatiivaruandlusest, nagu arved, väljavõtted ja regulatiivsed esildised, ning hoiatab armatuurlaua venitamise eest tööks, millele see halvasti sobib. See loeb suurte meeskondade jaoks, sest esiliini töötajad lahkuvad harva oma CRM-ist või juhtumihaldussüsteemist, et eraldi BI-portaali konsulteerida, seega jääb sisenägemus, mis elab ainult portaalis, otsustusmomendil kasutamata. Konkureerivad kaalutlused on inseneerikulu ja valitsemine: mõõdikute põimimine operatiivrakendustesse on raskem ehitada ja raskem sertifitseeritud definitsioonidega ühtlasena hoida, samal ajal kui pikslitäpne aruandlus vajab ranget viivitust ja vormingut, mida armatuurlaua tööriist garanteerida ei saa. Tooge kaart sellest, kus otsuseid tegelikult tehakse ja millised neist nõuavad praegu kellegi tööriista vahetamist, et number leida. Ettevõtte jaoks kujundab see seda, kuhu inseneerivaeva investeerida; valitsusasutuse jaoks on seadusjärgsetel esildistel ja kodanikele suunatud väljavõtetel sageli õiguslikud vormingu- ja säilitamisreeglid, mis teevad sihtotstarbelise aruandluse kohustuslikuks, mitte valikuliseks.

## Sektori vaade

**Idufirma.** Määratlege oma käputäis põhimõõdikuid üks kord, isegi kerges tööriistas, et juhatuse slaidid ja tooteline armatuurlaud kunagi ei lahkneks. Jätke raske semantilise kihi platvorm vahele: üks jagatud definitsioonide allikas ja üks lühike usaldusväärsete armatuurlaudade nimekiri on piisav, kuni meeskond on pisike. Kiirus loeb siin rohkem kui lihv, seega eelistage hallatud BI-tööriista, mille saate täna oma lao poole suunata, kõigele, mida peaksite ehitama.

**Väikeettevõte.** Ilma pühendatud BI-spetsialistita toetuge analüütikale, mis on juba põimitud tööriistadesse, mida omate, nagu teie CRM või raamatupidamistarkvara, mitte seadke üles eraldi platvormi. Raamistage valik ostmise versus ehitamise vahel ja laske ostmisel vaikimisi võita; teie risk on arvutustabelikultuur, kus igaüks kannab erinevat „tulu“ numbrit, seega leppige kokku mõned definitsioonid, mis loevad, ja kirjutage need üles. Eelistage tööriistu, mis teevad sertifitseeritud aruannete jagamise lihtsaks ja kogemata hargnemise raskeks.

**Suurettevõte.** Põhiprobleem on järjepidevus paljude meeskondade üle: investeerige valitsetud semantilisse kihti, sertifitseerige usaldusväärne sisu ja hallake armatuurlaudade hajutust jätkuva elutsüklina omanike, kasutuse jälgimise ja uuesti sertifitseerimisega. Käsitlege iga sertifitseeritud mõõdikut nagu API-t definitsiooni, omaniku ja muudatuslogiga ning eraldage sertifitseeritud sisu eksperimentaalsest, et iseteenindus ei maskeeruks ametlikuks tõeks. Eelarvestage modelleerimise ja kureerimise vaev selgesõnaliselt, sest mastaabis on alternatiiv analüütikud, kes ühitavad lahknevaid numbreid lõputult.

**Riigisektor.** Avaldatud arvud peavad ühtima sisemistega ja elama üle avaliku ning seadusandliku kontrolli, seega on valitsetud semantiline kiht ja jõustatud visualiseerimisstandardid (nullist algavad teljed, ausad skaalad, näidatud ebakindlus) vastutuse nõuded, mitte meeldivused. Hankereeglid võivad piirata, milliseid BI-tööriistu saate osta, ja nõuda andmete teisaldatavust, seega vältige lukustumist ühe tarnija patenteeritud mõõdikuloogikasse. Hoidke sertifitseeritud avalikud väljalasked eksperimentaalsest analüüsist eraldi ja andke kodanikele diagramme, mis on piisavalt ausad, et teadlik vaataja jõuaks järelduseni, mida andmed tegelikult õigustavad.

## Näited

**Idufirma.** Varase faasi turuplatsil pidas kumbki kahest asutajast oma arvutustabelit „kuutulu“ kohta ja numbrid ei kattunud kunagi päris, kui nad juhatuse slaide ette valmistasid. Nad määratlesid mõõdiku üks kord väikeses semantilises kihis, suunasid ühe BI-tööriista selle poole ja märgistasid ühe lühikese armatuurlaudade nimekirja usaldusväärseteks, mida kõik peaksid kasutama. Aruandlus läks pühapäevaõhtusest ühitamisest lingiks, mille nad said enesekindlalt avada.

**Suurettevõte.** Telekommunikatsiooniettevõte kannatas selle all, et rahandus, turundus ja operatsioonid raporteerisid igaüks erinevat „aktiivsete tellijate“ arvu. See võttis kasutusele semantilise kihi, mis määratleb iga põhimõõdiku üks kord, migreeris armatuurlauad sellest arvutama ja sertifitseeris kureeritud usaldusväärsete aruannete komplekti, arhiveerides samal ajal tuhandeid aegunuid. Juhatuse aruandlus lakkas olemast ühitamisharjutus ja iseteeninduse kasutuselevõtt kasvas, sest inimesed usaldasid numbreid.

**Riigisektor.** Rahvatervise osakond ehitas sertifitseeritud armatuurlauad, mis tõmbavad valitsetud semantilisest kihist, nii et juhtumite arvud ja määrad arvutatakse identselt sisemises otsustamises ja avalikes väljalasetes. Visualiseerimisstandardid hoiavad kodanikele avaldatud diagrammid ausana (nullist algavad teljed, selged ebakindlusribad), mis kaitseb avalikku usaldust. Põimitud aruanded toovad kohalikud mõõdikud esile juhtumihaldustööriistades, mida esiliini töötajad juba kasutavad.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Hästi juhitud analüütika ja BI ROI tuleb kiiremetest paremates otsustest ja raiskamise vähendamisest. Kui inimesed usaldavad ühte numbrikomplekti, lõpevad koosolekud olemast vaidlused selle üle, kelle arvutustabel on õige, ja muutuvad aruteludeks selle üle, mida teha. Iseteenindus vähendab keskmeeskondade tööjääki ja semantiline kiht hoiab ära lahknevate mõõdikute ühitamise korduva kulu. Ausad, otsustele keskendunud armatuurlauad tõstavad määra, millega sisenägemus muutub tegevuseks.

Kasutuselevõtu kulu hõlmab BI-platvormi litsentsimist, semantilise kihi ehitamist ja hooldamist, kureerimisvaeva ja koolitust. Kaaluge seda mitte-omaksvõtmise kulu vastu: analüütikud ja juhid raiskavad tunde vastuoluliste arvude ühitamisele, otsused tehtud eksitavate diagrammide põhjal, hooldamata armatuurlaudade kuhi ning avalikus keskkonnas õõnestatud usaldus, kui avaldatud numbrid üksteisele vastu räägivad. Juhtkonnale on argument lihtne. Valitsetud semantiline kiht pluss kureeritud iseteenindus on vahe selle vahel, kas andmed on vara, mida kõik usaldavad, või püsiv segaduse ja ümbertöö allikas.

## Antimustrid ja lõksud

- Iga meeskond arvutab võtmemõõdikuid omal viisil, toodetes vastuolulisi numbreid.
- Armatuurlauad, mis on ehitatud kõike kuvama, mitte otsust toetama.
- Eksitavad diagrammid (kärbitud teljed, topelttelgi, 3D-sektordiagrammid), mis moonutavad järeldusi.
- Iseteeninduse käsitlemine valitsemise asendajana, mitte selle täiendajana.
- Tuhanded aegunud, dubleeritud armatuurlauad ilma elutsükli haldamiseta.
- Edevusarmatuurlauad, mille põhjal keegi ei tegutse, peetuna ekslikult andmepõhiseks kultuuriks.
- Interaktiivse BI venitamine pikslitäpsete regulatiivsete dokumentide tootmiseks.
- Sertifitseerimise puudumine, nii et tarbijad ei oska usaldusväärset sisu eksperimentidest eristada.

## Küpsusmudel

1. **Algatamine.** Aruanded ehitatakse ad hoc arvutustabelites, mõõdikud on määratletud ebajärjekindlalt ja diagrammid on sageli eksitavad. Semantilist kihti, sertifitseerimist ega kureerimist pole, seega on lahknevad numbrid norm.
2. **Arendamine.** BI-tööriist on paigas mõne jagatud armatuurlauaga, kuid mõõdikute definitsioonid ikka lahknevad meeskondade vahel. Iseteenindus on kontrollimatu ja hajutus algab; mõned rühmad võivad mõõdikuid hoolikalt modelleerida, kuid praktika on ebajärjekindel ja midagi ei jõustata organisatsiooni ulatuses.
3. **Standardimine.** Semantiline kiht määratleb põhimõõdikud üks kord, dokumenteeritult ja jõustatult üle iga tööriista ja aruande. Sertifitseeritud sisu eristatakse eksperimentaalsest, iseteenindus toimib kaitsepiirete sees, visualiseerimisstandardid on avaldatud ja sisu elutsükli haldus on alaline praktika, mitte aeg-ajalt korrastus.
4. **Juhtimine.** Analüütikamaastikku mõõdetakse lähtetasemete vastu. Armatuurlaudade kasutust jälgitakse ning kasutamata sisu kvantifitseeritakse ja pensionistatakse rütmiga; võtmemõõdikute lahknevate definitsioonide arvu jälgitakse ühe suunas; diagrammiülevaatuse vastavust, iseteeninduse kasutuselevõttu ja vastuseni jõudmise aega jälgitakse; ning ühitamiskulu ja mõõdikumuudatuse etteaega mõõdetakse, et triiv sertifitseeritud definitsioonidest tabataks ja parandataks tõendite põhjal.
5. **Orkestreerimine.** Mõõdikuid valitsetakse nagu API-sid omanike ja muudatuslogidega, analüütika ulatub kirjeldavast ettekirjutavani ja ühendub konkreetse tegevusega ning aruanded on põimitud otsustuspunktidesse. Organisatsioon usaldab ühte tõeversiooni kõikjal, piirab aktiivselt hajutust ning skoopib ja sertifitseerib oma analüütikat pidevalt uuesti, kui äri ja selle küsimused muutuvad.

## Arutelumõtted

- Mitu erinevat definitsiooni teie kõige olulisemal mõõdikul täna on?
- Millised teie armatuurlaudadest tegelikult muudavad otsust ja millist lihtsalt vaadatakse?
- Kus on diagramm teie organisatsioonis oma publikut eksitanud, süütult või mitte?
- Kas investeerite üle mineviku kirjeldamisse versus diagnoosimisse ja tegutsemisse?
- Mida sisu sertifitseerimistase teeks usaldusele ja taaskasutusele teie organisatsioonis?
- Kuidas tasakaalustate kodanike või reguleerijate vajaduse ausate diagrammide järele kiusatusega veenvate poole?

## Põhijäreldused

- Määratlege iga oluline mõõdik üks kord valitsetud semantilises kihis, mida kasutatakse kõikjal.
- Lükake analüütikat redelil ülespoole kirjeldavast diagnostilise, prognoosiva ja ettekirjutavani.
- Võimaldage iseteenindust kaitsepiirete sees; sertifitseerige usaldusväärne sisu.
- Kavandage armatuurlauad otsuste ümber, mitte saadaolevate andmete ümber.
- Tehke iga diagramm ausaks; eesmärk on arusaam, mitte veenmine.
- Kureerige halastamatult ja pensionistage aegunud sisu hajutuse vastu võitlemiseks.
- Põimige analüütika otsustuspunkti ja kasutage sihtotstarbelist operatiivaruandlust.

## Viited ja lisalugemine

- Edward Tufte, "The Visual Display of Quantitative Information."
- Stephen Few, "Show Me the Numbers" ja "Information Dashboard Design."
- Cole Nussbaumer Knaflic, "Storytelling with Data."
- Alberto Cairo, "How Charts Lie."
- Ralph Kimball ja Margy Ross, "The Data Warehouse Toolkit."
- Darrell Huff, "How to Lie with Statistics."
- Benn Stancil ja teised, kirjutised semantilisest kihist ja mõõdikute hoidlatest.
