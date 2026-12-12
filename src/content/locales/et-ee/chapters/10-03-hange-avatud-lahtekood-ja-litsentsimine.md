# 10.3 Hange, avatud lähtekood ja litsentsimine

## Ülevaade ja motivatsioon

Peaaegu iga tänapäevane tarkvarasüsteem on enamasti kokku pandud komponentidest, mille keegi teine on kirjutanud. [Avatud lähtekoodiga tarkvara](https://en.wikipedia.org/wiki/Open-source_software) moodustab operatsioonisüsteemide, keelte, raamistike, andmebaaside ja pilvetaristu aluse. See siseneb ettevõttesse kahel viisil: tahtliku [hanke](https://en.wikipedia.org/wiki/Procurement) kaudu ja üksikute arendajate juhuslike `import` lausete kaudu. See peatükk räägib selle tarbimise (ja, kus sobib, panustamise) tegemisest tahtlikult. See tähendab strateegiat, litsentsivastavust, kohustuste ja copyleft-riski mõistmist ning plaani komponentide vältimatu [eluea lõpu](https://en.wikipedia.org/wiki/End-of-life_(product)) jaoks, millest sõltute.

Suurte meeskondade jaoks on panused korraga juriidilised, operatiivsed ja strateegilised. Juriidiliselt on avatud lähtekoodi [litsentsid](https://en.wikipedia.org/wiki/Software_license) jõustatavad lepingud päris kohustustega. [Copyleft](https://en.wikipedia.org/wiki/Copyleft) (litsentsimine, mis võib nõuda tuletatud teoste jagamist samadel tingimustel) valesti tegemine võib halvimal juhul sundida avalikustama patenteeritud lähtekoodi või vallandada kohtuvaidluse. Litsentsirikkumised võivad isegi blokeerida omandamise või avaliku pakkumise [hoolsuskontrolli](https://en.wikipedia.org/wiki/Due_diligence) ajal. Operatiivselt mädanevad haldamata sõltuvused: komponendid jäävad hooldamata, koguvad haavatavusi ja jõuavad eluea lõppu, olles endiselt sügaval tootmises maetud. Strateegiliselt on avatud lähtekood rohkem kui kulusäästu sisend. See on viis [lukustuse](https://en.wikipedia.org/wiki/Vendor_lock-in) vältimiseks, talentide ligimeelitamiseks ja ökosüsteemide kujundamiseks, millest sõltute, eelised, mille saate kätte ainult siis, kui kaasute tahtlikult.

Valitsusel on lisamõõde. Paljudel jurisdiktsioonidel on nüüd selged poliitikad, mis eelistavad avatud lähtekoodi, avatud standardeid ja koodi jagamist asutuste vahel. Neid väljendatakse sageli kui „avalik raha, avalik kood“: põhimõte, et maksumaksjate rahastatud tarkvara peaks vaikimisi olema avalikkusele kättesaadav. Seega peavad avaliku sektori insenerid navigeerima nii litsentsivastavuses kui aktiivsetes mandaatides avatud lähtekoodi eelistada, avaldada ja taaskasutada. See peatükk püüab muuta kõik selle skaalal hallatavaks.

## Põhiprintsiibid

- **Avatud lähtekood on tarneahel, mitte tasuta kraam.** Käsitlege tarbitud komponente sama rangusega nagu mis tahes kriitilist tarnijat.
- **Litsentsid on kohustused, mitte load ignoreerida.** Igal sõltuvusel on tingimused; tundke neid enne tarnimist.
- **Copyleft on kavandipiirang, mitte tabu.** Copyleft-litsentsid on kasutatavad ja väärtuslikud; need nõuavad lihtsalt, et mõistaksite, kuidas tarkvara kombineerite ja levitate.
- **Tarbige tahtlikult, panustage strateegiliselt.** Otsustage, mida sisse tuua, ja kus see teid teenib, investeerige ülesvoolu viimisse, mitte hargnemisse.
- **Tehke inventuur kõigest.** Te ei saa vastata, turvata ega uuendada seda, mida te ei näe; SBOM (tarkvara komponentide nimekiri, tarkvara komponentide täielik inventuur) on minimaalne nõue.
- **Planeerige eluea lõppu algusest peale.** Iga sõltuvus jääb kunagi hooldamata; teadke oma väljapääsu enne, kui see teile peale sunnitakse.
- **Valitsuses vaikimisi avatud.** Eelistage [avatud standardeid](https://en.wikipedia.org/wiki/Open_standard) ja avatud lähtekoodi ning avaldage avaliku raha kood, kui pole konkreetset põhjust mitte.

## Soovitused

### Seadke avatud lähtekoodi strateegia ja tarbimispoliitika

Avaldage selge poliitika selle kohta, kuidas arendajad tohivad avatud lähtekoodi organisatsiooni tuua: millised litsentsid on eelnevalt heaks kiidetud, millised nõuavad ülevaatust ja millised on teie kasutusjuhtudel keelatud. Pakkuge kiiret, väikese hõõrdumisega kinnitusteed. Poliitika, mis on koodi kopeerimisest aeglasem, jäetakse lihtsalt tähelepanuta. Eristage kontekste, sest sama litsents käitub erinevalt, kui komponenti kasutatakse sisemiselt teenusena, manustatakse levitatavasse tootesse või seotakse patenteeritud rakendusse. Tehke lihtne tee vastavaks teeks: kureeritud sisemine hoidla kontrollitud komponentidest, automatiseeritud skaneerimine torustikus ja selge juhend, mida arendajad saavad järgida ilma juristile helistamata rutiinsetel juhtudel.

### Hallake litsentsivastavust, kohustusi ja copyleft-riski

Tutvuge litsentside perekondade ja nende kohustustega. [Lubavad litsentsid](https://en.wikipedia.org/wiki/Permissive_software_license) (nagu MIT, BSD ja Apache 2.0) nõuavad peamiselt omistamist ja märkuse säilitamist; Apache 2.0 lisab selgesõnalise patendiloa. Nõrk copyleft (nagu [LGPL](https://en.wikipedia.org/wiki/GNU_Lesser_General_Public_License) ja MPL) nõuab kaetud failide muudatuste jagamist, kuid lubab üldiselt kombineerida patenteeritud koodiga. Tugev copyleft (nagu [GPL](https://en.wikipedia.org/wiki/GNU_General_Public_License)) võib nõuda, et kogu levitatud teos pakutaks samadel tingimustel. Võrgu copyleft ([AGPL](https://en.wikipedia.org/wiki/GNU_Affero_General_Public_License)) laiendab selle kohustuse tarkvarale, mida pakutakse üle võrgu, mitte ainult levitatakse binaarfailidena. Kõige olulisemad kohustused sõltuvad kahest asjast: kas te tarkvara levitate ja kui tihedalt komponente kombineerite. Automatiseerige vastavus: skaneerige sõltuvusi litsentside suhtes, genereerige ja tarnige nõutud omistamise ja märkuse failid ning värava ehitust poliitika põhjal, nii et keelatud litsents ei saa vaikselt tootmisse sattuda.

### Looge avatud lähtekoodi programmikontor (OSPO)

Kui tarbite avatud lähtekoodi mastaabis, looge keskpunkt, OSPO, mis omab avatud lähtekoodi strateegiat, poliitikat, vastavuse tööriistu, panustamise valitsemist ja kogukonnasuhteid. OSPO talitseb kaost, kus iga meeskond teeb oma otsuseid. See pakub eriteadmisi, mida üksikud meeskonnad hoida ei saa. Ja see püüab strateegilist väärtust: otsustamist, millistesse projektidesse investeerida, millal ülesvoolu panustada ja kuidas oma avatud lähtekoodiga projekte hästi välja lasta. Isegi väike OSPO (mõnikord üks inimene pluss ristfunktsionaalne töörühm) parandab dramaatiliselt järjepidevust ja vähendab juriidilist riski võrreldes vabaturuga.

### Valitsege panustamist ja, kus sobib, avaldamist

Otsustage tahtlikult, millal tagasi panustada. Parenduste ja funktsioonide viimine ülesvoolu projektidesse, millest sõltute, vähendab teie hoolduskoormust, sest lõpetate privaatsete paikade kandmise. See ehitab ka head tahet ja mõjuvõimu ning tugevdab teile kriitilisi komponente. Andke arendajatele selge, kiire protsess heakskiidetud panuste jaoks, sealhulgas kuidas intellektuaalomandit ja panustajalepinguid käsitletakse. Kui lasete välja oma avatud lähtekoodiga projekte, tehke seda korralikult: valige sobiv litsents, dokumenteerige valitsemine ja kohustuge haldurlusele. Hüljatud projekt kahjustab teie mainet rohkem kui ükski projekt.

### Täitke valitsuse avatud lähtekoodi ja „avalik raha, avalik kood“ mandaate

Avaliku sektori meeskonnad peaksid käsitlema avatust vaikimisi. Eelistage avatud standardeid lukustuse vältimiseks ja asutuste ning tarnijate üleseks töötamiseks. Avaldage avaliku rahaga arendatud lähtekood avalikult, kui ei kehti konkreetne, dokumenteeritud erand: turbetundlike komponentide, kolmandate osapoolte õiguste või privaatsuse kaalutluste puhul. Taaskasutage enne ehitamist: kontrollige, kas mõni teine asutus on juba sobiva koodi välja lasknud. Küpsetage need ootused hankesse, nii et tarnijad tarnivad avatud, taaskasutatavat, hästi dokumenteeritud koodi ja valitsus hoiab sobivad õigused, mitte patenteeritud mustad kastid, mida asutus ei saa hooldada ega jagada.

### Hallake sõltuvusi ja eluea lõpu tarkvara

Hoidke elavat inventuuri (SBOM) igast komponendist ja selle versioonist, litsentsist ning hoolduse olekust. Hoidke sõltuvused mõistlikult värsked. Väikesed, sagedased uuendused on palju odavamad ja ohutumad kui harvad, hiiglaslikud hüpped. Jälgige ülesvoolu projektide eluea lõpu teateid ja turbetoe aknaid ning planeerige migratsioonid enne toe lõppu, mitte pärast seda, kui haavatavus sunnib kiirustama. Kriitiliste komponentide puhul, mis on hüljatuse ohus, otsustage ette, kas rahastate hooldajat, panustate hooldust ise, hargnete või asendate. Jälgige eluea lõppu nii kommertsliku kui avatud lähtekoodiga tarkvara jaoks ning hoidke toe lõppemist sama standardi all kui iga teist operatiivset riski.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused |
|---|---|---|
| Tarbi avatud lähtekoodi vabalt | Kiire tarne; tohutu hoob; litsentsitasusid pole | Litsentsi-, turbe- ja hoolduskohustused, mille nüüd omate |
| Range litsentside lubatud-nimekiri | Madal juriidiline risk; ennustatav | Aeglustab meeskondi; võib välistada tõeliselt kasulikke komponente |
| Ainult lubavad litsentsid | Minimaalsed kohustused; lihtne kombineerida | Loobub väärtuslikest copyleft-projektidest; vähem vastastikkust |
| Aktsepteeri copyleft, kus sobib | Juurdepääs tugevatele ökosüsteemidele; vastastikkuse eelised | Nõuab hoolt kombineerimisel ja levitamisel |
| Panusta ülesvoolu | Vähem privaatsete paikade koormust; mõjuvõim; hea tahe | Pidev pingutus; IP ja protsessi üldkulu |
| Ehita selle asemel patenteeritud | Täielik kontroll; väliseid kohustusi pole | Kõrge kulu; leiutab uuesti kaubakraami; hooldate seda igavesti |
| Valitsuse avalda-vaikimisi | Läbipaistvus; taaskasutus; väldib lukustust | Avaldamispingutus; turbeülevaatus; püsiv haldurlus |

Keskne pinge on arendajate kiiruse ja kontrolli vahel. Lukustage kõik raske ülevaatuse taha ja arendajad väldivad poliitikat. See loob haldamata varjusõltuvusi, mis on hullemad kui lubav-aga-nähtav lähenemine. Jätke see täiesti kontrollimata ja kogute juriidilist ning turbevõlga nähtamatult. Lahendus on automatiseerimine ja kureerimine: tehke vastav tee kiireimaks teeks eelnevalt kontrollitud komponentide, torustiku skaneerimise ja selgete vaikeseadetega, nii et saate kontrolli ilma hõõrdumiseta. Copyleft-i puhul ei ole kompromiss „riskantne versus ohutu“, vaid „mõistetud versus mitte“. Copyleft on täiesti kasutatav, kui teate, kuidas kombineerite ja levitate.

## Küsimused meeskonnaga arutamiseks

1. **Milline on teie selge reegel tugeva ja võrgu copyleft-i jaoks sisemistes, levitatavates ja võrgus teenindatavates kontekstides?** Copyleft on kavandipiirang, mitte tabu, ja kohustused sõltuvad kahest asjast: kas te tarkvara levitate ja kui tihedalt komponente kombineerite. GPL sisemises tööriistas käitub väga erinevalt GPL-ist, mis on seotud tootega, mida tarnite, ning AGPL laiendab avalikustamiskohustusi tarkvarale, mida te lihtsalt pakute üle võrgu, mis muudab teie ehita-versus-võta-kasutusele arvutust kõige jaoks, mida käitate teenusena. Kirjutage reegel üles konteksti kaupa, nii et arendaja teab ilma juristile helistamata, et (näiteks) lubav on kõikjal eelnevalt heaks kiidetud, tugev copyleft on sisemiselt korras, kuid tarnitavast tootest blokeeritud, ja AGPL vajab ülevaatust enne, kui see võrguteenusele puudutab. Tooge tõendid: skaneerige oma praegune sõltuvuspuu ja leidke, kus copyleft-komponendid juba asuvad teie levitamispiiri suhtes. Seejärel värava ehitust selle poliitika põhjal, sest reegel, mida ükski skanner ei jõusta, on reegel, mida arendajad kogemata rikuvad.

2. **Kas vajate avatud lähtekoodi programmikontorit ja kes omab täna litsentsipoliitikat, skaneerimist ja panustamisotsuseid?** Kui aus vastus on „keegi“ või „iga meeskond otsustab“, käitate vabaturgu, mis kogub juriidilist ja turbevõlga nähtamatult. OSPO, isegi üks inimene pluss ristfunktsionaalne töörühm, talitseb seda kaost ja püüab strateegilist väärtust: millistesse ülesvoolu projektidesse investeerida, millal panustada ja kuidas oma projekte hästi välja lasta. Tooge koosolekule tõendid: kas keegi suudab esitada praeguse heakskiidetud litsentside nimekirja, SBOM-i ja inimese nime, kes vastaks copyleft-küsimusele omandamise hoolsuskontrolli ajal? Vastus peaks määrama selge omandi ja tegema vastava tee kiireimaks teeks eelnevalt kontrollitud komponentide ja torustiku skaneerimisega, nii et arendajad saavad kontrolli ilma hõõrdumiseta. Poliitika, mis on koodi kopeerimisest aeglasem, jäetakse lihtsalt tähelepanuta.

3. **Millised sõltuvused teeksid kõige rohkem haiget, kui need homme hüljataks, ja milline on teie eelnevalt otsustatud reaktsioon igaühele?** Iga sõltuvus jõuab lõpuks eluea lõppu ja selle sündmuse kallis versioon on avastada, et põhikomponent kaotas toe kuid tagasi, alles siis, kui haavatavus sunnib tähelepanu. Kriitiliste komponentide puhul, mis on hüljatuse ohus, otsustage ette, kas rahastate hooldajat, panustate hooldust ise, hargnete või asendate. Tooge tõendid: oma SBOM-ist loetlege komponendid, mille rike peataks tulu- või missioonikriitilise teenuse, ja märkige iga ühe hoolduse olek ning turbetoe aken. Vastus peaks muutma eluea lõpu üllatusest jälgitud operatiivriskiks planeeritud migratsiooniga, hoitud sama standardi all kui iga teine risk. Sõltuvuste värskena hoidmine väikeste, sagedaste sammudega on palju odavam kui harv, hiiglaslik, sunnitud hüpe.

4. **Kas suudate koostada täieliku, praeguse SBOM-i, mis ulatub kogu teie transitiivse sõltuvuspuuni, ja kui kiiresti?** Kui laialt kasutatavas teegis maandub pealkirja haavatavus, on esimene küsimus, mille juhtkond esitab, „kas oleme ohustatud ja kus?“ Meeskond, kes ei suuda tundidega vastata, on juba maas, sest päris risk peidab end tavaliselt mitu kihti sügavale sõltuvustes, mida keegi tahtlikult ei valinud. Konkureeriv kaalutlus on kulu ja müra: täielik transitiivne inventuur üle paljude teenuste genereerib suure, voolava loendi ja liigne häirimine õpetab inimesi seda ignoreerima, seega peate otsustama, milline sügavus ja milline tõsidus tegelikult tegevuse käivitavad. Tooge arutelule tõendid: proovige genereerida värske SBOM ühe tootmisteenuse jaoks kohe praegu, lugege, kui palju komponente on otsesed versus transitiivsed, ja mõõtke, kui kaua see võttis. Ettevõtte või valitsusorgani jaoks siduge see konkreetse intsidendile reageerimise sihiga ja mis tahes regulatiivse kohustusega mõjutatud komponente avalikustada, sest mandaat teatada ekspositsioonist, mida te loetleda ei saa, on mandaat, mida te rikute.

5. **Millal on kriitiline sõltuvus väärt rahastamist, panustamist või haldamist, mitte tasuta käsitlemist?** Enamik organisatsioone tarbib avatud lähtekoodi justkui kommunaalteenust, siis šokeeruvad, kui tuluteenust toetav komponent osutub ühe tasustamata vabatahtlikuks. Tahtlik otsus rahastada hooldajat, viia parandusi ülesvoolu või lasta välja ja hallata oma projekti muudab habras tasuta sisendi püsivaks, mõjutatud sisendiks ning see peatab teie insenere privaatsete paikade kandmast läbi iga uuenduse. Pinge on, et panustamine ja haldurlus maksavad päris, pidevat inseneriaega ja kannavad intellektuaalomandi ning protsessi üldkulu, seega te ei saa seda kõige jaoks teha. Tooge tõendid: oma SBOM-ist märkige käputäis komponente, mille rike peataks missioonikriitilise teenuse, ja märkige iga ühe hooldajate arv, rahastus ja kui palju privaatseid paikasid te juba selle vastu kannate. Suure või avaliku organisatsiooni jaoks kaaluge mainekulu hüljatud avatud lähtekoodiga väljalasest, mille avaldasite tähelepanuga, ja valitsuses käsitlege avaldatud avaliku raha koodi püsivat haldurlust tarne osana, mitte valikulise lisana.

6. **Kas teie hange tegelikult tarnib avatud, taaskasutatavat, hästi dokumenteeritud koodi vajalike õigustega või patenteeritud musti kaste, mida te ei saa hooldada ega neist väljuda?** Lepingud, mis on kirjutatud ilma avatud lähtekoodi eriteadmisteta, annavad rutiinselt tarnijale kontrolli, mida te kahetsete: suletud vormingud, õigust avaldada või muuta pole ja sõltuvused, mida asutus ei saa paikada, kui tarnija edasi liigub. Selle õigesti tegemine varakult on palju odavam kui avastada pikendamisel, et te ei saa lahkuda. Konkureerivad kaalutlused on kiirus ja tarnija valik: avatud tarnete ja teisaldatavuse nõudmine võib kitsendada välja ja aeglustada tellimust ning mõned tõeliselt kasulikud tarnijad panevad sellele vastu. Tooge tõendid: tõmmake kaks hiljutist lepingut ja kontrollige, kas need täpsustavad litsentsitingimusi, lähtekoodi tarnet, dokumentatsiooni standardeid, SBOM-i esitamist ja õigusi, mille organisatsioon säilitab. Ettevõtte hanke jaoks siduge see lukustuse ja kogukulu analüüsiga; valitsuse jaoks siduge see vaikimisi avatuse ja „avalik raha, avalik kood“ mandaatidega ning dokumenteeritud erandi protsessiga, mis lubab sulgeda ainult turbetundlikud osad, mitte kogu süsteemi.

## Sektori vaade

**Idufirma.** Koostate peaaegu kõik avatud lähtekoodist ega oma juristi, seega hoidke reegel ühel lehel: lubavad litsentsid nagu MIT ja Apache 2.0 on eelnevalt heaks kiidetud, tugev copyleft on sisemise tööriistade jaoks korras, kuid tarnitavast tootest blokeeritud, ja kõik veidrad saavad kiire asutaja ülevaatuse. Lisage torustikku litsentsi- ja haavatavusskaneerimine ning hoidke SBOM-i esimesest päevast, sest odavaim hetk selle õigesti tegemiseks on enne, kui omandaja hoolsuskontroll teie sõltuvuspuud kammib. Ärge keelake copyleft-i hirmust; mõistke seda ja liikuge edasi.

**Väikeettevõte.** Ilma avatud lähtekoodi spetsialisti ja kitsa eelarvega toetuge tööriistadele, mitte töötajate arvule: skanner ehituses ja lühike heakskiidetud litsentside nimekiri teevad suurema osa tööst, mida inimene teeks. Raamistage tarbimine ausalt ehita-versus-osta valikuna, sest hästi hooldatud avatud komponendi uuesti leiutamine on tavaliselt kallis valik, kuid nii on ka sõltumine sellest, mida te iial inventeerinud ei ole. Hoidke lihtsat kirjet, mida kasutate ja millise litsentsi all, nii et kliendi turbeküsimustik või haavatavushäire ei muutuks kiirustamiseks.

**Suurettevõte.** Skaalal on probleem järjepidevus paljude meeskondade üle, seega seadke üles OSPO, mis omab poliitikat, automatiseeritud skaneerimist, omistamise genereerimist ja panustamise valitsemist, ning tehke vastav tee kiireimaks teeks kureeritud, eelnevalt kontrollitud komponentide kaudu. Jõustage copyleft-reegleid konteksti kaupa torustikus, hoidke SBOM-e üle teenuste ning hallake sõltuvuste värskust ja eluea lõppu jälgitud operatiivriskina. Käsitlege avatud lähtekoodi tarneahela haldusena enamiku oma koodibaasi jaoks, auditivalmite tõenditega omandamise hoolsuskontrolliks.

**Riigisektor.** Avatus on sageli kohustuslik, mitte valikuline, seega vaikimisi avatud standardid ja avaldage avaliku raha kood, kui ei kehti dokumenteeritud erand turbe, kolmandate osapoolte õiguste või privaatsuse tõttu. Taaskasutage enne ehitamist, kontrollides valitsuseülest kataloogi, ning küpsetage avatud, taaskasutatavad, hästi dokumenteeritud tarned ja säilitatud õigused hankesse, et saaksite hooldatavat koodi, mitte patenteeritud musti kaste. Hoidke avaldatud kood päris haldurluse all ning hoidke erandiprotsess kitsas ja läbipaistev, et see sulgeks ainult seda, mida peab.

## Näited

**Idufirma.** Nelja inimesega idufirma, kes ehitab mobiilirakendust, koostab peaaegu kõik avatud lähtekoodist ega oma töötajate seas juristi. Copyleft-i hirmust keelamise asemel kirjutavad asutajad ühelehelise poliitika: lubavad litsentsid nagu MIT ja Apache 2.0 on eelnevalt heaks kiidetud, tugev copyleft nagu GPL on sisemiste tööriistade jaoks korras, kuid tarnitavast rakendusest blokeeritud avalikustamiskohustuste vältimiseks, ja kõik ebatavaline saab kiire asutaja ülevaatuse. Nad lisavad torustikku litsentsi- ja haavatavusskaneerimise, et keelatud litsents ei saaks väljalaskesse lipsata, hoiavad SBOM-i esimesest päevast ja viivad väikese paranduse kriitilisse teeki ülesvoolu, et lõpetada privaatse paika kandmine läbi iga uuenduse. Selle õigesti tegemine varakult säästab neid ka valusast üllatusest, kui omandaja hoolsuskontroll lõpuks sõltuvuspuud kammib.

**Suurettevõte.** Tarkvaratarnija, kes tarnib levitatavat toodet, käitab OSPO-d. OSPO hoiab heakskiidetud litsentside nimekirja, sisemist kureeritud komponentide hoidlat ja automatiseeritud litsentsi- ning haavatavusskaneerimist igas torustikus. Kui arendaja toob sisse uue sõltuvuse, kontrollib torustik selle litsentsi poliitika vastu, genereerib tootega kaasas käivad omistamismärkused ja märgib kõik, mis nõuab ülevaatust. Tugeva copyleft-i komponendid on lubatud sisemiste tööriistade jaoks, kuid levitatavast tootest blokeeritud, et vältida avalikustamiskohustusi. Ettevõte viib parandused mõnele kriitilisele sõltuvusele ülesvoolu. See kõrvaldas privaatsete paikade tagavara, mida selle insenerid kandsid läbi iga uuenduse.

**Riigisektor.** Riiklik digitaalteenistus tegutseb „avalik raha, avalik kood“ poliitika all. Uued teenused ehitatakse avatud standarditele, arendatakse vaikimisi avalikult avalikus koodihoidlas ja taaskasutatakse asutuste vahel. Selle hankemallid nõuavad tarnijatelt avatud, hästi dokumenteeritud, taaskasutatava koodi tarnimist, valitsus säilitab õigused avaldada ja muuta. Enne uue komponendi alustamist otsivad meeskonnad valitsuseülesest kataloogist olemasolevat taaskasutatavat koodi. Turbetundlikud moodulid vabastatakse avaldamisest dokumenteeritud protsessi kaudu, mitte kogu süsteemi suletuks tehes.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Avatud lähtekoodi hea haldamine on vahe tohutu hoova kätte saamise ja selle peidetud kulude eest maksmise vahel. Avatud lähtekood lubab suurel organisatsioonil seista alusel, mida ta iial endale ehitada ei saaks. Kuid [omamise kogukulu](https://en.wikipedia.org/wiki/Total_cost_of_ownership) hõlmab vastavust, turbepaikamist ja lõplikku migratsiooni, kulusid, mis saabuvad olenemata sellest, kas te neid planeerite. Tahtlik haldamine muudab ettearvamatud, kallid kriisid väikesteks, ühtlasteks, planeeritud kuludeks. Need kriisid hõlmavad copyleft-rikkumist, mis leitakse omandamise hoolsuskontrolli ajal, hädamigratsiooni hüljatud komponendilt või haavatavust sõltuvuses, millest keegi ei teadnud.

Kasutuselevõtu kulu on tagasihoidlik ekspositsiooni kõrval: OSPO või töörühm, skaneerimise tööriistad ja inventuuri hoidmise distsipliin. *Mittevõtmise* kulu ilmneb juriidilise vastutusena, ebaõnnestunud hoolsuskontrollidena, paikamata sõltuvustest tagasi jälgitud turbeintsidentidena ja edasi lükatud uuenduste liituva kuluna, mis lõpuks sunnivad valusaid suure paugu migratsioone. Juhtkonnale juhtumi esitamisel raamistage avatud lähtekoodi haldamine tarneahela haldamisena enamiku oma koodibaasi jaoks. Märkige ka strateegiline tulu: vältitud lukustus, kiirem tarne, talentide ligimeelitamine ja mõjuvõim ökosüsteemide üle, millest sõltute. Valitsuses lisage mandaadi mõõde. Avatus on sageli nõutud, mitte valikuline, ja selle hea tegemine väldib nii mittevastavust kui dubleeritud avalikku kulutust.

## Antimustrid ja lõksud

- **Kopeeri-kleebi litsentsimine.** Arendajad toovad komponente sisse ilma litsentsi kontrollita, avastades kohustused alles auditil või omandamisel.
- **Inventuuri pole.** Suutmatus vastata „mida me kasutame ja millise litsentsi all?“, kui haavatavus või litsentsiküsimus tekib.
- **Copyleft-paanika.** Kogu copyleft-i keelamine hirmust, mitte mõistmisest, loobudes väärtuslikest ökosüsteemidest.
- **Hüljatud avatud lähtekoodiga väljalase.** Projekti avaldamine tähelepanuga ja siis selle iial hooldamine, mainet kahjustades.
- **Transitiivsete sõltuvuste ignoreerimine.** Otseste sõltuvuste kontrollimine, samal ajal kui päris risk peidab end mitu kihti sügavale.
- **Eluea lõpu üllatus.** Avastamine, et põhikomponent kaotas toe kuid tagasi, alles siis, kui haavatavus sunnib tähelepanu.
- **Poliitika aeglasem kui kopeerimine.** Vastavusprotsess nii raske, et arendajad väldivad seda, luues nähtamatuid varjusõltuvusi.
- **Valitsuse mustad kastid.** Patenteeritud süsteemide hankimine, mida asutus ei saa hooldada, jagada ega neist väljuda, rikkudes vaikimisi avatuse põhimõtteid.

## Küpsusmudel

**Tase 1: algatamine.** Arendajad lisavad avatud lähtekoodi vabalt ilma poliitika ja inventuurita. Litsentse ei uurita ja copyleft-kohustused on teadmata. Eluea lõppu avastatakse kogemata, tavaliselt kui haavatavus sunnib tähelepanu. Keegi ei oma avatud lähtekoodi strateegiat.

**Tase 2: arendamine.** Põhipoliitika ja heakskiidetud litsentside nimekiri on olemas ja mõned meeskonnad järgivad neid. Skaneerimine toimub, kuid sageli käsitsi, hilja või ainult mõnel projektil. Suuremate süsteemide inventuuri hoitakse, samal ajal kui transitiivsed sõltuvused jäävad kaardistamata. Panustamine ja eluea lõpu käsitlemine on ad hoc ja meeskondade vahel ebajärjekindel.

**Tase 3: standardimine.** OSPO või samaväärne omab strateegiat, poliitikat ja tööriistu organisatsiooni ulatuses. Litsentsi- ja haavatavusskaneerimine on automatiseeritud igas torustikus, omistamise ja märkuse failid genereeritakse automaatselt ning ehitus on väravdatud, nii et keelatud litsents ei saa siseneda. SBOM-e hoitakse transitiivse puuni, panustamine järgib dokumenteeritud protsessi, eluea lõppu jälgitakse planeeritud migratsioonidega ja valitsusmeeskonnad avaldavad vaikimisi.

**Tase 4: juhtimine.** Programmi mõõdetakse ja kontrollitakse lähtetasemete vastu. Jälgite poliitikaskaneerimise katvust üle teenuste, keskmist aega avalikustatud sõltuvushaavatavuse paikamiseks, turbetoe akna sees olevate komponentide osa, litsentsirikkumise väljapääsu määra, sõltuvuste värskuse viivitust ja ülesvoolu viidud privaatsete paikade arvu. Copyleft-i paigutust levitamispiiri suhtes jälgitakse ja sihtide vastu olevad mõõdikud juhivad iga jätkamise-või-mitte otsust arvamuse asemel.

**Tase 5: orkestreerimine.** Avatud lähtekood on pidevalt täiustatud strateegiline vara, mis on lõimitud üle organisatsiooni. Vastavus on täielikult automatiseeritud ja mittevastavad komponendid ei saa tootmisse jõuda. Investeerite tahtlikult kriitilistesse ülesvoolu projektidesse, panustate rutiinselt ja haldate oma hästi käitatud projekte. Sõltuvuste värskust ja eluea lõppu hallatakse kohanduvalt, kui risk ja mõõdikud nihkuvad, ning avatusest saab tõeline konkurentsi- ja kodanikueelis.

## Arutelumõtted

- Kus on õige joon kiire lubava vaikeväärtuse ja kontrolli vahel, mis on vajalik juriidilise ja turbevõla vältimiseks?
- Millal peaks organisatsioon rahastama või hooldama kriitilist ülesvoolu sõltuvust, mitte käsitlema seda tasuta?
- Kuidas otsustate, milliseid oma komponente tasub avatud lähtekoodina välja lasta ja hallata?
- Mis on valitsuse jaoks kaitstav protsess komponentide vabastamiseks avalda-vaikimisi reeglist, rikkumata põhimõtet?
- Kui sügavale transitiivsetesse sõltuvustesse peab litsentsi- ja turbeülevaatus realistlikult minema?
- Kas võrgu copyleft (AGPL) muudab teie ehita-versus-võta-kasutusele arvutust tarkvara jaoks, mida pakute teenusena?

## Põhijäreldused

- Avatud lähtekood on enamiku koodibaaside enamus ja seda tuleb hallata tarneahelana, mitte käsitleda tasuta ja tagajärjeta.
- Litsentsidel on päris kohustused; mõistke lubava, nõrga copyleft-i, tugeva copyleft-i ja võrgu copyleft-i perekondi ning kuidas levitamine ja kombineerimine kohustusi käivitavad.
- Tehke vastav tee kiireimaks teeks kureerimise, automatiseeritud skaneerimise ja selgete vaikeseadete kaudu, muidu arendajad väldivad poliitikat.
- Seadke üles OSPO, mis omab strateegiat, vastavust, panustamist ja haldurlust mastaabis.
- Hoidke SBOM-i, hoidke sõltuvused värsked väikeste sammudega ja planeerige eluea lõppu enne, kui see kriisi sunnib.
- Valitsuses vaikimisi avatud standardid ja avaldage avaliku raha kood, taaskasutades enne ehitamist.

## Viited ja lisalugemine

- Heather Meeker, *Open (Source) for Business* ja *Open Source for Business*
- Van Lindberg, *Intellectual Property and Open Source*
- The Linux Foundation ja TODO Group, *OSPO guides* ja *Open Source Program Office resources*
- OpenChain (ISO/IEC 5230), *Open Source Licence Compliance*
- Software Package Data Exchange (SPDX, ISO/IEC 5962) specification
- CycloneDX SBOM specification
- Free Software Foundation, *GNU General Public Licence* ja *GPL FAQ*
- Open Source Initiative, *The Open Source Definition* ja approved licence list
- Free Software Foundation Europe, *Public Money, Public Code*
- U.S. Federal Source Code Policy ja Code.gov guidance
- UK Government, *Technology Code of Practice* ja open-standards principles
