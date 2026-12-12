# 3.17 Vyhledávání a získávání informací

## Přehled a motivace

Dříve či později někdo do políčka napíše pár slov a očekává, že váš systém najde to správné. To políčko je klamně jednoduché. Stojí za ním jedna z nejstarších a nejbohatších disciplín informatiky: [získávání informací](https://en.wikipedia.org/wiki/Information_retrieval) (information retrieval), věda o nalézání relevantních položek ve velké sbírce z nepřesného požadavku. Vyhledávání není funkce, kterou na produkt pozdě přišroubujete; je to systémová záležitost s vlastním datovým modelem, vlastními způsoby selhání, vlastním příběhem škálování a vlastním způsobem, jak se mýlit. Když je dobré, lidé najdou, co potřebují, a sotva si toho všimnou. Když je špatné, odcházejí, nebo, což je horší, usoudí, že to, co chtěli, neexistuje.

Tato kapitola zachází s vyhledáváním jako s prvotřídní architekturou. Stojí vedle rozhodnutí o datech a úložišti z kapitoly 3.4, protože vyhledávací index je specializované úložiště optimalizované pro dotazy, odlišné od systému záznamu, který vlastní pravdu. Opírá se o myšlenky mezipaměti a doručování z kapitoly 3.15, protože výsledky a návrhy jsou citlivé na latenci a dají se ukládat. A dnes se silně překrývá s prací o generativní umělé inteligenci z kapitoly 6.3, protože moderní vyhledávání dodává velkým jazykovým modelům kontext, který potřebují k dobrým odpovědím.

Pro velké týmy je vyhledávání místem, kde se střetává relevance, čerstvost a měřítko. Podnikový katalog s desítkami milionů položek, portál státních záznamů odpovědný veřejnosti, znalostní báze podpory, která musí vynést ten jeden článek, který vyřeší tiket: každý vyžaduje, aby se vyhledávání měřilo, ladilo a provozovalo se stejnou důsledností jako kterýkoli jiný produkční systém. Sázky jsou konkrétní. Daňový úřad, jehož vyhledávání nenajde správný formulář u termínu podání, nebo zdravotní portál, který pohřbí relevantní pokyny pod šum, selhává vůči uživatelům způsobem, který narušuje důvěru v instituci za ním.

## Klíčové zásady

- S vyhledávacím indexem zacházejte jako s odvozeným úložištěm, odděleným od systému záznamu.
- Relevance je měřitelná kvalita, ne věc vkusu; posuzujte ji daty.
- Odpovídejte tomu, jak lidé skutečně píšou: s překlepy, stručně a nejednoznačně.
- Kombinujte lexikální a sémantické vyhledávání; samo ani jedno nepokryje každý dotaz.
- Navrhujte indexovací pipeline na čerstvost, ne jen na počáteční naplnění.
- Vyhodnocujte offline posudky i online skutečným chováním a používejte obojí.
- Vyhledávání škálujte záměrně shardy a replikami a sledujte ho jako každou službu.

## Doporučení

### Začněte invertovaným indexem a analytickou pipeline

Motorem v srdci klasického vyhledávání je [invertovaný index](https://en.wikipedia.org/wiki/Inverted_index): mapa od každého termu k seznamu dokumentů, které ho obsahují, zrcadlový obraz dokumentu, který vyjmenovává své termy. Zeptáte-li se na „faktura vrácení peněz“, motor během milisekund protne seznam výskytů pro „faktura“ se seznamem pro „vrácení“, ať držíte kolik milionů dokumentů chcete. Tato datová struktura je důvodem, proč vyhledávání působí okamžitě, a její pochopení vysvětluje většinu toho, co vyhledávání dělá a nedělá dobře.

Index je jen tak dobrý jako text, kterým ho krmíte, a to je práce [analyzátoru](https://en.wikipedia.org/wiki/Text_normalization). Analýza běží po stupních. Nejprve [tokenizace](https://en.wikipedia.org/wiki/Lexical_analysis) rozdělí proud textu na termy, což je těžší než dělení podle mezer, jakmile narazíte na interpunkci, spojovníky a jazyky jako čínština, které slova neoddělují. Pak normalizace převede na malá písmena, odstraní diakritiku a sjednotí varianty. Pak [stemming](https://en.wikipedia.org/wiki/Stemming) nebo jeho přesnější příbuzná lemmatizace zredukuje „běžím“, „běžel“ a „běží“ ke společnému kořeni, aby dotaz na jedno našel ostatní. Obraz doplní zacházení se stop slovy, rozšíření o synonyma a detekce jazyka. Pravidlo, které vám ušetří bolest: analýza při indexaci a analýza dotazu se musí shodovat, protože term se najde, jen když ho obě strany normalizují stejně.

### Porozumějte řazení podle relevance dřív, než ho budete ladit

Najít odpovídající dokumenty je ta snadná polovina. Seřadit je tak, aby nejlepší byl nahoře, je ta těžká a říká se jí řazení (ranking). Tradičním tahounem je [TF-IDF](https://en.wikipedia.org/wiki/Tf%E2%80%93idf), zkratka pro četnost termu krát inverzní četnost dokumentů: term váží víc, když se v dokumentu vyskytuje často (četnost termu) a v celé sbírce je vzácný (inverzní četnost dokumentů), takže „fotosyntéza“ převáží nad „a“. Většina moderních motorů ve výchozím stavu používá [Okapi BM25](https://en.wikipedia.org/wiki/Okapi_BM25), zpřesnění, které nasycuje četnost termu (desátý výskyt přidá oproti devátému málo) a normalizuje délku dokumentu, aby dlouhé dokumenty nevyhrávaly prostou velikostí. Vzorec odvozovat nemusíte, ale měli byste vědět, že existuje ovladač, že má zásadové výchozí hodnoty a že jeho změna mění, které výsledky jsou první.

Kvalitu posuzujte dvěma slovy z oboru. [Přesnost](https://en.wikipedia.org/wiki/Precision_and_recall) (precision) je podíl vrácených výsledků, které jsou relevantní; úplnost (recall) je podíl všech relevantních výsledků, které jste vrátili. Vyměňují se jedna za druhou. Uvolníte-li dotaz, abyste zachytili každou možnou shodu, přesnost klesne, jak se vkrádá šum; utáhnete-li ho pro čistou sadu, klesne úplnost, jak odpadávají dobré shody. Každé rozhodnutí o relevanci, od tolerance překlepů po rozšíření o synonyma, je sázkou na to, kde na této křivce chtějí být vaši uživatelé, a odpověď se liší u právního archivu (upřednostnit úplnost, nic neminout) a u obchodu (upřednostnit přesnost, ukázat vítěze).

### Investujte do porozumění dotazu

Uživatelé nepíšou tak, jak jsou psány vaše dokumenty. Dělají překlepy, zkracují, hledají synonymum, které jste neindexovali, a nacpou tři záměry do čtyř slov. Porozumění dotazu je vrstva, která tuto mezeru překlene, a investice se do ní vrací víc než skoro do čehokoli jiného. Přidejte kurátorovaná a vytěžená synonyma, aby „laptop“ našel „notebook“ a „srdeční záchvat“ našel „infarkt myokardu“. Přidejte toleranci překlepů pomocí [editační vzdálenosti](https://en.wikipedia.org/wiki/Levenshtein_distance), počtu jednoznakových změn mezi dvěma řetězci, aby „účtneka“ s prohozenými písmeny stále našla účtenky. Detekujte entity a záměr, aby „lety do Paříže pod 500 dolarů“ vedly na správné filtry, ne na pytel slov.

Nejtěžší dotazy řešte záměrně. Hledání vzácného přesného řetězce, například čísla objednávky nebo citace zákona, chce přesnou shodu a žádné chytré rozšiřování. Vágní otázka v přirozeném jazyce chce opak. Směrujte je odlišně, místo abyste oběma vnucovali jedno chování. A vždy navrhněte případ [nulových výsledků](https://en.wikipedia.org/wiki/Faceted_search): když dotaz nic nevrátí, uvolněte ho, navrhněte alternativy nebo se vraťte k širší shodě, protože prázdná stránka je nejrychlejší způsob, jak uživatele ztratit.

### Přidejte facety, našeptávání a strukturované filtrování

Vyhledávání je víc než seřazený seznam. [Facetované vyhledávání](https://en.wikipedia.org/wiki/Faceted_search) umožňuje zúžit výsledky podle strukturovaných atributů: značky, cenového rozpětí, oddělení, data, typu dokumentu. Facety mění zahlcující sadu výsledků v řízený rozhovor a zároveň slouží jako navigace. Závisejí na tom, že vaše data jsou čistě označena atributy, což je investice do kvality dat před vyhledáváním, a interagují s řazením, protože filtr mění sadu kandidátů, kterou řadič vidí.

Našeptávání a návrhy utvářejí dotaz ještě před odesláním. Dobrý našeptávač navrhuje při psaní skutečné, hodnotné dotazy, brzy opravuje pravopis a vynáší oblíbené či trendové záměry. Je kritický na latenci (každý stisk klávesy je požadavek) a přímo těží ze vzorů mezipaměti z kapitoly 3.15. Návrhy také vedou lidi k dotazům, které zvládáte dobře, což tiše zvyšuje celkovou relevanci. Našeptávač berte jako vlastní malý index s vlastním řazením, laděný podle logů dotazů, ne obsahu dokumentů.

### Kombinujte lexikální a vektorové vyhledávání

Klasické vyhledávání páruje slova. Nepozná, že „auto“ a „automobil“ znamenají totéž, pokud mu to neřeknete, a klopýtá na otázkách formulovaných způsobem, jaký vaše dokumenty nikdy nepoužijí. [Vektorové vyhledávání](https://en.wikipedia.org/wiki/Nearest_neighbor_search) to řeší tím, že text reprezentuje jako [embedding](https://en.wikipedia.org/wiki/Word_embedding), hustý číselný vektor vytvořený modelem strojového učení tak, že podobné významy padnou ve vektorovém prostoru blízko sebe. Vyhledávání se pak stává hledáním nejbližších sousedů v tomto prostoru, a protože přesné hledání nejbližších sousedů je ve velkém měřítku příliš pomalé, motory používají algoritmy přibližných nejbližších sousedů (ANN), které vymění špetku přesnosti za velké zrychlení. Sémantické vyhledávání tohoto druhu najde správný dokument, i když nesdílí s dotazem žádná slova.

Ani jeden přístup nevyhrává všude. Lexikální vyhledávání vyniká u přesných termů, jmen, kódů a vzácných klíčových slov; je průhledné a levně se vysvětluje. Vektorové vyniká u významu, parafráze a otázek v přirozeném jazyce, ale může minout přesný identifikátor a hůř se ladí. Silnou výchozí volbou pro vážné systémy je [hybridní vyhledávání](https://en.wikipedia.org/wiki/Learning_to_rank): spustit obojí a výsledky sloučit, často technikou jako reciprocal rank fusion, která smísí dva seřazené seznamy, aniž by jejich skóre musela být srovnatelná. Hybrid vám dá přesnost klíčových slov i úplnost sémantiky a degraduje s grácií, když je jedna strana slabá.

### Propojte vyhledávání s generováním rozšířeným o vyhledávání

Nejrychleji rostoucím konzumentem vyhledávání není člověk čtoucí seznam výsledků; je to jazykový model. [Generování rozšířené o vyhledávání](https://en.wikipedia.org/wiki/Retrieval-augmented_generation) (RAG) ukotvuje generativní model ve vašich datech tím, že vyhledá relevantní pasáže a vloží je do kontextu modelu, aby odpovídal z vašich faktů, ne z paměti z tréninku. Kvalita generování z kapitoly 6.3 závisí přímo na kvalitě vyhledávání: nakrmte model špatnými pasážemi a sebevědomě syntetizuje špatnou odpověď. Všechno v této kapitole (dělení textu na pasáže, jejich dobré řazení, slučování lexikálních a vektorových signálů, udržování indexu čerstvého) je přesně vyhledávací polovinou RAG. Staví-li vaše organizace na velkých jazykových modelech, je váš vyhledávací systém základem a zlepšení úplnosti na správných pasážích pomůže asistentovi často víc než výměna modelu.

### Postavte indexovací pipeline na čerstvost

Index je kopie a kopie se rozchází. Indexovací pipeline je mašinérie, která udržuje vyhledávací index v kroku se systémem záznamu: čte změny zdroje, provádí analýzu a embedding a zapisuje do indexu, ideálně jako proud, ne jako noční dávka. Je to záležitost datového inženýrství (kapitola 7.2) a platí stejná péče o pořadí, opakování a idempotenci z kapitoly 3.3, protože aktualizace mimo pořadí může vzkřísit smazaný dokument. Cíl čerstvosti stanovte výslovně. Cena nebo stav zásob mohou potřebovat být vyhledatelné během sekund; archivovaný dokument s politikou může zaostávat hodiny. Podporujte úplnou reindexaci při změnách schématu a analyzátoru a navrhněte ji tak, aby běžela bez výpadku, typicky postavením nového indexu a atomickým přepnutím aliasu, jakmile je hotov.

### Relevanci laďte vyhodnocováním, ne názorem

Spory o relevanci nelze vyhrát tvrzením, proto názor nahraďte měřením. Offline postavte seznam posudků: sadu reprezentativních dotazů spárovaných s lidským hodnocením, které výsledky jsou relevantní, a řazení proti němu hodnoťte metrikou jako [NDCG](https://en.wikipedia.org/wiki/Discounted_cumulative_gain) (normalizovaný diskontovaný kumulativní zisk), která odměňuje umístění vysoce relevantních výsledků nahoře a snižuje ty zahrabané níž. Offline vyhodnocování vám umožní porovnat dvě konfigurace řazení dřív, než se kterákoli dotkne uživatele. Online sledujte skutečné chování: míru prokliku, pozici kliknutých výsledků, přeformulování dotazů, míru nulových výsledků a konverze. Provádějte řízené experimenty (kapitola 7.4), aby se změna relevance prokázala proti kontrolní skupině, místo aby se dodala na tušení. Používejte obojí, protože offline metriky jsou rychlé, ale idealizované, kdežto online jsou skutečné, ale pomalé a zašuměné. Zralá smyčka těží logy dotazů k rozšiřování seznamu posudků, takže se vyhodnocování zlepšuje, jak se učíte.

### Škálujte pomocí shardů a replik a sledujte všechno

Vyhledávání škáluje po dvou osách. [Sharding](https://en.wikipedia.org/wiki/Shard_(database_architecture)) rozděluje jeden index na více strojů tím, že rozdělí dokumenty, takže dotaz se rozvětví do každého shardu a dílčí výsledky se sloučí; index tak může přerůst, co pojme jeden stroj, a rozloží se zátěž indexace. Repliky kopírují každý shard, takže se čtecí provoz rozkládá na kopie a ztráta uzlu neztratí data; repliky slouží propustnosti dotazů a poskytují odolnost. Více shardů zvyšuje náklady rozvětvení na dotaz, proto je dimenzujte podle dat, ne podle kulatého čísla. Vyhledávání provozujte s pozorovatelností z kapitoly 9.2: sledujte percentily latence dotazů (na chvostu záleží víc než na průměru), zpoždění indexace, míry zásahů mezipaměti, četnost chyb a jako prvotřídní signály metriky relevance, jako míru nulových výsledků a pozici kliknutí. Vyhledávací systém, který je rychlý, ale vrací špatné výsledky, selhává potichu a řekne vám to jen telemetrie relevance.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Lexikální (BM25) vyhledávání | Přesné termy, kódy, jména; průhledné; levné | Bez ladění slepé k synonymům a parafrázím |
| Vektorové (sémantické) vyhledávání | Rozumí významu a otázkám; silná úplnost | Míjí přesná ID; drahé na výpočet; těžší ladění |
| Hybridní vyhledávání | Přesnost klíčových slov plus úplnost sémantiky | Víc pohyblivých částí; sloučení potřebuje ladění a testy |
| Agresivní rozšíření překlepů a synonym | Vyšší úplnost; shovívavé ke skutečným uživatelům | Klesá přesnost; bez dohledu zašuměné výsledky |
| Indexace v reálném čase | Čerstvé výsledky během sekund | Vyšší náklady a složitost než dávka |
| Více shardů | Větší indexy; paralelní indexace | Větší rozvětvení a koordinace na dotaz |
| Offline vyhodnocování (seznamy posudků) | Rychlé, opakovatelné, bezpečné k iteraci | Idealizované; nemusí odpovídat skutečnému chování |
| Online vyhodnocování (metriky prokliků, testy) | Odráží skutečné uživatele a záměr | Pomalé, zašuměné, vyžaduje provoz a disciplínu experimentů |

Vracejícím se napětím je přesnost versus úplnost a skrývá se v každém ovladači. Uvolníte-li párování, rozšíříte synonyma a opřete se o sémantiku, zachytíte víc za cenu šumu; utáhnete-li vše, jste čistí, ale věci vám unikají. Žádné univerzální nastavení není, jen správné nastavení pro danou sbírku a publikum, objevené měřením. Druhým napětím je čerstvost versus náklady: indexace v reálném čase i hybridní vyhledávání kupují kvalitu za výpočet a složitost. Obojí řešte stejně, navázáním každého rozhodnutí na vyhodnocovací metriku a výsledek pro uživatele místo na intuici, abyste viděli, co vám změna skutečně přinesla.

## Otázky k diskusi s týmem

1. **Jak dnes měříme relevanci vyhledávání a všimli bychom si, kdyby se zhoršila?** Mnoho týmů na to neumí odpovědět, což znamená, že jejich relevance je to, co vytvořily výchozí hodnoty, a regrese nevidí. Přineste současné signály: máte seznam posudků, sledujete míru nulových výsledků a pozici kliknutí, dokázali byste objektivně porovnat dvě konfigurace řazení? Mezera mezi „vyhledávání působí v pořádku“ a „tady je naše NDCG na sto ohodnocených dotazech a tady je trend za poslední měsíc“ je mezerou mezi hádáním a inženýrstvím. Následnou akcí je postavit i malý seznam posudků a instrumentovat chování kliknutí, protože co neměříte, nemůžete ladit, a každou změnu relevance, kterou dodáte naslepo, neobhájíte.

2. **Kde nás selhává lexikální a kde sémantické vyhledávání a měli bychom přejít na hybrid?** Čistě klíčovoslovné vyhledávání tiše selhává u parafrázovaných otázek a synonym, kdežto čistě vektorové tiše selhává u přesných identifikátorů a vzácných termů, a většina týmů provozovala jen jedno z obojího. Přineste sadu skutečných dotazů, které vrátily špatné výsledky, a roztřiďte, proč každý selhal: chybělo synonymum, byl tam překlep, sémantický nesoulad, nebo chybějící přesná shoda? Vzor v těchto selháních ukáže, zda by hybridní vyhledávání pomohlo a kam vynaložit úsilí nejdřív. Záleží na tom víc, pokud krmíte jazykový model, protože selhání vyhledávání se mění v sebevědomé špatné odpovědi a cena špatného výsledku prudce roste, když nad ním sedí generativní vrstva.

3. **Jaký je náš požadavek na čerstvost a splňuje ho skutečně naše indexovací pipeline?** Čerstvost se obvykle předpokládá, ne specifikuje, takže týmy objeví nesoulad během incidentu, když se smazaná položka stále objevuje nebo aktualizace ceny zaostává o hodiny. Přineste skutečná čísla: jak dlouho trvá od změny v systému záznamu do okamžiku, kdy je vyhledatelná, a jak to odpovídá tomu, co různé části vašeho katalogu skutečně potřebují? Odpověď se pravděpodobně liší podle typu dat a jejím pojmenováním si vynutíte rozhodnutí o proudové versus dávkové pipeline, pořadí a reindexaci. Index zastaralý způsobem, který uživatelé vidí, podkopává důvěru v celý produkt a cíl čerstvosti, který jste nikdy nezměřili, pravděpodobně neplníte.

4. **Stavíme vyhledávání na vlastním motoru, nebo kupujeme spravovanou vyhledávací či vektorovou službu a co by nás stálo později změnit názor?** Volba postavit, nebo koupit stanoví na roky strukturu nákladů a strop kontroly a velké týmy k jedné odpovědi spíš sklouzávají setrvačností, než aby ji záměrně rozhodly. Přineste skutečná čísla z obou stran: provozní náklady vlastního clusteru a embedding pipeline a jejich škálování proti nákladům za dotaz či předplatnému spravované služby a inženýrský čas, který každá vyžaduje od lidí, které byste mohli nasadit jinde. Skrytou proměnnou je uzamčení: kolik z vašeho řazení, analýzy a vektorového schématu je přenositelné a jak dlouho by migrace skutečně trvala, kdyby se vám pod nohama změnily ceny nebo schopnosti. V podnikovém a státním prostředí přidejte dobu zadávání zakázky a závazky při odchodu, protože služba, která neumí vystavit své chování při řazení ani exportovat váš index, je závislost, kterou možná nesmíte přijmout.

5. **Kolik jsme ochotni investovat do porozumění dotazu a kdo reviduje dotazy, které selhávají?** Uživatelé dělají překlepy, zkracují a formulují otázky slovy, která vaše dokumenty nepoužijí, takže mezera mezi surovým dotazem a dobrým výsledkem je místo, kde žije většina vnímané kvality vyhledávání, a přesto zřídka bývá něčí výslovnou prací. Přineste míru nulových výsledků, nejčastěji selhávající a přeformulované dotazy a poctivý popis zacházení se synonymy, tolerancí překlepů a záměrem, které dnes máte. Soupeřícím tahem je přesnost versus úplnost: každé synonymum a každá jednotka editační vzdálenosti, kterou povolíte, zachytí víc skutečných uživatelů a vpustí víc šumu, takže správná investice je ta, kterou můžete změřit, ne ta, která zní velkoryse. U velké nebo veřejné organizace je dlouhý ocas selhávajících dotazů také mapou nenaplněné potřeby a jeho revize v pevném rytmu promění náklad podpory v plán, zejména tam, kde má zmeškaný formulář nebo dávka skutečné následky pro občana.

6. **Kdo vlastní relevanci jako financovanou průběžnou odpovědnost a jak přežije vyhodnocovací smyčka po spuštění?** Vyhledávání není nikdy hotové: katalogy se mění, jazyk se posouvá a ladění z minulého čtvrtletí tiše chátrá, takže systém bez odpovědného vlastníka sklouzává k tomu, co vytvoří výchozí hodnoty. Přineste realitu organizační struktury: je relevance pojmenovaný tým s časem a metrikami, nebo úkol, který padne na toho, kdo se naposledy dotkl indexu, a existuje seznam posudků a experimentální rámec, který by mohl převzít nový člověk? Napětí je v tom, že práce na relevanci je neokázalá a snadno se přestane financovat, jakmile vyhledávání zdánlivě funguje, což je přesně okamžik, kdy úpadek začíná. V podnikovém a státním kontextu navažte vlastnictví na konkrétní povinnosti, přesnost po trzích, přístupnost, pokrytí více jazyků a revizi dotazů s nulovými výsledky, aby odpovědnost byla auditovatelná a nevypařila se, když se spouštěcí tým rozejde.

## Pohled podle sektoru

**Startup.** Sáhněte po spravované vyhledávací nebo vektorové službě a od prvního dne dodávejte výchozí BM25; nestavějte vlastní cluster dřív, než máte dotazy, proti nimž ladit. Vyberte jednu vyhledávací plochu, která se dotýká tržeb nebo udržení zákazníků, instrumentujte pozici kliknutí a míru nulových výsledků od prvního vydání a nechte skutečné logy dotazů, ne plán, ukázat, kdy přidat synonyma nebo sémantickou vrstvu. Tatáž vyhledávací vrstva, kterou stavíte pro vyhledávání, se později stane zázemím generování rozšířeného o vyhledávání, proto ji držte za tenkým rozhraním.

**Malá firma.** Inženýra pro relevanci téměř jistě nemáte, proto kupte vyhledávání zabudované v platformě, kterou už provozujete, například v hostingu e-shopu, helpdesku nebo systému pro správu obsahu, a ladění berte jako lehkou opakovanou povinnost, ne projekt. Omezené úsilí věnujte základům kvality dat, na nichž vyhledávání závisí: čistým atributům produktů pro facety, rozumným názvům a krátkému seznamu synonym pro slova, která vaši zákazníci skutečně používají. Dotazy s nulovými výsledky sledujte měsíčně, protože jsou nejlevnějším signálem mezery, kterou uzavřete bez inženýra.

**Podnik.** Problémem je relevance ve velkém měřítku napříč mnoha týmy, katalogy a jazyky: sdílená metoda seznamu posudků, vyhodnocování po trzích a financovaná funkce relevance, aby každá skupina neladila BM25 od nuly. Standardizujte indexovací pipeline, cíle čerstvosti a disciplínu experimentů, která propouští změny řazení, a sharding a replikaci dimenzujte záměrně, ne ze zvyku. Postavit, nebo koupit zvažte výslovně, protože spravovaná vektorová služba může snížit provozní náklady za cenu části kontroly a možného uzamčení.

**Státní správa.** Dohledatelnost bývá zákonnou povinností a otázkou rovnosti: občan, který nenajde správný formulář, nemůže uplatnit právo. Upřednostňujte úplnost a interpretovatelné řazení, aby úřad mohl vysvětlit, proč se výsledek objevil, přidejte synonyma překlenující termíny v běžné řeči s úředními názvy a s přístupností a vícejazyčností zacházejte jako s požadavky, ne doplňky. Zadávání zakázek by mělo vážit uzamčení a vyžadovat, aby každá spravovaná služba vystavila své chování při řazení a umožnila přenositelnost dat, a dotazy s nulovými výsledky by se měly revidovat jako veřejný záznam nenaplněné potřeby.

## Příklady

**Startup.** Desetičlenná softwarová firma přidá vyhledávání do znalostní báze podpory, aby si zákazníci pomohli sami. Začnou s výchozími hodnotami BM25 a rychle narazí na strop: uživatelé se ptají běžnou řečí, která se s články neshoduje v žádných klíčových slovech. Přidají vektorové embeddingy, obojí sloučí pomocí reciprocal rank fusion a odklonění dotazů od podpory se přes noc zlepší. K ladění těží vlastní logy dotazů, ohodnotí pár set dvojic dotaz a článek a týdně sledují pozici kliknutí. Když později přidají asistenta v produktu, tatáž vyhledávací vrstva se stane zázemím RAG, takže se investice do vyhledávání vyplatí dvakrát.

**Podnik.** Globální maloobchodník provozuje vyhledávání produktů nad desítkami milionů položek na desítkách trhů a v desítkách jazyků. Index je rozdělen na shardy kvůli velikosti a replikován kvůli propustnosti, s analyzátory po jazycích, které na každém trhu správně zvládají tokenizaci a stemming. Facetová navigace podle značky, ceny a dostupnosti mění obrovské sady výsledků v řízené prohlížení a našeptávání vede nakupující k dotazům s vysokou konverzí. Relevance je financovaný tým se seznamy posudků po trzích a nepřetržitými online experimenty; změna řazení se dodá, jen když porazí kontrolu v konverzi. Indexovací pipeline v reálném čase drží ceny a sklad vyhledatelné během sekund, protože vyprodaná položka na prvním místě je ztracený prodej a tiket na podporu.

**Státní správa.** Národní úřad zveřejňuje předpisy, formuláře a pokyny, které veřejnost musí dokázat najít, často ze zákonné povinnosti a při špičce vyvolané termíny. Tým upřednostňuje úplnost a průhlednost: občané hledající dávku nesmějí minout příslušný formulář a úřad musí umět vysvětlit, proč se výsledek objevil, což je tlačí k interpretovatelnému lexikálnímu řazení opatrně doplněnému synonymy pro termíny běžné řeči, které lidé používají místo úředních názvů. Přístupnost a vícejazyčnost jsou požadavky, ne doplňky. Index se při změně dokumentů reindexuje bez výpadku za aliasem a dotazy s nulovými výsledky se logují a revidují jako signál nenaplněné veřejné potřeby.

## Obchodní zdůvodnění: motivace, ROI a TCO

Vyhledávání leží přímo na cestě k hodnotě. V obchodě teče měřitelný podíl tržeb přes vyhledávací políčko a uživatelé, kteří hledají, konvertují častěji než ti, kdo jen procházejí, takže pár bodů zlepšení relevance se promění ve skutečné peníze. V podpoře a vnitřních nástrojích lepší vyhledávání odklání tikety, zkracuje dobu vyřízení a vrací hodiny, které znalostní pracovníci ztrácejí hledáním dokumentů. Ve veřejném sektoru je účinné vyhledávání otázkou kvality služby a rovnosti: lidé, kteří nenajdou správný formulář nebo pokyn, nemohou uplatnit právo ani splnit povinnost. Tyto výsledky se dají vyčíslit, a právě proto si vyhledávání zaslouží financované vyhodnocování, ne výchozí hodnoty nejlepší snahy.

Celkové náklady vlastnictví sahají daleko za licenci nebo cluster. Platíte za výpočet a úložiště indexu a jeho replik, za generování embeddingů, pokud jdete sémanticky, za indexovací pipeline, která ho udržuje čerstvý, a nejvíc ze všeho za průběžnou lidskou práci na ladění a vyhodnocování relevance. Právě tento náklad týmy podceňují a nejvíc rozhoduje o úspěchu, protože vyhledávání není nikdy hotové: katalogy se mění, jazyk se posouvá a včerejší ladění chátrá. Nákup spravované vyhledávací nebo vektorové služby může snížit provozní náklady a zrychlit vás za cenu části kontroly a možného uzamčení, klasické rozhodnutí postavit, nebo koupit ke zvážení proti vašemu měřítku a odlišení. Nejsilnější obchodní zdůvodnění váže konkrétní metriku relevance na konkrétní výsledek, financuje vyhodnocovací smyčku a zachází s vyhledáváním jako s produktem, který se měří a zlepšuje, ne s komponentou, která se nainstaluje a zapomene.

## Antivzory a úskalí

- **Neshodná analýza:** analyzátory při indexaci a dotazu se rozcházejí, takže termy tiše nenajdou shodu a výsledky mizí bez chyby.
- **Relevance podle názoru:** řazení laděné tím, kdo se hádá nejvíc, bez seznamu posudků, bez metrik a bez způsobu, jak zachytit regrese.
- **Víra jen ve vektory:** úplné nahrazení klíčových slov embeddingy a pak selhání na přesných ID, kódech a vzácných termech.
- **Ignorování nulových výsledků:** ponechat prázdné stránky výsledků místo uvolnění, návrhu nebo náhrady a ztratit uživatele.
- **Zastaralý index:** noční dávková pipeline vydávající ceny, sklad nebo smazané položky, u nichž uživatelé vidí, že jsou chybné.
- **Výpadek při reindexaci:** přestavba na místě místo za aliasem, která při každé změně schématu odstaví vyhledávání.
- **Věčně neladěné výchozí hodnoty:** dodat BM25 z krabice a nikdy se k němu nevrátit, jak se sbírka a publikum vyvíjejí.
- **Žádná telemetrie relevance:** sledovat latenci a chyby, ale ne míru nulových výsledků ani pozici kliknutí, takže špatné výsledky selhávají potichu.
- **Přehnané rozšiřování:** vrstvit synonyma a toleranci překlepů, dokud se přesnost nezhroutí a každý dotaz nevrací šum.

## Model zralosti

- **Úroveň 1, Zahájení:** Vyhledávání je výchozí dotaz do databáze nebo neladěný motor s továrním nastavením, postavený reaktivně, když o něj někdo konečně požádá. Není žádné měření relevance, žádná vrstva porozumění dotazu a čerstvost je to, co zrovna vytvoří dávková úloha. Špatné výsledky se zjistí, jen když si uživatelé stěžují, a každá oprava je jednorázová.
- **Úroveň 2, Rozvoj:** Běží skutečný vyhledávací motor s rozumnou analýzou, řazením BM25 a základními facety a našeptáváním. Existují některá synonyma a tolerance překlepů, tým sleduje latenci a chyby a začal logovat dotazy s nulovými výsledky. Praxe se liší tým od týmu i produkt od produktu a relevance se stále ladí podle názoru, ne důkazů.
- **Úroveň 3, Standardizace:** Praxe relevance je zdokumentovaná a uplatňovaná konzistentně v celé organizaci. Týmy měří sdílenou metodou seznamu posudků a NDCG offline a metrikami kliknutí online, provozují hybridní lexikálně-vektorové vyhledávání tam, kde pomáhá, drží indexovací pipeline na stanoveném cíli čerstvosti a reindexují bez výpadku za aliasem. Sharding a replikace se dimenzují záměrně a metriky relevance se sledují vedle provozních.
- **Úroveň 4, Řízení:** Vyhledávání se měří a řídí proti základním hodnotám. Každá vyhledávací plocha sleduje trend NDCG, míru nulových výsledků, pozici kliknutí a míru přeformulování proti dohodnuté základní hodnotě, se smlouvami o úrovni služeb pro percentily latence dotazů a zpoždění indexace. Změny řazení a analýzy se dodávají, až když řízený experiment porazí kontrolu v pojmenovaném výsledku, regrese relevance automaticky spustí upozornění a dashboardy po trzích či segmentech zviditelní tichý úpadek dřív, než ho pocítí uživatelé. O změně ovladače se rozhoduje na základě dat s výslovnými kritérii vrácení.
- **Úroveň 5, Orchestrace:** Zlepšování vyhledávání je nepřetržitá, experimenty řízená smyčka integrovaná napříč organizací. Seznamy posudků rostou z vytěžených logů dotazů, porozumění dotazu se přizpůsobuje skutečnému jazyku a vyhledávání se ladí jako sdílený základ pro navazující generativní aplikace. Celý systém se sleduje od začátku do konce na rychlost i relevanci a praxe vyhledávání se sama vyvažuje, jak se posouvají katalogy, jazyk a krajina modelů.

## Náměty k diskusi

1. Jaký zlomek vašich vyhledávání vrací nula výsledků nebo vede k přeformulování a co tyto dotazy prozrazují o nenaplněné potřebě?
2. Kdybyste zítra nahradili klíčovoslovné vyhledávání čistě vektorovým, které dotazy by se rozbily a jak byste to zjistili dřív než uživatelé?
3. Kdo ve vaší organizaci vlastní relevanci a má seznam posudků a metriky, nebo jen názory a anekdoty?
4. Jak dlouhé je zpoždění od změny v systému záznamu do okamžiku, kdy je vyhledatelná, a je to přijatelné pro každý typ dat?
5. Pokud výsledky vašeho vyhledávání konzumuje jazykový model, splňuje kvalita vyhledávání vyšší laťku, kterou generativní odpověď vyžaduje?
6. Jak byste obhájili změnu řazení před skeptickou zainteresovanou stranou: výsledkem experimentu, nebo příběhem?

## Hlavní poznatky

- S vyhledáváním zacházejte jako s prvotřídním systémem: odvozený index s vlastním datovým modelem, pipeline, škálováním a způsoby selhání, oddělený od systému záznamu.
- Zvládněte základy (invertovaný index, shodnou analýzu, řazení BM25, přesnost versus úplnost), než sáhnete po něčem honosnějším.
- Investujte do porozumění dotazu (synonyma, tolerance překlepů, záměr a skutečný plán pro nulové výsledky), protože uživatelé nikdy nepíšou tak, jak čtou vaše dokumenty.
- Výchozí volbou udělejte hybridní vyhledávání slučující lexikální a vektorové a pamatujte, že tatáž vyhledávací vrstva je základem generování rozšířeného o vyhledávání.
- Názor nahraďte měřením: seznamy posudků a NDCG offline, metriky kliknutí a řízené experimenty online a telemetrie relevance sledovaná jako každý produkční signál.

## Reference a další četba

- Christopher D. Manning, Prabhakar Raghavan, and Hinrich Schütze, *Introduction to Information Retrieval*
- Stephen E. Robertson and Hugo Zaragoza, *The Probabilistic Relevance Framework: BM25 and Beyond*
- Ricardo Baeza-Yates and Berthier Ribeiro-Neto, *Modern Information Retrieval: The Concepts and Technology behind Search*
- Doug Turnbull and John Berryman, *Relevant Search: With Applications for Solr and Elasticsearch*
- Trey Grainger, Doug Turnbull, and Max Irwin, *AI-Powered Search*
- Patrick Lewis et al., "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
- Jeff Johnson, Matthijs Douze, and Hervé Jégou, "Billion-Scale Similarity Search with GPUs"
- Kalervo Järvelin and Jaana Kekäläinen, "Cumulated Gain-Based Evaluation of IR Techniques"
