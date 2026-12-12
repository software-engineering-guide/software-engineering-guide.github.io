# 1.6 Otsuste kirjed

## Ülevaade ja motivatsioon

**Otsuse kirje** on dokument, mis talletab olulise otsuse koos selle konteksti ja tagajärgedega. Tuntuim vorm on **[arhitektuuriotsuse kirje](https://en.wikipedia.org/wiki/Architectural_decision) (ADR)**, lühike, eelistatult muutumatu märge, mis kirjendab ühe arhitektuuriliselt olulise valiku, selle põhjuse ja sellest tuleneva. Projekti kõigi kirjete kogu on selle **otsuste logi (ADL)** ning nende pidamise distsipliin on osa **arhitektuuriteadmiste haldusest (AKM)**. See peatükk toetub peatüki 1.5 otsustamise ja valitsemise tavadele ning keskendub sellele, kuidas otsuste kirjeid suures mahus kirjutada, hoida ja elus hoida.

Motivatsioon on lihtne ja valus raskel teel õppida. Igal pikaealisel süsteemil on kõige kallim küsimus „miks, taeva pärast, see nii ehitati?“, mida esitavad kuid või aastaid hiljem inimesed, kes ruumis polnud. Kood näitab, *mida* süsteem teeb. Testid näitavad, et see *töötab*. Kuid kumbki ei talleta, *miks* valisite selle tee kaalutud ja kõrvale heidetud alternatiivide asemel. Ilma otsuste kirjeteta aurustub see põhjendus kaadrivoolavusega. Meeskonnad vaidlevad lahendatud küsimusi uuesti, pööravad halbadel põhjustel tagasi häid otsuseid või hoiavad hirmust halbu. Otsuse kirje on odav kiri tulevikku, mis säilitab põhjenduse.

Suurte meeskondade jaoks on see sama palju koordineerimise tööriist kui mäluabi. Suurettevõtted juhivad kümneid meeskondi, kes teevad kattuvaid valikuid. Ühine otsuste logi muudab ühe meeskonna vaevaga saadud põhjenduse korduvkasutatavaks varaks ning väldib lahknevaid, kokkusobimatuid otsuseid. Riigiasutustes ja reguleeritud keskkondades on otsuste kirjed peaaegu kohustuslikud. Audiitorid, järelevalveorganid ja järgnevad lepinglased vajavad kõik jälgitavat põhjendust, mis seob arhitektuuriliselt olulised nõuded nende suhtes tehtud valikutega. Hästi peetud otsuste logi on sageli vahe süsteemi vahel, mida saate kinnitada ja auditeerida, ning süsteemi vahel, mida ei saa.

## Põhiprintsiibid

- **Kirjendage *miks*, mitte ainult *mida*.** Kontekst ja kõrvale heidetud alternatiivid on asja mõte.
- **Üks otsus kirje kohta.** Hoidke iga kirje konkreetne ja iseseisev.
- **Väike ja kerge lööb põhjalikku ja kasutamata.** Olemasolev üheleheküljeline kirje lööb aruannet, mida kunagi ei kirjutata.
- **Pange kõigele ajatempel.** Kulud, piirangud ja tarnijad muutuvad; dateerige iga väide.
- **Eelistage pragmaatiliselt elavat logi.** Muutumatus on ideaal; praktikas täiendage dateeritud märkustega.
- **Sõnad lühendite asemel.** „Otsused“ kutsub rohkem panustama kui „ADR-id“.
- **Tehke otsused leitavaks ja võimalusel testitavaks.** Tooge õige kirje õigel hetkel esile; kindlustage see sobivusfunktsioonidega.

## Soovitused

### Talletage hädavajalik struktuur

Heal otsuse kirjel on mõni hädavajalik osa. Kohandage tuntud malli, mitte ärge leiutage uut:

- **Pealkiri:** lühike olevikuvormis käskiv fraas („Kasuta pearaamatu jaoks [PostgreSQL](https://en.wikipedia.org/wiki/PostgreSQL)-i“).
- **Staatus:** pakutud, vastu võetud, asendatud, aegunud.
- **Kontekst:** olukord, mõjurid, äriprioriteedid ja piirangud, mis teevad otsuse vajalikuks; lisage arhitektuuriliselt oluline nõue, mida see käsitleb.
- **Otsus:** tehtud valik, öeldud selgelt.
- **Tagajärjed:** mis muutub lihtsamaks ja mis raskemaks, vallandunud järgotsused ja aktsepteeritud riskid.

Levinud mallid on Michael Nygardi oma (lihtne ja laialt kasutatud), Tyree ja Akermani oma (põhjalikum, kaalutud alternatiividega), MADR (Markdown Any Decision Records, tugev valikute ning nende plusside ja miinuste osas) ja Y-laused (ühelauseline struktureeritud vorm). Standardige organisatsiooni kohta üks, et kirjed oleksid võrreldavad. Kopeeritava malli leiate peatükist 12.3.

### Kirjutage konkreetsed, dateeritud ja peaaegu muutumatud kirjed

Hoidke iga kirje täpselt ühe otsuse kohta. Pange üksikutele väidetele ajatempel, eriti kõigele, mis triivib: hinnad, skaleerimisnumbrid, tarnija võimekused, litsentsitingimused. Teoorias peaks kirje olema muutumatu. Kui otsus muutub, kirjutate *uue* kirje, mis asendab vana, säilitades ajaloo. Praktikas leiavad paljud meeskonnad, et paremini toimib **elava dokumendi** lähenemine: lisage uus teave olemasolevasse kirjesse kuupäevatempli ja märkusega, et see saabus pärast otsust. Mõlemad on õigustatud. Muutumatu stiil on auditijälgede jaoks tugevam; elav stiil sobib paremini meeskonna igapäevateadmiseks. Valige teadlikult ja olge järjepidev.

### Hoidke kirjed seal, kus töö toimub

Pange otsuste kirjed [versioonihaldusse](https://en.wikipedia.org/wiki/Version_control) koodi kõrvale: [Markdown](https://en.wikipedia.org/wiki/Markdown)-failide kataloog `decisions/` (või `adr/`), üks fail otsuse kohta, nimetatud väiketähelise, sidekriipsudega eraldatud käskiva verbifraasina (`choose-database.md`, `format-timestamps.md`). Nii saate ajaloo, ülevaatuse ja võrdlemise tasuta ning põhjendus püsib selle kõrval, mida see seletab. Kui meeskond eelistab [vikisid](https://en.wikipedia.org/wiki/Wiki), Google Docsi või Jira-laadset jälgimissüsteemi, kasutage neid. Tööriist loeb palju vähem kui harjumus. Kerge käsurea tööriist (näiteks `adr-tools`) võib kirjeid luua ja indekseerida.

### Nimetage need „otsusteks“ ja laiendage arhitektuurist kaugemale

Paljude meeskondade praktiline tähelepanek: silt loeb. Mõned arendajad ja juhid tõrguvad sõna „arhitektuur“ peale ning „kirje“ võib kõlada tagantjärele paberitööna. Kataloogi nimetamine lihtsalt „otsusteks“ lülitab sageli ümber lüliti. Meeskonnad hakkavad kirjendama tarnijavalikuid, planeerimisotsuseid, ajakavaotsuseid, andme- ja vastavusotsuseid, kõike sama malliga. Inimesed õpivad sõnadest kiiremini kui lühenditest ja panustavad rohkem, kui raamistus on „aita tulevastel meeskonnakaaslastel mõelda“, mitte „esita kohustuslik vorm“.

### Määratlege elutsükkel ja valitsemine

Otsuste kirjete skaleerimiseks leppige kokku ümbritsevas protsessis (siin kohtub peatüki 1.5 valitsemine praktikaga):

- **Kes võib kirje algatada ja mis seda õigustab:** tavaliselt iga asjatundlik panustaja; looge kirje, kui tulevased arendajad vajavad *miks*-vastust, ning jätke see vahele madala riskiga, iseseisvate või juba dokumenteeritud valikute puhul.
- **Elutsükkel:** lihtne voog, näiteks *algatamine → uurimine → hindamine → teostamine → hooldamine → lõpetamine*, koos üleminekukriteeriumidega etappide vahel (probleem sõnastatud, alternatiivid kaalutud, kompromissid dokumenteeritud, huvipooltega konsulteeritud).
- **Rollid:** ettepaneku tegija, uurija, ülevaataja, kinnitaja ja vastutav hooldaja, kes vaatab kirje perioodiliselt üle (vähemalt kord aastas) ja juhib lõplikku lõpetamist.
- **Valitsemine:** kuidas toimivad konsensus, konflikt, eskaleerimine ja veto ning millised on vastavuspiirangud. Toetuge põhimõtetele nagu *kalduvus tegutsemisele* ja *[eriarvamus, kuid pühendumine](https://en.wikipedia.org/wiki/Disagree_and_commit)* ning jätke raskem protsess pöördumatutele, suure mõjuraadiusega („ühesuunalise ukse“) otsustele.

### Tehke otsused testitavaks ja leitavaks

Otsuse kirje *dokumenteerib* otsuse; **sobivusfunktsioon** *kindlustab* selle: automaatne kontroll, mida käitatakse [pideva integratsiooni](https://en.wikipedia.org/wiki/Continuous_integration) (CI) käigus ja mis kontrollib, kas otsus kehtib endiselt („kõik olekumuutused peavad väljastama sündmusi“, „ükski moodul ei tohi importida üle nende piiride“, kasutades tööriistu nagu ArchUnit). See muudab valitsemise perioodilisest käsitsi ülevaatusest pidevaks ja skaleeruvaks jõustamiseks, mis on eriti väärtuslik regulatiivsete ja auditieesmärkide jaoks (peatükid 3.1, 4.6, 8.5). Seejärel tooge *õige* kirje esile *õigel* hetkel. Tööriist, mis lisab asjakohased otsused tõmbetaotlusele, kui arendaja puudutab nendega reguleeritud koodi, lööb lootust, et inimesed loevad dokumentide kausta.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused |
|---|---|---|
| **Kerged ADR-id (Nygard/MADR)** | Kiire kirjutada, kirjutatakse päriselt; vähe tseremooniat | Vähem rangust suure panusega vaieldud otsustes |
| **Rasked mallid (Tyree-Akerman)** | Kaalutud alternatiivid; tugev suurte ja kulukate valikute puhul | Aeglasem; võib heidutada rutiinset kirjendamist |
| **Muutumatu + asendamine** | Puhas auditijälg; ajalugu säilib | Rohkem kirjeid; lugeja peab ahelaid jälgima |
| **Elav dokument (dateeritud täiendused)** | Üks ajakohane tõeallikas; lihtne hooldada | Nõrgem auditilugu; vaiksete muudatuste risk |
| **Markdown hoidlas** | Versioonitud, ülevaadatav, koodi kõrval | Mittearendajatele vähem sõbralik |
| **Viki / dokumenditööriist** | Kõigile rollidele kättesaadav | Nõrgem ajalugu ja ülevaatus; triivib koodist eemale |

Põhiline pinge on **rangus kasutuselevõtu vastu**. Kõige rangem süsteem, mida keegi ei kasuta, ei talleta midagi. Kõige kergem süsteem, mida kasutavad kõik, kogub väärtust. Eelistage vaikimisi kergust ja jätke raskem protsess vähestele kallitele ja raskesti pööratavatele otsustele.

## Küsimused meeskonnaga arutamiseks

1. **Kuidas õige otsuse kirje jõuab arendajani hetkel, mil ta puudutab sellega reguleeritud koodi, selle asemel et seista kaustas, mida keegi ei ava?** Ainult kirjutamiseks mõeldud logi talletab põhjendusi, mis ei muuda kunagi käitumist, ja see on otsuste kirjete kõige levinum läbikukkumisviis: need on olemas ja keegi ei loe neid, kui see loeb. Kaalul on pingutus, sest kirjete automaatne esiletoomine (nende lisamine tõmbetaotlusele, kui keegi muudab reguleeritud koodi) nõuab tööriistainvesteeringut, mida viki või dokumentide kaust ei nõua. Tooge arutelule tõendid: kui keegi hiljuti pööras tagasi või vaidles uuesti lahendatud küsimust, kas asjakohane kirje oli sel hetkel leitav või maetud? Kümneid meeskondi juhtivas suurorganisatsioonis muudab just leitavus ühe meeskonna vaevaga saadud põhjenduse privaatarhiivist korduvkasutatavaks varaks. Otsustage, kas hoida kirjeid versioonihalduses koodi kõrval ja ühendada need tõmbetaotluse voogu, nii et kirje ilmub seal, kus töö toimub.

2. **Kes on iga kirje vastutav hooldaja ja mis hoiab teie logi mandumast enesekindlaks valeinfoks?** Otsuste logi ohtlik läbikukkumisviis pole tühi kaust, vaid kaust täis kirjeid, mille kulud, tarnija võimekused ja piirangud aegusid aastaid tagasi vaikselt. Igal kirjel peab olema vastutav omanik, kes vaatab selle regulaarselt üle (vähemalt kord aastas) ja juhib asendamist või lõpetamist, muidu mädaneb logi folklooriks, mida inimesed valikuliselt tsiteerivad ja vähe usaldavad. Tooge tõendid: kui paljud teie kirjed on dateerimata, kui paljud kirjeldavad vahepeal muutunud tarnijat või hinda ja millal igaüht viimati üle vaadati. Riigiasutustes ja reguleeritud keskkondades on see teravam, sest just muutumatule ja asendatud ahelale toetuvad audiitorid ja järgnevad lepinglased jälgitava põhjenduse leidmiseks. Otsustage elutsükkel selgelt, pange triivivatele väidetele ajatempel ja määrake hooldajad, et logi püsiks elava varana, mitte surnuaiana.

3. **Kas standardida üks mall kõigile meeskondadele ja kui palju rangust teie suurima panusega otsused tegelikult vajavad?** Võrreldavus on päris kasu: kui iga meeskond kasutab sama kuju (Nygard, MADR või sarnane), saab uus meeskond leida kolm varasemat kirjet ja võtta põhjenduse omaks pärastlõunaga, mitte kuuajalise vaidlusega. Põhiline pinge on rangus kasutuselevõtu vastu, sest kõige raskem mall, mida keegi ei kasuta, ei talleta midagi, kõige kergem, mida kasutavad kõik, kogub aga väärtust. Tooge tõendid: kas kirjeid tegelikult kirjutatakse ja eraldi, kas mõni suur, vaieldud ja kallis otsus on jäänud alaanalüüsituks, sest kerge vorm jättis alternatiivide kaalumise vahele? Meeskondadevahelisi kattuvaid valikuid koordineerivates suurettevõtetes väldib ühine mall ja otsitav indeks lahknevaid, kokkusobimatuid otsuseid. Eelistage tavajuhul vaikimisi kergust ja leppige ette kokku, millised ühesuunalise ukse otsused väärivad raskemat vormi kaalutud alternatiividega.

4. **Mis tegelikult õigustab otsuse kirje loomist ja kellel on õigus öelda, et valik seda ei vaja?** Liiga kõrge lävi korral aurustub tagajärjekate valikute põhjendus; liiga madala korral täitub logi pisiasjadega, mis matavad kirjed, mida inimesed tõesti vajavad. Suure organisatsiooni jaoks tähendab ebaselge lävi, et iga meeskond improviseerib omaenda, nii et katvus on ebaühtlane ja keegi ei saa usaldada, et puuduv kirje tähendab ebaolulist otsust. Tooge arutelule käputäis hiljutisi otsuseid, mis kirjendati, kuid ei pidanud, ja valusaid, mis jäid kirjendamata ja maksid hiljem uuesti avastamise. Leppige kokku lihtne test, näiteks kirjendada alati, kui tulevane arendaja vajab *miks*-vastust, ning jätta vahele madala riskiga, iseseisvad või juba dokumenteeritud valikud. Reguleeritud ja riigi keskkondades arvutus nihkub, sest auditikohustus võib nõuda kirjet iga arhitektuuriliselt olulise nõude kohta, olenemata sellest, kas meeskond peab seda kirjutamisväärseks, seega nimetage ette, millised otsused on vaieldamatud.

5. **Kas teie kirjed on otsustamise hetkel talletatud päris põhjendused või tagantjärele kohustuse täitmiseks kirjutatud paberitöö?** Pileti sulgemiseks tagantjärele koostatud kirje kipub valitud variandi valgeks pesema ja jätab vaikselt välja tegelikult kaalutud alternatiivid, mis on just see teave, mida tulevane lugeja kõige rohkem vajab. Vastusurve on päris: *miks*-vastuse kirjapanek enne otsust või selle ajal tundub aeglasem kui tarnimine ja kõrvale heidetud teede kirjalik tunnistamine nõuab psühholoogilist turvalisust, mida mõnel meeskonnal pole. Tooge lauale valim hiljutisi kirjeid ja küsige ausalt, kas kontekst ja kõrvale heidetud alternatiivid kõlavad päris kaalumisena või tagantjärele õigustusena. Suure meeskonna jaoks on õõnsad kirjed halvemad kui puuduvad, sest need õpetavad inimestele, et logi ei saa usaldada. Suurettevõtte ja riigi auditis on see vahe terav: järelevalveorganid ja järgnevad lepinglased sõltuvad põhjendusest, mis peegeldab tegelikult kaalutut, ja teatrina kõlav kirje õõnestab seda kindlust, mida logi peaks pakkuma.

6. **Milliseid suurima panusega otsuseid saate kindlustada automaatse sobivusfunktsiooniga, selle asemel et loota, et perioodiline käsitsi ülevaatus rikkumise kinni püüab?** Otsuse kirje dokumenteerib valiku, kuid ainult pidevas integratsioonis käitatav automaatne kontroll hoiab seda vaikselt erodeerumast, kui kümned arendajad aastate jooksul koodi puudutavad. Kompromiss on investeering, sest sobivusfunktsioonide kirjutamine ja hooldamine (näiteks ArchUnitiga) maksab inseneritööaega ning paljud otsused, eriti protsessi- või tarnijavalikud, pole üldse mehaaniliselt testitavad. Tooge tõendid: milliseid piiriotsuseid (moodulite sõltuvused, sündmuste väljastamine, andmetele ligipääsu reeglid) on vaikselt rikutud ja avastatud alles hilja ülevaatuses või tootmises. Paljude meeskondadega suurettevõttes muudavad sobivusfunktsioonid valitsemise kesksest pudelikaelast pidevaks jõustamiseks, mis skaleerub kedagi aeglustamata. Reguleeritud ja riigi keskkondades on automaatne ja alati töötav kontroll palju tugevam auditi tõend kui allkiri ülevaatusel, sest see tõestab, et otsus kehtib täna, mitte seda, et keegi selle kunagi kinnitas.

## Sektori vaade

**Idufirma.** Hoidke see harjumus ja mitte midagi muud: peahoidlas kaust `decisions/` ja kaheosaline märge (kontekst ja valik) iga kord, kui teete otsuse, mida teie tulevane mina küsimärgi alla seab. Jätke elutsükkel, rollid ja kinnitajad täielikult vahele, sest protsess, mida te ei suuda pidada, on protsess, mille hülgate. Üksainus kirje, mis säästab esimest palgatud inimest küsimast, miks süsteem on nii ehitatud, tasub juba kogu tava.

**Väikeettevõte.** Kui eraldi arhitekti pole ja aega on vähe, pange kirjed sinna, kus meeskond juba töötab, olgu see viki, jagatud dokument või hoidla, selle asemel et osta eraldi tööriista. Harjumus loeb palju rohkem kui tööriist, seega alandage künnist: nimetage kataloog `decisions`, mitte `adr`, ning talletage tarnija ja „ehita või osta“ valikud samas hingetõmbes tehniliste otsustega. Kui toetute välistele lepinglastele, on lühike dateeritud kirje sellest, miks valisite tarnija või platvormi, odav kindlustus lukustumise vastu valikusse, mida keegi hiljem seletada ei oska.

**Suurettevõte.** Töö seisneb koordineerimises paljude meeskondade vahel: standardige üks mall, avaldage otsitav meeskondadevaheline indeks ja toetage olulisi piiriotsuseid sobivusfunktsioonidega, nii et rikkumised lõhuvad ehituse, mitte ei oota ülevaatust. Määrake igale kirjele vastutav hooldaja ülevaatusrütmiga, et logi püsiks elava varana, mitte ei manduks folklooriks. Hästi tehtuna muutub ühe meeskonna põhjendus raske valiku kohta varaks, mille järgmine meeskond võtab omaks pärastlõunaga, selle asemel et uuesti vaielda.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus muudavad otsuste kirjed peaaegu kohustuslikuks. Nõudke muutumatut ja asendatavat kirjet iga arhitektuuriliselt olulise nõude kohta, millest igaüks seob valiku mandaadi või vastavusmeetmega, mida see täidab, et järelevalveorganid leiaksid jälgitava põhjenduse, mitte rekonstruktsiooni. Kuna avalikud süsteemid kestavad mitu aastat ja mitu tarnijat, on hästi peetud logi sageli see, mis laseb järgneval lepinglasel mõista, miks süsteem on selline, nagu on, ja jätkata tööd lahendatud küsimusi uuesti vaidlemata.

## Näited

**Idufirma.** Viie inimesega idufirma lisab peahoidlasse lihtsa kausta `decisions/` koos kaheosalise märkega (kontekst ja valik), kui keegi teeb otsuse, mida nende tulevased minad küsimärgi alla seavad. Elutsüklit, rolle ega kinnitajaid pole: ainult harjumus kirjutada *miks* koodi kõrvale. Kui esimene uus töötaja liitub kuus kuud hiljem, loeb ta kogu kausta tunniga läbi ja lõpetab küsimise „miks see nii on ehitatud?“. Kerge logi maksab kirje kohta minuteid ja säästab neid uuesti avastamise maksust, mis hammustab ammu enne meeskonna suureks kasvamist.

**Suurettevõte.** 30 insenerimeeskonnaga jaemüüja standardib MADR-vormingus kirjed igas hoidlas ja otsitava keskse indeksi. Kui uus meeskond seisab küsimuse „[monohoidla](https://en.wikipedia.org/wiki/Monorepo) või mitu hoidlat“ ees, leiavad nad kolm varasemat kirjet konteksti ja tagajärgedega ning võtavad põhjenduse omaks pärastlõunaga, mitte kuuajalise vaidlusega. Olulisi piiriotsuseid (teenuste omandiõigus, andmetele ligipääsu reeglid) toetavad ArchUniti sobivusfunktsioonid, nii et rikkumised lõhuvad ehituse, mitte ei jää ülevaatuses kinni. See on valitsemine, mis skaleerub ilma keskse pudelikaelata.

**Riigisektor.** Toetuste süsteemi moderniseeriv amet nõuab ADR-i iga arhitektuuriliselt olulise nõude kohta, millest igaüks seob otsuse mandaadi või vastavusmeetmega, mida see täidab (ligipääsetavus, andmete asukoht, auditeeritavus). Kirjed on muutumatud ja asendatavad, andes jälgitava logi, mis rahuldab järelevalve ülevaatust. Otsustavalt laseb see ka järgneval lepinglasel mõista, *miks* süsteem on nii kujundatud, säilitades järjepidevuse avalikele programmidele tüüpiliste mitmeaastaste ja mitme tarnijaga elutsüklite jooksul (peatükid 4.6, 10.4).

## Ärikaalutlused: motivatsioon, ROI ja TCO

Otsuse kirje kirjutamine maksab minuteid ja ülevaatus veel mõne. Tasuks on välditud *uuesti otsustamise* kulu ja välditud *vale tagasipööramise* kulu, mis on pikaealistel süsteemidel mõlemad suured ja korduvad. Iga kord, kui meeskond vaidleb lahendatud küsimuse uuesti või pöörab tagasi mõistliku valiku, sest keegi ei mäletanud selle taga olnud piirangut, makstakse vaneminseneri ajaga ja sageli intsidendiga. Otsuste logi muudab selle korduva maksu ühekordseks kirjutamiseks.

**Omamise kogukulu** seisukohalt on otsuste kirjed ühed kõige mõjusamad dokumendid, mida saab pidada, sest need sihivad kaadrivoolavusele kõige tundlikumat vara: põhjendusi. Sisseelamine on kiirem (uued töötajad loevad *miks*-vastuseid, mitte ainult koodi). Moderniseerimine on turvalisem (peatükk 3.6: saate eristada olulisi otsuseid juhuslikest). Auditid on odavamad (tõendid on juba olemas). Nende *mitte* pidamise kulu on igal armatuurlaual nähtamatu ja kasvab vaikselt iga lahkumisega. Juhtkonnale põhjendamiseks osutage hiljutisele kallile uuesti avastamisele või intsidendi põhjustanud tagasipööratud otsusele ja märkige, et parandus ei maksa kehtestada peaaegu midagi.

## Antimustrid ja lõksud

- **Kirjendada *mida* ilma *miks*-ita:** konteksti ja kõrvale heidetud alternatiivide väljajätmine, mis ongi asja mõte.
- **Tagantjärele paberitöö:** kirjed, mis on kirjutatud kohustuse täitmiseks, mitte mõtlemiseks; need kõlavad õõnsalt ja keegi neid ei usalda.
- **Mitme otsuse megadokumendid:** üks hiigellehekülg, milles keegi ei oska orienteeruda ega seda puhtalt asendada.
- **Dateerimata väited:** kunagi kehtinud kulud ja piirangud, esitatud ajatutena.
- **Vaiksed muudatused:** otsuse ajaloo muutmine dateeritud märketa, mis hävitab auditijälje.
- **Ainult kirjutamiseks logid:** kirjed, mida luuakse, kuid ei tooda kunagi esile hetkel, mil need on asjakohased, nii et need ei mõjuta käitumist.
- **Lühendiväravavalve:** „ADR“-ile ja „arhitektuurile“ kinni jäämine, mis heidutab panustamast.
- **Elutsükli puudumine:** kirjed, mida kunagi ei vaadata üle, ei asendata ega lõpetata ja mis manduvad valeinfoks.

## Küpsusmudel

- **Tase 1 (algatamine):** otsused elavad inimeste peades, vestluslõimedes ja commit'i sõnumites; talletamine on reaktiivne ja juhuslik ning põhjendused kaovad kaadrivoolavusega rutiinselt.
- **Tase 2 (arendamine):** mõned meeskonnad peavad kirjeid eri vormingutes ja mallides, kui keegi juhtub meeles pidama; tava on meeskondades ebajärjekindel, ühist logi, nimetamist ega protsessi pole.
- **Tase 3 (standardimine):** üks mall, hoidlas hoidmine ning määratletud elutsükkel ja valitsemine (loomise ja vahelejätmise kriteeriumid, rollid, ülevaatusrütm) on dokumenteeritud ja rakendatud järjepidevalt kogu organisatsioonis; kirjeid vaadatakse üle ja asendatakse, mitte ei muudeta vaikselt.
- **Tase 4 (juhtimine):** otsuste logi mõõdetakse lähtetaseme suhtes: katvus (arhitektuuriliselt oluliste otsuste osa, millel on kirje), värskus (rütmi sees üle vaadatud kirjete osa ning dateerimata või aegunud väidete arv) ja leitavus (kui sageli asjakohane kirje tegelikult jõudis arendajani, kes muutis reguleeritud koodi). Vastutavad hooldajad tegutsevad nende mõõdikute põhjal, asendades aegunud kirjeid ja sulgedes katvuslünki tõendite, mitte anekdootide alusel.
- **Tase 5 (orkestreerimine):** otsitav meeskondadevaheline otsuste logi on lõimitud igapäevatöösse: asjakohased kirjed ilmuvad automaatselt muudatustel, mida need reguleerivad, olulisi otsuseid kindlustavad pidevas integratsioonis sobivusfunktsioonid ning logi toidab elava varana sisseelamist, moderniseerimist ja auditit. Organisatsioon täiustab pidevalt tava ennast, lõpetades, asendades ja ümber piiritledes kirjeid süsteemi ja piirangute muutudes ning tasakaalustades ranguse investeeringut otsuste portfelli kasvades.

## Arutelumõtted

1. Milline oli viimane otsus, mille meeskond tagasi pööras või uuesti vaidles, sest keegi ei mäletanud algseid põhjendusi?
2. Kas kataloogi `adr/` nimetamine `decisions/`-ks muudaks, kes panustab ja mida kirjendatakse?
3. Milliseid teie kriitilisi otsuseid saaks täna kindlustada automaatse sobivusfunktsiooniga?
4. Muutumatu ja asendatav või elav dokument: kumb sobib teie auditikohustuste ja kultuuriga ning miks?
5. Kuidas uus töötaja (või järgnev lepinglane) praegu avastaks, *miks* teie süsteem on nii kujundatud?
6. Mis õigustab teie meeskonnas otsuse kirje loomist ja mis õigustab *mitte* luua?

## Põhijäreldused

- Otsuse kirje talletab ühe olulise otsuse koos **konteksti ja tagajärgedega**: *miks*, mitte ainult *mida*.
- Hoidke kirjed **konkreetsed, ajatempliga ja kerged**; standardige üks mall (Nygard, MADR või sarnane).
- Hoidke neid **versioonihalduses koodi kõrval**; kaaluge nende nimetamist „otsusteks“, et panustajate ringi laiendada.
- Määratlege **elutsükkel ja valitsemine** (loomise ja vahelejätmise kriteeriumid, rollid, ülevaatusrütm); jätke raske protsess ühesuunalise ukse otsustele.
- Tehke otsused muutmise hetkel **leitavaks** ja võimalusel sobivusfunktsioonidega **testitavaks**.
- Tasuvus on välditud uuesti avastamise ja vale tagasipööramise kulu; TCO argument on tugevaim seal, kus voolavus, moderniseerimine ja audit loevad kõige rohkem. Vaadake peatükki 1.5 (otsustamine ja valitsemine) ning peatükki 3.1 (arhitektuuri alused).

## Viited ja lisalugemine

- Michael Nygard, „Documenting Architecture Decisions“ (2011): alusepanev kerge ADR.
- MADR: Markdown Any Decision Records projekt (adr.github.io/madr).
- Jeff Tyree ja Art Akerman, „Architecture Decisions: Demystifying Architecture“ (*IEEE Software*, 2005).
- Olaf Zimmermann, „Y-Statements“ ja „Architectural Decision Making“ (ozimmer.ch).
- Joel Parker Henderson, *Architecture Decision Record (ADR)*: mallid, näited ja meeskonnatöö juhised (github.com/joelparkerhenderson/architecture-decision-record).
- ThoughtWorks Technology Radar: „Lightweight Architecture Decision Records“.
- Neal Ford, Rebecca Parsons, Patrick Kua, Pramod Sadalage, *Building Evolutionary Architectures* (sobivusfunktsioonid).
- AWS Prescriptive Guidance, „ADR process“; Red Hat, „Why you should use ADRs“.
- Wikipedia, „Architectural decision“ ja „Architecturally significant requirements“.
