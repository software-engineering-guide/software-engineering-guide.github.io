# 3.2 Arhitektuuristiilid ja -mustrid

## Ülevaade ja motivatsioon

Arhitektuuristiil on lai taaskasutatav kuju süsteemi korraldamiseks: kuidas see lahutatakse, kuidas osad suhtlevad ja kus jooksevad piirid. Selle valimine on suure organisatsiooni kõige kaalukamate (ja kõige valesti mõistetud) otsuste seas. Liiga sageli järgib valik moodi („kõik teevad [mikroteenuseid](https://en.wikipedia.org/wiki/Microservices)“), mitte meeskonna, valdkonna ja käitamistegelikkuse päris piiranguid. Tulemus on üks kahest segadusest: hajussüsteem, mida organisatsioon ei suuda käitada, või sassis [monoliit](https://en.wikipedia.org/wiki/Monolithic_application), mida keegi ei saa turvaliselt muuta. Kumbki pole stiili süü. Mõlemad tulevad stiili ja olukorra mittevastavusest.

Suurtele arendajameeskondadele loevad stiilid eelkõige [Conway seaduse](https://en.wikipedia.org/wiki/Conway%27s_law) tõttu: süsteemi struktuur kipub peegeldama seda ehitava organisatsiooni suhtlusstruktuuri. Seega on arhitektuuristiil ka organisatsiooni kavandamise otsus. Süsteemi teenusteks jagamine on tegelikult otsus meeskondade, omandi ja valvevastutuse jagamise kohta. Sadade inseneridega suurettevõtted saavad endale lubada (ja sageli vajavad) peeneteraliselt sõltumatult juurutatavaid teenuseid, sest see sõltumatus on see, kuidas paljud meeskonnad tarnivad üksteist blokeerimata. Suruge sama muster ühele väikesele meeskonnale ja see pärib kogu käitamismaksu ilma organisatsioonilise kasuta.

Riiklikud ja ettevõtte keskkonnad kuhjavad veel piiranguid: pikad süsteemide eluead, range muudatuste ohjamine, hankimistsüklid, lõimimine juurdunud registrisüsteemidega ja auditeeritavus. Need soosivad stiile, mis hoiavad piirid selged ja sõltuvused kergesti kontrollitavad. See peatükk annab ülevaate peamistest stiilidest: monoliidist mikroteenusteni, [sündmuspõhised arhitektuurid](https://en.wikipedia.org/wiki/Event-driven_architecture) koos [CQRS](https://en.wikipedia.org/wiki/Command_Query_Responsibility_Segregation)-iga ja sündmuste salvestamisega, [teenusevõrgu](https://en.wikipedia.org/wiki/Service_mesh) ja lüüsi mustrid, [serverivaba](https://en.wikipedia.org/wiki/Serverless_computing) lähenemine ning [kuusnurkse](https://en.wikipedia.org/wiki/Hexagonal_architecture_(software)) ja puhta arhitektuuri sisemised distsipliinid. Veel olulisem, see aitab öelda, millal igaüks sobib.

*Vt ka:* peatükk 2.2 (tarkvara kavandamise põhimõtted, sealhulgas [valdkonnapõhine kavandamine](https://en.wikipedia.org/wiki/Domain-driven_design)), peatükk 3.1 (arhitektuuri alused) ja peatükk 3.3 (hajussüsteemid).

## Põhiprintsiibid

- **Stiil järgneb jõududele, mitte moele.** Valige meeskonna suuruse, valdkonna keerukuse, koormuse ja käitamisküpsuse järgi, mitte kunagi selle järgi, et tehnoloogia on populaarne.
- **Päris vaenlane on sidusus, mitte juurutatavate üksuste arv.** Hästi moodulitatud monoliit võidab hajutatud suure mudapalli.
- **Hajutamine on hind, mida maksate sõltumatuse eest.** Jagage ainult siis, kui sõltumatu juurutamise, skaleerimise või rikete isoleerimise väärtus ületab võrgukutsete, osalise tõrke ja teenustevahelise andmete järjepidevuse kulu.
- **Piirid peaksid järgima ärivaldkonda.** Joondage teenused ja moodulid piiritletud kontekstidega (igaüks iseseisev valdkonnamudel oma selge piiriga), mitte tehniliste kihtidega.
- **Kavandage sisemus hästi sõltumata välisest.** Kuusnurkne/puhas kihistus hoiab äriloogika igas stiilis raamistikest ja taristust sõltumatuna.
- **Conway seadus on vältimatu, seega kasutage seda.** Kavandage meeskonnapiirid ja arhitektuur koos.
- **Alustage lihtsamalt, kui arvate vaja minevat.** Heast modulaarsest monoliidist saab teenuseid eraldada; enneaegse mikroteenuste segaduse lahti hajutamine on palju raskem.

## Soovitused

### Vaikimisi võtke modulaarne monoliit; jagage tõendi põhjal

Alustage enamikku süsteeme ühe juurutatava üksusena tugevate sisemiste moodulipiiridega: selged liidesed, teise mooduli andmetesse mitte sirutumine ja jõustatud sõltuvusreeglid. Saate lihtsad tehingud, kerge refaktoreerimise ja ühe asja juurutada ja jälgida. Eraldage moodul oma teenuseks ainult konkreetsel põhjusel: osa, mis peab skaleeruma omaette, meeskond, kes peab juurutama oma rütmis, rikkedomeen, mille peate isoleerima, või tehnoloogianõue, mis erineb ülejäänust. Jagades jagage piiritletud kontekstide joonte järgi, et iga teenus omaks oma andmeid ja avaks stabiilse lepingu.

### Teadke, millal mikroteenused oma koha välja teenivad

Mikroteenused annavad sõltumatu juurutatavuse, sõltumatu skaleerimise, rikete isoleerimise ja vabaduse tehnoloogiaid segada. Vastu nõuavad need küpset CI/CD-d (pidev lõimimine ja pidev tarne), automatiseeritud taristut, hajutatud jälitamist, teenuseotsingut ja valvekultuuri. Küsige endalt ausalt: kas teie organisatsioon suudab tootmises usaldusväärselt käitada kümneid sõltumatult juurutatud teenuseid? Kui platvormi ja käitamise küpsust pole, korrutavad mikroteenused lihtsalt rikkerežiime kasu andmata. Paljud organisatsioonid toimivad parimini käputäie jämedateraliste peavaldkondadega joondatud teenustega, mitte tillukeste parvega.

### Kasutage sündmuspõhist arhitektuuri seal, kus lahtisidumine ja asünkroonsus end ära tasuvad

Sündmuspõhine arhitektuur laseb tootjatel väljastada fakte, teadmata, kes neid tarbib. See ostab lahtise sidumise, puhvri koormuspiikidele ja kerge viisi uusi tarbijaid lisada. Kasutage seda seal, kus töövood on loomulikult asünkroonsed ja reaktiivsed. **CQRS** (käskude ja päringute vastutuse lahutamine) eraldab kirjutamismudeli ühest või mitmest lugemismudelist, mis aitab, kui lugemise ja kirjutamise koormused või kujud erinevad järsult. **Sündmuste salvestamine** (event sourcing) hoiab olekut ainult lisatava sündmuste logina, mitte praeguse olekuna, andes täiusliku auditiraja ja ajas rändamise. See on võimas rahanduses ja riigiasutustes, kus „kuidas me selle väärtuseni jõudsime?“ on õiguslik küsimus, kuid lisab päris keerukust sündmuste versioonimisel, projektsioonide ümberehitamisel ja lõpliku järjepidevuse üle arutlemisel. Haarake nende järele teadlikult, mitte vaikimisi.

### Rakendage paljude teenuste haldamiseks lüüsi, BFF ja võrgu mustreid

**API lüüs** annab välisklientidele ühe sisenemispunkti, käsitledes autentimist, päringute piiramist, marsruutimist ja [TLS-i](https://en.wikipedia.org/wiki/Transport_Layer_Security) lõpetamist. **Tagarakendus esirakendusele (BFF)** annab igale kliendiliigile (veeb, mobiil, partneri API) oma kohandatud koondamiskihi, nii et väldite paisunud kõigile-sobivat API-d. **Teenusevõrk** viib läbivad mured (vastastikune TLS, korduskatsed, ajalõpud, liikluse nihutamine ja telemeetria) külgkorvi taristukihti, nii et rakenduste meeskonnad ei pea neid uuesti teostama. Lisage võrk alles siis, kui teenuste arv teeb nende murede teenusekaupa käsitlemise haldamatuks. Paari teenuse puhul on võrk rohkem käitamiskaalu, kui see väärt on.

### Kaaluge serverivaba lähenemist ausalt

Funktsioon teenusena ja hallatud serverivabad platvormid võtavad serverihalduse teie õlult, skaleeruvad nullini ja arveldavad kasutuse järgi, mis sobib piigilistele, sündmuspõhistele või väikese baaskoormusega koormustele ja väikestele meeskondadele. Kompromissid on päris: külmkäivituse latentsus, täitmisaja ja ressursside piirangud, raskem kohalik testimine, võimalik tarnija lukustus ja kulu, mis võib püsival suurel mahul ületada varustatud taristu. Kasutage serverivaba seal, kus selle majandus ja käitamislihtsus selgelt võidavad. Ärge suruge püsivaid suure läbilaskevõimega tuumsüsteeme entusiasmist sellesse.

### Hoidke äriloogika igas teenuses puhas

Ükskõik milline on välisstiil, hoidke sisemus puhtana **kuusnurkse (pordid ja adapterid)** või **puhta arhitektuuriga**: ärireeglid keskmes, sõltudes ainult abstraktsioonidest; raamistikud, andmebaasid ja sõnumivahetus servades asendatavate adapteritena. See hoiab väärtusliku valdkonnaloogika taristuta testitavana ja tehnoloogiamuutuste üle porditavana: otsustav eelis pikaealistele riiklikele ja ettevõtte süsteemidele, mis elavad üle mitu raamistike põlvkonda.

## Kompromissid: plussid ja miinused

| Stiil | Parim, kui | Plussid | Miinused |
|---|---|---|---|
| Modulaarne monoliit | Enamik süsteeme, eriti alguses | Lihtne käitamine, kerged tehingud ja refaktoreerimine | Üks juurutusüksus; skaleerub tervikuna; erosiooni risk |
| Mikroteenused | Palju meeskondi, suur maht, küps platvorm | Sõltumatu juurutamine/skaleerimine, rikete isoleerimine | Hajutuse keerukus, andmete järjepidevus, suur käitamiskulu |
| Sündmuspõhine / CQRS / sündmuste salvestamine | Asünkroonsed töövood, auditivajadus, lahknev lugemine/kirjutamine | Lahtine sidumine, auditeeritavus, skaleeritavad lugemised | Lõplik järjepidevus, sündmuste versioonimine, raskem silumine |
| Serverivaba | Piigiline või väikese baasiga sündmuspõhine töö | Serverihaldust pole, skaleerub nullini, maksate kasutuse eest | Külmkäivitused, piirangud, lukustus, kulu suurel püsival koormusel |

Korduv teema: ostate paindlikkuse ja sõltumatuse käitamis- ja kognitiivse keerukusega. Hajutatud ja sündmuspõhised stiilid loobuvad ühe kutsevirna ja ühe tehingu lihtsusest võimaluse vastu iseseisvalt skaleeruda, juurutada ja ebaõnnestuda. See vahetus tasub mahus ja küpse platvormiga. Ilma selleta on see laastav. Sisemised distsipliinid (kuusnurkne/puhas) on peaaegu alati väärt, sest maksavad vähe ja hoiavad valikud stiili hilisemaks muutmiseks avatud.

## Küsimused meeskonnaga arutamiseks

1. **Enne järgmise teenuse eraldamist: kas jagate meeskonna, kes seda omab, ja kellel on volitus seda teha?** Conway seadus tähendab, et teenusepiir on tegelikult meeskonnapiir, nii et organisatsiooniskeemiga toetamata jagamine tekitab hajutatud monoliidi: kaks juurutatavat, üks väljalaske rong, ühine valve. Suurettevõttes asub meeskondade ümberkujundamise volitus tavaliselt inseneeriast kõrgemal, alluvusliinide, finantsi ja personaliga, mistõttu tuleb arhitektuur ja organisatsiooni kavandamine otsustada koos. Tooge arutelule tõendid: kas pakutud teenusel on meeskond, kes saab seda otsast lõpuni omada, oma valvet mehitada ja oma rütmis juurutada? Kui vastus on ei, rahastage meeskond või hoidke võimekus monoliidi moodulina. Koodi jagamine omandit jagamata ostab kogu hajutuse kulu ilma sõltumatuseta.

2. **Kas saate täna iga teenust sõltumatult juurutada või tarnivad need salaja sammus?** Hajutatud monoliit on selle peatüki halvim tulemus: maksate võrgukutsete, osalise tõrke ja teenustevahelise andmete järjepidevuse eest, kuid ei saa ikka ühtki ilma teisteta välja lasta. Reetlikud märgid on ühine andmebaas, koordineeritud uuendusi sundiv ühine teek ja lõimimistestid, mis peavad kogu omandi koos käitama. Suures meeskonnas piirab see vaikselt läbilaskevõimet, sest iga meeskond järjekorrastub ühe väljalaske taha, kuigi diagramm näitab sõltumatust. Võtke üks hiljutine muudatus ja loendage, mitu teenust pidi koos juurutuma, et see oleks turvaline; kui see arv on ühte võimekust puudutanud muudatuse puhul suurem kui üks, on piirid valed. Lahendus on tavaliselt anda igale teenusele oma andmed ja stabiilne versioonitud leping, mitte lisada teenuseid.

3. **Millised olemasolevad teenuste jagamised on lakanud end ära tasumast ja kas liidaksite need tagasi?** Peatüki kõige edasijõudnum harjumus on käsitleda stiiliotsuseid pööratavatena: eralda, kui ilmub tõukaja, ja ühenda uuesti, kui tõukaja kaob. Enamik organisatsioone ainult jagab, nii et nanoteenused ja lobisevad olemiteenused kuhjuvad, kuni orkestreerimise ja võrgu üldkulu varjutab iga teenuse töö. Otsige teenuseid, mis alati koos juurutuvad, mis on olemas andmebaasitabeli, mitte ärivõimekuse tõttu või mille võrguhüpped domineerivad nüüd päringu latentsuses. Suurettevõtte ja riigiasutuse keskkondades, kus koosseisu ja eelarveid kontrollitakse, on kahe õhukese teenuse tagasi liitmine üheks jämedateraliseks õigustatud kulusäästlik käik, mitte läbikukkumise tunnistamine. Pange taasliitmine lauale sama avatult kui eraldamine ja otsustage mõlemad sama tõendi põhjal.

4. **Kas platvormi ja valve küpsus tegelikult toetab pakutavat stiili ja kas suudate enne pühendumist nimetada konkreetsed lüngad?** Mikroteenused, võrgud ja sündmuspõhised selgroog annavad kasu ainult küpse CI/CD, hajutatud jälitamise, teenuseotsingu ja osalise tõrke üle arutleda oskava valvekultuuri peal. Suur organisatsioon kipub sihtstiili otsustama arhitektuurifoorumis ja avastama puuduva platvormi hiljem, kui kümned teenused on juba tootmises ja iga intsidendi diagnoos võtab tunde. Kaaluge sõltumatu juurutamise ja skaleerimise veetlust kaine küsimuse vastu, kes seda kell 3 öösel käitab: sama jagamine, mis vabastab meeskonnad paralleelselt tarnima, korrutab ka rikkerežiimid, mida iga meeskond peab mõistma. Tooge arutelule aus inventuur: praegune juurutamissagedus, keskmine taastumisaeg, kas teil on jälitamine üle teenusepiiride ja mitu teenust suudab üks meeskond tegelikult käitada. Suurettevõtte ja riigiasutuse puhul lisage puuduvate platvormivõimekuste hanke- ja palkamisajad, sest stiil, mis eeldab võrku ja platvormimeeskonda, mida te pole rahastanud, on plaan käitada toetamatut omandit.

5. **Millistes valdkonna osades on täielik sündmuste salvestamise auditirada õiguslik vajadus, mitte mugavus, ja kellel on volitus otsustada?** Sündmuste salvestamine ja CQRS ostavad täiusliku rekonstrueeritava ajaloo ja iseseisvalt skaleeruvad lugemismudelid, kuid maksavad süsteemi eluea jooksul sündmuste versioonimise, projektsioonide ümberehitamise ja lõpliku järjepidevuse üle arutlemise. Auditirada kunagi mitte vajanud valdkonnale rakendatuna on see keerukus puhas maks; valdkonnale, kus „kuidas me selle väärtuseni jõudsime?“ on õiguslik küsimus, keelatuna on selle puudumine vastavusrike. Vastukaalud on auditeeritavus ja päringute skaleeritavus ühel pool ning silumise raskus ja arendaja kognitiivne koormus teisel, seega kuulub otsus inimestele, kes mõistavad nii regulatiivset kohustust kui ka käitamiskoormust, mitte sellele, kes on mustrist kõige vaimustunum. Tooge konkreetsed õiguslikud või lepingulised säilitamis- ja rekonstrueerimisnõuded, oodatav sündmuste maht ning aus hinnang versioonimise ja projektsioonitöö kohta. Rahanduses, maksunduses ja riigiasutustes, kus aastaid hiljem otsuse rekonstrueerimine võib olla seaduslik kohustus, nimetage vastutav omanik, kes kinnitab, et antud piiritletud kontekst vajab või ei vaja muutumatut sündmuste logi.

6. **Kuidas peatate modulaarse monoliidi erosiooni, et hilisem eraldamine püsiks odav, ja mis jõustab piire?** Kogu modulaarse monoliidiga alustamise argument toetub lubadusele, et puhtad sisemised piirid teevad hilisema teenuste eraldamise taskukohaseks, ometi lagunevad need piirid vaikselt hetkel, mil tähtaeg ahvatleb üht moodulit teise andmetesse sirutuma. Suures meeskonnas paljude panustajatega ei pea ainult head kavatsused ja koodiülevaatus joont; ilma jõustava mehhanismita muutub monoliit vaikselt suureks mudapalliks, mida stiil pidi vältima. Kaaluge jõustatud sõltuvusreeglite ja mooduliliideste hõõrdumist selle kulu vastu, kui aastaid hiljem avastate, et ükski piir pole päris ja iga eraldamine tähendab ühise oleku lahti harutamist. Tooge tõendid: kas moodulipiire jõustavad ehitustööriistad, staatiline analüüs või paketistruktuur või on need ainult dokumenteeritud kokkulepped, mida viimased kuus ühendamist eirasid? Pikaealistes ettevõtte ja riiklikes süsteemides, mis peavad üle elama range muudatuste ohjamise ja mitu raamistike põlvkonda, käsitlege piiride jõustamist auditeeritava kontrollina, et hilisema hajutamise võimalus oleks tegelikult säilinud, mitte eeldatav.

## Sektori vaade

**Idufirma.** Võtke vaikimisi üks modulaarne monoliit ja pange vastu mikroteenuste tõmbele, sest napim ressurss on inseneride tähelepanu ja teenuste parv on käitamismaks, mida te ei saa enne toote ja turu sobivust endale lubada. Hoidke puhtad moodulipiirid, et saaksite hiljem eraldada, ja haarake serverivaba järele seal, kus nullini skaleerimine ja kasutuse eest maksmine sobivad piigilise väikese baasiga koormusega. Eraldage täpselt üks asi ainult siis, kui ilmub konkreetne tõukaja, näiteks puhanguline teadete saatja, ja mitte kunagi varem.

**Väikeettevõte.** Kui pole platvormimeeskonda ja eelarve on kitsas, eelistage hallatud platvormil monoliiti või käputäit jämedaid teenuseid ning ostke majutatud taristu, mitte ärge ehitage ise võrke, jälitamist ja teenuseotsingut. Kaaluge serverivaba ja hallatud andmebaase viisina üldse mitte servereid käitada ning olge ettevaatlik hajutatud kavandiga, mille käitamiskoormust pole kellelgi kanda. Õige arhitektuur on see, mida üks-kaks inimest saavad tegelikult juurutada, jälgida ja taastada.

**Suurettevõte.** Päris probleem on palju meeskondi ja Conway seadus: joondage jämedateralised teenused piiritletud kontekstide ja meeskonna omandiga ning investeerige teadlikult platvormi (CI/CD, jälitamine, võrk ja teenuseotsing), mis teeb hajutamise turvaliseks. Standardige lüüsi, BFF ja sisemise puhta arhitektuuri mustrid, et rühmad lakkaksid neid uuesti leiutamast, ning valitsege eraldamist ja taasliitmist tõenditel põhinevate portfelliotsustena, mitte kohaliku eelistusena. Eelarvestage iga jagamise käitamiskulu selgelt, sest teie mahus on hajutatud monoliidi rike kallis ja aeglane lahti harutada.

**Riigisektor.** Pikad süsteemide eluead, range muudatuste ohjamine, hankimistsüklid ja auditeeritavus kujundavad valikut: eelistage selgete kontrollitavate piiride ja kestvate lepingutega stiile, mis elavad üle tarnijad ja raamistike põlvkonnad. Sündmuste salvestamine teenib oma keerukuse välja seal, kus kodanikule suunatud otsuse rekonstrueerimine on seadusest tulenev kohustus, seega kasutage seda teadlikult tuumsete pearaamatute puhul ning hoidke puhas arhitektuur igas teenuses, et isoleerida iga eelarvega muutuvad reeglid. Käsitlege omandilistest serverivabadest või tarnija platvormidest porditavust ja väljumist hankenõuetena, mitte järelmõtetena.

## Näited

**Idufirma.** Nelja inimesega idufirma, mis ehitab ajakavandamise toodet, tunneb survet alustada mikroteenustega, sest konkurent blogis neist, kuid hoidub. Tarnitakse üks modulaarne monoliit selgete sisemiste piiridega (ajakavandamine, arveldus, teated) eraldi moodulitena ühes juurutatavas, nii et üks insener saab kogu asja kohapeal käitada ja väljalase on üks tõuge. Kui toode leiab veojõudu, tõmmatakse oma teenuseks ainult teadete saatja, mis hargneb puhangulisel koormusel e-kirja ja SMS-i. Kümne teenuse käitamismaksu ei päri ükski neist, kui veel jahitakse toote ja turu sobivust.

**Suurettevõte.** Suur e-kaubanduse ettevõte alustab modulaarse monoliidina. Kui liiklus kasvab ja meeskonnad paljunevad, tõmmatakse välja suurima koormusega, kõige sõltumatumalt arenevad domeenid (kataloog, ostukorv, kassa ja otsing) eraldi teenusteks, igaüks oma andmetega. Kassa väljastab sündmusi, mida tarbivad sündmuste selgroo kaudu laoseis, täitmine ja analüütika, nii et uued tarbijad (pettuste tuvastus, lojaalsus) saavad liituda kassat puutumata. API lüüs käsitleb autentimist ja päringute piiramist ning BFF kohandab sisu mobiilile. Ülejäänud väiksema liiklusega domeenid jäävad monoliiti, mis väldib tarbetut killustamist.

**Riigisektor.** Maksuamet ehitab hindamisplatvormi sündmuste salvestamisele tuumpearaamatu jaoks, sest iga maksumaksja kohustuse muutus peab olema aastaid rekonstrueeritav ja õiguslikult auditeeritav. Käsud (deklaratsiooni esitamine, makse rakendamine, korrektsiooni väljastamine) toodavad muutumatuid sündmusi ning lugemismudelid projekteerivad praegused saldod ametnikele ja kodanikele. CQRS laseb avalikkusele suunatud päringupoolel tipphooajaks iseseisvalt skaleeruda, ohustamata kirjutamispoolt. Sisemuses järgib iga teenus puhast arhitektuuri, nii et hindamisreeglid, mis muutuvad iga eelarvega, jäävad püsivuse ja sõnumivahetuse tehnoloogiast isoleerituks.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Stiilivalikus on kaalul tohutu raha, sest otsust on kallis tagasi pöörata. Võtke mikroteenused kasutusele liiga vara ja paisutate omamise kogukulu platvormi ehitamise, dubleeritud taristu, hajutatud silumise ja raskema käitamiskoormuse kaudu: kulud, mis jäävad süsteemi eluks. Keelduge tõeliselt ülekoormatud monoliiti jagamast ja piirate tarne läbilaskevõimet: meeskonnad järjekorrastuvad ühise väljalaske taha ja iga muudatus seab ohtu kogu süsteemi. ROI vestlus käib tegelikult käitamiskulu sobitamisest organisatsiooni vajadusega.

Esitage juhtkonnale argument läbilaskevõime ja riski, mitte tehnoloogia keeles. Sõltumatu juurutatavus tähendab rohkem paralleelselt tarnivaid meeskondi ja lühemaid läbimisaegu: mõõdetav ärikiirus. Rikete isoleerimine tähendab vähem täielikke katkestusi ja väiksemat kahjustusulatust: mõõdetav kättesaadavus ja maine kaitse. Kuid olge sama aus iga stiili nõutava platvormiinvesteeringu osas: võrk, jälitamine ja CI/CD küpsus on eeltingimused, mitte valikulised lisad, ja nende kulu kuulub TCO-sse. Paljude organisatsioonide jaoks on odavaim tee praegu hästi moodulitatud monoliit puhaste sisemiste piiridega, mis teevad hilisema eraldamise odavaks. See ostab hajutamise võimaluse ilma selle eest enne vajadust maksmata.

## Antimustrid ja lõksud

- **Hajutatud monoliit.** Teenused, mida tuleb koos juurutada ja mis jagavad andmebaasi: kogu hajutuse kulu, mitte ühtki sõltumatust.
- **Nanoteenused.** Nii peeneteralised teenused, et orkestreerimise ja võrgu üldkulu varjutab nende tehtavat tööd.
- **Mikroteenused ilma platvormita.** Jagamine enne CI/CD, jälitamise ja valve küpsust; rikkerežiimid paljunevad.
- **Olemiteenused.** Jagamine andmebaasitabeli („kasutajateenus“, „tellimusteenus“), mitte ärivõimekuse järgi, mis sunnib iga operatsiooni jaoks lobisevaid teenustevahelisi kutseid.
- **Sündmuste salvestamine kõikjal.** Selle rakendamine domeenidele, mis auditirada ei vaja, makstes keerukuse maksu ilma kasuta.
- **Lüüs monoliidina.** Äriloogika panemine API lüüsi, taasluues keskse pudelikaela.
- **Raamistikuga seotud tuum.** Veebi- või ORM-raamistikuga (objektrelatsiooniline vastendus) sassis äriloogika, mis teeb nii testimise kui ka tehnoloogiamuutuse valusaks.

## Küpsusmudel

- **Tase 1: algatamine.** Stiil valitakse moe või juhuse järgi. On üks sassis monoliit või juhuslik hajutatud segadus, piirid järgivad tehnilisi kihte või ajalugu, mitte valdkonda, ja jagamine toimub reaktiivselt, kui midagi katki läheb.
- **Tase 2: arendamine.** Mõned meeskonnad tõmbavad monoliidi sees teadlikke moodulipiire või püstitavad paar jämedat teenust ning mõned läbivad mured käsitletakse järjepidevalt. Praktika on ebaühtlane: üks rühm joondab teenused piiritletud kontekstidega, teine jagab ikka andmebaasitabeli järgi ja eraldamine jääb juhuslikuks.
- **Tase 3: standardimine.** Dokumenteeritud lähenemine on jõustatud kogu organisatsioonis: teenused joonduvad piiritletud kontekstidega ja omavad oma andmeid, lüüsi ja BFF mustreid kasutatakse seal, kus kohane, sisemine puhas või kuusnurkne kihistus on standard ning iga jagamine nõuab sõnastatud tõukajat. Moodulipiire jõustavad tööriistad, mitte ainult kokkulepe.
- **Tase 4: juhtimine.** Stiiliotsuseid mõõdetakse ja juhitakse lähtetasemete suhtes. Jälgitakse juurutamissagedust ja läbimisaega teenusekaupa, keskmist taastumisaega, mitu teenust peab tüüpilise muudatuse jaoks koos juurutuma ja võrguhüpete latentsust ning võrreldakse iga jagamise kulu sõltumatusega, mida see pidi ostma. Tõendid, mitte eelistus, otsustavad, kas piir püsib, ja triiv hajutatud monoliidi poole tabatakse mõõdikutega, mitte katkestusega.
- **Tase 5: orkestreerimine.** Arhitektuur on lõimitud organisatsiooni kavandamisega ja pidevalt kohandatud. Küps platvorm (CI/CD, jälitamine ja vajadusel võrk) teeb nii hajutamise kui ka taasliitmise odavaks, meeskonnad eraldavad rutiinselt, kui ilmub tõukaja, ja liidavad teenused tagasi, kui see kaob, ning stiilivalikud tasakaalustatakse ümber meeskonnatopoloogia, koormuse ja riskipildi nihkudes kogu omandis.

## Arutelumõtted

1. Kus on monoliit teie süsteemis tegelikult tugevus ja kus tõeline pudelikael?
2. Milline konkreetne tõukaja õigustaks järgmise teenuse eraldamist ja kas suudate selle enne ehitamist nimetada?
3. Kas organisatsioonil on mikroteenuste nõutav käitamisküpsus? Mis puudub?
4. Millistes valdkonna osades on täielik sündmuste salvestamise auditirada õiguslik või ärivajadus versus meeldiv lisa?
5. Kui hästi peegeldavad praegused teenusepiirid meeskonnapiire ja kas see joondumine aitab või kahjustab?
6. Kui peaksite järgmisel aastal veebiraamistikku või andmebaasi vahetama, kui suure osa äriloogikast peaksite ümber kirjutama?

## Põhijäreldused

- Valige arhitektuuristiil päris jõudude (meeskonna suurus, valdkond, koormus, käitamisküpsus), mitte moe järgi.
- Modulaarne monoliit on enamiku süsteemide õige vaikeväärtus; eraldage teenuseid ainult konkreetse tõukajaga ja piiritletud kontekstide joonte järgi.
- Mikroteenused vahetavad käitamis- ja kognitiivse keerukuse sõltumatu juurutamise, skaleerimise ja rikete isoleerimise vastu; nad nõuavad küpset platvormi.
- Sündmuspõhisus, CQRS ja sündmuste salvestamine pakuvad lahtisidumist ja auditeeritavust lõpliku järjepidevuse ja versioonimise keerukuse hinnaga; võtke kasutusele teadlikult.
- Lüüsid, BFF-id ja võrgud taltsutavad paljude teenustega omandeid, kuid lisavad kaalu; tooge need sisse, kui maht nõuab, mitte varem.
- Rakendage igas teenuses kuusnurkset või puhast arhitektuuri, et väärtuslik äriloogika püsiks testitav ja tehnoloogiamuutuste üle kestev.

## Viited ja lisalugemine

- Sam Newman, *Building Microservices* ja *Monolith to Microservices*
- Chris Richardson, *Microservices Patterns*
- Eric Evans, *Domain-Driven Design*
- Vaughn Vernon, *Implementing Domain-Driven Design*
- Robert C. Martin, *Clean Architecture*
- Alistair Cockburn, „Hexagonal Architecture (Ports and Adapters)“
- Gregor Hohpe ja Bobby Woolf, *Enterprise Integration Patterns*
- Martin Fowler, *Patterns of Enterprise Application Architecture* (ja artiklid CQRS-i ning sündmuste salvestamise kohta)
- Matthew Skelton ja Manuel Pais, *Team Topologies*
