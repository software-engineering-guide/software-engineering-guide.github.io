# 2.18 Sõltuvuste ja tarneahela haldamine

## Ülevaade ja motivatsioon

Avage oma projekti lukufail ja loendage paketid. Kui olete nagu enamik meeskondi, on teie kirjutatud kood õhuke kiht sadade või tuhandete [sõltuvuste](https://en.wikipedia.org/wiki/Coupling_(computer_programming)) peal, mida te pole kirjutanud, ei mõista täielikult ega suuda kergesti auditeerida. Tänapäevane veebiteenus tõmbab sisse raamistiku, andmebaasi draiveri, logimisteegi ja serialiseerimisvormingu ning igaüks neist tõmbab veel. Tulemus on, et suurem osa töötavast tarkvarast, sageli suur enamus, tuli internetist võõrastelt. See pole läbikukkumine. See on tehing, mis laseb väikesel meeskonnal tarnida nädalatega seda, mis kunagi võttis aastaid. Mõte on võtta tehing avatud silmadega.

Selle laenatud koodi hea haldamine on omaette inseneeriadistsipliin ning see peatükk räägib selle käsitööst: kuidas valite sõltuvusi, kinnitate neid, uuendate, taasesitate ehitusi ja hoiate kogu graafi kasvades loetavana. Turbeohu pool, kus ründaja teadlikult mürgitab selle graafi, saab täieliku käsitluse rakenduste turbe peatükis 4.2. Siin on mure igapäevane inseneeria: versioonipiirangud, lukufailid, transitiivsed konfliktid, uuendamise rütm ja teadmine, mis tarkvaras on. Tehke see õigesti ja turve muutub palju lihtsamaks, sest tarneahelat, mida te ei näe, ei saa kaitsta.

Suurtele meeskondadele ning eriti suurettevõtetele ja riigiasutustele tõusevad panused mahuga. Kui viissada hoidlat valivad igaüks oma teegid, saate viissada veidi erinevat versiooni samast logimisraamistikust, litsentsi, mida keegi ei kinnitanud, ja viisi puudumise vastata küsimusele „kas see puudutab meid?“, kui tabab tõsine haavatavus. Suurettevõtted vastavad heakskiidetud teekide ja ühiste registritega. Valitsused vastavad üha enam nõuetega: Ameerika Ühendriikide täidesaatev korraldus 14028 lükkas [tarkvara komponentide nimekirja](https://en.wikipedia.org/wiki/Software_supply_chain) (SBOM) ja ehituse päritolu ostetava tarkvara lähtetasemele. Järgmise sõltuvuskriisi ajal rahulikuks jäävad organisatsioonid, mis tegid selle töö enne, kui seda vaja läks.

## Põhiprintsiibid

- Suurem osa teie tarkvarast on kood, mida te ei kirjutanud; võtke vastutus, kuigi te seda ei kirjutanud.
- Iga sõltuvus on püsiv kohustus sama palju kui vara; lisage neid teadlikult, mitte refleksiivselt.
- Kinnitage versioonid lukufailidega, et ehitused oleksid taasesitatavad ja deterministlikud, mitte „mis iganes sel päeval uusim oli“.
- Uuendage püsiva rütmiga väikeste automaatsete sammudena, mitte harvade hirmsate hüpetena.
- Teadke täpselt, mis tarkvaras on; seda, mida te ei saa loetleda, ei saa turvata ega litsentsida.
- Eelistage vähem hästi hooldatud sõltuvusi paljudele mugavatele.
- Juhtige, kust paketid tulevad; kontrollimata register on lahtine uks.

## Soovitused

### Mõistke versioonimist ja piirake seda teadlikult

Õppige, kuidas teie ökosüsteem versioone väljendab, sest uuendamiskäitumine sõltub sellest täielikult. Enamik paketihaldureid kasutab mingit [semantilise versioonimise](https://en.wikipedia.org/wiki/Software_versioning) (SemVer) vormi, kus versioon loeb PEAMINE.VÄIKE.PARANDUS: paranduse tõus lubab ainult veaparandusi, väikese tõus lisab tagasiühilduvaid funktsioone ja peamise tõus annab märku purustavatest muudatustest. Sõltuvuse deklaratsioonid seavad seejärel piirangu, näiteks „ühildub 4.x-ga“ või „vähemalt 2.3.0“, mis ütleb lahendajale, kui kaugele võib versioone valides uidata.

Olge nende piirangute lõtvuse või rangusega teadlik. Lõdvad vahemikud võtavad parandusi automaatselt, hinnaga, et väike väljalase, mida te kunagi üle ei vaadanud, libiseb tootmisse; ranged kinnitused annavad kontrolli käsitööna. Pragmaatiline vastus enamikule meeskondadele on deklareerida manifestis mõistlikult lubavad vahemikud ja seejärel külmutada täpsed lahendatud versioonid lukufailis, nii et vahemik hinnatakse uuesti ainult siis, kui teadlikult uuendate. Käsitlege SemVeri lubadusena, mida hooldajad püüavad pidada, mitte garantiina, et nad alati peavad; „parandus“ võib teid ikka murda ja just seepärast testite uuendusi, mitte ei usalda neid.

### Pange lukufailid hoidlasse ja nõudke taasesitatavaid ehitusi

Lukufail salvestab iga paketi täpse versiooni ja krüptograafilise räsi teie sõltuvusgraafis, nii otseste kui ka transitiivsete. Pange see versioonihaldusse (peatükk 2.6) ja käsitlege seda lähtekoodi esmaklassilise osana. Selle töö on teha ehitusest funktsioon: samad sisendid annavad iga kord sama väljundi igas masinas, sel aastal ja järgmisel. Ilma selleta võivad kaks inseneri, kes käivitavad „paigalda“ nädalase vahega, saada erineva koodi ning tootmises ilmunud viga võib olla võimatu taasesitada seda ehitanud sülearvutil.

Püüelge päriselt [taasesitatavate ehituste](https://en.wikipedia.org/wiki/Reproducible_builds) poole, kus antud commit annab alati käitumiselt identse artefakti. Pidevas lõimimises (peatükk 8.1) paigaldage rangelt lukufailist ja kukutage ehitus, kui lukufail ja manifest on vastuolus, selle asemel et vaikselt lahendada värsked versioonid. Lukufaili räsid teevad topelttööd: need kinnitavad käitumise ja tuvastavad võltsimise, sest pakett, mille sisu enam ei vasta salvestatud räsile, ei paigaldu. Taasesitatavus on vundament, millel kõik muu selles peatükis seisab.

### Hallake transitiivseid sõltuvusi ja teemantkonflikte teadlikult

Otsesed sõltuvused on ainult need, mida te nimetasite. Nende all on palju suurem transitiivsete sõltuvuste graaf, paketid, millest teie paketid sõltuvad, ning seal elab suurem osa riskist ja üllatustest. Klassikaline rike on teemantsõltuvus: teek A vajab ühise abiteegi versiooni 1, teek B versiooni 2 ja nüüd peab lahendaja leppima võimatu nõudega. Mõned ökosüsteemid lubavad mitut versiooni koos eksisteerida, vahetades kettaruumi ja mälu rahu vastu; teised sunnivad ühe versiooni ja jätavad teile konflikti vahendamise.

Tehke need konfliktid nähtavaks, selle asemel et lasta neil mädaneda. Kasutage tööriistu, et printida täielik sõltuvuspuu ja selgitada, miks antud pakett seal on ja kes selle sisse tõmbas. Kui konflikt ilmneb, lahendage see teadlikult: uuendage mahajääjat, kinnitage ülekirjutus või loobuge sõltuvusest, mille nõudmisi te ei suuda rahuldada. Jälgige graafi kasvu ajas, sest transitiivsete sõltuvuste kontrollimatu laialivalgumine on aeglane [tehnilise võla](https://en.wikipedia.org/wiki/Technical_debt) kogunemine, mis lõpuks ilmneb lahendamatu uuendusena või haavatavusena, mida te ei saa ilma ümberkirjutuseta lappida.

### Uuendage püsiva rütmiga automaatsete tõmbetaotlustega

Riskantseim uuendamisstrateegia on see, millesse enamik meeskondi juhuslikult libiseb: mitte kunagi uuendada, seejärel uuendada kõike korraga hädaolukorra surve all, kui kriitiline haavatavus sunnib. Selleks ajaks olete aastaid maha jäänud, muudatuste logid on müür ja uuendus mitmenädalane projekt, mitte rutiinne kohustus. Lahendus on rütm. Võtke kasutusele automaatne sõltuvuste uuendaja (levinud näited on tööriistad Dependabot ja Renovate), mis avab tõmbetaotluse iga kord, kui sõltuvusel on uus versioon, koos muudatuste logi ja teie testitulemustega.

Seejärel häälestage voog nii, et see aitaks, mitte uputaks. Üksikute tõmbetaotluste tuletõrjevoolik igal hommikul õpetab inimesi neid eirama, mis on hullem kui automatiseerimise puudumine. Pakettige madala riskiga uuendused, näiteks paranduste väljalasked, laske need testide läbimisel automaatselt ühineda ning reserveerige inimese tähelepanu peamise versiooni tõusudele ja kõigele, mis puudutab tundlikku teeki. Seadke rütm, mida meeskond suudab hoida, näiteks iganädalane ülevaatus, nii et uuendamine püsib väikese püsiva maksuna, mitte harva valusa arvena. Just siin tasub tugev testimisstrateegia (peatükk 2.4) end ära, sest automaatsed uuendused on turvalised ainult siis, kui testid suudavad tabada, mida need katki teevad.

### Vähendage jalajälge ja hinnake enne kasutusele võtmist

Iga lisatud sõltuvus on püsiv pühendumus: selle vigadele, haavatavustele, litsentsile, hooldaja jätkuvale huvile ja oma kasvavale alamsõltuvuste graafile. Odavaim hallata sõltuvus on see, mida te ei lisanud. Enne paketi järele haaramist küsige, kas mõnikümmend rida oma koodi teeks seda, eriti triviaalse funktsionaalsuse puhul. Paketiökosüsteemide ajalugu on täis hoiatavaid lugusid, kus väike laialt sõltutav pakett eemaldati või kaaperdati ja see murdis pool internetti.

Kui võtate kasutusele, hinnake kandidaati kui pikaajalist suhet, mis see on. Kontrollige hoolduse tervist: hiljutised commit'id, reageerivad hooldajad, päris väljalasete ajalugu ja rohkem kui üks võtmetega inimene. Kontrollige litsentsi ja kinnitage, et see on heakskiidetud nimekirjas (peatükk 10.3). Kontrollige selle turbeajalugu, suurust ja omaenda transitiivset jalajälge, sest väikese funktsiooni pärast ei tasu sisse tõmmata sadat paketti. Kirjutage need kriteeriumid üles, et „kas lisame selle?“ oleks kontrollnimekiri, mida kogu meeskond järjepidevalt rakendab, mitte tuju.

### Tootke SBOM ja jäädvustage ehituse päritolu

Küsimusele „kas see haavatavus puudutab meid?“ ei saa kiiresti vastata, kui te juba ei tea, mis tarkvaras on. Vastus on SBOM: iga ehituse komponendi masinloetav inventuur versioonide ja litsentsidega standardvormingus nagu SPDX või CycloneDX. Genereerige see automaatselt ehitustorustiku osana, hoidke artefakti kõrval ja säilitage nii kaua, kui artefakt kuskil töötab. Kui tabab järgmine pealkirja-haavatavus, muudab päring SBOM-ide vastu nädalase meeleheitliku grepimise viieminutiliseks aruandeks.

Minge sammu võrra kaugemale ja jäädvustage päritolu (provenance): allkirjastatud võltsimiskindel kirje selle kohta, kuidas artefakt ehitati, millisest lähtekoodi commit'ist, millise torustikuga. [Avatud lähtekoodiga tarkvara](https://en.wikipedia.org/wiki/Open-source_software) kogukond on koondunud SLSA raamistiku (Supply-chain Levels for Software Artifacts, tarkvara artefaktide tarneahela tasemed) ümber, mis on just selleks astmeline mudel, liikudes „suudame oma ehitust kirjeldada“ juurest „suudame seda tõestada ja tõend peab vastu kompromiteeritud ehitussüsteemile“. Tõendamine laseb tarbijal kontrollida, et artefakt tuli tõesti teie torustikust. Riigitööle pole see üha enam valikuline; päritolu ja SBOM istuvad hankenõuetes, nii et võimekuse varajane ehitamine hoiab teid pakkumiskõlblikuna.

### Juhtige oma allikaid registrite, peeglite ja sisse toomisega

Kust paketid tulevad, on sama oluline kui see, millised valite. Tõmmake iga ehituse ajal otse avalikust internetist ja pärite selle katkestused, tagasi tõmmatud versioonid ja ründajad. Püstitage sisemine paketiregister või vahemäluga peegel, mis proksib avalikku ökosüsteemi, nii et ehitused on kiired, korratavad ja ülesvoolu kadumise eest isoleeritud. Register saab ka loomulikuks poliitika jõustamise kohaks: blokeerige teadaolevalt halvad versioonid, pange uued väljalasked lühikeseks ajaks karantiini ja keelduge paketidest, mis ei läbi litsentsi- või turbeväravaid.

Seadistage register hoolikalt, et vältida kaht konkreetset lõksu. Sõltuvuste segadus (dependency confusion) juhtub, kui ehitustööriist, millele pakutakse nii privaatset sisemist paketti kui ka sama nimega avalikku paketti, tõmbab ründaja avaliku; selle vastu kaitseb sisemiste nimede nimeruum ja sisemiste pakettide selge kinnitamine sisemisele allikale. [Trükiveakaaperdus](https://en.wikipedia.org/wiki/Typosquatting) juhtub, kui pahatahtlik pakett kasutab populaarsest ühe klahvivajutuse kaugusel nime ja ootab libastumist; lubatute nimekirjaga kureeritud register blokeerib selle uksel. Väikese kriitiliste või aeglaselt muutuvate sõltuvuste kogumi puhul kaaluge sisse toomist (vendoring), tegeliku sõltuvuse lähtekoodi panemist oma hoidlasse, nii et ehitusel pole välissõltuvusi üldse. See vahetab uuendamise mugavuse täieliku kontrolli vastu, mis on vahel täpselt õige.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
| --- | --- | --- |
| Lõdvad versioonivahemikud | Automaatsed parandused; vähe käsitööd | Ülevaatamata kood jõuab tootmisse; ilma lukufailita mittedeterministlik |
| Range kinnitamine pluss lukufail | Taasesitatavad auditeeritavad ehitused | Nõuab teadlikku uuendamistööd; parandused võivad maha jääda |
| Agressiivne uuendamisrütm | Väikesed turvalised sammud; alati peaaegu ajakohane | Pidev voolavus; vajab püsivat ülevaataja tähelepanu |
| Harvad pakettitud suured uuendused | Vähem katkestusi igapäevas | Hirmsad, riskantsed, kallid, kui sunnitud |
| Palju mugavaid sõltuvusi | Kiire funktsioone ehitada | Suur ründepind; raske hoolduskoormus |
| Minimaalne jalajälg pluss sisse toomine | Kontroll, väike pind, ülesvoolu riski pole | Rohkem oma koodi; uuendused on teie kanda |
| Avalik register otse | Seadistust pole | Katkestused, tagasitõmbamised, segaduse ja trükiveakaaperduse oht |
| Sisemine register ja peegel | Kiirus, poliitika jõustamine, isoleeritus | Taristu, mida käitada ja hooldada |

Keskne pinge jookseb kiiruse ja kontrolli vahel. Iga ülaltoodud valik on sama nupp eri nurga alt vaadatuna: kui palju oma laenatud koodi aktiivselt juhite ja kui palju lasete usu peale sisse. Kalduge liiga kontrolli poole ja upute käsitsi ülevaatusse, jääte turbeparandustes maha ja aeglustate meeskonda, keda sõltuvused pidid kiirendama. Kalduge liiga kiiruse poole ja ärkate ühel päeval auditeerimatu uuendamatu graafi ning litsentsirikkumisega, mida te juristile seletada ei oska. Lahendus on hoiak, mitte fikseeritud punkt: lukustage ja taasesitage kõik, uuendage pidevalt väikeste sammudega, võtke vähe peale ja jõustage poliitika juhitavas pudelikaelas. See kombinatsioon ostab nii kiiruse kui ka turvalisuse ja see vahetus tasub mahus ära.

## Küsimused meeskonnaga arutamiseks

1. **Mis on teie tegelik uuendamisrütm ja kas sunnitud hädauuendus võtaks tunde või nädalaid?** Enamik meeskondi ei suuda sellele ausalt vastata, kuni kriitiline haavatavus küsimuse sunnib. Peatükk käsitleb püsivat automaatset väikeste sammudega uuendamist turvalise teena ja harva suurt pauku uuendust ohtlikuna, sest lünk, mille lahti lasete, on lünk, mida peate hiljem surve all sprintima. Tooge tõendid: mitu sõltuvust on rohkem kui ühe peamise versiooni võrra maha jäänud ja kui kaua võttis viimane oluline uuendus tegelikult. Arutage, kas saate võtta automaatse uuendaja, kuidas pakettite madala riskiga muudatused, et inimesed ei lülituks välja, ja millist testimist vajate, et automaatne ühendamine oleks turvaline. Vastus peaks muutma, kuidas inseneeriaaega eelarvestate, tehes harvast kriisist rutiinse iganädalase maksu. Kui aus vastus on „nädalaid“, on see risk, mida nimetada nüüd, mitte avastada keset intsidenti.

2. **Kui praegu teatataks tõsisest haavatavusest levinud teegis, kui kiiresti suudaksite loetleda iga puudutatud artefakti, mida käitate?** Sellele küsimusele vastamiseks SBOM olemas ongi ja vastuse kiirus on tarneahela küpsuse otsene mõõt. Ilma inventuurita jääte hoidlate grepimise ja meeskondade küsitlemise juurde, mis võtab päevi, mida teil kella tiksudes ei pruugi olla. Tooge konkreetne signaal: kas genereerite iga ehituse kohta SBOM-i, kus seda hoitakse ja kas saate täna tegelikult kõigi vastu päringu teha? Arutage, kas teate mitte ainult otseseid sõltuvusi, vaid transitiivset graafi, sest haavatav pakett on tavaliselt see, mida te pole kunagi nimetanud. Vastus otsustab, kas järgmine intsident on päring või tuleõppus, ja võimekus tasub ehitada enne, kui seda vajate. Valitsused nõuavad seda nüüd just sel põhjusel.

3. **Kuidas otsustate, kas uus sõltuvus on väärt kasutuselevõttu, ja kas kõik rakendavad sama latti?** Peatükk väidab, et iga sõltuvus on püsiv kohustus sama palju kui mugavus ja odavaim hallata on see, mida te pole lisanud. Ometi on enamikus meeskondades otsus nähtamatu: insener vajab funktsiooni, leiab paketi ja lõunaks on see lukufailis ilma selle hoolduse, litsentsi, turbeajaloo ega jalajälje ülevaatuseta. Tooge näiteid oma graafist pakettidest, mille kasutuselevõttu keegi ei mäleta ega saaks täna kaitsta. Arutage, kas kirjalik hindamise kontrollnimekiri ja heakskiidetud teekide nimekiri (peatükk 10.3) aitaksid või lisaksid ainult hõõrdumist ning kus on piir triviaalsete abivahendite, mille peaksite ise kirjutama, ja päris taristu vahel, millest tasub sõltuda. Vastus kujundab meeskonna pikaajalist koormat, üks väike otsus korraga.

4. **Kas te juhite tegelikult transitiivseid sõltuvusi või ainult neid, mida nimetasite?** Suurem osa riskist elab taseme võrra allpool, pakettides, mida teie paketid sisse tõmbasid, ning teemantkonflikt, kus kaks teeki nõuavad ühise abiteegi ühildumatuid versioone, võib blokeerida uuenduse halvimal võimalikul hetkel. See loeb suures mahus, sest üks lappimatu transitiivne pakett võib külmutada turbeparanduse sadades hoidlates, ja konkureeriv tõmme on päris: kogu graafi esile toomine ja kinnitamine maksab pidevat vaeva, selle eiramine aga vahetab vaeva aeglase võla kogunemise vastu, mis ilmneb lahendamatu uuendusena. Tooge tõendid: kas tööriistad suudavad printida täieliku puu ja selgitada, miks mingi pakett on olemas ja kes selle sisse tõmbas, ning mitu erinevat versiooni levinumatest teekidest täna koos eksisteerib? Suurettevõtte ja riigiasutuse puhul lisage, kas inventuur ja poliitika ulatuvad üldse transitiivsete komponentideni, sest nõue teada, mis tarkvaras on, on mõttetu, kui pool graafist on teile nähtamatu. Vastus ütleb, kas järgmine sunnitud uuendus on rutiinne ühendamine või mitme meeskonna väljakaevamine.

5. **Kust paketid tegelikult tulevad ja mis takistab ründajal üht sisse libistada?** Iga ehitus, mis tõmbab otse avalikust internetist, pärib selle katkestused, tagasi tõmmatud versioonid ja kaks konkreetset rünnakut: sõltuvuste segadus, kus ehitustööriist tõmbab teie privaatset varjutava avaliku paketi, ja trükiveakaaperdus, kus pahatahtlik pakett on populaarsest ühe klahvivajutuse kaugusel. See loeb suurele meeskonnale, sest üks mürgitatud tõmme võib levida kogu teie omandisse enne, kui keegi märkab, ja kompromiss on päris: sisemine register või vahemäluga peegel annab poliitika pudelikaela ja isoleerituse ülesvoolust, kuid see on taristu, mida keegi peab käitama ja ajakohasena hoidma. Tooge konkreetne signaal: kas sisemised paketinimed on nimeruumiga ja selgelt sisemisele allikale kinnitatud, kas on lubatute nimekiri ja kas uus väljalase saab enne kasutamist lühikese karantiini? Riigiasutustele ja reguleeritud ostjatele siduge see heakskiidetud tarkvara nimekirja ja otsese internetita hoiakuga, mida hanked üha enam nõuavad, ning olge aus, kas praegune seadistus läbiks täna selle lati.

6. **Kas suudate tegelikult taasesitada ja tõestada, kuidas teie artefaktid ehitati?** Krüptograafiliste räsidega hoidlasse pandud lukufail peaks tegema ehitusest funktsiooni, samad sisendid annavad igas masinas sel ja järgmisel aastal sama väljundi, ning päritolu peaks laskma igaühel kontrollida, et artefakt tuli tõesti teie torustikust ja lähtekoodi commit'ist. See loeb, sest taasesitamatu ehitus muudab tootmisvea lahendamatuks müsteeriumiks ja jätab teid suutmatuks tõestada, et võltsimist ei toimunud, ning vastukaal on vaev kindluse vastu: ranged lukufaili paigaldused, allkirjastatud tõendid ja SLSA-ga joondatud päritolu maksavad seadistust ja distsipliini, mida „paigalda lihtsalt uusim“ voog väldib. Tooge tõendid: kas pidev lõimimine kukub läbi, kui lukufail ja manifest on vastuolus, kas genereerite ja talletate iga ehituse kohta SBOM-i ja allkirjastatud päritolukirje ning kas keegi on kunagi ühte kontrollinud? Suurettevõtte ja eriti riigiasutuse tööl istuvad päritolu ja SBOM üha enam hankenõuetes, nii et aus vastus siin otsustab, kas jääte pakkumiskõlblikuks või teid jäetakse välja.

## Sektori vaade

**Idufirma.** Väikese meeskonnaga ja platvormirühmata toetuge protsessi asemel vaikeväärtustele ja automatiseerimisele. Pange lukufailid hoidlasse esimesest päevast, lülitage sisse automaatne uuendaja, mis pakettib parandused ja ühendab roheliste testide korral automaatselt, ning hoidke pakettide lisamiseks üht kerget reeglit: eelistage igavaid hästi hooldatud teeke ja mõelge väikeste puhul kaks korda. Sisemist registrit te veel ei ehita ja see on korras, kuid juba hoidlasse pandud räsid kaitsevad teid: mürgitatud versioon lihtsalt ei paigaldu.

**Väikeettevõte.** Kui pole sõltuvusspetsialisti ja eelarve on kitsas, ostke distsipliin, mitte ärge ehitage seda. Toetuge uuendamise automatiseerimisele, mida teie majutus ja koodiplatvorm juba pakuvad, eelistage väikest küpsete teekide kogumit, et uuendused püsiksid odavad, ja kasutage torustikus tasuta SBOM-generaatorit, et saaksite vastata „kas see puudutab meid?“ ilma selleks mehitamata. Kulutage napp tähelepanu litsentsikontrollidele ja triviaalsete pakettide lisamata jätmisele, mida saaksite ise tosina reaga kirjutada.

**Suurettevõte.** Probleem on järjepidevus paljude meeskondade vahel: ühine sisemine register, mis peegeldab avalikku ökosüsteemi ja jõustab litsentsi-, allika- ja versioonipoliitikat ühes pudelikaelas, pluss kureeritud kuldsete teekide kogum vaikimisi ja dokumenteeritud erandite tee kõigele muule. Väljastage iga ehituse kohta SBOM kesksesse hoidlasse, nii et üks päring vastab kogu omandi avatusele, rullige koordineeritud uuendused automaatsete tõmbetaotlustega ja käsitlege sõltuvuste tervist mõõdetud juhitud portfellina, mitte hoidlapõhise õnnetusena.

**Riigisektor.** Hankereeglid ja avalik vastutus kujundavad kõike. Nõudke, et tarnijad edastaksid iga väljalaskega masinloetava SBOM-i ja SLSA-ga joondatud ehituse päritolu, paigaldage sisemiselt ainult heakskiidetud tarkvara nimekirjast, mida teenindab peegel ilma otsese teeta avalikku internetti, ning eelistage stabiilse hoolduse ja selge litsentsiga sõltuvusi, sest süsteem võib töötada viisteist aastat ja peab olema kogu selle aja lapitav. Planeerige eluea lõpu migratsioonid teadlikult, mitte hädaolukorrana, ja hoidke kirjeid, mis lasevad audiitoril jälitada iga tarnitud artefakti allikani.

## Näited

**Idufirma.** Kuue inimesega idufirma tarnib veebirakendust, mis on ehitatud raamistikule, makseteegile ja umbes üheksasajale transitiivsele paketile, mida pole kunagi uuritud. Platvormirühma nad endale lubada ei saa, seega toetutakse automatiseerimisele: lukufailid on hoidlas esimesest päevast, automaatne uuendaja pakettib parandused ja ühendab need roheliste testide korral ning kord kuus võetakse tund kogunenud peamise versiooni tõusude ülevaatamiseks. Nende ühelõiguline sõltuvuste lisamise reegel on enamasti „eelista igavaid hästi hooldatud teeke ja mõtle väikeste puhul kaks korda“. Kui populaarne pakett kompromiteeriti, tähendasid hoidlasse pandud lukufaili räsid, et mürgitatud versioon lihtsalt ei paigaldunud, ning intsidendist loeti, mitte ei elatud seda läbi.

**Suurettevõte.** Neljasaja hoidlaga pank käitab sisemist paketiregistrit, mis peegeldab avalikku ökosüsteemi ja jõustab poliitikat selles pudelikaelas. Kureeritud kuldsete teekide kogum, üks heakskiidetud logimisraamistik, üks HTTP klient, üks JSON parser, on vaikimisi ja kõik muu nõuab dokumenteeritud erandit. Inner-source mudel laseb igal meeskonnal nendesse ühistesse teekidesse panustada, väike platvormirühm aga omab nende tervist. Koordineeritud uuendused rullivad turbepaiga üle kõigi neljasaja hoidla automaatsete tõmbetaotlustega mõne päevaga ja iga ehitus väljastab SBOM-i kesksesse hoidlasse. Kui teatatakse kriitilisest haavatavusest, käivitatakse üks päring ja teatakse avatust enne, kui uudistetsükkel lõppeb.

**Riigisektor.** Föderaalasutus hangib tarkvara päritolu ja SBOM nõuete alusel, mis on jälitatavad täidesaatva korralduseni 14028. Tarnijad peavad iga väljalaskega edastama masinloetava SBOM-i ja demonstreerima SLSA raamistikuga joondatud ehituse päritolu, nii et asutus saab kontrollida, et iga artefakt tuli väidetud allikast. Sisemiselt tohivad arendajad paigaldada ainult heakskiidetud tarkvara nimekirjast, mida teenindab sisemine peegel ilma otsese teeta avalikku internetti. Pikaajaline toetatavus juhib valikuid: eelistatakse stabiilse hoolduse ja selge litsentsiga sõltuvusi, sest süsteem võib töötada viisteist aastat ja peab olema kogu selle aja lapitav. Kui komponent jõuab eluea lõppu, asendab planeeritud migratsioon selle, mitte hädaolukord.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Sõltuvuste distsipliini tasuvust mõõdetakse enamasti katastroofides, mida ei juhtu. Hoidlasse pandud lukufail ja taasesitatav ehitus maksavad peaaegu midagi kasutusele võtta ja kõrvaldavad terve klassi „minu masinas töötab“ defekte ja taasesitamatuid tootmisvigu, millest igaüks võib põletada päevi vanemate inseneride aega. Automaatne uuendamisrütm muudab aeg-ajalt mitmenädalase hädauuenduse, selle, mis seiskab teekaardi ja kurnab meeskonna, püsivaks väikeste ühendatud muudatuste vaikseks suminaks. Paljude hoidlate portfellis on see nihe harvalt-ja-tohutult sageli-ja-pisikesele üks suurima hoovaga protsessimuudatusi, mis inseneriorganisatsioonil saadaval on.

Omamise kogukulu argument räägib sellest, mida kannate aastaid, mitte mida kulutate selles sprindis. Hallamata sõltuvused kogunevad vaikselt: vananenud versioonid, mida ei saa enam ilma ümberkirjutuseta uuendada, litsentsid, mis tekitavad õigusriski, mida keegi pole hinnastanud, ja nii sassis graaf, et üks nõutav paik käivitab purustavate muudatuste kaskaadi. Selle mittetegemise kulu saabub korraga ja halvimal ajal, turbeintsidendi, auditi või sunnitud migratsiooni ajal, kui aastate edasilükatud hoolduse arve koos intressiga maksmisele tuleb. Juhtkonnale põhjendamiseks raamistage see nende keeles: taasesitatavad ehitused vähendavad intsidentide kulu, SBOM-id lõikavad haavatavusele reageerimise aja päevadelt minutitele ning heakskiidetud teegid pluss päritolu hoiavad teid kõlblikuna reguleeritud ja riiklikele lepingutele, millest muidu välja jääksite.

## Antimustrid ja lõksud

- **Lukufail puudub või pole hoidlas:** ehitused lahendavad iga kord uuesti, nii et keegi ei suuda usaldusväärselt taasesitada, mida tarniti või mis katki läks.
- **Ujuv „latest“ tootmises:** mis iganes register sel minutil serveeris, saab teie väljalaskeks, üle vaatamata ja jälitamatu.
- **Mitte kunagi uuendamine, kuni sunnitud:** aastate triiv variseb üheks hirmsaks kõrge riskiga hädauuenduseks haavatavuse surve all.
- **Uuendusrobotist väsimus:** pakettimata tõmbetaotluste tuletõrjevoolik õpetab meeskonna kõiki eirama, ka kiireloomulisi.
- **Sõltuvuste laialivalgumine:** pakettide refleksiivne lisamine triviaalsete funktsioonide jaoks, kasvatades hooldamatut graafi ja laia ründepinda.
- **Inventuur puudub:** ilma SBOM-ita tähendab „kas see puudutab meid?“ päevi käsitsi arheoloogiat hoidlates.
- **Avaliku registri pime usaldamine:** otsesed tõmbed avavad teid katkestustele, tagasitõmbamistele, sõltuvuste segadusele ja trükiveakaaperdusele.
- **Transitiivsete sõltuvuste eiramine:** ainult nimetatu juhtimine, samal ajal kui suurem osa riskist peitub taseme võrra allpool.
- **Kontrollimata litsentsid:** koodi sissetõmbamine, mille litsents on vastuolus tarnimisviisiga, avastatakse alles auditil või omandamisel.

## Küpsusmudel

- **Tase 1, algatamine:** sõltuvusi lisatakse vabalt hindamata. Hoidlas lukufaili pole, ehitused pole taasesitatavad, uuendatakse ainult sunnitud hädaolukorras ja keegi ei suuda loetleda, mida tarkvara sisaldab.
- **Tase 2, arendamine:** mõned meeskonnad panevad lukufailid hoidlasse ja saavad enamasti taasesitatavad ehitused ning veidi automatiseerimist avab uuendamise tõmbetaotlusi, kuid praktika on hoidlati ebajärjekindel. Litsentside ja transitiivse riski teadlikkus on mitteametlik, ühist poliitikat, inventuuri ega kontrolli pakettide päritolu üle pole.
- **Tase 3, standardimine:** tavad on dokumenteeritud ja kogu organisatsioonis jõustatud. Automaatne uuendaja töötab püsiva rütmiga mõistliku pakettimisega, ehitused paigaldavad rangelt lukufailidest ja kukuvad läbi, kui lukufail ja manifest on vastuolus, iga ehituse kohta genereeritakse SBOM, sisemine register jõustab allika- ja litsentsipoliitikat ning uusi sõltuvusi hinnatakse kirjaliku kontrollnimekirja järgi, mida iga meeskond rakendab.
- **Tase 4, juhtimine:** sõltuvuste omandit mõõdetakse ja juhitakse andmetega lähtetasemete suhtes. Jälgitakse versioonimahajäämust (mitu sõltuvust on rohkem kui ühe peamise versiooni võrra maas), keskmist aega kriitilise haavatavuse lappimiseks kõigis artefaktides, automaatsete uuenduste ühendamise määra, SBOM-i katvust tarnitud ehituste protsendina ning lahendamata teemantkonfliktide ja poliitikaerandite arvu. Need mõõdikud väravdavad väljalaskeid ja juhivad, kuhu vaev läheb, nii et uuendamist ja parandamist juhitakse tõendite, mitte valjuhäälseima järgi.
- **Tase 5, orkestreerimine:** sõltuvuste haldamist täiustatakse pidevalt ja see on organisatsioonis lõimitud. Ehituse päritolu ja tõendid jäädvustatakse ja kontrollitakse, SBOM-e saab päringuga kogu portfellis kasutada koheseks haavatavusele reageerimiseks, koordineeritud uuendused rulluvad automaatselt üle paljude hoidlate, kuldsed teegid on kureeritud ja sisemiselt avatud lähtekoodiga ning kogu süsteem kohaneb ökosüsteemi, ohtude ja hankenõuete nihkudes.

## Arutelumõtted

1. Kus on teie meeskonnale õige piir väikese abivahendi ise kirjutamise ja selle jaoks sõltuvuse võtmise vahel?
2. Kui lõdvad või ranged peaksid versioonipiirangud olema ja kas vastus erineb rakenduste ja avaldatud teekide puhul?
3. Kas madala riskiga parandusuuendused peaksid roheliste testide korral automaatselt ühinema ja mida testikomplekt vajaks, et see oleks turvaline?
4. Kas sisemine register või peegel on teie organisatsiooni suuruse ja riskiprofiili jaoks käitamiskulu väärt?
5. Kuidas seaksite prioriteedid, milliseid sõltuvusi maksimaalse kontrolli jaoks sisse tuua ja millised jätta avalikku registrisse?
6. Mida kuluks, et genereerida ja tegelikult kasutada SBOM-i igale tarnitud artefaktile, alates sellest kvartalist?

## Põhijäreldused

- Suurem osa teie tarkvarast on laenatud kood; selle hea haldamine on tuumne inseneeriadistsipliin, mitte järelmõte.
- Pange lukufailid hoidlasse ja nõudke taasesitatavaid deterministlikke ehitusi, et samad sisendid annaksid alati sama väljundi.
- Uuendage pidevalt väikeste automaatsete sammudena, mitte harvade sunnitud hirmsate hüpetena.
- Lisage sõltuvusi teadlikult kirjaliku lati järgi; odavaim hallata on see, mida te pole kunagi peale võtnud.
- Genereerige SBOM ja jäädvustage päritolu, et teaksite alati, mis tarkvaras on ja kust see tuli.
- Juhtige allikaid sisemise registriga, et kaitsta segaduse, trükiveakaaperduse ja ülesvoolu rikete eest.

## Viited ja lisalugemine

- USA täidesaatev korraldus 14028, *Improving the Nation's Cybersecurity* (2021)
- National Institute of Standards and Technology (NIST), *Secure Software Development Framework* (SP 800-218)
- SLSA (Supply-chain Levels for Software Artifacts) raamistiku spetsifikatsioon, Open Source Security Foundation
- OWASP CycloneDX spetsifikatsioon ja SPDX spetsifikatsioon SBOM-vormingute jaoks
- Tom Preston-Werner, *Semantic Versioning Specification (SemVer)*
- Reproducible Builds projekti dokumentatsioon
- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate: The Science of Lean Software and DevOps*
