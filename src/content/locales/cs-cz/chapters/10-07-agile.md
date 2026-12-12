# 10.7 Agile

## Přehled a motivace

[Agile](https://en.wikipedia.org/wiki/Agile_software_development) je způsob uvažování o tom, jak software (a hodnotu) dodávat iterativně, přírůstkově a v těsné spolupráci s lidmi, kteří ho budou používat. Kodifikován v *Manifestu agilního vývoje softwaru* z roku 2001 se nejlépe chápe ne jako proces, ale jako sada **hodnot a principů**: upřednostnit jednotlivce a interakce, fungující software, spolupráci se zákazníkem a reakci na změnu před výchozími nastaveními plnými plánů, smluv a dokumentace, která předcházela. Rámce jako [Scrum](https://en.wikipedia.org/wiki/Scrum_(software_development)), [Kanban](https://en.wikipedia.org/wiki/Kanban_(development)) a [Extrémní programování](https://en.wikipedia.org/wiki/Extreme_programming) (XP) jsou *implementace* tohoto způsobu uvažování. Jsou to užitečné výchozí body, ne však samotný způsob uvažování. Tato kapitola doplňuje kapitolu 1.4 (způsoby práce, která metody probírá široce) tím, že jde do hloubky právě u Agile.

Agile pohání táž síla, která oživuje pipelines objevování a dodávání (kapitoly 11.1–11.2): požadavky na software se *objevují*, nejsou plně známé předem, a svět se mění rychleji, než dlouhý plán dokáže vstřebat. Dodávání velkým třeskem, kdy se nejprve vše naplánuje, opakovaně vytváří systémy, které jsou pozdě, přes rozpočet a co je nejhorší, špatné, protože veškeré poznání přichází na konci, kdy je nejdražší na něj reagovat. Základní sázka Agile je prostá: krátké cykly stavění skutečného fungujícího softwaru a získávání skutečné zpětné vazby porážejí dlouhé cykly spekulace. Dobře provedený snižuje riziko průběžně, místo aby ho odkládal.

Pro velké týmy, podniky a státní správu je Agile zároveň mocný i často zkomolený. Podniky ho zavádějí napříč stovkami týmů a často ho zredukují na rituál („teď děláme standupy“), aniž by změnily způsob rozhodování nebo měření hodnoty. Státní správa Agile přijala záměrně, protože iterativní dodávání zaměřené na uživatele prokazatelně snižuje riziko velkých veřejných programů: U.S. Digital Service a její *Digital Services Playbook*, britská Government Digital Service a její Service Standard i reformy agilního nákupu vznikly zčásti v reakci na medializovaná selhání [vodopádu](https://en.wikipedia.org/wiki/Waterfall_model). Přínos je skutečný. Stejně skutečný je způsob selhání „agilní jen podle jména“.

## Klíčové zásady

- **Čtyřem hodnotám Manifestu** (lidé, fungující software, spolupráce a vstřícnost ke změně) dávejte přednost před artefakty procesu.
- **Dodávejte fungující software často** v malých přírůstcích; fungující software je primární míra pokroku.
- **Vítejte změnu**, i pozdní; přizpůsobivost je vlastnost, ne selhání.
- **Stavějte na motivovaných, zmocněných a samoorganizujících se týmech.**
- **Spolupracujte průběžně s uživateli a zainteresovanými stranami.**
- **Ohlížejte se a zlepšujte** v pravidelném rytmu.
- **Udržujte lidské tempo** a technickou výtečnost: rychlost bez řemesla se hroutí.

## Doporučení

### Ukotvěte se v hodnotách a principech, ne v obřadech

Nejdůležitějším doporučením pro Agile je vést otázkou *proč*. Tým, který pořádá denní standup, sprint review a retrospektivu, ale stále se zavazuje k pevnému rozsahu v pevném termínu, skrývá špatné zprávy a plán nikdy nemění, není agilní. Je to vodopád se schůzkami. Dvanáct principů použijte jako kontrolní seznam skutečné agility. Dodáváte fungující software často? Umíte v příští iteraci přivítat změnu? Rozhoduje tým, *jak* práci udělat? Je zákazník skutečně ve smyčce? Nevytvářejí-li obřady tyto výsledky, opravte výsledky, ne obřady.

### Rámec volte jako výchozí bod, ne jako náboženství

Vyberte rámec, který sedí práci, a přizpůsobte ho:

- **Scrum:** časově ohraničené sprinty, prioritizovaný backlog a definované role (product owner, scrum master, vývojáři). Dobrý pro dodávání funkcí s jasným product ownerem; slabý u práce silně řízené přerušeními.
- **Kanban:** průběžný tok s výslovnými limity rozpracovanosti a tahovým systémem. Dobrý pro podporu, provoz a nepředvídatelný příchod (a přímo ukotvený v teorii toku a front, viz kapitoly 11.2, 11.3). Omezení rozpracovanosti zkracuje dodací dobu ([Littleův zákon](https://en.wikipedia.org/wiki/Little%27s_law)).
- **Extrémní programování (XP):** inženýrské praxe včetně [vývoje řízeného testy](https://en.wikipedia.org/wiki/Test-driven_development), [párového programování](https://en.wikipedia.org/wiki/Pair_programming), [průběžné integrace](https://en.wikipedia.org/wiki/Continuous_integration), refaktoringu a malých vydání. Technická páteř, díky níž je kterýkoli rámec udržitelný.
- **Scrumban** a směsi: pragmatické kombinace, ke kterým se mnoho zralých týmů sbíhá.

Rámce jsou lešení. Ponechte, co pomáhá, odstraňte, co ne, a nikdy nedovolte, aby „rámec to říká“ převážilo nad „principy říkají proč“.

### Trvejte na technické výtečnosti

Agile bez inženýrské disciplíny rychle degraduje na rychlou výrobu neudržovatelného kódu, na „temný scrum“, kdy týmy sprintují do bažiny chyb a [technického dluhu](https://en.wikipedia.org/wiki/Technical_debt). Praxe XP nejsou volitelné doplňky. Průběžná integrace (kapitola 8.1), automatizované testování (kapitola 2.4), refaktoring, trunk-based development (kapitola 2.6) a čistý návrh (kapitola 2.2) jsou to, co týmu dovoluje software dál levně měnit, což je celá premisa agility. Udržitelné tempo má význam ze stejného důvodu: vyhořelé týmy neudrží kvalitu ani vstřícnost.

### Škálujte opatrně a raději descalujte

Škálovací rámce, jako SAFe (Scaled Agile Framework), LeSS, Nexus a Scrum@Scale, koordinují mnoho týmů ke sdíleným cílům. Mohou pomoci, ale nesou varování (ozvěnu kapitoly 1.4): těžké škálovací rámce často znovu zavádějí právě tu příkazovou a plánovací režii, kterou měl Agile odstranit. Než přijmete velký rámec, zkuste *descaling* (zmenšování potřeby škálovat). Organizujte se kolem nezávislých týmů sladěných s tokem hodnoty, s jasným vlastnictvím a minimem mezitýmových závislostí (kapitola 1.2), takže potřebujete méně koordinačních strojů už od začátku. Kde je koordinace skutečně nutná, přidejte nejlehčí strukturu, která funguje, a napojte ji na výsledky (OKR, cíle a klíčové výsledky, kapitola 11.1), ne na výstupy.

### Udělejte agilitu skutečnou v podnicích a státní správě

Adaptivní dodávání a institucionální omezení mohou existovat vedle sebe, ale vyžaduje to záměrný návrh:

- **Hybridní správa:** adaptivní dodávací jádro uvnitř prediktivní skořápky financování a souladu (kapitola 10.6), aby iterace dohled uspokojovala, místo aby s ním bojovala.
- **Agilní nákup:** modulární smlouvy založené na výsledcích a kratší přírůstky místo jedné megasmlouvy s pevným rozsahem; právě tady agilita ve veřejném sektoru nejčastěji uspěje, nebo selže.
- **Soulad za pochodu:** audit, přístupnost (kapitola 5.3) a bezpečnost (kapitola 4.1) zabudujte do přírůstku automatizací a fitness funkcemi (automatickými kontrolami, které průběžně ověřují architektonické a kvalitativní vlastnosti; kapitoly 8.5, 1.6), ne pozdní bránou.
- **Přístup ke skutečným uživatelům:** nejtěžší a nejdůležitější. Týmy potřebují skutečný kontakt s občany nebo zákazníky, čemuž často brání pravidla nákupu a bezpečnosti.

### Zlepšujte se průběžně a myslete to vážně

Retrospektiva je motorem zlepšování v Agile a je bezcenná, pokud nevytváří změnu. Veďte retrospektivy, které plodí malý počet konkrétních akcí s vlastníkem, a skutečně je dokončete před příští. Měřte výsledky (posunula změna klíčový výsledek? viz kapitola 11.1) a tok (zkracují se dodací doby? viz kapitoly 11.2, 11.3). Neměřte velocity: je to signál kapacity, který se stane lží v okamžiku, kdy ho použijete jako cíl produktivity.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| **Agile (adaptivní)** | Rychlá zpětná vazba; vstřebává změnu; brzká a průběžná hodnota | Těžší zafixovat rozsah a náklady předem; vyžaduje zapojeného zákazníka a disciplínu |
| **Vodopád (prediktivní)** | Předvídatelný rozsah; vyhovuje smlouvám a auditu | Pozdní zpětná vazba; riziko velkého třesku; špatně se hodí pro nejisté požadavky |
| **Scrum** | Rytmus, role, soustředění; široce pochopený | Režie obřadů; potýká se s prací řízenou přerušeními |
| **Kanban** | Tok, limity rozpracovanosti, pružnost; skvělý pro provoz | Méně struktury; vyžaduje disciplínu k udržení limitů |
| **Těžké škálování (SAFe)** | Koordinuje mnoho týmů; velké organizace ho znají | Může znovu zavést příkazové řízení; plné obřadů |
| **Descaling a autonomie týmů** | Méně koordinační režie; rychlejší týmy | Vyžaduje nízkou provázanost a silnou platformu i vlastnictví |

Určujícím napětím je **přizpůsobivost proti předvídatelnosti** a klasickým nepochopením je, že Agile znamená „žádný plán“. Neznamená. Znamená plánovat průběžně a zavazovat se k *výsledkům a rytmu* a nechat *rozsah* ohýbat se. Druhou opakující se pastí je brát Agile *jen* jako proces (obřady) nebo *jen* jako inženýrství (XP). Potřebuje obojí.

## Otázky k diskusi s týmem

1. **Jsou ve vašem podnikovém nebo státním kontextu smlouvy modulární a založené na výsledcích, nebo je dodávání zavřené v jedné megasmlouvě s pevným rozsahem?** Na agilním nákupu agilita veřejného sektoru nejčastěji uspěje, nebo selže, protože jediná smlouva s pevnou cenou a pevným rozsahem vynucuje vodopád, ať dodávací týmy svým schůzkám říkají jakkoli. Modulární smlouvy založené na výsledcích s kratšími přírůstky dovolují rozsahu ohýbat se k cennému jádru v rámci pevného financování, což je přesně vzorec stojící za moderními úspěchy veřejného sektoru a protilátka na dřívější selhání velkého třesku. Přineste doklad: podívejte se na své současné smlouvy a ptejte se, zda dodavatel dostává zaplaceno za předvedený fungující software, nebo za pevný rozsah odsouhlasený před lety. Odpověď by měla utvářet strukturu vašeho příštího nákupu mnohem víc než to, který rámec vaše týmy interně přijmou. Nemůžete být adaptivní v dodávání, zatímco smlouva nařizuje vzdálené spuštění typu všechno, nebo nic.

2. **Jsou audit, přístupnost a bezpečnost zabudované do každého přírůstku automatizací, nebo přišroubované pozdní bránou?** Soulad za pochodu je to, co adaptivnímu dodávání dovoluje koexistovat s institucionálními omezeními: kontroly zabudujte do přírůstku automatizací a fitness funkcemi, místo abyste je šetřili na shon před vydáním. Pozdní brána souladu znovu zavádí riziko velkého třesku, které má Agile odstranit, protože drahé problémy vyplouvají na konci, kdy se nejhůř opravují. Přineste doklad: u svého posledního přírůstku ověřte, zda se přístupnost, bezpečnost a auditní doklady ověřovaly automaticky v pipeline, nebo se odložily na ruční přezkum před spuštěním. Odpověď by měla tyto vlastnosti vtlačit do průběžných automatických kontrol, aby dohled uspokojil sám akt stavění, ne samostatná fáze. Je to také to, co udržuje regulovaný program poctivý mezi audity, ne jen v týdnech před jedním z nich.

3. **Jak byste poznali, že vaše týmy sprintují do technického dluhu, a co chrání udržitelné tempo pod tlakem spuštění?** Agile bez inženýrské disciplíny degraduje na temný scrum, kdy týmy rychle sprintují do bažiny chyb a neudržovatelného kódu a vyhořelé týmy neudrží kvalitu ani vstřícnost. Praxe XP (průběžná integrace, automatizované testování, refaktoring, trunk-based development) jsou to, co týmu dovoluje software dál levně měnit, což je celá premisa agility, takže to nejsou volitelné doplňky, které lze vyměnit, když se blíží termín. Přineste doklad: sledujte, zda se dodací doby zkracují, nebo prodlužují, zda roste míra chyb a zda tým potichu nepracuje delší hodiny, aby stihl každý sprint. Odpověď by měla udělat z technické výtečnosti a lidského tempa nepřekročitelnou věc, protože rychlost koupená obětováním řemesla se během pár iterací zhroutí. Měřte tok a výsledky, nikdy velocity jako cíl, protože v okamžiku, kdy signál kapacity uděláte cílem produktivity, stane se lží.

4. **Než sáhnete po těžkém škálovacím rámci, zkusili jste snížit mezitýmové závislosti, které tu potřebu koordinace vůbec vytvářejí?** Na velké organizaci na tom záleží nejvíc, protože reflexem, když musí dodávat společně mnoho týmů, je koupit rámec jako SAFe, LeSS nebo Scrum@Scale a těžké škálovací stroje často propašují zpět příkazovou a plánovací režii, kterou Agile odstraňuje. Protilehlý ohled je skutečný: nějaká koordinace je opravdu nutná a descaling do nezávislých týmů sladěných s tokem vyžaduje nízkou provázanost, jasné vlastnictví a platformu dost zralou na samoobsluhu týmů, kterou možná ještě nemáte. Do diskuse přineste doklad: zmapujte skutečné závislosti, které nutí týmy čekat na sebe, a ptejte se, kolik by jich přežilo záměrné přepracování hranic týmů a vlastnictví služeb. V podnikových a státních programech, kde je běžný organigram s desítkami týmů, je poctivou otázkou, zda nepřidáváte koordinační strukturu jako náhradu za architekturu a návrh týmů, které byste mohli místo toho zjednodušit, a potřebovali tak méně koordinace.

5. **Mají vaše týmy skutečný a opakovaný kontakt s občany nebo zákazníky, pro které stavějí, nebo zpětná vazba přichází přefiltrovaná zástupci?** Spolupráce se zákazníkem je jednou ze čtyř hodnot Manifestu a iterace bez skutečného kontaktu s uživateli potichu optimalizují nesprávnou věc, což je nejdražší selhání, kterému má Agile předcházet. Napětí je v tom, že přímý přístup se ve velkém těžko zařizuje a často mu brání právě ta pravidla nákupu, soukromí a bezpečnosti, která velké a veřejné organizace musejí ctít, takže snadnou cestou je zástupce: byznys analytik, výbor zainteresovaných stran nebo výzkumná prezentace z minulého čtvrtletí. Přineste doklad: u svých posledních několika přírůstků spočítejte, kolik se ověřilo se skutečným uživatelem, který software skutečně používal, a kolik stálo na něčím názoru o tom, co uživatelé chtějí. U státní služby přidejte, zda testování použitelnosti dosáhlo na nejvíc zasažené lidi, včetně uživatelů asistivních technologií a lidí s nízkou digitální sebedůvěrou, protože veřejná služba, která funguje jen pro sebejistou většinu, selhala ve své povinnosti odpovědnosti, i kdyby každý obřad proběhl podle harmonogramu.

6. **Jsou vaše týmy financované a řízené kolem výsledků a rytmu, nebo kolem pevného rozsahu, který za obřady potichu vynucuje vodopád?** To je rozdíl mezi skutečnou a falešnou agilitou a rozhoduje se nad týmem, v tom, jak se uvolňují peníze a jak se hlásí úspěch, ne v tom, zda se konají standupy. Protilehlý tah je, že finanční, portfoliové a dozorové funkce jsou stavěné na schvalování pevného rozsahu proti pevnému rozpočtu léta předem a požadavek financovat výsledek s pružným rozsahem působí jako ztráta kontroly, které se budou bránit. Přineste doklad: vystopujte, jak se současná iniciativa financovala a o čem vykazuje, a ověřte, zda se týmy měří na dodaných výsledcích a toku, nebo na bodech příběhů a dodržování rozsahu odsouhlaseného dávno. V podnikovém a státním prostředí to napojte přímo na skořápku financování a souladu (kapitola 10.6): jsou-li peníze vázané na vzdálené spuštění typu všechno, nebo nic, týmy nemohou být adaptivní, ať rituály provádějí sebevěrněji, a náprava patří modelu správy, ne dodávacím týmům.

## Pohled podle sektoru

**Startup.** Žijte hodnoty a přeskočte debatu o rámcích. Každý týden dodejte skutečným uživatelům fungující řez, buďte dost blízko zakladatelům a prvním zákazníkům, aby zpětná vazba chodila denně, a vítejte změnu směru ve chvíli, kdy doklady řeknou, že současná sázka je špatná. Vaším nejvzácnějším zdrojem je inženýrská pozornost, proto chraňte technickou výtečnost (průběžnou integraci, automatizované testy, trunk-based development) i pod tlakem spuštění, protože právě ta disciplína vám dovolí příští týden levně otočit.

**Malá firma.** Bez agilního kouče a s těsným rozpočtem berte Agile jako hrstku návyků, ne transformační program, na který najímáte: krátký týdenní cyklus, viditelná tabule s limity rozpracovanosti a každý týden jedno konkrétní zlepšení, které skutečně dokončíte. Opřete se o Kanban, který potřebuje málo obřadů a sedí práci řízené přerušeními, a přijměte praxe zabudované v nástrojích, které už kupujete, místo abyste budovali těžkotonážní proces. Úsilí posuzujte podle toho, zda zákazníkům dodáváte užitečný software častěji, ne podle toho, jak věrně napodobujete Scrum.

**Podnik.** Problémem je koordinovat mnoho týmů, aniž byste znovu zavedli příkazové řízení. Upřednostňujte descaling, tedy snižování mezitýmových závislostí návrhem týmů sladěných s tokem a solidní platformou, než přijmete těžký škálovací rámec. Financujte a řiďte kolem výsledků (OKR) a rytmu místo pevného ročního rozsahu a bodů příběhů, udělejte z inženýrských praxí ve stylu XP nepřekročitelnou věc napříč týmy a dodávání řiďte jako portfolio s metrikami toku a mírami výsledků, aby se skupiny zlepšovaly na dokladech, ne rituálem.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí každou volbu. Strukturujte modulární smlouvy založené na výsledcích s kratšími přírůstky místo jedné megasmlouvy s pevným rozsahem, protože agilní nákup je místem, kde agilita veřejného sektoru nejčastěji uspěje, nebo selže. Audit, přístupnost a bezpečnost zabudujte do každého přírůstku automatizací, aby dohled uspokojil sám akt stavění, zveřejňujte pokrok a doklady veřejné hodnoty dozorovým orgánům a v každé iteraci bojujte o skutečný přístup k občanům (včetně uživatelů asistivních technologií), protože to je omezení, které se nejčastěji vyjedná pryč.

## Příklady

**Startup.** Pětičlenný startup přeskočí debatu o obřadech a žije agilní hodnoty přímo. Každý týden dodá skutečným uživatelům fungující řez, sedí dost blízko zakladatelům a prvním zákazníkům, aby zpětná vazba chodila denně, a vítá změnu směru příští týden, když doklady říkají, že současná sázka je špatná. Tým odmítá vyměnit technickou výtečnost za rychlost, takže průběžná integrace, automatizované testy a trunk-based development jsou nepřekročitelné i pod tlakem spuštění, a každá páteční retrospektiva plodí jednu konkrétní změnu, kterou tým skutečně dokončí před tou další. Velocity jako cíl nikdy nesleduje, místo toho měří, zda dodaná práce pohnula aktivací a zda se dodací doby zkracují.

**Podnik.** Transformace 60 týmů u telekomu zpočátku „dělá Scrum“, ale nevidí zlepšení. Týmy stále dostávají pevný roční rozsah a vykazují velocity. Restart se znovu soustředí na principy: čtvrtletní OKR nahradí nařízené funkce, týmy se přeorganizují, aby se snížily mezitýmové závislosti (descaling), a praxe XP (CI, TDD, trunk-based development) se stanou nepřekročitelnými. Dodací doby klesnou, chyb ubude a, což je klíčové, byznys začne měřit výsledky místo bodů příběhů a propojí agilní dodávání s pipeline objevování (kapitola 11.1).

**Státní správa.** Tým digitální služby přestavuje aplikaci dávek pro občany pomocí Agile uvnitř hybridní správní skořápky: dvoutýdenní přírůstky dodávající fungující software otestovaný uživateli; přístupnost a bezpečnost zabudované do každého přírůstku; a modulární nákup nahrazující jedinou smlouvu s pevnou cenou. Skutečné testování použitelnosti s občany (včetně uživatelů asistivních technologií) v každé iteraci zachytí problémy, které by starý vodopádový proces dodal do provozu. Program dodá použitelnou službu brzy a dozorovým orgánům ukáže měřitelnou veřejnou hodnotu. Je to vzorec stojící za moderními úspěchy veřejného sektoru a protilátka na dřívější selhání velkého třesku.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost Agile pochází ze **snížení rizika a rychlejší realizace hodnoty**. Dodáváním fungujícího softwaru brzy a často týmy průběžně proměňují nejistotu v doklady a zachycují selhání typu nesprávná věc a nebude to fungovat, dokud jsou levná, ne až při vzdáleném a drahém spuštění. Výzkum stojící za moderním dodáváním (DORA, [DevOps Research and Assessment](https://en.wikipedia.org/wiki/DevOps_Research_and_Assessment), zjištění v kapitole 11.2) ukazuje, že praxe, které Agile prosazuje (malé dávky, častá vydání, rychlá zpětná vazba, technická výtečnost), korelují s lepším dodáváním *i* stabilitou *i* výkonem organizace. Brzké přírůstky navíc začínají vracet hodnotu dřív a zlepšují časování i celkovou velikost ROI oproti vydání velkým třeskem, které nevrací nic až do konce.

Co se týče **[celkových nákladů vlastnictví](https://en.wikipedia.org/wiki/Total_cost_of_ownership)**, Agile snižuje cenu změny po celý život systému za předpokladu, že inženýrská disciplína je skutečná. Jeho dominantním rizikem je *falešná agilita*: obřady bez principu a řemesla, které přidávají režii schůzek, aniž by přinesly jakýkoli přínos, a mohou být horší než poctivý vodopád. Obchodní zdůvodnění je tedy podmíněné. ROI je vysoká, když Agile přijmete jako způsob uvažování plus inženýrství, a zhruba nulová (nebo záporná), když ho přijmete jako rituál. Argumentujte vedení tím, že Agile zarámujete jako průběžné snižování rizika a měření výsledků, ne jako „zrychlení“, a trvejte na tom, aby investice zahrnovala technické praxe, ne jen nové schůzky.

## Antivzory a úskalí

- **Falešná a kargo agilita:** obřady se provádějí, zatímco rozhodování, financování a způsob uvažování zůstávají vodopádové.
- **Velocity jako produktivita:** proměna odhadu kapacity v cíl, což ho zkazí ([Goodhartův zákon](https://en.wikipedia.org/wiki/Goodhart%27s_law)).
- **Temný scrum:** sprintování bez technické výtečnosti do neudržovatelného kódu plného chyb.
- **Retrospektivy bez změny:** ohlédnutí, které nevytváří žádné dokončené akce.
- **Pevný rozsah *i* termín *i* náklady:** nazývat to agilním, zatímco kvalita potichu vstřebává tlak.
- **Nepřítomný zákazník:** žádná skutečná zpětná vazba od uživatelů, takže iterace optimalizují nesprávnou věc.
- **Uctívání rámce:** „to říká SAFe nebo Scrum“ přebíjí principy i úsudek týmu.
- **Škálování před descalingem:** přidávání těžkých koordinačních rámců místo snižování závislostí.

## Model zralosti

- **Úroveň 1, Zahájení.** Vodopád nebo ad hoc dodávání; vydání velkým třeskem; práce je reaktivní a plná plánů, bez iterativní zpětné vazby a bez sdíleného pochopení, proč by Agile mohl pomoci.
- **Úroveň 2, Rozvoj.** Několik týmů přijme agilní obřady (standupy, sprinty, retrospektivy), ale praxe je napříč organizací nekonzistentní: způsob uvažování a inženýrská disciplína zaostávají za rituály, velocity se bere jako výstup a rozsah se stále fixuje předem.
- **Úroveň 3, Standardizace.** Hodnoty a principy skutečně vedou práci v celé organizaci, jsou zdokumentované a očekávají se od každého týmu: technická výtečnost ve stylu XP (CI, automatizované testování, refaktoring, trunk-based development) je standardní praxí, týmy se samoorganizují, zákazníci se zapojují v každé iteraci a retrospektivy plodí konkrétní dokončené změny.
- **Úroveň 4, Řízení.** Dodávání se měří a řídí proti základním hodnotám: týmy sledují dodací dobu, frekvenci nasazení, míru neúspěšných změn a míru úniků chyb (metriky toku a stability ve stylu DORA) spolu s mírami výsledků navázanými na klíčové výsledky a každou porovnávají se známou základní hodnotou. Akce z retrospektiv se sledují do dokončení, sledují se signály udržitelného tempa, jako přesčasy a vyhoření, a velocity se nikdy nepoužívá jako cíl produktivity. O rozhodnutích pokračovat, či ne rozhodují tyto doklady, ne názory.
- **Úroveň 5, Orchestrace.** Adaptivní dodávání je integrované s plánováním byznysu a rizik napříč organizací: výsledky (OKR) pohánějí financování a rytmus, návrh týmů s nízkou závislostí (descaling) minimalizuje koordinační režii a hybridní správa uspokojuje dohled, aniž by zpomalovala dodávání. Průběžné zlepšování je kulturní, ne obřadní, a organizace rutinně znovu vymezuje práci, přeskupuje týmy a převažuje portfolio, jak se posouvají doklady a obraz rizik.

## Náměty k diskusi

1. Obodujte svůj tým proti dvanácti agilním principům: kde jste agilní v obřadu, ale ne v podstatě?
2. Používá se ve vašem týmu velocity jako prognóza, nebo jako cíl, a co to udělalo s chováním?
3. Které technické praxe XP chybějí a jak se jejich absence projevuje jako chyby nebo pomalá změna?
4. Mohli byste před zavedením škálovacího rámce místo toho snížit mezitýmové závislosti?
5. Co ve vašem kontextu konkrétně brání skutečnému přístupu k uživatelům v každé iteraci a jak byste to odstranili?
6. Jaká byla poslední konkrétní změna, kterou retrospektiva skutečně vytvořila?

## Hlavní poznatky

- Agile je **způsob uvažování založený na hodnotách a principech**, ne sada obřadů; rámce jsou výchozí body, ne cíl.
- Dodávejte **fungující software často**, vítejte změnu a zmocňujte **samoorganizující se týmy**.
- **Technická výtečnost (praxe XP) je nepřekročitelná.** Bez ní se agilita mění v rychlý úpadek.
- **Škálujte opatrně; raději descalujte.** Než přidáte koordinační rámce, snižte závislosti.
- V podnicích a státní správě spojte **adaptivní dodávání s hybridní správou a agilním nákupem** a bojujte o přístup ke skutečným uživatelům.
- ROI je **průběžné snižování rizika a dřívější hodnota**, ale jen když je Agile skutečný, ne rituál. Viz kapitoly 1.4, 11.1, 11.2, 10.6 a 11.3.

## Reference a další četba

- Kent Beck et al., *Manifesto for Agile Software Development* and its twelve principles (agilemanifesto.org, 2001).
- Ken Schwaber and Jeff Sutherland, *The Scrum Guide*.
- Kent Beck, *Extreme Programming Explained: Embrace Change*.
- David J. Anderson, *Kanban: Successful Evolutionary Change for Your Technology Business*.
- Mike Cohn, *User Stories Applied* and *Succeeding with Agile*.
- Jeff Patton, *User Story Mapping*.
- Stephen Denning, *The Age of Agile*.
- Matthew Skelton and Manuel Pais, *Team Topologies* (team design and descaling).
- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate* (evidence for agile/DevOps practices).
- U.S. Digital Service, *Digital Services Playbook*; UK Government, *Government Service Standard*.
