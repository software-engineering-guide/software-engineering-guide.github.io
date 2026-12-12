# 5.5 Internacionalizace a lokalizace

## Přehled a motivace

[Internacionalizace](https://en.wikipedia.org/wiki/Internationalization_and_localization) (i18n) je inženýrská práce, při které se software staví tak, aby se dal přizpůsobit libovolnému jazyku, regionu a kultuře bez změny kódu. Lokalizace (l10n) je práce, která následuje: skutečné přizpůsobení produktu konkrétnímu národnímu prostředí (locale) překladem textu, formátováním dat a čísel, úpravou rozvržení a zohledněním kulturních očekávání. Jde o dvě různé věci. Internacionalizace se dělá jednou, v architektuře. Lokalizace se dělá mnohokrát, v obsahu. Udělejte architekturu správně předem a každá lokalizace bude levná. Udělejte ji špatně a z každé se stane bolestivé, chybové dodělávání.

U velkých týmů je i18n základním architektonickým rozhodnutím. Dotýká se všech vrstev: ukládání dat, zpracování řetězců, rozvržení i obsahových pipelines. Nezavedete-li ji včas a nevynutíte sdílenými knihovnami a pravidly linteru, týmy natvrdo zapíšou anglické řetězce, budou skládat přeložené fragmenty a předpokládat latinku. Tento dluh se musí rozmotat dřív, než produkt vstoupí na jakýkoli nový trh. Sdílený framework i18n a lokalizační tok umožňují desítkám týmů dodávat produkt v mnoha jazycích, aniž by si každý znovu vymýšlel potrubí.

Význam pro podnik a stát je přímý. Nadnárodní podniky musejí sloužit zákazníkům a zaměstnancům napříč zeměmi, jazyky a regulačními režimy. Vlády musejí sloužit jazykově rozmanitému obyvatelstvu. Mnoho zemí je úředně vícejazyčných a mnoho ze zákona musí poskytovat služby ve více jazycích, včetně písem [zprava doleva](https://en.wikipedia.org/wiki/Bidirectional_text) a domorodých nebo menšinových jazyků. U veřejných služeb je jazykový přístup otázkou rovnosti a práva: občanovi, který neumí číst jediný dostupný jazyk, je služba fakticky odepřena.

## Klíčové zásady

- Internacionalizujte architekturu jednou; obsah lokalizujte mnohokrát.
- Nikdy nezapisujte natvrdo text pro uživatele; všechny řetězce vyveďte do řízených zdrojů.
- Všude používejte [Unicode](https://en.wikipedia.org/wiki/Unicode) (UTF-8); počítejte s tím, že text může být v libovolném písmu.
- Nikdy neskládejte přeložené fragmenty; gramatika a slovosled se mezi jazyky liší.
- Počítejte s rozšířením textu, písmy zprava doleva a složitými pravidly množného čísla a rodu.
- Data, čísla, měny a jména formátujte podle národního prostředí, ne podle kódu.
- Přeložitelný obsah oddělte od kódu, aby se překladatelé nikdy nedotkli zdrojáku.
- Lokalizace je kulturní, nejen jazyková: záleží na barvách, obraznosti a příkladech.

## Doporučení

### Postavte zdravou architekturu internacionalizace

Veškerý text ukládejte a zpracovávejte jako Unicode (UTF-8) od začátku do konce (databáze, API i UI), aby šlo vyjádřit jakékoli písmo. Každý řetězec určený uživateli vyveďte do zdrojových souborů nebo katalogu zpráv s klíčem, nikdy ho nezapisujte do kódu či značkování. Národní prostředí reprezentujte jako jazyk plus region (a podle potřeby písmo), abyste rozlišili například varianty jednoho jazyka v různých zemích. Formátovací logiku držte v dobře otestované knihovně i18n, místo abyste formátování dat, čísel a měn bastlili sami. Data ukládejte v neutrálních, jednoznačných podobách (časové značky v UTC, ISO kódy zemí a měn, základní jednotky) a formátujte jen v prezentační vrstvě.

### Zacházejte s jazykovou složitostí správně

Nepředpokládejte délku textu; nechte velkorysou rezervu, protože překlady bývají o dost delší než angličtina, a navrhujte rozvržení, která se přelévají místo oříznutí nebo překrytí. Obousměrné (zprava doleva) písmo podporujte logickými místo fyzických vlastností rozvržení a rozhraní tam, kde je to vhodné, zrcadlete. Pravidla množného čísla daného prostředí používejte přes knihovnu i18n (jazyky mají od jednoho do šesti tvarů množného čísla) místo naivní logiky jednotné/množné. Kde to jazyk vyžaduje, ošetřete rod a gramatickou shodu. Věty nikdy neskládejte spojováním; používejte celé, parametrizované šablony zpráv, aby slovosled řídili překladatelé.

### Zaveďte lokalizační tok a správu překladů

Lokalizaci berte jako nepřetržitou pipeline, ne dávku před spuštěním. Řetězce extrahujte automaticky, posílejte je do [systému pro správu překladů](https://en.wikipedia.org/wiki/Translation_management_system) a hotové překlady stahujte zpět, ideálně integrovaně s CI, aby se nové řetězce označily a lokalizované verze zůstaly synchronní. Dejte překladatelům kontext: snímky obrazovky, popisy, limity znaků a pro každý jazyk glosář a stylovou příručku, aby terminologie a tón zůstaly konzistentní. Používejte [překladovou paměť](https://en.wikipedia.org/wiki/Translation_memory) k opětovnému využití dřívější práce a snížení nákladů. Záměrně rozhodněte, kde je [strojový překlad](https://en.wikipedia.org/wiki/Machine_translation) přijatelný (nízkorizikový, objemný obsah) a kde je nutný lidský překlad a revize (právní, lékařský, bezpečnostní, pro značku kritický). Brzy [pseudolokalizujte](https://en.wikipedia.org/wiki/Pseudolocalization), tedy nahraďte řetězce prodlouženými, diakritikou opatřenými zástupnými texty, abyste zachytili natvrdo zapsané řetězce, ořezávání a chyby kódování dřív, než začne skutečný překlad.

### Lokalizujte formáty, kulturu a obsah, ne jen slova

Data, časy, čísla, měny, adresy, telefonní čísla a jména formátujte podle prostředí a respektujte místní zvyklosti (pořadí v datu, oddělovače desetin a skupin, umístění měny, pořadí jména). Obraznost, ikony, barvy, příklady a metafory přizpůsobte místnímu kulturnímu významu, protože symboly a barvy nesou napříč kulturami různé konotace. Počítejte s rozdíly v místním právním a regulačním obsahu. Rozlišujte globální konzistenci (značka, jádrová funkčnost) od regionálního přizpůsobení (obsah, příklady, soulad) a výslovně rozhodněte, které prvky jsou pevné a které se ohýbají.

### Řiďte i18n jako sdílenou infrastrukturu

Poskytněte sdílenou knihovnu i18n, pravidla linteru pro externalizaci řetězců a standardní mechanismus určení prostředí, aby týmy nemohly omylem zapsat text natvrdo. Zaveďte vlastnictví lokalizační pipeline a glosářů. V CI testujte ve více prostředích, včetně jednoho zprava doleva a jedné pseudolokalizace s dlouhým textem, aby se regrese zachytily automaticky.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| Internacionalizovat od prvního dne | Levný pozdější vstup na trh, bez dodělávání | Náklady předem dřív, než je potřeba druhé prostředí |
| Dodělat i18n později | Odložené náklady, je-li globální potřeba nejistá | Rozmotávat natvrdo zapsané předpoklady je velmi drahé a riskantní |
| Lidský překlad | Vysoká kvalita, kulturně přesný | Pomalejší a dražší |
| Strojový překlad | Rychlý, levný, škáluje na obrovské objemy | Riziko kvality a přesnosti; nevhodný pro závažný obsah |
| Průběžná lokalizační pipeline | Prostředí zůstávají synchronní, žádný shon před spuštěním | Investice do nástrojů a procesu |
| Hluboké kulturní přizpůsobení po regionech | Lepší místní shoda a důvěra | Více variant obsahu k výrobě a údržbě |

Klíčovým kompromisem je, kdy do internacionalizace investovat. Dodělávat i18n do produktu plného natvrdo zapsaného, skládaného kódu předpokládajícího latinku je jedna z nejdražších podob technického dluhu ke splacení. Pro jakoukoli organizaci s věrohodnými mezinárodními nebo vícejazyčnými ambicemi, což zahrnuje v podstatě všechny velké podniky a vícejazyčné vlády, je internacionalizovat architekturu včas mnohem levnější než dodělávat, i když se výnos dostaví později.

## Otázky k diskusi s týmem

1. **Vynucujeme externalizaci řetězců pravidly linteru a běží pseudolokalizace v CI před jakýmkoli skutečným překladem?** Dluh, který dělá internacionalizaci drahou (natvrdo zapsané anglické řetězce, skládané fragmenty vět, předpoklady latinky), se hromadí potichu, pokud ho nástroje nezastaví v okamžiku commitu. Pravidla linteru, která označí natvrdo zapsaný uživatelský text, plus spuštění pseudolokalizace s dlouhým textem a diakritikou v CI zachytí ořezávání, překryvy a chyby kódování, dokud je levné je opravit. Právě to umožňuje desítkám týmů dodávat jeden produkt v mnoha jazycích, aniž by každý znovu vymýšlel potrubí nebo později pod termínem rozmotával předpoklady. Přineste vyhledání natvrdo zapsaných řetězců a ptejte se, zda by některý tým mohl dnes nějaký omylem dodat. Nezachytí-li to v pipeline nic, je to mezera k uzavření jako první.

2. **Kde ukládáme kanonická data a je formátování omezeno na prezentační vrstvu?** Ukládání časových značek v UTC, zemí a měn jako ISO kódů a částek v základních jednotkách znamená, že je každé prostředí zformátuje správně na okraji, zatímco formátovací logika zapečená do datové vrstvy plodí chyby, které je bolestivé rozmotat. Dohodněte se, že data, čísla, měny, adresy a jména se formátují jen při prezentaci, dobře otestovanou knihovnou, ne ručně psaným kódem. Na tom záleží nadnárodním podnikům i vícejazyčným vládám, kde občan musí vidět správné pořadí v datu, oddělovače desetin a pořadí jména ve své vlastní konvenci. Přineste příklad hodnoty, kterou systém ukládá už zformátovanou, a vysledujte, co se rozbije, když ji nové prostředí potřebuje jinak. Jsou-li data a prezentace propletené, rozhodněte, jak je rozpletete, než přidáte prostředí.

3. **Kde přesně je strojový překlad přijatelný a jak udržujeme lokalizační pipeline průběžnou místo dávkové?** Strojový překlad je rychlý a levný pro nízkorizikový, objemný obsah, ale nevhodný pro právní, lékařský, bezpečnostní nebo pro značku kritický text, kde chybný překlad způsobí skutečnou škodu, proto musí být hranice výslovnou politikou, ne odhadem po týmech. Stejně tak brát lokalizaci jako dávku před spuštěním zaručuje překladový shon, zatímco automatická extrakce řetězců a synchronizace přes systém správy překladů udržuje každé prostředí aktuální. Rozhodněte, kdo vlastní pipeline, glosáře a bránu lidské revize pro závažné řetězce. Přineste nedávné vydání a ptejte se, jak dlouho trvalo, než se jeho nové řetězce objevily ve všech jazycích. Rozjíždějí-li se prostředí mezi vydáními, je vaše pipeline převlečená dávka.

4. **Testujeme automaticky prostředí zprava doleva a pseudolokalizaci s dlouhým textem, nebo potichu předpokládáme latinku a délku anglických rozvržení?** Obousměrná (zprava doleva) podpora a rozšíření textu jsou předpoklady, které se na novém trhu rozbijí nejviditelněji: zrcadlená rozhraní, která nikdo nezrcadlil, a tlačítka, která se oříznou, jakmile němčina nebo finština poběží o čtyřicet procent déle než angličtina. Protilehlým tahem je rychlost, protože stavět na logických místo fyzických vlastností rozvržení a zapojit pseudolokalizaci s diakritikou do průběžné integrace (CI) stojí úsilí dřív, než to skutečný zákazník potřebuje. Přineste snímky nejrušnějších obrazovek vykreslených v prostředí zprava doleva a v prodloužené pseudolokalizaci a spočítejte překryvy, oříznuté popisky a zaseknuté šipky. U nadnárodního podniku nebo vlády ze zákona povinné sloužit jazyku zprava doleva či menšinovému není rozvržení, které nelze zrcadlit, kosmetická vada, ale trh nebo zákonná povinnost, které bez přestavby nesplníte.

5. **Které části produktu jsou globálně pevné a které se ohýbají po regionech a kdo má pravomoc rozhodnout?** Lokalizace je kulturní, nejen jazyková, takže barvy, obraznost, příklady, zdvořilostní oslovení i to, které funkce se nabízejí, se mohou po trzích lišit, a přitom každá povolená regionální varianta je dalším artefaktem, který se navždy musí stavět, překládat, revidovat a udržovat. Napětí je mezi místní shodou, která buduje důvěru a konverzi, a konzistencí, která drží značku soudržnou a údržbu v mezích. Přineste konkrétní seznam toho, co by navržené nové prostředí změnilo nad rámec přeložených řetězců, a oceňte průběžnou údržbu každé varianty, ne jen její první výrobu. Ve velkém podniku potřebuje toto rozhodnutí jmenovaného vlastníka, aby regionální týmy produkt ad hoc neforkovaly, a ve státní správě musí respektovat právní a přístupnostní pravidla obsahu, která se liší po jurisdikcích a nejsou volitelná.

6. **K jakým prostředím se skutečně zavazujeme, jak v nich udržíme konzistentní terminologii a jaké důkazy tento seznam řídí?** Přidat jazyk se snadno slíbí a draze udržuje, protože každý potřebuje glosář, stylovou příručku, lidskou revizi závažných řetězců a správné zacházení s množným číslem a rodem, které naivní logika jednotné nebo množné číslo ve většině jazyků dělá špatně. Soupeřícími hledisky jsou dosah a náklady: špatně obsloužený trh nebo obyvatelstvo může být horší než neobsloužený vůbec. Přineste populaci nebo příjmy za každým kandidátským prostředím, pokrytí pravidel množného čísla a formátování, které vaše knihovna pro ně poskytuje, a kdo vlastní jeho glosář. U nadnárodního podniku je hnacím motorem dosažitelný trh a náklady podpory na jazyk, u státu zákonná povinnost jazykového přístupu a rovnost, vyčíslená počtem obyvatel, kteří mohou jednat jen v tomto jazyce.

## Pohled podle sektoru

**Startup.** Udělejte levné architektonické volby hned první den a tam přestaňte: UTF-8 od konce do konce, každý řetězec pro uživatele v katalogu zpráv a data, čísla a měny formátované přes knihovnu znalou prostředí. Když dodáváte v jednom jazyce, téměř nic to nestojí a ušetří přepis, až první velký zákazník bude chtít druhý. Nestavte překladovou pipeline ani nepodporujte prostředí, za která zatím nikdo neplatí; držte dveře otevřené, ne celý dům zařízený.

**Malá firma.** Bez specialisty na internacionalizaci a s napjatým rozpočtem se opřete o funkce i18n, které váš framework už má, a o hostovanou službu správy překladů, místo abyste stavěli pipelines sami. Pro nízkorizikový objemný obsah používejte strojový překlad a za lidský plaťte jen tam, kde by vás chyba stála zákazníka nebo porušila pravidlo, například u právních, bezpečnostních nebo fakturačních textů. K prostředí se zavazujte, jen když konkrétní trh zjevně ospravedlní průběžné náklady překladu a revize.

**Podnik.** Problémem je správa napříč mnoha týmy: sdílená knihovna i18n, pravidla linteru odmítající natvrdo zapsané řetězce, průběžná lokalizační pipeline s překladovou pamětí a glosáři po jazycích a CI pro více prostředí, které zahrnuje zprava doleva i pseudolokalizaci s dlouhým textem. Lokalizaci provozujte jako sdílenou infrastrukturu s jasným vlastníkem, aby skupiny přestaly znovu vymýšlet potrubí nebo se rozjíždět. Měřte jazykové pokrytí, kvalitu lokalizace a dobu do spuštění nového prostředí a portfolio prostředí řiďte podle těchto čísel, místo abyste trhy spouštěli ad hoc.

**Státní správa.** Jazykový přístup je často zákonnou povinností zahrnující úřední jazyky, písma zprava doleva a domorodé či menšinové jazyky, takže transparentnost a rovnost utvářejí každou volbu. Postavte sdílený framework i18n a překladový tok napříč úřady, pro právní a bezpečnostní terminologii vyžadujte lidskou revizi a zveřejňujte glosáře, aby termíny zůstaly konzistentní mezi službami. Zakázky by měly ve smlouvách požadovat podporu národních prostředí, zprava doleva a přístupnosti a populace obsluhovaná v každém jazyce je metrikou, která výdaje ospravedlní veřejnosti.

## Příklady

**Startup.** Malý startup dodávající jen v angličtině přesto udělal hned první den pár levných architektonických voleb: všude UTF-8, každý řetězec pro uživatele vytažený do katalogu zpráv místo zápisu natvrdo a data a měny formátované přes knihovnu znalou prostředí. Dokud měli jeden jazyk, téměř nic to nestálo. O rok později, když jejich největší potenciální zákazník chtěl francouzskou a německou verzi, bylo přidání těchto prostředí hlavně překladovým cvičením předaným dodavateli, ne přepisem, a obchod uzavřeli během týdnů, místo aby ho odložili o čtvrtletí inženýrské práce.

**Podnik.** Globální e-commerce firma internacionalizovala svou platformu včas: všude UTF-8, vyvedené řetězce, formátovací knihovna znalá prostředí a průběžná lokalizační pipeline s překladovou pamětí a glosáři po jazycích. Vstup na nový trh se stal převážně obsahovým cvičením (přeložit, zrevidovat, upravit obraznost) místo inženýrským projektem, takže firma spouštěla v nových prostředích za týdny. Podpora zprava doleva postavená na logických vlastnostech rozvržení znamenala, že arabský a hebrejský trh vyžadovaly jen málo nové práce na UI.

**Státní správa.** Národní vláda ze zákona povinná poskytovat služby v několika úředních jazycích, včetně písma zprava doleva a menšinových jazyků, postavila sdílený framework i18n a překladový tok používaný napříč úřady. Pseudolokalizace v CI zachytila před spuštěním natvrdo zapsané řetězce a ořezávání; sdílený glosář držel právní terminologii konzistentní napříč službami a jazyky. Občané mohou provádět daňové, zdravotní a dávkové transakce ve svém jazyce se správným formátováním dat, čísel a jmen, což splňuje zákon o jazykovém přístupu a zlepšuje rovnost pro mluvčí jiných než většinového jazyka.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratností internacionalizace je přístup na trh a rychlost. Dobře internacionalizovaný produkt vstupuje do nových zemí a jazykových trhů rychle a levně a z každého nového prostředí dělá dodatečné příjmy nebo dosah na občany, ne velký projekt. Kvalita lokalizace pohání konverzi, důvěru a náklady podpory na každém trhu: uživatelé transakce dělají víc a podporu kontaktují méně, když produkt mluví jejich jazykem správně a respektuje jejich zvyklosti.

Z hlediska TCO jsou náklady přijetí inženýrská práce předem na internacionalizaci plus průběžný překlad a pipeline. Cena nepřijetí je drahé dodělávání: rozmotávání natvrdo zapsaných řetězců, skládání, chyb kódování a předpokladů rozvržení v celé kódové bázi, často v termínu daném trhem nebo zákonem. Špatná lokalizace nese i skryté náklady: ztracené prodeje na špatně obsloužených trzích, zátěž podpory z matoucích formátů a právní či reputační škody z chybně přeloženého závažného obsahu. Průběžná lokalizace zabraňuje nákladnému překladovému shonu před spuštěním.

Při přesvědčování vedení rámujte internacionalizaci jako opci na budoucí trhy. Je to skromná investice předem, která dramaticky snižuje náklady i čas každého budoucího vstupu na trh. Pro stát je hnacím motorem zákonná povinnost jazykového přístupu a rovnost, vyčíslená populací obsluhovanou v každém jazyce.

## Antivzory a úskalí

- **Natvrdo zapsané řetězce:** uživatelský text zapečený do kódu, vynucující změny kódu pro každé prostředí.
- **Skládání řetězců:** stavba vět z fragmentů, která rozbíjí gramatiku a slovosled.
- **Předpoklady mimo Unicode:** chyby kódování, [mojibake](https://en.wikipedia.org/wiki/Mojibake) (zkomolený text z nesouladu kódování znaků) a neschopnost vyjádřit písma.
- **Předpoklad délky anglického textu:** rozvržení, která po překladu oříznou nebo překryjí.
- **Ignorování zprava doleva:** fyzické rozvržení vlevo/vpravo, které nelze zrcadlit.
- **Naivní množné číslo:** logika jednotné/množné, která je ve většině jazyků chybná.
- **Formátování slepé k prostředí:** natvrdo zapsané formáty dat, čísel a měn.
- **Překlad bez kontextu:** překladatelé hádají význam a plodí chyby.
- **Dávková lokalizace na poslední chvíli:** shon před spuštěním místo průběžné pipeline.
- **Kulturní hluchota:** obraznost, barvy nebo příklady, které místně urážejí nebo matou.

## Model zralosti

**Úroveň 1: Zahájení.** Jediný jazyk, natvrdo zapsané řetězce, předpoklady mimo Unicode a text skládaný spojováním. Internacionalizace je reaktivní: každé nové prostředí znamená měnit kód a chyby kódování a rozvržení se nacházejí náhodou v produkci.

**Úroveň 2: Rozvoj.** Některé řetězce jsou vyvedené a Unicode se místy používá, ale praxe je mezi týmy nekonzistentní. Lokalizace je ruční, dávkové úsilí před spuštěním a formátování, množné číslo a podpora zprava doleva se mezi týmy řeší různě (nebo vůbec).

**Úroveň 3: Standardizace.** Sdílená architektura i18n a formátovací knihovna znalá prostředí jsou zdokumentovaný, vynucovaný standard v celé organizaci. Externalizaci řetězců kontrolují pravidla linteru, funguje systém správy překladů a průběžná pipeline s glosáři a překladovou pamětí a pseudolokalizace i testování více prostředí (včetně zprava doleva a dlouhého textu) běží v CI.

**Úroveň 4: Řízení.** Lokalizační program se měří a řídí proti základním hodnotám. Týmy sledují jazykové pokrytí, kvalitu a míry vad lokalizace, latenci synchronizace řetězců od commitu po přeložené vydání, vady ořezávání a vykreslení zprava doleva zachycené na vydání, náklady překladu na prostředí a dobu spuštění nového prostředí a na těchto metrikách závisí propuštění vydání a řídí, kde investovat do lidské revize oproti strojovému překladu.

**Úroveň 5: Orchestrace.** Internacionalizace a lokalizace se průběžně zlepšují a integrují napříč organizací. Lokalizace je nepřetržitá, strojový a lidský překlad se volí záměrně podle třídy obsahu a kulturní přizpůsobení je systematické. Organizace přidává, vyřazuje a přehodnocuje prostředí podle důkazů o trhu a rovnosti a nová prostředí se spouštějí rychle a kvalitně bez dodělávání.

## Náměty k diskusi

- Jak brzy by se měl produkt internacionalizovat, je-li mezinárodní poptávka nejistá?
- Kde je strojový překlad přijatelný a kde musejí revidovat lidé?
- Jak udržet konzistentní terminologii napříč mnoha jazyky a týmy?
- Kolik regionálního kulturního přizpůsobení stojí za přidanou údržbu variant?
- Jak upřednostnit a testovat podporu zprava doleva a menšinových jazyků?
- Jak dát překladatelům dost kontextu, aniž by se zpomalila pipeline?

## Hlavní poznatky

- Internacionalizujte architekturu jednou; obsah lokalizujte mnohokrát.
- Všude používejte Unicode, vyveďte všechny řetězce a nikdy neskládejte překlady.
- Počítejte s rozšířením textu, písmy zprava doleva a pravidly množného čísla a formátování podle prostředí.
- Provozujte průběžnou lokalizační pipeline s překladovou pamětí, glosáři a kontextem.
- Brzy pseudolokalizujte v CI, abyste chyby i18n zachytili před skutečným překladem.
- Lokalizace je kulturní, nejen jazyková.
- Včasná internacionalizace je mnohem levnější než dodělávání; pro stát je zákonným požadavkem rovnosti.

## Reference a další četba

- The Unicode Consortium, *The Unicode Standard* and Common Locale Data Repository (CLDR)
- W3C Internationalisation (i18n) Activity, techniques and best practices
- Richard Ishida, W3C internationalisation articles and tutorials
- Bert Esselink, *A Practical Guide to Localisation*
- John Yunker, *Beyond Borders: Web Globalisation Strategies*
- Unicode Technical Standard #35 (locale data markup) and ICU library documentation
- IETF BCP 47 language tags
- Government multilingual service and language-access guidance
- Nielsen Norman Group and W3C articles on RTL, text expansion, and localisation UX
