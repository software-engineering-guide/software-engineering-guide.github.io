# 7.7 Datové modelování a sémantická vrstva

## Přehled a motivace

[Datový model](https://en.wikipedia.org/wiki/Data_model) je rozhodnutí o tom, co vaše data znamenají, učiněné dřív, než rozhodnete, kde budou žít. Pojmenovává věci, na nichž vašemu byznysu záleží, atributy, které je popisují, a vztahy mezi nimi. Úložiště, indexy, formáty souborů a dotazovací enginy přicházejí až potom. Na tomto pořadí záleží, protože význam vašich dat přežije každou technologii, kterou je držíte. Datové sklady se vyměňují, tabulkové formáty se mění a dotazovací enginy přicházejí a odcházejí, ale „zákazník“, „objednávka“ a „aktivní uživatel“ musejí napříč všemi znamenat totéž, po léta.

U malého týmu bývá modelování implicitní. Jeden inženýr drží celé schéma v hlavě a sdílené chápání „tržeb“ přežije, protože se mohou neshodnout jen tři lidé. V měřítku velkých vývojových organizací, podniků a státních úřadů se tato neformálnost zhroutí přesně tak, jak popisuje kapitola 7.1 (datová strategie a správa dat). Desítky týmů staví stovky tabulek, každý se svou představou, co je „relace“ nebo kdy se uživatel počítá jako „aktivní“. Dva dashboardy ukazují za stejný týden dvě různá čísla a porada vedení se promění v hádku, čí dotaz je správný, místo toho, co dělat dál. Špatné modelování se samo neohlásí. Ukáže se o měsíce později jako slaďovací práce, neúspěšné audity a rozhodnutí podle čísel, která nikdo neobhájí.

Tato kapitola je o tom, jak tuto práci dělat záměrně. Zahrnuje konceptuální, logické a fyzické modely; entitně-vztahové modelování; kdy normalizovat a kdy denormalizovat; jak se liší modelování pro transakční a analytické zátěže; dimenzionální modelování s fakty a dimenzemi; a sémantickou vrstvu, která drží jedinou řízenou definici každé obchodní metriky. Odměnou není elegance pro ni samu. Je to, že „aktivní uživatel“ a „tržby“ znamenají všude totéž, takže týmy mohou číslům věřit a díky tomu postupovat rychleji.

*Viz také:* kapitola 3.4 (datová architektura a úložiště), kapitola 7.3 (analytika a business intelligence) a kapitola 11.5 (klíčové ukazatele výkonnosti).

## Klíčové zásady

- Rozhodněte, co data znamenají, dřív než rozhodnete, kde budou žít.
- Modelujte na třech úrovních: konceptuální (byznys), logické (struktura), fyzické (implementace).
- Normalizujte, abyste v transakčních systémech chránili správnost; denormalizujte záměrně kvůli analytické rychlosti.
- Model slaďte se zátěží: transakce a analytika mají opačné potřeby.
- Každá obchodní metrika má právě jednu řízenou definici a ta žije v sémantické vrstvě.
- Sjednocené dimenze umožňují nezávislým týmům bezpečně spojovat a porovnávat data.
- Granularita je návrhové rozhodnutí, které činíte záměrně, ne náhoda dotazu.
- Modely jsou živá aktiva: dobře je pojmenujte, dokumentujte a udržujte schopné vývoje.

## Doporučení

### Modelujte na třech úrovních, popořadě

Postupujte od významu ven. Začněte konceptuálním modelem: entity, na nichž vašemu byznysu záleží, a jejich vztahy, zapsané srozumitelným jazykem, který může zkontrolovat doménový odborník. „Zákazník zadává mnoho objednávek; objednávka obsahuje mnoho položek; každá položka odkazuje na jeden produkt.“ Zatím žádné klíče, typy ani tabulky. Pak postavte logický model, který přidá strukturu: atributy, primární a cizí klíče, kardinality a omezení, stále nezávisle na konkrétní databázi. [Entitně-vztahové modelování](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model) je tu standardní notací a entitně-vztahový diagram je artefakt, který revidujete s inženýry i byznysovými zainteresovanými stranami. Teprve potom vytvořte fyzický model: skutečné tabulky, sloupce, datové typy, indexy, oddíly a rozložení úložiště pro zvolený engine. Přeskočit rovnou k fyzickému návrhu je nejčastější chyba modelování, protože zapeče dnešní technologické volby do rozhodnutí, která by je měla přežít.

### Transakční systémy normalizujte, analytické denormalizujte záměrně

U systémů zaznamenávajících transakce upřednostňujte [normalizaci databází](https://en.wikipedia.org/wiki/Database_normalization). Normální formy odstraňují redundanci, takže každý fakt je uložen jednou, což brání anomáliím při aktualizaci a udržuje zápisy správné, když mnoho uživatelů mění data souběžně. To je správné výchozí nastavení pro [online transakční zpracování](https://en.wikipedia.org/wiki/Online_transaction_processing) (OLTP), kde správnost při souběžných zápisech váží víc než rychlost jediného analytického dotazu. Analytické systémy mají opačné priority. Převážně čtou, prohledávají a agregují obrovské rozsahy a spojování desítek normalizovaných tabulek za běhu dotazu je pomalé a těžko se o něm uvažuje. Tam denormalizujete záměrně a shlukujete související atributy, aby byly dotazy jednodušší a rychlejší. Disciplína spočívá v denormalizaci záměrné, se zdokumentovaným důvodem, ne v tom, že necháte redundanci vplížit se omylem. Kapitola 3.4 (datová architektura a úložiště) popisuje enginy, které oběma vzorům dávají výkon.

### Pro analytiku používejte dimenzionální modelování

Pro analytické zátěže přijměte [dimenzionální modelování](https://en.wikipedia.org/wiki/Dimensional_modeling), přístup popularizovaný Ralphem Kimballem. Svět rozdělíte na fakta a dimenze. Faktová tabulka drží měření obchodního procesu: částku prodeje, délku hovoru, odeslané množství. Dimenzní tabulky drží popisný kontext, podle nějž filtrujete a seskupujete: zákazníka, produkt, prodejnu, datum. Uspořádáte-li jednu faktovou tabulku obklopenou dimenzemi, máte [hvězdicové schéma](https://en.wikipedia.org/wiki/Star_schema), které analytici snadno pochopí a enginy ho rychle dotazují. Normalizujete-li dimenze do podtabulek, dostanete schéma sněhové vločky, které ušetří trochu úložiště za cenu dalších spojení a složitosti; nemáte-li konkrétní důvod, volte hvězdu. Ve velmi velkých, silně regulovaných prostředích, kde převažují auditovatelnost a sledování zdrojů, přístup data vault modeluje huby, linky a satelity, aby agresivně zachytil historii a dohledatelnost, za cenu více tabulek a strmější křivky učení. Většina týmů by měla začít Kimballovými hvězdami a po data vault sáhnout jen tehdy, když to ospravedlní požadavky auditu.

### Zafixujte granularitu a měnící se dimenze řešte výslovně

Než přidáte do faktové tabulky jediný sloupec, stanovte její granularitu: co přesně představuje jeden řádek. „Jeden řádek na položku objednávky.“ „Jeden řádek na uživatele za den.“ Granularita je základem správného modelu, protože každé měřítko a každá dimenze do ní buď zapadá, nebo do tabulky nepatří. Smíšené granularity jsou cesta k dvojímu započítání tržeb. Pak rozhodněte, jak se dimenze v čase mění. Zákazník se přestěhuje do jiného města; přepíšete starou hodnotu, uchováte celou historii, nebo sledujete jen současnou a předchozí hodnotu? To jsou standardní vzory [pomalu se měnící dimenze](https://en.wikipedia.org/wiki/Slowly_changing_dimension) a špatná volba znamená, že historické zprávy potichu přepisují minulost. Granularitu a strategii změn rozhodněte předem, zapište je do dokumentace modelu a při revizi je držte.

### Postavte jednu sémantickou vrstvu jako jedinou definici každé metriky

Toto je doporučení, které splácí celou kapitolu. [Sémantická vrstva](https://en.wikipedia.org/wiki/Semantic_layer) leží mezi fyzickými tabulkami a každým nástrojem, který je spotřebovává, a drží jedinou řízenou definici každé obchodní metriky. „Aktivní uživatel“ je definovaný jednou, jako kód, s přesnou logikou: které události se počítají, v jakém okně a s vyloučením kterých interních účtů. „Tržby“ jsou definované jednou, včetně zacházení s vrácením peněz, slevami a přepočtem měn. Každý dashboard, notebook, zpráva i úloha reverse ETL čte tuto definici, místo aby ji znovu implementovala vlastním dotazem. Když se definice změní, mění se na jednom místě a všichni spotřebitelé se aktualizují společně. Tento mechanismus dělá z řízených definic metrik skutečnost, ne přání, a je přímou realizací toho, co žádá kapitola 11.5 (klíčové ukazatele výkonnosti). S definicemi metrik zacházejte jako s verzovaným kódem s vlastníky, revizí a testy, přesně jak kapitola 7.1 žádá zacházet s daty jako s produktem.

### Zaveďte konvence, pojmenování a dokumentaci

Konzistence je vlastnost. Přijměte konvence pojmenování a vynucujte je: konvenci pro názvy tabulek, konvenci pro klíče, standard pro datumové sloupce, pravidlo, jak označit fakt oproti dimenzi. Rozhodněte jednou, zda používáte jednotné, nebo množné číslo názvů entit, a nikdy je nemíchejte. Každý model dokumentujte tam, kde se lidé dívají: význam každé tabulky, granularitu každého faktu, definici každé metriky a vlastníka každého z nich. Dobré pojmenování a dokumentace umožňují novému analytikovi obsloužit se sám místo vyrušování týmu a auditorovi vystopovat číslo z prezentace představenstva zpět ke zdroji bez komentované prohlídky.

### Udržujte modely schopné vývoje

Váš model se bude měnit, proto navrhujte na změnu. Přidávejte sloupce místo přeúčelování stávajících. Používejte náhradní klíče, aby změna přirozeného klíče ve zdrojovém systému neprošla vlnou celým skladem. Definice metrik verzujte a vyřazujte s upozorněním, místo abyste je potichu měnili pod běžícími dashboardy. Transformace držte ve správě verzí, testované a revidované, aby změna významu „aktivního uživatele“ byla pull request s rozdílem a schvalovatelem, ne tichá úprava v BI nástroji. Model, který nelze bezpečně vyvíjet, se stane modelem, který lidé obcházejí, a stínové definice jsou způsob, jakým umírá jediný zdroj pravdy.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody | Nejlépe sedí |
|---|---|---|---|
| Normalizovaný (3NF) | Správné zápisy, bez redundance, flexibilní | Pomalá analytická spojení, složité dotazy | OLTP a provozní systémy |
| Hvězdicové schéma (Kimball) | Rychlé, intuitivní, vstřícné k analytikům | Trochu redundance, údržba ETL | Většina analytiky a BI |
| Schéma sněhové vločky | Méně úložiště, čistší dimenze | Více spojení, větší složitost | Velké, přísně řízené dimenze |
| Data vault | Plná historie, auditovatelné, agilní načítání | Mnoho tabulek, strmá křivka učení | Silně regulované, auditně náročné |
| Sémantická vrstva nad modely | Jedna definice všude, nezávislost na nástroji | Stavba předem, potřebuje vlastnictví | Organizace s mnoha týmy a nástroji |

Ústředním napětím je rychlost jediného dotazu proti správnosti a flexibilitě v celé krajině. Normalizace chrání správnost a platí za to složitostí dotazů; dimenzionální modely kupují rychlost dotazů a srozumitelnost a platí za ně ETL a trochou řízené redundance. Univerzální vítěz neexistuje, proto model sladíte se zátěží, místo abyste si vybrali oblíbence. Sémantická vrstva řeší druhé napětí, mezi mnoha týmy a mnoha nástroji, tím, že definici metriky činí nezávislou na kterémkoli z nich. Chybou je brát je jako ideologické tábory. Zdravá organizace provozuje normalizované OLTP systémy, z nich napájené dimenzionální analytické modely a nad tím jednu sémantickou vrstvu, a každé dělá práci, v níž je dobré.

## Otázky k diskusi s týmem

1. **Když dva dashboardy ukazují pro tutéž metriku různá čísla, čí definice vyhrává a kde ta definice fyzicky žije?** Tato otázka odhalí, zda skutečně máte jediný zdroj pravdy, nebo si to jen myslíte. Ve většině velkých týmů je poctivou odpovědí, že „aktivní uživatel“ je předefinovaný v tuctu různých dotazů a vítězí ten, kdo na poradě nejhlasitěji argumentuje. Přineste skutečné doklady: vyberte jednu metriku, najděte každé místo, kde se počítá, a porovnejte logiku řádek po řádku. Téměř jistě najdete tiché neshody v oknech, vyloučeních a okrajových případech. Odpověď by měla vést k rozhodnutí postavit sémantickou vrstvu, kde je každá metrika definovaná jednou, jako revidovaný kód, aby otázka přestala být o lidech a začala být o verzovaném artefaktu. Dokud tato definice nemá jediný fyzický domov, je každé slaďování dočasné.

2. **Jaká je granularita vaší nejdůležitější faktové tabulky a umí ji všichni v místnosti vyjádřit stejně?** Granularita je tichý základ, k němuž se většina selhání modelování dá vysledovat. Říká-li polovina týmu „jeden řádek na objednávku“ a druhá „jeden řádek na položku“, máte chybu dvojího započítání, která čeká, až vyplave ve zprávě o tržbách. Přineste skutečnou tabulku a požádejte každého, aby jednou větou popsal jeden řádek. Neshoda zde není komunikační problém k uhlazení; je to vada návrhu k opravě, než se na ní nahromadí další měřítka. Odpověď by měla být zapsaná v dokumentaci modelu a vynucovaná v revizi, protože jakmile analytici staví dotazy na nejednoznačné granularitě, nejednoznačnost se šíří rychleji, než ji stíháte opravovat.

3. **Jak tento model vstřebá změnu a co se stane s loňskými zprávami, když se definice posune?** Každý model čelí měnícím se zdrojovým systémům, obchodním pravidlům a definicím metrik, takže skutečná otázka je, zda je změna řízeným pull requestem, nebo tichou úpravou přepisující historii. Přineste nedávný příklad: metriku se změněnou definicí nebo přejmenovaný zdrojový klíč a vystopujte, co se stalo se stávajícími dashboardy. Byla-li pomalu se měnící dimenze řešena přepisováním, vaše historické zprávy mohly potichu změnit minulé hodnoty, což je vážný problém pro každého, kdo analyzuje trendy nebo dělá regulované výkaznictví. Odpověď by vás měla dotlačit k náhradním klíčům, verzovaným definicím metrik, výslovným strategiím změn a transformacím ve správě verzí s revizí. Model, který nikdo nemůže bezpečně měnit, se stane modelem, který lidé opouštějí.

4. **Které dimenze musejí znamenat totéž ve všech týmech a kdo odpovídá za vlastnictví každé z nich?** Sjednocené dimenze jsou to, co umožňuje marketingu, financím a provozu spojovat data a dostávat srovnatelné odpovědi, ale jen když „zákazník“, „produkt“, „region“ a „datum“ nesou jednu dohodnutou definici místo soukromé kopie v každém týmu. Protilehlým tahem je autonomie: každý tým chce modelovat svůj svět svým tempem a vnucená sdílená dimenze ho krátkodobě zpomaluje, i když se v celé krajině vyplácí. Přineste dvě nebo tři dimenze, které se objevují v nejvíce mezitýmových zprávách, vypište každou existující verzi každé z nich a podívejte se, jak daleko se jejich klíče a atributy skutečně rozcházejí. Ke každé sjednocené dimenzi jmenujte vlastníka, protože sdílená dimenze bez vlastníka do čtvrt roku sklouzne zpět do soukromých kopií. V podnikovém a státním prostředí, kde se číslo jednoho útvaru veřejně porovnává s jiným, je nesjednocená dimenze rozdílem mezi poctivým srovnáním a náhodnou nepravdou, proto brzy rozhodněte, které dimenze se řídí centrálně a které zůstávají místní.

5. **Kde vede hranice mezi vašimi normalizovanými transakčními systémy a denormalizovanými analytickými modely a je každá denormalizace záměrným rozhodnutím?** Sladění modelu se zátěží je jádrová disciplína, a přesto právě na hranici se rozmazává: analytik denormalizuje tabulku skladu kvůli rychlosti, inženýr ze zvyku normalizuje reportovací tabulku a nikdo nezapsal, ke které straně která volba patří. Napětím je rychlost jediného dotazu proti správnosti a flexibilitě všeho a rozumní lidé se přiklánějí různě podle toho, zda vlastní zápisy, nebo čtení. Přineste nejpomalejší analytický dotaz a nejvytíženější transakční tabulku a u každého redundantního sloupce se zeptejte, zda byla jeho redundance zvolena se zdokumentovaným důvodem, nebo se vplížila omylem. Cílem je psané pravidlo, kdy je denormalizace dovolena a kdo ji schvaluje, ne soutěž o čistotu. U velkých nebo regulovaných organizací tato hranice také rozhoduje, kde se duplikují osobní údaje, takže nezdokumentovaná denormalizace je jak výkonnostní otázka, tak expozice správy dat, kterou bude jednou muset někdo vysvětlovat auditorovi.

6. **Máte sémantickou vrstvu postavit, nebo koupit, a kdo odpovídá za to, že po jejím vzniku zůstane každá definice metriky aktuální?** Sémantická vrstva dodá jediný zdroj pravdy, jen když ji někdo vlastní a udržuje, takže na volbě nástroje záleží méně než na odpovědi, kdo reviduje změnu významu „tržeb“ a kdo odpovídá, když definice zastará. Protilehlá hlediska jsou skutečná: stavba dává kontrolu a sedí do vašeho zásobníku, ale přidává inženýrské břemeno, zatímco koupě nástroje pro metriky je rychlejší, ale nese riziko uzamčení a definičního jazyka, který plně neovládáte. Přineste hrst metrik s nejvyššími sázkami, nástroje, které je dnes spotřebovávají, a poctivé zhodnocení, zda dnes definice někdo vlastní, nebo jen existují. Rozhodněte předem, zda definice žijí jako verzovaný kód se jmenovanými vlastníky a testy, protože sémantická vrstva, kterou nikdo neudržuje, zpráchniví do stejně rozptýlených definic, které měla nahradit. V podnikovém a státním výkaznictví, kde musí být metrika na veřejném dashboardu dohledatelná ke zdokumentované a revidované definici, je to vlastnictví a schopnost doložit původ čísla tím, co sémantickou vrstvu mění z pohodlí v auditovatelnou kontrolu.

## Pohled podle sektoru

**Startup.** Modelování počkat může, definice ne. Se dvěma inženýry a bez rezervy na stavbu skladu dejte malou sémantickou vrstvu do transformačního nástroje a definujte dvě nebo tři metriky, které představenstvo skutečně sleduje, „aktivního uživatele“ a „tržby“, jednou jako testovaný kód. Data vault a propracovaná dimenzionální schémata přeskočte; tenká hvězda a hrst řízených definic vám koupí konzistentní čísla, aniž by zpomalily dodávání. Odměnou je, že příprava na představenstvo přestane být hádkou, čí dotaz je správný.

**Malá firma.** Nemáte datového modeláře ani rozpočet na metrickou platformu, proto se opřete o definice vestavěné v nástrojích, které už provozujete, a těch pár, na kterých záleží, zapište do jednoho sdíleného dokumentu, který všichni čtou. Upřednostněte nákup analytiky vestavěné v současném softwaru před stavbou skladu, který neobsadíte. Kde modelujete, držte to jednoduché a pojmenovávejte důsledně, protože člověk, který to bude udržovat příští rok, si možná nevzpomene, proč „zákazník“ znamenal dvě věci. Konzistence je levnější než slaďování.

**Podnik.** Problémem je, že mnoho týmů a nástrojů sklouzává do soukromých definic, proto investujte do sjednocených dimenzí, jedné řízené sémantické vrstvy a definic metrik vedených jako verzovaný kód s vlastníky a revizí. Standardizujte pojmenování, deklarace granularity a strategie pomalu se měnících dimenzí v celé krajině, aby číslo v jednom nástroji odpovídalo témuž číslu v jiném. Se sémantickou vrstvou zacházejte jako s produktem s roadmapou a vlastnickým týmem a měřte, kolik času slaďování odstraňuje. Návratností jsou důvěryhodná čísla napříč firmou a audity, které lze čistě vystopovat od prezentace představenstva ke zdroji.

**Státní správa.** Práci utváří transparentnost a srovnatelnost mezi úřady: kanonická referenční data pro geografii a demografii, řízené definice jádrových ukazatelů a zveřejněná metodika s verzovanými vydáními, aby veřejnost mohla vystopovat jakékoli číslo ke zdokumentované definici. Pravidla zadávání zakázek mohou vyžadovat, aby modely a definice zůstaly přenositelné a nezávislé na dodavateli, proto se vyhněte sémantické vrstvě uzamčené v jednom proprietárním nástroji. Jednotlivým úřadům nechte volnost modelovat provozní data, pokud u všeho, co se vykazuje celostátně, dodržují sdílené dimenze. Zveřejněný ukazatel, který nelze vystopovat k verzované definici, je selháním odpovědnosti stejně jako selháním dat.

## Příklady

**Startup.** Firma po investičním kole série A měla tři definice „aktivního uživatele“ na třech místech: v nástroji produktové analytiky, ve finanční tabulce a v prezentaci pro investory. Čísla se nikdy neshodovala a každá příprava na představenstvo se měnila ve zmatek. Dva inženýři zavedli v transformačním nástroji malou sémantickou vrstvu a „aktivního uživatele“ a „měsíční opakované tržby“ definovali jednou jako testovaný kód s přesnými okny a vyloučeními. Každý dashboard teď tyto definice čte. Hádky při přípravě na představenstvo zmizely a zaučení nového analytika se z týdne kmenových znalostí zkrátilo na přečtení jednoho zdokumentovaného modelu. To přímo souvisí s disciplínou z kapitoly 7.4 (produktová analytika a experimentování), kde stabilní definice „aktivního“ dělá výsledky experimentů srovnatelnými.

**Podnik.** Globální maloobchodník provozoval pět nástrojů business intelligence napříč marketingem, financemi, dodavatelským řetězcem, nákupem zboží a prodejnami a každý si „hrubou marži“ vymyslel trochu jinak. Postavili jednu sémantickou vrstvu nad skladem v Kimballově stylu se sjednocenými dimenzemi, takže „produkt“, „prodejna“ a „datum“ znamenaly totéž v každé faktové tabulce i nástroji. Každá metrika byla definovaná jednou a spotřebovávaná všude. Slaďovací porady, které dřív spolykaly dny za čtvrtletí, většinou zmizely, a když finance změnily, jak vratky ovlivňují marži, změna se rozšířila do všech pěti nástrojů najednou. Sjednocené dimenze byly to, co umožnilo nezávislým týmům spojovat data s důvěrou místo podezření.

**Státní správa.** Národní vláda potřebovala srovnatelné výkaznictví napříč úřady zdravotnictví, práce a školství, z nichž každý historicky definoval „domácnost“, „region“ a „zaměstnanost“ po svém. Meziúřadový orgán zavedl sdílená referenční data a standardní definice: kanonické dimenzní tabulky pro geografii a demografii a řízené definice jádrových ukazatelů, zveřejněné s metodikou a verzovanými vydáními. Jednotlivé úřady modelují vlastní provozní data, ale u všeho, co se vykazuje celostátně, dodržují sdílené dimenze a definice. Výsledkem je, že číslo jednoho úřadu lze poctivě porovnat s jiným a veřejnost může vystopovat každý zveřejněný ukazatel ke zdokumentované definici, což podporuje povinnosti transparentnosti z kapitoly 7.1.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost dobrého modelování a sémantické vrstvy je většinou získaný čas a zamezené chyby. V mnoha organizacích tráví analytici většinu času hledáním dat, slaďováním konfliktních čísel a přestavbou definic, které už jiní napsali. Jediná řízená definice každé metriky mění tuto opakovanou práci v jednorázovou investici. Odstraňuje také celou kategorii drahých selhání: chybné číslo v prezentaci představenstva, mylně vykázaný údaj, který spustí auditní zjištění, čtvrtletní slaďovací projekt, který existuje jen proto, že dva týmy definovaly „tržby“ jinak. Když definice žije na jednom revidovaném místě, tato selhání většinou přestanou.

Náklady jsou skutečné a stojí za pojmenování. Předem investujete do konceptuálního a logického modelování, do stavby a naplnění sémantické vrstvy a do průběžného vlastnictví, které udržuje definice aktuální. Celkové náklady vlastnictví (TCO) zahrnují nástroje, čas modelování a analytického inženýrství a správu, která brání modelu v driftu. Zvažte to proti ceně nedělání, která je větší, ale skrytá: projevuje se jako zdvojené pipelines, analytici jako lidské slaďovací stroje a vedení činící sebejistá rozhodnutí podle čísel, která nikdo neobhájí. Argument vedení předložte v jejich jazyce. Jediná důvěryhodná definice každé metriky jim umožňuje porovnávat napříč firmou, věřit dashboardům a odpovídat regulátorům bez požárního poplachu. Začněte tam, kde je slaďovací bolest největší, těch pár metrik definujte jednou a získaný čas ať financuje zbytek.

## Antivzory a úskalí

- Skok rovnou k fyzickým tabulkám, který zapeče dnešní technologii do rozhodnutí, která by ji měla přežít.
- Nezávislé definování téže metriky v každém dashboardu, takže se žádná dvě čísla neshodují.
- Nevyslovená granularita a následné objevení dvojího započítání měřítek ve zprávě o tržbách.
- Denormalizace analytických tabulek omylem místo zdokumentovaným rozhodnutím.
- Normalizace analytického skladu, až je každý dotaz spojením dvanácti tabulek, kterému nikdo nerozumí.
- Řešení pomalu se měnících dimenzí přepisováním, takže historické zprávy potichu přepisují minulost.
- Přirozené klíče všude, takže změna klíče ve zdrojovém systému projde vlnou celým skladem.
- Stavba sémantické vrstvy bez vlastníka, takže definice driftují a důvěra se rozpadá.
- Považovat model za hotový při spuštění místo za živé aktivum, které musí zůstat schopné vývoje.

## Model zralosti

- **Úroveň 1, Zahájení:** Modelování je implicitní a reaktivní. Tabulky navrhuje od fyzické vrstvy ten, kdo je potřebuje. Metriky se předefinovávají v každé zprávě a čísla se běžně střetávají. Granularita není zdokumentovaná a definice nikdo nevlastní.
- **Úroveň 2, Rozvoj:** Některé analytické tabulky následují dimenzionální vzor a pár klíčových metrik má psané definice, ale žijí ve wiki a nevynucují se. Konvence pojmenování existují na papíře. Praxe se liší tým od týmu a slaďování je stále časté a ruční.
- **Úroveň 3, Standardizace:** Konceptuální, logické a fyzické modely jsou oddělené a revidované. Sémantická vrstva definuje jádrové metriky jednou, jako verzovaný kód s vlastníky. Sjednocené dimenze umožňují týmům bezpečně spojovat. Granularita a strategie pomalu se měnících dimenzí jsou zdokumentované a vynucované v revizi v celé organizaci.
- **Úroveň 4, Řízení:** Krajina modelů se měří proti základním hodnotám. Sledujete pokrytí definic metrik (podíl vykazovaných metrik obsluhovaných sémantickou vrstvou), počet duplicitních nebo stínových definic stále v provozu, hodiny slaďování za čtvrtletí a míru vad granularity a dohledatelnosti zachycených v revizi oproti produkci. Změny definic procházejí revidovanými pull requesty s testy a čerstvost, úspěšnost testů a drift se hlídají na dashboardech. Když se metrika rozejde nebo dimenze přestane být sjednocená, měření to vynese dřív než porada představenstva.
- **Úroveň 5, Orchestrace:** Každá důležitá metrika má jednu řízenou definici spotřebovávanou všemi nástroji a týmy a sémantická vrstva je integrovaná s analytikou, experimentováním a regulovaným výkaznictvím. Modely jsou návrhem schopné vývoje a průběžně zdokonalované; definicím se věří v celé organizaci; slaďovací práce z velké části zmizela. Organizace rutinně vyřazuje, přehodnocuje a sjednocuje nové dimenze, jak se mění byznys, a krajinu modelů vyvažuje jako adaptivní aktivum.

## Náměty k diskusi

1. Vyberte tři nejdůležitější metriky. Kolik různých definic každé z nich dnes existuje napříč nástroji a co by stálo je zhroutit do jedné?
2. Kde nevyslovená granularita způsobila skutečnou chybu ve výkaznictví a jak dlouho trvalo ji zachytit?
3. Které z vašich dimenzí by se měly mezi týmy sjednotit jako první a kdo je vlastní?
4. Jsou vaše definice metrik ve správě verzí s revizí, nebo je lze potichu upravit uvnitř BI nástroje?
5. Kdy vám pomalu se měnící dimenze naposledy přepsala historii, aniž by si toho někdo všiml, a jak byste to příště zachytili?
6. Kdybyste zítra vyměnili engine skladu, kolik z významu vašeho modelu by přesun přežilo?

## Hlavní poznatky

- Datové modelování je rozhodování o tom, co data znamenají, a tento význam přežije každou technologii úložiště, kterou zvolíte.
- Modelujte na třech úrovních popořadě: konceptuální, pak logické, pak fyzické.
- Transakční systémy normalizujte kvůli správnosti; analytické denormalizujte záměrně kvůli rychlosti.
- Pro analytiku používejte dimenzionální modelování s fakty, dimenzemi a stanovenou granularitou.
- Postavte jednu sémantickou vrstvu, aby měla každá obchodní metrika všude jedinou řízenou definici.
- Sjednocené dimenze umožňují nezávislým týmům s jistotou spojovat a porovnávat data.
- Dobře pojmenovávejte, dokumentujte, používejte náhradní klíče a definice verzujte, aby model zůstal schopný vývoje.

## Reference a další četba

- Ralph Kimball and Margy Ross, *The Data Warehouse Toolkit: The Definitive Guide to Dimensional Modelling*.
- Bill Inmon, *Building the Data Warehouse*.
- Dan Linstedt and Michael Olschimke, *Building a Scalable Data Warehouse with Data Vault 2.0*.
- Peter Chen, "The Entity-Relationship Model: Toward a Unified View of Data," ACM Transactions on Database Systems.
- E. F. Codd, "A Relational Model of Data for Large Shared Data Banks," Communications of the ACM.
- C. J. Date, *An Introduction to Database Systems*.
- Lars Rönnbäck and colleagues, writings on anchor modelling.
- DAMA International, *DAMA-DMBOK: Data Management Body of Knowledge*.
