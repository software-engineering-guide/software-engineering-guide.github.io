# 8.2 Taristu koodina ja konfiguratsioon

## Ülevaade ja motivatsioon

[Taristu koodina](https://en.wikipedia.org/wiki/Infrastructure_as_code) (IaC) tähendab taristu (võrgud, serverid, andmebaasid, koormusjaoturid, õigused) määratlemist ja varustamist masinloetavate definitsioonifailide kaudu, mitte käsitsi konsooliklõpside või ad hoc skriptidega. [Konfiguratsioonihaldus](https://en.wikipedia.org/wiki/Configuration_management) laiendab sama ideed süsteemide seadetele ja olekule, kui need on olemas. Koos muudavad need taristu käsitsi valmistatud habrast artefaktist versioonituks, ülevaadatavaks, reprodutseeritavaks tooteks sama inseneridistsipliiniga, mida kasutate rakenduskoodi jaoks.

Suurte meeskondade jaoks ei ole IaC mugavus, vaid vajadus. Kui sajad insenerid vajavad keskkondi ja tuhanded ressursid peavad püsima järjepidevatena üle piirkondade ja kontode, ei saa käsitsi varustamine sammu pidada ega õigena püsida. Inimeste seadistatud taristu triivib varem või hiljem ainulaadseteks „lumehelbe“ serveriteks, millest keegi täielikult aru ei saa ja mida ei saa pärast rikkeid usaldusväärselt uuesti ehitada. Taristu kodeerimine teeb selle järjepidevaks, auditeeritavaks ja kasutatavaks. Iga keskkonna saab selle definitsioonist uuesti luua ja iga muudatus on ülevaadatav erinevus.

Ettevõtte ja valitsuse organisatsioonid saavad veel ühe otsustava eelise: jõustatava valitsemise. Turbe- ja vastavusnõuded, nagu krüpteerimine puhkeolekus, võrgu segmenteerimine, kinnitatud piirkonnad ja märgistamine kulude jaotamiseks, saab põimida otse koodi ja kontrollida automaatselt enne, kui midagi varustatakse. Taristu auditeerimise ja rikkumiste taga ajamise asemel pärast fakti hoiate mittevastava taristu iial olemasolemast. See nihe tuvastamiselt ennetamisele on peamine põhjus, miks IaC on muutunud kaasaegse platvormipraktika aluseks.

## Põhiprintsiibid

- Eelistage deklaratiivseid definitsioone, mis kirjeldavad soovitud olekut, imperatiivsetele skriptidele, mis kirjeldavad samme.
- Hoidke kõiki taristudefinitsioone versioonihalduses, üle vaadatuna nagu mis tahes teist koodi.
- Käsitlege taristut muutumatuna: asendage, mitte muutke kohapeal.
- Tehke varustamine idempotentseks, nii et sama definitsiooni korduv rakendamine annab sama tulemuse.
- Tuvastage ja ühitage triivi, elava keskkonna lahknemist selle deklareeritud definitsioonist, pidevalt; kood, mitte elav süsteem, on tõeallikas.
- Koostage taristu taaskasutatavatest, versioonitud moodulitest, mitte kopeerides ja kleepides.
- Kodeerige poliitika koodina, organisatsioonilised reeglid väljendatud masinaga kontrollitava koodina, nii et kaitsepiirded on automaatsed, mitte soovituslikud.
- Hoidke saladused definitsioonidest väljas; viidake neile pühendatud saladuste haldurist.

## Soovitused

### Valige deklaratiivsed tööriistad ja struktureerige need moodulite ümber

Võtke kasutusele deklaratiivne IaC tööriist, näiteks [Terraform](https://en.wikipedia.org/wiki/Terraform_(software)), Pulumi või pilvenatiivne valik, nagu CloudFormation, ning standardiseerige see üle organisatsiooni, et vältida killustatud tööriistamaastikku. Peamine arhitektuuripraktika on modulaarsus: ehitage väikesed, hästi dokumenteeritud, versioonitud moodulid, mis haaravad levinud mustreid (vastav võrk, karastatud andmebaas, standardne teenus). Meeskonnad koostavad seejärel keskkonnad nendest moodulitest, mitte ei kirjuta toorressursse. See levitab häid vaikeväärtusi ja turbeseadeid automaatselt ning vähendab dubleerimist dramaatiliselt.

### Hallake olekut tahtlikult

Deklaratiivsed tööriistad jälgivad koodi ja päris ressursside vahelist vastendust olekufailis. Hoidke olekut kaugsalvestis jagatud, krüpteeritud, juurdepääsukontrollitud taustaprogrammis ja kasutage lukustamist, et samaaegsed muudatused ei saaks seda rikkuda. Ärge iial hoidke olekut sülearvutis ja ärge iial redigeerige seda käsitsi, välja arvatud viimase abinõuna taastamistegevusena. Olek on tundlik, sest see võib sisaldada ressursi metaandmeid ja saladusi, seega kaitske seda vastavalt.

### Ehitage muutumatu taristu kuldsete piltidega

Töötavate serverite paikamise asemel küpsetage versioonitud „kuldne pilt“ (eelseadistatud, karastatud masina- või konteineripilt) ja juurutage sellest värskeid instantse. Kui vajate muudatust või paiga, ehitage uus pilt ja viige see välja, pensionistades vanad instantsid. See kõrvaldab konfiguratsioonitriivi, teeb tagasipööramise triviaalseks ja hoiab iga instantsi identse ning jälgitavana teadaoleva hea ehituseni. Automatiseeritud pildi torustikud peaksid sisaldama turbekarastamist ja skaneerimist, nii et vastavus on sisse ehitatud pildi tasemel.

### Tuvastage ja ühitage konfiguratsioonitriivi

Triiv juhtub, kui elav keskkond lahkneb oma definitsioonist, tavaliselt sellepärast, et keegi tegi hädaolukorras käsitsi muudatuse. Käitage regulaarset triivi tuvastamist, mis võrdleb tegelikku olekut deklareeritud olekuga ja märgib erinevused. Käsitlege triivi defektina: ühitage koodi uuendades ja uuesti rakendades, mitte jättes käsitsi muudatust paika. Süsteemide jaoks, mis vajavad jätkuvat konfiguratsiooni jõustamist, kasutage konfiguratsioonihalduse tööriista, mis konvergeerib hoste pidevalt nende deklareeritud olekusse.

### Võtke kasutusele GitOps ja tõmbepõhine juurutamine

GitOps-mudelis hoiab Giti hoidla süsteemi deklareeritud soovitud olekut ning sihtkeskkonnas töötav automatiseeritud agent tõmbab seda olekut pidevalt ja ühitab elava süsteemi sellega. See pöörab traditsioonilise tõuke mudeli ümber. Ükski väline süsteem ei vaja püsivaid mandaate keskkonna muutmiseks, sest keskkond tõmbab oma konfiguratsiooni ise. GitOps annab teile täieliku auditijälje (iga muudatus on commit), lihtsa tagasipööramise (pöörake commit tagasi) ja tugeva triivi korrigeerimise (agent kinnitab soovitud olekut pidevalt uuesti). See on eriti võimas [Kubernetesele](https://en.wikipedia.org/wiki/Kubernetes) ja organisatsioonidele, kes tahavad ühte ülevaadatavat tõeallikat.

### Jõustage kaitsepiirded poliitikaga koodina

Väljendage organisatsioonilisi reegleid, nagu lubatud piirkonnad, kohustuslik krüpteerimine, nõutavad sildid ja keelatud avalik eksponeerimine, masinaga kontrollitavate poliitikatena, kasutades tööriista nagu Open Policy Agent (OPA) või platvormipõhist poliitikamootorit nagu Sentinel. Käitage need kontrollid torustikus enne varustamist, nii et rikkumised blokeeritakse automaatselt. Poliitika koodina muudab turbemeeskonna kavatsuse täidetavaks, ühtlaselt rakendatud kontrolliks ja see skaleerub tuhandete muudatusteni viisil, mida käsitsi ülevaatus iial ei suudaks.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused | Parim sobivus |
|---|---|---|---|
| Deklaratiivne IaC (Terraform/Pulumi) | Reprodutseeritav, ülevaadatav, triivi tuvastatav | Õppimiskõver; oleku haldamise keerukus | Peaaegu kõik meeskonnad mastaabis |
| Imperatiivsed skriptid | Tuttav; paindlik ühekordsete jaoks | Mitte idempotentne; raske auditeerida ja korrata | Kitsad, üleminekujuhud |
| Muutumatu + kuldsed pildid | Triivi pole; triviaalne tagasipööramine | Pildi ehitustorustiku üldkulu | Pargid, mis vajavad järjepidevust |
| Muudetav konfiguratsioonihaldus | Peen jätkuv kontroll | Triivi risk; aeglasem konvergents | Pärand- või pikaealised hostid |
| GitOps (tõmbepõhine) | Tugev auditijälg; isetervendav | Nõuab klastrisisest agenti ja Giti distsipliini | Kubernetes ja pilvenatiivne |
| Poliitika koodina | Automaatsed, ühtlased kaitsepiirded | Poliitika koostamise vaev ette | Reguleeritud keskkonnad |

Peamine pinge on paindlikkuse ja kontrolli vahel. Käsitsi ja imperatiivsed lähenemised tunduvad üksiku muudatuse jaoks kiiremad, kuid need kogunevad peidetud ebajärjepidevust, mis muutub mastaabis halvavaks. Deklaratiivne, muutumatu, poliitikaga valitsetud taristu nõuab rohkem ettemakstavat investeeringut ja päris kultuurilist nihet, sest insenerid peavad lõpetama kiired konsoolimuudatused, kuid see tasub selle investeeringu mitu korda tagasi töökindluses, auditeeritavuses ja võimes kõike nõudmisel uuesti ehitada.

## Küsimused meeskonnaga arutamiseks

1. **Kes omab jagatud moodulite teeki ja kuidas mooduli parandus jõuab igasse seda kasutavasse meeskonda?** Moodulid tasuvad end ära ainult siis, kui parandused ja karastatud vaikeväärtused levivad, ning see nõuab selget omandit ja päris versioonimist, mitte kausta, kust kõik kopeerivad. Otsustage, kes hooldab vastava võrgu ja karastatud andmebaasi mooduleid, kuidas neid versioonite (semantiline versioonimine muudatuslogiga) ja kuidas meeskonnad tõmbavad uuendusi ilma tuleharjutuseta. Mastaabis on see vahe selle vahel, kas parandate valekonfiguratsiooni üks kord või jälitate seda läbi tuhande käsitsi redigeeritud ressursi. Tooge tõendeid: kui palju eraldi koopiaid sama mustri kohta täna eksisteerib, kui kaua võtab turbeparandus iga keskkonnani jõudmiseks ja kas meeskonnad kinnitavad mooduli versioonid või lasevad neil ujuda. Kui kriitiline paik ei jõua kogu maastikuni päevadega, on teie modulaarsus kosmeetiline.

2. **Milline on teie triivi tuvastamise rütm ja mis tegelikult juhtub, kui triiv leitakse?** Triiv on elava keskkonna vaikne lahknemine oma deklareeritud olekust, tavaliselt hädakonsoolimuudatusest, ja selle talumine muudab teie koodi väljamõeldiseks. Otsustage, kui sageli võrdlete tegelikku olekut deklareeritud olekuga (öine on mõistlik vaikeväärtus) ja, mis olulisem, otsustage reaktsioon: ühitage koodi uuendades ja uuesti rakendades, mitte kunagi käsitsi muudatust paika jättes. Reguleeritud keskkondades on see kontrollinõue, sest audiitorid vajavad, et deklareeritud olek ühtiks tegelikkusega pidevalt. Tooge oma praegused numbrid: kui palju ressursse triivib nädalas, kui kaua nad triivinuks jäävad ja kas keegi vastutab nende sulgemise eest. Käsitlege iga triivi defektina omanikuga, vastasel juhul erodeerub tõeallika garantii, kuni keegi koodi ei usalda.

3. **Kas olete liikunud GitOpsi ja tõmbepõhise ühitamise juurde või hoiab väline süsteem ikka püsivaid mandaate tootmise muutmiseks?** Tõmbemudelis ühitab sihtkeskkonnas olev agent elava süsteemi pidevalt Giti vastu, mis eemaldab vajaduse, et ükski väline süsteem hoiaks kirjutusjuurdepääsu, ja see kinnitab soovitud olekut uuesti, nii et triiv parandab ennast. See on tugev turbe- ja auditiasend, sest iga muudatus on commit ja ükski operaator ei vaja püsivaid tootmismandaate. Kulu on päris: klastrisisene agent käitamiseks ja range Giti distsipliin, seega kaaluge seda oma praeguse tõukepõhise automatiseerimise vastu. Tooge nimekiri, kes ja mis saab praegu tootmist otse muuta ja millise auditijälje need muudatused jätavad. Kubernetese ja kõrge kindlusega enklaavide jaoks on see nihe tavaliselt seda väärt; käputäie staatiliste ressursside jaoks võib see olla ülepakutud.

4. **Kuidas on teie taristu olek salvestatud, lukustatud ja juurdepääsukontrollitud ning mis juhtub päeval, mil see rikutakse või kaotatakse?** Olek on kaart teie koodi ja päris ressursside vahel, seega võib kaotatud või kahjustatud olekufail jätta tööriista pimedaks ressursside suhtes, mida see lõi, ja ahvatleda kedagi hävitavale uuesti rakendamisele. Suure meeskonna jaoks risk korrutub, sest paljud insenerid, kes rakendavad jagatud oleku vastu, vajavad kaugsalvestust, krüpteeritud, lukustatud taustaprogrammi, et samaaegsed käivitused ei saaks teineteist üle kirjutada. Kaaluge ühe suure oleku mugavust selle loodava plahvatusraadiuse vastu ja kaaluge oleku jagamist keskkonna või valdkonna kaupa, et üksik viga ei saaks kõike alla tuua. Tooge faktid: kus olek täna elab, kas lukustamist jõustatakse, kes saab seda lugeda (see võib sisaldada saladusi) ja kas olete kunagi taastamist harjutanud. Ettevõtte ja valitsuse keskkondades käsitlege oleku taustaprogrammi tundliku, juurdepääsukontrollitud varana oma varukoopia, auditilogi ja taastamiskäsiraamatuga, sest selle kaotamine on teie kirje kaotamine selle kohta, mis eksisteerib.

5. **Kui tõeline hädaolukord nõuab käsitsi muudatust, milline on lubatud katkestusklaasi tee ja kuidas see muudatus tagasi koodi voltida?** Iga küps IaC praktika kohtab lõpuks öist kella kolme intsidenti, kus torustiku ootamine ei ole vastuvõetav, ja aus küsimus ei ole, kas käsitsi muudatusi kunagi juhtub, vaid kuidas te neid piirate. Otsustage ette, kes võib torustikust mööda minna, mida neil on lubatud puudutada, kuidas tegevust logitakse ja tähtaeg, milleks muudatus tuleb koodi ühitada või tagasi pöörata. Ilma selle kokkuleppeta muutub hädaolukorra erand vaikselt igapäevaseks harjumuseks ja ClickOps naaseb tagaukse kaudu. Tooge tõendeid: kui palju bändivälised muudatusi eelmisel kvartalil juhtus, kui kaua igaüks ühitamata püsis ja kas triivi tuvastamine need tegelikult tabas. Reguleeritud ja avalike asutuste jaoks on dokumenteeritud katkestusklaasi protseduur automaatse logimisega sageli kontrollinõue, sest audiitorid ootavad nii seda, et hädaolukorrad on võimalikud, kui ka seda, et igaüks jätab jälje ja viib süsteemi tagasi selle deklareeritud olekusse.

6. **Kui suur osa teie turbe- ja vastavusbaasist on väljendatud poliitikana, mis automaatselt blokeerib halva muudatuse, versus reeglitena, mis elavad dokumendis ja toetuvad sellele, et keegi neid mäletab?** Vikis proosana kirjutatud kaitsepiirdeid rikutakse rutiinselt, sest need sõltuvad sellest, et iga insener neid tähtaja surve all loeb ja rakendab, samas kui samad reeglid, mis on väljendatud poliitikana koodina, lükkavad mittevastava muudatuse tagasi enne, kui seda kunagi varustatakse. Suure organisatsiooni jaoks on see ainus viis, kuidas turbemeeskonna kavatsus skaleerub tuhandete muudatusteni, muutumata ülevaatuse kitsaskohaks. Kaaluge poliitikate koostamise ja hooldamise ettemakstavat kulu korduva käsitsi ülevaatuse ja tagantjärele parandamise kulu vastu ning otsustage, millised kontrollid (krüpteerimine, kinnitatud piirkonnad, kohustuslikud sildid, avaliku eksponeerimise puudumine) on piisavalt läbiräägitamatud, et jõustada kõvade väravatena. Tooge oma praeguste baasreeglite nimekiri ja märkige, millised on automatiseeritud versus soovituslikud, pluss kui sageli igaüht praktikas rikutakse. Ettevõtte ja valitsuse kontekstides muudab automatiseeritud poliitika auditi nädalatest käsitsi tõendite kogumisest päringuks jõustatud kontrollide vastu ja see muudab vastavuse tuvastamisest ennetamiseks.

## Sektori vaade

**Idufirma.** Kiirus võidab, seega pange kogu oma virn ühte deklaratiivsesse hoidlasse (Terraform on levinud vaikeväärtus), hoidke olekut hallatud krüpteeritud taustaprogrammis ja suunake iga muudatus tõmbetaotluse kaudu isegi kolmeliikmelise meeskonnaga. Jätke raske platvormimasinavärk vahele: keskset moodulimeeskonda pole, poliitikamootorit veel pole, ainult versioonihaldus ja distsipliin mitte iial konsoolis klõpsata. Ainuüksi see annab teile reprodutseeritavad keskkonnad, mille saate raha säästmiseks lammutada ja järgmiseks demoks uuesti ehitada.

**Väikeettevõte.** Ilma pühendatud platvormispetsialistita toetuge hallatud teenustele ja sellele IaC-le, mida teie pilvepakkuja või tarnija juba toetab, mitte püstitage eritellimustööriistu, mida te hooldada ei saa. Eelistage hostitud platvormi ostmist, mille mõistlikud vaikeväärtused (krüpteerimine, varukoopiad, paikamine) on teie eest käsitletud, kuldse pildi torustiku ehitamisele, mida pole kellelgi käitada. Raamistage eesmärk kitsalt: pange oma käputäis kriitilisi ressursse koodi, et saaksite need pärast rikkeid või lahkuvat töövõtjat uuesti ehitada.

**Suurettevõte.** Põhiprobleem on järjepidevus üle paljude meeskondade, kontode ja piirkondade, seega investeerige versioonitud jagatud moodulite teeki, kaugsalvestatud lukustatud olekusse ja poliitikasse koodina, mida jõustatakse torustikus. Keskne platvormimeeskond avaldab karastatud mooduleid ja kaitsepiirdeid, samal ajal kui tooteeskonnad teenindavad ennast nende piires, ja triivi tuvastamine jookseb pidevalt, nii et tuhanded ressursid püsivad teadaolevas olekus. Eelarvestage moodulite ja poliitikate hooldamise jooksev kulu, sest nende väärtus tuleb sellest, et parandus või karastatud vaikeväärtus levib kõikjale korraga.

**Riigisektor.** Hankereeglid, akrediteerimine ja avalik vastutus suruvad teid muutumatu taristu, allkirjastatud commit'ide ja akrediteeritud enklaavis GitOps-ühitamise poole, nii et ükski operaator ei hoia tootmise muutmiseks püsivaid mandaate. Kodeerige nõutav turbebaas kuldsetesse piltidesse ja poliitikasse koodina ning laske commit'i ajaloo teenindada rikkumiskindlat, pidevalt kättesaadavat auditi tõendit. Eelistage avatud teisaldatavaid tööriistu patenteeritud vormingutele, mis teid lõksu püüavad, ning tehke katkestusklaasi protseduur ja selle logimine selgesõnaliseks, et hädamuudatused rahuldaksid siiski konfiguratsiooni kontrolli nõudeid.

## Näited

**Idufirma.** Viie inimesega idufirma määratleb kogu oma AWS-i seadistuse, see tähendab VPC, andmebaasi ja konteineriteenuse, ühes Terraformi hoidlas, olek hoitakse krüpteeritud S3 taustaprogrammis ja lukustamine DynamoDB kaudu. Iga muudatus läheb tõmbetaotluse kaudu, nii et isegi üksik valveinsener näeb täpselt, mis muutub, enne kui apply käivitab. Kui nad vajavad suure demo jaoks värsket ettevalmistuskeskkonda, kopeerivad nad väikese mooduli ja püstitavad selle minutitega ning lammutavad sama kiiresti, et pilvearvet madalana hoida.

**Suurettevõte.** Rahvusvaheline jaemüüja haldab taristut mitme pilvekonto ja piirkonna üle. Keskne platvormimeeskond avaldab versioonitud Terraformi mooduleid vastavate võrkude, andmebaaside ja teenuse karkassi jaoks ning jõustab OPA poliitikaid, mis lükkavad tagasi iga ressursi, millel puudub krüpteerimine või kulujaotuse sildid. Tooteeskonnad varustavad oma keskkonnad iseteeninduslikult, kuid iga muudatus voolab läbi torustiku, kus poliitikat kontrollitakse automaatselt. Triivi tuvastamine jookseb öösiti ja avab piletid iga käsitsi muudatuse jaoks, hoides tuhandeid ressursse pidevalt teadaolevas, vastavas olekus.

**Riigisektor.** Kaitseamet, mis tegutseb kõrge kindlusega keskkonnas, ehitab karastatud kuldsed pildid, mis põimivad nõutava turbebaasi, ja juurutab ainult muutumatuid instantse nendest piltidest. Kogu taristu on deklareeritud Gitis ja ühitatud GitOps-agendi poolt akrediteeritud enklaavis, nii et ükski operaator ei hoia püsivaid mandaate tootmise otse muutmiseks. Iga muudatus on allkirjastatud commit. See annab audiitoritele täieliku, rikkumiskindla ajaloo ja rahuldab pideva seire ja konfiguratsiooni kontrolli nõudeid ilma käsitsi tõendite kogumiseta.

## Ärikaalutlused: motivatsioon, ROI ja TCO

IaC ROI tuleb kiirusest, töökindlusest ja riski vähendamisest. Keskkonnad, mis võtsid kunagi nädalaid piletipõhist käsitsi varustamist, saab luua minutitega, mis vabastab insenere ja kiirendab projekte. Reprodutseeritavus kärbib taastumisaega pärast rikkeid, sest iga keskkonna saab koodist uuesti ehitada. Automatiseeritud poliitika jõustamine vähendab turbeintsidentide ja auditileidude sagedust ja kulu, mis reguleeritud organisatsioonide jaoks võib olla märkimisväärne.

Omamise kogukulu pearaamatus hõlmavad kasutuselevõtu kulud tööriistu, koolitust, mooduli- ja poliitikateegi ehitamist ning distsipliini käsitsi muudatuste tegemine lõpetada. Mitte-omaksvõtmise kulu on järsem ja liitub aja jooksul: lumehelbetaristu, mida keegi uuesti ehitada ei saa, aeglane ja veaohtlik varustamine, turbevalekonfiguratsioonid, mis viivad rikkumisteni, ja auditid, mis tarbivad nädalaid käsitsi vaeva. Juhtkonnale raamistage IaC kui taristu muutmist haldamata kohustusest valitsetud, reprodutseeritavaks varaks ja kui mehhanismi, mis teeb turbe ja vastavuse automaatseks, mitte püüdluslikuks.

## Antimustrid ja lõksud

- **ClickOps tootmises.** Käsitsi muudatuste tegemine konsoolis garanteerib triivi ja hävitab reprodutseeritavuse.
- **Saladused koodis.** Mandaatide kõvakodeerimine definitsioonifailidesse lekitab need versiooniajalukku ja olekusse.
- **Monoliitsed, moodulitesse jagamata definitsioonid.** Üks tohutu konfiguratsioon, mida keegi ei julge muuta, muutub sama habraks kui käsitsi seadistus, mille see asendas.
- **Haldamata olek.** Kohalikud või lukustamata olekufailid viivad riknemise ja kaotatud taristuni.
- **Talutud triiv.** Käsitsi muudatuste paika jätmine erodeerib tõeallika garantiid, kuni kood on väljamõeldis.
- **Poliitika dokumentatsioonina.** Reegleid, mis elavad vikis automatiseeritud kontrolli asemel, rikutakse rutiinselt.
- **Kopeeri-kleebi paljunemine.** Konfiguratsiooni dubleerimine meeskondade vahel tähendab, et parandused ja täiustused ei levi iial.

## Küpsusmudel

**Tase 1: algatamine.** Taristu varustatakse käsitsi konsooli ja ad hoc skriptide kaudu. Keskkonnad on ebajärjekindlad, dokumenteerimata ja neid ei saa usaldusväärselt reprodutseerida ning rikkest taastumine on aeglane ja ebakindel.

**Tase 2: arendamine.** Osa taristust on kodeeritud, kuid praktikad varieeruvad meeskonniti. Oleku haldamine on ebajärjekindel, triiv on tavaline, saladused lekivad mõnikord definitsioonidesse ja poliitikat jõustatakse, kui üldse, käsitsi ülevaatuse kaudu.

**Tase 3: standardimine.** Deklaratiivne IaC on dokumenteeritud standard üle organisatsiooni, ehitatud jagatud versioonitud moodulitest hallatud, kaugsalvestatud, lukustatud olekuga. Poliitika koodina jõustab kaitsepiirdeid torustikus, saladustele viidatakse pühendatud haldurist ja triivi tuvastamine jookseb regulaarse rütmiga.

**Tase 4: juhtimine.** Praktikat mõõdetakse lähtetasemete vastu. Jälgite triivi määra ja keskmist ühitamisaega, mooduli versiooni kasutuselevõttu meeskondade üle, blokeeritud versus mööda libisenud poliitikarikkumisi, varustamise etteaega ja tegelikult koodi all olevate ressursside osa. Need mõõdikud väravdavad muudatusi ja suunavad, kuhu investeerite, nii et otsused toetuvad tõenditele, mitte anekdootidele.

**Tase 5: orkestreerimine.** Taristu on muutumatu ja GitOps-juhitud, triivi vastu isetervendav, vastavustõendid toodetakse automaatselt. Moodulite ja poliitikate teeki täiustatakse pidevalt päris kasutusest ja intsidentidest ning taristupraktika on lõimitud turbe-, kulu- ja tarneplaneerimisega, nii et kogu maastik kohandub, kui nõuded nihkuvad.

## Arutelumõtted

- Kus peaks piir asuma tsentraalselt valitsetud moodulite ja meeskonna autonoomia vahel kohandatud taristu määratlemiseks?
- Kuidas käsitlete tõelist hädamuudatust, mis peab torustikust mööda minema, ClickOpsi normaliseerimata?
- Milline on õige strateegia oleku haldamiseks ja kaitsmiseks paljude kontode ja meeskondade üle?
- Millal on muudetav konfiguratsioonihaldus ikka õigustatud versus täielikult muutumatu taristu?
- Kuidas hoiate poliitika koodina teegi joondatuna arenevate turbe- ja regulatiivsete nõuetega?
- Milline näeb välja realistlik migratsioonitee pärandtaristule, mis on IaC-st vanem?

## Põhijäreldused

- Määratlege taristu deklaratiivselt, versioonige see ja käsitlege seda ülevaadatava, reprodutseeritava koodina.
- Ehitage väikestest versioonitud moodulitest, et levitada häid vaikeväärtusi ja kõrvaldada dubleerimine.
- Eelistage muutumatut taristut ja kuldseid pilte triivi kaotamiseks ja tagasipööramise lihtsustamiseks.
- Hallake olekut tahtlikult ja hoidke saladused definitsioonidest väljas.
- Võtke kasutusele GitOps tugeva auditijälje ja isetervendava ühitamise jaoks.
- Jõustage kaitsepiirdeid poliitikaga koodina, nii et vastavus ennetatakse olemasolusse, mitte ei auditeerita pärast fakti.

## Viited ja lisalugemine

- Kief Morris, *Infrastructure as Code: Dynamic Systems for the Cloud Age*.
- Yevgeniy Brikman, *Terraform: Up & Running*.
- Betsy Beyer, Chris Jones, Jennifer Petoff ja Niall Richard Murphy (toim.), *Site Reliability Engineering*.
- Gene Kim, Jez Humble, Patrick Debois ja John Willis, *The DevOps Handbook*.
- Weaveworks, "GitOps" alusloomingud (Alexis Richardson jt).
- Open Policy Agent dokumentatsioon ja Rego poliitikakeel.
- NIST Special Publication 800-53, turbe- ja privaatsuskontrollid (konfiguratsioonihalduse pere).
