# 2.9 Konstrukce softwaru

## Přehled a motivace

[Konstrukce softwaru](https://en.wikipedia.org/wiki/Software_construction) je místo, kde se návrh mění v běžící kód. Je to detailní práce kódování, ověřování, [jednotkového testování](https://en.wikipedia.org/wiki/Unit_testing), [integračního testování](https://en.wikipedia.org/wiki/Integration_testing) a [ladění](https://en.wikipedia.org/wiki/Debugging). Příručka [Software Engineering Body of Knowledge](https://en.wikipedia.org/wiki/Software_Engineering_Body_of_Knowledge) (SWEBOK) zachází s konstrukcí jako s vlastní znalostní oblastí, a to z dobrého důvodu: tady se odehrává většina vaší každodenní práce. Volby, které činíte řádek po řádku (jak zvládáte složitost, jak zpracováváte chyby, jak čitelné věci zanecháte), rozhodují o tom, zda se systému bude dát rozumět, měnit jej a důvěřovat mu po další roky.

U velkého týmu je konstrukce skupinovým úsilím, ne sólovým. Stovky inženýrů píší do sdílené kódové základny, která přežije působení kteréhokoli jednotlivce v týmu. Laťka tedy není „funguje to dnes na mém stroji“. Je to „může cizí člověk tohle bezpečně změnit za pět let“. Konstrukce navazuje nahoru na požadavky (kapitola 2.8) a návrh (kapitola 2.2), které vám říkají, co stavět a jakého je to tvaru. Navazuje do stran na standardy kódování (kapitola 2.1), testování (kapitola 2.4) a revizi kódu (kapitola 2.5), které utvářejí, jak se práce vyjadřuje, ověřuje a kontroluje. Dobrá konstrukce mění zdravý návrh v udržovatelné aktivum. Špatná konstrukce mění i dobrý návrh v závazek.

V podnikovém a státním prostředí nese konstrukce extra váhu. Tyto systémy jsou dlouho žijící, silně regulované a často kritické pro bezpečnost nebo občany. [Defenzivní programování](https://en.wikipedia.org/wiki/Defensive_programming), disciplinované zpracování chyb a kód, který je zjevně správný, zde nejsou drobnosti; jsou to požadavky na zajištění, audit a kontinuitu napříč desetiletími a obměnou personálu. Cílem je kód, který sděluje svůj záměr, odolává selhání a dá se ověřit. Kód, který jen běží, nestačí.

## Klíčové zásady

- Minimalizujte především složitost; hlavním nepřítelem konstrukce ve velkém měřítku je kód, kterému nikdo plně nerozumí.
- Předvídejte změnu; konstruujte tak, aby byly pravděpodobné budoucí úpravy lokalizované a levné.
- Konstruujte pro ověřování; pište kód, jehož správnost je snadné zkontrolovat testy, revizí a úvahou.
- Znovupoužívejte záměrně; stavte na důvěryhodných existujících komponentách místo vynalézání kola, ale vyhněte se vazbě na špatné abstrakce.
- Dodržujte standardy; konzistence napříč kódovou základnou snižuje kognitivní cenu každé budoucí změny.
- Zpracovávejte chyby a neplatné stavy výslovně; činte způsoby selhání viditelnými místo tichých.
- Držte kód čitelný; konstrukce je komunikace s budoucími správci na prvním místě a s překladačem na druhém.

## Doporučení

### Minimalizace složitosti jako hlavní disciplína

Učiňte snižování složitosti, podstatné i nahodilé, svým ústředním cílem. Pište malé funkce a moduly s jediným účelem. Dávejte přednost jasným jménům před chytrými triky. Držte vnoření mělké a tok řízení lineární. Lokalizujte rozhodnutí, aby vás porozumění jednomu kusu kódu nenutilo držet v hlavě celý systém. Složitost je to, co činí velké kódové základny pomalými na změnu a nebezpečnými na dotek, takže každou volbu vážte podle toho, zda složitost přidává, nebo odebírá. Aplikujte principy návrhu z kapitoly 2.2 i v malém měřítku: vysoká soudržnost, nízká vazba a jasné [oddělení zájmů](https://en.wikipedia.org/wiki/Separation_of_concerns) záleží v jediné funkci stejně jako v architektuře.

### Konstruujte pro změnu a pro ověřování

Myslete dopředu na změny, které nejpravděpodobněji přijdou (nová obchodní pravidla, nové integrace, nové předpisy), a izolujte je za stabilními rozhraními, aby změna zůstala lokální. Zároveň pište kód, který se snadno ověřuje: [čisté funkce](https://en.wikipedia.org/wiki/Pure_function) (stejné vstupy vždy dají stejný výstup, bez vedlejších účinků) kde můžete, minimální skrytý stav a výslovné závislosti, aby je testy mohly nahradit. Kód, který se těžko testuje, je obvykle kód, kterému se těžko rozumí a který se těžko mění. Testovatelnost (kapitola 2.4) je signál návrhu, ne jen starost QA.

### Znovupoužívejte záměrně a standardizujte

Sáhněte po dobře udržovaných, důvěryhodných knihovnách a interních komponentách dříve než po přepisování základní logiky a používejte je skrze jasná rozhraní (kapitola 2.3). Znovupoužitelné komponenty budujte jen tehdy, když existuje skutečný druhý případ použití, protože příliš časné zobecňování je vlastní formou složitosti. Aplikujte standardy kódování a stylu své organizace (kapitola 2.1) jednotně, ideálně vynucované automatickými formátovači a [lintery](https://en.wikipedia.org/wiki/Lint_(software)), aby se celá kódová základna četla, jako by ji psal jeden pečlivý autor.

### Praktikujte defenzivní programování s úsudkem

Validujte vstupy na hranicích důvěry (externí požadavky, vstup a výstup souborů a sítě, uživatelský vstup) a zacházejte s jakýmikoli daty překračujícími tyto hranice jako s nepřátelskými, dokud se neprokáže opak. Uvnitř dobře otestovaného modulu však nezahlcujte každý řádek redundantními kontrolami, které skrývají logiku a potlačují skutečná selhání. Pravidlo je jednoduché: braňte se na hranicích, uvnitř nich důvěřujte. Používejte [aserce](https://en.wikipedia.org/wiki/Assertion_(software_development)) k dokumentaci a vynucení invariantů, které by v korektním programu nikdy neměly být nepravdivé. Používejte [výjimky](https://en.wikipedia.org/wiki/Exception_handling) a zpracování chyb pro podmínky, které se za běhu legitimně mohou stát. Držte obojí oddělené: aserce hlídají předpoklady programátora, zpracování chyb řídí očekávané selhání.

### Zpracovávejte chyby výslovně a selhávejte bezpečně

U každé chyby rozhodněte záměrně, co dělat: zotavit se, zopakovat, propagovat nebo rychle selhat. Nikdy tiše nepolykejte výjimku ani neignorujte vrácenou chybu; potlačené selhání se později vrátí jako záhadná vada. Udržujte kontext ve zprávách o chybách a logech, aby se selhání dala diagnostikovat. V systémech kritických pro bezpečnost a občany selhávejte do bezpečného, známého stavu místo pokračování v poškozeném. Věnujte cestě chyby stejně promyšlenou pozornost jako šťastné cestě, protože v produkci je cesta chyby místem, kde se důvěra získává nebo ztrácí.

### Zabudujte kvalitu během konstrukce

Kvalita se zabudovává, ne kontroluje dodatečně. Pište jednotkové testy vedle kódu, spouštějte [statickou analýzu](https://en.wikipedia.org/wiki/Static_program_analysis) a lintery průběžně a držte funkce dost malé, aby se o nich dalo uvažovat. Používejte samovysvětlující jména a strukturu, aby vaše komentáře mohly vysvětlovat proč, ne co. [Refaktorujte](https://en.wikipedia.org/wiki/Code_refactoring) za pochodu, aby byl kód obyvatelný. Revize kódu (kapitola 2.5) je lidská záchranná síť, ale většina kvality musí být přítomna ještě před jejím začátkem.

### Vyberte a standardizujte konstrukční nástroje

Standardizujte sadu nástrojů (překladače, systémy sestavení, formátovače, lintery, statické analyzátory, debuggery, správce závislostí a konfigurace IDE), aby každý inženýr pracoval v konzistentním, reprodukovatelném prostředí. Zapojte tyto nástroje do pipeline, aby kontroly kvality nebyly volitelné. Nástroje pro kódování s asistencí AI zaveďte záměrně a zacházejte s jejich výstupem jako s konceptem, který musí projít týmiž standardy, revizí a testy jako jakýkoli jiný kód.

## Kompromisy: výhody a nevýhody

| Praxe | Výhody | Nevýhody |
|---|---|---|
| Agresivní minimalizace složitosti | Čitelné, měnitelné, nízká míra vad | Může působit pomalu; riziko přílišné abstrakce při špatné aplikaci |
| Rozsáhlé defenzivní kontroly | Zachycují špatné stavy brzy, robustní hranice | Zaneřádí logiku; při přehánění mohou maskovat skutečné chyby |
| Aserce pro invarianty | Dokumentují a vynucují předpoklady | V některých produkčních sestaveních vypnuté; nejsou zpracováním chyb |
| Hojné znovupoužití knihoven | Méně kódu k vlastnění; rychlejší dodávky | Riziko závislostí, vazba, expozice dodavatelského řetězce |
| Přísné standardy a linting | Jednotná, bezfrikční kódová základna | Předběžné nastavení; může jednotlivcům připadat strnulé |
| Konstrukce pro testovatelnost | Ověřitelný, měnitelný kód | Může přidat nepřímost, kterou někteří vnímají jako ceremonii |

Základním kompromisem v konstrukci je krátkodobá rychlost versus dlouhodobá měnitelnost. Zkracování cesty (přeskakování zpracování chyb, tolerování složitosti, ignorování standardů) působí v tu chvíli rychleji a téměř vždy je během života systému dražší. Opačným selháním je přenavržení: příliš mnoho defenzivnosti, spekulativní abstrakce a obecnost, kterou nikdo nepotřebuje. Zkušená konstrukce žije uprostřed: tak jednoduchá, jak je možné, tak defenzivní, jak hranice vyžadují, a ne víc.

## Otázky k diskusi s týmem

1. **Jaká je naše sdílená, konkrétní definice „příliš složitého“ a kde ji vynucujeme před sloučením?** „Minimalizujte složitost“ je ústřední disciplínou konstrukce, ale jako heslo prohrává každý spor s termínem. U velkého týmu, kde stovky lidí píší do jedné kódové základny, musí být složitost měřitelná, takže se dohodněte na signálech, podle kterých skutečně budete jednat: délka funkce, hloubka vnoření, cyklomatická složitost a počet věcí, které musí čtenář držet v hlavě, aby pochopil jednu změnu. Přineste na schůzku svého nejhoršího pachatele a zeptejte se, zda by jej vaše současná revize zachytila. Odpověď by se měla proměnit v bránu v pipeline nebo položku kontrolního seznamu revize, protože práh vynucovaný nástrojem má větší cenu než zásada vynucovaná silou vůle a ušetří vašeho dalšího zaměstnance pomalé akumulace kódu, kterého se nikdo nemůže bezpečně dotknout.

2. **Chovají se naše cesty chyb v produkci tak, jak jsme navrhli, a kdy jsme naposledy nějakou záměrně vyzkoušeli?** Rada konstrukce říká věnovat cestě chyby stejnou pozornost jako šťastné cestě, přesto je cesta chyby obvykle nejméně testovaným kódem, který vlastníte, a v systému kritickém pro občany nebo bezpečnost je místem, kde se důvěra získává nebo ztrácí. Potlačená výjimka nebo ignorovaný návratový kód se po týdnech stává záhadnou vadou a „selhat do bezpečného stavu“ je slib, který nemůžete dodržet, pokud jste to nikdy neviděli nastat. Přineste historii svých incidentů: kolik minulých výpadků se vysledovalo k spolknuté chybě nebo netestované cestě obnovy? Akcí je testovat selhání záměrně (vložit zamítnutou kartu, časový limit, nesprávně utvářený vstup) a vyžadovat, aby byla každá chyba zpracována, zalogována s kontextem, nebo propagována, nikdy tiše zahozena.

3. **Které části naší kódové základny se těžko testují a co nám tato obtíž říká o návrhu?** Kód, který testům vzdoruje, je téměř vždy kód, který skrývá stav, váže se na špatné závislosti nebo dělá příliš mnoho, takže testovatelnost je signál návrhu, ne dodatečná starost QA. U dlouho žijícího podnikového systému na tom záleží, protože moduly, které je dnes bolestivé testovat, jsou ty, kterých se cizí člověk za pět let bude bát změnit. Přineste třídu nebo službu, jejíž testy váš tým nesnáší psát, a zeptejte se proč: je stav skrytý, nejdou závislosti nahradit, dělá funkce tři věci? Odpověď by měla vést refaktorování k čistým funkcím, výslovným závislostem a malým jednoúčelovým jednotkám, protože učinit kód ověřitelným je táž práce jako učinit jej srozumitelným a levným na změnu.

4. **Kdy znovupoužijeme externí knihovnu versus zbudujeme schopnost sami a kdo vlastní riziko dodavatelského řetězce, které na sebe bereme?** Sáhnout po důvěryhodné knihovně je rychlejší než vynalézat základní logiku, přesto je každá přidaná závislost kód, který neřídíte, nemůžete snadno auditovat a musíte jej záplatovat v den, kdy je kompromitován. U velkého týmu je nebezpečím, že sto inženýrů si každý natahuje vlastní tranzitivní závislosti, dokud nikdo nedokáže říct, co kódová základna skutečně spouští. Přineste svůj soupis závislostí a zeptejte se na tři konkrétní věci: kolik knihoven je neudržovaných, kolik nese známé zranitelnosti a kolik obaluje logiku dost jednoduchou, aby ji šlo vlastnit přímo. Konkurující úvaha je skutečná, protože psát si vlastní kryptografii nebo práci s daty je téměř vždy horší než osvědčená knihovna, takže cílem je záměrná politika znovupoužití, ne plošné vyhýbání se. V podnikovém a státním prostředí přidejte hledisko zadávání zakázek a souladu licencí, protože neprověřená závislost může nést licenci nekompatibilní s vašimi povinnostmi nebo původ, který žádný auditor nepřijme.

5. **Jak držíme kód generovaný AI týchž konstrukčních standardů jako kód psaný lidmi a poznáme je od sebe, když na tom záleží?** Asistenti kódování AI produkují věrohodné koncepty rychle a pokušením je brát jejich výstup za hotový, protože se překládá a vypadá idiomaticky. Pravidlem kapitoly je, že generovaný kód prochází stejnou revizí, testy a standardy jako cokoli jiného, a velký tým musí toto pravidlo učinit provozním, ne aspirační. Přineste příklady nedávných změn podporovaných AI, které byly nasazeny, a zeptejte se, zda každá nesla testy, prošla statickou analýzou a byla skutečně pochopena člověkem, který ji podal, nebo byla propuštěna na důvěru. Konkurující tlak je rychlost, protože tito asistenti jsou skutečně produktivní a zpomalení každého návrhu na šnečí tempo zahazuje přínos. V regulovaných a státních kontextech přidejte hledisko původu a odpovědnosti, protože možná budete muset doložit, kdo odpovídá za řádek kódu a zda vygenerovaný fragment nese otázku licence nebo autorských práv, na kterou nedokážete odpovědět.

6. **Je naše konstrukční sada nástrojů skutečně standardizovaná a vynucovaná v pipeline, nebo jednotlivci stále pracují v nekompatibilních prostředích?** Sdílená sada nástrojů formátovače, linteru, statického analyzátoru, systému sestavení a správce závislostí umožňuje inženýrovi pohybovat se s jistotou napříč neznámými službami, protože kód se čte jedním hlasem a kontroly jsou všude stejné. Když driftuje, každý tým znovu vynalézá vlastní konfiguraci, čas revize se tráví hádkami o styl a vady, které by analyzátor jednoho týmu zachytil, proklouznou u jiného. Přineste seznam repozitářů, které nespouštějí standardní kontroly při každém commitu, a zeptejte se, proč se každý rozhodl vystoupit. Napětí je v tom, že jediné nařízené nastavení může týmům se skutečně odlišnými potřebami připadat strnulé, takže rozhodněte, kde stojí uniformita za tření a kde je zdokumentovaná výjimka v pořádku. U velkého podniku nebo veřejného orgánu navažte toto na reprodukovatelnost a audit, protože sestavení, které nelze reprodukovat bajt po bajtu z řízené sady nástrojů, je takové, které před posuzovatelem o léta později neobhájíte.

## Pohled podle sektoru

**Startup.** Vítězí rychlost, proto zaveďte sdílený formátovač a linter první den, validujte vstupy na své jediné vnější hranici a držte vnitřní kód čistý místo defenzivního na každém řádku. Přeskočte spekulativní abstrakci a těžký proces: se dvěma nebo třemi inženýry drží celý tým kódovou základnu v hlavě a skutečným rizikem je složitost, která přežije tuto sdílenou paměť. Opřete se o důvěryhodné knihovny pro cokoli základního, abyste psali co nejméně kódu, který dokážete dobře vlastnit.

**Malá firma.** Bez dedikovaného inženýra sestavení a s napjatým rozpočtem preferujte konvence, které vaše stávající nástroje vynucují zadarmo: formátovač a linter dodávané s jazykem, rozumné výchozí hodnoty a malou sadu pravidel, kterou si každý zapamatuje. Kupte nebo přijměte dobře udržované knihovny místo budování infrastruktury, kterou nemáte kým obsadit. Svou omezenou disciplínu vynaložte na dvě věci, které nejvíc bolí, když se zanedbají: validaci vstupu na hranici a nikdy nepolykat chybu potichu.

**Podnik.** Se stovkami inženýrů píšících do sdíleného kódu je prioritou uniformita a vynucování: standardní sada nástrojů zapojená do pipeline, brány statické analýzy a pravidla validace hranic aplikovaná všude, aby se lidé pohybovali s jistotou mezi službami. Řiďte riziko závislostí a dodavatelského řetězce jako řízený proces místo improvizace po týmech a používejte aserce ke kódování doménových invariantů, které musí platit napříč každým týmem. Berte konstrukční standardy jako substrát, který udržuje kódovou základnu obyvatelnou napříč desetiletími a obměnou personálu.

**Státní správa.** Dlouho žijící systémy kritické pro občany činí z disciplinované konstrukce věc zajištění a odpovědnosti. Izolujte nestálá pravidla, jako je legislativa, za stabilními rozhraními, aby změna zůstala lokální a dohledatelná k požadavkům, selhávejte do bezpečných známých stavů místo pokračování v poškozeném a dodávejte každý modul s testy, které slouží jako auditní důkaz. Povinnosti zadávání zakázek a transparentnosti znamenají, že vaše sada nástrojů, závislosti a zpracování chyb musí být zdokumentovány dost dobře, aby státní úředník, který přijde o roky později, nebo externí auditor mohl ověřit, že je kód správný.

## Příklady

**Startup.** Tříčlenný startup zapojí sdílený formátovač a linter první den a spouští je při každém commitu, takže se kódová základna čte jedním hlasem, i když přidávají kontraktory. Validují vstupy na hranici API a zacházejí se vším zvenčí jako s nepřátelským, ale vnitřní logiku drží čistou místo jejího zahlcení redundantními kontrolami. Když začne selhávat platební webhook, oprava je rychlá, protože žádná výjimka nebyla nikdy potichu spolknuta a zpráva o chybě nese dost kontextu, aby ukázala přímo na příčinu. Celé nastavení zabralo odpoledne a ušetřilo jim pomalou akumulaci složitosti, která by zkazila první týden jejich dalšího zaměstnance.

**Podnik.** Globální platební společnost vynucuje sdílenou sadu nástrojů napříč stovkami inženýrů: automatické formátování a linting při každém commitu, brány statické analýzy v pipeline a pravidlo, že všechny externí vstupy se validují na hranicích služeb. Doménová logika používá aserce k vynucení invariantů jako „záznam hlavní knihy se vždy vyrovnává“, zatímco běhové podmínky jako zamítnutá karta se zpracovávají jako výslovné, zalogované výsledky. Protože jsou standardy jednotné a chyby se nikdy tiše nepolykají, inženýři se pohybují s jistotou napříč neznámými službami a produkční incidenty lze diagnostikovat přímo z logů.

**Státní správa.** Národní daňová agentura buduje dlouho žijící systém vyměřování, který má běžet desetiletí pod měnící se legislativou. Konstrukce izoluje každé daňové pravidlo za stabilním rozhraním, takže roční legislativní změny zůstávají lokální a dohledatelné k požadavkům (kapitola 2.8). Defenzivní validace hlídá každý vstup obrácený k občanům. Cesty chyb selhávají do bezpečného stavu, který nikdy nevydá nesprávné vyměření potichu. Každý modul se dodává s jednotkovými testy jako auditním důkazem. Protože je konstrukce standardizovaná a dobře zdokumentovaná, noví státní úředníci mohou bezpečně udržovat kód napsaný předchůdci, kteří odešli před dlouhou dobou.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratností disciplinované konstrukce je trvalá schopnost měnit software levně a bezpečně, a to je místo, kde se rozhoduje o většině celkových nákladů vlastnictví systému. Studie ekonomiky softwaru soustavně ukazují, že většina celoživotních nákladů systému je údržba a náklady na údržbu dominuje to, jak srozumitelný a měnitelný je kód. Minimalizace složitosti, výslovné zpracování chyb a dodržování standardů přímo snižují cenu každé budoucí změny a každého produkčního incidentu.

Náklady na přijetí jsou skromné a většinou předběžné: stanovit standardy, zapojit lintery a analyzátory a vybudovat návyk psaní ověřitelného, defenzivního kódu. Náklady zanedbání se naproti tomu kumulují. Složitost se hromadí v kód, který se pomalu mění a je riskantní se ho dotknout. Tiché chyby se mění v drahé produkční incidenty. Nekonzistentní styl násobí úsilí každé revize a každého zapracování. K přesvědčení vedení propojte kvalitu konstrukce s mírou selhání změn, střední dobou zotavení, mírou uniklých vad a dobou zapracování, které všechny disciplína konstrukce přímo zlepšuje.

## Antivzory a úskalí

- **Plížící se složitost:** hromadění chytrého, hluboce vnořeného nebo rozlezlého kódu, dokud mu nikdo nerozumí.
- **Tiché polykání chyb:** prázdné bloky catch a ignorované návratové kódy, které mění selhání v budoucí záhady.
- **Přehnané defenzivní programování:** redundantní kontroly všude, které pohřbívají logiku a maskují skutečné vady.
- **Směšování asercí se zpracováním chyb:** použití asercí pro běhové podmínky nebo výjimek pro invarianty programátora.
- **Konstrukce kopírováním:** duplikace logiky místo znovupoužití, takže se opravy musí dělat na mnoha místech.
- **Spekulativní obecnost:** budování abstrakcí a konfigurovatelnosti pro potřeby, které nikdy nepřijdou.
- **Ignorování standardů:** každý inženýr kóduje po svém, čímž se násobí kognitivní zátěž napříč kódovou základnou.
- **Netestovaná konstrukce:** psaní kódu bez doprovodných testů, odkládání ověřování do fáze, která nikdy nepřijde.

## Model zralosti

- **Úroveň 1 (Zahájení):** Konstrukce je ad hoc a reaktivní; složitost a zpracování chyb se liší podle jednotlivce; existuje málo standardů a tichá selhání jsou běžná.
- **Úroveň 2 (Rozvoj):** Standardy kódování, formátovače a lintery existují a základní zpracování chyb a jednotkové testování se očekává, ale praxe je nekonzistentní a každý tým ji aplikuje jinak.
- **Úroveň 3 (Standardizace):** Minimalizace složitosti, validace hranic, výslovné zpracování chyb a testovatelnost jsou zdokumentovány a vynucovány v celé organizaci, v pipeline i při revizi, takže se celá kódová základna čte, jako by ji psal jeden pečlivý autor.
- **Úroveň 4 (Řízení):** Kvalita konstrukce se měří proti základním hodnotám; tým sleduje cyklomatickou složitost, míru uniklých vad, míru selhání změn, pokrytí testy cest chyb a zjištění z revizí kódu a jedná podle trendů, ne podle názoru.
- **Úroveň 5 (Orchestrace):** Konstrukce se průběžně zlepšuje a integruje napříč organizací; defenzivní vzory, standardy a metriky se vracejí do refaktorování a nástrojů; nástroje s asistencí AI běží pod týmiž branami kvality a praxe se přizpůsobuje, jak se mění jazyky, předpisy a rizika.

## Náměty k diskusi

- Kde se ve vaší kódové základně nahodilá složitost hromadí nejvíc a jaké konstrukční návyky ji vytvářejí?
- Jaké je skutečné pravidlo vašeho týmu, kde validovat vstupy a kde důvěřovat?
- Rozlišují vaši inženýři aserce od zpracování chyb a je toto rozlišení konzistentní?
- Kolik vaší kvality se zabudovává během konstrukce versus zachycuje později při revizi nebo testování?
- Jak rozhodujete, kdy znovupoužít knihovnu versus vytvořit, vzhledem k riziku dodavatelského řetězce?
- Jak by měl být kód generovaný AI držen týchž konstrukčních standardů jako kód psaný lidmi?

## Hlavní poznatky

- Konstrukce je místo, kde se návrh mění v udržovatelný kód; minimalizace složitosti je její ústřední disciplínou.
- Konstruujte pro změnu a pro ověřování: testovatelný, měnitelný kód je srozumitelný kód.
- Braňte se na hranicích důvěry, uvnitř nich důvěřujte a nikdy nepolykejte chyby potichu.
- Používejte aserce pro invarianty a zpracování chyb pro očekávané běhové podmínky; nepleťte je.
- Standardizujte nástroje a styl, znovupoužívejte záměrně a zabudovávejte kvalitu místo jejího dodatečného kontrolování.

## Reference a další četba

- IEEE Computer Society, *SWEBOK Guide (Guide to the Software Engineering Body of Knowledge)*, Software Construction knowledge area
- Steve McConnell, *Code Complete: A Practical Handbook of Software Construction*
- Robert C. Martin, *Clean Code: A Handbook of Agile Software Craftsmanship*
- Andrew Hunt and David Thomas, *The Pragmatic Programmer*
- Martin Fowler, *Refactoring: Improving the Design of Existing Code*
- John Ousterhout, *A Philosophy of Software Design*
