# 9.1 Site reliability engineering

## Přehled a motivace

[Site reliability engineering](https://en.wikipedia.org/wiki/Site_reliability_engineering) (SRE) uplatňuje postupy softwarového inženýrství na provoz produkčních systémů. Místo aby provoz pojímal jako ruční práci řízenou tikety a oddělenou od vývoje, pojímá SRE spolehlivost jako inženýrský problém, který se řeší kódem, měřením a jasnými cíli služeb. Jádrová myšlenka, kterou zpopularizoval Google, ale dnes je rozšířená, je prostá: lidé, kteří udržují systémy v chodu, by měli většinu času trávit budováním automatizace a zlepšováním systémů, ne tím, že znovu a znovu ručně hasí stejná selhání.

U velkých týmů na tom záleží, protože měřítko zvyšuje hodnotu spolehlivosti i cenu toho, když se nepovede. Když jedna služba obsluhuje miliony uživatelů nebo tisíce interních spotřebitelů, hodina výpadku znamená ztracené tržby, zmeškané transakce a nahlodanou důvěru. Ruční provoz, který obstojí u hrstky serverů, se rozpadne pod stovkami služeb a [průběžným nasazováním](https://en.wikipedia.org/wiki/Continuous_deployment). SRE vám dává sdílený jazyk spolehlivosti, způsob, jak učinit kompromis mezi dodáváním funkcí a udržováním stability výslovným, a způsob, jak tuto hranici držet konzistentně napříč mnoha týmy.

Podnikové a státní prostředí přidává další váhu. Regulovaná odvětví jako bankovnictví, zdravotnictví a veřejné služby často nesou zákonné nebo smluvní závazky dostupnosti, požadavky auditu a malou toleranci k výpadkům, které zasahují občany nebo bezpečnost. Státní digitální služby stále častěji zveřejňují své cíle spolehlivosti a data o výkonu otevřeně. SRE vám dává přísný a na dokladech založený způsob, jak definovat, co znamená „dostatečně spolehlivý“, poctivě to měřit a hájit inženýrské priority před vedením a dozorovými orgány daty, ne názorem.

*Viz také:* kapitolu 9.2 (observabilita a monitorování), kapitolu 9.3 (řízení incidentů) a kapitolu 3.5 (škálovatelnost, výkon a odolnost).

## Klíčové zásady

- **Spolehlivost je nejdůležitější funkce.** Systém, který nefunguje, je bezcenný bez ohledu na počet funkcí, ale dokonalá spolehlivost není dosažitelná ani nestojí za svou cenu.
- **Definujte spolehlivost měřitelnými cíli.** Indikátory úrovně služeb (SLI), cíle (SLO) a dohody (SLA) mění vágní očekávání v čísla, na nichž se všichni mohou shodnout.
- **100 procent je špatný cíl.** Uživatelé nerozliší velmi spolehlivý systém od dokonale spolehlivého, proto miřte na „dostatečně spolehlivý“ a zbývající rozpočet utraťte za rychlost.
- **Rozpočty chyb slaďují pobídky.** Mezera mezi SLO a 100 procenty je rozpočet rizika, který sdílejí vývojáři i provozovatelé a který nahrazuje hádky aritmetikou.
- **Dřina je nepřítel.** Opakovaná, ruční, automatizovatelná provozní práce se má měřit, omezit stropem a systematicky odstraňovat.
- **Automatizujte záměrně.** Automatizace je způsob, jak malý tým provozuje velký systém; investice do ní je plnohodnotnou inženýrskou činností.
- **Bezvinné učení.** Selhání se berou jako příležitost zlepšit systémy a procesy, ne trestat jednotlivce.

## Doporučení

### SLI, SLO a SLA definujte záměrně

Začněte z pohledu uživatele. **[Indikátor úrovně služby](https://en.wikipedia.org/wiki/Service-level_indicator)** je kvantitativní míra chování služby, například podíl požadavků obsloužených pod 300 milisekund nebo zlomek úspěšných odpovědí. Vyberte malý počet SLI, které opravdu odrážejí spokojenost uživatelů: běžné jsou dostupnost, latence, správnost a čerstvost. **[Cíl úrovně služby](https://en.wikipedia.org/wiki/Service-level_objective)** je cílová hodnota nebo rozmezí pro SLI, například „99,9 procenta požadavků uspěje v klouzavém okně 28 dnů“. **[Dohoda o úrovni služby](https://en.wikipedia.org/wiki/Service-level_agreement)** je smlouva s důsledky (vrácení peněz, pokuty) navázaná na slíbenou úroveň. SLO držte přísnější než SLA, abyste dostali varování dřív, než porušíte závazek. SLO zveřejňujte, čtvrtletně je přezkoumávejte a berte je jako živé dokumenty, které se s poznáním zpřísňují nebo uvolňují.

### Zaveďte rozpočty chyb a vynucujte je

Rozpočet chyb je `100 % minus SLO`. Je-li vaše SLO 99,9 procenta, rozpočet je 0,1 procenta nespolehlivosti za okno, zhruba 43 minut za měsíc. Utrácejte ho za plánované riziko: agresivní vydání, experimenty a řízené testy selhání. Je-li rozpočet zdravý, týmy mohou dodávat rychle. Dojde-li, pravidlo by mělo automaticky posunout priority k práci na spolehlivosti a pozastavit rizikové změny, dokud se systém nezotaví. Síla rozpočtu chyb je v tom, že se na něm shodnete předem, takže v okamžiku výpadku odpadají emoce a politika.

### Měřte a snižujte dřinu

Dřina je provozní práce, která je ruční, opakovaná, automatizovatelná, taktická a roste spolu se systémem. Sledujte procento času SRE stráveného dřinou a stanovte strop, obvykle kolem 50 procent, aby aspoň polovina inženýrského času šla do trvalých zlepšení. Veďte backlog projektů na snižování dřiny, řaďte je podle frekvence krát náklad a zrušení opakovaného úkolu oslavte stejně jako dodání nové funkce. **Mandát k automatizaci** to činí výslovným: jakýkoli ruční postup, který provedete víckrát než stanovený počet, se stává kandidátem na automatizaci nebo samoobslužný nástroj.

### Plánujte kapacitu a prognózujte poptávku

Modelujte očekávanou zátěž z historických trendů, plánovaných spuštění a obchodních prognóz. Spojte prognózy organického růstu s jednorázovými událostmi, jako jsou marketingové kampaně, daňové termíny nebo období přihlašování k dávkám, na nichž ve státní správě velmi záleží. Udržujte rezervu nad špičkou, předpoklady ověřujte zátěžovým testem a automatizujte škálování, kde to jde, přičemž pro velké závazky udržujte lidmi revidovaný [plán kapacity](https://en.wikipedia.org/wiki/Capacity_planning). Sledujte dodací lhůty zřizování, aby vás nedostatek nikdy nezaskočil.

### Spolehlivost berte jako funkci se skutečnou cenou

Každá další „devítka“ dostupnosti obvykle stojí v redundanci, testování a provozní vyspělosti mnohem víc než ta před ní. Učiňte cenu devítek výslovnou, aby vlastníci produktu volili cíl s otevřenýma očima. Navrhujte na postupné zhoršování služby, aby částečná selhání dávala omezenou službu místo úplných výpadků. Do redundance a převzetí investujte úměrně SLO, ne rovnoměrně do všech komponent.

### Zvolte organizační model SRE

Neexistuje jediná správná struktura. **Centralizovaný** tým SRE dává konzistenci, hlubokou odbornost a sdílené nástroje, ale může se stát úzkým hrdlem nebo skládkou cizích problémů. **Vestavěný** model umisťuje SRE do produktových týmů kvůli těsné spolupráci, ale hrozí nekonzistence a izolace. Mnoho velkých organizací používá hybrid: centrální platformový a standardizační tým a k tomu vestavěné inženýry spolehlivosti s jasným modelem zapojení, který určuje, kdy se služba kvalifikuje pro podporu SRE a jakou laťku produkční připravenosti musí nejprve překonat.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| Přísná SLO (víc devítek) | Vyšší důvěra uživatelů, plnění smluv | Rostoucí náklady, pomalejší dodávání funkcí |
| Volná SLO (méně devítek) | Rychlejší dodávání, nižší náklady | Riziko odchodu uživatelů a sankcí SLA |
| Centralizované SRE | Konzistence, sdílená odbornost | Úzká hrdla, odstup od produktu |
| Vestavěné SRE | Těsná spolupráce, kontext | Nekonzistence, obtížné obsazení |
| Velká investice do automatizace | Škáluje, snižuje dřinu | Počáteční náklady, automatizace sama může selhat |

Inženýrství spolehlivosti je ve skutečnosti o moudrém utrácení konečných zdrojů. Honba za další devítkou, kterou uživatelé ani nevnímají, plýtvá penězi, které by mohly financovat funkce nebo snížit ceny. Jděte opačným směrem a podinvestujte systém, jehož selhání působí skutečnou škodu, a je to nedbalost. Rámec rozpočtu chyb existuje právě proto, aby tento kompromis byl viditelný a vyjednatelný, ne skrytý a sporný. Kompromis organizačního modelu je stejně skutečný: správná odpověď závisí na velikosti firmy, inženýrské zralosti a na tom, jak jednotné jsou vaše služby.

## Otázky k diskusi s týmem

1. **Které přesné SLI odráží to, co vaši uživatelé skutečně pociťují, a dokážete doložit, že to není marnivá metrika?** Vyberte-li špatný indikátor, každý dashboard svítí zeleně, zatímco uživatelé trpí, a to je past marnivého SLI, před níž tato kapitola varuje. Do diskuse přineste skutečná data: měřte tutéž cestu uživatele ze skutečné cesty požadavku (od přihlášení po dashboard, od pokladny po potvrzení), ne CPU serveru nebo kontrolu zdraví backendu. U velkého týmu se jedno špatné SLI šíří: zdědí ho desítky služeb, upozornění se spouštějí na špatnou věc a rozpočet chyb přestává cokoli znamenat. V podnikovém a státním prostředí, kde SLA nese vrácení peněz nebo dopad na občany, je vaše SLI dokladem, který hájíte před auditory, takže musí přímo navazovat na úspěch viditelný uživateli. Neumíte-li od čísla vést čáru ke zkušenosti uživatele, číslo nahraďte.

2. **Co musí služba prokázat, než ji váš tým SRE vezme do pohotovosti, a kdo řekne ne?** Bez laťky produkční připravenosti se centrální tým SRE stane skládkou každé nestabilní služby a utopí se v cizím technickém dluhu. Sepište vstupní kritéria: vlastněné SLO, funkční runbooky, akční upozornění, rezerva kapacity a prokázaná cesta nasazení a návratu. U velké organizace je tento model zapojení tím, co brání týmu spolehlivosti stát se úzkým hrdlem, které zpomaluje všechny. V regulovaném prostředí slouží revize připravenosti zároveň jako kontrola, kterou můžete ukázat dozorovým orgánům. Rozhodněte, kdo má pravomoc přijetí odmítnout, protože laťka, kterou nikdo nevynucuje, není laťka, a odpověď rozhoduje, zda SRE škáluje, nebo se pod zděděnou bolestí zhroutí.

3. **Jak daleko dopředu přednastavujete kapacitu pro svou největší předvídatelnou špičku a znáte svou dodací lhůtu zřizování?** Předpoklad, že cloudová pružnost je okamžitá a nekonečná, zve k nedostatku přesně ve špičkách, na nichž záleží nejvíc, a tyto špičky (daňové termíny, období přihlašování, výprodeje) jsou chvíle, kdy je selhání nejviditelnější a nejdražší. Přineste čísla: historickou špičkovou zátěž, prognózovaný růst, násobek, na který zátěžově testujete, a skutečnou dodací lhůtu pro získání velké rezervované kapacity nebo specializovaných instancí. U státních sezonních služeb může být špička několikanásobkem běžné zátěže a je politicky nepominutelná, takže předzřízení týdny dopředu je lepší než doufat, že autoškálování stíhá. Odpověď by měla stanovit konkrétní kalendář: kdy zátěžově testujete, kdy zamknete kapacitu a kdo vlastní rozhodnutí o spuštění.

4. **Co se skutečně stane, když vám dojde rozpočet chyb, a kdo má postavení to vynutit?** Rozpočet chyb, na který se po vyčerpání nikdy nereaguje, je jen ozdoba, a okamžik výpadku je nejhorší čas vyjednávat pravidlo od nuly. Protilehlý tah je skutečný: přislíbené spuštění, termín tržeb nebo veřejné oznámení budou silně tlačit proti zmrazení rizikových změn. Přineste data o rychlosti spalování, předem dohodnutý text pravidla a záznam posledních několika případů porušení rozpočtu, abyste viděli, zda zmrazení skutečně vydrželo. U velkého týmu rozpočet slaďuje pobídky jen tehdy, dědí-li každá skupina stejné vynucování, proto předem rozhodněte, kdo podepisuje výjimku a jak se zaznamenává. V podnikovém a státním prostředí, kde SLA nese sankce nebo dopad na občany, se stopa po výjimce stává auditním artefaktem, takže odpovědného vlastníka jmenujte teď, ne improvizujte, až bude rozpočet pryč.

5. **Jaký podíl týdne vašeho týmu SRE tvoří dřina a je to měřené číslo, nebo pocit?** Dřina, kterou nikdo nepočítá, se potichu rozpíná, až tým tráví veškerý čas hašením a žádný budováním trvalých zlepšení, což je přesně past, z níž má SRE uniknout. Napětím je, že měření dřiny je samo práce a inženýři pod tlakem termínů se brání zapisovat, kam jim hodiny mizí. Přineste poctivý vzorek: týden či dva sledovaného času proti sdílené definici dřiny (ruční, opakovaná, automatizovatelná, taktická a rostoucí se systémem) a k tomu backlog projektů automatizace seřazený podle frekvence krát náklad. U velké organizace strop 50 procent něco znamená jen tehdy, je-li hlášen a hájen tým po týmu, proto se dohodněte, kdo číslo přezkoumává a co se stane, když ho tým překročí. V regulovaném a státním kontextu strop dřiny uvolňuje vzácné specialisty pro kontrolní a auditní práci, kterou ruční provoz vytlačuje, takže údaj o dřině berte jako signál kapacity, který má vidět vedení.

6. **Který organizační model SRE provozujete a jaký doklad by vám řekl, že přestal sedět?** Centralizovaný tým dává konzistenci a sdílené nástroje, ale může se stát úzkým hrdlem; vestavěný model dává kontext, ale sklouzává do nekonzistence; hybrid, na němž se většina velkých organizací ustálí, potřebuje jasný model zapojení, jinak zdědí slabiny obou. Přineste signály, které odhalují napětí: jak dlouho služby čekají na podporu SRE, jak moc se mezi týmy liší praxe spolehlivosti a zda se vestavění inženýři necítí odříznutí od profesní komunity. Správná odpověď závisí na velikosti firmy, inženýrské zralosti a na tom, jak jednotné jsou vaše služby, proto ji s jejich změnami přezkoumávejte, místo abyste první volbu brali jako trvalou. U podniku nebo úřadu s mnoha týmy a přísnými požadavky na jednotnost obvykle centrální skupina pro standardy a platformu plus vestavění inženýři spolehlivosti vyvažuje konzistenci s místním kontextem, ale jen je-li model zapojení a laťka produkční připravenosti sepsány a někdo je vlastní.

## Pohled podle sektoru

**Startup.** S hrstkou inženýrů a bez rezervy na vyhrazený tým spolehlivosti zvolte jediné SLO na cestě uživatele, na níž záleží nejvíc, a pohotovost sdílejte napříč celým týmem. Opřete se o spravované služby a vestavěné monitorování poskytovatele cloudu místo budování observability infrastruktury a pište krátké postmortemy do sdíleného dokumentu, aby opravy držely. Tady záleží na rychlosti víc než na procesu: volné SLO, které opravdu vynucujete, poráží propracované, které nikdo nehlídá.

**Malá firma.** Bez specialisty na provoz spolehlivosti ji berte jako disciplínu, do které se nakupujete přes platformu: hostované monitorování dostupnosti, spravované databáze a nástroje stavové stránky místo vlastního stacku. Stanovte jedno či dvě SLO navázaná na transakce, které platí účty, a poctivě rozhodněte, která selhání by vás stála zákazníka. Odolnost nakupujte tam, kde je to levnější než ji budovat, a provozní zátěž držte tak lehkou, aby ji stávající inženýři unesli vedle práce na funkcích.

**Podnik.** Výzvou je konzistence napříč mnoha týmy: sdílený slovník SLO, společné pravidlo rozpočtu chyb a laťka produkční připravenosti, kterou každá služba překoná, než ji SRE vezme do pohotovosti. Centrální skupina pro platformu a standardy plus vestavění inženýři spolehlivosti udržují praxi jednotnou, aniž by se staly úzkým hrdlem, a správa potřebuje, aby se rozpočty chyb hlásily a vynucovaly všude stejně. Observability infrastrukturu a investici do automatizace rozpočtujte výslovně a spolehlivost řiďte jako portfolio s metrikami, které vedení vidí.

**Státní správa.** Veřejné služby často nesou zveřejněné cíle dostupnosti, zákonné závazky a auditní povinnosti, takže SLO a rozhodnutí o rozpočtu chyb se stávají záznamy, které hájíte před dozorovými orgány. Pravidla zadávání zakázek mohou omezit, jaké monitorování a hosting smíte použít, a očekávání transparentnosti vás tlačí zveřejňovat data o spolehlivosti na veřejném stavovém dashboardu. Extrémní sezonní špičky, jako daňové termíny a období přihlašování k dávkám, plánujte týdny dopředu a udržujte bezvinnou kulturu postmortemů, aby veřejná selhání vedla ke zlepšení systému, ne k obviňování jednotlivců.

## Příklady

**Startup.** Desetičlenný startup provozuje jednu webovou aplikaci a pohotovost sdílí tři inženýři. Místo budování týmu spolehlivosti, který si nemůže dovolit, zvolí jediné smysluplné SLO: 99,5 procenta úspěšnosti cesty od přihlášení po dashboard měřené ze skutečných požadavků uživatelů. Když rozpočet začne ukrajovat nestabilní API třetí strany, tým stráví pátek přidáním opakování a cache místo dodání další funkce a pak napíše dvouodstavcový postmortem do sdíleného dokumentu, aby oprava držela.

**Podnik.** Globální platební firma nastaví pro své transakční API SLO dostupnosti 99,99 procenta, což dává rozpočet chyb zhruba čtyři minuty za měsíc. Centrální platformový tým SRE vlastní sdílenou [observabilitu](https://en.wikipedia.org/wiki/Observability_(software)), nástroje pro incidenty a pravidlo rozpočtu chyb, zatímco vestavění inženýři spolehlivosti pracují uvnitř každé produktové skupiny. Když nová funkce pro odhalování podvodů spálí za týden polovinu měsíčního rozpočtu, předem dohodnuté pravidlo zmrazí nekritická vydání, dokud práce na spolehlivosti neobnoví rezervu. Vedoucí to přijmou bez diskuse, protože pravidlo předem schválili.

**Státní správa.** Národní daňový úřad provozuje online službu podávání přiznání s extrémními sezonními špičkami kolem ročního termínu. Jeho tým SRE prognózuje poptávku z minulých let plus změny populace a politiky, zátěžově testuje na několikanásobek běžné špičky a kapacitu předzřizuje týdny dopředu. Veřejná SLO pro dostupnost a latenci stránek jdou na stavový dashboard. Bezvinná kultura [postmortemů](https://en.wikipedia.org/wiki/Postmortem_documentation) (přezkoumávání selhání za účelem zlepšit systémy, ne přiřadit vinu jednotlivcům) a mandát k automatizaci vytrvale snižují ruční zásahy, které kdysi ovládaly období podávání, a uvolňují lidi, aby systém zlepšovali, místo aby ho jen ošetřovali od termínu k termínu.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost SRE pochází ze tří zdrojů: předejité výpadky, méně provozní práce a rychlejší bezpečné dodávání. Výpadek velké služby může stát tisíce až miliony za hodinu na ztracených tržbách, pokutách a nápravě, takže i skromné zisky spolehlivosti tým rychle zaplatí. Snižování dřiny mění opakované ruční náklady v jednorázovou investici do automatizace, takže celkové náklady vlastnictví s růstem měřítka klesají, místo aby rostly s ním. Rozpočty chyb dovolují byznysu dodávat rychleji, když je spolehlivost zdravá, a získat tak hodnotu funkcí, kterou by příliš opatrný provoz nechal ležet.

Náklady přijetí jsou skutečné. SRE potřebuje zkušené inženýry, observability infrastrukturu a kulturní změnu, která soutěží s termíny funkcí. Cena nepřijetí je však ve velkém vyšší: neomezený počet lidí v provozu, nepředvídatelné výpadky, vyhoření a odchody lidí a reputační škoda, kterou je těžké vyčíslit, ale snadné utrpět. Argument postavte pro vedení tak, že SRE rámujete jako řízení rizik s měřitelnou návratností. Předložte současné náklady incidentů a ručního provozu, cíle SLO navázané na obchodní závazky a plánované snížení obojího. Argument ukotvěte na rozpočtu chyb jako nástroji správy, který dává vedení páku nad kompromisem spolehlivosti a rychlosti.

## Antivzory a úskalí

- **SRE jako přejmenovaný provoz.** Přejmenovat provozní tým bez inženýrského času, mandátu k automatizaci a pravomoci vracet věci nic nezmění.
- **Cílení na 100 procent.** Honba za dokonalou spolehlivostí plýtvá penězi a blokuje dodávání kvůli ziskům, které uživatelé nevnímají.
- **Marnivá SLI.** Měření CPU serveru místo úspěchu viditelného uživateli dává čísla, která vypadají dobře, zatímco uživatelé trpí.
- **Rozpočty chyb bez zubů.** Rozpočet, který se po vyčerpání nikdy nevynutí, je jen ozdoba.
- **Dřina bez měření.** Nesledujete-li dřinu, potichu sežere tým, až žádná práce na zlepšení neprobíhá.
- **SRE jako skládka.** Centralizované týmy, které zdědí každou nestabilní službu bez laťky připravenosti, se utopí v cizím technickém dluhu.
- **Ignorování dodacích lhůt kapacity.** Předpoklad, že cloudová pružnost je okamžitá a nekonečná, zve k nedostatku přesně ve špičkách, na nichž záleží nejvíc.

## Model zralosti

**Úroveň 1: Zahájení.** Provoz je ruční a reaktivní. Neexistují formální SLO, spolehlivost je věcí názoru a tytéž incidenty se opakují, zatímco převládá hašení. Jakákoli automatizace je nahodilá a spolehlivost jako inženýrskou starost nikdo nevlastní.

**Úroveň 2: Rozvoj.** Některé služby mají základní SLI a SLO a elementární monitorování a upozorňování, ale praxe se mezi týmy výrazně liší. Dřina se přiznává, ale neměří, automatizace je ad hoc a postmortemy probíhají nekonzistentně. Spolehlivost se zlepšuje v kapsách, kde ji tlačí jednotlivci, ne proto, že ji organizace vyžaduje.

**Úroveň 3: Standardizace.** SLI, SLO a pravidlo rozpočtu chyb jsou zdokumentované a konzistentně uplatňované napříč týmy. Dřina je definovaná a sledovaná, plánování kapacity je rutinou, existuje model zapojení SRE s revizemi produkční připravenosti a automatizace je financovaný proud práce, ne vedlejší projekt. Praxe spolehlivosti je sepsaná a vynucovaná v celé organizaci.

**Úroveň 4: Řízení.** Program spolehlivosti se měří a řídí daty proti základním hodnotám. Rychlost spalování rozpočtu chyb, procento dřiny, plnění SLO, střední doba obnovy a dodací lhůty zřizování se sledují jako metriky, v pevném rytmu přezkoumávají a slouží k tomu, aby týmy držely své cíle. Porušení rozpočtu spouští dohodnuté zmrazení, kapacita se prognózuje proti modelům poptávky a každé rozhodnutí o spuštění se opírá o doklady, ne o názor.

**Úroveň 5: Orchestrace.** Inženýrství spolehlivosti je integrované napříč organizací a průběžně se zlepšuje. Pravidlo rozpočtu chyb je automatizované a respektované všude, většina provozu je samoobslužná, kapacita se zřizuje proaktivně a data o spolehlivosti řídí adaptivní kompromisy mezi rychlostí a stabilitou. Organizace rutinně znovu vymezuje SLO, vyřazuje dřinu a převažuje investice do spolehlivosti, jak se mění byznys a obraz rizik.

## Náměty k diskusi

- Jak má organizace stanovit první SLO, když nemá historická data o spolehlivosti, o která by je opřela?
- Když je rozpočet chyb vyčerpán, ale velké spuštění je přislíbené, kdo má pravomoc zmrazení přebít a jak se to rozhodnutí zaznamená?
- Je pro vaši organizaci správný centralizovaný, vestavěný, nebo hybridní model SRE a co by vyvolalo změnu?
- Jak vážíte další devítku dostupnosti proti funkcím, které by tatáž investice mohla financovat?
- Co se ve vašem kontextu počítá jako dřina a kde vede hranice mezi cenným ručním úsudkem a odstranitelným opakováním?
- Jak se mají lišit cíle spolehlivosti mezi státními službami pro občany a interními podnikovými nástroji?

## Hlavní poznatky

- SRE uplatňuje softwarové inženýrství na provoz a bere spolehlivost jako měřitelnou a financovatelnou funkci.
- SLI, SLO a SLA mění spolehlivost z názoru v dohodnutá čísla; SLO držte přísnější než SLA.
- Rozpočet chyb slaďuje vývojáře a provoz tím, že kompromis spolehlivosti a rychlosti činí výslovným a předem vyjednaným.
- Dřinu měřte a omezte stropem a automatizaci berte jako plnohodnotné inženýrství, aby provoz rostl pomaleji než lineárně.
- Kapacitu plánujte z prognóz poptávky a respektujte dodací lhůty zřizování, zejména u sezonních špiček.
- Organizační model SRE volte záměrně a definujte jasnou laťku zapojení a produkční připravenosti.

## Reference a další četba

- Betsy Beyer, Chris Jones, Jennifer Petoff, Niall Richard Murphy, *Site Reliability Engineering: How Google Runs Production Systems*
- Betsy Beyer, Niall Richard Murphy, David K. Rensin, Kent Kawahara, Stephen Thorne, *The Site Reliability Workbook: Practical Ways to Implement SRE*
- David N. Blank-Edelman (editor), *Seeking SRE: Conversations About Running Production Systems at Scale*
- Thomas A. Limoncelli, Strata R. Chalup, Christina J. Hogan, *The Practice of Cloud System Administration*
- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate: The Science of Lean Software and DevOps*
