# 2.15 Ladění a řešení potíží

## Přehled a motivace

Ladění (debugging) je disciplinovaná práce zjišťování, proč systém dělá něco, co by neměl, a řešení potíží (troubleshooting) je tatáž dovednost obrácená na běžící produkční systém pod časovým tlakem. Obojí je [vědecká metoda](https://en.wikipedia.org/wiki/Scientific_method) uplatněná na vady: pozorujete překvapivé chování, sestavíte hypotézu o příčině, navrhnete experiment, který by ji potvrdil, nebo vyvrátil, a necháte doklady, ne tušení, říct, co změnit. Takto dělané je ladění naučitelná a vyučovatelná inženýrská dovednost. Dělané jako folklor se stane pověrou: mění se náhodné řádky, restartují servery a doufá se.

Pro velký tým je rozdíl drahý. Jediná tvrdá vada může vtáhnout inženýry z několika služeb, spotřebovat hodiny pohotovosti a zdržet vydání. Když každý ladí instinktem, úsilí se neskládá, protože nikdo neumí zopakovat ani vysvětlit, co zkoušel někdo jiný. Když tým sdílí metodu (nejdřív reprodukovat, izolovat vyhledáváním, zachytit chybu selhávajícím testem, pak opravit), totéž úsilí se mění v opakovatelný proces a rostoucí regresní sadu. Ladění úzce souvisí se strategií testování (kapitola 2.4), kvalitou softwaru (kapitola 2.11) a konstrukčními zvyky (kapitola 2.9), díky nimž je kód diagnostikovatelný.

V podnikovém a státním prostředí sázky rostou. Podnikové vady překračují hranice služeb a týmů, takže ten, kdo vidí příznak, málokdy vlastní příčinu. Státní systémy přidávají omezení, s nimiž se většina inženýrů nesetká: oddělená (air-gapped) nebo omezená prostředí, kde nelze k produkci připojit debugger, reprodukovatelná sestavení, která je nutné diagnostikovat z artefaktů, a auditní stopy, které musejí zaznamenat, co jste změnili a proč. Ve všech třech je cíl stejný: nahradit hádání doklady.

## Klíčové zásady

- **Nejdřív reprodukujte, pak teoretizujte.** Chyba, kterou nedokážete na požádání vyvolat, je fáma, ne vada.
- **Ladění je testování hypotéz.** Vyslovte, čemu věříte, a navrhněte nejlevnější experiment, který by vás mohl vyvrátit.
- **Nejdřív přečtěte chybu a stack trace.** Systém obvykle řekne, kde se rozbil, dřív, než změníte řádek.
- **Prostor problému prohledávejte, nepročítejte.** Každým krokem půlte podezřelou oblast, místo abyste četli shora dolů.
- **Redukujte na minimum.** Ořezávejte případ, dokud nezůstane jen nezbytný spouštěč.
- **Jedna změna najednou.** Brokovnicové úpravy ničí doklad, který by řekl, která změna záleží.
- **Před opravou zachyťte chybu selhávajícím testem.** Oprava je prokázaná, teprve když test zezelená a zůstane zelený.
- **Hledejte kořenovou příčinu, ne nejbližší příznak.** Záplata, která příznak skryje, nechá vadu vrátit se.

## Doporučení

### Před jakoukoli změnou spolehlivě reprodukujte vadu

Vaším prvním úkolem je spolehlivá reprodukce: sada kroků nebo automatizovaný případ, který chybu vyvolá na požádání. Bez ní nerozeznáte skutečnou opravu od náhody, protože příznak může přicházet a odcházet z důvodů, které jste neovládali. Určete vstupy, prostředí, verze a časování. Je-li chyba přerušovaná, pátrejte po skryté proměnné, která ji vyvolává (konkrétní datový záznam, hranice hodin, souběžný požadavek), dokud nebude reprodukce spolehlivá. Spolehlivá reprodukce je nejcennější artefakt ladění, protože vše po ní je měřitelné.

### Než sáhnete na kód, přečtěte chybu, logy a stack trace

Než sestavíte jedinou teorii, přečtěte, co vám systém už řekl. [Stack trace](https://en.wikipedia.org/wiki/Stack_trace) (záznam řetězce volání v okamžiku selhání) obvykle jmenuje soubor, řádek a posloupnost, která selhala. Zpráva výjimky, řádky logu kolem a hodnoty v rozsahu zúží hledání dřív, než cokoli změníte. Inženýři ztrácejí hodiny teoretizováním o příčinách, které traceback vyloučil na prvním řádku. S chybovým výstupem zacházejte jako s prvním svědkem, čtěte ho pozorně a úplně a teprve pak rozhodněte, co zkoumat.

### Izolujte binárním vyhledáváním prostoru problému

Neprocházejte kód shora dolů. Prohledávejte ho. Použijte [binární vyhledávání](https://en.wikipedia.org/wiki/Binary_search_algorithm): najděte bod, kde je stav ještě dobrý, a bod, kde je už špatný, pak zkontrolujte střed a opakujte, přičemž podezřelou oblast pokaždé půlíte. Z hledání v tisíci řádcích se stane deset otázek. Objevila-li se regrese v rozmezí commitů, uplatněte tutéž myšlenku na historii pomocí bisekce: `git bisect` prochází rozsah commitů, každou revizi označíte jako dobrou, nebo špatnou, dokud nepojmenuje přesnou změnu, která vadu zavedla. Zautomatizujte test dobrá/špatná a bisekce poběží sama.

### Redukujte na minimální reprodukovatelný příklad

Jakmile chybu umíte vyvolat, zmenšete ji. [Minimální reprodukovatelný příklad](https://en.wikipedia.org/wiki/Minimal_reproducible_example) je nejmenší vstup a cesta kódu, které stále selhávají: odstraňujte data, funkce a kroky, dokud každé další odebrání chybu nezruší. Redukce není práce pro práci; každý vyřazený prvek je vyloučená příčina, takže minimální případ často míří přímo na vadu. Je-li vstup velký nebo strukturovaný, zmenšování zautomatizujte technikou [delta debugging](https://en.wikipedia.org/wiki/Delta_debugging), algoritmem, který systematicky odstraňuje kusy selhávajícího vstupu, aby našel minimální selhávající podmnožinu. Malá soběstačná reprodukce je také nejlepším hlášením chyby, jaké lze předat jinému týmu.

### Instrumentujte logy, pak použijte interaktivní debugger

Nástroj přizpůsobte chybě. Logování a cílená instrumentace jsou nejlepší, když potřebujete vidět chování v čase, napříč procesy nebo v prostředí, které nelze pozastavit. Interaktivní debugger, který umožňuje nastavit breakpointy, krokovat po řádcích a prohlížet živý stav, je nejlepší, když kód spustíte lokálně a potřebujete zblízka sledovat jediný běh. Instrumentaci přidávejte jako záměrný experiment svázaný s hypotézou, ne jako rozházené příkazy print, a po vyřešení chyby ji odstraňte nebo povyšte na trvalé strukturované logování. V produkci se opřete o ladění řízené observabilitou: události s vysokou kardinalitou a distribuované trasování (kapitola 9.2) dovolí sledovat jeden požadavek napříč mnoha službami, což je často jediný způsob, jak ladit distribuovaný systém, k němuž nelze připojit debugger.

### Před opravou napište selhávající test, který chybu zachytí

Než napíšete opravu, napište test, který kvůli chybě selže. Udělá to tři věci naráz: prokáže, že příčině skutečně rozumíte, přesně vymezí, co znamená „opraveno“, a stane se trvalou pojistkou. Pak opravte a sledujte, jak test zezelená. Ten test se přidá do sady jako pojistka [regresního testování](https://en.wikipedia.org/wiki/Regression_testing), takže se tatáž vada nemůže vrátit nepovšimnuta. Tato praxe přímo váže ladění na strategii testování (kapitola 2.4): každá vyřešená tvrdá chyba zanechá sadu silnější, než ji našla, a s nestabilním testem se zachází stejně (reprodukovat nedeterminismus a pak se proti němu pojistit), ne anotací pro opakování.

### Najděte kořenovou příčinu a analýzu veďte bez obviňování

Opravit příznak neznamená opravit chybu. Vystopujte selhání k jeho skutečnému původu a na každé vrstvě se ptejte proč, dokud nedojdete k příčině, kterou lze odstranit, ne zamaskovat. U vad, které se dostaly do produkce, proveďte bezvinnou analýzu kořenových příčin jako součást řízení incidentů (kapitola 9.3): soustřeďte se na podmínky systému a procesu, které chybu dovolily dodat a přežít, nikdy na jednotlivce, který řádek napsal. Obviňování tlačí informace do podzemí a ladění běží na informacích. Výstupem je jak oprava, tak změna toho, jak se tato třída vad příště zachytí dřív.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Logování a instrumentace | Funguje v produkci a distribuovaných systémech; zachytí chování v čase | Šum, náklady a rozbujelé logy; může narušit chyby časování |
| Interaktivní debugger | Přesné prohlížení živého stavu; rychlé u místních chyb | K ničemu v omezené nebo oddělené produkci; může skrýt chyby souběžnosti |
| Kázeň nejdřív reprodukovat | Mění hádání v měření; umožňuje selhávající test | Pomalá na začátku; některé chyby je opravdu těžké vyvolat |
| Binární vyhledávání a bisekce | Rychlá izolace i v neznámém kódu | Potřebuje spolehlivý test dobrá/špatná; obtížné, když chyby spolupůsobí |
| Redukce delta debugging | Automaticky zmenší obří vstupy na spouštěč | Náklady nastavení; předpokládá deterministické selhání |
| Opravit příznak hned | Pod tlakem rychle obnoví službu | Nechá kořenovou příčinu vrátit se; hromadí dluh |

Ústředním napětím je rychlost proti jistotě. Při produkčním incidentu může být nutné nejdřív zastavit krvácení (rollbackem nebo záplatou příznaku) a obnovit službu, a to je legitimní. Chybou je tam skončit. Napětí vyřešte oddělením dvou prací: rychle zmírnit, abyste ochránili uživatele, a pak reprodukovat, najít kořenovou příčinu a přidat regresní pojistku, než vadu považujete za uzavřenou. Oprava příznaku bez pokračování je chyba, se kterou jste se dohodli znovu setkat.

## Otázky k diskusi s týmem

1. **Když někdo narazí na tvrdou chybu, co udělá jako první a je to reprodukce, nebo hádání?** Poctivá odpověď prozradí, zda má tým sdílenou metodu, nebo místnost plnou soukromého folkloru. Požádejte lidi, aby nahlas popsali svou poslední těžkou vadu: získali nejdřív spolehlivou reprodukci, nebo začali měnit kód a restartovat? Tým, který nejdřív reprodukuje, si chybu může předávat, protože reprodukce cestuje; tým, který hádá, nemůže, protože každý pokus je neopakovatelný. S růstem týmu na tom záleží víc, protože ten, kdo vidí příznak, stále častěji není ten, kdo ho dokáže opravit. Je-li výchozím hádání, dohodněte se na normě nejdřív reprodukovat a udělejte z čisté reprodukce vstupenku pro tiket s chybou.

2. **Vracejí se chyby, které opravujeme, a věděli bychom to?** Vada, která se vrací, je vada, jejíž kořenová příčina nikdy nebyla odstraněna a oprava nikdy nebyla zajištěna testem. Vytáhněte incidenty a znovu otevřené tikety za poslední čtvrtletí a spočítejte, kolik jich bylo opakováním nebo blízkým příbuzným dřívějších chyb. Každé opakování je dokladem, že tým záplatoval příznak, vynechal selhávající test nebo ukončil analýzu příčin příliš brzy. Nápravou je pravidlo: žádná chyba se neuzavře, dokud test, který na starém chování selže, na novém neprojde a nepřidá se do sady. Přineste jednu nedávnou opakující se chybu a zeptejte se, jaká pojistka by ji zachytila, protože právě ta vám chyběla.

3. **Dokážeme vůbec ladit své produkční systémy vzhledem k tomu, jak na ně smíme sahat?** V podnikovém a zvlášť státním prostředí často nelze připojit debugger, nelze reprodukovat se skutečnými daty a nelze měnit běžící systém bez auditní stopy. Je-li vaší jedinou technikou místní interaktivní debugger, jste slepí přesně tam, kde žijí nejtěžší chyby. Ptejte se, jaké doklady po sobě produkční selhání skutečně zanechá: strukturované logy, distribuované trasy (kapitola 9.2), výpisy paměti nebo reprodukovatelné artefakty sestavení. Rozhodněte už teď, co musíte standardně zachytávat, aby byl budoucí incident diagnostikovatelný, protože k selhání, které už nastalo, instrumentaci nepřidáte. V regulovaných prostředích ověřte, že tatáž stopa splňuje i auditní povinnosti.

4. **Když nás produkční incident donutí rychle zastavit krvácení, jak zajistíme, aby se kořenová příčina přesto našla?** Při incidentu je rollback nebo záplata příznaku správný první tah na ochranu uživatelů, ale hrozí, že se tiket uzavře v okamžiku návratu služby a podstatná vada se nikdy nediagnostikuje. U velkého týmu se tu neviditelně hromadí dluh, protože tatáž třída selhání se za měsíce vynoří na jiné službě u jiného pohotovostního inženýra. Přineste posledních několik incidentů nejvyšší závažnosti a u každého zkontrolujte: následovala po zmírnění reprodukce, analýza kořenových příčin a regresní pojistka, nebo příběh skončil u „služba obnovena“? Dohodněte se na výslovném pravidle, že zmírněný incident zůstává otevřený, dokud není kořenová příčina pochopená a zajištěná, a jmenujte, kdo dotažení vlastní. V podnicích a státní správě to svažte s procesem řízení incidentů (kapitola 9.3), aby rozbor po incidentu byl povinný a auditovatelný krok, ne zdvořilost, která vyklouzne, jakmile vypukne další požár.

5. **Kolik ze selhání dokážeme dodatečně zrekonstruovat a kdo rozhodl, co standardně zachytáváme?** K selhání, které už nastalo, instrumentaci nepřipojíte, takže diagnostikovatelnost každého incidentu je předem určena logy, trasami, metrikami a výpisy, které jste se rozhodli vysílat. Protilehlým ohledem jsou náklady a šum: události s vysokou kardinalitou a plné trasování nejsou zadarmo a přemíra logování zahrabe signál a nafoukne úložiště i, v regulovaných souvislostech, riziko z uchovávání dat. Přineste skutečný nedávný incident a ptejte se, jaké doklady po sobě zanechal, pak postupujte zpětně k tomu, co byste si přáli mít zachycené a co by stálo to uchovávat. Záměrně rozhodněte, které signály jsou standardně zapnuté a které vzorkované nebo na vyžádání, a rozhodnutí zaznamenejte, aby to byla politika, ne nehoda. U podnikového nebo státního systému doplňte, kdo za tento rozpočet observability odpovídá a zda zachycená stopa splňuje i povinnosti auditu, soukromí a umístění dat.

6. **Zacházíme s laděním jako s vyučovanou a měřitelnou dovedností, nebo ji noví inženýři vstřebávají osmózou?** Ladění se dá naučit, a přesto ho většina týmů nikdy výslovně neučí, takže juniorům připadne folklor, který leží nejblíž, a metoda nejdřív reprodukovat se šíří nerovnoměrně, nebo vůbec. Napětí spočívá v tom, že záměrná výuka (párování u tvrdých chyb, sepisování zjištění po incidentu, sledování metrik) stojí čas seniorů, který vždy vypadá potřebný jinde. Přineste do diskuse dvě čísla: míru opakovaných vad a dobu do diagnózy, protože co neumíte měřit, o tom nepoznáte, zda se metoda zlepšuje, nebo chátrá. Zvažte, zda zaškolení obsahuje skutečné cvičení ladění a zda zjištění o kořenových příčinách skutečně napájejí dřívější detekci. Ve velké nebo veřejné organizaci se zdokumentovaná a měřená praxe ladění stává také dokladem inženýrské důslednosti, který auditoři, regulátoři a dozorové orgány stále častěji očekávají.

## Pohled podle sektoru

**Startup.** S hrstkou inženýrů a bez rezervy je cílem, aby se chyby levně reprodukovaly a nedaly se zapomenout, ne stavět těžký proces. Opřete se o `git bisect`, rychlou místní reprodukci a jeden selhávající test na každou opravenou chybu, protože ten zvyk stojí minuty a brání znovu platit za tutéž vadu, zatímco se snažíte dodávat. Formální postmortemy vynechte, ale regresní test nikdy: je to jediný artefakt dost malý, aby si ho člověk mohl vždy dovolit, a dost cenný, aby ho vždy uchoval.

**Malá firma.** Pravděpodobně nemáte vyhrazeného specialistu na spolehlivost ani observabilitu a máte těsný rozpočet na nástroje, proto upřednostněte to, co vám váš stack už dává: čitelné stack trace, strukturované logy a trasování zabudované ve frameworkách a hostovaných službách, které jste koupili. Při hodnocení nové platformy zvažte, jak diagnostikovatelná dělá selhání, protože levný nástroj, který skrývá, co se pokazilo, vás stojí na hádání mnohem víc, než ušetřila licence. Nejdřív reprodukovat a jedna změna najednou jsou bezplatné kázně, které se vyplácejí nejrychleji, když nikdo nemá hodiny navíc.

**Podnik.** Vaše tvrdé chyby překračují hranice služeb a týmů, takže ten, kdo vidí příznak, málokdy vlastní příčinu, a sdílená metoda záleží víc než dovednost jednotlivce. Napříč týmy standardizujte nejdřív reprodukovat, izolaci binárním vyhledáváním, selhávající test před opravou a bezvinné postmortemy a investujte do distribuovaného trasování (kapitola 9.2), aby šlo jeden požadavek sledovat napříč službami. Ladění řiďte jako měřenou schopnost: sledujte míru opakovaných vad a dobu do diagnózy a zjištění o kořenových příčinách vracejte do dřívější detekce, aby tatáž třída selhání neobcházela mapu služeb.

**Státní správa.** Pravidla nákupu, omezená prostředí a veřejná odpovědnost určují, jak vůbec smíte ladit. Často nelze připojit debugger k produkci ani zkopírovat data občanů do notebooku, proto navrhujte pro diagnózu z toho, co je dovoleno: reprodukovatelná sestavení, syntetické záznamy v izolované enklávě a standardně zachytávané strukturované logy a trasy. Každý diagnostický krok a každou změnu zaznamenejte do auditní stopy a od dodavatelů požadujte dost telemetrie a reprodukovatelnosti sestavení, abyste selhání mohli vyšetřit sami, místo abyste záviseli na slově dodavatele.

## Příklady

**Startup.** Čtyřčlenný tým inženýrů stále vidí, že pokladna selhává zlomku uživatelů, ale nikdy v testech. Místo hádání jeden inženýr zachytí spolehlivou reprodukci přehráním přesného selhávajícího obsahu požadavku a pak přečte stack trace, který ignorovali a který ukazuje na volání parsování data. Rychlý `git bisect` přes commity týdne jmenuje změnu, která vyměnila knihovnu pro data. Napíšou selhávající test s problematickým časovým údajem, opraví parser, sledují, jak test zezelená, a ponechají ho v sadě. Celé vyšetřování trvá odpoledne, protože reprodukovali dřív, než teoretizovali, a chyba se už nevrátí.

**Podnik.** Platební platforma vidí přerušované vypršení času, které žádný tým sám neumí vysvětlit, protože příznak se projevuje v pokladně, ale příčina žije o tři služby dál. Pohotovostní inženýři pomocí distribuovaného trasování (kapitola 9.2) sledují jeden selhávající požadavek přes hranice služeb a najdou navazující volání, které při souběžné zátěži občas uvázne, klasickou [souběhovou chybu](https://en.wikipedia.org/wiki/Race_condition), u níž výsledek závisí na nešťastném časování mezi vlákny. Reprodukují ji zátěžovým testem, zachytí selhávajícím integračním testem, opraví zamykání a provedou bezvinný postmortem (kapitola 9.3), který přidá trasovací span a upozornění, aby se další výskyt zachytil za minuty, ne za dny.

**Státní správa.** Úřad pro dávky provozuje systém případů v odděleném prostředí, kde inženýři nemohou k produkci připojit debugger ani kopírovat data občanů do svých notebooků. Při rekonciliaci se vynoří vada výpočtu. Tým ladí z toho, co prostředí dovoluje: strukturované logy, reprodukovatelné sestavení, které postaví v izolované testovací enklávě, a syntetické záznamy, které obnoví selhávající případ. Každý diagnostický krok se zaznamená do auditní stopy, oprava se dodá s testem, který nejdřív selhal a pak prošel, jako dokladem a analýza kořenových příčin napájí novou kontrolu před vydáním. Protože reprodukce použila syntetická data, hranici neopustil žádný záznam občana.

## Obchodní zdůvodnění: motivace, ROI a TCO

Výnos z disciplinovaného ladění se měří hodinami inženýrů, které se neprohádaly, a vadami, které se neopakují. Nediagnostikovaná přerušovaná chyba může spotřebovat dny seniorního času a opakované eskalace pohotovosti; metoda nejdřív reprodukovat z ní dělá ohraničený a delegovatelný úkol a zvyk selhávajícího testu brání, aby vám tatáž vada příští čtvrtletí účtovala znovu. Ve velké organizaci je skládaný účinek toho, že se nikdy neplatí znovu za tutéž chybu, podstatný a přímo zlepšuje míru selhání změn a průměrnou dobu obnovy, které vedení už sleduje.

Celkové náklady vlastnictví jsou hlavně školení a nástroje a jsou skromné. Potřebujete sdílené konvence (nejdřív reprodukovat, jedna změna najednou, selhávající test před opravou), debuggery a trasování běžné v sadě nástrojů a investici do observability z kapitoly 9.2. Větším skrytým nákladem je alternativa: kultura pověry, kde inženýři aplikují brokovnicové změny, příznaky se záplatují a vracejí a zátěž pohotovosti roste bez omezení. Už samotné snížení dřiny v pohotovosti často investici zdůvodní a argument pro vedení se nejsnáz vysloví jako méně opakovaných incidentů a rychlejší obnova za jednorázový náklad ve zvycích a instrumentaci.

## Antivzory a úskalí

- **Brokovnicové ladění:** měnit mnoho věcí najednou, takže ani oprava o příčině nic nenaučí.
- **Oprava bez reprodukce:** vyhlásit vítězství nad chybou, kterou jste nikdy neuměli vyvolat na požádání.
- **Ignorování chybového výstupu:** teoretizovat o příčinách, které stack trace už vyloučil.
- **Záplatování příznaků:** umlčet příznak, zatímco kořenová příčina přežije a vrátí se.
- **Rozbujelé příkazy print:** rozházený ladicí výstup ponechaný v kódu, který přidává šum místo experimentu svázaného s hypotézou.
- **Vynechání regresního testu:** chybu opravit, ale nenechat pojistku, takže se potichu vrátí.
- **Opakování nestabilních testů:** skrývat nedeterminismus opakováním místo ladění podstatné souběhové chyby nebo [heisenbugu](https://en.wikipedia.org/wiki/Heisenbug), chyby, která se změní nebo zmizí, jakmile ji zkusíte pozorovat.
- **Postmortemy hledající viníka:** trestat autora, což tlačí do podzemí informace, na nichž ladění závisí.

## Model zralosti

- **Úroveň 1 (Zahájení):** Ladění je individuální folklor a reakce. Inženýři hádají, aplikují brokovnicové změny a restartují věci. Chyby se opravují na příznaku, reprodukce jsou vzácné a tytéž vady se opakují. Produkce je sotva diagnostikovatelná a chybu nikdo nikomu nemůže předat, protože žádný pokus není opakovatelný.
- **Úroveň 2 (Rozvoj):** Někteří inženýři reprodukují spolehlivě, čtou stack trace a používají debugger, ale praxe je nekonzistentní a liší se podle člověka a týmu. Logování existuje, ale je hlučné a nestrukturované. Opravy se někdy dodají se selhávajícím testem, často ne, a analýza kořenových příčin proběhne, jen když na tom někdo trvá.
- **Úroveň 3 (Standardizace):** Nejdřív reprodukovat, izolace binárním vyhledáváním, jedna změna najednou a selhávající test před opravou jsou zdokumentované týmové normy vymáhané v celé organizaci. Bisekce a redukce delta debugging jsou běžná praxe. Produkce má strukturované logování a trasování (kapitola 9.2) a bezvinné postmortemy (kapitola 9.3) jsou standardní reakcí na každou uniklou vadu.
- **Úroveň 4 (Řízení):** Praxe ladění se měří a řídí proti základním hodnotám. Míra opakovaných vad, doba do diagnózy, počet znovu otevřených tiketů a podíl oprav dodaných s regresním testem se sledují po týmech a přezkoumávají v rytmu. Reprodukce a dokončení analýzy příčin se berou jako brány, ne dobré úmysly, a trendy proti základní hodnotě určují, kam investovat do nástrojů, školení a observability.
- **Úroveň 5 (Orchestrace):** Ladění je vyučovaná dovednost propojená s kvalitou (kapitola 2.11) a řízením incidentů (kapitola 9.3) a celá smyčka se průběžně přizpůsobuje. Observabilita je zabudovaná do návrhu, takže většina produkčních chyb se diagnostikuje bez debuggeru, každá vyřešená chyba posílí regresní sadu a zjištění o příčinách napájejí dřívější detekci, takže se třídám vad předchází, místo aby se znovu diagnostikovaly. Organizace přerozděluje úsilí, jak se vyvíjejí její systémy a způsoby selhání, a míra opakovaných vad stále klesá.

## Náměty k diskusi

1. Jaký díl nedávných chyb byl spolehlivě reprodukován dřív, než někdo změnil kód, a co ten díl vypovídá o vaší metodě?
2. Když se objeví regrese, sáhne váš tým po bisekci, nebo čte kód ručně, dokud ji někdo neuvidí?
3. Jak diagnostikovatelný je dnes váš produkční systém a co byste dali za to mít zachycené o selhání, které už nastalo?
4. Dodávají se vaše opravy důsledně s testem, který nejdřív selhal a pak prošel, a pokud ne, kde se ta kázeň láme?
5. Jak řešíte nestabilní testy: ladíte nedeterminismus, nebo ho zakrýváte opakováním?
6. Učí se ladění nové inženýry záměrně, nebo je necháváte vstřebat folklor osmózou?

## Hlavní poznatky

- Ladění je testování hypotéz: reprodukujte spolehlivě, přečtěte chybu a stack trace a izolujte binárním vyhledáváním a bisekcí místo pročítání.
- Selhání redukujte na minimální reprodukovatelný příklad, u velkých vstupů pomocí delta debugging, protože každý odebraný prvek je vyloučená příčina.
- Nástroj přizpůsobte chybě: instrumentaci a trasování pro produkci a distribuované systémy (kapitola 9.2), interaktivní debugger pro místní vyšetřování.
- Před opravou napište selhávající test, který chybu zachytí, aby byla oprava prokázaná a vada navždy zajištěná (kapitola 2.4).
- Najděte a odstraňte kořenovou příčinu, veďte bezvinné postmortemy (kapitola 9.3) a ladění berte jako naučitelnou dovednost, ne folklor.
- Měňte jednu věc najednou; brokovnicové změny a záplaty příznaků ničí doklady a zvou chybu zpět.

## Reference a další četba

- David J. Agans, *Debugging: The 9 Indispensable Rules for Finding Even the Most Elusive Software and Hardware Problems*
- Andreas Zeller, *Why Programs Fail: A Guide to Systematic Debugging*
- Andreas Zeller and Ralf Hildebrandt, "Simplifying and Isolating Failure-Inducing Input" (the delta debugging algorithm)
- Brian W. Kernighan and Rob Pike, *The Practice of Programming* (chapter on debugging)
- Andrew Hunt and David Thomas, *The Pragmatic Programmer* (the chapters on debugging and assertions)
- Steve McConnell, *Code Complete: A Practical Handbook of Software Construction* (the debugging chapter)
- John Regehr, "Reducers Are Fuzzers" and related writing on test-case reduction
- Charity Majors, Liz Fong-Jones, and George Miranda, *Observability Engineering* (debugging production with high-cardinality telemetry and tracing)
- Betsy Beyer, Chris Jones, Jennifer Petoff, and Niall Richard Murphy, eds., *Site Reliability Engineering* (blameless postmortems and production debugging)
