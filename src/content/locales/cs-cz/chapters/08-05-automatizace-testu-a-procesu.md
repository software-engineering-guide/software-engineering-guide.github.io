# 8.5 Automatizace testů a procesů

## Přehled a motivace

Automatizace testů a procesů je praxe nahrazování opakované ruční inženýrské a provozní práce spolehlivými postupy vykonávanými strojem. Na straně testování to znamená [automatizaci testování](https://en.wikipedia.org/wiki/Test_automation): automatizované testovací sady běžící průběžně k ověření správnosti, výkonu a bezpečnosti. Na straně procesů se rozšiřuje na okolní soustrojí dodávání a provozu softwaru: sběr dokladů o souladu, provádění provozních runbooků, nápravu známých problémů a vynucování správy, bezpečnosti a kontroly nákladů. Sjednocující myšlenka je prostá. Cokoli se dělá opakovaně a předvídatelně, má být kodifikované, aby to běželo konzistentně, rychle a bez lidské dřiny.

Pro velké týmy je automatizace jediný způsob, jak zabránit, aby se kvalita a kontrola v měřítku zhroutily. Ruční testování nestíhá tempo stovek inženýrů dělajících tisíce změn. Stává se úzkým hrdlem a jeho pokrytí je nekonzistentní a nespolehlivé. Trpí i ruční provozní postupy. Restart služby, rotace přihlašovacího údaje a sběr auditních dokladů jsou pomalé a chybové, když je unavení lidé dělají pod tlakem napříč velkou krajinou. Automatizace této práce dělá výsledky opakovatelnými. Také uvolňuje zkušené inženýry, aby se soustředili na problémy náročné na úsudek, které lidský vhled skutečně potřebují.

V podnikovém a státním kontextu je automatizace také klíčem k udržitelnému souladu. Regulované organizace musejí neustále dokazovat, že kontroly existují a doklady se sbírají. Dělat to ručně je drahé, pomalé a náchylné k mezerám. Automatizace sběru dokladů a vynucování kontrol mění soulad z pravidelného požárního poplachu v průběžnou, ověřitelnou vlastnost systému. Tento přístup „soulad jako kód“ snižuje náklady a zároveň posiluje ujištění, které auditoři a regulátoři vyžadují.

## Klíčové zásady

- Automatizujte práci opakovanou, předvídatelnou a založenou na pravidlech; lidské úsilí si nechte na úsudek.
- Automatizované testy udělejte rychlé, spolehlivé a deterministické, jinak se budou ignorovat.
- Testy spouštějte paralelně a posouvejte dřív, aby zpětná vazba zůstala rychlá, jak sada roste.
- Provozní postupy kodifikujte jako [runbooky](https://en.wikipedia.org/wiki/Runbook) v kódu, aby byly verzované, testovatelné a spustitelné.
- Upřednostňujte dobře integrovanou automatizaci před křehkými skripty přišroubovanými na systémy zvenčí.
- Doklady o souladu vytvářejte automaticky jako vedlejší produkt běžných postupů.
- U vysoce rizikových akcí nechte člověka ve smyčce; automatizujte nejdřív bezpečné a rutinní.

## Doporučení

### Postavte rychlou, spolehlivou a paralelní testovací infrastrukturu

Testovací sada je cenná jen tehdy, když jí inženýři věří a vrací zpětnou vazbu rychle. Investujte do testovací infrastruktury, která spouští sady paralelně na mnoha pracovnících, takže celkový skutečný čas zůstává nízký, i když počet testů roste do tisíců. Sadu strukturujte jako pyramidu: mnoho rychlých [jednotkových testů](https://en.wikipedia.org/wiki/Unit_testing), méně integračních a malý počet testů od konce do konce. Pak většina zpětné vazby přichází do vteřin. Nestabilní testy nelítostně odstraňujte. Občas selhávající test je horší než žádný, protože učí inženýry selhání ignorovat. Poskytujte pomíjivá prostředí na požádání, aby integrační testy a testy od konce do konce běžely proti realistické izolované infrastruktuře.

### Automatizujte vydání, soulad a sběr dokladů

Rozšiřte automatizaci za testování do postupu vydávání a souladu. Ať pipeline automaticky vytváří artefakty, které auditoři potřebují: záznamy o tom, kdo změnu schválil, jaké testy proběhly a prošly, co našly bezpečnostní skeny a který přesně artefakt byl nasazen. S kontrolami zacházejte jako s kódem, aby se požadované kontroly vynucovaly jednotně a jejich výsledky se zaznamenávaly. Tento „soulad jako kód“ mění sběr dokladů z ručního shonu před auditem v průběžný a stále aktuální záznam. Také činí postoj systému k souladu kdykoli pozorovatelným.

### Přijměte ChatOps a runbooky v kódu

Provozní postupy kodifikujte jako spustitelné runbooky ve správě verzí, ne jako prozaické dokumenty, které zastarávají. Kde je postup bezpečný a dobře pochopený, zapojte ho do automatizace, která ho umí spustit na požádání. ChatOps přináší tyto operace do sdíleného chatového rozhraní, takže operátoři spouštějí a sledují automatizované akce v transparentním, spolupracujícím a zaznamenaném rozhovoru. To zviditelňuje provoz celému týmu a vytváří automatický záznam o tom, co se udělalo. Také snižuje laťku, aby méně zkušení inženýři spouštěli postupy bezpečně, protože automatizace kóduje správné kroky.

### Automatizovanou nápravu zavádějte opatrně

U dobře pochopených opakujících se problémů stavějte automatizovanou nápravu, která odhalí stav a uplatní známou opravu, například restartuje spadlý proces, škáluje při zátěži, uvolní plný disk nebo přepne komponentu. Začněte nápravami s nízkým rizikem a vysokou jistotou. U čehokoli s velkým dosahem škody vyžadujte lidské potvrzení. Automatizovaná náprava zkracuje střední dobu obnovy a odstraňuje opakovanou únavu z upozornění. Musí však stát na pevné detekci a mít pojistky, protože automatizace jednající na falešný signál může incident zesílit. Každou automatizovanou akci zaznamenávejte, aby si operátoři udrželi plný přehled a mohli zasáhnout.

### Správně umístěte robotickou automatizaci procesů (RPA)

[Robotická automatizace procesů](https://en.wikipedia.org/wiki/Robotic_process_automation) ovládá stávající uživatelská rozhraní a aplikace a automatizuje úkoly napodobováním kliknutí a stisků kláves, jaké by dělal člověk. RPA má legitimní místo jako most pro starší nebo cizí systémy, které nevystavují žádné API a jinak je integrovat nelze. Pro takové případy ji používejte pragmaticky, ale znejte její meze. Automatizace řízená rozhraním je ze své povahy křehká: rozbije se vždy, když se rozhraní změní, a neřeší základní chybějící integraci. Kde je k dispozici řádné API nebo integrace, upřednostněte je. RPA berte jako taktickou výpomoc, ne strategický základ, a plánujte její nahrazení, jak se systémy modernizují.

### Automatizujte správu, bezpečnost a kontrolu nákladů

Organizační kontroly kódujte jako automatizované kontroly běžící průběžně: pravidla jako kód pro mantinely infrastruktury, automatizované bezpečnostní skenování v pipelines a automatizovanou detekci nákladových anomálií a nečinných zdrojů. Automatizace správy dělá kontroly jednotnými a neobejitelnými a škáluje na objem změn, který ruční revize nikdy nepokryje. Týž přístup, který vynucuje bezpečnostní politiku, umí upozornit na splašený účet za cloud nebo chybějící povinný štítek. Správa se posouvá od periodického ručního auditu k nepřetržitému automatizovanému mantinelu.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody | Nejlépe sedí |
|---|---|---|---|
| Široké automatizované testování | Rychlá konzistentní zpětná vazba; umožňuje změnu | Náklady stavby a údržby; riziko nestabilit | Všechny týmy ve velkém |
| Soulad jako kód | Průběžné doklady připravené k auditu | Počáteční inženýrství kódování kontrol | Regulované organizace |
| Runbooky v kódu + ChatOps | Opakovatelný, viditelný a zaznamenaný provoz | Úsilí kódovat a udržovat | Týmy s reálnou provozní zátěží |
| Automatizovaná náprava | Rychlejší obnova; méně dřiny | Riziko při chybné detekci | Dobře pochopené opakující se problémy |
| RPA (automatizace rozhraní) | Přemostí systémy bez API | Křehká; zakrývá mezery v integraci | Starší systémy jako výpomoc |
| Automatizovaná správa | Jednotné neobejitelné kontroly | Úsilí psát a ladit politiky | Velké řízené krajiny |

Ústředním kompromisem je počáteční investice proti průběžné dřině a riziku. Automatizace vždy stojí úsilí postavit a udržovat. Špatně postavená automatizace, ať to jsou nestabilní testy, křehké RPA nebo náprava spouštěná špatnými signály, může být horší než žádná, protože nahlodává důvěru nebo zesiluje selhání. Disciplína je trojí: automatizujte skutečně opakovatelné a spolehlivé, investujte do toho, aby tato automatizace byla důvěryhodná, a nechte lidi ve smyčce tam, kde to vyžaduje úsudek nebo vysoké riziko. Je-li provedena dobře, automatizace se mnohonásobně vrátí. Je-li provedena nedbale, stává se závazkem sama o sobě.

## Otázky k diskusi s týmem

1. **Běží vaše integrační testy a testy od konce do konce proti realistickým pomíjivým prostředím, nebo proti sdílenému stagingovému stroji, o který všichni bojují?** Izolovaná prostředí na požádání pro každý pull request nechávají integrační testy a testy od konce do konce procvičit realistickou infrastrukturu, aniž by si týmy blokovaly práci nebo znečišťovaly sdílený stav. Jediné sdílené stagingové prostředí se s přibývajícími týmy stává úzkým hrdlem a zdrojem nestabilních selhání závislých na pořadí. Rozhodněte, zda umíte pomíjivá prostředí spouštět, co stojí a které testy je skutečně potřebují oproti rychlé náhradě v paměti. Přineste data: jak často je staging obsazený, kolik selhání pochází z rušení ve sdíleném prostředí a současný skutečný čas integrační vrstvy. Odpověď utváří jak spolehlivost testů, tak rychlost, s níž horní vrstvy pyramidy vracejí zpětnou vazbu.

2. **Jsou provozní postupy kodifikované jako runbooky v kódu a zpřístupněné přes ChatOps, nebo stále žijí jako zastarávající próza?** Kodifikované runbooky ve správě verzí jsou testovatelné a spustitelné a jejich spouštění přes sdílené chatové rozhraní dělá každou akci viditelnou a automaticky zaznamenanou. To snižuje laťku, aby méně zkušený inženýr v pohotovosti jednal bezpečně, protože automatizace kóduje správné kroky, místo aby se spoléhalo na kmenovou paměť. Rozhodněte, které postupy jsou natolik bezpečné a pochopené, že je zapojíte jako první, a jak zůstane člověku možnost zasáhnout. U velké krajiny tato transparentnost zároveň slouží jako auditní záznam, kdo co a kdy udělal. Přineste současné runbooky, označte zastaralé a vyberte dva nebo tři nejčastěji spouštěné postupy ke kodifikaci jako první.

3. **Které bezpečnostní skeny a kontroly politik v pipeline blokují sloučení a které jen varují?** Automatizovaná správa stojí za stavbu jen tehdy, jsou-li kontroly neobejitelné, protože kontrola, která jen varuje, se pod tlakem termínu ignoruje přesně jako pravidlo ve wiki. Kontrolu po kontrole rozhodněte, co blokuje a co varuje: kritická zranitelnost nebo chybějící šifrovací štítek nejspíš blokuje, zatímco stylový nález nižší závažnosti může jen varovat. V měřítku je to způsob, jak vynucovat bezpečnostní a nákladové mantinely jednotně na objemu změn, který ruční revize nepokryje. Přineste současný inventář kontrol, u každé označte, zda blokuje, nebo doporučuje, a pak proberte míru falešných poplachů, protože hlučná blokující kontrola učí lidi vyžadovat výjimky. Hranice mezi blokováním a varováním je místem, kde vaše správa buď má zuby, nebo ne.

4. **Které automatizované nápravy jsme ochotni nechat jednat bez předchozího lidského potvrzení a jaký je dosah škody, je-li detekce chybná?** Automatizovaná náprava zkracuje dobu obnovy a únavu z upozornění, ale oprava spuštěná falešným signálem může drobný zádrhel proměnit v úplný výpadek, takže rozhodnutí, co běží bez dozoru, je rozhodnutím o riziku, ne o pohodlí. Zvažte protilehlé tahy: akce bez dozoru je nejrychlejší, ale nejriskantnější, zatímco potvrzení s člověkem ve smyčce je bezpečnější, ale znovu zavádí zpoždění a dřinu, které jste chtěli odstranit. Přineste kandidátské nápravy seřazené podle četnosti a nejhoršího dosahu škody, historickou míru falešných poplachů detekce za každou a to, zda je každá akce zaznamenaná a vratná. U velkého podniku nebo státní krajiny přidejte formální pravomoc ke změně a plán návratu pro vše, co sahá na produkční data nebo služby pro občany, protože automatickou nápravu, kterou nelze auditovat ani vrátit, vás regulátor donutí vypnout.

5. **Jak financujeme a přidělujeme vlastnictví údržby automatizace, aby se nerozpadla v závazek?** Testy, runbooky, kontroly politik i boti RPA hnijí, jak se mění systémy kolem nich, a zanedbaná automatizace je horší než žádná: zastaralý runbook dává falešnou jistotu v krizi a rozbitý bot RPA potichu zahazuje práci. Napětím je, že údržba soupeří s prací na funkcích o tytéž inženýry a je neviditelná, dokud se něco nerozbije, takže se pod tlakem termínu vyškrtává jako první. Přineste současný inventář automatizačních aktiv, backlog nestabilních testů a rozbitých botů a poctivý odhad hodin inženýrů, které už dnes padají na údržbu, oproti rozpočtovaným. V podnikovém nebo státním prostředí jmenujte odpovědného vlastníka každé kritické automatizace a její údržbu financujte jako výslovnou položku, protože auditoři a revize incidentů se zeptají, kdo odpovídal, když neudržovaná kontrola tiše selhala.

6. **Jaký je u každého staršího systému, který automatizujeme pomocí RPA, konkrétní plán a spouštěč, jimiž ji nahradíme skutečnou integrací?** RPA je legitimní most pro systémy bez API, ale most bez plánu sjezdu potichu ztvrdne v trvalou křehkou infrastrukturu, která se rozbije při každé změně rozhraní a zakoření právě tu integrační mezeru, kterou měla přemostit. Kompromis je skutečný: RPA dodá hodnotu rychle a levně hned, zatímco řádná integrace přes API stojí víc předem, ale vydrží, takže disciplína je brát RPA jako termínovanou půjčku, ne nákup. Přineste seznam botů RPA v produkci, systémy, na nichž každý závisí, jak často se rozbíjejí a zda je modernizace nebo integrace podkladového systému skutečně financovaná a naplánovaná. U podnikových a státních krajin s desítky let starými jádrovými aplikacemi svažte každého bota RPA se jmenovaným milníkem modernizace, protože RPA, která se potichu stala kritickou bez data vyřazení, je technický dluh, který se skládá každým rokem, kdy se mění rozhraní, které škrábe.

## Pohled podle sektoru

**Startup.** Se dvěma nebo třemi inženýry a bez času stavět infrastrukturu držte malou rychlou testovací pyramidu, která na každé změně proběhne za pár minut, a každý nestabilní test berte jako skutečnou chybu k opravě nebo smazání v témž týdnu. Těžké nástroje souladu a pravidla jako kód, které zatím nepotřebujete, vynechte a kodifikujte jen dvě nebo tři nejčastější provozní opravy jako jednoduché skripty spouštěné z chatu. Automatizujte to, co odstraňuje každodenní dřinu, a odolejte stavbě mašinerie správy dřív, než máte problém správy.

**Malá firma.** Bez specialisty na testování nebo platformu se opřete o automatizaci zabudovanou v nástrojích, které už platíte: vestavěné spouštěče testů CI služby, její skenovací doplňky a spravovaná prostředí místo vlastní testovací infrastruktury. Volbu koupit, nebo postavit rámujte kolem údržby, kterou reálně udržíte, protože chytrá zakázková pipeline, kterou nikdo neumí udržovat, je horší výsledek než prostší hostovaná. RPA používejte střídmě a jen tam, kde nástroj dodavatele přemostí systém, který jinak integrovat nelze.

**Podnik.** Napříč mnoha týmy jsou cílem jednotné neobejitelné kontroly v měřítku, které ruční revize nepokryje: sdílená paralelní testovací infrastruktura s pomíjivými prostředími, mantinely jako kód a doklady o souladu vytvářené automaticky z každého běhu pipeline. Standardizujte rozhraní, aby týmy znovu používaly nástroje pro nápravy a runbooky, místo aby každý vynalézal křehké skripty, a automatizaci řiďte jako vlastněné a financované portfolio s jasnými rozpočty údržby. Hlídejte, aby kontrola, která v jednom týmu jen varuje, nebyla v jiném považována za blokující, protože nekonzistentní vynucování podkopává ujištění, za které platíte.

**Státní správa.** Pravidla zadávání zakázek, povinnosti transparentnosti a mandáty nepřetržitého monitorování dělají soulad jako kód téměř nezbytným: každý běh pipeline by měl zaznamenat zkontrolované kontroly, provedené skeny a udělená schválení jako doklady odolné proti manipulaci a připravené k auditu. Upřednostněte otevřenou přenositelnou automatizaci před proprietárním uzamčením, aby budoucí smlouva mohla přejít k jinému dodavateli, a u každé nápravy dotýkající se služeb pro občany nechte odpovědného člověka. Kde desítky let starý systém vynucuje RPA, zdokumentujte ji jako záměrný dočasný most s veřejným plánem modernizace a kontroly správy u každé změny držte na povinné bezpečnostní základně.

## Příklady

**Startup.** Sedmičlenný startup udržuje štíhlou testovací pyramidu převážně rychlých jednotkových testů a několika integračních, vše běží paralelně, takže celá sada doběhne na každém pull requestu do tří minut. Když test začne být nestabilní, berou to jako skutečnou chybu a během týdne ho opraví nebo smažou, protože v tak malém týmu by jediné ignorované červené sestavení nahlodalo důvěru v celou sadu. Kodifikují také dvě nejčastější provozní opravy, restart zaseknutého pracovníka a uvolnění plného disku, jako malé skripty spouštěné ze Slacku, takže je kdokoli v pohotovosti spustí bezpečně, aniž by budil jediného inženýra, který je napsal.

**Podnik.** Velká firma elektronického obchodu provozuje sadu desítek tisíc testů rozloženou na flotilu pracovníků, takže celá sada doběhne za minuty. Pro realistické integrační testování se na každý pull request spouštějí pomíjivá prostředí. Provoz běží přes ChatOps: inženýři v pohotovosti spouštějí kodifikované runbooky z chatu a běžná selhání, jako přetížená služba, se napravují automaticky se záznamem akce k revizi. Pipeline automaticky sbírá doklady o bezpečnostních skenech a schváleních, takže roční audit čerpá ze stále aktuálního záznamu místo ručního honu za doklady.

**Státní správa.** Veřejný úřad podléhající přísným požadavkům nepřetržitého monitorování zavede soulad jako kód. Každý běh pipeline zaznamenává zkontrolované kontroly, provedené skeny a udělená schválení a vytváří doklady odolné proti manipulaci, které auditorům vyhoví na požádání. Protože jeden z jádrových systémů je desítky let stará aplikace bez API, úřad používá RPA jako záměrný most k automatizaci zadávání dat do ní, zatímco probíhá modernizace, s výslovným plánem RPA vyřadit, jakmile bude existovat řádná integrace. Automatizované kontroly správy vynucují povinnou bezpečnostní základnu u každé změny infrastruktury.

## Obchodní zdůvodnění: motivace, ROI a TCO

ROI automatizace testů a procesů se projevuje získaným časem inženýrů, rychlejším a bezpečnějším dodáváním, rychlejší obnovou po incidentech a dramaticky nižšími náklady na soulad. Automatizované testování umožňuje rychlou a sebejistou změnu, o kterou se opírá výkon dodávání. Automatizovaný provoz a nápravy snižují dřinu a prostoje, které vysávají týmy a rozpočty. Soulad jako kód umí proměnit audit z týdnů ruční přípravy v rutinní dotaz, což je úspora finanční i reputační.

Srovnání TCO váží skutečné průběžné náklady stavby a údržby automatizace proti nákladům neautomatizování. Ruční testování a provoz nestojí jen strávené hodiny. Stojí i proklouzlé vady, dlouhé incidenty, audity pohlcující odborníky a vyhoření inženýrů dělajících opakovanou dřinu. Vedení lze argument podat přímočaře: automatizace mění opakované provozní výdaje a rizika v investici jednorázovou plus údržbu, která škáluje, a kvalitu a soulad dělá průběžnými, ne epizodickými. Jednu výhradu stojí za to říci otevřeně. Automatizaci je třeba udržovat a musí se jí věřit; nefinancovaná a zanedbaná automatizace se rozpadá v závazek.

## Antivzory a úskalí

- **Tolerované nestabilní testy.** Občasná selhání ničí důvěru a učí inženýry ignorovat červené výsledky.
- **Automatizace rozbitého procesu.** Automatizovat špatný postup znamená jen dělat zmatek rychleji; nejdřív proces opravte.
- **RPA jako strategie.** Spoléhání na křehkou automatizaci rozhraní jako trvalé řešení zakrývá a zakořeňuje mezery v integraci.
- **Náprava bez pevné detekce.** Automatické opravy spouštěné špatnými signály mohou incident zesílit.
- **Runbooky jako zastaralá próza.** Postupy v neaktuálních dokumentech dávají v krizi falešnou jistotu.
- **Ručně sbírané doklady o souladu.** Periodické ruční hony za doklady jsou drahé a mezi audity nechávají mezery.
- **Žádný člověk ve smyčce u vysoce rizikových akcí.** Úplná automatizace nebezpečných operací odstraňuje úsudek, který brání katastrofám.

## Model zralosti

**Úroveň 1, Zahájení.** Testování a provoz jsou z velké části ruční a reaktivní. Pokrytí je ad hoc, postupy žijí v hlavách lidí nebo v zastaralé dokumentaci, nápravy se dělají ručně během incidentů a doklady o souladu se skládají ve shonu před každým auditem.

**Úroveň 2, Rozvoj.** Automatizované testy existují, ale jsou pomalé, nestabilní nebo se spouštějí nekonzistentně a praxe se mezi týmy značně liší. Některé provozní skripty a runbooky existují místy, ale nápravy jsou stále ruční a správa se vynucuje periodickou revizí místo průběžných kontrol.

**Úroveň 3, Standardizace.** Rychlá, paralelní, spolehlivá testovací infrastruktura je zdokumentovaným celoorganizačním standardem. Runbooky v kódu a ChatOps se obecně používají, doklady o souladu vznikají automaticky z běhů pipeline a kontroly správy běží jako vynucované automatizované kontroly uplatňované napříč týmy konzistentně.

**Úroveň 4, Řízení.** Sama automatizace se měří a řídí proti základním hodnotám. Sledujete míru nestabilních testů, skutečný čas sady, střední dobu obnovy u automaticky napravovaných incidentů, podíl kontrol s automatizovanými doklady a míry falešných poplachů u blokujících kontrol a každou metriku držíte na dohodnutém cíli. Rozhodnutí o nápravách a pokrytí řídí tato data a každá automatizovaná akce se zaznamenává, takže trendy a regrese jsou vidět, místo aby se jen tušily.

**Úroveň 5, Orchestrace.** Automatizace se průběžně zlepšuje a je integrovaná napříč organizací. Automatizovaná náprava s ověřenými pojistkami zvládá rutinní incidenty, soulad je průběžný a stále připravený k auditu a nástrojové řetězce testování, provozu a správy se přizpůsobují změnám systémů, s aktivním vyřazováním mostů RPA, jak zrají integrace. Lidé se soustředí na úsudek, stroje na opakovatelné a celý systém se vyvažuje podle dokladů.

## Náměty k diskusi

- Které provozní postupy je bezpečné plně automatizovat a u kterých musí zůstat člověk ve smyčce?
- Jak udržet velkou testovací sadu rychlou a bez nestabilit, jak roste?
- Kde je RPA oprávněným mostem pro vaše starší systémy a jaký je plán ji vyřadit?
- Které kontroly byste jako první převedli z ručního auditu na průběžný soulad jako kód?
- Jak budovat důvěru v automatizovanou nápravu bez rizika zesílených incidentů?
- Jak financovat průběžnou údržbu, kterou automatizace vyžaduje, aby se nerozpadla v závazek?

## Hlavní poznatky

- Automatizujte opakované, předvídatelné a pravidlové; lidské úsilí si nechte na úsudek a vysoce riziková rozhodnutí.
- Automatizované testy udělejte rychlé, paralelní a spolehlivé a nestabilitu nelítostně odstraňujte.
- Provoz kodifikujte jako runbooky v kódu a zpřístupňujte přes ChatOps kvůli viditelnosti a záznamu.
- Doklady o souladu vytvářejte automaticky, aby audity čerpaly z průběžného aktuálního záznamu.
- RPA používejte jen jako záměrný dočasný most pro systémy bez API a plánujte jeho vyřazení.
- Správu, bezpečnost a kontrolu nákladů vynucujte jako průběžné automatizované kontroly, přičemž na riskantní akce dohlížejí lidé.

## Reference a další četba

- Lisa Crispin and Janet Gregory, *Agile Testing: A Practical Guide for Testers and Agile Teams*.
- Jez Humble and David Farley, *Continuous Delivery*.
- Betsy Beyer, Chris Jones, Jennifer Petoff, and Niall Richard Murphy (eds.), *Site Reliability Engineering* (see the chapter on eliminating toil).
- Gene Kim, Jez Humble, Patrick Debois, and John Willis, *The DevOps Handbook*.
- Nicole Forsgren, Jez Humble, and Gene Kim, *Accelerate*.
- NIST Special Publication 800-53 and 800-137 (continuous monitoring).
- Open Policy Agent documentation (policy as code).
