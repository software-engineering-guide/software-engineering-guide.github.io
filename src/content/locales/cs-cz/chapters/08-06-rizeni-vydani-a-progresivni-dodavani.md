# 8.6 Řízení vydání a progresivní dodávání

## Přehled a motivace

Nejužitečnější myšlenka moderního řízení vydání je zároveň nejprostší: dodání kódu a zpřístupnění funkce jsou dvě různé události a měli byste umět provést jednu bez druhé. Kapitola 8.1 (CI/CD a dodávání) zajistí, že je změna sestavená jednou, otestovaná a povýšená jako neměnný artefakt. Tato kapitola je o tom, co se děje dál: jak z nasazeného kódu udělat živou zkušenost pro skutečné uživatele, postupně, bezpečně a s rychlou cestou zpět. **Nasazení** znamená instalaci kódu na servery. **Vydání** znamená umožnit uživatelům dosáhnout na funkci. Když je oddělíte, nasazení se stane rutinní a nudnou záležitostí a vydání řízeným a vratným rozhodnutím.

Pro velké týmy toto oddělení mění citovou teplotu dodávání. Když desítky služeb a stovky inženýrů denně mění produkci, model „nasazení rovná se vydání“ znamená, že každá změna viditelná uživatelům je riskantní událost typu vše najednou. Oddělení vám dovolí sloučit nedokončenou práci za přepínač, zavést funkci pro jedno procento provozu, sledovat čísla a rozšířit nebo ustoupit, aniž byste se dotkli sestavení. **Progresivní dodávání** je zastřešující pojem: vydávání změny stále širšímu okruhu, zatímco automatizované kontroly rozhodují, zda pokračovat.

Podnikové a státní prostředí přidává koordinaci a doklady. Platební platforma vydává napříč mnoha službami, které se musejí shodnout na schématu. Veřejný úřad funguje na základě oprávnění k provozu a formálního řízení změn a auditoři chtějí doklady, kdo přesně byl čemu a kdy vystaven. Je-li to provedeno dobře, progresivní dodávání uspokojí jak přání postupovat rychle, tak povinnost doložit kontrolu, protože tentýž mechanismus, který omezuje dosah škody, také vytváří auditovatelný záznam o zavádění.

## Klíčové zásady

- **Nasazení není vydání.** Kód dodávejte potmě a zapněte ho záměrně.
- **Nejprve malý dosah škody.** Změnu ukažte pár lidem dřív, než ji ukážete všem.
- **Každé vydání má zpátečku.** Neumíte-li se vrátit za vteřiny, vydání jste ještě nedonavrhli.
- **Povyšování ať řídí signály.** O postupu zavádění rozhodují metriky zdraví a rozpočty chyb, ne kalendář ani optimismus.
- **Příznak je závazek, dokud ho neodstraníte.** Každý přepínač je kód, který musíte udržovat a nakonec smazat.
- **Změna databáze musí přežít oba směry.** Zavádění i rollback musejí být bezpečné vůči stejnému schématu.
- **Schvalování má zaznamenávat, ne překážet.** Auditní doklady jsou vedlejší produkt pipeline, ne týdenní porada.

## Doporučení

### Oddělte nasazení od vydání pomocí příznaků funkcí

[Feature toggle](https://en.wikipedia.org/wiki/Feature_toggle) neboli příznak funkce je běhový přepínač, který rozhoduje, zda je cesta kódu aktivní, bez nového nasazení. S příznaky zacházejte jako s typovaným slovníkem, protože jejich životnost se liší. **Vydávací příznak** skrývá rozpracovanou práci a žije dny až týdny. **Provozní příznak** (kill switch, nouzové vypnutí) vám umožní vypnout subsystém pod zátěží a může žít neomezeně. **Experimentální příznak** dělí provoz pro řízený test a žije po dobu experimentu. **Oprávňovací příznak** hradí schopnost podle tarifu nebo role a je prakticky trvalý. Každému příznaku dejte vlastníka, typ, výchozí hodnotu a očekávané datum odstranění. Výchozí hodnota má být ta bezpečná, takže při výpadku služby příznaků se systém uzavře do známého dobrého chování, místo aby otevřel netestované cesty.

### Vzor progresivního dodávání volte podle úrovně služby

Mechanismus zavádění slaďte s dosahem škody, jak kapitola 8.1 obhajuje u strategií nasazení. [Kanárkové vydání](https://en.wikipedia.org/wiki/Feature_toggle#Canary_release) směruje malý výsek provozu na novou verzi a rozšíří ji jen tehdy, drží-li zdraví. [Modro-zelené nasazení](https://en.wikipedia.org/wiki/Blue-green_deployment) udržuje dvě produkční prostředí a přesouvá mezi nimi provoz pro okamžité přepnutí i okamžitý návrat. **Postupné (rolling) nasazení** nahrazuje instance po dávkách. **Nasazení po kruzích** se rozšiřuje přes jmenované okruhy: nejprve interní uživatelé, pak beta kohorta, pak malý region, pak všichni. Kruhy jsou pro velké organizace nejužitečnější rámování, protože jmenují, kdo je v každém kroku vystaven, což chce vědět auditor i řešitel incidentu. Kontejnerové platformy a orchestrace (kapitola 8.3) poskytují prvky pro tvarování provozu, díky nimž je provoz těchto vzorů levný.

### Zavádění podmiňte kontrolami zdraví a automatickým rollbackem

Objektivní kritéria zdraví definujte před vydáním, ne během incidentu. Automatizovaná analýza porovná kanárka se základnou v míře chyb, latenci a saturaci a buď povýší, nebo vrátí, aniž by čekala, až si toho všimne člověk. Povyšování svažte s [cílem úrovně služeb](https://en.wikipedia.org/wiki/Service-level_objective) a rozpočtem chyb ze site reliability engineeringu (kapitola 9.1): když je rozpočet zdravý, vydáváte volně, a když je vyčerpaný, pipeline odmítne postupovat, dokud se služba nestabilizuje. Automatický rollback je nejdůležitější, protože odstraňuje váhání, které z malé regrese dělá velký výpadek. Rychlý návrat je také nejlevnější řízení incidentů: rollback trvající vteřiny zmenší dosah škody dřív, než se váš proces incidentů (kapitola 9.3) vůbec rozběhne. Míra neúspěšných změn a doba obnovy, které tím zlepšíte, jsou tytéž signály toku a stability, jaké sleduje vaše dodávací pipeline (kapitola 11.2).

### Rizika snižujte tmavým spuštěním a stínovým provozem

Některé změny jsou příliš závažné, než aby se se skutečnými uživateli poprvé setkaly v plném rozsahu. **Tmavé spuštění (dark launch)** dodá funkci vypnutou a procvičí ji interně nebo na zlomku produkce dřív, než ji kdokoli uvidí. **Stínový provoz** kopíruje živé požadavky do nové cesty kódu a odpovědi zahazuje, takže změříte skutečnou zátěž a správnost s nulovým dopadem na uživatele. Tyto techniky umožňují ověřit přepis nebo novou závislost pod autentickým provozem, který žádné stagingové prostředí věrně nereprodukuje. Spojte je s toutéž analýzou zdraví, jakou používáte u kanárků.

### Řízené experimenty provozujte přes tentýž systém příznaků

Experimentální příznak je místem, kde se release engineering potkává s produktovým učením. Rozdělení [A/B testování](https://en.wikipedia.org/wiki/A/B_testing) servíruje varianty srovnatelným kohortám a měří zvolený výsledek, čímž vyživuje produktovou analytiku kapitoly 7.4. Jeden systém příznaků a cílení používejte jak pro bezpečnostní zavádění, tak pro experimenty, abyste měli jednu auditní stopu a jedno nouzové vypnutí místo dvou souběžných zásobníků přepínačů, které se neshodnou, kdo je v kterém kbelíku.

### Databázi udržujte zpětně kompatibilní vzorem rozšířit a zúžit

Zavádění i rollbacky zůstávají bezpečné, jen když schéma snese starý i nový kód zároveň, což je během jakéhokoli postupného zavádění nevyhnutelné. Používejte vzor **rozšířit a zúžit** (parallel change): nejprve *rozšiřte* přidáním nových sloupců nebo tabulek zpětně kompatibilní migrací, pak nasaďte kód, který zapisuje do starého i nového tvaru, pak doplňte historická data (backfill), pak přesuňte čtení a teprve mnohem později *zužte* odstraněním starého tvaru, jakmile na něm žádný běžící kód nezávisí. Nikdy nespojujte destruktivní migraci s nasazením, které ji potřebuje. Tato disciplína umožňuje vrátit kód zpět, aniž by databáze už postoupila dál, a přímo se váže na vaši testovací strategii (kapitola 2.4), která musí pokrýt okno smíšených verzí.

### Řízení změn ať zaznamenává, nepřekáží

Audit s tokem smiřte předem schválenými třídami změn. Definujte standardní, nízkorizikové typy změn, které protékají pipeline automaticky a zachytávají, kdo schválil, jaké testy proběhly, který artefakt byl nasazen a které okruhy byly v každém kruhu vystaveny. Lidský poradní posudek změn vyhraďte skutečně vysoce rizikovým změnám. Tradiční komise pro [řízení změn](https://en.wikipedia.org/wiki/Change_control), která prohlíží každé rutinní nasazení, se stane úzkým hrdlem tlačícím týmy k větším a riskantnějším dávkám, tedy k opaku svého záměru. Ve státní správě může oprávnění k provozu a formální řízení změn koexistovat s progresivním dodáváním, když nástroje zavádění vydávají doklady, které kontrolní rámec vyžaduje, takže záznam po kruzích je auditním artefaktem.

## Kompromisy: výhody a nevýhody

| Vzor | Výhody | Nevýhody | Nejlépe sedí |
|---|---|---|---|
| Kanárek | Řízený daty, malý dosah škody | Potřebuje dobré metriky a objem provozu | Velké služby pro uživatele |
| Modro-zelené | Okamžité přepnutí a rollback | Během přepnutí zdvojnásobí náklady prostředí | Kritické služby potřebující rychlý návrat |
| Postupné | Levné, jednoduché, bez dalšího prostředí | Pomalý rollback, živé smíšené verze | Bezstavové interní služby |
| Po kruzích | Jmenované okruhy, jasná auditní stopa | Pomalejší úplné zavedení; víc koordinace | Regulované a víceslužbové krajiny |
| Příznaky funkcí | Oddělují nasazení od vydání; okamžité vypnutí | Dluh příznaků; matice testování roste | Týmy bezpečně dodávající nedokončenou práci |
| Vydávací vlaky | Předvídatelný rytmus, snadná koordinace | Svazují mnoho změn; čeká se na vlak | Mnoho týmů sdílejících vydání |
| Vydání na požádání | Malé dávky, rychlá zpětná vazba | Těžší koordinace mezi týmy | Týmy s vysokou důvěrou a průběžným dodáváním |

Ústředním napětím je koordinace proti nezávislosti. **Vydávací vlaky (release trains)** svazují změny mnoha týmů do pevného harmonogramu, o němž se snadno uvažuje, ale nutí hotovou změnu čekat a spojují nesouvisející práci do jedné události. **Vydání na požádání** nechává každý tým vydávat, až je hotov, což je rychlejší, ale vyžaduje, aby služby zůstaly nezávisle nasaditelné a zpětně kompatibilní. Řešením obvykle je oddělit na úrovni artefaktů a schémat, aby týmy *mohly* vydávat na požádání, a pak pomocí příznaků a kruhů koordinovat okamžik *viditelný uživateli*, kdy se mezislužbová funkce skutečně zapne. Technické vydání a produktový launch jsou tak oddělená rozhodnutí a žádné neblokuje druhé.

## Otázky k diskusi s týmem

1. **Když se vydání pokazí ve dvě ráno, kolik vteřin trvá ho vrátit a kdo nebo co stiskne spoušť?** Poctivá odpověď odhalí, zda jste nasazení od vydání skutečně oddělili, nebo jen přidali příznaky nad svázaný proces. Rollback vyžadující nové sestavení, vrácení databázové migrace nebo rozhodnutí probuzeného člověka není rollback, je to druhý incident. Přineste skutečný mechanismus svých tří hlavních služeb: příznak nebo přesun provozu, který ruší vystavení, signál zdraví, který ho spouští automaticky, a záruku schématu, díky níž je návrat bezpečný. U velké krajiny to určuje skutečný dosah škody, protože rychlý automatický návrat brání tomu, aby se regrese stala výpadkem. Měří-li se odpověď v poradách, ne ve vteřinách, je to první věc k opravě.

2. **Jaké máte pravidlo pro vyřazování příznaků a kolik dluhu příznaků právě nesete?** Každý příznak funkce je větvení v kódu, které násobí počet stavů, o nichž musíte uvažovat a které musíte testovat, a příznak, který přežil svůj účel, je čistý závazek. Pravidlo rozhodněte hned: každý vydávací příznak dostane vlastníka a datum expirace, zastaralé příznaky vyplavou na dashboardu a jejich odstranění je plánovaná práce, ne úklid někdy. Přineste počet živých příznaků, jejich stáří a kolik je po zamýšleném datu odstranění. Ve velké kódové bázi se neřízené příznaky mění v trvalou podmíněnou složitost, kterou se nikdo neodváží smazat, a bezpečnostní mechanismus se stává zdrojem chyb. Tolerance týmu k tomuto číslu je ve skutečnosti výpovědí o tom, jak vážně bere provozní hygienu.

3. **Dělá váš proces schvalování změn vydání bezpečnějšími, nebo jen pomalejšími?** Mnoho organizací provozuje komisi pro změny, která posuzuje každé nasazení, a nepříjemnou otázkou je, zda kdy skutečně zastavila špatnou změnu, nebo jen přidala latenci. Přineste data: medián zpoždění schválení, míru neúspěšných změn u komisí posouzených oproti předem schváleným a jak často posuzování sdružuje malé změny do větších a riskantnějších. Cílem je vyhradit lidský posudek skutečně vysoce rizikovým změnám a standardní nechat protékat pipeline s automatickým zachytáváním dokladů. U regulovaných a státních prostředí ověřte, že nástroje zavádění vytvářejí auditní záznam, který kontrolní rámec potřebuje, takže kontrola je vedlejším produktem dodávání, ne branou před ním. Přidává-li posuzování zpoždění bez snížení selhání, je to divadlo v kostýmu souladu.

4. **Na které objektivní signály zdraví jste ochotni nechat stroj jednat a má každá služba nejvyšší úrovně skutečně dost dobré metriky na podmiňování?** Automatizovaná analýza kanárka a podmiňování rozpočtem chyb fungují, jen když se míra chyb, latence a saturace měří dost čistě, abyste povýšení nebo rollback důvěřovali bez člověka ve smyčce, a mnoho týmů během incidentu zjistí, že jejich signály jsou příliš hlučné nebo řídké na rozhodnutí. U velké krajiny to určuje, jaká část objemu vydání může téct bezpečně bez ručního hlídání, což je rozdíl mezi platformou, která škáluje, a platformou, která potřebuje člověka sledujícího každé zavádění. Přineste skutečné dashboardy tří nejkritičtějších služeb: metriky, jimiž zavádění podmiňujete, objem provozu, díky němuž je kanárek statisticky smysluplný, a míru falešných poplachů automatizované analýzy. V regulovaném a státním prostředí tytéž signály krmí auditovatelný záznam, takže špatná observabilita je zároveň mezerou spolehlivosti i souladu a financování kvality metrik má být jmenovanou položkou plánu, ne předpokládanou schopností.

5. **Přežijí vaše změny schématu skutečně rollback a jak doložíte, že okno smíšených verzí je bezpečné, než dodáte?** Progresivní dodávání slibuje rychlou zpátečku, ale destruktivní migrace spojená s funkcí tento slib potichu ruší, protože vrácení kódu ho nechá mířit na databázi, která už postoupila dál. Ve velké organizaci, kde mnoho služeb sdílí schéma, se riziko skládá: krok zúžení jednoho týmu může uvěznit rollback jiného, takže disciplína rozšířit a zúžit musí být sdíleným standardem, ne místním zvykem. Přineste svůj migrační postup a doklady, že se dodržuje: jak oddělujete rozšíření od zúžení, zda se dvojí zápis a doplňování historických dat testují pod zátěží a jak testovací sada procvičuje starý kód proti novému schématu a nový kód proti starému. U podnikových a státních krajin nesoucích dlouhožijící data a formální řízení změn není nevratná migrace jen rizikem výpadku, je to expozice integrity dat a auditu, kterou plánované okno údržby nezachrání.

6. **Když mezislužbová funkce zahrnuje týmy, které dodávají různou rychlostí, kdo vlastní okamžik zapnutí a jak koordinujete bez svázání jejich nasazení?** Celý smysl oddělení nasazení od vydání je, že každý tým dodá svůj artefakt nezávisle, zatímco jediný příznak řídí launch viditelný uživateli, ale to platí jen tehdy, když někdo vlastní rozhodnutí o launchi a cílení příznaku přes hranice služeb. U velkého týmu je způsobem selhání de facto vydávací vlak, který nikdo nezvolil: jedna pomalá služba nutí ostatní čekat nebo nekoordinované přepnutí příznaku odhalí napůl zapojenou funkci. Přineste mapu závislostí pro příští víceslužbový launch, vlastníka příznaku launche a záruky zpětné kompatibility, díky nimž každá služba nasazuje ve vlastním tempu. V podnikových a státních programech s formálním schvalováním launchů jmenujte, kdo mezislužbové zapnutí schvaluje a jaké doklady vidí, aby koordinovaný launch byl záměrným a zaznamenaným rozhodnutím, ne náhodou toho, kdo sloučil poslední.

## Pohled podle sektoru

**Startup.** Oddělit nasazení od vydání se vyplatí i se třemi inženýry, ale držte to levné. Novou práci obalte vydávacím příznakem s výchozím vypnuto, dodávejte do hlavní větve a funkce si zapněte pro sebe dřív než pro zákazníky, takže nedokončená změna nikdy neblokuje nasazení. Těžké platformy pro analýzu kanárků, které neobsadíte, vynechte: hostovaná služba příznaků a tvrdé nouzové vypnutí koupí většinu bezpečnosti a jeden člověk s týdenním rituálem úklidu příznaků brání dluhu spolknout vaši rychlost.

**Malá firma.** Bez inženýra vydání a s úzkým rozpočtem se opřete o progresivní dodávání, které vám už dává stávající platforma, místo stavby vlastního systému zavádění. Spravovaný hosting, SaaS pro příznaky funkcí nebo vestavěné postupné zavádění vašeho frameworku obvykle pokryjí malý dosah škody, který potřebujete. Za věc, kterou musíte udělat dobře, berte zpátečku: změna, kterou vypnete za vteřiny, váží mnohem víc než propracovaná automatizovaná analýza, na jejíž ladění nemáte čas.

**Podnik.** Problémem je konzistence napříč mnoha týmy a službami: sdílený slovník příznaků s vlastníky, typy a expirací, standardní zavádění po kruzích a podmiňování rozpočtem chyb uplatňované všude stejně, aby skupiny přestaly vymýšlet konkurenční zásobníky přepínačů. Dluh příznaků řiďte jako metriku celé krajiny, standardizujte migrace rozšířit a zúžit, aby změna schématu jednoho týmu nikdy neuvěznila rollback jiného, a auditovatelný záznam o zavádění udělejte vedlejším produktem, který každá služba vydává ve stejném tvaru. Standardní změny schvalujte předem a lidský posudek nechte na skutečně vysoce rizikové, aby kontrola škálovala bez komise na kritické cestě.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí každé vydání. Nástroje zavádění udělejte zdrojem auditních dokladů, takže každé rozšíření kruhu zaznamená schvalující autoritu, proběhlé testy, otisk artefaktu a přesnou vystavenou populaci a oprávnění k provozu koexistuje s progresivním dodáváním, místo aby s ním bojovalo. Upřednostněte modro-zelené nebo kruhové vzory, jejichž jmenované okruhy přečte auditor i řešitel incidentu, závažné změny ověřujte stínovým provozem proti živým případům dřív, než se dotknou občana, a auditovatelný záznam udržujte jako artefakt, který kontrolní rámec přijímá místo plánovaného okna typu velký třesk.

## Příklady

**Startup.** Desetičlenná SaaS firma dodává do hlavní větve mnohokrát denně a každou novou funkci obalí vydávacím příznakem s výchozím vypnuto. Riskantní novou integraci fakturace spustí potmě: týden proti ní pouští stínový provoz, sledují, jak zpracovává skutečné tvary požadavků bez dopadu na zákazníky, a pak ji zavádějí kruh po kruhu, počínaje vlastními účty a hrstkou přátelských beta zákazníků. Když míra chyb vyskočí v kruhu pěti procent, automatická kontrola příznak za vteřiny vypne a v pondělí v klidu ladí. Jeden inženýr vlastní týdenní rituál úklidu příznaků, takže se přepínače nehromadí.

**Podnik.** Globální platební firma koordinuje změnu zahrnující šest služeb a sdílené schéma. Každý tým nasazuje svůj artefakt nezávisle a zpětně kompatibilně vzorem rozšířit a zúžit, takže nové sloupce existují a zapisují se do obou tvarů dlouho před tím, než funkci uvidí uživatel. Launch viditelný uživateli je jediný experimentální příznak zaváděný po kruzích navázaných na zdraví rozpočtu chyb: interní, pak jedna malá země, pak rostoucí procento, s automatizovanou analýzou kanárka povyšující nebo vracející v každém kroku. Služba pro správu příznaků vynucuje vlastníky, typy a expiraci v celé krajině a předem schválené standardní změny tečou bez komise, zatímco lidský posudek dostane jen krok zúžení schématu. Každý přechod kruhu se zaznamenává, takže se auditní stopa píše sama.

**Státní správa.** Národní úřad pro dávky funguje na základě oprávnění k provozu a formálního řízení změn. Místo aby bral progresivní dodávání jako riziko souladu, udělá z nástrojů zavádění zdroj auditních dokladů: každé rozšíření kruhu zaznamená schvalující autoritu, proběhlé testy, otisk artefaktu a přesnou vystavenou populaci. Nový výpočet způsobilosti se spustí potmě, ověří stínovým provozem proti živým případům a pak se zavádí region po regionu za příznakem s modro-zeleným přepnutím pro okamžitý návrat. Standardní změny jsou předem klasifikované, takže rutinní práce nestojí ve frontě před komisí, zatímco vysoce rizikové změny politik stále dostávají formální posudek. Auditovatelný záznam o zavádění naplňuje kontrolní rámec úplněji, než to kdy dokázalo staré čtvrtletní vydání typu velký třesk.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnosti progresivního dodávání dominují zamezené incidenty a jejich menší závažnost. Změna, která dorazí k jednomu procentu uživatelů a sama se vrátí, stojí zaokrouhlovací chybu, kdežto tatáž vada při plném vystavení může znamenat hodiny výpadku, krizovou reakci a škodu na pověsti. Oddělení nasazení od vydání také mění samotné vydání z plánované a stresující události v rutinní, což snižuje koordinační daň rostoucí nelineárně s velikostí týmu. Oddělení rozhodnutí o launchi od nasazení nechává produkt i inženýrství postupovat ve vlastním tempu, takže marketingové datum nikdy nevynutí riskantní zmrazení kódu.

Celkové náklady vlastnictví jsou skutečné, ale vůči tomu přínosu skromné. Investujete do platformy příznaků, nástrojů analýzy kanárků, metrik zdraví dost dobrých na podmiňování a disciplíny zpětně kompatibilních změn schématu. Opakujícím se nákladem je hygiena příznaků a větší matice testování, kterou příznaky vytvářejí, a proto je neřízená krajina příznaků hlavním způsobem, jak se tato praxe prodraží. Cena nepřijetí se platí dosahem škody: každé vydání je vše nebo nic, rollbacky jsou pomalé a jediné špatné nasazení může shodit všechny najednou. Pro regulované organizace je rozhodující dividenda souladu, protože tentýž mechanismus, který omezuje vystavení, také vytváří auditovatelné doklady, které by se jinak skládaly ručně.

## Antivzory a úskalí

- **Nasazení rovná se vydání.** Spojení obou dělá z každé změny viditelné uživatelům riskantní událost typu vše najednou bez zpátečky.
- **Dluh příznaků.** Přepínače, které přežily svůj účel, se stávají trvalou podmíněnou složitostí, kterou se nikdo neodváží smazat.
- **Příznaky, které selhávají do otevřena.** Výpadek služby příznaků s výchozím přechodem na novou netestovanou cestu mění drobný zádrhel ve výpadek.
- **Rollback vyžadující vrácení schématu.** Destruktivní migrace dodaná s funkcí vás nechá bez možnosti bezpečně vrátit kód.
- **Ruční povyšování podle pocitu.** Postup zavádění proto, že „to vypadá dobře“, místo podle definovaných kritérií zdraví a rozpočtů chyb.
- **Zavádění bez plánu rollbacku.** Návrh, jak funkci zapnout, bez návrhu, jak ji vypnout.
- **Odklepávání v komisi pro změny.** Posudek, který nikdy nic neodmítne, přidává zpoždění bez bezpečí a tlačí týmy k velkým dávkám.
- **Experimentální a bezpečnostní příznaky v oddělených systémech.** Dva zásobníky přepínačů neshodující se, kdo je v kterém kbelíku, a zdvojená auditní plocha.

## Model zralosti

- **Úroveň 1, Zahájení:** Nasazení a vydání jsou táž událost. Změny vycházejí najednou, rollback znamená ruční nové nasazení starého sestavení a migrace schématu jsou destruktivní a svázané s funkcemi. Jakékoli postupné vystavení je ad hoc, reaktivní a nezdokumentované.
- **Úroveň 2, Rozvoj:** U některých týmů existují příznaky funkcí a skrývají nedokončenou práci, ale chybí jim vlastníci, typy a expirace a dluh se hromadí. Kanárek nebo modro-zelené se používá u několika kritických služeb, uplatňované nekonzistentně tým od týmu. Rollback je skriptovaný, ale spouští ho člověk, a změny schématu jsou zpětně kompatibilní jen někdy.
- **Úroveň 3, Standardizace:** Nasazení a vydání jsou v celé organizaci ve výchozím nastavení oddělené. Příznaky jsou typované, mají vlastníka, expirují a mají bezpečné výchozí hodnoty podle zdokumentovaného a vynucovaného standardu. Normou je progresivní dodávání po kruzích s automatizovanou analýzou kanárka, migrace rozšířit a zúžit jsou povinné a standardní změny protékají pipeline s automatickým zachytáváním dokladů.
- **Úroveň 4, Řízení:** Proces vydávání se měří a řídí daty. Míra neúspěšných změn, střední doba obnovy, latence rollbacku, stáří a počet příznaků a míra falešných poplachů kanárka se sledují proti základním hodnotám a rozpočtům chyb a zavádění se podmiňuje těmito SLO (kapitola 9.1), takže povýšení i rollback působí automaticky na definované signály zdraví. Dluh příznaků se hlásí jako metrika celé krajiny a vyřazuje podle harmonogramu a odchylky od standardu zavádění vyplavou na dashboardu, ne v postmortemu.
- **Úroveň 5, Orchestrace:** Progresivní dodávání se průběžně zlepšuje a je integrované napříč organizací. Tmavá spuštění a stínový provoz běžně snižují riziko velkých změn, experimenty a bezpečnostní zavádění sdílejí jeden systém příznaků a auditní stopu a pravidla vydávání se v reálném čase přizpůsobují stavu rozpočtu chyb. Auditovatelný záznam o zavádění naplňuje řízení změn (kapitola 9.3) jako vedlejší produkt a organizace ladí kruhy, brány a prahy podle dokladů, jak se posouvá krajina a obraz rizik.

## Náměty k diskusi

1. U vaší nejkritičtější služby: kde je správná hranice mezi automatickým rollbackem podmíněným zdravím a lidským rozhodnutím a jakému signálu byste důvěřovali natolik, že nechali stroj jednat sám?
2. Mají experimentální a vydávací příznaky sdílet jednu platformu a jedno nouzové vypnutí, nebo jejich spojení vytváří víc rizika, než odstraňuje?
3. Jak rozhodujete mezi vydávacím vlakem a vydáním na požádání, když funkce zahrnuje několik týmů dodávajících různou rychlostí?
4. Jaký je poctivý poločas rozpadu vydávacího příznaku ve vaší kódové bázi a co by udělalo odstranění stejně rutinním jako vytvoření?
5. Jak má stav rozpočtu chyb měnit, kdo smí vydávat, a kdo vlastní rozhodnutí zmrazit vydávání, když je rozpočet vyčerpaný?
6. Jaké konkrétní doklady musí ve vašem regulovaném prostředí zavádění vydat, aby kontrolní rámec přijal progresivní dodávání místo plánovaného okna vydání?

## Hlavní poznatky

- **Oddělte nasazení od vydání.** Dodání kódu a zpřístupnění funkce jsou různá rozhodnutí a oddělují je příznaky.
- **Zavádějte postupně.** Kanárek, modro-zelené, postupné a kruhové vzory omezují dosah škody; volte podle rizika pro každou úroveň služby.
- **Podmiňujte zdravím a rozpočtem chyb.** Automatické povyšování a rollback ať řídí definované signály a SLO (kapitola 9.1), ne kalendář ani optimismus.
- **Nejprve navrhněte zpátečku.** Rychlý a bezpečný rollback zmenší dosah škody dřív, než se naplno zapojí proces incidentů (kapitola 9.3).
- **Každý příznak typujte, vlastněte a nechte expirovat.** Vydávací, provozní, experimentální a oprávňovací příznaky mají různou životnost; neřízené se stávají dluhem.
- **Změny schématu dělejte zpětně kompatibilní.** Používejte rozšířit a zúžit, aby zavádění i rollback zůstaly bezpečné v okně smíšených verzí (kapitola 2.4).
- **Schvalování ať zaznamenává, nepřekáží.** Standardní změny schvalujte předem a lidský posudek nechte na vysoké riziko, takže záznam o zavádění je auditním dokladem.

## Reference a další četba

- Jez Humble and David Farley, *Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation*.
- Nicole Forsgren, Jez Humble, and Gene Kim, *Accelerate: The Science of Lean Software and DevOps*.
- Gene Kim, Jez Humble, Patrick Debois, and John Willis, *The DevOps Handbook*.
- Betsy Beyer, Chris Jones, Jennifer Petoff, and Niall Richard Murphy (eds.), *Site Reliability Engineering*.
- Pete Hodgson, "Feature Toggles (Feature Flags)" (essay on martinfowler.com).
- Danilo Sato, "Canary Release" and Martin Fowler, "BlueGreenDeployment" (essays on martinfowler.com).
- Sam Newman, *Building Microservices: Designing Fine-Grained Systems* (expand-and-contract and independent deployability).
- Pramod Sadalage and Scott Ambler, *Refactoring Databases: Evolutionary Database Design* (parallel-change schema migrations).
- Ron Kohavi, Diane Tang, and Ya Xu, *Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing*.
- James Governor, "Progressive Delivery" (RedMonk, the coining of the term).
