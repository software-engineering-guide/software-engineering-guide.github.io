# 2.17 Samaaegsus ja paralleelsus

## Ülevaade ja motivatsioon

[Samaaegsus](https://en.wikipedia.org/wiki/Concurrency_(computer_science)) on kunst struktureerida programm sõltumatute ülesannetena, mis saavad edeneda üksteist ootamata. [Paralleelsus](https://en.wikipedia.org/wiki/Parallel_computing) on nende ülesannete tegelik täitmine samal hetkel mitmel protsessoril. Eristus pole pedantne. Samaaegsus on viis korraldada koodi nii, et aeglane võrgukõne ei külmutaks kogu programmi; paralleelsus on viis lõpetada suur arvutus kiiremini, jagades selle tuumade vahel. Nende segiajamine viib meeskonnad lisama lõimi kiiruse lootuses ja saama ainult vigu.

Suurtele meeskondadele loeb see teema, sest samaaegsus on koht, kus korrektsus vaikselt sureb. Üks autor, kes kirjutab ühelõimelist koodi, saab selle üle rida-realt arutleda, kuid hetkel, mil paljud autorid jagavad lõimede vahel mälu, plahvatab võimalike põimumiste arv ja iga testi läbiv programm võib tootmiskoormusel siiski ükskord miljonist ebaõnnestuda, mitte valju kokkujooksmisega, vaid rikutud andmete, rippuvate päringute ja intsidentidega, mida keegi ei suuda taasesitada. See peatükk ehitab peatüki 2.16 (jõudlusinseneeria) kooditaseme fookusele ja peatüki 2.13 arvutuslikele alustele ning toidab peatüki 3.3 (hajussüsteemid) koordineerimisprobleeme, mis on masinatevaheline samaaegsus ebausaldusväärse võrgu lisajulmusega.

Suurettevõtetele on samaaegsuse vead läbilaske vead. Suure liiklusega teenused elavad või surevad võime järgi käsitleda tuhandeid üheaegseid päringuid, jooksmata võidu ühise oleku üle, ning üks sünkroniseerimata loendur võib koormuse all rikkuda pearaamatu. Riigiasutustele on panus korrektsus ja auditeeritavus süsteemides, mis töötavad aastakümneid ja puudutavad turvalisust, toetusi või avalikke registreid. Võidujooks maksu- või tervisesüsteemis pole ebamugavus; see on vale vastus, mille keegi peab hiljem järelevalveorganile seletama. Mõlemas keskkonnas on eesmärk sama: teha turvaline tee vaikimisi teeks, et paljud koodi puutuvad inimesed ei peaks igaüks olema samaaegsuse ekspert.

## Põhiprintsiibid

- **Samaaegsus on struktuur; paralleelsus on täitmine.** Otsustage enne lõimede järele haaramist, kumba tegelikult vajate.
- **Ühine muudetav olek on vaenlane.** Peaaegu iga samaaegsusviga jälitub tagasi kahele ülesandele, mis puudutavad sama muudetavat andmeid.
- **Eelistage muutumatust ja sõnumivahetust.** Andmete üle, mida ei saa muuta, ei saa võidu joosta ning sõnumid võidavad turvalisuses ühise mälu.
- **Mittedeterminism on tuumraskus.** Viga, mis ilmub ühel käigul tuhandest, on kogu probleem, mitte äärejuhtum.
- **Piirake kõik.** Piiramata järjekorrad, lõimede arvud ja pooleliolev töö muudavad piigi katkestuseks.
- **Kõrgema taseme mudelid võidavad toored lukud.** Aktorid, kanalid ja struktureeritud samaaegsus annavad paljudele autoritele turvalise vaikeväärtuse ning igal lukul on hind.
- **Testige põimumisi, mitte ainult õnnelikku teed.** Deterministlikud testid ei saa tabada viga, mille paljastab ainult haruldane järjestus.

## Soovitused

### Otsustage, kas vajate samaaegsust või paralleelsust

Alustage probleemi nimetamisest. Kui teenus veedab suurema osa ajast oodates (andmebaaside, võrgukõnede või ketta järel), on teil sisend-väljundiga piiratud koormus ja vastus on samaaegsus: struktureerige kood nii, et ühe päringu ootamise ajal edenevad teised. Üks lõim async/await-iga või väike kogum saab teenindada tuhandeid ootavaid päringuid. Kui programm on selle asemel protsessoriga piiratud, jahvatades arvutusi väikese ootamisega, ostab kiiruse tuumadevaheline paralleelsus ja siin seab lae Amdahli seadus (vt peatükk 2.16): järjestikune osa piirab kiirendust, lisage tuumi kui palju tahes. Mõõtke enne kavandamist, millises režiimis olete.

### Käsitlege ühist muudetavat olekut vaenlasena

Peaaegu iga samaaegsusdefekt taandub samale kujule: kaks ülesannet loevad ja kirjutavad sama muudetavaid andmeid järjestust kokku leppimata. See on [võidujooksu olukord](https://en.wikipedia.org/wiki/Race_condition), mis tekitab kaotatud uuendusi, pooleli kirjutatud objekte ja väärtusi, mis rikuvad invariante, mida kood pidas turvaliseks. Usaldusväärseim kaitse on omada vähem ühist muudetavat olekut. Andke igale ülesandele oma andmed, edastage koopiaid, mitte viiteid, ja piirake muudetav olek üheainsa omanikuga, kelleni teised jõuavad sõnumite kaudu. Kui peate tõeliselt jagama, tehke jagamine selgeks ja väikeseks, et ülevaataja näeks iga kohta, kus olekut puudutatakse.

### Eelistage vaikimisi muutumatust ja sõnumivahetust

Turvalisimad ühised andmed on andmed, mis ei saa muutuda. [Muutumatut objekti](https://en.wikipedia.org/wiki/Immutable_object) saab pärast loomist lugeda suvaline arv lõimi ilma igasuguse sünkroniseerimiseta, sest pole, mille üle võidu joosta. Tehke muutumatusest vaikeväärtus ja muudetavusest teadlik erand. Kui ülesanded peavad koordineerima, eelistage sõnumivahetust ühisele mälule: ühise muutuja jagamise asemel saatku üks ülesanne väärtus teisele, mis on Go vanasõna „do not communicate by sharing memory; share memory by communicating“ (ära suhtle mälu jagades; jaga mälu suheldes) filosoofia. Sõnumivahetus muudab nähtamatud järjestusest sõltuvad vead selgeks uuritavaks andmevooks ning see selgus on paljude inimeste hooldatavas koodis peaaegu alati oma sõnumikohase hinna väärt.

### Haarake enne tooreid lukke kõrgema taseme mudelite järele

Käsitsi kirjutatud lukustamine on põhimõtteliselt õige ja praktikas laastav, sest inimesed oskavad halvasti iga põimumise üle arutleda. Eelistage mudeleid, mis teevad turvalise samaaegsuse vaikimisi. [Aktorimudel](https://en.wikipedia.org/wiki/Actor_model) annab igale aktorile privaatse oleku ja postkasti: aktorid ei jaga kunagi mälu, vaid ainult saadavad sõnumeid, nii et terved võidujooksude klassid kaovad. [Suhtlevad järjestikused protsessid](https://en.wikipedia.org/wiki/Communicating_sequential_processes) (CSP), kanalite taga olev mudel keeltes nagu Go, lasevad sõltumatutel protsessidel väärtusi tüübitud kanalite kaudu edastada. Struktureeritud samaaegsus seob samaaegsete ülesannete eluea leksikaalse skoobiga, nii et ülesanded ei saa üle elada neid loonud plokki ja vead levivad, mitte ei kao. Async/await laseb kirjutada samaaegset sisend-väljundiga piiratud koodi järjestikuses stiilis. Igaüks neist tõstab keskmise autori põrandat, mida suur meeskond vajab.

### Mõistke mälumudelit, aatomsust ja nähtavust

Kui mälu jagate, hammustavad kaks omadust. **Aatomsus** tähendab, et operatsioon toimub korraga või üldse mitte; tavaline suurendamine (`x = x + 1`) pole aatomne, sest see loeb, liidab ja kirjutab kolmes sammus, mida teine lõim saab katkestada, ja nii kaotavad loendurid uuendusi. **Nähtavus** tähendab, et ühe lõime kirjutus muutub teisele jälgitavaks; ilma korraliku sünkroniseerimiseta võib ühel tuumal kirjutatud väärtus istuda vahemälus teisele nähtamatuna, nii et lõim võib lõpmatult tsüklida juba seatud lipu peal. Keele mälumudel määratleb, millal kirjutused muutuvad nähtavaks ja milliseid järjestusi kompilaator ja protsessor tohivad ümber korraldada, seega ei saa eeldada, et kood jookseb kirjutatud järjekorras. Kasutage keele aatomtüüpe ja sünkroniseerimisprimitiive, mitte ärge leiutage oma lukuvaba skeemi.

### Kasutage sünkroniseerimisprimitiive teadlikult ja kavandage tupiku vastu

Kui jagamine on vältimatu, haarake õige primitiivi järele ja austage selle hinda. Lukk ehk mutex (vastastikune välistamine) laseb korraga ühe lõime kriitilisse sektsiooni, kuid järjestab ligipääsu, nii et kuum lukk muutub pudelikaelaks, mis kustutab paljude tuumade kasu. Semafor piirab, mitu ülesannet võib korraga edeneda, ja nii piiratakse kogumit. Aatomoperatsioonid pakuvad lukuvabu uuendusi lihtsatele väärtustele nagu loendurid, odavamalt kui lukk, kuid neid on kerge valesti kasutada millegi liitse puhul. Lukud toovad kaasa kolm klassikalist rikkerežiimi. [Tupik](https://en.wikipedia.org/wiki/Deadlock) on, kui ülesanded ootavad üksteist tsüklis ja keegi ei saa edasi, õpikunäide on kaks lõime, millest kumbki hoiab üht lukku ja tahab teist. **Elutupik (livelock)** on, kui ülesanded reageerivad pidevalt üksteisele, kuid ei edene. **Nälgimine (starvation)** on, kui ülesanne ei saa kunagi ressurssi, sest teised trügivad ette. Neid ennetavad distsipliinid on konkreetsed: kehtestage üldine lukustamise järjekord, hoidke lukke lühidalt, lisage ajalõpud, et kinni jäänud ülesanne ebaõnnestuks valjult, ärge kunagi kutsuge tundmatut koodi lukku hoides ja kasutage õiglast ajastamist, kus nälgimine on oht. Pange need reeglid kirja, sest uus autor ei suuda neid ainult koodist uuesti avastada.

### Piirake järjekorrad, kogumid ja pooleliolev töö vasturõhuga

Piiramata järjekord on ajapomm. Liikluspiigi ajal saabub töö kiiremini, kui see tühjeneb, järjekord kasvab piiramatult, mälu täitub ja teenus sureb viisil, mis näib salapärase mälupuuduse kokkujooksmisena, mitte ülekoormusena, mis see on. Piirake iga järjekord, seadke igale lõimekogumile lagi ja rakendage [vasturõhku](https://en.wikipedia.org/wiki/Back_pressure): kui süsteem on täis, andke ülesvoolu märku aeglustada või lükake töö kiiresti tagasi, mitte ärge võtke vastu lõpmatult tööd, mida te ei suuda lõpetada. Mõõtke kogumid koormuse järgi (protsessoriga piiratud töö puhul umbes tuumade arv, sisend-väljundiga piiratud töö puhul suurem, kus lõimed enamasti ootavad) ja käsitlege piiri teadliku võimsusotsusena. See seostub peatüki 3.3 vastupidavuse mustritega.

### Kasutage andmeparalleelsust, kui töö on piinlikult paralleelne

Mõned probleemid jagunevad puhtalt: rakendage sama operatsioon suure andmekogumi igale elemendile, ilma et üks element sõltuks teisest. See andmeparalleelsus on sõbralikem liik, sest ühist olekut, mille üle võidu joosta, on vähe ja kiirendus võib läheneda tuumade arvule, nagu näitavad map-reduce torustikud, paralleelsed massiivioperatsioonid ja vektoriseeritud arvuline kood. Ka siin austage Amdahli seadust: liitmise või taandamise samm on sageli järjestikune ja piirab kasu ning väikeste sisendite puhul võib jagamise üldkulu domineerida. Haarake selle järele, kui elemendikohane töö on märkimisväärne ja elemendid tõeliselt sõltumatud; muidu on lihtsaim järjestikune versioon sageli nii piisavalt kiire kui ka palju lihtsam korrektsena hoida, mida toetavad ka peatüki 2.9 konstrueerimistavad.

### Testige ja siluge mittedeterministlikku koodi sihilikult

Samaaegsuse vead on mittedeterministlikud, nii et tavalised testid, mis käivitavad ühe põimumise, jätavad need enamasti tabamata. Rünnake probleemi teadlikult pinge- ja hägustestidega, mis käivitavad palju ülesandeid juhusliku ajastusega, et raputada välja haruldasi järjestusi. Haarake võidujooksu tuvastajate ja lõimede puhastajate (thread sanitizers) järele, tööriistade järele, mis instrumenteerivad mälupöörduse, et tabada andmevõidujookse isegi siis, kui vigane põimumine sel käigul ei juhtunud. Kus platvorm pakub, kasutage deterministlikku simulatsiooni või juhitud ajastajaid, mis mängivad konkreetse põimumise uuesti, muutes heisenbugi taasesitatavaks, ja kavandage nii, et tootmise hangumine laseb jäädvustada lõimede olekud ja lukkude omandi, mis seostub peatüki 2.15 silumisdistsipliiniga. Eelkõige eelistage kavandeid (muutumatus, sõnumivahetus, üks omanik), mis teevad terved nende vigade kategooriad võimatuks, sest viga, mida te ei saa luua, on viga, mida te ei pea kunagi siluma.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| Ühine mälu lukkudega | Kiire operatsiooni kohta; tuttav | Võidujooksud, tupikud ja nähtavusvead; paljudel autoritel raske korrektsena hoida |
| Muutumatus | Sünkroniseerimist pole vaja; lugemine triviaalselt lõimekindel | Kopeerimiskulu; kohmakas suurte muudetavate struktuuride puhul |
| Sõnumivahetus (aktorid, kanalid) | Selge andmevoog; terved veaklassid kaovad | Sõnumikohane üldkulu; võib peita vasturõhku, kui järjekorrad on piiramata |
| Async/await | Odav samaaegsus sisend-väljundiga piiratud tööle; järjestikuse välimusega kood | Protsessoritööle paralleelsust pole; ülesande blokeerimine seisatab teised |
| Struktureeritud samaaegsus | Selged ülesannete eluead; vead levivad; lekkinud ülesandeid pole | Uuem, mõnes ökosüsteemis vähem saadaval |
| Andmeparalleelsus | Peaaegu lineaarne kiirendus sõltumatul tööl | Amdahli lagi; üldkulu domineerib väikeste sisendite puhul |
| Aatomid / lukuvaba | Lihtsatele väärtustele lukukonkureerimist pole | Ülimalt lihtne teha peenelt valesti; raske üle vaadata |

Keskne pinge on turvalisus toore kiiruse vastu ja lahendus on osta kõigepealt korrektsus ja kulutada jõudlust ainult seal, kus mõõtmine tõestab, et peate. Toores ühise mälu lukustamine on operatsiooni kohta kiireim ja koodirea kohta ohtlikuim; kõrgema taseme mudelid maksavad veidi läbilaskevõimet ja tagastavad palju turvalisust ja selgust ning paljude käte hooldatava koodi puhul on see vahetus otsustavalt väärt. Reserveerige käsitsi häälestatud lukuvaba samaaegsus väikestele kuumadele kohtadele, kus profileerija (peatükk 2.16) tõestab, et koordineerimise üldkulu loeb, ja hoidke isegi need hästi testitud piiri taga.

## Küsimused meeskonnaga arutamiseks

1. **Kas teie koormatuima teenuse koormus on sisend-väljundiga või protsessoriga piiratud ja kas samaaegsuse kavand sobib sellega?** Meeskonnad lisavad rutiinselt lõimekogumeid teenustele, mis veedavad 95% ajast andmebaasi oodates, saades konkureerimist, kuid mitte läbilaskevõimet, või püüavad paralleliseerida arvutust, mille järjestikune osa piirab igasuguse kiirenduse. Õige kavand järgneb režiimist: async või väike kogum ootusrohkele tööle, päris tuumadevaheline paralleelsus arvutusrohkele. Tooge profiil, mis näitab, kuhu aeg tegelikult läheb, mitte eeldus, ja kui suurem osa ajast kulub arvutamisele, mõõtke järjestikune osa ning laske Amdahli seadusel öelda lagi. Vastus kujundab, kas haarate async-i, piiratud kogumi või andmeparalleelsuse järele.

2. **Mis on meeskonna vaikeväärtus ülesannete vahel oleku jagamisel ja kas see on konstruktsiooni poolest turvaline?** Suures meeskonnas loeb vaikeväärtus rohkem kui erandid, sest suurema osa koodist kirjutavad inimesed, kes pole samaaegsuse spetsialistid ja kopeerivad juba olemasolevat mustrit. Kui vaikeväärtus on juhuslike lukkudega valvatud ühised muudetavad objektid, olete ühe unustatud luku kaugusel võidujooksust, mis ilmub kuid hiljem tootmises. Kui vaikeväärtus on muutumatus ja sõnumivahetus, terved veakategooriad ei teki ning haruldane koht, mis tõesti vajab ühist mälu, paistab hoolikaks ülevaatuseks silma. Arutage, mille järele uus insener täna haaraks, kas ülevaatused tabaksid sünkroniseerimata kirjutuse ja kuidas teha turvaline tee kergeks.

3. **Kuidas leiaksite, taasesitaksite ja parandaksite samaaegsuse vea, mis ilmub tootmises ühel päringul miljonist?** Paljude meeskondade aus vastus on, et ei suudaks, sest viga kaob, kui vaadatakse, ja testid käivitavad ainult ühe healoomulise põimumise. See peaks teid murelikuks tegema, sest need vead rikuvad andmeid vaikselt ja õõnestavad usaldust. Rääkige, kas käitate pidevas lõimimises võidujooksu tuvastajaid ja lõimede puhastajaid, kas pingetestite juhusliku ajastusega ja kas tootmise jälgitavus jäädvustab lõime- ja lukuoleku hangumise hetkel. Parimad meeskonnad vastavad, tehes enamiku selliseid vigu mudeli valikuga võimatuks, nii et järelejäänud vähesed on haruldased ja piiritletud.

4. **Kus teie süsteemis on endiselt piiramata järjekord või laeta lõimekogum ja mis sellega juhtub järsu kümnekordse piigi korral?** See loeb, sest piiramata pooleliolev töö on rike, mis maskeerub salapäraseks mälupuuduse kokkujooksmiseks: töö saabub kiiremini, kui tühjeneb, mälu täitub ja teenus sureb riistvaravea näoga, mitte ülekoormusena. Vastukaalud on päris, sest liiga madalale seatud piir lükkab tagasi õigustatud liiklust ja liiga kõrge piir lükkab kokkujooksmise edasi, mitte ei ennetata seda, seega on arv võimsusotsus, mitte oletus. Tooge iga järjekorra ja kogumi inventuur, selle praegune piir (või ülestunnistus, et seda pole), vasturõhu käitumine täitumisel ja koormustesti tõend, kuidas süsteem serval halveneb. Suurettevõtte masinapargis võib üksainus piiramata järjekord kaskaadina viia kogu pargi katkestuseni ning kodanikele kättesaadavana püsiva riikliku platvormi puhul on sujuv selge veaga tagasilükkamine teenusekohustus, seega kuuluvad piir ja selle tagasilükkamise tee võimsusplaani ja käitusjuhendisse, mitte ühe inseneri mällu.

5. **Mis on meeskonna poliitika kõrgema taseme samaaegsusmudelite versus käsitsi lukkude kasutamise kohta ja kus olete lubanud erandeid?** Vaikemudel otsustab, kui turvaline on keskmine muudatus, sest enamik autoreid pole samaaegsuse spetsialistid ja kopeerivad olemasolevat mustrit: aktorid, kanalid ja struktureeritud samaaegsus tõstavad kõigi põrandat, toores lukustamine aga on teoorias õige ja praktikas tupikute allikas. Pinge on, et kõrgema taseme mudelid maksavad veidi sõnumi- või ülesandekohast üldkulu ning profileerija tõestab aeg-ajalt, et kuum tee vajab käsitsi häälestatud lukuvaba koodi, seega on üldkeeld sama vale kui anarhia. Tooge nimekiri kohtadest, kus olete haaranud turvalise vaikeväärtuse alla, igaühte õigustanud profileerimistõend ja kuidas iga erand on piiratud testitud piiri ja dokumenteeritud lukustusjärjekorraga. Suurettevõttes hoiab see poliitika tuhandeid panustajaid igaühel oma ebaturvalise skeemi leiutamisest ning pikaealises riiklikus süsteemis laseb ülevaatajal aastaid hiljem mõista, miks ohtlikku mustrit lubati, ja kinnitada, et see on endiselt põhjendatud.

6. **Kui otsustate arvutust paralleliseerida, kuidas mõõdate järjestikuse osa ja kes vastutab selle kinnitamise eest, et kiirendus on päris?** Meeskonnad jagavad rutiinselt arvutuse tuumade vahel ja tähistavad arvu, mida profileerija kunagi ei kinnitaks, sest Amdahli seadus piirab kasu järjestikuse osa pöördväärtusega, lisage tuumi kui tahes, ning jagamise ja liitmise üldkulu võib väikeste sisendite puhul kasu täielikult kustutada. Konkureeriv tõmme on, et paralleelsus lisab päris keerukust ja uut võidujooksupinda, seega on küsimus, kas mõõdetud kiirendus õigustab võetavat korrektsusriski. Tooge profiil, mis isoleerib järjestikuse osa, sisendi suurused, mille juures paralleelsus tegelikult võidab, ja enne-pärast jõudlustest esinduslikul riistvaral, mitte lootusrikas hinnang. Suurt arvutusparki maksvale ettevõttele muutub aus järjestikuse osa analüüs säästetud või raisatud riistvarakuluks ning avaliku süsteemi kulu eest vastutavale riigiasutusele peaks paralleelse kavandi kinnitanud isik suutma auditil näidata seda õigustanud mõõtmist.

## Sektori vaade

**Idufirma.** Väikese meeskonna ja varurajata ostke korrektsust struktuuriga, mitte samaaegsuse spetsialistiga, keda te ei saa palgata. Haarake keele antava ühe turvalise vaikeväärtuse järele, async/await sisend-väljundiga piiratud tööle, üks omav ülesanne või aktor igale ühisele olekule, ja jätke käsitsi häälestatud lukustamine täielikult vahele. Kaotatud uuenduse võidujooks makserajal võib teid uputada kiiremini kui puuduv funktsioon, seega kulutage väike lisakood, et see veaklass võimatuks teha, ja liikuge edasi.

**Väikeettevõte.** Kui pole kedagi, kelle töö oleks samaaegsus, eelistage platvorme ja hallatud teenuseid, mis selle eest hoolitsevad: andmebaasi tehing, majutatud järjekord või raamistiku päringumudel võidavad käsitsi hooldatavaid lõimi. Tööriista hinnates käsitlege küsimust „kas see teeb samaaegsuse vaikimisi turvaliseks“ ostmise-versus-ehitamise küsimusena ja eelistage varianti, kus vale põimumine ei saa vaikselt rikkuda kliendi kirjet. Hoidke ühine muudetav olek oma koodist eemal seal, kus piiratud hallatud teenus saab seda selle asemel hoida.

**Suurettevõte.** Paljude meeskondade lõikes on eesmärk majasisene vaikeväärtus, mis hoiab tuhandeid panustajaid turvaliselt: muutumatus ja sõnumivahetus normina, kõrgema taseme mudelid toorete lukkude asemel, piiratud järjekorrad ja kogumid vasturõhuga ning dokumenteeritud üldine lukustusjärjekord. Kodeerige need inseneeriastandarditesse, jõustage CI-s võidujooksu tuvastajate ja pingetestidega ning juhtige erandeid, kus profileerija õigustas lukuvaba koodi, nii et igaüks püsib testitud ülevaadatud piiri taga. Juhtige samaaegsuse võimsust kogu masinapargi murena, järjekordade piiride ja kogumite suurustega, mis on seotud mõõdetud koormusega.

**Riigisektor.** Aastakümneid töötavates süsteemides kaaluvad korrektsus ja auditeeritavus toore läbilaskevõime üles. Nõudke, et iga olekuüleminek salvestataks ja oleks uuesti mängitav, et kahtlustatavat võidujooksu saaks taasesitada ja parandust järelevalveorganile tõestada, ning hoidke tehisintellektivabad deterministlikud teed otsustele, mis puudutavad toetusi, turvalisust või avalikke registreid. Hanked peaksid nõudma, et tarnijad avaldaksid oma samaaegsusmudeli ja tõendid võidujooksu tuvastajate ja pingetestide katvusest, sest avalikus süsteemis koormuse all vale vastus pole ebamugavus, vaid midagi, mida vastutav ametnik peab hiljem seletama.

## Näited

**Idufirma.** Väike meeskond tarnib maksefunktsiooni ja märkab, et kontosaldod triivivad koormuse all aeg-ajalt mõne sendi võrra. Põhjus on tavaline loe-muuda-kirjuta saldovälja peal samaaegsetest päringutöötlejatest, kaotatud uuenduse võidujooks. Lukkude puistamise asemel pannakse iga konto saldo ühe omava ülesande taha, mis töötleb deebeteid ja kreediteid sõnumitena ükshaaval. Triiv kaob, koodi üle muutub lihtsaks arutleda ja lisatakse pingetest, mis tulistab tuhandeid samaaegseid ülekandeid, et parandust valvata. Üks struktuurne muudatus, terve veaklass välja teenitud.

**Suurettevõte.** Kümneid tuhandeid päringuid sekundis käsitlev suure läbilaskevõimega tellimusteenus kannatab perioodiliste latentsuse piikide ja aeg-ajalt liikluspuhangute ajal mälupuuduse kokkujooksmiste all. Uurimine leiab lõimekogumi taga piiramata tööjärjekorra, mis kasvab piiramatult, kui nõudlus ületab võimsuse. Meeskond piirab järjekorra, seab kogumile tuumade arvuga seotud lae ja lisab vasturõhu, mis lükkab liigse koormuse kiiresti selge veaga tagasi. Läbilaskevõime muutub ennustatavaks, kokkujooksmised lõpevad ja ühise vahemälu kuum lukk asendatakse lukuvaba struktuuriga alles pärast seda, kui profileerija tõestab, et konkureerimine on päris. Turvalised vaikeväärtused paljudele autoritele, häälestatud samaaegsus ainult mõõdetud kohtades.

**Riigisektor.** Riiklik toetuste platvorm töötab aastakümneid ja peab andma auditeeritavaid õigeid tulemusi ka samaaegsete juhtumiuuenduste ajal. Meeskond valib majasiseseks vaikeväärtuseks muutumatuse ja sõnumivahetuse, piirab iga muudetava oleku üheainsa omanikuga ja kehtestab üldise lukustusjärjekorra seal, kus lukud jäävad, kõik kirjas inseneeriastandardites. Torustikus käitatakse lõimede puhastajaid ja juhuslikustatud pingeteste ning kavandatakse nii, et iga olekuüleminek salvestatakse ja on järelevalve jaoks uuesti mängitav, mis laseb haruldase põimumise kahtluse korral selle taasesitada ja parandust tõestada. Korrektsust ja auditeeritavust käsitletakse esmaklassiliste nõuetena, mitte jõudluse järelmõtetena.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Distsiplineeritud samaaegsuse tasuvus ilmneb intsidentidena, mida ei juhtu. Üks tootmise võidujooks võib rikkuda andmeid tuhandetes kirjetes ja kulu hõlmab nii vaatlemisel peituva vea leidmise inseneeriatunde kui ka palju suuremat halbade andmete kooskõlastamise, mõjutatud kasutajate teavitamise ja usalduse taastamise kulu. Need on kõige kallimad diagnoosida defektid just sellepärast, et need on mittedeterministlikud, nii et ühe heisenbugi jahtimine võib varjutada turvalise mudeli ette valimise vaeva.

Tulu ilmneb ka läbilaskevõime ja kuluna. Õige suurusega samaaegsus laseb teenusel käsitleda sama riistvaraga palju suuremat koormust, korduv sääst suurele pargile, ning vasturõhk ja piiratud järjekorrad ennetavad kaskaadkatkestusi, mis muudavad liikluspiigi avalikuks intsidendiks. Omamise kogukulu on tagasihoidlik ja valdavalt kultuuriline: investeerite majastiili (muutumatus, sõnumivahetus, struktureeritud samaaegsus), tööriistadesse (võidujooksu tuvastajad, lõimede puhastajad, CI pingetestiraamistikud) ning lukustusjärjekorda ja piiramist kodeerivatesse standarditesse. Alternatiiv on koodibaas, kus korrektsus sõltub iga autori igavesest ekspertsusest, mida ükski kasvav meeskond ei suuda hoida. Esitage juhtkonnale argument nende ühikutes: tõlkige välditud võidujooks välditud andmerikkumise intsidentideks, vasturõhk ennetatud katkestusteks ja turvaline vaikeväärtus säästetud sisseelamisajaks.

## Antimustrid ja lõksud

- **Lõimede lisamine kiiruseks sisend-väljundiga piiratud tööle.** Rohkem lõimi ootusrohkel teenusel ostab konkureerimist, mitte läbilaskevõimet.
- **Ühine muudetav olek kõikjal.** Iga lõim, mis muudab suvalist objekti, teeb korrektsusest õnne asja, mida ükski ülevaataja ei saa kontrollida.
- **Piiramata järjekorrad ja kogumid.** Piik kasvatab järjekorda, kuni mälu sureb; kokkujooksmine näib salapärane, kuid on tavaline ülekoormus.
- **Juhuslik lukustamine ilma üldise järjekorrata.** Koodibaasis eri järjekordades võetud lukud jooksevad koormuse all tupikusse.
- **Eeldus, et kood jookseb kirjutatud järjekorras.** Mälumudeli eiramine, nii et nähtavusviga jätab lõime aegunud väärtusel keerlema.
- **Käsitsi kootud lukuvaba nutikus.** Kohandatud lukuvabad skeemid on peaaegu alati peenelt valed ja peaaegu võimatu üle vaadata.
- **Ainult õnneliku põimumise testimine.** Deterministlikud testid läbivad, samal ajal kui üks-miljonist järjestus rikub tootmist.
- **Tundmatu koodi kutsumine lukku hoides.** Blokeeruv või uuesti sisenev tagasikutse muudab kriitilise sektsiooni tupikuks.

## Küpsusmudel

- **Tase 1, algatamine:** samaaegsus on juhuslik ja reaktiivne. Lõimed ja lukud lisatakse instinkti järgi, ühine muudetav olek on kõikjal ja järjekorrad piiramata. Võidujooksud ilmnevad taasesitamatute tootmisintsidentidena, mida keegi ei suuda diagnoosida, ja neid tabavaid tööriistu pole.
- **Tase 2, arendamine:** mõned meeskonnad on õppinud põhitavad: lukke kasutatakse hoolikamalt ja ilmsemad järjekorrad on piiratud. On mitteametlik teadlikkus võidujooksudest ja tupikutest ning mõni kriitiline tee saab lisatähelepanu. Praktika on meeskondades ebajärjekindel, testimine endiselt enamasti ühe põimumisega ja turvalised mustrid elavad inimestes, mitte kirjas.
- **Tase 3, standardimine:** organisatsioonil on dokumenteeritud majastiil, mis on kõikjal jõustatud: muutumatus ja sõnumivahetus vaikimisi, kõrgema taseme mudelid toorete lukkude asemel, vasturõhuga piiratud järjekorrad ja kogumid ning dokumenteeritud üldine lukustusjärjekord. CI-s käivad võidujooksu tuvastajad ja pingetestid ning samaaegsuse valikud järgnevad sellest, kas töö on sisend-väljundiga või protsessoriga piiratud.
- **Tase 4, juhtimine:** organisatsioon mõõdab ja juhib samaaegsuse seisundit lähtetaseme suhtes. Jälgitakse võidujooksu tuvastaja ja lõimede puhastaja katvust teenuste lõikes, järjekorra sügavust, lukuooteaega, kogumi küllastust ja tagasilükkamise määra seiratavate mõõdikutena salvestatuna ning koormustestitakse halvenemiskõverat, nii et iga piir on andmetel põhinev võimsusotsus. Samaaegsuse intsidente loendatakse ja nende suundumust jälgitakse, paralleliseeritud koormuste järjestikuseid osi mõõdetakse tegelikult saavutatud kiirenduse suhtes ning uute kavandite jah-või-ei otsused toetuvad sellele tõendile, mitte instinktile.
- **Tase 5, orkestreerimine:** turvaline samaaegsus on iga autori väikseima takistuse tee ning praktikat täiustatakse pidevalt ja see on organisatsioonis lõimitud. Terved veaklassid on konstruktsiooni poolest võimatud, kuumad kohad häälestatakse ainult seal, kus profileerimine seda tõestab, ja deterministlik uuesti mängimine teeb haruldase allesjäänud vea taasesitatavaks. Korrektsus ja auditeeritavus on pidevalt kaitstud omadused, võimsuse piirid kohanevad täheldatud koormusega ja standardid arenevad platvormi ja koormuse nihkudes.

## Arutelumõtted

1. Kui auditeeriksite täna koormatuima teenuse, kui suur osa selle olekust on ühine ja muudetav ning kui palju sellest jagamisest on tõesti vajalik?
2. Mis on meeskonna vaikevastus, kui kahel ülesandel on vaja koordineerida, ja kas eelistaksite, et see oleks muutumatus või sõnumivahetus?
3. Kus teie süsteemis peituvad endiselt piiramata järjekorrad või laeta kogumid ja mis nendega juhtuks järsu kümnekordse liikluspiigi korral?
4. Kas pideva lõimimise käigud sisaldavad võidujooksu tuvastajat või lõimede puhastajat ja millal see viimati midagi enne tootmist tabas?
5. Mis on teie kõige paralleelsema koormuse järjestikune osa ja kas Amdahli seadus piirab tegelikult jahitud kiirendust?
6. Kas teie meeskond suudaks üks-miljonist põimumisvea nõudmisel taasesitada ja mida selleni jõudmiseks vaja oleks?

## Põhijäreldused

- Samaaegsus struktureerib programmi sõltumatute ülesannetena; paralleelsus täidab need korraga. Otsustage enne lõimede lisamist, kumba vajate.
- Ühine muudetav olek on peaaegu iga samaaegsusvea juur; eelistage muutumatust ja sõnumivahetust paljude autorite turvaliste vaikeväärtustena.
- Haarake kõrgema taseme mudelite (aktorid, kanalid, struktureeritud samaaegsus, async/await) järele enne käsitsi kirjutatud lukke, mis on teoorias õiged ja praktikas ohtlikud.
- Mõistke aatomsust, nähtavust ja mälumudelit; kasutage õiget primitiivi, hoidke lukke lühidalt ja kehtestage tupiku, elutupiku ja nälgimise vältimiseks üldine lukustusjärjekord.
- Piirake iga järjekord ja kogum ning rakendage vasturõhku, et piik halveneks sujuvalt, mitte ei jookseks kokku (peatükk 3.3).
- Testige põimumisi sihilikult võidujooksu tuvastajate, pingetestide ja uuesti mängimisega (peatükk 2.15) ning austage paralleliseerimisel Amdahli seadust (peatükk 2.16).
- Suurettevõtetele on see läbilaskevõime ja ennetatud intsidendid; riigiasutustele pikaealiste süsteemide korrektsus ja auditeeritavus.

## Viited ja lisalugemine

- Brian Goetz jt, *Java Concurrency in Practice* (aatomsus, nähtavus, mälumudel ja turvaline avaldamine).
- Herb Sutter, „The Free Lunch Is Over“ (miks tarkvara peab taktsageduse stagneerudes samaaegsuse omaks võtma).
- Leslie Lamport, „Time, Clocks, and the Ordering of Events in a Distributed System“ (järjestamine ja samaaegse arutluse alused).
- C. A. R. Hoare, „Communicating Sequential Processes“ (*Communications of the ACM*, 1978): kanalite taga olev CSP mudel.
- Carl Hewitt, Peter Bishop ja Richard Steiger, „A Universal Modular Actor Formalism for Artificial Intelligence“ (aktorimudeli päritolu).
- Edsger W. Dijkstra, „Cooperating Sequential Processes“ (semaforid, vastastikune välistamine ja tupiku probleem).
- Maurice Herlihy ja Nir Shavit, *The Art of Multiprocessor Programming* (lukud, aatomid ja lukuvabad andmestruktuurid).
- Nathaniel J. Smith, „Notes on Structured Concurrency, or: Go Statement Considered Harmful“ (struktureeritud samaaegsuse põhjendus).
- Martin Kleppmann, *Designing Data-Intensive Applications* (samaaegsus ja järjepidevus seal, kus mälu kohtub hajussüsteemidega).
- Gene M. Amdahl, „Validity of the Single Processor Approach to Achieving Large-Scale Computing Capabilities“ (1967): Amdahli seaduse päritolu.
