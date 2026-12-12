# 3.1 Arhitektuuri alused

## Ülevaade ja motivatsioon

[Tarkvaraarhitektuur](https://en.wikipedia.org/wiki/Software_architecture) on oluliste kavandamisotsuste kogum, mida on kulukas muuta: põhikomponentide struktuur, nendevahelised seosed ja omadused, mida kogu süsteem peab ilmutama. Mõelge sellest kui ühisest vaimsest mudelist, mis laseb paljudel inimestel ehitada üht sidusat toodet. Väikeses meeskonnas võib arhitektuur elada paari inimese peas ja areneda jooksvalt. Suures organisatsioonis (sajad insenerid, kümned meeskonnad, mitu toodet, aastatepikkune teekaart) saab arhitektuurist see, mis hoiab kõiki koordineerituna. Kui see on selge, liiguvad meeskonnad sõltumatult kokku põrkamata. Kui see on ähmane, muutub iga meeskondadevaheline sõltuvus läbirääkimiseks ja iga intsident arheoloogiaprojektiks.

Suurettevõtetele ja riigiasutustele loevad alused veelgi rohkem, sest süsteemid on pikaealised, tugevalt reguleeritud ja osakondade vahel jagatud. Maksusüsteem, toetuste platvorm, riiklik tervisekaart või panga põhipearaamat elab kauem kui selle ehitanud inimeste karjäär. Täna sidususe, andmeomandi ja [kvaliteediatribuutide](https://en.wikipedia.org/wiki/List_of_system_quality_attributes) kohta tehtud otsused piiravad võimalikku kümnend või rohkem. Reguleerijad ja audiitorid ootavad üha enam dokumenteeritud kaitstavat arhitektuuri: tõendit, et töökindlus, turve, privaatsus ja ligipääsetavus kavandati sisse, mitte kleebiti külge. Aluste õigeks saamine pole akadeemiline. See on erinevus uute mandaatidega kohaneva platvormi ja nullist uuesti ehitatava platvormi vahel.

See peatükk käsitleb kestvaid aluseid, mis elavad tehnoloogiamoest kauem: kvaliteediatribuudid („-sused“), arhitektuuriliselt olulised nõuded, sobivusfunktsioonid ja evolutsiooniline arhitektuur, kerge dokumentatsioon [C4](https://en.wikipedia.org/wiki/C4_model) ja arc42-ga ning struktureeritud kompromisside analüüs. Need on tööriistad, mis lasevad suurel meeskonnal arhitektuuri üle arutleda teadlikult, mitte juhuslikult.

## Põhiprintsiibid

- **Arhitektuur on kompromissid, mitte õiged vastused.** Iga oluline otsus vahetab üht omadust teise vastu; töö on teha neid vahetusi teadlikult ja läbipaistvalt.
- **Kvaliteediatribuudid on nõuded.** Jõudlus, kättesaadavus, turve ja hooldatavus tuleb spetsifitseerida sama rangusega kui funktsioonid, muidu ohverdatakse need tähtaja surve all.
- **Mitte iga nõue pole arhitektuuriliselt oluline.** Koondage napp kavandamistähelepanu nõuetele, mis kujundavad struktuuri, on raskesti muudetavad või kannavad suurt riski.
- **Arhitektuur peab saama areneda.** Suur eelkavandamine ebaõnnestub, sest alguses on teadmisi kõige vähem; kavandage järk-järgult ja kaitske võtmeomadusi automaatsete kontrollidega.
- **Dokumenteerige otsused, mitte ainult diagramme.** Valiku põhjendus (ja tagasi lükatud variandid) on väärtuslikum kui tulemuse pilt.
- **Tehke arhitektuur loetavaks neile, kes seda ei loonud.** Uued liitujad, audiitorid ja tulevased hooldajad peavad suutma kavatsuse rekonstrueerida.
- **Lükake edasi otsused, mida saate, otsustage need, mida peate.** Hoidke variandid avatud seal, kus muutmine on odav; pühenduge vara ainult seal, kus hiline pühendumine on kallis.

## Soovitused

### Spetsifitseerige kvaliteediatribuudid mõõdetavate stsenaariumidena

Ähmaseid eesmärke nagu „süsteem peaks olema kiire“ või „väga kättesaadav“ ei saa testida ega jõustada. Selle asemel kirjutage iga kvaliteediatribuut konkreetse stsenaariumina koos stiimuli, konteksti ja mõõdetava vastusega: „Kui samaaegsete kasutajate tipp jõuab 50 000-ni, lõpeb 95% otsingupäringutest 300 ms jooksul.“ Katke valdkonnale olulised atribuudid: kättesaadavus, jõudlus, skaleeritavus, turve, hooldatavus, jälgitavus, ligipääsetavus, porditavus ja kulutõhusus. Järjestage need valjusti, sest te ei saa kõiki korraga maksimeerida. Maksimaalsele järjepidevusele häälestatud süsteem pole ka maksimaalselt kättesaadav.

### Tuvastage arhitektuuriliselt olulised nõuded (ASR-id)

Võtke aega ASR-ide eraldamiseks tavalistest nõuetest. Nõue on arhitektuuriliselt oluline, kui see puudutab paljusid komponente, on kulukas rahuldada, kehtestab range piirangu või on tehniliselt riskantne. Regulatiivsed nõuded (andmete asukoht, säilitamine, auditeeritavus), suure koormuse stsenaariumid, lõimimine pärandregistrisüsteemidega ja ranged turbepiirid on tavaliselt ASR-id. Pidage neist lühikest elavat nimekirja ja jälitage peamised kavandamisotsused selle nimekirjani, et ülevaatajad näeksid, miks arhitektuur on selline, nagu on.

### Võtke kasutusele evolutsiooniline arhitektuur ja sobivusfunktsioonid

Käsitlege arhitektuuri millegina, mis muutub samm-sammult juhitud suundades, mitte fikseeritud joonisena. **Sobivusfunktsioon** (fitness function) on automaatne objektiivne test, et konkreetne arhitektuuriline omadus püsib: ehitusaegne kontroll, et ükski moodul ei impordi keelatud kihist, jõudlustest, mis kukutab torustiku, kui p99 latentsus taandareneb, turbeskaneering, mis blokeerib teadaolevalt haavatavad sõltuvused, test, mis kinnitab, et ükski teenus ei hoia otseühendust teise teenuse andmebaasiga. Sobivusfunktsioonid muudavad arhitektuurilise kavatsuse pidevalt jõustatavateks kaitsepiireteks: ainus viis hoida seda kavatsust elus suures muutuvas meeskonnas.

### Dokumenteerige C4 ja arc42-ga

Kasutage **C4 mudelit** struktuuri kirjeldamiseks neljal suurendustasemel (süsteemi kontekst, konteinerid, komponendid ja kood), nii et iga lugejaskond loeb sobivat taset ja ükski diagramm ei pea kõike ütlema. Kasutage **arc42** ümbritseva jutustuse mallina: eesmärgid, piirangud, kontekst, lahendusstrateegia, ehitusplokid, käitusaja stsenaariumid, juurutus, läbivad mured, otsused ja riskid. Salvestage üksikotsused lühikeste **[arhitektuuriotsuste kirjetena (ADR)](https://en.wikipedia.org/wiki/Architectural_decision)**: kontekst, otsus, staatus ja tagajärjed, üks fail otsuse kohta, versioonitud koodi kõrval. Kui võtate kasutusele ainult ühe dokumenteerimisharjumuse, tehke selleks ADR-id: need tasuvad end suurtele meeskondadele rohkem ära kui miski muu.

### Tehke struktureeritud kompromisside analüüsi ja juhtige kavandit riski järgi

Suure panusega süsteemide puhul kasutage kandidaatarhitektuuride kaalumiseks prioriseeritud kvaliteediatribuutide stsenaariumide vastu meetodit nagu **[arhitektuuri kompromisside analüüsi meetod (ATAM)](https://en.wikipedia.org/wiki/Architecture_tradeoff_analysis_method)**. See toob esile tundlikkuspunktid (kus otsus mõjutab tugevalt üht atribuuti) ja kompromissipunktid (kus see mõjutab mitut). Kergemaks lähenemiseks võtke kasutusele **riskipõhine kavandamine**: kulutage kavandamisvaeva võrdeliselt riskiga. Madala riskiga hästi mõistetud osad vajavad vähe tseremooniat. Uudsed, suure mõjuga või pöördumatud otsused väärivad prototüüpe, uurimispiike ja ametlikku ülevaatust.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| Raske eelarhitektuur | Koordineerimise selgus; vähem hilisi üllatusi fikseeritud ulatusega programmides | Otsused tehakse siis, kui teadmisi on kõige vähem; aeglane; muutustele habras |
| Esilekerkiv / evolutsiooniline arhitektuur | Kohaneb õppimisega; vähem raiskamist; toetab kiiret tarnet | Triivi risk ilma sobivusfunktsioonideta; vajab tugevat inseneeridistsipliini |
| Ametlik ATAM-stiilis hindamine | Range, auditeeritav, toob esile varjatud konfliktid | Aja- ja asjatundlikkusmahukas; väikeste muudatuste jaoks liiast |
| Kerged ADR-id + C4 | Odav, loetav, järkjärguline, skaleerub paljudele meeskondadele | Ainult nii hea kui distsipliin neid ajakohasena hoida |

Keskne pinge on kindluse ja kohanemisvõime vahel. Fikseeritud hinnaga riiklikud programmid ja turvakriitilised süsteemid kalduvad suurema eelranguse ja ametliku hindamise poole, sest hilise muutuse või rikke kulu on tohutu. Kiiresti liikuvad tooteorganisatsioonid kalduvad automatiseerimisega valvatud evolutsiooniliste lähenemiste poole. Enamik suuri organisatsioone vajab mõlemat: raskemat valitsemist pöördumatute suure mõjuga otsuste ja läbivate murede puhul ning kergemat esilekerkivat kavandamist kõikjal mujal. Mõlemad äärmused ebaõnnestuvad omal moel: ülearhitekteerimine raiskab aastaid ega tarni midagi, alaarhitekteerimine aga toodab puntra, mis ei skaleeru ega ole auditeeritav.

## Küsimused meeskonnaga arutamiseks

1. **Kui kaks teie kvaliteediatribuuti koormuse all põrkuvad, kumb võidab ja kas olete selle prioriteedijärjekorra kirja pannud?** Iga arhitektuur sunnib vahetusi: maksimaalne järjepidevus õõnestab kättesaadavust, range turve lisab latentsust, agressiivne vahemälu võitleb auditeeritavusega. Suures meeskonnas on oht, et eri rühmad eeldavad vaikselt erinevaid prioriteete, nii et üks optimeerib läbilaskevõimet, samal ajal kui teine valvab ranget järjepidevust, ja konflikt ilmneb alles intsidendi ajal. Suurettevõtte ja riigiasutuse keskkonnas küsib reguleerija, millist atribuuti te kaitsesite ja miks, seega peab järjestus olema selge ja kaitstav, mitte pärimus. Tooge kvaliteediatribuutide stsenaariumid ja järjestage need valjusti paarikaupa üksteise vastu, kuni järjekord on ühemõtteline. Seejärel kodeerige võitja sobivusfunktsiooniks, et prioriteet peaks tähtaja surve all, mitte ei erodeeruks.

2. **Millised hiljutised otsused olid ühesuunalised uksed ja kas neid kontrolliti rohkem kui kahesuunalisi?** Riskipõhine kavandamine ütleb kulutada kavandamisvaeva võrdeliselt sellega, kui raske on otsust tagasi pöörata, kuid enamik meeskondi vaatab iga muudatust üle umbes sama tseremooniaga. See raiskab tähelepanu odavatele pööratavatele valikutele, samal ajal kui pöördumatud (andmemudel, mis on põimitud õiguslikku kirjesse, avalik API leping, tuumne andmehoidla) lipsavad läbi liiga väikese vaidlustamisega. Võtke eelmise kvartali olulised otsused, sorteerige need pööratavuse järgi ja küsige, kas pöördumatud said prototüüpe, uurimispiike või ametlikku ülevaatust. Pikaealistes ettevõtte ja riiklikes süsteemides liitub vale ühesuunalise ukse kulu kümnendi vältel, nii et lisarangus tasub end mitmekordselt ära. Sobitage protsessi kaal otsuse pööratavusega, mitte muudatuse suurusega.

3. **Kes peab järgmise suure panusega raskesti pööratava otsuse juures ruumis olema ja milliste stsenaariumide vastu variante hindate?** ATAM-stiilis struktureeritud kompromisside ülevaatus teenib oma kulu, kui otsus on pöördumatu ja puudutab korraga mitut kvaliteediatribuuti, ning selle jõud tuleb kohal olevatest inimestest: tarne, turve, käitamine ja poliitika või äriomanikud, kes tagajärgi tunnevad. Jätke üks neist häältest välja ja avastate konflikti alles pärast ehitamist, nagu vahemälu valik võib vaikselt murda auditeeritavuse nõude. Tooge hindamisjuhendiks prioriseeritud kvaliteediatribuutide stsenaariumid ning otsige tundlikkuspunkte, kus üks variant kõigutab tugevalt üht atribuuti, ja kompromissipunkte, kus see liigutab mitut. Tahetav väljund on lühike ADR, mis salvestab tagasi lükatud variandid ja põhjused, et põhjendus elaks üle selle teinud inimesed. Kui ükski tulevane otsus ei paista seda õigustavat, tasub seegi üle kontrollida, sest suur programm, mille silmapiiril pole pöördumatuid otsuseid, ei vaata tavaliselt piisavalt kaugele ette.

4. **Kui uuel liitujal või välisel audiitoril oleks ainult teie kirjalik arhitektuur, kas nad suudaksid rekonstrueerida, miks süsteem on selline, ja millal seda viimati testisite?** Mõne vanema inimese peas elav arhitektuur on üksikrikkepunkt: kui need inimesed edasi liiguvad, liigub nendega iga raskesti pööratava otsuse põhjendus ja järgmine meeskond õpib selle intsidentide kaudu uuesti. Suurele organisatsioonile on arhitektuuri loetavus (tegelikkusele vastavad C4 diagrammid, arc42 jutustus, tagasi lükatud variante salvestavad ADR-id) see, mis laseb kümnetel meeskondadel sama süsteemi üle koosolekuta arutleda. Tooge hiljutine ADR ja praegune diagramm, andke need kellelegi, kes komponenti ei ehitanud, ja vaadake, kui kaugele jõutakse, enne kui tuleb inimeselt küsida. Suurettevõtte ja riigiasutuse keskkonnas teeb audiitor täpselt sama harjutuse ning eelmise aasta süsteemi kirjeldav dokumentatsioon on halvem kui puuduv, sest see eksitab just neid, kes peavad seda sertifitseerima. Käsitlege kirjaliku kirje värskust mõõdetava omadusena ja pange selle tõesena hoidmise taha sobivusfunktsioon või ülevaatuse rütm.

5. **Millised arhitektuurilised omadused on täna automaatse sobivusfunktsiooniga kaitstud ja millised toetuvad endiselt sellele, et kõik reegli meeles peavad?** Ainult vikilehel või ülevaataja mälus elav kavatsus erodeerub tähtaja saabumisel, sest kihistuse reegel, ühise andmebaasi puudumise piir ja latentsuse eelarve on just need, mida meeskonnad surve all kärbivad. Suures kiiresti muutuvas koodibaasis jääb ellu ainult see kavatsus, mida ehitus jõustab, nii et lünk väidetud ja tegelikult kontrollitud omaduste vahel on teie päris arhitektuuririsk. Loetlege olulised omadused, märkige igaüks jõustatuks, käsitsi ülevaadatuks või valveta ning tooge viimased kolm korda, kui ülevaatus tabas triivi, mida sobivusfunktsioon oleks varem tabanud. Reguleeritud ja avalikes süsteemides loeb see kahekordselt, sest reguleerija ei küsi, kas kavatsesite andmete asukohta või auditeeritavust, vaid kuidas tõestate, et see pidevalt kehtis, ja roheline torustik on palju tugevam vastus kui poliitikadokument. Seadke prioriteediks nende omaduste automatiseerimine, mille rike on nii tõenäoline kui ka kallis, ja aktsepteerige, et osa jääb käsitsi.

6. **Kui otsustate, kas nõue on arhitektuuriliselt oluline, kes selle otsuse teeb ja kuidas hoiate ASR-ide nimekirja muutumast kas kõigeks või mitte millekski?** Arhitektuuriliselt oluliste nõuete nimetamise väärtus tuleb valikulisusest: käsitlege iga nõuet olulisena ja kavandamine seiskub, mitte ühtki ja struktuursed riskantsed raskesti muudetavad lipsavad valveta läbi. Suures meeskonnas on kiusatus lasta igal rühmal kohapeal otsustada, mis tekitab ebajärjekindlad latid ja meeskondadevahelised üllatused, kui ühe rühma „väike“ valik piirab teise struktuuri. Tooge praegune ASR-ide nimekiri, kasutatud kriteeriumid (puudutab paljusid komponente, kallis rahuldada, range piirang, tehniliselt riskantne) ja paar piiripealset nõuet piiri valjusti testimiseks. Suurettevõtetele ja riigiasutustele on regulatiivsed nõuded nagu andmete asukoht, säilitamine ja auditeeritavus peaaegu alati olulised ja läbirääkimatud, seega nimetage, kes omab nimekirja, kuidas seda üle vaadatakse ja kuidas salvestatakse ASR-i lisamise või eemaldamise otsus, sest ASR, mida keegi ei valitse, on nõue, mida keegi ei kaitse kontrolli all.

## Sektori vaade

**Idufirma.** Hoidke tseremoonia nulli lähedal ja kirje peaaegu täielik. Jätke ametlikud ATAM töötoad ja raskekaalulised mallid vahele, kuid kirjutage ikka tosin lühikest ADR-i valikute kohta, mida oleks valus lahti harutada (andmehoidla, monoliit versus teenused, autentimise pakkuja), ja fikseerige kaks-kolm kvaliteediatribuudi stsenaariumit, mida teie varasemad kliendid tegelikult tunnevad. Napim ressurss on inseneride tähelepanu, seega kaitske ainult omadusi, mille rike teid uputaks, näiteks üürnike isoleerimine, ja laske kõigel muul jääda esilekerkivaks ja odavalt muudetavaks.

**Väikeettevõte.** Kui pole eraldi arhitekti ja eelarve on kitsas, toetuge peaaegu tasuta alustele: nimetage käputäis kvaliteediatribuute konkreetsete arvudena, kirjutage ADR-id kõige kohta, mida oleks raske tagasi pöörata, ning laske valitud platvormil või tarnijal kanda rasked struktuuriotsused. Eelistage hästi toetatud pinu ostmist eritellimusliku taristu ehitamisele ja käsitlege tarnija dokumenteeritud arhitektuuri piiranguna, mille pärite, mitte millegina, mida peate nullist koostama.

**Suurettevõte.** Väljakutse on sidusus paljude meeskondade ja aastate pikkuse teekaardi vahel, seega investeerige ühisesse masinavärki: arhitektuuri gild, ühine kvaliteediatribuutide stsenaariumide komplekt, koodi kõrval hoitavad ADR-id ja CI sobivusfunktsioonid, mis jõustavad piire, mida ükski ülevaataja üksi mahus valvata ei saaks. Kasutage pöördumatute läbivate otsuste puhul struktureeritud kompromisside analüüsi, hoidke C4 diagrammid kavandiülevaatuste ühise kaardina ja valitsege ASR-ide nimekirja keskselt, et rühmad lakkaksid tegemast kohapeal mõistlikke valikuid, mis globaalselt põrkuvad.

**Riigisektor.** Pikaealised reguleeritud süsteemid teevad dokumenteeritud kaitstavast arhitektuurist hanke ja vastutuse nõude, mitte lisaviisakuse. Käsitlege andmete asukohta, säilitamist, auditeeritavust ja ligipääsetavust arhitektuuriliselt oluliste nõuetena, mis on kirja pandud arc42 kirjelduses, mida audiitorid saavad otse lugeda, ning korraldage kergeid kompromisside töötubasid, kuhu on kaasatud poliitika- ja turbeametnikud, et konfliktid (näiteks vahemälu versus auditeeritavus) ilmneksid paberil enne koodi. Hoidke põhjendusrada piisavalt täielik, et vastutav ametnik saaks näidata nõuetekohast hoolsust, ja eelistage selgete väljumisvõimalustega arhitektuure nendele, mis seovad avaliku asutuse ühe tarnijaga kümnendiks.

## Näited

**Idufirma.** Kuue inimesega seemneraha etapis SaaS meeskond hoiab arhitektuuri ühises dokumendis, mitte ametlikus protsessis, kuid kirjutab ikka üles otsused, mida oleks valus tagasi pöörata. Salvestatakse umbes tosin ADR-i (miks Postgres dokumendihoidla asemel, miks modulaarne monoliit teenuste asemel, miks valiti autentimise pakkuja) ja fikseeritakse kaks kvaliteediatribuudi stsenaariumit, mis varastele klientidele tegelikult korda lähevad: „registreerumine lõpeb alla kahe sekundiga“ ja „ükski klient ei saa kunagi lugeda teise üürniku andmeid“. Kui palgatakse seitsmes ja kaheksas insener, lasevad need märkmed uustulnukatel tarnida esimesel nädalal, selle asemel et katkestada kõiki küsimustega, miks asjad on nii, nagu on.

**Suurettevõte.** Rahvusvaheline pank koondab kaksteist piirkondlikku maksesüsteemi ja asutab väikese arhitektuuri gildi. Gild määratleb kaheksa kvaliteediatribuudi stsenaariumit (sealhulgas „töödelda 10 000 tehingut sekundis ilma ühegi kaotatud tehinguta“ ja „taastada piirkond 15 minuti jooksul“), jäädvustab umbes nelikümmend ADR-i ja jõustab sobivusfunktsioone CI-s ([pidev lõimimine](https://en.wikipedia.org/wiki/Continuous_integration)): ükski teenus ei tohi kirjutada teise domeeni andmebaasi, kõik teenustevahelised kutsed peavad olema jälitatud ja iga kriitilise [CVE-ga](https://en.wikipedia.org/wiki/Common_Vulnerabilities_and_Exposures) (levinud haavatavused ja riskid) sõltuvus kukutab ehituse. C4 konteksti- ja konteineridiagrammid saavad iga kavandiülevaatuse ühiseks kaardiks ning meeskondadevahelised lõimimisvaidlused vähenevad järsult.

**Riigisektor.** Riiklik asutus moderniseerib toetuste platvormi ja seadus nõuab andmete asukoha, seitsmeaastase auditeeritavuse ja ligipääsetavuse vastavuse tagamist. Selle arhitektid käsitlevad neid ASR-idena ja kirjutavad arc42 kirjeldusse, mida audiitorid vaatavad otse üle. Korraldatakse kerge ATAM töötuba tarnemeeskondade, turbe ja poliitikaametnikega kahe kandidaatarhitektuuri võrdlemiseks ning avastatakse, et eelistatud kavandi vahemälustrateegia on vastuolus auditeeritavuse nõudega. Selle kompromissi tabamine paberil, enne ainsatki koodirida, säästab kuid ümbertegemist ja annab vastutavale ministrile dokumenteeritud tõendi nõuetekohasest hoolsusest.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Arhitektuuri aluste tasu on valdavalt välditud kulu, mis teeb selle alarahastamise lihtsaks ja vahelejätmise kalliks. Kasutuselevõtu kulu on tagasihoidlik: käputäie kogenud arhitektide aeg, paar töötuba, dokumentatsiooni mall ja veidi CI investeeringut sobivusfunktsioonidesse, tavaliselt väike ühekohaline protsent programmi eelarvest. Kasutusele *võtmata* jätmise kulu saabub hiljem ja lisamaksuga: ümbertegemine, kui spetsifitseerimata kvaliteediatribuut tootmises ebaõnnestub, hädaplatvormivahetus, kui dokumenteerimata sidusus blokeerib nõutud muudatuse, venivad intsidendid, sest keegi ei mõista süsteemi, ja läbikukkunud auditid, mis seiskavad tarne või toovad trahve.

Juhtkonna jaoks raamistage argument valikuvõimaluste ja riski ümber. Head arhitektuuri alused alandavad tulevase muutuse kulu (otsene hoob tarnekiirusele ja omamise kogukulule kümnendipikkuse süsteemi eluea jooksul), vähendavad tõsiste intsidentide sagedust ja kestust ning toodavad dokumentatsiooniraja, mida reguleerijad ja audiitorid nüüd nõuavad. ADR-i harjumus üksi tasub end ära esimesel korral, kui uus juhtkond küsib „miks me selle nii ehitasime?“ ja saab vastuse minutitega, mitte kohtuekspertiisi uurimisega. Pange sellele võimalusel arvud: kaaluge ühe välditud suure ümberarhitekteerimise või ühe välditud läbikukkunud auditi kulu tavade väikese jooksva kulu vastu.

## Antimustrid ja lõksud

- **Elevandiluutorni arhitektuur.** Arhitektid, kes toodavad diagramme, kuid ei puuduta kunagi koodi ega räägi tarnemeeskondadega; nende kavandeid eiratakse või ei saa neid ehitada.
- **Kvaliteediatribuudid omadussõnadena.** „Skaleeritav, turvaline, töökindel“ ilma arvude, stsenaariumide ja seega kontrollimise või vahetamise viisita.
- **Suur eelkavandamine.** Iga detaili kinnitamine enne esimest koodirida, lukustades otsused siis, kui arusaam on nõrgim.
- **Valetav dokumentatsioon.** Diagrammid, mis kirjeldavad eelmise aasta süsteemi; halvemad kui puuduvad, sest eksitavad.
- **CV-põhine kavandamine.** Tehnoloogiate valimine karjääri ehitamiseks, mitte ASR-ide rahuldamiseks.
- **Kullatamine.** Mastaabi, paindlikkuse või üldisuse inseneerimine, mida nõuded ei küsinud, lisades püsivalt kulu ja keerukust.
- **Arhitektuuri kaitsepiirete puudumine.** Headele kavatsustele toetumine sobivusfunktsioonide asemel, et säilitada struktuuri suures meeskonnas.

## Küpsusmudel

- **Tase 1: algatamine.** Arhitektuur on kaudne ja elab inimeste peades. Dokumenteeritud kvaliteediatribuute, ADR-e ega ühiseid diagramme pole. Struktuur avastatakse intsidentide ajal ja iga meeskondadevaheline sõltuvus lepitakse nullist uuesti kokku.
- **Tase 2: arendamine.** Mõned meeskonnad kirjutavad üles raskesti pööratavad otsused ja visandavad võtmediagrammid, kuid praktika on ebajärjekindel: üks rühm peab ADR-e, teine ei pea, kvaliteediatribuute nimetatakse omadussõnadena, mitte mõõdetavate stsenaariumidena, ning dokumentatsioon vananeb projektide vahel.
- **Tase 3: standardimine.** Kvaliteediatribuutide stsenaariumid ja arhitektuuriliselt olulised nõuded on spetsifitseeritud ja prioriseeritud dokumenteeritud organisatsiooniülese standardi järgi. ADR-id on rutiinsed ja hoitud koodi kõrval, C4 ja arc42 dokumentatsiooni hooldatakse ühise malli järgi ning olulistel otsustel nõutakse struktureeritud kompromisside ülevaatust igas meeskonnas.
- **Tase 4: juhtimine.** Arhitektuuri mõõdetakse lähtetasemete suhtes, mitte ei kinnitata. CI sobivusfunktsioonid teatavad selliste omaduste kohta nagu p99 latentsus, kihirikkumised, jälitamata kutsed ja haavatavad sõltuvused; ADR-ide katvust ja dokumentatsiooni värskust jälgitakse mõõdikutena; kompromisside ülevaatused hindavad variante prioriseeritud stsenaariumide vastu ning triiv kokkulepitud lähtetasemetest käivitab määratletud vastuse, mitte üllatuse. Audiitorid saavad toetuda mõõdetud tõenditele, mitte ainult jutustusele.
- **Tase 5: orkestreerimine.** Arhitektuur areneb pidevalt ja kohanevalt kogu organisatsioonis. Sobivusfunktsioonide ja intsidentide andmed toituvad tagasi selle kohta, millised omadused loevad ja kuhu kavandamisvaev läheb; ASR-ide nimekirjad, kvaliteediatribuutide prioriteedid ja kaitsepiirded määratletakse uuesti, kui mandaadid ja risk nihkuvad; ning praktika on lõimitud tarne, turbe ja riskiplaneerimisega, nii et platvorm kohaneb uute nõuetega, selle asemel et nullist uuesti ehitada.

## Arutelumõtted

1. Millised kolm kvaliteediatribuuti on teie kriitilisemas süsteemis tõeliselt läbirääkimatud ja kas suudate igaühe täna sõnastada mõõdetava stsenaariumina?
2. Kuidas otsustate, millal otsus on piisavalt „arhitektuuriliselt oluline“, et väärida ADR-i, mitte lihtsalt teha?
3. Kus tabaksid sobivusfunktsioonid triivi, mida praegune koodiülevaatus ei märka?
4. Kas teie organisatsioon ülearhitekteerib või alaarhitekteerib ja millised tõendid ütlevad, kumb?
5. Kes vastutab arhitektuuri eest meeskondade meeskonna struktuuris ja kuidas väldite nii elevandiluutorne kui ka täielikku anarhiat?
6. Kuidas rekonstrueeriks väline audiitor teie arhitektuuri kavatsuse täna kirja pandu põhjal?

## Põhijäreldused

- Arhitektuur on otsuste kogum, mida on kallis tagasi pöörata; tehke need kompromissid teadlikult ja salvestage need.
- Spetsifitseerige kvaliteediatribuudid mõõdetavate stsenaariumidena ja tuvastage struktuuri kujundavad arhitektuuriliselt olulised nõuded.
- Kavandage järk-järgult ja kaitske võtmelisi arhitektuurilisi omadusi automaatsete sobivusfunktsioonidega.
- Dokumenteerige kergelt, kuid tõepäraselt, kasutades C4 diagramme, arc42 jutustust ja koodi kõrval hoitavaid otsusekohaseid ADR-e.
- Sobitage rangus riskiga: raske analüüs pöördumatutele suure mõjuga otsustele; kerge protsess kõikjal mujal.
- Äriargument on välditud ümbertegemine, lühemad intsidendid, kiirem tulevane muutus ja auditivalmis tõendid.

## Viited ja lisalugemine

- Len Bass, Paul Clements ja Rick Kazman, *Software Architecture in Practice*
- Neal Ford, Rebecca Parsons ja Patrick Kua, *Building Evolutionary Architectures*
- Simon Brown, *Software Architecture for Developers* (ja C4 mudel)
- Mark Richards ja Neal Ford, *Fundamentals of Software Architecture*
- George Fairbanks, *Just Enough Software Architecture: A Risk-Driven Approach*
- Michael Nygard, „Documenting Architecture Decisions“ (ADR-i muster)
- Gernot Starke ja Peter Hruschka, *arc42* dokumentatsiooni mall
- Paul Clements jt, *Evaluating Software Architectures: Methods and Case Studies* (ATAM)
- ISO/IEC 25010, *Systems and software quality models*
