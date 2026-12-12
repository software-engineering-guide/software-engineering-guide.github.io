# 11.5 Klíčové ukazatele výkonnosti (KPI)

## Přehled a motivace

**[Klíčový ukazatel výkonnosti](https://en.wikipedia.org/wiki/Performance_indicator) (KPI)** je metrika, kterou se vaše organizace záměrně rozhodla sledovat, protože odráží průběžné zdraví něčeho, na čem záleží. Slovo *klíčový* tu nese váhu: KPI není jakékoli číslo, které umíte sbírat, ale malá sada, o níž jste rozhodli, že stojí za to podle ní řídit. Zatímco cíl a klíčový výsledek (OKR) popisuje změnu, kterou právě ženete, KPI popisuje ustálený stav, který chráníte. Nejčistší způsob, jak oba držet od sebe: OKR jsou změna, kterou chcete; KPI jsou zdraví, které udržujete. Kapitola 11.4 je doprovodnou kapitolou o OKR, jejich rytmu a hodnocení; tato kapitola je o volbě KPI, jejich definování a ochraně před zkreslením.

U velkých týmů má disciplína, kterou dobrý KPI vnucuje, stejnou cenu jako metrika sama. V podnicích desítky týmů sledují místní čísla, která se potichu rozcházejí se strategií, a jeden dobře zvolený KPI může sladit stovky lidí na hodnotě, kterou zákazníci skutečně dostávají. Ve státní správě víceleté programy vážou veřejné peníze na zákonem uložené mandáty a „dodali jsme moduly ze specifikace prací“ není obhajoba, pokud se čekací doby nebo podvody nikdy nezlepšily. Špatně zvolený KPI kazí potichu: call centrum měřené *uzavřenými hovory za hodinu* bude uzavírat hovory, ne řešit problémy.

Tato kapitola je o tom, jak tyto volby a zábradlí kolem nich udělat správně. Kapitola 11.1 KPI stručně uvádí jako součást pipeline discovery; zde dostanete hloubku. Sázky jsou vysoké, protože KPI je pokyn převlečený za měření. Lidé optimalizují, co počítáte, takže by to, co počítáte, mělo být to, co chcete.

## Klíčové zásady

- **Klíčové, ne mnoho.** KPI je jedna z mála metrik, podle nichž jste se rozhodli řídit, ne všechno, co umíte sbírat.
- **Měřitelný, použitelný a vlastněný.** Každý KPI má jednu přesnou definici, zdroj pravdy, vlastníka a páku, která jím hýbe.
- **Zdraví, ne změna.** KPI sledují ustálený stav, který chráníte; OKR (kapitola 11.4) ženou změnu, kterou chcete.
- **Kde můžete, veďte předstižně, kde musíte, potvrzujte.** Upřednostňujte předstižné ukazatele; zpožděné používejte k ověření.
- **Vážte směrem k výsledkům.** Vstupy a výstupy se snadno počítají; hodnota žije ve výsledcích.
- **Předpokládejte, že každá metrika bude ohýbána.** Navrhujte proti [Goodhartovu zákonu](https://en.wikipedia.org/wiki/Goodhart%27s_law) pomocí poměrů, kohort a spárovaných zábradlí.
- **Ješitnost odmítejte.** Nezmění-li žádné čtení rozhodnutí, je metrika ozdobou.
- **Zobrazujte poctivě.** Dashboard má informovat během vteřin, aniž by zaváděl.

## Doporučení

### Definujte, co dělá KPI „dobrým“

Dobrý KPI projde čtyřmi zkouškami. Je **sladěný**: vede k vyslovenému cíli, takže jeho pohyb něco znamená. Je **měřitelný**: jedna přesná definice, jmenovaný **zdroj pravdy** (autoritativní systém záznamů), jednotka a metoda sběru, takže dva lidé, kteří ho počítají zvlášť, dojdou k témuž číslu. Je **použitelný**: odpovědný tým má páky, které jím skutečně hýbou. Je **vlastněný**: jeden odpovědný člověk nebo tým vlastní jeho trend, definici i kvalitu dat. Metrika, která v některé ze čtyř zkoušek selže, je kandidátem na smazání, ne na dashboard. Většina metrické veteše ve velkých organizacích jsou čísla, která selhávají alespoň ve dvou z nich a nikdy nebyla vyřazena.

### Třiďte metriky podle času a podle hodnotového řetězce

Dvě čočky udržují sadu KPI vyváženou. První je čas. **Předstižný ukazatel** je prediktivní a pohnutelný hned (registrace do zkušební verze, dokončení onboardingu); **zpožděný** je potvrzující a pomalý (roční tržby, odliv zákazníků). Předstižné ukazatele dovolí řídit dřív, než zpožděné vynesou verdikt, který už nezměníte. Druhou čočkou je hodnotový řetězec. **Vstupní metrika** měří vynaložené úsilí (odpracované hodiny, vydané dolary); **výstupní** měří, co systém vyrobil (dodané funkce, uzavřené tikety); **výsledková** měří změnu, kterou jste skutečně chtěli (udržené tržby, zkrácené čekání). Týmy tíhnou ke vstupům a výstupům, protože se snadno počítají a jsou plně v jejich moci, ale hodnota žije ve výsledcích. Sadu vážte směrem k výsledkům a dashboard plný jen výstupů berte jako varovný signál.

### Navrhujte metriky, které odolávají manipulaci

Předpokládejte Goodhartův zákon: když se míra stane cílem, přestane být dobrou mírou. Navrhujte proti němu od začátku, ne až po tom, co se zkreslení objeví.

- **Upřednostňujte poměry a míry před syrovými počty.** „Uzavřené tikety“ odměňují objem; „procento vyřešených při prvním kontaktu“ odměňuje vyřešení. Syrový počet lze ohnout tím, že se udělá víc něčeho bezcenného.
- **Používejte kohorty.** **Kohorta** je skupina definovaná sdíleným výchozím bodem (všichni uživatelé registrovaní v březnu). Vykazování po kohortách brání klesajícímu trendu schovat se uvnitř lichotivého souhrnu, který podpírá silný poslední měsíc.
- **Každý motivovaný KPI spárujte se zábradlím.** **Zábradelní metrika** je spárovaná protimetrika, která se nesmí zhoršit, zatímco tlačíte tu primární: doba vyřízení hovoru spárovaná se spokojeností zákazníků, aktivace spárovaná se zátěží podpory. Zábradlí dělá z podvádění viditelně drahou věc.

### Odmítejte ješitné metriky; vyžadujte použitelnost

**Ješitná metrika** spolehlivě roste, vypadá působivě a žádné rozhodnutí nezmění: kumulativní registrovaní uživatelé, zobrazení stránek, řádky kódu. Příznaky jsou konzistentní. Vždy jen roste. Je absolutním počtem, ne mírou. A nemá odpověď na otázku „co bychom dělali jinak, kdyby se toto číslo zdvojnásobilo?“ **Použitelná metrika** se naopak váže ke konkrétnímu chování, které můžete ovlivnit, a k rozhodnutí, které by změnila. Než přijmete jakýkoli KPI, ptejte se, jaký čin by spustilo dobré čtení a jaký špatné. Vedou-li obě k témuž chování, metriku zahoďte. Tento jediný test zmenší většinu navrhovaných dashboardů na polovinu.

### Postavte strom KPI pod jedinou hlavní (north star) metrikou

Nesledujte KPI jako plochý seznam. Uspořádejte je do **stromu KPI** (neboli stromu metrik): vrcholová metrika rozložená na metriky, které ji matematicky nebo kauzálně ženou, úroveň po úrovni, až k provozním mírám, které vlastní jednotlivé týmy. Strom vám řekne, kterou nižší metriku zkoumat, když se pohne horní, což mění „číslo kleslo“ na „příčinou je doba setrvání v tomto uzlu“. Na úplném vrcholu jmenujte jedinou **hlavní metriku** (north star): míru, která nejlépe vystihuje základní hodnotu dodávanou zákazníkům. U tržiště to mohou být dokončené transakce; u produktu týdenní aktivní používání klíčové funkce. Hlavní metrika slaďuje úsilí a brání útvarům optimalizovat protichůdná místní čísla, ale jen když měří hodnotu, ne ješitnost, a jen když ji vyvažují zábradlí. Mohla-li by vaše vrcholová metrika dál růst, zatímco zákazníci dostávají méně hodnoty, je to ješitnost převlečená za strategii.

### Stanovte základní hodnoty, cíle a prahy

KPI bez referenčního bodu je jen číslo na obrazovce. Každému dejte tři reference. **Základní hodnota** je současná nebo historická hodnota, aby byla změna smysluplná, ne záhadná. **Cílová hodnota** je hodnota, které chcete dosáhnout, s datem. **Prahy** spouštějí činnost dřív, než se cíl vyhraje, nebo prohraje: **varovný práh** vyvolá pozornost a **kritický práh** vyvolá zásah. Cíle ukotvěte v dokladech (minulém trendu, vnějším srovnání nebo kapacitním modelu), ne v optimismu kulatých čísel, a zdůvodnění si zapište. Zaznamenané zdůvodnění je to, co z minutí udělá poučení místo pouhého zklamání, protože můžete porovnat, co se stalo, s předpokladem, na němž cíl stál.

### Zobrazujte poctivě na dashboardech

Dashboard KPI má čtenáři dovolit během vteřin pochopit stav a trend, aniž by byl zaveden. Ukazujte trend v čase, ne osamělý snímek. Hodnotové osy začínejte od nuly, pokud nemáte vyslovený důvod to nedělat, protože useknuté osy zveličují malé změny v dramatické. Ukazujte variabilitu a nejistotu, ne falešnou přesnost. Doplňujte kontext, aby čtenář rozlišil skutečný posun od šumu: nasazení, incidenty, sezónnost, změny politik. Vyhýbejte se trikům grafů, které číslu lichotí: dvojitým osám naznačujícím korelaci, vybraným časovým úsekům a 3D efektům zkreslujícím proporce. Tyto praxe přímo souvisejí s analytikou a business intelligence (kapitola 7.3) a s produktovou analytikou a experimentováním (kapitola 7.4), kde tytéž standardy poctivosti řídí, jak čtete, co vám metrika říká.

### Převezměte slovníky provozních KPI

Provozní zdraví má zavedené slovníky KPI, které byste měli znovu používat, ne vynalézat. Z inženýrství spolehlivosti (kapitola 9.1): **ukazatel úrovně služby (SLI)** je měřený signál zdraví služby (latence, míra úspěšnosti); **cíl úrovně služby (SLO)** je cílový rozsah SLI (99,9 % požadavků uspěje); a **rozpočet chyb** je povolený nedostatek (0,1 %, které smíte utratit na riziko, než přestanete dodávat a stabilizujete). Z dodávací pipeline (kapitola 11.2): **metriky toku** sledují práci procházející systémem (doba toku, [propustnost](https://en.wikipedia.org/wiki/Throughput), [rozpracovaná práce](https://en.wikipedia.org/wiki/Work_in_process), efektivita toku) a čtyři metriky programu [DevOps Research and Assessment](https://en.wikipedia.org/wiki/DevOps_Research_and_Assessment) (DORA) párují rychlost se stabilitou: frekvenci nasazení, dobu průchodu změn, míru selhání změn a čas obnovy služby. Oba slovníky záměrně staví rychlost vedle stability, takže žádný tým nemůže vykázat skvělé číslo velocity tím, že potichu obětuje spolehlivost. Tytéž provozní KPI napájejí práci na inženýrské efektivitě a produktivitě vývojářů (kapitola 1.10).

### Splňte povinnosti veřejného sektoru ve vykazování výkonu

Státní správa přidává zvláštní požadavek: KPI jsou často **zveřejňované ukazatele výkonu** hlášené zákonodárným sborům, dozorovým orgánům a veřejnosti, někdy ze zákona. Zacházejte s nimi s mimořádnou přísností. Definici držte stabilní napříč vykazovacími obdobími, aby byl trend meziročně skutečně srovnatelný. Zdokumentujte metodiku a zdroj dat. Buďte poctiví o omezeních. Protože zveřejněná míra vytváří silné pobídky, je zvlášť náchylná ke Goodhartovu zkreslení: cíl zkrátit čekací listinu se splní přeřazením toho, kdo se počítá jako čekající. Každou zveřejněnou míru spárujte se zábradlími a auditujte definici samu, nejen číslo. Nejdůležitější otázkou o veřejném KPI často není „zlepšil se?“, ale „měří stále to, co tvrdil, že měří?“

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody |
|---|---|---|
| **Výsledkové metriky** | Slaďují úsilí se skutečným dopadem; těžko se ohýbají | Těžko se definují; pomalé, zašuměné; obtížná atribuce |
| **Vstupní a výstupní metriky** | Snadno se měří; jasné vlastnictví; rychlá zpětná vazba | Odměňují aktivitu před dopadem; slabá vazba na hodnotu |
| **Předstižné ukazatele** | Dovolují řídit brzy | Jsou prediktivní, takže zašuměnější a méně jisté |
| **Zpožděné ukazatele** | Autoritativní potvrzení | Přicházejí příliš pozdě na změnu výsledku |
| **Málo KPI** | Soustředění, jasnost, snadno se sdělují | Mohou minout rozměry; slepá místa |
| **Mnoho KPI** | Široké pokrytí; méně překvapení | Rozmělněná pozornost; únava z dashboardů; protichůdné signály |
| **Veřejné vykazování výkonu** | Odpovědnost, transparentnost, důvěra | Silný tlak k ohýbání; definice se politizují |

Ústředním napětím je **soustředění proti pokrytí**, vyostřené napětím **motivace proti zkreslení**. Chcete dost měr, abyste viděli celý obraz, dost málo, aby podle nich tým mohl skutečně jednat, a každou chráněnou, aby samo její motivování nezkazilo. Napětí řešte tím, že držíte malou sadu vlastněných a k výsledkům vážených KPI uspořádaných do stromu pod jednou hlavní metrikou a každou motivovanou míru párujete se zábradlím. Pokrytí pak vychází ze struktury stromu, ne z holého počtu metrik na obrazovce.

## Otázky k diskusi s týmem

1. **Máte jedinou hlavní metriku a měří dodanou hodnotu, nebo jen aktivitu?** Plochý seznam KPI dovolí útvarům optimalizovat protichůdná místní čísla, zatímco hlavní metrika slaďuje všechny na hodnotě, kterou zákazníci skutečně dostávají: dokončené transakce u tržiště, aktivaci u produktu. Ptejte se, zda by vaše vrcholová metrika dál stoupala, i kdyby zákazníci dostávali *méně* hodnoty, protože pokud ano, je to ješitnost převlečená za strategii. Ve velké organizaci je hlavní metrika tím, co brání, aby výhra jednoho týmu byla prohrou druhého, takže musí stát na vrcholu stromu KPI provozních měr, které týmy ovládají. Přineste současnou vrcholovou metriku a zkuste ji vystopovat dolů k tomu, co vlastní každý tým. Nespojuje-li se strom, je hlavní metrika ozdobou, ne mechanismem řízení.

2. **U každého motivovaného KPI: jaký je nejlevnější způsob ho ohnout a jaké zábradlí by podvod odhalilo?** Každá metrika, ke které připojíte odměnu nebo pověst, zve k optimalizaci čísla místo výsledku a nejlevnější cesta zřídka bývá ta, kterou jste zamýšleli. Sedněte si a ke každému KPI záměrně navrhněte zneužití: jak by rozumný tým udělal číslo dobré a přitom dělal méně toho, co skutečně chcete? Pak pojmenujte protimetriku, která by to zachytila (doba vyřízení spárovaná se spokojeností, aktivace spárovaná s tikety podpory, rychlost spárovaná s mírou chyb). Na tomto cvičení nejvíc záleží u metrik, které hlásíte nahoru nebo zveřejňujete, protože ty nesou nejsilnější pobídky, a proto nejsilnější tlak ke zkreslení. Neumíte-li ke KPI pojmenovat zábradlí, nejste ho ještě připraveni motivovat.

3. **Jsou vaše cíle ukotvené v dokladech a zapsali jste zdůvodnění u každého?** KPI bez základní hodnoty je jen číslo a cíl stanovený na kulatý údaj, protože zněl ambiciózně, se při minutí nedá vyložit. U každého KPI zkontrolujte, že nese základní hodnotu, cíl s datem, varovný a kritický práh a zaznamenané zdůvodnění čerpané z minulého trendu, srovnání nebo kapacitního modelu. Na tom nejvíc záleží u měr se zákonnou nebo smluvní váhou, kde „vyplatit 90 % platných žádostí do 21 dnů“ musí být obhajitelné, ne aspirační hádání. Přineste současné cíle a u každého se ptejte „proč toto číslo a ne vyšší nebo nižší?“ Je-li odpovědí ticho, byl cíl optimismem a minutí vás nic nenaučí.

4. **Kdybyste museli obhájit každou metriku na hlavním dashboardu, které by přežily a co vás stojí každá nepoužívaná?** Každý KPI nese opakovaný náklad: instrumentaci, pipeline, dlaždici na dashboardu a plátek pozornosti v každém přezkumu, takže sada, která narostla přírůstky, organizaci potichu zdaňuje, aniž by někdo rozhodl, že by měla. Napětím je soustředění proti pokrytí: příliš málo metrik a vznikají slepá místa, příliš mnoho a žádný tým nemůže podle žádné jednat. Přineste celý inventář a u každé metriky odpovězte, jaké rozhodnutí by spustilo dobré nebo špatné čtení; ty bez odpovědi jsou ozdobou, kterou platíte udržovat. U podniku s desítkami týmových dashboardů nebo státního orgánu vykazujícího proti zákonnému rámci záleží na disciplíně vyřazování metrik stejně jako na jejich přidávání, protože nepoužívaná zveřejněná míra stále zve k ohýbání a při auditu se musí stále hájit.

5. **Jaký podíl vašeho dashboardu měří výsledek, který jste skutečně chtěli, a ne vynaložené úsilí nebo vyrobený výstup?** Týmy tíhnou ke vstupům a výstupům, protože se snadno počítají a jsou plně v jejich moci, a přesto hodnota žije ve výsledcích, které jsou pomalejší, zašuměnější a hůř přiřaditelné. Spočítejte dlaždice: je-li dashboard téměř celý z dodaných funkcí, uzavřených tiketů a zapsaných hodin, měří aktivitu a říká jí výkon. Přineste každou metriku rozřazenou jako vstup, výstup nebo výsledek a buďte poctiví, která rozhodnutí by se změnila, kdyby se pohnul jen výsledek. Ve velké organizaci je tato rovnováha místem, kde se skrývá místní optimalizace, protože divize může léta vykazovat vynikající výstupní čísla, zatímco výsledek, na kterém záleží financujícímu, udržené tržby nebo zkrácené čekání, potichu eroduje; ve státní správě je zpráva jen o výstupech („dodané moduly“) přesně tou odpovědí, které se dozorové orgány naučily nevěřit.

6. **Kdo u každého KPI vlastní definici a zdroj pravdy a došly by dva týmy počítající nezávisle k témuž číslu?** Metrika bez jediného odpovědného vlastníka a jediného autoritativního systému záznamů se stává trvalým sporem, když dvě skupiny hlásí „aktivní uživatele“ z různých dotazů a schůzku stráví slaďováním čísel místo řízením trendu. Protilehlým tahem je autonomie proti konzistenci, protože týmy chtějí instrumentovat po svém, ale KPI, který v různých místnostech znamená různé věci, se nedá sloučit do sdílené hlavní metriky. Přineste definici, jednotku, zdroj pravdy a jmenovaného vlastníka každé metriky a několik otestujte tím, že je dva lidé spočítají nanovo. U podniků slučujících metriky napříč obchodními jednotkami a u státních měr držených ze zákona stabilních napříč vykazovacími obdobími není posunutá nebo sporná definice drobnou nepříjemností, je to selhání, které dělá celou zprávu o výkonu neobhajitelnou.

## Pohled podle sektoru

**Startup.** S hrstkou lidí a krátkou přistávací dráhou by se celý firemní dashboard měl vejít na jednu obrazovku: jedna hlavní metrika měřící, zda zákazníci stále dostávají hodnotu, její dva nebo tři hybatele a jedno zábradlí. Ješitné počty, jako kumulativní registrace, vyřaďte brzy, než utvoří rozhodnutí, a hlavní metriku rozdělte do kohort podle týdne registrace, aby silné spuštění nemohlo skrýt odliv pod povrchem. Rychlost má větší význam než bohatá sada metrik, proto instrumentujte jen těch pár čísel, podle kterých budete skutečně jednat, a zbytek vynechte.

**Malá firma.** Nejspíš nemáte analytika ani čas stavět pipeline, proto se opřete o slovníky KPI už zabudované v nástrojích, které vlastníte: dashboardy pokladního, podpůrného nebo účetního softwaru. Vyberte dvě nebo tři míry, které souvisejí s přežitím (míra opakovaných nákupů, dny hotovosti v ruce, včasné plnění), a každé dejte základní a cílovou hodnotu, místo abyste sledovali drift syrových počtů. Upřednostňujte poměry, které přečtete na první pohled, před zprávami, které musíte skládat ručně.

**Podnik.** Problémem jsou desítky týmů optimalizujících protichůdná místní čísla, proto je práce strom KPI pod jednou hlavní metrikou, přesné definice se jmenovaným zdrojem pravdy a zábradlí u každé motivované míry. Standardizujte definice, aby se metrika čistě slučovala napříč obchodními jednotkami, provozní SLI, SLO a metriky DORA integrujte s obchodními KPI a sadu spravujte jako portfolio, které se prořezává, nejen roste. Auditujte definice, nejen čísla, protože ve velkém potichu předefinovaná metrika zavádí tisíce lidí najednou.

**Státní správa.** KPI jsou často zveřejňované ukazatele výkonu hlášené zákonodárným sborům ze zákona, proto každou definici držte napříč obdobími stabilní, zdokumentujte metodiku a zdroj dat a buďte poctiví o omezeních. Zveřejněné cíle nesou nejsilnější tlak k ohýbání, proto každý spárujte se zábradlími a zadejte nezávislý audit samotné definice, který potvrdí, že například žadatelé, kteří stále čekají, nejsou z počtu přeřazeni. Úspěch definujte jako výsledky pro občany, ne jako dodané moduly, protože „dodali jsme specifikaci prací“ není odpověď zákonodárnému sboru, který se ptá, zda se čekací doby nebo podvody skutečně zlepšily.

## Příklady

**Startup.** Šestičlenný startup s aplikací produktivity slaví stoupající graf „celkový počet registrovaných uživatelů“, dokud se člen představenstva nezeptá, zda produkt někdo skutečně dál používá. Ješitný počet vyřadí a jako hlavní metriku přijme sedmidenní aktivaci rozdělenou do kohort podle týdne registrace, aby silné spuštění nemohlo skrýt odliv. Dá jí základní hodnotu (25 %), cíl (45 %) a varovný a kritický práh a spáruje ji se zábradlím (tikety podpory na aktivního uživatele), aby si aktivaci nemohl nahonit vlezlým onboardingem. Celý firemní dashboard se vejde na jednu obrazovku: hlavní metrika, její dva hybatele a zábradlí. Když KPI míří k varovnému prahu, ze stromu ví, kterého hybatele zkoumat nejdřív.

**Podnik.** Globální logistická firma přijme jako hlavní metriku *míru doručení včas* a pod ní postaví strom KPI: dochvilnost vyzvednutí, doba setrvání v uzlu a úspěšnost poslední míle, každé vlastněné jmenovaným regionálním vedoucím se základní a cílovou hodnotou a varovným a kritickým prahem. Každý KPI rychlosti je spárovaný se zábradlím, takže míra včasnosti cestuje s mírou poškození a žádný region nemůže trefit číslo tím, že balíky v honbě za rychlostí rozbíjí. SLO platformy (dostupnost sledovacího API 99,95 %, kapitola 9.1) a metriky DORA (kapitola 11.2) sedí na inženýrském dashboardu vedle obchodních KPI. Když míra včasnosti v jednom regionu klesne k varovnému prahu, strom určí jako příčinu dobu setrvání v daném uzlu a náprava je cílená, ne celofiremní zmatek. Metriky, které se tým v tomto čtvrtletí rozhodne *pohnout*, se stanou klíčovými výsledky v jeho OKR (kapitola 11.4); ostatní zůstávají stálými zábradlími.

**Státní správa.** Státní úřad pojištění v nezaměstnanosti hlásí jako zveřejňovaný ukazatel výkonu *mediánový počet dnů od žádosti do první platby*, rozdělený do kohort podle měsíce žádosti, aby dobré čtvrtletí nemohlo zakrýt rostoucí nedodělky, místo ješitného počtu „vyřízených žádostí“. Tuto míru spáruje se zábradlími (přesnost plateb a míra zrušení po odvolání), aby se rychlost nedala koupit chybami. Definice „mediánového počtu dnů“ je napříč lety zmrazená a veřejně zdokumentovaná a nezávislý audit kontroluje definici samu a potvrzuje, že žadatelé, kteří stále čekají, nejsou potichu z počtu přeřazeni. Provozní SLI z první linie (dostupnost portálu, míra přijetí hovorů) napájejí provozní dashboard pod zveřejněnými mírami. Protože se úspěch definuje jako *výsledky pro žadatele*, ne jako *dodané moduly*, úřad může zákonodárnému sboru ukázat měřitelnou veřejnou hodnotu, která obstojí při zkoumání.

## Obchodní zdůvodnění: motivace, ROI a TCO

Výnos dobrého KPI pochází ze **soustředění a sladění**, které brání největšímu skrytému nákladu velkých organizací: mnoha týmům, které pracují tvrdě a včas na věcech, které neposouvají strategii. Když je malá sada měr, na kterých záleží, výslovná a viditelná, vyplavou zdvojená úsilí, protichůdné místní cíle se sladí dřív, než se srazí, a práce s nízkou hodnotou ztrácí krytí. Nejdražším zdrojem velké organizace je sladěná pozornost jejích lidí a dominantním výnosem KPI je přesměrovaná kapacita.

Nákladem *špatného* KPI není dashboard. Jsou to čtvrtletí úsilí optimalizujícího číslo, zatímco skutečný výsledek eroduje, plus náklad na rozplétání ohnutého chování potom. Call centrum, které rok minimalizovalo dobu vyřízení a maximalizovalo opakované kontakty, vytvořilo záporný výnos zcela díky jediné dobře míněné metrice a pak muselo přestavět jak proces, tak důvěru zaměstnanců.

**[Celkové náklady vlastnictví](https://en.wikipedia.org/wiki/Total_cost_of_ownership) (TCO)** KPI jsou skromné, ale skutečné a opakované. Každá metrika nese průběžný náklad: instrumentaci a pipeline na sběr, dashboardy na zobrazení, přezkumné schůzky na projednání a mentální zátěž další věci k hlídání. Tento opakovaný náklad je nejsilnějším argumentem pro *malou* sadu, v níž si každý KPI zaslouží své místo, protože nepoužívaná metrika stále stojí peníze na údržbu. Udržujte sadu malou, definice přesné a zábradlí na místě a vaše KPI svou režii mnohokrát splatí předejitým chybným nasměrováním.

## Antivzory a úskalí

- **Ješitné metriky:** kumulativní počty, které jen rostou a žádné rozhodnutí nezmění.
- **Fixace na metriku:** chování optimalizuje číslo, ne výsledek, protože mezeru neodhalí žádné zábradlí.
- **Nevlastněné nebo špatně definované KPI:** žádná odpovědná osoba, nebo dva týmy počítající „aktivního uživatele“ jinak a přou se místo řízení.
- **Dashboardy jen o výstupech:** všechno měřené je to, co tým vyrobil; nic neměří změnu, kterou to způsobilo.
- **Plochý seznam bez stromu:** desítky ukazatelů bez hlavní metriky, takže pohybující se číslo nenapoví, kam se dívat.
- **Kulaté cíle bez zdůvodnění:** cíl zvolený, protože zněl odvážně, nevyložitelný při minutí.
- **Nepoctivé grafy:** useknuté nebo dvojité osy, vybraná okna a 3D efekty, které vyrábějí příběh.
- **Zveřejněné míry ohnuté redefinicí:** cíl čekací listiny splněný změnou toho, kdo se počítá jako čekající.
- **Záměna KPI a OKR:** brát stálou metriku zdraví jako čtvrtletní cíl změny, nebo naopak (kapitola 11.4).

## Model zralosti

- **Úroveň 1, Zahájení:** Metriky jsou většinou ješitné počty bez základních hodnot, cílů, vlastníků a sdílených definic. Dashboardy ukazují snímky bez trendu, vykazování je reaktivní a ad hoc a nikdo neumí říct, na kterém čísle záleží nejvíc.
- **Úroveň 2, Rozvoj:** KPI existují v některých týmech se základními a cílovými hodnotami, jsou ale hlavně výstupní, definice se mezi týmy liší a zábradlí chybí. Praxe je napříč organizací nekonzistentní a ohýbání se objevuje a nerozpoznává jako ohýbání.
- **Úroveň 3, Standardizace:** Soudržná a vlastněná sada KPI má přesné definice a jmenovaný zdroj pravdy, zdokumentované a vynucované v celé organizaci. Metriky jsou rozřazené na předstižné a zpožděné a na vstupní, výstupní a výsledkové; motivované míry jsou spárované se zábradlími; a grafy se v každém týmu řídí standardy poctivého zobrazení.
- **Úroveň 4, Řízení:** Sada KPI se sama měří a řídí proti základním hodnotám. V čase se sleduje přesnost definic, míra chyb kvality dat a jak často se každá metrika ohýbá; cíle se každý cyklus přezkoumávají proti dokladům; varovné a kritické prahy spouštějí zdokumentované zásahy; a definice se auditují, takže zveřejněná míra stále měří to, co tvrdila. Goodhartovy účinky se sledují záměrně, ne objevují po škodě.
- **Úroveň 5, Orchestrace:** Strom KPI váže míry z první linie k jediné hlavní metrice; v sadě převažují výsledkové metriky; a provozní SLI, SLO, metriky DORA a toku se integrují s obchodními KPI. Metriky, které se tým rozhodne pohnout, čistě vstupují do jeho OKR (kapitola 11.4) a organizace průběžně KPI vyřazuje, nahrazuje a mění jejich rozsah, jak se posouvají strategie a obraz rizik.

## Náměty k diskusi

1. Které z vašich KPI by dál stoupaly, i kdyby se produkt nebo služba zhoršovaly?
2. U každého motivovaného KPI: jaký je nejlevnější způsob ho ohnout a jaké zábradlí by podvod odhalilo?
3. Kolik metrik na dashboardu jsou výsledky a kolik vstupy nebo výstupy, které počítáte, protože jsou snadné?
4. Které z vašich metrik nemají vlastníka nebo jedinou dohodnutou definici a co vás tato nejednoznačnost stála na sporech?
5. U míry, kterou hlásíte nebo zveřejňujete: dal by se cíl splnit redefinicí míry místo zlepšením výsledku?
6. Kdybyste museli dashboard seškrtat na pět metrik, které by přežily a stojí na vrcholu těch pěti hlavní metrika?

## Hlavní poznatky

- **KPI** je metrika zvolená proto, že odráží cíl, který chcete chránit; dobrá je **sladěná, měřitelná, použitelná a vlastněná**.
- **OKR jsou změna, kterou chcete; KPI jsou zdraví, které udržujete.** O OKR, rytmu a hodnocení viz kapitolu 11.4.
- Metriky třiďte na **předstižné a zpožděné** a na **vstupní, výstupní a výsledkové** a sadu vážte směrem k **výsledkům**.
- Předpokládejte **Goodhartův zákon**: každý motivovaný KPI spárujte se **zábradlím** a upřednostňujte **poměry a kohorty** před syrovými počty.
- Odmítejte **ješitné metriky**; uspořádejte KPI do **stromu** pod jedinou **hlavní metrikou**; každé dejte **základní a cílovou hodnotu a prahy**.
- Zobrazujte **poctivě** (kapitoly 7.3 a 7.4) a znovu používejte provozní slovníky: **SLI, SLO a rozpočty chyb** (kapitola 9.1) a **metriky DORA a toku** (kapitola 11.2).
- Ve státní správě zacházejte se **zveřejňovanými mírami** s mimořádnou definiční přísností a auditujte definici, nejen číslo.

## Reference a další četba

- *Key Performance Indicators: Developing, Implementing, and Using Winning KPIs*, by David Parmenter (a practical framework for selecting and structuring KPIs).
- *Lean Analytics*, by Alistair Croll and Benjamin Yoskovitz (vanity versus actionable metrics, and the One Metric That Matters).
- *The Lean Startup*, by Eric Ries (actionable versus vanity metrics, and cohort analysis).
- *How to Measure Anything*, by Douglas W. Hubbard (defining and quantifying the seemingly unmeasurable).
- *The Visual Display of Quantitative Information*, by Edward R. Tufte (honest, high-integrity data graphics).
- *Site Reliability Engineering*, by Betsy Beyer, Chris Jones, Jennifer Petoff, and Niall Richard Murphy, eds. (SLIs, SLOs, and error budgets).
- *Accelerate*, by Nicole Forsgren, Jez Humble, and Gene Kim (the DORA delivery and stability metrics).
- Goodhart, C. A. E., "Problems of Monetary Management: The UK Experience" (1975): the origin of Goodhart's law; see also Marilyn Strathern's widely quoted formulation.
- U.S. Government Accountability Office (GAO) guidance on performance measurement and the GPRA Modernisation Act: public-sector performance-reporting practice.
