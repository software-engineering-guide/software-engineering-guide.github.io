# 6.6 Infrastruktura a provoz AI

## Přehled a motivace

Infrastruktura a provoz AI je disciplína zajišťování, plánování a provozu specializovaných výpočetních, úložných a obslužných systémů, které zátěže AI vyžadují, a to nákladově efektivně, spolehlivě a pozorovatelně. Moderní AI je drahá na provoz. Trénování a obsluha velkých modelů vyžadují vzácné akcelerátory ([GPU](https://en.wikipedia.org/wiki/Graphics_processing_unit) a [TPU](https://en.wikipedia.org/wiki/Tensor_Processing_Unit)), sítě s vysokou propustností, rozsáhlé vektorové úložiště pro vyhledávání (indexování dat jako číselných vektorů, aby se podobné položky daly rychle najít) a obslužné vrstvy vyladěné na latenci a propustnost. Správné zvládnutí této infrastruktury je rozdíl mezi AI, která škáluje udržitelně, a AI, která potichu spotřebovává rozpočet a dodává málo.

U velkých týmů jsou jádrovými problémy měřítko, vzácnost a náklady. Akcelerátorů je omezeně a jsou drahé, takže na plánování a vytížení nesmírně záleží. Nečinné GPU jsou spálené peníze a špatně dávkovaná inference násobí cenu požadavku. Aplikace náročné na vyhledávání potřebují [vektorové databáze](https://en.wikipedia.org/wiki/Vector_database), které zůstávají rychlé, jak rostou. Aplikace generativní AI potřebují verzování promptů, pipelines hodnocení a observabilitu (někdy nazývané LLMOps), aby fungovaly bezpečně a časem se zlepšovaly. Bez sdílené infrastruktury a provozní disciplíny svádí každý tým tytéž bitvy a náklady se vymykají.

Státní a regulované organizace přidávají požadavky na datovou suverenitu, bezpečnost a předvídatelné výdaje. Mohou potřebovat lokální nasazení nebo suverénní cloud, aby citlivá data a modely nikdy neopustily kontrolované hranice. Výdaje na infrastrukturu musejí prognózovat a zdůvodňovat a splňovat bezpečnostní a dostupnostní standardy. Rozhodnutí o infrastruktuře AI má v tomto prostředí víceleté důsledky, proto ho dělejte s ohledem na zakázky, bezpečnost a odchod.

## Klíčové zásady

- Výpočet na akcelerátorech berte jako vzácný, drahý zdroj, který se plánuje a vytěžuje, ne hromadí.
- Optimalizujte náklady na užitečnou jednotku práce, ne surovou kapacitu.
- Modely a hardware dimenzujte podle úkolu; největší možnost je zřídka nákladově nejefektivnější.
- Obsluhu navrhujte na latenci a propustnost s dávkováním a cachováním jako prvořadými technikami.
- Systémy AI udělejte pozorovatelnými: náklady, latenci, kvalitu a chyby sledujte průběžně.
- Prompty a modely verzujte a hodnoťte se stejnou přísností jako kód.
- Plánujte přenositelnost a vyhýbejte se uzamčení ve volbách infrastruktury a obsluhy.

## Doporučení

### Plánujte a řiďte výpočet na akcelerátorech

Poptávku po trénování a inferenci prognózujte zvlášť, protože mají různé tvary. Trénování je nárazové a plánovatelné; inference je průběžná a citlivá na latenci. Vzácné GPU a TPU sdílejte mezi týmy pomocí plánovačů a kvót, stanovte priority zátěží a zvyšujte vytížení. Vytížení měřte a chronickou nečinnost berte jako problém k nápravě. Náklady řiďte kombinací rezervované kapacity pro základní zátěž a on-demand nebo spot kapacity pro špičky. Zvažte, zda by nestačily levnější nebo menší akcelerátory nebo inference na CPU pro lehké modely. Mezi cloudem, lokálním provozem a hybridem volte podle nákladů ve vašem měřítku, potřeb datové suverenity a tvaru špiček a ponechte si cestu odchodu.

### Postavte infrastrukturu vyhledávání: embeddingy a vektorové databáze

Pro aplikace s augmentovaným vyhledáváním zprovozněte infrastrukturu, která generuje [embeddingy](https://en.wikipedia.org/wiki/Word_embedding) (číselné vektorové reprezentace, které podobné položky kladou blízko sebe) a ukládá je do vektorové databáze s rychlým [přibližným vyhledáváním nejbližších sousedů](https://en.wikipedia.org/wiki/Nearest_neighbor_search) (nalezení nejpodobnějších vektorů bez vyčerpávajícího porovnávání všech) ve vašem měřítku. Počítejte se třemi věcmi: náklady a latence generování embeddingů, čerstvost indexu při změnách dokumentů a provozní zátěž udržování indexů konzistentními. Vyhodnoťte, zda se vašemu měřítku a toleranci uzamčení nejlépe hodí vyhrazená vektorová databáze, vektorové rozšíření existující databáze, nebo spravovaná služba. Sledujte latenci a recall vyhledávání, protože kvalita vyhledávání přímo určuje kvalitu aplikace.

### Optimalizujte obsluhu modelů: dávkování, cachování a latenci

V obsluze se rozhoduje o nákladech na inferenci i o uživatelské zkušenosti. **Dávkováním** zpracujte více požadavků najednou a zvyšte propustnost akcelerátorů s vyvážením velikosti dávky proti latenci. **Cachování** využívejte agresivně: cachujte identické nebo sémanticky podobné požadavky, cachujte embeddingy a tam, kde to platforma podporuje, využijte cachování promptu nebo prefixu, abyste nepřepočítávali sdílený kontext. Stanovte jasné cíle latence a měřte ocas latence, nejen průměry. Požadavky směrujte na správně dimenzované modely: malý model na snadné případy, větší jen když je třeba. Obsluhu automaticky škálujte podle poptávky a před spuštěním proveďte zátěžový test, abyste znali svou kapacitu a nákladovou křivku.

### Praktikujte LLMOps: verzování promptů, pipelines hodnocení a observabilitu

S prompty zacházejte jako s verzovanými artefakty ve správě zdrojového kódu s revizí a možností rollbacku. Postavte pipelines hodnocení, které automaticky spouštějí offline testovací sady při každé změně promptů nebo modelů, abyste regrese zachytili před vydáním. Produkci instrumentujte důkladně: logujte vstupy, výstupy, latenci, spotřebu tokenů, náklady a chyby se vzorkováním a ochranou soukromí. Signály kvality a zpětnou vazbu uživatelů sledujte online. Tato observabilita umožňuje zachytit degradaci, řídit náklady, ladit selhání a bezpečně systémy zlepšovat: provozní páteř generativní AI v produkci.

### Náklady řiďte neúprosně a pozorovatelně

Výdaje na AI přiřazujte týmům a případům užití, aby byly viditelné a vlastněné. Stanovte rozpočty a upozornění, sledujte náklady na požadavek i na výsledek a pravidelně revidujte největší nákladové faktory. Zatáhněte za páky, které máte: dimenzování modelu, cachování, dávkování, ořezání promptu a kontextu a volba nejlevnějšího nasazení, které splní požadavky. Náklady AI mohou s užíváním růst překvapivými způsoby, proto je průběžná observabilita nákladů nezbytná, abyste se vyhnuli nepříjemným překvapením.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Možnost A | Možnost B | Kompromis |
|---|---|---|---|
| Umístění výpočtu | Cloud | Lokálně | Elasticita a nízké vstupní náklady versus kontrola, suverenita a ekonomika ustáleného stavu |
| Kapacita | Rezervovaná | On-demand/spot | Předvídatelné náklady versus pružnost a riziko přerušení |
| Velikost dávky | Velké dávky | Malé dávky | Propustnost a náklady versus latence |
| Velikost modelu | Velký model | Malý model | Kvalita versus náklady a rychlost |
| Vektorové úložiště | Vyhrazená databáze | Rozšíření existující databáze | Výkon v měřítku versus jednoduchost a méně systémů |
| Cachování | Agresivní | Minimální | Nižší náklady a latence versus čerstvost a složitost |

Dominantním kompromisem jsou náklady versus latence a kvalita. Dávkování, cachování a menší modely snižují náklady, ale mohou přidat latenci nebo snížit kvalitu. Správná rovnováha závisí na toleranci aplikace. Lokální provoz versus cloud vyměňuje kontrolu a ekonomiku ustáleného stavu za elasticitu a nízký závazek, což je rozhodnutí silně utvářené potřebami datové suverenity a měřítkem.

## Otázky k diskusi s týmem

1. **Jaké jsou dnes naše náklady na užitečný výsledek a která páka by je posunula nejvíc?** Surová kapacita a průměry na požadavek skrývají číslo, na kterém záleží: kolik stojí dodání jedné skutečné jednotky hodnoty a jak se to škáluje s užíváním. U velkého týmu je rozdíl mezi optimalizovaným a neoptimalizovaným nasazením ve výdajích často několikanásobný, takže tato otázka mění vágní starost o účet v seřazený seznam náprav. Přineste současné přiřazení nákladů po týmech a případech užití, trendy na požadavek i na výsledek a největší nákladové faktory. Proberte páky v pořadí přínosu: dimenzování modelu, cachování (včetně prefixového a sémantického), dávkování a ořezání promptu či kontextu. Ve státní správě přidejte tlak prognózovat a zdůvodňovat víceleté výdaje. Odpověď by měla každému hlavnímu nákladovému faktoru přiřadit vlastníka a páku, ne pokrčení rameny.

2. **Kdyby náš současný poskytovatel inference zítra zdvojnásobil cenu nebo vypadl, jak rychle bychom přešli?** Tiché uzamčení se snadno vytvoří a bolestně opouští a obslužné zásobníky jsou místem, kde se skrývá nejhlouběji. Pro podniky a zejména státní správu je přenositelnost požadavkem zakázek a kontinuity, ne příjemností. Přineste architekturu: zda modely stojí za interním rozhraním, zda jsou prompty a sady hodnocení přenositelné a na kolika specifických chováních obsluhy poskytovatele závisíte. Signálem je, zda vaši sadu hodnocení někdy někdo spustil proti druhému poskytovateli nebo druhému cíli nasazení. Trvalo-li by přepnutí měsíce a přepsalo jádrové cesty, berte to jako návrhovou vadu, kterou je třeba řešit hned, protože suverénní a lokální varianty se mohou stát povinnými s krátkým upozorněním.

3. **Jaké je právě teď vytížení našich akcelerátorů a kolik pálí nečinné GPU a nedávkovaná inference?** Akcelerátory jsou vzácné a drahé, takže chronická nečinnost a obsluha po jednotlivých požadavcích potichu odčerpávají rozpočty, které mohly financovat víc schopností. U velké organizace sdílející GPU mezi týmy tato otázka odhalí, zda plánování, kvóty a priority skutečně drží vytížení vysoko, nebo zda je normou nahromaděný, nevyužitý hardware. Přineste skutečná čísla vytížení, stav dávkování a cachování a měření ocasu latence, nejen průměry, protože uživatelé pomalý ocas pocítí. Proberte, zda se poptávka po trénování a inferenci prognózuje zvlášť vzhledem k různým tvarům a zda by pro lehké případy stačil menší model nebo inference na CPU. Odpověď by měla ukázat na konkrétní nečinnou kapacitu k získání zpět a konkrétní požadavky k dávkování nebo směrování na správně dimenzovaný model.

4. **Když se vydá změna promptu nebo modelu, co brání tiché regresi kvality nebo nákladů, aby se dostala k uživatelům?** Obslužný zásobník může vypadat zdravě na latenci a dostupnosti, zatímco odpovědi se potichu zhoršují nebo nový prompt zdvojnásobí spotřebu tokenů na požadavek. U velkého týmu, kde mnoho skupin nezávisle upravuje prompty a mění modely, je změna bez brány čekající produkční incident a poloměr dopadu roste s každým týmem na sdílené platformě. Přineste pokrytí hodnocením: které prompty a modely mají offline testovací sady, zda se spouštějí automaticky při každé změně, jaké prahy kvality a nákladů podmiňují vydání a jak rychle umíte vrátit zpět. Proberte, zda prompty žijí ve správě zdrojového kódu s revizí, nebo zda někdo stále může ručně upravit živý systémový prompt. V podnikovém a státním prostředí navažte každou změnu na auditní stopu a jmenovaného schvalovatele, protože regulátor ptající se „kdo to změnil a co jste otestovali“ potřebuje odpověď zaznamenanou, ne vzpomínanou.

5. **Jak se rozhodujeme mezi cloudem, lokálním a suverénním nasazením a ocenili jsme skutečnou ekonomiku ustáleného stavu místo pilotu?** Volba umístění výpočtu nastavuje nákladovou křivku, postoj k datové suverenitě a možnosti odchodu na roky, přesto se často dělá na cloudovém účtu pilotu, který vůbec nevypadá jako produkce v měřítku. U velké organizace je elastická cloudová kapacita levná na začátek a může se stát největší jedinou položkou, jakmile inference běží průběžně, zatímco lokální provoz vyměňuje nízký závazek za kontrolu a ekonomiku ustáleného stavu. Přineste prognózované objemy trénování a inference, bod zvratu, kdy rezervovaný nebo vlastní hardware porazí on-demand, omezení umístění a bezpečnosti dat a tvary špiček, které mluví pro hybrid. Ve státním a regulovaném prostředí zvažte požadavky na suverénní cloud nebo lokální provoz, které se mohou stát povinnými s krátkým upozorněním, a ověřte, že architektura drží modely za interním rozhraním, aby vynucený přesun nepřepsal jádrové cesty.

6. **Vlastníme skutečně své výdaje na AI a vidí každý tým náklady, které vyvolává, a odpovídá za ně?** Náklady AI se s užíváním škálují způsoby, které lidi překvapují, a bez přiřazení přistane účet jako jedno neprůhledné číslo, které žádný tým necítí povinnost zmenšit. Ve velké organizaci je náklad, který nikdo nevlastní, náklad, který nikdo neoptimalizuje, takže otázkou je, zda jsou výdaje označené týmy a případy užití s rozpočty, upozorněními a trendy na výsledek, nebo se objevují, až když finance eskalují. Přineste model přiřazování nákladů, největší faktory po týmech a páky, které každý vlastník ovládá: dimenzování, cachování, dávkování a ořezání kontextu. U podnikových a státních rozpočtů přidejte disciplínu prognózování a zdůvodňování víceletých výdajů na infrastrukturu, protože veřejný orgán, který neumí účet za výpočet vysvětlit řádek po řádku, ho při revizi těžko obhájí.

## Pohled podle sektoru

**Startup.** Nevlastněte žádnou infrastrukturu, které se můžete vyhnout. Volejte hostované API inference, snadné požadavky směrujte na malý levný model a větší si nechte na těžké případy a cachujte agresivně, aby opakované prompty nestály nic. Používejte spravovanou vektorovou databázi místo provozu vlastní, prompty držte v gitu s krátkým hodnoticím skriptem před každou změnou a logujte náklady na požadavek, aby se splašený účet ukázal dřív, než zabolí. Nejvzácnějším zdrojem je pozornost inženýrů, proto kupujte provozovatelnost a udržujte přepínání levné.

**Malá firma.** Bez platformního týmu berte obsluhu, vyhledávání a observabilitu jako věci, které kupujete uvnitř nástrojů, jež už používáte, ne jako systémy, které obsazujete. Upřednostňujte spravovanou inferenci a spravované vektorové vyhledávání s průhlednými, předvídatelnými cenami a od prvního dne nastavte tvrdý strop výdajů a fakturační upozornění. Rozhodnutí rámujte poctivě jako koupit versus postavit: provoz GPU nebo vektorového indexu se při vašem objemu zřídka vyplatí a malý model za hostovaným API obvykle splní potřebu se zlomkem úsilí.

**Podnik.** Problémem je sdílená platforma s vyšlapanou cestou napříč mnoha týmy: sdílené akcelerátory s plánovači, kvótami a prioritami pro vyšší vytížení, standardní dávkování a cachování, směrovače pro dimenzování a náklady přiřazené každému týmu a případu užití. Změny promptů a modelů podmiňte automatickými sadami hodnocení, standardizujte vrstvu rozhraní, aby poskytovatelé a cíle nasazení zůstali vyměnitelní, a náklady na výsledek řiďte jako prvořadou metriku, místo aby každá skupina znovu vymýšlela drahou, nevyužitou infrastrukturu.

**Státní správa.** Datová suverenita, bezpečnost a předvídatelné výdaje utvářejí každou volbu. Upřednostňujte lokální nasazení nebo suverénní cloud, aby citlivá data a modely zůstaly uvnitř kontrolovaných hranic, vzácné GPU plánujte napříč útvary s kvótami, které obhájíte v zakázkovém řízení, a prognózujte kapacitu, abyste víceleté výdaje obhájili řádek po řádku. Prompty a modely verzujte a hodnoťte se zaznamenanou auditní stopou, udržujte komplexní observabilitu nákladů a kvality a modely držte za interním rozhraním, aby vás vynucený přesun k novému poskytovateli nebo na suverénní platformu nenechal uvízlé.

## Příklady

**Startup.** Malý startup provozující funkci psaní s AI udržel účet rozumný, aniž by vlastnil jediné GPU. Volal hostované API inference, snadné požadavky směroval na levnější malý model a větší si nechal na těžké případy a cachoval odpovědi na opakované prompty. Prompty ukládal do gitu s krátkým hodnoticím skriptem, který běžel před každou změnou, pro vyhledávání používal spravovanou vektorovou databázi, aby ji nemusel provozovat, a logoval náklady na požadavek, takže zakladatelé viděli růst výdajů dřív, než z něj bylo překvapení.

**Podnik.** Mediální firma provozující vysoce zatíženou funkci LLM podstatně snížila náklady na inferenci. Snadné požadavky směrovala na malý model a velký si nechala na těžké. Cachovala odpovědi na opakované dotazy a pro sdílený systémový prompt zapnula prefixové cachování. GPU provozovala přes sdílený plánovač, aby udržela vysoké vytížení, všechny prompty verzovala v gitu s automatickou sadou hodnocení jako bránou změn a instrumentovala náklady na požadavek, takže každý produktový tým své výdaje vlastnil.

**Státní správa.** Národní agentura s přísnými pravidly datové suverenity nasadila systémy AI lokálně, takže citlivá data a modely nikdy neopustily kontrolované prostředí. Vzácné GPU plánovala napříč útvary s kvótami a prioritami, prognózovala kapacitu, aby zdůvodnila víceleté zakázky, a postavila platformu vektorového vyhledávání nad úředními dokumenty. Prompty a modely verzovala a hodnotila před vydáním. Komplexní observabilita sledovala náklady a kvalitu a architektura držela modely za interním rozhraním, aby zachovala cestu odchodu a vyhnula se uzamčení.

## Obchodní zdůvodnění: motivace, ROI a TCO

Motivace pro disciplinovanou infrastrukturu AI je přímočará. AI v měřítku je nákladná a rozdíl mezi optimalizovaným a neoptimalizovaným nasazením je ve výdajích často několikanásobný. ROI pochází z vyššího vytížení akcelerátorů, nižších nákladů na požadavek díky dávkování a cachování, správně dimenzovaných modelů a vyhýbání se předimenzování. Observabilita a pipelines hodnocení se vyplácejí tím, že brání drahým incidentům a umožňují bezpečné iterace.

TCO zahrnuje výpočet na akcelerátorech (u mnoha zátěží největší položka), vektorové úložiště, obslužnou infrastrukturu, sítě a platformní a provozní pracovníky. Zvažte to proti ceně neinvestování: splašené účty za inferenci, špatná latence podkopávající přijetí a neschopnost škálovat. U státní správy přidejte cenu nesplnění požadavků na suverenitu nebo bezpečnost. Vedení přesvědčujte trendy nákladů na výsledek a platformou s vyšlapanou cestou, která umožní mnoha týmům nasazovat AI efektivně, místo aby každý stavěl drahou, nevyužitou infrastrukturu.

## Antivzory a úskalí

- **Nečinné akcelerátory.** Vyhrazování vzácných GPU týmům, které je nevytíží.
- **Žádné dávkování ani cachování.** Obsluha každého požadavku jednotlivě a přepočítávání sdíleného kontextu.
- **Největší model jako výchozí.** Používání drahého modelu tam, kde by stačil malý.
- **Slepota k nákladům.** Žádné přiřazování, rozpočty ani viditelnost na požadavek, dokud nepřijde účet.
- **Neverzované prompty.** Změny promptů v produkci bez verzování a brány hodnocení.
- **Zanedbání ocasu latence.** Optimalizace průměrné latence, zatímco uživatelé trpí pomalým ocasem.
- **Tiché uzamčení.** Hluboká stavba na obslužném zásobníku jednoho poskytovatele bez přenositelnosti.

## Model zralosti

1. **Zahájení.** Ad hoc přidělování GPU podle toho, kdo křičí nejhlasitěji, žádné dávkování ani cachování, žádná viditelnost nákladů, dokud nepřijde účet, prompty upravované naživo a neverzované, minimální monitorování.
2. **Rozvoj.** Některé týmy přijímají sdílené plánování, cachování a verzované prompty, ale praxe je v organizaci nekonzistentní: jedna skupina dávkuje a hodnotí, zatímco jiná stále obsluhuje každý požadavek zvlášť a mění prompty ručně.
3. **Standardizace.** Zdokumentovaná platforma s vyšlapanou cestou je vynucovaná v celé organizaci: sdílené plánování s kvótami a prioritami, standardní dávkování, cachování a dimenzování, vektorová infrastruktura pro vyhledávání, automatické pipelines hodnocení podmiňující každou změnu promptu či modelu a přiřazování nákladů týmům a případům užití.
4. **Řízení.** Platforma se měří a řídí proti základním hodnotám: vytížení akcelerátorů, náklady na užitečný výsledek, ocas latence, recall vyhledávání a regrese kvality po změnách se sledují s upozorněními a prahy, náklady vlastní každý tým a rozhodnutí o změně stojí na důkazech, ne na intuici.
5. **Orchestrace.** Infrastruktura se průběžně zlepšuje a přizpůsobuje: směrování, dávkování a škálování se ladí podle živých signálů nákladů a kvality, kapacita se vyvažuje mezi týmy a mezi cloudovými, lokálními a suverénními cíli, jak se mění poptávka a omezení, přenositelnost se nacvičuje a plánování infrastruktury je integrované s produktem, bezpečností a zakázkami.

## Náměty k diskusi

- Jak zvýšit vytížení akcelerátorů, aniž by hladověly prioritní zátěže?
- Kde je pro vaše požadavky na latenci správná rovnováha dávkování a cachování?
- Kdy lokální nebo suverénní nasazení ospravedlní své náklady oproti cloudu?
- Jak přiřazovat a řídit výdaje na AI napříč mnoha týmy?
- Co by mělo bránit změně promptu nebo modelu v cestě do produkce?
- Jak udržet obslužnou infrastrukturu dost přenositelnou pro změnu poskytovatele?

## Hlavní poznatky

- Akcelerátory jsou vzácné a drahé; plánujte, sdílejte a vytěžujte je záměrně.
- Dávkování, cachování a dimenzování modelu jsou hlavní páky nákladů a latence.
- Aplikace s vyhledáváním potřebují dobře provozovanou infrastrukturu embeddingů a vektorového vyhledávání.
- LLMOps (verzování promptů, pipelines hodnocení a observabilita) je provozní páteří generativní AI.
- Náklady řiďte pozorovatelně a zachovávejte přenositelnost, abyste se vyhnuli uzamčení.

## Reference a další četba

- Chip Huyen, *Designing Machine Learning Systems*.
- Google, *Site Reliability Engineering* (Beyer, Jones, Petoff, Murphy, editors).
- Jared Kaplan et al., *Scaling Laws for Neural Language Models*.
- Reza Yazdani Aminabadi et al., *DeepSpeed Inference: Enabling Efficient Inference of Transformer Models at Unprecedented Scale*.
- Woosuk Kwon et al., *Efficient Memory Management for Large Language Model Serving with PagedAttention* (vLLM).
- Andriy Burkov, *Machine Learning Engineering*.
