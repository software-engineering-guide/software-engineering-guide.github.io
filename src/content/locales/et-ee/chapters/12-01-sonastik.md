# 12.1 Sõnastik

See sõnastik defineerib kogu juhendis kasutatud termineid ja akronüüme. Kirjed on rühmitatud tähestikuliselt (inglise keelse märksõna järgi). Kui kirjel on levinud akronüüm, on see näidatud sulgudes. Definitsioonid on tahtlikult lühikesed; põhjalikumat käsitlust vt vastavast peatükist.

## A

**[ABAC (Attribute-Based Access Control)](https://en.wikipedia.org/wiki/Attribute-based_access_control)**: Autoriseerimismudel, mis annab ligipääsu kasutaja, ressursi, toimingu ja keskkonna hinnatud atribuutide (näiteks osakond, pääsuluba, kellaaeg) alusel, mitte kindlate rollide alusel. See pakub peent, poliitikapõhist kontrolli RBAC-ist suurema keerukuse hinnaga.

**[Accessibility (a11y)](https://en.wikipedia.org/wiki/Computer_accessibility)** (ligipääsetavus): Tarkvara kavandamise ja ehitamise praktika, nii et puuetega inimesed saavad seda tajuda, mõista, selles navigeerida ja sellega suhelda. Numeronüüm „a11y“ lühendab 11 tähte tähtede „a“ ja „y“ vahel.

**ADR (Architecture Decision Record)** (arhitektuuriotsuse kirje): Lühike, versioonitud dokument, mis jäädvustab ühe olulise arhitektuurilise või tehnilise otsuse, selle konteksti, kaalutud variandid ja tagajärjed. ADR-id loovad püsiva, üle vaadatava ajaloo sellest, miks süsteem on selline, nagu ta on.

**Aggregate** (agregaat): Domeenikeskses disainis (DDD) domeeniobjektide klaster, mida andmemuudatuste jaoks käsitletakse ühe üksusena, kus üks olem tegutseb agregaadi juurena ja jõustab invariandid. Agregaadid määratlevad järjepidevuse ja tehingu piirid.

**[API (Application Programming Interface)](https://en.wikipedia.org/wiki/API)** (rakendusliides): Määratletud leping, mille kaudu üks tarkvara taotleb teenuseid või andmeid teiselt. Hästi kavandatud API-d peidavad teostuse üksikasjad ja pakuvad stabiilseid, versioonitud liideseid.

**API-first** (API ees): Arendusviis, kus API leping kavandatakse ja lepitakse kokku enne teostust, et tarbijad ja pakkujad saaksid paralleelselt töötada jagatud spetsifikatsiooni vastu.

**arc42**: Avatud, mallipõhine struktuur tarkvaraarhitektuuri dokumenteerimiseks, korraldatud kaheteistkümneks jaotiseks, mis hõlmavad konteksti, piiranguid, ehitusplokke, käitusaega, juurutust ja otsuseid.

**[ARIA (Accessible Rich Internet Applications)](https://en.wikipedia.org/wiki/WAI-ARIA)**: W3C spetsifikatsioon, mis määratleb rollid, olekud ja omadused, mis muudavad dünaamilised ja kohandatud veebikomponendid abitehnoloogiatele, nagu ekraanilugejad, arusaadavaks.

**ASR (Architecturally Significant Requirement)** (arhitektuuriliselt oluline nõue): Nõue, millel on mõõdetav, kaugeleulatuv mõju arhitektuurile, näiteks jõudluse, käideldavuse, turvalisuse või regulatiivne piirang. ASR-id juhivad kõige tagajärjekamaid disainiotsuseid.

**ASVS (Application Security Verification Standard)**: OWASP standard, mis pakub astmelise kontrollnimekirja turvanõuetest ja testidest turvaliste rakenduste kavandamiseks, ehitamiseks ja verifitseerimiseks.

**[Autoscaling](https://en.wikipedia.org/wiki/Autoscaling)** (automaatne skaleerimine): Töötavate arvutusinstantside arvu (või suuruse) automaatne kohandamine vastavalt koormusele, nii et võimekus järgib nõudlust ilma käsitsi sekkumiseta. See täiendab tahtlikku võimekuse planeerimist, kuid ei asenda seda.

**[Availability](https://en.wikipedia.org/wiki/Availability)** (käideldavus): Aja osakaal, mil süsteem on töökorras ja suudab päringuid teenindada, sageli väljendatud „üheksates“ (näiteks 99,9%). See on põhiline töökindluse siht, mis on kodifitseeritud SLO-des ja SLA-des.

## B

**Backpressure** (vasturõhk): Voo kontrolli mehhanism, kus koormuse all olev komponent annab ülesvoolu tootjatele märku aeglustada, vältides piiramatuid järjekordi ja kaskaadrikkeid. See on keskne usaldusväärsetes voogedastus- ja sõnumipõhistes süsteemides.

**[BDD (Behaviour-Driven Development)](https://en.wikipedia.org/wiki/Behavior-driven_development)** (käitumispõhine arendus): Koostööpraktika, mis väljendab nõuded konkreetsete, inimloetavate käitumisnäidetena (sageli kujul Given/When/Then), mis toimivad ka automatiseeritud vastuvõtutestidena.

**BFF (Backend for Frontend)**: Arhitektuurimuster, kus pühendatud taustateenus ehitatakse konkreetse kasutajaliidese või kliendi tüübi jaoks, kohandades andmete vormimist ja koondamist selle kliendi vajadustele.

**[BI (Business Intelligence)](https://en.wikipedia.org/wiki/Business_intelligence)** (äriluure): Tööriistad, protsessid ja praktikad ärandmete kogumiseks, integreerimiseks ja analüüsimiseks aruandluse, töölaudade ja otsuste toetamiseks.

**Blameless postmortem** (süüdistuseta järelanalüüs): Intsidendi ülevaatus, mis keskendub süsteemsetele põhjustele ja õppimisele, mitte üksikisiku süüle, lähtudes eeldusest, et inimesed tegutsevad mõistlikult nende käsutuses oleva teabe ja stiimulite põhjal.

**[Blue-green deployment](https://en.wikipedia.org/wiki/Blue-green_deployment)** (sinine-roheline juurutus): Väljalaskestrateegia, mis käitab kahte identset tootmiskeskkonda („sinine“ ja „roheline“), suunates liikluse ühele, samal ajal kui teist uuendatakse, võimaldades peaaegu kohest ümberlülitust ja tagasipööramist.

**[BM25](https://en.wikipedia.org/wiki/Okapi_BM25)**: Laialdaselt kasutatav järjestusfunktsioon täistekstotsingus, mis hindab, kui hästi dokument päringule vastab, kasutades terminisagedust, pöördvõrdelist dokumendisagedust ja dokumendi pikkust. See on paljudes otsingumootorites leksikaalse järjestuse vaikeväärtus.

**Bounded context** (piiritletud kontekst): Domeenikeskses disainis selgesõnaline piir, mille sees konkreetne domeenimudel ja selle kõikjalolev keel kehtivad järjepidevalt. See hoiab ära mõistete segiajamise suure süsteemi erinevates osades.

**Build cache** (ehituse vahemälu): Varem arvutatud ehitusväljundite hoidla, mis on võtmestatud neid tootnud sisenditega, nii et muutumatut tööd taaskasutatakse, mitte ei ehitata uuesti. Jagatud kaug-ehitusvahemälu laseb kogu meeskonnal ja selle CI-l üksteise tulemusi taaskasutada.

**[Bus factor](https://en.wikipedia.org/wiki/Bus_factor)** (bussifaktor): Inimeste arv, kes tuleks kaotada (metafooriliselt „bussi alla jääda“), enne kui projekt seiskub olulise teadmise puudumise tõttu. Madal bussifaktor annab märku koondunud, dokumenteerimata asjatundlikkusest ja organisatsioonilisest riskist.

## C

**[Cache eviction policy](https://en.wikipedia.org/wiki/Cache_replacement_policies)** (vahemälu väljatõrjumispoliitika): Reegel, mille alusel vahemälu otsustab, millise kirje eemaldada, kui see on täis, näiteks vähimkasutatud (LRU) või harvimini kasutatud (LFU). Poliitika kujundab tabamusmäära ja sellega vahemälu väärtust.

**[Cache invalidation](https://en.wikipedia.org/wiki/Cache_invalidation)** (vahemälu kehtetuks tunnistamine): Probleem, kuidas vahemälus olevaid andmeid eemaldada või uuendada, kui aluseks olev allikas muutub, et lugejad ei näeks aegunud väärtusi. See on kurikuulsalt üks arvutiteaduse raskemaid probleeme.

**[Cache stampede](https://en.wikipedia.org/wiki/Cache_stampede)** (vahemälu tormijooks): Rikkerežiim, kus paljud kliendid eksivad vahemälus korraga sama võtme peal ja tabavad kõik korraga päritolu, ülekoormates seda. Päringute ühendamine ja sammuline aegumine hoiavad selle ära. Nimetatakse ka thundering herd'iks.

**Canary release** (kanaari väljalase): Juurutustehnika, mis avab uue versiooni esmalt väikesele osale kasutajatest või liiklusest, jälgib probleeme ja laiendab seejärel väljalaset järk-järgult, kui mõõdikud püsivad terved.

**[CAP theorem](https://en.wikipedia.org/wiki/CAP_theorem)** (CAP teoreem): Printsiip, mis väidab, et hajus andmehoidla saab korraga garanteerida kuni kaks kolmest: järjepidevus (Consistency), käideldavus (Availability) ja partitsioonitaluvus (Partition tolerance); kuna partitsioonid on vältimatud, kaaluvad kavandajad nende ajal tegelikult järjepidevust käideldavuse vastu.

**[C4 model](https://en.wikipedia.org/wiki/C4_model)** (C4 mudel): Kerge lähenemine tarkvaraarhitektuuri visualiseerimiseks neljal abstraktsioonitasemel: süsteemi kontekst, konteinerid, komponendid ja kood.

**[CD (Continuous Delivery / Continuous Deployment)](https://en.wikipedia.org/wiki/Continuous_delivery)** (pidev tarne / pidev juurutamine): Pidev tarne hoiab tarkvara väljalaskekõlblikus seisus, nii et seda saab igal ajal käsitsi kinnitusega juurutada; pidev juurutamine laseb automaatselt välja iga muudatuse, mis läbib torustiku.

**[CDN (Content Delivery Network)](https://en.wikipedia.org/wiki/Content_delivery_network)** (sisuedastusvõrk): Geograafiliselt hajutatud servaserverite võrk, mis vahemällu salvestab ja pakub sisu kasutajate lähedal, vähendades latentsust ja koormust päritoluinfrastruktuurilt.

**Chain-of-thought prompting** (mõttekäigu ahela päringustamine): Päringutehnika, mis palub keelemudelil enne lõppvastust läbida vahepealsed arutlussammud, parandades jõudlust mitmeastmeliste probleemide puhul pikema, aeglasema väljundi hinnaga.

**[CI (Continuous Integration)](https://en.wikipedia.org/wiki/Continuous_integration)** (pidev integreerimine): Praktika arendajate muudatuste sage ühendamine jagatud põhiharuga, iga ühendamine valideeritud automatiseeritud ehituse ja testikomplektiga, et integreerimisprobleeme varakult tuvastada.

**[CI/CD](https://en.wikipedia.org/wiki/CI/CD)**: Pideva integreerimise ja pideva tarne/juurutamise ühendatud torustik, mis automatiseerib tarkvara ehitamise, testimise ja väljalaskmise.

**CMMC (Cybersecurity Maturity Model Certification)**: USA kaitseministeeriumi programm, mis sertifitseerib föderaallepingu teavet ja kontrollitud salastamata teavet käsitlevate töövõtjate küberturbe küpsust.

**[Cohesion](https://en.wikipedia.org/wiki/Cohesion_(computer_science))** (ühtekuuluvus): Aste, mil mooduli sees olevad elemendid kuuluvad kokku ja teenivad ühte hästi määratletud eesmärki. Kõrge ühtekuuluvus koos madala seotusega on hooldatava disaini tunnusmärk.

**Context window** (kontekstiaken): Maksimaalne tekstihulk, mõõdetuna žetoonides, mida keelemudel saab korraga arvesse võtta, hõlmates nii selle sisendit kui väljundit. See on napp eelarve, mida päringu- ja kontekstidisain peab tahtlikult haldama.

**[Conway's Law](https://en.wikipedia.org/wiki/Conway's_law)** (Conway seadus): Tähelepanek, et süsteemi struktuur kipub peegeldama seda ehitava organisatsiooni suhtlusstruktuuri. „Pöördvõrdeline Conway manööver“ kujundab meeskondi tahtlikult soovitud arhitektuuri tootmiseks.

**Core Web Vitals**: Google'i määratletud kasutajakesksete veebijõudluse mõõdikute kogum (nagu Largest Contentful Paint, Interaction to Next Paint ja Cumulative Layout Shift), mis mõõdavad laadimist, interaktiivsust ja visuaalset stabiilsust.

**[Cost of delay](https://en.wikipedia.org/wiki/Cost_of_delay)** (viivituse hind): Millegi veel valmis mitteolemise majanduslik kulu, väljendatud ajaühikus kaotatud väärtusena. Selle selgesõnaliseks tegemine muudab prioriseerimise arvamusest aritmeetikaks ja toetab järjestamisreegleid, nagu kaalutud lühima töö esimesena.

**[Coupling](https://en.wikipedia.org/wiki/Coupling_(computer_programming))** (seotus): Moodulite või teenuste vastastikuse sõltuvuse aste. Lõtv seotus piirab muudatuse laineefekti ja on hea arhitektuuri keskne eesmärk.

**CQRS (Command Query Responsibility Segregation)**: Muster, mis eraldab oleku muutmiseks kasutatava mudeli (käsud) oleku lugemiseks kasutatavast mudelist (päringud), lubades mõlemat sõltumatult optimeerida ja skaleerida.

**[CVE (Common Vulnerabilities and Exposures)](https://en.wikipedia.org/wiki/Common_Vulnerabilities_and_Exposures)**: Avalikustatud turvanõrkuste avalik kataloog, kus igale on määratud unikaalne identifikaator, et tööriistad ja meeskonnad saaksid viidata samale veale üheselt.

**CWV**: Vt Core Web Vitals.

## D

**[DAST (Dynamic Application Security Testing)](https://en.wikipedia.org/wiki/Dynamic_application_security_testing)** (dünaamiline rakenduse turvatestimine): Turvatestimine, mis uurib töötavat rakendust väljastpoolt, ilma lähtekoodile ligipääsuta, et leida nõrkusi, mis ilmnevad käitusajal.

**Data-ink ratio** (andme-tindi suhe): Edward Tufte põhimõte, mille kohaselt peaks diagramm kulutama enamiku oma tindist andmetele endile ja vähe kaunistustele, eemaldades ruudustiku, ääred ja diagrammiprahi, mis ei informeeri.

**[Data mesh](https://en.wikipedia.org/wiki/Data_mesh)** (andmevõrgustik): Detsentraliseeritud andmearhitektuur ja tegevusmudel, mis käsitleb andmeid tootena, mida omavad domeenimeeskonnad, toetatuna iseteeninduslikust platvormiinfrastruktuurist ja föderatiivsest valitsemisest.

**[Data visualisation](https://en.wikipedia.org/wiki/Data_and_information_visualization)** (andmete visualiseerimine): Praktika andmete kodeerimiseks visuaalsel kujul (asukoht, pikkus, värv jms), nii et mustrid, võrdlused ja trendid muutuvad tajutavaks ja otsused paremini informeerituks.

**[DDD (Domain-Driven Design)](https://en.wikipedia.org/wiki/Domain-driven_design)** (domeenikeskne disain): Lähenemine tarkvara disainile, mis seab mudeli keskmesse ärivaldkonna, kasutades jagatud kõikjalolevat keelt, piiritletud kontekste ja ehitusplokke, nagu olemid, väärtusobjektid ja agregaadid.

**Design tokens** (disainižetoonid): Nimelised, platvormist sõltumatud väärtused (värvid, vahed, tüpograafia jms), mis kodeerivad disainiotsuseid, et neid saaks järjepidevalt jagada disainisüsteemis ja mitme toote vahel.

**DevEx / DevX (Developer Experience)** (arendajakogemus): Arendaja igapäevase suhtluse üldine kvaliteet tööriistade, platvormide ja protsessidega, hõlmates hõõrdumist, tagasiside kiirust ja kognitiivset koormust.

**[DevOps](https://en.wikipedia.org/wiki/DevOps)**: Kultuur ja praktikate kogum, mis ühendab tarkvaraarenduse ja operatsioonid, et lühendada tarnetsükleid, suurendada juurutuse sagedust ja parandada töökindlust automatiseerimise ja jagatud omandi kaudu.

**DORA (DevOps Research and Assessment)**: Uurimisprogramm ja selle neli laialdaselt kasutatavat tarnemõõdikut (juurutuse sagedus, muudatuste läbimisaeg, muudatuste ebaõnnestumise määr ja teenuse taastamise aeg), mida kasutatakse tarkvaratarne jõudluse võrdlemiseks.

**DPIA (Data Protection Impact Assessment)** (andmekaitse mõjuhinnang): Struktureeritud hindamine, mida nõuab GDPR kõrge riskiga töötlemise puhul, mis tuvastab ja leevendab privaatsusriske enne projekti jätkamist.

**Drift (configuration)** (konfiguratsiooni triiv): Süsteemi tegeliku oleku järkjärguline lahknemine deklareeritud või kavandatud olekust, mida põhjustavad tavaliselt käsitsi muudatused; Infrastructure as Code ja GitOps püüavad seda tuvastada ja parandada.

**Drift (model)** (mudeli triiv): Masinõppes mudeli jõudluse halvenemine aja jooksul, kui sisendandmete statistilised omadused (andmetriiv) või modelleeritav seos (kontseptsioonitriiv) muutuvad.

**[DR (Disaster Recovery)](https://en.wikipedia.org/wiki/Disaster_recovery)** (katastroofijärgne taastamine): Strateegia, protseduurid ja infrastruktuur teenuse ja andmete taastamiseks pärast suurt häirivat sündmust, mida tavaliselt valitsevad RTO ja RPO sihid.

**[DRY (Don't Repeat Yourself)](https://en.wikipedia.org/wiki/Don't_repeat_yourself)** (ära korda ennast): Disainipõhimõte, mis väidab, et igal teadmisel peaks olema üks autoriteetne esitus, vähendades dubleerimist ja ebajärjekindlate uuenduste riski.

## E

**East-west traffic** (ida-lääne liiklus): Võrguliiklus süsteemi või andmekeskuse sees olevate teenuste vahel, erinevalt põhja-lõuna liiklusest süsteemi ja väliste klientide vahel. Teenusevõrk valitseb tavaliselt ida-lääne liiklust.

**[Edge computing](https://en.wikipedia.org/wiki/Edge_computing)** (servaarvutus): Arvutuse ja salvestuse käitamine seal, kus andmeid toodetakse või tarbitakse, mitte keskses asukohas, latentsuse ja ribalaiuse vähendamiseks. Sisuedastusvõrgud on varane, laialt levinud vorm.

**[Elasticity](https://en.wikipedia.org/wiki/Elasticity_(cloud_computing))** (elastsus): Süsteemi võime automaatselt omandada ja vabastada ressursse vastavalt muutuvale nõudlusele, nii et võimekus järgib koormust tihedalt.

**[ELT (Extract, Load, Transform)](https://en.wikipedia.org/wiki/Extract,_load,_transform)**: Andmeintegratsiooni muster, mis laadib toorandmed esmalt sihthoidlasse ja teisendab need seal, ära kasutades kaasaegsete laoandmebaaside ja järvelaoandmebaaside (lakehouse) skaalat.

**[Embedding](https://en.wikipedia.org/wiki/Word_embedding)** (sulbe): Teksti, piltide või muude andmete esitus tiheda numbrilise vektorina, paigutatud nii, et sarnased üksused asuvad lähestikku. Sulbed toidavad semantilist ja vektorotsingut ning otsinguga täiendatud genereerimist.

**[EN 301 549](https://en.wikipedia.org/wiki/EN_301_549)**: Euroopa standard, mis määrab IKT toodete ja teenuste ligipääsetavusnõuded, millele viitab avaliku sektori hange kogu ELis ja mis on joondatud WCAG-ga.

**Error budget** (veaeelarve): SLO poolt perioodi jooksul lubatud ebausaldusväärsuse lubatud hulk; kui see on ammendatud, prioriseerivad meeskonnad töökindlustööd uute funktsioonide ees. See ühitab kiiruse ja stabiilsuse vahelise pinge.

**[ETL (Extract, Transform, Load)](https://en.wikipedia.org/wiki/Extract,_transform,_load)**: Andmeintegratsiooni muster, mis ekstraktib andmed allikatest, teisendab need sihtkujule ja laadib sihtkohta, näiteks laoandmebaasi.

**[EU AI Act](https://en.wikipedia.org/wiki/Artificial_Intelligence_Act)** (ELi tehisintellekti määrus): Euroopa Liidu määrus, mis klassifitseerib tehisintellektisüsteemid riski järgi ja kehtestab vastavad kohustused, keelates teatud kasutusviisid ja reguleerides tugevalt kõrge riskiga süsteeme.

**[Eventual consistency](https://en.wikipedia.org/wiki/Eventual_consistency)** (lõplik järjepidevus): Hajussüsteemide järjepidevusmudel, kus koopiad võivad ajutiselt lahkneda, kuid koonduvad samale olekule, kui uuendused lakkavad levimast.

## F

**[Feature flag / feature toggle](https://en.wikipedia.org/wiki/Feature_toggle)** (funktsioonilipp / funktsioonilüliti): Mehhanism funktsionaalsuse lubamiseks või keelamiseks käitusajal ilma uuesti juurutamata, kasutatakse järkjärguliste väljalaskete, eksperimenteerimise ja operatiivse kontrolli jaoks.

**Feature store** (tunnuste hoidla): Tsentraliseeritud süsteem masinõppe tunnuste määratlemiseks, salvestamiseks ja järjepidevaks teenindamiseks nii treenimisel kui järeldamisel, vähendades dubleerimist ja treenimise/teenindamise erinevust.

**[FedRAMP (Federal Risk and Authorisation Management Program)](https://en.wikipedia.org/wiki/FedRAMP)**: USA valitsuse programm, mis standardiseerib föderaalasutuste kasutatavate pilveteenuste turvahindamise, autoriseerimise ja pideva jälgimise.

**Few-shot prompting** (mõne näite päringustamine): Keelemudelile päringus käputäie läbitöötatud näidete esitamine soovitud ülesande ja väljundivormingu demonstreerimiseks, erinevalt null-näite päringustamisest, mis annab juhised ilma näideteta.

**FinOps**: Distsipliin ja kultuuripraktika, mis toob finantsvastutuse muutuvatele pilvekuludele, andes inseneeria-, rahandus- ja ärimeeskondadele jagatud omandi kulu ja väärtuse üle.

**[FISMA (Federal Information Security Modernisation Act)](https://en.wikipedia.org/wiki/Federal_Information_Security_Management_Act)**: USA seadus, mis nõuab föderaalasutustelt infoturbeprogrammide rakendamist, dokumenteerimist ja jälgimist, mida opereerivad suuresti NIST juhised.

**Flow efficiency** (voo tõhusus): Töö kogu läbimisajast see osa, mille üksus veedab aktiivselt töödeldes, mitte oodates, arvutatuna väärtust lisava aja jagatud kogu läbimisajaga. Enamikus süsteemides on see üllatavalt madal, sageli alla 15 protsendi.

**Four-eyes principle** (nelja silma põhimõte): Kontroll, mis nõuab, et olulise toimingu vaatab üle või kinnitab vähemalt kaks inimest, vähendades vea või väärkäitumise võimalust.

**[Fuzz testing (fuzzing)](https://en.wikipedia.org/wiki/Fuzzing)** (hägustestimine): Automatiseeritud testimistehnika, mis söödab programmile väändunud, juhuslikke või ootamatuid sisendeid, et avastada kokkujooksmisi, turvavigu ja servajuhtumite defekte.

## G

**[GDPR (General Data Protection Regulation)](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation)** (isikuandmete kaitse üldmäärus): Euroopa Liidu määrus, mis reguleerib isikuandmete töötlemist, andes üksikisikutele õigused ja kehtestades kohustused vastutavatele ja volitatud töötlejatele, olulised karistused mittevastavuse eest.

**GitOps**: Tegevusmudel, mis kasutab Gitti ainsa tõeallikana deklaratiivse infrastruktuuri ja rakenduste jaoks, kus automatiseerimine ühitab pidevalt töötava süsteemi kinnitatud olekuga.

**Golden path / paved road** (kuldne tee / sillutatud tee): Hästi toetatud, arvamusega vaikimisi viis tarkvara ehitamiseks ja väljastamiseks organisatsioonis, kavandatud tegema turvalise, vastava ja töökindla valiku kõige lihtsamaks.

**Golden record** (kuldkirje): Peaandmehalduses üksiku, ühitatud, autoriteetse versiooni äriolemist (näiteks klient), mis on koostatud mitmest allikasüsteemist sobitamise ja ellujäämisreeglite abil.

**[Gradual typing](https://en.wikipedia.org/wiki/Gradual_typing)** (järkjärguline tüpiseerimine): Tüübisüsteemi lähenemine, mis lubab staatilisel ja dünaamilisel tüpiseerimisel ühes koodibaasis koos eksisteerida, nii et tüüpe saab dünaamiliselt tüpiseeritud programmile järk-järgult lisada. Tüübivihjed ja valikulised tüübikontrollijad on levinud näited.

**[GraphQL](https://en.wikipedia.org/wiki/GraphQL)**: API-de päringukeel ja käitusaeg, mis laseb klientidel taotleda täpselt vajalikke andmeid ühe väljakutsega, kasutades tugevalt tüpiseeritud skeemi.

**[gRPC](https://en.wikipedia.org/wiki/gRPC)**: Kõrge jõudlusega, lepingut-ees kaugprotseduurikutse raamistik, mis kasutab HTTP/2 ja tavaliselt Protocol Buffers'it tõhusaks teenuste vaheliseks suhtluseks.

## H

**Hermetic build** (hermeetiline ehitus): Ehitus, mis sõltub ainult selgesõnaliselt deklareeritud sisenditest ja on isoleeritud hostkeskkonnast, nii et see toodab sama väljundi kõikjal. Hermeetilisus on reprodutseeritavate ehituste ja töökindla vahemällu salvestamise alus.

**[HSM (Hardware Security Module)](https://en.wikipedia.org/wiki/Hardware_security_module)** (riistvaraline turvamoodul): Rikkekindel riistvaraseade, mis genereerib, salvestab ja kasutab krüptovõtmeid, pakkudes tugevamat võtmekaitset kui ainult tarkvaralised lähenemised.

**[HIPAA (Health Insurance Portability and Accountability Act)](https://en.wikipedia.org/wiki/Health_Insurance_Portability_and_Accountability_Act)**: USA seadus, mis muu hulgas sätestab nõuded kaitstud terviseteabe (PHI) kaitsmiseks ja reguleerib selle kasutamist ja avalikustamist.

**Horizontal scaling** (horisontaalne skaleerimine): Võimekuse suurendamine rohkemate instantside või sõlmede lisamisega („välja skaleerimine“), mitte ühe sõlme võimsamaks muutmisega. See toetab enamikku suuremahulisi, vastupidavaid arhitektuure.

## I

**[IaC (Infrastructure as Code)](https://en.wikipedia.org/wiki/Infrastructure_as_code)** (infrastruktuur koodina): Praktika infrastruktuuri määratlemiseks ja varustamiseks masinloetava, versioonihaldusega konfiguratsiooni kaudu, mitte käsitsi protsesside abil, võimaldades korratavust ja ülevaatust.

**[IAM (Identity and Access Management)](https://en.wikipedia.org/wiki/Identity_management)** (identiteedi- ja ligipääsuhaldus): Poliitikate ja tehnoloogiate raamistik, mis tagab, et õigetel identiteetidel on õige ligipääs õigetele ressurssidele õigel ajal.

**IDP / IdP**: „IDP“ tähistab tavaliselt sisemist arendajaplatvormi (Internal Developer Platform), iseteenindustööriistade kihti, mis abstraheerib infrastruktuuri tootemeeskondade eest; „IdP“ tähistab identiteedipakkujat (Identity Provider), teenust, mis autentib kasutajaid ja väljastab väiteid. Kontekst eristab need kaks.

**[Idempotency](https://en.wikipedia.org/wiki/Idempotence)** (idempotentsus): Omadus, kus toimingu mitmekordne sooritamine annab sama efekti kui ühekordne, mis on oluline turvaliste kordusproovide jaoks hajussüsteemides ja API-des.

**[i18n (Internationalisation)](https://en.wikipedia.org/wiki/Internationalization_and_localization)** (rahvusvahelistamine): Tarkvara kavandamine ja ehitamine nii, et seda saab kohandada erinevate keelte, piirkondade ja kultuurinormidega ilma inseneeria muudatusteta. Numeronüüm lühendab 18 tähte tähtede „i“ ja „n“ vahel.

**Immutable artefact** (muutumatu artefakt): Ehitusväljund, mida pärast tootmist ja versioonimist iial ei muudeta; iga muudatus annab uue versiooni. Muutumatus teeb väljalasked reprodutseeritavaks ja laseb teil ehitada ühe korra ning edutada sama artefakti keskkondade vahel.

**InnerSource**: Avatud lähtekoodiga arendustavade (läbipaistvus, jagatud hoidlad ja meeskondadevaheline panustamine) rakendamine ühe organisatsiooni sees.

**IaC drift**: Vt Drift (configuration).

**[Inverted index](https://en.wikipedia.org/wiki/Inverted_index)** (pöördindeks): Otsingumootori põhiline andmestruktuur, mis seob iga termini dokumentide loendiga, mis seda sisaldavad, nii et päringutele saab vastata ilma iga dokumenti läbi skaneerimata.

**[ISO/IEC 27001](https://en.wikipedia.org/wiki/ISO/IEC_27001)**: Rahvusvaheline standard, mis määrab infoturbehaldussüsteemi (ISMS) nõuded, pakkudes sertifitseeritavat raamistikku infoturberiski haldamiseks.

**ISO/IEC 42001**: Rahvusvaheline standard, mis määrab tehisintellekti juhtimissüsteemi nõuded, andes organisatsioonidele sertifitseeritava raamistiku tehisintellekti arenduse ja kasutuse vastutustundlikuks valitsemiseks.

## J

**[JWT (JSON Web Token)](https://en.wikipedia.org/wiki/JSON_Web_Token)**: Kompaktne, allkirjastatud (ja valikuliselt krüpteeritud) žetooni vorming, mida kasutatakse väidete edastamiseks osapoolte vahel, tavaliselt autentimiseks ja autoriseerimiseks veebi- ja API-süsteemides.

## K

**[Kanban](https://en.wikipedia.org/wiki/Kanban_(development))**: Lean töövoo meetod, mis visualiseerib töö tahvlil, piirab pooleli olevat tööd ja haldab voogu läbilaskevõime ja ennustatavuse parandamiseks.

**[KISS (Keep It Simple, Stupid)](https://en.wikipedia.org/wiki/KISS_principle)** (hoia see lihtne): Disainipõhimõte, mis eelistab kõige lihtsamat lahendust, mis vajaduse täidab, põhjusel, et tarbetu keerukus suurendab kulu ja riski.

**KMS (Key Management Service)** (võtmehaldusteenus): Süsteem krüptovõtmete loomiseks, salvestamiseks, rotatsiooniks ja ligipääsu kontrollimiseks, sageli riistvaraliste turvamoodulite poolt toetatud.

**[KPI (Key Performance Indicator)](https://en.wikipedia.org/wiki/Performance_indicator)** (võtmetulemusnäitaja): Kvantifitseeritav mõõt, mida kasutatakse edenemise jälgimiseks konkreetse äri- või operatiivse eesmärgi suunas.

## L

**Lakehouse** (järvelaoandmebaas): Andmearhitektuur, mis ühendab andmejärve odava, paindliku salvestuse andmelao haldus-, tehingu- ja jõudlusfunktsioonidega.

**[Lead time](https://en.wikipedia.org/wiki/Lead_time)** (läbimisaeg): Kulunud aeg muudatuse taotlemisest (või kinnitamisest) selle tootmisse toimetamiseni; DORA põhiline tarnemõõdik.

**[Least privilege](https://en.wikipedia.org/wiki/Principle_of_least_privilege)** (vähimad õigused): Turvapõhimõte, mis annab igale kasutajale, protsessile või süsteemile ainult minimaalse ligipääsu, mis on vajalik selle funktsiooni täitmiseks, piirates kompromiteerimise või vea kahju.

**[Little's Law](https://en.wikipedia.org/wiki/Little's_law)** (Little'i seadus): Järjekorrateooria tulemus, mis väidab, et üksuste keskmine arv stabiilses süsteemis võrdub keskmise saabumismääraga korrutatud keskmise ajaga, mille iga üksus süsteemis veedab. See seob pooleli oleva töö, läbilaskevõime ja läbimisaja.

**[LLM (Large Language Model)](https://en.wikipedia.org/wiki/Large_language_model)** (suur keelemudel): Masinõppemudel, mis on treenitud väga suurtel tekstikorpustel keele ennustamiseks ja genereerimiseks, suuteline täitma ülesandeid nagu kokkuvõtete tegemine, tõlkimine ja koodi genereerimine.

**[l10n (Localisation)](https://en.wikipedia.org/wiki/Language_localisation)** (lokaliseerimine): Rahvusvahelistatud tarkvara kohandamine konkreetsele lokaadile, sealhulgas tõlge, vormindamine ja kultuurinormid. Numeronüüm lühendab 10 tähte tähtede „l“ ja „n“ vahel.

## M

**[MDM (Master Data Management)](https://en.wikipedia.org/wiki/Master_data_management)** (peaandmehaldus): Distsipliin ja tööriistad põhiliste äriolemite (nagu kliendid või tooted) ühtse, autoriteetse, järjepideva vaate loomiseks ja säilitamiseks süsteemide vahel.

**MITRE ATT&CK**: Kureeritud, avalik teadmistebaas päris vastaste taktikatest ja tehnikatest, mida kasutatakse laialdaselt punase meeskonna harjutuste planeerimiseks, tuvastusinseneeria juhtimiseks ja ohtude kirjeldamiseks jagatud sõnavaraga.

**Mean Time to Recovery (MTTR)** (keskmine taastumisaeg): Keskmine aeg teenuse taastamiseks pärast riket; levinud töökindluse ja intsidendihalduse mõõdik.

**[Mob programming](https://en.wikipedia.org/wiki/Mob_programming)** (kogupoolne programmeerimine): Praktika, kus kogu meeskond töötab koos sama ülesande kallal sama arvuti taga, vahetades, kes kirjutab, et jagada teadmisi ja teha otsuseid kollektiivselt.

**[MLOps (Machine Learning Operations)](https://en.wikipedia.org/wiki/MLOps)**: Praktikate kogum, mis usaldusväärselt ja tõhusalt juurutab, jälgib ja hooldab masinõppemudeleid tootmises, laiendades DevOps põhimõtteid ML elutsüklile.

**[Monorepo](https://en.wikipedia.org/wiki/Monorepo)** (ühtne hoidla): Üks versioonihaldushoidla, mis hoiab paljude projektide või kogu organisatsiooni koodi, võimaldades jagatud tööriistu ja aatomlikke projektideüleseid muudatusi spetsialiseeritud skaleerimistööriistade hinnaga.

**mTLS (mutual TLS)** (vastastikune TLS): Transport Layer Security konfiguratsioon, kus mõlemad pooled esitavad ja kontrollivad sertifikaate, nii et kumbki autendib teist. See on teenusevõrgu ja nullusaldusega võrkude teenuste vahelise liikluse vaikeväärtus. Vt ka [vastastikune autentimine](https://en.wikipedia.org/wiki/Mutual_authentication).

**[Mutation testing](https://en.wikipedia.org/wiki/Mutation_testing)** (mutatsioonitestimine): Tehnika, mis viib koodi tahtlikult väikesi vigu („mutante“), et kontrollida, kas testikomplekt need tuvastab, mõõtes komplekti päris tõhusust.

## N

**[NDCG (Normalised Discounted Cumulative Gain)](https://en.wikipedia.org/wiki/Discounted_cumulative_gain)**: Järjestuse kvaliteedi mõõdik, mis premeerib väga asjakohaste tulemuste paigutamist tulemuste loendi tippu, normaliseeritud nii, et skoorid on päringute vahel võrreldavad. See on otsingu asjakohasuse hindamise põhivahend.

**[NIST (National Institute of Standards and Technology)](https://en.wikipedia.org/wiki/National_Institute_of_Standards_and_Technology)**: USA föderaalamet, mille eriväljaanded ja raamistikud on laialdaselt viidatud standardid küberturbe, privaatsuse ja tehisintellekti jaoks.

**NIST AI RMF (AI Risk Management Framework)**: NIST vabatahtlik raamistik tehisintellektisüsteemidega seotud riskide tuvastamiseks, hindamiseks ja haldamiseks nende elutsükli jooksul, korraldatud funktsioonide Govern, Map, Measure ja Manage ümber.

**[NIST SP 800-53](https://en.wikipedia.org/wiki/NIST_Special_Publication_800-53)**: NIST turva- ja privaatsuskontrollide kataloog föderaalsetele infosüsteemidele, laialdaselt kasutatav lähtetasemena kaugelt väljaspool valitsust.

**NIST SP 800-171**: NIST väljaanne, mis määrab nõuded kontrollitud salastamata teabe (CUI) kaitsmiseks mitte-föderaalsetes süsteemides, kesksel kohal kaitsetöövõtjate vastavuses.

**[NFR (Non-Functional Requirement)](https://en.wikipedia.org/wiki/Non-functional_requirement)** (mittefunktsionaalne nõue): Nõue, mis kirjeldab, kuidas süsteem peaks käituma (selle kvaliteedid, nagu jõudlus, turvalisus, töökindlus või kasutatavus), mitte milliseid funktsioone see täidab.

**North-south traffic** (põhja-lõuna liiklus): Võrguliiklus süsteemi ja selle väliste klientide vahel (andmekeskusest või klastrist sisse ja välja), erinevalt ida-lääne liiklusest sisemiste teenuste vahel. API lüüs valitseb tavaliselt põhja-lõuna liiklust.

## O

**Observability** (jälgitavus): Aste, mil süsteemi sisemist olekut saab selle välisväljunditest järeldada, tavaliselt saavutatud telemeetria kaudu: mõõdikud, logid ja jäljed.

**[OKR (Objectives and Key Results)](https://en.wikipedia.org/wiki/OKR)** (eesmärgid ja võtmetulemused): Eesmärgiseadmise raamistik, mis seob kvalitatiivse eesmärgi mõne mõõdetava võtmetulemusega organisatsiooni joondamiseks ja fokuseerimiseks.

**OpenTelemetry (OTel)**: Müüjaneutraalne, avatud standard ja tööriistakomplekt telemeetriaandmete (jäljed, mõõdikud ja logid) genereerimiseks, kogumiseks ja eksportimiseks tarkvarast.

**OPA (Open Policy Agent)**: Avatud lähtekoodiga üldotstarbeline poliitikamootor, mis hindab poliitikaid (kirjutatud Rego keeles) autoriseerimis- ja konfiguratsioonireeglite jõustamiseks üle kogu pinu, võimaldades poliitikat koodina.

**OSPO (Open Source Program Office)** (avatud lähtekoodi programmikontor): Organisatsiooniline funktsioon, mis koordineerib avatud lähtekoodi strateegiat, valitsemist, vastavust ja kogukonnaga suhtlust, hallates nii tarbimist kui panustamist.

**[OWASP (Open Worldwide Application Security Project)](https://en.wikipedia.org/wiki/OWASP)**: Mittetulunduslik kogukond, mis toodab laialdaselt kasutatavaid, vabalt kättesaadavaid rakenduse turvalisuse ressursse, sealhulgas OWASP Top Ten ja ASVS.

## P

**[PACELC](https://en.wikipedia.org/wiki/PACELC_theorem)**: CAP teoreemi laiendus, mis väidab, et kui on partitsioon (Partition), kaalub süsteem käideldavust (Availability) järjepidevuse (Consistency) vastu, vastasel juhul (Else, tavatöös) kaalub latentsust (Latency) järjepidevuse vastu.

**[PCI DSS (Payment Card Industry Data Security Standard)](https://en.wikipedia.org/wiki/Payment_Card_Industry_Data_Security_Standard)**: Maksekaarditööstuse hallatav turvastandard, mis määrab nõuded organisatsioonidele, kes salvestavad, töötlevad või edastavad kaardiomaniku andmeid.

**[Penetration testing](https://en.wikipedia.org/wiki/Penetration_test)** (läbistustestimine): Volitatud, simuleeritud rünnak süsteemile oskuslike testijate poolt, et leida ja demonstreerida ärakasutatavaid nõrkusi enne päris ründajaid, edastatud prioriseeritud, tegutsemiskõlblike leidudena.

**[PII (Personally Identifiable Information)](https://en.wikipedia.org/wiki/Personal_data)** (isikut tuvastav teave): Teave, mis saab tuvastada konkreetset isikut, kas üksi või koos muude andmetega; selle käsitlemist reguleerivad privaatsusseadused ja sisepoliitika.

**Platform engineering** (platvormiinseneeria): Distsipliin sisemiste iseteenindusplatvormide ja kuldsete teede ehitamiseks ja käitamiseks, mis vähendavad kognitiivset koormust ja kiirendavad tootemeeskondi.

**POUR**: Veebisisu ligipääsetavuse juhiste (WCAG) neli juhtpõhimõtet: sisu peab olema tajutav (Perceivable), käsitsetav (Operable), arusaadav (Understandable) ja töökindel (Robust).

**Production readiness review** (tootmiskõlblikkuse ülevaatus): Struktureeritud kontroll, mis tehakse enne teenuse käivitamist või valveomandi võtmist, kinnitades, et see vastab jälgitavuse, töökindluse, turvalisuse, käsiraamatute ja operatiivtoe standarditele.

**[Prompt engineering](https://en.wikipedia.org/wiki/Prompt_engineering)** (päringuinseneeria): Praktika keelemudelile antavate juhiste, konteksti ja näidete kavandamiseks ja täpsustamiseks, et saada usaldusväärset, kõrge kvaliteediga väljundit, käsitletuna versioonitud, testitud inseneeriadistsipliinina, mitte katse-eksituse meetodina.

**[Prompt injection](https://en.wikipedia.org/wiki/Prompt_injection)** (päringusüst): Rünnak, kus väljamõeldud sisend paneb keelemudeli ignoreerima oma kavandatud juhiseid ja järgima ründaja omasid, süstimisvigade tehisintellektiajastu analoog. See on LLM-rakenduste keskne turvarisk.

**Property-based testing** (omadusepõhine testimine): Testimistehnika, mis kontrollib, et väljendatud omadused kehtivad paljude automaatselt genereeritud sisendite puhul, mitte ei tugine ainult käsitsi valitud näidetele.

**Pull request (PR) / merge request (MR)** (tõmbepäring / ühendamispäring): Kavandatud muudatuste kogum, mis esitatakse ülevaatamiseks ja aruteluks enne jagatud harusse ühendamist, enamikus töövoogudes koodiülevaatuse põhiühik.

**Purple team** (lilla meeskond): Koostööharjutus, kus ründav (punane) ja kaitsev (sinine) turvameeskond töötavad reaalajas koos, nii et rünnakuid ja neid tabama mõeldud tuvastusi häälestatakse üksteise vastu.

## Q

**Quality gate** (kvaliteediväärav): Automatiseeritud kontrollpunkt torustikus, mis tuleb läbida (näiteks katvuse, turvalisuse või jõudluse lävendite täitmine), enne kui muudatus saab edasi liikuda.

**[Quorum](https://en.wikipedia.org/wiki/Quorum_(distributed_computing))** (kvoorum): Hajussüsteemides minimaalne sõlmede arv, mis peavad nõustuma, et toimingut (nagu lugemist või kirjutamist) peetaks edukaks, kasutatakse järjepidevuse säilitamiseks rikete kiuste.

## R

**[RACI](https://en.wikipedia.org/wiki/Responsibility_assignment_matrix)**: Vastutuse määramise mudel, mis märgistab iga osaleja ülesandes või otsuses kui täitja (Responsible), vastutaja (Accountable), konsulteeritav (Consulted) või teavitatav (Informed).

**[RAG (Retrieval-Augmented Generation)](https://en.wikipedia.org/wiki/Retrieval-augmented_generation)** (otsinguga täiendatud genereerimine): Tehnika, mis kinnitab keelemudeli väljundi, hankides esmalt asjakohased dokumendid või andmed ja esitades need kontekstina, parandades täpsust ja vähendades hallutsinatsioone.

**[RBAC (Role-Based Access Control)](https://en.wikipedia.org/wiki/Role-based_access_control)** (rollipõhine ligipääsukontroll): Autoriseerimismudel, mis määrab õigused rollidele ja rollid kasutajatele, lihtsustades haldust ligipääsu haldamisega rolli tasandil.

**[Red team](https://en.wikipedia.org/wiki/Red_team)** (punane meeskond): Rühm, mis emuleerib realistlikku vastast, sageli kogu organisatsiooni vastu ja kaitsjaid hoiatamata, et testida tuvastust ja reageerimist, mitte pelgalt loetleda nõrkusi. Vrd sinine (kaitsev) meeskond.

**[Reference data](https://en.wikipedia.org/wiki/Reference_data)** (viiteandmed): Kontrollitud, aeglaselt muutuvad koodiloendid ja klassifikatsioonid, mida kasutatakse muude andmete kategoriseerimiseks, nagu riigikoodid, valuutad ja olekuväärtused. Nende valitsemine jagatud, versioonitud sõnavarana hoiab süsteemid järjepidevana.

**Rego**: Deklaratiivne poliitikakeel, mida Open Policy Agent kasutab autoriseerimis- ja konfiguratsiooniotsuste reeglite väljendamiseks.

**[REST (Representational State Transfer)](https://en.wikipedia.org/wiki/REST)**: Arhitektuuristiil võrgurakendustele, mis kasutab olekuta toiminguid HTTP kaudu adresseeritavatel ressurssidel, hinnatud lihtsuse ja laia tööriistatoe pärast.

**[Reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy)** (pöördvahendaja): Server, mis asub ühe või mitme taustateenuse ees ja edastab neile kliendipäringuid, pakkudes tavaliselt TLS-i lõpetamist, koormuse jaotamist, vahemällu salvestamist ja ühte sisenemispunkti.

**[RFC (Request for Comments)](https://en.wikipedia.org/wiki/Request_for_Comments)** (kommentaaride taotlus): Kirjalik ettepanek, mida levitatakse tagasisideks enne olulist tehnilist otsust või muudatust, edendades läbipaistvust ja jagatud omandit. (Termin tähistab ka Interneti-standardite dokumendisarja.)

**[ROI (Return on Investment)](https://en.wikipedia.org/wiki/Return_on_investment)** (investeeringutulu): Investeeringust saadud väärtuse mõõt selle kulu suhtes, kasutatakse inseneeria- ja tehnoloogiaotsuste õigustamiseks ja prioriseerimiseks.

**[RPA (Robotic Process Automation)](https://en.wikipedia.org/wiki/Robotic_process_automation)** (robotprotsesside automatiseerimine): Tarkvara „robotid“, mis automatiseerivad korduvaid, reeglipõhiseid ülesandeid, suheldes olemasolevate kasutajaliideste ja süsteemidega nii, nagu seda teeks inimene.

**RPO (Recovery Point Objective)** (taastepunkti eesmärk): Maksimaalne vastuvõetav andmekao hulk, mõõdetud ajas (näiteks „kuni viis minutit“), mis määrab, kui sageli andmeid tuleb kaitsta.

**RTO (Recovery Time Objective)** (taasteaja eesmärk): Maksimaalne vastuvõetav kestus teenuse taastamiseks pärast häiret, mis juhib katastroofijärgse taastamise disaini ja investeeringuid.

## S

**Saga**: Muster andmete järjepidevuse haldamiseks teenuste vahel hajustehingus, järjestades lokaalsed tehingud ja väljastades kompenseerivaid toiminguid, kui samm ebaõnnestub.

**[SAFe (Scaled Agile Framework)](https://en.wikipedia.org/wiki/Scaled_agile_framework)**: Raamistik agiilsete ja lean-praktikate rakendamiseks suurtes ettevõtetes, koordineerides paljusid meeskondi; hinnatud struktuuri pärast ja kritiseeritud võimaliku raskepärasuse pärast.

**[SAST (Static Application Security Testing)](https://en.wikipedia.org/wiki/Static_application_security_testing)** (staatiline rakenduse turvatestimine): Turvatestimine, mis analüüsib lähtekoodi, baitkoodi või binaarfaile neid käivitamata, et leida nõrkusi arenduse varases etapis.

**SBOM (Software Bill of Materials)** (tarkvara komponentide nimekiri): Ametlik, masinloetav tarkvara komponentide ja sõltuvuste inventar, mida kasutatakse tarneahela ja haavatavuse riski haldamiseks.

**SCA (Software Composition Analysis)** (tarkvara koosseisu analüüs): Tööriistad, mis tuvastavad koodibaasis avatud lähtekoodiga ja kolmanda osapoole komponendid ning märgivad teadaolevad nõrkused ja litsentsiriskid.

**[Scrum](https://en.wikipedia.org/wiki/Scrum_(software_development))**: Agiilne raamistik, mis korraldab töö kindla pikkusega iteratsioonideks (sprindid) määratletud rollide, sündmuste ja artefaktidega väärtuse inkrementide tarnimiseks.

**[Section 508](https://en.wikipedia.org/wiki/Section_508_Amendment_to_the_Rehabilitation_Act_of_1973)**: USA seadus, mis nõuab föderaalasutustelt oma elektroonilise ja infotehnoloogia ligipääsetavaks tegemist puuetega inimestele, praktikas joondatud WCAG-ga.

**Semantic search** (semantiline otsing): Otsing, mis sobitab tähenduse, mitte täpsete märksõnade alusel, tavaliselt võrreldes päringu ja dokumentide sulbi. Seda kombineeritakse sageli leksikaalse otsinguga hübriidlähenemises.

**[Service mesh](https://en.wikipedia.org/wiki/Service_mesh)** (teenusevõrk): Pühendatud infrastruktuurikiht, mis on tavaliselt teostatud sidecar-vahendajatega, mis käsitleb teenuste vahelise suhtluse küsimusi, nagu vastastikune TLS, kordusproovid, ajalõpud, liikluse suunamine ja jälgitavus, hoides need rakenduskoodist väljas.

**Sidecar**: Abiprotsess või konteiner, mis on juurutatud põhirakenduse instantsi kõrvale toetavate võimete (nagu teenusevõrgu vahendaja) pakkumiseks rakendust ennast muutmata.

**[SIEM (Security Information and Event Management)](https://en.wikipedia.org/wiki/Security_information_and_event_management)**: Süsteem, mis koondab ja korreleerib turvalogisid ja sündmusi üle keskkonna, võimaldades tuvastust, häirestamist ja uurimist.

**[SLA (Service Level Agreement)](https://en.wikipedia.org/wiki/Service-level_agreement)** (teenusetaseme leping): Ametlik kohustus teenusepakkuja ja tema klientide vahel, mis määrab oodatud teenusetasemed ja nende täitmata jätmise tagajärjed.

**SLI (Service Level Indicator)** (teenusetaseme indikaator): Teenuse kvaliteedi mingi aspekti kvantitatiivne mõõt, nagu päringu latentsus või veamäär, mis toidab SLO-sid.

**SLO (Service Level Objective)** (teenusetaseme eesmärk): SLI sihtväärtus või -vahemik, mis määrab soovitud töökindluse taseme, moodustades veaeelarvete aluse.

**SLSA (Supply-chain Levels for Software Artifacts)**: Astmeliste turvanõuete raamistik tarkvaraartefaktide terviklikkuse ja päritolu parandamiseks läbi ehitus- ja väljalaskeprotsessi.

**SOAR (Security Orchestration, Automation, and Response)**: Tööriistad ja praktikad, mis automatiseerivad ja koordineerivad turvaoperatsioone, nagu sorteerimis- ja reageerimiskäsiraamatud, kiiruse ja järjepidevuse parandamiseks.

**SOC 2 (System and Organisation Controls 2)**: Audiitorraamistik ja aruanne, mis põhineb AICPA Trust Services Criteria'l, mis hindab teenuseorganisatsiooni kontrolle turvalisuse, käideldavuse, töötlemise terviklikkuse, konfidentsiaalsuse ja privaatsuse osas.

**[SOLID](https://en.wikipedia.org/wiki/SOLID)**: Viis objektorienteeritud disainipõhimõtet (Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation ja Dependency Inversion), mis edendavad hooldatavat, paindlikku koodi.

**[SOX (Sarbanes-Oxley Act)](https://en.wikipedia.org/wiki/Sarbanes-Oxley_Act)**: USA seadus, mis kehtestab nõuded avalike ettevõtete finantsaruandlusele ja sisekontrollidele, millel on tagajärjed finantsandmeid toetavatele IT-süsteemidele.

**SPACE**: Raamistik arendajate tootlikkuse mõõtmiseks viies mõõtmes: rahulolu ja heaolu (Satisfaction and well-being), jõudlus (Performance), tegevus (Activity), suhtlus ja koostöö (Communication and collaboration) ning tõhusus ja voog (Efficiency and flow), hoiatades ühe mõõdikuga mõõtmise eest.

**[SRE (Site Reliability Engineering)](https://en.wikipedia.org/wiki/Site_reliability_engineering)** (saidi usaldusväärsuse inseneeria): Distsipliin, mis rakendab tarkvarainseneeria lähenemisi operatsioonidele, kasutades SLO-sid, veaeelarveid ja automatiseerimist töökindlate süsteemide käitamiseks suures mahus.

**SSDF (Secure Software Development Framework)**: NIST raamistik (SP 800-218) kõrgetasemelistest turvalise arenduse praktikatest, hõlmates organisatsiooni ettevalmistamist, tarkvara kaitsmist, hästi turvatud tarkvara tootmist ja nõrkustele reageerimist.

**[Static analysis](https://en.wikipedia.org/wiki/Static_program_analysis)** (staatiline analüüs): Lähtekoodi, baitkoodi või binaarfailide uurimine neid käivitamata, et leida defekte, stiilirikkumisi ja turvavigu, tavaliselt lintrite, tüübikontrollijate ja pühendatud analüsaatorite kaudu, mis on ühendatud redaktorisse ja torustikku.

**[STRIDE](https://en.wikipedia.org/wiki/STRIDE_model)**: Ohumodelleerimise taksonoomia, mis kategoriseerib ohud kui võltsimine (Spoofing), rikkumine (Tampering), eitamine (Repudiation), teabe avalikustamine (Information disclosure), teenusetõrge (Denial of service) ja õiguste tõstmine (Elevation of privilege).

## T

**[TCO (Total Cost of Ownership)](https://en.wikipedia.org/wiki/Total_cost_of_ownership)** (omamise kogukulu): Süsteemi või otsuse täielik eluaegne kulu, sealhulgas soetamine, käitamine, hooldus ja lõpuks pensionile saatmine, mitte ainult algne hind.

**[TDD (Test-Driven Development)](https://en.wikipedia.org/wiki/Test-driven_development)** (testijuhitud arendus): Praktika kirjutada ebaõnnestuv automatiseeritud test enne koodi, mis selle läbib, seejärel refaktoreerida, lühikestes korduvates tsüklites disaini juhtimiseks ja katvuse tagamiseks.

**[Technical debt](https://en.wikipedia.org/wiki/Technical_debt)** (tehniline võlg): Kaudne tulevane kulu, mis tuleneb praegu kiirustava lahenduse valimisest parema asemel, mis võtaks kauem aega, ja mida tuleb tahtlikult hallata, mitte alateadlikult koguda.

**TF-IDF (Term Frequency-Inverse Document Frequency)**: Klassikaline kaalumisskeem, mis hindab termini tähtsust dokumendile selle esinemissageduse järgi seal, korrigeerituna selle tavalisusega kogu korpuses. See on paljude leksikaalse otsingu järjestuste aluseks.

**[Theory of constraints](https://en.wikipedia.org/wiki/Theory_of_constraints)** (piirangute teooria): Juhtimislähenemine, mis väidab, et süsteemi läbilaskevõimet piirab igal ajal üks kitsaskoht, seega peaksid parendusjõupingutused keskenduma sellele piirangule, kuni see mujale liigub.

**[Threat modelling](https://en.wikipedia.org/wiki/Threat_model)** (ohumodelleerimine): Struktureeritud praktika süsteemi võimalike ohtude tuvastamiseks, loetlemiseks ja prioriseerimiseks, et kaitsemehhanisme saaks varakult kavandada.

**Toil** (tüütu töö): SRE-s käsitsi, korduv, automatiseeritav operatiivtöö, mis skaleerub teenusega lineaarselt ja ei paku püsivat väärtust; selle vähendamine vabastab võimekuse inseneeriaks.

**Trunk-based development** (tüvepõhine arendus): Lähtekoodihalduse praktika, kus arendajad integreerivad väikseid muudatusi sageli ühte jagatud harusse, minimeerides pikaealisi harusid ja ühendamisvalu.

**[Type inference](https://en.wikipedia.org/wiki/Type_inference)** (tüübiuletus): Keelefunktsioon, mis tuletab avaldiste tüübid automaatselt, andes suure osa staatilise tüpiseerimise ohutusest ilma nõudmata iga tüüpi käsitsi kirja panna.

**[Type system](https://en.wikipedia.org/wiki/Type_system)** (tüübisüsteem): Reeglite kogum, mida keel kasutab tüüpide määramiseks ja kontrollimiseks, tabades terveid veaklasse enne programmi käivitamist ja dokumenteerides kavatsust. Tüübisüsteemid ulatuvad dünaamilisest staatiliseni ja nõrgast tugevani.

## U

**Ubiquitous language** (kõikjalolev keel): Domeenikeskses disainis jagatud, täpne sõnavara, mida arendajad ja valdkonna eksperdid järjepidevalt kasutavad ja mis kajastub otse koodis ja mudelites.

**[UAT (User Acceptance Testing)](https://en.wikipedia.org/wiki/Acceptance_testing)** (kasutaja vastuvõtutestimine): Lõppkasutajate või nende esindajate sooritatav testimine, mis kinnitab, et süsteem vastab ärivajadustele enne väljalaskeks vastuvõtmist.

**[UX / UI (User Experience / User Interface)](https://en.wikipedia.org/wiki/User_experience)** (kasutajakogemus / kasutajaliides): Kasutajakogemus on inimese suhtluse üldine kvaliteet tootega; kasutajaliides on konkreetne visuaalne ja interaktiivne pind, mille kaudu see suhtlus toimub.

## V

**[Value object](https://en.wikipedia.org/wiki/Value_object)** (väärtusobjekt): Domeenikeskses disainis muutumatu objekt, mis on täielikult määratletud oma atribuutidega, mitte eraldiseisva identiteediga, näiteks rahasumma või kuupäevavahemik.

**[Value stream mapping](https://en.wikipedia.org/wiki/Value-stream_mapping)** (väärtusvoo kaardistamine): Tehnika iga sammu joonistamiseks ideest toimetatud väärtuseni, eristades väärtust lisavat aega ooteajast, nii et kitsaskohad, üleandmised ja ümbertöötlemise tsüklid muutuvad nähtavaks ja parendatavaks.

**[Vector database](https://en.wikipedia.org/wiki/Vector_database)** (vektorandmebaas): Andmehoidla, mis on optimeeritud kõrgdimensiooniliste sulbevektorite indekseerimiseks ja otsimiseks sarnasuse alusel, semantilise otsingu ja otsinguga täiendatud genereerimise levinud selgroog.

**Vertical scaling** (vertikaalne skaleerimine): Võimekuse suurendamine ühe sõlme võimsamaks muutmisega („üles skaleerimine“), mis on lihtne, kuid lõpuks piiratud suurima saadaoleva masinaga.

**[VCS (Version Control System)](https://en.wikipedia.org/wiki/Version_control)** (versioonihaldussüsteem): Tööriist, nagu Git, mis salvestab failide muudatusi aja jooksul, et ajalugu saaks üle vaadata, harusid hooldada ja tööd koordineerida.

**[Vulnerability scanning](https://en.wikipedia.org/wiki/Vulnerability_scanner)** (haavatavuste skannimine): Süsteemide, konteinerite või koodi automatiseeritud kontroll teadaolevate nõrkuste ja valekonfiguratsioonide andmebaaside vastu. See on lai ja odav ning täiendab käsitsi läbistustestimise sügavust.

## W

**[WCAG (Web Content Accessibility Guidelines)](https://en.wikipedia.org/wiki/Web_Content_Accessibility_Guidelines)**: W3C rahvusvaheliselt tunnustatud juhiste kogum, korraldatud POUR põhimõtete ja vastavustasemete A, AA ja AAA ümber, veebisisu ligipääsetavaks tegemiseks.

**Wardley map** (Wardley kaart): Visuaalne strateegiatehnika, mis paigutab võimekused nende kasutajatele väärtuse ja evolutsioonilise küpsuse järgi, et teavitada ehita/osta ja investeerimisotsuseid.

**Work in progress (WIP) limit** (pooleli oleva töö piirang): Piirang, mitu üksust võib korraga töövoo antud etapis olla, Kanbani põhipraktika, mis parandab voogu, paljastades kitsaskohti ja piirates liigse paralleeltöö lisakulu.

**WSJF (Weighted Shortest Job First)** (kaalutud lühim töö esimesena): Prioriseerimismeetod, mis järjestab töö, jagades selle viivituse hinna hinnangulise kestusega, nii et lühimad, kõige ajatundlikumad, kõrgeima väärtusega üksused tehakse esimesena.

## X

**[XSS (Cross-Site Scripting)](https://en.wikipedia.org/wiki/Cross-site_scripting)** (saidiülene skriptimine): Veebinõrkus, kus ründaja süstib pahatahtlikke skripte, mis käivituvad teiste kasutajate brauserites, potentsiaalselt varastades andmeid või kaaperdades seansse.

## Y

**[YAGNI (You Aren't Gonna Need It)](https://en.wikipedia.org/wiki/You_aren't_gonna_need_it)** (sa ei hakka seda vajama): Põhimõte, mis soovitab mitte ehitada funktsionaalsust spekulatsiooni põhjal, põhjusel, et ennustatud vajadused ei realiseeru sageli ja lisavad kulu ja keerukust.

## Z

**[Zero trust](https://en.wikipedia.org/wiki/Zero_trust_security_model)** (nullusaldus): Turvamudel, mis eeldab, et võrgu asukohal põhinevat kaudset usaldust pole, ja kontrollib pidevalt iga ligipääsupäringut identiteedi, seadme ja konteksti vastu, järgides maksiimi „ära kunagi usalda, alati kontrolli“.
