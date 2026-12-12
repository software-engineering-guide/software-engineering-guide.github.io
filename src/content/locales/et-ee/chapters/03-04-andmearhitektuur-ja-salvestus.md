# 3.4 Andmearhitektuur ja -salvestus

## Ülevaade ja motivatsioon

Andmed elavad koodist kauem. Rakendusi kirjutatakse ümber iga paari aasta tagant, kuid nende hallatavad andmed (kliendikirjed, finantspearaamatud, toetuste ajalugu, terviseandmed) säilivad aastakümneid. Need on sageli organisatsiooni kõige väärtuslikum ja kõige tugevamini reguleeritud vara. Andmearhitektuur on distsipliin, mis otsustab, kuidas neid andmeid modelleeritakse, kus neid salvestatakse, kuidas neid järjepidevana hoitakse, kuidas need arenevad ja kuidas neid mahus piisavalt kiiresti serveeritakse. Suurele organisatsioonile on need otsused fundamentaalsed. Teie salvestusmootorite ja andmemudelite valik piirab, mida äri teha saab, kui kiiresti liikuda ja kui palju see maksab, kogu süsteemi eluea jooksul.

Panused on suurimad ettevõtetes ja riigiasutustes mahu, pikaealisuse ja regulatsiooni tõttu. Panga tehingumälu ei tohi kunagi kaotada ega topeltarvestada ühtki senti. Riigiregister peab säilitama kirjeid seadusega ettenähtud perioodid ja tõestama nende terviklikkust audiitoritele. Tervisesüsteem peab jõustama peeneteralise ligipääsu ja asukoha reegleid. Samal ajal teenindavad need organisatsioonid tohutuid lugemis- ja kirjutamismahte ning ei saa endale lubada, et iga päring tabaks ühte [relatsioonilist andmebaasi](https://en.wikipedia.org/wiki/Relational_database). Seega peab andmearhitektuur ühitama korrektsuse ja püsivuse jõudluse ja mastaabiga ning tegema seda, kui skeem muutub pidevalt uute mandaatide täitmiseks.

See peatükk käsitleb peamisi salvestusparadigmasid ja millal igaüht kasutada, [mitmekeelse püsivuse](https://en.wikipedia.org/wiki/Polyglot_persistence) distsipliini, andmete modelleerimist ning sageli alahinnatud skeemi arengu ja migratsiooni probleemi, [vahemälu](https://en.wikipedia.org/wiki/Cache_(computing)) ja [CDN-e](https://en.wikipedia.org/wiki/Content_delivery_network) (sisuedastusvõrgud) koos kurikuulsalt raske tühistamisprobleemiga ning seda, kuidas tehingud, lukustamine ja samaaegsus käituvad, kui need mahu piirini suruda. Punane niit on lihtne: universaalset andmebaasi pole. On kompromissid ning hea andmearhitektuur tähendab nende teadlikku valimist, ühe töökoormuse kaupa.

## Põhiprintsiibid

- **Modelleerige andmed vastavalt juurdepääsumustritele, mitte vastupidi.** Kavandage salvestus selle järgi, kuidas andmeid loetakse ja kirjutatakse, mitte abstraktse „õige“ mudeli ümber.
- **Pole ühte andmebaasi, mis valitseks kõiki.** Erinevad töökoormused tahavad erinevaid mootoreid; mitmekeelne püsivus on mahus normaalne.
- **Registrisüsteemide puhul korrektsus kõigepealt.** Autoriteetsete andmete puhul on püsivus ja järjepidevus läbirääkimatud; optimeerige jõudlust nende ümber, mitte nende arvelt.
- **Skeem muutub, seega plaanige selleks.** Migratsioonid on esmaklassiline pidev inseneritegevus, mitte ühekordne.
- **Omage oma andmeid teenusepiiri taga.** Iga piiritletud kontekst (iseseisev valdkonnamudel oma selge piiriga) omab oma andmeid; andmebaasi jagamine seob meeskonnad ja hävitab autonoomia.
- **Vahemälu on korrektsuse probleem, mis on maskeeritud jõudluse võiduks.** Iga vahemälu toob sisse aegumise ja tühistamise riski; käsitlege seda teadlikult.
- **Denormaliseerimine on vahetus, mitte patt.** Andmete dubleerimine lugemisjõudluse nimel on õigustatud, kui omate järjepidevuse tagajärgi.
- **Järjepidevus ja mastaap on vastuolus.** Mida tugevam on tehinguline garantii, seda raskem on seda hajutada; ostke ainult seda, mida töökoormus vajab.

## Soovitused

### Valige salvestusparadigma töökoormuse järgi

Sobitage iga töökoormus selle jaoks sobiva mudeliga. **Relatsioonilised** andmebaasid annavad tugeva järjepidevuse, liited ja küpsed tehingud; need on vaikevalik registrisüsteemidele ja kõigele keerukate terviklikkusreeglitega. **[Dokumendi](https://en.wikipedia.org/wiki/Document-oriented_database)**hoidlad sobivad hierarhilistele, skeemipaindlikele andmetele, mida loetakse tervikuna (terve tellimus, terve profiil). **[Võti-väärtus](https://en.wikipedia.org/wiki/Key-value_database)** hoidlad annavad äärmise kiiruse lihtsatele otsingutele (sessioonid, funktsioonilipud, vahemälud). **[Graaf](https://en.wikipedia.org/wiki/Graph_database)**andmebaasid on suurepärased seal, kus seosed on päring (pettusevõrgustikud, organisatsiooniskeemid, õigused, tarneahelad). **[Veerg](https://en.wikipedia.org/wiki/Column-oriented_DBMS)**hoidlad käitavad analüütilisi päringuid, mis skaneerivad vähe veerge miljardite ridade üle (andmeladud, aruandlus). **[Ajarea](https://en.wikipedia.org/wiki/Time_series_database)**andmebaasid optimeerivad lisamisraskeid ajatembeldatud andmeid (mõõdikud, telemeetria, [asjade interneti](https://en.wikipedia.org/wiki/Internet_of_things) (IoT) andurid, turuandmed). Pange vastu kiusatusele sundida üht mootorit tegema iga tööd. Relatsioonilise andmebaasi kasutamine järjekorrana või dokumendihoidla pearaamatuna kutsub esile valu.

### Võtke mitmekeelne püsivus kasutusele teadlikult

Suured süsteemid kasutavad õigustatult mitut hoidlat: relatsiooniline registrisüsteem, otsinguindeks, vahemälu, analüütikaladu ja võib-olla graaf- või ajareamootor. See on **mitmekeelne püsivus** ja see on õige muster, kui töökoormused tõesti erinevad. Kulu on operatiivne, sest teil on nüüd rohkem mootoreid käitada, turvata, varundada ja mehitada. Hallake seda kulu, käsitledes iga hoidlat teenuse omana, standardides operatiivseid tööriistu ja hoides tehnoloogiate arvu nendeni, mis oma koha välja teenivad. Olge ettevaatlik uue andmebaasi kasutuselevõtuga iga väikese vajaduse jaoks. Igaüks on püsiv operatiivne kohustus.

### Modelleerige andmeid ja käsitlege skeemi arengut pidevana

Investeerige registrisüsteemide puhul eelnevalt andmete modelleerimisse. Normaliseerige terviklikkuse kaitseks, seejärel denormaliseerige valikuliselt tõestatud lugemise kuumade kohtade jaoks. Olenemata mudelist **skeem areneb igavesti**, seega tehke migratsioonid turvaliseks ja rutiinseks. Kasutage versioonitud, automatiseeritud, ainult edasisuunalisi migratsiooniskripte, mis on lähtekoodihoidlas ja rakendatud juurutustorustiku kaudu. Suurte tabelite katkestuseta muudatuste puhul kasutage **laienda-ahenda (paralleelmuudatuse)** mustrit: lisage uus veerg või tabel, täitke tagantjärele ja kirjutage kahekordselt, migreerige lugejad, seejärel eemaldage vana kuju. Mitte kunagi üksainus katkestav alter. Tehke skeemimuudatused juurutuste vahel tagasiühilduvaks, et vana ja uus kood töötaksid samal ajal. Sündmuspõhistes või sõnumipõhistes süsteemides versioonige oma sündmuste ja sõnumite skeeme selgesõnaliselt ning toetage vanade sündmuste üleviimist (nende teisendamist lugemisel praegusele skeemile).

### Kavandage vahemälu ja tühistamine avatud silmil

Vahemälu ja CDN-id on suurima mõjuga jõudlustööriistad. CDN serveerib staatilist ja vahemällu salvestatavat sisu kasutajate lähedalt servast ning rakenduse vahemälud säästavad andmebaasi korduvatest lugemistest. Kuid raske osa on tühistamine: teadmine, millal vahemällu salvestatud andmed on aegunud. Valige strateegia juhtumi kaupa. Kasutage ajapõhist aegumist (TTL) seal, kus kerge aegumine on vastuvõetav ja lihtsaim. Kasutage selgesõnalist tühistamist või läbikirjutust seal, kus värskus loeb. Kasutage kõrvalvahemälu (cache-aside), kus rakendus haldab täitmist. Seadke TTL-id teadlikult, kaitske end **vahemälu tormide** (palju kliente taastab korraga sama aegunud kirje) vastu lukustamise või päringute koondamisega ja ennetage **kitsendavat karja** külmades vahemäludes. Ärge kunagi salvestage vahemällu andmeid, mille aegumine võib põhjustada korrektsuse või vastavuse rikke (õigused, saldod, nõusolek), ilma selgesõnalise testitud tühistamisteeta. Käsitlege vahemälu võtmeid, TTL-e ja tühistamist kavandatud artefaktidena, mitte juhusliku konfiguratsioonina.

### Hallake tehinguid, lukustamist ja samaaegsust mahu jaoks

Mõistke isolatsioonitasemeid ja valige iga tehingu jaoks nõrgim, mis on veel õige, sest kõrgem isolatsioon maksab samaaegsust. Eelistage **[optimistlikku samaaegsust](https://en.wikipedia.org/wiki/Optimistic_concurrency_control)** (versioonikontrollid kirjutamisel) väikese konkurentsiga lugemisraskete töökoormuste jaoks ning võtke **pessimistlik lukustamine** kasutusele ainult tõelise kuuma konkurentsi korral, hoides lukud lühikesed ja järjepidevalt järjestatud, et vältida tupikuid. Mahu kasvades muutub üksainus kirjutatav andmebaas pudelikaelaks. Võtke kasutusele lugemisreplikad lugemise skaleerimiseks (aktsepteerides replikatsiooni viivitust) ning **[killustage](https://en.wikipedia.org/wiki/Shard_(database_architecture))/partitsioneerige** võtmega, mis jaotab koormuse ühtlaselt ja hoiab seotud andmed koos, et vältida tükkidevahelisi tehinguid. Pidage meeles, et killustamine vahetab ära lihtsad tükkidevahelised liited ja mitme tüki [ACID](https://en.wikipedia.org/wiki/ACID) (atomaarsus, järjepidevus, isoleeritus, püsivus) tehingud, mistõttu ilmuvadki sageli saagad ja denormaliseerimine. Tooge need tehnikad sisse alles siis, kui töökoormus seda nõuab. Enneaegne killustamine lisab püsiva keerukuse.

## Kompromissid: plussid ja miinused

| Hoidla tüüp | Parim | Tugevused | Nõrkused |
|---|---|---|---|
| Relatsiooniline | Registrisüsteemid, keerukas terviklikkus | ACID, liited, küpsed tööriistad | Kirjutamisi on raskem horisontaalselt skaleerida |
| Dokument | Agregaadi lugemised, paindlik skeem | Kiire terve objekti lugemine/kirjutamine, paindlik | Nõrgad dokumentidevahelised liited/tehingud |
| Võti-väärtus | Sessioonid, vahemälud, lihtsad otsingud | Äärmine kiirus ja mastaap | Päringuid peale võtme pole |
| Graaf | Seoserasked päringud | Kiired läbimised, väljendusrikas | Niši käitamisoskused, skaleerimise piirid |
| Veerg | Analüütika, aruandlus | Kiired agregaatskaneeringud, tihendus | Nõrk reapõhiste tehinguliste kirjutamiste jaoks |
| Ajarea | Mõõdikud, telemeetria, IoT | Tõhus lisamine ja ajapäringud | Kitsas eesmärk |

Domineeriv kompromiss on järjepidevus ja rikkalikud päringud versus horisontaalne skaleeritavus ja kiirus. Relatsioonilised süsteemid annavad tugevaimad garantiid ja paindlikumad päringud, kuid kirjutamisi on neis raskeim paljude masinate vahel skaleerida. [NoSQL](https://en.wikipedia.org/wiki/NoSQL) (mitterelatsioonilised) perekonnad lõdvendavad liiteid, tehinguid või skeemi, et saavutada mastaap ja kiirus. Vahemälu vahetab värskuse latentsuse vastu. Killustamine vahetab tükkidevahelised tehingud kirjutamise läbilaskevõime vastu. Ükski neist pole universaalselt õige. Kunst on paigutada iga töökoormus kõvera punkti, mida selle korrektsuse ja jõudluse vajadused tegelikult nõuavad.

## Küsimused meeskonnaga arutamiseks

1. **Kas igaüks suudab iga kriitilise andmekogumi puhul nimetada ühe registrisüsteemi või koheldakse vahemälusid ja projektsioone vaikselt tõena?** Andmed elavad koodist kauem ja kahjulikumad andmeintsidendid tulevad triivist: vahemälu, otsinguindeks või lugemisprojektsioon peetakse autoriteetseks ja see lahkneb vaikselt tegelikust allikast. Suures meeskonnas juhtub see, kui omand on ähmane ja mitu teenust kirjutavad kattuvaid koopiaid, nii et keegi ei oska intsidendi ajal öelda, milline väärtus on õige. Tooge oluliste andmete kaart ja iga üksuse kohta ainus autoriteetne hoidla pluss tuletatud koopiad, mis peavad sellest taastatavad olema. Rahanduses ja riigisektoris on võime tõestada, milline kirje on õiguslik allikas, ja rekonstrueerida ülejäänu sageli regulatiivne nõue, mitte mugavus. Kõik, mida te registrisüsteemist taastada ei saa, on ise registrisüsteem, olgu see teie kavatsus või mitte.

2. **Mis maksab teie omandis iga andmebaasimootori käitamine, turvamine ja varundamine ning kas igaüks teenib veel oma koha välja?** Mitmekeelne püsivus on õige, kui töökoormused tõesti erinevad, kuid iga mootor on püsiv operatiivne kohustus: paigaldamine, varukoopiad, seire, turbeülevaatus ja töötajad, kes seda kell 3 öösel tunnevad. Suur organisatsioon võib triivida hoidlate loomaaiaks, mis on võetud kasutusele igaüks ühe funktsiooni jaoks, ja piirkulu lisab kulu igaveseks, teenindades töökoormust, mida juba käitatav hoidla suudaks. Loetlege iga mootor, seda õigustav töökoormus ja kes selle eest valves on, ning märkige need, mis on võetud kasutusele vajaduse jaoks, mida peamine hoidla nüüd katta saaks. Uue andmebaasi kasutuselevõtt peaks ületama kõrge lati, sest hilisem eemaldamine tähendab järjekordset migratsiooni. Säilitatavate hoidlate operatiivsete tööriistade standardimine on viis hoida kulu all, sundimata üht mootorit iga tööd tegema.

3. **Kus võib kasutaja lugeda aegunud väärtust replikalt kohe pärast oma kirjutust ja kas see rikub lubaduse, mille talle andsite?** Lugemisreplikad skaleerivad lugemisi, kuid jäävad primaarsest maha, nii et kasutaja, kes uuendab profiili ja kohe lehe uuesti laadib, võib näha vana väärtust, mis paistab veana või saldo või nõusoleku lipu puhul vastavusrikkena. Otsustage voo kaupa, kas loe-oma-kirjutusi loeb, ja suunake need lugemised primaarsele või kasutage sessiooni järjepidevuse mehhanismi. Tooge replikatelt serveeritud voogude nimekiri ja märkige, millega kasutaja pärast kirjutamist kohe tegutseb. Saldode, õiguste ja nõusoleku puhul käsitlege aegunud lugemisi korrektsuse rikete, mitte kosmeetiliste vigadena. Mõte on osta järjepidevust, mida iga töökoormus tegelikult vajab, ja teha aegumine, mida aktsepteerite, selgeks, mitte juhuslikuks.

4. **Kas saate täna oma suurima ja hõivatuima tabeli skeemi muuta katkestuseta ja kes on laienda-ahenda samme tegelikult harjutanud?** Skeem areneb igavesti ja kõige rohkem valu tekitav rike on suure paugu alter, mis lukustab suure tabeli, külmutab teenuse ja mida ei saa puhtalt tagasi pöörata. Suures meeskonnas risk korrutub, sest mitu teenust loeb sama kuju, seega vajab katkestav muudatus vana ja uue koodi kõrvuti töötamist etapiviisilise juurutuse kestel. Vastuvool on kiirus: üksik alter on kiire kirjutada, laienda-ahenda (lisa uus kuju, täida tagantjärele, kirjuta kahekordselt, migreeri lugejad, eemalda vana kuju) on aga rohkem samme ja kannatlikkust. Tooge oma suurim tabel, aus hinnang, kui kaua naiivne alter seda lukustaks, ning konkreetne migratsioon, mille keegi on otsast lõpuni harjutuses, mitte teoorias läbi teinud. Pidevalt töötavates ettevõtte ja riiklikes süsteemides, kus on seadusest tulenevad kättesaadavuse eesmärgid, on migratsiooni katkestus rikkumine, nii et laienda-ahenda distsipliin on hind selle eest, et skeemi üldse muuta lubatakse.

5. **Millised vahemällu salvestatud või replitseeritud väärtused põhjustaksid aegunult serveerituna vastavuse või ohutuse, mitte kosmeetilise rikke ja kas iga selline tühistamistee on testitud?** Vahemälu on korrektsuse probleem jõudluse kostüümis: oht pole aeglus, vaid õiguse, saldo, nõusoleku lipu või juurdepääsuotsuse serveerimine pärast selle muutumist. Suure organisatsiooni jaoks on oht hajus, sest vahemälud ja servakihid koguneb meeskondade vahel ning keegi ei suuda loetleda, mis on kus vahemälus või millal see tühjeneb. Pinge on päris: agressiivne vahemällu salvestamine ja pikad TTL-id ostavad latentsuse ja kaitsevad andmebaasi, range värskus maksab mõlemat. Tooge vahemällu ja CDN-i kaudu serveeritud andmete inventuur, märgitud sellega, millistel kirjetel on vastavuse või ohutuse tagajärg, pluss tõendid, et iga sellise tühistamistee on praktikas läbi proovitud, mitte ainult seadistatud. Reguleeritud ja avalikus keskkonnas on aegunud nõusoleku või abikõlblikkuse väärtus auditeeritav rike, seega need üksused vajavad selgesõnalist testitud tühistamisteed või ei tohiks neid üldse vahemällu salvestada.

6. **Mis on teie säilitamis-, arhiveerimis- ja andmete asukoha strateegia iga autoriteetse hoidla jaoks ja kas suudate seda audiitorile tõestada?** Andmed elavad koodist kauem ja sageli ka seda kirjutanud meeskonnast kauem, seega muutuvad piiramatu kasv ja ebamäärased asukohareeglid vaikselt probleemiks, mida keegi ei oma, kuni tabel muutub haldamatuks või kirje satub vale jurisdiktsiooni. Suur organisatsioon hõlmab paljusid hoidlaid ja piirkondi ning vastukaalud on kulu (kuum salvestus on kallis, seega arhiveerige ja kihistage), jõudlus (paisunud tabelid aeglustavad kõike) ja õiguslik kohustus (seadusest tulenevad säilitamise alampiirid ja asukoha ülempiirid, mis võivad olla vastuolus). Tooge iga autoriteetse andmekogumi kohta säilitusperiood, kus andmed füüsiliselt asuvad, arhiveerimise ja kustutamise mehhanism ning selle eest vastutava isiku nimi. Ettevõtte ja eriti riigisüsteemide puhul on säilitamine ja asukoht tavaliselt õiguslikud mandaadid auditi- ja suveräänsusnõuetega, nii et võime tõestada, kus iga kirje asub, kui kaua seda hoitakse ja millal see hävitatakse, on tegutsemisluba, mitte viisakus.

## Sektori vaade

**Idufirma.** Käitage üht andmebaasi ja pange vastu loomaaiale. Üksainus hallatud relatsiooniline hoidla annab tehingud, ühe asja varundada ja ühe koha järjepidevuse üle arutleda, mida kolme inimese meeskond endale täpselt lubada saab peas hoida. Lisage vahemälu, lugemisreplika või otsinguindeks alles siis, kui konkreetne aeglane päring või päris lugemismaht seda sunnib, et keerukus saabuks maksva põhjusega. Hoidke migratsioonid algusest peale versioonitud, sest migratsioonidistsipliini järelpaigaldamine töötavale tootele on palju raskem kui sellega alustamine.

**Väikeettevõte.** Teil pole andmebaasispetsialisti ega aega mitme mootori käitamiseks, seega eelistage hallatud hoidlat ja laske platvormi pakkujal käsitleda varukoopiaid, paigaldamist ja replikatsiooni. Käsitlege hoidla valikut ostuotsusena: valige igav hästi toetatud mootor, millega teie tööriistad juba lõimuvad, mitte kiireim võrdlusaluses. Seadke lihtne säilitamise ja varundamise poliitika, mida saate tegelikult kontrollida, ning ärge kunagi salvestage vahemällu midagi rahaga või õigustega seotut ilma selge viisita seda tühjendada, sest aegunud hind või õigus maksab teile kliendi.

**Suurettevõte.** Põhiväljakutse on mitmekeelne püsivus paljude meeskondade vahel: relatsiooniline registrisüsteem pluss otsing, vahemälu, ladu ja võib-olla graaf- või ajareamootorid, igaüks teenuse oma, mitte jagatud. Standardige operatiivsed tööriistad, varundamine ja seire säilitatavates hoidlates, hoidke uue mootori kasutuselevõtt kõrge lati taga ning tehke laienda-ahenda migratsioonid ja selgesõnaline vahemälu tühistamine vaikeväärtuseks. Hallake omandit portfellina selge andmeomandiga, et ükski mootor ei jääks püsima kauem kui seda õigustanud töökoormus ja ükski meeskond poleks seotud jagatud andmebaasi kaudu.

**Riigisektor.** Andmete asukoht, seadusest tulenev säilitamine ja tõendatav terviklikkus kujundavad iga valiku. Varustage iga hoidla suveräänsetes piirkondades, seadistage CDN-id vahemällu salvestama ainult isikuandmeid mitte sisaldavat sisu ning hoidke muutumatut auditiajalugu kirjete jaoks, mis peavad olema reguleerijatele rekonstrueeritavad. Uue seadusandlusega nõutud migratsioonid tuleb torustiku kaudu rakendada tagasiühilduvalt, et teenus jääks seadusandlike tähtaegade ajal kättesaadavaks, ja registrisüsteem peab olema tuvastatav, et saaksite tõestada, milline väärtus on õiguslik allikas, ning ehitada sellest iga tuletatud koopia uuesti üles.

## Näited

**Idufirma.** Seemneetapi idufirma käitab kõike ühes hallatud PostgreSQL-i eksemplaris ja pidurdab kiusatust lisada eraldi otsingumootor, vahemälu ja ladu enne, kui neid vaja on. Üks andmebaas tähendab ühte asja varundada, ühte kohta järjepidevuse üle arutleda ja tehinguid, mis lihtsalt töötavad, mis loeb, kui kogu meeskond on kolm inseneri. Nad lisavad Redise vahemälu ja lugemisreplika alles siis, kui konkreetne aeglane päring ja päris lugemismaht seda õigustavad, nii et keerukus saabub maksva põhjusega, mitte selle ees.

**Suurettevõte.** Jaepank hoiab oma autoriteetset pearaamatut tugevalt järjepidevas relatsioonilises andmebaasis: iga postitus on korralik ACID tehing, kirjutamismahu jaoks konto vahemiku järgi killustatud. Selle ümber on mitmekeelne omand: otsinguindeks kliendiotsinguks, Redise vahemälu (läbikirjutus, lühike TTL) kontokokkuvõteteks mobiilirakenduses, veerupõhine ladu regulatiivseks ja analüütiliseks aruandluseks ning graafandmebaas tehinguvõrgustiku pettuste tuvastamiseks. Pearaamatu skeemimuudatused kasutavad laienda-ahenda kahekordse kirjutamisega, nii et ööpäevaringselt töötav süsteem ei võta migratsiooni pärast kunagi katkestust.

**Riigisektor.** Riiklik sõidukiregister hoiab autoriteetseid kirjeid relatsioonilises registrisüsteemis seadusest tuleneva säilitamise ja täieliku auditiajalooga. Avalikud „kontrolli sõidukit“ otsingud serveeritakse lugemisreplikalt ja serva vahemälust lühikese TTL-iga, sest veidi aegunud avalikud andmed on vastuvõetavad ja lugemismaht ületab kirjutamised kordades. Andmete asukoha seadus nõuab kõigi kirjete jäämist riigis, seega on iga hoidla varustatud suveräänsetes piirkondades ja CDN on seadistatud vahemällu salvestama ainult isikuandmeid mitte sisaldavat sisu. Uute transpordipoliitikaga nõutud väljade lisamise migratsioonid rakendatakse torustiku kaudu tagasiühilduvalt, et teenus jääks seadusandlike tähtaegade ajal kättesaadavaks.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Andmearhitektuuri otsustel on tarkvara seas ühed pikimad ja suurimad kulusabad, sest andmed ja nende skeem on kõige raskemini muudetavad, kui süsteemid ja lõimingud neist sõltuvad. Hea tava kasutuselevõtu kulu (teadlik hoidla valik, distsiplineeritud migratsioonid, kavandatud vahemälu ja sobiv killustamine) on enamasti vanemate inseneride aeg ja veidi lisaoperatiivseid tööriistu. Kasutusele *võtmata* jätmise kulu ilmneb ühe ülekoormatud andmebaasina, mis kägistab kogu äri, hädaplatvormivahetusena, kui vale hoidla avastatakse liiga hilja, kestvate katkestustena ebaõnnestunud migratsioonist ning kõige kahjulikumalt andmete riknemise või vastavusrikkumisena valesti tühistatud vahemälust või kaotatud tehingust.

Esitage juhtkonnale argument skaleeritavuse varu, intsidendiriski ja regulatiivse kokkupuute kaudu. Õiged salvestusvalikud lasevad äril kasvatada lugemis- ja kirjutamismahtu ümberkirjutuseta. Distsiplineeritud migratsioonid lasevad skeemil uute mandaatidega sammu pidada katkestuseta. Õige vahemälu annab kiired kasutajakogemused vaiksete aegumisvigadeta. Kvantifitseerige TCO süsteemi eluea jooksul. Üks hästi valitud andmearhitektuur väldib halva ümber töötamise korduvat kulu ja üks ärahoitud andmete riknemise intsident ületab tavaliselt kogu selle õigesti tegemise kulu. Reguleeritud sektorites ei ole võime tõestada andmete terviklikkust ja asukohta kulukeskus, vaid tegutsemisluba.

## Antimustrid ja lõksud

- **Teenuste ühine andmebaas.** Mitu teenust loeb ja kirjutab ühte skeemi, sidudes meeskonnad ja muutes iga muudatuse koordineerimiskriisiks.
- **Üks andmebaas kõige jaoks.** Analüütika, järjekordade, otsingu ja tehingute sundimine ühele relatsioonilisele mootorile, kuni see kokku kukub.
- **Suure paugu migratsioonid.** Üksikud katkestavad skeemimuudatused, mis nõuavad katkestust ja mida ei saa turvaliselt tagasi pöörata.
- **Vahemälu ilma tühistamisstrateegiata.** Aegunud andmeid serveeritakse lõputult või korrektsuse vead, sest keegi ei oma, millal vahemälu tühjeneb.
- **Enneaegne killustamine.** Andmete jaotamine enne, kui koormus seda nõuab, kaotades püsivalt liited ja tehingud ilma kasuta.
- **Replikatsiooni viivituse eiramine.** Oma kirjutuse lugemine mahajäänud replikalt ja aegunud andmete saamine, rikkudes kasutaja ootusi.
- **Piiramatu andmekasv.** Arhiveerimis- ega säilitusstrateegiat pole, nii et tabelid kasvavad, kuni jõudlus ja kulu muutuvad vastuvõetamatuks.
- **Tuletatud andmete hoidmine tõena.** Vahemälu, indeksi või projektsiooni käsitlemine registrisüsteemina ja seejärel triivi avastamine.

## Küpsusmudel

- **Tase 1: algatamine.** Üht andmebaasi kasutatakse igaks otstarbeks. Skeemimuudatused on käsitsi ja juhuslikud, ilma migratsioonidistsipliinita. Vahemälu on juhuslik ja tühistamine järelmõte. Jõudlusprobleeme lahendatakse reaktiivselt suurema masina ostmisega ja keegi ei oska usaldusväärselt nimetada antud andmekogumi registrisüsteemi.
- **Tase 2: arendamine.** Mõned salvestusvalikud on teadlikud ja ilmunud on vahemälu või ladu, kuid praktika varieerub meeskonniti. Migratsioonid on versioonitud, kuid nõuavad vahel katkestust ning laienda-ahenda kasutab see, kes juhtub seda teadma. Mitu teenust jagab ikka andmebaasi ja vahemälustrateegiad erinevad meeskonniti.
- **Tase 3: standardimine.** Mitmekeelne püsivus on sobitatud töökoormustega, iga hoidla on teenuse oma ja ei ole kunagi jagatud. Automatiseeritud tagasiühilduvad katkestuseta laienda-ahenda migratsioonid on dokumenteeritud, kogu organisatsioonis jõustatud standard. Vahemälustrateegiad, TTL-id ja tühistamisteed on selgesõnalised kavandiartefaktid ning iga andmekogumi ainus registrisüsteem on dokumenteeritud, tuletatud koopiad sellest taastatavad.
- **Tase 4: juhtimine.** Andmeomandit mõõdetakse ja juhitakse lähtetasemete suhtes. Jälgitakse migratsiooni kestust ja tagasipööramise määra, replikatsiooni viivitust loe-oma-kirjutusi nõuete suhtes, vahemälu tabamussuhet ja aegumisintsidente, hoidlakohast operatiivkulu ning päringu latentsust sihtprotsentiilidel ja tegutsetakse numbrite põhjal. Säilitamist ja asukohta auditeeritakse seadusest tulenevate nõuete suhtes, tuletatud andmete korrektsust kontrollitakse pidevalt ja iga mootor peab õigustama oma kulu teenindatava töökoormuse suhtes.
- **Tase 5: orkestreerimine.** Andmearhitektuuri parandatakse pidevalt ja see on lõimitud mahu, kulu ja riskiplaneerimisega kogu organisatsioonis. Killustamise, vahemälu ja järjepidevuse valikud tasakaalustatakse töökoormuse kaupa ümber juurdepääsumustrite ja kulu nihkudes ning hoidlad, mis enam oma kohta välja ei teeni, pensionäritakse planeeritud migratsioonidega. Skeemi areng, arhiveerimine ja asukoht on täielikult automatiseeritud ja kohanevad, nii et omand kujundab end uute mandaatide ja koormuse järgi ümber ilma hädaplatvormivahetuseta.

## Arutelumõtted

1. Millised teie praegustest hoidlatest teevad tööd, milleks neid ei kavandatud, ja milline oleks õige mootor?
2. Kas saate täna oma suurima tabeli skeemimuudatuse teha katkestuseta? Kui ei, siis miks mitte?
3. Kus salvestab teie süsteem vahemällu andmeid, mille aegumine võib põhjustada vastavuse või korrektsuse rikke?
4. Millised teenused jagavad andmebaasi ja mida oleks vaja, et anda igaühele oma?
5. Kus on üksainus kirjutatav andmebaas teie skaleerimise lagi ja kas lugemisreplikatsioon või killustamine on õige järgmine samm?
6. Mis on teie säilitamis- ja arhiveerimisstrateegia ning kes selle eest vastutab?

## Põhijäreldused

- Andmed elavad koodist kauem; salvestus- ja modelleerimisotsused piiravad äri süsteemi kogu eluea.
- Sobitage iga töökoormus selle juurdepääsumustrile sobiva salvestusparadigmaga; oodake mahus mitmekeelset püsivust.
- Andke igale teenusele oma andmete omandiõigus; ärge kunagi siduge meeskondi jagatud andmebaasi kaudu.
- Käsitlege skeemi arengut pideva ja kasutage tagasiühilduvaid katkestuseta laienda-ahenda migratsioone.
- Vahemälu on korrektsuse probleem: kavandage TTL-id, tühistamine ja tormikaitse teadlikult ning ärge kunagi salvestage vastavuskriitilisi andmeid vahemällu ilma testitud tühistamisteeta.
- Ostke ainult järjepidevust ja tehingugarantiisid, mida iga töökoormus vajab; killustamine ja replikatsioon vahetavad tükkidevahelised tehingud mastaabi vastu.

## Viited ja lisalugemine

- Martin Kleppmann, *Designing Data-Intensive Applications*
- Pramod Sadalage ja Martin Fowler, *NoSQL Distilled*
- Pramod Sadalage ja Scott Ambler, *Refactoring Databases: Evolutionary Database Design*
- C. J. Date, *An Introduction to Database Systems*
- Joe Celko, *SQL for Smarties*
- Vlad Mihalcea, *High-Performance Java Persistence* (tehingud, isolatsioon, samaaegsus)
- Eric Evans, *Domain-Driven Design* (piiritletud kontekstid ja andmeomand)
- Werner Vogels, „Eventually Consistent“
