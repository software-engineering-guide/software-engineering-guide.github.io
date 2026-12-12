# 2.3 API-d ja liideste kavandamine

## Ülevaade ja motivatsioon

[API](https://en.wikipedia.org/wiki/API) (rakendusliides) on leping, mille kaudu üks tarkvara pakub oma võimekust teisele. See on koht, kus meeskonnad, süsteemid ja organisatsioonid kohtuvad, ning see on kõige püsivam ja kallim asi, mida valesti teha. Sisemist funktsioonisignatuuri saate vabalt refaktoorida. Avaldatud API on teistsugune: see on lubadus tarbijatele, keda te ehk kunagi ei kohta, ja selle lõhkumine lõhub neid. Kui organisatsioonid jagavad [monoliidid](https://en.wikipedia.org/wiki/Monolithic_application) teenusteks ning avavad võimekusi partneritele ja avalikkusele, saab API-st peamine toote pind ja peamine integratsiooni risk.

Suurte meeskondade jaoks on API-d see, mis laseb inimestel sõltumatult töötada. Hästi kavandatud liides laseb muuta oma sisemust, koordineerimata iga tarbijaga, mis ongi teenuse piiri kogu mõte. Halvasti kavandatud liides lekitab sisemisi detaile, sunnib sammus juurutamist ja muudab teenuste komplekti hajutatud monoliidiks: teenused on lahku jagatud, kuid nii seotud, et neid tuleb ehitada ja juurutada koos. API kavand määrab otse, kui sõltumatult teie meeskonnad saavad liikuda.

Suurettevõtetes ja riigiasutustes kannavad API-d ka vastavus-, turbe- ja pikaealisuse kohustusi. Avaliku sektori API-lt võidakse nõuda [avatud standardite](https://en.wikipedia.org/wiki/Open_standard) järgimist, aastaid stabiilsena püsimist ja väliste arendajate teenindamist, kellega te ei saa koordineerida. Suurettevõtete API-d on partnerite integratsioonide alus koos lepinguliste teenustasemetega. Kõik see tõstab lävendit versioneerimise distsipliini, [tagasiühilduvuse](https://en.wikipedia.org/wiki/Backward_compatibility), valitsemise ja arendajakogemuse osas.

## Põhiprintsiibid

- Kavandage esmalt leping. Liides on teadlik toote-otsus, mitte teostuse kõrvalsaadus.
- Optimeerige tarbija kogemusele, mitte enda mugavusele.
- Käsitlege tagasiühilduvust lubadusena. Lõhkuvad muudatused vajavad uut versiooni ja üleminekuteed.
- Tehke lihtne asi õigeks: mõistlikud vaikeväärtused, ennustatavad vead, järjepidevad tavad.
- Kavandage rikke jaoks. [Idempotentsus](https://en.wikipedia.org/wiki/Idempotence) (korduval päringul on sama mõju kui ühel), korduskatsed, lehekülgede kaupa väljastamine ja [päringute määra piiramine](https://en.wikipedia.org/wiki/Rate_limiting) on esmajärgulised mured, mitte järelmõtted.
- Valige protokolli stiil suhtluse, mitte moe järgi.
- Juhtige API-sid toodetena, omanike, elutsüklite ja dokumentatsiooniga.

## Soovitused

### Töötage API-esimesena ja lepingupõhiselt

Määratlege ja vaadake üle API leping, sealhulgas ressursid, toimingud, skeemid ja vigade semantika, enne teostuse kirjutamist. Kasutage masinloetavat spetsifikatsiooni, et leping saaks genereerida dokumentatsiooni, kliendi- ja serveritüvesid, näidisservereid ja valideerimist. Nüüd saavad tarbijad hakata näidise vastu integreerima, kuni te ehitate, ja lepingust saab üks tõeallikas, mille vastu mõlemad pooled testivad.

### Valige suhtlusstiil teadlikult

Valige [REST](https://en.wikipedia.org/wiki/REST) (representational state transfer), [GraphQL](https://en.wikipedia.org/wiki/GraphQL), [gRPC](https://en.wikipedia.org/wiki/GRPC) ja [sündmuspõhise sõnumivahetuse](https://en.wikipedia.org/wiki/Event-driven_architecture) vahel suhtluse, mitte isikliku eelistuse järgi. Kasutage RESTi ressursikesksete, laialt koostoimivate ja puhverdatavate liideste jaoks. Kasutage GraphQL-i, kui mitmekesised kliendid vajavad paindlikke koondatud lugemisi rikkaliku graafi üle. Kasutage gRPC-d suure jõudlusega tugevalt tüübitud kutseteks sisemiste teenuste vahel. Kasutage sündmuspõhist sõnumivahetust asünkroonsete lahtisidustatud töövoogude ja olekumuutuste levitamise jaoks. Paljud suured süsteemid kasutavad korraga mitut stiili, igaüht seal, kuhu see sobib.

### Versioneerige ja aeguge distsiplineeritult

Võtke kasutusele selge versioneerimisstrateegia ja avaldatud aegumispoliitika: kuidas liigitate muudatusi, kui kaua toetate vanu versioone ja kuidas tarbijaid teavitate. Tõmmake selge joon tagasiühilduvate (valikuliste väljade ja uute lõpp-punktide lisamine) ja lõhkuvate muudatuste (väljade eemaldamine või ümbernimetamine, tüüpide või semantika muutmine) vahele. Ärge kunagi andke olemasolevale väljale uut tähendust. Andke tarbijatele üleminekuks kattuvusaknad ja teatage ajakavadest aegsasti.

### Tehke vigade semantika järjepidevaks ja masinloetavaks

Tagastage struktureeritud ennustatavad vead: stabiilsed masinloetavad koodid, inimloetavad teated ja piisavalt konteksti tegutsemiseks, lekitamata tundlikku sisemust. Kasutage igas lõpp-punktis sama staatuse semantikat, et kliendid saaksid vigu ühtselt käsitleda. Dokumenteerige iga viga, millega tarbija võib kokku puutuda.

### Ehitage sisse idempotentsus, lehekülgede kaupa väljastamine ja määra piiramine

Tehke kirjutamistoimingud turvaliselt korratavaks idempotentsusvõtmete toega, nii et klient, kes proovib pärast ajalõppu uuesti, ei võtaks raha kaks korda ega looks topelt. Väljastage iga loendi lõpp-punkt lehekülgede kaupa esimesest päevast ja eelistage suurte või muutuvate andmekogude puhul kursoripõhist lehekülgede väljastamist. Rakendage ja dokumenteerige määra piirangud ning tagastage klientidele praegune piirangu seis, et nad saaksid sujuvalt taanduda.

### Juhtige API-sid ja investeerige arendajakogemusse

Käsitlege iga API-d tootena, millel on omanik, elutsükkel ja kataloogikirje. Looge kavandamise ülevaatus või API standardite nõukogu, et liidesed püsiksid meeskondades järjepidevad. Investeerige arendajakogemusse: täpsed viitedokumendid, kiirjuhendid, näited, liivakast ja muudatuste logi. Suures ökosüsteemis on hädavajalik portaal või kataloog, mis teeb API-d leitavaks.

## Kompromissid: plussid ja miinused

| Stiil | Parim kasutus | Plussid | Miinused |
|---|---|---|---|
| REST / HTTP | Avalikud ressursikesksed API-d | Kõikjalolev, puhverdatav, lihtne, koostoimiv | Liiga palju või liiga vähe andmeid; palju edasi-tagasi päringuid; lõtvad lepingud, kui pole spetsifitseeritud |
| GraphQL | Paindlikud lugemised mitmekesistele klientidele | Kliendi määratud päringud; üks lõpp-punkt; tugev skeem | Puhverdamise ja määra piiramise keerukus; päringu kulu riskid; serveri keerukus |
| gRPC | Sisemised suure jõudlusega kutsed | Kiire, kompaktne, tugevalt tüübitud, voogedastus | Kehv brauseritugi; vähem inimloetav; raskemad tööriistad |
| Sündmuspõhine | Asünkroonsed lahtisidustatud töövood | Lõtv sidusus; skaleeritav; vastupidav | Raskem mõtestada; lõplik järjepidevus; käituslik keerukus |

Versioneerimisstrateegiad vahetavad stabiilsust hoolduse vastu. Paljude vanade versioonide toetamine kaitseb tarbijaid, kuid paljundab koodi, mida tuleb hooldada ja testida. Tagasiühilduvus vahetab teie enda vabadust tarbija stabiilsuse vastu, mis on laialt kasutatava API puhul tavaliselt õige vahetus. Suur pilt: halva API otsuse hinna maksab iga tarbija kogu liidese eluea jooksul. Seega tasub piirile kulutada rohkem kavandamispingutust kui peaaegu kuhugi mujale.

## Küsimused meeskonnaga arutamiseks

1. **Kuidas liigitate muudatuse tagasiühilduvaks või lõhkuvaks ja milline automaatne kontroll püüab vaikse lõhkumise kinni enne tarnimist?** See peatükk tõmbab kõva joone: valikuliste väljade ja uute lõpp-punktide lisamine on turvaline, samas kui väljade eemaldamine või ümbernimetamine, tüüpide muutmine või välja tähenduse ümbermõtestamine lõhub tarbijaid. Suures meeskonnas ei näe muudatuse tegija sageli iga tarbijat, nii et „väike“ nokitsemine võib vaikselt lõhkuda partnereid, kellega te kunagi ei räägi. Tooge koosolekule konkreetne signaal: kas käitate CI-s avaldatud spetsifikatsiooni vastu automaatseid lepingu ühilduvuse kontrolle või loodate, et keegi mäletab reeglit. Suurettevõtetes ja riigiasutustes, kus lõhkuv muudatus sunnib koordineeritud üleminekut igal partneril ning võib ulatuda üle tarnija ja administratsiooni vahetuste, skaleerub kulu tarbijate arvuga. Otsustage liigitamise reeglid ja siduge ühilduvusvärav, nii et ühildumatu muudatus ebaõnnestab ehituse, mitte integratsiooni.

2. **Millised töökindluse primitiivid, idempotentsusvõtmed, lehekülgede kaupa väljastamine ja määra piiramine, on igal uuel lõpp-punktil esimesest päevast kohustuslikud?** Peatükk rõhutab, et need on esmajärgulised mured, sest idempotentsusvõtme tagantjärele lisamine töötavale maksete lõpp-punktile või lehekülgede väljastuse lisamine juba tarnitavale loendile on ise lõhkuv muudatus. Suur ökosüsteem võimendab seda: testimisel toimiv lõpp-punkt variseb päris andmemahu all kokku ja mitte-idempotentne kirjutamine muudab ühe võrgutõrke topeltmakseteks. Tooge tõendid, millistel praegustel lõpp-punktidel need puuduvad ja mida korduskatsete torm teeks. Muutke vaikeväärtused uute lõpp-punktide jaoks vaidlustamatuks: kursoripõhine väljastus igas loendis, idempotentsusvõtmed igal kirjutamisel, dokumenteeritud määra piirangud, mis tagastavad praeguse seisu. See muudab tulevase sunnitud ülemineku ühekordseks kavandamisharjumuseks.

3. **Kas te tõesti kavandate ja vaatate üle lepingu enne teostuse kirjutamist või lekib liides koodist välja?** API-esimese soovitus palub masinloetavat spetsifikatsiooni, mis vaadatakse ette üle, genereerib dokumendid, tüved ja näidised ning laseb tarbijatel ehitamise ajal näidise vastu integreerida. Kui leping jälitab teostust, paljastab liides sisemise andmebaasi struktuuri ja nihkub iga kord koos teostusega, mis on selle peatüki peamine antimuster. Uuritav signaal: kas tarbija saab täna hakata teie näidise vastu integreerima või peab ootama töötavat taustasüsteemi. Avalike ja partnerite API-de puhul, kus liides ongi toote pind ja kõige kallim asi valesti teha, säästab päeva kulutamine lepingule nädalaid tugikoormust. Muutke lepingu ülevaatus kohustuslikuks sammuks enne teostuse alustamist.

4. **Kui kahel meeskonnal on vaja sama võimekust avada, milline suhtlusstiil võidab ja kellel on volitus öelda neljandale protokollile ei?** See peatükk käsib valida REST, GraphQL, gRPC või sündmuspõhise sõnumivahetuse vahel suhtluse sobivuse järgi, kuid suures mahus on päris risk, et iga meeskond valib oma lemmiku ja tarbijad kohtavad igal lõpp-punktil erinevat tava. Suur organisatsioon maksab selle killustumise eest kliendi teekides, lüüsides, seires ja iga integreerija kognitiivses koormuses, kes õpib nüüd ühe idioomi asemel nelja. Tooge inventuur juba tootmises olevatest protokollidest, suhtlus, mida igaüks valiti teenima, ja tarbijad, kes kasutavad rohkem kui üht. Vastukaal on päris: ühine vaikeväärtus vähendab laialivalgumist, kuid jäik nõue surub gRPC-kujulised probleemid REST-kujulisse auku. Nimetage standardite organ või arhitektuuri ülevaatus, mis omab erandite protsessi, sest suurettevõtte ja riigiasutuse maastikel saab stiilide paljunemisest püsiv integratsiooni maks ja raske probleem, mida pöörata tagasi, kui partnerid igaühest sõltuvad.

5. **Milline on meie avaldatud aegumispoliitika ja kas suudame tõestada, et austame tegelikult reklaamitud toeakent?** Peatükk käsitleb versioneerimist ja aegumist distsipliinina: kirjalik poliitika, kui kaua vanad versioonid elavad, kuidas tarbijaid teavitatakse ja millise kattuvuse nad üleminekuks saavad. Lubadus, mida te ei suuda jõustada, on halvem kui puudumine, sest suur ökosüsteem sisaldab tarbijaid, kellega te kunagi ei räägi ja kes jätkavad aegunud versiooni kutsumist, kuni see tootmises katki läheb. Tooge arutelule tõendid: mitu elavat versiooni te täna kannate, kumbagi tegelik kasutus, kas näete, millised tarbijad ikka veel aegunud lõpp-punkti kutsuvad, ja kui ette viimane lõpetamine välja kuulutati. Vastusurve on hoolduskulu tarbija stabiilsuse vastu ja mõlemad on päris. Lepinguliste teenustasemetega ettevõttepartnerite ja administratsioonide ja tarnijate vahetuste üle elama pidavate avaliku sektori API-de puhul on toeaken kohustus, mis võib elada selle võtnud meeskonnast kauem, seega otsustage, kes seda omab ja kuidas lõpetamine tõestatakse turvaliseks enne selle toimumist.

6. **Kuidas teame, et meie arendajakogemus on hea, või eeldame seda, sest API töötab meie jaoks?** See peatükk raamistab iga API tootena, mille kasutuselevõtt sõltub täpsetest viitedokumentidest, kiirjuhenditest, näidetest, liivakastist, muudatuste logist ja leitavast kataloogist. Meeskonnad ajavad rutiinselt segi „API toimib“ ja „API on kasutatav“ ning lõhe ilmneb tugipiletitena, ebaõnnestunud integratsioonidena ja vaikselt loobuvate tarbijatena. Tooge arvamuste asemel mõõdetavad signaalid: uue integreerija aeg esimese eduka kutseni, tugipiletite maht lõpp-punkti kohta, kui vananenud on avaldatud dokumendid elava lepingu suhtes ja kas uustulnuk saab portaalist iseteenindusena hakkama ilma teie meeskonnale kirjutamata. Pinge on, et dokumentatsioon ja portaalid maksavad päris vaeva, mis konkureerib funktsioonide tarnimisega, kuid suures ökosüsteemis lükkab kehv arendajakogemus integratsiooni kulu korraga sadadele tarbijatele. Riigiasutustes, kus avatud API teenindab väliseid arendajaid, kellega te ei saa koordineerida, ja läbipaistvus on sageli nõutud, on kasutatav, hästi dokumenteeritud ja leitav liides avaliku vastutuse kohustuse osa, mitte meeldiv lisa.

## Sektori vaade

**Idufirma.** Kahe-kolme inseneri ja tseremooniaks ajata hoidke leping kerge, kuid päris: üks masinloetav spetsifikatsioon, mille vastu esimesed disainipartneritest kliendid saavad integreerida, kuni te ehitate. Ärge püstitage veel API lüüsi, kataloogi ega valitsemisnõukogu, kuid lukustage kaks harjumust, mida on hiljem valus lisada, idempotentsusvõtmed kirjutamistel ja kursoripõhine väljastus loenditel, sest nende tagantjärele lisamine töötavale lõpp-punktile on lõhkuv muudatus, mida te ei saa endale lubada. Eelistage üht suhtlusstiili, peaaegu alati RESTi, et te ei kannaks esimeses aastas protokollide laialivalgumist.

**Väikeettevõte.** Kui pole eraldi API spetsialisti ja eelarve on kitsas, toetuge tööriistadele, mis genereerivad spetsifikatsioonist dokumendid, näidised ja klienditüved, et üldspetsialist saaks liidest hooldada ilma sügava protokolliteadmiseta. Kaaluge hoolikalt ostmist ja ehitamist: valmis lüüs või API halduse platvorm annab määra piiramise, võtmed ja arendajaportaali, mille te muidu käsitsi ehitaksite. Hoidke pind väike ja tavad järjepidevad, sest iga lisa lõpp-punkt ja ühekordne veavorming on midagi, mida õhuke meeskond peab igavesti toetama.

**Suurettevõte.** Paljude autonoomsete meeskondade puhul on keskne probleem järjepidevus ilma pudelikaelaks muutumata: ühine stiilijuhend, API standardite ülevaatus, liideseid leitavaks tegev kataloog ja CI-s automaatsed tagasiühilduvuse kontrollid, nii et vaikne lõhkumine ebaõnnestab ehituse, mitte integratsiooni. Juhtige iga API-d tootena nimelise omaniku, elutsükli ja avaldatud aegumispoliitikaga ning mõõtke kasutuselevõttu, tugikoormust ja lõhkuvate muudatuste sagedust, et portfell püsiks terve. Standardige suhtlusstiilid ja versioneerimisreeglid kogu organisatsioonis, sest selles mahus on killustumine kallis vaikeväärtus.

**Riigisektor.** Hankereeglid, avatud standardite nõuded ja avalik vastutus kujundavad iga valikut. Avaldage leping avalikult, järgige nõutud avatud standardeid ning pakkuge liivakasti ja viitedokumente, et välised arendajad, kellega te ei saa koordineerida, saaksid iseteenindusena hakkama. Käsitlege pikaajalist tagasiühilduvust poliitikanõudena, sest integratsioonid peavad üle elama administratsioonide ja tarnijate vahetused, ning tehke lõhkuvad muudatused haruldasteks, rangelt juhitavateks ja kaugelt ette teatatavateks. Hoidke API ja selle dokumentatsioon piisavalt läbipaistvad, et need peaksid vastu avalikule ja auditi kontrollile, ning vältige patenteeritud vorminguid, mis lukustaksid tulevase administratsiooni.

## Näited

**Idufirma.** Seemnefaasi idufirma, mis tarnib oma esimest avalikku API-d, kirjutab lepingu enne kodeerimist masinloetava spetsifikatsioonina, et kaks disainipartnerist klienti saaksid näidise vastu integreerida, kuni taustasüsteemi alles ehitatakse. Isegi vaid käputäie tarbijatega lisab nad maksete lõpp-punktile idempotentsusvõtmed ja igale loendile kursoripõhise väljastuse, sest nende tagantjärele lisamine, kui partnerid API-st sõltuvad, tähendaks lõhkuvat muudatust, mida nad ei saa endale lubada. Algne leping maksab päeva ja säästab nädalaid tugi edasi-tagasi suhtlust.

**Suurettevõte.** Suur maksefirma avab avaliku REST API tuhandetele kaupmeestele. Iga kirjutamise lõpp-punkt võtab vastu idempotentsusvõtme, nii et võrgu korduskatse ei loo kunagi topeltmakset. Iga loendi lõpp-punkt kasutab kursoripõhist väljastust. Vead kannavad stabiilseid koode, mis on dokumenteeritud avalikus viites. Ametlik aegumispoliitika garanteerib igale versioonile pika toeakna koos etteteatamise ja üleminekujuhenditega. See distsipliin on konkurentsieelis: integreerijad usaldavad, et API ei lähe nende all katki.

**Riigisektor.** Riiklik digiteenus avaldab kodanikuandmete avatud API, järgides nõutud avatud standardeid ja API-esimese kavandamisprotsessi. Leping spetsifitseeritakse ja vaadatakse üle enne ehitamist, avaldatakse valitsuse keskses API kataloogis ja pakutakse koos liivakastiga, nii et kolmandate osapoolte arendajad, kellega ei saa individuaalselt koordineerida, saavad ise integreerida. Pikaajaline tagasiühilduvus on poliitikanõue, sest integratsioonid peavad üle elama administratsioonide ja tarnijate vahetused. Seega on lõhkuvad muudatused haruldased ja rangelt juhitud.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Hea API kavand alandab integratsiooni kulu, mis on sageli süsteemide ühendamise ja partnerite sisseelamise suurim kulu. Selge, stabiilse ja hästi dokumenteeritud API-ga integreerivad tarbijad päevadega ilma ühegi tugipiletita. Kehv API toodab lõputut tugikoormust, ebaõnnestunud integratsioone ja mainekahju. Kui API ise on toode, veab arendajakogemus otse kasutuselevõttu ja tulu.

Suurim peidetud kulu on lõhkuvad muudatused. Iga lõhkuv muudatus sunnib koordineeritud üleminekut kõigil tarbijatel, nii sisemistel meeskondadel kui ka välistel partneritel, ja kogukulu skaleerub tarbijate arvuga ja sellega, kui raske neil on sammus liikuda. Ette investeerimine lepingupõhisesse kavandamisse, tagasiühilduvusse ja versioneerimise distsipliini väldib neid kalleid organisatsioonilisi üleminekusündmusi. Juhtkonnaga rääkides raamistage API kvaliteet hoovana meeskonna autonoomia, partnerite ökosüsteemi kasvu ja kallite sunnitud üleminekute vältimise jaoks. Jälgige tõendina integratsiooni aega, tugipiletite mahtu ja lõhkuvate muudatuste sagedust.

## Antimustrid ja lõksud

- **Teostus-esimese API-d:** liides lekitab sisemist andmebaasi struktuuri ja muutub alati, kui teostus muutub.
- **Vaiksed lõhkuvad muudatused:** välja ümbermõtestamine või valideerimise karmistamine ilma versiooni tõstmiseta lõhub tarbijaid ettearvamatult.
- **Lobisevad liidesed:** kavandid, mis nõuavad ühe loogilise toimingu jaoks palju edasi-tagasi päringuid, mis kahjustab jõudlust ja kasutatavust.
- **Ebajärjekindlad tavad:** iga lõpp-punkt leiutab oma nimetamise, veavormingu ja väljastuse, nii et kliendid ei saa üldistada.
- **Väljastuse või määra piiramise puudumine:** lõpp-punktid, mis testimisel toimivad ja päris andmemahu või koormuse all kokku varisevad.
- **Mitte-idempotentsed kirjutamised:** korduskatsed tekitavad duplikaate; üks võrgutõrge rikub andmed.
- **Versioonide paljunemine:** liiga palju elavaid versioone ilma aegumiseta, mis paljundab hooldust, kuni see muutub juhitamatuks.
- **Dokumendid järelmõttena:** dokumenteerimata või aegunud viited, mis lükkavad kogu integratsiooni kulu tarbijatele.

## Küpsusmudel

- **Tase 1, algatamine:** API-d tekivad teostusest kõrvalsaadusena; ühiseid tavasid pole; liides lekitab sisemist andmebaasi struktuuri; lõhkuvad muudatused on sagedased, teatamata ja avastatakse, kui tarbija integratsioon ebaõnnestub.
- **Tase 2, arendamine:** mõned meeskonnad järgivad põhilisi REST tavasid, versioneerivad mitteametlikult ja kirjutavad dokumente käsitsi, kuid praktika on meeskonniti ebajärjekindel; idempotentsus, väljastus ja määra piiramine ilmuvad mõnel lõpp-punktil ja teistel mitte; tarbijad õpivad endiselt iga API iseärasusi juhtumipõhiselt.
- **Tase 3, standardimine:** lepingupõhine kavandamine masinloetavate spetsifikatsioonidega on dokumenteeritud ja jõustatud kogu organisatsioonis; avaldatud aegumispoliitika, järjepidev vigade semantika ning kohustuslik idempotentsus, kursoripõhine väljastus ja määra piiramine kehtivad igale uuele lõpp-punktile; ühine stiilijuhend ja API standardite ülevaatus hoiavad liidesed meeskondades järjepidevad.
- **Tase 4, juhtimine:** API portfelli mõõdetakse ja juhitakse lähtetaseme suhtes: automaatsed tagasiühilduvuse kontrollid on CI-s värav igale muudatusele ning jälgite aega esimese eduka kutseni, tugipiletite mahtu lõpp-punkti kohta, lõhkuvate muudatuste sagedust, elavate versioonide arvu ja lõpp-punkti kasutust, nii et aegumise ja kavandamise otsused toetuvad tõenditele, mitte arvamusele. Iga API on juhitud toode kataloogis nimelise omanikuga ja mõõdikud käivitavad tegevuse, kui teenus triivib sihtidest eemale.
- **Tase 5, orkestreerimine:** API strateegiat täiustatakse pidevalt ja see on lõimitud kogu organisatsioonis; kataloog, lüüs, versioneerimisreeglid ja ühilduvusväravad toimivad ühe süsteemina; organisatsioon lõpetab, koondab ja piiritleb liideseid rutiinselt mõõdetud kasutuselevõtu ja kulu põhjal; suhtlusstiili ja versioneerimise standardid kohanevad ökosüsteemi, partnerite ja tehnoloogia nihkudes ning lõhkuvad muudatused on haruldased ja hästi juhitud.

## Arutelumõtted

- Kuidas otsustada, millal sisemine API on piisavalt stabiilne väljapoole avaldamiseks?
- Milline on teie kontekstis õige toeaken aegunud versioonidele ja kes selle kinni maksab?
- Kus peaks GraphQL või gRPC sisemiselt RESTi asendama ja kus lisaks see rohkem keerukust kui väärtust?
- Kuidas jõustada API järjepidevust paljude autonoomsete meeskondade vahel pudelikaelaks muutumata?
- Kuidas peaksid tehisarule tarbitavad API-d ja agentide tööriistaliidesed muutma teie kavandamise tavasid?
- Millised automaatsed kontrollid suudavad tabada tagasiühildumatud muudatused enne nende tarnimist?

## Põhijäreldused

- Kavandage esmalt leping; API on toode ja pikaajaline lubadus.
- Tagasiühilduvus kaitseb tarbijaid; lõhkuvad muudatused vajavad uusi versioone ja üleminekuteid.
- Valige REST, GraphQL, gRPC või sündmused suhtluse sobivuse, mitte moe järgi.
- Ehitage sisse idempotentsus, väljastus, määra piiramine ja järjepidevad vead esimesest päevast.
- Juhtige API-sid toodetena omanike, kataloogide ja tugeva arendajakogemusega.

## Viited ja lisalugemine

- Roy Fielding, *Architectural Styles and the Design of Network-based Software Architectures* (doktoritöö)
- Arnaud Lauret, *The Design of Web APIs*
- Mike Amundsen, *RESTful Web APIs* ja *Design and Build Great Web APIs*
- Sam Newman, *Building Microservices*
- OpenAPI spetsifikatsioon; JSON Schema (viitestandarditena)
- Martin Kleppmann, *Designing Data-Intensive Applications*
