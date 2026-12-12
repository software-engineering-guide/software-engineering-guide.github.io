# 2.2 Principy návrhu softwaru

## Přehled a motivace

Principy návrhu softwaru jsou heuristiky pro uspořádání kódu tak, abyste mu mohli v čase rozumět, měnit jej a rozšiřovat. Patří sem pojmenované zkratky ([SOLID](https://en.wikipedia.org/wiki/SOLID) pro pět principů [objektově orientovaného](https://en.wikipedia.org/wiki/Object-oriented_programming) návrhu, [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) pro neopakuj se, [KISS](https://en.wikipedia.org/wiki/KISS_principle) pro drž to jednoduché, [YAGNI](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it) pro nebudeš to potřebovat), strukturální pojmy ([vazba](https://en.wikipedia.org/wiki/Coupling_(computer_programming)), [soudržnost](https://en.wikipedia.org/wiki/Cohesion_(computer_science)), [oddělení zájmů](https://en.wikipedia.org/wiki/Separation_of_concerns)), katalogizované [návrhové vzory](https://en.wikipedia.org/wiki/Software_design_pattern), přístupy modelování vyšší úrovně jako [Domain-Driven Design](https://en.wikipedia.org/wiki/Domain-driven_design) (modelování softwaru v jazyce obchodní domény) a volba mezi objektově orientovaným, [funkcionálním](https://en.wikipedia.org/wiki/Functional_programming) a [datově orientovaným](https://en.wikipedia.org/wiki/Data-oriented_design) stylem. Nic z toho nejsou zákony. Je to zhuštěná zkušenost a musíte ji uplatňovat s úsudkem.

U velkých týmů je hodnotou sdílených principů koordinace. Když na stejném systému pracují stovky inženýrů, potřebují společný slovník pro diskuse o návrhu a společnou sadu výchozích voleb, aby do sebe nezávisle psané moduly zapadaly. Dobrý návrh umožňuje mnoha lidem měnit systém paralelně bez neustálých kolizí. Je to také to, co udržuje systém měnitelný o deset let později, což je běžná životnost podnikových a státních systémů, daleko za dobou působení jejich původních autorů.

Klíčovou dovedností není zapamatovat si principy. Je to vědět, kdy každý z nich svádí na scestí. Každý princip má způsob selhání: DRY může vyrobit špatnou abstrakci, SOLID může vyrobit zbytečnou nepřímost, YAGNI může vyhladovět rozšiřitelnost, kterou skutečně potřebujete. Tato kapitola zachází s principy jako s nástroji s oblastí použitelnosti a zdůrazňuje vazbu a soudržnost jako hlubší vlastnosti, kterým se zkratky snaží sloužit.

## Klíčové zásady

- Řiďte nejprve vazbu a soudržnost; většina pojmenovaných principů jsou nepřímé způsoby zlepšování těchto dvou vlastností.
- Optimalizujte pro změnu: dobrý návrh minimalizuje náklady změn, které skutečně budete muset provést.
- Dávejte přednost nejjednoduššímu návrhu, který teď funguje, ale ponechte hranice tam, kde je změna pravděpodobná.
- Duplikace je levnější než špatná abstrakce; počkejte, až bude vzor jasný.
- Činte závislosti výslovnými a nasměrujte je k stabilním věcem.
- Modelujte doménu v jazyce domény; sladěte softwarové hranice s obchodními hranicemi.
- Volte paradigmata podle problému, ne podle ideologie; většina velkých systémů je pragmaticky smíšená.

## Doporučení

### Používejte SOLID jako čočku, ne kontrolní seznam

Použijte jedinou odpovědnost k udržení soudržnosti modulů, inverzi závislostí k nasměrování závislostí na abstrakce tam, kde hranice skutečně existuje, a open-closed tam, kde jsou rozšiřovací body skutečné. Nevyrábějte rozhraní, továrny a vrstvy jen proto, abyste uspokojili zkratku, když je jen jedna implementace a žádná druhá v dohledu. Nepřímost má cenu a platíte ji při každém čtení.

### Aplikujte DRY na znalosti, ne na text

DRY se týká nezdvojování jediné autoritativní části *znalosti*. Nejde o odstraňování řádků, které si jen podobají. Dva kusy kódu, které vypadají podobně, ale mění se z různých důvodů, by měly zůstat oddělené. Dávejte přednost trošce duplikace před předčasnou sdílenou abstrakcí, která pojí nesouvisející věci. Abstrakci extrahujte, až se skutečný vzor ukáže dvakrát nebo třikrát.

### Nechte KISS a YAGNI vzdorovat spekulaci

Stavějte pro požadavky, které máte, ne pro ty, které si představujete. Vyhněte se spekulativní obecnosti, jako jsou konfigurovatelné frameworky, systémy pluginů a rozšiřovací body, o které nikdo nežádal. Protiváhou je, že některá flexibilita je skutečně levnější zabudovat dříve, třeba stabilní rozhraní nebo čistý šev. YAGNI argumentuje proti spekulativní *implementaci*, ne proti promyšleným hranicím.

### Navrhujte výslovně pro nízkou vazbu a vysokou soudržnost

Nechte každý modul dělat jednu dobře definovanou věc (soudržnost) a záviset na co nejméně dalších modulech, skrze úzká rozhraní (nízká vazba). Při revizi návrhu se ptejte, které změny se šíří přes hranice modulů. Tyto vlny jsou skutečnou mírou vazby. Oddělení zájmů je tatáž myšlenka aplikovaná na vrstvy a průřezové zájmy.

### Používejte návrhové vzory jako slovník, antivzory jako varování

Vzory jsou užitečná sdílená jména pro opakující se řešení. Sáhněte po jednom, když problém skutečně odpovídá. Nevnucujte vzory, abyste vypadali sofistikovaně, protože kód přeplněný vzory je často znamením přehnaného inženýrství. Naučte se běžné [antivzory](https://en.wikipedia.org/wiki/Anti-pattern) (božské objekty, anemické modely tam, kde nejsou na místě, velké koule bláta, distribuované monolity) jako diagnostické štítky.

### Přijměte Domain-Driven Design tam, kde je doména složitá

U systémů s bohatými obchodními pravidly použijte taktické a strategické nástroje DDD: všudypřítomný jazyk sdílený s doménovými experty, ohraničené kontexty, které systém rozdělí na nezávisle modelované části, a mapy kontextů popisující, jak spolu tyto části souvisejí. Ohraničené kontexty jsou obzvlášť cenné ve velkém měřítku podniku, protože sladí vlastnictví týmů s hranicemi modelů. DDD je přehnané pro jednoduché systémy [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) (create, read, update, delete: vytvoř, čti, aktualizuj, smaž).

### Volte paradigmata podle shody

Objektovou orientaci použijte pro zapouzdření stavového chování a modelování domén. Funkcionální styl pro transformace, souběžnost a předvídatelnost skrze [neměnnost](https://en.wikipedia.org/wiki/Immutable_object). Datově orientovaný návrh tam, kde dominuje výkon a chování cache. Velké systémy míchají všechny tři. Volbu činte po komponentách a držte hranice mezi styly čisté.

## Kompromisy: výhody a nevýhody

| Princip / přístup | Dobře aplikovaný | Způsob selhání |
|---|---|---|
| SOLID | Jasné švy tam, kde se děje změna; testovatelné jednotky | Množení rozhraní a vrstev; nepřímost bez užitku |
| DRY | Jediný zdroj pravdy pro skutečné znalosti | Špatná abstrakce spojující nesouvisející kód |
| KISS / YAGNI | Štíhlé, srozumitelné systémy | Poddimenzované švy; drahé dodatečné doplňování potřebné flexibility |
| Návrhové vzory | Sdílený slovník; osvědčené struktury | Kult vzorů; náhodná složitost |
| Domain-Driven Design | Sladěné modely a týmy; zkrocená složitost | Těžká ceremonie na jednoduchých doménách; špatně umístěné hranice kontextů |
| Funkcionální / neměnný | Předvídatelnost; bezpečnější souběžnost | Nešikovné pro inherentně stavové problémy; výkonnostní překvapení |

Opakujícím se napětím je podnávrh versus přednávrh. Podnavržené systémy hromadí vazbu a tuhnou. Přenavržené systémy se utápějí v abstrakci, které musí někdo rozumět a udržovat ji. Odpovědí není pevný bod. Je to disciplína: odkládejte rozhodnutí, dokud nemáte dost informací, a přitom si ponechte švy, které vám umožní změnit názor.

## Otázky k diskusi s týmem

1. **Jaký je váš konkrétní práh pro extrakci sdílené abstrakce a jak zabráníte tomu, aby DRY vyrobilo tu špatnou?** Tato kapitola říká otevřeně, že duplikace je levnější než špatná abstrakce a že byste měli počkat, až se vzor objeví dvakrát nebo třikrát, než jej extrahujete. U velkého týmu je nebezpečím, že někdo vyčlení dva podobné úryvky do sdíleného modulu přes hranice týmů a každá budoucí změna jednoho volajícího se pak šíří do druhého. Signálem k přinesení je, zda duplikáty mění ze stejného důvodu, nebo si jen právě teď podobají. Dohodněte pravidlo tří a vyžadujte, aby se kandidátní abstrakce skutečně změnila společně, než svážete volající. Tato jediná dohoda předchází třídě vazby, kterou je drahé rozmotat, jakmile na ní závisí mnoho týmů.

2. **Jak učiníte vazbu a soudržnost viditelnými při revizi návrhu, místo abyste je nechali na pocit z břicha?** Klíčové zásady staví vazbu a soudržnost nad každou zkratku a definují vazbu jako změny, které se šíří přes hranice modulů. Intuice neškáluje přes stovky inženýrů, z nichž každý vidí jen svůj kout systému. Přineste důkazy, které stroj dokáže vyrobit: grafy závislostí a data o společných změnách ukazující, které moduly se stále upravují společně ve stejných commitech. Přidejte výslovnou otázku revize, které hranice modulů vás změna nutí překročit. Když se dva moduly vždy mění společně, je to váš podnět je buď sloučit, nebo opravit hranici mezi nimi.

3. **Kde je ve vašich systémech hranice mezi doménou dost bohatou na ospravedlnění Domain-Driven Design a prostou CRUD aplikací, kde je to přehnané?** Kapitola doporučuje ohraničené kontexty DDD právě proto, že vyrovnávají vlastnictví týmů s hranicemi modelů, a varuje, že DDD je přehnané pro jednoduché systémy vytvoř-čti-aktualizuj-smaž a bez skutečného modelování se zvrhává v ceremonii. Chybovat v obou směrech je drahé: těžké DDD na tenké doméně pohřbí jednoduchou aplikaci v ceremonii, zatímco rozlehlý sdílený model napříč mnoha týmy vynucuje stálou koordinaci mezi týmy. Přineste signály, které o tom skutečně rozhodují: hustotu obchodních pravidel a kolik týmů potřebuje vlastnit části nezávisle. Strategickou strojovnu si vyhraďte pro složité jádro a jednoduché okraje nechte jednoduché. Tím se vyhnete jak divadlu DDD, tak velké kouli bláta.

4. **Kdy stojí abstrakce, rozhraní nebo návrhový vzor za nepřímost, kterou přidávají, a kdo má pravomoc označit návrh za přehnaně vyinženýrovaný?** Tato kapitola je výslovná, že nepřímost má cenu, kterou platíte při každém čtení, a že vyrábění rozhraní, továren a vrstev k uspokojení SOLID nebo k vzbuzení dojmu sofistikovanosti je způsob selhání. U velkého týmu tlak působí opačně: recenzenti propustí extra abstrakci, protože vypadá disciplinovaně, a nikdo nechce být tím, kdo argumentuje pro méně struktury. Konkurující úvaha je skutečná, protože některé švy si své místo zaslouží a jejich pozdější odstranění je drahé. Přineste do diskuse konkrétní důkazy: kolik implementací má rozhraní dnes skutečně, jak často se rozšiřovací bod kdy ohnul a kolik souborů musí čtenář otevřít, aby sledoval jednu cestu kódem. Dohodněte, že jediná implementace bez druhé v dohledu je výchozím důvodem k vložení, a pojmenujte, kdo může označit návrh za přehnaně vyinženýrovaný, aniž by to znělo jako urážka. V podnikových a státních systémech, které přežijí své autory o deset let, je samoúčelná nepřímost daní, kterou platí každý budoucí správce, takže berte „co nám tato abstrakce přináší“ jako stálou otázku revize, ne osobní výzvu.

5. **Jak rozhodujete, které paradigma každá komponenta používá, objektově orientované, funkcionální nebo datově orientované, a jak udržujete hranice mezi nimi čisté?** Kapitola tvrdí, že velké systémy jsou pragmaticky smíšené a že byste měli volit po komponentách podle shody: objektovou orientaci pro stavové domény, funkcionální styl pro transformace a souběžnost a datově orientovaný návrh tam, kde dominuje výkon a chování cache. Bez řízení se volba paradigmatu stává věcí toho, kdo modul napsal první, a měnitelný stav prosakuje do toho, co mají být čisté transformace, nebo funkcionální purismus bojuje s inherentně stavovým problémem. Důkazem, který stojí za přinesení, je, kde je vaše skutečná bolest: které komponenty se těžko testují kvůli skrytému stavu, které horké cesty jsou vázané na cache a kde současný styl vynucuje nešikovná obejití. Rozhodněte záměrně výchozí paradigma pro každou vrstvu a zapište, kde leží švy mezi styly, aby funkcionální jádro a imperativní okraj do sebe nesplývaly. U regulovaného nebo státního systému, kde musí být výpočet pro dané období auditovatelný a reprodukovatelný, je neměnné, funkcionální jádro často požadavkem souladu, ne vkusem, a toto omezení by mělo hranici řídit, ne ji následovat.

6. **Jak zabráníte tomu, aby principy ztuhly v dogma, a kde zaznamenáváte zdůvodnění rozhodnutí o návrhu, aby je budoucí tým mohl přehodnotit?** Každý princip v této kapitole má oblast použitelnosti a způsob selhání a celé pojetí zachází s nimi jako s nástroji k uplatnění s úsudkem, ne jako se zákony k vynucování. U velkého týmu se princip tiše stává pravidlem: DRY zakazuje jakoukoli duplikaci, SOLID nařizuje rozhraní na třídu a pragmatické výjimky blokují při revizi lidé, kteří citují zkratku místo výsledku. Napětí spočívá v tom, že určitá konzistence skutečně pomáhá stovkám inženýrů koordinovat se, takže nemůžete jednoduše prohlásit každý princip za volitelný. Přineste příklady, kde doslovné dodržení principu vyrobilo horší návrh, a přineste záznamy o rozhodnutích, pokud nějaké jsou, vysvětlující, proč daná hranice nebo abstrakce existuje. Dohodněte, že principy jsou výchozí volby, od kterých se inženýr může odchýlit se zaznamenaným důvodem, a významné volby návrhu zachyťte v krátkém záznamu o architektonickém rozhodnutí, aby další tým zdědil zdůvodnění, ne jen kód. V podnikových a veřejných systémech, kde původní autoři dávno odešli a audity se ptají, proč je systém tvarován tak, jak je, je tato písemná stopa rozdílem mezi návrhem, který budoucí týmy mohou bezpečně měnit, a návrhem, kterého se bojí dotknout.

## Pohled podle sektoru

**Startup.** Dávejte přednost nejjednoduššímu návrhu, který dodáte, a držte jeden dobře rozčleněný modul, dokud skutečný druhý případ použití nevynutí šev. Vaším nejvzácnějším zdrojem je inženýrská pozornost, takže předčasná rozhraní, vrstvy a spekulativní frameworky jsou čistý náklad. Před extrakcí jakékoli sdílené abstrakce dodržte pravidlo tří a nechte YAGNI zabít rozšiřovací body, o které zatím nikdo nepožádal.

**Malá firma.** Bez dedikovaného architekta a s napjatým rozpočtem se opřete o návrh už zabudovaný ve frameworcích a knihovnách, které kupujete, místo vymýšlení vlastních vzorů. Úsilí o vlastní návrh si vyhraďte pro hrstku pravidel, která jsou skutečně vaším podnikáním, a vše ostatní držte konvenční, aby to dokázal přečíst kontraktor nebo nový zaměstnanec. Trocha duplikace, které rozumíte, je lepší než chytrá abstrakce, kterou dokáže udržovat jen její autor.

**Podnik.** Přínosem sdílených principů je koordinace napříč mnoha týmy: společný slovník pro revizi návrhu a ohraničené kontexty, které vyrovnávají hranice modelů s vlastnictvím týmů, aby se skupiny mohly vyvíjet nezávisle. Řiďte vazbu a soudržnost výslovně pomocí dat o závislostech a společných změnách a zaznamenávejte významná rozhodnutí o návrhu, aby systémy zůstaly měnitelné dlouho poté, co jejich autoři odejdou. Střežte se stejně špatné abstrakce, která spojuje týmy, i přenavržení, které zdaňuje každého čtenáře.

**Státní správa.** Auditovatelnost a reprodukovatelnost často diktují návrh. Neměnné, funkcionální jádro umožňuje přesně reprodukovat historický výpočet za dané období, což zamotaný objektový graf se skrytým měnitelným stavem zaručit nemůže. Dávejte přednost výslovným zveřejněným smlouvám před sdílenými tabulkami na hranicích kontextů a držte návrh a jeho záznamy o rozhodnutích čitelné pro auditory i pro tým, který systém zdědí o deset let později.

## Příklady

**Startup.** Tříčlenný startup budující svůj první produkt odolává nutkání rozdělit každou funkci na vrstvy rozhraní a továren a drží jediný dobře rozčleněný modul, dokud se neobjeví skutečný druhý případ použití. Když se táž logika objeví potřetí v tocích registrace a fakturace, vyčlení jednu malou sdílenou funkci místo spekulativního frameworku. Díky tomu je kódová základna dost malá, aby ji kdokoli z nich udržel v hlavě, a těch pár švů, které vedou, padá tam, kde se produkt nejpravděpodobněji změní.

**Podnik.** Velká pojišťovací platforma modeluje pojistku, škody a fakturaci jako samostatné ohraničené kontexty, každý ve vlastnictví dedikovaného týmu s vlastním datovým modelem a hranicí služby. Tam, kde se kontexty potkávají, například když škoda odkazuje na pojistku, komunikují skrze výslovné zveřejněné smlouvy místo sdílených databázových tabulek. To třem týmům umožňuje vyvíjet se nezávisle a všudypřítomný jazyk udržuje rozhovory s upisovateli a aktuáři přesné. Dřívější verze sdílela jediný rozlehlý model a každá změna vyžadovala koordinaci mezi týmy.

**Státní správa.** Národní systém zpracování daní záměrně dává přednost datově orientovanému, funkcionálnímu jádru pro svůj výpočetní stroj. Daňová pravidla jsou vyjádřena jako čisté transformace nad neměnnými vstupními záznamy, což je činí auditovatelnými, testovatelnými a reprodukovatelnými pro dané zdaňovací období. Imperativní, stavové části (pracovní postup, oznámení) jsou drženy na okrajích. Auditoři mohou ukázat na konkrétní verzi pravidla a přesně reprodukovat jakýkoli historický výpočet, což je zákonný požadavek, který zamotaný objektový graf se skrytým měnitelným stavem nemohl zaručit.

## Obchodní zdůvodnění: motivace, ROI a TCO

Kvalita návrhu je investicí do *schopnosti změny* systému a schopnost změny dominuje celkovým nákladům vlastnictví. Většina nákladů systému dopadá po prvním vydání, na úpravy a rozšiřování. Dobře navržené systémy udržují náklady změny zhruba stálé v čase. U špatně navržených náklady každé změny stoupají, dokud se systém prakticky nestane neupravitelným a nemusí být přepsán, což je nejdražší výsledek ze všech.

Náklady přijetí jsou hlavně dovednost a disciplína revize: výuka principů a trávení času návrhem předem. Cena nepřijetí je pomalé hromadění [technického dluhu](https://en.wikipedia.org/wiki/Technical_debt), klesající rychlost dodávek, rostoucí míra vad a nakonec nákladná přepsání. K přesvědčení vedení propojte disciplínu návrhu s předvídatelností dodávek a s vyhnutím se programům přepsání a sledujte předstihové ukazatele, jako je míra selhání změn a čas potřebný k implementaci srovnatelných funkcí v čase. Dejte si pozor i na opačné selhání: nadměrná investice do návrhu pro nejistou budoucnost také ničí hodnotu. Argument je tedy pro *přiměřený* návrh, kalibrovaný podle toho, jak pravděpodobná a jak nákladná je budoucí změna.

## Antivzory a úskalí

- **Spekulativní obecnost:** budování rozšiřitelnosti pro představené požadavky, které nikdy nepřijdou.
- **Špatná abstrakce:** vnucování nesouvisejícího kódu dohromady k uspokojení DRY, čímž vzniká vazba horší než duplikace.
- **Kult návrhových vzorů:** aplikace vzorů pro ně samotné, přidávání nepřímosti bez užitku.
- **Anemické nebo božské objekty:** modely bez chování nebo objekty, které dělají vše; obojí signalizuje špatně umístěné odpovědnosti.
- **Distribuovaný monolit:** služby rozdělené fyzicky, ale stále těsně svázané, kombinující náklady obou přístupů.
- **Velká koule bláta:** žádná rozeznatelná struktura; každá změna ohrožuje všechno.
- **Divadlo DDD:** přijetí slovníku a struktury složek bez doménového modelování, které mu dává hodnotu.

## Model zralosti

- **Úroveň 1, Zahájení:** Návrh je ad hoc a reaktivní; vazba se hromadí bez kontroly; principy jsou neznámé nebo se vyvolávají jako hesla a abstrakce se objevují či mizí podle zvyku jednotlivců.
- **Úroveň 2, Rozvoj:** Týmy principy znají a uplatňují je, ale nekonzistentně a často dogmaticky; některé skupiny řídí vazbu a soudržnost záměrně, jiné ne a napříč organizací není sdílený slovník.
- **Úroveň 3, Standardizace:** Sdílený slovník návrhu, pravidlo tří pro extrakci abstrakcí, analýza vazby a soudržnosti a ohraničené kontexty sladěné s týmy jsou zdokumentovány a očekávány v celé organizaci, uplatňovány konzistentně při revizi návrhu místo ponechání individuálnímu vkusu.
- **Úroveň 4, Řízení:** Zdraví návrhu se měří proti základním hodnotám: data o vazbě a společných změnách, míra selhání změn a čas implementace srovnatelných funkcí se sledují v čase, takže abstrakce a hranice se přidávají, ponechávají nebo odstraňují na základě důkazů a přenavržení i špatná abstrakce se zachycují daty, ne názorem.
- **Úroveň 5, Orchestrace:** Disciplína návrhu je integrována s plánováním dodávek a rizik napříč organizací; principy se uplatňují s nuancemi a znalostí způsobů selhání; volby paradigmat a hranic jsou záměrné a průběžně přehodnocované a organizace běžně refaktoruje, přerozměřuje a ruší abstrakce, jak se doména a důkazy posouvají.

## Náměty k diskusi

- Jak rozlišíte potřebný šev od spekulativní obecnosti dříve, než budete mít budoucí požadavek?
- Kdy vás DRY dovedlo ke špatné abstrakci a jak jste to poznali?
- Kde by měly ležet hranice ohraničených kontextů a jak věrně by měly kopírovat organizační schéma?
- Kolik návrhu by mělo předcházet kódu ve vašem kontextu a jak zaznamenáváte rozhodnutí?
- Které části vašeho systému by těžily z funkcionálnějšího nebo datově orientovanějšího stylu?
- Jak zabráníte tomu, aby principy návrhu ztuhly v dogma, které odmítá pragmatické výjimky?

## Hlavní poznatky

- Vazba a soudržnost jsou vlastnosti, na kterých záleží; zkratky jsou prostředky k těmto cílům.
- Každý princip má způsob selhání; vězte, kdy každý z nich svádí na scestí.
- Dávejte přednost trošce duplikace před předčasnou nebo špatnou abstrakcí.
- Používejte DDD a ohraničené kontexty k sladění složitých domén s vlastnictvím týmů.
- Volte paradigmata podle shody; velké systémy jsou pragmaticky smíšené.
- Navrhujte pro změny, které skutečně budete potřebovat, a vyhněte se podnávrhu i přednávrhu.

## Reference a další četba

- Robert C. Martin, *Clean Architecture* and *Agile Software Development, Principles, Patterns, and Practices*
- Eric Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software*
- Vaughn Vernon, *Implementing Domain-Driven Design*
- Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides, *Design Patterns: Elements of Reusable Object-Oriented Software*
- Martin Fowler, *Refactoring: Improving the Design of Existing Code* and *Patterns of Enterprise Application Architecture*
- David L. Parnas, *On the Criteria to Be Used in Decomposing Systems into Modules*
- Sandi Metz, *Practical Object-Oriented Design*
