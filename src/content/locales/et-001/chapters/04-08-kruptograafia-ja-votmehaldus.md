# 4.8 Krüptograafia ja võtmehaldus

## Ülevaade ja motivatsioon

Peaaegu iga süsteem, mille te ehitate, sõltub juba [krüptograafiast](https://en.wikipedia.org/wiki/Cryptography), teabe kaitsmise praktikast matemaatiliste võtetega nii, et ainult ettenähtud pooled saavad seda lugeda või usaldada. Teie veebiliiklus sõidab krüpteeritud kanalitel, teie paroolid on räsitud, teie tarkvaravärskendused on allkirjastatud ja teie kliendiandmed seisavad kettal krüpteeritult. Hea uudis enamiku inseneride jaoks on, et teilt ei oodata midagi sellest leiutamist. Raske osa ei ole matemaatika. See on kontrollitud ehituskivide õige kasutamine ja, eelkõige, võtmete haldamine, millest need ehituskivid sõltuvad.

See peatükk on kirjutatud inseneridele, kes ei ole krüptograafid, mis on peaaegu kõik meist. Teil on vaja piisavalt arusaamist, et teha mõistlikke valikuid, teada, mida iga tööriist garanteerib, ja vältida vigu, mis muudavad tugevad algoritmid vale mugavuseks. Peatükk 4.3 (taristu- ja pilveturve) mainib krüpteerimist ja võtmehaldust möödaminnes; siin läheme sügavamale selle juurde, mida krüpteerida, kuidas ja kuidas käitada võtme elutsüklit, mis selle päriseks teeb.

Suurettevõtetes hajub krüptograafia tuhandete teenuste, sertifikaatide ja võtmete vahel ning üks aegunud sertifikaat või kaotatud võti võib kriitilise süsteemi maha võtta või andmehoidla lekitada. Riigis on krüptograafia sageli kohustuslik, valideeritud ja auditeeritud, andmeklassifikatsiooni reeglitega, mis dikteerivad täpselt, millised võtmed milliseid saladusi kaitsevad ja kes neid hoida tohib. Mõlemas keskkonnas on korduv rike sama: head algoritmid, mille tühistab lohakas võtmehaldus.

## Põhiprintsiibid

- **Ärge kirjutage oma krüptot.** Kasutage kontrollitud, laialdaselt ülevaadatud teeke ja standardalgoritme. Uudsed skeemid ebaõnnestuvad viisidel, mida tabavad ainult eksperdid.
- **Algoritmid on lihtne osa; võtmed on raske osa.** Võtme elutsükkel on koht, kus elavad enamik päris maailma rikkeid.
- **Teadke, mida iga primitiiv garanteerib.** Konfidentsiaalsus, terviklus ja autentsus on erinevad omadused, mis vajavad erinevaid tööriistu.
- **Krüpteerige vaikimisi edastuses ja puhkeolekus.** Tehke kaitse standardiks, mitte valikuliseks.
- **Eraldage võtmehoiu õigus andmetele juurdepääsust.** See, kes võtit haldab, ei tohiks automaatselt saada lugeda andmeid, mida see kaitseb.
- **Planeerige muutust.** Algoritmid nõrgenevad, võtmed lekivad ja standardid arenevad. Ehitage pööramiseks ja migreerimiseks algusest peale.
- **Eelistage valideeritud teostusi seal, kus see loeb.** Reguleeritud ja riigitöö jaoks valige moodulid tunnustatud valideerimisega.

## Soovitused

### Ärge kirjutage oma krüptot

See on kuldreegel ja väärib esimesena ütlemist. Ärge kunagi kavandage oma krüpteerimisalgoritmi, leiutage oma protokolli ega teostage käsitsi primitiivi artikli põhjal. Töötav krüptograafia näib lihtne ja peidab peeneid rikkerežiime (ajastuse kõrvalkanalid, täitmisoraaklid, nõrk juhuslikkus), mis elavad üle ainult aastatepikkuse eksperdiülevaatuse. Kasutage väljakujunenud teeke nagu teie platvormi standardne krüptomoodul või hea mainega teek ja kasutage neid kõrgeimal saadaoleval abstraktsioonitasemel. Haarake autenditud krüpteerimisrežiimide ja „lihtsate“ liideste järele, mis teevad turvalise valiku vaikeväärtuseks, mitte pange madala taseme tükke ise kokku.

### Sobitage primitiiv vajaliku garantiiga

Erinevad tööriistad annavad erinevaid garantiisid ja nende segamini ajamine on levinud ja ohtlik viga. Õppige kolm peamist perekonda.

- **[Sümmeetrilise võtmega](https://en.wikipedia.org/wiki/Symmetric-key_algorithm)** krüptograafia kasutab ühte jagatud salavõtit nii krüpteerimiseks kui ka dekrüpteerimiseks. See on kiire ja kaitseb **konfidentsiaalsust**, kuid mõlemad pooled peavad võtit juba jagama. AES on standardne tööhobune.
- **[Avaliku võtmega](https://en.wikipedia.org/wiki/Public-key_cryptography)** krüptograafia kasutab matemaatiliselt seotud võtmepaari: avalikku võtit, mida igaüks võib hoida, ja privaatvõtit, mida hoiate salajas. See lahendab võtmete jagamise ja võimaldab **digitaalallkirju**, mis tõestavad **autentsust** (kes selle saatis) ja **tervikluse** (et seda ei muudetud).
- **[Krüptograafiline räsifunktsioon](https://en.wikipedia.org/wiki/Cryptographic_hash_function)** toodab andmetest fikseeritud suurusega sõrmejälje ja pakub **tervikluse** kontrolli. Räsimine on ühesuunaline ja ei ole krüpteerimine. Paroolide salvestamiseks kasutage aeglast soolatud paroolide räsifunktsiooni, mitte kunagi lihtsat kiiret räsi (vt peatükk 4.2 rakenduse turbe kohta).

Praktiline õppetund: krüpteerimine peidab andmed, kuid ei tõesta, kes need saatis, ning räsi tuvastab muutmise, kuid ei peida midagi. Enamik päris süsteeme ühendab need, mistõttu peaksite toetuma teekidele, mis need õigesti kokku seovad.

### Krüpteerige edastuses praeguse TLS-iga

Kaitske iga võrgulüli [Transport Layer Security](https://en.wikipedia.org/wiki/Transport_Layer_Security) (TLS) abil, protokolliga, mis turvab andmeid, kui need liiguvad süsteemide vahel. Nõudke kaasaegseid TLS-i versioone, keelake aegunud, valige tugevad šifrikomplektid ja valideerige sertifikaate korralikult, mitte keelake kontrolle, et „asi tööle saada“. Krüpteerige ka sisemine teenusest teenusesse liiklus, mitte ainult avalik serv, sest nullusalduse hoiak eeldab, et sisevõrk on vaenulik. Automatiseerige sertifikaatide väljastamine ja uuendamine, et TLS oleks vaevatu vaikeväärtus kõikjal.

### Krüpteerige puhkeolekus ümbrikkrüpteerimisega

Krüpteerige salvestatud andmed vaikimisi: andmebaasid, objektihoidla, varukoopiad ja logid. Standardne muster on **ümbrikkrüpteerimine**, kus **andmekrüpteerimisvõti (DEK)** krüpteerib tegelikud andmed ja võtmehaldusteenuses hoitud **võtmekrüpteerimisvõti (KEK)** krüpteerib DEK-i. See laseb teil pöörata peavõtit ilma terabaite andmeid uuesti krüpteerimata ja hoiab võimsa juurvõtme karastatud piiri sees. Hoidke andmete kõrval ainult mähitud DEK-i ning tooge ja pakkige see lahti kasutamise ajal.

### Käitage võtme elutsüklit teadlikult

Võtme elutsükkel on krüptograafia tõeliselt raske osa ja koht, kus pärinevad enamik rikkumisi ja katkestusi. Hallake iga etappi tahtlikult:

- **Genereerimine:** looge võtmed tugevast juhuslikust allikast, sobival tugevusel.
- **Jagamine:** viige võtmed süsteemidesse, mis neid vajavad, ilma neid koodis, konfiguratsioonifailides või vestluses paljastamata.
- **Pööramine:** asendage võtmeid ajakava järgi ja suutke kahtlustatava kompromiteerimise korral kiiresti pöörata.
- **Tühistamine:** muutke kompromiteeritud võti või sertifikaat kiiresti kehtetuks ja tagage, et süsteemid tühistamist austavad.
- **Hävitamine:** pensionile saatke vana võtmematerjal turvaliselt, et seda ei saaks taastada.

Kasutage **võtmehaldusteenust (KMS)**, et see tsentraliseerida, ning kasutage kõige kõrgema kindlustundega võtmete jaoks [riistvaralist turvamoodulit](https://en.wikipedia.org/wiki/Hardware_security_module) (HSM), rikkumiskindlat seadet, mis genereerib ja valvab võtmeid, nii et need ei lahku kunagi lihttekstina. Eraldage, kes võib võtmeid hallata, sellest, kes võib kaitstud andmeid lugeda, et võtmehoid jõustaks ülesannete lahusust. See seostub otse andmeklassifikatsiooni ja hoiu reeglitega peatükis 4.5 (privaatsus ja andmekaitse).

### Eristage saladuste haldust võtmehaldusest

Need kattuvad, kuid ei ole samad. **Võtmehaldus** reguleerib krüptograafilisi võtmeid ja nende elutsüklit, tavaliselt KMS-is või HSM-is, mis teeb krüptotoimingud teie eest, nii et toorvõti ei lahku kunagi. **Saladuste haldus** reguleerib rakenduse mandaate (andmebaasiparoolid, API tokenid, sertifikaadid), mida teenused peavad lihttekstina hankima ja kasutama, tavaliselt saladuste võlvist lühiealise auditeeritud juurdepääsuga. Kasutage võtmete jaoks KMS-i, mandaatide jaoks saladuste haldurit ja ärge kunagi kleepige kumbagi lähtekoodi ega versioonihaldusse sisestatud keskkonnafailidesse.

### Automatiseerige PKI ja sertifikaatide elutsüklid

**Avaliku võtme taristu (PKI)** on sertifitseerimisasutuste, sertifikaatide ja usaldusahelate süsteem, mis seob avalikud võtmed identiteetidega. Mastaabis on domineeriv PKI risk ootamatu sertifikaadi aegumine, mis võtab teenuse maha. Hoidke kõigi sertifikaatide inventuuri, jälgige aegumisi ja automatiseerige väljastamine ning uuendamine, et ükski inimene ei peaks meeles pidama. Lühiealised automaatselt uuendatavad sertifikaadid on turvalisemad kui pikaealised käsitsi hooldatud, sest automatiseerimine eemaldab inimliku üksiku rikkepunkti. Standardsed protokollid siin toetavad koostalitlusvõimet üle tarnijate (peatükk 3.8 koostalitlusvõime ja avatud standardite kohta).

### Ehitage krüptograafiliseks agiilsuseks ja kvantjärgseks migreerimiseks

Algoritmid nõrgenevad aja jooksul ja standardid liiguvad. **Krüptograafiline agiilsus** tähendab süsteemide kavandamist nii, et saate algoritme ja võtmesuurusi vahetada valuliku ümberkirjutuseta: abstraheerige krüpto väikese liidese taha, versioonige oma krüpteeritud andmeid, et teaksite, milline algoritm need tootis, ja hoidke krüptoinventuuri sellest, mida kus kasutate. See loeb nüüd tänu [kvantjärgsele krüptograafiale](https://en.wikipedia.org/wiki/Post-quantum_cryptography), uuele algoritmiperele, mis on kavandatud vastu seisma tulevastele kvantarvutitele. Vastased saavad krüpteeritud andmeid täna koguda, et hiljem dekrüpteerida, seega vajavad pikaealised saladused migreerimisplaani. Te ei pea paanitsema, kuid peaksite teadma oma inventuuri ja olema valmis võtma kasutusele standardiseeritud kvantjärgsed algoritmid, kui platvormid neid tarnivad.

### Eelistage valideeritud teostusi, kus see on nõutud

Reguleeritud ja riigisüsteemide jaoks ei piisa tugeva algoritmi kasutamisest; teostus peab olema valideeritud. **FIPS 140** (Federal Information Processing Standard 140) on USA standard krüptomoodulite valideerimiseks ja paljud lepingud nõuavad FIPS-valideeritud krüptot. Riigitöö võib järgida ka riiklikku juhendit nagu NSA Commercial National Security Algorithm (CNSA) komplekt salastatud süsteemide jaoks. Kontrollige enne ehitamist, milline režiim kehtib, sest valideeritud moodulite järelpaigaldamine hilja on kallis. See seostub vastavuse tõendite ja valitsemisega (peatükk 4.6).

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| Pakkuja hallatud KMS | Lihtne, integreeritud, madal käitluskoormus | Pakkuja hoiab võtit; vähem otsest kontrolli |
| Kliendi hallatud võtmed / HSM | Täielik hoid, täidab ranged mandaadid | Käitluse üldkulu, võtmete kaotamise risk |
| Automatiseeritud lühiealised sertifikaadid | Pole ootamatuid aegumisi, kiire tühistamine | Nõuab automatiseerimise ettetööd |
| Pikaealised sertifikaadid | Lihtne, vähem liikuvaid osi | Inimeste hallatud aegumised põhjustavad katkestusi |
| Ümbrikkrüpteerimine | Odav võtmete pööramine, kaitseb peavõtit | Rohkem liikuvaid osi mõistmiseks |
| Krüptograafiline agiilsus ette | Odavad tulevased migratsioonid | Lisaabstraktsioon ja kavandivaev nüüd |
| Varajane kvantjärgne kasutuselevõtt | Valvab pikaealisi saladusi | Ebaküpsed tööriistad, suuremad võtmed, mõni risk |

Keskne pinge on kontroll versus käitluskoormus. Oma võtmete hoidmine HSM-is annab maksimaalse hoiu ja täidab kõige rangemad mandaadid, kuid nõuab ekspertiisi ja loob uue katastroofilise riski: kaotate võtme ja kaotate andmed, taastamatult. Pakkuja hallatud teenused eemaldavad selle koormuse, kuid panevad hoiu pakkuja kätte. Lahendage see kihistamisega: kasutage hallatud teenuseid mõistlike vaikeväärtustega enamiku süsteemide jaoks ning varuge kliendi hallatud võtmed ja HSM-id kõrgeima klassifikatsiooniga andmetele, kus lisakontroll on kulu ja riski väärt.

## Küsimused meeskonnaga arutamiseks

1. **Kas teil on täielik inventuur oma võtmetest, sertifikaatidest ja algoritmidest, millele toetute?** Te ei saa pöörata, migreerida ega auditeerida seda, mida te ei näe, ja enamik organisatsioone avastab, et neil on teenuste vahel hajutatud palju rohkem krüptograafilist materjali, kui keegi jälgib. Inventuur on eeltingimus igale hilisemale otsusele: sertifikaatide aegumise jälgimine, võtmete pööramine, FIPS-i ulatus ja kvantjärgne planeerimine sõltuvad sellest kõik. Tooge nimekiri oma praegustest sertifikaatidest ja nende aegumiskuupäevadest ning küsige, kes iga omab ja mis läheb katki, kui see aegub. Suure vara jaoks on aus vastus tavaliselt, et ühtegi üksikut tõeallikat pole, ja selle ehitamine on suurima mõjuga esimene samm. Kui te ei suuda oma krüptot täna loendada, on agiilsus ja pööramine püüdlused, mitte võimekused.

2. **Kas saate kompromiteeritud võtit kiiresti pöörata või tühistada ja kas olete seda kunagi harjutanud?** Pööramine ja tühistamine on võtme elutsükli osad, mis loevad ainult surve all, ja meeskonnad avastavad intsidendi ajal rutiinselt, et võti on kõvasti kodeeritud tosinas kohas või et tühistamine tegelikult ei levi. Otsustage oma siht aeg võtme pööramiseks ja sertifikaadi tühistamiseks, seejärel harjutage seda enne, kui seda vajate. Tooge lugu oma viimasest mandaadi paljastumisest ja käige läbi, mida pööramine praktikas nõudis. Ettevõtte ja riigi süsteemide jaoks võib harjutamata pööramine tähendada valikut pikaajalise paljastumise ja enda põhjustatud katkestuse vahel. Kui pööramist pole kunagi testitud, eeldage, et see ei tööta.

3. **Kus asub võtmehoid ja kas see jõustab ülesannete lahusust?** See, kes saab võtit hallata, ja see, kes saab kaitstud andmeid lugeda, ei tohiks olla sama isik, sest nende võimete ühendamine tühistab vaikselt puhkeoleku krüpteerimise eesmärgi. See valik määrab ka, kas kasutate pakkuja hallatud võtmeid, kliendi hallatud võtmeid või HSM-e, igaühel erinev kontroll ja erinev käitlusrisk. Tooge oma praegused võtmepoliitikad ja kontrollige, kas mõni üksik identiteet saab nii võtit administreerida kui ka selle taga olevale lihttekstile juurde pääseda, mis on levinud vaikne lünk. Reguleeritud ja salastatud andmete puhul võivad hoiureeglid olla dikteeritud andmeklassifikatsiooni (peatükk 4.5) ja mandaadiga. Kui hoid ja juurdepääs ei ole eraldatud, kaitseb teie krüpteerimine teid vähem, kui armatuurlaud viitab.

4. **Kuidas taastuksite, kui teie ümbrikkrüpteerimist kaitsev peavõti kaoks või hävitataks?** Kliendi hallatud võtmed ja HSM-id annavad teile hoiu, kuid need annavad teile uue katastroofilise rikkerežiimi: kaotage võtmekrüpteerimisvõti ja iga andmekrüpteerimisvõti, mida see mähib, muutub püsivalt loetamatuks, koos andmetega nende taga. Kaaluge seda vastupidise riski vastu, milleks on ülelai varukoopia, mis vaikselt taasloob hoiuprobleemi, mida püüdsite lahendada. Tooge oma praegused võtmevarukoopia ja deposiidi kokkulepped, iga peavõtme kahjustusulatus ja tõendid, et taastamine on tegelikult tehtud, mitte ainult dokumenteeritud. Ettevõtte ja riigi varade puhul siduge see oma andmeklassifikatsiooni reeglitega: kõige tundlikumad võtmed sageli keelavad juhuslikud koopiad, seega peab taastamine olema kavandatud tahtlikult, testitud ajakava järgi ja ühtlustatud mis tahes regulatiivse nõudega tõestada, et pensionile saadetud võtmematerjal hävitati.

5. **Kui valmis on teie süsteemid kvantjärgseks migreerimiseks ja milliseid pikaealisi saladusi migreeriksite esimesena?** Vastased saavad krüpteeritud liiklust ja arhiive täna koguda ja need dekrüpteerida, kui kvantarvutid küpsevad, seega on iga saladus, mis peab aastaid konfidentsiaalseks jääma, juba paljastatud tulevikule, mida te ei näe. Konkureeriv surve on, et kvantjärgsed tööriistad on veel noored, võtmed on suuremad ja liiga vara liikumine riskib panustamisega algoritmile, mis nihkub enne, kui see settib. Tooge oma krüptoinventuur, saladuste nimekiri järjestatuna selle järgi, kui kaua need peavad konfidentsiaalseks jääma, ja aus hinnang, kas teie arhitektuur saab algoritme vahetada ümberkirjutuseta. Riigi- ja reguleeritud töös teevad mitmekümneaastase konfidentsiaalsusmandaadiga kirjed selle konkreetseks, mitte teoreetiliseks, ja hanked võivad peagi nõuda dokumenteeritud migreerimisplaani ja tuge standardiseeritud kvantjärgsetele algoritmidele.

6. **Kui regulatsioon nõuab valideeritud krüptograafiat, kas te teate täpselt, millised moodulid on ulatuses ja kas need kvalifitseeruvad?** Tugeva algoritmi kasutamine ei ole sama mis valideeritud teostuse kasutamine ning meeskonnad avastavad rutiinselt hilja, et teek, keele käitusaeg või pilveteenus ei ole kaetud FIPS 140 piiriga, mida leping nõuab. Pinge on, et valideeritud moodulid võivad jääda praegustest teekidest maha funktsioonide ja kiiruse poolest, seega piirab nende valimine teie pinu viisil, mis inseneeria jaoks loeb. Tooge nimekiri krüptomoodulitest, mida iga reguleeritud süsteem tegelikult kutsub, neid katvad valideerimissertifikaadid ja konkreetne mandaat (FIPS 140, CNSA või sektorireegel), mis kehtib. Ettevõtte ja riigi programmide jaoks otsustage see enne ehitamist, sest valideeritud moodulite järelpaigaldamine ja süsteemi uuesti volitamine tagantjärele on kallis, aeglane ja sunnib sageli ümber kavandama just need komponendid, mida arvasite valmis olevat.

## Sektori vaade

**Idufirma.** Toetuge täielikult oma platvormi kontrollitud vaikeväärtustele ja kulutage null inseneeriaaega eritellimuskrüptole. Lülitage sisse hallatud krüpteerimine puhkeolekus, lõpetage TLS automaatselt uuendatavate sertifikaatidega, räsige paroole standardse aeglase funktsiooniga ja hoidke saladusi platvormi saladuste halduris, mitte hoidlas. Teie üks kavandiotsus on õhuke liides käputäie väljade ümber, mida rakenduses krüpteerite, et tulevane liikumine pakkuja hallatud võtmetest ei oleks ümberkirjutus.

**Väikeettevõte.** Teil pole krüptograafi ja vähe isu HSM-i käitamiseks, seega ostke hoid, mitte ehitage seda: kasutage pakkuja hallatud KMS-i ja saladuste haldurit, mis tulevad teie pilve või SaaS-tööriistadega. Raamistage töö hügieenina, see tähendab, et võtmeid pole koodis, krüpteerimine on kõikjal vaikimisi sees ja sertifikaatide aegumisi jälgitakse, et miski ei aeguks ootamatult. Varuge kliendi hallatud võtmed haruldastele andmetele, mille jaoks leping või reguleerija neid tõesti nõuab.

**Suurettevõte.** Probleem on mastaap ja järjepidevus tuhandete teenuste, sertifikaatide ja võtmete vahel. Käitage tsentraliseeritud KMS-i ümbrikkrüpteerimisega, automatiseerige täielik sertifikaadi elutsükkel, et ükski aegumine poleks käsitsi hooldatud, ja hoidke üht krüptoinventuuri, mis toidab pööramist, FIPS-i ulatust ja kvantjärgset planeerimist. Eraldage võtmehoid andmetele juurdepääsust kui organisatsiooniülene kontroll ning tehke krüpteerimine platvormivõimekuseks, mille iga meeskond pärib, mitte ülesandeks, mille iga meeskond taasleiutab.

**Riigisektor.** Hange, valideerimine ja audit kujundavad iga valiku. Kasutage FIPS 140-valideeritud mooduleid ja järgige riiklikku juhendit nagu CNSA salastatud süsteemide jaoks, siduge võtmehoid andmeklassifikatsiooniga, et kõige tundlikumad võtmed asuvad volitatud töötajate juures range ülesannete lahususe all, ja genereerige pidevaid tõendeid valideeritud krüptost jätkuva volituse jaoks. Dokumenteerige kvantjärgne migreerimisplaan kirjetele, mis peavad aastakümneid konfidentsiaalseks jääma, ja nõudke tarnijatelt avaldamist, millised moodulid on valideeritud, enne kui pühendute.

## Näited

**Idufirma.** Väike meeskond, kes ehitab terviseseire rakendust, toetub täielikult kontrollitud vaikeväärtustele. Nad lõpetavad TLS-i automaatselt uuendatavate sertifikaatidega, lubavad krüpteerimise puhkeolekus oma hallatud andmebaasil ja objektihoidlal pakkuja KMS-iga ning räsivad paroole aeglase soolatud funktsiooniga standardteegist. Selle asemel, et ise krüptot kirjutada, kasutavad nad kõrgetasemelist autenditud krüpteerimise kutset ühe välja jaoks, mida nad peavad rakenduses krüpteerima. Saladused elavad platvormi saladuste halduris, mitte kunagi hoidlas. See maksab mõne pärastlõuna ja eemaldab terve kategooria katastroofilisi vigu.

**Suurettevõte.** Ülemaailmne pank käitab tsentraliseeritud KMS-i ja HSM-ide parki, krüptoinventuuriga, mis jälgib iga võtit ja sertifikaati tuhandete teenuste vahel. Ümbrikkrüpteerimine kaitseb kliendiandmeid, andmevõtmed mähitud peavõtmetega, mis pöörduvad ajakava järgi, samal ajal kui andmed jäävad paigale. Sertifikaatide väljastamine ja uuendamine on täielikult automatiseeritud pärast seda, kui avalikkusele suunatud katkestus õpetas neile ühe aegunud sertifikaadi hinda. Võtmeadministraatorid on eraldi meeskond rakendusinseneridest, nii et hoid jõustab ülesannete lahusust, ja krüptograafilise agiilsuse kiht lubab neil alustada kvantjärgsete algoritmide pilootimist pikaealiste arhiivide jaoks.

**Riigisektor.** Salastatud kirjeid käsitlev riiklik amet kasutab ainult FIPS 140-valideeritud krüptomooduleid ja järgib NSA CNSA juhendit oma kõrgeima klassifikatsiooniga süsteemide jaoks. Võtmed genereeritakse ja hoitakse HSM-ides, mis ei vabasta kunagi võtmematerjali lihttekstina, ning hoid on seotud andmeklassifikatsiooniga, nii et kõige tundlikumad võtmed asuvad volitatud töötajate juures range ülesannete lahususe all. Sertifikaadid töötavad hallataval sisemisel PKI-l automatiseeritud elutsüklitega ning pidevad tõendid valideeritud krüptost toidavad ameti jätkuvat volitust. Dokumenteeritud kvantjärgne migreerimisplaan kaitseb kirjeid, mis peavad aastakümneid konfidentsiaalseks jääma.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Krüptograafia on veel üks valdkond, kus tagasihoidlik investeering väldib katastroofilisi, pealkirjaklassi kahjusid. Omamise kogukulu hõlmab KMS-i või HSM-i, saladuste ja sertifikaatide halduse tööriistu ning inseneeriaaega elutsüklite kavandamiseks ja inventuuri ajakohasena hoidmiseks. Need kulud on päris, kuid piiratud. Nende vahelejätmise kulu on krüpteerimata andmete rikkumine, mitmetunnine katkestus aegunud sertifikaadi tõttu või taastamatu andmekaotus valesti käsitletud võtme tõttu, igaüks regulatiivsete trahvide, teavitamiskulude ja püsiva mainekahjuga.

Tugevaim ROI tuleb automatiseerimisest ja taaskasutusest. Automatiseeritud sertifikaatide elutsüklid kõrvaldavad kõige levinuma enda põhjustatud katkestuse. Tsentraliseeritud võtmehaldus mõistlike vaikeväärtustega tähendab, et iga uus teenus pärib krüpteerimise edastuses ja puhkeolekus ilma meeskonnapõhise vaevata, muutes krüptograafia korduvast maksust platvormivõimekuseks. Reguleeritud ja riigitöö jaoks vähendavad valideeritud moodulid ja automatiseeritud tõendid ka auditite ja volituste kulu. Juhtumi esitamisel juhtkonnale raamistage see lihtsalt: algoritmid on tasuta ja tõestatud, risk elab võtmehalduses ja sertifikaatide käitluses ning väike automatiseeritud investeering sinna väldib kalleid rikkeid.

## Antimustrid ja lõksud

- **Oma krüpto kirjutamine.** Eritellimusalgoritmid või käsitsi ehitatud protokollid, mis ebaõnnestuvad peenelt, ainult eksperdile nähtavalt.
- **Kõvasti kodeeritud võtmed ja saladused.** Mandaadid, mis on kleebitud lähtekoodi, konfiguratsioonifailidesse või vestlusesse, kus need lekivad ja neid ei saa pöörata.
- **Krüpteerimine ilma võtmedistsipliinita.** Krüpteerimise sisselülitamine, kuid võtmele juurdepääsu jätmine lahtiseks või pööramata jätmine.
- **Räsimise segamini ajamine krüpteerimisega.** Räsi käsitlemine pööratavana või paroolide salvestamine kiire räsiga aeglase soolatud asemel.
- **Sertifikaadiroulett.** Inventuuri pole, aegumise jälgimist pole ja perioodilised ootamatud katkestused, kui sert aegub.
- **Ühendatud võtmehoid ja andmetele juurdepääs.** Üks identiteet, mis saab nii võtit hallata kui ka seda kaitstavaid andmeid lugeda.
- **Pööramisplaani puudumine.** Võtmed, mida pole kunagi pööratud ja mida ei saa surve all kiiresti pöörata.
- **Krüpto ilma agiilsuseta.** Algoritmid, mis on nii sügavalt külge juhitud, et nende vahetamine nõuab ümberkirjutust, blokeerides igasuguse tulevase migratsiooni.
- **Valideerimismandaatide eiramine.** Tugevate algoritmide kasutamine valideerimata moodulites, kus FIPS-i või sarnast valideerimist nõutakse.

## Küpsusmudel

- **Tase 1, algatamine:** Krüpteerimine on ebajärjekindel ja sageli puudub, rakendatud reaktiivselt, kui keegi lünga märkab. Võtmed ja saladused on kõvasti kodeeritud või jagatud mitteametlikult vestluses ja konfiguratsioonifailides. Inventuuri ei ole, pööramist ei ole ja sertifikaadid aeguvad ootamatult ning meeskonnad kirjutavad aeg-ajalt oma krüptot.
- **Tase 2, arendamine:** TLS ja krüpteerimine puhkeolekus on peamistel süsteemidel sisse lülitatud ning KMS või saladuste haldur eksisteerib, kuid kasutuselevõtt on ebaühtlane ja varieerub meeskonniti. Mõnda sertifikaati jälgitakse, teisi mitte, pööramine on käsitsi ja harv ning täielik krüptoinventuur seda kokku ei seo.
- **Tase 3, standardimine:** Krüpteerimine edastuses ja puhkeolekus on dokumenteeritud vaikeväärtus, mis on kogu organisatsioonis jõustatud. Võtmed elavad KMS-is ajastatud pööramise ja ümbrikkrüpteerimisega, võtmehoid on eraldatud andmetele juurdepääsust, sertifikaatide elutsüklid on automatiseeritud, krüptoinventuuri hoitakse ja valideeritud mooduleid kasutatakse kõikjal, kus regulatsioon seda nõuab.
- **Tase 4, juhtimine:** Krüptovaru on mõõdetud ja kontrollitud lähtetasemete suhtes. Jälgite sertifikaadi aegumise etteteatamisaega, ajakava järgi pööratud võtmete protsenti, kompromiteeritud võtme keskmist tühistamisaega, koodis olevate saladuste tuvastusi perioodi kohta ja inventuuri katvust ning vaatate need mõõdikud üle sihtide suhtes. Pööramist ja tühistamist harjutatakse rütmiga salvestatud ajastustega ning kõrvalekalded käivitavad parandustegevuse, selle asemel et märkamatuks jääda.
- **Tase 5, orkestreerimine:** Krüptograafia on platvormivõimekus, mille iga teenus pärib vaikimisi, ning seda parandatakse pidevalt ja lõimitakse üle organisatsiooni. Pööramine ja tühistamine on kiired ja rutiinselt harjutatud, HSM-id kaitsevad kõrgeima kindlustundega võtmeid ning krüptograafiline agiilsus pluss aktiivne kvantjärgne migreerimisplaan hoiavad vara kohanduvana, kui algoritmid ja mandaadid nihkuvad. Vastavuse tõendeid toodetakse automaatselt ja need toidavad jätkuvat volitust.

## Arutelumõtted

1. Millised süsteemid teie varas õigustavad kliendi hallatud võtmeid või HSM-e, arvestades nende käitluskulu ja katastroofilise kaotuse riski?
2. Kuidas ehitaksite ja hooldaksite ühe tõeallika iga teie omatava võtme ja sertifikaadi jaoks?
3. Milline on teie realistlik aeg kompromiteeritud võtme pööramiseks täna ja mis seda aeglaseks teeb?
4. Kus teeb teie arhitektuur krüptograafilise algoritmi vahetamise raskeks ja kuidas parandaksite seda enne sunnitud migratsiooni?
5. Milline teie pikaealistest saladustest loeks, kui vastane need praegu koguks ja aastaid hiljem dekrüpteeriks?
6. Kas saladused ja võtmed satuvad kunagi koodi, konfiguratsiooni või logidesse ja kuidas te seda teaksite?

## Põhijäreldused

- **Ärge kirjutage oma krüptot.** Kasutage kontrollitud teeke ja standardalgoritme kõrgeimal turvalisel abstraktsioonil.
- **Algoritmid on lihtsad; võtmehaldus on raske.** Võtme elutsükkel (genereerimine, jagamine, pööramine, tühistamine, hävitamine) on koht, kus elavad päris rikked.
- **Teadke oma garantiisid:** sümmeetriline ja avaliku võtmega krüpteerimine kaitsevad konfidentsiaalsust, allkirjad tõestavad autentsust ja terviklust ning räsimine tuvastab muutmise, kuid ei ole krüpteerimine.
- **Krüpteerige edastuses praeguse TLS-iga ja puhkeolekus ümbrikkrüpteerimisega**, vaikeväärtusena igale süsteemile.
- **Eraldage võtmehoid andmetele juurdepääsust**, kasutage võtmete jaoks KMS-i ja mandaatide jaoks saladuste haldurit ning ärge kunagi kodeerige kumbagi kõvasti.
- **Automatiseerige sertifikaatide elutsüklid**, et tappa ootamatu aegumise katkestus, ja hoidke krüptoinventuuri.
- **Ehitage krüptograafiliseks agiilsuseks** ja alustage pikaealiste saladuste kvantjärgse migreerimise plaani.
- **Eelistage valideeritud teostusi** (FIPS 140 ja kohaldatav riiklik juhend), kus regulatsioon või klassifikatsioon seda nõuab.

## Viited ja lisalugemine

- National Institute of Standards and Technology, *FIPS 140-3: Security Requirements for Cryptographic Modules*.
- National Institute of Standards and Technology, *SP 800-57: Recommendation for Key Management*.
- National Institute of Standards and Technology, *SP 800-131A: Transitioning the Use of Cryptographic Algorithms and Key Lengths*.
- National Institute of Standards and Technology, post-quantum cryptography standards (FIPS 203, 204 ja 205).
- Niels Ferguson, Bruce Schneier ja Tadayoshi Kohno, *Cryptography Engineering*.
- Jean-Philippe Aumasson, *Serious Cryptography*.
- David Wong, *Real-World Cryptography*.
- Internet Engineering Task Force, *RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3*.
- Open Web Application Security Project, *Cryptographic Storage Cheat Sheet* ja *Transport Layer Protection Cheat Sheet*.
- National Security Agency, *Commercial National Security Algorithm (CNSA) Suite* guidance.
