# 2.1 Standardy kódování a styl

## Přehled a motivace

Standardy kódování jsou sdílené konvence, které umožňují mnoha lidem psát kód, jako by jej psal jeden pečlivý autor. Pokrývají pojmenování, formátování, rozvržení souborů, idiomy, zpracování chyb a paradigmata, kterým tým dává přednost. V malém týmu může převážit osobní vkus. Ve velkém týmu (stovky nebo tisíce inženýrů, mnoho kontraktorů, vysoká fluktuace) se nekonzistence stává daní, kterou platíte při každém čtení, každé revizi a každém zapracování. Standardy mění nesčetné drobné stylistické spory v jedno rozhodnutí, které za vás poté vynucuje stroj.

Pro velké organizace jsou sázky konkrétní. Kód se čte mnohem častěji, než se píše. V podnikovém a státním prostředí může řádek kódu číst auditor, bezpečnostní recenzent nebo správce léta poté, co autor odešel. Konzistentní styl snižuje mentální cenu takového čtení, zmenšuje plochu pro chyby a činí automatizovanou analýzu spolehlivou napříč [lintery](https://en.wikipedia.org/wiki/Lint_(software)) (nástroji, které automaticky označují pravděpodobné chyby a porušení stylu), bezpečnostními skenery a nástroji pro [refaktorování](https://en.wikipedia.org/wiki/Code_refactoring). Kde platí regulace, jako ve finančních službách, zdravotnictví, obraně a systémech veřejného sektoru, jsou standardy též součástí důkazu, že kódová základna je udržovatelná a řízená.

Moderní přístup bere styl jako vyřešený, automatizovaný problém, ne jako věc průběžného lidského úsudku. Formátovače a lintery běží v editoru, v pre-commit hácích a v [průběžné integraci](https://en.wikipedia.org/wiki/Continuous_integration) (CI), automatizovaném procesu sestavení a testování, který běží při každé změně. Styl vynucují stroje, takže pozornost při revizi můžete věnovat návrhu a správnosti. Cílem není uniformita pro uniformitu. Je to odstranění tření: mezi službami a týmy byste se měli pohybovat, aniž byste se museli znovu učit základy.

## Klíčové zásady

- Konzistence vítězí nad osobní preferencí; jeden dohodnutý styl uplatněný všude má větší cenu než „nejlepší“ styl uplatněný nerovnoměrně.
- Automatizujte vynucování. Zdrojem pravdy jsou formátovače a lintery, ne komentáře při revizi o mezerách.
- Optimalizujte pro čtenáře a správce, ne pro původního autora.
- Dávejte přednost konvencím, které už používá širší komunita jazyka, před vlastními domácími pravidly.
- Usnadněte přijetí standardu: poskytněte sdílené konfigurace, šablony a nástroje místo PDF, které nikdo nečte.
- Pravidla stylu mají být málo, obhajitelná a jednoznačná; každé pravidlo má mechanismus vynucení, jinak je jen návrhem.
- Pojmenování je nejpůsobivější rozhodnutí o čitelnosti a zaslouží si výslovné vedení.

## Doporučení

### Přijměte kanonický průvodce stylem pro každý jazyk

Pro každý jazyk, který používáte, přijměte široce uznávaného průvodce stylem jako základ (například komunitního nebo dodavatelského průvodce pro daný jazyk) a dokumentujte jen odchylky, které vaše organizace potřebuje. Nevymýšlejte domácí styl od nuly. Svou volbu zveřejněte na centrálním, dohledatelném místě a verzujte ji jako kód.

### Z formátovačů udělejte nezpochybnitelné výchozí volby

Použijte názorový automatický formátovač pro každý jazyk, který jej má, s jedinou sdílenou konfigurací uloženou v repozitáři. Formátování by se při revizi nikdy nemělo objevit, protože se aplikuje automaticky při uložení a ověřuje v CI. Kde jazyku silný formátovač chybí, vyberte jednu konfiguraci linteru a zacházejte s ní stejně.

### Provozujte lintery jako vynucené brány, ne rady

Nakonfigurujte lintery s dohodnutou sadou pravidel, nechte build selhat při porušení a držte sadu pravidel ve [správě verzí](https://en.wikipedia.org/wiki/Version_control), aby změny procházely revizí. Oddělte automaticky opravitelná pravidla (aplikujte je automaticky) od pravidel vyžadujících lidský úsudek (označit a zablokovat). Nová pravidla zaveďte v režimu „varování“, vyčistěte nahromaděné porušení a pak je povyšte na „chybu“.

### Vynucujte ve více vrstvách

Poskytněte integraci v editoru pro okamžitou zpětnou vazbu, pre-commit háky pro lokální vynucení a kontroly CI jako autoritativní bránu. Čím dříve porušení zachytíte, tím je levnější. CI musí být poslední záchrannou sítí, protože lokální háky lze obejít.

### Dejte pojmenování výslovná pravidla

Standardizujte konvence velikosti písmen pro každý jazyk, vyžadujte jména odhalující záměr, zakažte zavádějící zkratky a definujte konvence pro booleany, kolekce, jednotky a asynchronní operace. Zapište slovník své domény do sdíleného glosáře, aby měl tentýž pojem všude stejné jméno.

### Řiďte polyglotní konzistenci záměrně

V kódové základně, která zahrnuje několik jazyků, usilujte o konzistentní pojmy (vzory zpracování chyb, struktura logování, rozvržení projektu), i když se syntaxe liší. Poskytujte konfigurace pro jednotlivé jazyky z centrálního repozitáře, aby nová služba zdědila standardy automaticky prostřednictvím šablon nebo generování kostry.

### Kodifikujte idiomy a paradigmata

Jděte za formátování. Zapište své preferované idiomy, například jak zpracovávat chyby, jak strukturovat moduly a kdy použít výjimky versus typy výsledku, spolu s paradigmaty, kterým vaše týmy dávají přednost. Tady žije skutečná čitelnost a udržovatelnost.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Přísný automatický formátovač, nulová konfigurace | Ukončí veškeré spory o formátování; okamžitá konzistence; triviální zapracování | Některé nelibé volby jsou nezpochybnitelné; velký počáteční diff při prvním použití |
| Konfigurovatelný linter s domácími pravidly | Šitý na míru potřebám organizace; může kódovat skutečná pravidla prevence chyb | Drift konfigurace; spory o drobnosti; břemeno údržby |
| Komunitní standard přijatý celý | Známý novým zaměstnancům; silný ekosystém nástrojů; malá údržba | Nemusí sedět specifickým omezením organizace; občas nešikovná pravidla |
| Vlastní interní standard | Sedí organizaci přesně | Drahý na psaní a údržbu; neznámý pro nové zaměstnance; slabé nástroje |
| Autonomie jednotlivých týmů | Vysoká lokální morálka; specifické pro kontext | Fragmentace; bolestná mobilita mezi týmy; nekonzistentní nástroje |

Vynucené výchozí volby vyměňují trochu individuální autonomie za velké kolektivní zisky: menší tření při revizích, rychlejší zapracování a spolehlivou automatizaci. Hlavním rizikem je předimenzování standardu na stovky pravidel, které všechny zpomalují, aniž by zabránily skutečným vadám. Držte sadu pravidel malou a založenou na důkazech a nakloňte se k přijetí existujícího standardu, aby údržba zůstala levná.

## Otázky k diskusi s týmem

1. **Která pravidla linteru mají shodit build a jak povýšit pravidlo z varování na chybu, aniž byste všechny zastavili?** Tato kapitola tvrdí, že každé pravidlo potřebuje mechanismus vynucení a že nová pravidla mají přistát v režimu varování, vyčistit nahromaděné porušení a pak přejít na chybu. U velkého týmu přepnutí pravidla na chybu proti špinavé kódové základně přes noc zablokuje stovky nesouvisejících změn. Přineste na schůzku tvrdé důkazy: aktuální počet porušení u každého kandidátního pravidla a zda je automaticky opravitelné, nebo vyžaduje lidský úsudek. V podnikovém a státním prostředí čára prošlo/neprošlo napájí i auditní brány, takže nejednoznačná sada pravidel oslabuje váš příběh souladu. Rozhodněte postupné zavedení: opravte automaticky, co jde, vyčleňte rozpočet na úklid a teprve pak bránu zapněte.

2. **Až poprvé aplikujete formátovač na starší kód, jak zabráníte tomu, aby tento přeformátovávací commit zničil git blame a utopil revize?** Tabulka kompromisů varuje před velkým počátečním diffem a sekce antivzorů vytýká míchání přeformátovávacích commitů se změnami logiky. Jediné plošné přeformátování přepíše tisíce řádků a způsobí, že blame ukazuje na přeformátování místo skutečného autora, což škodí každému, kdo ladí o roky později. Proveďte přeformátování jako jediný izolovaný, jasně označený commit a zaregistrujte jej v souboru blame-ignore, aby historie zůstala užitečná. Pro auditory, kteří sledují, kdo co změnil, je tato izolace rozdílem mezi čistým důkazem a šumem. Dohodněte pořadí před tím, než na kód sáhnete, ne potom.

3. **Kdo vlastní váš glosář pojmenování a slovník domény a jak se přidá nový pojem?** Kapitola nazývá pojmenování nejpůsobivějším rozhodnutím o čitelnosti a žádá vás, abyste slovník domény zapsali do sdíleného glosáře. Bez jmenovaného vlastníka získá tentýž pojem napříč týmy tři různá jména a nástroje statické analýzy i hledání ztrácejí spolehlivost. Přineste příklady pojmů, které už mají ve vaší kódové základně konfliktní jména, jako konkrétní signál. Přidělte jednoho vlastníka a lehkou cestu návrhů, aby přidání nebo přejmenování pojmu bylo malou, zrevidovanou změnou místo sporu v každém pull requestu. Odpověď mění zapracování: nový zaměstnanec čte jeden glosář místo zpětného odhalování záměru z nekonzistentního kódu.

4. **Přijmete pro každý jazyk uznávaného komunitního nebo dodavatelského průvodce stylem celý a kde jsou domácí odchylky skutečně oprávněné?** Tato kapitola tvrdí, že byste měli vzít existující standard jako základ a dokumentovat jen odchylky, které vaše organizace potřebuje, protože vlastní standard je drahý na psaní a pro nové zaměstnance neznámý. Konkurující tah je skutečný: interní omezení (bezpečnostní pravidlo, starší framework, mandát přístupnosti) někdy opravdu koliduje s komunitním výchozím nastavením a každá odchylka, kterou si ponecháte, je pravidlo, které nyní vlastníte a udržujete navždy. Přineste na schůzku navrhovaný seznam odchylek, každou s konkrétním omezením, které ji motivuje, a buďte připraveni škrtnout každou, která je jen vkus. V podnikovém a státním prostředí základ shodný se širší komunitou jazyka znamená též, že kontraktoři a noví dodavatelé přicházejí už zběhlí, což zkracuje zapracování a posiluje důkaz udržovatelnosti, který auditoři hledají.

5. **Které konvence jsou v polyglotní kódové základně skutečně univerzální a které zůstávají lokální pro jazyk a jak zabráníte driftu konfigurací jednotlivých repozitářů?** Kapitola žádá konzistentní pojmy (zpracování chyb, struktura logování, rozvržení projektu) napříč jazyky, i když se syntaxe liší, a konfigurace pro jednotlivé jazyky podávané z centrálního repozitáře, aby nové služby zdědily standardy automaticky. Napětí spočívá v tom, že vnucování idiomů jednoho jazyka jinému plodí nešikovný, neidiomatický kód, zatímco nechat každý tým rozštěpit si vlastní konfiguraci vede k tomu, že „standard“ neznamená nic. Přineste soupis svých současných konfigurací linterů a formátovačů v jednotlivých repozitářích a diff ukazující, jak daleko se už rozešly, jako konkrétní signál. U velké organizace provozující desítky služeb rozhodněte mechanismus distribuce (šablony, generování kostry, sdílený balíček konfigurace), aby se změna pravidla šířila jednou, místo aby se ručně kopírovala do každého repozitáře.

6. **Kdy je vypnutí pravidla oprávněné, kdo zkoumá potlačení a jak zabráníte tomu, aby plošná vypnutí standard vyprázdnila?** Sekce antivzorů označuje rozšířená vložená potlačení za znamení, že pravidlo je špatné nebo tým to vzdal, a přesto strnulá politika bez výjimek tlačí lidi psát horší kód, jen aby uspokojili linter. Dohodněte lehkou cestu: potlačení musí nést důvod, sedět v nejužším možném rozsahu a být viditelné při revizi, ne pohřbené v globálním ignorovacím souboru. Přineste aktuální počet potlačení na pravidlo a na repozitář, protože pravidlo potlačené stokrát vypovídá něco o pravidle, ne o kódu. V regulované a veřejné práci nevysvětlená plošná potlačení přímo oslabují auditní příběh, protože pipeline už nemůže ukázat, že sloučený kód skutečně prošel dohodnutými branami.

## Pohled podle sektoru

**Startup.** Vítězí rychlost, proto přijměte výchozí nastavení komunitního formátovače a linteru pro svůj jediný jazyk hned první den a zapojte je do pre-commit háku a CI dřív, než přijde druhý inženýr. Nepište domácí styl, který nemáte čas udržovat: konfigurace dodávaná v repozitáři je celým standardem. Když přidáte druhý jazyk, sáhněte po kanonickém průvodci tohoto jazyka místo vymýšlení konvencí od nuly.

**Malá firma.** Bez dedikovaného specialisty na nástroje a s napjatým rozpočtem se zcela opřete o bezplatný, názorový formátovač, který se dodává s vaším jazykem nebo vedle něj, a přijměte jeho výchozí hodnoty místo ladění. Je to jasný případ koupit-místo-vytvořit: údržba vlastní sady pravidel stojí čas, který nemáte, zatímco hotový formátovač nestojí nic a okamžitě ukončí spory o styl. Držte konfiguraci v repozitáři, aby ji jediný kontraktor, kterého příští rok najmete, zdědil bez rozhovoru.

**Podnik.** Ve velkém měřítku je úkolem správa napříč mnoha týmy: centrální repozitář inženýrských standardů držící sdílené konfigurace formátovačů a linterů pro každý jazyk, nové služby generované ze šablon, které tyto konfigurace stahují, a brány CI blokující nevyhovující sloučení. Verzujte sadu pravidel jako kód a posílejte změny periodickou revizí, aby se standardy vyvíjely záměrně, ne driftovaly. Odměnou jsou inženýři přecházející mezi týmy do povědomého kódu a automatizované nástroje produkující spolehlivý signál, protože každý repozitář je konzistentní.

**Státní správa.** Zadávání zakázek a odpovědnost utvářejí volbu: nařiďte konkrétní styl a sadu bezpečnostních pravidel jako součást požadavků na oprávnění k provozu a nechte pipeline vydávat zprávu ukazující, že každá sloučená změna prošla dohodnutými branami, jako auditní důkaz. Protože se formátovač aplikuje automaticky, kód od více dodavatelů a kontraktorů vypadá konzistentně, což chrání veřejnou práci údržby dlouho poté, co smlouvy skončí. Dávejte přednost uznávaným komunitním základům před vlastními pravidly, aby byl standard transparentní a jakýkoli budoucí dodavatel jej mohl přijmout bez proprietárního uzamčení.

## Příklady

**Startup.** Čtyřčlenný startup přijme výchozí nastavení komunitního formátovače a linteru pro svůj jediný jazyk první den a zapojí je do pre-commit háku a CI, takže se při revizi nikdo nehádá o mezery. Protože konfigurace putuje uvnitř repozitáře, pátý a šestý zaměstnanec ji zdědí automaticky a nikdy neuvidí komentář o formátování. Když tým později přidá druhý jazyk, sáhne po standardním průvodci tohoto jazyka místo vymýšlení domácího stylu, který nemá čas udržovat.

**Podnik.** Velká banka provozuje služby v Javě, Pythonu a TypeScriptu napříč desítkami týmů. Zveřejní centrální repozitář „inženýrských standardů“, který drží sdílené konfigurace formátovačů a linterů pro každý jazyk. Nové služby se generují ze šablony, která tyto konfigurace stahuje, takže každý repozitář začíná vyhovující. CI blokuje sloučení při jakémkoli porušení a čtvrtletní revize řídí změny pravidel. Doba zapracování inženýrů přecházejících mezi týmy citelně klesá, protože každý repozitář vypadá povědomě.

**Státní správa.** Agentura veřejného sektoru modernizující starší systém nařídí sadu pravidel linteru pro přístupnost a bezpečnost jako součást požadavků na oprávnění k provozu (ATO), formální schválení potřebné k provozu systému v produkci. Soulad se stylem se stává součástí auditního důkazu: pipeline vytváří zprávu ukazující, že veškerý sloučený kód prošel dohodnutými branami [statické analýzy](https://en.wikipedia.org/wiki/Static_program_analysis). Protože se formátovač aplikuje automaticky, kontraktoři z více dodavatelů produkují vizuálně konzistentní kód, což státu usnadňuje dlouhodobou údržbu po skončení smluv.

## Obchodní zdůvodnění: motivace, ROI a TCO

Náklady na přijetí standardů jsou většinou jednorázové: výběr průvodců, zapojení nástrojů a aplikace jednoho velkého počátečního přeformátovávacího commitu. Opakující se náklady jsou nízké, protože vynucování je automatizované. Náklady *nepřijetí* standardů jsou opakující se a kumulují se: každá revize stráví minuty stylem, každé zapracování je pomalejší, nástroje statické analýzy produkují šum a nekonzistentní kód skrývá chyby. V rámci velké organizace se tyto minuty sčítají do ztrát v ekvivalentu plných úvazků.

Návratnost se projevuje jako kratší latence revizí, méně komentářů ke stylu, rychlejší zapracování a vyšší signál z automatizovaných nástrojů. V regulovaných prostředích je další návratnost v připravenosti na audit: prokazatelné, vynucené kontroly snižují úsilí a riziko kontrol souladu. K přesvědčení vedení rámujte standardy jako levnou, silnou páku na produktivitu vývojářů a auditní postavení a vyčíslete současné náklady nekonzistence pomocí analýzy komentářů při revizi a dat z průzkumů zapracování.

## Antivzory a úskalí

- **Styl probíraný při revizi kódu:** znamení, že vynucování není automatizované; přesuňte pravidlo do nástrojů.
- **Nečtený dokument standardů:** stránka wiki bez vynucování je dekorace; každé pravidlo potřebuje mechanismus.
- **Rozrůstání pravidel:** stovky pedantských pravidel, které zpomalují práci, aniž by předcházely vadám.
- **Drift konfigurace:** každý repozitář si rozštěpí vlastní konfiguraci linteru, až „standard“ neznamená nic.
- **Formátování celého repozitáře uprostřed práce na funkcích:** míchání přeformátovávacích commitů se změnami logiky ničí revizi a blame; velká přeformátování dělejte v izolovaných, jasně označených commitech.
- **Ignorování linteru plošnými potlačeními:** rozšířená vložená vypnutí signalizují pravidlo, které je špatné, nebo tým, který to vzdal.
- **Standardy bez vlastnictví:** žádný jasný vlastník znamená, že pravidla se nikdy nevyvíjejí a hnijí.

## Model zralosti

- **Úroveň 1, Zahájení:** Styl je podle autora a reaktivní; žádné sdílené konfigurace; formátování se hádá při revizi a rozhoduje ten, komu na tom ten den nejvíc záleží.
- **Úroveň 2, Rozvoj:** Jednotlivé týmy přijmou formátovač a linter, ale konfigurace a sady pravidel se liší tým od týmu a repozitář od repozitáře, takže konzistence končí na hranici každého týmu.
- **Úroveň 3, Standardizace:** Centrální sdílené konfigurace pro každý jazyk jsou zdokumentovány a vynucovány v celé organizaci; CI blokuje nevyhovující sloučení; nové repozitáře zdědí standardy automaticky prostřednictvím šablon nebo generování kostry.
- **Úroveň 4, Řízení:** Standard se měří a řídí daty: míry porušení, počty potlačení, komentáře k stylu při revizi a doba zapracování se sledují proti základním hodnotám a změny pravidel se povyšují nebo ruší na základě těchto důkazů, ne názoru.
- **Úroveň 5, Orchestrace:** Standardy se průběžně zlepšují a integrují napříč organizací; polyglotní idiomy a slovník domény jsou zdokumentovány a vynucovány, vynucování je téměř bez tření a sada pravidel se přizpůsobuje, jak se mění jazyky, nástroje a potřeby organizace.

## Náměty k diskusi

- Kde leží hranice mezi vynuceným pravidlem a zdokumentovanou zásadou, která důvěřuje úsudku inženýra?
- Jak má organizace naložit s oblíbeným komunitním pravidlem, které koliduje se skutečným interním omezením?
- Kdo standardy vlastní a jak se změny pravidel navrhují, projednávají a zavádějí bez narušení?
- Které konvence by měly být v polyglotní kódové základně skutečně univerzální a které by měly zůstat lokální pro jazyk?
- Jak zavést standardy do velké starší kódové základny bez rušivého přeformátování velkým třeskem?
- Jakou roli by měly hrát nástroje podporované AI při navrhování nebo vynucování idiomů nad rámec mechanického formátování?

## Hlavní poznatky

- Zacházejte se stylem jako s automatizovaným, vyřešeným problémem, aby lidé revidovali návrh a správnost.
- Přijměte existující komunitní standardy a dokumentujte jen odchylky.
- Vynucujte ve vrstvách editoru, pre-commitu a CI, přičemž CI je autoritativní brána.
- Držte sadu pravidel malou, obhajitelnou a centrálně řízenou.
- Čitelnost se skutečně vyhrává pojmenováním a idiomy, ne mezerami.

## Reference a další četba

- Robert C. Martin, *Clean Code: A Handbook of Agile Software Craftsmanship*
- Andrew Hunt and David Thomas, *The Pragmatic Programmer*
- Steve McConnell, *Code Complete*
- Dustin Boswell and Trevor Foucher, *The Art of Readable Code*
- Kevlin Henney (ed.), *97 Things Every Programmer Should Know*
- Google, *Google Engineering Practices* and language style guides (as reference exemplars)
