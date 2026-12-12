# 3.4 Datová architektura a úložiště

## Přehled a motivace

Data přežijí kód. Aplikace se přepisují každých několik let, ale data, která spravují (zákaznické záznamy, finanční hlavní knihy, historie dávek, zdravotní záznamy), přetrvávají desítky let. Často jsou nejcennějším a nejvíce regulovaným aktivem organizace. Datová architektura je disciplína rozhodování, jak se data modelují, kde se ukládají, jak se udržují konzistentní, jak se vyvíjejí a jak se dostatečně rychle poskytují ve velkém měřítku. Pro velkou organizaci jsou tato rozhodnutí základní. Vaše volba úložných enginů a datových modelů omezuje, co byznys může dělat, jak rychle se může pohybovat a kolik to stojí, po celý život systému.

Sázky jsou nejvyšší v podniku a státní správě kvůli měřítku, dlouhověkosti a regulaci. Úložiště transakcí banky nesmí nikdy ztratit ani dvakrát započítat haléř. Státní registr musí uchovávat záznamy po zákonná období a prokazovat jejich integritu auditorům. Zdravotnický systém musí vynucovat jemnozrnná pravidla přístupu a umístění. Zároveň tyto organizace obsluhují obrovské objemy čtení a zápisů a nemohou si dovolit, aby každý dotaz mířil do jediné [relační databáze](https://en.wikipedia.org/wiki/Relational_database). Datová architektura tedy musí sladit správnost a trvanlivost s výkonem a měřítkem, a to zatímco se schéma stále mění, aby splnilo nové mandáty.

Tato kapitola pokrývá hlavní paradigmata úložišť a kdy které použít, disciplínu [polyglotní perzistence](https://en.wikipedia.org/wiki/Polyglot_persistence), datové modelování a často podceňovaný problém vývoje a migrace schémat, [cachování](https://en.wikipedia.org/wiki/Cache_(computing)) a [CDN](https://en.wikipedia.org/wiki/Content_delivery_network) (sítě pro doručování obsahu) s notoricky těžkým problémem invalidace a to, jak se chovají transakce, zamykání a souběžnost, když je tlačíte do velkého měřítka. Spojující linie je prostá: neexistuje univerzální databáze. Existují kompromisy a dobrá datová architektura znamená volit je vědomě, jednu zátěž po druhé.

## Klíčové zásady

- **Modelujte data tak, aby odpovídala vzorům přístupu, ne naopak.** Úložiště navrhujte podle toho, jak se budou data číst a zapisovat, ne podle abstraktního „správného“ modelu.
- **Neexistuje jediná databáze, která by vládla všem.** Různé zátěže chtějí různé enginy; polyglotní perzistence je ve velkém měřítku normální.
- **U systémů záznamů má přednost správnost.** U autoritativních dat jsou trvanlivost a konzistence nepodmíněné; výkon optimalizujte kolem nich, ne skrze ně.
- **Schéma se bude měnit, tak s tím počítejte.** Migrace jsou prvotřídní, průběžná inženýrská činnost, ne jednorázovka.
- **Vlastněte svá data za hranicí služby.** Každý ohraničený kontext (samostatný doménový model s vlastní výslovnou hranicí) vlastní svá data; sdílení databáze provazuje týmy a ničí autonomii.
- **Cachování je problém správnosti v přestrojení za výkonnostní výhru.** Každá cache přináší zastaralost a riziko invalidace; zacházejte s ním záměrně.
- **Denormalizace je výměna, ne hřích.** Duplikace dat pro výkon čtení je legitimní, pokud vlastníte důsledky pro konzistenci.
- **Konzistence a škála se vyměňují.** Čím silnější je transakční záruka, tím těžší je ji distribuovat; kupujte jen to, co zátěž potřebuje.

## Doporučení

### Paradigma úložiště vybírejte podle zátěže

Přiřaďte každé zátěži model, který jí vyhovuje. **Relační** databáze dávají silnou konzistenci, spojování (join) a zralé transakce; jsou výchozí volbou pro systémy záznamů a cokoli se složitými pravidly integrity. **[Dokumentová](https://en.wikipedia.org/wiki/Document-oriented_database)** úložiště se hodí pro hierarchická data s flexibilním schématem čtená jako celek (celá objednávka, celý profil). **[Úložiště klíč-hodnota](https://en.wikipedia.org/wiki/Key-value_database)** dávají extrémní rychlost pro jednoduchá vyhledávání (relace, přepínače funkcí, cache). **[Grafové](https://en.wikipedia.org/wiki/Graph_database)** databáze vynikají tam, kde dotazem jsou vztahy (podvodné okruhy, organizační schémata, oprávnění, dodavatelské řetězce). **[Sloupcová](https://en.wikipedia.org/wiki/Column-oriented_DBMS)** úložiště pohánějí analytické dotazy procházející několik sloupců přes miliardy řádků (datové sklady, reporting). **[Databáze časových řad](https://en.wikipedia.org/wiki/Time_series_database)** se optimalizují pro data s častým přidáváním a časovým razítkem (metriky, telemetrie, senzory [internetu věcí](https://en.wikipedia.org/wiki/Internet_of_things) (IoT), tržní data). Odolejte nucení jednoho enginu do všech úkolů. Použít relační databázi jako frontu nebo dokumentové úložiště jako hlavní knihu znamená koledovat si o bolest.

### Polyglotní perzistenci přijímejte záměrně

Velké systémy legitimně používají několik úložišť: relační systém záznamů, vyhledávací index, cache, analytický sklad a možná grafový nebo časořadový engine. To je **polyglotní perzistence** a je to správný vzor, když se zátěže skutečně liší. Cena je provozní, protože teď máte více enginů k provozování, zabezpečení, zálohování a obsazení. Tuto cenu řiďte tím, že budete každé úložiště chápat jako vlastněné službou, standardizovat provozní nástroje a držet počet technologií na těch, které si zaslouží své místo. Buďte opatrní s přijímáním nové databáze pro každou drobnou potřebu. Každá je trvalý provozní závazek.

### Modelujte data a s vývojem schématu zacházejte jako s průběžným

U systémů záznamů investujte do datového modelování předem. Normalizujte pro ochranu integrity, pak denormalizujte výběrově pro prokázaná horká místa čtení. Ať je model jakýkoli, **schéma se vyvíjí navždy**, proto dělejte migrace bezpečnými a rutinními. Používejte verzované, automatizované, jen dopředné migrační skripty uložené ve správě verzí a aplikované přes nasazovací pipeline. Pro změny velkých tabulek bez výpadku použijte vzor **expand-contract (paralelní změna)**: přidejte nový sloupec nebo tabulku, doplňte zpětně a zapisujte dvojitě, přemigrujte čtenáře a pak odstraňte starý tvar. Nikdy jedinou zlomovou změnu. Změny schématu dělejte zpětně kompatibilní napříč nasazeními, aby starý a nový kód běžely zároveň. V systémech založených na event sourcingu nebo zprávách verzujte schémata událostí a zpráv výslovně a podporujte povyšování starých událostí (jejich převod na aktuální schéma při čtení).

### Cachování a invalidaci navrhujte s otevřenýma očima

Cachování a CDN jsou nástroje výkonu s nejvyšší pákou. CDN poskytuje statický a cachovatelný obsah z okraje blízko uživatelů a aplikační cache šetří databázi opakovaných čtení. Těžká je ale invalidace: vědět, kdy jsou cachovaná data zastaralá. Strategii volte podle případu. Časovou expiraci (TTL) použijte tam, kde je mírná zastaralost přijatelná a nejjednodušší. Výslovnou invalidaci nebo write-through použijte tam, kde na čerstvosti záleží. Cache-aside použijte tam, kde plnění řídí aplikace. TTL nastavujte vědomě, chraňte se proti **cache stampede** (mnoho klientů najednou znovu vytváří tutéž vypršelou položku) pomocí zámků nebo slučování požadavků a předcházejte **thundering herd** u studených cache. Nikdy necachujte data, jejichž zastaralost by mohla způsobit selhání správnosti nebo souladu (oprávnění, zůstatky, souhlas), bez výslovné a otestované cesty invalidace. S klíči cache, TTL a invalidací zacházejte jako s navrženými artefakty, ne s náhodnou konfigurací.

### Transakce, zamykání a souběžnost řiďte pro měřítko

Pochopte úrovně izolace a pro každou transakci vyberte nejslabší, která je stále správná, protože vyšší izolace stojí souběžnost. Pro zátěže s nízkým soupeřením a převahou čtení upřednostněte **[optimistické řízení souběžnosti](https://en.wikipedia.org/wiki/Optimistic_concurrency_control)** (kontroly verze při zápisu) a po **pesimistickém zamykání** sáhněte jen při skutečném horkém soupeření, přičemž zámky držte krátké a konzistentně uspořádané, abyste se vyhnuli uváznutí. Jak škálujete, jediná zapisovatelná databáze se stává úzkým hrdlem. Zaveďte repliky pro čtení ke škálování čtení (s přijetím zpoždění replikace) a **[shardujte](https://en.wikipedia.org/wiki/Shard_(database_architecture))/rozdělujte** podle klíče, který rozkládá zátěž rovnoměrně a drží související data pohromadě, aby se předešlo transakcím napříč shardy. Pamatujte, že sharding obětuje snadná spojení napříč shardy a víceshardové transakce [ACID](https://en.wikipedia.org/wiki/ACID) (atomicita, konzistence, izolace, trvanlivost), proto se často objevují ságy a denormalizace. Tyto techniky zavádějte jen tak, jak to zátěž vyžaduje. Předčasný sharding přidává trvalou složitost.

## Kompromisy: výhody a nevýhody

| Typ úložiště | Nejlépe pro | Silné stránky | Slabiny |
|---|---|---|---|
| Relační | Systémy záznamů, složitá integrita | ACID, spojování, zralé nástroje | Těžší horizontální škálování zápisů |
| Dokumentové | Čtení agregátů, flexibilní schéma | Rychlé čtení a zápis celých objektů, flexibilní | Slabá spojení a transakce mezi dokumenty |
| Klíč-hodnota | Relace, cache, jednoduchá vyhledávání | Extrémní rychlost a škála | Žádné dotazování mimo klíč |
| Grafové | Dotazy nabité vztahy | Rychlé procházení, expresivní | Specializované provozní dovednosti, limity škálování |
| Sloupcové | Analytika, reporting | Rychlé agregační průchody, komprese | Špatné pro transakční zápisy po řádcích |
| Časové řady | Metriky, telemetrie, IoT | Efektivní přidávání a časové dotazy | Úzký účel |

Dominantním kompromisem je konzistence a bohaté dotazování versus horizontální škálovatelnost a rychlost. Relační systémy dávají nejsilnější záruky a nejflexibilnější dotazy, ale nejtěžší je škálovat jejich zápisy na mnoho strojů. Rodiny [NoSQL](https://en.wikipedia.org/wiki/NoSQL) (nerelační) uvolňují spojení, transakce nebo schéma, aby získaly škálu a rychlost. Cachování vyměňuje čerstvost za latenci. Sharding vyměňuje transakce napříč oddíly za propustnost zápisů. Nic z toho není univerzálně správné. Uměním je umístit každou zátěž na bod křivky, který její potřeby správnosti a výkonu skutečně vyžadují.

## Otázky k diskusi s týmem

1. **Dokáže u každé kritické datové sady každý pojmenovat jediný systém záznamů, nebo se s cache a projekcemi tiše zachází jako s pravdou?** Data přežijí kód a nejničivější datové incidenty pocházejí z rozcházení: cache, vyhledávací index nebo projekce pro čtení se mylně považuje za autoritativní a tiše se odchyluje od skutečného zdroje. U velkého týmu se to stává, když je vlastnictví mlhavé a několik služeb zapisuje překrývající se kopie, takže při incidentu nikdo nedokáže říct, která hodnota je správná. Přineste mapu svých důležitých dat a u každé položky jediné autoritativní úložiště a odvozené kopie, které musí být z něj obnovitelné. Ve financích a státní správě je schopnost prokázat, který záznam je právním zdrojem, a ostatní rekonstruovat, často regulačním požadavkem, ne pohodlím. Cokoli, co nedokážete obnovit ze systému záznamů, je samo systémem záznamů, ať jste to tak zamýšleli, nebo ne.

2. **Co ve skutečnosti stojí provoz, zabezpečení a zálohování každého databázového enginu ve vašem souboru a zaslouží si každý stále své místo?** Polyglotní perzistence je správná, když se zátěže skutečně liší, ale každý engine je trvalý provozní závazek: záplatování, zálohy, monitoring, bezpečnostní revize a lidé, kteří jej znají ve tři ráno. Velká organizace může sklouznout do zoo úložišť přijatých každé kvůli jedné funkci a to okrajové přidává náklady navždy, zatímco obsluhuje zátěž, kterou by zvládlo úložiště, které už provozujete. Vypište každý engine, zátěž, která jej ospravedlňuje, a kdo za něj drží pohotovost, pak označte ty přijaté kvůli potřebě, kterou by primární úložiště nyní dokázalo splnit. Přijetí nové databáze by mělo projít vysokou laťkou, protože pozdější odstranění znamená další migraci. Standardizace provozních nástrojů napříč ponechanými úložišti je způsob, jak držet náklady na uzdě, aniž byste nutili jeden engine do každého úkolu.

3. **Kde může uživatel přečíst zastaralou hodnotu z repliky hned po vlastním zápisu a porušuje to slib, který jste mu dali?** Repliky pro čtení škálují čtení, ale zpožďují se za primárem, takže uživatel, který aktualizuje profil a okamžitě jej znovu načte, může vidět starou hodnotu, což působí jako chyba, nebo u zůstatku či příznaku souhlasu jako selhání souladu. Pro každý tok rozhodněte, zda čtení vlastních zápisů záleží, a tato čtení směrujte na primár nebo použijte mechanismus konzistence v relaci. Přineste seznam toků obsluhovaných z replik a označte ty, na které uživatel jedná hned po zápisu. U zůstatků, oprávnění a souhlasu zacházejte se zastaralými čteními jako se selháním správnosti, ne kosmetickým. Jde o to kupovat konzistenci, kterou každá zátěž skutečně potřebuje, a činit zastaralost, kterou přijmete, výslovnou, ne náhodnou.

4. **Dokážete dnes změnit schéma své největší a nejvytíženější tabulky bez výpadku a kdo skutečně nacvičil kroky expand-contract?** Schéma se vyvíjí navždy a selhání, které bolí nejvíc, je velký třesk, kdy změna zamkne obrovskou tabulku, zmrazí službu a nelze ji čistě vrátit. U velkého týmu se riziko násobí, protože několik služeb čte tentýž tvar, takže zlomová změna vyžaduje, aby starý a nový kód běžely vedle sebe napříč postupným nasazením. Konkurujícím tahem je rychlost: jediný alter se napíše rychle, zatímco expand-contract (přidat nový tvar, doplnit, zapisovat dvojitě, přemigrovat čtenáře, zahodit starý tvar) je víc kroků a víc trpělivosti. Přineste svou největší tabulku, poctivý odhad, jak dlouho by ji naivní alter zamkl, a konkrétní migraci, kterou někdo provedl od začátku do konce nácvikem, ne v teorii. V podnikových a státních systémech, které běží nepřetržitě a nesou zákonné cíle dostupnosti, je výpadek kvůli migraci porušením, takže disciplína expand-contract je cenou za to, že smíte schéma vůbec měnit.

5. **Které cachované nebo replikované hodnoty by při zastaralém poskytnutí způsobily selhání souladu nebo bezpečnosti, ne jen kosmetickou vadu, a je každá z těchto cest invalidace otestovaná?** Cachování je problém správnosti v kostýmu výkonu: nebezpečím není pomalost, ale poskytnutí oprávnění, zůstatku, příznaku souhlasu nebo rozhodnutí o přístupu po jeho změně. U velké organizace je toto nebezpečí rozptýlené, protože cache a okrajové vrstvy se hromadí napříč týmy a žádná jednotlivá osoba nedokáže vypsat, co je kde cachováno ani kdy se to vyčistí. Napětí je skutečné: agresivní cachování a dlouhá TTL kupují latenci a chrání databázi, zatímco přísná čerstvost stojí obojí. Přineste inventář cachovaných a přes CDN poskytovaných dat s označením, které položky nesou důsledek pro soulad nebo bezpečnost, plus důkaz, že cesta invalidace pro každou z nich byla v praxi vyzkoušena, ne jen nakonfigurována. V regulovaném a veřejném prostředí je zastaralá hodnota souhlasu nebo způsobilosti auditovatelným selháním, takže tyto položky potřebují výslovnou, otestovanou cestu invalidace, nebo by se neměly cachovat vůbec.

6. **Jaká je vaše strategie uchovávání, archivace a umístění dat pro každé autoritativní úložiště a dokážete ji prokázat auditorovi?** Data přežijí kód a často i tým, který jej napsal, takže neomezený růst a mlhavá pravidla umístění se tiše stávají problémem, který nikdo nevlastní, dokud tabulka není nezvladatelná nebo záznam neleží ve špatné jurisdikci. Velká organizace zahrnuje mnoho úložišť a regionů a konkurujícími úvahami jsou náklady (horké úložiště je drahé, takže archivujte a vrstvěte), výkon (nafouklé tabulky zpomalují vše) a právní povinnost (zákonná minima uchovávání a stropy umístění, které se mohou střetávat). Přineste pro každou autoritativní datovou sadu dobu uchovávání, místo, kde data fyzicky žijí, mechanismus archivace a mazání a jméno odpovědné osoby. U podnikových a zejména státních systémů jsou uchovávání a umístění obvykle právními mandáty s požadavky na audit a suverenitu, takže schopnost prokázat, kde každý záznam žije, jak dlouho se uchovává a kdy se zničí, je oprávněním k provozu, ne okrasou.

## Pohled podle sektoru

**Startup.** Provozujte jednu databázi a odolejte zoo. Jediné spravované relační úložiště vám dá transakce, jednu věc k zálohování a jedno místo k uvažování o konzistenci, což je přesně to, co tříčlenný tým dokáže udržet v hlavě. Cache, repliku pro čtení nebo vyhledávací index přidejte, jen když to vynutí konkrétní pomalý dotaz nebo skutečný objem čtení, takže složitost přijde s platným důvodem. Migrace verzujte od prvního dne, protože dodatečné zavádění migrační disciplíny do živého produktu je mnohem těžší než začít s ní.

**Malá firma.** Nemáte databázového specialistu ani čas provozovat několik enginů, proto upřednostněte spravované úložiště a nechte zálohy, záplaty a replikaci na svém poskytovateli platformy. Volbu úložiště berte jako rozhodnutí o nákupu: vyberte nudný, dobře podporovaný engine, se kterým se vaše nástroje už integrují, spíš než ten nejrychlejší v benchmarku. Nastavte jednoduchou politiku uchovávání a zálohování, kterou dokážete skutečně ověřit, a nikdy necachujte nic vázaného na peníze nebo oprávnění bez jasného způsobu, jak to vyčistit, protože zastaralá cena nebo oprávnění vás stojí zákazníka.

**Podnik.** Jádrem výzvy je polyglotní perzistence napříč mnoha týmy: relační systém záznamů plus vyhledávání, cache, sklad a možná grafové nebo časořadové enginy, každý vlastněný službou, ne sdílený. Standardizujte provozní nástroje, zálohování a monitoring napříč ponechanými úložišti, nasaďte na přijetí nového enginu vysokou laťku a učiňte z migrací expand-contract a výslovné invalidace cache výchozí stav. Řiďte soubor jako portfolio s jasným vlastnictvím dat, aby žádný engine nepřežil zátěž, která jej ospravedlnila, a žádný tým nebyl provázán přes sdílenou databázi.

**Státní správa.** Umístění dat, zákonné uchovávání a prokazatelná integrita utvářejí každou volbu. Každé úložiště zřiďte v suverénních regionech, nakonfigurujte CDN tak, aby cachovaly jen neosobní data, a udržujte neměnnou auditní historii u záznamů, které musí být pro regulátory rekonstruovatelné. Migrace nařízené novou legislativou je třeba aplikovat zpětně kompatibilně přes pipeline, aby služba zůstala dostupná i přes legislativní termíny, a systém záznamů musí být identifikovatelný, abyste dokázali prokázat, která hodnota je právním zdrojem, a z něj obnovit každou odvozenou kopii.

## Příklady

**Startup.** Startup ve fázi seed provozuje vše na jediné spravované instanci PostgreSQL a odolá nutkání přidat samostatný vyhledávač, cache a sklad dřív, než je potřebuje. Jedna databáze znamená jednu věc k zálohování, jedno místo k uvažování o konzistenci a transakce, které prostě fungují, což záleží, když jsou celým týmem tři inženýři. Cache Redis a repliku pro čtení přidají, jen když to ospravedlní konkrétní pomalý dotaz a skutečný objem čtení, takže složitost přijde s platným důvodem, ne před ním.

**Podnik.** Retailová banka drží svou autoritativní hlavní knihu v silně konzistentní relační databázi: každé zaúčtování je řádná transakce ACID, shardovaná podle rozsahu účtů pro škálu zápisů. Kolem ní sedí polyglotní soubor: vyhledávací index pro dohledání zákazníků, cache Redis (write-through, krátké TTL) pro souhrny účtů v mobilní aplikaci, sloupcový sklad pro regulační a analytický reporting a grafová databáze pro detekci podvodů v sítích transakcí. Změny schématu hlavní knihy používají expand-contract s dvojitými zápisy, takže systém běžící 24/7 nikdy nemá výpadek kvůli migraci.

**Státní správa.** Národní registr vozidel uchovává autoritativní záznamy v relačním systému záznamů se zákonným uchováváním a plnou auditní historií. Veřejné dotazy „ověřit vozidlo“ se obsluhují z repliky pro čtení a okrajové cache s krátkým TTL, protože mírně zastaralá veřejná data jsou přijatelná a objem čtení převyšuje zápisy. Zákon o umístění dat vyžaduje, aby všechny záznamy zůstaly v zemi, takže každé úložiště je zřízeno v suverénních regionech a CDN je nakonfigurováno k cachování pouze neosobních dat. Migrace přidávající nová pole nařízená dopravní politikou se aplikují zpětně kompatibilně přes pipeline, aby služba zůstala dostupná během legislativních termínů.

## Obchodní zdůvodnění: motivace, ROI a TCO

Rozhodnutí o datové architektuře mají v softwaru jedny z nejdelších a největších nákladových ocasů, protože data a jejich schéma se mění nejobtížněji, jakmile na nich závisejí systémy a integrace. Náklady na přijetí dobré praxe (záměrná volba úložiště, disciplinované migrace, navržené cachování a přiměřený sharding) jsou převážně čas seniorních inženýrů a nějaké další provozní nástroje. Náklady na *nepřijetí* se projeví jako jediná přetížená databáze brzdící celý byznys, nouzová re-platforma, když se nevhodné úložiště zjistí příliš pozdě, dlouhé výpadky po zpackané migraci a to nejničivější: poškození dat nebo porušení souladu z chybně invalidované cache nebo ztracené transakce.

Argument pro vedení stavte na prostoru pro škálování, riziku incidentů a regulační expozici. Správné volby úložiště jsou to, co byznysu umožní zvyšovat objem čtení a zápisů bez přepisování. Disciplinované migrace jsou to, co umožní schématu držet krok s novými mandáty bez výpadku. Správné cachování je to, co přinese rychlé uživatelské zkušenosti bez tichých chyb zastaralosti. Vyčíslete TCO po dobu života systému. Jediná dobře zvolená datová architektura se vyhne opakovaným nákladům na obcházení špatné a jeden odvrácený incident poškození dat obvykle převýší celé náklady na to udělat to dobře. V regulovaných odvětvích není schopnost prokázat integritu a umístění dat nákladovým střediskem, ale oprávněním k provozu.

## Antivzory a úskalí

- **Sdílená databáze napříč službami.** Více služeb čte a zapisuje jedno schéma, což provazuje týmy a z každé změny dělá koordinační krizi.
- **Jedna databáze na všechno.** Nucení analytiky, front, vyhledávání a transakcí do jediného relačního enginu, dokud se nezhroutí.
- **Migrace velkým třeskem.** Jediné zlomové změny schématu, které vyžadují výpadek a nelze je bezpečně vrátit.
- **Cachování bez strategie invalidace.** Zastaralá data poskytovaná donekonečna nebo chyby správnosti, protože nikdo nevlastní okamžik vyčištění cache.
- **Předčasný sharding.** Distribuce dat dřív, než to zátěž vyžaduje, s trvalou ztrátou spojení a transakcí bez přínosu.
- **Ignorování zpoždění replikace.** Čtení vlastního zápisu ze zpožděné repliky a získání zastaralých dat, což rozbíjí očekávání uživatelů.
- **Neomezený růst dat.** Žádná strategie archivace ani uchovávání, takže tabulky rostou, až se výkon a náklady stanou neúnosné.
- **Ukládání odvozených dat jako pravdy.** Zacházení s cache, indexem nebo projekcí jako se systémem záznamů a pak zjištění, že se rozešly.

## Model zralosti

- **Úroveň 1: Zahájení.** Jedna databáze se používá na všechno. Změny schématu jsou ruční a ad hoc, bez migrační disciplíny. Cachování je náhodné a invalidace dodatečný nápad. Výkonnostní problémy se řeší reaktivně koupí většího stroje a nikdo nedokáže spolehlivě pojmenovat systém záznamů pro danou datovou sadu.
- **Úroveň 2: Rozvoj.** Některé volby úložiště jsou záměrné a objevila se cache nebo sklad, ale praxe se liší podle týmu. Migrace jsou verzované, ale někdy vyžadují výpadek a expand-contract používá ten, kdo ho náhodou zná. Několik služeb stále sdílí databázi a strategie cachování se tým od týmu liší.
- **Úroveň 3: Standardizace.** Polyglotní perzistence je přizpůsobena zátěžím, každé úložiště vlastní služba a nikdy se nesdílí. Automatizované, zpětně kompatibilní migrace expand-contract bez výpadku jsou zdokumentovaný a vynucovaný standard celé organizace. Strategie cachování, TTL a cesty invalidace jsou výslovné návrhové artefakty a jediný systém záznamů pro každou datovou sadu je zdokumentován, přičemž odvozené kopie jsou z něj obnovitelné.
- **Úroveň 4: Řízení.** Datový soubor se měří a řídí proti základním hodnotám. Sledujete dobu migrací a míru rollbacků, zpoždění replikace vůči požadavkům na čtení vlastních zápisů, úspěšnost cache a incidenty zastaralosti, provozní náklady na úložiště a latenci dotazů v cílových percentilech a pak podle čísel jednáte. Uchovávání a umístění se auditují proti zákonným požadavkům, správnost odvozených dat se ověřuje průběžně a každý engine musí ospravedlnit své náklady vůči zátěži, kterou obsluhuje.
- **Úroveň 5: Orchestrace.** Datová architektura se průběžně zlepšuje a integruje s plánováním kapacity, nákladů a rizik napříč organizací. Volby shardingu, cachování a konzistence se převažují pro každou zátěž, jak se mění vzory přístupu a náklady, a úložiště, která si už nezaslouží místo, se vyřazují plánovanými migracemi. Vývoj schématu, archivace a umístění jsou plně automatizované a přizpůsobivé, takže se soubor přetváří podle nových mandátů a zátěže bez nouzové re-platformy.

## Náměty k diskusi

1. Která z vašich stávajících úložišť dělají práci, pro kterou nebyla navržena, a jaký by byl správný engine?
2. Dokážete dnes provést změnu schématu své největší tabulky bez jakéhokoli výpadku? Pokud ne, proč?
3. Kde váš systém cachuje data, jejichž zastaralost by mohla způsobit selhání souladu nebo správnosti?
4. Které služby sdílejí databázi a co by bylo potřeba, aby každá dostala vlastní?
5. Kde je jediná zapisovatelná databáze vaším stropem škálování a je replikace pro čtení nebo sharding správným dalším krokem?
6. Jaká je vaše strategie uchovávání a archivace a kdo za ni odpovídá?

## Hlavní poznatky

- Data přežijí kód; rozhodnutí o úložišti a modelování omezují byznys po celý život systému.
- Přiřaďte každé zátěži paradigma úložiště odpovídající jejímu vzoru přístupu; ve velkém měřítku počítejte s polyglotní perzistencí.
- Dejte každé službě vlastnictví jejích dat; nikdy neprovazujte týmy přes sdílenou databázi.
- S vývojem schématu zacházejte jako s průběžným a používejte zpětně kompatibilní migrace expand-contract bez výpadku.
- Cachování je problém správnosti: TTL, invalidaci a ochranu před stampede navrhujte záměrně a nikdy necachujte data kritická pro soulad bez otestované cesty invalidace.
- Kupujte jen konzistenci a transakční záruky, které každá zátěž potřebuje; sharding a replikace vyměňují transakce napříč oddíly za škálu.

## Reference a další četba

- Martin Kleppmann, *Designing Data-Intensive Applications*
- Pramod Sadalage and Martin Fowler, *NoSQL Distilled*
- Pramod Sadalage and Scott Ambler, *Refactoring Databases: Evolutionary Database Design*
- C. J. Date, *An Introduction to Database Systems*
- Joe Celko, *SQL for Smarties*
- Vlad Mihalcea, *High-Performance Java Persistence* (transactions, isolation, concurrency)
- Eric Evans, *Domain-Driven Design* (bounded contexts and data ownership)
- Werner Vogels, "Eventually Consistent"
