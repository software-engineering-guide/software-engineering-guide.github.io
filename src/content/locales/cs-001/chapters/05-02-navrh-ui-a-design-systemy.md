# 5.2 Návrh UI a design systémy

## Přehled a motivace

[Návrh uživatelského rozhraní (UI)](https://en.wikipedia.org/wiki/User_interface_design) je řemeslo utváření toho, co lidé vidí a čeho se dotýkají: rozvržení, [typografie](https://en.wikipedia.org/wiki/Typography), barev, mezer, ovládacích prvků a stavů. [Design systém](https://en.wikipedia.org/wiki/Design_system) toto řemeslo promění ve sdílený, znovu použitelný a řízený zdroj: zdokumentovanou sadu zásad, komponent, vzorů a tokenů, z níž čerpá každý tým, takže celý produkt vypadá a chová se jako jeden. Návrh UI rozhoduje, jak má vypadat jedna obrazovka. Design systém rozhoduje, jak deset tisíc obrazovek napříč mnoha týmy zůstane soudržných.

Pro velkou organizaci je design systém investicí s největší pákou do kvality UI a rychlosti dodávek. Bez něj si každý tým znovu vymýšlí tlačítka, formuláře, modální okna a zacházení s chybami, každé trochu jinak, každé udržované zvlášť a každé zvlášť rozbité. Uživatelé za to platí zmatkem a nedůvěrou; firma zdvojeným úsilím a nerovnou kvalitou. Design systém mění jednorázová návrhová rozhodnutí ve znovu použitelný kapitál: vyřešte [přístupnost](https://en.wikipedia.org/wiki/Accessibility), [responzivitu](https://en.wikipedia.org/wiki/Responsive_web_design) a značku jednou v komponentě a výsledek zdědí každý tým.

Podnik a stát přidávají dva specifické tlaky. Zaprvé měřítko: stovky aplikací, mnoho postavených dodavateli nebo získaných fúzemi, musejí působit jako jedna organizace. Zadruhé dlouhověkost a změna: značky se obnovují, úřady se reorganizují a jedna platforma může z jediné kódové báze muset obsloužit několik značek nebo podřízených úřadů. Dobře navržený design systém se správnými tématy a tokenizací dělá z těchto zásadních změn zvládnutelný úkol místo katastrofy.

## Klíčové zásady

- Konzistence snižuje [kognitivní zátěž](https://en.wikipedia.org/wiki/Cognitive_load); tlačítko by mělo vypadat a chovat se všude stejně.
- Návrhová rozhodnutí jsou zdroje: zachyťte je jednou jako znovu použitelné komponenty a tokeny.
- Tokeny jsou zdrojem pravdy pro vizuální rozhodnutí; komponenty tokeny konzumují, nikdy natvrdo zapsané hodnoty.
- Přístupnost a responzivita jsou zabudované v komponentách, ne přišroubované obrazovka po obrazovce.
- Design systém je produkt s uživateli (vývojáři a designéry), ne jednorázový výstup.
- Vizuální hierarchie vede pozornost: typ, barva a prostor mají udělat důležitost zřejmou.
- Správa drží systém soudržný; přispívání ho drží naživu.

## Doporučení

### Strukturujte systém ve vrstvách: tokeny, komponenty, vzory

Návrhové tokeny jsou pojmenované, na platformě nezávislé hodnoty pro barvu, mezery, typografii, poloměr, výšku a pohyb: atomická rozhodnutí. Stavte je v úrovních: primitivní paletu (surové hodnoty), sémantické tokeny (`color-action-primary`, `space-inset-md`), které nesou význam, a tokeny na úrovni komponent tam, kde je potřebujete. Komponenty konzumují sémantické tokeny, takže jediná změna se rozšíří všude. Nad komponentami leží vzory: osvědčené kompozice jako datová tabulka, vícekrokový formulář nebo prázdný stav. Všechny tři vrstvy dokumentujte na jednom místě s živými příklady a pokyny k použití.

### Zvládněte vizuální základy

Zaveďte typografickou škálu s jasnou hierarchií a štědrým řádkováním pro čitelnost a držte se omezené sady velikostí a řezů. Barvu definujte jako systém s dostatečným kontrastem pro přístupnost (viz kapitola o přístupnosti) a sémantickými rolemi, ne jako surové odstíny rozházené po UI. Používejte škálu mezer a mřížku rozvržení, aby zarovnání a rytmus zůstaly konzistentní bez hádání obrazovku po obrazovce. Vizuální hierarchie by měla na první pohled ukázat hlavní akci a nejdůležitější informaci.

### Navrhujte responzivně a nejprve pro mobil

Navrhujte nejprve pro nejmenší rozumný výřez a pak vylepšujte pro větší obrazovky. Nutí vás to upřednostnit podstatný obsah a ovládací prvky. Používejte pružná rozvržení a relativní jednotky, aby se rozhraní přizpůsobovala jakékoli obrazovce, místo aby přeskakovala mezi několika pevnými zlomy. Dotykové cíle udělejte dost velké a zajistěte, že interakce fungují dotykem, myší i klávesnicí. Zejména ve státní správě počítejte s tím, že smysluplná část uživatelů je na malých, starých nebo levných zařízeních.

### Z předávání návrhu vývoji a parity udělejte prvořadou starost

Design systém se vyplatí, jen když dodané UI odpovídá zamýšlenému návrhu a odpovídá mu i dál. Usilujte o jediný zdroj pravdy: tokeny exportované z návrhového nástroje tečou přímo do kódu, takže se designéři i inženýři odkazují na stejné hodnoty. Poskytněte knihovnu kódovaných komponent, kterou inženýři skutečně použijí, se stejnými názvy a vlastnostmi jako komponenty v návrhu. K zachycení odklonu používejte vizuální regresní testování (automatické porovnání vykresleného UI se schválenými referenčními snímky) a kontroly revize návrhu. A „paritu návrhu a kódu“ měřte jako výslovnou metriku zdraví: podíl UI postaveného ze systémových komponent oproti jednorázovému kódu.

### Podporujte témata a white-labelling v podnikovém měřítku

Pokud je jakákoli šance, že budete potřebovat více značek, navrhujte architekturu pro ně od začátku. Protože komponenty konzumují sémantické tokeny, je téma jen jiná sada hodnot tokenů, takže obnova značky nebo nová dceřiná značka je změna dat, ne přepis kódu. Stejným mechanismem podporujte světlé a tmavé téma, režimy s vysokým kontrastem a značení podle nájemce. Logiku specifickou pro značku držte mimo komponenty a přesuňte ji do sad tokenů a konfigurace.

### Řiďte systém jako produkt

Dejte design systému vyhrazený tým, roadmapu, verzování, seznam změn a kanál podpory. Popište, jak týmy přispívají novými komponentami a jak se revidují a povyšují. Vyvažte centrální kontrolu (k zachování soudržnosti a přístupnosti) s modelem přispívání (aby se systém vyvíjel podle skutečných potřeb, ne se stal úzkým hrdlem). Vyřazování a migrace komunikujte jasně a konzumujícím týmům dejte dost času předem.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| Postavit design systém | Konzistence, rychlost, přístupnost jednou, snazší obnova značky | Náklady předem i průběžné, potřebuje vyhrazený tým |
| Přijmout hotový systém | Rychlý start, ověřené vzory | Obecný vzhled, hůře se hodí jedinečné značce a potřebám |
| Přísná centrální správa | Soudržnost, kvalita, zaručená přístupnost | Může tvořit úzké hrdlo, působí byrokraticky |
| Otevřený model přispívání | Vyvíjí se podle skutečných potřeb, sdílené vlastnictví | Riziko odklonu a nekonzistence bez revize |
| Silná tokenizace a témata | Levné obnovy značky a podpora více značek | Víc abstrakce, strmější učení |

Design systémy vyměňují náklady předem a správy za dlouhodobou konzistenci a rychlost. U malého produktu s jedním týmem se režie nemusí vyplatit. U velké organizace s mnoha týmy a dlouhověkými produkty není otázkou, zda systém mít, ale kolik do něj investovat a jak ho řídit. Nejčastější lítostí je nedostatečná investice do správy a nástrojů parity: systém existuje na papíře, ale týmy se od něj potichu odklánějí.

## Otázky k diskusi s týmem

1. **Jak je rozvrstvena naše architektura tokenů a je komponentám zakázáno používat natvrdo zapsané hodnoty?** Celý výnos design systému (levné obnovy značky, témata pro více značek, přístupnost vyřešená jednou) závisí na tom, že komponenty konzumují sémantické tokeny jako `color-action-primary`, ne surové odstíny a hodnoty v pixelech rozházené po kódu. Rozhodněte o úrovních nyní: primitivní paletu, sémantické tokeny nesoucí význam a tokeny na úrovni komponent jen tam, kde je skutečně potřebujete. Přílišná abstrakce je skutečné riziko, proto se dohodněte, kolik vrstev je příliš a jak vývojář rychle najde správný token. Jako důkaz odklonu přineste vyhledávání natvrdo zapsaných barev a mezer v kódové bázi. Je-li logika značky zapečená v komponentách, stane se obnova značky přepisem kódu místo změny konfigurace, a právě této katastrofě má tokenizace zabránit.

2. **Jak měříme a hájíme paritu návrhu a kódu a jaké nástroje zachytí odklon automaticky?** Design systém existující jen jako návrhový soubor je arch samolepek: inženýři stejně vše staví znovu a dodané UI se pomalu vzdaluje od záměru. Dohodněte se na výslovné metrice parity (podíl UI postaveného ze systémových komponent oproti jednorázovému kódu) a zapojte do CI vizuální regresní testování, aby se vykreslené obrazovky porovnávaly se schválenými referencemi. V podnikovém a státním měřítku na tom záleží, protože stovky aplikací, mnoho postavených dodavateli nebo zděděných fúzemi, musejí působit jako jedna organizace. Přineste současné číslo parity a seznam nejčastěji zakázkově stavěných komponent, které týmy stále přestavují. Nevlastní-li metriku ani regresní sadu nikdo, odklon už potichu vyhrává.

3. **Jak řídíme přispívání, vyřazování a migraci, aby systém ani netvořil úzké hrdlo, ani se netříštil?** Přísná centrální kontrola zaručuje soudržnost a přístupnost, ale může z týmu design systému udělat hrdlo, které týmy obcházejí; otevřené přispívání drží systém naživu, ale riskuje rozbíhavé varianty bez revize. Rozhodněte o cestě příspěvku: jak tým navrhuje novou komponentu, kdo ji reviduje a jak se povyšuje. Stejně tak se dohodněte, jak komunikujete rozbíjející změny, protože vyřazování bez podpory migrace a předstihu způsobí, že konzumující týmy uváznou nebo se odštěpí. Přineste příklady komponent, které týmy postavily mimo systém, a ptejte se, proč nepřispěly zpět. Odpověď obvykle prozradí, zda je vaše správa službou, nebo překážkou.

4. **Jak zaručíme, že se přístupnost vyřeší jednou uvnitř komponent, a co zabrání týmu dodat nepřístupnou jednorázovku?** Nejsilnějším argumentem pro design systém je, že kontrast barev, stavy fokusu, ovládání klávesnicí a sémantika pro čtečky se vyřeší jednou a všude se zdědí, ale tento slib se zhroutí ve chvíli, kdy si týmy ručně vyrábějí vlastní ovládací prvky. U velké organizace právě zde leží největší právní a reputační riziko, protože jediný nepřístupný platební formulář nebo výběr data může zablokovat skutečné uživatele a vyvolat stížnosti ve všech produktech, které ho okopírovaly. Zvažte centrální vynucování (přístupné komponenty plus linter nebo revizní brána odmítající surové značkování) proti autonomii týmů a rozhodněte, kudy vede tvrdá hranice. Přineste výsledky auditu přístupnosti, seznam komponent s jejich stavem shody a počet zakázkových ovládacích prvků, které týmy přestavěly mimo systém. V podnikovém a státním prostředí to není příjemnost: povinnosti jako WCAG, Section 508 a EN 301 549 dělají ze shody požadavek zakázek a auditu, takže knihovna komponent se zdokumentovanou shodou je sama aktivem souladu.

5. **Kolik značek, nájemců a témat musí tento systém obsloužit a navrhli jsme pro to vrstvu tokenů nyní, místo abychom to dodělávali později?** Témata jsou levná, když jste s nimi počítali, a krutá, když ne, protože nikdy nepředvídaná značka nebo nájemce vynutí logiku značky zpět do komponent a zmaří smysl tokenizace. Pro velký tým toto rozhodnutí utváří roky práce: platforma, která musí obsloužit několik značek, světlé a tmavé téma, režim vysokého kontrastu a značení podle nájemce, potřebuje vrstvu sémantických tokenů dost čistou, aby bylo téma jen jiná sada hodnot. Vyvažte tuto pružnost proti přílišné abstrakci, protože strom tokenů, v němž se nikdo nevyzná, je vlastní selhání. Přineste roadmapu značek a nájemců, které umíte předvídat, počet témat dnes ve hře a komponenty, které už prosakují logiku značky. V podnikovém a státním kontextu fúze, akvizice a reorganizace úřadů běžně přidávají značky, které jste neplánovali, takže navrhovat od začátku pro více značek je rozdílem mezi změnou dat a víceletým přepisem.

6. **Jak budeme migrovat starší a dodavateli postavené aplikace na systém a jak je tým design systému financován, aby přežil příští rozpočtový cyklus?** Design systém přináší výnos jen tehdy, když ho skutečné produkty přijmou, a přitom nejhůře se převádějí staré a outsourcované aplikace, které ho potřebují nejvíc, a tým udržující systém bývá prvním škrtem, když se rozpočty utahují. U velké organizace se musíte rozhodnout mezi migrací velkým třeskem a postupnou a jak přimět dodavatele stavět na vašich komponentách místo kolem nich. Přineste inventář aplikací s jejich současným skóre parity, odhad migračního úsilí na aplikaci a smluvní páky, které nad dodavateli máte. V podnikovém a státním prostředí zapište shodu s design systémem do podmínek zakázek, aby nová práce dodavatelů ve výchozím stavu přistávala na systému, a udržující tým financujte jako trvalou sdílenou infrastrukturu, protože systém, který ztratí správce při reorganizaci, se do roka sesune zpět do roztříštěnosti.

## Pohled podle sektoru

**Startup.** Se dvěma či třemi inženýry a bez rezervy řízený systém nestavte. Věnujte den či dva definici malé sady sémantických tokenů pro barvu, mezery a typ a tuctu sdílených komponent, vše v jednom souboru, na který odkazuje celý tým. V těžkých částech se opřete o hotovou knihovnu primitiv a nic nezapisujte natvrdo, aby vaše první skutečná obnova značky byla změnou tokenu, ne přepisem.

**Malá firma.** Bez vyhrazeného designéra a s napjatým rozpočtem kupujte, nestavte: přijměte ověřenou knihovnu komponent nebo sadu UI a lehce ji laďte na svou značku. Vaším cílem je konzistentní, přístupný produkt bez obsazování týmu design systému, proto dávejte přednost systému, který dodává přístupnost a responzivitu už v krabici. Odolejte pokušení ho forknout, protože upravená kopie, kterou neudržíte, se stane závazkem ve chvíli, kdy se původní projekt posune.

**Podnik.** Problémem je soudržnost napříč mnoha týmy a dlouhověkými produkty, proto s design systémem zacházejte jako s řízenou sdílenou infrastrukturou s vyhrazeným týmem, verzováním a roadmapou. Paritu návrhu a kódu sledujte jako skutečnou metriku, do CI zapojte vizuální regresní testování a vrstvu tokenů od začátku navrhněte pro více značek a témat. Náklady správy a migrace rozpočtujte výslovně a přijetí řiďte jako portfolio, místo abyste předpokládali, že se týmy na systém samy sesunou.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí každou volbu. Shoda přístupnosti se standardy jako WCAG, Section 508 a EN 301 549 je zákonným požadavkem, ne preferencí, takže se knihovna komponent se zdokumentovanou shodou stává aktivem souladu. Upřednostňujte nebo rozšiřujte sdílený veřejný design systém, aby občané potkávali stejné vzory napříč službami, použití design systému zapište do smluv s dodavateli a své komponenty i pokyny zveřejněte otevřeně, aby je úřady a jejich dodavatelé mohli přijmout a být jimi vázáni.

## Příklady

**Startup.** Dvoučlenný inženýrský startup stále přestavoval tlačítka a pole formulářů na každé nové obrazovce trochu jinak a produkt začínal vypadat slátaně. Místo těžkého systému strávili dva dny definováním malé sady sémantických návrhových tokenů pro barvu, mezery a typ plus asi tuctu sdílených komponent, vše v jednom souboru, na který odkazoval celý tým. Protože nic nebylo natvrdo, když jejich první přijatý člověk se smyslem pro design navrhl čistší paletu, byla obnova změnou tokenu, která za odpoledne dopadla na celou aplikaci, místo dřiny obrazovku po obrazovce.

**Podnik.** Globální softwarová firma s desítkami produktových týmů postavila tokenizovaný design systém se sdílenou knihovnou kódovaných komponent. Sémantické tokeny jim umožnily během týdnů dodat plnou obnovu značky ve všech produktech místo víceleté dřiny po týmech, protože šlo o novou sadu tokenů, ne tisíce natvrdo zapsaných úprav barev. Parita návrhu a kódu, sledovaná jako metrika na dashboardu, rostla, jak týmy nahrazovaly zakázkové komponenty, čímž se snížila zdvojená údržba UI.

**Státní správa.** Národní vláda vytvořila společný design systém pro veřejné služby (sdílené komponenty, vzory a zabudovanou přístupnost) povinný napříč úřady. Občan přecházející mezi daňovou, zdravotní a licenční službou potkává stejnou hlavičku, formulářové prvky a vzory chyb, což buduje důvěru a zkracuje učení. Úřady a jejich dodavatelé dodávají rychleji a přístupněji, protože těžké problémy jsou vyřešené centrálně, a vláda může pokyny nebo opravy přístupnosti aktualizovat jednou a nechat je rozšířit všude.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost design systému pochází z odstranění zdvojení a zrychlení dodávek. Místo aby každý tým navrhoval a stavěl stejné komponenty, skládá ze sdílené knihovny, což měřitelně zrychluje dodávky a uvolňuje designéry a inženýry na práci specifickou pro produkt. Přístupnost a responzivita, jednou vyřešené v komponentách, vám ušetří náklady nápravy v každém projektu. Obnovy značky a témata, které dřív trvaly roky, teď trvají týdny.

Z hlediska TCO jsou náklady přijetí vyhrazený tým, nástroje a úsilí migrovat stávající produkty na systém. Cena nepřijetí se platí průběžně: zdvojené stavění a údržba napříč týmy, nekonzistentní a nepřístupná UI, která vytvářejí podporu a právní riziko, a pomalé, drahé obnovy značky. Protože je zdvojení rozprostřeno po rozpočtech mnoha týmů, snadno se přehlédne: design systém tuto skrytou cenu zviditelní a zachytí na jednom místě.

Při přesvědčování vedení vyčíslete zdvojenou práci na komponentách napříč týmy, zkrácení doby uvedení díky skládání a náklady i trvání poslední obnovy značky oproti tomu, co by umožnil tokenizovaný systém. Systém rámujte jako sdílenou infrastrukturu s měřitelnou metrikou přijetí (procento parity), aby se jeho hodnota dala sledovat v čase, ne jen tvrdit.

## Antivzory a úskalí

- **Design systém jako arch samolepek:** statický návrhový soubor bez kódovaných komponent, takže inženýři stejně vše staví znovu.
- **Natvrdo zapsané hodnoty všude:** barvy a mezery rozházené po kódu, které znemožňují témata a obnovy značky.
- **Žádná správa:** systém se tříští, jak týmy přidávají rozbíhavé varianty; konzistence eroduje.
- **Správa bez přispívání:** centrální tým se stane úzkým hrdlem a týmy ho obcházejí.
- **Ignorování parity:** kódované UI se odklání od návrhového záměru a mezeru nikdo neměří.
- **Přílišná abstrakce:** tolik tokenů a vrstev, že nikdo nenajde ani nepoužije ten správný.
- **Logika značky zapečená v komponentách:** z více značek a témat dělá přepis kódu místo změny konfigurace.
- **Rozbíjející změny bez podpory migrace:** konzumující týmy uváznou nebo systém forknou.

## Model zralosti

**Úroveň 1: Zahájení.** Každý tým si ad hoc a reaktivně staví vlastní UI. Žádné sdílené komponenty, nekonzistentní vzhled a chování, barvy a mezery natvrdo po obrazovkách. Každá obnova značky je ruční dřina obrazovku po obrazovce.

**Úroveň 2: Rozvoj.** Sdílený stylový průvodce nebo knihovna komponent existuje, ale je částečná, volitelná a často nesladěná mezi návrhem a kódem. Některé týmy ji používají, jiné ne, a základní postupy se mezi týmy široce liší.

**Úroveň 3: Standardizace.** Tokenizovaný design systém s udržovanou kódovanou knihovnou, dokumentací a správou je zdokumentovaný a vynucovaný v celé organizaci. Komponenty konzumují sémantické tokeny, témata jsou podporována a přístupnost i responzivita jsou zabudované, ne přišroubované po obrazovkách.

**Úroveň 4: Řízení.** Systém se měří a řídí daty proti základním hodnotám. Parita návrhu a kódu se sleduje jako výslovná metrika s cíli pro každý produkt, vizuální regresní testování běží v CI a zachytává odklon a shoda přístupnosti se měří proti standardům, ne předpokládá. Dashboardy přijetí ukazují pokrytí komponentami po týmech a náklady i trvání obnov značky se zaznamenávají, aby bylo v čase vidět zlepšení.

**Úroveň 5: Orchestrace.** Design systém je průběžně se zlepšující produkt integrovaný napříč organizací a přizpůsobivý změně. Má verzování, roadmapu a fungující model přispívání, takže se vyvíjí podle skutečných potřeb. Obnovy značky a nová témata jsou rutinní změny tokenů, témata pro více značek a nájemců jsou normální a tým vyřazuje, přehodnocuje a povyšuje vzory na základě dat o používání a z jediného zdroje pravdy napájí návrhové nástroje i dodávací pipelines.

## Náměty k diskusi

- Jak vyvážit centrální správu a autonomii týmů, aby se systém netříštil ani netvořil úzké hrdlo?
- Jaká je správná metrika „parity návrhu a kódu“ a jak ji udržet poctivou?
- Kdy by měl tým smět postavit jednorázovou komponentu místo použití systému?
- Jak design systém financovat a obsadit, aby přežil rozpočtové cykly a reorganizace?
- Kolik pružnosti témat stojí za přidanou cenu abstrakce?
- Jak migrovat starší a dodavateli postavené aplikace na sdílený systém?

## Hlavní poznatky

- Design systém mění jednorázová návrhová rozhodnutí ve znovu použitelný, řízený kapitál.
- Strukturujte ho ve vrstvách (tokeny, komponenty, vzory), s komponentami konzumujícími sémantické tokeny.
- Přístupnost a responzivitu zabudujte do komponent, aby je zdědil každý tým.
- Paritu návrhu a kódu berte jako měřitelnou metriku zdraví, ne jako předpoklad.
- Tokenizace dělá z obnov značky a témat pro více značek změnu dat, ne přepis.
- Řiďte systém jako produkt s roadmapou, verzováním a modelem přispívání.
- V podnikovém a státním měřítku je sdílený systém investicí do UI s největší pákou, jaká existuje.

## Reference a další četba

- Brad Frost, *Atomic Design*
- Alla Kholmatova, *Design Systems: A Practical Guide to Creating Design Languages*
- Josef Müller-Brockmann, *Grid Systems in Graphic Design*
- Robert Bringhurst, *The Elements of Typographic Style*
- Ellen Lupton, *Thinking with Type*
- Luke Wroblewski, *Mobile First*
- Ethan Marcotte, *Responsive Web Design*
- Nathan Curtis, writings on design tokens and design system governance
- W3C Design Tokens Community Group, format specification
- Government design systems (e.g., UK Government Design System, U.S. Web Design System) as reference implementations
