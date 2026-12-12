# 12.1 Slovníček

Tento slovníček definuje pojmy a zkratky používané v celé příručce. Hesla jsou seskupena abecedně podle anglického tvaru. Má-li heslo běžnou zkratku, je uvedena v závorce. Definice jsou záměrně stručné; úplnější výklad najdete v příslušné kapitole.

## A

**[ABAC (Attribute-Based Access Control, řízení přístupu na základě atributů)](https://en.wikipedia.org/wiki/Attribute-based_access_control)**: Autorizační model, který uděluje přístup podle vyhodnocených atributů uživatele, zdroje, akce a prostředí (například útvaru, prověrky, denní doby), ne podle pevných rolí. Nabízí jemné řízení poháněné politikami za cenu vyšší složitosti než RBAC.

**[Přístupnost (accessibility, a11y)](https://en.wikipedia.org/wiki/Computer_accessibility)**: Praxe navrhování a stavby softwaru tak, aby ho lidé s postižením mohli vnímat, chápat, procházet a ovládat. Numeronym „a11y“ zkracuje 11 písmen mezi „a“ a „y“.

**ADR (Architecture Decision Record, záznam architektonického rozhodnutí)**: Krátký verzovaný dokument, který zachycuje jedno významné architektonické nebo technické rozhodnutí, jeho kontext, zvažované možnosti a důsledky. ADR tvoří trvalou a přezkoumatelnou historii toho, proč je systém takový, jaký je.

**Agregát (aggregate)**: V doménově řízeném návrhu shluk doménových objektů, s nimiž se při změnách dat zachází jako s jedinou jednotkou, přičemž jedna entita působí jako kořen agregátu a vynucuje invarianty. Agregáty určují hranice konzistence a transakcí.

**[API (Application Programming Interface, rozhraní pro programování aplikací)](https://en.wikipedia.org/wiki/API)**: Definovaný kontrakt, jehož prostřednictvím jeden software žádá od druhého služby nebo data. Dobře navržená API skrývají implementační detaily a poskytují stabilní verzovaná rozhraní.

**API-first**: Vývojový přístup, v němž se kontrakt API navrhne a odsouhlasí před implementací, aby konzumenti i poskytovatelé mohli pracovat souběžně proti sdílené specifikaci.

**arc42**: Otevřená struktura dokumentace softwarové architektury založená na šabloně, uspořádaná do dvanácti oddílů pokrývajících kontext, omezení, stavební bloky, běhové chování, nasazení a rozhodnutí.

**[ARIA (Accessible Rich Internet Applications)](https://en.wikipedia.org/wiki/WAI-ARIA)**: Specifikace W3C definující role, stavy a vlastnosti, díky nimž jsou dynamické a vlastní webové komponenty srozumitelné asistivním technologiím, jako jsou čtečky obrazovky.

**ASR (Architecturally Significant Requirement, architektonicky významný požadavek)**: Požadavek s měřitelným a dalekosáhlým dopadem na architekturu, například omezení výkonu, dostupnosti, bezpečnosti nebo předpisů. ASR ženou nejzávažnější návrhová rozhodnutí.

**ASVS (Application Security Verification Standard)**: Standard OWASP s odstupňovaným kontrolním seznamem bezpečnostních požadavků a testů pro návrh, stavbu a ověřování bezpečných aplikací.

**[Automatické škálování (autoscaling)](https://en.wikipedia.org/wiki/Autoscaling)**: Automatická úprava počtu běžících výpočetních instancí (nebo jejich velikosti) podle zátěže, takže kapacita sleduje poptávku bez ručního zásahu. Doplňuje, ale nenahrazuje záměrné plánování kapacity.

**[Dostupnost (availability)](https://en.wikipedia.org/wiki/Availability)**: Podíl času, po který je systém provozuschopný a schopný obsluhovat požadavky, často vyjádřený v „devítkách“ (například 99,9 %). Je to základní cíl spolehlivosti zakotvený v SLO a SLA.

## B

**Protitlak (backpressure)**: Mechanismus řízení toku, jímž zatížená komponenta signalizuje producentům nahoře, aby zpomalili, a brání tak neomezeným frontám a kaskádovému selhání. Je ústřední pro spolehlivé streamovací a zprávami řízené systémy.

**[BDD (Behaviour-Driven Development, vývoj řízený chováním)](https://en.wikipedia.org/wiki/Behavior-driven_development)**: Spolupracující praxe, která vyjadřuje požadavky jako konkrétní a lidem čitelné příklady chování (často ve tvaru Given/When/Then), jež zároveň slouží jako automatizované akceptační testy.

**BFF (Backend for Frontend)**: Architektonický vzor, v němž se pro konkrétní frontend nebo typ klienta staví vyhrazená backendová služba, která tvaruje a agreguje data podle potřeb tohoto klienta.

**[BI (Business Intelligence)](https://en.wikipedia.org/wiki/Business_intelligence)**: Nástroje, procesy a praxe pro sběr, integraci a analýzu obchodních dat na podporu reportingu, dashboardů a rozhodování.

**Bezvinný postmortem (blameless postmortem)**: Rozbor incidentu zaměřený na systémové příčiny a učení, ne na individuální vinu, vycházející z toho, že lidé jednají rozumně s ohledem na informace a pobídky, které měli.

**[Blue-green nasazení](https://en.wikipedia.org/wiki/Blue-green_deployment)**: Strategie vydávání se dvěma shodnými produkčními prostředími („modrým“ a „zeleným“), kdy se provoz směruje do jednoho, zatímco se druhé aktualizuje, což umožňuje téměř okamžité přepnutí i návrat.

**[BM25](https://en.wikipedia.org/wiki/Okapi_BM25)**: Široce používaná hodnoticí funkce pro fulltextové vyhledávání, která boduje, jak dobře dokument odpovídá dotazu, pomocí četnosti termínu, inverzní četnosti dokumentů a délky dokumentu. V mnoha vyhledávačích je výchozí lexikální funkcí řazení.

**Ohraničený kontext (bounded context)**: V doménově řízeném návrhu výslovná hranice, uvnitř níž platí konkrétní doménový model a jeho všudypřítomný jazyk konzistentně. Brání míchání pojmů mezi různými částmi velkého systému.

**Mezipaměť sestavení (build cache)**: Úložiště dříve spočítaných výstupů sestavení klíčovaných vstupy, z nichž vznikly, takže se nezměněná práce znovu použije místo opětovného sestavení. Sdílená vzdálená mezipaměť dovoluje celému týmu i jeho CI využívat výsledky jeden druhého.

**[Autobusový faktor (bus factor)](https://en.wikipedia.org/wiki/Bus_factor)**: Počet lidí, o které by projekt musel přijít (obrazně „přejede je autobus“), než uvázne pro nedostatek nezbytných znalostí. Nízký faktor signalizuje soustředěnou nezdokumentovanou odbornost a organizační riziko.

## C

**[Politika vyřazování z mezipaměti (cache eviction policy)](https://en.wikipedia.org/wiki/Cache_replacement_policies)**: Pravidlo, podle nějž mezipaměť při zaplnění rozhoduje, kterou položku odstranit, například nejdéle nepoužitou (LRU) nebo nejméně často používanou (LFU). Politika určuje míru zásahů, a tím hodnotu mezipaměti.

**[Zneplatnění mezipaměti (cache invalidation)](https://en.wikipedia.org/wiki/Cache_invalidation)**: Problém odstranění nebo aktualizace dat v mezipaměti, když se změní zdroj, aby čtenáři neviděli zastaralé hodnoty. Je pověstný jako jeden z nejtěžších problémů informatiky.

**[Nápor na mezipaměť (cache stampede)](https://en.wikipedia.org/wiki/Cache_stampede)**: Způsob selhání, při němž mnoho klientů najednou nenajde v mezipaměti tentýž klíč a všichni zasáhnou zdroj a zahltí ho. Zabrání tomu slučování požadavků a rozložené vypršení platnosti. Říká se mu také „dunící stádo“ (thundering herd).

**Canary vydání**: Technika nasazování, která novou verzi nejprve vystaví malé podmnožině uživatelů nebo provozu, sleduje problémy a při zdravých metrikách postupně rozšiřuje nasazení.

**[CAP teorém](https://en.wikipedia.org/wiki/CAP_theorem)**: Zásada, podle níž distribuované datové úložiště může zaručit nejvýše dvě z vlastností konzistence, dostupnost a tolerance k rozdělení sítě současně; protože se rozdělením nelze vyhnout, návrháři během nich v praxi vyměňují konzistenci za dostupnost.

**[Model C4](https://en.wikipedia.org/wiki/C4_model)**: Lehký přístup k vizualizaci softwarové architektury na čtyřech úrovních abstrakce: kontext systému, kontejnery, komponenty a kód.

**[CD (Continuous Delivery / Continuous Deployment)](https://en.wikipedia.org/wiki/Continuous_delivery)**: Průběžné dodávání (Continuous Delivery) udržuje software ve vydatelném stavu, aby šel kdykoli nasadit po ručním schválení; průběžné nasazování (Continuous Deployment) automaticky vydává každou změnu, která projde pipeline.

**[CDN (Content Delivery Network, síť pro doručování obsahu)](https://en.wikipedia.org/wiki/Content_delivery_network)**: Geograficky rozprostřená síť hraničních serverů, které ukládají do mezipaměti a doručují obsah blízko uživatelům, čímž snižují latenci a odlehčují infrastruktuře zdroje.

**Prompting s řetězcem úvah (chain-of-thought)**: Technika promptování, která jazykový model požádá, aby před konečnou odpovědí prošel mezikroky úvahy, čímž zlepší výkon u vícekrokových úloh za cenu delšího a pomalejšího výstupu.

**[CI (Continuous Integration, průběžná integrace)](https://en.wikipedia.org/wiki/Continuous_integration)**: Praxe častého slučování změn vývojářů do sdílené hlavní větve, přičemž každé sloučení ověřuje automatizované sestavení a sada testů, aby se problémy integrace odhalily brzy.

**[CI/CD](https://en.wikipedia.org/wiki/CI/CD)**: Spojená pipeline průběžné integrace a průběžného dodávání nebo nasazování, která automatizuje sestavení, testování a vydávání softwaru.

**CMMC (Cybersecurity Maturity Model Certification)**: Program Ministerstva obrany USA, který certifikuje vyspělost kybernetické bezpečnosti dodavatelů nakládajících s informacemi o federálních zakázkách a s kontrolovanými neutajovanými informacemi.

**[Soudržnost (cohesion)](https://en.wikipedia.org/wiki/Cohesion_(computer_science))**: Míra, do jaké prvky uvnitř modulu patří k sobě a slouží jedinému dobře vymezenému účelu. Vysoká soudržnost spolu s nízkou provázaností je znakem udržovatelného návrhu.

**Kontextové okno**: Největší množství textu měřené v tokenech, které jazykový model dokáže zvážit najednou, na vstupu i výstupu. Je to vzácný rozpočet, s nímž musí návrh promptů a kontextu hospodařit záměrně.

**[Conwayův zákon](https://en.wikipedia.org/wiki/Conway's_law)**: Pozorování, že struktura systému má sklon zrcadlit komunikační strukturu organizace, která ho staví. „Obrácený Conwayův manévr“ záměrně tvaruje týmy tak, aby vznikla žádaná architektura.

**Core Web Vitals**: Sada uživatelsky orientovaných metrik výkonu webu definovaných Googlem (například Largest Contentful Paint, Interaction to Next Paint a Cumulative Layout Shift), které měří načítání, interaktivitu a vizuální stabilitu.

**[Náklady zpoždění (cost of delay)](https://en.wikipedia.org/wiki/Cost_of_delay)**: Ekonomická cena toho, že něco ještě není hotové, vyjádřená jako ztracená hodnota za jednotku času. Když se vysloví, mění prioritizaci z názorů na aritmetiku a podpírá pravidla řazení, jako je vážený nejkratší úkol napřed.

**[Provázanost (coupling)](https://en.wikipedia.org/wiki/Coupling_(computer_programming))**: Míra vzájemné závislosti mezi moduly nebo službami. Volná provázanost omezuje řetězový účinek změny a je ústředním cílem dobré architektury.

**CQRS (Command Query Responsibility Segregation)**: Vzor oddělující model pro změnu stavu (příkazy) od modelu pro čtení stavu (dotazy), takže každý lze optimalizovat a škálovat samostatně.

**[CVE (Common Vulnerabilities and Exposures)](https://en.wikipedia.org/wiki/Common_Vulnerabilities_and_Exposures)**: Veřejný katalog zveřejněných bezpečnostních zranitelností, z nichž každá má jedinečný identifikátor, takže se nástroje a týmy mohou jednoznačně odkazovat na tutéž chybu.

**CWV**: Viz Core Web Vitals.

## D

**[DAST (Dynamic Application Security Testing)](https://en.wikipedia.org/wiki/Dynamic_application_security_testing)**: Bezpečnostní testování, které zkouší běžící aplikaci zvenčí bez přístupu ke zdrojovému kódu a hledá zranitelnosti, jež se projeví až za běhu.

**Poměr dat a inkoustu (data-ink ratio)**: Zásada Edwarda Tufteho, že graf má většinu inkoustu věnovat samotným datům a málo ozdobám, a odstraňovat mřížky, rámečky a grafickou veteš, která neinformuje.

**[Data mesh](https://en.wikipedia.org/wiki/Data_mesh)**: Decentralizovaná datová architektura a provozní model, které berou data jako produkt vlastněný doménovými týmy, podporovaný samoobslužnou platformní infrastrukturou a federovanou správou.

**[Vizualizace dat](https://en.wikipedia.org/wiki/Data_and_information_visualization)**: Praxe zakódování dat do vizuální podoby (poloha, délka, barva a podobně), aby se vzorce, srovnání a trendy staly vnímatelnými a rozhodnutí lépe informovaná.

**[DDD (Domain-Driven Design, doménově řízený návrh)](https://en.wikipedia.org/wiki/Domain-driven_design)**: Přístup k návrhu softwaru, který staví model kolem obchodní domény a využívá sdílený všudypřítomný jazyk, ohraničené kontexty a stavební bloky jako entity, hodnotové objekty a agregáty.

**Designové tokeny**: Pojmenované, na platformě nezávislé hodnoty (barvy, rozestupy, typografie a podobně), které zakódovávají návrhová rozhodnutí, aby se dala konzistentně sdílet napříč design systémem a více produkty.

**DevEx / DevX (zkušenost vývojáře)**: Celková kvalita každodenní interakce vývojáře s nástroji, platformami a procesy, zahrnující tření, rychlost zpětné vazby a kognitivní zátěž.

**[DevOps](https://en.wikipedia.org/wiki/DevOps)**: Kultura a soubor praxí, které spojují vývoj softwaru a provoz, aby zkrátily dodávací cykly, zvýšily frekvenci nasazení a zlepšily spolehlivost automatizací a sdíleným vlastnictvím.

**DORA (DevOps Research and Assessment)**: Výzkumný program a jeho čtyři široce používané metriky dodávání (frekvence nasazení, doba průchodu změn, míra selhání změn a čas obnovy služby), jimiž se porovnává výkon dodávání softwaru.

**DPIA (Data Protection Impact Assessment, posouzení vlivu na ochranu osobních údajů)**: Strukturované posouzení, které GDPR vyžaduje u vysoce rizikového zpracování a které před pokračováním projektu identifikuje a zmírňuje rizika pro soukromí.

**Odchylka konfigurace (drift)**: Postupné rozcházení skutečného stavu systému s jeho deklarovaným nebo zamýšleným stavem, obvykle kvůli ručním změnám; infrastruktura jako kód a GitOps se ho snaží odhalit a napravit.

**Odchylka modelu (model drift)**: Ve strojovém učení zhoršování výkonu modelu v čase, jak se mění statistické vlastnosti vstupních dat (datový drift) nebo modelovaný vztah (koncepční drift).

**[DR (Disaster Recovery, obnova po havárii)](https://en.wikipedia.org/wiki/Disaster_recovery)**: Strategie, postupy a infrastruktura pro obnovu služby a dat po velké rušivé události, obvykle řízené cíli RTO a RPO.

**[DRY (Don't Repeat Yourself)](https://en.wikipedia.org/wiki/Don't_repeat_yourself)**: Zásada návrhu, že každý kus znalosti má mít jediné autoritativní vyjádření, čímž se omezuje zdvojování a riziko nekonzistentních úprav.

## E

**Provoz východ-západ**: Síťový provoz mezi službami uvnitř systému nebo datového centra, na rozdíl od provozu sever-jih mezi systémem a vnějšími klienty. Provoz východ-západ obvykle řídí service mesh.

**[Edge computing](https://en.wikipedia.org/wiki/Edge_computing)**: Provozování výpočtů a úložiště blízko místa, kde data vznikají nebo se spotřebovávají, ne v centrální lokalitě, aby se snížila latence a nároky na pásmo. Sítě pro doručování obsahu jsou rané a rozšířené formy.

**[Elasticita](https://en.wikipedia.org/wiki/Elasticity_(cloud_computing))**: Schopnost systému automaticky získávat a uvolňovat zdroje podle měnící se poptávky, takže kapacita těsně sleduje zátěž.

**[ELT (Extract, Load, Transform)](https://en.wikipedia.org/wiki/Extract,_load,_transform)**: Vzor integrace dat, který nejprve nahraje syrová data do cílového úložiště a transformuje je až tam, s využitím škály moderních datových skladů a lakehouse.

**[Embedding (vektorová reprezentace)](https://en.wikipedia.org/wiki/Word_embedding)**: Reprezentace textu, obrázků nebo jiných dat jako hustého číselného vektoru umístěného tak, že podobné položky leží blízko sebe. Embeddingy pohánějí sémantické a vektorové vyhledávání a generování rozšířené o vyhledávání.

**[EN 301 549](https://en.wikipedia.org/wiki/EN_301_549)**: Evropská norma stanovující požadavky na přístupnost produktů a služeb ICT, na niž odkazují veřejné zakázky v celé EU a která je sladěna s WCAG.

**Rozpočet chyb (error budget)**: Přípustné množství nespolehlivosti, které SLO v období dovoluje; po jeho vyčerpání dávají týmy práci na spolehlivosti přednost před novými funkcemi. Usmiřuje napětí mezi rychlostí a stabilitou.

**[ETL (Extract, Transform, Load)](https://en.wikipedia.org/wiki/Extract,_transform,_load)**: Vzor integrace dat, který data extrahuje ze zdrojů, transformuje do cílového tvaru a nahraje do cíle, například datového skladu.

**[Akt EU o umělé inteligenci (EU AI Act)](https://en.wikipedia.org/wiki/Artificial_Intelligence_Act)**: Nařízení Evropské unie, které systémy AI třídí podle rizika a ukládá odpovídající povinnosti, některá použití zakazuje a vysoce rizikové systémy přísně reguluje.

**[Konečná konzistence (eventual consistency)](https://en.wikipedia.org/wiki/Eventual_consistency)**: Model konzistence v distribuovaných systémech, v němž se repliky mohou dočasně rozcházet, ale po ustání aktualizací dojdou ke stejnému stavu.

## F

**[Feature flag / feature toggle (přepínač funkce)](https://en.wikipedia.org/wiki/Feature_toggle)**: Mechanismus zapnutí nebo vypnutí funkce za běhu bez opětovného nasazení, používaný k postupnému zavádění, experimentování a provoznímu řízení.

**Úložiště příznaků (feature store)**: Centralizovaný systém pro definování, ukládání a poskytování připravených příznaků strojového učení konzistentně pro trénování i inferenci, který omezuje zdvojování a nesoulad mezi trénováním a provozem.

**[FedRAMP (Federal Risk and Authorization Management Program)](https://en.wikipedia.org/wiki/FedRAMP)**: Program vlády USA, který standardizuje bezpečnostní posouzení, autorizaci a průběžné sledování cloudových služeb používaných federálními úřady.

**Few-shot prompting**: Dodání několika vypracovaných příkladů jazykovému modelu v promptu, aby ukázaly žádanou úlohu a formát výstupu, na rozdíl od zero-shot promptingu, který dává pokyny bez příkladů.

**FinOps**: Disciplína a kulturní praxe, která přináší finanční odpovědnost do proměnlivých cloudových výdajů a dává inženýrství, financím a obchodním týmům sdílené vlastnictví nákladů a hodnoty.

**[FISMA (Federal Information Security Modernization Act)](https://en.wikipedia.org/wiki/Federal_Information_Security_Management_Act)**: Zákon USA, který federálním úřadům ukládá zavést, zdokumentovat a sledovat programy informační bezpečnosti, v praxi převážně podle pokynů NIST.

**Efektivita toku (flow efficiency)**: Podíl celkové doby průchodu, po který se na pracovní položce aktivně pracuje místo čekání, počítaný jako čas přidávající hodnotu dělený celkovou dobou průchodu. U většiny systémů je překvapivě nízká, často pod 15 procent.

**Pravidlo čtyř očí**: Kontrola vyžadující, aby významný úkon přezkoumali nebo schválili alespoň dva lidé, čímž se snižuje riziko chyby nebo zneužití.

**[Fuzz testování (fuzzing)](https://en.wikipedia.org/wiki/Fuzzing)**: Automatizovaná testovací technika, která programu podává poškozené, náhodné nebo nečekané vstupy, aby odhalila pády, bezpečnostní chyby a vady v okrajových případech.

## G

**[GDPR (General Data Protection Regulation, obecné nařízení o ochraně osobních údajů)](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation)**: Nařízení Evropské unie upravující zpracování osobních údajů, které dává jednotlivcům práva a ukládá povinnosti správcům a zpracovatelům s významnými sankcemi za nesoulad.

**GitOps**: Provozní model, který používá Git jako jediný zdroj pravdy pro deklarativní infrastrukturu a aplikace, přičemž automatizace průběžně slaďuje běžící systém s potvrzeným stavem.

**Zlatá stezka / dlážděná cesta (golden path, paved road)**: Dobře podporovaný a názorově vyhraněný výchozí způsob stavby a dodávání softwaru v organizaci, navržený tak, aby bezpečná, souladná a spolehlivá volba byla ta nejsnazší.

**Zlatý záznam (golden record)**: Ve správě kmenových dat jediná sladěná a autoritativní verze obchodní entity (například zákazníka) sestavená z více zdrojových systémů párováním a pravidly přežití.

**[Postupné typování (gradual typing)](https://en.wikipedia.org/wiki/Gradual_typing)**: Přístup typového systému, který dovoluje statickému a dynamickému typování koexistovat v jedné kódové bázi, takže typy lze do dynamicky typovaného programu přidávat postupně. Běžnými příklady jsou typové anotace a volitelné typové kontroly.

**[GraphQL](https://en.wikipedia.org/wiki/GraphQL)**: Dotazovací jazyk a běhové prostředí pro API, které dovoluje klientům jediným voláním žádat přesně potřebná data pomocí silně typovaného schématu.

**[gRPC](https://en.wikipedia.org/wiki/gRPC)**: Výkonný rámec vzdáleného volání procedur s kontraktem na prvním místě, který používá HTTP/2 a obvykle Protocol Buffers pro efektivní komunikaci mezi službami.

## H

**Hermetické sestavení**: Sestavení, které závisí jen na výslovně deklarovaných vstupech a je izolované od hostitelského prostředí, takže kdekoli vytvoří stejný výstup. Hermetičnost je základem reprodukovatelných sestavení a spolehlivého ukládání do mezipaměti.

**[HSM (Hardware Security Module, hardwarový bezpečnostní modul)](https://en.wikipedia.org/wiki/Hardware_security_module)**: Hardwarové zařízení odolné proti manipulaci, které generuje, uchovává a používá kryptografické klíče a poskytuje silnější ochranu klíčů než čistě softwarové přístupy.

**[HIPAA (Health Insurance Portability and Accountability Act)](https://en.wikipedia.org/wiki/Health_Insurance_Portability_and_Accountability_Act)**: Zákon USA, který mimo jiné stanoví požadavky na ochranu chráněných zdravotních informací (PHI) a upravuje jejich užití a zveřejňování.

**Horizontální škálování**: Zvyšování kapacity přidáváním dalších instancí nebo uzlů („škálování do šířky“) místo posilování jediného uzlu. Podpírá většinu velkých odolných architektur.

## I

**[IaC (Infrastructure as Code, infrastruktura jako kód)](https://en.wikipedia.org/wiki/Infrastructure_as_code)**: Praxe definování a zřizování infrastruktury strojově čitelnou verzovanou konfigurací místo ručních postupů, což umožňuje opakovatelnost a recenzi.

**[IAM (Identity and Access Management, správa identit a přístupů)](https://en.wikipedia.org/wiki/Identity_management)**: Rámec politik a technologií zajišťující, že správné identity mají správný přístup ke správným zdrojům ve správný čas.

**IDP / IdP**: „IDP“ obvykle označuje interní vývojářskou platformu (Internal Developer Platform), vrstvu samoobslužných nástrojů abstrahující infrastrukturu pro produktové týmy; „IdP“ označuje poskytovatele identity (Identity Provider), službu, která ověřuje uživatele a vydává tvrzení. Rozlišuje je kontext.

**[Idempotence](https://en.wikipedia.org/wiki/Idempotence)**: Vlastnost, díky níž má vícenásobné provedení operace stejný účinek jako jediné, nezbytná pro bezpečné opakování v distribuovaných systémech a API.

**[i18n (internacionalizace)](https://en.wikipedia.org/wiki/Internationalization_and_localization)**: Navrhování a stavba softwaru tak, aby se dal přizpůsobit různým jazykům, regionům a kulturním zvyklostem bez inženýrských změn. Numeronym zkracuje 18 písmen mezi „i“ a „n“.

**Neměnný artefakt (immutable artefact)**: Výstup sestavení, který se po vytvoření a označení verzí nikdy neupravuje; každá změna dá novou verzi. Neměnnost dělá vydání reprodukovatelnými a dovoluje sestavit jednou a tentýž artefakt povyšovat mezi prostředími.

**InnerSource**: Uplatnění praxí open-source vývoje (transparentnost, sdílené repozitáře a příspěvky napříč týmy) uvnitř jediné organizace.

**Odchylka IaC**: Viz Odchylka konfigurace.

**[Invertovaný index](https://en.wikipedia.org/wiki/Inverted_index)**: Základní datová struktura vyhledávače, která každému termínu přiřazuje seznam dokumentů, jež ho obsahují, takže na dotazy lze odpovídat bez prohledávání každého dokumentu.

**[ISO/IEC 27001](https://en.wikipedia.org/wiki/ISO/IEC_27001)**: Mezinárodní norma stanovující požadavky na systém řízení bezpečnosti informací (ISMS), který poskytuje certifikovatelný rámec pro řízení rizik informační bezpečnosti.

**ISO/IEC 42001**: Mezinárodní norma stanovující požadavky na systém řízení umělé inteligence, která organizacím dává certifikovatelný rámec pro odpovědnou správu vývoje a užívání AI.

## J

**[JWT (JSON Web Token)](https://en.wikipedia.org/wiki/JSON_Web_Token)**: Kompaktní podepsaný (a volitelně šifrovaný) formát tokenu pro přenos tvrzení mezi stranami, běžně pro autentizaci a autorizaci ve webových a API systémech.

## K

**[Kanban](https://en.wikipedia.org/wiki/Kanban_(development))**: Štíhlá metoda řízení práce, která ji zobrazuje na tabuli, omezuje rozpracovanou práci a řídí tok, aby zlepšila propustnost a předvídatelnost.

**[KISS (Keep It Simple, Stupid)](https://en.wikipedia.org/wiki/KISS_principle)**: Zásada návrhu upřednostňující nejjednodušší řešení, které potřebu splní, protože zbytečná složitost zvyšuje náklady a riziko.

**KMS (Key Management Service, služba správy klíčů)**: Systém pro vytváření, ukládání, rotaci a řízení přístupu ke kryptografickým klíčům, často podpořený hardwarovými bezpečnostními moduly.

**[KPI (Key Performance Indicator, klíčový ukazatel výkonnosti)](https://en.wikipedia.org/wiki/Performance_indicator)**: Vyčíslitelná míra používaná ke sledování pokroku ke konkrétnímu obchodnímu nebo provoznímu cíli.

## L

**Lakehouse**: Datová architektura, která spojuje levné a flexibilní úložiště datového jezera se správou, transakcemi a výkonem datového skladu.

**[Doba průchodu (lead time)](https://en.wikipedia.org/wiki/Lead_time)**: Uplynulý čas od vyžádání (nebo potvrzení) změny po její dodání do produkce; základní metrika dodávání DORA.

**[Nejmenší oprávnění (least privilege)](https://en.wikipedia.org/wiki/Principle_of_least_privilege)**: Bezpečnostní zásada udělující každému uživateli, procesu nebo systému jen nejmenší přístup potřebný k jeho funkci, která omezuje škodu z kompromitace nebo chyby.

**[Littleův zákon](https://en.wikipedia.org/wiki/Little's_law)**: Výsledek teorie front, podle něhož se průměrný počet položek ve stabilním systému rovná průměrné míře příchodů krát průměrná doba, kterou v něm každá položka stráví. Spojuje rozpracovanou práci, propustnost a dobu průchodu.

**[LLM (Large Language Model, velký jazykový model)](https://en.wikipedia.org/wiki/Large_language_model)**: Model strojového učení natrénovaný na velmi rozsáhlých textových korpusech k předpovídání a generování jazyka, schopný úloh jako sumarizace, překlad a generování kódu.

**[l10n (lokalizace)](https://en.wikipedia.org/wiki/Language_localisation)**: Přizpůsobení internacionalizovaného softwaru konkrétnímu jazykovému prostředí, včetně překladu, formátování a kulturních zvyklostí. Numeronym zkracuje 10 písmen mezi „l“ a „n“.

## M

**[MDM (Master Data Management, správa kmenových dat)](https://en.wikipedia.org/wiki/Master_data_management)**: Disciplína a nástroje pro vytváření a udržování jediného autoritativního a konzistentního pohledu na klíčové obchodní entity (například zákazníky nebo produkty) napříč systémy.

**MITRE ATT&CK**: Kurátorovaná veřejná znalostní báze skutečných taktik a technik protivníků, široce používaná k plánování cvičení červených týmů, k vedení detekčního inženýrství a k popisu hrozeb sdíleným slovníkem.

**Střední doba obnovy (Mean Time to Recovery, MTTR)**: Průměrná doba potřebná k obnovení služby po selhání; běžná metrika spolehlivosti a řízení incidentů.

**[Mob programming](https://en.wikipedia.org/wiki/Mob_programming)**: Praxe, v níž celý tým pracuje společně na téže úloze u téhož počítače a střídá se v psaní, aby sdílel znalosti a rozhodoval kolektivně.

**[MLOps (Machine Learning Operations)](https://en.wikipedia.org/wiki/MLOps)**: Soubor praxí pro spolehlivé a efektivní nasazování, sledování a údržbu modelů strojového učení v produkci, který rozšiřuje zásady DevOps na životní cyklus ML.

**[Monorepo](https://en.wikipedia.org/wiki/Monorepo)**: Jediný repozitář správy verzí s kódem mnoha projektů nebo celé organizace, který umožňuje sdílené nástroje a atomické změny napříč projekty za cenu specializovaných škálovacích nástrojů.

**mTLS (mutual TLS)**: Konfigurace Transport Layer Security, v níž obě strany předkládají a ověřují certifikáty, takže se navzájem autentizují. Je výchozí pro provoz mezi službami v service mesh a sítích zero-trust. Viz též [vzájemná autentizace](https://en.wikipedia.org/wiki/Mutual_authentication).

**[Mutační testování](https://en.wikipedia.org/wiki/Mutation_testing)**: Technika, která do kódu záměrně vnáší drobné chyby („mutanty“) a zjišťuje, zda je sada testů odhalí, čímž měří její skutečnou účinnost.

## N

**[NDCG (Normalised Discounted Cumulative Gain)](https://en.wikipedia.org/wiki/Discounted_cumulative_gain)**: Metrika kvality řazení, která odměňuje umístění vysoce relevantních výsledků blízko začátku seznamu a normalizuje, aby byla skóre srovnatelná napříč dotazy. Je základem hodnocení relevance vyhledávání.

**[NIST (National Institute of Standards and Technology)](https://en.wikipedia.org/wiki/National_Institute_of_Standards_and_Technology)**: Federální úřad USA, jehož Special Publications a rámce jsou široce citovanými normami pro kybernetickou bezpečnost, soukromí a AI.

**NIST AI RMF (AI Risk Management Framework)**: Dobrovolný rámec NIST pro identifikaci, posouzení a řízení rizik systémů AI v celém jejich životním cyklu, uspořádaný kolem funkcí Govern, Map, Measure a Manage.

**[NIST SP 800-53](https://en.wikipedia.org/wiki/NIST_Special_Publication_800-53)**: Katalog NIST bezpečnostních a soukromoprávních kontrol pro federální informační systémy, široce používaný jako základ i daleko mimo vládu.

**NIST SP 800-171**: Publikace NIST stanovující požadavky na ochranu kontrolovaných neutajovaných informací (CUI) v nefederálních systémech, ústřední pro soulad dodavatelů obrany.

**[NFR (Non-Functional Requirement, nefunkční požadavek)](https://en.wikipedia.org/wiki/Non-functional_requirement)**: Požadavek popisující, jak se má systém chovat (jeho vlastnosti jako výkon, bezpečnost, spolehlivost nebo použitelnost), ne jaké funkce vykonává.

**Provoz sever-jih**: Síťový provoz mezi systémem a jeho vnějšími klienty (do datového centra nebo clusteru a ven), na rozdíl od provozu východ-západ mezi interními službami. Provoz sever-jih obvykle řídí API brána.

## O

**Observabilita**: Míra, do jaké lze vnitřní stav systému odvodit z jeho vnějších výstupů, obvykle dosahovaná telemetrií: metrikami, logy a trasami.

**[OKR (Objectives and Key Results, cíle a klíčové výsledky)](https://en.wikipedia.org/wiki/OKR)**: Rámec stanovování cílů, který páruje kvalitativní cíl s několika měřitelnými klíčovými výsledky, aby organizaci sladil a soustředil.

**OpenTelemetry (OTel)**: Na dodavateli nezávislý otevřený standard a sada nástrojů pro generování, sběr a export telemetrických dat (tras, metrik a logů) ze softwaru.

**OPA (Open Policy Agent)**: Open-source obecný engine politik, který vyhodnocuje politiky (psané v jazyce Rego) k vynucování pravidel autorizace a konfigurace v celém stacku a umožňuje politiku jako kód.

**OSPO (Open Source Program Office)**: Organizační funkce, která koordinuje strategii, správu, soulad a zapojení do komunity v oblasti open source a řídí jak využívání, tak přispívání.

**[OWASP (Open Worldwide Application Security Project)](https://en.wikipedia.org/wiki/OWASP)**: Neziskové společenství, které vytváří široce používané a volně dostupné zdroje o bezpečnosti aplikací, včetně OWASP Top Ten a ASVS.

## P

**[PACELC](https://en.wikipedia.org/wiki/PACELC_theorem)**: Rozšíření CAP teorému: nastane-li rozdělení (Partition), systém vyměňuje dostupnost (Availability) za konzistenci (Consistency), jinak (Else, v normálním provozu) vyměňuje latenci (Latency) za konzistenci.

**[PCI DSS (Payment Card Industry Data Security Standard)](https://en.wikipedia.org/wiki/Payment_Card_Industry_Data_Security_Standard)**: Bezpečnostní norma spravovaná odvětvím platebních karet, která stanoví požadavky na organizace, jež ukládají, zpracovávají nebo přenášejí údaje držitelů karet.

**[Penetrační testování](https://en.wikipedia.org/wiki/Penetration_test)**: Autorizovaný simulovaný útok na systém zkušenými testery, kteří najdou a předvedou zneužitelné zranitelnosti dřív než skuteční útočníci, s výstupem v podobě seřazených a použitelných zjištění.

**[PII (Personally Identifiable Information, osobní identifikační údaje)](https://en.wikipedia.org/wiki/Personal_data)**: Informace, které mohou identifikovat konkrétní osobu, samy nebo ve spojení s jinými daty; nakládání s nimi upravují zákony o soukromí a interní politiky.

**Platformní inženýrství**: Disciplína stavby a provozu interních samoobslužných platforem a zlatých stezek, které snižují kognitivní zátěž a zrychlují produktové týmy.

**POUR**: Čtyři vůdčí zásady pokynů Web Content Accessibility Guidelines: obsah musí být vnímatelný (Perceivable), ovladatelný (Operable), srozumitelný (Understandable) a robustní (Robust).

**Kontrola připravenosti na produkci (production readiness review)**: Strukturovaná kontrola před spuštěním služby nebo převzetím do pohotovosti, která potvrzuje, že splňuje standardy observability, spolehlivosti, bezpečnosti, runbooků a provozní podpory.

**[Prompt engineering (inženýrství promptů)](https://en.wikipedia.org/wiki/Prompt_engineering)**: Praxe navrhování a zpřesňování pokynů, kontextu a příkladů pro jazykový model za účelem spolehlivého a kvalitního výstupu, pojatá jako verzovaná a testovaná inženýrská disciplína, ne pokus a omyl.

**[Prompt injection (vkládání do promptu)](https://en.wikipedia.org/wiki/Prompt_injection)**: Útok, při němž vytvořený vstup přiměje jazykový model ignorovat zamýšlené pokyny a řídit se útočníkovými, obdoba injekčních chyb v éře AI. Je ústředním bezpečnostním rizikem aplikací s LLM.

**Testování založené na vlastnostech (property-based testing)**: Testovací technika, která ověřuje, že vyslovené vlastnosti platí pro mnoho automaticky generovaných vstupů, a nespoléhá jen na ručně vybrané příklady.

**Pull request (PR) / merge request (MR)**: Navržená sada změn předložená k recenzi a diskusi před sloučením do sdílené větve, základní jednotka recenze kódu ve většině pracovních postupů.

**Fialový tým (purple team)**: Spolupracující cvičení, v němž útočné (červené) a obranné (modré) bezpečnostní týmy pracují společně v reálném čase, takže se útoky a detekce, které je mají zachytit, ladí proti sobě.

## Q

**Brána kvality (quality gate)**: Automatizovaný kontrolní bod v pipeline, který je třeba projít (například splněním prahů pokrytí, bezpečnosti nebo výkonu), než změna může pokračovat.

**[Kvórum](https://en.wikipedia.org/wiki/Quorum_(distributed_computing))**: V distribuovaných systémech nejmenší počet uzlů, které se musejí shodnout, aby byla operace (čtení nebo zápis) považována za úspěšnou; slouží k udržení konzistence navzdory selháním.

## R

**[RACI](https://en.wikipedia.org/wiki/Responsibility_assignment_matrix)**: Model přidělování odpovědností, který každého účastníka úkolu nebo rozhodnutí označuje jako odpovědného za provedení (Responsible), nesoucího konečnou odpovědnost (Accountable), konzultovaného (Consulted) nebo informovaného (Informed).

**[RAG (Retrieval-Augmented Generation, generování rozšířené o vyhledávání)](https://en.wikipedia.org/wiki/Retrieval-augmented_generation)**: Technika, která ukotvuje výstup jazykového modelu tím, že nejprve vyhledá relevantní dokumenty nebo data a předá je jako kontext, čímž zlepšuje přesnost a omezuje halucinace.

**[RBAC (Role-Based Access Control, řízení přístupu na základě rolí)](https://en.wikipedia.org/wiki/Role-based_access_control)**: Autorizační model, který přiřazuje oprávnění rolím a role uživatelům, čímž zjednodušuje správu řízením přístupu na úrovni rolí.

**[Červený tým (red team)](https://en.wikipedia.org/wiki/Red_team)**: Skupina, která napodobuje realistického protivníka, často proti celé organizaci a bez varování obránců, aby otestovala detekci a reakci, ne jen vyjmenovala zranitelnosti. Protějškem je modrý (obranný) tým.

**[Referenční data](https://en.wikipedia.org/wiki/Reference_data)**: Řízené, pomalu se měnící číselníky a klasifikace používané ke kategorizaci jiných dat, například kódy zemí, měny a stavové hodnoty. Jejich správa jako sdíleného verzovaného slovníku udržuje systémy konzistentní.

**Rego**: Deklarativní jazyk politik, který Open Policy Agent používá k vyjádření pravidel pro rozhodnutí o autorizaci a konfiguraci.

**[REST (Representational State Transfer)](https://en.wikipedia.org/wiki/REST)**: Architektonický styl síťových aplikací, který používá bezstavové operace přes HTTP na adresovatelných zdrojích, ceněný pro jednoduchost a širokou podporu nástrojů.

**[Reverzní proxy](https://en.wikipedia.org/wiki/Reverse_proxy)**: Server stojící před jednou nebo více backendovými službami, který jim předává požadavky klientů a běžně zajišťuje ukončení TLS, vyrovnávání zátěže, ukládání do mezipaměti a jediný vstupní bod.

**[RFC (Request for Comments)](https://en.wikipedia.org/wiki/Request_for_Comments)**: Písemný návrh rozeslaný k připomínkám před významným technickým rozhodnutím nebo změnou, který podporuje transparentnost a sdílené vlastnictví. (Tento pojem označuje také řadu dokumentů internetových standardů.)

**[ROI (Return on Investment, návratnost investice)](https://en.wikipedia.org/wiki/Return_on_investment)**: Míra hodnoty získané z investice vůči jejím nákladům, používaná ke zdůvodňování a prioritizaci inženýrských a technologických rozhodnutí.

**[RPA (Robotic Process Automation, robotická automatizace procesů)](https://en.wikipedia.org/wiki/Robotic_process_automation)**: Softwaroví „roboti“, kteří automatizují opakované úlohy založené na pravidlech tím, že pracují s existujícími uživatelskými rozhraními a systémy jako člověk.

**RPO (Recovery Point Objective, cílový bod obnovy)**: Nejvyšší přijatelná ztráta dat měřená časem (například „až pět minut“), která určuje, jak často je nutné data chránit.

**RTO (Recovery Time Objective, cílová doba obnovy)**: Nejdelší přijatelná doba obnovení služby po narušení, která vede návrh a investice do obnovy po havárii.

## S

**Saga**: Vzor pro řízení konzistence dat napříč službami v distribuované transakci řazením místních transakcí a prováděním kompenzačních akcí, když některý krok selže.

**[SAFe (Scaled Agile Framework)](https://en.wikipedia.org/wiki/Scaled_agile_framework)**: Rámec pro uplatnění agilních a lean praxí napříč velkými podniky, který koordinuje mnoho týmů; ceněn pro strukturu a kritizován pro možnou těžkopádnost.

**[SAST (Static Application Security Testing)](https://en.wikipedia.org/wiki/Static_application_security_testing)**: Bezpečnostní testování, které analyzuje zdrojový kód, bytecode nebo binární soubory bez jejich spuštění a hledá zranitelnosti v raných fázích vývoje.

**SBOM (Software Bill of Materials, softwarový kusovník)**: Formální strojově čitelný soupis komponent a závislostí softwaru, který slouží k řízení rizik dodavatelského řetězce a zranitelností.

**SCA (Software Composition Analysis)**: Nástroje, které v kódové bázi identifikují open-source komponenty a komponenty třetích stran a upozorňují na známé zranitelnosti a licenční rizika.

**[Scrum](https://en.wikipedia.org/wiki/Scrum_(software_development))**: Agilní rámec, který organizuje práci do iterací pevné délky (sprintů) s definovanými rolemi, událostmi a artefakty, aby dodával přírůstky hodnoty.

**[Section 508](https://en.wikipedia.org/wiki/Section_508_Amendment_to_the_Rehabilitation_Act_of_1973)**: Zákon USA, který federálním úřadům ukládá zpřístupnit své elektronické a informační technologie lidem s postižením, v praxi sladěný s WCAG.

**Sémantické vyhledávání**: Vyhledávání podle významu místo přesných klíčových slov, obvykle porovnáváním embeddingů dotazu a dokumentů. Často se kombinuje s lexikálním vyhledáváním v hybridním přístupu.

**[Service mesh](https://en.wikipedia.org/wiki/Service_mesh)**: Vyhrazená infrastrukturní vrstva, obvykle realizovaná sidecar proxy, která řeší komunikaci mezi službami (vzájemné TLS, opakování, časové limity, přesměrování provozu a observabilitu) mimo aplikační kód.

**Sidecar**: Pomocný proces nebo kontejner nasazený vedle hlavní instance aplikace, který poskytuje podpůrné schopnosti (například proxy service mesh), aniž by se měnila sama aplikace.

**[SIEM (Security Information and Event Management)](https://en.wikipedia.org/wiki/Security_information_and_event_management)**: Systém, který shromažďuje a koreluje bezpečnostní logy a události z celého prostředí, aby umožnil detekci, upozornění a vyšetřování.

**[SLA (Service Level Agreement, dohoda o úrovni služeb)](https://en.wikipedia.org/wiki/Service-level_agreement)**: Formální závazek mezi poskytovatelem služby a zákazníky určující očekávané úrovně služby a důsledky jejich nesplnění.

**SLI (Service Level Indicator, ukazatel úrovně služby)**: Kvantitativní míra některé stránky kvality služby, například latence požadavků nebo chybovosti, která vstupuje do SLO.

**SLO (Service Level Objective, cíl úrovně služby)**: Cílová hodnota nebo rozsah SLI vymezující žádanou úroveň spolehlivosti a tvořící základ rozpočtů chyb.

**SLSA (Supply-chain Levels for Software Artifacts)**: Rámec odstupňovaných bezpečnostních požadavků na zlepšení integrity a původu softwarových artefaktů v procesu sestavení a vydání.

**SOAR (Security Orchestration, Automation, and Response)**: Nástroje a praxe, které automatizují a koordinují bezpečnostní provoz, například playbooky pro třídění a reakci, aby zlepšily rychlost a konzistenci.

**SOC 2 (System and Organisation Controls 2)**: Auditní rámec a zpráva založené na kritériích AICPA Trust Services Criteria, které posuzují kontroly servisní organizace z hlediska bezpečnosti, dostupnosti, integrity zpracování, důvěrnosti a soukromí.

**[SOLID](https://en.wikipedia.org/wiki/SOLID)**: Pět zásad objektově orientovaného návrhu (jediná odpovědnost, otevřenost a uzavřenost, Liskovové substituce, oddělení rozhraní a inverze závislostí), které podporují udržovatelný a pružný kód.

**[SOX (Sarbanes-Oxley Act)](https://en.wikipedia.org/wiki/Sarbanes-Oxley_Act)**: Zákon USA stanovující požadavky na finanční výkaznictví a vnitřní kontroly ve veřejně obchodovaných firmách, s dopady na IT systémy podporující finanční data.

**SPACE**: Rámec pro měření produktivity vývojářů v pěti rozměrech: spokojenost a pohoda, výkon, aktivita, komunikace a spolupráce a efektivita a tok, který varuje před jedinou metrikou.

**[SRE (Site Reliability Engineering, inženýrství spolehlivosti)](https://en.wikipedia.org/wiki/Site_reliability_engineering)**: Disciplína uplatňující přístupy softwarového inženýrství na provoz, která pomocí SLO, rozpočtů chyb a automatizace provozuje spolehlivé systémy ve velkém.

**SSDF (Secure Software Development Framework)**: Rámec NIST (SP 800-218) obecných praxí bezpečného vývoje, zahrnující přípravu organizace, ochranu softwaru, tvorbu dobře zabezpečeného softwaru a reakci na zranitelnosti.

**[Statická analýza](https://en.wikipedia.org/wiki/Static_program_analysis)**: Zkoumání zdrojového kódu, bytecode nebo binárních souborů bez jejich spuštění za účelem nalezení vad, porušení stylu a bezpečnostních chyb, obvykle pomocí linterů, typových kontrol a specializovaných analyzátorů zapojených do editoru a pipeline.

**[STRIDE](https://en.wikipedia.org/wiki/STRIDE_model)**: Taxonomie modelování hrozeb, která je dělí na podvržení identity (Spoofing), manipulaci (Tampering), popření (Repudiation), únik informací (Information disclosure), odepření služby (Denial of service) a povýšení oprávnění (Elevation of privilege).

## T

**[TCO (Total Cost of Ownership, celkové náklady vlastnictví)](https://en.wikipedia.org/wiki/Total_cost_of_ownership)**: Plné náklady systému nebo rozhodnutí za celou dobu života, včetně pořízení, provozu, údržby a konečného vyřazení, ne jen počáteční cena.

**[TDD (Test-Driven Development, vývoj řízený testy)](https://en.wikipedia.org/wiki/Test-driven_development)**: Praxe psaní selhávajícího automatizovaného testu před kódem, který ho splní, a následného refaktorování v krátkých opakovaných cyklech, jež ženou návrh a zajišťují pokrytí.

**[Technický dluh](https://en.wikipedia.org/wiki/Technical_debt)**: Předpokládané budoucí náklady toho, že se dnes zvolí rychlé řešení místo lepšího, které by trvalo déle; musí se řídit záměrně, ne hromadit bezděčně.

**TF-IDF (Term Frequency-Inverse Document Frequency)**: Klasické vážicí schéma, které boduje význam termínu pro dokument podle toho, jak často se v něm objevuje, s protiváhou toho, jak je běžný v celém korpusu. Stojí za velkou částí lexikálního řazení.

**[Teorie omezení (theory of constraints)](https://en.wikipedia.org/wiki/Theory_of_constraints)**: Přístup k řízení, podle něhož propustnost systému v každé chvíli omezuje jediné úzké hrdlo, takže se zlepšování má soustředit na toto omezení, dokud se nepřesune jinam.

**[Modelování hrozeb (threat modelling)](https://en.wikipedia.org/wiki/Threat_model)**: Strukturovaná praxe identifikace, výčtu a prioritizace možných hrozeb pro systém, aby se obrana dala navrhnout včas.

**Dřina (toil)**: V SRE ruční, opakovaná a automatizovatelná provozní práce, která roste lineárně se službou a nepřináší trvalou hodnotu; její omezení uvolňuje kapacitu pro inženýrství.

**Trunk-based development**: Praxe správy zdrojového kódu, v níž vývojáři často integrují malé změny do jediné sdílené větve, čímž omezují dlouhožijící větve a bolest slučování.

**[Odvozování typů (type inference)](https://en.wikipedia.org/wiki/Type_inference)**: Jazyková funkce, která typy výrazů odvozuje automaticky a dává velkou část bezpečnosti statického typování bez nutnosti ručně zapisovat každý typ.

**[Typový systém](https://en.wikipedia.org/wiki/Type_system)**: Soubor pravidel, jimiž jazyk přiřazuje a kontroluje typy, čímž zachytí celé třídy chyb dřív, než se program spustí, a dokumentuje záměr. Typové systémy sahají od dynamických po statické a od slabých po silné.

## U

**Všudypřítomný jazyk (ubiquitous language)**: V doménově řízeném návrhu sdílený a přesný slovník, který důsledně používají vývojáři i doménoví odborníci a který se přímo odráží v kódu a modelech.

**[UAT (User Acceptance Testing, uživatelské akceptační testování)](https://en.wikipedia.org/wiki/Acceptance_testing)**: Testování koncovými uživateli nebo jejich zástupci, které potvrzuje, že systém splňuje obchodní potřeby, než je přijat k vydání.

**[UX / UI (User Experience / User Interface)](https://en.wikipedia.org/wiki/User_experience)**: Uživatelská zkušenost je celková kvalita interakce člověka s produktem; uživatelské rozhraní je konkrétní vizuální a interaktivní plocha, přes kterou interakce probíhá.

## V

**[Hodnotový objekt (value object)](https://en.wikipedia.org/wiki/Value_object)**: V doménově řízeném návrhu neměnný objekt definovaný zcela svými atributy, ne samostatnou identitou, například peněžní částka nebo časové rozmezí.

**[Mapování hodnotového toku](https://en.wikipedia.org/wiki/Value-stream_mapping)**: Technika zakreslení každého kroku od nápadu po dodanou hodnotu, která odlišuje čas přidávající hodnotu od čekání, takže úzká hrdla, předávky a smyčky přepracování jsou viditelné a zlepšitelné.

**[Vektorová databáze](https://en.wikipedia.org/wiki/Vector_database)**: Datové úložiště optimalizované pro indexování a vyhledávání vysocerozměrných embeddingových vektorů podle podobnosti, běžná páteř sémantického vyhledávání a generování rozšířeného o vyhledávání.

**Vertikální škálování**: Zvyšování kapacity posilováním jediného uzlu („škálování nahoru“), které je jednoduché, ale nakonec omezené největším dostupným strojem.

**[VCS (Version Control System, systém správy verzí)](https://en.wikipedia.org/wiki/Version_control)**: Nástroj, například Git, který v čase zaznamenává změny souborů, takže lze procházet historii, udržovat větve a koordinovat práci.

**[Skenování zranitelností](https://en.wikipedia.org/wiki/Vulnerability_scanner)**: Automatizovaná kontrola systémů, kontejnerů nebo kódu proti databázím známých slabin a chybných konfigurací. Je široká a levná a doplňuje hloubku ručního penetračního testování.

## W

**[WCAG (Web Content Accessibility Guidelines)](https://en.wikipedia.org/wiki/Web_Content_Accessibility_Guidelines)**: Soubor mezinárodně uznávaných pokynů W3C pro přístupnost webového obsahu, uspořádaný kolem zásad POUR a úrovní shody A, AA a AAA.

**Wardleyova mapa**: Vizuální strategická technika, která umisťuje schopnosti podle jejich hodnoty pro uživatele a evoluční zralosti, aby informovala rozhodnutí postavit, nebo koupit a investice.

**Limit rozpracované práce (WIP limit)**: Strop počtu položek, které smějí být v dané fázi pracovního postupu současně, základní praxe Kanbanu, která zlepšuje tok odhalováním úzkých hrdel a omezením režie příliš mnoha souběžných prací.

**WSJF (Weighted Shortest Job First, vážený nejkratší úkol napřed)**: Metoda prioritizace, která řadí práci dělením nákladů zpoždění odhadovanou dobou trvání, takže nejdřív se dělají nejkratší, časově nejcitlivější a nejcennější položky.

## X

**[XSS (Cross-Site Scripting)](https://en.wikipedia.org/wiki/Cross-site_scripting)**: Webová zranitelnost, při níž útočník vloží škodlivé skripty, které se spouštějí v prohlížečích jiných uživatelů a mohou krást data nebo převzít relace.

## Y

**[YAGNI (You Aren't Gonna Need It)](https://en.wikipedia.org/wiki/You_aren't_gonna_need_it)**: Zásada radící nestavět funkce na základě spekulace, protože předpokládané potřeby se často nenaplní a přidávají náklady a složitost.

## Z

**[Zero trust](https://en.wikipedia.org/wiki/Zero_trust_security_model)**: Bezpečnostní model, který nepředpokládá žádnou implicitní důvěru podle umístění v síti a každý požadavek na přístup průběžně ověřuje podle identity, zařízení a kontextu podle zásady „nikdy nevěř, vždy ověřuj“.
