# 4.2 Rakenduse turve

## Ülevaade ja motivatsioon

Rakenduse turve on koht, kus abstraktsed ohud kohtuvad konkreetse koodiga. Enamik pealkirjadesse jõudvaid rikkumisi on tuletatav rakenduskihi veast: süstimine, katkine autentimisvoog, paljastatud saladus või kompromiteeritud sõltuvus. Suurte meeskondade jaoks, kes tarnivad palju teenuseid, ei ole raske osa teadmine, et need vead on olemas. Raske on nende ennetamine järjepidevalt üle laialivalguva koodibaasi, mille on aastate jooksul kirjutanud tuhanded käed.

Ettevõtete jaoks on rakenduse turve kliendiusalduse ja regulatiivse kohustuse küsimus. Viga sisselogimisvoos või maksetees võib vallandada pettuse, trahvid ja kohustusliku rikkumisest teatamise. Riigi süsteemid seisavad silmitsi samade tehniliste riskidega suurema panusega andmete puhul: toetuste kõlblikkus, maksukirjed, kriminaalõiguse andmed ja riiklik taristu. Mõlemas keskkonnas on rakendus eesuks ning ründajad uurivad seda pidevalt ja automaatselt.

See peatükk käsitleb praktikaid, mis hoiavad rakendused vastupidavana: levinud haavatavusklasside tundmine ja nende vastu kaitsmine, sisendi valideerimine ja väljundi kodeerimine, autentimise ja autoriseerimise õigeks tegemine, saladuste haldamine ja tarkvara tarneahela turvamine, mis üha enam määrab teie tegeliku ründepinna.

*Vt ka:* peatükk 4.1 (turbe alused, ohumodelleerimine ja turvaline arenduse elutsükkel), peatükk 10.3 (avatud lähtekoodi tarneahel ja litsentsimine) ning peatükk 10.2 (SBOM-id, risk ja kindlustunne).

## Põhiprintsiibid

- **Ärge iial usaldage sisendit.** Käsitlege kõiki andmeid, mis ületavad usalduspiiri, vaenulikena, kuni need on valideeritud.
- **Turvalised vaikeväärtused.** Turvaline tee peaks olema lihtne tee; ebaturvaline käitumine peaks nõudma tahtlikku, nähtavat vaeva.
- **Ebaõnnestuge suletult.** Kui turbekontrolli ei saa lõpule viia, keelake juurdepääs, mitte lubage seda.
- **Sügavuti kaitse rakenduskihis.** Kombineerige valideerimist, kodeerimist, parameetriseerimist ja raamistiku kaitseid; ärge toetuge ühele.
- **Vähimad õigused identiteetidele ja tokenitele.** Piiritlege mandaadid kitsalt ja aegutage need kiiresti.
- **Teie sõltuvused on teie kood.** Vastutate kõige turvalisuse eest, mida tarnite, sealhulgas kolmanda osapoole ja avatud lähtekoodiga komponentide eest.
- **Standardid improvisatsiooni asemel.** Kasutage kontrollitud raamistikke nagu [OWASP](https://en.wikipedia.org/wiki/OWASP) (Open Worldwide Application Security Project) ASVS, mitte leiutage omi turbekontrolle.

## Soovitused

### Tundke ja kaitske OWASP Top 10, verifitseerige ASVS-iga

OWASP Top 10 on tööstuse baasloend kõige kriitilisematest veebirakenduse riskidest: katkine juurdepääsukontroll, krüptograafilised rikked, süstimine, ebaturvaline kavand, turbe valekonfiguratsioon, haavatavad komponendid, autentimisrikked, andmeterviklusrikked, logimisrikked ja serveripoolne päringu võltsimine. Käsitlege seda nõutava teadmisena iga insenerile, mitte ainult vastavusviitena, mis ära panna.

Range testitava standardi jaoks võtke kasutusele **OWASP Application Security Verification Standard (ASVS)**. ASVS määratleb turbenõuded kolmel kindlustunde tasemel, andes teile konkreetsed auditeeritavad kontrollid, mille vastu kavandada ja testida. Valige tase, mis sobib iga rakenduse riskiga, ja verifitseerige selle vastu.

### Valideerige sisend ja kodeerige väljund

Süstimisvead jäävad kahjulikumate hulka just seetõttu, et neid on nii lihtne sisse tuua. Kaitske kihiliste kontrollidega:

- **Valideerige sisend** rangete lubatud loendite vastu (oodatud tüüp, pikkus, vorming, vahemik). Lükake tagasi, mitte puhastage, kus saate.
- **Kasutage parameetriseeritud päringuid** ja [ettevalmistatud lauseid](https://en.wikipedia.org/wiki/Prepared_statement) kogu andmebaasijuurdepääsul; ärge iial ehitage SQL-i stringide ühendamisega. Kasutage turvalisi päringuehitajaid ja ORM-e (objekt-relatsioonilised kaardistajad) õigesti.
- **Kodeerige väljund** kontekstipõhiselt. HTML, HTML atribuudid, JavaScript, URL-id ja CSS nõuavad igaüks erinevat kodeerimist. Toetuge raamistiku automaatsele paomisele ja mõistke selle piire.
- **Ennetage [saidiülest skriptimist](https://en.wikipedia.org/wiki/Cross-site_scripting) (XSS)** väljundi kodeerimise pluss tugeva Content Security Policy abil teise kihina.
- **Ennetage käsu- ja malli süstimist**, vältides käsuriba kutsumist ebausaldusväärsete andmetega ning kasutades loogikavabu või liivakastis malle.

### Tehke autentimine ja autoriseerimine õigeks

Autentimine tõestab, kes kasutaja on. Autoriseerimine otsustab, mida ta tohib teha. Mõlemad ebaõnnestuvad sageli, seega tehke need õigeks.

- Eelistage väljakujunenud protokolle: **[OAuth 2.0](https://en.wikipedia.org/wiki/OAuth)** delegeeritud autoriseerimiseks ja **[OpenID Connect](https://en.wikipedia.org/wiki/OpenID_Connect) (OIDC)** autentimiseks. Ärge ehitage neid nullist.
- Jõustage **[mitmefaktoriline autentimine](https://en.wikipedia.org/wiki/Multi-factor_authentication) (MFA)**, eriti privilegeeritud ja haldusjuurdepääsul.
- Salvestage paroole ainult soolatud räsidena, kasutades kaasaegset aeglast mälurasket algoritmi (nagu [Argon2](https://en.wikipedia.org/wiki/Argon2) või [bcrypt](https://en.wikipedia.org/wiki/Bcrypt)). Ärge iial salvestage ega logige lihttekstis mandaate.
- Hallake **seansse** hoolikalt: genereerige krüptograafiliselt tugevaid tokeneid, seadke turvalised ja HttpOnly küpsiselipud, pöörake privileegi muutumisel ja aegutage jõudeseansid.
- Jõustage **autoriseerimine serveris iga päringu jaoks**, kontrollides, et autenditud osapool omab konkreetset ressurssi või tohib sellele ligi pääseda. Katkine objektitaseme autoriseerimine (teise kasutaja kirjele juurdepääs ID muutmisega) on üks levinumaid ja tõsisemaid API vigu.
- Tsentraliseerige autoriseerimisloogika, kus see on praktiline, et poliitika oleks järjepidev ja auditeeritav.

### Hallake saladusi ja pöörake võtmeid

Lähtekoodi kõvakodeeritud saladused on mitmeaastane rikkumiste põhjus. Ehitage distsiplineeritud harjumus saladuste haldamise ümber:

- Hoidke saladusi pühendatud saladuste haldurites või varandusvõlvis, mitte kunagi lähtekoodis, konfiguratsioonifailides ega keskkonnamuutujates, mis versioonihaldusse kinnitatakse.
- Skannige kommiteid ja hoidlaid lekkinud saladuste suhtes automaatselt ning blokeerige liitmised, mis neid sisse toovad.
- Pöörake võtmeid ja mandaate korrapäraselt ning kohe iga kahtlustatud paljastamise korral. Eelistage lühiealisi automaatselt väljastatud mandaate pikaealistele staatilistele.
- Rakendage vähimaid õigusi igale saladusele: piiritlege see täpselt sellega, mida see vajab.
- Krüpteerige saladusi puhkeolekus ja ülekandel ning auditeerige neile juurdepääsu.

### Turvake tarkvara tarneahel

Kaasaegsed rakendused koostatakse enamasti kolmanda osapoole komponentidest, mis teeb tarneahelast peamise ründepinna.

- Hoidke iga rakenduse jaoks **[tarkvara komponendiloendit](https://en.wikipedia.org/wiki/Software_bill_of_materials) (SBOM)**, et teaksite täpselt, mida tarnite, ja saaksite kiiresti reageerida, kui uus haavatavus ilmub.
- Skannige sõltuvusi pidevalt (tarkvara koostisanalüüs ehk SCA) ja parandage teadaolevalt haavatavad komponendid kiiresti.
- Kinnitage ja verifitseerige sõltuvuste versioone; kasutage lukufaile ja usaldatud registreid.
- Võtke kasutusele **SLSA** (Supply-chain Levels for Software Artifacts), et tõsta ehituse terviklust, ja genereerige **päritolutõendeid**, mis kirjeldavad, kuidas artefakte ehitati.
- **Allkirjastage artefakte** ja verifitseerige allkirju enne juurutamist, et saaksite usaldada, et töötav on see, mida ehitasite.
- Turvake ehitussüsteem ise; kompromiteeritud CI torustik võib süstida pahatahtlikku koodi igasse allavoolu tarbijasse.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| Osta/võta kasutusele identiteedipakkuja (OIDC) | Lahinguis järele proovitud, MFA sisseehitatud, vähem turvatavat koodi | Tarnijasõltuvus, lõimimisvaev, kulu |
| Ehita eritellimusautentimine | Täielik kontroll, välist sõltuvust pole | Äärmiselt lihtne valesti teha, kõrge hooldus |
| Range lubatud loendi valideerimine | Blokeerib terveid haavatavusklasse | Võib rikkuda seaduspäraseid äärejuhte, rohkem ettetööd |
| Lühiealised mandaadid | Väike rikkumisaken, automaatne tühistamine | Nõuab töökindlat väljastustaristut |
| Agressiivsed sõltuvuste uuendused | Vähem teadaolevaid haavatavusi | Voolavus, võimalikud katkestavad muudatused, testikoormus |
| SBOM + allkirjastamine + päritolu | Kiire intsidendile reageerimine, kontrollitav usaldus | Tööriistade ja protsessi investeering, kultuurimuutus |

Korduv kompromiss on ettetööga rangus versus pidev kokkupuude. Eritellimusautentimise ehitamine või sõltuvushügieeni vahelejätmine tundub täna kiirem ja maksab teile hiljem tohutult. Kontrollitud standardite ja automatiseeritud tarneahela kontrollide kasutuselevõtt maksab nüüd vaeva, kuid see muudab piiramatu ettearvamatu riski hallatuks piiratuks. Suurte meeskondade jaoks loeb kõige rohkem automatiseerimise kordaja: sillutatud tee malli kord rakendatud kontroll kaitseb iga seda kasutavat teenust.

## Küsimused meeskonnaga arutamiseks

1. **Milliseid ASVS kontrolle te oma sillutatud tee raamistikku sisse ehitate, et insenerid need tasuta saaksid?** Suure meeskonna suurima mõjuga käik on teha turvaline tee vaikeväärtuseks, nii et jagatud raamistikus kord kirjutatud kontroll kaitseb iga seda omaks võtvat teenust. Otsustage, millised ASVS nõuded (parameetriseeritud päringud, väljundi kodeerimine, turvalised seansilipud, serveripoolsed autoriseerimiskontrollid) kuuluvad malli, mitte iga inseneri mällu. Ettevõtte ja riigi portfellides otsustage ka, millised rakendused vajavad ASVS taset 2 versus taset 3, ja siduge see iga puudutatavate andmete tundlikkusega. Tooge oma teenuste nimekiri ja märkige, millised pärivad need vaikeväärtused juba ja millised teostavad turvet käsitsi uuesti, sest käsitsi tehtud on kohad, kus süstimine ja katkine juurdepääsukontroll peituvad. Kui turvalised vaikeväärtused elavad ainult wiki lehel, jäetakse need tarnesurve all vahele, seega pange need koodi.

2. **Kuidas leiate ja parandate katkise objektitaseme autoriseerimise üle iga API, mitte ainult uute?** Teise kasutaja kirjele juurdepääs ID muutmisega on üks levinumaid ja tõsisemaid API vigu ning see peidab end vanemates otspunktides, mis eelnevad teie praegustele standarditele. Serveripoolne autoriseerimine igal päringul ja igal objektil on reegel, kuid raske osa on kontrollida, et see kehtib üle laialivalguva aastaid vana koodibaasi, mille kirjutasid paljud käed. Otsustage, kas tsentraliseerite autoriseerimisloogika, lisate automaattestid, mis üritavad üürnikutevahelist juurdepääsu, või käitate kõigepealt suunatud testimist oma kõrgeima riskiga API-de vastu. Tooge oma inventuur otspunktidest, mis paljastavad objektide identifikaatoreid, ja järjestage need selle tundlikkuse järgi, mida nad tagastavad. Ilma kavandatud pühkimiseta jätkate selle vea tarnimist ja avastate selle alles siis, kui teadlane või ründaja seda teeb.

3. **Mis on teie plaan järgmise laialt levinud sõltuvushaavatavuse jaoks: kui kiiresti saate leida ja paigata iga mõjutatud teenuse?** Kui populaarsesse teeki ilmub kriitiline viga, tuvastavad täpse SBOM-iga ettevõtted mõjutatud teenused tundidega, samas kui teised veedavad nädalaid otsides, ja see kiiruse lõhe otsustab, kui palju kahju te saate. Otsustage nüüd, kas toodate tarkvara komponendiloendi iga artefakti jaoks, kas sõltuvuste skannimine töötab igas torustikus ja kes omab hädapaikamise otsust. Reguleeritud ja riigi ostjate jaoks on SBOM-id ja allkirjastatud päritolu üha enam ärimise tingimus, nii et see valmisolek kaitseb ka tulu. Tooge aus vastus harjutusele: valige laialt kasutatav teek ja mõõtke, kui kaua võtab nimekirja koostamine igast teenusest, mis seda tarnib. Kui vastus on mõõdetud päevades, investeerige inventuuri ja allkirjastamisse, enne kui järgmine intsident teid selleks sunnib.

4. **Kuidas liigute pikaealistelt staatilistelt saladustelt lühiealistele automaatselt väljastatud mandaatidele ja millised süsteemid seda täna blokeerivad?** Kõvakodeeritud ja pikaealised saladused on mitmeaastane rikkumise põhjus ning lahendus, nõudmisel väljastatavad lühiealised mandaadid, sõltub väljastustaristust, mida vanemad süsteemid sageli kasutada ei saa. Suure meeskonna jaoks on oht ebaühtlane kasutuselevõtt: kaasaegne platvorm pöörab võtmeid iga tund, samas kui pärandteenus tarnib endiselt staatilist andmebaasiparooli konfiguratsioonifailis. Otsustage, millised töökoormused saavad saladuste halduri või töökoormuse identiteedisüsteemi nüüd kasutada, millised vajavad esmalt investeeringut ja kes omab pööramise käitusjuhendit hetkel, kui võtit kahtlustatakse lekkinuks. Tooge inventuur iga kasutuses oleva mandaadi, selle eluea, selle kahjustusulatuse paljastamisel ja selle kohta, kas kommiti skannimine tabaks selle enne liitmist. Ettevõtte ja riigi keskkondades siduge see auditiga: eksamineerijad ootavad üha enam tõendeid pööramise, piiritletud juurdepääsu ja juurdepääsu logimise kohta iga saladuse jaoks ning staatiline mandaat, mida te ei saa seisakuta pöörata, on leid, mis ootab kirjutamist.

5. **Kus te endiselt käitate omaloodud või ebajärjekindlat autentimist ja mis on plaan konsolideerida kontrollitud protokollidele?** Autentimise ehitamine on üks lihtsamaid viise peenete ärakasutatavate vigade sisseviimiseks, ometi kannab enamik suuri varasid vähemalt ühte pärandsisselogimisvoogu, mis eelneb otsusele standardiseerida OAuth 2.0 ja OIDC peale. Konkureerivad surved on päris: vana voo migreerimine riskib olemasolevate kasutajate ja lõimimiste katkestamisega, samas kui selle paigale jätmine hoiab kõrge väärtusega sihtmärki alakaitstuna. Otsustage, kas konsolideerite ühele identiteedipakkujale, jõustate MFA ühtlaselt ja seate tähtaja iga eritellimusvoo pensionile saatmiseks, või aktsepteerite dokumenteeritud erandeid kompenseerivate kontrollidega. Tooge kaart iga pargi autentimistee kohta, millised jõustavad MFA-d, millised salvestavad paroole kaasaegse mälurase räsiga ja millised on eritellimusega. Ettevõtte ja riigi portfellide jaoks lisage vastavusnurk: standardid nagu NIST SP 800-63 seavad konkreetsed ootused identiteedi kindlustundele ning omaloodud voog, mis neid demonstreerida ei suuda, ei ela üle auditit ega töölubade ülevaatust.

6. **Kuidas te kontrollite, et need kontrollid tootmises tegelikult peavad, ja kas saate seda tõestada tõenditega, mitte väitega?** Turvalise vaikeväärtuse kirjutamine ei ole sama, mis teadmine, et iga teenus seda endiselt järgib, ja kontrollid vaikselt lagunevad, kui kood muutub, erandid kuhjuvad ja uued otspunktid tarnitakse. Suure meeskonna jaoks on küsimus katvuses: millised teenused käitavad staatilist analüüsi, sõltuvuste skannimist ning dünaamilist või läbiviimistestimist ja kuidas te teate, et need, mis neid vahele jätavad, ei ole teie kõrgeima riskiga rakendused? Otsustage, milline verifitseerimine on torustikus kohustuslik versus perioodiline, kes leide sorteerib ja milliseid tõendeid hoiate, et näidata kontrolli olevat testitud ja läbivat antud kuupäeval. Reguleeritud ja riigi kontekstides ei ole need tõendid valikulised: audiitorid, volitavad ametnikud ja rikkumiste uurijad küsivad kõik tõestust, et kontrollid olid verifitseeritud, ning poliitika ilma testikirjeteta rahuldab neid harva.

## Sektori vaade

**Idufirma.** Kahe või kolme inseneri ja turbespetsialistita on teie hoob pärida turvet, mitte seda ehitada: võtke kasutusele hallatud OIDC identiteedipakkuja, toetuge raamistikule, mille ORM parameetriseerib päringuid vaikimisi, ning hoidke saladusi oma platvormi saladuste halduris, mitte `.env` failides, mille meeskonnakaaslane võib kogemata kommitida. Lülitage sisse automatiseeritud sõltuvuste skannimine, mis avab paikamise tõmbetaotlused, ja käsitlege seda praegu piisavana. Ärge ehitage eritellimusautentimist ega krüptot, sest üksainus süstitud päring või üks lekkinud võti võib ettevõtte lõpetada enne, kui sellel on kliente.

**Väikeettevõte.** Teil pole tõenäoliselt rakenduse turbe spetsialisti ja eelarve on kitsas, seega ostke kontrolle, mis on põimitud juba makstud tööriistadesse ja platvormidesse, mitte mehitage pühendatud funktsiooni. Valige hostitud identiteedipakkuja koos MFA-ga, hallatud andmebaas, mis suunab teid parameetriseeritud juurdepääsule, ja hoidla host, mis skannib kommiteid lekkinud saladuste suhtes karbist välja. Koondage oma napp tähelepanu OWASP Top 10 põhitõdedele, mis põhjustavad enamiku päris rikkumisi, ning eelistage tarnijaid, kes tarnivad turvalisi vaikeväärtusi, mida te juhuslikult välja lülitada ei saa.

**Suurettevõte.** Paljude meeskondade üle on väljakutse järjepidevus: ehitage ASVS kontrollid sillutatud tee raamistikesse, et iga uus teenus pärib parameetriseeritud päringud, väljundi kodeerimise, turvalised seansid ja serveripoolse autoriseerimise tasuta. Pidage täpseid SBOM-e ja pargiülest sõltuvuste skannimist, et järgmine laialt levinud teegi haavatavus oleks tundide, mitte nädalate küsimus, ning tsentraliseerige autoriseerimispoliitika, et üürnikutevaheline juurdepääs muutuks testitavaks. Standardiseerige ühele identiteedipakkujale jõustatud MFA-ga ja hallake rakenduse turvet valitsetud portfellina riskitasemestatud ASVS tasemete ja auditeeritud tõenditega.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad kontrolle, mida peate demonstreerima, mitte ainult teostama. Verifitseerige kodanikele suunatud teenuseid OWASP ASVS vastu andmete tundlikkusega sobival tasemel, allkirjastage iga juurutatud artefakt ja tõendage selle päritolu SLSA järgi tarneahela mandaatide rahuldamiseks ning väljastage lühiealisi mandaate keskselt võlvist täieliku juurdepääsu logimisega. Oodake, et näitate audiitoritele ja volitavatele ametnikele dokumenteeritud hoiuahelat allikast tootmiseni, ning joondage identiteedi kindlustunne avaldatud standarditega nagu NIST SP 800-63.

## Näited

**Idufirma.** Kolme inseneri SaaS meeskond jätab oma sisselogimise ehitamise vahele ja võtab esimesest päevast kasutusele hallatud OIDC pakkuja, saades MFA ja turvalised parooli lähtestamised ilma turbekriitilist koodi kirjutamata, mida nad endale vea lubada ei saa. Nad toetuvad raamistiku ORM-ile, nii et päringud on vaikimisi parameetriseeritud, hoiavad saladusi platvormi saladuste halduris, mitte `.env` failides, mille meeskonnakaaslane võib kogemata kommitida, ja lülitavad sisse automatiseeritud sõltuvuste skannimise, mis avab tõmbetaotluse, kui teeki on vaja paikata. Miski sellest ei aeglusta meeskonda ning see tähendab, et üks lekkinud võti või üks süstitud päring ei lõpeta ettevõtet enne, kui sellel on kliente.

**Suurettevõte.** Jaeplatvorm, mis teenindab kümneid miljoneid ostjaid, standardiseerib autentimise OIDC-le ühe identiteedipakkuja kaudu, jõustades MFA töötajatele ja astmelise autentimise kõrge väärtusega konto muudatustele. Kogu andmebaasijuurdepääs läheb läbi ORM-i, mis on seadistatud päringuid parameetriseerima, ja Content Security Policy toetab väljundi kodeerimist. Pärast laialt avalikustatud haavatavust populaarses logiteegis laseb ettevõtte SBOM tal tuvastada iga mõjutatud teenus tundidega ja need kahe päevaga paigata, samas kui konkurendid ilma inventuurideta veetsid nädalaid otsides.

**Riigisektor.** Föderaalne toetuste amet ehitab kodanikele suunatud teenuseid, mis on verifitseeritud OWASP ASVS taseme 2 vastu, tasemega 3 komponentidele, mis käsitlevad kõige tundlikumaid kirjeid. Saladused elavad keskses võlvis, mis väljastab lühiealisi mandaate; kommiti skannimine blokeerib iga lekkinud võtme. Iga juurutatud artefakt on allkirjastatud ja selle päritolu tõendatud SLSA järgi, rahuldades föderaalset mandaati kontrollitavate tarkvara tarneahelate kohta ja andes audiitoritele selge hoiuahela allikast tootmiseni.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Rakenduse turbe kulutus ostab alla kõige tõenäolisema ja kalleima rikkumise kategooria. Omamise kogukulu hõlmab tööriistu (skannerid, saladuste haldurid, identiteedipakkujad), inseneri aega leidude parandamiseks ja turvaliste vaikeväärtuste kerget hõõrdumist. Selle vastu kaaluge selle vahelejätmise kulu: süstimise ja katkise juurdepääsukontrolli rikkumised paljastavad rutiinselt miljoneid kirjeid, vallandades regulatiivsed trahvid, kohustusliku teavitamise, pettuse kahjud, parandussprindid ja mainekahju, mis alandab tulu aastateks.

ROI on kõige tugevam, kui kontrollid on automatiseeritud ja taaskasutatud. Üks hästi seadistatud identiteedilõiming, üks kõvendatud päringukiht jagatud raamistikus ja üks torustik, mis blokeerib haavatavaid sõltuvusi, kaitsevad kogu parki marginaalse kuluga teenuse kohta. Eriti tarneahela kontrollid on läinud valikulisest hädavajalikuks: kompromiteeritud sõltuvus võib muuta iga teie kliendi ohvriks ning reguleerijad ja ettevõttekostjad nõuavad üha enam SBOM-e ja allkirjastatud päritolu äritegemise tingimusena. Juhtumi esitamisel juhtkonnale siduge investeering konkreetsete nimetatud riskidega ning hanke- ja vastavusnõuetega, mis blokeerivad tulu, kui te neid ei täida.

## Antimustrid ja lõksud

- **Oma krüpto või autentimise veeretamine.** Toodab peaaegu alati peeneid ärakasutatavaid vigu.
- **Ainult kliendipoolne valideerimine.** Triviaalselt möödapääsetav; server peab kõik uuesti valideerima.
- **Musta nimekirja puhastamine.** „Halbade“ märkide eemaldamise katse hea lubatud nimekirja asemel; ründajad leiavad lüngad.
- **Saladused lähtekoodis või keskkonnafailides.** Kõige levinum mandaatide lekete põhjus.
- **Objektijuurdepääsu autoriseerimise eiramine.** Eeldus, et autenditud kasutaja tohib ligi pääseda mis tahes objektile, mille ID-d ta ära arvata suudab.
- **Sõltuvused, mida seatakse ja unustatakse.** Kolmanda osapoole komponentide mitte kunagi uuendamine, kuni rikkumine sunnib.
- **Top 10 käsitlemine lõpujoonena.** See on põrand, mitte põhjalik standard; kasutage sügavuse jaoks ASVS-i.
- **Tundlike andmete logimine.** Paroolid, tokenid ja PII (isikut tuvastatav teave) logides muutuvad rikkumiseks, mis ootab juhtumist.

## Küpsusmudel

**Tase 1: algatamine.** Rakenduse turve sõltub üksikute arendajate teadmistest ja reageerib ainult pärast intsidente. Standardseid kontrolle pole. Saladused asuvad lähtekoodis. Sõltuvusi uuendatakse harva. Autentimine on eritellimusega ja ad hoc ning süstimise või katkise juurdepääsukontrolli vead leitakse juhuse, mitte protsessi kaudu.

**Tase 2: arendamine.** Ilmuvad põhipraktikad, kuid need varieeruvad meeskonniti. OWASP Top 10 teadlikkus levib, mõned raamistikutaseme kaitsed on paigas ja saladuste haldur eksisteerib, kuid seda kasutatakse ebaühtlaselt. Sõltuvuste skannimine töötab aeg-ajalt. Uued süsteemid võtavad kasutusele standardse identiteedipakkuja, samas kui vanemad teenused hoiavad oma omaloodud sisselogimisvooge puutumatuna.

**Tase 3: standardimine.** Kontrollid on dokumenteeritud ja jõustatud kogu organisatsioonis. ASVS-põhised nõuded on seatud riskitaseme kaupa, parameetriseeritud päringud ja väljundi kodeerimine on norm ning keskne identiteedipakkuja MFA-ga on nõutav. Saladusi hallatakse ja skannitakse automaatselt, SBOM-e toodetakse ja sõltuvuste skannimine töötab igas torustikus.

**Tase 4: juhtimine.** Praktikat mõõdetakse ja juhitakse lähtetasemete suhtes. Skannimise ja testimise katvust, parandamise keskmist aega raskusastme järgi, sillutatud tee vaikeväärtusi pärivate teenuste osa, mandaatide ja saladuste pööramise vanust ning ASVS vastavust jälgitakse kõiki armatuurlaudadel. Erandid logitakse aegumiskuupäevadega, kõrvalekalle lähtetasemest käivitab tegevuse ja väljalasked on väravdatud määratletud turbelävedega, mitte otsustuskutsetega.

**Tase 5: orkestreerimine.** Turvet parandatakse pidevalt ja see on lõimitud kogu organisatsioonis. Turvalised vaikeväärtused on sillutatud tee raamistikesse ehitatud, nii et turvaline tee on automaatne, lühiealisi mandaate kasutatakse kõikjal ja täielik tarneahela kindlustunne allkirjastamise ja päritoluga (SLSA) on standardne. Verifitseerimine on pidev, reageerimine uutele haavatavustele on kiire ja mõõdetud ning iga intsident toidab tagasi jagatud malle, nii et üks parandus kõvendab kogu parki.

## Arutelumõtted

1. Kus peaks autoriseerimisloogika elama, et olla nii järjepidev kui ka hooldatav üle paljude teenuste?
2. Kui agressiivselt peaksite sõltuvusi uuendama, arvestades kompromissi kokkupuute ja voolavuse vahel?
3. Milline ASVS tase sobib teie portfelli iga rakendusklassi jaoks?
4. Kuidas kaotada pikaealised saladused ilma habrast väljastustaristut loomata?
5. Mis oleks vaja, et teie organisatsioon toodaks ja tarbiks SBOM-e ja päritolu iga artefakti jaoks?
6. Kuidas hoida turvalisi vaikeväärtusi tarnesurve all väljalülitamisest?

## Põhijäreldused

- OWASP Top 10 on hädavajalik teadmine; ASVS annab testitava standardi.
- Kihistage sisendi valideerimist, parameetriseerimist ja väljundi kodeerimist süstimise ja XSS-i alistamiseks.
- Kasutage kontrollitud protokolle (OAuth 2.0, OIDC) ja jõustage MFA; ärge iial ehitage autentimist nullist.
- Jõustage autoriseerimine serveris iga päringu ja iga objekti jaoks.
- Hoidke saladused lähtekoodist väljas, hallake neid keskselt ja pöörake lühiealistele mandaatidele.
- Tarneahel on peamine ründepind; kasutage SBOM-e, SCA-d, allkirjastamist ja päritolu (SLSA).
- Automatiseeritud taaskasutatavad kontrollid kaitsevad kogu parki marginaalse kuluga teenuse kohta.

## Viited ja lisalugemine

- OWASP, *Top 10 Web Application Security Risks*
- OWASP, *Application Security Verification Standard (ASVS)*
- OWASP, *Cheat Sheet Series* (Input Validation, Authentication, Authorisation, Secrets Management)
- Dafydd Stuttard ja Marcus Pinto, *The Web Application Hacker's Handbook*
- Aaron Parecki, *OAuth 2.0 Simplified*
- National Institute of Standards and Technology, *SP 800-63: Digital Identity Guidelines*
- Cloud Native Computing Foundation ja OpenSSF, *SLSA framework* ja *Supply-chain Security guidance*
