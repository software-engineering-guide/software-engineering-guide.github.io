# 7.2 Datové inženýrství

## Přehled a motivace

[Datové inženýrství](https://en.wikipedia.org/wiki/Data_engineering) je disciplína stavby a provozu pipelines a platforem, které přesouvají data z místa vzniku tam, kde vytvářejí hodnotu. Pokrývá přijímání ze zdrojových systémů, transformaci do čistých a modelovaných forem, ukládání v nákladově efektivních formátech, orchestraci celého toku a postupy spolehlivosti, které to všechno udržují důvěryhodné. Pokud datová strategie rozhoduje, jaká data mají existovat a kdo je vlastní, datové inženýrství je potrubí a strojovna, díky nimž proudí.

U velkých týmů je tato disciplína základem. Analytika, [business intelligence](https://en.wikipedia.org/wiki/Business_intelligence), produktové experimenty, [strojové učení](https://en.wikipedia.org/wiki/Machine_learning) i regulační výkaznictví leží po proudu od datových pipelines. Když jsou tyto pipelines křehké, pomalé nebo neprůhledné, trpí každá závislá funkce. Dashboardy ukazují zastaralá čísla. Modely se trénují na poškozených příznacích. Auditoři nedokážou zrekonstruovat, jak číslo vzniklo. V podnikovém a státním měřítku zpracovávají pipelines miliardy záznamů z mnoha zdrojových systémů a jediné tiché selhání může vtlačit chybná data do rozhodnutí, plateb nebo veřejných statistik.

Obor dorostl od zakázkových skriptů a monolitických nástrojů [ETL (extract, transform, load)](https://en.wikipedia.org/wiki/Extract,_transform,_load) k modernímu datovému zásobníku: modulárním, z velké části SQL řízeným komponentám pro přijímání, transformaci, orchestraci a ukládání, propojeným otevřenými formáty. Tato modularita je darem i pastí. Umožňuje poskládat nejlepší nástroje, ale bez inženýrské disciplíny vytváří rozlézání nezdokumentovaných a netestovaných úloh. Tato kapitola pokrývá postupy, které udržují pipelines idempotentní, testovatelné, pozorovatelné a v měřítku cenově dostupné.

## Klíčové zásady

- Pipelines jsou software a zaslouží si správu verzí, testování, revizi a CI/CD.
- Upřednostňujte idempotentní, reprodukovatelné transformace, které lze bezpečně spustit znovu.
- Datové toky udělejte pozorovatelnými: sleduje se čerstvost, objem, schéma i kvalita.
- Data modelujte záměrně pro spotřebitele místo vysypávání surových tabulek.
- Mezi dávkou a streamováním volte podle skutečných potřeb latence, ne podle novosti.
- Formát ukládání, partitioning a náklady na výpočet optimalizujte jako prvořadé starosti.
- Přijímání, transformaci a obsluhu oddělte, aby se každá mohla vyvíjet samostatně.
- Selhávejte hlasitě a brzy; rozbitá pipeline je bezpečnější než potichu chybná data.

## Doporučení

### ETL, nebo ELT volte záměrně

ETL transformuje data před nahráním do cíle. [ELT (extract, load, transform)](https://en.wikipedia.org/wiki/Extract,_load,_transform) nejprve nahraje surová data a transformuje je uvnitř výkonného skladu nebo lakehouse. Moderní cloudové platformy udělaly z ELT výchozí volbu, protože úložiště je levné, výpočet elastický a ponechání surových dat umožňuje přepracování, když se změní logika nebo se objeví chyby. U analytických zátěží upřednostňujte ELT: uložte surová neměnná data a nad nimi stavte vrstvené transformace. Transformaci před nahráním si nechte pro případy, kdy soukromí, náklady nebo smluvní omezení vyžadují vyčištění či filtrování dřív, než data přistanou.

### Dávkové a streamové pipelines navrhujte podle potřeb latence

Většinu analytických potřeb dobře obslouží plánované dávkové pipelines, o nichž se snáz uvažuje a které se snáz testují i doplňují zpětně (backfill). Po streamování sáhněte, jen když byznys skutečně potřebuje data s nízkou latencí: odhalování podvodů, provozní upozorňování, personalizace v reálném čase. Streamování přidává skutečnou složitost kolem pořadí, sémantiky přesně jednoho zpracování, opožděně příchozích dat a správy stavu. Kde potřebujete obojí, zvažte architektury, které sjednocují dávkovou a streamovou logiku, místo udržování dvou rozcházejících se kódových bází. Buďte upřímní ohledně požadavků na latenci. „V reálném čase“ je často neprověřené přání, které zdvojnásobí náklady.

### Orchestrujte s výslovnými závislostmi

Pomocí orchestrátoru vyjádřete pipelines jako [orientované acyklické grafy (DAG)](https://en.wikipedia.org/wiki/Directed_acyclic_graph) úloh s výslovnými závislostmi, opakováním a plánováním. Získáte přehled o tom, co běželo, co selhalo a co je blokované, a možnost deterministicky doplňovat zpětně a spouštět znovu. Závislosti opírejte o dostupnost dat, ne jen o hodiny, aby navazující úlohy čekaly na data proti proudu, místo aby startovaly naslepo. Orchestrační logiku držte ve správě verzí a změny DAG berte jako změny kódu.

### Data modelujte pro spotřebu

Surové tabulky se analytikům zřídka hodí. Tam, kde potřebujete řízenou, znovupoužitelnou samoobslužnou analytiku, uplatněte [dimenzionální modelování](https://en.wikipedia.org/wiki/Dimensional_modeling), které uspořádá fakta a sdílené (konformní) dimenze do [hvězdicových schémat](https://en.wikipedia.org/wiki/Star_schema). Široké denormalizované tabulky („jedna velká tabulka“) mohou být u konkrétních vzorů dotazů výkonnější a pro některé spotřebitele jednodušší, za cenu duplicit a pružnosti. Transformace vrstvěte: surová vrstva staging, vyčištěná a sjednocená jádrová vrstva a datová tržiště obrácená ke spotřebiteli. Toto oddělení umožňuje opravit logiku na jednom místě a spotřebitelům se opírat o stabilní rozhraní.

### Udělejte pipelines idempotentními a testovatelnými

Transformace navrhujte tak, aby jejich opětovné spuštění dalo stejný výsledek a neduplikovalo ani nepoškozovalo data, například pomocí deterministických upsertů klíčovaných obchodními identifikátory a vzorů přepisu oddílů. Testy pište na více úrovních: jednotkové testy transformační logiky, testy schémat a datové testy tvrdící očekávání jako jedinečnost, neprázdné klíče, referenční integritu a přípustné rozsahy hodnot. Spouštějte je v CI, aby se špatná změna zachytila dřív, než dorazí k produkčním datům.

### Instrumentujte observabilitu a spolehlivost

Sledujte čtyři hlavní signály zdraví dat: čerstvost (jsou aktuální), objem (je počet řádků v očekávaném rozsahu), schéma (nezměnila se nečekaně struktura) a rozdělení (neodchýlily se hodnoty neobvykle). Při porušení upozorňujte a směrujte na vlastnící tým. Pro datové incidenty udržujte runbooky, pohotovostní služby a postmortemy bez obviňování stejně jako u služeb. Sledujte dohledatelnost, abyste při poruše hned viděli dopad po proudu.

### Optimalizujte ukládání a náklady

Používejte sloupcové otevřené formáty jako Parquet nebo otevřené tabulkové formáty, které podporují evoluci schématu, cestování v čase a efektivní aktualizace. Data rozdělujte do oddílů podle sloupců, podle nichž nejvíc filtrujete, typicky podle data, a vyhněte se záplavě maličkých souborů tím, že je budete slučovat. Horká a studená data oddělte pomocí vrstveného úložiště a pravidel životního cyklu. Sledujte náklady na výpočet po pipelines a po dotazech. Splašené náklady obvykle pocházejí z plných skenů, chybějících oddílů a neomezeného přepracovávání. S náklady zacházejte jako s metrikou, která má vlastníka, ne jako s překvapením na měsíčním účtu.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody | Nejlépe sedí |
|---|---|---|---|
| ELT (transformace na místě) | Zachová surová data, levné úložiště, lze přepracovat | Velká stopa úložiště, nutná správa | Cloudová analytika |
| ETL (transformace před nahráním) | Řídí náklady, včas filtruje citlivá data | Ztrácí surová data, hůře se přepracovává | Regulovaná nebo omezená nahrávání |
| Dávka | Jednoduchá, testovatelná, snadné doplnění | Vyšší latence | Většina analytiky |
| Streamování | Nízká latence, reakce v reálném čase | Složité, drahé, těžko testovatelné | Podvody, provozní upozorňování |
| Hvězdicové schéma | Řízené, znovupoužitelné, vhodné pro samoobsluhu | Úsilí o modelování předem | Sdílené BI |
| Široká tabulka | Rychlá u známých dotazů, jednoduchá | Duplicity, menší pružnost | Úzké vysoce výkonné použití |

Dominantním kompromisem je jednoduchost versus latence a pružnost. Dávka a ELT s vrstvenými hvězdicovými schématy vám dají testovatelný, zpětně doplnitelný a dobře pochopený systém, který cenově dostupně obslouží většinu potřeb. Streamování, reálný čas a silně denormalizované návrhy kupují rychlost a specifický výkon, ale za strmou cenu provozní složitosti a obtíží testování. Složitost přijímejte jen tam, kde ji zaplatí konkrétní obchodní požadavek, a jednoduchou cestu si nechte jako výchozí.

## Otázky k diskusi s týmem

1. **Zvolili jsme vědomě ELT místo ETL a uchováváme surová neměnná data, abychom je mohli přepracovat, když se změní logika nebo vyplavou chyby?** Výchozí volbou kapitoly je ELT: surová data uložit levně a nad nimi stavět vrstvené transformace, protože uchování surových dat umožňuje vše spustit znovu, když se změní pravidlo nebo se o týdny později objeví chyba. Mazání surových dat tuto možnost zavírá a je to běžné a bolestivé úskalí. Protilehlý argument pro ETL je skutečný u regulovaných nebo omezených nahrávání, kde soukromí, náklady nebo smluvní podmínky vyžadují filtrování či maskování dřív, než data přistanou. Přineste doklady: jak často jste potřebovali přepracovat historii a co vás stálo, když to nešlo? U státní nebo podnikové pipeline, která musí dohledat jakékoli číslo ke zdroji, jsou neměnné surové záznamy také požadavkem auditovatelnosti, takže odpověď utváří politiku ukládání i právní obhajitelnost.

2. **Které ze čtyř signálů zdraví dat skutečně sledujete a komu zazvoní pohotovost, když se některý rozbije?** Kapitola jmenuje čtyři signály, které stojí za sledování: čerstvost, objem, schéma a rozdělení. Mnoho týmů nesleduje žádný a o selháních se dozví od vedoucího zírajícího na zastaralý dashboard, což je nejhorší možný detektor. V podnikovém a státním měřítku může jediné tiché selhání vtlačit chybná data do plateb, zpráv nebo veřejných statistik, takže cena pozdního odhalení se měří v důvěře a penězích, ne jen v předělávkách. Přineste skutečnou průměrnou dobu odhalení a jméno toho, kdo dnes incidenty nachází první. Zní-li odpověď „spotřebitel“, potřebujete upozornění směrovaná na vlastnící tým plus runbooky a postmortemy bez obviňování a s datovými incidenty zacházet přesně jako s výpadky služeb.

3. **Spotřebovávají vaši analytici modelovaná a otestovaná datová tržiště, nebo jim sypete surové tabulky a říkáte tomu samoobsluha?** Kapitola mluví jasně: surové tabulky se analytikům zřídka hodí a vrstvení transformací do staging vrstvy, sjednoceného jádra a tržišť obrácených ke spotřebiteli umožňuje opravit logiku jednou a dát spotřebitelům stabilní rozhraní. Protichůdný tah je rychlost, protože modelování hvězdicovými schématy nebo záměrnými širokými tabulkami stojí úsilí předem a je lákavé ho přeskočit. Vysypávání surových dat však přenáší náklady modelování na každého analytika znovu a znovu a vytváří rozcházející se čísla a ztracené hodiny. Přineste signál: jaký podíl času analytiků jde na přetvarování surových dat a kolik týmů postavilo tytéž spojení znovu. Je-li to číslo vysoké, investujte do sjednocené jádrové vrstvy, aby se spotřebitelé opírali o otestovaná znovupoužitelná rozhraní místo jejich opětovného vymýšlení.

4. **Kde si „reálný čas“ skutečně vydělá na své náklady a kde je to neprověřené přání, které potichu zdvojnásobuje vaši provozní zátěž?** Výchozí volbou kapitoly je plánovaná dávka, o níž se snáz uvažuje a která se snáz testuje i doplňuje, zatímco streamování je vyhrazené pro případy, kdy byznys opravdu potřebuje nízkou latenci, například odhalování podvodů nebo provozní upozorňování. Protichůdný tah je prestiž a vágní žádosti zainteresovaných stran o „živá“ data, které na plánovací schůzce znějí levně a v produkci se prodraží, protože streamování s sebou táhne pořadí, sémantiku přesně jednoho zpracování, opožděná data a správu stavu, plus druhou kódovou bázi, kterou je třeba držet v kroku s dávkovou logikou. Přineste k diskusi důkazy: u každé streamové pipeline, kterou provozujete nebo navrhujete, jmenujte rozhodnutí, které krmí, a latenci, kterou to rozhodnutí skutečně snese, vyjádřenou v minutách nebo hodinách, ne přídavnými jmény. U velké podnikové nebo státní platformy přidejte náklady pohotovosti a testování každé cesty v reálném čase, protože streamová pipeline, kterou nikdo neotestuje ani neobsadí nepřetržitě, je závazek spolehlivosti převlečený za funkci a poctivá odpověď často stáhne požadavek na „reálný čas“ zpět na hodinovou dávku, která slouží témuž rozhodnutí.

5. **Které z vašich pipelines by dnes nešly bezpečně spustit znovu a co by bylo potřeba, aby byla každá transformace idempotentní?** Kapitola trvá na idempotentních, reprodukovatelných transformacích s deterministickými upserty klíčovanými obchodními identifikátory a vzory přepisu oddílů, aby opětovné spuštění dalo stejný výsledek místo duplikace či poškození dat. Protichůdný tlak je rychlost dodání, protože naivní úloha pouze připojující data se dodá rychleji než úloha navržená k opětovnému spuštění, a cena zkratky zůstává skrytá, dokud selhání nevynutí částečné přespuštění ve dvě ráno a někdo dvakrát nezapočítá tržby. Přineste konkrétní inventář: úlohy, které by po přespuštění od místa selhání poškodily data, a odhad poloměru dopadu té nejhorší. V podnikovém a státním měřítku, kde jediné tiché selhání může vtlačit chybná data do plateb, zpráv nebo veřejných statistik, není neidempotentní zpracování pouhou nepříjemností, podrývá auditovatelnost, která umožňuje po změně pravidla přepracovat období a přitom dohledat každé číslo ke zdroji, takže financování přepracování pro bezpečná opětovná spuštění je otázkou kontroly, ne jen pořádku.

6. **Víte, kolik stojí provoz každé pipeline, kdo to číslo vlastní a jaká část vašeho cloudového účtu pochází z plných skenů a chybějících oddílů?** Kapitola bere formát ukládání, partitioning a výdaje za výpočet jako prvořadé starosti s vlastníky a varuje, že splašené náklady se obvykle dají vystopovat k plným skenům, chybějícím oddílům a neomezenému přepracovávání. Soupeřícím hlediskem je, že práce na nákladech se zdá méně naléhavá než dodávání funkcí, takže se odkládá, dokud měsíční účet nepřekvapí a finance nezačnou klást otázky, na které inženýři neumějí odpovědět. Přineste důkazy: výdaje po pipelines a po dotazech, podíl nákladů ze skenů bez partitioningu a počet maličkých souborů k sloučení. U velké organizace s miliardami záznamů z mnoha zdrojových systémů roste nevlastněný cloudový účet, aniž by se kterýkoli tým cítil odpovědný, a ve státním prostředí se veřejné výdaje musejí zdůvodňovat řádek po řádku, takže přiřazení nákladů za výpočet jmenovanému vlastníkovi se sledovanou metrikou mění neprůhledný výdaj v řízený a často odhalí úspory dost velké na financování další investice do platformy.

## Pohled podle sektoru

**Startup.** Rychlost má přednost před architekturou. Přijímání napojte na spravovaný konektor, postavte hrstku transformací ve správě verzí a spouštějte je na lehkém orchestrátoru, který sám opakuje a doplňuje, místo ručně psaných úloh cron, které se přes noc potichu rozbíjejí. Každý model udržujte idempotentní od prvního commitu a přidejte pár levných testů na prázdné klíče a počty řádků, aby špatná změna zdroje selhala v CI místo vyplutí na zakladatelův pondělní dashboard. Nestavte streamování ani zakázkovou platformu: nejvzácnějším zdrojem je pozornost inženýrů.

**Malá firma.** Bez specialisty na datové inženýrství upřednostněte koupi integrovaného zásobníku před jeho skládáním. Spravovaná služba ELT plus cloudový sklad vám dají konektory, plánování a úložiště, aniž byste museli udržovat platformní tým. Volbu rámujte jako datovou hygienu, ne jako projekt pipelines: vězte, které zdrojové systémy krmí vaše zprávy, uchovávejte surová data, aby se chybné číslo dalo dohledat a přepracovat, a volte nástroje s předvídatelnými náklady, aby plný sken tabulky nevyhodil do povětří měsíční rozpočet.

**Podnik.** Problémem je konzistence napříč mnoha týmy a miliardami záznamů z mnoha zdrojů. Standardizujte vzor ELT, vrstvený model staging, jádro a tržiště a čtyři signály zdraví dat, aby skupiny přestaly vymýšlet křehké pipelines. Vynucujte datové testy a CI u každého modelu, náklady za výpočet přiřazujte vlastnícím týmům a datové incidenty veďte stejnou pohotovostí, runbooky a postmortemy bez obviňování, jaké používáte pro služby, aby tiché selhání nikdy nepozorovaně nedorazilo na dashboard.

**Státní správa.** Pravidla zakázek, transparentnost a veřejná odpovědnost utvářejí pipeline. Neměnné surové záznamy ukládejte kvůli auditovatelnosti, transformujte je ve vrstvených otestovaných fázích a udržujte plnou dohledatelnost, aby auditor mohl vystopovat každé zveřejněné číslo ke zdrojovým dokumentům, což bývá zákonným požadavkem. Idempotentní zpracování umožňuje bezpečně přepracovat podání nebo výkazní období, když se změní pravidlo, a upřednostnění otevřených formátů a přenositelného transformačního kódu vás chrání před uzamčením u jediného dodavatele v rámci víceletého kontraktu.

## Příklady

**Startup.** Desetičlenný analytický startup si vypěstoval spleť úloh cron, které se přes noc potichu rozbíjely a občas dvakrát započítaly řádky, když je inženýr ručně spustil znovu. Tým přešel na spravovaný konektor pro přijímání, transformační framework pro modely ve správě verzí a lehký orchestrátor, který sám opakuje a doplňuje. Každý model udělali idempotentním a přidali hrstku testů na prázdné klíče a počty řádků, takže špatná změna zdroje dnes selže v CI, místo aby se ukázala na zakladatelově pondělním dashboardu.

**Podnik.** Globální maloobchodník nahradil stovky ručně psaných extrakčních skriptů zásobníkem ELT. Spravované konektory ukládají surová zdrojová data, transformační framework staví otestované modely ve správě verzí v lakehouse a orchestrátor řídí závislosti s opakováním a doplňováním. Datové testy zachytí drift schématu ze zdrojových systémů dřív, než dorazí na dashboardy. Sloupcové úložiště rozdělené do oddílů podstatně snížilo náklady dotazů a čerstvost se zlepšila z denní na hodinovou.

**Státní správa.** Daňový úřad přijímá podání a data třetích stran přes řízenou pipeline, která kvůli auditovatelnosti ukládá neměnné surové záznamy a pak je transformuje ve vrstvených otestovaných fázích. Idempotentní zpracování umožňuje bezpečně přepracovat podací období, když se změní pravidlo. Plná dohledatelnost dovoluje auditorům vystopovat jakýkoli vypočtený údaj ke zdrojovým dokumentům, což je zákonný požadavek veřejné odpovědnosti.

## Obchodní zdůvodnění: motivace, ROI a TCO

ROI disciplinovaného datového inženýrství pochází ze spolehlivosti, rychlosti a kontroly nákladů. Spolehlivé pipelines znamenají, že rozhodnutí a zprávy stojí na důvěryhodných datech, takže se vyhnete drahým předělávkám a reputačním škodám z chybných čísel. Modulární otestované pipelines umožňují týmům dodávat nové datové produkty rychleji a skládají hodnotu každé navazující investice do analytiky a strojového učení. Optimalizace ukládání a výpočtu přímo snižuje cloudový účet, často o velký díl, jakmile se napraví partitioning a vzory dotazů.

Náklady na přijetí zahrnují platformní nástroje, inženýrský čas na stavbu otestovaných modulárních pipelines a disciplínu zacházet s daty jako se softwarem. Zvažte to proti ceně nepřijetí: křehké zakázkové úlohy, kterým rozumí jen autor, tiché poškození dat objevené vedoucími, nafukující se cloudové výdaje z plných skenů a analytici blokovaní čekáním na data. Vedení rámujte datové inženýrství jako základ, který dělá analytiku, BI i AI důvěryhodnými a cenově dostupnými. Kdo tady podinvestuje, zastropuje návratnost každé datové iniciativy nad tím.

## Antivzory a úskalí

- Pipelines postavené jako jednorázové skripty bez správy verzí, testů a revize.
- Neidempotentní úlohy, které po selhání při opětovném spuštění duplikují nebo poškozují data.
- Zavedení streamování pro prestiž, když by dávka požadavek na latenci splnila.
- Vysypávání surových tabulek analytikům a nazývání toho samoobsluhou.
- Žádná observabilita, takže selhání objevují navazující spotřebitelé.
- Ignorování partitioningu a velikosti souborů, dokud cloudový účet nevybuchne.
- Provázání přijímání, transformace a obsluhy, takže se nic nedá bezpečně změnit.
- Mazání surových dat, které znemožňuje přepracování po změně logiky.

## Model zralosti

1. Zahájení: Ad hoc skripty a ruční spouštění bez testů a monitorování. Selhání objevují navazující spotřebitelé, úlohy nelze bezpečně spouštět znovu a cloudové náklady se neřídí ani nepřiřazují.
2. Rozvoj: Některé týmy zavedly orchestrátor a daly základní transformace do správy verzí, ale praxe je v organizaci nekonzistentní. Občas existují testy, idempotence je děravá a rozbité pipelines stále znamenají reaktivní hašení.
3. Standardizace: ELT s vrstveným modelem staging, jádro a tržiště, otestované a ve správě verzí, je zdokumentovaný standard uplatňovaný napříč týmy. Orchestrované závislosti s opakováním a doplňováním, datové testy v CI a sdílené konvence hvězdicového modelování a partitioningu se vynucují v celé organizaci, neponechávají se každé skupině.
4. Řízení: Platforma se měří a řídí. Čerstvost, objem, schéma a rozdělení se sledují s upozorněními směrovanými na vlastnící týmy a SLA pipelines, průměrná doba odhalení, míry úspěšnosti testů kvality dat a náklady na výpočet po pipelines a dotazech se porovnávají se základními hodnotami. Prahy rollbacku a zastavení se vynucují podle důkazů a náklady a spolehlivost mají jmenované vlastníky s cíli.
5. Orchestrace: S pipelines se zachází plně jako se softwarem s CI/CD, datovými kontrakty a automatickou detekcí anomálií, která zachytí drift dřív než spotřebitelé. Dávková a streamová logika se sjednocuje tam, kde se latence opravdu vyplácí, platforma se průběžně zlepšuje a je samoobslužná a kapacita, vrstvy úložiště a náklady se adaptivně vyvažují, jak se posouvají zátěže, takže nové datové produkty se na stabilním základu dodávají rychle.

## Náměty k diskusi

- Kde si ve vašem zásobníku „reálný čas“ skutečně vydělává na své náklady a kde jde o zbožné přání?
- Které pipelines by dnes nešly bezpečně spustit znovu a co by to stálo napravit?
- Jaká část vašeho cloudového datového účtu pochází z plných skenů a chybějících oddílů?
- Spotřebovávají analytici modelovaná tržiště, nebo surové tabulky, a co je to stojí?
- Jaká je vaše průměrná doba odhalení datového incidentu a kdo ho najde první?
- Snížilo by sjednocení dávkové a streamové logiky zátěž údržby, nebo přidalo riziko?

## Hlavní poznatky

- S pipelines zacházejte jako se softwarem: správa verzí, testy, revize, CI/CD a observabilita.
- Upřednostňujte ELT s vrstvenými otestovanými modely; surová data uchovávejte pro přepracování.
- Jako výchozí volte dávku a streamování jen tam, kde se latence opravdu vyplácí.
- Transformace dělejte idempotentními, aby opětovná spuštění byla bezpečná.
- Data modelujte pro spotřebitele pomocí hvězdicových schémat nebo záměrných širokých tabulek.
- Sledujte čerstvost, objem, schéma a rozdělení a s datovými incidenty zacházejte jako s výpadky.
- Formáty ukládání, partitioning a náklady na výpočet optimalizujte jako prvořadé starosti.

## Reference a další četba

- Joe Reis and Matt Housley, "Fundamentals of Data Engineering."
- Ralph Kimball and Margy Ross, "The Data Warehouse Toolkit."
- Martin Kleppmann, "Designing Data-Intensive Applications."
- Bill Inmon, "Building the Data Warehouse."
- James Densmore, "Data Pipelines Pocket Reference."
- Nathan Marz and James Warren, "Big Data" (Lambda architecture).
- Barr Moses and colleagues, "Data Quality Fundamentals" (data observability).
