# 2.4 Strategie testování

## Přehled a motivace

Strategie [testování](https://en.wikipedia.org/wiki/Software_testing) je záměrná sada voleb, co testovat, na jaké úrovni, jak automaticky a s jakou jistotou, aby váš tým mohl rychle měnit kód, aniž by jej rozbil. Testy jsou to, co velké organizaci umožňuje nasazovat často a bezpečně. Kódují očekávané chování, zachycují regrese a dávají inženýrům jistotu k [refaktorování](https://en.wikipedia.org/wiki/Code_refactoring). Bez souvislé strategie se testování zpravidla zvrhne jedním ze dvou špatných směrů: chybí (vývoj poháněný strachem a pomalý) nebo je nafouklé (tisíce pomalých, nestabilních testů, kterým nikdo nevěří).

U velkého týmu záleží na strategii víc než na jakémkoli jednotlivém testu. Stovky inženýrů pracujících ve sdílené kódové základně potřebují rychlou, spolehlivou záchrannou síť. Bez ní je každá změna riziková a každé vydání se mění v ruční utrpení. Testy také fungují jako spustitelná dokumentace zamýšleného chování, což je k nezaplacení, jakmile původní autoři odešli. Strategie rozhoduje, zda je vaše sada testů aktivem, které zrychluje dodávky, nebo závazkem, který je brzdí.

V podnikovém a státním kontextu má testování extra váhu. Předpisy mohou vyžadovat zdokumentované pokrytí testy a důkazy. Bezpečnostně kritické systémy a systémy obrácené k občanům vyžadují vysokou jistotu. Testování přístupnosti a bezpečnosti může být ze zákona povinné. Strategie proto musí vyvažovat rychlost, jistotu, náklady a soulad a musí zacházet s pokrytím jako se signálem, ne s cílem k zmanipulování.

## Klíčové zásady

- Testujte, abyste získali jistotu ke změně, ne abyste dosáhli čísla.
- Dávejte přednost rychlým, spolehlivým, izolovaným testům. Pomalé nebo nestabilní testy podkopávají důvěru, která činí sadu užitečnou.
- Posouvejte testy na nejnižší úroveň, která dává skutečnou jistotu, a pomalé, široké testy si ponechte pro skutečné integrační riziko.
- Nestabilní test je rozbitý test. Zacházejte s nestabilitou jako s prvotřídní vadou.
- Pokrytí je signál, ne cíl. Vysoké pokrytí triviálního kódu dokazuje málo.
- Testujte chování a smlouvy, ne implementační detaily, aby vaše testy přežily refaktorování.
- Zahrňte testování nefunkčních vlastností (přístupnost, výkon, bezpečnost) do strategie, ne jako dodatečný nápad.

## Doporučení

### Používejte testovací pyramidu jako výchozí volbu a znejte její kritiku

Výchozí volbou je mnoho rychlých [jednotkových testů](https://en.wikipedia.org/wiki/Unit_testing), méně [integračních testů](https://en.wikipedia.org/wiki/Integration_testing) a malý počet end-to-end testů, protože s rozsahem rostou náklady i křehkost. Znejte i kritiku: tvar by měl následovat vaši architekturu, ne dogma. Systém silně založený na službách může potřebovat větší integrační vrstvu („testovací trofej“) a skutečným cílem je jistota na jednotku nákladů a rychlosti, ne konkrétní silueta. Ať děláte cokoli, vyhněte se obrácené pyramidě převážně pomalých end-to-end testů.

### Přijměte TDD, BDD a vývoj řízený specifikací tam, kde pomáhají

Použijte [vývoj řízený testy](https://en.wikipedia.org/wiki/Test-driven_development) (TDD) k řízení návrhu a zajištění testovatelnosti, zejména u složité logiky. Je to stejně tak disciplína návrhu jako testování. Použijte [vývoj řízený chováním](https://en.wikipedia.org/wiki/Behavior-driven_development) (BDD) k vyjádření testů v jazyce domény sdíleném se zainteresovanými stranami, což je cenné pro kritéria přijetí v regulovaných prostředích nebo prostředích bohatých na požadavky. Vývoj řízený specifikací jde o krok dál: bere spustitelnou specifikaci (dohodnuté chování vyjádřené jako příklady) jako jediný zdroj pravdy, který implementaci vede i ověřuje. Zazáří tam, kde musí být požadavky dohledatelné k důkazům přijetí, jako ve státních a regulovaných programech. Se všemi třemi souvisí **[shift-left testování](https://en.wikipedia.org/wiki/Shift-left_testing)**: posunutí ověřování co nejdříve v životním cyklu, psaní testů vedle kódu nebo před ním a jejich průběžné spouštění, takže vady zachytíte, když je nejlevnější je opravit, ne v pozdních testovacích fázích nebo v produkci. Nic z toho není povinné všude. Aplikujte to tam, kde to přidává jasnost.

### Použijte pokročilé techniky pro kód s vysokou hodnotou

Použijte testování založené na vlastnostech ke kontrole invariantů nad mnoha generovanými vstupy, což zachytí okrajové případy, které testy založené na příkladech minou. Použijte [fuzz testování](https://en.wikipedia.org/wiki/Fuzzing) na parsery a hranice nedůvěryhodného vstupu k nalezení pádů a bezpečnostních chyb. Použijte [mutační testování](https://en.wikipedia.org/wiki/Mutation_testing) k měření, zda vaše testy skutečně detekují vložené chyby, což je mnohem lepší signál kvality než holé pokrytí. Snapshot testování používejte uvážlivě pro serializovaný výstup a střežte se pasti slepého znovuschvalování snapshotů.

### Řiďte testovací data a používejte syntetická data

Činte testy deterministickými řízenými, izolovanými testovacími daty a vyhněte se sdíleným měnitelným fixturám, které testy spojují dohromady. Generujte [syntetická data](https://en.wikipedia.org/wiki/Synthetic_data), která odrážejí charakteristiky produkce, aniž by odhalovala skutečné osobní údaje, což je nezbytné tam, kde pravidla ochrany soukromí zakazují používat produkční data v testovacích prostředích. Poskytněte továrny nebo buildery, aby si každý test mohl sestavit přesně ta data, která potřebuje.

### Zacházejte s nestabilními testy jako s vadami

Detekujte nestabilitu automaticky, přesuňte nestabilní testy mimo blokující cestu a opravte je nebo smažte v termínu. Sada, která selhává náhodně, učí inženýry ignorovat selhání, což ničí celou její hodnotu. Sledujte míry nestability a učiňte spolehlivost výslovnou metrikou kvality samotné sady testů.

### Používejte pokrytí jako signál a přidejte testování nefunkčních vlastností

Měřte pokrytí k nalezení netestovaných oblastí, ale nedělejte z něj tvrdý cíl, který zve k manipulaci testy bez tvrzení. Doplňte jej mutačním testováním pro hloubku. Zabudujte do pipeline testování přístupnosti (automatické kontroly plus ruční audity), testování výkonu (základní hodnoty zátěže a latence s detekcí regresí) a testování bezpečnosti (skenování závislostí, [statická analýza](https://en.wikipedia.org/wiki/Static_program_analysis) a dynamické testování).

## Kompromisy: výhody a nevýhody

| Typ testu / praxe | Výhody | Nevýhody |
|---|---|---|
| Jednotkové testy | Rychlé, přesné, levné, stabilní | Míjejí chyby integrace a na úrovni systému |
| Integrační testy | Zachycují vady rozhraní a propojení | Pomalejší; více příprav; křehčí |
| End-to-end testy | Nejvyšší jistota ve skutečném chování | Pomalé, nestabilní, drahé na údržbu |
| TDD | Lepší návrh, zaručená testovatelnost | Křivka učení; zpočátku působí pomalu |
| Testování založené na vlastnostech | Nalézá okrajové případy, kóduje invarianty | Vyžaduje uvažování ve vlastnostech; těžší na psaní |
| Mutační testování | Skutečná míra účinnosti testů | Výpočetně náročné; pomalé na spuštění |
| Vysoký cíl pokrytí | Odhaluje netestovaný kód | Manipulovatelné; může motivovat málo hodnotné testy |

Základním kompromisem je jistota versus rychlost a náklady. Širší testy dávají větší jistotu, ale běží pomaleji a rozbíjejí se častěji. Užší testy jsou rychlé a stabilní, ale míjejí vady na úrovni systému. Správná směs maximalizuje jistotu na sekundu zpětné vazby a na hodinu údržby. A přetestování je skutečný způsob selhání: nafouklá sada redundantních, pomalých, křehkých testů může stát víc než chyby, kterým brání.

## Otázky k diskusi s týmem

1. **Které testy nefunkčních vlastností, přístupnosti, výkonu a bezpečnosti, mají blokovat vydání a které mají jen hlásit?** Tato kapitola tvrdí, že testování nefunkčních vlastností patří do strategie, ne jako dodatečný nápad, a poznamenává, že přístupnost může být ze zákona povinná a bezpečnostní testování může být součástí důkazů pro oprávnění k provozu. U velkého systému nebo systému obráceného k občanům blokující brána zpomaluje dodávky, ale vada přístupnosti nebo bezpečnosti nalezená v produkci nese náklady na nápravu, reputaci a právní náklady, které test převyšují. Přineste signály, které o tom rozhodují: vaši regulační expozici, zda je systém obrácen k občanům a jak často tyto vady dnes unikají do produkce. Učiňte zákonem vyžadované kontroly blokujícími a nechte kontroly s nižším rizikem hlásit s trendem, aby brána odrážela skutečné riziko, ne dogma. Odpověď přímo určuje, co lze a nelze sloučit.

2. **Nastavujete tvrdé procento pokrytí jako bránu, a pokud ano, co brání inženýrům v jeho manipulaci testy bez tvrzení?** Kapitola je pevná v tom, že pokrytí je signál, ne cíl, že vysoké pokrytí triviálního kódu dokazuje málo a že tvrdý cíl zve k manipulaci. Jediné číslo vnucené napříč velkou organizací spolehlivě produkuje testy, které kód spouštějí, aniž by cokoli tvrdily, což zvyšuje metriku a snižuje skutečnou jistotu. Přineste do diskuse lepší signál: skóre mutačního testování na vašich nejhodnotnějších modulech, které měří, zda testy skutečně detekují vložené chyby. Používejte pokrytí k nalezení netestovaných oblastí a mutační testování pro hloubku a odolejte proměně obojího v cíl, který vedení sleduje izolovaně. Rozhodněte, kde číslo skutečně pomáhá a kde jen zve k divadlu.

3. **Jaká je vaše politika, když sada testů naroste příliš pomalá na to, aby na ni inženýři čekali?** Základním kompromisem této kapitoly je jistota versus rychlost a náklady a přetestování pojmenovává jako skutečný způsob selhání, kde nafouklá, redundantní, pomalá sada stojí víc než chyby, kterým brání. U velkého týmu je doba běhu sady sdílenou daní placenou při každé změně a sada, kterou se lidé naučí obcházet, ztrácí veškerou hodnotu. Přineste důkazy: čas CI na hodinách, nejpomalejší testy a kolik redundantního end-to-end pokrytí duplikuje levnější jednotkové testy. Posuňte testy na nejnižší úroveň, která dává skutečnou jistotu, paralelizujte a smažte redundantní pomalé testy v termínu. Cílem je optimalizovat jistotu na sekundu zpětné vazby, ne holý počet testů.

4. **Když se test stane nestabilním, kdo jej vlastní, jak rychle musí být opraven nebo smazán a co ten termín vynucuje?** Tato kapitola zachází s nestabilním testem jako s rozbitým testem, prvotřídní vadou, protože sada, která selhává náhodně, učí velký tým ignorovat červené buildy a tiše ničí záchrannou síť, na které všichni závisejí. Konkurující tlak je skutečný: karanténa nestabilního testu dnes odblokuje dodávky, ale riskuje zamaskování skutečné občasné chyby, zatímco blokování kvůli němu zastaví stovky inženýrů kvůli selhání, které může být čistý šum. Přineste důkazy, které to rozhodnou: vaši současnou míru nestability, jak dlouho testy sedí v karanténě, než se jich někdo dotkne, a kolik testů v karanténě se ukázalo skrývat skutečnou vadu. Přidělte vlastníka každému testu v karanténě, stanovte tvrdý termín opravy nebo smazání a sledujte spolehlivost jako výslovnou metriku samotné sady. V podnikovém a státním prostředí, kde je zelený build součástí důkazu o vydání, je nespravovaná hromada v karanténě také auditním závazkem, protože dodáváte na signál, kterému jste si soukromě dohodli nevěřit.

5. **Smíte používat produkční data v testovacích prostředích, a pokud ne, jak vygenerujete syntetická data dost věrná k zachycení skutečných vad?** Kapitola je přímá v tom, že pravidla ochrany soukromí často zakazují skutečné osobní údaje v testu a že syntetická data musí odrážet charakteristiky produkce, jinak vaše testy dávají falešnou jistotu. U velké organizace je napětí mezi věrností a souladem: produkční data zachytí chaotické okrajové případy, které syntetická data míjejí, ale každá jejich kopie násobí vaši expozici a povinnosti. Přineste konkrétní údaje: které datové sady nesou osobní nebo regulované údaje, co vaše pravidla soukromí a umístění dat skutečně vyžadují a jak dobře vaše současné fixtury reprodukují rozložení a okrajové případy vídané v produkci. Standardizujte továrny nebo buildery, aby si každý test sestavil přesně ta data, která potřebuje, a investujte do syntetického generování, které odpovídá skutečným demografickým a objemovým rozložením. Ve státních a regulovaných programech není používání dat občanů v testovacím prostředí zkratkou, je to hlášené porušení, takže datová strategie musí být vyřešena dříve, než se postaví první prostředí.

6. **Kde by měly být TDD, BDD nebo vývoj řízený specifikací očekávány, a ne volitelné, a kdo rozhoduje?** Tato kapitola je prezentuje jako disciplíny k uplatnění tam, kde přidávají jasnost, ne jako mandáty pro každý řádek kódu, přesto velký tým těží ze sdíleného výchozího nastavení, aby se praxe netříštila tým od týmu. Kompromis je mezi přínosy návrhu a dohledatelnosti (spustitelné specifikace, které mohou revidovat experti na politiku, testy, které přežijí refaktorování) a skutečnou křivkou učení a předběžným zpomalením, které činí plošný mandát kontraproduktivním. Přineste důkazy k vymezení: které moduly nesou složitou logiku nebo vysoké míry selhání změn, kde musí být kritéria přijetí dohledatelná k požadavkům a co týmy, které je už praktikují, hlásí o rychlosti a mírách vad. Očekávání si vyhraďte pro složitou logiku a oblasti bohaté na požadavky a nechte jednodušší kód rozhodnout samo. V regulovaných a státních programech, kde musí být software dohledatelný k zákonu, který implementuje, je vývoj řízený specifikací se spustitelnými důkazy přijetí méně preferencí než cestou k oprávnění k provozu, takže výslovně pojmenujte, kde je vyžadován.

## Pohled podle sektoru

**Startup.** Malý tým si nemůže dovolit QA, takže ať sada zaslouží svou existenci: rychlé jednotkové testy při každém commitu plus pár end-to-end testů nad jedinou cestou, která živí firmu, a nic, co nebudete udržovat. Přeskočte cíle pokrytí a testujte logiku, jejíž rozbití se nejvíc bojíte, abyste mohli dodávat několikrát denně bez ruční regresní kontroly. Nestabilní test opravte týž den, protože v této fázi je sada, kterou se tým naučí ignorovat, horší než žádná sada.

**Malá firma.** Bez dedikovaného testovacího inženýra a s napjatým rozpočtem se opřete o testování zabudované ve frameworcích a nástrojích, které už provozujete, místo vlastního nástroje, který nedokážete podporovat. Upřednostněte hrstku kontrol, které chrání příjmy a důvěru zákazníků, a použijte hostované CI, abyste neudržovali infrastrukturu sestavení sami. Skenování přístupnosti a bezpečnosti raději kupte jako službu, než je stavěli, protože jediná zmeškaná vada může stát víc než rok nástroje.

**Podnik.** Napříč mnoha týmy je problémem strategie konzistence: sdílená výchozí pyramida, automatická karanténa nestabilních testů a brány nefunkčních vlastností, které znamenají všude totéž, takže zelený build je důvěryhodný bez ohledu na to, kdo jej vyprodukoval. Rozpočtujte dobu běhu sady jako sdílenou daň a agresivně paralelizujte, protože čas CI na hodinách platí každý inženýr při každé změně. Řiďte skóre pokrytí a mutací jako signály portfolia s jasným vlastnictvím, ne jako čísla, která vedení sleduje izolovaně.

**Státní správa.** Zadávání zakázek a dohled činí z testování důkaz, nejen inženýrskou hygienu. Vyjádřete pravidla nároku a politiky jako spustitelné specifikace revidované doménovými experty, abyste mohli dohledat software k zákonu, který implementuje, a učiňte testování přístupnosti a bezpečnosti blokujícím, protože je ze zákona povinné a je součástí důkazů pro oprávnění k provozu. Používejte syntetická data generovaná tak, aby odpovídala skutečným rozložením, protože data občanů v testovacím prostředí jsou hlášeným porušením, a držte testovací artefakty auditovatelné, aby externí recenzent mohl potvrdit, co přesně bylo ověřeno.

## Příklady

**Startup.** Pětičlenný startup si nemůže dovolit tým QA, a tak se opírá o rychlou sadu jednotkových testů spouštěnou při každém commitu plus pár end-to-end testů pokrývajících cestu od registrace k pokladně, která živí firmu. Zakladatelé přeskočí vyčerpávající pokrytí a místo toho testují logiku, jejíž rozbití se nejvíc bojí, což jim umožňuje dodávat několikrát denně bez ruční regresní kontroly. Když nestabilní test začne selhávat náhodně, opraví jej týž den, protože sada, kterou se tým naučí ignorovat, je horší než žádná sada ve fázi, kde je důvěra vším.

**Podnik.** Velká e-commerce platforma udržuje tisíce rychlých jednotkových testů běžících při každém commitu během minut, soustředěnou sadu integračních testů kolem hranic plateb a zásob a malou sadu end-to-end testů pro kritické cesty pokladnou. Nestabilní end-to-end testy se automaticky dávají do karantény a přidělují k opravě. Protože inženýři sadě věří, nasazují mnohokrát denně v jistotě, že červený build znamená skutečný problém.

**Státní správa.** Národní systém dávek fungující pod regulačním dohledem používá BDD k vyjádření pravidel nároku jako spustitelných specifikací revidovaných experty na politiku, což dává dohledatelný důkaz, že software implementuje zákon. Používá syntetická data generovaná tak, aby odpovídala skutečným demografickým rozložením, protože pravidla soukromí zakazují data občanů v testovacích prostředích. Testování přístupnosti je povinné a blokuje vydání, protože služba musí být použitelná pro všechny občany. A bezpečnostní testování je součástí důkazů pro oprávnění k provozu (ATO), formální schválení k provozu systému v produkci.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratností testování je schopnost měnit software rychle a bezpečně, což je základ trvalé rychlosti dodávek. Důvěryhodná automatizovaná sada nahrazuje pomalé, drahé ruční [regresní testování](https://en.wikipedia.org/wiki/Regression_testing) a zachycuje vady, když je nejlevnější je opravit, před vydáním místo v produkci. V regulovaném systému nebo systému obráceném k občanům převyšují náklady na produkční vadu (náprava, reputace a potenciální právní expozice) náklady na testy, které by ji zachytily.

Náklady přijetí jsou skutečné: píšete a udržujete testy a budujete infrastrukturu [průběžné integrace](https://en.wikipedia.org/wiki/Continuous_integration) (CI). Ale náklady netestování jsou vyšší a kumulují se: vývoj poháněný strachem, který zpomalí na šnečí tempo, časté regrese a ruční procesy vydávání, které neškálují. Existuje i cena přetestování, takže argument je pro dobře navrženou strategii, ne pro maximální počet testů. K přesvědčení vedení propojte sadu s četností nasazování, mírou selhání změn a střední dobou zotavení a vyčíslete úsilí ručního testování, které nahrazuje, a produkční incidenty, kterým předchází.

## Antivzory a úskalí

- **Testování ve tvaru kornoutu zmrzliny:** převážně pomalé end-to-end testy nad tenkou základnou jednotkových; pomalé, nestabilní, drahé.
- **Pokrytí jako cíl:** honba za procentem pomocí testů bez tvrzení nebo triviálních testů, které nic nedokazují.
- **Testování implementačních detailů:** testy svázané s vnitřky, které se rozbíjejí při každém refaktorování a odrazují od změn.
- **Tolerovaná nestabilita:** náhodná selhání, která učí tým ignorovat červené buildy.
- **Sdílená měnitelná testovací data:** testy, které se navzájem ruší a selhávají nepředvídatelně.
- **Používání produkčních dat v testu:** porušení soukromí a souladu čekající na své uskutečnění.
- **Přeskočené testování nefunkčních vlastností:** přístupnost, výkon a bezpečnost objevené až v produkci.
- **Nedůvěryhodná sada:** natolik nespolehlivá, že ji inženýři běžně spouštějí znovu nebo obcházejí, čímž ruší její účel.

## Model zralosti

- **Úroveň 1, Zahájení:** Testování je ruční a reaktivní; automatizované pokrytí je minimální; regrese jsou časté a zachycují se pozdě, často uživateli spíše než sadou.
- **Úroveň 2, Rozvoj:** Existují automatizované jednotkové a některé integrační testy, ale sada je pomalá nebo nestabilní, důvěra je nízká a praxe se tým od týmu značně liší.
- **Úroveň 3, Standardizace:** Vyvážená, rychlá, spolehlivá sada brání každou změnu; zdokumentovaná výchozí pyramida, politika nestabilních testů a testování nefunkčních vlastností (přístupnost, výkon, bezpečnost) jsou vynucovány konzistentně napříč týmy.
- **Úroveň 4, Řízení:** Zdraví sady se měří a řídí proti základním hodnotám; míra nestability, čas CI na hodinách, skóre mutací na vysoce hodnotných modulech a míra uniklých vad se sledují a revidují; pokrytí je jedním signálem z několika a brány se spouštějí na základě důkazů, ne názoru.
- **Úroveň 5, Orchestrace:** Pokročilé techniky (založené na vlastnostech, mutační, fuzz) míří na kód s vysokou hodnotou; testování je integrováno s metrikami dodávek, jako je četnost nasazování, míra selhání změn a střední doba zotavení; organizace průběžně přetváří sadu podle své architektury a rizika, ruší redundantní testy a investuje tam, kde důkazy ukazují, že vady stále unikají.

## Náměty k diskusi

- Jaký tvar vaše rozložení testů skutečně má a odpovídá vaší architektuře a riziku?
- Jak rozhodnete, kdy si část kódu zaslouží testování založené na vlastnostech nebo mutační testování místo testů na příkladech?
- Jaká je vaše politika pro nestabilní testy a je skutečně vynucována?
- Jak generujete realistická syntetická data, aniž byste prozradili citlivé informace?
- Kde vám pokrytí skutečně pomáhá a kde bylo zmanipulováno?
- Jak by se mělo revidovat testy generované AI, aby přidávaly jistotu, ne šum?

## Hlavní poznatky

- Testujte, abyste získali jistotu ke změně; optimalizujte jistotu na jednotku rychlosti a nákladů.
- Používejte pyramidu jako výchozí volbu, ale tvarujte testování podle své architektury.
- Zacházejte s nestabilními testy jako s vadami a s pokrytím jako se signálem, ne cílem.
- Aplikujte pokročilé techniky tam, kde hodnota ospravedlňuje náklady.
- Zahrňte do strategie testování přístupnosti, výkonu a bezpečnosti a používejte syntetická data k ochraně soukromí.

## Reference a další četba

- Kent Beck, *Test-Driven Development: By Example*
- Lisa Crispin and Janet Gregory, *Agile Testing: A Practical Guide for Testers and Agile Teams*
- Gerard Meszaros, *xUnit Test Patterns: Refactoring Test Code*
- Michael Feathers, *Working Effectively with Legacy Code*
- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate: The Science of Lean Software and DevOps*
- Martin Fowler, articles on the Test Pyramid and test-related patterns
