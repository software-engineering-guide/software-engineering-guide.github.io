# 1.2 Topologie týmů a návrh organizace

## Přehled a motivace

To, jak rozdělíte lidi do týmů, určuje, jaký software můžete postavit a jak rychle. Není to metafora. Je to téměř mechanický důsledek známý jako [Conwayův zákon](https://en.wikipedia.org/wiki/Conway%27s_law): organizace navrhují systémy, které zrcadlí jejich vlastní komunikační struktury. Pokud [překladač](https://en.wikipedia.org/wiki/Compiler) staví tři týmy, dostanete třípásmový překladač. Pokud je vaše platební logika rozdělena mezi frontendový tým, backendový tým a databázový tým, každá změna plateb vyžaduje koordinaci všech tří. U malé organizace je to zvládnutelné. U velké se tvar organizačního schématu stává dominantním omezením vašeho inženýrství, architektury, rychlosti dodávek i kvality. Navrhovat strukturu týmů je proto prvořadá inženýrská činnost, ne dodatečná myšlenka personálního oddělení.

Topologie týmů vám dávají promyšlenou slovní zásobu pro tento návrh. Namísto toho, aby struktura vznikala náhodně přes reorganizace a počty lidí, zralé organizace volí typy týmů a způsoby interakce záměrně a znovu je posuzují, jak se systém a podnikání vyvíjejí. Cílem je udržet [kognitivní zátěž](https://en.wikipedia.org/wiki/Cognitive_load) každého týmu nízkou, tedy celkové množství, které musí tým držet v hlavě, aby byl efektivní, aby týmy mohly vlastnit svou doménu od začátku do konce a dodávat plynulý tok hodnoty, aniž by neustále čekaly na ostatní.

Pro podniky a státní správu je tato disciplína rozhodující. Velké organizace se přirozeně rozrůstají do hlubokých hierarchií, sdílených služeb s dlouhými frontami a řetězců předávání, které promění dvoudenní změnu v dvouměsíční projekt. Státní správa přidává hranice zadávání zakázek, týmy kontraktorů a předepsané [oddělení povinností](https://en.wikipedia.org/wiki/Separation_of_duties), které vlastnictví ještě víc tříští. Výslovný návrh topologie je způsob, jak tyto organizace získávají zpět plynulost: sladit týmy s toky hodnoty, vybudovat platformy, které snižují kognitivní zátěž, a zvolit vzory interakce, které činí závislosti viditelnými a záměrnými místo skrytých a neustálých.

## Klíčové zásady

- Conwayovu zákonu se nedá uniknout; navrhujte týmy tak, aby odpovídaly softwarovému inženýrství, které chcete („inverzní manévr“).
- Optimalizujte kognitivní zátěž týmu, ne maximální vytížení jednotlivců.
- Dávejte přednost týmům zaměřeným na tok, které vlastní řez hodnoty od začátku do konce.
- Platformy existují, aby snižovaly kognitivní zátěž týmů zaměřených na tok, ne aby hlídaly bránu.
- Interakce mezi týmy dělejte výslovné a málo početné: spolupráce, X-jako-služba nebo usnadňování.
- Minimalizujte závislosti; každé předání mezi týmy je fronta a riziko.
- Struktura týmů je živý návrh, který se musí vyvíjet, jak se mění systém a podnikání.

## Doporučení

### Používejte čtyři základní typy týmů

Topologie týmů definují čtyři typy týmů, které pokrývají většinu potřeb. Týmy zaměřené na tok jsou výchozí: každý vlastní nepřetržitý tok práce pro konkrétní produkt, službu nebo uživatelskou cestu od začátku do konce. Platformní týmy poskytují interní produkty (výpočetní výkon, nasazování, datové pipeline, identitu), které týmy zaměřené na tok využívají samoobslužně, čímž snižují jejich kognitivní zátěž. Podpůrné týmy jsou specialisté (testování, bezpečnost, pozorovatelnost), kteří koučují týmy zaměřené na tok při budování schopnosti a pak ustoupí. Týmy pro složité podsystémy vlastní komponenty vyžadující hlubokou specializovanou odbornost (cenový engine, [videokodek](https://en.wikipedia.org/wiki/Video_codec), kryptografický modul), kde nedává smysl, aby tyto znalosti držel každý tým. Většina vašich týmů by měla být zaměřená na tok; ostatní tři typy existují, aby je podporovaly.

### Použijte inverzní Conwayův manévr

Protože software zrcadlí strukturu vaší organizace, tvarujte týmy tak, aby vytvářely software, který chcete. Chcete volně vázané služby s jasnými hranicemi? Vytvořte volně vázané týmy s jasnými hranicemi vlastnictví. Chcete platební schopnost, která se dodává ve vlastním rytmu? Sestavte platební tým, který ji vlastní od začátku do konce. Nebojujte s Conwayovým zákonem hrdinskou koordinací. Překreslete hranice týmů tak, aby se požadovaná architektura stala cestou nejmenšího odporu.

### Řiďte kognitivní zátěž výslovně

Tým zvládne jen omezené množství. Kognitivní zátěž zahrnuje složitost domény, technologie, provozní břemeno a šíři zainteresovaných stran. Když tým vlastní příliš mnoho nesouvisejících služeb, kvalita i rychlost se zhroutí. Omezte proto odpovědnosti každého týmu na doménu, kterou dokáže skutečně ovládnout, a používejte platformy a podpůrné týmy, aby mu odlehčily od nediferencované složitosti. Držte týmy zhruba na pěti až devíti lidech: dost malé na snadnou komunikaci a dost malé, aby se dalo říct, že je nasytí pár pizz.

### Volte způsoby interakce záměrně

Omezte interakce týmů na tři způsoby. Spolupráce je úzká práce s vysokou propustností mezi dvěma týmy po stanovenou dobu; je mocná pro objevování, ale drahá, takže ji držte dočasnou. X-jako-služba je čistý vztah poskytovatel/spotřebitel s dobře definovaným rozhraním, ideální pro využívání platformy ve velkém. Usnadňování je situace, kdy jeden tým pomáhá druhému učit se, což dělají podpůrné týmy. Pojmenujte způsob u každého důležitého vztahu mezi týmy a dlouhotrvající spolupráci mezi týmiž dvěma týmy čtěte jako signál, že jejich hranice je na špatném místě.

### Zvolte provozní model pro průřezové funkce

Bezpečnost, data, design a podobné obory lze organizovat třemi způsoby: centralizovaně (jeden tým je vlastní pro všechny), federovaně (specialisté zapojení na částečný úvazek, koordinující se přes cech) nebo vestavěně (dedikovaný specialista uvnitř každého týmu zaměřeného na tok). Centralizovaný model dává konzistenci a hloubku, ale stává se úzkým hrdlem. Vestavěný dává rychlost a kontext, ale hrozí nekonzistence a duplicita. Federovaný (často model náboj a paprsky nebo [komunita praxe](https://en.wikipedia.org/wiki/Community_of_practice)) leží mezi nimi. Volte podle funkce a podle měřítka. Většina velkých organizací končí u federovaného modelu pro tyto obory, s malým centrálním jádrem, které stanovuje standardy.

### Investujte do inner-source

[Inner-source](https://en.wikipedia.org/wiki/Inner_source) přináší vzory spolupráce z [open-source](https://en.wikipedia.org/wiki/Open-source_software) dovnitř organizace: sdílené interní repozitáře, zveřejněné zásady přispívání, [revize kódu](https://en.wikipedia.org/wiki/Code_review) napříč hranicemi týmů a jasní správci. Když tým potřebuje změnu v komponentě jiného týmu, může ji přímo přispět místo toho, aby zakládal tiket a čekal ve frontě. To uvolňuje závislosti mezi týmy bez rozpuštění vlastnictví a přirozeně šíří znalosti a standardy napříč velkou inženýrskou populací.

## Kompromisy: výhody a nevýhody

| Model pro průřezové funkce | Výhody | Nevýhody |
| --- | --- | --- |
| Centralizovaný (jeden tým pro všechny) | Konzistence, hluboká odbornost, jasné standardy | Úzké hrdlo, fronty, ztráta kontextu produktu |
| Federovaný (náboj a paprsky, cechy) | Vyvažuje konzistenci a rychlost; sdílí znalosti | Vyžaduje koordinační disciplínu; odpovědnost se může rozmazat |
| Vestavěný (specialista na tým) | Rychlý, bohatý na kontext, silné vlastnictví | Duplicita, nekonzistence, těžko obsaditelný ve velkém |

| Typ týmu | Nejlepší pro | Riziko při nadužívání |
| --- | --- | --- |
| Zaměřený na tok | Většinu dodávek produktů a služeb | Žádné; měl by dominovat |
| Platformní | Snižování sdílené kognitivní zátěže | Stane se strážcem brány ve slonovinové věži |
| Podpůrný | Dočasné šíření schopnosti | Změní se v trvalou závislost |
| Pro složité podsystémy | Skutečně hluboké specializované domény | Slouží jako výmluva pro hromadění běžné práce |

Opakujícím se kompromisem je autonomie versus konzistence. Plně autonomní týmy se pohybují rychle, ale rozcházejí se ve standardech, nástrojích a bezpečnostním postoji. Plně centralizované řízení udržuje konzistenci, ale dusí plynulost. Dobrý návrh topologie najde šev: autonomie pro dodávky zaměřené na tok plus tenké centrální standardy a platformy vyšlapané cesty (dobře podporované výchozí nástroje, které dělají vyhovující volbu snadnou) pro věci, které skutečně musí být konzistentní.

## Otázky k diskusi s týmem

1. **Jaké konkrétní signály vám řeknou, že je kognitivní zátěž týmu příliš vysoká, než se zhroutí kvalita?** „Omezte každý tým na doménu, kterou dokáže ovládnout“ se snadno řekne a těžko se podle toho jedná bez důkazů, protože kognitivní zátěž zůstává neviditelná, dokud se nezhorší dodávky a spolehlivost. Sledujte měřitelné příznaky: počet nesouvisejících služeb nebo repozitářů, které tým vlastní, jak dlouho trvá zapracování, mezi kolika doménami musí jeden inženýr během týdne přepínat kontext a rostoucí míru incidentů v koutech působnosti týmu. U velké organizace na tom záleží, protože přetížené týmy se tiše stávají úzkými hrdly, které žádný diagram reorganizace nepředpoví. Přineste tato čísla do diskuse spolu s vlastním pocitem týmu, co udrží a neudrží v hlavě. Pokud signály říkají přetížení, řešením je přesunout nediferencovanou práci na platformu nebo podpůrný tým, ne žádat víc hrdinství.

2. **Stojí reorganizace tady skutečně za narušení, nebo krmíte závislost na reorganizacích?** Překreslení hranic pro aplikaci inverzního Conwayova manévru je mocné a každá reorganizace také ničí stabilitu, kterou týmy potřebují k semknutí, a vynuluje těžce získané znalosti domény. Konkurující úvahy jsou průběžná koordinační daň současné struktury versus jednorázové náklady a ránu morálce při její změně. V podnikovém a státním prostředí dělají hranice zadávání zakázek, týmy kontraktorů a předepsané oddělení povinností reorganizace pomalejší a dražší, takže laťka by měla být vyšší. Přineste důkazy o zpoždění způsobeném závislostmi: kolik iniciativ je zablokováno čekáním na jiný tým a jak dlouho. Reorganizujte, když je to čekání strukturální a velké, a vzdorujte přeskupování, když je bolest dočasná nebo by se levněji vyřešila příspěvky v rámci inner-source a jasnějšími rozhraními.

3. **U bezpečnosti, dat a designu, jaká událost vás spustí k přechodu mezi vestavěným, federovaným a centralizovaným modelem?** Doporučení kapitoly je volit podle funkce a podle měřítka a těžší disciplínou je předem rozhodnout, jaký růst nebo riziko vás přiměje volbu přehodnotit. Model, který vyhovuje padesáti inženýrům, se může u pěti set stát úzkým hrdlem nebo katastrofou konzistence a podniky a státní orgány zvlášť potřebují pojmenovat standardy, které malé centrální jádro vždy drží. Přineste současné doby ve frontách a mezery v konzistenci u každé funkce: centrální bezpečnostní tým s vícetýdenními frontami revizí je signál k federaci, zatímco vestavění specialisté vyrábějící nekompatibilní datové modely jsou signál k přidání centrálního jádra standardů. Spouštěč určete už nyní, například práh délky fronty nebo auditní zjištění, aby se změna stala plánovaným vývojem, ne krizovou reakcí. Odpověď určuje, kam investujete do vyšlapaných cest a šampionů versus do centrálního náboje.

4. **Jak poznáte, zda váš platformní tým skutečně snižuje kognitivní zátěž, nebo se tiše stává strážcem brány?** Platforma existuje, aby samoobsluhou udělala vyhovující a spolehlivou volbu snadnou, a týž tým se může sklouznout k nařizování nástrojů, ruční revizi každého požadavku a přidávání tření, které měl odstranit. Pro velkou organizaci tento rozdíl rozhoduje, zda se investice do platformy vrátí, nebo se změní v centrální úzké hrdlo, za kterým stojí ve frontě každý tým zaměřený na tok. Konkurující úvahy jsou konzistence a kontrola na jedné straně proti autonomii spotřebitelů a plynulosti na druhé. Přineste důkazy, které spotřebitel pozná: jak dlouho trvá týmu zaměřenému na tok samoobslužně získat nové prostředí nebo pipeline bez zakládání tiketu, poměr samoobslužných akcí k akcím zprostředkovaným člověkem a přijetí platformy měřené týmy, které si ji vybírají, ne týmy, které na ni byly nuceny. V podnikovém a státním prostředí trvejte na tom, aby platforma generovala auditní a compliance důkazy automaticky, ne ručními branami, protože platforma, která splňuje pravidla oddělení povinností vložením lidského revizora, znovu vytvořila úzké hrdlo, které měla rozpustit.

5. **Které z vašich vztahů mezi týmy se usadily v trvalou spolupráci a co by každý z nich změnilo na čisté servisní rozhraní nebo překreslenou hranici?** Způsob spolupráce má být intenzivní a dočasný a párování, které nikdy nekončí, je obvykle signál, že vlastnictví sedí na špatném místě nebo že rozhraní mezi dvěma týmy nebylo nikdy výslovně stanoveno. Ve velkém měřítku na tom záleží, protože nepojmenovaná, trvalá spolupráce je místo, kde se skrývají náklady na koordinaci: nevidíte ji v žádném organizačním schématu, a přesto zatěžuje každou změnu, které se oba týmy dotknou. Konkurující úvahy jsou hodnota objevování při zůstání blízko versus plynulost, kterou získáte přeměnou vztahu na smlouvu X-jako-služba s definovaným rozhraním nebo sloučením odpovědnosti do jediného týmu. Přineste seznam dvojic týmů, které nepřetržitě spolupracovaly déle než čtvrtletí, změny, které v posledních měsících vyžadovaly oba týmy, a zda by se mezi nimi dalo zapsat stabilní rozhraní. V podnikovém a státním kontextu, kde hranice kontraktorů a dílčí zakázky mohou zmrazit předání na léta, pojmenujte, které vztahy můžete převést rozhraním a příspěvky v inner-source a které jsou smluvně pevné a musí se řídit jako výslovné závislosti.

6. **Když podpůrný tým pomáhá jinému týmu vybudovat schopnost, jak poznáte, že uspěl a může ustoupit, místo aby se stal trvalou závislostí?** Podpůrné týmy mají koučovat tým zaměřený na tok k zvládnutí testování, bezpečnosti nebo pozorovatelnosti a pak jít dál, a bez výslovné podmínky ukončení koučovací vztah ztuhne v trvalou službu, kterou tým zaměřený na tok nikdy skutečně nepřevezme. U velké organizace je to rozdíl mezi rozšířením schopnosti do desítek týmů a vytvořením nového sdíleného úzkého hrdla, které se každý rok škáluje hůř. Konkurující úvahy jsou hloubka a konzistence, které poskytuje specializovaný tým, proti autonomii a vlastnictví od začátku do konce, které se snažíte vybudovat v týmech zaměřených na tok. Přineste důkazy o přenosu schopnosti: zda přijímající tým nyní zvládá práci bez přítomnosti podpůrného týmu, na kolik týmů je pevná podpůrná skupina zavázána najednou a jak dlouho každé zapojení trvá nad rámec zamýšleného předání. V podnikovém a státním prostředí, kde vzácná specializovaná dovednost může sedět za jediným centrálním týmem nebo jedinou smlouvou, předem rozhodněte, jak financujete přenos schopnosti a šampiony, aby se odbornost šířila do dodávajících týmů a nezůstala zamčená za frontou, na kterou musí čekat každý audit a vydání.

## Pohled podle sektoru

**Startup.** S hrstkou inženýrů a malou finanční rezervou je správnou topologií jediný tým zaměřený na tok, který vlastní celý produkt, a disciplínou je odmítnout vytvářet sila dřív, než je potřebujete. Odolejte najmutí osamělého „DevOps“ či „QA“ člověka, který se stane bránou; zapracujte tyto dovednosti do jediného týmu jako vestavěnou schopnost. Nechte Conwayův zákon pracovat pro vás tím, že organizaci udržíte plochou, aby architektura zůstala tak jednoduchá a měnitelná jako tým.

**Malá firma.** Nebudete obsazovat dedikovaný platformní ani podpůrný tým, takže platformu kupte: používejte spravované cloudové služby, hostované pipeline a hotové bezpečnostní nástroje, abyste odlehčili svým jednomu či dvěma týmům od nediferencované kognitivní zátěže. Průřezové otázky jako bezpečnost a data berte jako něco, co konfigurujete a spotřebováváte, ne jako funkci, kterou budujete. Vlastní řešení si ponechte jen pro jediný složitý podsystém, který vás skutečně odlišuje, a zbytek nechte nést dodavatele.

**Podnik.** Ve velkém měřítku je problémem koordinační náklad napříč mnoha týmy, takže z topologie udělejte výslovný, řízený návrh: sdílenou taxonomii čtyř typů týmů, pojmenované způsoby interakce, platformu vyšlapané cesty a inner-source k uvolnění front mezi týmy. Sledujte zpoždění způsobené závislostmi a kognitivní zátěž týmů jako metriky portfolia a vedte reorganizace jako záměrný vývoj s vysokou laťkou, ne jako roční reflex. Tenké centrální jádro drží standardy, které musí být konzistentní, zatímco týmy zaměřené na tok si ponechávají autonomii nad dodávkami.

**Státní správa.** Pravidla zadávání zakázek, hranice kontraktorů a předepsané oddělení povinností tříští vlastnictví, takže navrhujte topologii tak, aby tato omezení splnila pomocí nástrojů a jasných rozhraní místo lidských předání. Preferujte federované modely s malým jádrem standardů a platformou, která automaticky generuje auditní a compliance důkazy, aby se oddělení povinností vynucovalo pipelinami, ne frontami revizí. Hranice týmů, způsoby interakce a provozní model dokumentujte otevřeně, aby byla struktura transparentní pro auditory, kontrolní orgány i veřejnost, která ji financuje.

## Příklady

**Startup.** Desetičlenný startup má jediný tým zaměřený na tok, který vlastní celý produkt od začátku do konce, což je v jeho měřítku přesně správné: žádná předání, žádná koordinační daň, všichni sdílejí stejný kontext. Potíže začnou, když najmou dedikovaného „DevOps člověka“ a samostatného „QA člověka“ a nechtěně znovu vytvoří funkční sila, takže každé vydání nyní čeká na dva jednotlivce. Napraví to tím, že tyto nábory berou jako vestavěnou schopnost platformy a testování uvnitř jediného týmu, ne jako brány, kterými práce musí projít. V této velikosti je nejlevnější topologií ta, která drží všechny v jediném toku.

**Podnik.** Pokladna velkého maloobchodníka se měnila pomalu, protože logika frontendu, backendu a vyřízení objednávky byla rozdělena mezi tři funkčně organizované týmy, takže každá změna musela projít třemi backlogy. Aplikací inverzního Conwayova manévru se reorganizovali do týmů zaměřených na tok kolem zákaznických cest („procházení“, „košík a pokladna“, „po nákupu“), z nichž každý vlastnil svůj řez od začátku do konce, podpořených platformním týmem, který poskytoval nasazování a pozorovatelnost jako službu. Změny pokladny, které dřív trvaly čtvrtletí, se začaly dodávat za dny, protože koordinace, která dříve zasahovala několik týmů, se nyní odehrávala uvnitř jednoho.

**Státní správa.** Státní daňová agentura provozovala centrální bezpečnostní tým, který revidoval každé vydání, a vytvářela tak několikatýdenní frontu, která zdržovala kritické opravy. Přešla na federovaný model: malá centrální bezpečnostní funkce stanovovala standardy a poskytovala „vyšlapanou cestu“ předschválených, automaticky skenovaných pipeline, zatímco bezpečnostní šampioni zapojení na částečný úvazek v každém dodávajícím týmu řešili každodenní rozhodnutí. Platforma generovala compliance důkazy automaticky. Předepsané požadavky na oddělení povinností byly stále splněny, ale prostřednictvím nástrojů a jasných rozhraní, ne lidského úzkého hrdla, což dramaticky zkrátilo dobu průběhu vydání a zlepšilo připravenost na audit.

## Obchodní zdůvodnění: motivace, ROI a TCO

Za špatný návrh týmů platíte koordinační režií a ta roste rychleji než lineárně s počtem týmů, které se musí pro typickou změnu synchronizovat. Každé předání je fronta s čekací dobou, přenos kontextu, který ztrácí informace, a nová příležitost k nedorozumění. Když rutinní změna vyžaduje, aby tři týmy sladily své plány, skutečným nákladem není součet jejich práce; je to mnohem větší náklad na plánování, čekání a přepracování. Překreslete hranice tak, aby se většina změn vešla do vlastnictví jednoho týmu, a ta režie prostě zmizí.

Náklady na zavedení jsou skutečné. Reorganizace narušují a budování platforem a praxí inner-source vyžaduje předběžnou investici, než přijde návratnost. Ale náklady na nezavedení se kumulují. Organizace, které nechají strukturu vznikat náhodně, hromadí řetězce předávání, sdílené týmy úzkých hrdel s čtvrtletními frontami a architektury zkamenělé organizačním schématem. Pro přesvědčení vedení měřte zpoždění způsobené závislostmi: kolik aktivních iniciativ je zablokováno čekáním na jiný tým a jak dlouho. Investice do platformy a topologie se obvykle vrátí tím, že čekání proměňují v plynulost, což se projeví kratšími dobami průběhu a vyšší propustností bez přidání lidí.

## Antivzory a úskalí

- Ignorování Conwayova zákona: návrh architektury, kterou organizační struktura nedokáže dodat.
- Funkční sila: samostatné týmy frontendu, backendu, QA a provozu, které se musí koordinovat při každé změně.
- Úzké hrdlo sdílených služeb: centrální tým, za kterým musí stát ve frontě každý projekt.
- Platforma jako strážce brány: platformní tým, který nařizuje místo služby a přidává tření místo jeho odstraňování.
- Kognitivní přetížení: týmy vlastnící rozlehlé, nesouvisející systémy, které nezvládají.
- Trvalá „spolupráce“: dva týmy věčně propletené, což signalizuje špatně umístěnou hranici.
- Závislost na reorganizacích: neustálé přeskupování ničící stabilitu, kterou týmy potřebují k semknutí.

## Model zralosti

- **Úroveň 1, Zahájení.** Týmy vznikají náhodou, podle počtu lidí nebo zděděné hierarchie; nikdo nepojmenovává typy týmů ani způsoby interakce; funkční sila a úzká hrdla sdílených služeb jsou všude a závislosti jsou skryté, dokud nezablokují vydání.
- **Úroveň 2, Rozvoj.** Existují některé týmy zaměřené na tok a objeví se první platformní či inner-source úsilí, ale vzor se uplatňuje nerovnoměrně: několik týmů vlastní svůj řez od začátku do konce, zatímco jiné stále stojí ve frontě za centrálními funkcemi, a kognitivní zátěž se probírá anekdoticky místo řízení.
- **Úroveň 3, Standardizace.** Čtyři typy týmů a tři způsoby interakce jsou zdokumentovány a záměrně používány napříč organizací; platformy a inner-source uvolňují závislosti mezi týmy; provozní model pro bezpečnost, data a design je zvolen a zapsán a nové týmy se tvoří podle těchto standardů, ne improvizací.
- **Úroveň 4, Řízení.** Topologie se měří a řídí proti základním hodnotám: týmy sledují kognitivní zátěž, zpoždění způsobené závislostmi (iniciativy zablokované čekáním na jiný tým a jak dlouho), poměry samoobsluhy platformy a její přijetí, trvání způsobů interakce a metriky toku dodávek jako dobu průběhu a četnost změn. Prahové hodnoty spouštějí akci, například délka fronty, která donutí funkci federovat, nebo trvalá spolupráce, která označí špatně umístěnou hranici, takže rozhodnutí stojí na důkazech, ne na názorech.
- **Úroveň 5, Orchestrace.** Návrh týmů se průběžně zlepšuje a je integrován do plánování architektury, produktu a rizik; organizace přetváří hranice, jak se vyvíjí systém a podnikání, ukončuje podpůrná zapojení, jakmile se schopnost přenesla, a přerozděluje investice do platformy, jak se mění kognitivní zátěž, a drží rychlý tok jako adaptivní trvalou vlastnost, ne jednorázovou reorganizaci.

## Náměty k diskusi

- Kolik týmů se musí u typické změny koordinovat a proč?
- Které z našich týmů nesou příliš mnoho kognitivní zátěže a co by mohla platforma odlehčit?
- Kde bojujeme s Conwayovým zákonem místo překreslení hranic?
- Slouží naše platformní týmy týmům zaměřeným na tok, nebo je hlídají?
- Měly by být bezpečnost, data a design pro nás nyní centralizované, federované nebo vestavěné?
- Které „dočasné“ spolupráce se tiše staly trvalými závislostmi?

## Hlavní poznatky

- Organizační struktura určuje architekturu a rychlost dodávek; navrhujte ji záměrně.
- Používejte čtyři typy týmů, přičemž výchozí jsou týmy zaměřené na tok a ostatní je podporují.
- Použijte inverzní Conwayův manévr, aby se požadovaná architektura stala snadnou cestou.
- Řiďte kognitivní zátěž; omezte každý tým na doménu, kterou dokáže ovládnout.
- Omezte a pojmenujte způsoby interakce mezi týmy; přetrvávající závislosti berte jako vady hranic.
- Volte centralizované, federované nebo vestavěné modely pro průřezové funkce podle měřítka a používejte InnerSource k uvolnění front.

## Reference a další četba

- Matthew Skelton and Manuel Pais, "Team Topologies: Organising Business and Technology Teams for Fast Flow"
- Melvin Conway, "How Do Committees Invent?" (the origin of Conway's Law)
- Nicole Forsgren, Jez Humble, Gene Kim, "Accelerate"
- Will Larson, "An Elegant Puzzle: Systems of Engineering Management"
- Sam Newman, "Building Microservices" (on aligning services to teams)
- Danese Cooper and Klaas-Jan Stol, "Adopting InnerSource," and the InnerSource Commons patterns
- Frederick Brooks, "The Mythical Man-Month" (communication overhead)
