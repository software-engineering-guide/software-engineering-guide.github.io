# 10.4 Suurte ja pikaealiste süsteemide säilitamine

## Ülevaade ja motivatsioon

Enamik tarkvarainseneeria kirjutisi räägib uute asjade ehitamisest. Kuid enamik maailma olulisest tarkvarast on vana, suur ja ikka töös: maksusüsteemid, toetuste väljamaksed, lennuliikluse juhtimine, pangandussüdamikud, tööstuslik juhtimine ja igapäevaelu taristu. Need süsteemid töötavad rutiinselt kümme, kakskümmend või kolmkümmend aastat. See on palju kauem kui kellegi nende ehitaja ametiaeg ja sageli kauem kui ettevõtted ja keeled, mis neid tootsid. Selliste süsteemide säilitamine tähendab nende hoidmist töökindlana, turvalisena, mõistetuna ja muudetavana, üle aastakümnete ja töötajate põlvkondade. See on üks valdkonna raskemaid ja vähim hiilgavaid distsipliine ning selline, kus suured ettevõtted ja valitsused kannavad raskeimat koormat.

Miks see loeb suurte organisatsioonide jaoks rohkem? Kohustuste järjepidevus. Idufirma saab oma tarkvara ümber kirjutada või hüljata. Riigivalitsus ei saa lõpetada pensionide maksmist, kuni refaktoreerib. Ettevõtetele ja asutustele kuuluvad süsteemid, mille rikke tagajärgi mõõdetakse elatises, ohutuses või avalikus usalduses. Ja neile kuulub paljusid neist korraga, mehitatud inimestega, kes liituvad ja lahkuvad aastakümnete jooksul. Kesksed ohud ei ole eksootilised. Need on süsteemi mõistvate inimeste aeglane erosioon ([bussifaktor](https://en.wikipedia.org/wiki/Bus_factor), kui vähestel inimestel peaks lahkuma, enne kui süsteemi teadmine on kadunud), dokumenteerimata teadmiste kuhjumine mõne pea sisse, tehnoloogiapinu lagunemine [eluea lõpu](https://en.wikipedia.org/wiki/End-of-life_(product)) poole ning halvatus, mis tekib, kui süsteem muutub liiga kriitiliseks puudutamiseks ja liiga halvasti mõistetuks ohutuks muutmiseks.

See peatükk räägib haldurlusest: tahtlikust, hiilgamatust tööst, millega aidata süsteemil oma autoritest graatsiliselt üle elada. See katab omandi järjepidevuse ja bussifaktori leevendamise, planeeritud [iganemise](https://en.wikipedia.org/wiki/Deprecation) ja kasutusest kõrvaldamise, teadmiste edastamise, aastakümnete pikkuste süsteemide eripärased väljakutsed ning pideva tasakaalustamise innovatsiooni ja stabiilsuse säilitamise vahel, millest kodanikud ja kliendid sõltuvad.

## Põhiprintsiibid

- **Igal kriitilisel süsteemil on alati omanik.** Omand on pidev määramine, mitte mälestus sellest, kes selle kirjutas.
- **Teadmine, mis elab ühes peas, on risk, mitte vara.** Institutsionaliseerige mõistmine enne, kui inimene lahkub.
- **Igav on omadus.** Pikaealiste kriitiliste süsteemide puhul edestavad stabiilsus ja ennustatavus sageli uudsust.
- **Planeerige lõppu alguses.** Iga süsteem pensionistatakse või asendatakse; kavandage ja dokumenteerige selle päeva jaoks.
- **Muutus on viis, kuidas püsite ohutuna.** Süsteem, mida on liiga hirmus puudutada, ebaõnnestub juba; võime muuta on ellujäämisomadus.
- **Järjepidevus elab indiviidid üle.** Kavandage meeskonnad, dokumentatsioon ja protsessid nii, et ükski üksik lahkumine ei ole kriis.
- **Usaldus on tõeline toode.** Kodanikele ja klientidele suunatud süsteemide puhul on aja jooksul hoitud töökindlus ja õiglus missioon.

## Soovitused

### Looge haldurlus ja omandi järjepidevus

Määrake selge, praegune omand igale süsteemile, mis loeb. Omage meeskonna, mitte indiviidi tasandil, et omand elaks lahkumised üle. Hoidke [teenusekataloogi](https://en.wikipedia.org/wiki/Service_catalog), mis salvestab iga süsteemi kohta, kes seda omab, mida see teeb, millest see sõltub ja kui kriitiline see on. Vaadake omand regulaarselt üle ja ärge iial laske süsteemil muutuda orvuks. Omanikuta kriitiline süsteem on hädaolukord, mis ootab juhtumist. Kui meeskonnad reorganiseeruvad, andke omand üle tahtlikult, üleandmisega, mitte eeldusega. Kõige kriitilisemate pikaealiste süsteemide puhul veenduge, et omand hõlmab mitte ainult käitamist, vaid võimet süsteemi mõista ja muuta, nii et haldurlus ei laguneks lihtsaks lapsehoidmiseks.

### Leevendage bussifaktorit ja võtmeisiku riski

Mõõtke aktiivselt ja vähendage teadmiste kontsentratsiooni. Kui ainult üks inimene saab süsteemi juurutada, siluda või muuta, on see sama päris [üksik rikkepunkt](https://en.wikipedia.org/wiki/Single_point_of_failure) nagu mis tahes riistvara. Vähendage seda paaristööga ja rotatsiooniga, kohustusliku koodiülevaatusega, jagatud valvega ja tahtliku reegliga, et ühelgi kriitilisel ülesandel ei ole täpselt üht võimekat inimest. Õpetage ristikoolitusega, et vähemalt kaks (eelistatavalt kolm) inimest saavad täita iga olulist funktsiooni. Käsitlege võtmeisiku lahkumist ettenähtava sündmusena, milleks valmistute pidevalt, mitte šokina, mida neelate. Dokumentatsioon aitab. Kuid töötav teadmine, mis on meeskonnas tegeliku praktika kaudu levinud, on palju vastupidavam kui dokumendid, mida keegi pole harjutanud.

### Institutsionaliseerige teadmiste edastamine

Jäädvustage teadmine, mis muidu inimestega lahkuks. Keskenduge esmalt teadmisele, mida on raske rekonstrueerida: miks otsuseid tehti, millised alternatiivid lükati tagasi ja miks, kus on teravad servad ja kriitilised kavalused, millele ülejäänud süsteem vaikselt toetub, ning kuidas süsteem stressi all käitub. Kasutage arhitektuuriotsuste kirjeid, et säilitada valikute taga olev arutluskäik, mitte ainult valikuid. Hoidke [käsiraamatuid](https://en.wikipedia.org/wiki/Runbook) ja operatiivdokumentatsiooni süsteemi lähedal ning harjutage neid regulaarselt, et need püsiksid tõesed. Ehitage sisseelamisteid, mis viivad uued haldurid tõelise pädevuseni. Käsitlege lahkumisi teadmiste edastamise sündmustena tõelise üleandmisajaga. Pidage meeles, et [vaikiv teadmine](https://en.wikipedia.org/wiki/Tacit_knowledge), tunnetus süsteemi kohta, edastatakse peamiselt tegemise kaudu koos kellegagi, kellel see on, seega kattuge lahkuvate ja saabuvate haldurite ajad, kus saate.

### Hallake iganemist, kasutusest kõrvaldamist ja eluea lõppu

Planeerige lõppe tahtlikult. Kui otsustate süsteemi pensionistada või asendada, käsitlege sulgemist omaette projektina: tuvastage iga tarbija ja sõltuvus, pakkuge migratsiooniteed ja realistlikku ajakava, suhelge selgelt ja korduvalt ning toetage tarbijaid ülemineku kaudu. Vältige lõksu, kus vana ja uut süsteemi käitatakse igavesti paralleelselt, sest keegi ei tee rasket tööd vana välja lülitamiseks. Määrake selgesõnaline vastutus kasutusest kõrvaldamise lõpetamise eest. Säilitage andmed, kirjed ja võime vastata küsimustele pensionistatud süsteemi kohta kaua pärast selle töö lõppemist, eriti kus kehtivad õiguslikud säilitamisreeglid. Halvasti tehtud sulgemine jätab maha zombi-süsteemid, mida ei hooldata, kuid millele ikka toetutakse: halvim kõigist maailmadest.

### Säilitage süsteeme aastakümneid

Süsteemide puhul, mis peavad töötama kakskümmend või kolmkümmend aastat, planeerige elada üle kõik: algne meeskond, tarnijad, keeleökosüsteem ja riistvara. Eelistage [avatud standardeid](https://en.wikipedia.org/wiki/Open_standard) ja dokumenteeritud liideseid patenteeritud mustadele kastidele, et tulevastel hooldajatel oleks võimalus. Modulariseerige, et osi saaks asendada ükshaaval, mitte kõik-või-mitte-midagi [ümberkirjutamisega](https://en.wikipedia.org/wiki/Rewrite_(programming)), mis on liiga riskantne iial proovimiseks. Hoidke süsteemi pidevalt hooldatuna. Väikeste sammudega värskena hoitud süsteem jääb jätkusuutlikuks. Süsteem, mis on külmutatud „sest see töötab“, muutub vaikselt hooldamatuks, kui selle pinu vananeb toest välja. Hoidke ka oskusi seda käitada: tõeliselt vana tehnoloogia puhul õpetage järeltulijaid tahtlikult, mitte lootke, et viimane ekspert iial pensionile ei lähe.

### Tasakaalustage innovatsiooni stabiilsuse ja usaldusega

Eristage oma varade osi, kus uudsus loob väärtust, osadest, kus stabiilsus on väärtus. Südamikusüsteemid, millest kodanikud ja kliendid igapäevaselt sõltuvad, premeerivad tavaliselt töökindlust, tagasiühilduvust ja ettevaatlikku muutust, mitte põnevaid ümberkirjutamisi. Investeerige innovatsiooni servadele (uued kanalid, uued funktsioonid, uued liidesed), hoides samal ajal püsivat tuuma stabiilsena ja hästi mõistetuna. Muutke tuuma, jah, kuid väikeste, tagasipööratavate, hästi testitud sammudega, mitte kangelaslike hüpetega. Eesmärk on süsteem, mis on nii usaldusväärne kui areneda suutev: iial nii külmunud, et see [mädaneb](https://en.wikipedia.org/wiki/Software_rot), iial nii pidevalt muudetud, et see muutub ebausaldusväärseks.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| Hoia ja hoolda vana süsteemi | Säilitab institutsionaalse teadmise; väike häiring; tõestatud töökindlus | Vananev pinu; napid oskused; kasvav risk, kui hooldamata |
| Suure paugu ümberkirjutamine | Värske pinu; vabaneb kogunenud rämpsust | Väga kõrge ebaõnnestumise määr; kaotab rasketööga saadud äärejuhtumite teadmise |
| Järkjärguline moderniseerimine | Pidev riski vähendamine; hoiab töös | Aeglane; nõuab püsivat rahastust ja distsipliini |
| Dokumentatsioonirohke edastamine | Selge, otsitav kirje | Laguneb, kui hooldamata; jätab märkamata vaikiva teadmise |
| Inimpõhine edastamine (paaristöö/rotatsioon) | Püsiv töötav teadmine; vastupidavad meeskonnad | Maksab praegust tootlikkust; vajab tahtlikku ajastamist |
| Külmuta kriitiline tuum | Maksimaalne stabiilsus lühiajaliselt | Pinu vananeb hooldamatuks; kasvab liiga hirmsaks puudutada |

Määrav kompromiss on stabiilsus versus areng ja naiivsed lahendused ebaõnnestuvad mõlemad. Külmutage kriitiline süsteem selle kaitsmiseks ja tagate, et see muutub lõpuks hooldamatuks ja ebaturvaliseks. Kirjutage see moderniseerimiseks täielikult ümber ja kutsute esile kõrge ebaõnnestumise määra, mille poolest suure paugu asendused on kurikuulsad, ning heidate kõrvale aastakümnete kodeeritud äärejuhtumite teadmise, mida keegi ei mäleta olevat. Püsiv tee on pidev, järkjärguline muutus: hoidke süsteem elus ja liikumas väikeste sammudega, nii et see iial ei vanane toest välja ega vaja kunagi hirmuäratavat hüpet. Teadmiste edastamine on sarnane kompromiss dokumentide lihtsuse ja kogetud kogemuse püsivuse vahel. Vastus on mõlemad: kogetud, meeskonna hoitud teadmine selgroona ja dokumendid viitena.

## Küsimused meeskonnaga arutamiseks

1. **Millistel teie kriitilistel süsteemidel pole praegu praegust, nimetatud meeskonnaomanikku?** Omand on pidev määramine, mitte mälestus sellest, kes koodi kirjutas, ja omanikuta kriitiline süsteem on hädaolukord, mis ootab juhtumist ning mida märgatakse alles siis, kui see katki läheb. Käige läbi oma teenusekataloog (või ehitage see) ja kontrollige, et iga süsteem salvestab, kes seda omab, millest see sõltub ja kui kriitiline see on. Tooge tõendid: valige kolm olulist süsteemi ja proovige nimetada vastutav meeskond ning viimane kord, kui omandit üle vaadati. Kus süsteem on orvuks jäänud või kus reorganiseerimine selle vaikselt maha jättis, määrake omand tahtlikult tõelise üleandmisega, mitte eeldusega. Veenduge, et omand hõlmab võimet süsteemi mõista ja muuta, nii et haldurlus ei laguneks lihtsaks lapsehoidmiseks.

2. **Kui asendate süsteemi, kes vastutab tegelikult vana välja lülitamise eest?** Igavene paralleelkäitus on levinud ja kallis rike: vana ja uut süsteemi käitatakse külg külje kõrval määramata ajaks, sest keegi ei oma sulgemist, jättes teid hooldama kahte süsteemi ja saama kummagi ohutuse. Käsitlege iga sulgemist hallatud projektina nimetatud vastutusega kasutusest kõrvaldamise lõpetamise eest, kaardistatud tarbijate nimekirjaga, migratsiooniteega ja realistliku ajakavaga. Tooge tõendid: mitu „ajutist“ paralleelkäitust või pooleldi pensionistatud süsteemi tõmbab teie varades täna ikka hooldust? Säilitage andmed ja kirjed õiguslike säilitamisreeglite täitmiseks kaua pärast süsteemi töö lõppemist, kuid ärge laske säilitamisel muutuda ettekäändeks iial lõpetamata jätmiseks. Halvasti tehtud sulgemine jätab maha zombi-süsteemid, mida ei hooldata, kuid millele ikka toetutakse, halvim kõigist maailmadest.

3. **Milliseid oskusi teie pikaealiste süsteemide jaoks tööturg lõpetab pakkumast ja milline on teie järjepidevuse plaan?** Süsteemid, mis töötavad kakskümmend või kolmkümmend aastat, elavad üle oma keeleökosüsteemid, oma tarnijad ja vana pinu mõistvate inimeste karjäärid ning turg ei anna teile usaldusväärselt asendajaid. Vähendage bussifaktorit tahtlikult, et ühelgi kriitilisel funktsioonil ei oleks täpselt üht võimekat inimest, ning õpetage ristiga, et vähemalt kaks, eelistatavalt kolm, inimest saavad täita iga olulist ülesannet. Tooge tõendid: iga vananeva kriitilise süsteemi puhul lugege, kui palju inimesi saab seda ohutult muuta ja kui lähedal on kõige teadlikumad pensionile. Vastus peaks juhtima järeltulijate tahtlikku koolitamist ja tõelist kattumist lahkuvate ja saabuvate haldurite vahel, sest vaikiv teadmine (tunnetus süsteemi kohta) edastatakse peamiselt tegemise kaudu koos kellegagi, kellel see on. Dokumendid on viide; kogetud, meeskonna hoitud teadmine on selgroog.

4. **Millal viimati muutsite oma kõige kriitilisemat pikaealist süsteemi ja kas keegi ikka julgeb?** Süsteem, mida keegi pole aasta aega puudutanud, ei ole stabiilne, see triivib „liiga hirmus puudutada“ lõksu poole, kus iga muudatust kardetakse ja seega pinu vananeb vaikselt toest välja. Suure organisatsiooni jaoks see loeb, sest halvatus liitub: mida pikem külmutus, seda rohkem teadmine hajub ja seda riskantsemaks muutub lõpuks vältimatu muudatus. Tooge tõendid: iga kriitilise süsteemi puhul viimase tahtliku muudatuse kuupäev, väikseima muudatuse suurus, mida keegi täna proovida julgeks, ja kas rutiinse sõltuvuse või turbepaika saaks sel nädalal tarnida ilma kangelastegudeta. Konkureeriv kaalutlus on päris, sest muutus toob ka riski, seega eesmärk ei ole voolavus, vaid väikeste, tagasipööratavate, hästi testitud sammude ühtlane tempo. Ettevõtte ja valitsuse varades, kus külmutatud tuum võib istuda kodanikuteenuse all kümme aastat, käsitlege „me iial ei muuda seda“ punase lipuna, mitte lohutusena, ja rahastage pidevat hooldust, mis hoiab muutmisvõimaluse elus.

5. **Kui suur osa teie varadest töötab tehnoloogial, mis on eluea lõpus või selle lähedal, ja kes seda kella jälgib?** Vananevad käituskeskkonnad, toeta andmebaasid ja hooldusest väljas raamistikud on aeglane rikkeviis, mis muutub äkiliseks kriisiks päeval, mil turbepaik enam ei saabu. Suure meeskonna jaoks on oht, et keegi ei oma horisonti: üksikud meeskonnad paikavad seda, mis katki läheb, kuid keegi ei hoia portfellivaadet, millised pinud kaotavad tarnijatoe ja millal. Tooge tõendid: iga kriitilise süsteemi põhitehnoloogiate inventuur, nende avaldatud eluea lõpu või toe lõpu kuupäevad ja praegune lünk selle vahel, mida käitate, ja selle vahel, mida ikka toetatakse. Pinge on pideva uuendamise kulu ja edasilükkamise riski vahel ning edasilükkamine võidab tavaliselt kuni katastroofiliselt kaotab. Ettevõtte ja valitsuse seadetes, kus hanke ja akrediteerimise tsüklid võivad võtta aasta või rohkem, on eluea lõpu kuupäev, mis tundub kauge, sageli juba teie etteaja sees, seega peab järjepidevuse ja uuendamise töö algama hästi enne kella lõppemist.

6. **Kus teie varades on stabiilsus väärtus ja uudsus kohustus ning kuidas hoiate selle piiri ausana?** Kõik süsteemid ei premeeri sama kohtlemist: südamikusüsteemid, millest kodanikud ja kliendid igapäevaselt sõltuvad, premeerivad tavaliselt töökindlust ja ettevaatlikku muutust, samal ajal kui servad premeerivad eksperimenteerimist, ning nende segiajamine raiskab raha või kutsub esile katkestusi. Suure organisatsiooni jaoks on risk, et ambitsioon ja karjäärstiimulid suruvad põnevad ümberkirjutamised täpselt püsivasse tuuma, mis peaks jääma igavaks. Tooge tõendid: oma varade kaart, mis märgib, kus töökindlus on missioon ja kus uudsus loob väärtust, pluss hiljutised muudatused, mis ületasid selle joone kummaski suunas, ja mida need maksid. Konkureeriv kaalutlus on, et isegi stabiilne tuum peab ikka arenema, seega „stabiilne“ ei tohi muutuda ettekäändeks külmutamiseks. Ettevõtte ja valitsuse kontekstides siduge see piir selgete kriitilisustasemetega ja nimetatud volitusega, kes saab vetostada riskantse ümberkirjutamise süsteemist, mille ebaõnnestumist avalikkus endale lubada ei saa, nii et otsustus ei triivi sellega, kes on sel kvartalil kõige valjem.

## Sektori vaade

**Idufirma.** Käputäie inseneride ja vähese rajaga on teie säilitamisrisk koondunud ühte või kahte inimesse, kes kirjutasid süsteemid, mida te kaotada ei saa, nagu arveldus või autentimine. Kulutage protsessile peaaegu midagi, kuid tehke nüüd odavad, kõrge väärtusega asjad: paarige teine inimene läbi iga kriitilise süsteemi, kirjutage ühelehekülgne arhitektuuriotsuse kirje üllatavate osade kohta ja hoidke käsiraamatut, mida te tegelikult kasutate. Vastupanege kiusatusele midagi ümber kirjutada lihtsalt sellepärast, et see on vana, sest teie suuruses võib südamikusüsteemi ebaõnnestunud ümberkirjutamine ettevõtte lõpetada.

**Väikeettevõte.** Teil pole pühendatud hooldusmeeskonda ja eelarve on kitsas, seega eelistage ostmist ja majutamist ehitamisele kõike, mida peaksite ise säilitama. Eelistage tarnijaid ja avatud standardeid, mis lasevad teil lahkuda, ning hoidke lihtsat kirjet, milline väline süsteem käitab millist kriitilist funktsiooni ja kellele helistada, kui see katki läheb. Kus omate kohandatud koodi, veenduge, et vähemalt kaks inimest (või usaldusväärne töövõtja pluss üks töötaja) seda mõistavad, nii et üksik lahkumine või aegunud toeleping ei jäta teid hätta.

**Suurettevõte.** Teie väljakutse on portfelli skaala: paljud pikaealised süsteemid, paljud meeskonnad ja töötajad, kes rotatsioonivad aastakümnete jooksul. Standardiseerige meeskonnatasandi omand teenusekataloogis, mõõtke bussifaktorit üle varade ja rahastage pidevat järkjärgulist moderniseerimist, mitte panustage suure paugu ümberkirjutamistele. Valitsege eluea lõpu horisonte tsentraalselt, nii et ükski kriitiline pinu ei vanane vaikselt toest välja, ning käitage iga sulgemist auditeeritud projektina nimetatud vastutusega kasutusest kõrvaldamise lõpetamise eest.

**Riigisektor.** Kohustuste järjepidevus on absoluutne: te ei saa lõpetada toetuste maksmist ega lennuliikluse juhtimist, kuni refaktoreerite, ja rikked on avalikud ja tagajärgedega. Hankereeglid suruvad teid avatud standardite, andmete teisaldatavuse ja dokumenteeritud liideste poole, et tulevastel hooldajatel ja tulevastel tarnijatel oleks võimalus. Rahastage tahtlikku järjepidevuse koolitust vanemate tehnoloogiate jaoks, mida tööturg enam ei paku, säilitage pensionistatud süsteemide kirjed seadusjärgse säilitamise täitmiseks ning käsitlege kodanikuteenuste püsivat töökindlust vastutava missioonina, mitte üldkuluna.

## Näited

**Idufirma.** Viie inimesega idufirmal on juba süsteem, mida ta kaotada ei saa: arveldusteenus, mille üks asutaja esimesel kuul kirjutas ja mis nüüd käitab iga kliendi tasu. Ainult see asutaja mõistab seda, seega käsitleb meeskond bussifaktorit päris riskina, mitte komplimendina. Nad paarivad teise inseneri läbi täieliku arveldustsükli, kirjutavad lühikese arhitektuuriotsuse kirje, mis selgitab, miks veider kordusloogika olemas on, ja hoiavad koodi kõrval käsiraamatut, mida nad intsidendi ajal tegelikult harjutavad. Nad vastupanevad selle ümberkirjutamisele lihtsalt sellepärast, et see on vana ja hiilgamatu, ning parandavad seda selle asemel väikeste tagasipööratavate sammudega, nii et teenust, mis hoiab ettevõtte elus, mõistab rohkem kui üks pea.

**Suurettevõte.** Suur kindlustaja käitab poliisihaldussüsteemi, mis kirjutati esmalt aastakümneid tagasi ja on ikka tema äri keskmes. Riskantse täieliku ümberkirjutamise katsetamise asemel modulariseeris see süsteemi hästi määratletud liideste taha ja asendab nüüd ühe komponendi korraga, iga muudatus väike ja tagasipööratav. Igal kriitilisel funktsioonil on vähemalt kolm inimest, kes seda saavad täita. Valve on jagatud. Arhitektuuriotsuste kirjed jäädvustavad, miks süsteem töötab nii, nagu töötab. Kureeritud sisemine kursus viib uued insenerid pädevuseni [pärand](https://en.wikipedia.org/wiki/Legacy_system) pinul ja lahkuvad eksperdid kattuvad järeltulijatega, nii et vaikiv teadmine edastatakse tegemise kaudu.

**Riigisektor.** Riiklik sotsiaalkindlustusamet käitab toetuste väljamaksesüsteeme, mis on töötanud üle kolmekümne aasta ja ei saa peatuda. See salvestab selge meeskonnaomandi teenusekataloogis. See rahastab pidevat hooldust, mitte ei külmuta süsteeme. See õpetab järeltulijaid vanemates tehnoloogiates tahtlikult, sest tööturg neid ei paku. Kui see pensionistab aegunud alamsüsteemi, käitab see sulgemist hallatud projektina: kaardistades iga tarbija, pakkudes migratsioonitoetust, säilitades kirjeid õiguslike säilitamisreeglite täitmiseks ja määrates vastutuse kasutusest kõrvaldamise tegeliku lõpetamise eest, nii et ükski zombi-süsteem ei jää kummitama.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Pikaealiste süsteemide säilitamise tulu tuleb kahe katastroofilise rikkeviisi vältimisest, mis domineerivad nende [omamise kogukulus](https://en.wikipedia.org/wiki/Total_cost_of_ownership). Esimene on äkiline kriis: võtmeisik lahkub, toeta komponent murtakse või orvuks jäänud süsteem ebaõnnestub ilma kellegita, kes seda mõistaks. Teine on ebaõnnestunud megaprojekt: kiirustatud täielik ümberkirjutamine, mis ületab eelarve, tarnib liiga vähe või variseb kokku. Mõlemad on tohutult kallid ja mõlemaid saab suuresti ära hoida ühtlase haldurlusega. Ühe vältitud ümberkirjutamise ebaõnnestumise või kriitilise kodanikuteenuse ühe vältitud pikema katkestuse kulu ületab tavaliselt aastate püsiva hooldusinvesteeringu.

Kasutuselevõtu kulu on jätkuv ja hiilgamatu: uusi funktsioone mitte tootva hoolduse rahastamine, ristkoolituse ja dokumentatsiooniaja eest maksmine, mis vähendab lühiajalist väljundit, ning järkjärgulisse moderniseerimisse investeerimine, mis iial pealkirjadesse ei jõua. *Mittevõtmise* kulu on edasi lükatud ja suurem: kasvav risk, kui pinu vananeb, paisuv võtmeisiku ekspositsioon ja lõpuks sunnitud, kõrge riskiga, kõrge kuluga asendus hädaolukorras. Juhtkonnale juhtumi esitamisel raamistage hooldus ümber „kulukeskusest“ „riskijuhtimiseks süsteemide jaoks, mida organisatsioon kaotada ei saa“. Esitage omamise kogukulu kogu mitmeaastase eluea üle (sealhulgas säilitamine ja lõplik kasutusest kõrvaldamine), mitte ainult ehitus. Ja rõhutage seda: kodanikele ja klientidele suunatud süsteemide puhul ei ole püsiv töökindlus üldkulu. See on usaldus, mis on tegelik toode.

## Antimustrid ja lõksud

- **Kangelashooldaja.** Üks asendamatu inimene, kes süsteemi mõistab; tema lahkumine on eksistentsiaalne sündmus.
- **Külmuta ja unusta.** Kriitilise süsteemi kuulutamine „valmis“, hoolduse lõpetamine ja pinu hooldamatuks vananemise vaatamine.
- **Hukule määratud ümberkirjutamine.** Organisatsiooni panustamine täielikule asendusele, mis heidab kõrvale kodeeritud teadmise ja tavaliselt ületab eelarve või ebaõnnestub.
- **Orvuks jäänud süsteemid.** Kriitiline tarkvara ilma praeguse omanikuta, mida märgatakse alles siis, kui see katki läheb.
- **Dokumentatsiooniteater.** Mahukad dokumendid, mis on aegunud, harjutamata ja mida keegi ei usalda.
- **Igavene paralleelkäitus.** Vana ja uut süsteemi käitatakse külg külje kõrval määramata ajaks, sest keegi ei vastuta sulgemise eest.
- **Vaikiva teadmise kadu.** Ekspertide lahkumise lubamine ilma kattumiseta, nii et tunnetus süsteemi kohta aurustub.
- **Liiga hirmus puudutada.** Süsteem, mida mõistetakse nii halvasti, et iga muudatust kardetakse, mis tagab selle lagunemise.

## Küpsusmudel

**Tase 1: algatamine.** Säilitamine on ad hoc ja reaktiivne. Süsteemid sõltuvad üksikutest kangelastest, omand on meelde jäetud, mitte määratud, ja teadmine elab dokumenteerimata mõnes peas. Vanu süsteeme külmutatakse, kuni need katki lähevad, vananevad pinud märkamatult eluea lõpu poole ning pensionistamisi kuulutatakse välja, kuid iial ei lõpetata.

**Tase 2: arendamine.** Põhipraktikad ilmuvad, kuid varieeruvad meeskonniti. Omand on üles kirjutatud kõige ilmsematele suurematele süsteemidele, mõned käsiraamatud ja dokumentatsioon on olemas ning mõnel kriitilisel funktsioonil on teine võimekas inimene. Hooldus on rahastatud, kuid reaktiivne, ristkoolitus toimub, kui keegi meelde tuletab, ja ühist viisi kõike seda teha organisatsiooni ulatuses pole.

**Tase 3: standardimine.** Haldurluspraktikad on dokumenteeritud ja jõustatud organisatsiooni ulatuses. Meeskonnatasandi omand on salvestatud teenusekataloogis ja elab reorganiseerimised üle. Bussifaktori leevendamine rotatsiooni ja ristkoolitusega on püsiv reegel, arhitektuuriotsuste kirjed ja harjutatud käsiraamatud on oodatud, moderniseerimine on poliitika järgi järkjärguline ning iga sulgemine käib hallatud projektina nimetatud vastutusega kasutusest kõrvaldamise lõpetamise eest.

**Tase 4: juhtimine.** Säilitamist mõõdetakse ja kontrollitakse andmetega lähtetasemete vastu. Jälgite bussifaktorit kriitilise süsteemi kohta, inimeste arvu, kes saavad iga süsteemi ohutult muuta, iga põhitehnoloogia vanust selle eluea lõpu kuupäeva vastu, pideva versus edasi lükatud hoolduse all oleva varade osa ning toppama jäänud paralleelkäituste ja pooleli jäänud kasutusest kõrvaldamiste arvu. Neil mõõdikutel on läved, mis käivitavad tegevuse: süsteem, mis langeb bussifaktori põranda alla või ületab toe lõpu horisondi, saab rahastatud parenduse, ja haldurluse tervist raporteeritakse juhtkonnale koos tarnega.

**Tase 5: orkestreerimine.** Haldurlust täiustatakse pidevalt ja see on lõimitud üle organisatsiooni. Ükski kriitiline süsteem ei ole inimliku rikke üksik punkt, teadmiste edastamine, sealhulgas vaikiv teadmine kattumise kaudu, on rutiinne ning süsteemid arenevad väikeste tagasipööratavate sammudega, nii et ükski ei vanane toest välja. Omand, eluea lõpu jälgimine, järjepidevus ja sulgemise planeerimine on põimitud portfelli ja riskiplaneerimisse, varasid tasakaalustatakse ümber, kui tehnoloogiad ja kohustused nihkuvad, ning mitmeaastaseid süsteeme säilitatakse, hoides inimeste usaldust, kes neist sõltuvad.

## Arutelumõtted

- Kuidas mõõta bussifaktorit tähendusrikkalt ja milline siht on õige erinevate kriitilisuse tasemete jaoks?
- Millal on järkjärguline moderniseerimine tõeliselt teostamatu, muutes ümberkirjutamise väiksemaks riskiks?
- Kuidas rahastada ja tasustada hooldustööd nii, et haldurlus oleks lugupeetud karjääritee, mitte ummiktee?
- Mis on õige viis vaikiva teadmise säilitamiseks, kui viimane ekspert on pensionile minemas ja kattumine pole võimalik?
- Kui kaua peaksite säilitama võime vastata küsimustele pensionistatud süsteemi kohta ja kes selle eest maksab?
- Kus teie varades on stabiilsus väärtus ja uudsus kohustus ning kuidas hoiate selle otsustuse aja jooksul ausana?

## Põhijäreldused

- Enamik olulist tarkvara on vana ja pikaealine; selle säilitamine üle aastakümnete ja töötajate põlvkondade on esmajärgu distsipliin.
- Igal kriitilisel süsteemil on vaja praegust, meeskonnatasandi omandit; orvuks jäänud kriitilised süsteemid on latentsed hädaolukorrad.
- Vähendage bussifaktorit tahtlikult (ühelgi kriitilisel ülesandel ei tohiks olla täpselt üht võimekat inimest) ja edastage vaikivat teadmist kattumise, mitte ainult dokumentide kaudu.
- Hoidke pikaealisi süsteeme pidevalt ja järkjärgult hooldatuna; nende külmutamine ja täielikele ümberkirjutamistele panustamine on mõlemad rikkeviisid.
- Planeerige lõppe hallatud projektidena vastutava lõpetamisega, säilitades andmeid ja kirjeid kohustuste täitmiseks.
- Kodanikele ja klientidele suunatud süsteemide puhul on püsiv töökindlus ja õiglus missioon ning hooldus on riskijuhtimine selle jaoks, mida te kaotada ei saa.

## Viited ja lisalugemine

- Michael Feathers, *Working Effectively with Legacy Code*
- Titus Winters, Tom Manshreck ja Hyrum Wright, *Software Engineering at Google*
- Frederick P. Brooks Jr., *The Mythical Man-Month*
- Nat Pryce ja Steve Freeman, *Growing Object-Oriented Software, Guided by Tests*
- Sam Newman, *Monolith to Microservices*
- Martin Fowler, *Refactoring* ja kirjutised Strangler Fig mustri kohta
- Betsy Beyer jt, *Site Reliability Engineering* ja *The Site Reliability Workbook* (Google)
- Diomidis Spinellis, *Code Reading: The Open Source Perspective*
- U.S. Government Accountability Office, aruanded föderaalse pärand-IT moderniseerimise kohta
