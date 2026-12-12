# 6.1 Strategie a připravenost na AI

## Přehled a motivace

[Umělá inteligence](https://en.wikipedia.org/wiki/Artificial_intelligence) se z výzkumné novinky stala jádrovou schopností, od níž se dnes očekává, že ji velké organizace nasadí zodpovědně a v měřítku. Pro podniky a státní úřady už skutečnou otázkou není, zda AI umí v ukázce něco působivého. Je to, zda konkrétní investice řeší skutečný problém lépe než alternativy, zda ji lze roky bezpečně provozovat a zda přežije audit, zakázku a veřejný dohled. Strategie AI je disciplína rozhodování, kde AI uplatnit, kde se jí vyhnout a jaké základy potřebujete, než první model dorazí do produkce.

U velkých týmů měřítko a setrvačnost zvyšují sázky. Špatně zarámovaná iniciativa umí spálit rozpočty, odvést talentované inženýry a nahlodat důvěru regulátorů a občanů, když veřejně selže. Dobře zvolená umí zautomatizovat dřinu, vytěžit poznatky z dat, na která byste dřív nedosáhli, a uvolnit zkušené lidi pro hodnotnější práci. Rozdíl je zřídka v samotném modelu. Spočívá v tom, jak dobře rámujete problém, jak připravená jsou vaše data a lidé a jak poctivé je vaše obchodní zdůvodnění.

Státní a regulované kontexty přidávají další omezení. Veřejné orgány musejí zdůvodňovat výdaje, zaručovat transparentnost, vyhýbat se nezákonné diskriminaci a zůstávat odpovědné voleným zástupcům i veřejnosti. Pravidla zakázek mohou zakazovat uzamčení u jediného dodavatele, vyžadovat vysvětlitelnost a požadovat, aby dodavatelé vystavili chování modelu. Tady berte shodu, auditovatelnost a cesty odchodu jako prvořadé požadavky, ne dodatečné nápady.

## Klíčové zásady

- Začněte od problému, který stojí za vyřešení, ne od technologie hledající využití.
- Upřednostňujte nejjednodušší přístup, který potřebu splní; AI je jednou z mnoha možností a často ne nejlepší.
- Připravenost dat, lidi a vyzrálost platformy berte jako předpoklady, ne souběžné proudy k vyřešení později.
- Rozhodnutí stavět versus koupit dělejte výslovně a vracejte se k nim, jak se mění trh i vaše schopnosti.
- Vyčíslete celkové náklady vlastnictví včetně provozu, monitorování a nakonec i náhrady, ne jen licenci nebo pilot.
- Navrhujte cestu odchodu od prvního dne: vyhněte se architekturám, které dělají změnu dodavatele nebo modelu neúnosně drahou.
- V regulovaném a veřejném prostředí berte transparentnost, soulad se zakázkami a odpovědnost jako návrhová omezení.
- Vedle nákladů jednání měřte i náklady *nejednání*.

## Doporučení

### Zarámujte problém dřív, než zvolíte technologii

Napište jednostránkové vyjádření problému. Pojmenujte rozhodnutí nebo úkol, který chcete zlepšit, současný výchozí stav, měřitelný výsledek, který chcete, a co se stane, když se systém zmýlí. Pak se ptejte, zda se problém pro AI vůbec hodí. Je dost relevantních dat? Je úkol založen na vzorech, ne na pravidlech? Snesete pravděpodobnostní odpovědi? Umí člověk výstup zkontrolovat? Mnoho problémů se lépe vyřeší deterministickým softwarem, lepším návrhem procesu nebo prostě lepší datovou hygienou. Výslovně sepište, kde se AI *nehodí*: například rozhodnutí, která musí být ze zákona dokonale vysvětlitelná, nebo kde je cena vzácné chyby katastrofální a chybu nelze zachytit.

### Používejte rozhodovací strom stavět, koupit, doladit, nebo promptovat

Postupujte od nejlevnějšího a nejrychlejšího k nejdražšímu a nejvíce řízenému:

1. **Promptujte existující hostovaný model.** Vyřeší-li problém univerzální model (například Claude od společnosti Anthropic nebo srovnatelné nabídky jiných poskytovatelů) pečlivým promptováním a vyhledáváním, udělejte nejprve to. Nejnižší náklady, nejrychlejší iterace, žádná trénovací infrastruktura.
2. **Doplňte vyhledáváním nebo nástroji.** Je-li mezerou znalost nebo akce, přidejte [retrieval-augmented generation](https://en.wikipedia.org/wiki/Retrieval-augmented_generation) (RAG), které v době dotazu stáhne relevantní dokumenty a dodá je modelu jako kontext, a používání nástrojů dřív, než sáhnete na váhy modelu.
3. **Dolaďte nebo přizpůsobte.** Nedokáže-li promptování konzistentně dosáhnout potřebné přesnosti, tónu nebo formátu, [dolaďte](https://en.wikipedia.org/wiki/Fine-tuning_(deep_learning)) menší model na vašich datech, tedy dotrénujte předtrénovaný model na svých příkladech, aby se specializoval. Koupíte tím kontrolu za cenu pipeline [MLOps](https://en.wikipedia.org/wiki/MLOps) (provozu strojového učení).
4. **Kupte specializovaný produkt.** Pro dobře definované domény (zpracování dokumentů, skórování podvodů) může vyzrálý produkt dodavatele porazit cokoli, co postavíte.
5. **Stavte od nuly.** Trénování [základních modelů](https://en.wikipedia.org/wiki/Foundation_model) (velkých modelů předtrénovaných na širokých datech a přizpůsobitelných mnoha úkolům) si nechte pro organizace s jedinečnými daty, hlubokým talentem a strategickými důvody. Pro téměř všechny podniky a úřady je to špatná volba.

### Zajistěte předpoklady v datech, lidech a platformě

Zauditujte data z hlediska dostupnosti, kvality, anotací, původu (lineage) a právního základu pro použití. Ověřte, že je skutečně smíte použít pro AI, včetně osobních dat a dat třetích stran. Poctivě zhodnoťte lidi: potřebujete datové vědce, ale také inženýry strojového učení, datové inženýry, produktové manažery, kteří rozumějí pravděpodobnostním systémům, a revizory, kteří umějí hodnotit výstupy. Než začnete škálovat, postavte základ platformy: sledování experimentů, registr modelů (systém záznamu trénovaných verzí modelů a jejich stavu schválení), monitorování a bezpečnou obsluhu, aby každý nový případ užití nevymýšlel provoz znovu.

### Regulovaný a státní kontext zvládejte záměrně

Přiveďte včas zakázkové, právní a rizikové týmy. Od dodavatelů požadujte zveřejnění původu modelu, praxe s trénovacími daty, výsledků hodnocení a známých omezení. Upřednostňujte smlouvy zaručující přenositelnost vašich dat a promptů a vyhněte se proprietárním formátům, které vás uvězní. Kde je to vhodné, zveřejněte účel a záruky systémů AI určených veřejnosti a dejte lidem kanál k napadení automatizovaných rozhodnutí. Slaďte se s uznávanými rámci (viz kapitola 6.5), aby audit našel zdokumentovaný, obhajitelný proces.

### Spočítejte celkové náklady vlastnictví a braňte se uzamčení

Namodelujte náklady celého životního cyklu: inferenci nebo licence, datové pipelines, lidskou revizi, monitorování, přetrénování, reakci na incidenty a vyřazení. Porovnejte je s náklady současného stavu i alternativ. Uzamčení snižujte tak, že model skryjete za vnitřní rozhraní, prompty a hodnoticí datové sady udržíte přenositelné a čas od času otestujete druhého poskytovatele.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody | Nejlépe když |
|---|---|---|---|
| Promptovat hostovaný model | Rychlé, levné, bez infrastruktury, snadná výměna | Menší kontrola, cena za volání, otázky sdílení dat | Prototypy, široké úkoly, nejisté požadavky |
| Doplnění vyhledáváním | Ukotvuje odpovědi ve vašich datech, lze aktualizovat | Kvalita vyhledávání je těžká, přidává infrastrukturu | Úkoly náročné na znalosti |
| Doladit menší model | Kontrola, nižší cena volání v měřítku, možnost on-premise | Potřebuje MLOps, data a údržbu | Stabilní, objemné, specializované úkoly |
| Koupit produkt | Ověřený, podporovaný, rychlý přínos | Licenční náklady, uzamčení, omezená shoda | Dobře definované komoditní problémy |
| Postavit základní model | Maximální kontrola a odlišení | Obrovské náklady, vzácný talent, vysoké riziko | Téměř nikdy, mimo špičkové laboratoře |

Dominantním kompromisem je kontrola versus náklady a rychlost. Promptování dává nejvíc rychlosti a pružnosti, ale nejméně kontroly; stavba dává nejvíc kontroly, ale vyžaduje zdroje, které by mělo vynaložit málo organizací. Většina velkých týmů by měla žít uprostřed: nejprve promptovat a vyhledávat, dolaďovat výběrově a komoditní potřeby kupovat. Uzamčení směňuje krátkodobé pohodlí za dlouhodobé riziko a to záleží zejména ve státní správě, kde jsou víceleté závazky odchodu běžné.

## Otázky k diskusi s týmem

1. **Kde na žebříku promptovat, vyhledávat, doladit, koupit, stavět leží každý z našich tří hlavních kandidátních případů užití a jaký důkaz by ho posunul o příčku?** Na tom záleží, protože většina promarněných výdajů na AI pochází z toho, že se začne o příčku výš: trénuje se model, když by stačilo pečlivé promptování. Pro velký tým zabrání dohodnutý žebřík jako sdílený výchozí stav tomu, aby si každá skupina znovu vymýšlela drahou pipeline. Přineste jednostránkové vyjádření problému ke každému kandidátovi, současný výchozí stav a poctivé čtení, zda je mezerou znalost (vyhledávání), konzistence (dolaďování), nebo vyřešená komodita (koupě). V podnikovém a státním prostředí přidejte náklady zakázky a auditu každé příčky, protože doladěný model s sebou táhne břemeno MLOps, které hostované volání nemá. Odpověď by měla umožnit v místnosti zabít nebo zmenšit alespoň jeden přestřelený projekt.

2. **Jaký je náš konkrétní plán odchodu od dodavatele nebo modelu, na němž nejvíc závisíme, a skutečně jsme ho otestovali?** Uzamčení je levné přijmout a drahé rozmotat a ve státní správě můžete mít víceleté závazky odchodu, které nesplníte, pokud jste nikdy nezkoušeli. Přineste seznam proprietárních funkcí, na které spoléháte, zda jsou prompty a hodnoticí datové sady přenositelné a jak model sedí (nebo nesedí) za vnitřním rozhraním. Signálem ke sledování je, zda někdy někdo pustil vaši sadu hodnocení proti druhému poskytovateli; pokud ne, je váš plán odchodu nadějí, ne plánem. Je-li poctivá odpověď, že výměna by trvala měsíce a přepsala jádrový kód, berte to jako vadu návrhu k opravě nyní, ne jako most, který se přejde později.

3. **Co říká poctivá bodovací karta připravenosti o našich právech k datům a které případy užití dnes diskvalifikuje?** Vynechání datové připravenosti je selháním, které potápí piloty potichu: model funguje, ale nikdy jste neměli právní základ data použít nebo nejsou anotovaná a nemají původ. U velké organizace vyvolávají osobní data a data třetích stran limity souhlasu a smluv, které se liší po jurisdikcích a datových sadách. Přineste audit dostupnosti, kvality, anotací, původu a právního základu každého kandidáta a buďte ochotni některé případy označit jako zablokované, dokud neexistují datové základy. V regulovaném a veřejném prostředí není nepoužitelný právní základ zdržením, ale tvrdou zarážkou, a financování práce na připravenosti by mělo být výslovnou položkou plánu, ne dodatečným nápadem.

4. **Jak poznáme, že živý případ užití AI skutečně funguje, a jaký důkaz by nás přiměl ho zabít?** Většina portfolií AI hromadí zombie: piloty, které byly nasazeny, někoho zaujaly a teď běží navždy, aniž kdokoli kontroluje, zda stále vydělávají na své náklady. Dohodněte se na výchozím stavu a metrice úspěchu před spuštěním a pak nastavte výslovný práh zrušení, aby rozhodnutí zastavit bylo přijato předem, ne obhajováno v okamžiku. Přineste současnou metriku, náklady lidského dohledu na výsledek a drift, který jste od spuštění viděli. U podnikových a státních portfolií jmenujte, kdo každý systém reviduje v pevném rytmu a kdo má pravomoc ho vyřadit; případ užití, za jehož revizi nikdo neodpovídá, nikdo nikdy nevypne.

5. **Kde zůstává člověk ve smyčce, co tento dohled stojí a skutečně jsme ho zaplánovali?** Nejlevněji vypadající případy užití AI potichu předpokládají plnou automatizaci a pak unikají náklady revizí, opravou a eskalací, které realita vnutí zpět. Záměrně rozhodněte, která rozhodnutí musí potvrdit člověk, která smí model učinit sám a která nesmí nikdy, a pak oceňte lidský čas, který to znamená. Přineste objem případů s nízkou jistotou, cenu špatné odpovědi a současnou cestu eskalace. V regulovaném a veřejném prostředí navažte každé automatizované rozhodnutí na odpovědného úředníka a cestu odvolání, protože dohled, který neumíte popsat, je dohled, který nemáte.

6. **Máme lidi a platformu na provoz toho, co navrhujeme, nebo potichu předpokládáme kapacitu, která nám chybí?** Ambiciózní plány AI selhávají méně na modelu než na neokázalých základech: nikdo, kdo udržuje pipeline, nikdo, kdo umí hodnotit výstupy, žádná platforma, na kterou nasadit. Přiřaďte každému kandidátnímu případu užití dovednosti a infrastrukturu, které skutečně potřebuje, a upřímně řekněte, kde je mezerou nábor, partner nebo důvod nestavět. Přineste inventář toho, kdo může každý systém v produkci vlastnit, na jaké platformě poběží a které schopnosti byste museli koupit. U velké nebo veřejné organizace přidejte lhůty zakázek a náboru, protože plán závisející na talentu, který v příslušném okně nenajmete, je plánem nedodání.

## Pohled podle sektoru

**Startup.** Dominují rychlost a přežití. Vyberte jeden úzký případ užití, který se dotýká vaší jádrové hodnoty, dodejte ho na hostovaném modelu za tenkým rozhraním a výdaje tvrdě zastropujte. Vyhněte se stavbě infrastruktury nebo trénování modelů: vaším nejvzácnějším zdrojem je pozornost inženýrů a doladěná pipeline, kterou neudržíte, je závazek, ne hradba. Výměnu udržujte levnou, abyste mohli následovat rychle se měnící trh.

**Malá firma.** Pravděpodobně nemáte datové vědce a rozpočet je napjatý, proto berte AI jako něco, co kupujete zabudované v nástrojích, které už používáte, ne jako program, který obsazujete. Připravenost rámujte jako otázku datové hygieny a soukromí, ne projekt strojového učení: vězte, jaká zákaznická data držíte, co s nimi smíte a kde by vás špatná automatická odpověď stála zákazníka. Upřednostňujte dodavatele, u nichž je AI volitelná, transparentní a snadno vypnutelná.

**Podnik.** Problémem je správa portfolia napříč mnoha týmy: sdílený žebřík stavět versus koupit, konzistentní hodnocení připravenosti a analýza uzamčení a celkových nákladů, aby skupiny přestaly znovu vymýšlet drahé pipelines. Břemeno MLOps a lidského dohledu rozpočtujte výslovně, standardizujte vrstvu rozhraní, aby poskytovatelé zůstali vyměnitelní, a případy užití AI řiďte jako portfolio s jasnými metrikami a kritérii zrušení, ne jako rozptyl pilotů.

**Státní správa.** Transparentnost, pravidla zakázek a odpovědnost utvářejí každou volbu. Upřednostňujte systémy, které citují oficiální zdroje místo vytváření politiky, za závažná rozhodnutí držte odpovědného člověka a ve smlouvách vyžadujte přenositelnost dat a zveřejnění omezení modelu. Zveřejněte popis ve srozumitelném jazyce a cestu odvolání, dodržte víceleté závazky odchodu, které podepíšete, a AI držte mimo konečná posuzovací rozhodnutí, která musejí spočívat na odpovědném úředníkovi.

## Příklady

**Startup.** Pětičlenný startup pro plánování schůzek chtěl přidat funkci „zarezervuj mi schůzku“ v přirozeném jazyce, aniž by dva inženýry stáhl z jádrového produktu. Vybral nejmenší problém, na němž záleželo, rozbor požadavku na navržený čas, a dodal ho s hostovaným modelem za tenkým vnitřním API, aby mohl později změnit poskytovatele. Tým nastavil tvrdý měsíční strop výdajů, sledoval, zda uživatelé přijímají navržené časy, a dohodl se vrátit k doladěnému modelu, jen kdyby objem někdy ospravedlnil práci navíc.

**Podnik.** Nadnárodní pojišťovna chtěla zrychlit třídění pojistných událostí. Místo trénování vlastního modelu problém zarámovala úzce (směrovat a shrnovat příchozí nároky), vytvořila prototyp s hostovaným modelem a vyhledáváním nad svými pojistnými podmínkami a porovnávala s dobou a přesností lidského zpracování. Teprve po prokázání hodnoty doladila menší model pro nejobjemnější typ nároku, aby snížila cenu volání. Model držela za vnitřním API, aby mohla vyměnit poskytovatele, a namodelovala tříleté TCO zahrnující lidskou revizi případů s nízkou jistotou.

**Státní správa.** Národní daňový úřad zvažoval asistenta AI, který by zaměstnancům pomáhal odpovídat na dotazy občanů. Protože se odpovědi dotýkaly právních povinností, úřad trval na transparentnosti: systém směl jen vynášet oficiální pokyny s citacemi, nikdy si politiku nevymýšlet, a každý automatický návrh před odesláním zkontroloval člověk. Zakázka vyžadovala, aby dodavatel zveřejnil omezení modelu a zaručil přenositelnost dat, a úřad zveřejnil popis systému ve srozumitelném jazyce a cestu odvolání. AI zcela vyloučil z konečných posuzovacích rozhodnutí a vyhradil je odpovědným úředníkům.

## Obchodní zdůvodnění: motivace, ROI a TCO

Strategie AI existuje, aby vám pomohla vyhnout se dvěma zrcadlovým selháním: přeinvestování do AI, které se nikdy nevyplatí, a podinvestování, zatímco konkurence nebo sesterské úřady utíkají vpřed. ROI pochází z ušetřené práce, zkrácené doby cyklu, snížené chybovosti a nových schopností. Měřte je proti skutečnému výchozímu stavu a odečtěte reálné náklady lidského dohledu, který zřídka zmizí.

TCO musí zahrnovat neokázalé položky: datové pipelines, monitorování, přetrénování, jak se svět posouvá, bezpečnostní revizi a nakonec vyřazení. Pilot, který vypadá levně, se může po letech provozu v měřítku prodražit. Uveďte i cenu *nepřijetí*: pomalejší služba, vyšší ruční náklady a strategický drift. Vedení přesvědčujte pohledem na portfolio: pár sázek s vysokou jistotou, jasné metriky úspěchu, kritéria zrušení neúspěchů a hodnocení připravenosti ukazující, že datové a lidské základy existují. Požádejte vedoucí, aby připravenost výslovně financovali; vynechte ji a zaručíte si drahé předělávky.

## Antivzory a úskalí

- **Řešení hledající problém.** Koupit AI, protože ji koupili ostatní, a pak hledat případ užití.
- **Přeskočení datové připravenosti.** Spouštět modely na datech nedostupných, neanotovaných nebo právně nepoužitelných.
- **Rozhodnutí podle ukázky.** Závazek na základě vypulírované ukázky bez produkčního hodnocení.
- **Ignorování lidské smyčky.** Předpokládat plnou automatizaci a podhodnotit rozpočet na revizi, kde se skrývá většina nákladů.
- **Tiché uzamčení.** Hluboké stavění na proprietárních funkcích jednoho dodavatele bez plánu odchodu.
- **Podcenění provozu.** Brát nasazení jako cílovou pásku, ne jako začátek závazku údržby.
- **Shoda jako dodatečný nápad.** Dodělávat transparentnost a auditovatelnost po návrhu za násobky nákladů.

## Model zralosti

1. **Zahájení.** Ad hoc experimenty, žádná sdílená strategie, rozhodnutí řízená humbukem a nadšením jednotlivců.
2. **Rozvoj.** U některých projektů existuje zarámování problému; objevuje se první základ platformy; o stavět versus koupit se mluví, ale nekonzistentně.
3. **Standardizace.** Portfolio případů užití AI s jasnými metrikami, zdokumentovaný rozhodovací strom, hodnocení připravenosti a analýza uzamčení a TCO, uplatňované konzistentně napříč týmy.
4. **Řízení.** Portfolio se měří: připravenost, ROI, TCO a náklady lidského dohledu se sledují proti základním hodnotám; kritéria zrušení se vynucují na důkazech; dopad na dodávky a kvalitu řídí každé rozhodnutí pokračovat, či ne.
5. **Orchestrace.** Strategie AI je integrovaná s obchodním plánováním a plánováním rizik; připravenost se průběžně udržuje; organizace běžně vyřazuje, nahrazuje a přehodnocuje systémy AI na základě důkazů a vyvažuje portfolio, jak se posouvá trh a obraz rizik.

## Náměty k diskusi

- Jak rozhodnete, že se problém pro AI skutečně nehodí, a kdo má pravomoc říct ne?
- Jaký práh připravenosti by měl bránit postupu projektu z pilotu do produkce?
- Kolik uzamčení je přijatelné výměnou za rychlejší přínos?
- Jak by ve státní správě měly povinnosti transparentnosti utvářet volbu stavět versus koupit?
- Jak udržet odhady TCO poctivé, když dodavatelé a nadšenci mají zájem je podhodnocovat?
- Kdo vlastní portfolio AI a jak se přijímají rozhodnutí o zrušení?

## Hlavní poznatky

- Strategie začíná skutečným problémem a poctivým výchozím stavem, ne technologií.
- Upřednostňujte nejjednodušší možnost: promptovat, pak vyhledávat, pak doladit, pak koupit a zřídka stavět od nuly.
- Připravenost dat, lidí a platformy je předpokladem; jejich financování je součástí plánu.
- Regulované a státní prostředí vyžaduje od návrhu transparentnost, soulad se zakázkami a cesty odchodu.
- Modelujte plné TCO i cenu nečinnosti a braňte se uzamčení u dodavatele od prvního architektonického rozhodnutí.

## Reference a další četba

- Ajay Agrawal, Joshua Gans, and Avi Goldfarb, *Prediction Machines: The Simple Economics of Artificial Intelligence*.
- Eric Siegel, *The AI Playbook: Mastering the Rare Art of Machine Learning Deployment*.
- Andriy Burkov, *The Hundred-Page Machine Learning Book*.
- National Institute of Standards and Technology, *AI Risk Management Framework (AI RMF 1.0)*.
- Organisation for Economic Co-operation and Development, *OECD AI Principles*.
- Thomas H. Davenport, *The AI Advantage: How to Put the Artificial Intelligence Revolution to Work*.
