# 8.6 Väljalasete haldus ja progressiivne tarne

## Ülevaade ja motivatsioon

Kaasaegse väljalasete halduse kasulikum idee on ka kõige lihtsam: koodi tarnimine ja funktsiooni eksponeerimine on kaks erinevat sündmust ning te peaksite saama teha ühte ilma teiseta. Peatükk 8.1 (CI/CD ja tarne) viib teie muudatuse ehitatuks üks kord, testituks ja edutatuks muutumatu artefaktina. See peatükk räägib sellest, mis juhtub järgmisena: kuidas muudate selle juurutatud koodi päris kasutajatele elavaks kogemuseks, järk-järgult, ohutult ja kiire tagasiteega. **Juurutamine** tähendab koodi paigaldamist serveritesse. **Väljalase** tähendab kasutajatel võimekusele ligipääsu lubamist. Kui te need lahutate, muutub juurutamine rutiinseks ja igavaks ning väljalase muutub kontrollitud, tagasipööratavaks otsuseks.

Suurte meeskondade jaoks muudab see lahutamine tarnimise emotsionaalset temperatuuri. Kui kümned teenused ja sajad insenerid muudavad tootmist iga päev, tähendab seotud „juurutamine võrdub väljalase“ mudel, et iga kasutajale nähtav muudatus on riskantne, kõik-korraga sündmus. Lahtisidumine laseb teil liita pooleli töö lüliti taha, veeretada funktsiooni ühele protsendile liiklusest, jälgida numbreid ning laiendada või taanduda ehitust puudutamata. **Progressiivne tarne** on selle katusmõiste: muudatuse väljalaskmine laienevale vaatajaskonnale, samal ajal kui automatiseeritud kontrollid otsustavad, kas jätkata.

Ettevõtte ja valitsuse keskkonnad lisavad koordineerimise ja tõendamise. Maksteplatvorm laseb välja üle paljude teenuste, mis peavad skeemis kokku leppima. Avalik asutus tegutseb tegutsemisloa ja ametliku muudatuste kontrolli all ning audiitorid soovivad tõendeid selle kohta, kes täpselt mille ja millal kätte sai. Hästi tehtuna rahuldab progressiivne tarne nii soovi kiiresti liikuda kui ka kohustuse kontrolli tõendada, sest sama mehhanism, mis piirab plahvatusraadiust, toodab ka väljalaske auditeeritava kirje.

## Põhiprintsiibid

- **Juurutamine ei ole väljalase.** Tarnige kood pimedas, seejärel lülitage see tahtlikult sisse.
- **Esmalt väike plahvatusraadius.** Eksponeerige muudatus mõnele, enne kui seda kõigile eksponeerite.
- **Igal väljalasel on tagurpidikäik.** Kui te ei saa sekunditega tagasi pöörata, ei ole te väljalaske kavandamist lõpetanud.
- **Laske signaalidel edutamist juhtida.** Tervisemõõdikud ja veaeelarved, mitte kalendrid ega optimism, otsustavad, kas väljalase edeneb.
- **Lipp on kohustus, kuni see on eemaldatud.** Iga lüliti on kood, mida peate hooldama ja lõpuks kustutama.
- **Tehke andmebaasimuudatus mõlemas suunas ellujäävaks.** Väljalasked ja tagasipööramised peavad mõlemad olema sama skeemi vastu ohutud.
- **Kinnitused peaksid salvestama, mitte takistama.** Auditi tõend on torustiku kõrvalsaadus, mitte iganädalane koosolek.

## Soovitused

### Lahutage juurutamine väljalasest funktsioonilippudega

[Funktsioonilüliti](https://en.wikipedia.org/wiki/Feature_toggle) ehk funktsioonilipp on käitusaja lüliti, mis otsustab, kas koodirada on aktiivne, ilma uuesti juurutamata. Käsitlege lippe tüübitud sõnavarana, sest nende eluiga erineb. **Väljalaskelipp** peidab pooleli töö ja elab päevi kuni nädalaid. **Operatiivlipp** (kustutuslüliti) laseb teil alamsüsteemi koormuse all keelata ja võib elada määramata aja. **Eksperimendilipp** jagab liikluse kontrollitud testiks ja elab eksperimendi pikkuse. **Õiguselipp** väravdab võimekuse plaani või rolli järgi ja on tegelikult püsiv. Andke igale lipule omanik, tüüp, vaikeväärtus ja eeldatav eemaldamiskuupäev. Vaikeväärtus peaks olema ohutu, nii et liputeenuse katkestus suletakse teadaolevalt hea käitumise juurde, mitte avatakse testimata radadele.

### Valige progressiivse tarne muster teenusetasandi kaupa

Sobitage väljalaskemehhanism plahvatusraadiusega, nagu peatükk 8.1 väidab juurutusstrateegiate kohta. [Kanaarilind-väljalase](https://en.wikipedia.org/wiki/Feature_toggle#Canary_release) suunab väikese viilu liiklust uuele versioonile ja laiendab ainult siis, kui tervis peab. [Sinine-roheline juurutus](https://en.wikipedia.org/wiki/Blue-green_deployment) hoiab kahte tootmiskeskkonda ja nihutab liiklust nende vahel koheseks ümberlülituseks ja koheseks tagasipööramiseks. **Veerev juurutus** asendab instantse partiidena. **Ringipõhine juurutus** laieneb nimetatud vaatajaskondade kaudu: esmalt siseseid kasutajaid, seejärel beetakohort, siis väike piirkond, siis kõik. Ringid on suurte organisatsioonide jaoks kõige kasulikum raamistus, sest need nimetavad, kes on igal sammul eksponeeritud, mida nii audiitor kui intsidendile reageerija täpselt teada tahavad. Konteineriplatvormid ja orkestreerimine (peatükk 8.3) pakuvad liikluse kujundamise primitiive, mis teevad need mustrid odavaks käitada.

### Väravdage väljalasked tervisekontrollide ja automaatse tagasipööramisega

Määratlege objektiivsed tervisekriteeriumid enne väljalaset, mitte intsidendi ajal. Automatiseeritud analüüs võrdleb kanaarilindu lähtetasemega veamäära, latentsuse ja küllastuse osas ning kas edutab või pöörab tagasi, ootamata, et inimene märkaks. Siduge edutamine oma [teenusetaseme eesmärgi](https://en.wikipedia.org/wiki/Service-level_objective) ja veaeelarvega töökindluse inseneeriast (peatükk 9.1): kui eelarve on terve, laskete vabalt välja, ja kui see on kulutatud, keeldub torustik edenemast, kuni teenus stabiliseerub. Automaatne tagasipööramine loeb kõige rohkem, sest see eemaldab kõhkluse, mis muudab väikese regressiooni suureks katkestuseks. Kiire tagasipööramine on ka teie odavaim intsidendikontroll: sekunditega tagasipööramine kahandab plahvatusraadiust enne, kui teie intsidendiprotsess (peatükk 9.3) täielikult käivitub. Muutuse rikkemäär ja taastumisaeg, mida nii parandate, on samad voo- ja stabiilsussignaalid, mida teie tarnetorustik jälgib (peatükk 11.2).

### Kasutage pimedaid käivitusi ja varjuliiklust riski vähendamiseks

Mõned muudatused on liiga tulemuslikud, et kohtuda esmalt päris kasutajatega täielikul eksponeerimisel. **Pime käivitus** tarnib funktsiooni väljalülitatuna, seejärel katsetab seda siseselt või tootmise murdosa vastu, enne kui keegi seda näeb. **Varjuliiklus** kopeerib elavad päringud uuele koodirajale ja viskab vastused ära, nii et mõõdate päris koormust ja õigsust nulli kasutajamõjuga. Need tehnikad lasevad teil kinnitada ümberkirjutust või uut sõltuvust autentse liikluse all, mida ükski ettevalmistuskeskkond truult ei taasta. Siduge need sama tervisanalüüsiga, mida kasutate kanaarilindude jaoks.

### Käitage kontrollitud eksperimente sama lipusüsteemi kaudu

Eksperimendilipp on koht, kus väljalaskeinseneeria kohtub tooteõppega. [A/B-testimise](https://en.wikipedia.org/wiki/A/B_testing) jaotus serveerib variante võrreldavatele kohortidele ja mõõdab valitud tulemust, toites peatüki 7.4 tooteanaluutika praktikat. Taaskasutage ühte lipu- ja sihtimissüsteemi nii ohutuse väljalaskete kui eksperimentide jaoks, nii et teil on üks auditijälg ja üks kustutuslüliti, mitte kaks paralleelset lülitikuhja, mis ei lepi kokku, kes on millises ämbris.

### Hoidke andmebaas tagasiühilduvana laienda-ja-ahenda abil

Väljalasked ja tagasipööramised püsivad ohutuna ainult siis, kui skeem talub korraga vana ja uut koodi, mis on igal järkjärgulisel väljalasel vältimatu. Kasutage mustrit **laienda ja ahenda** (paralleelmuutus): esmalt *laiendage*, lisades uusi veerge või tabeleid tagasiühilduvas migratsioonis, seejärel juurutage kood, mis kirjutab nii vanasse kui uude kujusse, seejärel täitke tagantjärele, seejärel viige lugemised üle ja alles palju hiljem *ahendage*, eemaldades vana kuju, kui ükski töötav kood sellest enam ei sõltu. Ärge iial kombineerige hävitavat migratsiooni juurutusega, mis seda vajab. See distsipliin on see, mis laseb teil koodi tagasi pöörata ilma andmebaasita, mis on juba edasi liikunud, ja see seostub otse teie testimisstrateegiaga (peatükk 2.4), mis peab katma segaversiooniakna.

### Tehke muudatuste haldus salvestavaks, mitte takistavaks

Leppige audit ja voog kokku, kinnitades muudatuste klasse ette. Määratlege standardsed, madala riskiga muudatuste tüübid, mis voolavad torustikust automaatselt läbi, jäädvustades, kes kinnitas, millised testid jooksid, milline artefakt juurutati ja millised vaatajaskonnad igas ringis eksponeeriti. Reserveerige inimese muudatuste nõuandev ülevaatus tõeliselt kõrge riskiga muudatustele. Traditsiooniline [muudatuskontrolli](https://en.wikipedia.org/wiki/Change_control) nõukogu, mis kontrollib iga rutiinset juurutust, muutub kitsaskohaks, mis tõukab meeskondi suuremate, riskantsemate partiide poole, vastupidi sellele, mida see taotleb. Valitsuses saavad tegutsemisluba ja ametlik muudatuste kontroll koos progressiivse tarnega eksisteerida, kui väljalasketööriistastik annab tõendid, mida kontrolliraamistik nõuab, nii et ringipõhine kirje on auditiartefakt.

## Kompromissid: plussid ja miinused

| Muster | Plussid | Miinused | Parim sobivus |
|---|---|---|---|
| Kanaarilind | Andmepõhine, väike plahvatusraadius | Vajab häid mõõdikuid ja liiklusmahtu | Suured kasutajale nähtavad teenused |
| Sinine-roheline | Kohene ümberlülitus ja tagasipööramine | Kahekordistab keskkonnakulu ümberlülituse ajal | Kriitilised teenused, mis vajavad kiiret tagasipööramist |
| Veerev | Odav, lihtne, lisakeskkonda pole | Aeglane tagasipööramine, segaversioonid elus | Olekuta sisemised teenused |
| Ringipõhine | Nimetatud vaatajaskonnad, selge auditijälg | Aeglasem täielik väljalase; rohkem koordineerimist | Reguleeritud ja mitmeteenuselised maastikud |
| Funktsioonilipud | Lahutavad juurutamise väljalasest; kohene kustutuslüliti | Lipuvõlg; testimismaatriks kasvab | Meeskonnad, kes tarnivad poolikut tööd ohutult |
| Väljalaskerongid | Ennustatav tempo, lihtne koordineerida | Seob palju muudatusi; ootab rongi | Palju meeskondi jagab väljalaset |
| Nõudmisel väljalase | Väikesed partiid, kiire tagasiside | Raskem meeskondadevaheline koordineerimine | Kõrge usaldusega pideva tarne meeskonnad |

Keskne pinge on koordineerimise ja sõltumatuse vahel. **Väljalaskerongid** koondavad paljude meeskondade muudatused fikseeritud ajakavale, mida on lihtne mõista, kuid mis sunnib valmis muudatust ootama ja seob omavahel mitteseotud töö üheks sündmuseks. **Nõudmisel väljalase** laseb igal meeskonnal tarnida, kui valmis, mis on kiirem, kuid nõuab, et teenused jääksid sõltumatult juurutatavaks ja tagasiühilduvaks. Lahendus on tavaliselt lahutada artefakti ja skeemi tasandil, nii et meeskonnad *saavad* nõudmisel välja lasta, seejärel kasutada lippe ja ringe, et koordineerida *kasutajale nähtavat* hetke, kui meeskondadeülene funktsioon tegelikult sisse lülitub. Nii on tehniline väljalase ja tootekäivitus eraldi otsused ning kumbki ei blokeeri teist.

## Küsimused meeskonnaga arutamiseks

1. **Kui väljalase läheb kell 2 öösel valesti, mitu sekundit võtab tagasipööramine ja kes või mis päästikule vajutab?** Aus vastus paljastab, kas olete tõeliselt lahutanud juurutamise väljalasest või lisanud lihtsalt lipud seotud protsessi peale. Tagasipööramine, mis nõuab uuesti ehitamist, andmebaasimigratsiooni tagasivõtmist või välja kutsutud inimest otsustama, ei ole tagasipööramine, see on teine intsident. Tooge oma kolme tähtsaima teenuse tegelik mehhanism: lipp või liiklusnihe, mis eksponeerimise tagasi pöörab, tervisesignaal, mis seda automaatselt käivitab, ja skeemi garantii, mis teeb tagasipööramise ohutuks. Suure maastiku jaoks määrab see teie tegeliku plahvatusraadiuse, sest kiire automaatne tagasipööramine on see, mis hoiab regressiooni katkestuseks muutumast. Kui vastust mõõdetakse koosolekutes, mitte sekundites, on see esimene asi, mida parandada.

2. **Milline on teie poliitika lippude pensionistamiseks ja kui palju lipuvõlga te praegu kannate?** Iga funktsioonilipp on kahvel teie koodis, mis korrutab olekute arvu, mille üle peate arutlema ja mida testima, ja lipp, mis ületab oma eesmärgi, on puhas kohustus. Otsustage reegel nüüd: iga väljalaskelipp saab omaniku ja aegumiskuupäeva, aegunud lipud ilmuvad armatuurlauale ja nende eemaldamine on planeeritud töö, mitte kunagi-koristamine. Tooge elavate lippude arv, nende vanused ja kui paljud on üle oma ettenähtud eemaldamiskuupäeva. Suures koodibaasis muutuvad kontrollimatud lipud püsivaks tingimuslikuks keerukuseks, mida keegi ei julge kustutada, ja ohutusmehhanism muutub vigade allikaks. Meeskonna taluvus selle numbri suhtes on tegelikult väide selle kohta, kui tõsiselt see käsitleb operatiivhügieeni.

3. **Kas teie muudatuste kinnitamise protsess teeb väljalasked ohutumaks või lihtsalt aeglasemaks?** Paljud organisatsioonid käitavad muudatuste nõuandekogu, mis vaatab üle iga juurutuse, ja ebamugav küsimus on, kas see on kunagi tegelikult halba muudatust peatanud või lihtsalt lisanud latentsust. Tooge andmeid: mediaankinnituse viivitus, muudatuse rikkemäär nõukogu poolt üle vaadatud versus eelkinnitatud muudatuste puhul ja kui sageli ülevaatus koondab väikesed muudatused suuremateks, riskantsemateks. Eesmärk on reserveerida inimese ülevaatus tõeliselt kõrge riskiga muudatustele, lastes samal ajal standardmuudatustel torustikust automaatse tõendite jäädvustamisega läbi voolata. Reguleeritud ja valitsuskontekstide jaoks kontrollige, et väljalasketööriistastik toodab auditikirje, mida kontrolliraamistik vajab, nii et kontroll muutub tarnimise kõrvalsaaduseks, mitte selle ees olevaks väravaks. Kui ülevaatus lisab viivitust ilma rikkeid vähendamata, on see teater vastavuskostüümis.

4. **Milliste objektiivsete tervisesignaalide järgi olete valmis masinal tegutseda laskma ja kas igal tipptasandi teenusel on tegelikult piisavalt head mõõdikud, mille põhjal väravdada?** Automatiseeritud kanaarilinnuanalüüs ja veaeelarve väravdamine töötavad ainult siis, kui veamäära, latentsust ja küllastust mõõdetakse piisavalt puhtalt, et usaldada edutamist või tagasipööramist ilma inimeseta ahelas, ja paljud meeskonnad avastavad intsidendi ajal, et nende signaalid on otsustamiseks liiga mürarikkad või hõredad. Suure maastiku jaoks määrab see, kui palju teie väljalaskemahust saab ohutult voolata ilma käsitsi hoidmiseta, mis on vahe platvormi vahel, mis skaleerub, ja platvormi vahel, mis vajab inimest iga väljalaset jälgimas. Tooge oma kolme kriitilisema teenuse tegelikud armatuurlauad: mõõdikud, mille põhjal väravdate, liiklusmaht, mis teeb kanaarilinnu statistiliselt tähenduslikuks, ja teie automatiseeritud analüüsi valepositiivsete määr. Reguleeritud ja valitsuse seadetes toidavad samad signaalid auditeeritavat kirjet, seega on halb jälgitavus nii töökindluse lünk kui ka vastavuse lünk ning mõõdikute kvaliteedi rahastamine peaks olema plaanis nimetatud rida, mitte eeldatud võimekus.

5. **Kas teie skeemimuudatused tegelikult jäävad tagasipööramisele ellu ja kuidas tõestate, et segaversiooniaken on ohutu enne tarnimist?** Progressiivne tarne lubab kiiret tagurpidikäiku, kuid funktsiooniga seotud hävitav migratsioon tühistab selle lubaduse vaikselt, sest koodi tagasipööramine jätab selle osutama andmebaasile, mis on juba edasi liikunud. Suure organisatsiooni jaoks, kus paljud teenused jagavad skeemi, risk liitub: ühe meeskonna ahendussamm võib teise meeskonna tagasipööramise kinni jätta, seega peab laienda-ja-ahenda distsipliin olema jagatud standard, mitte kohalik harjumus. Tooge oma migratsioonikäsiraamat ja tõendid, et seda järgitakse: kuidas eraldate laiendamise ahendamisest, kas topeltkirjutust ja tagantjärele täitmist testitakse koormuse all ning kuidas teie testikomplekt harjutab vana koodi uue skeemi vastu ja uut koodi vana vastu. Pikaealisi andmeid ja ametlikku muudatuste kontrolli kandvate ettevõtte ja valitsuse maastike jaoks ei ole pöördumatu migratsioon ainult katkestuse risk, see on andmeterviklikkuse ja auditi risk, mida planeeritud hooldusaken ei päästa.

6. **Kui meeskondadeülene funktsioon hõlmab meeskondi, kes tarnivad erineva kiirusega, kes omab hetke, mil see sisse lülitub, ja kuidas koordineerite ilma nende juurutusi siduma?** Juurutamise väljalasest lahutamise mõte on, et iga meeskond saab oma artefakti sõltumatult tarnida, samal ajal kui üks lipp juhib kasutajale nähtavat käivitust, kuid see peab paika ainult siis, kui keegi omab käivitusotsust ja lipu sihtimist üle teenusepiiride. Suure meeskonna jaoks on rikkeviis de facto väljalaskerong, mida keegi ei valinud: üks aeglane teenus sunnib kõiki teisi meeskondi ootama või koordineerimata lipu ümberlülitus eksponeerib pooleldi ühendatud funktsiooni. Tooge oma järgmise mitmeteenuselise käivituse sõltuvuskaart, käivituslipu omanik ja tagasiühilduvuse garantiid, mis lasevad igal teenusel oma kellaga juurutada. Ametlike käivituskinnitustega ettevõtte ja valitsuse programmides nimetage, kes allkirjastab meeskondadeülese sisselülituse ja milliseid tõendeid nad näevad, nii et koordineeritud käivitus on tahtlik, kirjas otsus, mitte juhus selle järgi, kes viimasena liitis.

## Sektori vaade

**Idufirma.** Juurutamise väljalasest lahutamine tasub end ära ka kolme inseneriga, kuid hoidke see odavana. Mähkige uus töö väljalaskelippu, mille vaikeväärtus on väljas, tarnige tüvesse ja lülitage funktsioonid sisse esmalt enda jaoks, enne kliente, nii et pooleli muudatus ei blokeeri kunagi juurutust. Jätke vahele rasked kanaarilinnuanalüüsi platvormid, mida te mehitada ei suuda: hostitud liputeenus ja kõva kustutuslüliti ostavad enamiku ohutusest ning üks inimene, kes omab iganädalast lipukoristusrituaali, hoiab võla teie kiirust alla neelamast.

**Väikeettevõte.** Ilma väljalaskeinseneri ja kitsa eelarvega toetuge sellele progressiivsele tarnele, mida teie olemasolev platvorm juba pakub, mitte ehitage väljalassüsteemi. Hallatud majutus, funktsioonilipu SaaS või teie raamistiku sisseehitatud etapiviisiline väljalase katab tavaliselt väikese plahvatusraadiuse, mida vajate. Käsitlege tagurpidikäiku kui asja, mida peate õigeks saama: muudatus, mille saate sekunditega välja lülitada, loeb palju rohkem kui keerukas automatiseeritud analüüs, mida teil pole aega häälestada.

**Suurettevõte.** Probleem on järjepidevus üle paljude meeskondade ja teenuste: jagatud lipusõnavara omanike, tüüpide ja aegumisega, standardne ringipõhine väljalase ja veaeelarve väravdamine, mida rakendatakse igal pool samamoodi, nii et rühmad lõpetavad rivaalitsevate lülitikuhjade leiutamise. Valitsege lipuvõlga kogu maastiku mõõdikuna, standardiseerige laienda-ja-ahenda migratsioonid, nii et ühe meeskonna skeemimuudatus ei jäta kunagi teise meeskonna tagasipööramist kinni, ja tehke auditeeritav väljalaskekirje kõrvalsaaduseks, mida iga teenus väljastab samas kujus. Kinnitage standardmuudatused ette ja reserveerige inimese ülevaatus tõeliselt kõrge riskiga muudatustele, nii et kontroll skaleerub ilma nõukoguta kriitilisel teel.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad iga väljalaset. Tehke väljalasketööriistastik auditi tõendite allikaks, nii et iga ringi laiendamine registreerib kinnitava volituse, jooksnud testid, artefakti räsi ja täpse eksponeeritud populatsiooni ning tegutsemisluba eksisteerib koos progressiivse tarnega, mitte ei võitle sellega. Eelistage sinine-roheline või ringipõhiseid mustreid, mille nimetatud vaatajaskondi saavad lugeda nii audiitor kui intsidendile reageerija, kinnitage tulemuslikud muudatused varjuliiklusega elavate juhtumite vastu enne, kui ükski kodanik on mõjutatud, ning hoidke auditeeritav kirje artefaktina, mille kontrolliraamistik aktsepteerib planeeritud suure paugu akna asemel.

## Näited

**Idufirma.** Kümne inimesega SaaS-ettevõte tarnib tüvesse mitu korda päevas ja mähib iga uue võimekuse väljalaskelippu, mille vaikeväärtus on väljas. Riskantne uus arveldusintegratsioon käivitub pimedas: nad käitavad selle vastu nädal aega varjuliiklust, jälgides, kuidas see käsitleb päris päringukujusid ilma kliendimõjuta, seejärel veeretavad selle välja ring ringi haaval, alustades oma kontodest ja käputäiest sõbralikest beetakülalistest. Kui veamäärad hüppavad viieprotsendilises ringis, lülitab automatiseeritud kontroll lipu sekunditega välja ja nad siluvad rahulikult esmaspäeval. Üks insener omab iganädalast lipukoristusrituaali, nii et lülitid kunagi ei kuhju.

**Suurettevõte.** Ülemaailmne maksete ettevõte koordineerib muudatust, mis hõlmab kuut teenust ja jagatud skeemi. Iga meeskond juurutab oma artefakti sõltumatult ja tagasiühilduvalt laienda-ja-ahenda abil, nii et uued veerud on olemas ja topeltkirjutatud juba ammu enne, kui ükski kasutaja funktsiooni näeb. Kasutajale nähtav käivitus on üks eksperimendilipp, veeretatud läbi ringide, mis on seotud veaeelarve tervisega: sisene, siis üks väike riik, siis laienev protsent, automatiseeritud kanaarilinnuanalüüsiga, mis igal sammul edutab või tagasi pöörab. Lipuvalitsemise teenus jõustab omanikke, tüüpe ja aegumist üle maastiku ning eelkinnitatud standardmuudatused voolavad ilma nõukoguta, samal ajal kui ainult skeemi ahendussamm saab inimese ülevaatuse. Iga ringi üleminek on logitud, nii et auditijälg kirjutab end ise.

**Riigisektor.** Riiklik toetuste amet tegutseb tegutsemisloa ja ametliku muudatuste kontrolli all. Selle asemel, et käsitleda progressiivset tarnet vastavusriskina, teeb see väljalasketööriistastiku auditi tõendite allikaks: iga ringi laiendamine registreerib kinnitava volituse, jooksnud testid, artefakti räsi ja täpse eksponeeritud populatsiooni. Uus õiguslikkuse arvutus käivitub pimedas ja seda kinnitatakse varjuliiklusega elavate juhtumite vastu, seejärel veeretatakse välja piirkond piirkonna haaval lipu taga sinine-roheline ümberlülitusega koheseks tagasipööramiseks. Standardmuudatused klassifitseeritakse ette, nii et rutiinne töö ei seisa nõukogu taga järjekorras, samal ajal kui kõrge riskiga poliitikamuudatused saavad ikka ametliku ülevaatuse. Auditeeritav väljalaskekirje rahuldab kontrolliraamistikku täielikumalt kui vana kvartaalne suure paugu väljalase kunagi.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Progressiivse tarne tulu domineerivad vältitud intsidendid ja nende kahanenud tõsidus. Muudatus, mis jõuab ühe protsendini kasutajatest ja pöörab automaatselt tagasi, maksab ümardusvea, samal ajal kui sama defekt täielikul eksponeerimisel võib tähendada tunde katkestust, hädareageerimist ja mainekahju. Juurutamise väljalasest lahutamine muudab ka väljalaske enda planeeritud, kõrge stressiga sündmusest rutiinseks, mis vähendab koordineerimismaksu, mis kasvab meeskonna suurusega mittelineaarselt. Käivitusotsuse lahutamine juurutamisest laseb tootel ja inseneerial liikuda oma kellaga, nii et turunduskuupäev ei sunni kunagi riskantset koodikülmutust.

Omamise kogukulu on päris, kuid selle tulu vastu tagasihoidlik. Investeerite lipuplatvormi, kanaarilinnuanalüüsi tööriistastikku, piisavalt headesse tervisemõõdikutesse, mille põhjal väravdada, ja tagasiühilduvate skeemimuudatuste distsipliini. Korduv kulu on lipuhügieen ja suurem testimismaatriks, mille lipud loovad, mistõttu on haldamata lipumaastik peamine viis, kuidas see praktika kalliks muutub. Mitte-omaksvõtmise kulu makstakse plahvatusraadiuses: iga väljalase on kõik-või-mitte-midagi, tagasipööramised on aeglased ja üksainus halb juurutus võib kõik korraga maha võtta. Reguleeritud organisatsioonide jaoks on vastavusdividend otsustav, sest sama mehhanism, mis piirab eksponeerimist, genereerib ka auditeeritavad tõendid, mis muidu koostataks käsitsi.

## Antimustrid ja lõksud

- **Juurutamine võrdub väljalase.** Nende sidumine teeb iga kasutajale nähtava muudatuse riskantseks, kõik-korraga sündmuseks ilma tagurpidikäiguta.
- **Lipuvõlg.** Lülitid, mis ületavad oma eesmärgi, muutuvad püsivaks tingimuslikuks keerukuseks, mida keegi ei julge kustutada.
- **Lipud, mis ebaõnnestuvad avatult.** Liputeenuse katkestus, mis vaikimisi läheb uuele, testimata rajale, muudab väikese luksatuse katkestuseks.
- **Tagasipööramine, mis vajab skeemi tagasivõtmist.** Funktsiooniga koos tarnitud hävitav migratsioon jätab teid võimetuks koodi ohutult tagasi pöörata.
- **Käsitsi edutamine aimdusega.** Väljalaske edasiviimine, sest see „näeb korras välja“, mitte määratletud tervisekriteeriumide ja veaeelarvete põhjal.
- **Väljalase ilma tagasipööramisplaanita.** Funktsiooni sisselülitamise kavandamine, kavandamata selle väljalülitamist.
- **Muudatusnõukogu kummitemplid.** Ülevaatus, mis iial midagi tagasi ei lükka, lisab viivitust ilma ohutust lisamata ja tõukab meeskondi suurte partiide poole.
- **Eksperimendi- ja ohutuslipud eraldi süsteemides.** Kaks lülitikuhja, mis ei lepi kokku, kes on millises ämbris, kahekordistades auditipinda.

## Küpsusmudel

- **Tase 1, algatamine:** Juurutamine ja väljalase on sama sündmus. Muudatused lähevad välja korraga, tagasipööramine tähendab vana ehituse käsitsi uuesti juurutamist ning skeemimigratsioonid on hävitavad ja funktsioonidega seotud. Mis tahes järkjärguline eksponeerimine on ad hoc, reaktiivne ja dokumenteerimata.
- **Tase 2, arendamine:** Funktsioonilipud on mõnede meeskondade jaoks olemas ja peidavad pooleli tööd, kuid neil puuduvad omanikud, tüübid ja aegumine ning võlg kuhjub. Kanaarilindu või sinist-rohelist kasutatakse mõne kriitilise teenuse jaoks, rakendatuna ebajärjekindlalt meeskonnati. Tagasipööramine on skriptitud, kuid inimese poolt käivitatud ning skeemimuudatused on tagasiühilduvad ainult mõnikord.
- **Tase 3, standardimine:** Juurutamine ja väljalase on organisatsiooni ulatuses vaikimisi lahutatud. Lipud on tüübitud, omatud ja aeguvad ohutute vaikeväärtustega, järgides dokumenteeritud ja jõustatud standardit. Progressiivne tarne ringipõhise väljalaske ja automatiseeritud kanaarilinnuanalüüsiga on norm, laienda-ja-ahenda migratsioonid on nõutud ning standardmuudatused voolavad torustikust automaatse tõendite jäädvustamisega.
- **Tase 4, juhtimine:** Väljalaskeprotsessi mõõdetakse ja kontrollitakse andmetega. Muudatuse rikkemäära, keskmist taastamisaega, tagasipööramise latentsust, lipu vanust ja arvu ning kanaarilinnu valepositiivsete määra jälgitakse lähtetasemete ja veaeelarvete vastu ning väljalasked väravdatakse nende SLO-de põhjal (peatükk 9.1), nii et edutamine ja tagasipööramine tegutsevad automaatselt määratletud tervisesignaalide põhjal. Lipuvõlga raporteeritakse kogu maastiku mõõdikuna ja see pensionistatakse ajakava järgi ning kõrvalekalded väljalaskestandardist ilmuvad armatuurlauale, mitte järelanalüüsis.
- **Tase 5, orkestreerimine:** Progressiivset tarnet täiustatakse pidevalt ja see on lõimitud üle organisatsiooni. Pimedad käivitused ja varjuliiklus vähendavad suurte muudatuste riski rutiinselt, eksperimendid ja ohutuse väljalasked jagavad ühte lipusüsteemi ja auditijälge ning väljalaskepoliitika kohandub veaeelarve seisundiga reaalajas. Auditeeritav väljalaskekirje rahuldab muudatuste kontrolli (peatükk 9.3) kõrvalsaadusena ning organisatsioon häälestab oma ringe, väravaid ja lävesid tõendite põhjal, kui maastik ja riskipilt nihkuvad.

## Arutelumõtted

1. Kus on teie kõige kriitilisema teenuse puhul õige piir automaatse tervisega väravdatud tagasipööramise ja inimese otsuse vahel ning millist signaali usaldaksite piisavalt, et lasta masinal üksi tegutseda?
2. Kas eksperimendilipud ja väljalaskelipud peaksid jagama ühte platvormi ja ühte kustutuslülitit või loob nende ühendamine rohkem riski, kui eemaldab?
3. Kuidas otsustate väljalaskeronga ja nõudmisel väljalaske vahel, kui funktsioon hõlmab mitut meeskonda, kes tarnivad erineva kiirusega?
4. Milline on väljalaskelipu aus poolestusaeg teie koodibaasis ja mis teeks eemaldamise sama rutiinseks kui loomise?
5. Kuidas peaks veaeelarve seisund muutma, kes tohib välja lasta, ja kes omab otsust väljalasked külmutada, kui eelarve on kulutatud?
6. Mida konkreetset tõendit peab teie reguleeritud kontekstis väljalase väljastama, et kontrolliraamistik aktsepteeriks progressiivset tarnet planeeritud väljalaskeakna asemel?

## Põhijäreldused

- **Lahutage juurutamine väljalasest.** Koodi tarnimine ja funktsiooni eksponeerimine on erinevad otsused ning lipud on need, mis need lahti seovad.
- **Laske välja progressiivselt.** Kanaarilind, sinine-roheline, veerev ja ringipõhised mustrid piiravad plahvatusraadiust; valige teenusetasandi kaupa riski järgi.
- **Väravdage tervise ja veaeelarvete põhjal.** Laske määratletud signaalidel ja SLO-del (peatükk 9.1) juhtida automaatset edutamist ja tagasipööramist, mitte kalendritel ega optimismil.
- **Kavandage tagurpidikäik esmalt.** Kiire, ohutu tagasipööramine kahandab plahvatusraadiust enne, kui teie intsidendiprotsess (peatükk 9.3) täielikult käivitub.
- **Tüüpige, omage ja aegutage iga lipp.** Väljalaske-, operatiiv-, eksperimendi- ja õiguselippudel on erinev eluiga; haldamata lipud muutuvad võlaks.
- **Tehke skeemimuudatused tagasiühilduvaks.** Kasutage laienda-ja-ahenda, nii et nii väljalase kui tagasipööramine jäävad segaversiooniaknas ohutuks (peatükk 2.4).
- **Laske kinnitustel salvestada, mitte takistada.** Kinnitage standardmuudatused ette ja reserveerige inimese ülevaatus kõrgele riskile, nii et väljalaskekirje on auditi tõend.

## Viited ja lisalugemine

- Jez Humble ja David Farley, *Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation*.
- Nicole Forsgren, Jez Humble ja Gene Kim, *Accelerate: The Science of Lean Software and DevOps*.
- Gene Kim, Jez Humble, Patrick Debois ja John Willis, *The DevOps Handbook*.
- Betsy Beyer, Chris Jones, Jennifer Petoff ja Niall Richard Murphy (toim.), *Site Reliability Engineering*.
- Pete Hodgson, "Feature Toggles (Feature Flags)" (essee martinfowler.com-is).
- Danilo Sato, "Canary Release" ja Martin Fowler, "BlueGreenDeployment" (esseed martinfowler.com-is).
- Sam Newman, *Building Microservices: Designing Fine-Grained Systems* (laienda-ja-ahenda ning sõltumatu juurutatavus).
- Pramod Sadalage ja Scott Ambler, *Refactoring Databases: Evolutionary Database Design* (paralleelmuutuse skeemimigratsioonid).
- Ron Kohavi, Diane Tang ja Ya Xu, *Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing*.
- James Governor, "Progressive Delivery" (RedMonk, termini loomine).
