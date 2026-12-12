# 4.5 Privaatsus ja andmekaitse

## Ülevaade ja motivatsioon

Turve kaitseb andmeid loata juurdepääsu eest. Privaatsus esitab teistsuguse küsimuse: kas te peaksite neid andmeid üldse koguma, kasutama ja hoidma ning kas inimestel, keda need kirjeldavad, on sõnaõigus? Need kaks kattuvad, kuid ei ole samad. Võite olla täiesti turvaline ja siiski privaatsust rikkuda. Teete seda, kogudes andmeid, mida teil pole õigust hoida, kasutades neid eesmärkideks, millega inimesed iial ei nõustunud, või viies neid üle piiride viisil, mida seadus keelab. Suurte meeskondade jaoks on privaatsus kavandipiirang. See puudutab iga teenust, mis käsitleb isikuandmeid, mis tänapäeval tähendab peaaegu kõiki.

Panused on kõrged ja tõusvad. Privaatsusregulatsioon on levinud kogu maailmas. See kannab trahve, mis skaleeruvad tuluga, ja annab üksikisikutele jõustatavad õigused nende andmete üle. Ettevõtete jaoks kutsub isikuandmete väärkäsitlemine esile regulatiivset tegevust, kollektiivhagisid ja kliendiusalduse kaotust, mida on kallis taastada. Riigi jaoks on kohustus veelgi raskem. Kodanikud ei saa oma maksu-, tervise- või toetusandmete jaoks teist pakkujat valida, seega on riigil neile eriline hoolsuskohustus. Ja privaatsusrikked söövad avalikku usaldust, millest riik sõltub.

See peatükk käsitleb privaatsust inseneridistsipliinina. Käsitleme algusest peale privaatsuse jaoks kavandamist, andmete vastutustundlikku minimeerimist ja säilitamist, tundlike kategooriate nagu [PII](https://en.wikipedia.org/wiki/Personally_identifiable_information) ja [PHI](https://en.wikipedia.org/wiki/Protected_health_information) klassifitseerimist ja kaitsmist, nõusoleku ja õigusliku aluse käsitlemist ning piiriülese edastuse ja asukoha nõuete haldamist, mis üha enam arhitektuuri kujundavad.

*Vt ka:* peatükk 4.6 (vastavus ja valitsemine), peatükk 7.1 (andmestrateegia ja valitsemine) ning peatükk 4.1 (turbe alused ja kultuur).

## Põhiprintsiibid

- **[Privaatsus kavandi järgi](https://en.wikipedia.org/wiki/Privacy_by_design) ja vaikimisi.** Ehitage privaatsus algusest peale sisse ja tehke kõige privaatsust kaitsev seadistus vaikeväärtuseks.
- **[Andmete minimeerimine](https://en.wikipedia.org/wiki/Data_minimization).** Koguge ainult seda, mida tõesti vajate, hoidke seda ainult nii kaua, kui seda vajate, ja jagage seda ainult vajaduse korral.
- **Eesmärgi piiramine.** Kasutage andmeid ainult konkreetsetel eesmärkidel, mis koguti avalikustati.
- **Õiguslik alus.** Omage kehtivat õiguslikku põhjendust iga töötlemistegevuse jaoks.
- **Üksikisiku õigused.** Austage inimeste õigusi oma andmetele juurde pääseda, neid parandada, kustutada ja üle kanda.
- **Läbipaistvus.** Öelge inimestele selgelt, mida kogute, miks ja kellega seda jagate.
- **Vastutus.** Olge võimeline vastavust demonstreerima, mitte lihtsalt väitma.

## Soovitused

### Kavandage privaatsuse jaoks algusest peale

Valmis süsteemile külge kruvitud privaatsus on kallis ja puudulik. Ehitage see algusest peale sisse.

- Viige läbi **[andmekaitse mõjuhinnangud](https://en.wikipedia.org/wiki/Data_protection_impact_assessment) (DPIA-d)** uutele süsteemidele ja funktsioonidele, mis töötlevad isikuandmeid suures mahus või kannavad kõrgemat riski, tuvastades ja leevendades privaatsusriske enne ehitamist.
- Tehke vaikeväärtused privaatsust kaitsvaks: nõusolek (opt-in), mitte keeldumine (opt-out) mittevajaliku töötlemise puhul, minimaalsed andmeväljad ja lühim mõistlik säilitusaeg.
- Kaasake privaatsusekspertiis kavandisse vara, turbe ohumodelleerimise kõrval, et mõlemat kaaluda usalduspiiri etapis.
- Hoidke **andmekaarti või inventuuri**: milliseid isikuandmeid hoiate, kus need elavad, miks ja kuhu need voolavad. Te ei saa kaitsta andmeid ega nende eest aru anda, kui te neid ei näe.

### Minimeerige, säilitage ja kustutage vastutustundlikult

Iga isikuandmete tükk, mida hoiate, on nii kohustus kui ka vara.

- **Minimeerige kogumist:** vaidlustage iga väli. Kui te seda väljatoodud eesmärgiks ei vaja, ärge koguge.
- **Seadke säilitusajakavad** andmetüübi ja eesmärgi järgi ning jõustage need automatiseeritud kustutamisega. Andmed, mida hoitakse „igaks juhuks“, on andmed, mis ootavad rikkumist või kohtukutset.
- **Toetage õigust kustutamisele:** ehitage võime leida ja kustutada üksikisiku andmed kõigis süsteemides, sealhulgas varukoopiates ja allavoolu koopiates, õiguslike tähtaegade jooksul. See on palju lihtsam, kui see on sisse kavandatud, mitte külge kruvitud.
- **[Anonümiseerige](https://en.wikipedia.org/wiki/Data_anonymization) või koondage** andmeid analüütika ja testimise jaoks, et tuvastatavad andmed ei levi teisestesse keskkondadesse.

### Klassifitseerige ja kaitske tundlikke andmeid

Kõik isikuandmed ei kanna sama riski ja mõned kategooriad kannavad erilist õiguslikku kaalu.

- Klassifitseerige andmed tasemeteks, eristades **PII-d** (isikut tuvastatav teave), **PHI-d** (kaitstud terviseteave), rahandusandmeid ja eriliike (nagu rass, religioon, tervis, biomeetria või seksuaalsus), mis kannavad tõstetud õiguslikku kaitset.
- Rakendage kaitset tundlikkusega võrdeliselt: tugevamad juurdepääsukontrollid, krüpteerimine ja seire kõige tundlikumatele tasemetele.
- Kasutage **[tokeniseerimist](https://en.wikipedia.org/wiki/Tokenization_(data_security))**, et asendada tundlikud väärtused (nagu kaardinumbrid või riiklikud identifikaatorid) mittetundlike tokenitega, kahandades süsteeme, mis kunagi toorandmeid puudutavad, ja seeläbi kahandades vastavuse ulatust.
- Kasutage **[pseudonümiseerimist](https://en.wikipedia.org/wiki/Pseudonymization)**, et eraldada identifikaatorid kirje ülejäänud osast, nii et andmed on vähem otseselt omistatavad, vähendades riski, säilitades samas kasulikkuse.
- Maskeerige tundlikud andmed logides, veateadetes, analüütikas ja mittetootmiskeskkondades.

### Käsitlege nõusolekut ja õiguslikku alust õigesti

Isikuandmete töötlemine nõuab kehtivat õiguslikku alust ja nõusolek on neist ainult üks.

- Tuvastage ja dokumenteerige **õiguslik alus** iga töötlemistegevuse jaoks: nõusolek, leping, õiguslik kohustus, elulised huvid, avalik ülesanne või õigustatud huvid, sõltuvalt kohaldatavast režiimist.
- Kus nõusolek on alus, tehke see **vabatahtlik, konkreetne, teadlik ja üheselt mõistetav**, võrdselt lihtsa viisiga see tagasi võtta. Eelnevalt märgitud ruudud ja ühendatud nõusolek ei ole kehtivad.
- Salvestage nõusolek: millega inimene nõustus, millal ja millistel tingimustel, et saaksite seda demonstreerida.
- Austage **eesmärgi piiramist**: ärge kasutage andmeid ümber millekski, mis ei sobi kokku sellega, miks need koguti, ilma uue aluseta.
- Austage signaale nagu [Do Not Track](https://en.wikipedia.org/wiki/Do_Not_Track) / [Global Privacy Control](https://en.wikipedia.org/wiki/Global_Privacy_Control) ja keeldumistaotlusi, kus seadused seda nõuavad.

### Hallake piiriülest edastust ja andmete asukohta

Kus andmed füüsiliselt elavad ja liiguvad, on nüüd esmajärguline arhitektuurimure.

- Mõistke **andmete asukoha** nõudeid: mõned jurisdiktsioonid nõuavad, et teatud andmed jääksid riigipiiride sisse, ja mõned riigi andmed peavad jääma konkreetsetesse suveräänsetesse või akrediteeritud keskkondadesse.
- **Piiriüleste edastuste** puhul tagage kehtiva õigusliku mehhanismi (piisavusotsused, tüüplepingutingimused või samaväärne) olemasolu ja dokumenteerimine.
- Kavandage asukoha jaoks algusest peale: piirkonda kinnitatud salvestus, andmete lokaliseerimine ja hoolikas kontroll selle üle, kuhu varukoopiad, logid ja analüütikaandmed voolavad, kuna need lekitavad sageli andmeid üle piiride märkamatult.
- Jälgige alltöötlejaid ja kolmandaid osapooli; tarnija, kes viib andmed välismaale, võib rikkuda asukohakohustusi teie nimel.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| Agressiivne andmete minimeerimine | Vähem riski, väiksem rikkumise mõju, lihtsam vastavus | Võib piirata analüütikat ja tulevasi tootevõimalusi |
| Pikk säilitamine | Rikas ajalugu analüütikaks, ML-iks, vaidlusteks | Suurem kohustus, rikkumise kokkupuude, kustutamise keerukus |
| Tokeniseerimine | Kahandab vastavuse ulatust, kaitseb toorandmeid | Lisasüsteemi keerukus, turvatav tokenivõlv |
| Opt-in vaikeväärtused | Tugevam usaldus, selge vastavus | Madalamad andmemahud, raskemad kasvumõõdikud |
| Piirkondlik andmete asukoht | Täidab õiguslikke mandaate, loob suveräänsuse usaldust | Arhitektuuriline keerukus, kõrgem kulu, dubleeritud taristu |
| Tsentraliseeritud andmejärv | Analüütika võimsus, üks allikas | Kontsentreeritud risk, raskem eesmärgi piiramine |

Keskne pinge on ärilise andmenälja ja andmete esindatava kohustuse vahel. Toote- ja analüütikameeskonnad tahavad loomulikult rohkem koguda ja kauem hoida. Privaatsusdistsipliin tõmbab vastupidiselt. Küps lahendus raamistab andmeid kui kohustust, mida tuleb põhjendada, mitte vara, mida kuhjata. Iga kogumis- ja säilitusotsus peab oma koha ära teenima riski vastu, mille see loob. Andmete asukoht lisab kulu versus vastavuse mõõtme. Suveräänsusnõuete täitmine võib taristut korrutada, kuid see on mõnel turul ja riigi kontekstis lihtsalt vaieldamatu.

## Küsimused meeskonnaga arutamiseks

1. **Mis on teie säilitusajakava iga isikuandmete klassi jaoks ja mis jõustab kustutamist?** Andmed, mida hoitakse „igaks juhuks“, on andmed, mis ootavad rikkumist või kohtukutset, seega vajab iga väli ja iga kirje määratletud eluiga, mis on seotud selle eesmärgiga. Otsustage ajakava andmetüübi järgi, seejärel jõustage see automatiseeritud kustutamisega, mitte usaldage kedagi meeles pidama. Ettevõtete jaoks kahandab see korraga rikkumise kokkupuudet ja salvestuskulu ning riigi jaoks joondub see seadusjärgsete kohustustega hoida kodanike andmeid mitte kauem, kui seadus lubab. Tooge valim oma vanimatest salvestatud kirjetest ja küsige, kes neid veel vajab ja millisel alusel, sest aus vastus on sageli mitte keegi. Kui kustutamine on käsitsi või puudub, kogunevad andmed igavesti ja teie kohustus kasvab vaikselt bilansis.

2. **Milliseid tundlikke välju saate tokeniseerida või pseudonümiseerida, et kahandada nii riski kui ka vastavuse ulatust?** Kaardinumbrite või riiklike identifikaatorite asendamine tokenitega piirab toorväärtused väikese tihedalt kontrollitud võlviga, mis kärbib järsult süsteeme, mis kuuluvad auditite nagu PCI-DSS ulatusse. Pseudonümiseerimine eraldab identifikaatorid kirje ülejäänud osast, vähendades riski, hoides samas andmed analüütika ja testimise jaoks kasulikuna. Otsustage, millised kõrge tundlikkusega väärtused õigustavad tokenivõlvi (lisakeerukus, turvatav võlv) ja millised vajavad lihtsalt maskeerimist logides ja mittetootmises. Tooge kaart sellest, kuhu toored tundlikud väärtused täna voolavad, sest iga süsteem, mis neid puudutab, on süsteem, mida peate kaitsma ja auditeerima. Reguleeritud ja riigi andmete puhul on see ulatuse vähendamine üks väheseid käike, mis vähendab korraga kulu ja riski, seega sihtige kõigepealt oma kõige tundlikumaid välju.

3. **Mis käivitab enne teie järgmise funktsiooni tarnimist andmekaitse mõjuhinnangu ja kes seda läbi viib?** Valmis süsteemile külge kruvitud privaatsus on kallis ja puudulik, seega peab DPIA toimuma vara, turbe ohumodelleerimise kõrval, kui saate kavandit veel odavalt muuta. Otsustage päästik (uus töötlemine suures mahus, eriliigi andmed, uus eesmärk) ja nimetage, kes hindamist omab, et see tarnesurve all pragudest läbi ei kukuks. Päris DPIA võib tabada ülekogumise enne käivitamist, näiteks lülitades täpse asukoha jämedale piirkonnaandmele ilma tootekaotuseta. Tooge eelseisev funktsioon ja käige see läbi: milliseid isikuandmeid see kogub, miks ja kas vähem tüütav kavand saavutab sama eesmärgi. Riigi teenuste jaoks, millest kodanikud loobuda ei saa, on see varajane kontroll osa hoolsuskohustusest, seega tehke see väravaks, mitte järelmõtteks.

4. **Kui isikuandmed ületavad piiri, sealhulgas varukoopiate, logide ja alltöötlejate kaudu, milline õiguslik mehhanism katab iga ületuse ja kas saate seda tõestada?** Asukoha ja edastuse reeglid kujundavad nüüd arhitektuuri sama palju kui mis tahes jõudlusnõue ning ületused, mis meeskondi tabavad, on harva ilmsed: välismaisele jälgitavuse tööriistale saadetud logi, odavamasse piirkonda replikeeritud varukoopia või alltöötleja, kes viib andmed vaikselt välismaale. Suure organisatsiooni jaoks on konkureerivad surved päris, sest piirkonda kinnitatud taristu maksab rohkem ja dubleerib operatsioone, ometi võib üksainus ebaseaduslik edastus tühistada turule sisenemise või käivitada jõustamiskorralduse. Tooge praegune andmevoo kaart, mis nimetab iga koha, kus isikuandmed füüsiliselt asuvad või liiguvad, õiguslik mehhanism iga ületatava piiri jaoks (piisavusotsus, tüüplepingutingimused või samaväärne) ja alltöötlejate nimekiri koos nende asukohtadega. Riigi ja suveräänsete andmete kontekstides käsitlege asukohta kõva arhitektuuripiiranguna, mitte lepingupunktina, kuna mõned kirjed ei tohi iial akrediteeritud riiklikest keskkondadest lahkuda ning vastutav asutus ei saa seda kohustust tarnijale delegeerida.

5. **Milline õiguslik alus toetab iga töötlemistegevust ja kas saaksite seda valikut homme reguleerijale kaitsta?** Nõusolek on ainult üks mitmest õiguslikust alusest ja meeskonnad valivad selle sageli vaikimisi, kui leping, õiguslik kohustus, avalik ülesanne või õigustatud huvid oleksid nii ausamad kui ka vastupidavamad. See loeb mastaabis, sest nõrk või valesti valitud alus võib terve torustiku tühistada ja töötlemise lahtiharutamine, mille tegemiseks teil õigust ei olnud, on palju kallim kui õige aluse valimine ette. Kaaluge konkureerivaid kaalutlusi avalikult: nõusolek annab üksikisikutele kontrolli, kuid selle saab tagasi võtta ja see peab olema vabatahtlik, konkreetne ja ühendamata, samas kui alus nagu õigustatud huvid väldib nõusolekuväsimust, kuid nõuab dokumenteeritud kaalumistesti. Tooge register, mis kaardistab iga töötlemistegevuse selle väidetavale alusele, seda toetavad tõendid ja kuidas te tagasi võtaksite või vahetaksite, kui vaidlustataks. Riigis toetub enamik põhitöötlust avalikule ülesandele, mitte nõusolekule, seega olge täpne selle suhtes, kus algab valikuline tagasivõetav nõusolek, sest nende kahe hägustamine kahandab usaldust, mida kodanikel pole muud võimalust laiendada.

6. **Kui isik kasutaks täna oma õigust juurdepääsule, kustutamisele või kaasaskantavusele, kas saaksite seda rahuldada üle iga süsteemi õigusliku tähtaja jooksul?** Üksikisiku õigusi on lihtne privaatsuspoliitikas lubada ja raske arhitektuuris täita, mis hajutas isikuandmete koopiad varukoopiatesse, vahemällu, analüütikahoidlatesse ja allavoolu teenustesse. Suure meeskonna jaoks on see hetk, kui abstraktne vastavus muutub konkreetseks inseneritestiks, ja mahalastud seadusjärgne tähtaeg on nii teatatav rike kui ka signaal, et te ei näe tegelikult oma andmeid. Konkureeriv kaalutlus on kulu ja keerukus, sest tõelise süsteemideülese kustutamise ja ekspordi ehitamine on päris töö, kuid alternatiiv on käsitsi aeglane veaohtlik täitmine, mis ei skaleeru ja rikub vaikselt seadust. Tooge aus läbikäik ühest päris taotlusest vastuvõtust lõpuni, sealhulgas kuidas varukoopiate ja kolmandate osapooltega ühendust saadakse, ja mõõtke see õigusliku tähtaja vastu. Riigi teenuste puhul, mille juurest inimesed lahkuda ei saa, käsitlege iseteeninduslikku, täielikku ja auditeeritavat õiguste täitmist osana hoolsuskohustusest, mitte funktsioonina, mille hilisemaks ajastada.

## Sektori vaade

**Idufirma.** Pisikese meeskonna ja väikese varuga käsitlege privaatsust odava kindlustusena, mitte programmina, mida te mehitada ei suuda. Koguge ainult välju, mida teie põhifunktsioon vajab, hoidke kerget arvutustabeli andmekaarti, et saaksite tegelikult kustutamistaotlusele vastata, ning hoidke e-kirjad ja tokenid oma logidest väljas. Selge nõusolekuvoog ja päris kustutamine maksavad nüüd ühe pärastlõuna; nende järelpaigaldamine pärast seda, kui teie esimene ettevõttekostja või reguleerija küsib, maksab palju rohkem ja ülekogutud andmed on kohustus, mida hoidmisest te midagi ei võida.

**Väikeettevõte.** Pühendatud privaatsusspetsialisti ja kitsa eelarveta toetuge ostetavatesse tööriistadesse juba sisseehitatud privaatsuskontrollidele ning eelistage tarnijaid, kes teevad andmekäsitluse läbipaistvaks ja asukoha selgeks. Raamistage otsus ostmise versus ehitamise kaudu: te ei ehita peaaegu kunagi ise tokeniseerimist ega õiguste täitmist, seega valige platvormid, mis pakuvad säilitusreegleid, eksporti ja kustutamist karbist välja. Teadke, milliseid isikuandmeid hoiate ja kus vale või kaotatud kirje maksaks teile kliendi, ning kirjutage iga kasutuse jaoks üles õiguslik alus, isegi kui dokument on lühike.

**Suurettevõte.** Mastaabis on probleem järjepidevus paljude meeskondade üle: jagatud andmekaart, standardiseeritud klassifikatsioonitasemed ja jõustatud säilitamine, et ükski üksik rühm ei muutuks nõrgaks lüliks. Eelarvestage inseneeria süsteemideüleseks kustutamiseks, tokeniseerimise võlvideks ja asukohateadlikuks arhitektuuriks selgesõnaliselt ning valitsege alltöötlejaid keskselt, et üks tarnija ei saaks teie nimel edastuskohustust rikkuda. Tehke DPIA-d tarneprotsessis väravaks ja mõõtke privaatsushoiakut, sest audiitorid ja reguleerijad nõuavad teilt vastavuse demonstreerimist, mitte lihtsalt väitmist.

**Riigisektor.** Hankereeglid, läbipaistvuskohustused ja avalik vastutus kujundavad iga valiku ning kodanikud ei saa oma maksu-, tervise- või toetusandmeid mujale viia, seega on hoolsuskohustus tõstetud. Kinnitage tundlikud kirjed akrediteeritud riiklikesse keskkondadesse, sealhulgas varukoopiad ja analüütika, siduge iga tarnija lepinguliselt samade asukoha- ja kustutamiskohustustega ning dokumenteerige põhitöötluse õiguslik alus (sageli avalik ülesanne), hoides samas valikulised kasutused eraldi tagasivõetava nõusoleku all. Avaldage lihtkeelsed kirjeldused sellest, mida kogute ja miks, ning tehke õiguste täitmine seadusjärgsete tähtaegade jooksul töökindlaks, sest privaatsusrike siin söövab avalikku usaldust, millest teenus sõltub.

## Näited

**Idufirma.** Varajases järgus tarbijarakendus kogub ainult andmeid, mida see tõesti vajab, sest iga lisaväli on kohustus, mida see hiljem kaitsta ei tahaks. See hoiab lihtsat arvutustabeli andmekaarti sellest, kus isikuandmed elavad, et saaks tegelikult kustutamistaotlusele vastata, hoiab e-kirjad ja tokenid oma logidest väljas ning seab põhisäilitusreegli kaua surnud kontode andmete puhastamiseks. Selge nõusolekuvoo ja päris kustutamise ehitamine nüüd maksab ühe pärastlõuna; nende järelpaigaldamine pärast seda, kui esimene ettevõttekostja või reguleerija küsib, maksab palju rohkem.

**Suurettevõte.** Ülemaailmne tarbijarakendus viib enne uue soovitusfunktsiooni käivitamist läbi DPIA ja avastab, et see kogub tarbetult täpset asukohta; meeskond lülitub jämedale piirkonnaandmele, vähendades riski ilma tootekaotuseta. Kaardinumbrid on tokeniseeritud, nii et ainult väike tihedalt kontrollitud võlv hoiab toorväärtusi, kahandades ettevõtte [PCI](https://en.wikipedia.org/wiki/Payment_Card_Industry_Data_Security_Standard) (maksekaarditööstus) ulatust dramaatiliselt. Automatiseeritud säilitusreeglid puhastavad passiivse konto andmed ajakava järgi ja iseteeninduslik voog laseb kasutajatel eksportida ja kustutada oma andmed õigusliku tähtaja jooksul üle kõigi süsteemide, sealhulgas varukoopiate.

**Riigisektor.** Riiklik tervishoiuteenistus klassifitseerib kõik patsiendikirjed PHI-ks ja eriliigi andmeteks, jõustades ranged juurdepääsukontrollid, krüpteerimise ja auditilogimise. Andmete asukoha poliitika hoiab kõik kirjed riigipiiride sees, sealhulgas varukoopiad ja analüütika, ning iga tarnija on lepinguliselt samaga seotud. Kodanikel on põhitöötluse dokumenteeritud õiguslik alus (avalik ülesanne), samas kui valikulised teadusuuringute kasutused nõuavad eraldi tagasivõetavat nõusolekut, mis on salvestatud ja austatud. Andmekaart toetab võimet vastata juurdepääsu- ja kustutamistaotlustele seadusjärgsete tähtaegade jooksul.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Privaatsusinvesteeringut raamistatakse sageli puhta vastavuskuluna, kuid see alahindab seda. Omamise kogukulu hõlmab DPIA protsesse, andmete kaardistamise ja inventuuri tööriistu, tokeniseerimise ja säilitamise taristut ning inseneeriat üksikisiku õiguste ja asukoha toetamiseks. Kaaluge seda mitteinvesteerimise kulu vastu, mis on tõsine ja üha tõenäolisem. Privaatsustrahvid ulatuvad nüüd protsentideni ülemaailmsest tulust, kollektiivhagid järgnevad suurtele rikkumistele ja reguleerijad on näidanud, et nad tegutsevad. Lisaks trahvidele hävitab väärkäsitletud privaatsus kliendiusalduse, mis tulu toetab. Ja privaatsusrikke parandamine tagantjärele (kustutamise järelpaigaldamine, ebaseaduslike andmevoogude lahtiharutamine) maksab palju rohkem kui selle sissehitamine.

ROI-l on ka päris plusspool. Tugev privaatsus on konkurentsieristaja ning reguleeritud ja riigi turgudel on see eeltingimus äri üldse võitmiseks. Andmete minimeerimine vähendab otse rikkumise kokkupuudet ja salvestuskulu ning tokeniseerimine kahandab auditite nagu PCI-DSS kallist ulatust. Juhtumi esitamisel juhtkonnale esitage privaatsust kahel viisil: riskiga kohandatud kohustuste haldusena päris regulatiivse kokkupuutega ja usaldusvarana, mis avab turge. Rõhutage, et privaatsus kavandi järgi on odav võrreldes privaatsusega kohtuasja järgi ning et andmed, mida hoitakse ilma eesmärgita, on bilansis istuv kohustus, mis ootab realiseerumist.

## Antimustrid ja lõksud

- **Koguge kõik, otsustage hiljem.** Andmete kuhjamine ilma eesmärgita, maksimeerides kohustust ilma kasuta.
- **Säilitamine hooletuse tõttu.** Mitte kunagi midagi kustutamine, sest ajakava puudub, nii et andmed kogunevad igavesti.
- **Nõusolekuteater.** Eelnevalt märgitud ruudud, ühendatud nõusolek või tumedad mustrid, mis on õiguslikult kehtetud ja söövad usaldust.
- **Kustutamine, mis jätab varukoopiad vahele.** Esmasest hoidlast kustutamine, kuid koopiate jätmine varukoopiatesse, logidesse ja analüütikasse.
- **PII logides ja testiandmetes.** Tundlike andmete levitamine vähekontrollitud keskkondadesse, kus need on kergesti paljastatavad.
- **Andmevoogude eiramine.** Tähelepanuta jätmine, et logid, varukoopiad, analüütika ja alltöötlejad liigutavad andmeid üle piiride.
- **Privaatsus ainult õigusliku murena.** Selle käsitlemine paberitööna, mitte inseneeria kavandipiiranguna.
- **Andmekaardi puudumine.** Võimetus vastata, kus isikuandmed elavad, mis teeb õiguste taotlused ja rikkumisele reageerimise võimatuks.

## Küpsusmudel

**Tase 1: algatamine.** Privaatsust käsitletakse reaktiivselt, kui üldse. Isikuandmeid kogutakse vabalt ilma inventuuri, minimeerimise või säilituspiiranguteta. Nõusolek on järelmõte, juurdepääsu- või kustutamistaotluste protsessi pole ja kus andmed füüsiliselt elavad, jääb läbi mõtlemata.

**Tase 2: arendamine.** Ilmuvad põhipraktikad, kuid need varieeruvad meeskonniti. Privaatsuspoliitika on olemas ja põhinõusolek on jäädvustatud, mõningase teadlikkusega säilitamisest. Õiguste taotlusi käsitletakse käsitsi ja aeglaselt, andmete klassifikatsioon on mitteametlik ning üks meeskond võib oma andmeid kaardistada, samal ajal kui teine kogub vabalt. Miski pole järjepidevalt üle organisatsiooni jõustatud.

**Tase 3: standardimine.** Privaatsus kavandi järgi on dokumenteeritud ja jõustatud kogu organisatsioonis. DPIA-d käivituvad kõrgema riskiga projektide jaoks, andmed on kaardistatud ja klassifitseeritud tasemeteks ning säilitusajakavad on jõustatud automatiseeritud kustutamisega. Õiguslik alus on dokumenteeritud iga töötlemistegevuse jaoks, kehtivad nõusolekumehhanismid on paigas, õiguste taotlused täidetakse tähtaegade jooksul ja asukohta käsitletakse reguleeritud andmete jaoks.

**Tase 4: juhtimine.** Privaatsusprogrammi mõõdetakse ja juhitakse lähtetasemete suhtes. Jälgite õiguste taotluste täitmise aega seadusjärgsete tähtaegade suhtes, säilituspoliitika katvust ja vanimate kirjete vanust, ulatuses olevate isikuandmete väljade arvu ja mitu neist on tokeniseeritud või pseudonümiseeritud, DPIA lõpetamise määrasid kvalifitseeruvate funktsioonide puhul ning auditites leitud haldamata piiriüleste voogude arvu. Mõõdikud toidavad määratletud lävendeid, nii et sihi rikkumine (tähtaja lähenev õiguste taotlus, ootamatu edastus, säilitamise triiv) käivitab dokumenteeritud reaktsiooni, selle asemel et märkamatuks jääda.

**Tase 5: orkestreerimine.** Privaatsus on vaikimisi inseneeria piirang, mis paraneb pidevalt ja on lõimitud kogu organisatsioonis. Minimeerimine, tokeniseerimine ja automatiseeritud säilitamine on standardsed, õiguste taotlused on iseteenindus ja täielikud üle kõigi süsteemide, sealhulgas varukoopiate, ning andmevooge ja asukohta jälgitakse ja jõustatakse pidevalt. Privaatsushoiak kohandub regulatsiooni, turgude ja arhitektuuri nihkudes, toites õppetunde tagasi kavandisse, nii et lähtetase jätkab tõusmist, mitte ainult ei püsi.

## Arutelumõtted

1. Kuidas lahendada pinge analüütikameeskondade vahel, kes tahavad rohkem andmeid, ja privaatsuse vahel, mis tahab vähem?
2. Milline on realistlik arhitektuur kustutamise austamiseks üle esmaste hoidlate, varukoopiate ja allavoolu koopiate?
3. Milline õiguslik alus sobib iga teie töötlemistegevusega ja kas saate valikut kaitsta?
4. Kuidas hoida isikuandmed logidest ja mittetootmiskeskkondadest väljas, silumist takistamata?
5. Millised andmete asukoha nõuded kehtivad teie turgudel ja kuidas varukoopiad ning analüütika neid keerulisemaks teevad?
6. Kuidas tuleks privaatsuse ja turbe ohumodelleerimist ühendada üheks kavandamistegevuseks?

## Põhijäreldused

- Privaatsus reguleerib, kas ja kuidas te isikuandmeid kasutate; see on turbest eristuv ja seda täiendav.
- Kavandage privaatsus algusest peale sisse DPIA-de ja privaatsust kaitsvate vaikeväärtustega.
- Minimeerige kogumist, jõustage säilitusajakavad ja ehitage tõeline kustutamisvõime.
- Klassifitseerige PII, PHI ja eriliigid ning kaitske neid proportsionaalselt tokeniseerimise ja maskeerimisega.
- Looge ja dokumenteerige õiguslik alus; tehke nõusolek vabatahtlikuks, konkreetseks ja tagasivõetavaks.
- Käsitlege andmete asukohta ja piiriülest edastust esmajärgu arhitektuuripiirangutena.
- Andmed on nii kohustus kui ka vara; nende kuhjamine ilma eesmärgita on risk, mis ootab realiseerumist.

## Viited ja lisalugemine

- Ann Cavoukian, *Privacy by Design: The 7 Foundational Principles*
- Euroopa Liit, *General Data Protection Regulation (GDPR)* tekst ja juhised
- National Institute of Standards and Technology, *Privacy Framework* ja *SP 800-122* (Guide to Protecting PII)
- ISO/IEC 27701, *Privacy Information Management*
- Daniel Solove, *Understanding Privacy*
- OECD, *Privacy Guidelines* ja *Fair Information Practice Principles (FIPPs)*
- California Consumer Privacy Act (CCPA/CPRA) õigusakti tekst ja reguleerija juhised
