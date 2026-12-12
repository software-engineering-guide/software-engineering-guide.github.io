# 9.4 Náklady, udržitelnost a zelený software

## Přehled a motivace

Software běží na fyzické infrastruktuře, která spotřebovává peníze, elektřinu, vodu a materiály. Po většinu dějin výpočetní techniky byly tyto náklady problémem někoho jiného: kapitálové rozpočty skrývaly hardware a energie byla pro inženýry neviditelná. [Cloud computing](https://en.wikipedia.org/wiki/Cloud_computing) to změnil. Učinil spotřebu jemně členěnou, na vyžádání a přímo přiřaditelnou, čímž se z nákladů a stále častěji z uhlíku staly inženýrské starosti. Tato kapitola pokrývá dvě propletené disciplíny: **FinOps**, praxi, která vnáší finanční odpovědnost do proměnlivých výdajů za cloud, a **[zelený software](https://en.wikipedia.org/wiki/Green_computing)**, praxi stavění systémů, které vykonají stejnou práci s méně energií a nižšími emisemi uhlíku. Silně se překrývají, protože účinný software je obvykle levnější i čistší.

U velkých týmů jsou čísla obrovská. Účty za cloud velkého podniku mohou dosahovat desítek až stovek milionů ročně a pár bodů plýtvání představuje skutečné peníze, které by mohly financovat lidi nebo produkty. [Uhlíková stopa](https://en.wikipedia.org/wiki/Carbon_footprint) velkých digitálních krajin je také významná a organizace čelí rostoucímu tlaku regulátorů, investorů, zákazníků i vlastních zaměstnanců, aby ji měřily a snižovaly. Když stovky týmů činí nezávislá rozhodnutí o velikostech instancí, uchovávání dat a architektuře, drobné neefektivnosti se skládají do velkých nákladů a emisí. Správa, která činí náklady a uhlík viditelnými a přiřazenými, je nezbytná k udržení obojího na uzdě.

Význam pro podniky a státní správu je přímý. Organizace veřejného sektoru utrácejí peníze daňových poplatníků a stále častěji je vážou mandáty udržitelnosti a závazky uhlíkové neutrality, takže doložit účinný a nízkouhlíkový provoz je povinnost fiskální i politická. Podniky čelí zkoumání environmentální výkonnosti ze strany investorů a konkurenčnímu tlaku na marže. V obou prostředích se náklady a udržitelnost posunuly z dodatečných úvah na starosti představenstva. Zda se tyto starosti nakonec naplní, nebo promarní, se rozhoduje v inženýrských volbách.

## Klíčové zásady

- **Učiňte spotřebu viditelnou.** Co nevidíte, neoptimalizujete; náklady a uhlík je třeba přiřadit týmům a službám, které je působí.
- **Odpovědnost mají vlastníci.** Inženýři, kteří zřizují zdroje, by měli vidět a vlastnit jejich nákladový a uhlíkový dopad.
- **Účinnost slouží nákladům i uhlíku zároveň.** Stejná práce s méně zdroji obvykle šetří peníze i emise najednou.
- **Průběžně správně dimenzujte.** Poptávka se mění, takže zřízení je třeba přezkoumávat, ne jednou nastavit a zapomenout.
- **Uhlík má čas i místo.** Tentýž výpočet vypustí víc nebo méně podle toho, kdy a kde se elektřina vyrábí.
- **Vyvažujte triádu.** Náklady, výkon a spolehlivost se navzájem směňují; optimalizujte záměrně, ne naslepo.
- **Navrhujte na účinnost brzy.** Architektonické volby rozhodují o dlouhodobých nákladech a uhlíku mnohem víc než pozdní ladění.

## Doporučení

### Zaveďte viditelnost, optimalizaci a odpovědnost FinOps

FinOps postupuje ve třech iterativních fázích. **Informovat**: vybudovat viditelnost pomocí tagování, rozúčtování a dashboardů, aby každý náklad byl přiřazen týmu, službě a obchodnímu účelu a sdílené náklady se spravedlivě rozdělily. **Optimalizovat**: odstranit plýtvání (nečinné a osiřelé zdroje), správně dimenzovat nadměrně zřízené služby, pro stálou základní zátěž přijmout slevy vázané závazkem, jako rezervace nebo plány úspor, a pro přerušitelnou práci použít spot nebo preemptivní kapacitu. **Provozovat**: vložit náklady do běžné inženýrské praxe s rozpočty, upozorněními na anomálie, prognózami a pravidelnými přezkumy. Především dejte data o nákladech před inženýry, kteří je vytvářejí. Učiňte účinnost společným cílem inženýrů, financí a produktu, ne starostí jen financí.

### Stavte software s ohledem na uhlík a energetickou účinnost

Snižování uhlíku má tři páky. **Energetická účinnost**: pište a konfigurujte software tak, aby stejnou práci vykonal s méně cykly CPU, méně pamětí a méně přesuny dat, pomocí lepších algoritmů, cache a vyhýbáním se zbytečným výpočtům. **Účinnost hardwaru**: využívejte zdroje naplno vyšším vytížením, konsolidací a moderním účinným hardwarem, protože nečinná kapacita stále bere proud a nese uhlík z výroby. **Uhlíkové povědomí**: flexibilní zátěže přesouvejte v čase a prostoru tam a tehdy, kde je síť čistší, například spouštějte dávkové úlohy, když je vysoká výroba z obnovitelných zdrojů, nebo v regionech s nízkouhlíkovou elektřinou. Měřte uznávanými přístupy, jako je specifikace Software Carbon Intensity. Upřednostňujte poskytovatele a regiony se silnými závazky k obnovitelným zdrojům a průhledným vykazováním.

### Navrhujte udržitelné architektury a správně dimenzujte

Architektura určuje spodní hranici nákladů a uhlíku. Upřednostňujte pružné návrhy, které škálují podle skutečné poptávky a v nečinnosti na nulu, takže nikdy neplatíte za běh nevyužité kapacity. [Serverless](https://en.wikipedia.org/wiki/Serverless_computing) a [automatické škálování](https://en.wikipedia.org/wiki/Autoscaling) snižují plýtvání u zátěží se špičkami a spravované služby mohou zlepšit vytížení díky [multitenanci](https://en.wikipedia.org/wiki/Multitenancy). Výpočet, úložiště a databáze dimenzujte podle skutečného využití, ne podle úzkostlivého předimenzování. Nastavte politiky životního cyklu dat, aby se studená data přesouvala do levnějších vrstev s nižší spotřebou nebo se mazala. Snížením objemu dat a síťových přenosů ubíráte náklady na úložiště i energii na přesun bitů. Účinnost berte jako návrhový požadavek, přezkoumávaný spolu s výkonem a spolehlivostí.

### Náklady, výkon a spolehlivost vyvažujte záměrně

Náklady, výkon a spolehlivost tvoří triádu. Zatlačíte-li silně na jedno, obvykle zdaníte ostatní: více redundance a nižší latence stojí víc a často spotřebují víc energie. Učiňte tyto kompromisy výslovnými a navažte je na obchodní hodnotu. Pomocí SLO ([cílů úrovně služeb](https://en.wikipedia.org/wiki/Service-level_objective)) definujte, kolik spolehlivosti a výkonu služba skutečně potřebuje, a zřizujte na tento cíl, místo abyste všechno rovnoměrně pozlacovali. Nekritické a interní zátěže mohou přijmout levnější, méně redundantní a uhlíkově flexibilnější konfigurace. Prémiové zřízení si vyhraďte pro to, co ho opravdu vyžaduje.

### Spravujte, aniž byste dusili

Poskytujte mantinely, ne brány. Centrální platformové týmy mohou nabídnout účinná výchozí nastavení, vynucování tagování, upozornění na rozpočet a samoobslužné dashboardy, zatímco každodenní rozhodnutí ponechají týmům, které zátěže vlastní. Stanovte celoorganizační cíle nákladové účinnosti a snížení uhlíku, průběh vykazujte průhledně a úspory oslavujte. Vyhněte se těžké schvalovací byrokracii, která zpomaluje dodávání. Cílem je, aby účinná volba byla snadným výchozím nastavením.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| Slevy vázané závazkem | Velké úspory na základní zátěži | Uzamčení, riziko při posunu poptávky |
| Spot nebo preemptivní kapacita | Nejlevnější výpočet, využívá volnou kapacitu sítě | Přerušení, přidaná složitost |
| Agresivní dimenzování | Nižší náklady a uhlík | Riziko poddimenzování při špičkách |
| Plánování s ohledem na uhlík | Nižší emise | Zpožděné úlohy, inženýrské úsilí |
| Redundance ve více regionech | Vyšší spolehlivost | Víc nákladů, energie a uhlíku |

Sjednocujícím kompromisem je, že maximální spolehlivost a výkon se zřídka potkávají s minimálními náklady a uhlíkem. Redundantní, stále zapnuté systémy s nízkou latencí jsou drahé a energeticky náročné, takže rovnoměrné pozlacování plýtvá penězi i emisemi na zátěžích, které to nepotřebují. Disciplínou je dimenzovat ambici podle obchodní hodnoty pomocí SLO a prémiové zdroje utrácet jen tam, kde na nich záleží. Slevy vázané závazkem a spot kapacita nabízejí skutečné úspory, ale přinášejí riziko uzamčení a přerušení, které musíte řídit. Plánování s ohledem na uhlík šetří emise, ale hodí se jen pro zátěže, které snesou zpoždění nebo přemístění.

## Otázky k diskusi s týmem

1. **Jaký podíl vašich výdajů za cloud je dnes skutečně otagován a přiřazen týmu?** Fáze informování ve FinOps je základem: co nevidíte, neoptimalizujete, a neotagované, nerozúčtované výdaje znamenají, že plýtvání nikdo nevlastní. Do diskuse přineste skutečné číslo pokrytí, ne přání, a seznam největších neotagovaných položek. U velké organizace, kde stovky týmů zřizují nezávisle, nízká míra přiřazení znamená, že sdílené neefektivnosti se neviditelně skládají do milionů. Ve státním i podnikovém prostředí je přiřazení také způsobem, jak hájíte výdaje daňových poplatníků nebo akcionářů a jak rozdělujete férové podíly nákladů sdílených platforem. Odpověď určuje váš první krok: je-li pokrytí nízké, vynucování tagování a rozúčtování přicházejí před jakýmkoli dimenzováním, protože optimalizace bez viditelnosti je hádání.

2. **Jak velká část vaší základní zátěže je kryta slevami vázanými závazkem a co se s těmito závazky stane, když se poptávka posune?** Rezervace a plány úspor přinášejí velké úspory na stálé základní zátěži, ale zavádějí uzamčení, takže příliš agresivní nákup mění slevu v přítěž, když produkt zanikne nebo se migruje. Přineste čísla: procento pokrytí závazky, trend základní zátěže a zátěže, které nejspíš v příštím roce změní tvar. Disciplínou je zavazovat se jen na spodní hranici, o níž jste přesvědčeni, že vydrží, proměnlivou vrstvu krýt na vyžádání nebo spotem a přezkoumávat s vývojem poptávky. U velkého podniku jde o rozhodnutí v duchu treasury se skutečnou finanční expozicí, takže by ho měly vlastnit finance a inženýrství společně, ne jedna strana sama. Odpověď by měla oddělit trvalou základní zátěž od nejisté poptávky a závazky dimenzovat podle první z nich.

3. **Jak velká část vaší flotily je nečinná a počítáte s uhlíkem vtěleným při výrobě, nebo jen s energií spálenou za běhu?** Nečinná kapacita stále bere proud a nese uhlík už vynaložený na výrobu hardwaru, takže soustředit se jen na provozní energii a přitom předimenzovávat znamená minout skutečnou část stopy. Přineste data o vytížení: průměr a špičku, mezeru mezi zřízeným a využitým a kde je možné škálování na nulu nebo konsolidace. Vyšší vytížení slouží nákladům i uhlíku zároveň, což je červená nit této kapitoly, takže nečinné plýtvání je nejčistší výhra, kterou máte. U organizací s mandátem uhlíkové neutrality je poctivé měření uhlíku zahrnující vtělené emise tím, co odděluje skutečný pokrok od greenwashingu, který zve k regulatorní a reputační odvetě. Odpověď by měla zacílit nejméně vytížené zátěže na konsolidaci, automatické škálování nebo škálování na nulu a zvolit způsob měření, který uhlík z výroby potichu neignoruje.

4. **Vidí vaši inženýři náklady a uhlík svých vlastních služeb a jedná někdo podle toho, co vidí?** Viditelnost se vyplatí jen tehdy, když dorazí k lidem, kteří zřizují zdroje, a změní jejich chování, takže dashboard, který finance jednou měsíčně přezkoumají, ale inženýři ho nikdy neotevřou, je ozdoba, ne odpovědnost. Protilehlý tah je skutečný: platformové týmy chtějí centrální kontrolu a čisté vykazování, zatímco dodávací týmy se brání čemukoli, co působí jako dohled nebo další brána dodávání. Přineste doklady, kdo se na data o nákladech a uhlíku skutečně dívá, jak často a zda z toho za poslední čtvrtletí vzešlo dimenzování nebo úklid. U velké organizace, kde stovky týmů zřizují nezávisle, je rozdíl mezi signálem, který inženýři vlastní, a zprávou, kterou ignorují, rozdílem mezi skládajícími se úsporami a skládajícím se plýtváním. V podnikovém a státním prostředí dejte před vlastnický tým jednotkovou ekonomiku (náklady a uhlík na požadavek, na zákazníka nebo na případ), protože souhrnné číslo hájí rozpočet, ale číslo na jednotku mění návrhové rozhodnutí.

5. **Které z vašich zátěží jsou opravdu flexibilní v čase nebo regionu a co by stálo plánovat je tam, kde je síť čistší?** Plánování s ohledem na uhlík přesouvá flexibilní práci tam a tehdy, kde je elektřina nízkouhlíková, ale hodí se jen pro úlohy, které snesou zpoždění nebo přemístění, takže prvním úkolem je oddělit skutečně odkladatelnou dávkovou práci od všeho, co vidí uživatel nebo je vázáno latencí. Kompromisem je, že přesouvání úloh mezi regiony nebo do mimošpičkových oken přidává inženýrské úsilí, náklady na přenos dat a někdy riziko rezidence dat, které může převýšit ušetřené emise. Přineste seznam kandidátů z dávkových a analytických úloh, jejich toleranci latence, omezení rezidence dat a uhlíkovou intenzitu regionů, v nichž je smíte legálně provozovat. Pro podniky je to skromná optimalizace nad dimenzováním, proto ji zařaďte po nákladových základech, ne před ně. Ve státní správě mohou pravidla rezidence dat a suverenity zakázat přesun dat občanů přes hranice bez ohledu na čistotu sítě, takže volba regionu je nejprve právní otázka a teprve potom uhlíková.

6. **Jaké cíle účinnosti a udržitelnosti jste si stanovili a jsou napsané tak, aby jejich dosažení nemohlo potichu rozbít spolehlivost?** Cíle soustřeďují úsilí, ale hrubý nákladový nebo uhlíkový cíl vyzývá k nesprávnému chování: týmy poddimenzovávají, ořezávají redundanci nebo odkládají práci způsoby, které směňují malou úsporu za velký incident. Napětím je ambiciózní číslo shora, které vedení může vykázat, proti cíli zdola zakotvenému v SLO každé služby, takže obojí je třeba sladit, ne vnutit. Přineste současné cíle, základní hodnotu, proti níž se měří, a mantinely spolehlivosti, které brání optimalizaci ukrajovat z toho, co služba opravdu potřebuje. U velké organizace se souhrnné cíle musejí spravedlivě rozložit na týmy s odlišnými zátěžemi, takže platební služba pro zákazníky a interní reportovací úloha by neměly nést stejné očekávání účinnosti. V podnikovém a státním kontextu, kde se údaje o udržitelnosti objevují ve veřejných zveřejněních, navažte každé vykazované číslo na auditovatelnou metodu měření, protože cíl, který při zkoumání neobhájíte, je přítěží, ne úspěchem.

## Pohled podle sektoru

**Startup.** Náklady jsou přistávací dráha, takže jediné odpoledne tagování a jedno upozornění na rozpočet vám mohou koupit další měsíc, než budete znovu získávat investice. Proces FinOps a uhlíkové účetnictví zcela vynechte; jen hlídejte účet, zabíjejte nečinné zdroje a zvolte spravovanou platformu, která škáluje na nulu, abyste platili za zátěž, ne za kapacitu čekající v pohotovosti. Nejvzácnějším zdrojem je pozornost inženýrů, proto zautomatizujte zjevné plýtvání a jděte dál.

**Malá firma.** Nemáte specialistu FinOps a rozpočet je těsný, proto se opřete o nástroje nákladů, které vám poskytovatel cloudu už dává, místo abyste kupovali vyhrazenou platformu. Nastavte měsíční upozornění na rozpočet, zapněte doporučení poskytovatele k dimenzování a upřednostňujte spravované a serverless služby, které provozní účinnost zahrnují do ceny. Udržitelnost berte jako volbu nízkouhlíkového regionu a účinného výchozího nastavení, ne jako program vykazování, který byste museli obsadit.

**Podnik.** Problémem je správa napříč mnoha týmy: konzistentní tagování, spravedlivé rozúčtování nákladů sdílených platforem, strategie slev se závazkem vlastněná společně financemi a inženýrstvím a náklady a uhlík zviditelněné jako signály, které vidí každý tým. Standardizujte účinná výchozí nastavení a metodu měření, aby se stovky nezávislých rozhodnutí o zřizování neskládaly do plýtvání, a výdaje za cloud i emise řiďte jako portfolio s cíli, upozorněními na anomálie a průhledným vykazováním, ne jako rozptýlené místní optimalizace.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí každou volbu. Utrácíte peníze daňových poplatníků a často vás váže mandát uhlíkové neutrality, takže musíte doložit fiskální obezřetnost i auditovaný pokrok v emisích, což znamená poctivé měření uhlíku zahrnující vtělený hardware, ne greenwashing. Pravidla rezidence dat a suverenity mohou omezit, které regiony smíte používat bez ohledu na čistotu sítě, a metriky účinnosti a emisí mohou být zveřejňovány k veřejnému zkoumání, proto volte metody měření, které při auditu obhájíte.

## Příklady

**Startup.** Startup v rané fázi financování sleduje, jak se mu účet za cloud za dva měsíce zdvojnásobil, a neví proč. Zakladatel stráví odpoledne tagováním každého zdroje podle funkce a zapne jednoduché upozornění na rozpočet. Tagy odhalí zapomenutý stagingový cluster a předimenzovanou databázi běžící nepřetržitě kvůli noční úloze. Vypnutím clusteru a přesunem úlohy do plánovaného mimošpičkového běhu na menší instanci klesne účet o třetinu, což týmu koupí další měsíc přistávací dráhy.

**Podnik.** Nadnárodní maloobchodník s velkou rozvětvenou cloudovou krajinou postaví praxi FinOps. Vynutí tagování, přiřadí každý náklad produktovému týmu a zobrazí výdaje v dashboardech, které inženýři vidí denně. Do roka odstraní nečinné zdroje, správně nadimenzuje nadměrně zřízené služby a koupí plány úspor pro stálou základní zátěž, čímž sníží útratu za cloud zhruba o čtvrtinu. Poté naplánuje noční analytické dávkové úlohy do regionů s nižším uhlíkem a do hodin mimo špičku, čímž sníží náklady i emise, a uhlíkové úspory vykazuje ve výroční zprávě o udržitelnosti.

**Státní správa.** Státní úřad provozující služby pro občany pod národním mandátem uhlíkové neutrality musí doložit fiskální obezřetnost s penězi poplatníků i pokrok k emisním cílům. Správně dimenzuje a konsoliduje zátěže, nastaví politiky uchovávání, které přesouvají zřídka přistupované záznamy do studeného úložiště s nízkou spotřebou, a volí cloudové regiony poháněné vysokým podílem obnovitelné elektřiny. Měří uhlíkovou intenzitu svých hlavních služeb a zveřejňuje metriky účinnosti a emisí kvůli veřejné odpovědnosti. Účinná výchozí nastavení a samoobslužné dashboardy umožňují desítkám dodávacích týmů činit udržitelné volby bez centrálních úzkých hrdel.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost je zde neobvykle přímá. Optimalizace FinOps s disciplinovaným úsilím běžně snižuje útratu za cloud o pětinu až třetinu, což je úspora, která jde přímo do výsledku hospodaření nebo do financování nové práce. Snižování uhlíku stále častěji nese i finanční hodnotu: vyhnutím se zpoplatnění uhlíku, způsobilostí pro zakázky s požadavky na udržitelnost a nižším regulatorním a reputačním rizikem. Protože účinnost snižuje náklady i uhlík najednou, jediná investice do viditelnosti a dimenzování se vrací v obou rozměrech.

Celkové náklady vlastnictví musejí zahrnout náklady přijetí: nástroje pro viditelnost nákladů a uhlíku, lidi FinOps nebo platformy, kteří praxi provozují, a inženýrský čas na dimenzování a přearchitektování. Ve srovnání s úsporami jsou skromné a zmenšují se, jak se účinná výchozí nastavení vžívají. Cena nepřijetí se skládá potichu: účty za cloud utržené ze řetězu a rostoucí rychleji než byznys, plýtvání, které nikdy nevypluje, protože ho nikdo nevlastní, a narůstající regulatorní, investorská a reputační expozice v udržitelnosti. Argument pro vedení postavte tak, že předložíte současné výdaje a trajektorii jejich růstu, odhad plýtvání a srovnávací úspory z přijetí FinOps a spojíte je se snížením emisí a hodnotou souladu. Náklady a udržitelnost rámujte jako tutéž iniciativu účinnosti viděnou dvěma čočkami, aby byznys nemusel volit mezi úsporou peněz a snížením uhlíku.

## Antivzory a úskalí

- **Žádné přiřazení nákladů.** Neotagované, nerozúčtované výdaje znamenají, že plýtvání nikdo nevlastní a nikdo ho nemůže optimalizovat.
- **Zřizování nastav a zapomeň.** Jednou dimenzovat zdroje a nikdy se k nim nevrátit zaručuje sklouznutí do předimenzování.
- **FinOps jen pro finance.** Brát náklady jako starost zázemí místo inženýrského signálu selhává, protože rozhodnutí, která pohání útratu, dělají inženýři.
- **[Greenwashing](https://en.wikipedia.org/wiki/Greenwashing).** Tvrdit udržitelnost bez měření zve k regulatorní a reputační odvetě.
- **Účinnost na úkor spolehlivosti.** Řezat tak agresivně, že služby pod zátěží selžou, směňuje malou úsporu za velký incident.
- **Ignorování vtěleného uhlíku.** Soustředit se jen na provozní energii a přitom předimenzovávat nečinný hardware míjí výrobní stopu.
- **Byrokratické brány.** Těžké schvalovací procesy pro výdaje zpomalují dodávání a tlačí týmy k obcházení správy.

## Model zralosti

**Úroveň 1: Zahájení.** Náklady za cloud jsou na měsíčním účtu překvapením. Neexistuje tagování, rozúčtování ani povědomí o uhlíku a zřizování je štědré a zřídka přezkoumávané. Plýtvání je neviditelné, protože ho nikdo nevlastní, a jakýkoli úklid je reakcí na šok z účtu, ne praxí.

**Úroveň 2: Rozvoj.** Existuje základní viditelnost nákladů a tagování a dochází k určitému dimenzování a úklidu nečinných zdrojů, ale pokrytí a důslednost se mezi týmy silně liší. Pár skupin sleduje útratu a zkouší nízkouhlíkové regiony; jiné ani jedno. Udržitelnost se přiznává, ale neměří, a dobré návyky závisejí na iniciativě jednotlivců, ne na sdíleném očekávání.

**Úroveň 3: Standardizace.** Praxe FinOps je zdokumentovaná a uplatňovaná v celé organizaci: tagování se vynucuje, sdílené náklady se rozúčtují dohodnutou metodou a rozpočty, prognózy a upozornění na anomálie jsou standardem. Slevy vázané závazkem a dimenzování se řídí definovanou příručkou a uhlík se u hlavních služeb měří uznávanou metodou, jako je specifikace Software Carbon Intensity, přičemž volby regionu a plánování se zvažují konzistentně, ne případ od případu.

**Úroveň 4: Řízení.** Náklady a uhlík se měří a řídí proti základním hodnotám. Týmy sledují jednotkovou ekonomiku (náklady a uhlík na požadavek, zákazníka nebo případ), vytížení včetně odhadů nečinného a vtěleného uhlíku, pokrytí závazky proti základní zátěži a přesnost prognóz, vše vykazované proti organizačním cílům. Anomálie spouštějí vyšetření, účinnost a plnění SLO se přezkoumávají společně, aby optimalizace potichu nenahlodávala spolehlivost, a rozhodnutí o zřizování se dělají na těchto datech, ne na intuici.

**Úroveň 5: Orchestrace.** Náklady a uhlík jsou průběžné, vlastněné inženýrské signály zapojené do každodenní praxe. Účinná výchozí nastavení, automatické dimenzování a plánování s ohledem na uhlík jsou normou a organizace průběžně převažuje svou krajinu, jak se mění poptávka, ceny a intenzita sítě. Náklady, výkon a spolehlivost se záměrně směňují pomocí SLO, metriky udržitelnosti krmí veřejné vykazování i vykazování investorům auditovatelnými metodami a praxe se přizpůsobuje, jak se vyvíjí byznys, trh a regulace.

## Náměty k diskusi

- Kdo má ve vaší organizaci vlastnit náklady za cloud: finance, centrální tým FinOps, nebo inženýrské týmy, které zřizují zdroje?
- Jak spravedlivě přiřazujete náklady sdílených platforem mnoha spotřebitelským týmům?
- Kde leží správná rovnováha mezi úsporami nákladů a spolehlivostí nebo výkonem, které byste za ně obětovali?
- Jak byste měřili uhlíkovou stopu svých služeb a jak moc věříte dostupným datům?
- Které z vašich zátěží jsou dost flexibilní pro plánování s ohledem na uhlík v čase nebo regionu?
- Jak stanovujete cíle účinnosti a udržitelnosti, které týmy motivují, aniž by povzbuzovaly riskantní poddimenzování?

## Hlavní poznatky

- Cloud udělal z nákladů a uhlíku inženýrské starosti; viditelnost a vlastnictví jsou základem řízení obojího.
- FinOps funguje ve třech fázích: informovat (viditelnost), optimalizovat (dimenzovat a slevovat) a provozovat (vložit do praxe).
- Účinný software obvykle šetří peníze i uhlík zároveň, proto je berte jako jedinou iniciativu se dvěma čočkami.
- Uhlík snižujte energetickou účinností, vyšším vytížením hardwaru a plánováním s ohledem na uhlík v čase i místě.
- O dlouhodobých nákladech a uhlíku rozhoduje architektura a dimenzování; navrhujte na pružnost a škálování na nulu.
- Náklady, výkon a spolehlivost vyvažujte záměrně pomocí SLO a spravujte mantinely, ne bránami.

## Reference a další četba

- J.R. Storment, Mike Fuller, *Cloud FinOps: Collaborative, Real-Time Cloud Financial Management*
- FinOps Foundation, *FinOps Framework* documentation
- Green Software Foundation, *Principles of Green Software Engineering* and *Software Carbon Intensity (SCI) Specification*
- Anne Currie, Sarah Hsu, Sara Bergman, *Building Green Software*
- Adrian Cockcroft, writings on cloud efficiency and sustainability
- The Shift Project, *Lean ICT: Towards Digital Sobriety*
