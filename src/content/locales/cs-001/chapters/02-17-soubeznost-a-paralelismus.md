# 2.17 Souběžnost a paralelismus

## Přehled a motivace

[Souběžnost](https://en.wikipedia.org/wiki/Concurrency_(computer_science)) (concurrency) je umění uspořádat program jako nezávislé úlohy, které mohou postupovat, aniž by na sebe čekaly. [Paralelismus](https://en.wikipedia.org/wiki/Parallel_computing) je skutečné vykonávání těchto úloh ve stejném okamžiku na více procesorech. Rozlišení není puntičkářské. Souběžnost je způsob, jak uspořádat kód, aby pomalé síťové volání nezmrazilo celý program; paralelismus je způsob, jak dokončit velký výpočet rychleji rozložením na jádra. Záměna obojího vede týmy k přidávání vláken v naději na rychlost a k tomu, že dostanou jen chyby.

U velkých týmů na tomto tématu záleží, protože právě v souběžnosti potichu umírá správnost. Jediný autor píšící jednovláknový kód o něm umí uvažovat řádek po řádku, ale jakmile mnoho autorů sdílí paměť napříč vlákny, počet možných prokládání exploduje a program, který projde všemi testy, může pod produkční zátěží stále selhat jednou z milionu, a to ne hlasitým pádem, ale poškozenými daty, zaseknutými požadavky a incidenty, které nikdo neumí reprodukovat. Tato kapitola staví na zaměření na úrovni kódu z kapitoly 2.16 (výkonnostní inženýrství) a na základech informatiky z kapitoly 2.13 a navazuje na problémy koordinace z kapitoly 3.3 (distribuované systémy), což je souběžnost napříč stroji s přidanou krutostí nespolehlivé sítě.

Pro podniky jsou chyby souběžnosti chybami propustnosti. Služby s velkým provozem žijí a umírají podle schopnosti obsloužit tisíce současných požadavků bez závodění o sdílený stav a jediný nesynchronizovaný čítač dokáže pod zátěží poškodit účetní knihu. Pro státní správu jde o správnost a auditovatelnost systémů, které běží desítky let a dotýkají se bezpečnosti, dávek nebo veřejných záznamů. Souběh v daňovém nebo zdravotním systému není nepříjemnost; je to špatná odpověď, kterou někdo bude muset později vysvětlit dozorovému orgánu. V obou prostředích je cíl stejný: udělat z bezpečné cesty výchozí, aby z mnoha lidí, kteří na kód sahají, nemusel být každý odborníkem na souběžnost.

## Klíčové zásady

- **Souběžnost je struktura, paralelismus vykonávání.** Než sáhnete po vláknech, rozhodněte, které z nich skutečně potřebujete.
- **Sdílený měnitelný stav je nepřítel.** Téměř každá chyba souběžnosti vede k tomu, že dvě úlohy sahají na táž měnitelná data.
- **Dávejte přednost neměnnosti a předávání zpráv.** O data, která se nemohou změnit, nelze závodit, a zprávy jsou bezpečnější než sdílená paměť.
- **Jádrem obtíže je nedeterminismus.** Chyba, která se objeví jednou z tisíce běhů, je celý problém, ne okrajový případ.
- **Vše omezte.** Neomezené fronty, počty vláken a rozpracovaná práce mění špičku ve výpadek.
- **Modely vyšší úrovně poráží holé zámky.** Aktéři, kanály a strukturovaná souběžnost dávají mnoha autorům bezpečný výchozí stav a každý zámek má cenu.
- **Testujte prokládání, ne jen šťastnou cestu.** Deterministické testy nechytí chybu, kterou odhalí jen vzácné pořadí.

## Doporučení

### Rozhodněte, zda potřebujete souběžnost, nebo paralelismus

Začněte pojmenováním problému. Tráví-li služba většinu času čekáním (na databáze, síťová volání nebo disk), máte zátěž vázanou na vstup a výstup a odpovědí je souběžnost: uspořádejte kód tak, aby zatímco jeden požadavek čeká, ostatní postupovaly. Jediné vlákno s async/await nebo malý pool obslouží tisíce čekajících požadavků. Je-li naopak program vázaný na procesor a propočítává se s malým čekáním, rychlost koupíte paralelismem na jádrech a tady strop určuje Amdahlův zákon (viz kapitola 2.16): sériový podíl omezí zrychlení bez ohledu na počet jader. Než navrhnete, změřte, ve kterém režimu jste.

### Se sdíleným měnitelným stavem zacházejte jako s nepřítelem

Téměř každá vada souběžnosti má tentýž tvar: dvě úlohy čtou a zapisují táž měnitelná data, aniž by se dohodly na pořadí. To je [souběhová chyba](https://en.wikipedia.org/wiki/Race_condition) a plodí ztracené aktualizace, napůl zapsané objekty a hodnoty porušující invarianty, které kód pokládal za bezpečné. Nejspolehlivější obranou je mít sdíleného měnitelného stavu méně. Dejte každé úloze vlastní data, předávejte kopie místo referencí a měnitelný stav svěřte jedinému vlastníkovi, k němuž ostatní přistupují zprávami. Musíte-li skutečně sdílet, udělejte sdílení výslovné a malé, aby recenzent viděl každé místo, kde se na stav sahá.

### Za výchozí volte neměnnost a předávání zpráv

Nejbezpečnější sdílená data jsou ta, která se nemohou změnit. [Neměnný objekt](https://en.wikipedia.org/wiki/Immutable_object) po sestrojení může číst libovolný počet vláken bez jakékoli synchronizace, protože není o co závodit. Za výchozí volte neměnnost a měnitelnost jako záměrnou výjimku. Když se úlohy musejí koordinovat, dávejte přednost předávání zpráv před sdílenou pamětí: místo sdílení společné proměnné ať jedna úloha pošle hodnotu druhé, což je filozofie přísloví z jazyka Go „nekomunikujte sdílením paměti; sdílejte paměť komunikací“. Předávání zpráv mění neviditelné chyby závislé na pořadí ve výslovný a prohlédnutelný tok dat a tato jasnost v kódu, který udržuje mnoho lidí, skoro vždy stojí za svou cenu za zprávu.

### Než holé zámky, sáhněte po modelech vyšší úrovně

Ručně psané zamykání je v zásadě správné a v praxi katastrofální, protože lidé špatně uvažují o každém prokládání. Dávejte přednost modelům, které dělají bezpečnou souběžnost výchozí. [Model aktérů](https://en.wikipedia.org/wiki/Actor_model) dává každému aktérovi soukromý stav a schránku: aktéři nikdy nesdílejí paměť a jen posílají zprávy, takže celé třídy souběhů mizí. [Komunikující sekvenční procesy](https://en.wikipedia.org/wiki/Communicating_sequential_processes) (CSP), model za kanály v jazycích jako Go, nechává nezávislé procesy předávat hodnoty typovanými kanály. Strukturovaná souběžnost váže životnost souběžných úloh na lexikální rozsah, takže úlohy nemohou přežít blok, který je spustil, a chyby se šíří místo toho, aby zmizely. Async/await dovolí psát souběžný kód vázaný na vstup a výstup sekvenčním stylem. Každý z nich zvedá podlahu pro průměrného autora, což je to, co velký tým potřebuje.

### Pochopte model paměti, atomicitu a viditelnost

Když paměť sdílíte, koušou dvě vlastnosti. **Atomicita** znamená, že operace proběhne celá najednou, nebo vůbec; prosté zvýšení (`x = x + 1`) atomické není, protože čte, sčítá a zapisuje ve třech krocích, do nichž může skočit jiné vlákno, a tak čítače ztrácejí aktualizace. **Viditelnost** znamená, že zápis jednoho vlákna se stane pozorovatelným pro jiné; bez řádné synchronizace může hodnota zapsaná na jednom jádru sedět v cache, kterou jiné nevidí, takže vlákno smyčkuje donekonečna na příznaku, který už byl nastaven. Model paměti vašeho jazyka definuje, kdy se zápisy stávají viditelnými a jaká pořadí smí kompilátor a procesor přeskládat, takže nelze předpokládat, že kód běží v pořadí, v jakém jste ho napsali. Používejte atomické typy a synchronizační primitiva jazyka místo vymýšlení vlastního schématu bez zámků.

### Synchronizační primitiva používejte záměrně a navrhujte proti uváznutí

Je-li sdílení nevyhnutelné, sáhněte po správném primitivu a respektujte jeho cenu. Zámek neboli mutex (vzájemné vyloučení) pouští do kritické sekce vždy jedno vlákno, ale serializuje přístup, takže horký zámek se stane úzkým hrdlem, které smaže přínos mnoha jader. Semafor omezuje, kolik úloh smí postupovat naráz, a tím se omezuje pool. Atomické operace nabízejí aktualizace bez zámků pro jednoduché hodnoty jako čítače, levnější než zámek, ale snadno zneužitelné na cokoli složeného. Zámky přinášejí tři klasické způsoby selhání. [Uváznutí](https://en.wikipedia.org/wiki/Deadlock) (deadlock) je, když na sebe úlohy čekají v cyklu a žádná nemůže dál, učebnicově dvě vlákna, z nichž každé drží jeden zámek a chce druhý. **Livelock** je, když úlohy na sebe neustále reagují, ale nepostupují. **Vyhladovění** (starvation) je, když úloha nikdy nedostane zdroj, protože ji ostatní neustále předbíhají. Kázně, které tomu brání, jsou konkrétní: zaveďte globální pořadí zamykání, zámky držte krátce, přidávejte vypršení, aby zaseknutá úloha selhala hlasitě, nikdy nevolejte neznámý kód při držení zámku a tam, kde vyhladovění hrozí, používejte spravedlivé plánování. Tato pravidla sepište, protože nový autor je z kódu samotného znovu neobjeví.

### Omezte fronty, pooly a rozpracovanou práci zpětným tlakem

Neomezená fronta je časovaná bomba. Při špičce provozu práce přichází rychleji, než odtéká, fronta roste bez meze, paměť se zaplní a služba zemře způsobem, který vypadá jako záhadný pád z nedostatku paměti, ne jako přetížení, kterým je. Omezte každou frontu, zastropujte každý pool vláken a uplatněte [zpětný tlak](https://en.wikipedia.org/wiki/Back_pressure) (backpressure): když je systém plný, signalizujte proti proudu, aby zpomalil, nebo práci rychle odmítněte, místo abyste přijímali nekonečno práce, kterou nedokončíte. Velikost poolů přizpůsobte zátěži (zhruba počtu jader u práce vázané na procesor, vyšší u práce vázané na vstup a výstup, kde vlákna hlavně čekají) a mez berte jako záměrné rozhodnutí o kapacitě. Souvisí to se vzorci odolnosti z kapitoly 3.3.

### Datový paralelismus používejte tam, kde je práce triviálně paralelní

Některé problémy se čistě dělí: uplatněte tutéž operaci na každý prvek velké datové sady, přičemž žádný prvek nezávisí na jiném. Tento datový paralelismus je nejpřívětivější druh, protože sdíleného stavu, o který závodit, je málo a zrychlení se může blížit počtu jader, jak ukazují pipeliny map-reduce, paralelní operace nad poli i vektorizovaný numerický kód. I zde respektujte Amdahlův zákon: krok sloučení nebo redukce je často sériový a omezí zisk a režie dělení může u malých vstupů převážit. Sáhněte po něm, když je práce na prvek podstatná a prvky jsou skutečně nezávislé; jinak je nejjednodušší sekvenční verze často dost rychlá i mnohem snáze udržitelná ve správnosti, což zdůrazňují i konstrukční praxe z kapitoly 2.9.

### Nedeterministický kód testujte a laďte záměrně

Chyby souběžnosti jsou nedeterministické, takže běžné testy, které spustí jedno prokládání, většinou minou. Zaútočte na problém záměrně zátěžovými a fuzz testy, které spouštějí mnoho úloh s náhodným časováním, aby vytřásly vzácná pořadí. Sáhněte po detektorech souběhů a sanitizérech vláken, nástrojích, které instrumentují přístup do paměti a chytí datové souběhy, i když se chybné prokládání v tomto běhu nestalo. Kde to platforma nabízí, použijte deterministickou simulaci nebo řízené plánovače, které přehrají konkrétní prokládání a změní heisenbug v reprodukovatelný, a navrhujte tak, aby zaseknutí v produkci dovolilo zachytit stavy vláken a vlastnictví zámků, což navazuje na ladicí kázeň z kapitoly 2.15. Především dávejte přednost návrhům (neměnnost, předávání zpráv, jediné vlastnictví), které celé kategorie těchto chyb znemožňují, protože chybu, kterou nemůžete vytvořit, nikdy nemusíte ladit.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Sdílená paměť se zámky | Rychlé na operaci; známé | Souběhy, uváznutí a chyby viditelnosti; mnoha autorům těžké udržet správné |
| Neměnnost | Není třeba synchronizace; čtení triviálně bezpečné pro vlákna | Náklad kopírování; nepohodlné u velkých měnitelných struktur |
| Předávání zpráv (aktéři, kanály) | Výslovný tok dat; mizí celé třídy chyb | Režie za zprávu; může skrýt zpětný tlak, jsou-li fronty neomezené |
| Async/await | Levná souběžnost pro práci vázanou na vstup a výstup; kód vypadá sekvenčně | Žádný paralelismus pro procesorovou práci; blokování jedné úlohy zastaví ostatní |
| Strukturovaná souběžnost | Jasné životnosti úloh; chyby se šíří; žádné uniklé úlohy | Novější, v některých ekosystémech méně dostupná |
| Datový paralelismus | Téměř lineární zrychlení u nezávislé práce | Amdahlův strop; režie převáží u malých vstupů |
| Atomické operace / bez zámků | Žádné soupeření o zámky u jednoduchých hodnot | Extrémně snadné nenápadně pokazit; těžko se recenzuje |

Ústředním napětím je bezpečnost proti holé rychlosti a řešením je nejdřív koupit správnost a výkon utrácet jen tam, kde měření prokáže, že musíte. Holé zamykání sdílené paměti je nejrychlejší na operaci a nejnebezpečnější na řádek kódu; modely vyšší úrovně stojí trochu propustnosti a vrátí mnoho bezpečí a jasnosti a u kódu udržovaného mnoha rukama se tato směna rozhodně vyplatí. Ručně laděnou souběžnost bez zámků si nechte na malá horká místa, kde profiler (kapitola 2.16) prokáže, že režie koordinace záleží, a i ta držte za dobře otestovanou hranicí.

## Otázky k diskusi s týmem

1. **U vaší nejvytíženější služby: je zátěž vázaná na vstup a výstup, nebo na procesor, a odpovídá tomu návrh souběžnosti?** Týmy běžně přidávají pooly vláken službám, které tráví 95 % času čekáním na databázi, a získají soupeření, ale žádnou propustnost, nebo se snaží paralelizovat výpočet, jehož sériový podíl omezí jakékoli zrychlení. Správný návrh plyne z režimu: async nebo malý pool pro práci plnou čekání, skutečný paralelismus na jádrech pro práci plnou výpočtů. Přineste profil, který ukazuje, kam čas skutečně jde, ne předpoklad, a většinu-li času zabírá výpočet, změřte sériový podíl a nechte Amdahlův zákon říct strop. Odpověď určí, zda sáhnete po async, omezeném poolu, nebo datovém paralelismu.

2. **Jaká je v týmu výchozí cesta sdílení stavu mezi úlohami a je bezpečná ze své konstrukce?** Ve velkém týmu záleží na výchozím stavu víc než na výjimkách, protože většinu kódu píší lidé, kteří nejsou specialisté na souběžnost a opíší jakýkoli vzorec, který už tam je. Je-li výchozím sdílený měnitelný objekt hlídaný nahodilými zámky, jste od souběhu, který vyplave za měsíce v produkci, vzdáleni jeden zapomenutý zámek. Je-li výchozím neměnnost a předávání zpráv, celé kategorie chyb nikdy nenastanou a vzácné místo, které skutečně potřebuje sdílenou paměť, vyčnívá pro pečlivou recenzi. Proberte, po čem by dnes sáhl nový inženýr, zda by vaše recenze chytily nesynchronizovaný zápis a jak udělat z bezpečné cesty tu snadnou.

3. **Jak byste našli, reprodukovali a opravili chybu souběžnosti, která se objeví jednou z milionu požadavků v produkci?** Poctivá odpověď mnoha týmů je, že by to neuměly, protože chyba zmizí, když se dívají, a jejich testy spouštějí jen jedno neškodné prokládání. To by vás mělo znepokojit, protože tyto chyby potichu poškozují data a rozežírají důvěru. Mluvte o tom, zda v průběžné integraci spouštíte detektory souběhů a sanitizéry vláken, zda provádíte zátěžové testy s náhodným časováním a zda vaše produkční observabilita zachytí stav vláken a zámků v okamžiku zaseknutí. Nejlepší týmy odpovídají tak, že volbou modelu většinu takových chyb znemožní, takže zbytek je vzácný a ohraničený.

4. **Kde ve vašem systému stále existuje neomezená fronta nebo nezastropovaný pool vláken a co se s nimi stane při náhlé desetinásobné špičce?** Záleží na tom, protože neomezená rozpracovaná práce je selhání, které se maskuje jako záhadný pád z nedostatku paměti: práce přichází rychleji, než odtéká, paměť se zaplní a služba zemře s vzhledem hardwarové poruchy místo přetížení. Protilehlé ohledy jsou skutečné, protože příliš nízká mez odmítne legitimní provoz a příliš vysoká pád jen oddálí, takže číslo je rozhodnutí o kapacitě, ne tip. Přineste soupis každé fronty a poolu, jeho současnou mez (nebo přiznání, že žádnou nemá), chování zpětného tlaku při zaplnění a doklady ze zátěžových testů, jak se systém na hraně zhoršuje. U podnikové flotily může jediná neomezená fronta kaskádovat do výpadku celé flotily a u státní platformy, která musí zůstat dostupná občanům, je vlídné odmítnutí s jasnou chybou povinností služby, takže mez i její cesta odmítnutí patří do kapacitního plánu a runbooku, ne do paměti jednoho inženýra.

5. **Jaká je politika týmu pro používání modelů souběžnosti vyšší úrovně proti ručně psaným zámkům a kde jste povolili výjimky?** Výchozí model rozhoduje, jak bezpečná je průměrná změna, protože většina autorů nejsou specialisté na souběžnost a opíšou jakýkoli existující vzorec: aktéři, kanály a strukturovaná souběžnost zvedají podlahu všem, zatímco holé zamykání je správné teoreticky a v praxi zdrojem uváznutí. Napětí je v tom, že modely vyšší úrovně stojí trochu režie na zprávu nebo úlohu a profiler občas prokáže, že horká cesta potřebuje ručně laděný kód bez zámků, takže plošný zákaz je stejně špatný jako volná zábava. Přineste seznam míst, kde jste sáhli pod bezpečný výchozí stav, doklady z profilování, které každé ospravedlnily, a jak je každá výjimka ohrazena otestovanou hranicí a zdokumentovaným pořadím zamykání. Ve velkém podniku tato politika brání tisícům přispěvatelů, aby si každý vynalézal nebezpečné schéma, a v dlouhověkém státním systému dovolí recenzentovi po letech pochopit, proč byl nebezpečný vzorec povolen, a potvrdit, že je stále odůvodněný.

6. **Když se rozhodnete paralelizovat výpočet, jak měříte sériový podíl a kdo odpovídá za potvrzení, že zrychlení je skutečné?** Týmy běžně rozloží výpočet na jádra a slaví číslo, které by profiler nikdy nepotvrdil, protože Amdahlův zákon omezuje zisk na převrácenou hodnotu sériového podílu bez ohledu na počet přidaných jader a režie dělení a slučování může u malých vstupů přínos zcela smazat. Protilehlým tahem je, že paralelismus přidává skutečnou složitost a nový prostor pro souběhy, takže otázka zní, zda naměřené zrychlení ospravedlňuje riziko pro správnost, které na sebe berete. Přineste profil, který izoluje sériovou část, velikosti vstupů, kde paralelismus skutečně vyhrává, a benchmark před a po na reprezentativním hardwaru místo nadějného odhadu. U podniku platícího za velkou výpočetní flotilu se poctivá analýza sériového podílu mění v ušetřené nebo promrhané výdaje na hardware a u státního orgánu odpovědného za náklady veřejného systému by osoba, která paralelní návrh schválila, měla umět při auditu ukázat měření, které ho ospravedlnilo.

## Pohled podle sektoru

**Startup.** S maličkým týmem a bez rezervy kupte správnost strukturou, ne specialistou na souběžnost, kterého si nemůžete dovolit. Sáhněte po jediném bezpečném výchozím stavu, který vám jazyk dává, async/await pro práci vázanou na vstup a výstup, jedna vlastnící úloha nebo aktér pro jakýkoli sdílený stav, a ručně laděné zamykání úplně vynechte. Ztracená aktualizace v platební cestě vás potopí rychleji než chybějící funkce, proto utraťte tu trochu kódu navíc, abyste tuto třídu chyb znemožnili, a jděte dál.

**Malá firma.** Nikdo nemá souběžnost v popisu práce, proto dávejte přednost platformám a spravovaným službám, které ji řeší za vás: databázová transakce, hostovaná fronta nebo model požadavků frameworku poráží vlákna udržovaná ručně. Při hodnocení nástroje berte otázku „dělá tohle souběžnost standardně bezpečnou“ jako otázku koupit, nebo postavit a dejte přednost volbě, kde špatné prokládání nemůže potichu poškodit záznam zákazníka. Sdílený měnitelný stav držte mimo vlastní kód, kdekoli ho může místo vás držet omezená spravovaná služba.

**Podnik.** Napříč mnoha týmy je cílem firemní výchozí stav, který udrží tisíce přispěvatelů v bezpečí: neměnnost a předávání zpráv jako norma, modely vyšší úrovně před holými zámky, omezené fronty a pooly se zpětným tlakem a zdokumentované globální pořadí zamykání. Zakotvěte to v inženýrských standardech, vymáhejte detektory souběhů a zátěžovými testy v CI a řiďte výjimky, kde profiler ospravedlnil kód bez zámků, aby každá zůstala za otestovanou a zrecenzovanou hranicí. Kapacitu souběžnosti spravujte jako záležitost celé flotily s mezemi front a velikostmi poolů svázanými s naměřenou zátěží.

**Státní správa.** Správnost a auditovatelnost systémů, které běží desítky let, převažují nad holou propustností. Požadujte, aby každý přechod stavu byl zaznamenán a přehratelný, takže podezřelý souběh lze reprodukovat a opravu dozorovému orgánu prokázat, a pro rozhodnutí dotýkající se dávek, bezpečnosti nebo veřejných záznamů držte deterministické cesty bez AI. Nákup by měl vyžadovat, aby dodavatelé zveřejnili svůj model souběžnosti a doklady o pokrytí detektory souběhů a zátěžovými testy, protože špatná odpověď pod zátěží ve veřejném systému není nepříjemnost, ale něco, co musí odpovědný úředník později vysvětlit.

## Příklady

**Startup.** Malý tým dodá platební funkci a všimne si, že zůstatky účtů se pod zátěží občas o pár haléřů rozjedou. Příčinou je prosté čtení, úprava a zápis pole zůstatku ze souběžných obsluh požadavků, souběh se ztracenou aktualizací. Místo posypání zámky přesunou zůstatek každého účtu za jedinou vlastnící úlohu, která zpracovává debety a kredity jako zprávy, jednu po druhé. Rozjezd zmizí, o kódu se snadno uvažuje a přidají zátěžový test, který vypálí tisíce souběžných převodů jako pojistku opravy. Jedna strukturální změna a celá třída chyb je vyřízena.

**Podnik.** Objednávková služba s velkou propustností, která zvládá desítky tisíc požadavků za sekundu, trpí během provozních špiček opakovanými skoky latence a občasnými pády z nedostatku paměti. Vyšetřování najde neomezenou frontu práce za poolem vláken, která roste bez meze, jakmile poptávka překročí kapacitu. Tým frontu omezí, zastropuje pool na velikost vázanou na počet jader a přidá zpětný tlak, který přebytečnou zátěž rychle odmítne s jasnou chybou. Propustnost se stane předvídatelnou, pády ustanou a horký zámek nad sdílenou cache nahradí struktura bez zámků teprve poté, co profiler prokáže, že soupeření je skutečné. Bezpečné výchozí stavy pro mnoho autorů a vyladěná souběžnost jen tam, kde je změřená.

**Státní správa.** Národní platforma dávek běží desítky let a musí produkovat auditovatelné a správné výsledky i při souběžných aktualizacích spisů. Tým zvolí neměnnost a předávání zpráv jako firemní výchozí stav, každý kus měnitelného stavu svěří jedinému vlastníkovi a kde zámky zůstávají, zavede globální pořadí zamykání, vše zapsané v inženýrských standardech. V pipeline spouštějí sanitizéry vláken a náhodné zátěžové testy a navrhují tak, aby každý přechod stavu byl zaznamenán a přehratelný pro dozor, což jim při podezření na vzácné prokládání umožní opravu reprodukovat a prokázat. Správnost a auditovatelnost jsou požadavky první třídy, ne dodatečné myšlenky o výkonu.

## Obchodní zdůvodnění: motivace, ROI a TCO

Výnosem z ukázněné souběžnosti jsou incidenty, které se nikdy nestanou. Jediný produkční souběh může poškodit data v tisících záznamů a náklad zahrnuje jak hodiny inženýrů při hledání chyby, která se při pozorování schovává, tak mnohem větší cenu rekonciliace špatných dat, informování dotčených uživatelů a obnovy důvěry. Právě proto, že jsou nedeterministické, patří tyto vady k nejdražším k diagnostice, takže honba za jedním heisenbugem může zastínit úsilí zvolit bezpečný model na začátku.

Přínos se projeví i v propustnosti a nákladech. Správně nastavená souběžnost dovolí službě zvládnout na témže hardwaru mnohem víc zátěže, což je u velké flotily opakující se úspora, zatímco zpětný tlak a omezené fronty brání kaskádovým výpadkům, které ze špičky provozu udělají veřejný incident. Celkové náklady vlastnictví jsou skromné a hlavně kulturní: investujete do firemního stylu (neměnnost, předávání zpráv, strukturovaná souběžnost), do nástrojů (detektory souběhů, sanitizéry vláken, zátěžové sestavy v CI) a do standardů, které zakódují pořadí zamykání a omezování. Alternativou je kódová báze, kde správnost závisí na tom, že každý autor zůstane navždy odborníkem, a to žádný rostoucí tým neudrží. Argument vedení předložte v jeho jednotkách: odvrácený souběh přeložte na odvrácené incidenty poškození dat, zpětný tlak na odvrácené výpadky a bezpečný výchozí stav na ušetřený čas zaškolení.

## Antivzory a úskalí

- **Přidávání vláken pro rychlost u práce vázané na vstup a výstup.** Víc vláken u služby plné čekání koupí soupeření, ne propustnost.
- **Sdílený měnitelný stav všude.** Libovolné vlákno měnící libovolný objekt dělá ze správnosti věc štěstí, kterou žádný recenzent neověří.
- **Neomezené fronty a pooly.** Špička frontu nafukuje, dokud paměť nezemře; pád vypadá záhadně, ale je to prosté přetížení.
- **Nahodilé zamykání bez globálního pořadí.** Zámky braté v kódové bázi v různém pořadí pod zátěží uváznou.
- **Předpoklad, že kód běží v napsaném pořadí.** Přehlížení modelu paměti, takže chyba viditelnosti nechá vlákno točit na zastaralé hodnotě.
- **Ručně vyrobená chytrost bez zámků.** Vlastní schémata bez zámků jsou skoro vždy nenápadně chybná a téměř nemožná k recenzi.
- **Testování jen šťastného prokládání.** Deterministické testy projdou, zatímco pořadí jednou z milionu poškozuje produkci.
- **Volání neznámého kódu při držení zámku.** Zpětné volání, které blokuje nebo znovu vstupuje, mění kritickou sekci v uváznutí.

## Model zralosti

- **Úroveň 1 (Zahájení):** Souběžnost je nahodilá a reaktivní. Vlákna a zámky se přidávají instinktem, sdílený měnitelný stav je všude a fronty jsou neomezené. Souběhy se vynořují jako nereprodukovatelné produkční incidenty, které nikdo nediagnostikuje, a žádné nástroje k jejich chytání nejsou.
- **Úroveň 2 (Rozvoj):** Některé týmy se naučily základní praxe: zámky používají opatrněji a omezují nejnápadnější fronty. Existuje neformální povědomí o soubězích a uváznutí a pár kritických cest dostává navíc pozornost. Praxe je mezi týmy nekonzistentní, testování je stále hlavně jednoho prokládání a bezpečné vzorce žijí v lidech, ne v písemné podobě.
- **Úroveň 3 (Standardizace):** Organizace má zdokumentovaný firemní styl vymáhaný všude: neměnnost a předávání zpráv jako výchozí, modely vyšší úrovně před holými zámky, omezené fronty a pooly se zpětným tlakem a zdokumentované globální pořadí zamykání. V CI běží detektory souběhů a zátěžové testy a volby souběžnosti plynou z toho, zda je práce vázaná na vstup a výstup, nebo na procesor.
- **Úroveň 4 (Řízení):** Organizace měří a řídí svůj stav souběžnosti proti základním hodnotám. Sleduje pokrytí detektory souběhů a sanitizéry vláken napříč službami, eviduje hloubku front, čas čekání na zámky, nasycení poolů a míry odmítnutí jako monitorované metriky a zátěžově testuje křivku zhoršování, takže každá mez je rozhodnutím o kapacitě podloženým daty. Incidenty souběžnosti se počítají a sledují v trendech, sériové podíly paralelizovaných zátěží se měří proti skutečně dosaženému zrychlení a rozhodnutí, zda nový návrh pustit, stojí na těchto dokladech, ne na instinktu.
- **Úroveň 5 (Orchestrace):** Bezpečná souběžnost je pro každého autora cestou nejmenšího odporu a praxe se průběžně zlepšuje a je začleněná napříč organizací. Celé třídy chyb jsou z konstrukce nemožné, horká místa se ladí jen tam, kde to profilování prokáže, a deterministické přehrání dělá ze vzácné zbývající chyby reprodukovatelnou. Správnost a auditovatelnost jsou průběžně bráněné vlastnosti, meze kapacity se přizpůsobují pozorované zátěži a standardy se vyvíjejí s platformou a zátěží.

## Náměty k diskusi

1. Kdybyste dnes provedli audit nejvytíženější služby, kolik jejího stavu je sdílené a měnitelné a kolik z toho sdílení je skutečně nutné?
2. Jaká je výchozí odpověď týmu, když někdo potřebuje koordinovat dvě úlohy, a chtěli byste raději neměnnost, nebo předávání zpráv?
3. Kde se ve vašem systému stále skrývají neomezené fronty nebo nezastropované pooly a co by se s nimi stalo při náhlé desetinásobné špičce provozu?
4. Obsahují vaše běhy průběžné integrace detektor souběhů nebo sanitizér vláken a kdy naposledy něco zachytil před produkcí?
5. Jaký je sériový podíl u vaší nejparalelnější zátěže a neomezuje Amdahlův zákon zrychlení, za nímž se ve skutečnosti ženete?
6. Dokázal by váš tým na požádání reprodukovat chybu prokládání, která nastane jednou z milionu, a co by k tomu bylo třeba?

## Hlavní poznatky

- Souběžnost uspořádává program jako nezávislé úlohy, paralelismus je vykonává naráz. Než přidáte vlákna, rozhodněte, které potřebujete.
- Sdílený měnitelný stav je kořenem téměř každé chyby souběžnosti; za bezpečný výchozí stav pro mnoho autorů volte neměnnost a předávání zpráv.
- Po modelech vyšší úrovně (aktéři, kanály, strukturovaná souběžnost, async/await) sahejte dřív než po ručně psaných zámcích, které jsou správné teoreticky a nebezpečné prakticky.
- Pochopte atomicitu, viditelnost a model paměti; používejte správné primitivum, zámky držte krátce a zaveďte globální pořadí zamykání, abyste se vyhnuli uváznutí, livelocku a vyhladovění.
- Omezte každou frontu a pool a uplatněte zpětný tlak, aby se špička zhoršovala vlídně místo pádu (kapitola 3.3).
- Prokládání testujte záměrně detektory souběhů, zátěžovými testy a přehráváním (kapitola 2.15) a při paralelizaci respektujte Amdahlův zákon (kapitola 2.16).
- Pro podniky je to propustnost a odvrácené incidenty; pro státní správu správnost a auditovatelnost dlouhověkých systémů.

## Reference a další četba

- Brian Goetz et al., *Java Concurrency in Practice* (atomicity, visibility, the memory model, and safe publication).
- Herb Sutter, "The Free Lunch Is Over" (why software must embrace concurrency as clock speeds plateau).
- Leslie Lamport, "Time, Clocks, and the Ordering of Events in a Distributed System" (ordering and the foundations of concurrent reasoning).
- C. A. R. Hoare, "Communicating Sequential Processes" (*Communications of the ACM*, 1978): the CSP model behind channels.
- Carl Hewitt, Peter Bishop, and Richard Steiger, "A Universal Modular Actor Formalism for Artificial Intelligence" (the origin of the actor model).
- Edsger W. Dijkstra, "Cooperating Sequential Processes" (semaphores, mutual exclusion, and the deadlock problem).
- Maurice Herlihy and Nir Shavit, *The Art of Multiprocessor Programming* (locks, atomics, and lock-free data structures).
- Nathaniel J. Smith, "Notes on Structured Concurrency, or: Go Statement Considered Harmful" (the case for structured concurrency).
- Martin Kleppmann, *Designing Data-Intensive Applications* (concurrency and consistency where memory meets distributed systems).
- Gene M. Amdahl, "Validity of the Single Processor Approach to Achieving Large-Scale Computing Capabilities" (1967): the origin of Amdahl's law.
