# 4.7 Identiteedi- ja juurdepääsuhaldus

## Ülevaade ja motivatsioon

Iga päring, mis teie süsteeme tabab, kannab kaudset väidet: *mul on lubatud seda teha*. Identiteedi- ja juurdepääsuhaldus (IAM) on distsipliin otsustada, kas see väide vastab tõele. See vastab kahele eraldi küsimusele, mida inimesed pidevalt segi ajavad. [Autentimine](https://en.wikipedia.org/wiki/Authentication) tõestab, kes te olete. [Autoriseerimine](https://en.wikipedia.org/wiki/Authorization) otsustab, mida te tohite teha, kui olete selle tõestanud. Hoidke need kaks ideed oma peas lahus ja pool selle valdkonna segadusest kaob.

Suurte meeskondade jaoks on identiteedist märkamatult saanud kõige olulisem kontroll, mida te omate. Peatükk 4.3 toob välja, et identiteet on uus perimeeter, ja peatükk 4.1 ehitab selle peale nullusalduse: kui lõpetate võrgu usaldamise, on ainus asi, mida usaldada, kontrollitud identiteet ja selgesõnaline poliitika. See nihe tähendab, et nõrk parooli lähtestamise voog või unustatud teenusekonto ei ole enam väike viga. See on eesuks. Enamik päris rikkumisi ei ole nutikad mäluturvalisuse vigade ärakasutused; need on varastatud mandaadid, liiga laiad õigused ja kontod, mis oleks pidanud kuid tagasi välja lülitama.

Panused tõusevad ettevõtte ja riigi keskkondades. Ülemaailmne ettevõte juggleerib kümneid kattuvaid kataloogi, tuhandeid liitujaid ja lahkujaid kuus ning partnereid, kes vajavad piiritletud juurdepääsu teie süsteemide viilule. Riigiasutus kihistab otsa kiipkaardi mandaadid, kohustuslikud identiteedi kindlustunde tasemed ja audiitorid, kes küsivad kirjalikult, kes täpselt võis antud päeval antud kirjet puudutada. See peatükk on arvamuslik selle kohta, kuidas ehitada identiteedikiht, mis neile küsimustele hästi vastab, jahvatamata teie inimesi seisma.

## Põhiprintsiibid

- **Autentimine ja autoriseerimine on erinevad probleemid.** Identiteedi tõestamine ja loa andmine vajavad eraldi kavandeid ja eraldi ülevaatusi.
- **Üks identiteet, palju süsteeme.** Konsolideerige ühele tõeallikale identiteedipopulatsiooni kohta; kataloogide laialivalgumine on turbeviga.
- **Vähimad õigused vaikimisi.** Alustage nullist juurdepääsust ja lisage teadlikult, nii inimestele kui ka masinatele.
- **Iga mandaat on ajutine.** Eelistage lühiealisi automaatselt väljastatud mandaate pikaealistele saladustele.
- **Äravõtmine on sama oluline kui andmine.** Juurdepääs, mis elab kauem kui vajadus, on puhas risk.
- **Andmepüügikindel võidab meeldejäetava.** Liigutage autentimine pääsuvõtmete ja riistvaraga toetatud faktorite poole.
- **Masinad on ka identiteedid.** Töökoormused, torustikud ja teenused vajavad hallatud identiteeti, mitte jagatud staatilisi võtmeid.
- **Juurdepääs on elutsükkel, mitte sündmus.** Andke, vaadake üle ja tühistage ajakava järgi ning tõestage, et tegite seda.

## Soovitused

### Eraldage autentimine autoriseerimisest ja tsentraliseerige mõlemad

Autentige ühe identiteedipakkuja (IdP) kaudu, süsteemi, mis kontrollib identiteeti ja väljastab tokeneid, mida teised süsteemid usaldavad. Seejärel laske igal rakendusel teha oma autoriseerimisotsused identiteedist ja atribuutidest, mida see token kannab. See lahutus laseb teil tugevdada autentimist korra, kõigile, hoides samal ajal peene õiguste loogika kaitstavatele andmetele lähedal. Võtke kasutusele [ühtne sisselogimine](https://en.wikipedia.org/wiki/Single_sign-on) (SSO), kus üks autentimine annab juurdepääsu paljudele rakendustele, nii et teie inimestel on üks tugev sisselogimine nelikümmend nõrga asemel. Föderatsioon laiendab sama usaldust üle organisatsioonipiiride, lastes partneri identiteetidel teie süsteemidele ligi pääseda, ilma et te nende paroole haldaksite.

### Kasutage kaasaegseid protokolle selleks, milleks need tegelikult mõeldud on

Kolm standardit teevad enamiku tööst ja igaühel on oma ülesanne. **OpenID Connect (OIDC)** on identiteedikiht, mis on ehitatud [OAuth](https://en.wikipedia.org/wiki/OAuth) 2.0 peale; kasutage seda vastamiseks *kes see kasutaja on* veebi- ja mobiilisisselogimiseks. **OAuth 2.0** on autoriseerimisraamistik delegeeritud juurdepääsuks; kasutage seda, et lasta rakendusel kutsuda API-t kasutaja nimel, ilma et see iial tema parooli näeks (peatükk 2.3). **Security Assertion Markup Language (SAML)** on vanem XML-põhine föderatsioonistandard; see jääb tööhobuseks ettevõtte SSO jaoks väljakujunenud äri-rakendustesse. Levinud viga on haarata OAuth-i järele autentimise otse tegemiseks. OAuth annab juurdepääsu ressurssidele; OIDC asub selle peal identiteedi kindlakstegemiseks. Valige OIDC uue kasutajale suunatud sisselogimise jaoks, hoidke SAML-i seal, kus teie ettevõtte kataloog seda nõuab, ja ärge leiutage oma tokenivormingut.

### Tehke autentimine andmepüügikindlaks

Ainult paroolid on mastaabis kaitsmatud. Nõudke mitmefaktorilist autentimist (MFA), mis ühendab midagi, mida te teate, midagi, mis teil on, ja midagi, mis te olete, igale inimkontole ilma erandita. Seejärel liikuge nõrkadest faktoritest kaugemale: SMS-iga ühekordsed koodid on andmepüügitavad ja SIM-vahetatavad. Tugev sihtkoht on [pääsuvõtmed](https://en.wikipedia.org/wiki/Passkey) ja nende aluseks olev WebAuthn standard (brauseri API avaliku võtme autentimiseks), mis seovad sisselogimise riistvaras hoitud privaatvõtme ja päris saidi päritoluga, nii et võlts leht ei saa koguda midagi väärt varastamist. Pääsuvõtmed on ka paroolivabad, mille eest teie kasutajad teid tänavad. Käsitlege konto taastamist ja parooli lähtestamist autentimispinna osana, sest ründaja, kes ei suuda teie MFA-d võita, ründab selle asemel lihtsalt lähtestamisvoogu.

### Hallake liitujate-liikujate-lahkujate elutsüklit ja võtke juurdepääs kiiresti ära

Identiteet on elutsükkel. **Liitujal** on esimesel päeval vaja õiget juurdepääsu. **Liikuja**, kes vahetab rolli, vajab uut juurdepääsu ja, kriitiliselt, vana juurdepääsu eemaldamist, muidu kogub ta aeglaselt kogu hoone võtmed. **Lahkuja** peab kaotama kogu juurdepääsu viivitamatult, ideaalis minutitega oma viimasest päevast, üle iga süsteemi. Juhtige seda autoriteetsest allikast, tavaliselt personalisüsteemist, nii et seal oleku muutus varustab ja võtab allavoolu automaatselt ära. Automatiseerige see. Käsitsi lahkumise kontrollnimekirjad jätavad alati midagi vahele ja konto, mille nad vahele jätavad, on see, mis ilmub intsidendiaruandesse.

### Valige autoriseerimismudel ja väljendage seda poliitika-koodina

Andke õigusi [rollipõhise juurdepääsukontrolli](https://en.wikipedia.org/wiki/Role-based_access_control) (RBAC) abil, kus määrate õigused ametifunktsiooni rollidele ja inimesed rollidele, sest seda on lihtne läbi mõelda ja kerge auditeerida. Haarake [atribuudipõhise juurdepääsukontrolli](https://en.wikipedia.org/wiki/Attribute-based_access_control) (ABAC) järele, kus vajate kontekstiteadlikke otsuseid atribuutide nagu osakond, andmeklassifikatsioon, asukoht või kellaaeg põhjal. Enamik küpseid organisatsioone käitab hübriidi: RBAC jämedate õiguste jaoks, ABAC peente tingimuste jaoks. Mida iganes te valite, väljendage autoriseerimist **poliitika-koodina**: reeglid, mis on kirjutatud versioonihaldusega testitavas ülevaadatavas vormis, mitte konsooli klõpsatud. Poliitika-kood teeb juurdepääsuotsused auditeeritavaks, võrreldavaks ja järjepidevaks üle keskkondade ning laseb teil õiguse muudatust enne tarnimist testida.

### Jõustage vähimaid õigusi just-in-time juurdepääsu ja PAM-iga

Rakendage [vähimate õiguste põhimõtet](https://en.wikipedia.org/wiki/Principle_of_least_privilege): iga identiteet saab minimaalse vajaliku juurdepääsu ja mitte midagi enamat. Püsiv privileeg on vaenlane, sest püsivalt antud luba on luba, mis on kättesaadav igale ründajale, kes sellele kontole igal ajal maandub. Eelistage **just-in-time (JIT) juurdepääsu**, kus isik taotleb tõstetud õigusi piiratud aknaks, saab need pärast kinnitust ja kaotab need automaatselt, kui aken sulgub. Kõige ohtlikumate kontode jaoks võtke kasutusele **privilegeeritud juurdepääsuhaldus (PAM)**: süsteem, mis hoiab halduse mandaate võlvis, vahendab ja salvestab privilegeeritud seansse ning väljastab tõstmist nõudmisel. Eesmärk on null püsivat admin juurdepääsu, nii et isegi täielikult kompromiteeritud sülearvuti ei anna midagi vastupidavat.

### Andke masinatele ja töökoormustele päris identiteet

Inimesed on ainult pool teie identiteetidest. Teenused, torustikud, konteinerid ja funktsioonid kõik autentivad millelegi ja liiga sageli teevad nad seda konfiguratsioonifaili kleebitud pikaealise saladusega. Asendage staatilised võtmed hallatud **töökoormuse identiteediga**: lühiealised mandaadid, mis väljastatakse töökoormusele automaatselt selle põhjal, kus see töötab ja mis see on. Kasutage vastastikust TLS-i (mTLS), kus ühenduse mõlemad pooled esitavad sertifikaate, teenustevaheliseks autentimiseks. Hoidke allesjäänud saladusi pühendatud saladuste haldurites pööramisega, mitte kunagi lähtekoodis ega piltides (peatükk 4.2). Lühiealised automaatselt pööratud töökoormuse mandaadid kõrvaldavad pilvemandaatide lekete kõige levinuma põhjuse.

### Tehke identiteet juhtimistasandiks ja vaadake juurdepääs pidevalt üle

Nullusalduse arhitektuuris (peatükk 4.1) on identiteet koht, kus poliitika otsustatakse ja jõustatakse, seega investeerige sinna vastavalt. Seejärel sulgege ring **juurdepääsuülevaatustega**, mida nimetatakse ka ümbersertifitseerimiseks: ajakava järgi kinnitab iga süsteemi omanik, et iga inimene ja masin, kellel on juurdepääs, vajab seda ikka, ja tühistab selle, mida nad põhjendada ei suuda. Suunake iga autentimis- ja autoriseerimissündmus auditiradasse, mis vastab *kes pääses millele ligi, millal ja millise poliitika all* (peatükk 4.6). Juurdepääsuülevaatused on viis, kuidas võidelda privileegi roomamisega, õiguste aeglase kogunemisega, kus ükski üksik anne ei tundunud ebamõistlik, kuid koos teevad nad konto liiga võimsaks.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| Tsentraliseeritud IdP SSO-ga | Üks tugev sisselogimine, järjepidev poliitika, lihtne audit | Üksik rikkepunkt; katkestus lukustab kõik välja |
| RBAC | Lihtne, auditeeritav, tuttav | Rollide plahvatus; jäme kontekstitundlike vajaduste jaoks |
| ABAC | Peen, kontekstiteadlik, skaleerub atribuutidega | Raskem kavandada, testida ja läbi mõelda |
| Pääsuvõtmed / WebAuthn | Andmepüügikindel, paroolivaba, tugev | Taastamise ja seadme kaotuse voogud vajavad hoolikat kavandit |
| Just-in-time juurdepääs | Peaaegu null püsivat privileegi | Hõõrdumine; vajab kiireid usaldusväärseid kinnitusradasid |
| Föderatsioon partneritega | Välist paroolihaldust pole; piiritletud usaldus | Usaldus sõltub partneri enda hügieenist |
| Pikaealised teenusevõtmed | Triviaalselt lihtne seadistada | Lekkealtid; mandaadirikkumiste peamine põhjus |

Keskne pinge on turve versus hõõrdumine. Iga kontroll, mis kahandab ründepinda (MFA kõigel, JIT tõstmine, lühikesed mandaadi elueaga), lisab ka sammu kellegi päevale ning inimesed leiavad tee ümber kontrollide, mis liiga palju haiget teevad. Lahendage see, tehes turvalise tee lihtsaks teeks: SSO nii, et tugev autentimine on üks puudutus, pääsuvõtmed nii, et pole parooli, mida tippida, ja automatiseeritud varustamine nii, et õige juurdepääs lihtsalt ilmub. Kulutage oma hõõrdumiseelarve sinna, kus kahjustusulatus on suurim, privilegeeritud ja tootmisjuurdepääsule, ning hoidke igapäevane juurdepääs peaaegu hõõrdumatuna.

## Küsimused meeskonnaga arutamiseks

1. **Kui kiiresti saate tegelikult tühistada kogu juurdepääsu kellegi jaoks, kes täna lahkub, ja kuidas te teate, et see toimis?** Äravõtmise kiirus on otsene identiteedi küpsuse mõõt, sest lahkuja, kelle juurdepääs jääb, on jälgimata konto päris õigustega. Suures organisatsioonis kümnete lahtiühendatud süsteemidega on aus vastus sageli „me pole kindlad“ ja lünk on tavaliselt rakendused, mis iial keskse identiteedipakkujaga ei ühendatud. Tooge päris hiljutine lahkumine ja jälgige iga süsteem, mida nad võisid puudutada, kontrollides ajatemplitest, millal iga juurdepääs tegelikult lõppes. Otsustage siht, näiteks täielik tühistamine ühe tunni jooksul personalisüsteemi oleku muutusest, ja instrumenteerige see, et saaksite seda tõestada, mitte loota. Kui mõni süsteem toetub sellele, et keegi mäletab käsitsi sammu, on see konto, mida tulevane rikkumine kasutab.

2. **Kus on teil endiselt püsiv privilegeeritud juurdepääs ja pikaealised staatilised mandaadid ning mis oleks vaja nende kõrvaldamiseks?** Püsivad admin õigused ja püsivad teenusevõtmed on kaks vara, mida ründajad kõige rohkem tahavad, sest need on vastupidavad ja võimsad. Inventeerige iga inimene alati sees tootmis- või haldusjuurdepääsuga ja iga teenus, mis autendib staatilise võtmega, seejärel küsige ausalt, millised neist võiksid liikuda just-in-time tõstmisele või lühiealisele töökoormuse identiteedile. Konkureeriv kaalutlus on käitamishirm: meeskonnad hoiavad püsivat juurdepääsu, sest hädaolukorra hetked tunduvad sellega turvalisemad, seega peate tegema hädatõstmise kiireks ja töökindlaks enne püsivate õiguste äravõtmist. Tooge nimekiri arutelule ja järjestage kirjed kahjustusulatuse järgi, sihtides esmalt tootmis- ja haldusjuurdepääsu. Lõppseis, mille poole püüelda, on null püsivat admin juurdepääsu ja mitte ühtki staatilist võtit, mis elaks kauem kui üks juurutus.

3. **Kas teil on üks autoriteetne identiteet inimese ja töökoormuse kohta või mitu ning mida laialivalgumine teile maksab?** Kataloogide laialivalgumine, kus sama inimene eksisteerib viie kontona viies süsteemis triivivate atribuutidega, on koht, kus äravõtmise lüngad ja orvuks jäänud juurdepääs sünnivad. Ühele tõeallikale konsolideerimine identiteedipopulatsiooni kohta on üks suurima mõjuga investeeringuid, mida suur meeskond saab teha, sest iga allavoolu kontroll sõltub teadmisest, et kaks kirjet on sama isik. Tooge oma identiteedihoidlate inventuur ja kaardistage, millised on autoriteetsed versus milline on mugavuskoopia, mida keegi ei valitse. Kompromiss on, et konsolideerimine on suur glamuurita migratsioon, mis konkureerib funktsioonitööga tähelepanu pärast. Otsustage, kas laialivalgumise pidev kulu auditi valus ja rikkumisriskis õigustab selle migratsiooni rahastamist nüüd, mitte pärast järgmist intsidenti.

4. **Kas teie tugevaimad autentimisfaktorid on tõeliselt andmepüügikindlad ja mis takistab teil paroole lõplikult pensionile saatmast?** Faktor, mida ründaja ei saa andmepüügiga võtta, on see, mis lõpetab mandaadivarguse kui teie domineeriva rikkumistee, ja WebAuthn-iga seotud pääsuvõtmed on ainus laialdaselt juurutatav võimalus, mis seda latti ületab. Suures organisatsioonis on aus pilt tavaliselt segane: pääsuvõtmed mõnele, SMS-iga ühekordsed koodid teistele ja pikk saba pärandrakendusi, mis aktsepteerivad endiselt ainult parooli. Konkureeriv kaalutlus on päris, sest pääsuvõtmed nihutavad raske probleemi taastamisele ja seadme kaotusele ning kohmakas taastamisvoog muutub uueks pehmeks sihtmärgiks, mille poole ründaja lihtsalt pöördub. Tooge katvusnumbrid faktoritüübi järgi, nimekiri rakendustest, mis langevad endiselt tagasi paroolile, ning kavandatud konto taastamise tee, mida usaldaksite otsustava sotsiaalse manipuleerimise katse vastu. Ettevõtte ja riigi keskkondades siduge siht mis tahes kohustusliku kindlustunnetasemega, sest kõrge kindlustundega süsteem, mis ikka lubab andmepüügitavat faktorit, omab nii vastavuse kui ka turbelünga.

5. **Kuidas otsustate, millist juurdepääsu iga identiteet saab, ja kas saate seda otsust enne tarnimist võrrelda, testida ja tõestada?** Lõhe „keegi klõpsas õigused konsooli“ ja „ülevaadatud versioonihaldusega poliitika“ vahel on erinevus juurdepääsumudeli vahel, mida saate auditeerida, ja sellise vahel, mille eest saate ainult vabandada. Suure meeskonna jaoks on surve lasta igal rakendusel kasvatada oma eritellimusreeglid, mis tekitab vaikselt rollide plahvatuse RBAC-i küljel ja testimatud tingimused ABAC-i küljel, kuni keegi ei oska öelda, mida antud õigus tegelikult lubab. Konkureeriv kaalutlus on tarnekiirus, sest autoriseerimise väljendamine poliitika-koodina lisab ülevaatuse sammu, mida konsooli klõps ei lisa, ja tähtaja all olevad meeskonnad pahandavad hõõrdumise pärast, kuni esimene ebaõnnestunud audit või liiga lai õigus teeb nende eest juhtumi. Tooge päris õiguse muudatus ja jälgige, kuidas seda pakutaks, testitaks, vaadataks üle ja tagasi võetaks, pluss arv, mitu rolli teil on ja mitut keegi selgitada ei oska. Ettevõtte ja riigi keskkondades palub audiitor teil näidata, kes täpselt võis kirjele antud päeval ligi pääseda ja millise reegli all, ja ainult võrreldav testitav poliitika vastab sellele ilma kiirustamiseta.

6. **Millal juurdepääsuülevaatus viimati midagi päris tühistas ja kes vastutab, kui privileegi roomamist ei kontrollita?** Juurdepääsuülevaatused on kontroll, mis võitleb õiguste aeglase kogunemisega, mille ükski üksik anne ei tundunud ebamõistlik, ja ülevaatus, mis iial midagi ei tühista, on ülevaatuseteater, mis toodab paberitööd ohutuse asemel. Suures organisatsioonis on rikkerežiim kummitempel: süsteemiomanikud sertifitseerivad sadu kirjeid ühe istumisega, kinnitades kõik, sest igaühe tõeline hindamine on tüütu ja stiimul hoida juurdepääs voolamas on tugevam kui stiimul seda lõigata. Konkureeriv kaalutlus on, et sisukad ülevaatused maksavad omaniku aega ja katkestavad aeg-ajalt kellegi töövoo, kui juurdepääs, millele nad vaikselt toetusid, kaob, seega peate tegema ülevaatuse sihitud ja riskipõhiseks, mitte eristamata nimekirjaks. Tooge oma viimase tsükli tühistamise määr, õiguste keskmine arv inimese kohta ja tõendid selle kohta, kes iga süsteemi ümbersertifitseerimist omab. Ettevõtte ja riigi keskkondades nimetage iga ülevaatuse vastutav ametnik ja rütm, mille juures neid vastutusele võetakse, sest privileegi roomamine, mida keegi ei vastuta tabamise eest, on täpselt see tingimus, mida nii audiitorid kui ka ründajad ära kasutavad.

## Sektori vaade

**Idufirma.** Ostke identiteeti, ärge ehitage seda. Üks hostitud identiteedipakkuja SSO-ga, nõutud pääsuvõtmete ja ühe klõpsuga lahkumisega annab käputäiele inseneridele ettevõtteklassi hoiaku istmetasu eest. Toetuge pakkuja sisseehitatud töökoormuse identiteedile, et teie torustikus ei oleks ainsatki pikaealist pilvevõtit, ning kasutage OIDC-d ja OAuth 2.0-d karbist välja, mitte leiutage tokenikäsitlust, mida te ei suuda hooldada.

**Väikeettevõte.** Identiteedispetsialistita töötajaskonnas eelistage juba makstud tööriistadega kaasas olevat SSO-d ja MFA-d ning lülitage need sisse, mitte otsige eraldi platvormi. Käsitlege liitujate-liikujate-lahkujate probleemi lühikese kirjaliku kontrollnimekirjana, mis on seotud sellega, kes omab töölevõtmist, ning eelistage pääsuvõtmeid, sest need eemaldavad parooli lähtestamise abilaua koormuse, mida te kellelegi käsitleda ei saa. Vältige jagatud sisselogimisi, sest need on odav harjumus, mis hiljem teeb omistamise ja tühistamise võimatuks.

**Suurettevõte.** Töö on konsolideerimine ja valitsemine üle paljude kataloogide ja meeskondade: üks autoriteetne identiteedipakkuja, mida juhib personalisüsteem, automatiseeritud liitujate-liikujate-lahkujate voogud, RBAC ametifunktsioonide jaoks ABAC-iga konteksti jaoks ja privilegeeritud juurdepääsuhaldus seansi salvestamisega. Väljendage autoriseerimist poliitika-koodina, et muudatused oleksid võrreldavad ja testitavad, käitage ajastatud juurdepääsuülevaatusi, mis tegelikult tühistavad, ning standardiseerige liides, et rakendused ühenduksid keskse identiteediga, mitte ei kasvataks igaüks oma sisselogimist.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus juhivad kavandit. Siduge autentimine riistvaramandaatidega nagu PIV või CAC kiipkaardid, seadke identiteedi kindlustunnetasemed NIST SP 800-63 järgi, nii et kõrgema riskiga süsteemid nõuavad kõrgema kindlustundega faktoreid, ning hoidke muutumatuid auditilogisid, mis vastavad, kes täpselt millele millal ligi pääses. Avaldage lihtkeelne kodanikule suunatud identiteedi käsitlus, hoidke kliendi- ja töötajaskonna identiteedipinud eraldi ning tagage, et iga privilegeeritud tegevus tundlikul süsteemil on vahendatud ja salvestatud audiitoritele, kes küsivad.

## Näited

**Idufirma.** Kahekümne inimesega idufirma ei saa mehitada identiteedimeeskonda, seega ostab selle. Iga töötaja logib sisse ühe hostitud identiteedipakkuja kaudu SSO-ga e-posti, koodi hostimise, pilvekonsooli ja sisemise rakendusse ning pääsuvõtmed on nõutud, nii et pole paroole andmepüügiks. Lahkumine on üks klõps: inimese keelamine identiteedipakkujas lõikab juurdepääsu kõikjal korraga. Oma toote jaoks kasutavad nad OIDC-d kasutaja sisselogimiseks ja OAuth 2.0-d, et lasta lõimingutel kutsuda oma API-t piiritletud tokenitega. Teenusest pilve autentimine kasutab pakkuja sisseehitatud töökoormuse identiteeti, nii et nende torustikus pole kusagil ainsatki pikaealist pilvevõtit. See maksab tagasihoidlikku istmetasu ja ostab neile identiteedihoiaku, mis on tugevam kui paljude ettevõtete oma.

**Suurettevõte.** Rahvusvaheline pank on kümne aasta jooksul kogunud neli kataloogi ja sadu rakendusi, mõned SAML-iga föderatiivsed, mõned oma kohalike sisselogimistega. See rahastab konsolideerimisprogrammi: üks autoriteetne identiteedipakkuja, mida juhib personalisüsteem, automatiseeritud liitujate-liikujate-lahkujate voogudega, mis varustavad töölevõtul ja tühistavad minutitega lõpetamisest. RBAC katab standardsed ametifunktsioonid, ABAC jõustab andmete asukoha ja volituse reegleid piiriülese juurdepääsu jaoks. Administraatoritel pole püsivat tootmisjuurdepääsu; nad taotlevad just-in-time tõstmist privilegeeritud juurdepääsuhalduse süsteemi kaudu, mis salvestab iga seansi. Kvartaalsed juurdepääsuülevaatused sunnivad süsteemiomanikke ümber sertifitseerima või tühistama ja iga otsus on väljendatud poliitika-koodina, nii et audiitorid saavad võrrelda täpselt, mis ja millal muutus.

**Riigisektor.** Föderaalne amet väljastab isikutuvastuse (PIV) kiipkaarte ja sõjaväelise samaväärse, ühise juurdepääsukaardi (CAC), oma töötajaskonnale, nii et autentimine on seotud riistvaramandaadiga, mitte parooliga. Selle identiteediprogramm järgib föderaalset identiteedi-, mandaadi- ja juurdepääsuhalduse (FICAM) lähenemist ning seab identiteedi kindlustunnetasemed National Institute of Standards and Technology juhise NIST SP 800-63 järgi, nii et kõrgema riskiga süsteemid nõuavad kõrgema kindlustundega mandaate. Kodanikule suunatud teenused kasutavad eraldi kliendiidentiteedi pinu madalamal kindlustunnetasemel tugeva MFA-ga. Juurdepääsuülevaatused ja muutumatud auditilogid toidavad otse ameti pideva volituse tõendeid (peatükk 4.6) ja iga privilegeeritud tegevus salastatud süsteemil on vahendatud ja salvestatud.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Identiteediinvesteeringu tulu tuleb sellest, et viite oma domineeriva rikkumisvektori ohutsoonist välja. Varastatud mandaadid ja ülemäärase õigusega kontod juhivad suurt osa päris intsidentidest ja igaüks kannab rasket saba: intsidendile reageerimine, regulatiivsed trahvid, rikkumisest teavitamine ja püsiv mainekahju. Ainuüksi andmepüügikindel MFA kõrvaldab kõige levinuma sissetungitee ja automatiseeritud äravõtmine sulgeb orvuks jäänud konto lünga, mis muudab rutiinse lahkumise kokkupuuteks. Need on kulutatud dollari kohta odavaimad saadaolevad riskivähendused.

Omamise kogukulu on päris, kuid piiratud. See hõlmab identiteedipakkuja litsentsimist, privilegeeritud juurdepääsuhalduse ja saladuste platvormi, inseneeriat iga rakenduse keskse identiteediga ühendamiseks ja juurdepääsuülevaatuste pidevat vaeva. Suurem kulu on organisatsiooniline: kataloogide konsolideerimine ja SSO järelpaigaldamine pärandrakendustele on aeglane glamuurita töö, mis konkureerib funktsioonidega. Kaaluge seda alternatiivi vastu. Killustunud identiteet kulutab sama raha igavesti käsitsi lahkumise, auditikiirustamiste ja abilaua parooli lähtestuste kujul, pluss lõpuks rikkumise kulu, mille killustumine tõenäoliseks teeb. Juhtumi esitamisel juhtkonnale raamistage identiteeti kui nullusalduse juhtimistasandit: konsolideerimine ja automatiseerimine on ühekordne investeering, mis vähendab nii rikkumisriski kui ka auditite, lahkumise ja juurdepääsutoe korduvat kulu.

## Antimustrid ja lõksud

- **Orvuks jäänud kontod.** Juurdepääs, mis elab kauem kui isik või eesmärk, eriti jälgimata teenusekontod ja unustatud töövõtjad.
- **Püsiv admin kõikjal.** Alati sees privilegeeritud juurdepääs just-in-time tõstmise asemel, andes igale kompromiteeritud admin kontole vastupidava võimu.
- **Pikaealised staatilised võtmed.** Konfiguratsiooni või CI-sse kleebitud teenusemandaadid, mis iial ei aegu ja lõpuks lekivad.
- **Kataloogide laialivalgumine.** Sama isik kui palju valitsemata kontosid, nii et ükski muudatus ei levi kunagi täielikult.
- **Jagatud kontod.** Mandaadid, mida kasutavad mitmed inimesed, hävitades omistamise ja tehes tühistamise võimatuks.
- **SMS kui teie tugev faktor.** Andmepüügitavate SIM-vahetatavate ühekordsete koodide käsitlemine piisava MFA-na.
- **Rollide plahvatus.** Nii palju kitsaid RBAC rolle, et mudel muutub auditeerimatuks ja keegi ei tea, mida roll annab.
- **Äravõtmine käsitsi kontrollnimekirjana.** Inimlikud lahkumissammud, mis jätavad paratamatult vahele ühe konto, mis loeb.
- **OAuth autentimiseks.** Juurdepääsutokeni käsitlemine identiteeditõendina OIDC kasutamise asemel.
- **Ülevaatuseteater.** Juurdepääsu ümbersertifitseerimised, mis on kummitemplitatud ilma, et keegi vajadust tõeliselt hindaks.

## Küpsusmudel

- **Tase 1, algatamine:** Igal rakendusel on oma sisselogimine. Paroolid ilma järjepideva MFA-ta. Varustamine ja lahkumine on käsitsi, reaktiivsed ja aeglased; orvuks jäänud kontod kogunevad. Teenusemandaadid on pikaealised staatilised võtmed. Juurdepääsuülevaatusi pole; õigused antakse ja neid ei vaadata kunagi üle.
- **Tase 2, arendamine:** SSO katab peamised rakendused keskse identiteedipakkuja kaudu, kuid katvus on meeskonniti ebaühtlane. MFA on nõutud enamikule inimjuurdepääsust. Põhiline RBAC on olemas. Liitujad-liikujad-lahkujad on osaliselt personalisüsteemist automatiseeritud. Mõned privilegeeritud kontod on võlvis. Juurdepääsuülevaatused toimuvad aeg-ajalt ja ebajärjekindlalt.
- **Tase 3, standardimine:** Konsolideeritud identiteedipakkuja on töötajaskonna jaoks autoriteetne, automatiseeritud varustamisega ja viivitamatu äravõtmisega, mis on kogu organisatsioonis jõustatud. Andmepüügikindel MFA on standard ja dokumenteeritud. RBAC pluss ABAC on väljendatud poliitika-koodina. Privilegeeritud juurdepääsuhaldus seansi salvestamisega on paigas. Töökoormuse identiteet asendab enamiku staatilisi võtmeid. Ajastatud juurdepääsuülevaatused on jõustatud ja auditeeritud kirjaliku poliitika vastu, mida iga meeskond järgib.
- **Tase 4, juhtimine:** Identiteediprogrammi mõõdetakse lähtetasemete vastu ja juhitakse andmetega. Jälgite äravõtmise aega personalisüsteemi oleku muutusest täieliku tühistamiseni, MFA ja pääsuvõtmete katvust populatsiooni järgi, püsiva privilegeeritud juurdepääsuga kontode arvu, endiselt kasutuses olevate pikaealiste staatiliste võtmete arvu, orvuks jäänud kontode arvu ja juurdepääsuülevaatuse tühistamismäärasid. Mõõdikutel on sihid, näiteks täielik tühistamine ühe tunni jooksul ja null uut püsivat admin õigust, ning läve rikkumine käivitab uurimise, mitte õlakehitus. Autoriseerimise muudatusi testitakse torustikus ja iga jätka-või-peata otsust juurdepääsu andmise kohta juhib tõend, mitte harjumus.
- **Tase 5, orkestreerimine:** Identiteet on pidevalt parandatav nullusalduse juhtimistasand, lõimitud turbe, riski ja liitujate-liikujate-lahkujate planeerimisega üle organisatsiooni. Pääsuvõtmed on vaikeväärtus ja paroolid pannakse pensionile. Null püsiv privileeg saavutatakse just-in-time tõstmisega ning kõik töökoormused kasutavad lühiealisi automaatselt pööratud mandaate ja mTLS-i. Autoriseerimine on täielikult poliitika-kood. Juurdepääsuülevaatused on pidevad ja riskipõhised, äravõtmine on peaaegu kohene ja iga otsus toodab auditi tõendeid automaatselt. Mudel kohandub riskisignaalide nihkudes, pingutades või lõdvendades juurdepääsu dünaamiliselt, mitte kindla rütmiga.

## Arutelumõtted

1. Mis oleks vaja nullilise püsiva halduse juurdepääsu saavutamiseks ja milline hädaolukorra tee teeks selle turvaliseks?
2. Kus on ABAC oma keerukuse väärt teie keskkonnas versus lihtsa RBAC-i juurde jäämine?
3. Kui agressiivselt peaksite paroole pääsuvõtmete kasuks pensionile saatma ja milline taastamisvoog neid asendab?
4. Millised rakendused on endiselt väljaspool teie keskset identiteedipakkujat ja mis neid sinna hoiab?
5. Kuidas anda partneritele ja klientidele piiritletud juurdepääsu, pärimata nende turbehügieeni?
6. Milline üksik mõõdik kirjeldab kõige paremini teie äravõtmise kiirust ja kas mõõdate seda täna?

## Põhijäreldused

- Autentimine tõestab, kes te olete; autoriseerimine otsustab, mida te tohite teha. Kavandage ja vaadake need üle eraldi.
- Konsolideerige ühele autoriteetsele identiteedipakkujale SSO-ga; kataloogide laialivalgumine on turbedefekt, mitte mugavus.
- Automatiseerige liitujate-liikujate-lahkujate elutsükkel ning tehke äravõtmine kiireks ja tõestatavaks.
- Kasutage OIDC-d kasutaja sisselogimiseks, OAuth 2.0-d delegeeritud API juurdepääsuks ja SAML-i, kus ettevõtte kataloog seda vajab; ärge kasutage OAuth-i autentimisena.
- Liigutage autentimine andmepüügikindlate pääsuvõtmete ja WebAuthn-i poole; nõudke MFA-d kõikjal ja käsitlege nõrku faktoreid ajutise abinõuna.
- Jõustage vähimaid õigusi just-in-time juurdepääsu ja privilegeeritud juurdepääsuhaldusega; püüdke null püsiva admin õiguseni.
- Andke masinatele päris identiteet lühiealiste töökoormuse mandaatide ja mTLS-iga; kõrvaldage pikaealised staatilised võtmed.
- Tehke identiteet nullusalduse juhtimistasandiks (peatükk 4.1) ning sulgege ring pidevate juurdepääsuülevaatuste ja auditi tõenditega (peatükk 4.6).

## Viited ja lisalugemine

- National Institute of Standards and Technology, *SP 800-63: Digital Identity Guidelines* (identiteedi kindlustunne, autentimine ja föderatsioonitasemed)
- National Institute of Standards and Technology, *SP 800-207: Zero Trust Architecture*
- National Institute of Standards and Technology, *SP 800-162: Guide to Attribute Based Access Control (ABAC) Definition and Considerations*
- National Institute of Standards and Technology, *SP 800-53: Security and Privacy Controls*, Access Control (AC) ja Identification and Authentication (IA) perekonnad
- The OAuth 2.0 Authorisation Framework, IETF RFC 6749, ja OAuth 2.0 Security Best Current Practice
- OpenID Connect Core 1.0 specification, OpenID Foundation
- Security Assertion Markup Language (SAML) 2.0 specification, OASIS
- Web Authentication (WebAuthn) Level 2, W3C Recommendation, ja FIDO2 / FIDO Alliance pääsuvõtme spetsifikatsioonid
- Federal Identity, Credential, and Access Management (FICAM) architecture and playbooks, U.S. General Services Administration
- FIPS 201, *Personal Identity Verification (PIV) of Federal Employees and Contractors*
- Open Policy Agent (OPA) documentation, Cloud Native Computing Foundation (poliitika-kood autoriseerimiseks)
