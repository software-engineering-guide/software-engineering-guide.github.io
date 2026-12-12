# 5.6 Frontendové inženýrství

## Přehled a motivace

Frontendové inženýrství je disciplína stavby klientské vrstvy softwaru: kódu, který běží v prohlížeči nebo na zařízení a proměňuje návrh, obsah a data ve funkční rozhraní. Zahrnuje volby frameworku a architektury, strategii vykreslování, správu stavu, výkon a odolnost napříč obrovskou rozmanitostí prohlížečů, zařízení a síťových podmínek skutečného světa. Frontend je místo, kde se veškerá předchozí práce (UX, návrh, obsah, přístupnost, internacionalizace) buď úspěšně dostane k uživateli, nebo se rozpadne.

U velkých týmů je frontend jedinečně náročný, protože je vystaven prostředí, které organizace neovládá. Prohlížeče, zařízení, připojení a nastavení uživatelů se divoce liší a platforma (web) se neustále vyvíjí. V měřítku se architektonické volby násobí. Framework zvolený dnes omezuje nábor, výkon a udržovatelnost na roky a tisíce drobných rozhodnutí o velikosti balíků a vykreslování se sčítají v zážitek, který uživatelé skutečně dostávají. Sdílené standardy, knihovny komponent, výkonnostní rozpočty a architektonické vzory brání tomu, aby mnoho nezávislých týmů vytvořilo pomalý, nekonzistentní a křehký celek.

Význam pro podnik a stát je akutní. Podniky udržují dlouhověké aplikace, kde dlouhověkost a udržovatelnost frameworku znamenají víc než novost a kde musí spolupracovat mnoho týmů. Vlády slouží celé veřejnosti, včetně lidí na starých zařízeních, s pomalým nebo měřeným připojením a s asistivními technologiemi. Proto výkon, [postupné vylepšování](https://en.wikipedia.org/wiki/Progressive_enhancement) a odolnost nejsou volitelná leštěnka, ale rozdíl mezi službou fungující pro všechny a tou, která vylučuje nejméně zvýhodněné. Státní služba, která funguje jen na nejnovějším telefonu s rychlým připojením, selhává ve svém mandátu.

## Klíčové zásady

- Frontend běží v prostředí, které neovládáte; navrhujte pro proměnlivost a selhání.
- Pro dlouhověké systémy volte nudnou, trvanlivou technologii; optimalizujte na udržovatelnost a nábor.
- Výkon je funkce a pro mnoho uživatelů předpoklad přístupu.
- Postupné vylepšování: nejprve dodejte fungující jádrový zážitek, pak vrstvěte vylepšení.
- Posílejte méně kódu; nejrychlejší a nejspolehlivější je kód, který nedodáváte.
- Strategii vykreslování slaďte s typem obsahu a potřebou uživatele, ne s módou.
- Odolnost: rozhraní se má při potížích ladně degradovat, ne rozbít.
- Standardy a funkce platformy přežijí frameworky; opírejte se o platformu.

## Doporučení

### Frameworky volte pro dlouhověkost a vhodnost, ne pro humbuk

Frontendovou technologii vybírejte podle problému, týmu, horizontu údržby a trhu práce, ne podle toho, co je v módě. Pro dlouhověké podnikové a státní systémy dávejte přednost vyzrálým, dobře podporovaným technologiím s velkým zásobníkem talentů, stabilní praxí vydávání a jasnými cestami povýšení. Zvažte celkové náklady na střídání frameworků: přepisy jsou drahé a rizikové. Upřednostňujte přístupy opřené o [webové standardy](https://en.wikipedia.org/wiki/Web_standards), aby vaše investice přežila obměnu frameworků, a kód specifický pro framework izolujte za hranicemi, aby aplikace nebyla rukojmím životního cyklu jedné knihovny.

### Strategii vykreslování slaďte s potřebou

Hlavní strategie vykreslování se hodí pro různý obsah. Vykreslování na straně serveru (SSR) dává rychlé první vykreslení a dobré SEO ([optimalizaci pro vyhledávače](https://en.wikipedia.org/wiki/Search_engine_optimization)) a funguje bez klientského JavaScriptu, hodí se pro obsahové a veřejné stránky. [Generování statických webů](https://en.wikipedia.org/wiki/Static_site_generator) (SSG) předvykresluje při sestavení pro maximální rychlost a cachovatelnost, ideální pro obsah, který se mění zřídka. Vykreslování na straně klienta (CSR) se hodí pro silně interaktivní zážitky typu aplikace za autentizací. Streamování a postupná hydratace posílají a aktivují stránku po částech, takže uživatelé vidí a používají obsah dřív. Mnoho velkých systémů je kombinuje po trasách, místo aby volilo jednu globálně. Stav spravujte záměrně: stav serveru, stav URL a místní stav UI držte odděleně a nepřestřeďujte vše do jednoho těžkého globálního úložiště.

### S výkonem zacházejte jako s rozpočtovanou, měřenou disciplínou

Přijměte výkonnostní rozpočty (výslovné limity velikosti balíků, počtu požadavků a klíčových metrik) a vynucujte je v CI, aby regrese shodily sestavení. Sledujte Core Web Vitals (načítání, interaktivitu a vizuální stabilitu) monitorováním skutečných uživatelů ze skutečných zařízení a sítí, ne jen laboratorními testy na rychlých strojích. Agresivně snižujte JavaScript: dělte kód a [líně načítejte](https://en.wikipedia.org/wiki/Lazy_loading), aby uživatelé stahovali jen to, co daný pohled potřebuje, nekritickou práci odkládejte a upřednostňujte schopnosti platformy před těžkými knihovnami. Optimalizujte obrázky a písma, cachujte účinně a měřte na reprezentativních slabých zařízeních a pomalých připojeních.

### Stavte s postupným vylepšováním a odolností

Vyjděte ze základu, který funguje se sémantickým HTML a minimem JavaScriptu nebo bez něj, a pro schopné klienty ho vylepšete. Zajistíte, že jádrový úkol zůstane možný, když se skripty nenačtou, zařízení je staré nebo je síť vrtkavá, což je běžná realita, ne okrajový případ. Chyby ošetřujte ladně: ukazujte užitečné stavy pro načítání, prázdno, chybu a offline místo prázdných obrazovek nebo nekonečných koleček. U služeb, na nichž lidé závisejí, zvažte techniky offline-first, aby aplikace zůstala použitelná při přerušovaném připojení a synchronizovala se po jeho obnovení.

### Zajistěte kompatibilitu napříč prohlížeči, zařízeními a asistivními technologiemi

Testujte na prohlížečích, zařízeních a asistivních technologiích, které vaši uživatelé skutečně mají, podle skutečné analytiky, ne podle strojů týmu. Používejte postupné vylepšování a detekci funkcí, místo abyste předpokládali, že nejnovější funkce platformy jsou všude. Stavte [responzivně](https://en.wikipedia.org/wiki/Responsive_web_design) (viz kapitola o design systémech), aby jedna kódová báze sloužila telefonům i desktopům. Přístupnost a internacionalizaci zapracujte do frontendové architektury od začátku, ne až dodatečnými průchody.

### Řiďte frontend jako sdílenou infrastrukturu

Poskytněte sdílené knihovny komponent, linting, formátování a nástroje pro sestavení, aby týmy byly konzistentní a produktivní. Zaveďte architektonické pokyny (jak strukturovat aplikace, spravovat stav a dělit balíky) a výkonnostní rozpočty vynucované v CI. U velmi velkých frontendů zvažte modulární nebo mikrofrontendové architektury, které umožní týmům nasazovat nezávisle, ale přidanou složitost a náklady na výkon vážně zvažte, protože nejsou zadarmo.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| Rozšířený vyzrálý framework | Velký zásobník talentů, stabilní, podporovaný | Může nést zátěž minulosti; pomaleji přijímá nejnovější funkce |
| Nejnovější framework | Moderní funkce, zisky ve výkonu | Riziko obměny, malý zásobník talentů, nejistá dlouhověkost |
| SSR / SSG | Rychlé první vykreslení, SEO, funguje bez JS | Složitost serveru nebo sestavení, potíže s cachováním |
| CSR (SPA) | Bohatá interaktivita, pocit aplikace | Pomalé první načtení, závislé na JS, cena v SEO a odolnosti |
| Těžký klientský JavaScript | Bohaté funkce | Špatný výkon na slabých zařízeních, křehké |
| Postupné vylepšování | Odolné, inkluzivní, funguje všude | Více návrhového úsilí na definici fungujícího základu |
| Mikrofrontendy | Nezávislé nasazování týmů, škála | Složitost, zdvojené závislosti, režie výkonu |

Opakujícím se kompromisem je bohatost a pohodlí vývojářů versus dosah, výkon a odolnost. Těžké přístupy na straně klienta se příjemně staví a předvádějí na rychlých strojích, ale vylučují uživatele se slabými zařízeními a sítěmi. U podnikového a zejména státního publika nakloňte rovnováhu k výkonu, postupnému vylepšování a trvanlivosti, protože cena vyloučení uživatelů je vysoká a často nevyjednatelná.

## Otázky k diskusi s týmem

1. **Jak izolujeme kód specifický pro framework, aby aplikace nebyla rukojmím životního cyklu jedné knihovny?** U dlouhověkých podnikových a státních systémů je obměna frameworků největším zbytečným výdajem: přepis je drahý a rizikový a dnešní módní knihovna omezuje nábor a údržbu na roky. Opřít se o webové standardy a kód specifický pro framework dát za jasné hranice znamená, že obchodní logika a obsah přežijí příští obměnu. Rozhodněte, kde ty švy jsou a zda by nový inženýr rozeznal kód platformy od kódu frameworku. Přineste odhad nákladů poslední migrace frameworku nebo té, která se rýsuje. Je-li jádrová logika přivařena k API jedné knihovny, oceňte tuto vazbu dřív, než budete volbu frameworku hájit.

2. **Volíme strategii vykreslování po trasách, nebo vnucujeme jednu celému produktu?** Vykreslování na serveru dává rychlé první vykreslení a funguje bez klientského JavaScriptu pro veřejný obsah, statické generování maximalizuje rychlost zřídka se měnících stránek a vykreslování na klientovi se hodí pro interaktivní plochy typu aplikace za přihlášením. Vnutit jednu globálně buď zpomalí veřejné stránky těžkým JavaScriptem, nebo předimenzuje jednoduchou obsahovou stránku. Pro stát je to otázka dosahu, protože služba fungující až po načtení velkého balíku vylučuje uživatele se starými zařízeními a pomalými připojeními. Přineste klíčové trasy a u každé uveďte strategii, kterou dnes skutečně používá. Potřebuje-li veřejná stránka JavaScript k zobrazení obsahu, rozhodněte, zda je to záměr, nebo náhoda.

3. **Jak disciplinovaná je naše správa stavu a nepřestřeďujeme vše do jednoho těžkého globálního úložiště?** Oddělení stavu serveru, stavu URL a místního stavu UI brání vazbám a bouřím překreslování, které velké frontendy zpomalují a oslabují, přitom lákavou výchozí volbou je nacpat vše do jednoho globálního úložiště. V měřítku se to násobí, když mnoho týmů sahá do jednoho sdíleného úložiště a vytváří skryté závislosti a nepředvídatelný výkon. Dohodněte se, kam patří každý druh stavu a co do globálního úložiště nepatří. Přineste komponentu, která se překresluje víc, než má, a vysledujte proč. Je-li odpovědí nafouklé centrální úložiště, rozhodněte o hranicích dřív, než vazba ztuhne.

4. **Jaké jsou naše výkonnostní rozpočty, shazují v CI sestavení a měří se na zařízeních, která uživatelé skutečně mají?** Rozpočet, který nikdo nevynucuje, je přání a rozpočet měřený jen na rychlých noteboocích týmu popisuje uživatele, který neexistuje. U velké organizace jsou rozpočty jediným mechanismem, který drží velikost balíků a Core Web Vitals v mezích, když desítky týmů přidávají funkce na sdílenou plochu, protože žádný jednotlivý revizor nezachytí každou regresi okem. Protilehlým tlakem je rychlost dodávek: tvrdé selhání sestavení kvůli pár kilobajtům působí obstrukčně, dokud neoceníte opuštění, kterému brání. Přineste současné rozpočty, data monitorování skutečných uživatelů ze slabých zařízení a pomalých připojení a seznam vydání, kde regrese proklouzla. Ve státní správě, kde je mandátem sloužit celé veřejnosti včetně lidí se starými telefony a měřenými daty, navažte rozpočet na nejpomalejší desetinu uživatelů, ne na medián, a bránu CI udělejte nevyjednatelnou.

5. **Které naše služby musejí fungovat bez klientského JavaScriptu a otestovali jsme tu cestu skutečně?** Postupné vylepšování je snadné tvrdit a snadné potichu rozbít, protože vylepšenou cestu vývojáři používají denně, zatímco základ hnije netestovaný. Záměrné rozhodnutí je v měřítku důležité, protože mnoho týmů dodávajících na jednu platformu bude předpokládat, že se skripty vždy načtou, dokud sdílený standard neřekne jinak, a jediná tvrdá závislost může zlomit jádrový úkol každému, komu balík selže. Kompromis je skutečný: fungující základ bez JavaScriptu stojí návrhové úsilí a omezuje, jak stavíte interaktivitu. Přineste kritické cesty uživatelů, test, který každou načte s vypnutými nebo selhanými skripty, a doklad, jak často se skripty v terénu skutečně nenačtou. U veřejné služby není formulář dávky nebo daně, který se zhroutí, když jeden skript vyprší, zhoršený zážitek, ale občan, který nedokáže splnit zákonnou povinnost, proto berte základ jako požadavek souladu, ne jako přívětivost.

6. **Kdy se mikrofrontendy skutečně vyplatí a kdo rozhoduje, než po nich tým sáhne?** Nezávislé nasazování týmů je lákavé, ale mikrofrontendy nesou složitost distribuovaného systému, zdvojené závislosti a daň na výkonu, kterou uživatelé platí pomalejším načítáním. Bez společného místa rozhodnutí je ambiciózní týmy přijímají z organizační pohodlnosti dávno předtím, než to měřítko ospravedlní, a režii zdědí celý produkt. Soupeřícím hlediskem je autonomie: týmy dodávající do jedné sdílené kódové báze se mohou blokovat a ve skutečném měřítku je tato vazba vlastním drahým problémem. Přineste počet týmů dotýkajících se plochy, skutečné soupeření o nasazení, které dnes zažíváte, a změřený odhad zdvojení přenesených dat, které by rozdělení přineslo. U podnikových a státních platforem, kde architektonická rozhodnutí vážou mnoho týmů na roky a musejí přežít audit a předání, vyžadujte výslovný, zdokumentovaný práh a vlastníka, který krok schvaluje, místo aby si každý tým rozhodoval izolovaně.

## Pohled podle sektoru

**Startup.** Když záleží na každé registraci, záleží na rychlosti i dosahu, proto se veřejným stránkám vyhněte těžké jednostránkové aplikaci. Marketing a registraci vykreslujte na serveru, aby se rychle načetly na telefonech střední třídy a při výpadkovém datovém připojení, které vaši první zákazníci mají, a klientskou interaktivitu nechte aplikaci za přihlášením. Nastavte v CI jeden jednoduchý rozpočet velikosti balíku, aby neopatrná závislost nemohla potichu nafouknout stránku, a opřete se o webové standardy, abyste drobnou kódovou bázi udrželi udržovatelnou, jak najímáte.

**Malá firma.** Bez vyhrazeného frontendového specialisty a s napjatým rozpočtem upřednostněte dobře podporovaný mainstreamový framework nebo hostovaný nástroj pro tvorbu webu před čímkoli na zakázku, abyste najímali z velkého zásobníku talentů a kupovali údržbu místo jejího obsazování. Volbu rámujte jako trvanlivost: nejlevnější je ta, kterou nemusíte za dva roky přepsat. Trvejte na rychlých stránkách vhodných pro mobil a přístupném značkování už v krabici, protože pomalá nebo rozbitá pokladna vás stojí zákazníky, o které si nemůžete dovolit přijít.

**Podnik.** Problémem je konzistence napříč mnoha týmy: sdílená knihovna komponent, odsouhlasené architektonické vzory, linting a nástroje pro sestavení a výkonnostní rozpočty vynucované v CI, aby žádný tým potichu nezhoršil celek. Frameworky volte pro dlouhověkost a nábor místo novosti, kód specifický pro framework izolujte za hranicemi, abyste přežili příští migraci, a strategii vykreslování slaďte po plochách. Frontend spravujte jako sdílenou infrastrukturu s monitorováním skutečných uživatelů, správou a auditovatelným záznamem, proč se učinila která architektonická volba.

**Státní správa.** Sloužíte celé veřejnosti, včetně lidí se starými zařízeními, pomalým nebo měřeným připojením a asistivními technologiemi, takže postupné vylepšování a výkon jsou povinnosti, ne leštěnka. Fungující základ bez JavaScriptu udělejte tvrdým pravidlem služeb pro občany, stránky rozpočtujte na nejpomalejší uživatele, ne na medián, a jádrový úkol udržte dokončitelný, když selže skript. Platí zadávání zakázek a transparentnost: upřednostňujte trvanlivou technologii opřenou o standardy, která se vyhne závislosti na jednom dodavateli, požadavky na přístupnost a výkon dokumentujte ve smlouvách a buďte schopni ukázat, že služba funguje nejméně zvýhodněnému uživateli, ne jen demonstračnímu zařízení.

## Příklady

**Startup.** Startup v seed fázi lákalo postavit marketingový web a registraci jako těžkou jednostránkovou aplikaci, ale cílovými zákazníky byli nakupující často s telefony střední třídy a výpadkovými mobilními daty. Dva zakladatelé místo toho vykreslili veřejné stránky na serveru, takže se rychle načetly a fungovaly ještě před spuštěním jakéhokoli JavaScriptu, a klientskou interaktivitu nechali aplikaci za přihlášením. V CI nastavili jednoduchý rozpočet velikosti balíku, aby neopatrná závislost nemohla potichu nafouknout stránku. Štíhlé, rychlé první načtení měřitelně zlepšilo registrace a opora o webové standardy udržela malou kódovou bázi snadno udržovatelnou, jak najímali.

**Podnik.** Firma finančních služeb modernizovala rozlehlou sadu interních a zákaznických aplikací standardizací na vyzrálém frameworku, sdílené knihovně komponent a vynucovaných výkonnostních rozpočtech v CI. Strategii vykreslování volila po plochách: serverem vykreslené, cachovatelné stránky pro veřejný marketing a obsah a aplikaci vykreslovanou na klientovi za přihlášením pro interaktivní dashboardy. Rozpočty balíků a monitorování skutečných uživatelů zachytily regrese před vydáním, udržely rychlé časy načítání napříč mnoha týmy a snížily riziko obměny frameworků, které dřív vynucovalo nákladné přepisy.

**Státní správa.** Národní digitální servisní tým stavěl služby pro občany s postupným vylepšováním jako tvrdým pravidlem: každá služba nejprve funguje se sémantickým HTML a vykreslením na serveru a JavaScript jen vylepšuje. To zaručuje, že služba funguje na starých telefonech, pomalých venkovských připojeních a s asistivními technologiemi, což jsou populace, které vláda vyloučit nesmí. Výkonnostní rozpočty udržují stránky lehké a rychlé na slabých zařízeních a ladná degradace znamená, že selhaný skript nikdy nezabrání dokončit žádost o dávku. Výsledkem je služba rychlá, odolná, přístupná a použitelná celou veřejností.

## Obchodní zdůvodnění: motivace, ROI a TCO

Volby frontendového inženýrství řídí příjmy, dosah a náklady. Výkon je přímo vázán na konverzi, zapojení a dokončení úkolů. Rychlejší zážitky měřitelně překonávají pomalejší a u uživatelů se slabými zařízeními je výkon hranicí mezi použitím služby a jejím opuštěním. Postupné vylepšování a podpora napříč zařízeními rozšiřují dosažitelné publikum, což je pro stát mandát a pro podnik podíl na trhu. Zdravé volby frameworku a architektury snižují četnost a cenu přepisů, největšího zbytečného výdaje ve frontendovém inženýrství.

Z hlediska TCO jsou náklady přijetí disciplína výkonnostních rozpočtů a testování, úsilí postupného vylepšování a investice do sdílených nástrojů a knihoven komponent. Cena nepřijetí se platí pomalými zážitky, které ztrácejí uživatele a příjmy, vyloučením uživatelů slabých zařízení a asistivních technologií (s právní expozicí u státu), křehkými aplikacemi, které se v terénu lámou, a drahou obměnou frameworků a přepisy z honby za trendy. Problémy frontendu se projeví jako rozptýlené opouštění a zátěž podpory, ne jako jedna položka, takže se snadno podfinancují.

Při přesvědčování vedení spojte Core Web Vitals a doby načítání s trychtýři konverze a dokončení, vyčíslete uživatele vyloučené těžkými přístupy na klientovi a oceňte cenu minulých nebo rýsujících se přepisů proti stabilitě trvanlivé architektury opřené o standardy. Výkonnostní rozpočty a postupné vylepšování rámujte jako snížení rizika a rozšíření dosahu.

## Antivzory a úskalí

- **Honba za frameworky:** přepis na nejnovější knihovnu s náklady obměny bez užitku pro uživatele.
- **Zážitky jen s JavaScriptem:** nic nefunguje, dokud se nenačte a nespustí velký balík, což vylučuje mnoho uživatelů.
- **Testování jen na rychlých zařízeních:** vlajkové notebooky týmu skrývají skutečný zážitek uživatele.
- **Ignorování velikosti balíků:** neomezený růst závislostí, až jsou stránky všude pomalé.
- **Žádný výkonnostní rozpočet:** regrese se potichu hromadí vydání za vydáním.
- **Selhání s prázdnou obrazovkou:** žádné stavy načítání, prázdna, chyby či offline; selhaný požadavek rozbije stránku.
- **Přecentralizovaný globální stav:** vše v jednom úložišti, vytvářející vazby a bouře překreslování.
- **Předčasné mikrofrontendy:** složitost distribuovaného systému a zdvojená data bez měřítka, které by je ospravedlnilo.
- **Zanedbání přístupnosti a i18n v architektuře:** dodělávání za vysokou cenu později.

## Model zralosti

**Úroveň 1: Zahájení.** Ad hoc frontend stavěný po týmech bez sdílených standardů. Těžký kód na klientovi, žádné výkonnostní rozpočty, testuje se jen na vlastních zařízeních týmu. Frameworky se volí podle preference nebo humbuku a selhaný skript může uživatele nechat zírat na prázdnou obrazovku.

**Úroveň 2: Rozvoj.** Některé týmy přijímají sdílené nástroje a knihovnu komponent, ale praxe je v organizaci nekonzistentní. Výkon se měří občas, ne rozpočtuje ani nevynucuje. Strategie vykreslování je často jednotná bez ohledu na typ obsahu a testování napříč zařízeními je omezené a ruční.

**Úroveň 3: Standardizace.** Framework a architektura se volí záměrně pro dlouhověkost a volby jsou zdokumentované a vynucované v celé organizaci. Strategie vykreslování je sladěná po plochách, postupné vylepšování a ladná degradace jsou standardem a sdílené knihovny komponent, linting a nástroje pro sestavení platí pro každý tým. Podpora prohlížečů, přístupnost a internacionalizace jsou zabudované, ne přišroubované.

**Úroveň 4: Řízení.** Frontend se měří a řídí daty. Výkonnostní rozpočty se vynucují v CI, takže regrese shodí sestavení, a Core Web Vitals se sledují monitorováním skutečných uživatelů ze skutečných slabých zařízení a pomalých připojení proti výslovným základním hodnotám. Velikost balíků, pokrytí stavů chyb a offline i podíl uživatelů obsluhovaných na nejpomalejších připojeních se hlásí a revidují, takže rozhodnutí stojí na důkazech, ne názorech.

**Úroveň 5: Orchestrace.** Výkon, odolnost a dosah se průběžně zlepšují a jsou navázané na obchodní výsledky v celé organizaci. Frontend se kvůli trvanlivosti opírá o webové standardy, izoluje závislosti na frameworku, aby byly migrace levné, a vyvíjí architekturu adaptivně, jak se posouvají zařízení, platforma a data skutečných uživatelů. Celá veřejnost a všechna zařízení jsou prvotřídní a frontendová praxe je integrovaná s návrhem, přístupností a plánováním produktu, ne brána jako samostatná starost.

## Náměty k diskusi

- Jak rozhodnete, kdy migrace frameworku stojí za náklady a riziko?
- Které rozpočty Core Web Vitals a balíků by měly být tvrdými prahy, které shodí sestavení?
- Kde je postupné vylepšování nezbytné a kde je přijatelná aplikace na klientovi?
- Jak udržet konzistentní frontendovou architekturu napříč mnoha autonomními týmy?
- Kdy se mikrofrontendy skutečně vyplatí?
- Jak zabudovat testování na skutečných zařízeních a pomalých sítích do pipeline?

## Hlavní poznatky

- Frontend běží v prostředí, které neovládáte: navrhujte pro proměnlivost a selhání.
- Pro dlouhověké systémy volte trvanlivou, dobře podporovanou technologii; opírejte se o webové standardy.
- Strategii vykreslování (SSR, SSG, CSR, streamování) slaďte s obsahem a potřebou, často kombinovaně po trasách.
- S výkonem zacházejte jako s rozpočtovanou, měřenou disciplínou vynucovanou v CI s daty skutečných uživatelů.
- Stavte s postupným vylepšováním, aby jádrový zážitek fungoval všude.
- Posílejte méně JavaScriptu; dělte kód, líně načítejte a upřednostňujte schopnosti platformy.
- Zejména pro stát jsou výkon a odolnost předpoklady rovného přístupu.

## Reference a další četba

- Jeremy Keith, *Resilient Web Design*
- Aaron Gustafson, *Adaptive Web Design* (progressive enhancement)
- Steve Souders, *High Performance Web Sites*
- Ilya Grigorik, *High Performance Browser Networking*
- Addy Osmani, writings on performance, code-splitting, and the cost of JavaScript
- Google, *Web Vitals* and web.dev performance guidance
- MDN Web Docs, web platform and progressive enhancement references
- Alex Russell, essays on the cost of JavaScript and device diversity
- UK Government Digital Service, progressive enhancement and frontend guidance
- WHATWG HTML Living Standard and W3C web platform specifications
