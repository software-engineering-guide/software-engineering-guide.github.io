# 10.1 Řízení portfolia a programů

## Přehled a motivace

[Řízení portfolia a programů](https://en.wikipedia.org/wiki/Program_management) je disciplína rozhodování o tom, co má velká inženýrská organizace stavět, jak tuto práci v čase financovat, řadit napříč mnoha týmy a směrovat ke strategickým výsledkům, ne k izolovaným výstupům. Jediný tým si vystačí s neformálním sladěním a sdíleným backlogem. Podnik nebo státní úřad s desítkami či stovkami týmů ne. Všechna ta práce soutěží o týž vzácný rozpočet, tytéž specializované dovednosti, tytéž sdílené platformy a tutéž pozornost vedení. Bez záměrné vrstvy portfolia skončíte s místní optimalizací: každý tým zaneprázdněný, každá roadmapa věrohodná, a přitom celek dodává mnohem méně strategické hodnoty, než by měl.

U velkých týmů se sázky skládají. Zdvojené úsilí, nesladěné priority a neřízené mezitýmové závislosti potichu daní každou iniciativu. Funkce, kterou by jeden tým dodal za sprint, čeká tři čtvrtletí, protože závisí na platformovém týmu, který o ní nikdy neslyšel. Ve státní správě je problém ještě ostřejší. Roční rozpočtové prostředky, víceleté kapitálové financování, právo veřejných zakázek a veřejná odpovědnost znamenají, že špatně zarámovaný program může úřad na léta uzamknout do závazných výdajů na nesprávnou věc. Správné [řízení portfolia](https://en.wikipedia.org/wiki/Project_portfolio_management) proto není byrokratická režie. Je to způsob, jak velká organizace proměňuje strategii v dodaný software.

Tato kapitola pojímá řízení portfolia a programů jako starost inženýrského vedení, ne jen jako funkci [kanceláře projektového řízení (PMO)](https://en.wikipedia.org/wiki/Project_management_office). Cílem je propojit strategii a cíle s roadmapami, prioritizovat poctivě za skutečných omezení, brát závislosti a dodavatele jako rizika první třídy a proplouvat rozpočtovými a nákupními cykly, zejména víceletými rytmy financování, které ovládají práci veřejného sektoru.

## Klíčové zásady

- **Výsledky před výstupy.** Financujte a měřte změnu ve světě (přijetí, náklady, spolehlivost, výsledky poslání), ne objem dodaných funkcí.
- **Strategie musí být čitelná.** Každý tým by měl umět svou práci dohledat k malému počtu zveřejněných cílů.
- **Prioritizace je odčítání.** Portfolio, které říká ano všemu, nemá strategii; hodnota je v tom, co záměrně neděláte.
- **Závislosti jsou skutečný harmonogram.** U velkých organizací je závazným omezením obvykle cena koordinace, ne programátorské úsilí.
- **Financujte trvalé týmy, ne dočasné projekty.** Stabilní týmy sladěné s produktem překonávají personální pooly znovu sestavované pro každý projekt.
- **Slaďte rytmus financování s rytmem učení.** Peníze vázejte po přírůstcích, které vám dovolí zastavit, otočit nebo zdvojnásobit, jak přicházejí doklady.
- **Dodavatelé jsou prodloužením portfolia, ne mimo něj.** Práce dodavatelů a [systémových integrátorů](https://en.wikipedia.org/wiki/Systems_integrator) se musí spravovat se stejnou viditelností jako interní.

## Doporučení

### Slaďte inženýrství se strategií a OKR

Zveřejněte malou sadu cílů na úrovni organizace (ideálně tři až pět) a kaskádujte je lehce. Nechte týmy, aby si ve službě sdíleným cílům stanovily vlastní klíčové výsledky, místo abyste jim předávali přidělené úkoly. Kaskádu držte mělkou: nanejvýš dvě či tři úrovně, jinak se pojivová tkáň mezi strategií a denní prací změní ve fikci. Cíle přezkoumávejte v pevném rytmu (obvykle čtvrtletně pokrok, ročně samotné cíle) a ty, které už neplatí, otevřeně vyřazujte nebo přepisujte. Odolejte pokušení udělat z [OKR](https://en.wikipedia.org/wiki/OKR) (cílů a klíčových výsledků) zbraň hodnocení výkonu. Jakmile klíčové výsledky pohánějí individuální bonusy, týmy sandbagují své cíle a signál ztratíte.

### Roadmapujte se záměrem a poctivými horizonty

Udržujte roadmapy ve více výškách. Portfoliová roadmapa ukazuje témata a výsledky napříč čtvrtletími; týmové roadmapy ukazují blízké dodávky. Rámujte je kolem problémů a výsledků s jistotou klesající v čase. Horizonty „teď / dál / později“ sdělují nejistotu mnohem lépe než datované [Ganttovy diagramy](https://en.wikipedia.org/wiki/Gantt_chart), které naznačují falešnou přesnost. Roadmapy v pravidelném rytmu přezkoumávejte a berte je jako závazek ke směru, ne jako smlouvy na konkrétní data daleko v budoucnosti.

### Prioritizujte výslovnými rámci a pojmenovanými kompromisy

Zvolte lehkou a konzistentní metodu prioritizace a uplatňujte ji jednotně, abyste mohli porovnávat napříč celým portfoliem. Běžné možnosti zahrnují vážené hodnocení (hodnota, náklady, riziko, strategický soulad), [náklady zpoždění](https://en.wikipedia.org/wiki/Cost_of_delay) (hodnota ušlá za každou jednotku času, kdy cenná dodávka čeká) a jejich variantu Weighted-Shortest-Job-First (WSJF, nejkratší práce s nejvyšší vahou nejdřív) a RICE (dosah, dopad, důvěra, úsilí). Žádný vzorec za vás nerozhodne. Skutečná hodnota rámce je, že vynáší předpoklady na světlo, kde se o nich vedoucí mohou přít. Vždy zaznamenejte kompromis, který děláte (co odkládáte a proč), abyste se k rozhodnutí mohli vrátit, když se fakta změní.

### Řiďte závislosti napříč mnoha týmy

Učiňte závislosti viditelnými dřív, než kousnou. Udržujte mapu nebo registr závislostí, který u každé významné iniciativy uvádí, co potřebuje od jiných týmů a do kdy. Pravidelnou mezitýmovou plánovací akcí (ve škálovaných rámcích je běžné čtvrtletní plánování ve velké místnosti) vynášejte a vyjednávejte závislosti otevřeně. Ještě lépe je navrhněte pryč: investujte do samoobslužných platforem, dobře zdokumentovaných API a jasných interních smluv, aby týmy mohly pokračovat bez čekání jeden na druhého. Každé průřezové závislosti dejte jediného odpovědného vlastníka. Nevlastněné závislosti jsou místo, kde programy potichu sklouzávají.

### Spravujte dodavatele, externí pracovníky a systémové integrátory

Externí dodávací partnery berte jako součást portfolia. Žádejte o stejnou viditelnost jejich backlogů, rychlosti, kvality a rizik, jakou čekáte interně. Smlouvy stavte kolem výsledků a fungujícího softwaru dodávaného v přírůstcích, ne kolem objemů dokumentace nebo lidí na židlích. Ponechte si dost vlastní technické schopnosti na specifikaci práce, posouzení kvality a převzetí, pokud dodavatel selže. Funkci chytrého kupujícího nikdy neoutsourcujte. Braňte se [uzamčení](https://en.wikipedia.org/wiki/Vendor_lock-in) tím, že od prvního dne vlastníte svá data, vyžadujete otevřená rozhraní a trváte na ustanoveních o ukončení a přechodu.

### Proplujte nákupem, rozpočtováním a víceletým financováním

Pochopte rytmus financování, v němž fungujete, a programy navrhujte tak, aby do něj zapadly. Zejména ve státní správě mohou být prostředky roční, zatímco systémy se staví roky, což vytváří tlak utratit před koncem roku a předimenzovat úvodní závazek. Braňte se třemi způsoby: programy strukturujte do nezávisle hodnotných přírůstků (modulární kontraktace), usilujte o pravomoc k přírůstkovému a agilnímu financování, kde to pravidla dovolují, a sestavujte skutečné odhady nákladů, které oddělují stavbu, provoz a udržování. [Zadávání zakázek](https://en.wikipedia.org/wiki/Procurement), finance a právní útvar zapojte brzy (utvářejí, co je možné, mnohem víc, než si většina inženýrů uvědomuje) a technické plány přeložte do rozpočtových kategorií a hranic fiskálních let, které tyto funkce potřebují.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Centralizované řízení portfolia | Silné strategické sladění; méně zdvojování; snazší rozhodování o financování | Pomalejší rozhodování; může potlačit autonomii týmů a místní inovace |
| Decentralizovaná autonomie týmů | Rychlé a motivované týmy; ctěná místní odbornost | Zdvojování; slabá strategická soudržnost; skryté mezitýmové riziko |
| Financování po projektech | Jasný rozsah a odpovědnost za každou iniciativu | Fluktuace týmů; krátkozrakost; slabé dlouhodobé vlastnictví |
| Financování po produktech či týmech | Trvalé vlastnictví; udržená kvalita | Hůř se přerozděluje; riziko financování zombie snah |
| Prioritizace vzorcem | Transparentní, porovnatelná, obhajitelná | Falešná přesnost; manipulovatelné vstupy; může vytlačit úsudek |
| Víceleté pevné programy | Stabilita financování; dlouhodobé investice | Uzamyká rané předpoklady; drahá změna kurzu |

Ústředním napětím je soudržnost proti rychlosti. Příliš mnoho centrální kontroly a organizace se pohybuje pomalu a demotivuje své nejlepší lidi. Příliš málo a roztříští se do stovky místních optim. Zralé organizace centralizují jen těch pár věcí, které musejí být soudržné (strategii, sdílené platformy, průřezové standardy a kompromis financování), a rozhodování o provedení posouvají co nejblíž týmům. Napětí mezi stabilitou financování a přizpůsobivostí se řeší stejně: ne volbou jedné strany, ale přírůstkovým vázáním peněz na trvalé týmy, takže stabilita lidí koexistuje s flexibilitou směru.

## Otázky k diskusi s týmem

1. **Kterých pár věcí musí zůstat soudržných v celé organizaci a která rozhodnutí byste měli posunout dolů k týmům?** Ústředním napětím portfolia je soudržnost proti rychlosti a chybně nastavená hranice je drahá oběma směry. Centralizujete-li příliš, rozhodnutí se plazí, zatímco vaši nejlepší lidé ztrácejí autonomii; příliš málo a roztříštíte se do stovky místních optim se zdvojenými systémy a skrytým mezitýmovým rizikem. Zralé organizace drží v centru jen krátký seznam: strategii, sdílené platformy, průřezové standardy a kompromis financování. Na schůzku přineste doklady: spočítejte, kolik týmů řeší týž problém nezávisle a kolik nedávných rozhodnutí uvázlo v čekání na centrální schválení. Je-li kterékoli číslo vysoké, hranici jste nakreslili na špatném místě, proto přesouvejte konkrétní rozhodovací práva, místo abyste se přeli o centralizaci abstraktně.

2. **Jak budete financovat výsledky místo výstupů, aniž byste ztratili odpovědnost, kterou vám dávalo projektové financování?** Financování trvalých týmů sladěných s produktem poráží financování dočasných projektů, protože stabilní týmy udržují kvalitu a vlastní provoz, nejen stavbu. Háček: projektové financování dávalo vedení čistý rozsah a jasnou linii odpovědnosti a trvalé financování týmů může sklouznout k placení zombie snah dávno poté, co jejich předpoklad selhal. Řešte to přírůstkovým vázáním peněz na trvalé týmy, čtvrtletním přezkumem každého tématu a přesouváním kapacity mezi tématy místo rozpouštění týmů. Přineste doklad, na kterém záleží: u každého financovaného týmu jaký výsledek (přijetí, náklady, spolehlivost, výsledek poslání) se minulé čtvrtletí pohnul a co byste přestali financovat, kdyby peněz náhle bylo málo. Neumíte-li výsledek jmenovat, stále financujete výstup.

3. **Kolik vlastní inženýrské schopnosti si musíte ponechat, abyste zůstali chytrým kupujícím práce dodavatelů a systémových integrátorů?** Když dodávku předáte dodavatelům nebo systémovému integrátorovi, odpovědnost vám zůstává, takže potřebujete dost vnitřní hloubky na specifikaci práce, posouzení kvality a převzetí, pokud dodavatel selže. Ztratíte-li tuto schopnost, dostanete kontraktaci na pronájem těl: kupujete hodiny místo výsledků a už nepoznáte, zda vám někdo slouží, nebo vás drží v zajetí. Zvažte náklady na udržení seniorních inženýrů, kteří nepíší většinu kódu, proti mnohem vyšším nákladům uzamčení u dodavatele a poslání drženého jako rukojmí. Přineste konkrétní signály: umí váš tým dnes číst backlog dodavatele, reprodukovat sestavení a vlastnit data a rozhraní? Od prvního dne trvejte na ustanoveních o ukončení a přechodu, protože chvíle k vyjednání páky je před podpisem, ne až vztah zhořkne.

4. **Které iniciativy v tomto cyklu záměrně odmítáte financovat a dokáže každý tým to ne dohledat ke strategii?** Prioritizace je odčítání a portfolio, které potichu říká ano všemu, nemá strategii; jen rozprostírá vzácnou kapacitu tak tence, že se nic nedokončí dobře. U velké organizace je škoda rozptýlená, protože žádné jednotlivé schválení nepůsobí lehkomyslně, a přesto úhrn vyhladoví těch pár sázek, které by cíl skutečně pohnuly. Protilehlý tah je skutečný: každá odmítnutá iniciativa má sponzora, který ji považuje za nezbytnou, a rámec (vážené hodnocení, náklady zpoždění, RICE) za vás nerozhodne, jen vynutí předpoklady na světlo, kde se o nich vedoucí mohou přít. Přineste seřazený seznam, výslovný kompromis zaznamenaný u každého odkladu a počet rozpracovaných iniciativ proti počtu, na jehož dokončení máte kapacitu. V podnikovém a státním prostředí přidejte politickou cenu každého ne a kdo má pravomoc ho prosadit, protože prioritizační rozhodnutí, které může kterýkoli sponzor zvrátit eskalací, není rozhodnutí, ale návrh.

5. **Kde jsou dnes vaše mezitýmové závislosti a které navrhujete pryč, místo abyste je jen sledovali?** U velké organizace je závazným omezením obvykle cena koordinace, ne programátorské úsilí, takže funkce, kterou by jeden tým dodal za sprint, může čekat tři čtvrtletí na platformový tým, který o ní nikdy neslyšel. Sledování závislostí v registru je zviditelní, ale viditelnost není řešení; pákovější tah je navrhnout je pryč samoobslužnými platformami, zdokumentovanými API a jasnými interními smlouvami, aby týmy přestaly čekat jeden na druhého. Kompromisem je, že investice do platformy stojí skutečnou kapacitu teď proti zpožděním závislostí, která se potichu skládají později, a je vždy lákavé financovat viditelnou funkci místo neviditelné platformy. Přineste mapu závislostí pro své hlavní iniciativy, počet dodávek, které minulé čtvrtletí sklouzly v čekání na jiný tým, a zda má každá průřezová závislost jediného odpovědného vlastníka. V podnikových a státních programech, kde do sebe zapadají desítky týmů a vnějších integrátorů, jmenujte rytmus mezitýmového plánování, který je vynáší brzy, protože závislost objevená při integraci je už selháním harmonogramu.

6. **Odpovídá způsob, jak jste nastavili financování a smlouvy, rytmu, v němž se skutečně učíte?** Vázání peněz ve velkých víceletých balících uzamyká vaše nejranější a nejméně informované předpoklady, a přitom mnoho režimů financování, zejména roční státní rozpočtové prostředky, vás tlačí k předimenzování úvodního závazku a utracení před koncem roku. Protilehlým hlediskem je, že stabilita financování dovoluje trvalým týmům investovat do dlouhého horizontu, takže odpovědí nejsou maličké smlouvy, ale nezávisle hodnotné přírůstky financované po etapách navázaných na prokázané výsledky. Přineste tvar svých současných závazků: kolik je vázáno předtím, než se dodá první fungující software, zda odhady nákladů oddělují stavbu, provoz a udržování a jak pozdě ještě můžete zastavit nebo přesměrovat, aniž byste promarnili prostředky. Pro čtenáře z podniků a státní správy: nákupní a právní týmy utvářejí, co je možné, mnohem víc, než většina inženýrů čeká, proto je zapojte brzy a výslovně se ptejte, jakou modulární kontraktaci a pravomoc přírůstkového financování pravidla už dovolují, než předpokládáte, že potřebujete monolitickou smlouvu.

## Pohled podle sektoru

**Startup.** S hrstkou inženýrů a krátkou přistávací dráhou jsou vrstvou portfolia zakladatelé, proto ji držte na tabuli: dva či tři zveřejněné výsledky, práce k nim připnutá a vše ostatní vyškrtnuté hned. Financujte krátkými sázkami, které můžete zastavit v týdnech, místo abyste se vázali na čtvrtletí dopředu, a vynechte rámce, registry a plánovací akce, které by stály víc koordinace, než ušetří. Vaším jediným skutečným portfoliovým rizikem je hrstka vnějších závislostí, kterým se nevyhnete, proto u každé jmenujte vlastníka.

**Malá firma.** Bez vyhrazeného PMO či programového manažera je řízení portfolia opakovaný rozhovor mezi lidmi, které už máte, ne role, kterou najímáte. U všeho mimo jádro se opřete o koupit před stavět a dodavatele posuzujte podle toho, jak snadno byste je mohli opustit, protože uzamčení nejvíc bolí, když nemáte lidi na migraci. Veďte jediný poctivý seznam, co financujete a co záměrně ne, a přezkoumávejte ho v pevném a lehkém rytmu, aby vzácný rozpočet sledoval těch pár výsledků, které platí účty.

**Podnik.** Napříč desítkami či stovkami týmů je úkolem soudržnost bez zácpy: centralizujte jen strategii, sdílené platformy, průřezové standardy a kompromis financování a provedení posuňte k týmům. Trvale financujte trvalé týmy sladěné s produktem, pořádejte čtvrtletní přezkum portfolia, který přesouvá kapacitu mezi tématy, a závislosti řiďte sdíleným registrem a mezitýmovým plánováním. Správa a audit jsou v tomto měřítku nezbytné, proto učiňte práci dodavatelů tak viditelnou jako interní a zaznamenávejte kompromis za každým prioritizačním rozhodnutím.

**Státní správa.** Právo veřejných zakázek, roční rozpočtové prostředky a veřejná odpovědnost utvářejí každý krok. Upřednostňujte modulární kontraktaci před monolitickým víceletým zadáním, financujte po etapách navázaných na prokázané výsledky a v odhadech oddělujte stavbu, provoz a udržování, aby udržování nikdy nebylo překvapením. Udržujte vlastní tým chytrého kupujícího, vlastněte svá data a rozhraní a do každé smlouvy pište ustanovení o ukončení a přechodu, protože povinnosti transparentnosti znamenají, že selhaný program se stane veřejnou auditovanou událostí, ne tichým odpisem.

## Příklady

**Startup.** Dvanáctičlenný startup v rané fázi financování má dvě malé čety a celou vrstvou portfolia jsou zakladatelé. Každé pondělí připnou práci jen ke dvěma zveřejněným výsledkům, aktivaci a hrubé marži, a otevřeně vyškrtnou vše, co neslouží ani jednomu, takže lesklá žádost o integraci se zaparkuje ve prospěch opravy odpadu při zaškolování. Financují krátkými sázkami, místo aby se vázali na čtvrtletí dopředu, a jediné vnější závislosti, které se nevyhnou, svému poskytovateli plateb, dají jednoho jmenovaného vlastníka, aby potichu nezdržela spuštění.

**Podnik.** Globální banka provozuje víc než sto dodávacích týmů napříč retailem, platbami a riziky. Pořádá čtvrtletní přezkum portfolia, kde malá skupina vedoucích přiděluje financování tuctu strategických témat, z nichž každé vede odpovědný pár: jeden obchodní a jeden inženýrský vedoucí. Týmy se financují trvale, ne po projektech. Čtvrtletní přezkum přesouvá kapacitu mezi tématy, místo aby rozpouštěl týmy. Sdílený registr závislostí a čtvrtletní plánovací akce vynášejí mezitýmové potřeby brzy. Výsledek: méně překvapivých skluzů a schopnost přesměrovat investice během čtvrtletí, když se posunou tržní podmínky.

**Státní správa.** Národní daňový úřad modernizující desítky let starý systém podávání odmítne jedinou monolitickou víceletou smlouvu ve prospěch modulární kontraktace: posloupnost menších, nezávisle hodnotných přírůstků, z nichž každý dodá fungující software, který občané mohou používat. O financování žádá po etapách navázaných na prokázané výsledky, čímž snižuje riziko velkého selhaného programu. Úřad si ponechá vlastní technický tým jako chytrého kupujícího, vlastní všechna data a rozhraní a do každé smlouvy s dodavatelem píše výslovná ustanovení o ukončení, takže žádný jediný integrátor nemůže poslání držet jako rukojmí.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost řízení portfolia pochází ze tří zdrojů: předejité plýtvání, rychlejší dodání hodnoty a méně selhání velkých programů. Předejité plýtvání jsou zdvojené systémy, které nikdy nepostavíte, a iniciativy nízké hodnoty, které nikdy nezafinancujete, protože pohled portfolia zviditelnil nadbytečnost. Rychlejší hodnota pochází z navrhování závislostí pryč, aby týmy přestaly čekat jeden na druhého. Největší návratností je však snížení rizika. Velké softwarové programy selhávají nebo výrazně přesahují ve vysoké míře a jediné předejité víceleté selhání může zastínit celé náklady portfoliové funkce.

Náklady přijetí jsou skutečné: role portfolia a programů, plánovací rytmy, nástroje a koordinační čas, který to vše spotřebuje. Cena *nepřijetí* je vyšší, ale rozptýlená, a proto ji snadno přehlédnete: nekoordinované výdaje, [utopené náklady](https://en.wikipedia.org/wiki/Sunk_cost) v nesladěné práci a skládající se brzda zpoždění závislostí napříč každou iniciativou. Když argumentujete vedení, rámujte řízení portfolia jako mechanismus, který proměňuje jeho strategii v dodávku a chrání ho před selháním velkých programů ničícím kariéry. Ukažte [celkové náklady vlastnictví](https://en.wikipedia.org/wiki/Total_cost_of_ownership) napříč stavbou, provozem a víceletým udržováním, ne jen úvodní stavbou, protože vedoucí, kteří financují jen stavbu, spolehlivě zaskočí provoz.

## Antivzory a úskalí

- **Prioritizace HiPPO.** Rozhodnutí řízená názorem nejlépe placeného člověka místo dokladů nebo dohodnutého rámce.
- **Roadmapa jako slib dat.** Zveřejňovat daleká data jako závazky a pak řídit na kalendář místo na výsledek.
- **Všechno je priorita číslo jedna.** Portfolio bez výslovných ne, takže vzácná kapacita je rozprostřená tak tence, že se nic nedokončí.
- **Slepota k závislostem.** Objevování mezitýmových závislostí při integraci místo při plánování.
- **Kontraktace na pronájem těl.** Nákup hodin dodavatelů místo výsledků a ztráta vlastní schopnosti posoudit kvalitu.
- **Utrácení ve stylu „použij, nebo ztrať“.** Rozpočtové závody na konci roku, které financují práci nízké hodnoty, aby se nevracely prostředky.
- **OKR jako řídicí věž.** Proměna cílů v přidělené úkoly a metriky hodnocení, což ničí poctivý signál, který mají poskytovat.
- **Zombie programy.** Víceleté snahy, které setrvačností čerpají financování dlouho po selhání jejich předpokladu.

## Model zralosti

**Úroveň 1: Zahájení.** Priority se stanovují ad hoc a mění se podle toho, kdo se ptá nejhlasitěji. Neexistuje pohled portfolia, takže závislosti vyplouvají jako krize při integraci a zdvojené systémy zůstávají nepovšimnuté. Dodavatelé se řídí objemem smlouvy místo výsledků a financování sleduje roční shony na konci roku.

**Úroveň 2: Rozvoj.** Inventář portfolia existuje a pravidelně se přezkoumává, ale praxe se liší tým od týmu. Cíle se zveřejňují, ale slabě se vážou na denní práci; některé týmy vedou registr závislostí a několik dodavatelů řídí na výsledky, jiné ani jedno. Rozpočtování je předvídatelné, ale stále po projektech, takže odpovědnost je jasnější než strategická soudržnost.

**Úroveň 3: Standardizace.** Strategie se čistě kaskáduje k týmům mělkou strukturou OKR a jeden rámec prioritizace je zdokumentovaný a uplatňovaný na celé portfolio. Mezitýmové plánovací akce vynášejí závislosti dřív, než kousnou, týmy se financují trvale, ne po projektech, a modulární kontraktace s přírůstkovým financováním je normou celé organizace, ne místním experimentem.

**Úroveň 4: Řízení.** Portfolio se měří proti základním hodnotám, nejen dokumentuje. Vedoucí sledují pohyb výsledků u každého financovaného tématu, náklady zpoždění u hlavních iniciativ, míry skluzu závislostí, dodávky dodavatelů proti dohodnutým výsledkům a podíl vázaných výdajů navázaný na prokázané výsledky. Kompromisy prioritizace a kritéria zastavení se vynucují na těchto dokladech a odchylka prognózy od skutečnosti u nákladů a harmonogramu pohání každé rozhodnutí o financování, ne přesvědčování.

**Úroveň 5: Orchestrace.** Plánování portfolia, programů a rizik je integrované a portfolio se průběžně převažuje, jak přicházejí doklady. Závislosti jsou z velké části navržené pryč pomocí platforem a jasných interních smluv, práce dodavatelů i interní sdílejí jeden pohled na hodnotu a riziko a rytmus financování odpovídá rytmu učení, takže organizace rutinně zastavuje, přesměrovává nebo znovu vymezuje práci bez dramat.

## Náměty k diskusi

- Jak mělká smí být kaskáda OKR, než přestane řídit práci, a jak hluboká, než se stane fikcí?
- Kdy vzorec prioritizace rozhodnutí zlepšuje a kdy jen pere něčí předem danou odpověď?
- Mají se platformové týmy financovat z centrálního rozpočtu, nebo přeúčtovávat spotřebitelským týmům, a jak to mění jejich pobídky?
- Jak daleko lze ve státním kontextu dotlačit přírůstkové a modulární financování v rámci stávajícího práva o rozpočtových prostředcích, než je potřeba změna zákona?
- Jak udržíte práci dodavatelů tak viditelnou jako interní, aniž byste se utopili v režii vykazování?
- Jaká je správná reakce, když produkt trvalého týmu ztratí strategickou relevanci: přesunout lidi, nebo rozpustit a postavit znovu?

## Hlavní poznatky

- Řízení portfolia proměňuje strategii v dodaný software tím, že rozhoduje, co financovat a v jakém pořadí napříč mnoha týmy.
- Prioritizujte odčítáním a zaznamenávejte kompromisy; portfolio, které říká ano všemu, nemá strategii.
- U velkých organizací jsou závazným omezením obvykle mezitýmové závislosti, ne programátorské úsilí; učiňte je viditelnými a navrhněte je pryč.
- Financujte trvalé týmy sladěné s produktem a peníze vázejte přírůstkově, aby stabilita lidí koexistovala s flexibilitou směru.
- Dodavatele spravujte jako součást portfolia, funkci chytrého kupujícího si ponechte a proti uzamčení se braňte vlastnictvím dat a doložkami o ukončení.
- Ve státní správě strukturujte programy do nezávisle hodnotných přírůstků, které zapadnou do víceletých cyklů financování a snižují riziko selhání velkých programů.

## Reference a další četba

- Donald G. Reinertsen, *The Principles of Product Development Flow*
- Marty Cagan, *Inspired* and *Empowered*
- John Doerr, *Measure What Matters*
- Christina Wodtke, *Radical Focus: Achieving Your Most Important Goals with OKRs*
- Mik Kersten, *Project to Product*
- Jez Humble, Joanne Molesky, and Barry O'Reilly, *Lean Enterprise*
- Project Management Institute, *The Standard for Portfolio Management*
- Axelos, *Managing Successful Programmes (MSP)*
- U.S. Digital Service, *Digital Services Playbook*
- UK Government Digital Service, *Service Manual* and *Technology Code of Practice*
- U.S. Government Accountability Office, *Agile Assessment Guide*
