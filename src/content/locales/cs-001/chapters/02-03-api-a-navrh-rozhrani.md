# 2.3 API a návrh rozhraní

## Přehled a motivace

[API](https://en.wikipedia.org/wiki/API) (aplikační programovací rozhraní) je smlouva, skrze kterou jeden kus softwaru nabízí schopnost jinému. Je to místo, kde se potkávají týmy, systémy a organizace, a je to nejtrvalejší a nejdražší věc, ve které se dá chybovat. Podpis vnitřní funkce můžete volně refaktorovat. Zveřejněné API je jiné: je to slib konzumentům, které možná nikdy nepotkáte, a jeho porušení je porušením jejich. Jak organizace rozdělují [monolity](https://en.wikipedia.org/wiki/Monolithic_application) na služby a otevírají schopnosti partnerům a veřejnosti, stává se API hlavní produktovou plochou a hlavním integračním rizikem.

U velkých týmů je API tím, co lidem umožňuje pracovat nezávisle. Dobře navržené rozhraní vám dovolí měnit vnitřky bez koordinace s každým konzumentem, což je celý smysl hranice služby. Špatně navržené prozrazuje vnitřní detaily, vynucuje souběžné nasazování a mění sadu služeb v distribuovaný monolit: služby rozdělené, ale tak svázané, že se musí sestavovat a nasazovat společně. Váš návrh API přímo určuje, jak nezávisle se mohou vaše týmy pohybovat.

V podnikovém a státním prostředí nese API také povinnosti souladu, bezpečnosti a dlouhověkosti. Veřejné API státní správy může být povinno dodržovat [otevřené standardy](https://en.wikipedia.org/wiki/Open_standard), zůstat stabilní roky a sloužit externím vývojářům, s nimiž se nedá koordinovat. Podniková API podpírají partnerské integrace se smluvními úrovněmi služeb. To vše zvyšuje laťku pro disciplínu verzování, [zpětnou kompatibilitu](https://en.wikipedia.org/wiki/Backward_compatibility), správu a zkušenost vývojářů.

## Klíčové zásady

- Navrhujte nejdříve smlouvu. Rozhraní je záměrné produktové rozhodnutí, ne vedlejší produkt implementace.
- Optimalizujte pro zkušenost konzumenta, ne pro vlastní pohodlí.
- Berte zpětnou kompatibilitu jako slib. Porušující změny potřebují novou verzi a migrační cestu.
- Učiňte snadnou věc správnou: rozumné výchozí hodnoty, předvídatelné chyby, konzistentní konvence.
- Navrhujte pro selhání. [Idempotence](https://en.wikipedia.org/wiki/Idempotence) (opakovaný požadavek má stejný účinek jako jediný), opakování, stránkování a [omezování rychlosti](https://en.wikipedia.org/wiki/Rate_limiting) jsou prvotřídní zájmy, ne dodatečné nápady.
- Zvolte styl protokolu podle interakce, ne podle módy.
- Řiďte API jako produkty, s vlastníky, životními cykly a dokumentací.

## Doporučení

### Pracujte nejdříve s API a řízeně smlouvou

Definujte a zrevidujte smlouvu API, včetně jejích zdrojů, operací, schémat a sémantiky chyb, dříve než napíšete implementaci. Použijte strojově čitelnou specifikaci, aby smlouva mohla generovat dokumentaci, klientské a serverové kostry, mock servery a validaci. Konzumenti pak mohou začít integrovat proti mocku, zatímco vy stavíte, a smlouva se stává jediným zdrojem pravdy, proti kterému testují obě strany.

### Zvolte styl interakce záměrně

Vybírejte mezi [REST](https://en.wikipedia.org/wiki/REST) (representational state transfer), [GraphQL](https://en.wikipedia.org/wiki/GraphQL), [gRPC](https://en.wikipedia.org/wiki/GRPC) a [událostmi řízeným zasíláním zpráv](https://en.wikipedia.org/wiki/Event-driven_architecture) podle interakce, ne podle osobní preference. REST použijte pro zdrojově orientovaná, široce interoperabilní, cachovatelná rozhraní. GraphQL, když různorodí klienti potřebují flexibilní, agregovaná čtení nad bohatým grafem. gRPC pro vysoce výkonná, silně typovaná volání mezi interními službami. Událostmi řízené zasílání zpráv pro asynchronní, odpojené pracovní postupy a šíření změn stavu. Mnoho velkých systémů používá několik stylů současně, každý tam, kde sedí.

### Verzujte a ukončujte podporu s disciplínou

Přijměte výslovnou strategii verzování a zveřejněnou politiku ukončování podpory: jak klasifikujete změny, jak dlouho podporujete staré verze a jak konzumenty informujete. Veďte jasnou čáru mezi zpětně kompatibilními změnami (přidání volitelných polí, nové endpointy) a porušujícími změnami (odstranění nebo přejmenování polí, změna typů nebo sémantiky). Nikdy nepřeužívejte význam existujícího pole. Dejte konzumentům překrývající se okna k migraci a časové plány komunikujte s velkým předstihem.

### Činte sémantiku chyb konzistentní a strojově čitelnou

Vracejte strukturované, předvídatelné chyby: stabilní strojově čitelné kódy, lidsky čitelné zprávy a dost kontextu, aby se podle nich dalo jednat, bez prozrazování citlivých vnitřností. Používejte tutéž sémantiku stavů napříč každým endpointem, aby klienti mohli zpracovávat chyby jednotně. Dokumentujte každou chybu, na kterou může konzument narazit.

### Zabudujte idempotenci, stránkování a omezování rychlosti

Činte zápisové operace bezpečnými pro opakování podporou idempotentních klíčů, aby klient, který opakuje po vypršení časového limitu, nezpůsobil dvojí účtování nebo dvojí vytvoření. Stránkujte každý endpoint se seznamem od prvního dne a u velkých nebo se měnících datových sad dávejte přednost stránkování založenému na kurzoru. Aplikujte a dokumentujte limity rychlosti a vracejte klientům aktuální stav limitu, aby mohli elegantně couvnout.

### Řiďte API a investujte do zkušenosti vývojářů

Zacházejte s každým API jako s produktem, s vlastníkem, životním cyklem a záznamem v katalogu. Zřiďte revizi návrhu nebo radu pro standardy API, aby rozhraní zůstala napříč týmy konzistentní. Investujte do zkušenosti vývojářů: přesná referenční dokumentace, úvodní příručky, příklady, pískoviště a changelog. Ve velkém ekosystému je portál nebo katalog, který činí API dohledatelnými, nezbytný.

## Kompromisy: výhody a nevýhody

| Styl | Nejlepší pro | Výhody | Nevýhody |
|---|---|---|---|
| REST / HTTP | Veřejná, zdrojově orientovaná API | Všudypřítomné, cachovatelné, jednoduché, interoperabilní | Přílišné/nedostatečné načítání; mnoho round tripů; volné smlouvy, pokud nejsou specifikovány |
| GraphQL | Flexibilní čtení pro různé klienty | Dotazy určené klientem; jeden endpoint; silné schéma | Složitost cachování a omezování rychlosti; rizika nákladu dotazů; složitost serveru |
| gRPC | Interní vysoce výkonná volání | Rychlé, kompaktní, silně typované, streamování | Slabá podpora prohlížečů; hůře čitelné pro lidi; těžší nástroje |
| Událostmi řízené | Asynchronní, odpojené pracovní postupy | Volná vazba; škálovatelné; odolné | Hůře se o nich uvažuje; eventuální konzistence; provozní složitost |

Strategie verzování vyvažují stabilitu proti údržbě. Podpora mnoha starých verzí chrání konzumenty, ale násobí kód, který musíte udržovat a testovat. Zpětná kompatibilita vyměňuje vaši vlastní svobodu za stabilitu konzumentů, což je u široce používaného API obvykle správná výměna. Celkový obraz: cenu špatného rozhodnutí o API platí každý konzument po celou dobu života rozhraní. Vyplatí se tedy vynaložit na hranici víc úsilí o návrh než téměř kdekoli jinde.

## Otázky k diskusi s týmem

1. **Jak klasifikujete změnu jako zpětně kompatibilní versus porušující a jaká automatická kontrola zachytí tichý zlom dříve, než se dodá?** Tato kapitola vede tvrdou čáru: přidání volitelných polí a nových endpointů je bezpečné, zatímco odstranění nebo přejmenování polí, změna typů nebo přeužití významu pole konzumenty rozbije. U velkého týmu osoba provádějící změnu často nevidí každého konzumenta, takže „drobná“ úprava může tiše rozbít partnery, s nimiž nikdy nemluvíte. Přineste na schůzku konkrétní signál: provozujete v CI automatické kontroly kompatibility smlouvy proti zveřejněné specifikaci, nebo se spoléháte, že si někdo pravidlo pamatuje? V podnikovém a státním prostředí, kde porušující změna vynutí koordinovanou migraci napříč každým partnerem a může přesáhnout změny dodavatelů i vlád, se cena škáluje s počtem konzumentů. Rozhodněte pravidla klasifikace a zapojte bránu kompatibility, aby nekompatibilní změna shodila build místo integrace.

2. **Které primitivy spolehlivosti, idempotentní klíče, stránkování a omezování rychlosti, jsou povinné u každého nového endpointu od prvního dne?** Kapitola trvá na tom, že jde o prvotřídní zájmy, protože dodatečné přidání idempotentního klíče na živý endpoint účtování nebo stránkování do seznamu, který už je nasazen, je samo o sobě porušující změnou. Velký ekosystém to zesiluje: endpoint, který funguje v testování, se zhroutí pod skutečným objemem dat, a neidempotentní zápis promění jediný výkyv sítě v duplicitní účtování. Přineste důkazy, kterým současným endpointům tyto věci chybí a co by udělala bouře opakování. Učiňte výchozí volby u nových endpointů nezpochybnitelné: kurzorové stránkování na každém seznamu, idempotentní klíče na každém zápisu, zdokumentované limity rychlosti vracející svůj aktuální stav. Tím se budoucí vynucená migrace promění v jednorázový návyk návrhu.

3. **Skutečně navrhujete a revidujete smlouvu před psaním implementace, nebo rozhraní vytéká z kódu?** Doporučení API-first žádá strojově čitelnou specifikaci, revidovanou předem, která generuje dokumenty, kostry a mocky a umožňuje konzumentům integrovat proti mocku, zatímco stavíte. Když smlouva zaostává za implementací, rozhraní odhaluje vnitřní strukturu databáze a mění se s každou změnou implementace, což je hlavní antivzor této kapitoly. Signál ke zkoumání: může konzument začít integrovat proti vašemu mocku dnes, nebo musí čekat na běžící backend? U veřejných a partnerských API, kde je rozhraní produktovou plochou a nejdražší věcí, ve které se dá chybovat, ušetří den strávený smlouvou týdny podpůrného přetahování. Učiňte revizi smlouvy povinným krokem před zahájením implementace.

4. **Když dva týmy potřebují vystavit stejnou schopnost, který styl interakce vyhraje a kdo má pravomoc říct ne čtvrtému protokolu?** Tato kapitola vám říká volit REST, GraphQL, gRPC nebo událostmi řízené zasílání zpráv podle shody s interakcí, ale ve velkém měřítku je skutečným rizikem, že každý tým vybere svého oblíbence a konzumenti čelí jiné konvenci na každém endpointu. Velká organizace tuto fragmentaci platí v klientských knihovnách, bránách, monitorování a kognitivní zátěži každého integrátora, který se nyní učí čtyři idiomy místo jednoho. Přineste soupis protokolů už v produkci, interakci, které každý měl sloužit, a konzumenty, kteří zasahují do více než jednoho. Konkurující úvaha je skutečná: sdílené výchozí nastavení snižuje rozrůstání, ale strnulý mandát nutí problémy tvaru gRPC do díry tvaru REST. Pojmenujte orgán pro standardy nebo architektonickou revizi, který vlastní proces výjimek, protože v podnikových a státních prostředích se množení stylů stává trvalou daní z integrace a těžko vratnou věcí, jakmile na každém závisejí partneři.

5. **Jaká je naše zveřejněná politika ukončování podpory a dokážeme prokázat, že skutečně dodržujeme okno podpory, které inzerujeme?** Kapitola zachází s verzováním a ukončováním podpory jako s disciplínou: písemná politika, jak dlouho staré verze žijí, jak se konzumenti informují a jaké překrytí dostanou k migraci. Slib, který nedokážete vynutit, je horší než žádný, protože velký ekosystém zahrnuje konzumenty, s nimiž nikdy nemluvíte, kteří budou volat vyřazenou verzi, dokud se v produkci nerozbije. Přineste do diskuse důkazy: kolik živých verzí dnes nesete, skutečné využití každé, zda vidíte, kteří konzumenti stále volají zastaralý endpoint, a jak dlouho předem bylo oznámeno vaše poslední ukončení. Konkurující tlak je náklad údržby proti stabilitě konzumentů a obojí je skutečné. U podnikových partnerů pod smluvními úrovněmi služeb a veřejných API, která musí přežít napříč vládami a změnami dodavatelů, je okno podpory závazek, který může přežít tým, jenž jej učinil, takže rozhodněte, kdo jej vlastní a jak se před ukončením prokáže jeho bezpečnost.

6. **Jak víme, že je naše zkušenost vývojářů dobrá, nebo to jen předpokládáme, protože API funguje nám?** Tato kapitola rámuje každé API jako produkt, jehož přijetí závisí na přesné referenční dokumentaci, úvodních příručkách, příkladech, pískovišti, changelogu a dohledatelném katalogu. Týmy běžně pletou „API funguje“ s „API je použitelné“ a mezera se projeví jako tikety podpory, neúspěšné integrace a konzumenti, kteří to tiše vzdají. Přineste měřitelné signály místo názorů: čas do prvního úspěšného volání nového integrátora, objem tiketů podpory na endpoint, jak zastaralá je zveřejněná dokumentace oproti živé smlouvě a zda se nováček dokáže obsloužit sám z portálu bez e-mailu vašemu týmu. Napětí je v tom, že dokumentace a portály stojí skutečné úsilí, které soutěží s dodáváním funkcí, ale ve velkém ekosystému špatná zkušenost vývojářů přesouvá náklady integrace na stovky konzumentů najednou. Ve státní správě, kde otevřené API slouží externím vývojářům, s nimiž nelze koordinovat, a transparentnost je často nařízena, je použitelné, dobře zdokumentované, dohledatelné rozhraní součástí povinnosti veřejné odpovědnosti, ne příjemným bonusem.

## Pohled podle sektoru

**Startup.** S dvěma nebo třemi inženýry a bez času na ceremonie držte smlouvu lehkou, ale skutečnou: jedna strojově čitelná specifikace, proti které mohou vaši první zákazníci designoví partneři integrovat, zatímco vy stavíte. Zatím nezřizujte API bránu, katalog ani radu pro správu, ale uzamkněte dva návyky, které je později bolestivé přidat, idempotentní klíče na zápisech a kurzorové stránkování na seznamech, protože jejich dodatečné přidání na živý endpoint je porušující změna, kterou si nemůžete dovolit. Preferujte jeden styl interakce, téměř vždy REST, abyste do prvního roku nenesli rozrůstání protokolů.

**Malá firma.** Bez dedikovaného specialisty na API a s napjatým rozpočtem se opřete o nástroje, které generují dokumenty, mocky a klientské kostry ze specifikace, aby generalista mohl rozhraní udržovat bez hluboké odbornosti v protokolech. Pečlivě zvažte koupit versus vytvořit: hotová brána nebo platforma pro správu API vám dá omezování rychlosti, klíče a vývojářský portál, které byste jinak psali ručně. Držte plochu malou a konvence konzistentní, protože každý další endpoint a každý ojedinělý formát chyb je něco, co musí tenký tým podporovat navždy.

**Podnik.** Napříč mnoha autonomními týmy je ústředním problémem konzistence bez zvrhnutí v úzké hrdlo: sdílený průvodce stylem, revize standardů API, katalog, který činí rozhraní dohledatelnými, a automatické kontroly zpětné kompatibility v CI, aby tichý zlom shodil build místo integrace. Řiďte každé API jako produkt s pojmenovaným vlastníkem, životním cyklem a zveřejněnou politikou ukončování podpory a měřte přijetí, zátěž podpory a četnost porušujících změn, aby portfolio zůstalo zdravé. Standardizujte styly interakce a pravidla verzování v celé organizaci, protože v tomto měřítku je fragmentace drahým výchozím stavem.

**Státní správa.** Pravidla zadávání zakázek, mandáty otevřených standardů a veřejná odpovědnost utvářejí každou volbu. Zveřejněte smlouvu otevřeně, dodržujte nařízené otevřené standardy a poskytněte pískoviště a referenční dokumentaci, aby se externí vývojáři, s nimiž nelze koordinovat, mohli obsloužit sami. Berte dlouhodobou zpětnou kompatibilitu jako požadavek politiky, protože integrace musí přežít napříč vládami a změnami dodavatelů, a činte porušující změny vzácnými, přísně řízenými a oznamovanými s velkým předstihem. Držte API a jeho dokumentaci dostatečně transparentní, aby obstály při veřejné i auditní kontrole, a vyhněte se proprietárním formátům, které by uvěznily budoucí vládu.

## Příklady

**Startup.** Startup v rané fázi dodávající své první veřejné API napíše smlouvu jako strojově čitelnou specifikaci před kódováním, takže jeho dva zákazníci designoví partneři mohou integrovat proti mocku, zatímco se backend ještě staví. I s hrstkou konzumentů přidá idempotentní klíče k endpointu účtování a kurzorové stránkování ke každému seznamu, protože jejich dodatečné přidání poté, co na API partneři závisejí, by znamenalo porušující změnu, kterou si nemůže dovolit. Předběžná smlouva stojí den a ušetří týdny podpůrného přetahování.

**Podnik.** Velká platební společnost vystavuje veřejné REST API tisícům obchodníků. Každý zápisový endpoint přijímá idempotentní klíč, takže opakování po výpadku sítě nikdy nevytvoří duplicitní platbu. Každý endpoint se seznamem používá kurzorové stránkování. Chyby nesou stabilní kódy zdokumentované ve veřejné reference. Formální politika ukončování podpory zaručuje dlouhé okno podpory pro každou verzi, s předchozím oznámením a migračními příručkami. Tato disciplína je konkurenční výhodou: integrátoři věří, že se API pod nimi nerozbije.

**Státní správa.** Národní digitální služba publikuje otevřené API pro data občanů, dodržující nařízené otevřené standardy a návrhový proces API-first. Smlouva je specifikována a zrevidována před sestavením, zveřejněna v centrálním vládním katalogu API a poskytována s pískovištěm, takže vývojáři třetích stran, které nelze koordinovat jednotlivě, mohou integrovat sami. Dlouhodobá zpětná kompatibilita je požadavkem politiky, protože integrace musí přežít napříč vládami a změnami dodavatelů. Porušující změny jsou proto vzácné a přísně řízené.

## Obchodní zdůvodnění: motivace, ROI a TCO

Dobrý návrh API snižuje náklady integrace, které bývají největším nákladem propojování systémů a zapracování partnerů. S jasným, stabilním, dobře zdokumentovaným API integrují konzumenti za dny bez jediného tiketu podpory. Špatné generuje nekonečnou zátěž podpory, neúspěšné integrace a reputační škody. Když je API samo produktem, zkušenost vývojářů přímo řídí přijetí a příjmy.

Největším skrytým nákladem jsou porušující změny. Každá porušující změna vynutí koordinovanou migraci napříč všemi konzumenty, interními týmy i externími partnery, a celkový náklad se škáluje s počtem konzumentů a s tím, jak těžké je pro ně pohybovat se v souběhu. Předběžná investice do návrhu řízeného smlouvou, zpětné kompatibility a disciplíny verzování se těmto drahým, celoorganizačním migračním událostem vyhýbá. Při jednání s vedením rámujte kvalitu API jako páku pro autonomii týmů, růst partnerského ekosystému a vyhnutí se nákladným vynuceným migracím. Jako důkaz sledujte čas integrace, objem tiketů podpory a četnost porušujících změn.

## Antivzory a úskalí

- **API nejdříve implementací:** rozhraní prozrazuje vnitřní strukturu databáze a mění se, kdykoli se mění implementace.
- **Tiché porušující změny:** přeužití pole nebo zpřísnění validace bez zvýšení verze rozbíjí konzumenty nepředvídatelně.
- **Upovídaná rozhraní:** návrhy vyžadující mnoho round tripů pro jedinou logickou operaci, škodící výkonu i použitelnosti.
- **Nekonzistentní konvence:** každý endpoint vymýšlí vlastní pojmenování, formát chyb a stránkování, takže klienti nemohou zobecňovat.
- **Žádné stránkování ani omezování rychlosti:** endpointy, které fungují v testování a zhroutí se pod skutečným objemem dat nebo zátěží.
- **Neidempotentní zápisy:** opakování způsobuje duplikáty; jediný výkyv sítě poškodí data.
- **Množení verzí:** příliš mnoho živých verzí bez ukončení podpory, násobící údržbu, až je nezvladatelná.
- **Dokumentace jako dodatečný nápad:** nezdokumentované nebo zastaralé reference, které přesouvají všechny náklady integrace na konzumenty.

## Model zralosti

- **Úroveň 1, Zahájení:** API vznikají z implementace jako vedlejší produkt; žádné sdílené konvence; rozhraní prozrazuje vnitřní strukturu databáze; porušující změny jsou běžné, neoznámené a objeví se, až selže integrace konzumenta.
- **Úroveň 2, Rozvoj:** Některé týmy dodržují základní konvence REST, verzují neformálně a píší dokumentaci ručně, ale praxe je napříč týmy nekonzistentní; idempotence, stránkování a omezování rychlosti se objevují na některých endpointech a na jiných ne; konzumenti se stále učí vrtochy každého API případ od případu.
- **Úroveň 3, Standardizace:** Návrh řízený smlouvou se strojově čitelnými specifikacemi je zdokumentován a vynucován v celé organizaci; zveřejněná politika ukončování podpory, konzistentní sémantika chyb a povinná idempotence, kurzorové stránkování a omezování rychlosti platí pro každý nový endpoint; sdílený průvodce stylem a revize standardů API udržují rozhraní napříč týmy konzistentní.
- **Úroveň 4, Řízení:** Portfolio API se měří a řídí proti základním hodnotám: automatické kontroly zpětné kompatibility brání každou změnu v CI a sledujete čas do prvního úspěšného volání, objem tiketů podpory na endpoint, četnost porušujících změn, počet živých verzí a využití na endpoint, takže rozhodnutí o ukončení podpory a návrhu stojí na důkazech, ne na názoru. Každé API je řízeným produktem v katalogu s pojmenovaným vlastníkem a metriky spouštějí akci, když se služba odchýlí od cílů.
- **Úroveň 5, Orchestrace:** Strategie API se průběžně zlepšuje a integruje napříč organizací; katalog, brána, pravidla verzování a brány kompatibility fungují jako jeden systém; organizace běžně ruší, konsoliduje a přerozměřuje rozhraní podle měřeného přijetí a nákladů; standardy stylu interakce a verzování se přizpůsobují, jak se mění ekosystém, partneři a technologie, a porušující změny jsou vzácné a dobře řízené.

## Náměty k diskusi

- Jak rozhodnete, kdy je interní API dost stabilní na zveřejnění navenek?
- Jaké je správné okno podpory pro zastaralé verze ve vašem kontextu a kdo za něj platí?
- Kde by GraphQL nebo gRPC měly interně nahradit REST a kde by přidaly víc složitosti než hodnoty?
- Jak vynucujete konzistenci API napříč mnoha autonomními týmy, aniž byste se stali úzkým hrdlem?
- Jak by měla API konzumovatelná umělou inteligencí a rozhraní nástrojů pro agenty změnit vaše konvence návrhu?
- Jaké automatické kontroly dokážou zachytit zpětně nekompatibilní změny dříve, než se dodají?

## Hlavní poznatky

- Navrhujte nejdříve smlouvu; API je produkt a dlouhodobý slib.
- Zpětná kompatibilita chrání konzumenty; porušující změny potřebují nové verze a migrační cesty.
- Volte REST, GraphQL, gRPC nebo události podle shody s interakcí, ne podle módy.
- Zabudujte idempotenci, stránkování, omezování rychlosti a konzistentní chyby od prvního dne.
- Řiďte API jako produkty s vlastníky, katalogy a silnou zkušeností vývojářů.

## Reference a další četba

- Roy Fielding, *Architectural Styles and the Design of Network-based Software Architectures* (dissertation)
- Arnaud Lauret, *The Design of Web APIs*
- Mike Amundsen, *RESTful Web APIs* and *Design and Build Great Web APIs*
- Sam Newman, *Building Microservices*
- OpenAPI Specification; JSON Schema (as reference standards)
- Martin Kleppmann, *Designing Data-Intensive Applications*
