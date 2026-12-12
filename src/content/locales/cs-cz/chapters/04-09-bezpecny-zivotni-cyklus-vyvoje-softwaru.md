# 4.9 Bezpečný životní cyklus vývoje softwaru

## Přehled a motivace

Většina bezpečnostních vad není exotická. Jsou to obyčejné chyby: chybějící autorizační kontrola, vstup, kterému se věřilo, závislost, kterou nikdo neaktualizoval, tajemství vložené do konfiguračního souboru. Drahými je dělá to, kdy jsou zachyceny. Chyba nalezená při psaní požadavku stojí rozhovor. Tatáž chyba nalezená penetračním testem týden před spuštěním stojí horečnaté shánění a nalezená v produkci stojí incident, oznámení a ztrátu důvěry. Bezpečný životní cyklus vývoje softwaru (SSDLC) je disciplína, jak tyto chyby zachycovat brzy a průběžně tím, že se bezpečnost zabuduje do každé fáze plánování, návrhu, stavby, revize, dodávání i provozu softwaru, místo aby se na konec přišrouboval bezpečnostní test.

Tato kapitola je procesní páteří části 4. Váže dohromady aplikační obranu z kapitoly 4.2 (jak psát kód odolný proti útoku) a provozní disciplínu z kapitoly 4.4 (jak odhalit a reagovat, když je obrana zkoušena), dědí svůj způsob myšlení z kapitoly 4.1 (základy a kultura bezpečnosti) a vytváří důkazy, které kapitola 4.6 (soulad a správa) promění v auditní artefakty. Kde se tyto kapitoly zabývají co a proč, tato se zabývá kdy a jak: ve kterém bodě vašeho dodávacího toku patří každá kontrola, kdo ji vlastní a jakou bránu střeží.

Pro velké týmy je výnosem páka. Když stovky inženýrů rozhodují samostatně, kolik bezpečnosti udělají, vaši skutečnou expozici určuje nejslabší článek. Definovaný životní cyklus dělá z bezpečné cesty cestu výchozí, takže průměrný inženýr dodá rozumně bezpečný software bez hrdinství. U podniků tato konzistence snižuje cenu každého auditu a integrace. U státu, kde si občané nemohou zvolit jiného poskytovatele svých daňových údajů nebo údajů o dávkách, je zdokumentovaný životní cyklus často zákonnou podmínkou provozu a rámce v této kapitole se na tuto povinnost mapují.

## Klíčové zásady

- Posouvejte bezpečnost doleva: chyby nalézejte a opravujte v nejlevnější fázi, což je vždy ta nejranější.
- Udělejte z bezpečnosti vlastnost pipeline, ne člověka: brány automatizujte, aby byla bezpečná cesta snadná.
- Každé fázi dejte vlastníka a bránu, od požadavků po provoz, s jasnými podmínkami průchodu.
- Řiďte riziko, ne zaškrtávací políčka: chyby, na kterých záleží, prioritizujte podle zneužitelnosti a dopadu a upřednostňujte mnoho malých průběžných kontrol před jedním pomalým auditem na konci cyklu.
- Se závislostmi a sestavovacími systémy zacházejte jako se součástí plochy útoku, protože útočníci to dělají.
- Program měřte, protože životní cyklus, který neumíte změřit, je životní cyklus, který neumíte zlepšit.

## Doporučení

### Posuňte bezpečnost doleva napříč celým životním cyklem

[Testování posunuté doleva](https://en.wikipedia.org/wiki/Shift-left_testing) znamená přesouvat ověřování dříve v dodávacím toku, k okamžiku, kdy se rozhoduje, spíše než k okamžiku před vydáním. Uplatněno na bezpečnost přerámuje cíl: bezpečnost netestujete dovnitř na konci, navrhujete a stavíte ji od začátku a pak průběžně ověřujete. Ekonomika je strohá. Požadavek přepsaný na plánovacím sezení je téměř zdarma; chyba návrhu předělaná, když už existuje kód, stojí dny; zranitelnost záplatovaná v produkci stojí incident. Posun doleva má ale způsob selhání: nahrnout na vývojáře hromadu bezpečnostních nástrojů a prohlásit to za hotové. Udělaný dobře, páruje každou ranou kontrolu s podporou, jak na ni reagovat, takže nález dorazí s kontextem, návrhem opravy a vlastníkem.

### Pište bezpečnostní požadavky a scénáře zneužití

Bezpečnost začíná před jakýmkoli kódem, v tom, jak práci rámujete. Vedle funkčních požadavků, které říkají, co má systém dělat, pište bezpečnostní požadavky, které říkají, co nikdy dělat nesmí a co musí zaručit: která data jsou citlivá, kdo je oprávněn, co se musí logovat, které regulace platí. Uživatelské příběhy pak doplňte o scénáře zneužití (abuse a misuse cases): krátké příběhy o tom, jak by se nepřátelský aktér pokusil porazit každou funkci. Kde uživatelský příběh říká „zákazník obnovuje své heslo“, scénář zneužití se ptá „útočník obnovuje heslo někoho jiného“ a tato otázka vede ke skutečnému požadavku na omezení rychlosti, vypršení tokenu a ověření. To vyplaví celé třídy chyb, dokud jsou ještě slovy na obrazovce. Scénáře zneužití držte připnuté k příběhu, aby putovaly do návrhu, revize a definice hotového.

### Do návrhu vložte bránu modelování hrozeb

[Modelování hrozeb](https://en.wikipedia.org/wiki/Threat_model) je strukturovaná praxe zkoumání návrhu, abyste našli, co by se mohlo pokazit, dřív, než ho postavíte: identifikace aktiv, zmapování toků dat přes hranice důvěry, vyjmenování hrozeb a rozhodnutí o zmírněních. Je to bezpečnostní činnost s největší pákou, protože pracuje s návrhem, dokud je jeho změna levná. Udělejte z ní lehkou bránu pro každou funkci, která se dotýká autentizace, citlivých dat, peněz nebo nové hranice důvěry, a projděte kategorie hrozeb jako falšování identity, neoprávněná úprava, popírání, prozrazení informací, odepření služby a eskalace oprávnění, kontrolní seznam známý pod zkratkou STRIDE. Obřad udržujte přiměřený: hodinové sezení s tabulí, diagramem toků dat a scénáři zneužití zachytí většinu toho, co by formální dokument. Zaznamenejte nalezené hrozby, zvolená zmírnění a vědomě přijatá rizika; tento záznam se stává důkazem fáze návrhu pro kapitolu 4.6 a výchozí mapou bezpečného návrhu z kapitoly 4.2. Navažte ho na významné změny návrhu, jinak zchátrá v dokument napsaný jednou a nikdy neotevřený.

### Přijměte standardy bezpečného programování a bezpečné výchozí hodnoty

Dejte inženýrům konkrétní standard bezpečného programování pro každý jazyk a framework, který používáte: jak parametrizovat dotazy, jak kódovat výstup, jak validovat vstup, jak zacházet s tajemstvími, kterou kryptografickou knihovnu volat a kterou nikdy ručně nepsat. Spárujte ho se stavebními prvky bezpečnými ve výchozím stavu: sdílenými knihovnami, které z bezpečné volby dělají výchozí a z nebezpečné těžkou, takže inženýr dostane kódování výstupu nebo parametrizované dotazy zadarmo, ne díky tomu, že si vzpomene. Nejlepší standard je ten, který vynucují vaše nástroje, takže porušení neprojdou kontrolou, místo aby závisela na tom, zda si jich revidující všimne. Kurátorujte ho proti známému katalogu slabin, abyste pokryli třídy, které skutečně způsobují průniky, a prořezávejte pravidla, která vytvářejí víc šumu než hodnoty.

### Udělejte bezpečnost v revizi kódu výslovnou

Revize kódu (kapitola 2.5) je přirozená bezpečnostní brána, protože druhý člověk čtoucí změnu má dobré postavení všimnout si chybějící autorizační kontroly nebo důvěřovaného vstupu. Bezpečnostní rozměr udělejte výslovným, ne doufejte, že si revidující vzpomenou: do šablony revize přidejte krátký bezpečnostní kontrolní seznam zaměřený na rizikové oblasti práce se vstupy, autorizace, tajemství, kryptografie a změn závislostí. Změny citlivého kódu, například autentizačních nebo platebních cest, směrujte na revidující s bezpečnostní hloubkou a tyto cesty označte, aby směrování bylo automatické. Automatické kontroly spouštějte před lidskou revizí, aby revidující věnovali pozornost logice a záměru návrhu (tomu kontextovému a novému), ne nálezům na úrovni lintu, které nástroj už zachytil.

### Správnou automatizovanou bránu umístěte do správného bodu pipeline

Do vaší pipeline kontinuální integrace a dodávání (kapitola 8.1) patří několik kategorií bezpečnostních nástrojů a vědět, kam se každý hodí, brání tomu, abyste od jednoho čekali práci druhého. [Statické testování bezpečnosti aplikací](https://en.wikipedia.org/wiki/Static_application_security_testing) (SAST) analyzuje zdrojový kód bez jeho spuštění a při každém commitu zachytává chyby jako injekci a nebezpečné použití API. Analýza složení softwaru (SCA) prověřuje závislosti třetích stran a open source na známé zranitelnosti a licenční problémy, a je pipeline ramenem správy závislostí a dodavatelského řetězce z kapitoly 2.18. Skenování tajemství hledá omylem commitnuté přihlašovací údaje, tokeny a klíče a patří jak k commitu (přes pre-commit hook), tak do pipeline jako záchytná síť. Skenování infrastruktury jako kódu (IaC) kontroluje vaše manifesty Terraform, CloudFormation nebo Kubernetes na nebezpečnou konfiguraci a zachytí otevřené úložiště, dokud je to ještě diff.

[Dynamické testování bezpečnosti aplikací](https://en.wikipedia.org/wiki/Dynamic_application_security_testing) (DAST) prověřuje běžící aplikaci zvenčí jako útočník zkoušející koncové body a hodí se později proti nasazenému testovacímu nebo stagingovému prostředí. Interaktivní testování bezpečnosti aplikací (IAST) instrumentuje běžící aplikaci, aby ji během funkčních testů pozorovalo zevnitř, spojuje statický vhled s dynamickým pokrytím a snižuje falešné poplachy. Pravidlo: SAST, SCA, skenování tajemství a IaC hlídají sestavení; DAST a IAST ověřují běžící systém. Každý nalaďte tak, aby selhal na tom, na čem záleží, a na zbytek jen varoval, protože brána, která volá na vlka, je brána, kterou týmy vypnou.

### Začleňte do dodávacích týmů bezpečnostní ambasadory

Centrální bezpečnostní tým nemůže zrevidovat každou změnu od stovek inženýrů a bezpečnostní funkce, která působí jako vzdálený vrátný, se stává úzkým hrdlem, které týmy obcházejí. Model bezpečnostních ambasadorů to řeší tím, že do každého dodávacího týmu začlení inženýra s bezpečnostním smýšlením: ne specialistu na plný úvazek, ale vývojáře, který dostane dodatečné školení, přímou linku na centrální tým a výslovný čas zvedat bezpečnostní laťku v místě. Ambasadoři vedou sezení modelování hrozeb, kurátorují standard programování pro svůj zásobník, třídí nálezy nástrojů a překládají centrální politiku do reality svého týmu, čímž škálují dosah centrálního týmu bez lineárního růstu jeho počtu lidí. Investujte do ambasadorů komunitu praxe, uznání a skutečné hodiny, jinak role zchátrá ve jméno v organizačním schématu.

### Program ukotvěte v zavedeném rámci

Životní cyklus nemusíte vymýšlet od nuly, protože vyspělé rámce zakódovávají desítky let učení a dávají auditorům sdílený slovník. [Microsoft Security Development Lifecycle](https://en.wikipedia.org/wiki/Microsoft_Security_Development_Lifecycle) (SDL) je model založený na praktikách, zrozený z vlastních tvrdých lekcí Microsoftu, který předepisuje konkrétní činnosti pro každou fázi. OWASP SAMM (Software Assurance Maturity Model) a BSIMM (Building Security In Maturity Model) jsou hodnoticí modely: SAMM je předpisový a dává cíl vyspělosti, k němuž stavět, zatímco BSIMM je popisný a říká, co skutečně dělá velký vzorek reálných firem, abyste se mohli srovnat. NIST Secure Software Development Framework (SSDF), vydaný jako Special Publication 800-218, je stručná sada praktik zaměřených na výsledky, o kterou se stále víc opírají požadavky americké vlády na softwarový dodavatelský řetězec. Jeden si vyberte jako páteř, místo abyste všechny čtyři míchali do zmatku. Rámec je mapa, ne území: přijměte praktiky odpovídající vašemu riziku a zaznamenejte, které jste zavedli, protože právě ten záznam potřebují kapitola 4.6 a kapitola 10.2 (rizika, audit a záruky).

### Zahrňte bezpečnost do definice hotového a nápravu veďte na SLA

Brána drží, jen když je součástí toho, co znamená „hotovo“. Rozšiřte definici hotového vašeho týmu tak, aby změna nebyla dokončená, dokud nejsou splněny její bezpečnostní podmínky: žádné neřešené nálezy skeneru vysoké závažnosti, aktualizovaný model hrozeb, pokud se změnil návrh, řádně spravovaná tajemství a závislosti bez známých kritických zranitelností. Tím se z bezpečnosti stává rutinní akceptační kritérium, ne zvláštní událost. Pro nálezy, které proklouznou do produkce, provozujte proces správy zranitelností s výslovnými dohodami o úrovni služeb (SLA) pro nápravu: maximální dobou opravy podle závažnosti, takže kritická chyba se měří ve dnech a nízká v delším sledovaném okně. Prioritizujte podle skutečného rizika, kombinujte skóre závažnosti se zneužitelností a expozicí, abyste opravili zneužitelnou chybu dostupnou z internetu dřív než teoretickou za třemi firewally. Každý nález sledujte až do uzavření v jednom systému a stáří hlaste jako jakoukoli jinou provozní metriku. SLA, které nikdo neměří, je přání.

### Chraňte integritu dodavatelského řetězce od konce ke konci

Útočníci stále častěji necílí na váš kód, ale na cestu, kterou putuje: kompromitovanou závislost, otrávený krok sestavení, nepodepsaný artefakt podstrčený při přenosu. To je [útok na dodavatelský řetězec](https://en.wikipedia.org/wiki/Supply_chain_attack) a obrana proti němu se dotýká několika fází. Vytvářejte soupis softwarových komponent (SBOM), abyste přesně věděli, co je v každém vydání. Připínejte a ověřujte závislosti a stahujte je přes řízený vnitřní registr, ne přímo z veřejného internetu. Zpevněte samotný sestavovací systém, protože sestavovací server s širokými oprávněními je cíl vysoké hodnoty, a vytvářejte podepsané, ověřitelné artefakty s provenance, aby si konzument mohl potvrdit, že to, co provozuje, je to, co jste postavili. Tyto styčné body souvisejí s disciplínou závislostí z kapitoly 2.18 a povinnostmi záruk z kapitoly 10.2. Se svou pipeline sestavení a vydávání zacházejte jako s produkční infrastrukturou, protože průnik v ní kompromituje všechno navazující naráz.

### Program měřte a výsledky vracejte zpět

Zlepšujete to, co měříte. Sledujte předstihové ukazatele, které řeknou, zda životní cyklus funguje: pokrytí významných změn modely hrozeb, procento pipelines se zapnutými očekávanými branami, střední dobu nápravy podle závažnosti, míru uniklých vad (chyby nalezené v produkci, které měla zachytit brána) a míry falešných poplachů, které předpovídají, zda týmy nástroji dál věří. Výsledky vracejte zpět: uniklé vady ladí brány, hlučné nástroje se ladí nebo nahrazují a opakující se třídy chyb pohánějí nové bezpečné výchozí hodnoty a školení. Životní cyklus bez měření sklouzne do obřadnosti.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Brány posunuté doleva v pipeline | Nejlevnější opravy; rychlá, průběžná zpětná vazba | Bez ladění rozrůstání nástrojů a únava z upozornění |
| Brána modelování hrozeb v návrhu | Zachytí chyby návrhu, dokud je oprava levná | Vyžaduje dovednost a čas; bez revizí chátrá |
| Bezpečnostní ambasadoři v týmech | Škáluje bezpečnost; místní vlastnictví a kontext | Zředí se, je-li podfinancovaný nebo neuznaný |
| Centrální bezpečnostní vrátný | Konzistentní laťka; jasná odpovědnost | Stává se úzkým hrdlem, které týmy obcházejí |
| Program ukotvený v rámci (SDL, SAMM, SSDF) | Ověřené praktiky; slovník připravený pro audit | Riziko obřadnosti; slepé napodobování bez úsudku |
| Přísná SLA nápravy | Ohraničená expozice; měřitelná odpovědnost | Obcházení a zaškrtávání, je-li závažnost špatně hodnocena |
| Blokující brány (selhání sestavení) | Silná záruka, že nic špatného neodejde | Zastaví dodávky při falešných poplaších; tlak na obcházení |

Ústředním napětím je mezi důsledností a plynulostí. Vtlačíte-li do pipeline málo, chyby uniknou tam, kde jsou drahé; vtlačíte-li příliš a bez ladění, buď dodávky zablokujete šumem, nebo naučíte týmy proklikávat varování, dokud brány neznamenají nic. Vyřešte to nemilosrdným laděním a sladěním síly každé brány s rizikem, které hlídá: sestavení blokujte na uniklém přihlašovacím údaji nebo známé kritické zranitelnosti, ale u stylového nálezu nízké závažnosti jen varujte. Když je tření, které tým pociťuje, úměrné nebezpečí, zůstává bezpečná cesta cestou nejmenšího odporu.

## Otázky k diskusi s týmem

1. **Ve kterých fázích se bezpečnost v našem dodávacím toku skutečně děje a kde jen předstírá?** Většina organizací zjistí, že se jejich skutečné bezpečnostní úsilí shlukuje na konci, ve skenu před vydáním nebo ročním penetračním testu, zatímco fáze požadavků, návrhu a revize bezpečnost zmiňují jen přáním. Zmapujte poctivě současný tok fázi po fázi a vyznačte, kde má bezpečnostní činnost skutečného vlastníka a skutečnou bránu a kde je to slogan. Přineste nedávnou funkci a dohledejte, jaká bezpečnostní práce se s ní skutečně děla od prvního požadavku po nasazení. Nalezené mezery jsou váš backlog posunu doleva a fáze, které jsou samý slogan bez brány, jsou místa, kudy chyby tiše vstupují do produktu.

2. **Když skener nahlásí nález, co se stane dál a dokážeme to prokázat?** Hodnota každé brány v této kapitole žije nebo umírá v pracovním postupu poté, co se nález objeví. Projděte skutečný příklad: nástroj SAST nebo SCA něco označí a pak kdo je informován, jak se posuzuje závažnost a zneužitelnost, jaké je SLA, kde se to sleduje a jak víte, že to bylo opraveno, ne odloženo? Mnoho týmů má působivé nástroje a žádnou odpověď, takže se jejich nálezy kupí ve frontě, kterou se všichni naučili ignorovat. Neumíte-li za minulé čtvrtletí předložit seznam nálezů a dobu jejich nápravy podle závažnosti, máte zvyk skenovat, ne program správy zranitelností, a tento rozdíl zkouší jak auditor, tak útočník.

3. **Který jediný rámec kotví náš program a umí každý tým říct, co pro jeho práci znamená „bezpečně hotovo“?** Bez sdílené páteře si každý tým vymýšlí vlastní definici dost bezpečného a skutečný stav organizace se stane průměrem stovky soukromých úsudků. Společně rozhodněte, který zavedený rámec (Microsoft SDL, OWASP SAMM, BSIMM nebo NIST SSDF) je vaší referencí, a pak zkontrolujte, zda tato volba dosáhla na zem: umí dodávací tým odříkat bezpečnostní podmínky ve své definici hotového a ukázat na bránu, která každou vynucuje? Porovnejte definici hotového tří různých týmů. Shoda znamená, že životní cyklus je skutečný; rozbíhavost znamená, že máte rámec na slidu a improvizaci v pipelines.

4. **Které nálezy blokují sestavení, které jen varují a kdo rozhodl, kudy ta čára vede?** Síla každé brány je politická volba a chyba v obou směrech je drahá: blokujete-li na šumu, týmy se pod tlakem dodávek naučí brány obcházet nebo vypínat; varujete-li na všem, kritické proklouznou nepřečtené. Pro velkou organizaci je nebezpečím odklon, kdy si každý tým potichu přeladí vlastní prahy, dokud „pipeline je zelená“ neznamená v každé skupině něco jiného a vaše skutečná expozice je z centra nepoznatelná. Přineste současnou politiku průchodu a selhání u každého nástroje, míru falešných poplachů, kterou týmy skutečně zažívají, a nedávný příklad nálezu, který byl přepsán, a proč. V podnikovém a státním prostředí přidejte, kdo má pravomoc přijmout riziko a kde se toto přijetí zaznamenává, protože neblokovaná kritická chyba bez jmenovaného vlastníka a písemného zdůvodnění je přesně ta mezera, kterou auditor vytkne a útočník najde.

5. **Jsou naši bezpečnostní ambasadoři skutečnou schopností, nebo jménem v organizačním schématu, a jaká je poctivá cena toho, aby byli skuteční?** Model ambasadorů je způsob, jak malý centrální tým dosáhne na stovky inženýrů, ale selhává tiše: role se přidělí, žádné hodiny nejsou chráněny, školení nepřijde a do čtvrtletí je to titul, podle něhož nikdo nejedná. Protichůdným tahem je vždy tlak dodávek, protože bezpečnostní hodiny ambasadora se obětují jako první, když hrozí termín, takže otázkou je, zda vedení tento čas skutečně ohradilo, nebo si ho jen přálo. Přineste seznam jmenovaných ambasadorů, hodiny, které minulé čtvrtletí skutečně strávili bezpečnostní prací, školení a komunitní podporu, kterou dostávají, a sezení modelování hrozeb, která vedli. Pro velký podnik nebo státní úřad rozprostřený přes mnoho týmů a dlouhověkých systémů je tato schopnost to, co drží životní cyklus naživu mezi audity, proto berte jeho podfinancování jako rozhodnutí nechat program chátrat, ne jako opomenutí.

6. **Kdyby dnes odpoledne v široce používané závislosti vyplavala kritická zranitelnost, jak rychle bychom našli každou dotčenou službu a prokázali, že jsme ji opravili?** Expozice dodavatelského řetězce je způsob selhání, který z jedné chyby výše v řetězci udělá incident napříč organizací, a odpověď závisí zcela na základech, které jste buď dříve vybudovali, nebo ne: soupisu softwarových komponent (SBOM) pro každé vydání, připnutých a ověřených závislostech stahovaných přes řízený vnitřní registr a zpevněném sestavovacím systému. Napětím je investice proti rychlosti, protože vytváření a dotazování SBOM a směrování každé závislosti přes registr přidávají tření, na které se týmy zlobí až do dne, kdy je zachrání. Přineste současný inventář závislostí, zda ho dokážete dotazovat podle balíčku a verze napříč všemi službami, stav oprávnění sestavovacího systému a datum posledního nácviku rychlé záplaty. Pro podniky a státní orgány se zákonnými ohlašovacími povinnostmi a smluvními SLA nápravy je schopnost odpovědět na „které z našich systémů obsahují tuto komponentu“ za minuty, ne za týdny rozdílem mezi řízeným zveřejněním a průnikem, o kterém se dozvíte ze zpráv.

## Pohled podle sektoru

**Startup.** Bez bezpečnostního týmu a s malou rezervou zabudujte životní cyklus do nástrojů, ne do počtu lidí: SAST, analýzu složení softwaru a skenování tajemství na každý pull request, se selháním sestavení jen u nálezů vysoké závažnosti, aby brány zůstaly důvěryhodné. Jmenujte jednoho inženýra bezpečnostním ambasadorem a u všeho, co se dotýká peněz nebo osobních údajů, proveďte třicetiminutové modelování hrozeb. Těžkou dokumentaci a formální rámce zatím vynechte, ale logy pipeline uchovávejte, protože se stanou auditním důkazem ve chvíli, kdy první podnikový zákazník požádá o SOC 2.

**Malá firma.** Nemáte bezpečnostního specialistu a máte napjatý rozpočet, proto se opřete o bezpečné výchozí hodnoty, které kupujete, ne stavíte: hostovaný repozitář, který za vás skenuje závislosti a tajemství, spravovanou pipeline se zapnutými branami a frameworky s rozumnými výchozími hodnotami. Přijměte krátký, vypůjčený standard bezpečného programování, místo abyste psali vlastní, a ze zavedeného rámce si vezměte lehkou praxi místo vymýšlení životního cyklu. Upřednostňujte nástroje, které při skutečném riziku selžou sestavení už z krabice, aby bezpečnost držela, aniž by ji někdo denně ošetřoval.

**Podnik.** V měřítku napříč mnoha týmy je problémem konzistence a důkazy: ukotvěte se v jednom rámci, standardizujte brány v pipeline a začleňte do každého dodávacího týmu vyškoleného bezpečnostního ambasadora napojeného na centrální skupinu produktové bezpečnosti. SLA nápravy sledujte centrálně a stáří hlaste výborům pro rizika, modely hrozeb a výsledky skenů ukládejte jako auditní artefakty a závislosti směrujte přes vnitřní registr, který pro každé vydání vytváří SBOM. Cílem je, aby inženýr přecházející mezi obchodními jednotkami narazil všude na stejné brány a jakékoli vydání šlo dohledat od požadavku po produkci.

**Státní správa.** Pravidla zadávání zakázek, povinnosti transparentnosti a veřejná odpovědnost utvářejí každou volbu a zdokumentovaný životní cyklus je často zákonnou podmínkou provozu. Srovnejte se s uznávaným rámcem jako NIST SSDF a s příslušným katalogem kontrol (například NIST 800-53), který se mapuje na vaše požadavky na oprávnění k provozu, modelování hrozeb udělejte povinným a revidovaným nezávislou funkcí záruk a vynucujte plnou sadu skenovacích bran s podepsanými artefakty nesoucími provenance. SLA nápravy zapište do smluv a udržujte neměnný záznam nálezů a oprav, protože státní úředníci dědí tyto systémy na desítky let a auditní stopa je to, co umožní novému týmu je bezpečně provozovat a zodpovídat se veřejnosti.

## Příklady

**Startup.** Dvacetičlenný fintech startup nemůže obsadit bezpečnostní tým, proto zabuduje životní cyklus do svých nástrojů a návyků. Každý pull request spouští SAST, SCA a skenování tajemství, se selháním sestavení jen u nálezů vysoké závažnosti, aby brány zůstaly důvěryhodné. Jeden inženýr se přihlásí jako bezpečnostní ambasador, u každé funkce dotýkající se peněz nebo osobních údajů vede třicetiminutové modelování hrozeb a udržuje jednostránkový standard bezpečného programování. Definice hotového zahrnuje „žádné neřešené kritické nálezy“ a „tajemství v trezoru, ne v kódu“. Když později usilují o prvního podnikového zákazníka a audit SOC 2, logy pipeline a sledovač nápravy jsou už důkazem, který potřebují.

**Podnik.** Globální banka s tisíci inženýry ukotví program v NIST SSDF, měří vyspělost pomocí OWASP SAMM a porovnává se s ostatními pomocí BSIMM. Každý dodávací tým má vyškoleného bezpečnostního ambasadora napojeného na centrální skupinu produktové bezpečnosti. Modelování hrozeb je povinnou bránou pro každou změnu překračující hranici důvěry a jeho výstup se ukládá jako auditní důkaz. Pipeline vynucuje SAST, SCA, skenování IaC a tajemství při sestavení, DAST proti stagingu a závislosti tečou jen přes vnitřní registr, který pro každé vydání vytváří SBOM. SLA nápravy se sledují centrálně a hlásí výborům pro rizika, takže inženýr přecházející mezi obchodními jednotkami najde stejné brány a auditoři mohou dohledat jakékoli vydání od požadavku po produkci.

**Státní správa.** Národní daňový úřad působí pod zákonnými bezpečnostními povinnostmi a nesmí dodat software, který neprošel definovaným životním cyklem. Sladí své praktiky s NIST SSDF a kontrolami NIST 800-53, které se mapují na požadavky oprávnění k provozu. Pro každou službu pro občany se píší bezpečnostní požadavky a scénáře zneužití, modely hrozeb jsou povinné a revidované nezávislou funkcí záruk (kapitola 10.2) a každá pipeline vynucuje plnou sadu skenovacích bran s podepsanými artefakty nesoucími provenance. SLA nápravy jsou smluvní a neměnný záznam nálezů a oprav podpírá audity, které opravňují další provoz. Protože státní úředníci dědí tyto systémy na desítky let, zdokumentovaný životní cyklus umožňuje novému týmu bezpečně udržovat službu dlouho po odchodu autorů.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost bezpečného životního cyklu je cena průniků, incidentů a nouzových předělávek, kterým zabrání, minus skromné, převážně jednorázové náklady na stavbu bran. Ekonomika ukazuje všude týmž směrem: čím dříve je chyba zachycena, tím je levnější. Chyba návrhu zachycená v modelu hrozeb je rozhovor u tabule; tatáž chyba zachycená v produkci je incident s oznámením, nápravou, regulační expozicí a poškozením pověsti. Protože jsou automatizované brány znovu použitelnou infrastrukturou, jejich cena se platí jednou a rozpouští se do všech budoucích změn, zatímco incidenty, kterým zabrání, by každý stál mnohem víc než celý program.

Celkovým nákladům vlastnictví nedominují licence nástrojů, ale ladění a pracovní postup. Neladěný životní cyklus zaplavující týmy falešnými poplachy plýtvá inženýrskou pozorností, plodí ignorovaná upozornění a končí vypnutými branami, což je horší než žádný program, protože vyrábí falešnou jistotu. Počítejte s lidskou stránkou: čas ambasadorů, postup třídění a průběžné ladění. Při přesvědčování vedení navažte životní cyklus na metriky, které už sledují: míru uniklých vad, střední dobu nápravy, nálezy auditů a cenu pozdních bezpečnostních překvapení v době cyklu. V regulovaném a státním prostředí je zdokumentovaný, vynucovaný životní cyklus často podmínkou vůbec provozovat, čímž se bezpečnost mění z nákladového střediska v licenci k podnikání.

## Antivzory a úskalí

- **Bezpečnostní divadlo na konci:** jediný sken před vydáním nebo roční penetrační test zastupující životní cyklus, takže chyby se najdou, když jsou nejdražší.
- **Rozrůstání nástrojů bez postupu:** nákup SAST, DAST a SCA bez vlastníka, SLA nebo třídění, takže nálezy se kupí ve frontě, kterou všichni ignorují.
- **Únava z upozornění kvůli neladěným branám:** hlučné nástroje, které označují všechno, a učí inženýry proklikávat varování, dokud brány neznamenají nic.
- **Úzké hrdlo vrátného:** centrální tým, který musí schválit každou změnu, se stává frontou, kterou týmy obcházejí nebo nesnášejí.
- **Ambasadoři jen podle jména:** role přidělená bez školení, času a uznání, takže zchátrá v prázdný titul.
- **Model hrozeb jednou a nikdy víc:** dokument z fáze návrhu napsaný na startu a nikdy neotevřený, když se návrh mění.
- **Napodobovací rámce:** přebírání činností SDL nebo SSDF jako rituálu bez přizpůsobení skutečnému riziku nebo ověření, že mění výsledky.
- **Neřízený dodavatelský řetězec:** stahování závislostí přímo z veřejného internetu, nepřipnutých a neověřených, bez SBOM a s přeoprávněným sestavovacím systémem.
- **SLA jen na papíře:** termíny nápravy, které nikdo neměří, takže kritické chyby tiše stárnou za domnělou lhůtou.

## Model zralosti

- **Úroveň 1, zahájení:** Bezpečnost je pozdní doplněk a převážně reaktivní. Testuje se blízko vydání, pokud vůbec, modelování hrozeb chybí, skenování je ruční nebo žádné, nálezy se řeší ad hoc a dodavatelský řetězec je neřízený. Zda je daná funkce bezpečná, závisí zcela na tom, kdo ji napsal.
- **Úroveň 2, rozvoj:** Objevují se základní postupy, ale dopadají nerovnoměrně. Některé pipelines spouštějí SAST nebo SCA a skenování tajemství, revize kódu zmiňuje bezpečnost a kritické nálezy se opravují, ale pokrytí je děravé, modelování hrozeb vzácné, nápravě chybí sledovaná SLA a každý tým improvizuje vlastní přístup, takže laťka se mezi skupinami široce liší.
- **Úroveň 3, standardizace:** Zdokumentovaný životní cyklus ukotvený v zavedeném rámci se vynucuje v celé organizaci. Bezpečnostní požadavky a scénáře zneužití, brána modelování hrozeb, standardy bezpečného programování, plná sada bran v pipeline, bezpečnost v definici hotového, sledovaná SLA nápravy, bezpečnostní ambasadoři a kontroly dodavatelského řetězce jsou standardem napříč týmy, takže inženýr potkává stejná očekávání všude, kde pracuje.
- **Úroveň 4, řízení:** Program se měří a řídí proti základním hodnotám. Sledují se a hlásí předstihové ukazatele: pokrytí významných změn modely hrozeb, procento pipelines se zapnutými očekávanými branami, střední doba nápravy podle závažnosti proti SLA, míra uniklých vad a míry falešných poplachů u nástrojů. Stanovují se cíle, odchylky spouštějí zásah a rozhodnutí ano či ne stojí na důkazech, ne na názoru, takže vedení vidí, zda životní cyklus skutečně drží, místo aby to předpokládalo.
- **Úroveň 5, orchestrace:** Program se průběžně zlepšuje a přizpůsobuje, integrovaný napříč organizací. Uniklé vady ladí brány, hlučné nástroje se prořezávají, opakující se třídy chyb pohánějí nové bezpečné výchozí hodnoty a školení, ambasadoři tvoří aktivní komunitu, provenance dodavatelského řetězce se ověřuje od konce ke konci a bezpečnostní plánování je vetkáno do dodávek a řízení rizik, takže se životní cyklus sám vyrovnává, jak se posouvá obraz hrozeb i podnikání.

## Náměty k diskusi

1. Která fáze vašeho životního cyklu je dnes nejslabší a co by vyžadovalo přidat tam skutečnou bránu místo sloganu?
2. Kdyby dnes odpoledne byla zveřejněna kritická zranitelnost v závislosti, jak dlouho by trvalo, než bude záplatována každá dotčená služba, a jak to víte?
3. Kde je čára mezi branou, která blokuje sestavení, a branou, která jen varuje, a kdo rozhoduje, které nálezy sedí na které straně?
4. Dostávají vaši bezpečnostní ambasadoři skutečné hodiny a uznání, nebo je role titul, který tiše chátrá?
5. Dokázali byste auditorovi předložit modely hrozeb a výsledky skenů pro vydání, které jste dodali minulý měsíc?
6. Která jediná metrika, kdybyste ji začali sledovat v příštím sprintu, by nejvíc změnila skutečné chování vašich týmů v bezpečnosti?

## Hlavní poznatky

- Bezpečný životní cyklus vývoje softwaru buduje a ověřuje bezpečnost v každé fázi, posouvá chyby doleva tam, kde je oprava nejlevnější, a je procesní páteří spojující aplikační bezpečnost (kapitola 4.2) s bezpečnostním provozem (kapitola 4.4).
- Dejte každé fázi vlastníka a bránu: bezpečnostní požadavky a scénáře zneužití, bránu modelování hrozeb v návrhu, standardy bezpečného programování, bezpečnost v revizi kódu a bezpečnost v definici hotového.
- Umístěte každý automatizovaný nástroj tam, kam patří: SAST, SCA, skenování tajemství a IaC hlídají sestavení, zatímco DAST a IAST ověřují běžící systém, a každou bránu nalaďte, aby selhala na tom, na čem záleží, a nevolala na vlka.
- Program škálujte bezpečnostními ambasadory začleněnými v týmech, ukotvěte ho v zavedeném rámci (Microsoft SDL, OWASP SAMM, BSIMM nebo NIST SSDF) a nápravu veďte na výslovná, měřená SLA.
- Braňte dodavatelský řetězec od konce ke konci pomocí SBOM, ověřených závislostí a zpevněného sestavovacího systému a celý program měřte, aby se dál zlepšoval, místo aby chátral v obřadnost.

## Reference a další četba

- Michael Howard and Steve Lipner, *The Security Development Lifecycle*
- Adam Shostack, *Threat Modelling: Designing for Security*
- Gary McGraw, *Software Security: Building Security In*
- National Institute of Standards and Technology, *Secure Software Development Framework (SSDF), Special Publication 800-218*
- OWASP Foundation, *Software Assurance Maturity Model (SAMM)*
- Synopsys, *Building Security In Maturity Model (BSIMM)*
- OWASP Foundation, *OWASP Application Security Verification Standard (ASVS)*
- Laura Bell, Michael Brunton-Spall, Rich Smith, and Jim Bird, *Agile Application Security*
