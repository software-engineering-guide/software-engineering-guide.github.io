# 7.6 Reaalajas ja voogedastatavad andmed

## Ülevaade ja motivatsioon

Enamik sellest, mida andmetorustike kohta teate, eeldab, et andmed püsivad paigal. Te kogute päeva kirjeid, käitate öösel töö ja loete tulemusi hommikul. Reaalajas ja voogedastatavad andmed pööravad selle eelduse ümber. Selle asemel et töödelda valmis andmehunnikut, töötlete lõputut sündmuste voogu nende saabumisel ja toodate vastuseid pidevalt. See on vahe [partiitöötluse](https://en.wikipedia.org/wiki/Batch_processing), mis opereerib piiritletud täieliku andmekogumi peal, ja [vootöötluse](https://en.wikipedia.org/wiki/Stream_processing), mis opereerib piiramatu, mitte kunagi lõppeva voo peal, vahel.

Suurte meeskondade jaoks ilmub voogedastus välja hetkel, kui viivitus hakkab ärile korda minema. Tunni võrra hiline pettuseotsus on väärtusetu. Personaliseerimissignaal, mis maandub homme, ei personaliseeri midagi. Operatiivne armatuurlaud, mis jääb tegelikkusest vahetuse võrra maha, eksitab neid, kes seda vaatavad. Peatükk 7.2 (andmeinseneeria) väidab, et peaksite vaikimisi valima partii ja haarama voogedastuse järele ainult seal, kus viivitus tõesti tasub, ning see peatükk viib teid ülejäänud tee: millal reaalaeg oma kulu teenib ja kuidas seda ehitada, süütamata oma operatsioonide eelarvet. Voogedastus asub lähedal sündmusjuhitud sõnumside mustritele peatükis 3.12 (sündmusjuhitud arhitektuur ja sõnumside), salvestusvalikutele peatükis 3.4 (andmearhitektuur ja salvestus) ja telemeetriapraktikatele peatükis 9.2 (jälgitavus ja telemeetria).

Ettevõtte ja valitsuse keskkonnad tõstavad panuseid. Pank skoorib tehinguid pettuse suhtes ajaga, mis kulub kaardilugejal silmapilgutamiseks. Transpordiamet jälgib sõidukeid ja prognoosib saabumisi miljonitele reisijatele. Toetuste amet jälgib taotluste anomaaliaid, hoides samal ajal auditeeritavat kirjet iga otsuse kohta. Kõigis neis tuleb väärtus andmetel tegutsemisest, kui need on veel värsked, ja risk andmetel tegutsemisest, mis on valed, mittetäielikud või hiljem rekonstrueerimatud. See peatükk on mõlema suhtes arvamusega.

## Põhiprintsiibid

- Haarake voogedastuse järele ainult siis, kui viivitusel on selge ärivääärtus; partii on odavam ja lihtsam.
- Eristage piiritletud (lõplikke) andmeid piiramatutest (lõpututest) andmetest ja kavandage vastavalt.
- Käsitlege sündmuse aega, mitte saabumisaega, tõeallikana ning planeerige hilja ja järjekorrast väljas saabuvate andmete jaoks.
- Aknad ja veemärgid on viis, kuidas saada lõplikke vastuseid lõpmatutest voogudest.
- Eelistage tõhusalt-ühe-korra tulemusi idempotentsete neelajate kaudu habraste täpselt-ühe-korra lubaduste asemel.
- Olekuga töötlus vajab kontrollpunkte, et see saaks taastuda ilma kaotamata või topeltlugemata.
- Kavandage vastusurve ja ümbertöötlus esimesest päevast, mitte järelmõttena.
- Hoidke voogedastusloogika jälgitav ja auditeeritav; vaikiv voog on hullem kui ebaõnnestunud partii.

## Soovitused

### Põhjendage reaalaega enne selle ehitamist

Kõige olulisem voogedastusotsus on, kas üldse voogedastada. Reaalaeg ligikaudu kahekordistab teie operatiivse keerukuse ja kulu, sest vahetate töö, mis jookseb ja peatub, süsteemi vastu, mis peab olema terve iga sekund. Enne kohustumist nimetage otsus, mille värsked andmed võimaldavad, ja selle otsuse hilinemise kulu. Pettuse skoorimine, operatiivne häire ja elav personaliseerimine ületavad tavaliselt lati. Armatuurlaud, mida inimene vaatab kaks korda päevas, peaaegu iial, ükskõik kui rahuldustpakkuvalt „reaalaeg“ planeerimiskoosolekul kõlab. Kirjutage viivitusnõue üles numbrina, sekundites või minutites, ja kontrollige seda tegelikkuse vastu. Suur osa sellest, mida inimesed reaalajaks nimetavad, saab hästi hakkama mikropartiidega, mis jooksevad iga mõne minuti järel murdosa kuluga.

### Kavandage sündmuse aja, mitte töötlusaja ümber

Voogedastuse kõige raskem idee on see, et sündmused toimuvad ühel hetkel ja saavad töödeldud teisel. Sündmuse aeg on see, millal asi tegelikult toimus, näiteks kui reisija kaardi puudutas. Töötlusaeg on see, millal teie süsteem selle käsitlemiseni jõudis. Need triivivad pidevalt lahku: telefon kaotab tunnelis signaali ja laadib kolm minutit puudutusi korraga üles, võrgu luksatus muudab sõnumite järjekorda, partitsioon jääb maha. Kui arvutate töötlusaja põhjal, kõigub teie numbrite väärtus teie taristuga, mitte ei peegelda maailma. See hilja ja järjekorrast väljas probleem on distsipliini süda ning see ühendub otse sündmuste modelleerimisega [sündmusjuhitud arhitektuuris](https://en.wikipedia.org/wiki/Event-driven_architecture). Märkige igale sündmusele allikas selle sündmuse aeg, kandke see ajatempel läbi kogu torustiku ja arvutage oma tulemused selle vastu.

### Kasutage aknaid ja veemärke lõplike vastuste saamiseks

Piiramatu voog ei lõpe iial, nii et „loe sündmused“ ei oma vastust enne, kui selle piiritlete. Aknad teevad selle piiritlemise. Veerevad aknad tükeldavad aja fikseeritud mittekattuvateks ämbriteks, näiteks iga minut. Libisevad aknad kattuvad, nii et viieminutiline aken, mis edeneb iga minut, annab teile sileda liikuva arvu. Seansiaknad rühmitavad tegevuspursked, mida lahutavad tegevusetuse vahed, mis sobib kasutajaseanssidele hästi. Kui aknad on olemas, peate otsustama, millal aken on valmis, sest hilised andmed võivad ikka saabuda. Veemärk on süsteemi hinnang, et see on tõenäoliselt näinud kõiki sündmusi antud sündmuse ajani. Kui veemärk ületab akna lõpu, väljastate tulemuse. Häälestage, kui kaua ootate: hoidke aknaid kauem avatuna ja taluge rohkem hilinemist viivituse ja mälu hinnaga, sulgege need kiiremini ja riskite järeleaejate mahajätmisega. Otsustage selgesõnaliselt, mis juhtub andmetega, mis saabuvad pärast akna sulgumist, kas jätate need maha, logite või väljastate parandusi.

### Tehke neelajad idempotentseks ja eelistage tõhusalt-ühe-korra

Kohaletoimetamise garantiid kõlavad lihtsalt ja ei ole seda. Vähemalt-ühe-korra kohaletoimetamine tähendab, et iga sündmus töödeldakse, kuid mõnda võidakse korduskatse järel töödelda rohkem kui üks kord, nii et arvud võivad paisuda. Täpselt-ühe-korra kõlab ideaalselt, kuid on kallis ja sõna-sõnalt võetuna üle suvaliste välissüsteemide sageli võimatu. Praktiline siht on tõhusalt-ühe-korra: jälgitav tulemus on nagu iga sündmus oleks töödeldud üks kord, isegi kui masinavärk altpoolt uuesti proovis. Sinna jõuate, tehes oma [idempotentsed](https://en.wikipedia.org/wiki/Idempotence) neelajad korduvaks kirjutamiseks ohutuks, kasutades deterministlikke võtmeid ja upserte, nii et taasesitatud sündmus kirjutab üle, mitte ei dubleeri. Kombineerige vähemalt-ühe-korra kohaletoimetamine idempotentsete kirjutustega ja saate õiged tulemused ilma kõikjal raske tehingulise koordineerimise eest maksmata. Reserveerige tõeline täpselt-ühe-korra masinavärk kitsastele kohtadele, mis seda tõesti vajavad.

### Looge olekuga töötlusele kontrollpunktid, et see saaks taastuda

Paljud kasulikud voogedastusarvutused on olekuga: jooksvad arvud, liitmised voogude üle, dubleerimise eemaldamine, pettusemudelid, mis mäletavad hiljutist käitumist. See olek elab mälus ja kaoks protsessi taaskäivitamisel. Kontrollpunktimine teeb perioodiliselt hetktõmmise olekust ja voo positsioonist koos, nii et pärast kokkujooksmist jätkab süsteem järjepidevast punktist, mitte ei esita kõike uuesti ega kaota oma mälu. Mõõtke oma olekut tahtlikult, sest piiramatu olek on tavaline viis voogedastustöö tootmises mälust ilma jätta. Kasutage aegumist ja elueaga olekul, mida te enam ei vaja, ning jälgige oleku suurust esmajärgu mõõdikuna. Taastumisaeg pärast rikkeid on päris teenusetaseme mure, seega testige seda enne, kui teie kasutajad seda teevad.

### Voogedastage operatiivandmebaasidest muudatuste andmete hõivega

Sageli tahate reageerida muudatustele andmebaasis, mida ei kavandatud sündmusi väljastama. [Muudatuste andmete hõive](https://en.wikipedia.org/wiki/Change_data_capture) (CDC) lahendab selle, lugedes andmebaasi tehingulogi ja muutes iga lisamise, uuenduse ja kustutuse muudatussündmuste vooks. See on palju parem kui tabeli küsitlemine taimeriga, mis on aeglane, jätab vahepealsed olekud vahele ja pommitab allikat. CDC laseb teil hoida otsinguindeksit, vahemälu, analüütikahoidlat või allavoolu teenust pidevalt sünkroonis kirjesüsteemiga ning teeb seda ilma rakenduses pealetükkivate muudatusteta. Käsitlege muudatuste voogu esmajärgu andmetootena: versioonige selle skeemi, dokumenteerige selle tähendust ja jälgige selle viivitust, sest kõik allavoolu pärib selle viivituse.

### Eelistage voogedastus-ees arhitektuuri kahe koodibaasi hooldamisele

Klassikaline [Lambda arhitektuur](https://en.wikipedia.org/wiki/Lambda_architecture) käitab partiikihti täpse täieliku ajaloo jaoks koos kiirkihiga värskete ligikaudsete tulemuste jaoks ja liidab need seejärel. See töötab, kuid paneb teid kirjutama ja hooldama sama ärilogikat kaks korda, kahes süsteemis, ning ühitama erinevusi igavesti. Kappa arhitektuur ahendab selle: hoidke vastupidavat taasesitatavat sündmuste logi ja käitage kogu töötlus vootöötlusena, töödeldes ajalugu uuesti logi taasesitamisega, kui loogika muutub. Tööstus on triivinud selle voogedastus-ees kuju poole, sest üks koodibaas on dramaatiliselt odavam hooldada ja selle üle arutleda. Kui saate oma partiivajadused väljendada taasesitustena säilitatud sündmuste logi üle, väldite kahe koodibaasi maksu täielikult. Kasutage logipõhiseid vahendajaid, mis säilitavad ajalugu, et ümbertöötlus oleks tagasikerimise, mitte uuesti ehitamise küsimus.

### Avaldage vood SQL-i, materialiseeritud vaadete ja reaalajas OLAP-ina

Mitte igaüks, kes voogedastust vajab, ei peaks kirjutama madala taseme vootöötluskoodi. Voogedastus-SQL laseb analüütikutel ja inseneridel väljendada aknaid, liitmisi ja koondeid keeles, mida nad juba tunnevad, ning hoiab tulemused pidevalt ajakohasena materialiseeritud vaadetena. Madala viivitusega analüütiliste päringute jaoks värskete andmete üle võtab reaalajas [veebipõhise analüütilise töötluse](https://en.wikipedia.org/wiki/Online_analytical_processing) (OLAP) hoidla voo vastu ja vastab viilutamis- ja kuubistamispäringutele millisekundites, mis annab jõudu tõeliselt elavale operatiivarmatuurlauale. Siduge need peatüki 7.4 (tooteanalüütika ja eksperimenteerimine) tooteanalüütika praktikatega, kui eesmärk on kiire tagasiside funktsioonidele ja eksperimentidele. Valige need kõrgema taseme tööriistad seal, kus need sobivad, ja jätke käsitsi kirjutatud vootöötlejad loogikale, mida need väljendada ei suuda.

### Planeerige vastusurvet ja ümbertöötlust algusest peale

Voog võib saabuda kiiremini, kui te seda töödelda jõuate. Vastusurve on mehhanism, mis laseb aeglasel tarbijal anda ülesvoolu märku aeglustada, mitte kokku kukkuda või andmeid vaikselt maha jätta. Veenduge, et iga torustiku etapp seda austab, ja jälgige tarbija viivitust pealkirjamõõdikuna, sest kasvav viivitus on varaseim hoiatus, et kaotate võidujooksu. Ümbertöötlus on teine võime, mille inimesed soovivad, et oleksid sisse ehitanud. Kui leiate vea või muudate reeglit, soovite ajaloo parandatud loogika läbi uuesti esitada. See on võimalik ainult siis, kui teie sündmuste logi säilitab piisavalt ajalugu ja teie neelajad on piisavalt idempotentsed taasesituse neelamiseks. Kavandage mõlemad esimesest päevast; nende tagantjärele paigaldamine intsidendi surve all on viletsus.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused | Parim sobivus |
| --- | --- | --- | --- |
| Partii | Lihtne, odav, lihtne testida ja tagantjärele täita | Kõrge viivitus, aegunud jooksude vahel | Aruandlus, enamik analüütikat |
| Mikropartii (minutid) | Peaaegu reaalaeg, palju lihtsam kui voogedastus | Mitte tõeliselt hetkeline | „Reaalaja“ armatuurlauad |
| Tõeline voogedastus (alla sekundi) | Hetkeline reaktsioon, pidevad tulemused | Keeruline, kallis, raske testida | Pettus, häire, elav personaliseerimine |
| Vähemalt-ühe-korra + idempotentne neelaja | Õiged tulemused, taskukohane, vastupidav | Nõuab distsiplineeritud võtmekavandit | Enamik voogedastustorustikke |
| Täpselt-ühe-korra masinavärk | Tugev garantii otsast lõpuni | Kallis, piiratud üle süsteemide | Kitsad suure panusega teed |
| Lambda (partii + kiir) | Täpne ajalugu pluss värske vaade | Kaks koodibaasi hooldada | Pärandmigratsioonid |
| Kappa (voogedastus-ees) | Üks koodibaas, taasesitatav | Vajab säilitatud vastupidavat logi | Uued voogedastusplatvormid |

Keskne pinge on viivitus versus keerukus. Iga samm reaalaja poole maksab teile operatiivkoormuses, testimisraskuses ja rahas ning tulu ei ole lineaarne: päevaselt iga mõne minuti peale minek on odav ja sageli piisav, samal ajal kui minutitest alla sekundi minek on koht, kus kulu kontsentreerub. Lahendage pinge otsuse, mitte tehnoloogia hinnastamisega. Küsige, millist tegevust värskus võimaldab ja mis hilinemine maksab, seejärel ostke viivituse vähendamist ainult nii palju, kui see tegevus õigustab. Kui voogedastust tõesti vajate, toetuge vähemalt-ühe-korra kohaletoimetamisele idempotentsete neelajatega ja voogedastus-ees logile, sest see kombinatsioon annab teile õigsuse ja taasesitatavuse ilma kõige raskemate garantiideta.

## Küsimused meeskonnaga arutamiseks

1. **Millist otsust reaalajas andmed meile tegelikult võimaldavad ja mis see maksab, kui need andmed saabuvad minuti hiljem hetkelise asemel?** See on küsimus, mis peaks värava taha panema iga voogedastusprojekti, sest voogedastus ligikaudu kahekordistab teie operatiivkulu ja keerukuse võrreldes partiiga. Suur meeskond võib põletada kvartaleid reaalajas platvormi ehitamiseks, mis teenindab armatuurlaudu, mida inimene kontrollib kaks korda päevas, mis on raha tulle viskamine. Tooge konkreetne tegevus, mida andmed juhivad, olgu see pettusliku tehingu blokeerimine, operaatori kutsumine või selle muutmine, mida kasutaja näeb, ja pange iga viivituse kulule number. Kui aus vastus on, et viieminutiline mikropartii teeniks vajadust, on see leid, mida väärib tähistada, mitte peita. Vastus peaks otse muutma, kas ehitate tõelise voogedastuse, leppite mikropartiidega või jääte partii juurde.

2. **Kuidas käsitleme hilja ja järjekorrast väljas sündmusi ja mis juhtub andmetega, mis saabuvad pärast akna sulgumist?** Hilised ja järjekorrast väljas andmed on voogedastuse raske osa ning meeskonnad, kes selle küsimuse vahele jätavad, avastavad selle tootmises, kui nende numbrid keelduvad ühtimast. Konkureerivad survet on viivitus ja õigsus: hoidke aknaid kauem avatuna järeleaejate tabamiseks ja viivitate iga tulemust ning tarbite rohkem mälu, sulgege need kiiremini ja jätate vaikselt päris andmeid maha. Tooge tõendeid selle kohta, kui hilja teie andmed tegelikult saabuvad, mõõdetuna sündmuse aja ja töötlusaja vahena üle teie allikate, kuna tunnelites olev mobiiliallikas käitub väga erinevalt serveripoolsest sündmusest. Otsustage selgesõnaliselt, kas hilised andmed jäetakse maha, logitakse või käivitavad parandusi, ja veenduge, et kõik allavoolu teavad, milline. Valitsuse kontekstis, kus arvud peavad olema kaitstavad, võib hiliste sündmuste vaikne mahajätmine olla vastavusprobleem, seega peab poliitika olema tahtlik ja dokumenteeritud.

3. **Kas meie neelajad on piisavalt idempotentsed, et saaksime ajalugu ohutult taasesitada, ja kas meie sündmuste logi säilitab piisavalt, et taasesitamine oleks võimalik?** Ümbertöötlus on võime, mida meeskonnad kõige sagedamini soovivad, et oleksid sisse ehitanud, ja kõige sagedamini ei ole, ning see sõltub kahest koos töötavast asjast: idempotentsed neelajad, mis neelavad taasesitatud sündmused dubleerimata, ja vastupidav logi, mis säilitab piisavalt ajalugu taasesituse jaoks. Ilma mõlemata tähendab loogikavea parandamine, et te ei saa mõjutatud perioodi puhtalt ümber arvutada, ja olete kinni arvude käsitsi paikamisega surve all. Tooge oma praegune säilitusaken ja konkreetne test: valige päris viga viimasest kvartalist ja küsige, kas oleksite saanud parandatud loogika mõjutatud andmete üle taasesitada. Selle vastu tõmbab kulu, sest ajaloo säilitamine ja idempotentsete kirjutuste kavandamine võtab ette salvestust ja distsipliini. Kuid alternatiiv ilmneb halvimal võimalikul hetkel, intsidendi ajal, seega kujundab vastus, kui palju investeerite taasesitatavusse enne, kui seda vajate.

4. **Kui voogedastustöö jookseb kokku, kui kiiresti peab see taastuma, kui palju olekut tohib see hoida ja kas oleme tootmiskoormuse all taastumist tegelikult ajastanud?** Partiitöö, mis sureb, saab homme uuesti käitada, kuid alati töötav voog, mis sureb, on käimasolev katkestus ning olekuga tööd, mis hoiavad jooksvaid arve, liitmisi või pettusemudeleid, võivad kaotada minuteid mälu või võtta pikka aega oleku taaslaadimiseks pärast taaskäivitust. Suure meeskonna jaoks on see koht, kus ebahuvitav detail seab vaikselt teie tegeliku käideldavuse: piiramatu olek kasvab, kuni töö saab mälust otsa, ja aeglane kontrollpunkti taastamine muudab kümnesekundilise luksatuse kümneminutiliseks. Konkureerivad survet on värskus versus ohutus, sest sagedasemad kontrollpunktid lühendavad taastumist, kuid lisavad üldkulu, ning heldekäeline oleku säilitamine parandab täpsust, kuid riskib mälu ammendumisega. Tooge konkreetne taastumisaja eesmärk, praegune oleku suurus ja selle kasvukõver, kontrollpunkti intervall ning päris tõrkesiirde harjutuse tulemused lootusrikka hinnangu asemel. Ettevõtte ja valitsuse keskkondades, kus voog toetab pettuse skoorimist või avaliku ohutuse voogu, on testimata taastumistee operatiivne risk, mille olete mõõtmata omaks võtnud, seega käsitlege harjutust nõudena, mitte meeldiva lisana.

5. **Kas me käitame ühte voogedastus-ees koodibaasi või eraldi partiikihti ja kiirkihti ning mis meil tegelikult maksab nende kahe ühitamine?** Lambda muster, partiikiht täpse ajaloo jaoks pluss kiirkiht värskete tulemuste jaoks, sunnib teid kirjutama sama ärilogikat kaks korda, kahes süsteemis, ja nende vastuseid igavesti ühitama, samal ajal kui voogedastus-ees (Kappa) kuju hoiab vastupidavat taasesitatavat logi ja käitab kogu töötluse vootöötlusena. Suure organisatsiooni jaoks on dubleeritud loogika koht, kus triiv ja vaidlustatud numbrid sigivad, sest reegel muutub ühes kihis ja mitte teises ning insenerid veedavad päris aega selgitades, miks need kaks ei lange kokku. Tõmme mõlema hoidmise poole on inerts ja tõestatud partiikihi mugavus, seega kaaluge seda ausalt hoolduse maksu vastu. Tooge arvutuste loetelu, mida täna mõlemas kohas käitate, intsidendid, mis on põhjustatud kahe kihi lahknemisest, ja hinnang, kas teie sündmuste logi säilitab piisavalt ajalugu, et väljendada partiivajadusi taasesitustena. Valitsuse ja auditeeritud ettevõtte kontekstides on kaks kihti, mis võivad sama perioodi kohta raporteerida erinevaid arve, ise vastavuskohustus, sest peate suutma öelda, milline arv on autoriteetne ja miks.

6. **Kes seda alati töötavat süsteemi käitab, kui see läheb kell kolm öösel katki, ja kas oleme eelarvestanud valvekoormuse ja spetsialistide oskused, mida see nõuab, või eeldame partiikujulist mehitust?** Voogedastus nihutab kulu ehitamiselt käitamisele: süsteem peab olema terve iga sekund, mis tähendab päris valvekatvust, insenere, kes valdavad sündmuse aega, veemärke, olekut ja kohaletoimetamise semantikat, ning testimist, mis on raskem kui tööl, mis jookseb ja peatub. Meeskonnad kinnitavad rutiinselt voogedastusplatvormi selle võimekuse põhjal ja ei rahasta iial inimesi, kes seda elus hoiavad, nii et platvorm laguneb ja usaldus kahaneb. Kompromiss on ulatus versus jätkusuutlikkus: iga lisareaalajatorustik on veel üks asi, mis võib kedagi kutsuda, seega on küsimus, kas viivitus, mida see ostab, õigustab püsivat operatiivset kohustust. Tooge aus inventuur sellest, kes iga voogu tootmises omab, teie praegune valverotatsioon ja selle varu ning kus sündmuse aja ekspertiis tegelikult asub, olgu see palkamine, partner või hallatud teenus. Avaliku sektori asutuse või suure ettevõtte jaoks lisage hanke- ja palkamise ettevalmistusajad ning mis tahes hallatud teenuse valik, sest reaalajas platvorm, mis sõltub napist talendist, mida te ei saa värvata ega hoida, on plaan käitada katkestustele kalduvat süsteemi alamehitatult.

## Sektori vaade

**Idufirma.** Voogedastus on harva teie esimene käik ja raske platvormi püstitamine võib pisikese meeskonna uputada. Valige üks signaal, mis puudutab teie põhiväärtust, pange sündmused ühele säilitatud logipõhisele vahendajale ja käitage kerget töötlejat võtmega idempotentsete neelajatega, nii et vähemalt-ühe-korra korduskatse ei loe kunagi topelt. Hoidke mõne päeva ajalugu, et saaksite parandatud loogika läbi taasesitada, ja eelistage hallatud voogedastusteenust oma klastri käitamisele, sest teie nappim ressurss on inseneeriatähelepanu.

**Väikeettevõte.** Teil tõenäoliselt pole voogedastusspetsialisti ega isu käitada alati töötavat taristut, seega käsitlege reaalaega millegina, mida ostate sisse tööriistadest, mida juba kasutate, mitte süsteemina, mida mehitate. Raamistage vajadus viivitusküsimusena numbriga ja enamikul juhtudel täidab mikropartii, mis värskendub iga mõne minuti järel, selle murdosa kulu ja riskiga. Valige tarnijad, kelle reaalajas funktsioonid on viivituse suhtes läbipaistvad ja kust on lihtne tagasi taanduda, ning reserveerige eritellimusvoogedastus harvadeks juhtudeks, kus värsked andmed juhivad otse tulu või ohutust.

**Suurettevõte.** Probleem on järjepidevus ja kulu üle paljude meeskondade: jagatud logipõhine platvorm, standardne sündmuse aja ja hiliste andmete poliitika ning idempotentsed neelajad, et rühmad lõpetaksid habraste torustike uuesti leiutamise. Eelarvestage alati töötava operatsiooni ja valvekoormus selgesõnaliselt, standardiseerige voogedastus-ees logile, et vältida dubleeritud partiikoodibaasi, ning hallake voogusid valitsetud andmetoodetena omanike, skeemi versioonimise ja jälgitud viivitusega, mitte hajutuse kaupa eritellimustöödest. Jälgige viivitust, taastumisaega ja kulu voo kohta portfellimõõdikutena.

**Riigisektor.** Auditeeritavus ja avalik vastutus kujundavad iga valiku. Säilitage iga töödeldud sündmus vastupidavas logis, nii et järelevalveasutustele raporteeritud arve (reisijate arv, toetuste anomaaliad, pettuseotsused) saaks täpselt rekonstrueerida, ning tehke hiliste andmete poliitika selgesõnaliseks ja dokumenteerituks, mitte jätke sündmusi vaikselt maha. Hange peaks nõudma andmete teisaldatavust ja hallatud teenuse kohaletoimetamise ja säilitamise garantiide avalikustamist ning iga ümberesitamine pärast reeglimuutust peaks olema kaitstav taasesitus parandatud loogika läbi, mitte käsitsi paikamine, mida keegi jälgida ei saa.

## Näited

**Idufirma.** Tarbijarakendus tahab näidata kasutajatele elavat tegevusvoogu ja märkida kahtlasi sisselogimisi nende toimumisel. Meeskond keeldub raske voogedastusplatvormi püstitamisest. Nad panevad sündmused ühele säilitatud logipõhisele vahendajale, käitavad sisselogimisriski loogika jaoks kerget vootöötlejat ja toidavad reaalajas OLAP-hoidlat, mis annab tegevusvoole jõudu. Iga neelaja on võtmega ja idempotentne, nii et vähemalt-ühe-korra korduskatse ei loe kunagi topelt. Kui nad hiljem leiavad riskireeglis vea, esitavad nad logi lihtsalt öö jooksul parandatud loogika läbi uuesti, sest nad hoidsid nädala ajalugu ega vajanud iial teist partiikoodibaasi.

**Suurettevõte.** Jaepank skoorib iga kaarditehingut pettuse suhtes autoriseerimisaknas, liites elava tehinguvoo hiljutise kontokäitumise olekuga mudeli vastu. Kontrollpunktimine laseb skoorimisteenusel sõlme rikkest sekunditega taastuda ilma viimaste minutite mälu kaotamata. Eraldi voogedastab muudatuste andmete hõive uuendusi pangasüsteemi andmebaasist otsinguindeksisse ja personaliseerimisteenusesse, hoides mõlemad värskena ilma küsitlemiseta. Operatiivarmatuurlauad loevad reaalajas OLAP-hoidlast, nii et risk ja operatsioonid jälgivad äri selle liikudes, ning kogu torustik väljastab peatükis 9.2 kirjeldatud viivituse ja läbilaske telemeetria.

**Riigisektor.** Linnatranspordiamet võtab vastu sõidukite asukohti ja piletipuudutusi, et prognoosida saabumisi ja jälgida rahvarohkust reaalajas, toites nii avalikke rakendusi kui ka operatsioonikeskust. Kuna tunnelites olevad reisijad laadivad puudutusi üles viivitatud pursetena, arvutab meeskond reisijate arvu sündmuse ajal veemärkidega, mis on häälestatud täheldatud hilinemisele, ja logib iga sündmuse, mis saabub pärast akna sulgumist, mitte ei jäta seda vaikselt maha. Iga töödeldud sündmus säilitatakse auditeeritavas logis, nii et järelevalveasutustele raporteeritud reisijate arve saab täpselt rekonstrueerida. Kui piletireegel muutub, esitavad nad mõjutatud perioodi parandatud loogika läbi uuesti ja toodavad kaitstava ümberesituse.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Reaalajas andmete tulu tuleb tegutsemisest, kui tegevus veel loeb. Autoriseerimise ajal tabatud pettus hoiab ära kahju, mida öine partii ainult raporteeriks. Seansi jooksul reageeriv personaliseerimine tõstab konversiooni viisil, mida homne soovitus ei suuda. Operatiivne seire, mis peegeldab olevikku, laseb teil sekkuda enne, kui väike probleem muutub katkestuseks või avalikuks intsidendiks. Igal juhul on väärtus vahe tegutsemise nüüd ja hiljem vahel ning see vahe on see, mida peaksite juhtumi esitamisel kvantifitseerima.

Omamise kogukulu on kõrgem kui partiil ja aus olemine selle suhtes kaitseb teie usaldusväärsust. Maksate alati töötava taristu, inseneride eest, kes mõistavad sündmuse aega, veemärke, olekut ja kohaletoimetamise semantikat, ning raskema testimise ja valvekoormuse eest süsteemis, mis peab olema pidevalt terve, mitte jooksma ja peatuma. Voogedastus-ees arhitektuur säilitatud logil vähendab jooksvat kulu, säästes teid dubleeritud partiikoodibaasist, ja vähemalt-ühe-korra valik idempotentsete neelajatega väldib otsast lõpuni täpselt-ühe-korra masinavärgi kulu. Kõige kallim viga on reaalaja ehitamine seal, kus mikropartii või partii teeks töö ära, seega on tugevaim kuluargument sageli otsus mitte voogedastada. Raamistage pakkumine juhtkonnale konkreetsete viivitustundlike otsuste ja nende mõõdetava tulu ümber ning olge sama selge selle suhtes, kus partii juurde jäämine säästab raha ilma väärtust kaotamata.

## Antimustrid ja lõksud

- Voogedastuse ehitamine prestiiži pärast, kui mikropartii iga mõne minuti järel täidaks vajaduse.
- Arvutamine töötlusajal, nii et teie numbrid kõiguvad teie taristuga maailma asemel.
- Hilja ja järjekorrast väljas andmete ignoreerimine, kuni ühitamine tootmises ebaõnnestub.
- Sõna-sõnalise täpselt-ühe-korra taganõudmine kõikjal vähemalt-ühe-korra asemel idempotentsete neelajatega.
- Piiramatu olek ilma aegumiseta, vaikselt kasvades, kuni töö saab mälust otsa.
- Kontrollpunktimist pole, nii et taaskäivitus kaotab oleku või sunnib täielikku taasesitust.
- Operatiivandmebaaside küsitlemine taimeriga muudatuste andmete hõive kasutamise asemel.
- Lambda partiikihi ja kiirkihi hooldamine dubleeritud, triivivate loogikatega.
- Liiga lühike säilitusaken ajaloo taasesitamiseks, kui leiate vea.
- Vood ilma viivituse, läbilaske või värskuse mõõdikuteta, ebaõnnestudes vaikselt.

## Küpsusmudel

- **Tase 1, algatamine:** Kõik on partii või käputäis käsitsi ehitatud voogedastustöid jookseb reaktiivselt ilma jälgimiseta. Numbrid arvutatakse töötlusajal, hilised andmed ignoreeritakse ja taaskäivitus kaotab oleku. Keegi ei saa vea parandamiseks ajalugu taasesitada ja probleemid avastatakse, kui allavoolu arvud keelduvad ühtimast.
- **Tase 2, arendamine:** Mõned meeskonnad käitavad põhivoogedastustorustikke logipõhisel vahendajal kontrollpunktimisega ning eristavad sündmuse aega töötlusajast ja kasutavad põhiaknaid. Praktika on meeskonniti ebajärjekindel: kohaletoimetamine on vähemalt-ühe-korra, kuid mitte kõik neelajad ei ole idempotentsed, hiliste andmete käsitlus on improviseeritud ja viivitust jälgitakse mitteametlikult, mitte ei anta selle kohta häiret.
- **Tase 3, standardimine:** Sündmuse aeg, veemärgid ja selgesõnaline hiliste andmete poliitika on dokumenteeritud ja rakendatud üle organisatsiooni. Neelajad on idempotentsed tõhusalt-ühe-korra tulemuste jaoks, olekul on aegumine ja muudatuste andmete hõive toidab allavoolu süsteeme konventsiooni kohaselt. Säilitatud logi toetab taasesitust ning viivitust, läbilaset ja värskust jälgitakse häiretega kogu organisatsiooni standardina, mitte meeskonna harjumusena.
- **Tase 4, juhtimine:** Voogedastusmaastikku mõõdetakse ja kontrollitakse lähtetasemete vastu. Igal torustikul on teenusetaseme eesmärgid otsast lõpuni viivituse, tarbija viivituse, taastumisaja, sündmuse aja kallaku, hilise sündmuse määra, oleku suuruse ja kulu miljoni sündmuse kohta jaoks, kõiki jälgitakse kokkulepitud sihtide vastu ja antakse regressioonil häire. Taastumist harjutatakse ja ajastatakse, mitte ei eeldata, vastusurve varu ja oleku kasvu jälgitakse mahutavuse signaalidena ning uus voog peab need mõõdikud enne tootmisse minekut läbima.
- **Tase 5, orkestreerimine:** Voogedastus-ees arhitektuur teenindab nii värskeid kui ka ajaloolisi vajadusi ühest taasesitatavast logist ning voogedastus-SQL, materialiseeritud vaated ja reaalajas OLAP teevad värsked andmed laialdaselt ligipääsetavaks. Ümbertöötlus on rutiinne ja testitud, platvorm skaleerub automaatselt ja tasakaalustub ümber mõõdetud koormuse ja kulu vastu ning voogusid pensionistatakse, skoopitakse uuesti või asendatakse tõendite põhjal. Voogedastus on lõimitud äri- ja riskiplaneerimisega ning iga voog on jälgitav ja auditeeritav otsast lõpuni, kui koormus ja kulupilt nihkuvad.

## Arutelumõtted

1. Kus teie virnas „reaalaeg“ tegelikult oma kulu teenib ja kus on see läbimõtlemata soov?
2. Kui suur on vahe sündmuse aja ja töötlusaja vahel üle teie allikate ja kas te seda mõõdate?
3. Kas saaksite Lambda partii-ja-kiir seadistuse ahendada üheks voogedastus-ees koodibaasiks ja mis seda blokeeriks?
4. Millised teie neelajatest on tõeliselt idempotentsed ja kas saaksite täna ohutult eelmise kvartali andmeid parandatud loogika läbi taasesitada?
5. Milline on teie poliitika andmete jaoks, mis saabuvad pärast akna sulgumist, ja kas kõik allavoolu seda teavad?
6. Kuidas muudaks muudatuste andmete hõive seda, kuidas hoiate otsingut, vahemälusid ja analüütikat sünkroonis?

## Põhijäreldused

- Haarake voogedastuse järele ainult siis, kui viivitustundlik otsus selle eest tasub; partii ja mikropartii on odavamad vaikeväärtused.
- Arvutage sündmuse ajal ja käsitlege hilja ning järjekorrast väljas andmeid põhiprobleemina, mida käsitletakse akende ja veemärkidega.
- Eelistage vähemalt-ühe-korra kohaletoimetamist idempotentsete neelajatega tõhusalt-ühe-korra tulemuste jaoks sõna-sõnalise täpselt-ühe-korra asemel kõikjal.
- Looge olekuga töötlusele kontrollpunktid, piirake oma olekut ja jälgige tarbija viivitust pealkirjamõõdikuna.
- Kasutage muudatuste andmete hõivet operatiivandmebaasidest voogedastamiseks küsitlemise asemel.
- Eelistage voogedastus-ees arhitektuuri säilitatud taasesitataval logil kahe koodibaasi hooldamisele.
- Avaldage vood voogedastus-SQL-i, materialiseeritud vaadete ja reaalajas OLAP-ina ning hoidke iga voog jälgitav ja auditeeritav.

## Viited ja lisalugemine

- Tyler Akidau, Slava Chernyak ja Reuven Lax, "Streaming Systems."
- Martin Kleppmann, "Designing Data-Intensive Applications."
- Nathan Marz ja James Warren, "Big Data" (Lambda arhitektuur).
- Jay Kreps, "Questioning the Lambda Architecture" (O'Reilly Radar).
- Fabian Hueske ja Vasiliki Kalavri, "Stream Processing with Apache Flink."
- Ben Stopford, "Designing Event-Driven Systems."
- Tyler Akidau ja kolleegid, "The Dataflow Model" (VLDB paper on windowing and watermarks).
