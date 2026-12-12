# 10.12 Avatud lähtekood versus suletud lähtekood

## Ülevaade ja motivatsioon

Peaaegu iga tänapäevane süsteem on segu tarkvarast, mille te kirjutasite, tarkvarast, mille ostsite, ja tarkvarast, mille võtsite tasuta. Kahel kolmest on põhimõtteline valik: kas tarkvara on **avatud lähtekoodiga** või **suletud lähtekoodiga**? **[Avatud lähtekoodiga tarkvara](https://en.wikipedia.org/wiki/Open-source_software) (OSS)** levitatakse litsentsi all, mis annab kõigile õiguse lähtekoodi kasutada, uurida, muuta ja edasi levitada, inimloetavad juhised, mis programmi määratlevad. **Suletud lähtekoodiga tarkvara**, mida nimetatakse ka **[patenteeritud tarkvaraks](https://en.wikipedia.org/wiki/Proprietary_software)**, levitatakse valmistootena, mille lähtekoodi tarnija hoiab privaatsena. Saate õiguse seda litsentsi all käitada, kuid mitte uurida ega muuta, kuidas see töötab. Vahepealne kategooria, **[lähtekood kättesaadav tarkvara](https://en.wikipedia.org/wiki/Source-available_software)**, avaldab lähtekoodi lugemiseks, kuid piirab kasutamist, muutmist või edasi levitamist. See on *nähtav*, kuid mitte *avatud* standardse määratluse järgi.

Kaks täpsustust loevad enne nende võrdlemist. Esiteks, „tasuta“ on mitmetähenduslik. Kogukond eristab **vaba-nagu-vabaduses** (vabadus muuta ja jagada, mõnikord kirjutatud „libre“) **vaba-nagu-hinnas** (null kulu, „gratis“). Avatud lähtekood räägib vabadusest, mitte tingimata hinnast. Teiseks jagunevad avatud lähtekoodi litsentsid kaheks perekonnaks. **[Lubavad litsentsid](https://en.wikipedia.org/wiki/Permissive_software_license)** (nagu [MIT](https://en.wikipedia.org/wiki/MIT_License), BSD ja Apache 2.0) lasevad teil teha peaaegu kõike, sealhulgas koodi manustada suletud tootesse. **[Copyleft](https://en.wikipedia.org/wiki/Copyleft) litsentsid** (nagu [GNU General Public Licence](https://en.wikipedia.org/wiki/GNU_General_Public_License), GPL) nõuavad, et teie levitatavad tuletatud teosed lastaks välja samadel avatud tingimustel, vastastikkuse reegel, mida kriitikud nimetavad mõnikord „viiruslikuks“ ja pooldajad „jaga-samamoodi“.

See peatükk vaatleb valikut kahelt poolelt. **Tarbijana** otsustate, kas võtta kasutusele avatud lähtekoodiga või patenteeritud komponent. **Tootjana** otsustate, kas teie ehitatud tarkvara avatud lähtekoodiga teha. Suurte ettevõtete ja eriti valitsuse jaoks kannavad mõlemad otsused kaalu, mis ulatub kaugele litsentsifailist kaugemale. Need puudutavad hanget (peatükk 10.3), digitaalset suveräänsust (peatükk 10.11), tarneahela turvet (peatükk 4.2), koostalitlusvõimet (peatükk 3.8) ja ehita-või-osta arvutust (peatükk 6.1).

## Põhiprintsiibid

- **Litsents, mitte hind, määratleb „avatud“.** Lugege litsentsi; tasuta ja avatud lähtekood on erinevad väited.
- **Kumbki mudel ei ole olemuslikult turvalisem.** Mõlemad võivad olla suurepärased või hooletud; koodi ümber olevad praktikad loevad rohkem kui selle avatus.
- **Avatus on sõltuvuse vähendamise hoob.** Juurdepääs lähtekoodile on lõplik kaitse [tarnijalukustuse](https://en.wikipedia.org/wiki/Vendor_lock-in) vastu.
- **Teile kuulub alati operatiivkoormus.** Tasuta hankida ei tähenda iial tasuta käitada; [omamise kogukulu](https://en.wikipedia.org/wiki/Total_cost_of_ownership) räägib tõelist lugu.
- **Eristajad jäävad suletuks; kaubad võivad avaneda.** Tehke avatud lähtekoodiks see, mis teid ei erista; valvake seda, mis eristab.
- **Copyleftil on tagajärjed.** Mõistke vastastikkuse kohustusi enne, kui manustate copyleft-koodi tootesse, mida levitate.
- **Elav kogukond on vara; hüljatud hoidla on kohustus.** Hinnake projekti, mitte ainult litsentsi.

## Soovitused

### Hinnake komponenti projekti, mitte ainult litsentsi järgi

Enne mis tahes sõltuvuse, avatud lähtekoodiga või patenteeritud, kasutuselevõttu hinnake selle tervist: väljalasketempo, hooldajate arv ja mitmekesisus, reageerimine turbearuannetele ja kasutuselevõtu laius. Üheainsa hooldajaga avatud lähtekoodiga teek ja väike patenteeritud tarnija kannavad sama **bussifaktori riski** (oht, et projekt variseb kokku, kui üks või mõned võtmeisikud lahkuvad). Eelistage komponente, millel on lai panustajate baas või finantsiliselt terve tarnija, ning salvestage hindamine hoolsuskontrolli osana (peatükid 10.2, 4.2).

### Lugege ja jälgige litsentse esmajärgu kohustusena

Hoidke inventuuri igast komponendist ja selle litsentsist ning jõustage poliitikat, millised litsentsiperekonnad on millisteks kasutusteks vastuvõetavad. Kriitiline vahe on copyleft. **Lubavat** koodi (MIT, Apache 2.0) saab üldiselt vabalt suletud toodetesse manustada. **Tugev copyleft** (GPL) võib teid kohustada oma levitatava tuletise samadel tingimustel välja laskma. Kasutage automaatset **tarkvara koostise analüüsi (SCA)**, tööriistu, mis skaneerivad teie sõltuvusi komponentide, litsentside ja teadaolevate haavatavuste tuvastamiseks, ning genereerige **tarkvara komponentide nimekiri (SBOM)**, toote iga komponendi ametlik loend (peatükid 10.3, 4.2).

### Hinnake turvet praktika, mitte avatuse järgi

Ärge eeldage, et avatud lähtekood on turvaline „paljude silmade“ argumendi tõttu ([Linuse seadus](https://en.wikipedia.org/wiki/Linus%27s_law): „piisavalt silmapaare korral on kõik vead madalad“). Ja ärge eeldage, et patenteeritud kood on turvaline [turve-läbi-ähmasuse](https://en.wikipedia.org/wiki/Security_through_obscurity) kaudu (vigane usk, et lähtekoodi peitmine peidab vead). Paljud silmad aitavad ainult siis, kui kvalifitseeritud inimesed tegelikult vaatavad, ja paljusid laialt kasutatavaid projekte hooldatakse õhukeselt. Mõlemad mudelid kannavad **tarneahela riski**: avatud lähtekood kompromiteeritud või hüljatud sõltuvuste kaudu, patenteeritud läbipaistmatu koodi ja värskenduskanalite kaudu, mida te kontrollida ei saa. Kinnitage versioone, kontrollige päritolu, skaneerige pidevalt ja jälgige nõuandeid sõltumata mudelist (peatükk 4.2).

### Kavandage väljumiseks ja koostalitlusvõimeks

Eelistage komponente, mis räägivad avatud standardeid ja teisaldatavaid andmevorminguid, et saaksite need hiljem asendada (peatükid 3.8, 10.11). Avatud lähtekoodiga saate lõpliku väljumise: kui projekt seiskub, saate selle **[hargnemisse viia](https://en.wikipedia.org/wiki/Fork_(software_development))** (luua ja hooldada oma koopia). Patenteeritud tarkvaraga läbirääkige kaitsed ette: andmete eksport avatud vormingutes, dokumenteeritud API-d ja **[lähtekoodi deponeerimine](https://en.wikipedia.org/wiki/Source_code_escrow)** (õiguslik korraldus, kus tarnija deponeerib lähtekoodi kolmandale osapoolele, mis teile välja antakse, kui tarnija ebaõnnestub). Kavandage nii, et ükski üksik komponent, kummastki liigist, ei saaks teie süsteemi pantvangi võtta.

### Kaaluge omamise kogukulu, mitte kleebishinda

Võrrelge võimalusi **omamise kogukulu (TCO)** põhjal, kogu eluea täiskulu, sealhulgas omandamine, integreerimine, käitamine, tugi, koolitus, uuendused ja lõplik asendamine, mitte ainult litsentsitasude põhjal. Avatud lähtekood vahetab sageli litsentsikulu kõrgema operatiiv- ja personalikulu vastu. Patenteeritud tarkvara vahetab sageli ennustatavad tellimustasud lukustuse ja vähema kontrolli vastu. Arvestage mudeli enda kulu: ise toetatud avatud lähtekood vajab sisemisi oskusi, samal ajal kui patenteeritud tarkvara vajab tarnijahalduse võimekust.

### Tootjana tehke avatud lähtekoodiks see, mis teid ei erista

Klassifitseerige oma tarkvara selle järgi, mis annab teile konkurentsi- või missiooni eelise ja mis on eristamata torustik. Hoidke eristajad patenteeritud. Kaaluge kaubataristu avatud lähtekoodiks tegemist, kus kogukond saab hooldust ja parendust jagada. Valitsuse jaoks kaaluge **„avalik raha, avalik kood“** (põhimõte, et maksumaksjate rahastatud tarkvara peaks vaikimisi olema avalikkusele kättesaadav) läbipaistvuse, taaskasutuse ja suveräänsuse ajendina (peatükid 10.5, 10.11). Valige litsents tahtlikult: lubav kasutuselevõtu maksimeerimiseks, copyleft ökosüsteemi avatuna hoidmiseks.

## Kompromissid: plussid ja miinused

| Mõõde | Avatud lähtekood | Suletud / patenteeritud |
|---|---|---|
| **Omandamiskulu** | Tavaliselt null omandada | Litsentsi- või tellimustasu |
| **Omamise kogukulu** | Kulu nihkub operatsioonidele ja personalile | Ennustatavam, kuid lukustuse lisatasu |
| **Kontroll ja kohandamine** | Täielik: saate lähtekoodi lugeda ja muuta | Piiratud sellega, mida tarnija avab |
| **Tugi ja vastutus** | Kogukond või tasuline kolmas osapool; ühte vastutajat pole | Lepinguline tugi ja selge vastutav osapool |
| **Turbepositsioon** | Auditeeritav; „paljud silmad“, kui tõeliselt hooldatud | Tarnija hallatud; läbipaistmatu; ähmasus ei ole kaitse |
| **Pikaealisus / hülgamine** | Saab hargnemisse viia, kui hooldatud; võib ikka närtsida | Sõltub tarnija elujõulisusest ja teekaardist |
| **Tarnijalukustus** | Madal: lähtekood ja avatud vormingud võimaldavad väljumist | Kõrge, kui seda ei leevenda standardid ja deponeerimine |
| **Ökosüsteem** | Avatud kogukond ja koostalitlusvõime | Kureeritud, integreeritud, mõnikord müüriga ümbritsetud |

Korduv pinge on **kontroll versus mugavus ja vastutus**. Avatud lähtekood maksimeerib kontrolli, auditeeritavuse ja vabaduse lukustusest, kuid palub teil võimekuse, integratsiooni ja toe ise tagada. Patenteeritud tarkvara pakub toetatud, integreeritud, vastutatavat toodet jõustatava lepinguga, kuid loovutab kontrolli ja kutsub esile lukustuse. Lahendus on harva kõik-või-mitte-midagi. Enamik küpseid varasid segab avatud lähtekoodi aluseid patenteeritud süsteemidega, kus tugi, vastutus või spetsialiseeritud võimekus kompromissi õigustab.

## Küsimused meeskonnaga arutamiseks

1. **Kas jõustame litsentsipoliitikat automaatse SCA ja SBOM-idega torustikus, eriti tugeva copyleft-i tabamiseks enne selle tarnimist?** GPL-teegi manustamine levitatavasse patenteeritud tootesse võib kohustada teid oma lähtekoodi välja laskma ja see üllatus ilmneb tavaliselt hilja, kui seda on kallis tagasi pöörata. Hoidke inventuuri igast komponendist ja selle litsentsist, jõustage, millised litsentsiperekonnad on millisteks kasutusteks vastuvõetavad, ja käitage tarkvara koostise analüüsi automaatselt, nii et torustik blokeerib rikkumised, mitte jurist ei taba neid tarnimise ajal. Genereerige SBOM iseenesestmõistetavalt. Suure või valitsuse varade jaoks on see ka tarneahela hügieen ja sageli hankenõue. Tooge oma praegune litsentsiinventuur või fakt, et teil seda pole, ja otsustage, kes poliitikat omab.

2. **Kui võtame sõltuvuse kasutusele, kas hindame projekti tervist ja bussifaktorit hoolsuskontrolli osana?** Üheainsa hooldajaga avatud lähtekoodiga teek ja väike patenteeritud tarnija kannavad sama riski: projekt variseb kokku, kui üks või mõned võtmeisikud lahkuvad. Enne mis tahes kasutuselevõttu hinnake väljalasketempot, hooldajate arvu ja mitmekesisust, reageerimist turbearuannetele ja kasutuselevõtu laiust ning salvestage hindamine. Kumbki mudel ei ole vaikimisi turvalisem; „paljud silmad“ aitavad ainult siis, kui kvalifitseeritud inimesed tegelikult vaatavad, ja paljusid laialt kasutatavaid projekte hooldatakse õhukeselt. Tooge kolm või neli sõltuvust, millele teie toode kõige rohkem toetub, ja küsige igaühe kohta, kui paljud inimesed peaksid minema lahkuma, enne kui see muutuks teie probleemiks. Kui te ei oska vastata, on see hindamine, mille olete iseendale võlgu.

3. **Kui ostame patenteeritud, kas kindlustame väljumiskaitsed ette?** Patenteeritud tarkvara pakub vastutust ja mugavust kontrolli vastu ning peidetud kulu on lukustus: vahetuskulud, mis lasevad tarnijal hindu tõsta või teenust halvendada vähese õiguskaitsevahendiga. Läbirääkige kaitsed enne allkirjastamist, kui teil on veel hoob: andmete eksport avatud vormingutes, dokumenteeritud API-d ja lähtekoodi deponeerimine, mis annab lähtekoodi välja, kui tarnija ebaõnnestub. Avatud lähtekoodiga on teie väljumine võime hargnemisse viia; patenteeritud puhul peate väljumise lepingusse kirjutama. Tooge oma kõige kriitilisemad patenteeritud süsteemid ja küsige, mis tegelikult juhtub, kui tarnija kahekordistab hinna või läheb pankrotti. Kui vastus on „me oleme kinni“, parandage leping pikendamisel.

4. **Tarkvara puhul, mille me ise ehitame, kuidas otsustame, mida avatud lähtekoodiks teha ja mida suletuna hoida, ja kellel on volitus seda otsust teha?** Eksige ühes suunas ja annate ära just selle koodi, mis teid eristab; eksige teises ja kogute kaubataristut, mille hooldust kogukond hea meelega jagaks. Konkureerivad survet on päris: insenerid tahavad avaliku hoidla värbamis- ja mainepoolt, samal ajal kui toode ja õigus muretsevad konkurentidele eelise andmise või turbetundliku heuristika paljastamise pärast. Tooge aus klassifikatsioon oma süsteemidest missiooni eristavateks versus eristamata taristuks ja nimetage isik või nõukogu, kes väljalaske heaks kiidab, sest ad hoc otsus, mille teeb see, kes hoidla välja lükkas, on viis, kuidas kroonijuveelid lekivad. Suure ettevõtte jaoks on küsimus portfellistrateegia ja valitsuse jaoks põrkub see „avalik raha, avalik kood“ põhimõttega, et maksumaksja rahastatud tarkvara peaks vaikimisi olema avalik, seega otsustage ette, millised erandid (riiklik julgeolek, pettuse tuvastamine, isikuandmed) õigustavad koodi suletuna hoidmist.

5. **Kas meie ehita-või-osta võrdlused hõlmavad omamise kogukulu täielikult või käsitleme ikka nullist litsentsitasu nullkuluna?** Kõige levinum rahaline viga avatud lähtekoodiga on lugeda „tasuta omandada“ kui „tasuta käitada“, seejärel avastada, et integratsioon, operatsioonid, turbereaktsioon ja tasuline tugi ületavad iga litsentsi, mida vältisite. Pinge on, et patenteeritud tellimus näeb arvel kallis välja, peites lukustuse lisatasu, ja avatud komponent näeb arvel tasuta välja, nihutades kulu teie enda personalile. Tooge samaväärne TCO mudel kahe või kolme päris otsuse jaoks: omandamine, integratsioon, käitamine, tugi, koolitus, uuendused, turbereaktsioon ja lõplik asendamine, hinnatud kogu eluea, mitte esimese aasta kohta. Ettevõtte või valitsuse varades lisage tegevusmudeli enda kulu, kuna ise toetatud avatud lähtekood nõuab sisemisi oskusi, mida peate palkama ja hoidma, ning käsitlege võrdlust, mis need read välja jätab, tõendina, mitte analüüsina.

6. **Kas hindame komponendi turvet selle praktika, mitte avatuse sildi järgi, olgu „paljud silmad“ või suletud koodi saladus?** Mõlemad vaikeväärtused on lõksud: „paljud silmad“ kaitsevad teid ainult siis, kui kvalifitseeritud inimesed koodi tegelikult üle vaatavad, ja paljud laialt kasutatavad avatud projektid töötavad ühe kurnatud hooldaja peal, samal ajal kui suletud lähtekood, mis toetub sellele, et ründajad seda ei näe, on turve läbi ähmasuse, mitte kontroll. Arutelu loeb, sest see muudab, kuhu kulutate napi turbepingutuse, ja aus vastus on, et mõlemad mudelid kannavad tarneahela riski, avatud lähtekood kompromiteeritud või hüljatud sõltuvuste kaudu ja patenteeritud läbipaistmatute värskenduskanalite kaudu, mida te kontrollida ei saa. Tooge oma kõige kriitilisemate komponentide kohta tõendid: kes neid tegelikult üle vaatab, kui kiiresti nõuandeid paikatakse, kas versioonid on kinnitatud ja päritolu kontrollitud ning kas genereerite SBOM-i. Suure või valitsuse varade jaoks siduge see hanke ja pideva skaneerimise kohustustega, sest regulaator küsib, mida te kontrollisite, mitte seda, kas lähtekood oli avalik.

## Sektori vaade

**Idufirma.** Vähese rajaga ehitate avatud lähtekoodi alustele, sest te ei saa endale litsentsitasusid lubada ja soovite vabadust hargnemisse viia, kui projekt seiskub. Käitage koostise analüüsi skaneerimine enne tarnimist, et tugev copyleft-teek ei kohustaks teid vaikselt oma lähtekoodi avaldama, ja hoidke oma üks päris eristaja rangelt suletuna. Tehke väike, mittekriitiline tööriist avatud lähtekoodiks, kui see aitab värbamisel, kuid ärge mehitage hoolduskoormust, mida te kanda ei suuda.

**Väikeettevõte.** Ilma sisemise õigus- või platvormispetsialistita käsitlege litsentsi riskina, mida peate mitte valesti lugema, mitte teemana, mida saate selgeks õppida. Eelistage toetatud patenteeritud tööriistu või kommertsavatud lähtekoodi distributsioone, kus tarnija omab paiku ja vastutust, sest ise toetatud pinu käitamine, mida te käitada ei suuda, on vale kokkuhoid. Kui võtate kasutusele tasuta komponendi, kontrollige, et selle litsents lubab teie kasutust ja et projekti tegelikult hooldatakse, mitte ei ole hüljatud.

**Suurettevõte.** Skaalal on probleem järjepidevus paljude meeskondade üle: kirjalik litsentsipoliitika, automaatne tarkvara koostise analüüs ja SBOM-i genereerimine igas torustikus ning TCO-põhised ehita-või-osta otsused, mitte meeskonna kaupa harjumus. Hallake avatud ja patenteeritud tarkvara ühe portfellina, standardiseerige väljumiskaitsed, nagu avatud vormingud ja lähtekoodi deponeerimine, hankes ning jälgige kriitiliste sõltuvuste tervist, et üksik hüljatud projekt ei muutuks intsidendiks. Valitsege ka tootja poolt selge reegliga, mida organisatsioon avatud lähtekoodiks teeb versus suletuna hoiab.

**Riigisektor.** Hankereeglid, läbipaistvuskohustused ja avalik vastutus kujundavad iga valikut. Kaaluge „avalik raha, avalik kood“, põhimõtet, et maksumaksja rahastatud tarkvara peaks vaikimisi olema avalik, et edendada taaskasutust asutuste vahel ja digitaalset suveräänsust, tehes samal ajal kitsaid erandeid turbetundliku või isikuandmete koodi jaoks. Nõudke igalt patenteeritud tarnijalt andmete eksporti avatud vormingutes ja lähtekoodi deponeerimist, et tarnija rike ei jätaks avalikku teenust hätta, ning avaldage mittetundlik lähtekood, et kodanikud saaksid auditeerida reegleid, mis neid valitsevad.

## Näited

**Idufirma.** Kolme asutajaga idufirma ehitab kogu oma toote avatud lähtekoodi alustele (Linux, avatud lähtekoodiga andmebaas, veebiraamistik), sest see ei saa endale litsentsitasusid lubada ja soovib vabadust hargnemisse viia, kui projekt seiskub. Enne tarnimist käitab üks asutaja koostise analüüsi skaneerimise ja tabab tugeva copyleft-teegi, mis oleks sundinud neid avaldama oma patenteeritud sobitusalgoritmi, seega vahetavad nad selle lubava litsentsiga samaväärse vastu. Nad hoiavad selle algoritmi, oma ainsa eristaja, rangelt suletuna ja teevad avatud lähtekoodiks ainult väikese sisemise logimistööriista, et ehitada head tahet ja meelitada insenere.

**Suurettevõte.** Suur kindlustaja käitab oma põhiplatvormi avatud lähtekoodi alustel: Linux, laialt kasutatav avatud lähtekoodiga andmebaas ja konteinerite orkestreerija. Kuid see ostab patenteeritud aktuaarse modelleerimise komplekti, sest tarnija valdkonna eriteadmised, regulatiivsed sertifikaadid ja tugileping on tasu väärt ning võrreldavat avatud alternatiivi pole. See maksab tellimust **kommertsavatud lähtekoodi** (avatud komponentide tarnija toetatud distributsioonid) eest, et saada vastutus ja paigad torustikule, hoides samal ajal hinnastamisalgoritmi, mis seda eristab, rangelt patenteeritud ja sisemisena. TCO analüüs (peatükk 10.10) juhib iga valikut, mitte ideoloogia.

**Riigisektor.** Riiklik maksuamet, „avalik raha, avalik kood“ poliitika all, ehitab uue toetuste õiguspärasuse teenuse avatud lähtekoodi komponentidele ja avatud standarditele (peatükk 3.8), et teised asutused saaksid seda taaskasutada ja kodanikud saaksid reegleid auditeerida. See avaldab mittetundliku koodi avalikus hoidlas, jättes suletuks ainult pettuse tuvastamise heuristikad turbepõhjustel. See vähendab tarnijalukustust ja edendab digitaalset suveräänsust (peatükk 10.11). Hankereeglid (peatükk 10.3) nõuavad igalt patenteeritud komponendilt andmete eksporti avatud vormingutes ja lähtekoodi deponeerimist, et tagada järjepidevus, kui tarnija ebaõnnestub.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Avatud lähtekoodi rahaline võlu, litsentsitasu puudumine, on äriloo kõige ebausaldusväärsem osa, sest omandamine on TCO väike murdosa. Püsivad tulud on strateegilised: vabadus lukustusest (võime vahetada või loobuda tarnijast ümberarhitektuurita), auditeeritavus turbe ja vastavuse jaoks, kiirem kasutuselevõtt, sest insenerid saavad enne kohustumist proovida, ja kaubakoodi jagatud hooldus kogu tööstuse üle. Tasakaalustavad kulud on päris. Peate tagama integratsiooni, operatsioonid, turbereaktsiooni ja sageli tasulise toe ning halvasti valitud hooldamata projekt võib maksta intsidentides rohkem kui ükski litsents oleks.

Patenteeritud tarkvara äriloo on vastutus ja mugavus: üksik tarnija, kes vastutab tootte eest, jõustatav tugileping, integreeritud funktsioonid ja ennustatav eelarvestamine. Selle peidetud kulu on lukustus, vahetuskulud, mis lasevad tarnijal hindu tõsta või teenust halvendada vähese õiguskaitsevahendiga, pluss sõltuvus tarnija maksevõimest ja teekaardist. Levinud **ärimudelid** hägustavad joont: **[avatud tuum](https://en.wikipedia.org/wiki/Open-core_model)** (avatud baas patenteeritud tasuliste lisadega), **kahekordne litsentsimine** (sama kood pakutud nii copyleft kui tasulise kommertslitsentsi all), **[tarkvara kui teenus](https://en.wikipedia.org/wiki/Software_as_a_service) (SaaS)** (tarkvara töötab majutatud teenusena, mida rentite, kus lähtekood võib olla ebaoluline, sest te ei oma iial binaari) ja **tugi/tellimus** mudelid, mis müüvad teenust muidu tasuta koodi ümber.

Tootja jaoks võib **oma mittediferentseeriva tarkvara avatud lähtekoodiks tegemise** ROI olla märkimisväärne. Välised panustajad vähendavad teie hoolduskoormust. Projektist saab värbamis- ja mainevara. Väline kasutuselevõtt teeb teie standardist de facto standardi. Valitsuse jaoks tagab see läbipaistvuse ja taaskasutuse üle avaliku sektori. Strateegiline reegel on lihtne: tehke kaup avatud lähtekoodiks selle kulu jagamiseks ja ökosüsteemi kasvatamiseks ning hoidke eristaja suletuna, et kaitsta eelist, mis rahastab kõike muud.

## Antimustrid ja lõksud

- **„Tasuta tähendab tasuta“:** nullist omandamiskulu käsitlemine nullist TCO-na, seejärel käitamise ja toe alarahastamine.
- **Litsentsipimedus:** tugeva copyleft-koodi manustamine levitatavasse patenteeritud tootesse ja kohustuste käivitamine, mida te iial ei planeerinud.
- **Usk „paljudesse silmadesse“:** eeldamine, et avatud projekti auditeeritakse, kui sel on üks ülekoormatud hooldaja ja turbeülevaatust pole.
- **Turve läbi ähmasuse:** uskumine, et suletud lähtekood on lihtsalt turvaline, sest ründajad seda lugeda ei saa.
- **Ideoloogiline absolutism:** „kõik avatud“ või „kõik patenteeritud“ mandateerimine, selle asemel et valida komponendi kaupa kasu ja TCO põhjal.
- **Päritolu ignoreerimine:** sõltuvuste tõmbamine ilma SBOM-i, versioonide kinnitamise või tarneahela kontrollita (peatükk 4.2).
- **Kroonijuveelide avatud lähtekoodiks tegemine:** just selle koodi väljalaskmine, mis teid eristab, andes oma eelise ära.
- **Hargne-ja-unusta:** hüljatud projekti hargnemisse viimine ilma võimekuseta hargnemist tegelikult hooldada.

## Küpsusmudel

**Tase 1 (algatamine).** Avatud lähtekoodi ja patenteeritud komponendid siseneva varadesse ad hoc. Litsentse ei loeta, inventuuri ega SBOM-i pole ning mudelite vahel valitakse harjumuse või ainult hinna järgi. Hülgamine ja litsentsirisk ilmnevad alles siis, kui midagi katki läheb, ja iga meeskond reageerib omaette.

**Tase 2 (arendamine).** Mõned meeskonnad alustavad põhipraktikatega: komponentide ja litsentside inventuur, ligikaudne vaade vastuvõetavatele litsentsidele ja aeg-ajalt tarkvara koostise analüüs. Ehita-või-osta ja avatud-või-suletud otsused kirjutatakse üles, kuid distsipliin on plekiline ja meeskonniti ebajärjekindel, nii et copyleft- või bussifaktori üllatus võib ikka läbi lipsata seal, kus harjumus pole juurdunud.

**Tase 3 (standardimine).** Dokumenteeritud raamistik valitseb nii tarbimist kui tootmist organisatsiooni ulatuses. Komponendid valitakse TCO ja projekti tervise põhjal, litsentse jõustatakse torustikus automaatselt, nii et rikkumised blokeerivad ehituse, SBOM-e genereeritakse iseenesestmõistetavalt ja selge poliitika ütleb, mida organisatsioon avatud lähtekoodiks teeb versus suletuna hoiab. Väljumiskaitsed, nagu avatud vormingud ja lähtekoodi deponeerimine, on hankes standardsed ning iga meeskond järgib samu reegleid, mitte omi.

**Tase 4 (juhtimine).** Programmi mõõdetakse ja kontrollitakse lähtetasemete vastu. Organisatsioon jälgib mõõdikuid, nagu SBOM-i katvus üle toodete, poliitikat rikkuvate sõltuvuste osa, keskmine aeg avalikustatud sõltuvushaavatavuse paikamiseks, bussifaktori ja tervise skoorid kriitiliste projektide jaoks ning realiseeritud TCO versus hinnang, mis iga valiku õigustas. Läved käivitavad tegevuse: komponent, mille hooldus seiskub või mille paikamise viivitus triivib üle sihi, märgitakse tõendite põhjal asendamiseks ning avatud-või-suletud ja ehita-või-osta otsuseid vaadatakse üle numbrite vastu, mitte ei kaitsta harjumusega.

**Tase 5 (orkestreerimine).** Avatud lähtekoodi strateegia on tahtlik ärivõimekus, mis on lõimitud üle organisatsiooni ja pidevalt täiustatud. Organisatsioon panustab projektidesse, millest ta sõltub, ja haldab neid mõnikord, teeb oma mittediferentseerivat tarkvara iseenesestmõistetavalt avatud lähtekoodiks ning söödab sõltuvuste tervise ja TCO andmeid tagasi hankesse, turbesse ja toote planeerimisse. See tasakaalustab rutiinselt oma avatud ja patenteeritud tarkvara portfelli ümber, kohanedes kulu, riski, suveräänsuse ja strateegilise eelise nihetega enne, kui need kriisi sunnivad.

## Arutelumõtted

- Kus teie varades oleks üksiku tarnija või hooldaja kaotus eksistentsiaalne ja milline on teie väljumisplaan?
- Millised teie enda süsteemidest on kaubad, mida võiksite avatud lähtekoodiks teha, ja millised on tõelised eristajad, mida kaitsta?
- Kas teie organisatsioon käsitleb „paljusid silmi“ päris turbekontrollina või uurimata eeldusena?
- Avaliku sektori lugejatele: mida muudaks „avalik raha, avalik kood“ vaikeväärtus teie järgmises hankes?
- Kui hästi teie TCO võrdlused hõlmavad operatiiv- ja tugikulusid, mille avatud lähtekood teile nihutab?

## Põhijäreldused

- **Avatud versus suletud on määratletud litsentsiga**, mitte hinnaga; teadke vahet vaba-nagu-vabaduses ja vaba-nagu-hinnas ning lubava ja copyleft-i vahel.
- **Kumbki mudel ei ole olemuslikult turvalisem ega odavam.** Hinnake projekti praktikaid ja selle täielikku TCO-d, mitte avatuse silti.
- **Avatus on tugevaim vastumürk lukustusele**, andes auditeeritavuse, teisaldatavuse ja võime hargnemisse viia; patenteeritud tarkvara pakub vastutust ja mugavust kontrolli vastu.
- **Otsustage komponendi kaupa kasu põhjal** ja segage mudeleid tahtlikult, mitte ideoloogia põhjal.
- **Tootjana tehke kaup avatud lähtekoodiks ja hoidke eristaja suletuna**, ning valitsuses kaaluge „avalik raha, avalik kood“ läbipaistvuse, taaskasutuse ja suveräänsuse jaoks.

## Viited ja lisalugemine

- Eric S. Raymond, *The Cathedral and the Bazaar*
- Nadia Eghbal, *Working in Public: The Making and Maintenance of Open Source Software*
- Karl Fogel, *Producing Open Source Software: How to Run a Successful Free Software Project*
- Adrian Cockcroft jt, erinevad O'Reilly väljaanded avatud lähtekoodi strateegia ja operatsioonide kohta
- Free Software Foundation, *The Free Software Definition* (ja GNU General Public Licence tekstid)
- Open Source Initiative, *The Open Source Definition* ja heakskiidetud litsentside nimekiri
- Free Software Foundation Europe, *Public Money, Public Code* kampaaniamaterjalid
- Yochai Benkler, *The Wealth of Networks*
