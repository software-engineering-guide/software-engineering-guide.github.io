# 2.18 Správa závislostí a dodavatelského řetězce

## Přehled a motivace

Otevřete lockfile projektu a spočítejte balíčky. Jste-li jako většina týmů, kód, který jste napsali, je tenká vrstva nad stovkami nebo tisíci [závislostí](https://en.wikipedia.org/wiki/Coupling_(computer_programming)), které jste nenapsali, plně jim nerozumíte a snadno je nezauditujete. Moderní webová služba si přitáhne framework, databázový ovladač, logovací knihovnu a serializační formát a každý z nich přitáhne další. Výsledkem je, že většina vašeho běžícího softwaru, často naprostá většina, pochází od cizích lidí z internetu. To není selhání. Je to obchod, který dovolí malému týmu dodat za týdny to, co dřív trvalo roky. Jde o to uzavírat ho s otevřenýma očima.

Dobře spravovat tento vypůjčený kód je samostatná inženýrská disciplína a tato kapitola je o jejím řemesle: jak závislosti vybíráte, připínáte, aktualizujete, reprodukujete sestavení a udržujete celý graf čitelný, jak roste. Stránka bezpečnostních hrozeb, kdy útočník graf záměrně otráví, je plně probrána v kapitole 4.2 o bezpečnosti aplikací. Zde jde o každodenní inženýrství: omezení verzí, lockfily, tranzitivní konflikty, kadenci aktualizací a vědomí, co je ve vašem softwaru. Zvládnete-li to, bezpečnost bude mnohem snazší, protože nelze bránit dodavatelský řetězec, který nevidíte.

U velkých týmů, a zvlášť v podnicích a státní správě, sázky rostou s rozsahem. Když si pět set repozitářů vybírá knihovny po svém, dostanete pět set mírně odlišných verzí téhož logovacího frameworku, licenci, kterou nikdo neschválil, a žádný způsob, jak odpovědět na „týká se nás to?“, když dopadne vážná zranitelnost. Podniky na to odpovídají schválenými knihovnami a sdílenými registry. Státní správa stále častěji mandáty: americký exekutivní příkaz (Executive Order) 14028 posunulo [soupis softwarových komponent](https://en.wikipedia.org/wiki/Software_supply_chain) (SBOM) a původ sestavení do základní úrovně pro software, který nakupuje. Organizace, které při příští krizi závislostí zůstanou klidné, jsou ty, které tuto práci udělaly dřív, než ji potřebovaly.

## Klíčové zásady

- Většina vašeho softwaru je kód, který jste nenapsali; odpovědnost za něj převezměte, i když jste ho nenapsali.
- Každá závislost je stejně tak trvalý závazek jako aktivum; přidávejte je záměrně, ne reflexivně.
- Verze připínejte lockfily, aby sestavení byla reprodukovatelná a deterministická, ne „co bylo ten den nejnovější“.
- Aktualizujte ve stálé kadenci po malých automatizovaných krocích, ne vzácnými děsivými skoky.
- Vězte přesně, co je ve vašem softwaru; co neumíte vyjmenovat, nemůžete zabezpečit ani licencovat.
- Dávejte přednost menšímu počtu dobře udržovaných závislostí před mnoha pohodlnými.
- Mějte pod kontrolou, odkud balíčky přicházejí; neověřený registr jsou otevřené dveře.

## Doporučení

### Pochopte verzování a omezujte ho záměrně

Zjistěte, jak váš ekosystém vyjadřuje verze, protože na tom stojí celé chování aktualizací. Většina správců balíčků používá nějakou podobu [sémantického verzování](https://en.wikipedia.org/wiki/Software_versioning) (SemVer), kde verze zní MAJOR.MINOR.PATCH: zvýšení patch slibuje jen opravy chyb, zvýšení minor přidává zpětně kompatibilní funkce a zvýšení major signalizuje nekompatibilní změny. Vaše deklarace závislostí pak stanoví omezení, například „kompatibilní s 4.x“ nebo „alespoň 2.3.0“, které řešiči říká, jak daleko se smí při výběru verzí toulat.

U volnosti a těsnosti těchto omezení buďte záměrní. Volné rozsahy přebírají opravy automaticky za cenu toho, že se do produkce vplíží minor vydání, které jste nikdy nezkontrolovali; těsné připnutí dává kontrolu za cenu ruční práce. Pragmatickou odpovědí pro většinu týmů je deklarovat v manifestu přiměřeně benevolentní rozsahy a přesně vyřešené verze pak zmrazit v lockfilu, takže se rozsah znovu vyhodnocuje jen při záměrné aktualizaci. SemVer berte jako slib, který se správci snaží dodržet, ne jako záruku, že ho vždy dodrží; „patch“ vydání vás stále může rozbít, a proto aktualizace testujete, místo abyste jim věřili.

### Commitujte lockfily a požadujte reprodukovatelná sestavení

Lockfile zaznamenává přesnou verzi a kryptografický otisk každého balíčku ve vašem grafu závislostí, přímých i tranzitivních. Commitujte ho do správy verzí (kapitola 2.6) a zacházejte s ním jako s plnohodnotnou součástí zdrojových kódů. Jeho úkolem je udělat ze sestavení funkci: tytéž vstupy dají pokaždé tentýž výstup, na každém stroji, letos i příští rok. Bez něj mohou dva inženýři, kteří spustí „install“ s týdenním odstupem, dostat jiný kód a chyba z produkce může být na notebooku, který ji sestavil, nereprodukovatelná.

Usilujte o skutečně [reprodukovatelná sestavení](https://en.wikipedia.org/wiki/Reproducible_builds), kde daný commit vždy dá artefakt s totožným chováním. V průběžné integraci (kapitola 8.1) instalujte striktně z lockfilu a sestavení shoďte, pokud se lockfile a manifest neshodují, místo abyste tiše řešili čerstvé verze. Otisky v lockfilu slouží dvojnásob: připínají chování a odhalují manipulaci, protože balíček, jehož obsah už neodpovídá zaznamenanému otisku, se nenainstaluje. Reprodukovatelnost je základ, na němž stojí vše ostatní v této kapitole.

### Tranzitivní závislosti a diamantové konflikty spravujte záměrně

Vaše přímé závislosti jsou jen ty, které jste jmenovali. Pod nimi leží mnohem větší graf tranzitivních závislostí, balíčků, na nichž závisí vaše balíčky, a tam žije většina rizik i překvapení. Klasickým selháním je diamantová závislost: knihovna A potřebuje verzi 1 sdílené utility, knihovna B verzi 2 a řešič musí smířit nemožný požadavek. Některé ekosystémy dovolují soužití více verzí a směňují disk a paměť za klid; jiné vynucují jedinou verzi a nechávají vás zprostředkovat konflikt.

Konflikty zviditelněte, místo abyste je nechali hnisat. Nástroji vypište celý strom závislostí a vysvětlete, proč je daný balíček přítomen a kdo ho přitáhl. Objeví-li se konflikt, řešte ho záměrně: povyšte opozdilce, připněte override nebo vypusťte závislost, jejíž požadavky nelze splnit. Sledujte růst grafu v čase, protože nekontrolované rozrůstání tranzitivních závislostí je pomalé hromadění [technického dluhu](https://en.wikipedia.org/wiki/Technical_debt), který se nakonec projeví jako neřešitelná aktualizace nebo zranitelnost, kterou bez přepisu nezáplatujete.

### Aktualizujte ve stálé kadenci automatizovanými pull requesty

Nejrizikovější strategií aktualizací je ta, do níž většina týmů sklouzne nechtěně: nikdy neaktualizovat a pak pod nouzovým tlakem aktualizovat vše naráz, když vás přinutí kritická zranitelnost. V tu chvíli jste roky pozadu, changelogy tvoří zeď a aktualizace je vícetýdenní projekt místo rutinní práce. Nápravou je kadence. Zaveďte automatizovaný aktualizátor závislostí (běžnými příklady jsou nástroje Dependabot a Renovate), který otevře pull request, kdykoli závislost dostane novou verzi, s přiloženým changelogem a výsledky testů.

Pak tok vylaďte, aby pomáhal, místo aby vás utopil. Proud jednotlivých pull requestů každé ráno naučí lidi je ignorovat, což je horší než žádná automatizace. Nízkorizikové aktualizace jako patch vydání seskupujte, nechte je automaticky sloučit, když testy projdou, a lidskou pozornost si nechte na zvýšení major verzí a cokoli, co se dotýká citlivé knihovny. Nastavte rytmus, který tým udrží, třeba týdenní revizi, aby aktualizace zůstala malou stálou daní místo vzácného bolestivého účtu. Právě zde se vyplácí silná strategie testování (kapitola 2.4), protože automatické aktualizace jsou bezpečné, jen pokud vaše testy zachytí, co rozbijí.

### Minimalizujte stopu a před přijetím vyhodnocujte

Každá závislost, kterou přidáte, je trvalý závazek: vůči jejím chybám, zranitelnostem, licenci, pokračujícímu zájmu správce a jejímu vlastnímu rostoucímu grafu podzávislostí. Nejlevnější ke správě je závislost, kterou jste nepřidali. Než sáhnete po balíčku, ptejte se, zda by nestačilo pár desítek řádků vlastního kódu, zvlášť u triviální funkčnosti. Historie ekosystémů balíčků je plná varovných příběhů, kdy byl odstraněn nebo ukraden maličký, hojně používaný balíček a rozbil polovinu internetu.

Když přijímáte, vyhodnoťte kandidáta jako dlouhodobý vztah, kterým je. Zkontrolujte zdraví údržby: nedávné commity, reagující správce, skutečnou historii vydání a víc než jednoho člověka s klíči. Zkontrolujte licenci a ověřte, že je na schváleném seznamu (kapitola 10.3). Zkontrolujte bezpečnostní historii, velikost a vlastní tranzitivní stopu, protože malá funkce nestojí za zavlečení stovky balíčků. Tato kritéria sepište, aby „máme to přidat?“ byl kontrolní seznam, který celý tým uplatňuje konzistentně, ne nálada.

### Vytvářejte SBOM a zachycujte původ sestavení

Na otázku „týká se nás tato zranitelnost?“ neodpovíte rychle, pokud už nevíte, co ve vašem softwaru je. SBOM je odpověď: strojově čitelný soupis všech komponent sestavení s verzemi a licencemi ve standardním formátu jako SPDX nebo CycloneDX. Generujte ho automaticky v pipeline sestavení, ukládejte ho vedle artefaktu a uchovávejte, dokud tento artefakt někde běží. Když přijde další titulková zranitelnost, dotaz nad SBOM promění týden zběsilého hledání v pětiminutovou zprávu.

Jděte o krok dál a zachycujte původ: podepsaný záznam odolný proti manipulaci o tom, jak byl artefakt sestaven, z kterého commitu zdrojů a jakou pipeline. Komunita [open source](https://en.wikipedia.org/wiki/Open-source_software) se sešla na rámci SLSA (Supply-chain Levels for Software Artifacts) jako odstupňovaném modelu přesně pro toto, který postupuje od „umíme popsat své sestavení“ k „umíme ho prokázat a důkaz odolá kompromitovanému systému sestavení“. Atestace dovolí spotřebiteli ověřit, že artefakt skutečně vzešel z vaší pipeline. U státních zakázek to stále častěji není volitelné; původ a SBOM jsou součástí nákupních mandátů, takže včasné vybudování této schopnosti vás udrží způsobilé podávat nabídky.

### Zdroje řiďte registry, zrcadly a vendoringem

Odkud balíčky pocházejí, je stejně důležité jako to, které vyberete. Táhnete-li při každém sestavení přímo z veřejného internetu, dědíte jeho výpadky, stažené verze i útočníky. Postavte interní registr balíčků nebo cachovací zrcadlo, které zastupuje veřejný ekosystém, aby sestavení byla rychlá, opakovatelná a odolná proti zmizení ze strany dodavatele. Registr je také přirozené místo vymáhání politiky: blokuje známé špatné verze, nová vydání drží krátce v karanténě a odmítá balíčky, které neprojdou licenčními nebo bezpečnostními bránami.

Registr nakonfigurujte pečlivě, abyste se vyhnuli dvěma konkrétním pastem. Záměna závislostí (dependency confusion) nastane, když nástroj sestavení, jemuž se nabízí soukromý interní i veřejný balíček téhož jména, stáhne útočníkův veřejný; bráníte se tím, že interní jména umístíte do vlastního oboru a interní balíčky výslovně připnete k internímu zdroji. [Typosquatting](https://en.wikipedia.org/wiki/Typosquatting) nastane, když škodlivý balíček používá jméno vzdálené jedním stiskem klávesy od oblíbeného a čeká na překlep; kurátorovaný registr se seznamem povolených ho zastaví u dveří. U malé sady kritických nebo pomalu se měnících závislostí zvažte vendoring, tedy vložení skutečných zdrojových kódů závislosti do vlastního repozitáře, takže sestavení nemá žádnou vnější závislost. Směňuje pohodlí aktualizací za úplnou kontrolu, což je občas přesně správné.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
| --- | --- | --- |
| Volné rozsahy verzí | Automatické opravy; málo ruční práce | Nezkontrolovaný kód se dostane do produkce; bez lockfilu nedeterministické |
| Striktní připnutí plus lockfile | Reprodukovatelná, auditovatelná sestavení | Vyžaduje záměrnou práci s aktualizacemi; může zaostávat v opravách |
| Agresivní kadence aktualizací | Malé, bezpečné kroky; vždy blízko aktuálnosti | Neustálý ruch; trvalá pozornost recenzentů |
| Vzácné hromadné velké aktualizace | Méně každodenních vyrušení | Děsivé, rizikové a drahé, když jsou vynucené |
| Mnoho pohodlných závislostí | Rychlé stavění funkcí | Velká plocha útoku; těžká údržba |
| Minimální stopa plus vendoring | Kontrola, malá plocha, žádné riziko u dodavatele | Víc kódu ve vlastnictví; aktualizace nesete sami |
| Přímo veřejný registr | Žádné nastavování | Výpadky, stažení, záměna a typosquatting |
| Interní registr a zrcadlo | Rychlost, vymáhání politiky, odolnost | Infrastruktura k provozu a údržbě |

Ústřední napětí je mezi rychlostí a kontrolou. Každá volba výše je tentýž knoflík z jiného úhlu: kolik vypůjčeného kódu budete aktivně řídit a kolik necháte přitéct na důvěru? Nakloníte-li se příliš ke kontrole, utopíte se v ruční revizi, zaostanete v bezpečnostních opravách a zpomalíte tým, který měly závislosti zrychlit. Nakloníte-li se příliš k rychlosti, jednoho dne se probudíte s neauditovatelným, neaktualizovatelným grafem a porušením licence, které neumíte vysvětlit právníkovi. Řešením je postoj, ne pevný bod: vše uzamkněte a reprodukujte, průběžně aktualizujte po malých krocích, minimalizujte, co berete na sebe, a politiku vymáhejte v místě, které ovládáte. Tato kombinace koupí rychlost i bezpečí a je to směna, kterou se ve velkém rozsahu vyplatí udělat.

## Otázky k diskusi s týmem

1. **Jaká je vaše skutečná kadence aktualizací a trvala by vynucená nouzová aktualizace hodiny, nebo týdny?** Většina týmů na to neodpoví poctivě, dokud je nepřinutí kritická zranitelnost. Tato kapitola bere stálé, automatizované aktualizování po malých krocích jako bezpečnou cestu a vzácnou velkou aktualizaci jako nebezpečnou, protože mezera, kterou necháte otevřít, je mezera, kterou budete pod tlakem sprintovat. Přineste doklady: kolik závislostí je o víc než jednu major verzi pozadu a jak dlouho skutečně trvala poslední podstatná aktualizace. Proberte, zda můžete zavést automatizovaný aktualizátor, jak budete seskupovat nízkorizikové změny, aby je lidé nepřestali vnímat, a jaké testování potřebujete, aby bylo automatické sloučení bezpečné. Odpověď by měla změnit, jak rozpočtujete inženýrský čas, a proměnit vzácnou krizi v rutinní týdenní daň. Je-li poctivá odpověď „týdny“, je to riziko, které je třeba pojmenovat teď, ne objevit uprostřed incidentu.

2. **Kdyby byla právě teď oznámena vážná zranitelnost v běžné knihovně, jak rychle byste vyjmenovali všechny postižené artefakty, které provozujete?** Na tuto otázku odpovídá SBOM a rychlost vaší odpovědi je přímým měřítkem zralosti dodavatelského řetězce. Bez soupisu vám zbývá procházet repozitáře a vyslýchat týmy, což trvá dny, které nemusíte mít, zatímco hodiny běží. Přineste konkrétní signál: generujete SBOM pro každé sestavení, kde je uložen a umíte se dnes skutečně dotazovat napříč všemi? Proberte, zda znáte nejen přímé závislosti, ale i tranzitivní graf, protože zranitelný balíček bývá ten, který jste nikdy nejmenovali. Odpověď určuje, zda bude příští incident dotaz, nebo požární poplach, a schopnost stojí za to vybudovat dřív, než ji budete potřebovat. Státní správa to teď právě proto vyžaduje.

3. **Jak rozhodujete, zda se nová závislost vyplatí, a uplatňuje každý tutéž laťku?** Tato kapitola tvrdí, že každá závislost je trvalým závazkem i pohodlím a že nejlevnější ke správě je ta, kterou jste nikdy nepřidali. Ve většině týmů je rozhodnutí neviditelné: inženýr potřebuje funkci, najde balíček a do oběda je v lockfilu bez jakékoli kontroly údržby, licence, bezpečnostní historie nebo stopy. Přineste z vlastního grafu příklady balíčků, u nichž si nikdo nepamatuje přijetí a dnes by je neobhájil. Proberte, zda by psaný kontrolní seznam hodnocení a seznam schválených knihoven (kapitola 10.3) pomohly, nebo jen přidaly tření, a kde leží čára mezi triviálními pomocníky, které byste si měli napsat sami, a skutečnou infrastrukturou, na níž se vyplatí záviset. Odpověď utváří dlouhodobou váhu, kterou tým nese, po jednom malém rozhodnutí.

4. **Skutečně řídíte tranzitivní závislosti, nebo jen ty, které jste jmenovali?** Většina rizika žije o úroveň níž, v balíčcích, které si přitáhly vaše balíčky, a diamantový konflikt, kdy dvě knihovny vyžadují neslučitelné verze sdílené utility, může zablokovat aktualizaci v nejhorší možnou chvíli. Ve velkém na tom záleží, protože jediný nezáplatovatelný tranzitivní balíček může zmrazit bezpečnostní opravu ve stovkách repozitářů, a protilehlý tah je skutečný: vytahovat a připínat celý graf stojí trvalé úsilí, zatímco přehlížení tuto námahu směňuje za pomalé hromadění dluhu, který vyplave jako neřešitelná aktualizace. Přineste doklady: umí nástroje vypsat celý strom a vysvětlit, proč je daný balíček přítomen a kdo ho přitáhl, a kolik různých verzí nejběžnějších knihoven dnes spolu žije? U podniků a státní správy doplňte, zda soupis a politika vůbec dosahují na tranzitivní komponenty, protože povinnost vědět, co je ve vašem softwaru, nic neznamená, je-li polovina grafu pro vás neviditelná. Odpověď říká, zda příští vynucená aktualizace bude rutinní sloučení, nebo vykopávky napříč týmy.

5. **Odkud vaše balíčky skutečně pocházejí a co útočníkovi brání nějaký vsunout?** Každé sestavení, které táhne přímo z veřejného internetu, dědí jeho výpadky, stažené verze a dva konkrétní útoky: záměnu závislostí, kdy nástroj sestavení stáhne veřejný balíček zastiňující váš soukromý, a typosquatting, kdy škodlivý balíček sedí jeden stisk klávesy od oblíbeného jména. U velkého týmu na tom záleží, protože jediné otrávené stažení se může rozšířit celým majetkem dřív, než si kdo všimne, a kompromis je skutečný: interní registr nebo cachovací zrcadlo dává místo pro politiku a odolnost proti dodavateli, ale je to infrastruktura, kterou někdo musí provozovat a udržovat aktuální. Přineste konkrétní signál: jsou interní jména balíčků v oboru a výslovně připnutá k internímu zdroji, existuje seznam povolených a dostává nové vydání krátkou karanténu, než ho lze použít? U státních a regulovaných odběratelů to svažte s postojem schváleného seznamu softwaru a žádného přímého internetu, který nákup stále častěji požaduje, a upřímně si přiznejte, zda by současné nastavení tu laťku dnes prošlo.

6. **Dokážete své artefakty skutečně reprodukovat a prokázat, jak byly sestaveny?** Commitovaný lockfile s kryptografickými otisky by měl ze sestavení udělat funkci, tytéž vstupy dávající tentýž výstup na každém stroji letos i příští rok, a původ by měl každému dovolit ověřit, že artefakt skutečně vzešel z vaší pipeline a commitu zdrojů. Záleží na tom, protože nereprodukovatelné sestavení mění produkční chybu v neřešitelnou záhadu a neumíte prokázat, že k manipulaci nedošlo, a protilehlým ohledem je úsilí proti jistotě: striktní instalace z lockfilu, podepsaná atestace a původ podle SLSA stojí nastavení a kázeň, kterým se tok „prostě nainstaluj nejnovější“ vyhne. Přineste doklady: selže průběžná integrace, když se lockfile a manifest neshodují, generujete a ukládáte pro každé sestavení SBOM a podepsaný záznam původu a ověřil kdo někdy jediný? U podniků a zvlášť u státní správy jsou původ a SBOM stále častěji součástí nákupních mandátů, takže poctivá odpověď rozhodne, zda zůstanete způsobilí podávat nabídky, nebo budete vyloučeni.

## Pohled podle sektoru

**Startup.** S maličkým týmem a bez platformní skupiny se opřete o výchozí nastavení a automatizaci místo procesu. Od prvního dne commitujte lockfily, zapněte automatizovaný aktualizátor, který seskupuje patch vydání a automaticky slučuje po zelených testech, a držte jedno lehké pravidlo pro přidávání balíčků: dávejte přednost nudným, dobře udržovaným knihovnám a u maličkých se dvakrát zamyslete. Interní registr zatím nepostavíte a to je v pořádku, ale už samotné commitované otisky vás chrání: otrávená verze se prostě nenainstaluje.

**Malá firma.** Nemáte specialistu na závislosti a máte těsný rozpočet, proto si kázeň kupte, místo abyste ji stavěli. Spoléhejte na automatizaci aktualizací, kterou už nabízí vaše hostingová a kódová platforma, držte se malé sady zralých knihoven, aby aktualizace zůstaly levné, a v pipeline používejte bezplatný generátor SBOM, abyste uměli odpovědět na „týká se nás to?“ bez personálu na to. Vzácnou pozornost věnujte kontrole licencí a tomu, abyste nepřijímali triviální balíčky, které byste napsali tuctem řádků sami.

**Podnik.** Problémem je konzistence napříč mnoha týmy: sdílený interní registr, který zrcadlí veřejný ekosystém a na jednom místě vymáhá politiku licencí, zdrojů a verzí, plus kurátorovaná sada zlatých knihoven jako výchozí a zdokumentovaná cesta výjimek pro cokoli jiného. Vydávejte SBOM pro každé sestavení do centrálního úložiště, aby jeden dotaz odpověděl na vaši expozici v celém majetku, koordinované aktualizace rozvádějte automatizovanými pull requesty a zdraví závislostí berte jako měřené a řízené portfolio, ne náhodu jednotlivých repozitářů.

**Státní správa.** Vše utvářejí pravidla nákupu a veřejná odpovědnost. Od dodavatelů požadujte s každým vydáním strojově čitelný SBOM a původ sestavení podle SLSA, interně dovolte instalovat jen ze schváleného seznamu softwaru obsluhovaného zrcadlem bez přímé cesty na veřejný internet a upřednostňujte závislosti se stabilní údržbou a jasnou licencí, protože systém může běžet patnáct let a po celou dobu musí jít záplatovat. Migrace na konci životnosti plánujte záměrně, ne jako nouze, a uchovávejte záznamy, které auditorovi dovolí vystopovat každý dodaný artefakt zpět ke zdroji.

## Příklady

**Startup.** Šestičlenný startup dodává webovou aplikaci postavenou na frameworku, platební knihovně a zhruba devíti stech tranzitivních balíčků, které nikdy neprohlédl. Platformní tým si dovolit nemůže, a tak se opírá o automatizaci: lockfily commitované od prvního dne, automatizovaný aktualizátor, který seskupuje patch vydání a slučuje je po zelených testech, a měsíční hodina na posouzení nahromaděných zvýšení major verzí. Jejich pravidlo pro přidávání závislostí o jednom odstavci zní hlavně „dávejte přednost nudným, dobře udržovaným knihovnám a u maličkých se dvakrát zamyslete“. Když byl jeden oblíbený balíček kompromitován, jejich commitované otisky v lockfilu znamenaly, že otrávená verze se prostě nenainstalovala, a o incidentu si jen přečetli, místo aby ho prožili.

**Podnik.** Banka se čtyřmi sty repozitáři provozuje interní registr balíčků, který zrcadlí veřejný ekosystém a na tom místě vymáhá politiku. Výchozí je kurátorovaná sada zlatých knihoven, jeden schválený logovací framework, jeden HTTP klient, jeden parser JSON, a vše ostatní vyžaduje zdokumentovanou výjimku. Model inner source dovoluje komukoli přispívat do sdílených knihoven, zatímco jejich zdraví vlastní malá platformní skupina. Koordinované aktualizace rozvedou bezpečnostní záplatu všemi čtyřmi sty repozitáři automatizovanými pull requesty během několika dnů a každé sestavení vydá SBOM do centrálního úložiště. Když je oznámena kritická zranitelnost, spustí jeden dotaz a svou expozici znají dřív, než skončí zpravodajský cyklus.

**Státní správa.** Federální úřad nakupuje software pod požadavky na původ a SBOM odvozenými z Executive Order 14028. Dodavatelé musejí s každým vydáním dodat strojově čitelný SBOM a doložit původ sestavení podle rámce SLSA, aby úřad mohl ověřit, že každý artefakt vzešel z deklarovaného zdroje. Interně smějí vývojáři instalovat jen ze schváleného seznamu softwaru obsluhovaného interním zrcadlem bez přímé cesty na veřejný internet. Volby řídí dlouhodobá udržitelnost: upřednostňují závislosti se stabilní údržbou a jasnou licencí, protože systém může běžet patnáct let a po celou dobu musí jít záplatovat. Když komponenta dosáhne konce životnosti, nahradí ji plánovaná migrace, ne nouzový zásah.

## Obchodní zdůvodnění: motivace, ROI a TCO

Výnos z kázně v závislostech se měří hlavně pohromami, které se nikdy nestanou. Commitovaný lockfile a reprodukovatelné sestavení stojí zavést skoro nic a odstraní celou třídu vad „na mém stroji to funguje“ i nereprodukovatelné produkční chyby, z nichž každá může spálit dny seniorního inženýrského času. Automatizovaná kadence aktualizací mění občasnou vícetýdenní nouzovou aktualizaci, která zastaví roadmapu a vyčerpá tým, ve stálé tiché bzučení malých sloučených změn. Napříč portfoliem mnoha repozitářů je tento posun od vzácného a obřího k častému a maličkému jednou z procesních změn s největší pákou, jaké inženýrská organizace má.

Argument o celkových nákladech vlastnictví je o tom, co nesete roky, ne co utratíte v tomto sprintu. Nespravované závislosti narůstají potichu: zastaralé verze, které už nelze aktualizovat bez přepisu, licence vytvářející právní expozici, kterou nikdo neocenil, a graf tak zamotaný, že jediná potřebná záplata spustí kaskádu nekompatibilních změn. Cena za to, že jste to neudělali, dorazí naráz a v nejhorší chvíli, během bezpečnostního incidentu, auditu nebo vynucené migrace, kdy účet za roky odkládané údržby přijde splatný i s úroky. Argument vedení předložte v jeho jazyce: reprodukovatelná sestavení snižují náklady incidentů, SBOM zkracuje reakci na zranitelnosti z dnů na minuty a schválené knihovny s původem vás udrží způsobilé pro regulované a státní zakázky, z nichž byste jinak byli vyloučeni.

## Antivzory a úskalí

- **Žádný lockfile nebo necommitovaný:** sestavení řeší vše pokaždé znovu, takže nikdo spolehlivě nereprodukuje, co se dodalo nebo co se rozbilo.
- **Plovoucí „latest“ v produkci:** cokoli registr v tu minutu podával, stane se vaším vydáním, nezkontrolované a nevystopovatelné.
- **Neaktualizovat, dokud vás nepřinutí:** roky posunu se zhroutí do jedné děsivé, vysoce rizikové nouzové aktualizace pod tlakem zranitelnosti.
- **Únava z aktualizačního bota:** neseskupený proud pull requestů naučí tým ignorovat všechny, i ty naléhavé.
- **Rozrůstání závislostí:** reflexivní přidávání balíčků pro triviální funkce, čímž roste neudržovatelný graf a široká plocha útoku.
- **Žádný soupis:** bez SBOM znamená odpověď na „týká se nás to?“ dny ruční archeologie napříč repozitáři.
- **Slepá důvěra ve veřejný registr:** přímé stahování vás vystavuje výpadkům, staženým verzím, záměně závislostí a typosquattingu.
- **Přehlížení tranzitivních závislostí:** řídit jen to, co jste jmenovali, zatímco většina rizika se skrývá o úroveň níž.
- **Neprověřené licence:** zatahování kódu, jehož licence je v rozporu s tím, jak dodáváte, objevené až při auditu nebo akvizici.

## Model zralosti

- **Úroveň 1 (Zahájení):** Závislosti se přidávají volně bez hodnocení. Není commitovaný lockfile, sestavení nejsou reprodukovatelná, aktualizace probíhají jen při vynucených nouzích a nikdo neumí vyjmenovat, co software obsahuje.
- **Úroveň 2 (Rozvoj):** Některé týmy commitují lockfily a mají většinou reprodukovatelná sestavení a trocha automatizace otevírá aktualizační pull requesty, ale praxe je od repozitáře k repozitáři nekonzistentní. Povědomí o licencích a tranzitivním riziku je neformální, bez sdílené politiky, soupisu nebo kontroly nad tím, odkud balíčky přicházejí.
- **Úroveň 3 (Standardizace):** Praxe jsou zdokumentované a vymáhané v celé organizaci. Automatizovaný aktualizátor běží ve stálé kadenci s rozumným seskupováním, sestavení instalují striktně z lockfilů a selžou, když se lockfile a manifest neshodují, pro každé sestavení se generuje SBOM, interní registr vymáhá politiku zdrojů a licencí a nové závislosti se hodnotí proti psanému kontrolnímu seznamu, který uplatňuje každý tým.
- **Úroveň 4 (Řízení):** Majetek závislostí se měří a řídí daty proti základním hodnotám. Sledujete zaostávání verzí (kolik závislostí je o víc než jednu major verzi pozadu), průměrnou dobu záplatování kritické zranitelnosti napříč všemi artefakty, míry sloučení automatických aktualizací, pokrytí SBOM jako procento dodaných sestavení a počet nevyřešených diamantových konfliktů a výjimek z politiky. Tyto metriky slouží jako brány vydání a určují, kam vložit úsilí, takže aktualizace a nápravu řídí doklady, ne ten, kdo křičí nejhlasitěji.
- **Úroveň 5 (Orchestrace):** Správa závislostí se průběžně zlepšuje a je začleněná napříč organizací. Původ sestavení a atestace se zachycují a ověřují, SBOM jsou dotazovatelné v celém portfoliu pro okamžitou reakci na zranitelnosti, koordinované aktualizace se automaticky rozvádějí mnoha repozitáři, zlaté knihovny jsou kurátorované a sdílené jako inner source a celý systém se přizpůsobuje, jak se mění ekosystém, hrozby a nákupní mandáty.

## Náměty k diskusi

1. Kde je pro váš tým správná čára mezi napsáním malé utility a přijetím závislosti na ni?
2. Jak volná nebo těsná by měla být omezení verzí a liší se odpověď pro aplikace a publikované knihovny?
3. Měly by se nízkorizikové patch aktualizace slučovat automaticky po zelených testech a co by vaše testovací sada k tomu potřebovala?
4. Stojí interní registr nebo zrcadlo za provozní náklady vzhledem k velikosti a rizikovému profilu vaší organizace?
5. Jak byste určili priority, které závislosti vendorovat pro maximální kontrolu a které nechat na veřejném registru?
6. Co by bylo třeba, abyste začali tento kvartál generovat a skutečně používat SBOM pro každý dodávaný artefakt?

## Hlavní poznatky

- Většina vašeho softwaru je vypůjčený kód; jeho dobrá správa je jádrová inženýrská disciplína, ne dodatečná myšlenka.
- Commitujte lockfily a požadujte reprodukovatelná, deterministická sestavení, aby tytéž vstupy vždy dávaly tentýž výstup.
- Aktualizujte průběžně po malých automatizovaných krocích místo vzácných vynucených děsivých skoků.
- Závislosti přidávejte záměrně proti psané laťce; nejlevnější ke správě je ta, kterou jste nikdy nepřijali.
- Generujte SBOM a zachycujte původ, abyste vždy věděli, co ve vašem softwaru je a odkud to přišlo.
- Zdroje řiďte interním registrem, který brání záměně, typosquattingu a selhání dodavatele.

## Reference a další četba

- U.S. Executive Order 14028, *Improving the Nation's Cybersecurity* (2021)
- National Institute of Standards and Technology (NIST), *Secure Software Development Framework* (SP 800-218)
- SLSA (Supply-chain Levels for Software Artifacts) framework specification, Open Source Security Foundation
- OWASP CycloneDX specification and the SPDX specification, for SBOM formats
- Tom Preston-Werner, *Semantic Versioning Specification (SemVer)*
- The Reproducible Builds project documentation
- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate: The Science of Lean Software and DevOps*
