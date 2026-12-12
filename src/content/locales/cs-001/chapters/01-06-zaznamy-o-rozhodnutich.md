# 1.6 Záznamy o rozhodnutích

## Přehled a motivace

**Záznam o rozhodnutí** je dokument, který zachycuje důležité rozhodnutí spolu s jeho kontextem a důsledky. Nejznámější formou je **[záznam o architektonickém rozhodnutí](https://en.wikipedia.org/wiki/Architectural_decision) (ADR)**, krátká, přednostně neměnná poznámka, která zaznamenává jednu architektonicky významnou volbu, proč byla učiněna a co z ní plyne. Úplná sada záznamů projektu je jeho **deník rozhodnutí (ADL)** a disciplína jejich vedení je součástí **správy architektonických znalostí (AKM)**. Tato kapitola navazuje na postupy rozhodování a správy z kapitoly 1.5 a zaměřuje se na to, jak záznamy o rozhodnutích psát, ukládat a udržovat ve velkém měřítku.

Motivace je prostá a bolestivě se poznává na vlastní kůži. U každého dlouho žijícího systému je nejdražší otázkou „proč byl, proboha, postaven takhle?“, kterou po měsících či letech kladou lidé, kteří při tom nebyli. Kód ukazuje, *co* systém dělá. Testy ukazují, že *funguje*. Ale ani jedno nezachycuje, *proč* jste zvolili tuto cestu před alternativami, které jste zvažovali a zamítli. Bez záznamů o rozhodnutích se toto zdůvodnění vypaří s obměnou personálu. Týmy znovu vedou spor o vyřešené otázky, ruší dobrá rozhodnutí ze špatných důvodů, nebo ze strachu ponechávají špatná. Záznam o rozhodnutí je levný dopis budoucnosti, který zdůvodnění uchovává.

U velkých týmů je to stejně tak koordinační nástroj jako pomůcka paměti. Podniky provozují desítky týmů, které činí překrývající se volby. Sdílený deník rozhodnutí mění těžce získané zdůvodnění jednoho týmu v znovupoužitelné aktivum a brání rozcházejícím se, nekompatibilním rozhodnutím. Ve státní správě a regulovaných prostředích jsou záznamy o rozhodnutích téměř povinné. Auditoři, dohledové orgány i nástupničtí kontraktoři potřebují dohledatelné zdůvodnění spojující architektonicky významné požadavky s volbami učiněnými proti nim. Dobře vedený deník rozhodnutí je často rozdílem mezi systémem, který lze zajistit a auditovat, a systémem, který nelze.

## Klíčové zásady

- **Zaznamenávejte *proč*, ne jen *co*.** Kontext a zamítnuté alternativy jsou smyslem.
- **Jedno rozhodnutí na záznam.** Držte každý záznam konkrétní a soběstačný.
- **Malé a lehké vítězí nad vyčerpávajícím a nepoužívaným.** Jednostránkový záznam, který existuje, je lepší než zpráva, která nikdy nevznikne.
- **Datujte všechno.** Náklady, omezení a dodavatelé se mění; datujte každé tvrzení.
- **Preferujte živý deník, pragmaticky.** Neměnnost je ideál; v praxi doplňujte datovanými poznámkami.
- **Slova před zkratkami.** „Rozhodnutí“ zve k většímu přispívání než „ADR“.
- **Činte rozhodnutí dohledatelnými a pokud možno testovatelnými.** Zobrazte správný záznam ve správný okamžik; zajistěte jej fitness funkcemi.

## Doporučení

### Zachyťte podstatnou strukturu

Dobrý záznam o rozhodnutí má několik podstatných částí. Přizpůsobte známou šablonu místo vymýšlení vlastní:

- **Název:** krátká fráze v rozkazovacím způsobu přítomného času („Použij [PostgreSQL](https://en.wikipedia.org/wiki/PostgreSQL) pro účetní knihu“).
- **Stav:** navrženo, přijato, nahrazeno, zastaralé.
- **Kontext:** situace, síly, obchodní priority a omezení, které toto rozhodnutí činí nutným; zahrňte architektonicky významný požadavek, který řeší.
- **Rozhodnutí:** učiněná volba, formulovaná prostě.
- **Důsledky:** co se stane snazším a co obtížnějším, navazující rozhodnutí, která spustí, a přijatá rizika.

Oblíbené šablony zahrnují Michaela Nygarda (jednoduchá a široce přijatá), Tyreeho a Akermana (propracovanější, s váženými alternativami), MADR (Markdown Any Decision Records, silná na možnosti a jejich pro a proti) a Y-statements (jednověté strukturované formy). Standardizujte jednu na organizaci, aby byly záznamy srovnatelné. Šablonu ke zkopírování najdete v kapitole 12.3.

### Pište záznamy konkrétní, datované a téměř neměnné

Držte každý záznam u přesně jednoho rozhodnutí. Datujte jednotlivá tvrzení, zejména cokoli, co driftuje: ceny, čísla škálování, schopnosti dodavatelů, licenční podmínky. Teoreticky by měl být záznam neměnný. Když se rozhodnutí změní, napíšete *nový* záznam, který nahradí starý a zachová historii. V praxi mnoho týmů zjišťuje, že lépe funguje přístup **živého dokumentu**: vložit nové informace do existujícího záznamu s datovým razítkem a poznámkou, že dorazily po rozhodnutí. Obojí je legitimní. Neměnný styl je silnější pro auditní stopy; živý styl je lepší pro každodenní znalosti týmu. Volte záměrně a buďte konzistentní.

### Ukládejte záznamy tam, kde se pracuje

Dávejte záznamy o rozhodnutích do [správy verzí](https://en.wikipedia.org/wiki/Version_control) vedle kódu: adresář `decisions/` (nebo `adr/`) se soubory [Markdown](https://en.wikipedia.org/wiki/Markdown), jeden na rozhodnutí, pojmenovanými malými písmeny, pomlčkami oddělenou frází s rozkazovacím slovesem (`choose-database.md`, `format-timestamps.md`). Dostanete tak zdarma historii, revizi a porovnávání a zdůvodnění zůstane vedle toho, co vysvětluje. Pokud váš tým dává přednost [wiki](https://en.wikipedia.org/wiki/Wiki), Google Docs nebo trackeru ve stylu Jira, použijte je. Nástroj záleží mnohem méně než návyk. Lehký nástroj příkazové řádky (například `adr-tools`) umí záznamy vytvořit a indexovat.

### Pojmenujte je „rozhodnutí“ a rozšiřte je za architekturu

Praktický poznatek od mnoha týmů: na označení záleží. Někteří vývojáři a manažeři se na slovo „architektura“ nakrabatí a „záznam“ může působit jako dodatečné papírování. Přejmenování adresáře prostě na „decisions“ často přehodí vypínač. Týmy začnou zaznamenávat volby dodavatelů, plánovací rozhodnutí, rozhodnutí o rozvrzích, data a souladu, vše pomocí téže šablony. Lidé se z slov učí rychleji než ze zkratek a přispívají víc, když je rámcem „pomozte svým budoucím kolegům přemýšlet“ místo „vyplňte povinný formulář“.

### Definujte životní cyklus a správu

Aby záznamy o rozhodnutích škálovaly, dohodněte se na okolním procesu (zde se správa z kapitoly 1.5 setkává s praxí):

- **Kdo jej může založit a co to ospravedlňuje:** typicky kterýkoli informovaný přispěvatel; založte záznam, když budoucí vývojáři budou potřebovat *proč*, a přeskočte jej u nízkorizikových, soběstačných nebo již zdokumentovaných voleb.
- **Životní cyklus:** jednoduchý tok jako *Zahájení → Zkoumání → Hodnocení → Implementace → Údržba → Ukončení*, s kritérii přijetí pro přechod mezi fázemi (problém formulován, alternativy zvažovány, kompromisy zdokumentovány, zainteresované strany konzultovány).
- **Role:** navrhovatel, zkoumatel, recenzent, schvalovatel a odpovědný správce, který záznam pravidelně (alespoň ročně) posuzuje a řídí případné ukončení.
- **Správa:** jak fungují konsenzus, konflikt, eskalace a veto, a jakákoli omezení souladu. Opřete se o zásady jako *sklon k akci* a *[nesouhlas a zavaž se](https://en.wikipedia.org/wiki/Disagree_and_commit)* a těžší proces vyhraďte pro nevratná rozhodnutí s velkým dosahem („dveře jedním směrem“).

### Činte rozhodnutí testovatelnými a dohledatelnými

Záznam o rozhodnutí rozhodnutí *dokumentuje*; **fitness funkce** je *zajišťuje*: automatizovaná kontrola spouštěná v [průběžné integraci](https://en.wikipedia.org/wiki/Continuous_integration) (CI), která ověřuje, že rozhodnutí stále platí („všechny změny stavu musí emitovat události“, „žádný modul nesmí importovat napříč těmito hranicemi“, pomocí nástrojů jako ArchUnit). Tím se správa mění z pravidelné ruční revize na průběžné, škálovatelné vynucování, což je obzvlášť cenné pro regulační a auditní cíle (kapitoly 3.1, 4.6, 8.5). Pak zobrazte *správný* záznam ve *správný* okamžik. Nástroje, které připojí relevantní rozhodnutí k pull requestu, když vývojář sáhne na kód, který řídí, jsou lepší než doufat, že lidé přečtou složku s dokumentací.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody |
|---|---|---|
| **Lehká ADR (Nygard/MADR)** | Rychlé na psaní, skutečně se píší; malá ceremonie | Méně přísnosti u vysoce sázkových, sporných rozhodnutí |
| **Těžké šablony (Tyree-Akerman)** | Vážené alternativy; silné pro velké, nákladné volby | Pomalejší; mohou odradit od rutinního zaznamenávání |
| **Neměnné + nahrazování** | Čistá auditní stopa; historie zachována | Více záznamů; čtenáři musí sledovat řetězce |
| **Živý dokument (datované dodatky)** | Jediný aktuální zdroj pravdy; snadná údržba | Slabší auditní příběh; riziko tichých úprav |
| **Markdown v repozitáři** | Verzované, revidovatelné, vedle kódu | Méně přívětivé pro ne-vývojáře |
| **Wiki / nástroj pro dokumenty** | Přístupné všem rolím | Slabší historie a revize; driftuje od kódu |

Základním napětím je **přísnost versus přijetí**. Nejpřísnější systém, který nikdo nepoužívá, nezaznamenává nic. Nejlehčí systém, který používají všichni, kumuluje hodnotu. Výchozí volbou je lehký, těžší proces si ponechte pro těch pár rozhodnutí, která jsou drahá a těžko vratná.

## Otázky k diskusi s týmem

1. **Jak se správný záznam o rozhodnutí dostane k vývojáři v okamžiku, kdy sahá na kód, který řídí, místo aby ležel ve složce, kterou nikdo neotevře?** Deník jen pro zápis zaznamenává zdůvodnění, které nikdy nezmění chování, což je nejčastější způsob selhání záznamů o rozhodnutích: existují a nikdo je nečte, když na tom záleží. Konkurující úvaha je úsilí, protože automatické zobrazování záznamů (připojení k pull requestu, když někdo upravuje řízený kód) vyžaduje investici do nástrojů, kterou wiki nebo složka s dokumentací nevyžaduje. Přineste do diskuse důkazy: když někdo nedávno zvrátil nebo znovu otevřel vyřešenou otázku, byl relevantní záznam v tu chvíli dohledatelný, nebo pohřbený? U velké organizace s desítkami týmů je dohledatelnost to, co mění těžce získané zdůvodnění jednoho týmu v znovupoužitelné aktivum místo soukromého archivu. Rozhodněte, zda ukládat záznamy do správy verzí vedle kódu a napojit je na tok pull requestů, aby se záznam objevil tam, kde se pracuje.

2. **Kdo je odpovědným správcem každého záznamu a co brání tomu, aby se váš deník zvrhl v sebejistou dezinformaci?** Nebezpečným způsobem selhání deníku rozhodnutí není prázdná složka, ale složka plná záznamů, jejichž náklady, schopnosti dodavatelů a omezení tiše zastaraly před lety. Každý záznam potřebuje odpovědného vlastníka, který jej v rytmu (alespoň ročně) posuzuje a řídí nahrazení nebo ukončení, jinak deník zahnije v lidovou moudrost, kterou lidé selektivně citují a málo jí věří. Přineste důkazy: kolik vašich záznamů je nedatovaných, kolik popisuje dodavatele nebo cenu, které se mezitím změnily, a kdy byl každý naposledy posouzen. Ve státních a regulovaných prostředích je to ostřejší, protože neměnný, nahrazený řetězec je přesně to, na co se auditoři a nástupničtí kontraktoři spoléhají pro dohledatelné zdůvodnění. Definujte životní cyklus výslovně, datujte jednotlivá tvrzení, která driftují, a přidělte správce, aby deník zůstal živým aktivem, ne hřbitovem.

3. **Měli byste standardizovat jednu šablonu napříč všemi týmy a kolik přísnosti vaše nejvíce sázková rozhodnutí skutečně potřebují?** Srovnatelnost je skutečný přínos: když každý tým používá stejný tvar (Nygard, MADR nebo podobný), nový tým najde tři dřívější záznamy a převezme zdůvodnění za odpoledne místo měsíce debat. Základním napětím je přísnost versus přijetí, protože nejtěžší šablona, kterou nikdo nepoužívá, nezaznamenává nic, zatímco nejlehčí, kterou používají všichni, kumuluje hodnotu. Přineste důkazy: píší se záznamy skutečně, a zvlášť, byla některá velká, sporná, drahá rozhodnutí nedostatečně analyzována, protože lehká forma přeskočila vážení alternativ? U podniků koordinujících překrývající se volby napříč týmy brání sdílená šablona plus prohledávatelný index rozcházejícím se, nekompatibilním rozhodnutím. Výchozí volbou je lehká pro běžný případ a předem se dohodněte, která rozhodnutí s dveřmi jedním směrem si zaslouží těžší formu s váženými alternativami.

4. **Co skutečně ospravedlňuje založení záznamu o rozhodnutí a kdo má pravomoc říct, že volba žádný nepotřebuje?** Nastavíte-li laťku příliš vysoko, zdůvodnění významných voleb se vypaří; nastavíte-li ji příliš nízko, deník se zaplní drobnostmi, které pohřbí záznamy, které lidé skutečně potřebují. U velké organizace nejasný práh znamená, že si každý tým improvizuje vlastní, takže pokrytí je nerovnoměrné a nikdo nemůže věřit, že chybějící záznam signalizuje nedůležité rozhodnutí. Přineste do diskuse důkazy: hrstku nedávných rozhodnutí, která byla zaznamenána, ale nemusela být, a bolestivých, která zůstala nezaznamenána a později vás stála znovuobjevování. Dohodněte se na jednoduchém testu, například zaznamenávat vždy, když budoucí vývojář bude potřebovat *proč*, a přeskakovat nízkorizikové, soběstačné nebo již zdokumentované volby. V regulovaných a státních prostředích se výpočet posouvá, protože auditní mandát může vyžadovat záznam u každého architektonicky významného požadavku, ať už to tým považuje za hodné psaní, nebo ne, takže předem pojmenujte, která rozhodnutí jsou nezpochybnitelná.

5. **Jsou vaše záznamy skutečným zdůvodněním zachyceným v okamžiku rozhodnutí, nebo papírováním psaným dodatečně k uspokojení mandátu?** Záznam vytvořený dodatečně k uzavření tiketu má sklon vyprat zvolenou možnost a tiše vynechat alternativy, které byly skutečně vážené, což je přesně informace, kterou budoucí čtenář potřebuje nejvíc. Konkurující tlak je skutečný: psaní *proč* před nebo během rozhodnutí působí pomaleji než dodání a přiznat zamítnuté cesty písemně vyžaduje psychologické bezpečí, které některým týmům chybí. Přineste na stůl vzorek nedávných záznamů a poctivě se zeptejte, zda kontext a zamítnuté alternativy působí jako skutečné uvažování, nebo jako dodatečné ospravedlnění. U velkého týmu jsou prázdné záznamy horší než žádné, protože učí lidi, že deníku nelze věřit. V podnikovém a státním auditu je tento rozdíl ostrý: dohledové orgány a nástupničtí kontraktoři závisejí na zdůvodnění, které odráží, co bylo skutečně zvažováno, a záznam, který působí jako divadlo, podkopává záruku, kterou má deník poskytovat.

6. **Která vaše nejvíce sázková rozhodnutí můžete zajistit automatizovanou fitness funkcí, místo abyste věřili, že pravidelná ruční revize porušení zachytí?** Záznam o rozhodnutí volbu dokumentuje, ale jen automatizovaná kontrola spouštěná v průběžné integraci brání tomu, aby se volba tiše nerozpadala, jak se kódu během let dotýkají desítky vývojářů. Kompromisem je investice, protože psaní a údržba fitness funkcí (s nástroji jako ArchUnit) stojí inženýrský čas a mnoho rozhodnutí, zejména procesních nebo dodavatelských, není mechanicky testovatelných vůbec. Přineste důkazy: která hraniční rozhodnutí (závislosti mezi moduly, emitování událostí, pravidla přístupu k datům) byla tiše porušena a zachycena až pozdě při revizi nebo v produkci. U podniku s mnoha týmy mění fitness funkce správu z centrálního úzkého hrdla na průběžné vynucování, které škáluje bez zpomalení všech. V regulovaných a státních kontextech je automatizovaná, vždy zapnutá kontrola mnohem silnějším auditním důkazem než podpis na revizi, protože dokazuje, že rozhodnutí platí dnes, ne že je někdo kdysi schválil.

## Pohled podle sektoru

**Startup.** Držte se jen návyku a ničeho jiného: složka `decisions/` v hlavním repozitáři a dvousekční poznámka (kontext a volba), kdykoli učiníte rozhodnutí, o kterém budou pochybovat vaše budoucí já. Životní cyklus, role a schvalovatele zcela přeskočte, protože proces, který neudržíte, je proces, který opustíte. Jediný záznam, který ušetří vašeho prvního zaměstnance ptaní se, proč je systém postaven takto, už zaplatí celou praxi.

**Malá firma.** Bez dedikovaného architekta a s malým časem dávejte záznamy tam, kde váš tým už pracuje, ať je to wiki, sdílený dokument nebo repozitář, místo nákupu dedikovaného nástroje. Návyk záleží mnohem víc než nástroje, takže snižte bariéru: pojmenujte adresář `decisions` místo `adr` a zachyťte volby dodavatelů a koupit-či-vytvořit jedním dechem s technickými. Když se opíráte o externí kontraktory, krátký datovaný záznam, proč jste vybrali dodavatele nebo platformu, je levné pojištění proti uzamčení u volby, kterou později nikdo nedokáže vysvětlit.

**Podnik.** Práce spočívá v koordinaci napříč mnoha týmy: standardizujte jednu šablonu, zveřejněte prohledávatelný index napříč týmy a podepřete klíčová hraniční rozhodnutí fitness funkcemi, aby porušení shodilo build místo čekání na revizi. Přidělte každému záznamu odpovědného správce s rytmem revize, aby deník zůstal živým aktivem místo zvrhnutí v lidovou moudrost. Provedeno dobře, zdůvodnění jednoho týmu k těžké volbě se stane aktivem, které další tým převezme za odpoledne místo nového sporu.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost činí záznamy o rozhodnutích téměř povinnými. Vyžadujte neměnný, nahrazený záznam u každého architektonicky významného požadavku, každý propojující volbu s mandátem nebo kontrolou souladu, které splňuje, aby dohledové orgány našly dohledatelné zdůvodnění místo rekonstrukce. Protože veřejné systémy mají víceletou, vícedodavatelskou životnost, dobře vedený deník je často tím, co umožňuje nástupnickému kontraktorovi pochopit, proč je systém tvarován tak, jak je, a pokračovat v práci bez nového sporu o vyřešené věci.

## Příklady

**Startup.** Pětičlenný startup přidá do svého hlavního repozitáře prostou složku `decisions/` s dvousekční poznámkou (kontext a volba), kdykoli někdo učiní rozhodnutí, o kterém budou pochybovat jeho budoucí já. Není tam žádný životní cyklus, žádné role ani schvalovatelé: jen návyk psát *proč* vedle kódu. Když o šest měsíců později nastoupí první zaměstnankyně, přečte celou složku za hodinu a přestane se ptát „proč je to postavené takhle?“. Lehký deník stojí minuty na záznam a ušetří jim daň za znovuobjevování, která kouše dlouho předtím, než tým vyroste.

**Podnik.** Maloobchodník s 30 inženýrskými týmy standardizuje záznamy ve formátu MADR v každém repozitáři plus prohledávatelný centrální index. Když nový tým čelí „[monorepo](https://en.wikipedia.org/wiki/Monorepo) vs. multirepo“, najde tři dřívější záznamy s kontextem a důsledky a převezme zdůvodnění za odpoledne místo měsíce debat. Klíčová hraniční rozhodnutí (vlastnictví služeb, pravidla přístupu k datům) jsou podepřena fitness funkcemi ArchUnit, takže porušení shodí build místo zachycení při revizi. To je správa, která škáluje bez centrálního úzkého hrdla.

**Státní správa.** Agentura modernizující systém dávek vyžaduje ADR u každého architektonicky významného požadavku, každé propojující rozhodnutí s mandátem nebo kontrolou souladu, kterou splňuje (přístupnost, umístění dat, auditovatelnost). Záznamy jsou neměnné a nahrazené, čímž vzniká dohledatelný deník, který vyhoví kontrole dohledu. Zásadně také umožňuje nástupnickému kontraktorovi pochopit, *proč* je systém tvarován tak, jak je, a zachovává kontinuitu napříč víceletou, vícedodavatelskou životností typickou pro veřejné programy (kapitoly 4.6, 10.4).

## Obchodní zdůvodnění: motivace, ROI a TCO

Záznam o rozhodnutí stojí minuty na napsání a pár dalších na revizi. Návratností jsou ušetřené náklady na *nové rozhodování* a ušetřené náklady na *chybné zvrácení*, obojí velké a opakující se u dlouho žijících systémů. Pokaždé, když tým znovu vede spor o vyřešenou otázku nebo zvrátí rozumnou volbu, protože nikdo nepamatoval omezení za ní, platí čas seniorních inženýrů a často incidentem. Deník rozhodnutí tuto opakující se daň mění v jednorázový zápis.

Z hlediska **celkových nákladů vlastnictví** patří záznamy o rozhodnutích mezi nejpůsobivější dokumentaci, jakou můžete vést, protože míří na nejcitlivější aktivum vůči obměně lidí: zdůvodnění. Zapracování je rychlejší (noví lidé čtou *proč*, ne jen kód). Modernizace je bezpečnější (kapitola 3.6: odlišíte podstatná rozhodnutí od nahodilých). Audity jsou levnější (důkaz už existuje). Cena *nevedení* je neviditelná na jakémkoli dashboardu a kumuluje se tiše s každým odchodem. K přesvědčení vedení ukažte na nedávné drahé znovuobjevování nebo zvrácené rozhodnutí, které způsobilo incident, a poznamenejte, že náprava stojí téměř nic.

## Antivzory a úskalí

- **Zaznamenávání *co* bez *proč*:** vynechání kontextu a zamítnutých alternativ, což je celý smysl.
- **Dodatečné papírování:** záznamy psané k uspokojení mandátu, ne k přemýšlení; působí prázdně a nikdo jim nevěří.
- **Megadokumenty s více rozhodnutími:** jedna obří stránka, ve které se nikdo nedokáže orientovat ani ji čistě nahradit.
- **Nedatovaná tvrzení:** náklady a omezení, která kdysi platila, prezentovaná jako nadčasová.
- **Tiché úpravy:** změna historie rozhodnutí bez datované poznámky, ničící auditní stopu.
- **Deníky jen pro zápis:** záznamy vytvořené a nikdy nezobrazené v okamžiku relevance, takže neovlivňují chování.
- **Hlídání zkratek:** trvání na „ADR“ a „architektuře“, čímž se odrazuje od přispívání.
- **Žádný životní cyklus:** záznamy, které se nikdy neposuzují, nenahrazují ani neukončují a zvrhávají se v dezinformaci.

## Model zralosti

- **Úroveň 1 (Zahájení):** Rozhodnutí žijí v hlavách lidí, chatových vláknech a commit zprávách; zachycení je reaktivní a ad hoc a zdůvodnění se běžně ztrácí s obměnou personálu.
- **Úroveň 2 (Rozvoj):** Některé týmy vedou záznamy, v různých formátech a šablonách, kdykoli si to jednotlivec vzpomene; praxe je napříč týmy nekonzistentní, bez sdíleného deníku, pojmenování nebo procesu.
- **Úroveň 3 (Standardizace):** Jediná šablona, ukládání v repozitáři a definovaný životní cyklus a správa (kritéria založení/přeskočení, role, rytmus revize) jsou zdokumentovány a uplatňovány konzistentně v celé organizaci; záznamy se posuzují a nahrazují, ne tiše upravují.
- **Úroveň 4 (Řízení):** Deník rozhodnutí se měří proti základním hodnotám: pokrytí (podíl architektonicky významných rozhodnutí, která nesou záznam), aktuálnost (podíl záznamů posouzených v rámci rytmu plus počet nedatovaných nebo zastaralých tvrzení) a dohledatelnost (jak často relevantní záznam skutečně dorazil k vývojáři, který změnil řízený kód). Odpovědní správci jednají podle těchto metrik, nahrazují zastaralé záznamy a zaplňují mezery v pokrytí na základě důkazů místo anekdot.
- **Úroveň 5 (Orchestrace):** Prohledávatelný deník rozhodnutí napříč týmy je integrován do každodenní práce: relevantní záznamy se automaticky zobrazují u změn, které řídí, klíčová rozhodnutí jsou zajištěna fitness funkcemi v průběžné integraci a deník živí zapracování, modernizaci a audit jako živé aktivum. Organizace průběžně zlepšuje samotnou praxi, ruší, nahrazuje a přerozměřuje záznamy, jak se systém a jeho omezení posouvají, a přerozděluje, kam investuje přísnost, jak portfolio rozhodnutí roste.

## Náměty k diskusi

1. Jaké bylo poslední rozhodnutí, které váš tým zvrátil nebo znovu otevřel, protože si nikdo nepamatoval původní zdůvodnění?
2. Změnilo by přejmenování vašeho adresáře `adr/` na `decisions/`, kdo přispívá a co se zaznamenává?
3. Která z vašich kritických rozhodnutí by se dala dnes zajistit automatizovanou fitness funkcí?
4. Neměnné a nahrazované, nebo živý dokument: co sedí vašim auditním povinnostem a vaší kultuře a proč?
5. Jak by nový zaměstnanec (nebo nástupnický kontraktor) dnes zjistil, *proč* je váš systém tvarován tak, jak je?
6. Co ve vašem týmu ospravedlňuje založení záznamu o rozhodnutí a co ospravedlňuje jeho *nezaložení*?

## Hlavní poznatky

- Záznam o rozhodnutí zachycuje jedno důležité rozhodnutí s jeho **kontextem a důsledky**: *proč*, ne jen *co*.
- Držte záznamy **konkrétní, datované a lehké**; standardizujte jednu šablonu (Nygard, MADR nebo podobnou).
- Ukládejte je **do správy verzí vedle kódu**; zvažte jejich pojmenování „decisions“ pro rozšíření přispívání.
- Definujte **životní cyklus a správu** (kritéria založení/přeskočení, role, rytmus revize); těžký proces vyhraďte pro rozhodnutí s dveřmi jedním směrem.
- Činte rozhodnutí **dohledatelnými** v okamžiku změny a pokud možno **testovatelnými** pomocí fitness funkcí.
- ROI jsou ušetřené náklady na znovuobjevování a chybné zvrácení; argument TCO je nejsilnější tam, kde záleží na obměně lidí, modernizaci a auditu. Viz kapitola 1.5 (rozhodování a správa) a kapitola 3.1 (základy architektury).

## Reference a další četba

- Michael Nygard, "Documenting Architecture Decisions" (2011): the foundational lightweight ADR.
- MADR: Markdown Any Decision Records project (adr.github.io/madr).
- Jeff Tyree and Art Akerman, "Architecture Decisions: Demystifying Architecture" (*IEEE Software*, 2005).
- Olaf Zimmermann, "Y-Statements" and "Architectural Decision Making" (ozimmer.ch).
- Joel Parker Henderson, *Architecture Decision Record (ADR)*: templates, examples, and teamwork guidance (github.com/joelparkerhenderson/architecture-decision-record).
- ThoughtWorks Technology Radar: "Lightweight Architecture Decision Records."
- Neal Ford, Rebecca Parsons, Patrick Kua, Pramod Sadalage, *Building Evolutionary Architectures* (fitness functions).
- AWS Prescriptive Guidance, "ADR process"; Red Hat, "Why you should use ADRs."
- Wikipedia, "Architectural decision" and "Architecturally significant requirements."
