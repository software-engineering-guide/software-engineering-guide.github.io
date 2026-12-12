# 6.8 Tehisintellekti hindamine ja testimine

## Ülevaade ja motivatsioon

Tavalise tarkvara testimine toetub lohutavale eeldusele: sama sisendi korral tagastab programm sama väljundi ja saate täpselt väita, milline see väljund peaks olema. Tehisintellekt rikub selle eelduse. Mudel võib vastata samale küsimusele kahel erineval viisil, mõlemad vastuvõetavad. Seda võib hinnata skaalal valest geniaalseni, mitte läbi või kukkumisena. Ja sageli puudub üks õige vastus, mille vastu väita. Seega muutub hindamise distsipliin, mõõtmine, kui hästi mudel käitub paljudes representatiivsetes juhtumites, mitte ühe väljundi kontrollimine ühe oodatud väärtuse vastu, iga usaldusväärse tehisintellektisüsteemi selgrooks. Kui meeskonnad tarnivad tehisintellekti funktsioone, mis neid piinlikkusse ajavad, on algpõhjus peaaegu alati see, et neil polnud enne väljalaset tõsist viisi kvaliteeti mõõta.

Suurte meeskondade jaoks on hindamine see, mis teeb muudatuse ohutuks. Te vahetate mudeleid, kirjutate viipasid ümber, häälestate otsingut ja lisate tööriistu ning iga selline muudatus võib vaikselt halvendada käitumist, mida pidasite kindlaks. Ilma korratava viisita kvaliteeti mõõta on iga muudatus hasartmäng ja iga regressiooni avastab kasutaja. See peatükk on mõõtmise kaaslane ehitamise peatükkidele: generatiivne tehisintellekt ja LLM-rakendused (peatükk 6.3), tehisintellekti agendid ja agentsed süsteemid (peatükk 6.7) ning masinõppe inseneeria ja MLOps (peatükk 6.2). See laiendab teie üldist testimisstrateegiat (peatükk 2.4) tõenäosuslikku maailma.

Ettevõtte ja valitsuse keskkonnad tõstavad panuseid veelgi. Ettevõte, mis käitab kümneid tehisintellekti funktsioone, vajab jagatud hindamisplatvormi, et iga meeskond ei leiutaks hindamist nullist. Valitsusasutus vajab hindamist, mis on dokumenteeritud ja auditeeritav, sest „me testisime seda“ peab muutuma „siin on tõendid, andmekogum, mõõdik ja kinnitus“. Hindamine on koht, kus vastutustundlik ja usaldusväärne tehisintellekt (peatükk 6.5) lakkab olemast väärtusavaldus ja muutub millekski, mida saate reguleerijale näidata.

## Põhiprintsiibid

- Käsitlege hindamist esmajärgu tootena, mitte järelmõttena, mis enne käivitamist külge keeratakse.
- Mõõtke representatiivsete andmetega, mis peegeldavad päris kasutust, mitte mänguasjanäidetega, mis mudelit meelitavad.
- Ühendage võrguühenduseta hindamine kiireks iteratsiooniks võrgus hindamisega tõe saamiseks.
- Kasutage inimlikku otsustust oma ankruna ja kalibreerige iga automatiseeritud hindaja selle vastu.
- Kaitske oma hindamiskomplekte saastumise eest, vastasel juhul valetavad teie numbrid teile.
- Ühendage hindamised pidevasse integreerimisse väravatena, et kvaliteet ei saaks vaikselt regresseeruda.
- Jätkake tootmises mõõtmist, sest kvaliteet triivib isegi siis, kui teie kood seda ei tee.

## Soovitused

### Võtke omaks hindamispõhine arendus

Enne viiba häälestamist või mudeli valimist kirjutage hindamine. See peegeldab testipõhist arendust: määratlete, mida „hea“ mõõdetavalt tähendab, seejärel ehitate selle poole. Hindamine tähendab siin sisendite andmekogumit koos skoorimismeetodiga, mis tagastab iga väljundi kohta arvu või hinde. Alustage väikeselt. Kakskümmend hoolikalt valitud juhtumit, mis peegeldavad päris kasutaja kavatsust, võidavad tuhat juhuslikku. Kasvatage komplekti, kui õpite, kus süsteem ebaõnnestub, lisades iga tootmisrikke tagasi püsiva juhtumina, et sama viga ei saaks märkamatult tagasi tulla.

Hindamispõhine arendus muudab meeskonna käitumist. Kui „hea“ definitsioon on kirjutatud ja käivitatav, muutuvad vaidlused selle üle, kas muudatus aitas, kontrollitavaks, mitte maitseasjaks. Tehke hindamiskomplekt ülevaadatud artefaktiks versioonihalduses, otse viipade ja koodi kõrval, mida see mõõdab.

### Eraldage võrguühenduseta ja võrgus hindamine ning kasutage mõlemat

Võrguühenduseta hindamine käitab fikseeritud andmekogumit läbi teie süsteemi kontrollitud keskkonnas, kiiresti, odavalt ja korratavalt, et saaksite versioone võrrelda enne, kui midagi tarnitakse. Võrgus hindamine mõõdab elavat süsteemi päris kasutajatega mõõdikute kaudu nagu ülesande lõpetamine, eskalatsioonimäär, pöidlad üles ja alla tagasiside ning allavoolu ärituleamused. Võrguühenduseta ütleb, kas muudatus on tõenäoliselt ohutu; võrgus ütleb, kas see tegelikult töötas. Vajate mõlemat, sest võrguühenduseta komplektid ei hõlma iial täielikult tegelikkust ja võrgus signaalid saabuvad liiga hilja, et olla teie ainus kaitsepiire.

Ühendage need kaks tsükliks. Kui võrgus mõõdikud langevad või kasutajad märgivad halva vastuse, jäädvustage see juhtum, märgendage see ja koondage see võrguühenduseta komplekti. Suunake eksperimendid läbi sama kontrollitud võrdluse, mida kasutate mis tahes tootemuudatuse jaoks, mis on tooteanalüütika ja eksperimenteerimise (peatükk 7.4) territoorium. A/B-test, mis näitab, et uus mudel tõstab ülesande edu, on väärt rohkem kui ükski võrguühenduseta skoor, ometi on just võrguühenduseta skoor see, mis lasi teil testi julgeda käivitada.

### Ehitage representatiivsed hindamiskomplektid ja kaitske saastumise vastu

Teie hindamine on nii aus kui selle andmed. Ehitage kuldsed andmekogumid, kureeritud sisendite kogumid kontrollitud oodatud väljundite või skoorimisrubriikidega, mis peegeldavad päris jaotust sellest, mida kasutajad küsivad: tavalised juhtumid, haruldased, kuid kriitilised juhtumid, vastasseisu juhtumid ja need, mida teie süsteem praegu valesti saab. Stratifitseerige need, et saaksite lugeda kvaliteeti segmendi kaupa, mitte peita ebaõnnestuvat kategooriat korraliku keskmise sisse. Laske valdkonna ekspertidel oodatud vastuseid kontrollida, sest kuldne komplekt, mis on ehitatud valedele vastustele, on hullem kui mitte ühtegi.

Seejärel kaitske neid andmeid saastumise eest. Testikomplekti saastumine juhtub, kui teie hindamisnäited lekivad mudeli treeningandmetesse või viiba endasse, nii et mudel tundub hästi esinevat, sest on tegelikult vastuseid näinud. Seetõttu võib mudel avalikul võrdlusalusel särada ja teie päris liikluses komistada. Hoidke osa oma hindamisandmetest privaatsena ja ärge iial saatke neid kolmandale osapoolele, keda te usaldada ei saa. Värskendage komplekte aja jooksul. Jälgige peenemat leket, kus arendajad häälestavad viipasid käsitsi hindamiskomplekti vastu, kuni skoor on mõttetu, mis on testile ülesobitamise vorm, mitte tõeline paranemine. Hoidke välja värske komplekt, mida vaatate ainult aeg-ajalt.

### Valige mõõdikud, mis sobivad ülesandega

Sobitage oma mõõtmine väljundi kujuga. Klassifitseerimise ja ekstraheerimise jaoks, kus on õige silt, kehtivad klassikalised mõõdikud: [täpsus ja saagis](https://en.wikipedia.org/wiki/Precision_and_recall) (nendest üksustest, mille märkisite, kui paljud olid õiged, ja õigetest üksustest, kui palju leidsite), neid tasakaalustav [F-skoor](https://en.wikipedia.org/wiki/F-score) ja täpse vaste täpsus. Kõige jaoks, kus enesekindel tõenäosus loeb, mõõtke [kalibreeritust](https://en.wikipedia.org/wiki/Calibration_(statistics)), kas väidetud 80-protsendiline kindlus on õige umbes 80 protsendil ajast, sest hästi kalibreeritud mudel, mis teab, millal ta on ebakindel, on palju ohutum kui ülekindel.

Generatiivsed väljundid on raskemad. Viitepõhised mõõdikud nagu [BLEU](https://en.wikipedia.org/wiki/BLEU) ja ROUGE, algselt ehitatud masintõlke ja kokkuvõtete tegemiseks, võrdlevad genereeritud teksti viitetekstiga, lugedes kattuvaid sõnu ja fraase. Need on odavad ja korratavad ning on kvaliteedi nõrgad asendajad: need premeerivad pinnakattuvust ja karistavad õiget vastust, mis on sõnastatud viitest erinevalt. Kasutage neid jämedate regressioonisignaalidena, mitte oma „hea“ definitsioonina. Lahtise otsaga ülesannete jaoks töötab rubriigipõhine skoorimine paremini: määratlege selgesõnalised kriteeriumid (kas see on põhjendatud, täielik, ohutu ja õigesti vormindatud) ja skooritage igaüht. Rubriigid teevad subjektiivse kvaliteedi loetavaks ja ülevaadatavaks.

### Kasutage LLM-i kohtunikuna, kuid kalibreerige seda inimeste vastu

Generatiivse väljundi käsitsi hindamine ei skaleeru, seega kasutavad meeskonnad üha enam tugevat [suurt keelemudelit](https://en.wikipedia.org/wiki/Large_language_model) automatiseeritud kohtunikuna, viibates sellele sisendit, väljundit ja rubriiki ning paludes skoorida. See LLM-kui-kohtunik lähenemine on kiire ja üllatavalt suutlik ning kannab päris eelarvamusi, mida peate haldama. Kohtunikud kalduvad eelistama pikemaid vastuseid, eelistavad paarivõrdluses esimest näidatud valikut (positsiooniliku eelarvamus), premeerivad oma kirjutusstiili ja neid võib mõjutada sujuv, kuid vale arutlus. Kontrollimata annab kallutatud kohtunik teile enesekindlaid täpseid valesid numbreid.

Kalibreerige kohtunik inimsiltide vastu. Laske inimestel valimit hinnata, siis kontrollige, kui hästi mudelikohtunik nendega nõustub, ja jätkake kohtuniku viiba häälestamist, kuni kokkulepe on piisavalt kõrge, et usaldada. Vähendage teadaolevaid eelarvamusi tahtlikult: randomiseerige valikute järjekord, kontrollige pikkust ja paluge rubriigiga ankurdatud skoori põhjendustega, mitte paljast arvu. Käsitlege kohtunikku mõõteriistana, mis vajab perioodilist ümberkalibreerimist, mitte fikseeritud oraakliga. Kohtuniku ehitamisel kasutage vaikimisi kõige suutlikumat saadaolevat mudelit, sest nõrk kohtunik on nõrk joonlaud.

### Hoidke inimesed tsüklis tõe jaoks

Inimhinnang jääb ankruks, mille vastu iga automatiseeritud mõõdikut mõõdetakse, seega investeerige selle hästi tegemisse. Kirjutage selged annoteerimisjuhised, koolitage oma annoteerijaid ja mõõtke annoteerijatevahelist kokkulepet, määra, mil sõltumatud ülevaatajad annavad samale juhtumile sama hinde. Madal kokkulepe tähendab tavaliselt, et teie rubriik on mitmetähenduslik, mitte et teie ülevaatajad on hooletud, seega parandage rubriiki. Kõrge panusega valdkondade jaoks kasutage kvalifitseeritud eksperte, mitte rahvahulgatöötajaid, kellel puudub kontekst õigusliku või meditsiinilise vastuse hindamiseks.

### Harjutage punase meeskonnaga ohutust ja vastasseisu töökindlust

Standardsed hindamiskomplektid mõõdavad, kas süsteem teeb mõistlike sisendite puhul õiget. [Punase meeskonna harjutus](https://en.wikipedia.org/wiki/Red_team), oma süsteemi tahtlik ründamine, et leida, kus see väärkäitub, mõõdab, mis juhtub surve all. Sondeerige viiba süstimist, kaitsest läbimurdeid, ohtlikku sisu, privaatsuslekkeid ja kallutatud väljundeid. Tehke see korratavaks komplektiks, mitte ühekordseks harjutuseks: muutke iga edukas rünnak püsivaks regressioonijuhtumiks, et parandatud haavatavus jääks parandatuks. See töö seostub otse vastutustundliku ja usaldusväärse tehisintellektiga (peatükk 6.5) ning reguleeritud keskkondades on see sageli tõend, mis rahuldab ohutusülevaatuse.

### Hinnake agente otsast lõpuni ülesande edu järgi

Agente, kes planeerivad ja tegutsevad paljudes sammudes, ei saa hinnata ühe väljundi kaupa. See, mis loeb, on, kas kogu ülesanne õnnestus: kas agent broneeris kohtumise, lahendas pileti või lõpetas töövoo õigesti ja ohutult. Ehitage ülesandetaseme hindamised liivakastiga keskkonnas, kus agent saab tegutseda realistlike, kuid ohutute fikstuuride vastu, ja skooritage lõpptulemusi pluss trajektoori, see tähendab sammude ja tööriistakutsete jada, mille ta sinna jõudmiseks tegi. Õige vastus, milleni jõuti ohtliku või raiskava tee kaudu, on ikka probleem. See on hädavajalik tehisintellekti agentide ja agentsete süsteemide jaoks (peatükk 6.7), kus üksik vale tegevus võib kaasa tuua päris tagajärgi.

### Ühendage hindamised CI-ga ja jälgige tootmist

Tehke hindamine automaatseks. Käitage oma võrguühenduseta komplekti [pidevas integreerimises](https://en.wikipedia.org/wiki/Continuous_integration) (CI) iga viiba, mudeli või otsingu muudatuse korral ja väravdage liitmisi sellega nagu väravdate ühiktestidega, praktika, mis on juurdunud teie laiemas testimisstrateegias (peatükk 2.4). Kuna skoorid on mürarikkad, väravdage lävede ja trendide alusel, mitte nõudke täiuslikku käiku, ning ebaõnnestage ehitus, kui võtmemõõdik langeb alla oma põranda või regresseerub üle seatud varu. Seejärel jätkake vaatamist tootmises: jälgige kvaliteedisignaale, väljundi jaotusi ja sisendi triivi, et tabada aeglast halvenemist, mille võrguühenduseta testid kahe silma vahele jätavad, mis seostub masinõppe inseneeria ja MLOps'i (peatükk 6.2) jälgitavuse praktikatega. Mudel, mis oli käivitamisel täpne, võib laguneda, kui maailm, mida see kirjeldab, selle all muutub.

## Kompromissid: plussid ja miinused

| Hindamislähenemine | Plussid | Miinused | Parim, kui |
|---|---|---|---|
| Inimhindamine | Kõrgeim ustavus, tabab nüansse | Aeglane, kulukas, raske skaleerida | Tõde, kõrge panus, kohtunike kalibreerimine |
| LLM-kui-kohtunik | Kiire, odav, skaleerub suurtele komplektidele | Kallutatud, vajab kalibreerimist | Sagedased võrguühenduseta käigud generatiivsel väljundil |
| Viitepõhised mõõdikud (BLEU, ROUGE) | Odavad, deterministlikud, korratavad | Kvaliteedi nõrk asendaja | Jämedad regressioonisignaalid, mitte lõplikud otsused |
| Klassikalised mõõdikud (täpsus, saagis, F-skoor) | Objektiivsed, hästi mõistetud | Sobivad ainult ülesannetele õigete siltidega | Klassifitseerimine, ekstraheerimine, otsing |
| Avalikud võrdlusalused | Võrreldavad üle mudelite, seadistust pole | Saastumine, halb sobivus teie ülesandega | Varane mudelite lühinimekiri, mitte väljalaskevärawad |
| Võrgus hindamine (A/B, tagasiside) | Peegeldab päris kasutajaid ja tulemusi | Aeglane, saabub pärast kokkupuudet | Kinnitamine, et muudatus tegelikult aitas |

Keskne pinge on kiirus versus ustavus. Inimhindamine on kõige usaldusväärsem ja vähim skaleeruv; automatiseeritud hindamine on vastupidi. Lahendus on need kihiti panna: kasutage kiireid odavaid meetodeid pidevaks iteratsiooniks, ankurdage need meetodid inimlikku otsustusse regulaarse kalibreerimise kaudu ning jätke täielik inimülevaatus kõrgeima panusega otsuste jaoks ja kontrollimiseks, et teie odavad mõõdikud ikka järgivad tegelikkust. Teine pinge on võrguühenduseta mugavus versus võrgus tõde. Võrguühenduseta komplektid lasevad teil kiiresti liikuda, kuid ei peegelda iial täielikult tootmist, seega käsitlege tugevat võrguühenduseta skoori loana ettevaatlikuks võrgus testiks, mitte tõendina, et olete valmis.

## Küsimused meeskonnaga arutamiseks

1. **Milline on meie lati „piisavalt hea“ jaoks ja kes omab hindamiskomplekti, mis seda määratleb?** Igal tehisintellekti funktsioonil on kaudne kvaliteedilävi ja kui see jääb kaudseks, seab iga insener oma tunde järgi ning vaidlused lahendab see, kes on ruumis kõige staažikam. Lati kirjutamine käivitatava hindamiskomplektina segmendi kohta sihtskooridega muudab need vaidlused mõõdetavateks küsimusteks. Tooge oma praegune edu definitsioon, selle taga olevad andmed ja aus ülevaade sellest, kes seda tegelikult hooldab, sest hindamiskomplekt ilma omanikuta mädaneb sama kiiresti kui mis tahes muu hooldamata kood. Otsustage, kas latt erineb riskitaseme järgi, sest avalikkusele suunatud õiguslik vastus peaks ületama kõrgema lati kui sisemine ajurünnaku abiline. Vastus peaks ütlema, kas keegi saab praegu tarnida tehisintellekti muudatuse ilma mõõtmiseta enda ja kasutajate vahel.

2. **Kuidas me teame, et meie hindamisnumbrid on ausad, mitte saastunud või ülesobitatud?** Skoor on kasulik ainult siis, kui see ennustab päris kvaliteeti, ja on palju viise, kuidas see seda enam ei tee: võrdlusaluse andmed lekivad treeningusse, arendajad häälestavad viipasid testikomplekti vastu, kuni number on mõttetu, või kuldne andmekogum, mis on ehitatud vastustele, mida iial ei kontrollitud. Tooge tõendeid selle kohta, kust teie hindamisandmed pärinevad, kui suur osa neist on hoitud privaatsena ja kui sageli neid värskendatakse. Arutage, kas hoiate värsket väljajäetud komplekti, mida vaatate harva, nii et teil on vähemalt üks number, mille vastu keegi pole optimeerinud. Kui te ei suuda selgitada, miks teie skoorid peaksid kehtima andmetel, mida mudel pole iial mõjutanud, mõõdate oma peegelpilti.

3. **Kus inimesed jäävad tsüklisse ja kuidas hoiame oma automatiseeritud kohtunikud nende vastu kalibreerituna?** LLM-kui-kohtunik ja viitemõõdikud lasevad teil mastaabis hinnata ning need triivivad inimlikust otsustusest eemale viisil, mis on nähtamatu, kui te ei kontrolli. Tooge praegune kokkuleppemäär automatiseeritud hindamise ja inimülevaatuse vahel, kui hiljuti seda mõõtsite ja milliste eelarvamuste (pikkus, positsioon, stiil) suhtes olete testinud. Otsustage, millised otsused nõuavad inimhindajat olenemata kulust, tavaliselt kõrgeima panusega ja need, mida kasutatakse automatiseeritud kohtuniku ümberkalibreerimiseks. Rääkige ka annotatsiooni kvaliteedist, sest ebajärjekindlate inimsiltide vastu kalibreeritud kohtunik pärib selle ebajärjekindluse. Vastus peaks tootma ümberkalibreerimise ajakava, mitte ühekordse õnnistuse.

4. **Millised tehisintellekti muudatused on täna hindamisega väravdatud ja millised jõuavad ikka kasutajateni ainult kellegi enesekindluse põhjal?** Värav, mis jookseb mõnel muudatusel, kuid mitte teistel, annab teile ohutuse illusiooni, jättes päris regressioonid libisema läbi väravdamata tee: vaikne viiba näpistus, otsingu häälestamine, mudeliversiooni tõus, mida keegi ei pidanud muudatuseks. Suure meeskonna jaoks kasvab oht iga inimesega, kes saab viipa puudutada, sest iga väravdamata tee on viis tarnida regressioon, mida ükski andmekogum iial ei näinud. Tooge muudatusetüüpide nimekiri, mis praegu käivitavad võrguühenduseta komplekti pidevas integreerimises, need, mis ei käivita, ja viimased intsidendid, mis on jälgitud väravdamata muudatuseni. Otsustage, millist läve ja trendi värav jõustab, sest mürarikas skoor nõuab põrandat ja regressioonivaru, mitte täiusliku käigu nõudmist. Ettevõtte ja valitsuse keskkondades siduge värav väljalaskekirjega endaga, nii et tõend, et muudatust mõõdeti, on osa auditijäljest, mitte kellegi kord tehtud ekraanipilt.

5. **Kui palju me hindamisele kulutame ja kas see kulu on sobitatud iga funktsiooni riskiga?** Hindamine ei ole tasuta: annotatsioonitööjõud, arvutus, mida automatiseeritud kohtunikud igal käigul põletavad, ja kuldsete andmekogumite representatiivsena hoidmise püsiv töö maksavad kõik päris raha ning meeskond, kes neid kulusid iial ei nimeta, kipub kas kõrge panusega funktsiooni alainvesteerima või kullama äraviskatavat. Konkureeriv tõmme on ustavuse ja eelarve vahel, sest kõige usaldusväärsem meetod, ekspertide inimülevaatus, on ka kõige vähem skaleeruv, seega te ei saa seda endale kõikjal lubada ja peate otsustama, kus see oma hinna teenib. Tooge praegune kulu hindamiskäigu kohta, annotatsioonitunnid funktsiooni kohta ja aus riskitase iga süsteemi jaoks, et ruum näeks, kuhu raha läheb versus kus oht elab. Ettevõtte jaoks on see tugevaim argument jagatud hindamisplatvormi jaoks, mis amortiseerib annotatsiooni ja arvutust paljude meeskondade vahel; valitsusasutuse jaoks peaks riskitase kaardistuma otse tõendite sügavusele, mida järelevalveorgan hiljem nõuab.

6. **Kui parem mudel saabub, kui kiiresti saame tõestada, kas see aitab, ja kellel on lubatud üleminek teha?** Hindamiskomplekti väärtus realiseerub kõige teravamalt päeval, mil tugevam mudel tarnitakse, sest meeskond, kes saab oma kuldseid andmekogumeid ja punase meeskonna komplekti uue mudeli vastu pärastlõunaga käitada, saab võtta kasutusele täiustusi, mida käsitsi hindav meeskond kuid kahe silma vahele jätab. Pinge on kiiruse ja ettevaatuse vahel: soovite liikuda päeval, mil parem mudel ilmub, ning ei saa lasta vahetusel vaikselt halvendada vastuste kategooriat, mida teie keskmine skoor peidab. Tooge aeg, mis praegu kulub täielikuks võrguühenduseta võrdluseks uue pakkuja vastu, kas teie hindamiskomplektid on teisaldatavad üle mudelite ja segmendid, kus regressioon loeks kõige rohkem. Reguleeritud ja avalikes keskkondades nimetage, kellel on volitus mudeli muudatus kinnitada ja millist dokumenteeritud tõendit nad nõuavad, sest kodanikule suunatud otsuse taga oleva mudeli dokumenteerimata vahetus on täpselt see muudatus, mida audiitor palub teil põhjendada.

## Sektori vaade

**Idufirma.** Ehitage väikseim aus hindamine, mida saate, ja laske sel tootega kasvada. Kahekümne kuni neljakümne päris juhtumi arvutustabel, igaühel kontrollitud oodatud vastus, mida käitab skript enne iga liitmist, võidab mis tahes avaliku võrdlusaluse teie niši jaoks ja maksab peaaegu mitte midagi. Jätke vahele jagatud platvorm ja LLM-kui-kohtunik, kuni käsitsi hindamine tegelikult haiget teeb, kuid koondage iga kasutaja teatatud rike komplekti esimesest päevast, sest see refleks on see, mis peatab sama piinlikkuse teist korda.

**Väikeettevõte.** Teil tõenäoliselt pole hindamisspetsialisti ja ostate oma tehisintellekti tööriistadesse manustatuna, seega on teie töö nõuda tõendeid, mitte neid ehitada. Küsige igalt tarnijalt, kuidas nad kvaliteeti mõõtsid, kas nad testivad teie andmetega sarnastel andmetel ja kuidas te märkaksite regressiooni pärast uuendust, mille te ise ei valinud. Hoidke väike privaatne komplekt oma päris juhtumitest, et tööriista ise kontrollida, sest vale automatiseeritud vastus, mis jõuab kliendini, maksab teile palju rohkem kui minutid, mis see kontroll võtab.

**Suurettevõte.** Auhind on jagatud hindamisplatvorm, nii et tosin meeskonda ei leiuta igaüks hindamist uuesti: ühine hoidla kuldsetele andmekogumitele, võrguühenduseta komplektid CI-s väravdatuna, registreeritud LLM-kohtuniku viiped nende kalibreerimisskooridega ja võrgus mõõdikud funktsiooni kohta. Kihistage selle peale valitsemine riskitasemetega, mis seavad nõutava lati ja kinnituse enne väljalaset, nii et kõrge panusega funktsioon läbib kõrgema värava kui sisemine abiline. Platvorm amortiseerib annotatsiooni ja arvutust üle meeskondade, mis on tugevaim põhjus selle ehitamiseks, mitte lasta igal rühmal improviseerida.

**Riigisektor.** Hindamine peab olema auditeeritav, mitte ainult tehtud, seega arhiveerige iga väljalaske jaoks andmekogumi versioon, mõõdikud, ülevaataja nimi ja kinnitus vastutuse tõendina. Punase meeskonna komplekt peaks tõestama, et süsteem keeldub poliitikat leiutamast või õigust väitmast, mida selle allikates pole, ja hange peaks nõudma tarnijatelt avalikustamist, kuidas nad mudelit hindasid, ning teie hindamisandmete teisaldatavuse andmist. Kui järelevalveorgan küsib, kuidas te teate, et tööriist on ohutu, peab vastus olema dateeritud kirje, mitte kinnitus.

## Näited

**Idufirma.** Nelja inimesega ettevõte, mis ehitab tehisintellekti lepingute ülevaatuse assistenti, alustas neljakümne päris klausli arvutustabelist, igaühel märgendatud nende majasisese juristi poolt riskiga, mida see peaks märkima. Iga viiba muudatus käitati selle komplekti vastu skriptis enne liitmist ja skoor trükiti tõmbetaotlusse. Kui kasutajad märkisid vahelejäetud klausli, läks see otse tabelisse, nii et komplekt kasvas tootega. Mahu kasvades lisasid nad LLM-kui-kohtuniku selgituse kvaliteedi hindamiseks, kuid alles pärast kontrollimist, et see nõustus juristiga valimis. Odav, privaatne ja aus võitis mis tahes avaliku võrdlusaluse nende niši jaoks.

**Suurettevõte.** Suur pank käitas tosinat tehisintellekti funktsiooni üle toe, otsingu ja sisemiste tööriistade ning iga meeskond oli hinnanud erinevalt. Nad ehitasid jagatud hindamisplatvormi: ühine koht kuldsete andmekogumite salvestamiseks, võrguühenduseta komplektide käitamiseks CI-s, LLM-kohtuniku viipade registreerimiseks nende kalibreerimisskooridega ja võrgus mõõdikute jälgimiseks funktsiooni kohta. Valitsemine istus peal riskitasemetega, mis seadsid nõutava lati ja kinnituse enne väljalaset. Uus pettuse selgitamise funktsioon ei saanud tarnida, enne kui selle hindamiskomplekt oli üle vaadatud, punase meeskonna komplekt läbitud ja selle vastutav omanik tulemustele alla kirjutanud. Platvormi taaskasutus tähendas, et meeskonnad vaidlesid oma valdkonna üle, mitte selle üle, kuidas mõõta.

**Riigisektor.** Rahvatervise asutus juurutas assistendi, et aidata töötajatel vastata toetuste küsimustele kinnitatud juhistest. Kuna vale vastus võis kellegi õigust mõjutada, pidi hindamine olema auditeeritav. Iga väljalase käitas dokumenteeritud hindamiskomplekti, mis kattis tavalisi küsimusi, äärejuhtumeid ja vastasseisu viipasid, ning tulemused, andmekogumi versioon, mõõdikud ja ülevaataja nimi arhiveeriti vastutuse tõendina. Punase meeskonna komplekt kontrollis, et süsteem keeldus leiutamast poliitikat või väitmast õigust, mida selle allikates polnud. Kui järelevalveorgan küsis, kuidas asutus teadis, et tööriist on ohutu, oli vastus dateeritud kirje, mitte kinnitus.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Hindamine tasub end ära, tehes iga teise tehisintellekti investeeringu ohutumaks ja kiiremaks. Selle investeeringutulu (ROI) ilmneb vähemate tootmisintsidentidena, kiirema iteratsioonina, sest meeskonnad saavad viipasid ja mudeleid enesekindlalt muuta, ning võimena võtta parem mudel kasutusele päeval, mil see saabub, sest saate tõestada, kas see aitab. Selge viis seda väärtustada on selle puudumise kulu: üksik avalik hallutsinatsioon, kallutatud väljund või andmeleke võib maksta parandamisel, kaotatud usalduses ja regulatiivses kokkupuutes palju rohkem kui aastate hindamistaristu. See on erinevus regressiooni leidmise vahel CI-s tasuta ja selle leidmise vahel ajalehes.

Omamise kogukulu (TCO) on päris ja väärt nimetamist. Maksate annotatsioonitööjõu, automatiseeritud kohtunike tarbitava arvutuse ja hindamiskomplektide representatiivsena hoidmise jooksva töö eest, kui kasutus nihkub. Ettevõtte mastaabis amortiseerib jagatud platvorm suurema osa sellest paljude meeskondade vahel, mis on tugevaim argument selle ehitamise kasuks, mitte lasta igal rühmal improviseerida. Esitage juhtkonnale juhtum, paaritades konkreetse riski (ühe halva avaliku vastuse kulu teie valdkonnas) konkreetse võimekusega (kiirus, millega iga uut mudelit ohutult kasutusele võtta), ning raamistades hindamist kontrollina, mis laseb organisatsioonil liikuda kiiresti ilma hooletult liikumata.

## Antimustrid ja lõksud

- **Tundepõhine tarnimine.** Tehisintellekti muudatuste hindamine käsitsi mõne viiba proovimisega, ilma andmekogumi ja korratava skoorita.
- **Võrdlusaluse teater.** Tugeva avaliku võrdlusaluse skoori usaldamine tõendina, et süsteem sobib teie ülesandega, ignoreerides saastumist ja jaotuse mittevastavust.
- **Hindamiskomplektile ülesobitamine.** Viipade häälestamine sama fikseeritud komplekti vastu, kuni number on kõrge ja mõttetu, ilma värske väljajäetud komplektita.
- **Kalibreerimata kohtunikud.** LLM-kui-kohtuniku juurutamine ja selle skooride usaldamine iial kontrollimata kokkulepet inimhindajatega.
- **Mõõdikute kummardamine.** BLEU või ROUGE optimeerimine justkui see oleks kvaliteet, ja halvemate vastuste tarnimine, mis juhtuvad viiteteksti kattuma.
- **Ühekordne punase meeskonna harjutus.** Süsteemi ründamine üks kord enne käivitamist ja leidude iial muutmata püsivateks regressioonitestideks.
- **Ainult võrguühenduseta enesekindlus.** Uskumine, et hea võrguühenduseta skoor tähendab, et funktsioon töötab, ilma päris tulemuste võrgus mõõtmiseta.
- **Orbudeks jäänud hindamiskomplektid.** Andmekogumid, mida keegi ei oma, mis iial ei neela tootmisrikkeid ja lõpetavad aeglaselt tegelikkuse peegeldamise.

## Küpsusmudel

- **Tase 1, algatamine:** Tehisintellekti muudatusi hinnatakse käsitsi mõne näite põhjal, reaktiivselt, kui keegi juhtub muretsema. Andmekogumit, korratavat skoori ega väravat pole. Regressioone leiavad kasutajad ja keegi ei oska öelda, kas süsteem on parem või halvem kui eelmisel kuul.
- **Tase 2, arendamine:** Mõned meeskonnad hoiavad väikseid kuldseid andmekogumeid ja käitavad neid käsitsi enne suuri muudatusi ning eksisteerib mõni klassikaline või viitepõhine skoor. Inimülevaatus toimub oluliste funktsioonide jaoks, kuid hindamine on meeskondade vahel ebajärjekindel, hindamine ei ole automatiseeritud ega väravdatud ja iga rühm teeb seda erinevalt.
- **Tase 3, standardimine:** Võrguühenduseta komplektid jooksevad pidevas integreerimises iga viiba, mudeli või otsingu muudatuse korral ja väravdavad liitmisi, järgides ühte dokumenteeritud praktikat organisatsioonis. LLM-kui-kohtunik on kalibreeritud inimsiltide vastu, punase meeskonna harjutus on korratav komplekt ning andmekogumid on omatud, versioonitud ja toidetud tootmisrikketest, saastumist aktiivselt kaitstes.
- **Tase 4, juhtimine:** Hindamist mõõdetakse ja kontrollitakse andmetega lähtetasemete vastu. Kohtuniku-inimese kokkuleppemäärasid, punase meeskonna läbimise määrasid, segmendi kaupa skoore, võrgus ülesande edu ja triivi jälgitakse aja jooksul ning liitmisi väravdatakse läve ja regressioonivaru, mitte ühe täiusliku käigu alusel. Annotatsioonikulu ja arvutust käigu kohta eelarvestatakse funktsiooni kohta, ümberkalibreerimine toimub ajakava järgi ja iga tulemus kannab vastutavat omanikku ning kinnitust.
- **Tase 5, orkestreerimine:** Jagatud hindamisplatvorm teenindab kogu organisatsiooni ning võrguühenduseta ja võrgus hindamine moodustavad pideva tsükli, mis on seotud ärituludega. Uusi mudeleid tõestatakse teisaldatavate hindamiskomplektide vastu päeval, mil need saabuvad, portfell kohandub, kui kasutus ja risk nihkuvad, hindamistõendid on auditeeritavad reguleerijatele ja järelevalveorganitele ning õppetunnid ühe meeskonna rikketest voolavad iga meeskonna andmekogumitesse.

## Arutelumõtted

1. Kuidas otsustada, millal võrguühenduseta skoor on piisavalt tugev võrgus eksperimendi õigustamiseks ja millal mitte?
2. Milline on inimhindamise ja automatiseeritud hindamise õige suhe teie riskiprofiili jaoks ja kui sageli peaksite seda uuesti läbi vaatama?
3. Kui avalik võrdlusalus ja teie privaatne hindamiskomplekt on eriarvamusel selles, milline mudel on parem, kumba te usaldate ja miks?
4. Kuidas hoida hindamiskomplekt representatiivsena, kui kasutajakäitumine nihkub, laskmata sellel paisuda millekski, mis on CI-s käitamiseks liiga aeglane?
5. Mis kuulub teie valdkonna punase meeskonna komplekti ja kes on kvalifitseeritud rünnakuid kavandama?
6. Kuidas hinnata agendi trajektoori, mitte ainult selle lõppvastust, uppumata iga sammu hindamise kulusse?

## Põhijäreldused

- Tehisintellekti hindamine erineb tarkvara testimisest, sest väljundid on mittedeterministlikud ja õiget vastust on harva üks, seega mõõdate kvaliteeti representatiivsetel juhtumitel, mitte ei väida täpseid väärtusi.
- Harjutage hindamispõhist arendust: määratlege esmalt mõõdetav kvaliteet, siis ehitage selle poole ja koondage iga tootmisrike tagasi komplekti.
- Kihistage meetodid kiiruse ja ustavuse järgi: odav automatiseeritud hindamine pidevaks iteratsiooniks, inimlik otsustus ankruna ja kalibreerimine nende joondatuna hoidmiseks.
- Kaitske saastumise ja ülesobitamise vastu, vastasel juhul meelitavad teie numbrid teid, samal ajal kui päris süsteem kasutajaid pettumuse valmistab.
- Ühendage võrguühenduseta hindamine CI-ga väravana ja jätkake kvaliteedi ning triivi mõõtmist tootmises, sest mudel, mis oli käivitamisel hea, võib laguneda.

## Viited ja lisalugemine

- Chip Huyen, *AI Engineering: Building Applications with Foundation Models*.
- Lianmin Zheng jt, *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*.
- Kishore Papineni jt, *BLEU: A Method for Automatic Evaluation of Machine Translation*.
- Chin-Yew Lin, *ROUGE: A Package for Automatic Evaluation of Summaries*.
- Percy Liang jt, *Holistic Evaluation of Language Models (HELM)*.
- Deep Ganguli jt, *Red Teaming Language Models to Reduce Harms: Methods, Scaling Behaviours, and Lessons Learned*.
- OWASP Foundation, *OWASP Top 10 for Large Language Model Applications*.
- National Institute of Standards and Technology, *AI Risk Management Framework*.
