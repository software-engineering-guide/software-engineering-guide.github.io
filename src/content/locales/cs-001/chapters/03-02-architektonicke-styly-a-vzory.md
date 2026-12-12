# 3.2 Architektonické styly a vzory

## Přehled a motivace

Architektonický styl je široký, opakovaně použitelný tvar uspořádání systému: jak je rozložen, jak části komunikují a kde leží hranice. Volba stylu patří mezi nejdůležitější (a nejčastěji nepochopená) rozhodnutí, která velká organizace činí. Příliš často volba následuje módu („všichni dělají [mikroslužby](https://en.wikipedia.org/wiki/Microservices)“) místo skutečných omezení týmu, domény a provozní reality. Skončíte s jedním ze dvou nepořádků: distribuovaným systémem, který organizace nedokáže provozovat, nebo spleteným [monolitem](https://en.wikipedia.org/wiki/Monolithic_application), který nikdo nedokáže bezpečně měnit. Ani jedno není vinou stylu. Obojí vzniká nesouladem stylu se situací.

U velkých vývojářských týmů záleží na stylech především kvůli [Conwayovu zákonu](https://en.wikipedia.org/wiki/Conway%27s_law): struktura systému má tendenci zrcadlit komunikační strukturu organizace, která jej staví. Architektonický styl je proto také rozhodnutím o návrhu organizace. Rozdělení systému na služby je ve skutečnosti rozhodnutím o rozdělení týmů, vlastnictví a pohotovostní odpovědnosti. Podniky se stovkami inženýrů si mohou dovolit (a často potřebují) jemnozrnné služby s nezávislým nasazením, protože právě tato nezávislost umožňuje mnoha týmům dodávat bez vzájemného blokování. Vnuťte tentýž vzor jednomu malému týmu a zdědí celou provozní daň bez jakéhokoli organizačního přínosu.

Státní a podnikové prostředí přidává další omezení: dlouhé životnosti systémů, přísné řízení změn, cykly zadávání zakázek, integraci se zakořeněnými systémy záznamů a auditovatelnost. Ty favorizují styly, které drží hranice výslovné a závislosti snadno kontrolovatelné. Tato kapitola mapuje hlavní styly: od monolitu po mikroslužby, [architektury řízené událostmi](https://en.wikipedia.org/wiki/Event-driven_architecture) s [CQRS](https://en.wikipedia.org/wiki/Command_Query_Responsibility_Segregation) a event sourcingem, [service mesh](https://en.wikipedia.org/wiki/Service_mesh) a vzory bran, [serverless](https://en.wikipedia.org/wiki/Serverless_computing) a vnitřní disciplíny [hexagonální](https://en.wikipedia.org/wiki/Hexagonal_architecture_(software)) a čisté architektury. A co je důležitější, pomáhá vám poznat, kdy se který hodí.

*Viz také:* kapitola 2.2 (principy návrhu softwaru včetně [Domain-Driven Design](https://en.wikipedia.org/wiki/Domain-driven_design)), kapitola 3.1 (základy architektury) a kapitola 3.3 (distribuované systémy).

## Klíčové zásady

- **Styl následuje síly, ne módu.** Vybírejte podle velikosti týmu, složitosti domény, zátěže a provozní zralosti, nikdy proto, že je technologie populární.
- **Skutečným nepřítelem je provázanost, ne počet nasaditelných jednotek.** Dobře modularizovaný monolit poráží distribuovanou velkou kouli bláta.
- **Distribuce je cena, kterou platíte za nezávislost.** Rozdělujte jen tehdy, když hodnota nezávislého nasazení, škálování nebo izolace selhání převyšuje cenu síťových volání, částečného selhání a konzistence dat mezi službami.
- **Hranice mají následovat obchodní doménu.** Slaďte služby a moduly s ohraničenými kontexty (každý je samostatný doménový model s vlastní výslovnou hranicí), ne s technickými vrstvami.
- **Vnitřek navrhujte dobře bez ohledu na vnějšek.** Hexagonální/čisté vrstvení drží obchodní logiku nezávislou na frameworcích a infrastruktuře v každém stylu.
- **Conwayovu zákonu neuniknete, proto jej využijte.** Hranice týmů a architekturu navrhujte společně.
- **Začněte jednodušeji, než si myslíte, že potřebujete.** Z dobrého modulárního monolitu lze služby vyjmout; rozdistribuovat předčasný nepořádek mikroslužeb zpět je mnohem těžší.

## Doporučení

### Výchozí volbou je modulární monolit; rozdělujte s důkazy

Většinu systémů začněte jako jedinou nasaditelnou jednotku se silnými vnitřními hranicemi modulů: jasná rozhraní, žádné sahání do dat jiného modulu a vynucovaná pravidla závislostí. Získáte jednoduché transakce, snadné refaktorování a jednu věc k nasazení a pozorování. Modul vyčleňte do vlastní služby, jen když máte konkrétní důvod: část, která musí škálovat samostatně, tým, který potřebuje nasazovat ve vlastním rytmu, doménu selhání, kterou musíte izolovat, nebo technologický požadavek odlišný od zbytku. Když už rozdělujete, dělte podle linií ohraničených kontextů, aby každá služba vlastnila svá data a vystavovala stabilní smlouvu.

### Vězte, kdy se mikroslužby vyplatí

Mikroslužby vám dávají nezávislou nasaditelnost, nezávislé škálování, izolaci selhání a svobodu míchat technologie. Na oplátku vyžadují zralé CI/CD (průběžnou integraci a průběžné dodávání), automatizovanou infrastrukturu, distribuované trasování, objevování služeb a kulturu pohotovostí. Zeptejte se poctivě: dokáže vaše organizace spolehlivě provozovat desítky nezávisle nasazovaných služeb v produkci? Pokud platforma a provozní zralost chybí, mikroslužby jen znásobí vaše způsoby selhání, aniž by dodaly přínosy. Mnoha organizacím nejlépe slouží hrstka hrubozrnných služeb sladěných s hlavními doménami místo roje drobných.

### Architekturu řízenou událostmi použijte tam, kde se vyplácí oddělení a asynchronie

Architektura řízená událostmi umožňuje producentům vydávat fakta, aniž by věděli, kdo je konzumuje. To vám kupuje volnou provázanost, vyrovnávací paměť pro špičky zátěže a snadný způsob přidávání nových konzumentů. Použijte ji tam, kde jsou pracovní postupy přirozeně asynchronní a reaktivní. **CQRS** (Command Query Responsibility Segregation) odděluje model zápisu od jednoho nebo více modelů čtení, což pomáhá, když se zátěže nebo tvary čtení a zápisu výrazně liší. **Event sourcing** ukládá stav jako log událostí pouze pro přidávání místo aktuálního stavu, takže získáte dokonalou auditní stopu a cestování v čase. To je mocné pro finance a státní správu, kde „jak jsme se dostali k této hodnotě?“ je právní otázka, ale přidává to skutečnou složitost ve verzování událostí, přestavbě projekcí a uvažování o eventuální konzistenci. Sahejte po nich záměrně, ne jako výchozí volbě.

### Použijte vzory brány, BFF a mesh ke správě mnoha služeb

**API brána** dává externím klientům jediný vstupní bod a řeší autentizaci, omezování četnosti, směrování a ukončení [TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security) (Transport Layer Security). **Backend-for-Frontend (BFF)** dává každému typu klienta (web, mobil, partnerské API) vlastní agregační vrstvu na míru, takže se vyhnete nafouknutému univerzálnímu API. **Service mesh** přesouvá průřezové záležitosti (vzájemné TLS, opakování, časové limity, přesouvání provozu a telemetrii) do postranní infrastrukturní vrstvy (sidecar), takže je aplikační týmy nemusejí implementovat znovu. Mesh přidejte až tehdy, když počet služeb dělá řešení těchto záležitostí po službách nezvladatelným. Pro pár služeb je mesh víc provozní zátěže, než kolik stojí za to.

### Serverless posuzujte poctivě

Function-as-a-service a spravované serverless platformy vám sundávají z beder správu serverů, škálují na nulu a účtují podle využití, což je skvělé pro nárazové, událostmi řízené nebo nízko zatížené úlohy a pro malé týmy. Kompromisy jsou skutečné: latence studeného startu, limity doby běhu a zdrojů, obtížnější lokální testování, možné uzamčení u dodavatele a náklady, které mohou při trvale vysokém objemu převýšit předem zřízenou infrastrukturu. Serverless použijte tam, kde jeho ekonomika a provozní jednoduchost jasně vyhrávají. Netlačte do něj z nadšení stálé, vysoce propustné klíčové systémy.

### Uvnitř každé služby držte obchodní logiku čistou

Ať je vnější styl jakýkoli, držte vnitřek čistý pomocí **hexagonální (porty a adaptéry)** nebo **čisté architektury**: obchodní pravidla ve středu, závislá jen na abstrakcích; frameworky, databáze a zasílání zpráv na okrajích jako vyměnitelné adaptéry. To udržuje vaši cennou doménovou logiku testovatelnou bez infrastruktury a přenositelnou napříč technologickými změnami: rozhodující výhoda pro dlouho žijící státní a podnikové systémy, které přežijí několik generací frameworků.

## Kompromisy: výhody a nevýhody

| Styl | Nejlepší, když | Výhody | Nevýhody |
|---|---|---|---|
| Modulární monolit | Většina systémů, zejména na začátku | Jednoduchý provoz, snadné transakce a refaktorování | Jedna nasazovací jednotka; škáluje jako celek; riziko eroze |
| Mikroslužby | Mnoho týmů, velké měřítko, zralá platforma | Nezávislé nasazení/škálování, izolace selhání | Distribuovaná složitost, konzistence dat, vysoké provozní náklady |
| Řízení událostmi / CQRS / event sourcing | Asynchronní postupy, potřeba auditu, rozbíhající se čtení/zápis | Volná provázanost, auditovatelnost, škálovatelné čtení | Eventuální konzistence, verzování událostí, těžší ladění |
| Serverless | Nárazová nebo nízko zatížená, událostmi řízená práce | Žádná správa serverů, škálování na nulu, platba za využití | Studené starty, limity, uzamčení, náklady při vysoké stálé zátěži |

Opakující se téma: flexibilitu a nezávislost kupujete provozní a kognitivní složitostí. Distribuované styly a styly řízené událostmi se vzdávají jednoduchosti jediného zásobníku volání a jediné transakce výměnou za schopnost škálovat, nasazovat a selhávat nezávisle. Tato výměna se vyplácí ve velkém měřítku a se zralou platformou. Bez ní je zhoubná. Vnitřní disciplíny (hexagonální/čistá) se téměř vždy vyplatí, protože stojí málo a nechávají vám otevřené možnosti později styl změnit.

## Otázky k diskusi s týmem

1. **Než rozdělíte další službu, rozdělíte i tým, který ji vlastní, a kdo má pravomoc to udělat?** Conwayův zákon znamená, že hranice služby je ve skutečnosti hranicí týmu, takže rozdělení, které organizační struktura nepodporuje, vytvoří distribuovaný monolit: dvě nasaditelné jednotky, jeden vlak vydání, sdílené pohotovosti. Ve velkém podniku pravomoc přetvářet týmy obvykle sídlí nad inženýrstvím, s liniemi podřízenosti, financemi a HR, a proto se architektura a návrh organizace musí rozhodovat společně. Přineste do diskuse důkazy: má navrhovaná služba tým, který ji dokáže vlastnit od začátku do konce, obsadit vlastní pohotovosti a nasazovat ve vlastním rytmu? Pokud ne, buď tým financujte, nebo ponechte schopnost jako modul v monolitu. Rozdělení kódu bez rozdělení vlastnictví kupuje veškeré náklady distribuce a žádnou nezávislost.

2. **Dokážete dnes každou ze svých služeb nasadit nezávisle, nebo tajně dodávají v lockstepu?** Distribuovaný monolit je nejhorší výsledek v této kapitole: platíte za síťová volání, částečné selhání a konzistenci dat mezi službami, a přesto nemůžete vydat jednu bez ostatních. Varovnými znaky jsou sdílená databáze, sdílená knihovna vynucující koordinované aktualizace a integrační testy, které musí spouštět celý soubor dohromady. U velkého týmu to tiše omezuje propustnost, protože každý tým stojí ve frontě za jedním vydáním, i když diagram ukazuje nezávislost. Vezměte jednu nedávnou změnu a spočítejte, kolik služeb se muselo nasadit dohromady, aby byla bezpečná; pokud je to u změny dotýkající se jediné schopnosti víc než jedna, máte hranice špatně. Řešením bývá dát každé službě vlastní data a stabilní, verzovanou smlouvu, ne přidávat další služby.

3. **Které z vašich stávajících rozdělení služeb se už nevyplácí a sloučili byste je zpět?** Nejpokročilejším návykem kapitoly je zacházet s rozhodnutími o stylu jako s vratnými: vyjmout, když se objeví hnací důvod, a sloučit zpět, když důvod zmizí. Většina organizací jen rozděluje, takže se hromadí nanoslužby a upovídané entitní služby, dokud režie orchestrace a sítě nepřevýší práci, kterou každá služba dělá. Hledejte služby, které se vždy nasazují spolu, které existují kvůli databázové tabulce, ne kvůli obchodní schopnosti, nebo jejichž síťové skoky nyní dominují latenci požadavku. V podnikových a státních prostředích, kde se počty lidí a rozpočty prověřují, je sloučení dvou tenkých služeb zpět do jedné hrubozrnné legitimním, náklady šetřícím krokem, ne přiznáním selhání. Položte sloučení na stůl stejně otevřeně jako vyjmutí a o obojím rozhodujte se stejnými důkazy.

4. **Podporuje skutečně zralost vaší platformy a pohotovostí styl, který navrhujete, a dokážete pojmenovat konkrétní mezery, než se zavážete?** Mikroslužby, meshe a páteře řízené událostmi přinášejí své výhody jen nad zralým CI/CD, distribuovaným trasováním, objevováním služeb a kulturou pohotovostí, která dokáže uvažovat o částečném selhání. Velká organizace má sklon rozhodnout o cílovém stylu na architektonickém fóru a chybějící platformu objevit později, až budou desítky služeb v produkci a každý incident se bude diagnostikovat hodiny. Zvažte přitažlivost nezávislého nasazení a škálování proti střízlivé otázce, kdo to provozuje ve tři ráno: totéž rozdělení, které osvobozuje týmy k paralelnímu dodávání, také násobí způsoby selhání, které musí každý tým chápat. Přineste do diskuse poctivou inventuru: současnou frekvenci nasazování, střední dobu obnovy, zda máte trasování přes hranice služeb a kolik služeb dokáže jeden tým realisticky provozovat. V podnikovém a státním prostředí přidejte lhůty zadávání zakázek a náboru pro schopnosti platformy, které vám chybí, protože styl, který předpokládá mesh a platformní tým, jež jste nezaplatili, je plán provozovat neudržitelný soubor systémů.

5. **Pro které části domény je plná auditní stopa s event sourcingem právní nezbytností, ne pohodlím, a kdo má pravomoc rozhodnout?** Event sourcing a CQRS vám kupují dokonalou, rekonstruovatelnou historii a modely čtení, které škálují samostatně, ale po celý život systému stojí verzování událostí, přestavby projekcí a uvažování o eventuální konzistenci. Aplikovány na doménu, která auditní stopu nikdy nepotřebovala, jsou čistou daní; odepřeny doméně, kde „jak jsme dospěli k této hodnotě?“ je právní otázka, znamenají selhání souladu. Konkurujícími úvahami jsou auditovatelnost a škálovatelnost dotazů na jedné straně a obtížnost ladění a kognitivní zátěž vývojářů na druhé, takže rozhodnutí patří lidem, kteří chápou jak regulační povinnost, tak provozní břemeno, ne tomu, kdo je pro vzor nejnadšenější. Přineste konkrétní právní nebo smluvní požadavky na uchovávání a rekonstrukci, očekávaný objem událostí a poctivý odhad práce na verzování a projekcích. Ve financích, daních a státní správě, kde může být rekonstrukce rozhodnutí po letech zákonnou povinností, pojmenujte odpovědného vlastníka, který stvrdí, že daný ohraničený kontext neměnný log událostí vyžaduje, nebo nevyžaduje.

6. **Jak zabráníte, aby modulární monolit erodoval, takže pozdější vyjmutí zůstane levné, a co hranice vynutí?** Celý argument pro začátek s modulárním monolitem stojí na slibu, že čisté vnitřní hranice učiní pozdější vyjmutí služeb dostupným, a přesto tyto hranice tiše chátrají ve chvíli, kdy termín svede jeden modul sáhnout do dat druhého. U velkého týmu s mnoha přispěvateli dobré úmysly a revize kódu samy linii neudrží; bez vynucovacího mechanismu se monolit tiše stane velkou koulí bláta, které se styl chtěl vyhnout. Zvažte tření vynucovaných pravidel závislostí a rozhraní modulů proti ceně, kdy po letech zjistíte, že žádná hranice není skutečná a každé vyjmutí znamená rozplétat sdílený stav. Přineste důkazy: vynucují hranice modulů nástroje sestavení, statická analýza nebo struktura balíčků, nebo jsou jen zdokumentovanými konvencemi, které posledních šest sloučení ignorovalo? V dlouho žijících podnikových a státních systémech, které musí přežít přísné řízení změn a několik generací frameworků, zacházejte s vynucováním hranic jako s auditovatelnou kontrolou, aby možnost distribuovat později byla možností, kterou jste skutečně zachovali, ne takovou, o které předpokládáte, že ji stále máte.

## Pohled podle sektoru

**Startup.** Výchozí volbou je jediný modulární monolit; odolejte tahu mikroslužeb, protože vaším nejvzácnějším zdrojem je pozornost inženýrů a roj služeb je provozní daň, kterou si před dosažením souladu produktu s trhem nemůžete dovolit. Udržujte čisté hranice modulů, abyste mohli později vyjímat, a po serverless sáhněte tam, kde škálování na nulu a platba za využití vyhovují vaší nárazové, nízké zátěži. Rozdělte právě jednu věc, jen když se objeví konkrétní důvod, například nárazový odesílač oznámení, a nikdy dříve.

**Malá firma.** Bez platformního týmu a s napjatým rozpočtem upřednostněte monolit nebo hrstku hrubozrnných služeb na spravované platformě a kupujte hostovanou infrastrukturu místo stavby meshů, trasování a objevování služeb vlastními silami. Zvažte serverless a spravované databáze jako způsob, jak servery vůbec neprovozovat, a buďte opatrní vůči distribuovanému návrhu, jehož provozní břemeno nemá kdo nést. Správná architektura je ta, kterou jeden nebo dva lidé skutečně dokážou nasazovat, pozorovat a obnovovat.

**Podnik.** Skutečným problémem je mnoho týmů a Conwayův zákon: slaďte hrubozrnné služby s ohraničenými kontexty a vlastnictvím týmů a záměrně investujte do platformy (CI/CD, trasování, mesh a objevování služeb), která distribuci činí bezpečnou. Standardizujte brány, BFF a vzory vnitřní čisté architektury, aby skupiny přestaly tyto věci vymýšlet znovu, a o vyjímání a slučování rozhodujte jako o portfoliových rozhodnutích založených na důkazech, ne na lokálních preferencích. Provozní náklady každého rozdělení výslovně rozpočtujte, protože ve vašem měřítku je selhání distribuovaného monolitu drahé a pomalu se odplétá.

**Státní správa.** Volbu utvářejí dlouhé životnosti systémů, přísné řízení změn, cykly zadávání zakázek a auditovatelnost: upřednostněte styly s výslovnými, kontrolovatelnými hranicemi a trvanlivými smlouvami, které přežijí dodavatele i generace frameworků. Event sourcing si zaslouží svou složitost tam, kde je rekonstrukce rozhodnutí vůči občanovi zákonnou povinností, proto jej záměrně použijte pro klíčové hlavní knihy a uvnitř každé služby držte čistou architekturu, aby izolovala pravidla, která se mění s každým rozpočtem. S přenositelností a odchodem od proprietárních serverless nebo dodavatelských platforem zacházejte jako s požadavky zadávací dokumentace, ne jako s dodatečným nápadem.

## Příklady

**Startup.** Čtyřčlenný startup stavějící produkt pro plánování cítí tlak začít s mikroslužbami, protože o nich psal konkurent na blogu, ale odolá. Dodá jediný modulární monolit s jasnými vnitřními hranicemi (plánování, fakturace, oznámení) jako samostatnými moduly v jedné nasazovací jednotce, takže jeden inženýr dokáže spustit celou věc lokálně a vydání je jediné nasazení. Jak produkt získává trakci, do vlastní služby se vyjme jen odesílač oznámení, který se při nárazové zátěži rozvětvuje na e-mail a SMS. Nezdědí žádnou provozní daň tuctu služeb, dokud ještě hledají soulad produktu s trhem.

**Podnik.** Velká e-commerce firma začíná jako modulární monolit. S růstem provozu a množením týmů vyčlení nejzatíženější a nejsamostatněji se vyvíjející domény (katalog, košík, pokladna a vyhledávání) do samostatných služeb, z nichž každá vlastní svá data. Pokladna vydává události, které přes páteř událostí konzumují sklad, expedice a analytika, takže noví konzumenti (detekce podvodů, věrnostní program) se mohou připojit, aniž by se sahalo na pokladnu. API brána řeší autentizaci a omezování četnosti a BFF upravuje odpovědi pro mobil. Zbývající méně zatížené domény zůstávají v monolitu, čímž se vyhnou zbytečné fragmentaci.

**Státní správa.** Daňový úřad staví platformu pro vyměřování na event sourcingu pro klíčovou hlavní knihu, protože každá změna daňové povinnosti poplatníka musí být po léta rekonstruovatelná a právně auditovatelná. Příkazy (podat přiznání, uplatnit platbu, vydat úpravu) produkují neměnné události a modely čtení promítají aktuální zůstatky pro úředníky i občany. CQRS umožňuje, aby veřejná dotazovací strana škálovala sama v období špičky podávání, aniž by ohrozila zápisovou stranu. Uvnitř každá služba dodržuje čistou architekturu, takže pravidla vyměřování, která se mění s každým rozpočtem, zůstávají izolovaná od technologie perzistence a zasílání zpráv.

## Obchodní zdůvodnění: motivace, ROI a TCO

Peníze v sázce při volbě stylu jsou obrovské, protože rozhodnutí je drahé vzít zpět. Přijměte mikroslužby příliš brzy a nafouknete celkové náklady vlastnictví budováním platformy, zdvojenou infrastrukturou, distribuovaným laděním a těžším provozním břemenem: náklady, které s vámi zůstanou po celý život systému. Odmítněte rozdělit skutečně přetížený monolit a zastropujete propustnost dodávek: týmy stojí ve frontě za sdíleným vydáním a každá změna vystavuje riziku celý systém. Debata o ROI je ve skutečnosti o sladění provozních výdajů s organizační potřebou.

Argument pro vedení stavte na propustnosti a riziku, ne na technologii. Nezávislá nasaditelnost znamená více týmů dodávajících paralelně a kratší dodací lhůty: měřitelná obchodní rychlost. Izolace selhání znamená méně úplných výpadků a menší dosah dopadu: měřitelná dostupnost a ochrana reputace. Buďte ale stejně upřímní ohledně investice do platformy, kterou každý styl vyžaduje: zralost meshe, trasování a CI/CD jsou předpoklady, ne volitelné doplňky, a jejich cena patří do TCO. Pro mnoho organizací je nejlevnější cestou dobře modularizovaný monolit teď, s čistými vnitřními hranicemi, které učiní pozdější vyjímání levným. To vám kupuje možnost distribuovat, aniž byste za ni platili dřív, než ji potřebujete.

## Antivzory a úskalí

- **Distribuovaný monolit.** Služby, které se musí nasazovat spolu a sdílejí databázi: veškeré náklady distribuce, žádná nezávislost.
- **Nanoslužby.** Služby tak jemnozrnné, že režie orchestrace a sítě převyšuje práci, kterou dělají.
- **Mikroslužby bez platformy.** Rozdělování dřív, než máte CI/CD, trasování a zralost pohotovostí; způsoby selhání se násobí.
- **Entitní služby.** Dělení podle databázové tabulky („služba Uživatel“, „služba Objednávka“) místo podle obchodní schopnosti, což vynucuje upovídaná volání mezi službami pro každou operaci.
- **Event sourcing všude.** Aplikace na domény, které nepotřebují auditní stopu, s placením daně za složitost bez přínosu.
- **Brána jako monolit.** Umístění obchodní logiky do API brány, čímž se znovu vytvoří centrální úzké hrdlo.
- **Jádro svázané s frameworkem.** Obchodní logika propletená s webovým nebo ORM (objektově relačním mapovacím) frameworkem, což ztěžuje testování i technologickou změnu.

## Model zralosti

- **Úroveň 1: Zahájení.** Styl je zvolen módou nebo náhodou. Máte jeden spletený monolit nebo náhodný distribuovaný nepořádek, hranice sledují technické vrstvy nebo historii, ne doménu, a k rozdělením dochází reaktivně, když se něco rozbije.
- **Úroveň 2: Rozvoj.** Některé týmy kreslí záměrné hranice modulů uvnitř monolitu nebo zřídí několik hrubozrnných služeb a některé průřezové záležitosti se řeší konzistentně. Praxe je nerovnoměrná: jedna skupina slaďuje služby s ohraničenými kontexty, zatímco jiná stále dělí podle databázové tabulky, a vyjímání zůstává ad hoc.
- **Úroveň 3: Standardizace.** Napříč organizací se vynucuje zdokumentovaný přístup: služby jsou sladěny s ohraničenými kontexty a vlastní svá data, vzory brány a BFF se používají tam, kde je to vhodné, vnitřní čisté nebo hexagonální vrstvení je standardem a každé rozdělení vyžaduje uvedený hnací důvod. Hranice modulů vynucují nástroje, ne jen konvence.
- **Úroveň 4: Řízení.** Rozhodnutí o stylu se měří a řídí proti základním hodnotám. Sledujete frekvenci nasazování a dodací lhůtu na službu, střední dobu obnovy, kolik služeb se musí nasadit spolu pro typickou změnu a latenci síťových skoků a porovnáváte cenu každého rozdělení s nezávislostí, kterou mělo koupit. O tom, zda hranice přežije, rozhodují důkazy, ne preference, a sklon k distribuovanému monolitu zachytí metriky, ne výpadek.
- **Úroveň 5: Orchestrace.** Architektura je integrována s návrhem organizace a průběžně se přizpůsobuje. Zralá platforma (CI/CD, trasování a mesh tam, kde je to opodstatněné) činí distribuci i opětovné sloučení levnými, týmy rutinně vyjímají, když se objeví hnací důvod, a slučují služby zpět, když zmizí, a volby stylu se převažují, jak se mění topologie týmů, zátěž a obraz rizik napříč celým souborem systémů.

## Náměty k diskusi

1. Kde ve vašem systému je monolit skutečnou silou a kde je opravdovým úzkým hrdlem?
2. Jaký konkrétní hnací důvod by ospravedlnil vyjmutí vaší další služby a dokážete jej pojmenovat dřív, než ji postavíte?
3. Má vaše organizace provozní zralost, kterou mikroslužby vyžadují? Co chybí?
4. Pro které části domény je plná auditní stopa s event sourcingem právní nebo obchodní nezbytností oproti příjemnému doplňku?
5. Jak dobře vaše současné hranice služeb zrcadlí hranice týmů a toto sladění pomáhá, nebo škodí?
6. Kdybyste příští rok museli změnit webový framework nebo databázi, kolik obchodní logiky byste museli přepsat?

## Hlavní poznatky

- Architektonický styl vybírejte podle skutečných sil (velikost týmu, doména, zátěž, provozní zralost), ne podle módy.
- Modulární monolit je správnou výchozí volbou pro většinu systémů; služby vyjímejte jen s konkrétním hnacím důvodem a podle linií ohraničených kontextů.
- Mikroslužby vyměňují provozní a kognitivní složitost za nezávislé nasazení, škálování a izolaci selhání; vyžadují zralou platformu.
- Řízení událostmi, CQRS a event sourcing nabízejí oddělení a auditovatelnost za cenu eventuální konzistence a složitosti verzování; přijímejte je záměrně.
- Brány, BFF a meshe zkrotí soubory s mnoha službami, ale přidávají váhu; zavádějte je, až to vyžaduje měřítko, ne dřív.
- Uvnitř každé služby uplatněte hexagonální/čistou architekturu, aby cenná obchodní logika zůstala testovatelná a trvanlivá napříč technologickými změnami.

## Reference a další četba

- Sam Newman, *Building Microservices* and *Monolith to Microservices*
- Chris Richardson, *Microservices Patterns*
- Eric Evans, *Domain-Driven Design*
- Vaughn Vernon, *Implementing Domain-Driven Design*
- Robert C. Martin, *Clean Architecture*
- Alistair Cockburn, "Hexagonal Architecture (Ports and Adapters)"
- Gregor Hohpe and Bobby Woolf, *Enterprise Integration Patterns*
- Martin Fowler, *Patterns of Enterprise Application Architecture* (and articles on CQRS and Event Sourcing)
- Matthew Skelton and Manuel Pais, *Team Topologies*
