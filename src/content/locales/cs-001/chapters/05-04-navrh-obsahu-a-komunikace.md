# 5.4 Návrh obsahu a komunikace

## Přehled a motivace

Návrh obsahu a komunikace je práce na utváření slov, zpráv a informací, které produkt používá, aby lidem pomohl jednat. Zahrnuje [obsahovou strategii](https://en.wikipedia.org/wiki/Content_strategy) (jaký obsah by měl existovat, pro koho a proč), UX psaní a mikrotexty (popisky, tlačítka, nápovědy a chybové hlášky uvnitř rozhraní) a komunikaci, která uživatele dostihne e-mailem, oznámeními a dalšími kanály. Slova jsou rozhraní. U většiny softwaru je obsah produktovým zážitkem mnohem víc než vizuál.

Pro velké týmy je obsah problémem koordinace a důvěry. Když mnoho týmů píše nezávisle, terminologie se rozchází, tón přeskakuje z přátelského na úřední z obrazovky na obrazovku a tentýž pojem získá tři různá jména. Uživatelé ztrácejí nit a ztrácejí důvěru. Sdílená obsahová strategie to napraví. Příručka hlasu a tónu, řízený slovník a znovu použitelné vzory pro chyby a prázdné stavy dělají pro slova to, co design systém pro pixely: umožňují nezávislým týmům vytvořit soudržný, důvěryhodný celek.

V podniku a státní správě je jasný obsah často zákonným a etickým požadavkem, ne věcí stylu. Zákony o [srozumitelném jazyce](https://en.wikipedia.org/wiki/Plain_language) vyžadují, aby veřejná sdělení byla srozumitelná lidem, kteří podle nich musejí jednat. Špatně formulovaný obsah ve formuláři dávky, lékařském pokynu nebo bezpečnostním varování může způsobit skutečnou újmu: zmeškaný termín, špatnou dávku, oběť podvodu. A v éře manipulativních [„temných vzorů“](https://en.wikipedia.org/wiki/Dark_pattern) (návrhů rozhraní, které lidi obelstí nebo tlačí k volbám proti jejich zájmu) je to, jak produkt předkládá volby, věcí důvěry, bezpečí a stále častěji i regulace.

## Klíčové zásady

- Slova jsou UI; obsah je jádrovou součástí zážitku, ne výplní přidanou později.
- Pište pro cíl a kontext čtenáře, srozumitelně, ve chvíli, kdy to potřebuje.
- Jasnost před vtipností; zmateného uživatele vtipná chybová hláška nepotěší.
- Konzistence terminologie a tónu snižuje kognitivní zátěž a buduje důvěru.
- Dobré výchozí hodnoty a užitečné prázdné stavy vedou lidi k úspěchu.
- Poctivost od návrhu: nikdy uživatele neobelstívejte, netlačte ani nezahanbujte do voleb.
- Obsah má být strukturovaný a znovu použitelný, ne natvrdo zapsaný a zdvojený.
- Komunikaci navrhujte pro celou vícekanálovou cestu a respektujte pozornost.

## Doporučení

### Zaveďte obsahovou strategii a hlas

Začněte rozhodnutím, pro koho obsah je, jaké práce mu pomáhá udělat a jak má znít. Sepište příručku hlasu a tónu s konkrétními příklady a glosář terminologie ([řízený slovník](https://en.wikipedia.org/wiki/Controlled_vocabulary)), aby se táž věc vždy nazývala stejně. Tón nechte řídit se kontextem: konejšivý u chyby, klidný u bezpečnostního varování, slavnostní u úspěchu. Hlas zůstává stálý, tón se ohýbá. Obsah berte jako řízený zdroj s vlastníky, revizí a životním cyklem, ne jako text naťukaný do pole na poslední chvíli.

### Pište mikrotexty, které lidem pomáhají jednat

Tlačítka popisujte akcí, kterou provedou („Odeslat žádost“, ne „OK“). Pište nápovědy a pomocný text, které chyby odvrátí dřív, než nastanou. Důležitá slova dávejte dopředu, aby lidé letmo čtoucí obrazovku pointu přesto pochopili. Používejte druhou osobu a činný rod. Věty držte krátké a konkrétní. Každý mikrotext by měl snížit nejistotu o tom, co se stane a co udělat dál.

### Udělejte ze srozumitelného jazyka standard a splňte zákonné požadavky

Pište na [úrovni čtivosti](https://en.wikipedia.org/wiki/Readability), která vyhovuje celému publiku, ne autorům. Dávejte přednost běžným slovům, krátkým větám a konkrétním pokynům; žargon a zkratky při prvním použití rozepište nebo se jim vyhněte. Ve veřejném sektoru srozumitelný jazyk často vyžadují zákony a politika: řiďte se příslušnými standardy srozumitelného jazyka a porozumění testujte se skutečnými uživateli, včetně lidí s nižší gramotností a nerodilých mluvčích. Srozumitelný jazyk neznamená „zjednodušovat pro hloupé“. I odborní čtenáři dávají přednost jasnému a úspornému textu.

### Chybové hlášky, prázdné stavy a výchozí hodnoty navrhujte záměrně

Chybová hláška má říct, co se pokazilo, proč a jak to opravit, srozumitelně, bez obviňování a bez kódů, s nimiž uživatel nic nesvede. Zachovejte vstup uživatele a hlášku umístěte přímo tam, kde je problém. Prázdné stavy jsou příležitostí k zaškolení: vysvětlete, co sem patří a jak to přidat, místo abyste ukazovali bílou prázdnotu. Volte užitečné, bezpečné výchozí hodnoty, aby většina uživatelů uspěla beze změny, a výchozí udělejte volbu, která slouží zájmu uživatele, ne jen firmy.

### Navrhujte pro důvěru a bezpečí; vyhněte se temným vzorům

Volby předkládejte poctivě a symetricky: odhlášení má být stejně snadné jako přihlášení a odmítnutí stejně výrazné jako souhlas. Nepoužívejte zahanbování („Ne, děkuji, nechci šetřit peníze“), předem zaškrtnutý souhlas, skryté náklady, falešnou naléhavost ani toky typu „past na šváby“, do nichž se snadno vstoupí a těžko se z nich odchází. Kromě etiky je mnoho těchto vzorů dnes podle práva na ochranu spotřebitele a soukromí nezákonných. Zvláštní péči věnujte sdělením o bezpečnosti, soukromí a penězích, protože právě tam manipulace škodí nejvíc a podvodníci tam napodobují legitimní zprávy.

### Vícekanálovou komunikaci navrhujte soudržně

E-mail, push oznámení, SMS a zprávy v aplikaci jsou součástí jedné cesty. Koordinujte je, aby uživatelé nebyli napříč kanály zahlceni ani zmateni protiřečícími si zprávami. Respektujte pozornost: upozorňujte jen, když je to včasné a užitečné, nechte uživatele řídit frekvenci i kanál a každou zprávu udělejte přístupnou a srozumitelnou. Zajistěte, aby transakční zprávy (potvrzení, upozornění, termíny) byly spolehlivé, jasné a těžko zaměnitelné s [phishingem](https://en.wikipedia.org/wiki/Phishing): konzistentní identita odesílatele a formátování pomáhají uživatelům věřit pravým zprávám.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| Centralizovaná obsahová strategie | Konzistence, důvěra, znovupoužití | Režie, může zpomalovat týmy, stane-li se hrdlem |
| Srozumitelný jazyk všude | Porozumění, inkluze, právní soulad | Úsilí na přepis; odborníci se mohou bránit ztrátě žargonu |
| Hravý, značkový hlas | Osobnost, zapamatovatelnost | Může selhat u chyb, vysokých sázek nebo různorodého publika |
| Silné výchozí hodnoty | Většina uživatelů uspěje bez námahy | Riziko postrkování; musí se nastavit v zájmu uživatele |
| Bohaté vícekanálové zprávy | Včasné, poutavé | Snadno se stanou šumem; zátěž soukromí a souhlasu |

Jádrové napětí je mezi osobností značky a jasností a mezi zapojením a respektem k pozornosti. Řeší ho kontext. Kde jsou sázky nízké, nechte hlas přidat vřelost, a kde jsou vysoké (chyby, peníze, bezpečnost, právo), upřednostněte prostou, klidnou jasnost. U výchozích hodnot a zpráv je etická hranice prostá: slouží návrh skutečnému zájmu uživatele, nebo zneužívá jeho nepozornost?

## Otázky k diskusi s týmem

1. **Jsou chybové hlášky, prázdné stavy a výchozí hodnoty sdílenými vzory v našem design systému, nebo se vymýšlejí na každé obrazovce znovu?** To jsou okamžiky s největší pákou v celém zážitku: dobrá chyba říká, co se pokazilo, proč a jak to opravit bez obviňování či nesrozumitelného kódu, a dobrý prázdný stav učí lidi, co tam patří, místo aby ukazoval prázdnotu. Když je každý tým píše od nuly, dostanete na jednom místě „Error 500“ a na jiném užitečnou zprávu a uživatelé ztrácejí důvěru. Rozhodněte, zda tyto vzory žijí v design systému vedle komponent s odsouhlasenými strukturami a ukázkovými texty. Přineste tři skutečné chybové hlášky a tři prázdné stavy z produktu a přečtěte je nahlas. Obviňuje-li některá uživatele nebo nenabízí cestu k nápravě, našli jste první položku backlogu.

2. **Je náš obsah strukturovaný a znovu použitelný, nebo natvrdo zapsaný a zdvojený po obrazovkách?** Text napsaný přímo do komponenty nelze konzistentně aktualizovat, nelze revidovat a nelze lokalizovat bez změny kódu, což potichu blokuje každý budoucí trh i každou opravu formulace. V měřítku je to akutní, protože týž pojem získá tři jména, když není glosář ani jediný zdroj. Rozhodněte, jak se obsah ukládá, kdo vlastní řízený slovník a jak se změna formulace rozšíří bez nasazení pro každou obrazovku. Přineste příklad termínu, který produkt píše nebo nazývá nekonzistentně, a vysledujte, na kolika místech byste museli editovat. Je-li odpověď „ručně najít a nahradit“, máte obsah uvězněný v kódu.

3. **Kdy vstupují do pracovního toku návrháři obsahu a kdo má pravomoc zablokovat manipulativní tok?** Je-li obsah dodatečným nápadem (lorem ipsum do spuštění, pak cokoli, co se do rámečku vejde), dostanou slova, která nesou většinu zážitku, nejméně přemýšlení, a temné vzory se pod tlakem růstu vplíží, protože poctivost nikdo nevlastní. Dohodněte se, že obsah je od začátku vstupem do návrhu, s příručkou hlasu a tónu a revizí v pracovním toku, a jmenujte, kdo smí zastavit zahanbování nebo tok s předem zaškrtnutým souhlasem před dodáním. Dnes je to otázka právní stejně jako etická, protože právo na ochranu spotřebitele a soukromí tyto vzory stále častěji zakazuje. Přineste nedávný tok a ptejte se, zda je odmítnutí stejně snadné a výrazné jako souhlas. Pokud není, rozhodněte dnes, kdo odpovídá za nápravu.

4. **Na jakou úroveň čtivosti skutečně píšeme a jak víme, že skuteční uživatelé rozumějí našemu nejzávažnějšímu obsahu?** Srozumitelný jazyk je snadné tvrdit a těžké dokázat: autoři píší na úrovni vlastního porozumění a čtenáři, kteří jasnost potřebují nejvíc, lidé s nižší gramotností a nerodilí mluvčí, jsou v místnosti zastoupeni nejméně. U velké organizace se sázky násobí, protože jeden matoucí dopis o dávce nebo bezpečnostní varování se zkopíruje k milionům příjemců dřív, než kdokoli změří, zda dopadá. Rozhodněte o cílové úrovni čtivosti pro celé publikum, žargon při prvním použití rozepisujte nebo zakažte a zavažte se k testování porozumění se skutečnými lidmi místo spoléhání jen na skóre čtivosti. Přineste tři nejfrekventovanější sdělení a doklad, že na ně dokáže správně reagovat někdo mimo autorský tým. V podnikovém a státním prostředí přidejte příslušný zákon nebo politiku srozumitelného jazyka a upřímně řekněte, které dokumenty by dnes auditem neprošly.

5. **Kdo řídí, jak, kdy a jak často uživatele oslovujeme e-mailem, push, SMS a v aplikaci, aby celá cesta zůstala soudržná?** Když si každý tým vlastní svůj kanál, jsou uživatelé zahlceni, dostávají protichůdné zprávy a nakonec se naučí ignorovat nebo odhlásit vše, včetně transakčních zpráv, na kterých skutečně záleží. Koordinovat cestu znamená dohodnout stropy frekvence, dát uživatelům skutečnou kontrolu nad kanálem a souhlasem a držet konzistentní identitu odesílatele, aby se pravé zprávy těžko pletly s phishingem, který je napodobuje. Přineste záznam všech zpráv, které mohl jeden uživatel dostat v rušném týdnu, a spočítejte duplicity, rozpory a ty, které by šlo zaměnit za podvod. Protilehlým tahem je tlak na zapojení, protože týmy růstu vždy chtějí další kontakt, a respekt k pozornosti nemá okamžitou metriku. V podnikovém a státním kontextu přidejte povinnosti souhlasu a soukromí, které z nevyžádaných zpráv dělají právní expozici, a jmenujte, kdo smí vetovat kampaň zneužívající kanál.

6. **Jak měříme, zda náš obsah funguje, a kde hlas značky zcela ustupuje prosté jasnosti?** Obsah, který se nikdy neměří, driftuje podle vkusu a o formulaci vyhrává nejhlasitější zainteresovaná strana místo uživatele. Navažte obsah na skutečné signály, kategorie tiketů podpory, trychtýře dokončení a konverze, míry chyb a odvolání a míry odhlášení a stížností, aby se přepis hodnotil podle výsledku, ne preference. Zároveň se dohodněte, kde hlas musí ustoupit: vtipná chyba, žertovná zpráva o penězích nebo hravé bezpečnostní varování rozleptávají důvěru právě tehdy, když jsou sázky nejvyšší. Přineste frekventovaný tok, metriku, s níž hýbe, a navrženou hranici mezi tím, kde osobnost pomáhá a kde je klidná jasnost povinná. U velké nebo veřejné organizace jmenujte, kdo tuto hranici vlastní a jak se ověřené zlepšení šíří napříč týmy, místo aby se vyhrála jedna obrazovka a zbytek prohrál.

## Pohled podle sektoru

**Startup.** Bez autora a se dvěma inženýry berte obsah jako úkol zakladatele, ne nábor. Věnujte den slovům s největší pákou: tlačítka pojmenujte podle akce, prázdný dashboard proměňte v úvodní návod a chyby nechte říct, co opravit. Napište jednostránkového průvodce hlasem, aby tón zůstal prostý, jak rostete, a glosář a obsahovou platformu vynechte, dokud nekonzistence skutečně nebolí.

**Malá firma.** Bez návrháře obsahu a s napjatým rozpočtem se opřete o konvence srozumitelného jazyka a mikrotextů zabudované v nástrojích, které už používáte, a šablony transakčních e-mailů kupujte, místo abyste je vymýšleli od nuly. Upřednostněte těch pár obrazovek, na nichž ztrácíte zákazníky, prázdný stav, chybu v pokladně, tok zrušení, a odmítnutí nechte stejně snadné jako souhlas, abyste se drželi mimo zákon o temných vzorech. Než něco viditelného zákazníkům dodáte, projeďte to bezplatnou kontrolou čtivosti.

**Podnik.** Problémem je soudržnost napříč mnoha týmy: sdílená příručka hlasu a tónu, řízený slovník, aby jeden pojem měl jedno jméno, a vzory chyb, prázdných stavů a výchozích hodnot, které žijí v design systému vedle komponent. Obsah ukládejte ve správě verzí, strukturovaný a lokalizovatelný, ne natvrdo, dejte mu vlastníky a revizi a vícekanálové zprávy koordinujte, aby uživatelé nebyli zahlceni ani nedostávali protichůdné zprávy. Poctivost řiďte centrálně, aby žádný tým pod tlakem růstu nedodal zahanbování nebo předem zaškrtnutý souhlas.

**Státní správa.** Srozumitelný jazyk je často zákonnou povinností, ne preferencí, proto se řiďte příslušnými standardy a porozumění testujte se skutečnými příjemci, včetně lidí s nižší gramotností a nerodilých mluvčích. Každé oznámení začínejte akcí a termínem, odstraňte žargon a každé sdělení nechte jasně identifikovat odesílatele, aby si je lidé nespletli s podvodem. Volby držte poctivé a symetrické, zveřejněte obsahové standardy, jimiž se sami řídíte, a dejte lidem prostou cestu zpochybnit rozhodnutí, kterému nerozumějí.

## Příklady

**Startup.** Malý startup bez autorů si všiml, že většina zkušebních uživatelů se zaregistrovala, uviděla prázdný dashboard a už se nevrátila. Jeden zakladatel věnoval den přepisu mikrotextů: prázdný stav teď vysvětloval, co přidat, a nabízel ukázkový projekt na jedno kliknutí, tlačítka pojmenovala svou akci místo „OK“ a chybové hlášky říkaly, co se pokazilo a jak to opravit. Aktivace příští týden znatelně stoupla a tentýž zakladatel napsal jednostránkového průvodce hlasem, aby celý tým držel tón prostý a konzistentní, jak rostli.

**Podnik.** Firma poskytující SaaS přepsala zaškolení, chybové hlášky a prázdné stavy kolem jasných, na akci zaměřených mikrotextů a zdokumentovaného průvodce hlasem. Tikety podpory typu „jak se dělá...“ ubyly, aktivace se zlepšila, protože prázdné stavy nyní uživatele učily, co dělat, a konverze ze zkušební verze na placenou stoupla. Firma také odstranila zahanbující tok zrušení, který poškodil důvěru a vyvolal kritiku, a nahradila ho přímočarou, symetrickou cestou zrušení, což, proti intuici, zlepšilo pověst i návraty zákazníků.

**Státní správa.** Úřad přepsal dopis o nároku na dávku, který příjemci běžně četli špatně, takže zmeškávali schůzky a neprávem přicházeli o dávky. Podle standardů srozumitelného jazyka tým začal požadovanou akcí a termínem, odstranil právní žargon a otestoval porozumění se skutečnými příjemci včetně nerodilých mluvčích. Porozumění prudce stouplo a míry zmeškaných termínů klesly, čímž ubylo odvolání i práce na případech. Protože dopis nyní jasně identifikoval sebe i odesílatele, příjemci ho také méně často považovali za podvod.

## Obchodní zdůvodnění: motivace, ROI a TCO

Kvalita obsahu pohání měřitelné výsledky: vyšší dokončení úkolů a konverzi, nižší objem podpory, méně chyb a odvolání a větší důvěru a udržení. Jasné mikrotexty a užitečné výchozí hodnoty snižují počet lidí, kteří uváznou a kontaktují podporu nebo odejdou. Srozumitelná sdělení snižují navazující náklady: méně zmatených hovorů, méně chyb k opravě, ve státních kontextech méně odvolání. Důvěryhodný, nemanipulativní návrh chrání pověst a snižuje právní expozici, jak se regulace temných vzorů zpřísňuje.

Z hlediska TCO jsou náklady přijetí skromné: návrháři obsahu nebo vyškolení autoři, průvodce hlasem a glosář a revize v pracovním toku. Cena nepřijetí je rozptýlená a velká: zatížení podpory a call centra, opuštěné transakce, opravy chyb, odvolání, regulační sankce za manipulativní vzory nebo neshodná sdělení a nahlodaná důvěra. Tyto náklady přistávají v podpoře a provozu, ne v produktovém rozpočtu, takže je vedení obvykle podceňuje.

Při přesvědčování spojte práci s obsahem s kategoriemi tiketů podpory, trychtýři dokončení a konverze, mírami chyb a odvolání a mírami odhlášení či stížností. Malý přepis frekventovaného toku nebo objemného sdělení obvykle přinese jasné, přiřaditelné zlepšení a právě to ospravedlní škálování praxe.

## Antivzory a úskalí

- **Obsah jako dodatečný nápad:** lorem ipsum do spuštění a pak cokoli, co se vejde do rámečku.
- **Žargon a interní jazyk:** psaní z pohledu organizace, ne uživatele.
- **Obviňující, neužitečné chyby:** „Error 500“ nebo „Neplatný vstup“ bez cesty k nápravě.
- **Prázdné stavy bez obsahu:** prázdnota tam, kde by mělo být vedení.
- **Temné vzory:** zahanbování, předem zaškrtnutý souhlas, skryté náklady, pasti na šváby, falešná naléhavost.
- **Nekonzistentní terminologie:** tři jména pro jeden pojem v produktu.
- **Spam oznámeními:** nadměrné zprávy, které naučí uživatele ignorovat nebo se odhlásit.
- **Netestovaná čtivost:** předpoklad, že je obsah jasný, bez testování se skutečnými uživateli.
- **Natvrdo zapsaný, zdvojený text:** nemožné konzistentně aktualizovat ani lokalizovat.

## Model zralosti

**Úroveň 1: Zahájení.** Žádná obsahová praxe. Slova píše ad hoc ten, kdo staví obrazovku, podle toho, co rámeček zrovna potřebuje. Terminologie a tón jsou nekonzistentní, chyby obviňují uživatele nebo ukazují nepoužitelné kódy a prázdné stavy jsou bílá prázdnota.

**Úroveň 2: Rozvoj.** Stylový průvodce nebo poznámky k hlasu snad existují a pár týmů si osvojilo návyky srozumitelného jazyka. Obsah je stále pozdní činností po týmech s malým znovupoužitím a testováním, takže kvalita a konzistence se mezi squady široce liší.

**Úroveň 3: Standardizace.** Obsahová strategie, příručka hlasu a tónu a řízený slovník jsou zdokumentované a používané napříč týmy. Srozumitelný jazyk je standardem a tam, kde je vyžadován, i v souladu; chyby, prázdné stavy a výchozí hodnoty se řídí sdílenými vzory; obsah je strukturovaný, revidovaný a znovu použitelný, ne natvrdo po obrazovkách.

**Úroveň 4: Řízení.** Obsah se měří proti výsledkům daty. Výsledky čtivosti a testů porozumění, kategorie tiketů podpory, trychtýře dokončení a konverze, míry chyb a odvolání a míry odhlášení a stížností se sledují proti základním hodnotám a každá změna obsahu se hodnotí podle toho, zda tato čísla posune. Temné vzory se auditují proti zdokumentované politice a frekvence vícekanálových zpráv se sleduje proti odsouhlaseným stropům.

**Úroveň 5: Orchestrace.** Obsah se průběžně zlepšuje a integruje napříč organizací. Vzory žijí v design systému, jsou ve výchozím stavu lokalizované a přístupné; řízený slovník drží jedno jméno pro každý pojem všude; vícekanálová komunikace je koordinovaná a řízená uživatelem; a praxe se přizpůsobuje, jak se posouvá regulace, publikum a kanály, a obsah vyřazuje a přepisuje na základě důkazů, ne názorů.

## Náměty k diskusi

- Kde by měl hlas značky zcela ustoupit prosté jasnosti a kdo tu hranici rozhoduje?
- Jak vynutit politiku bez temných vzorů, když na týmy růstu tlačí metriky?
- Jak udržet konzistentní terminologii napříč mnoha týmy, aniž by vzniklo úzké hrdlo?
- Jaká úroveň čtivosti je správná pro službu používanou celou veřejností?
- Jak by měla organizace řídit frekvenci oznámení a kontrolu kanálů?
- Jak udělat pravá sdělení rozlišitelnými od phishingu, který je napodobuje?

## Hlavní poznatky

- Obsah je jádrové UI; slova navrhujte se stejnou pečlivostí jako vizuál.
- Srozumitelný jazyk zlepšuje porozumění všem a často je zákonně vyžadován.
- Chyby, prázdné stavy a výchozí hodnoty jsou okamžiky s velkou pákou: navrhujte je, aby pomáhaly.
- Vyhněte se temným vzorům: volby předkládejte poctivě a symetricky; jsou stále častěji nezákonné.
- Konzistentní terminologie a tón budují důvěru a snižují kognitivní zátěž.
- Koordinujte vícekanálovou komunikaci a respektujte pozornost a kontrolu uživatele.
- Kvalita obsahu se přímo projeví na objemu podpory, dokončení, chybách a důvěře.

## Reference a další četba

- Ginny Redish, *Letting Go of the Words*
- Torrey Podmajersky, *Strategic Writing for UX*
- Sarah Richards, *Content Design*
- Kristina Halvorson and Melissa Rach, *Content Strategy for the Web*
- Nicole Fenton and Kate Kiefer Lee, *Nicely Said*
- Erika Hall, *Conversational Design*
- Harry Brignull, *Deceptive Patterns* (dark patterns research)
- U.S. Federal Plain Language Guidelines and PlainLanguage.gov
- UK Government Digital Service, content design and style guidance
- Nielsen Norman Group, articles on error messages, microcopy, and readability
