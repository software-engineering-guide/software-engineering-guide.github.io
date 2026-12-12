# 5.3 Přístupnost

## Přehled a motivace

[Přístupnost](https://en.wikipedia.org/wiki/Accessibility) (často zkracovaná na „a11y“) je praxe stavby softwaru, který lidé se zdravotním postižením mohou vnímat, chápat, procházet a používat. Patří sem lidé nevidomí nebo slabozrací, neslyšící nebo nedoslýchaví, lidé s motorickým postižením, s kognitivními či učebními odlišnostmi i ti, kdo čelí dočasným nebo situačním omezením, například zlomené ruce, ostrému slunci nebo hlučné místnosti. Zhruba každý pátý člověk má nějaké postižení a z přístupného návrhu má někdy užitek každý. Nejde o okrajové přizpůsobení. Je to základní úroveň kvality.

U velkých týmů musí být přístupnost zabudovaná do systému, ne ponechaná na dobrých úmyslech jednotlivců. Když do jednoho produktu dodává mnoho týmů, jediná nepřístupná komponenta (pole formuláře bez popisku, stavový indikátor jen barvou, past na klávesnici v modálním okně) může uživatele s postižením vyřadit z celé cesty. Zabudovat přístupnost do sdílených komponent, návrhových tokenů, testovacích pipelines a definic hotového je jediný způsob, jak ji spolehlivě udržet v měřítku. Dodělávat ji dodatečně je drahé a chybové. Navrhnout ji předem je levné a trvalé.

Pro stát je přístupnost zákonným požadavkem a občanskou povinností, ne příjemným doplňkem. Veřejné služby musejí sloužit každému občanovi a občané s postižením často nemají alternativního poskytovatele: je-li státní web nepřístupný, nedostanou dávku, licenci ani nevolí jinou cestou. Zákony a standardy po celém světě dělají přístupnost povinnou pro veřejné orgány a stále častěji i pro soukromý sektor. Tato kapitola bere přístupnost jako tři věci naráz: zákonnou povinnost, etickou povinnost a prostě dobrý návrh.

*Viz také:* kapitola 5.2 (návrh UI a design systémy), kapitola 5.6 (frontendové inženýrství) a kapitola 5.1 (základy UX).

## Klíčové zásady

- Přístupnost je základní atribut kvality jako bezpečnost a výkon, ne volitelná funkce.
- Zásady POUR: rozhraní musí být vnímatelná, ovladatelná, srozumitelná a robustní.
- Nejprve [sémantické HTML](https://en.wikipedia.org/wiki/Semantic_HTML); [ARIA](https://en.wikipedia.org/wiki/WAI-ARIA) používejte jen k zaplnění skutečných mezer, nikdy jako náhradu nativních prvků.
- Všechno použitelné myší musí být použitelné jen klávesnicí.
- Informaci nesdělujte jen barvou, tvarem nebo polohou.
- Automatizované nástroje zachytí jen zlomek problémů; ruční testování a testování s [asistivními technologiemi](https://en.wikipedia.org/wiki/Assistive_technology) jsou nezbytné.
- Přístupný návrh je lepší návrh pro všechny ([„efekt sníženého obrubníku“](https://en.wikipedia.org/wiki/Curb_cut), kdy funkce stavěné pro lidi s postižením prospívají všem).
- Navrhujte a testujte s lidmi s postižením, ne jen pro ně.

## Doporučení

### Navrhujte a stavte podle WCAG s cílem na současný standard

[Web Content Accessibility Guidelines](https://en.wikipedia.org/wiki/Web_Content_Accessibility_Guidelines) (WCAG) jsou mezinárodní referencí. WCAG 2.1 a 2.2 jsou uspořádány podle čtyř zásad POUR s testovatelnými kritérii úspěchu na úrovních shody A, AA a AAA. Jako základní úroveň cilte na AA; na tu se odkazuje většina zákonů. WCAG 2.2 přidává kritéria pro viditelnost fokusu, velikost cílů a snížení kognitivní zátěže. WCAG 3.0 je vznikající nástupce, jinak strukturovaný a stále ve vývoji. Sledujte ho, ale dnes stavte na 2.2 AA. Pokyny berte jako podlahu, ne strop: splnit každé kritérium nezaručí skutečně použitelný zážitek.

### Používejte sémantické HTML a správné ARIA

Nativní prvky HTML (tlačítka, odkazy, formulářové prvky, nadpisy, seznamy, orientační oblasti) mají vestavěnou sémantiku přístupnosti, chování klávesnice i podporu asistivních technologií. Používejte je jako první. Po rolích, stavech a vlastnostech ARIA (Accessible Rich Internet Applications) sáhněte jen k popisu vlastních widgetů, které HTML nedokáže vyjádřit, a řiďte se doporučenými vzory ARIA Authoring Practices. První pravidlo ARIA je prosté: nepoužívejte ARIA, když stačí nativní prvek. Chybné ARIA je horší než žádné: aktivně mate [čtečky obrazovky](https://en.wikipedia.org/wiki/Screen_reader). Dejte stránce logickou strukturu nadpisů, smysluplné popisky, alternativní text obrázků, titulky a přepisy médií a programové propojení mezi každým popiskem a jeho prvkem.

### Zaručte ovladatelnost klávesnicí i asistivními technologiemi

Každý interaktivní prvek musí být dosažitelný a ovladatelný jen klávesnicí, v logickém pořadí, s jasně viditelným indikátorem fokusu. Vyhněte se pastím na klávesnici. Fokus řiďte záměrně, když se mění obsah: po otevření dialogu ho přesuňte do něj, po zavření ho vraťte a dynamické změny oznamujte přes živé oblasti. Testujte se skutečnými asistivními technologiemi, včetně čteček obrazovky na počítači i mobilu, zvětšování obrazovky, hlasového ovládání a přepínačového přístupu. A respektujte uživatelské preference jako omezený pohyb a zvýšený kontrast.

### Testujte automatickými nástroji, ručně i se skutečnými uživateli

Automatizované skenery přístupnosti jsou cenné a měly by běžet v pipeline při každé změně. Studie ale soustavně ukazují, že zachytí jen menšinu skutečných problémů, zhruba třetinu. Zbytek potřebuje lidský úsudek: průchod jen klávesnicí, testování čtečkou obrazovky, kontroly kontrastu a otázku, zda je obsah skutečně srozumitelný. Nejdůležitější ze všeho je zapojit lidi s postižením do testování použitelnosti. Akceptační kritéria přístupnosti zabudujte do definice hotového, aby se problémy zachytily u každého příběhu, ne až auditem před spuštěním.

### Udělejte přístupnost organizační, ne hrdinskou

Přístupnost zapečte do design systému, aby komponenty byly přístupné ve výchozím stavu. Nabídněte školení, aby designéři, inženýři, autoři obsahu i produktoví manažeři věděli, za co odpovídají. Zaveďte standard přístupnosti, vlastníka nebo centrum excellence a proces nápravy. Zveřejněte prohlášení o přístupnosti a dejte uživatelům cestu k hlášení bariér. A nakupujte přístupně: od dodavatelů a komponent třetích stran vyžadujte shodu a doklad (například zprávu o shodě přístupnosti).

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Zabudovat přístupnost od začátku | Nejlevnější, trvalé, lepší pro všechny | Vyžaduje školení předem a disciplínu |
| Dodělat / napravit později | Odkládá práci, odblokuje rychlé spuštění | Mnohem dražší, křehké, mezitím právní expozice |
| Jen automatizované testování | Rychlé, levné, zachytí regrese v CI | Mine asi dvě třetiny problémů; falešná jistota |
| Ruční testování a asistivní technologie | Zachytí skutečné bariéry použitelnosti | Pomalejší, potřebuje zkušené testery a zařízení |
| Testování s uživateli s postižením | Pravda o skutečném zážitku | Náklady a úsilí náboru, nutné provádět s respektem |

Ústředním kompromisem je disciplína předem versus odložené náklady. Přístupnost zabudovaná předem je levná a zlepšuje kvalitu pro všechny; dodělávaná pod právním tlakem je drahá, neúplná a stresující. Z dlouhodobého hlediska proti „rychlosti“ žádný skutečný kompromis není: nepřístupný software prostě nefunguje pro pětinu vašich uživatelů. To je vada, ne úspora.

## Otázky k diskusi s týmem

1. **Selže naše sestavení na regresi přístupnosti stejně jako na rozbitém testu, a pokud ne, proč?** Automatizované skenery zachytí jen asi třetinu problémů, ale ty, které zachytí (chybějící popisky, selhání kontrastu, prvky bez popisku), je levné zachytit v CI a drahé najít auditem před spuštěním. Brát regresi jako selhání sestavení je to, co přesouvá přístupnost z hrdinského úsilí jednotlivců ke spolehlivé vlastnosti systému, což jediné funguje, když do jednoho produktu dodává mnoho týmů. Rozhodněte, které kontroly blokují, které radí a kdo smí selhání přebít. Přineste na jednání současné výsledky skeneru a definici hotového. Nejsou-li kritéria přístupnosti zapsána do definice hotového u každého příběhu, odsunou se ve chvíli, kdy se termín přiostří.

2. **Jaké je naše pravidlo pro vlastní widgety a kdo reviduje ARIA před dodáním?** Nativní prvky HTML mají chování klávesnice a podporu asistivních technologií zadarmo a chybné ARIA je horší než žádné, protože aktivně mate čtečky obrazovky. Dohodněte se, že sémantické HTML je výchozí a že každý vlastní widget (zakázkové rozbalovací menu, výběr data nebo modální okno) vyžaduje před sloučením průchod klávesnicí a čtečkou obrazovky podle ARIA Authoring Practices. Nejvíc na tom záleží u interaktivních komponent, které znovu používá mnoho týmů, protože jedno rozbité modální okno s pastí na klávesnici může uživatele s postižením vyřadit z celé cesty. Přineste seznam vlastních widgetů a ptejte se, které byly otestovány skutečnou čtečkou. Ty, které ne, jsou závazky skryté ve sdíleném kódu.

3. **Jaká je naše politika k překryvným vrstvám přístupnosti (overlays) a věří někdo, že jsou skutečnou nápravou?** Overlays se prodávají jako jednořádkový skript, který udělá web shodným, a lákají, když přijde právní tlak a hrozí termín. Skutečnou shodu nedodají, mohou zhoršit zážitek uživatelům asistivních technologií a u státu nechají základní zákonnou povinnost nesplněnou. Rozhodněte výslovně, že budete investovat do sémantického značkování, podpory klávesnice a testování s lidmi s postižením, místo abyste kupovali widget, který problém přelepí. Přineste cenu předplatného overlaye a porovnejte ji s jednorázovým zabudováním přístupnosti do komponent a pipeline. Rámování včas zabrání zpanikařenému rozhodnutí o nákupu, které utratí peníze a nic neopraví.

4. **Jsou lidé s postižením součástí našeho návrhu a testování, nebo stále navrhujeme pro vymyšleného uživatele?** Automatizované skenery a dokonce i odborné audity řeknou, zda značkování vyhovuje; neřeknou, zda nevidomý uživatel skutečně dokončí váš nákup nebo zda člověk s kognitivním postižením rozumí vašim chybovým hláškám. Zapojení účastníků s postižením je jediný zdroj pravdy a mění to, co stavíte, ale vyvolává skutečné otázky, jak nabírat férově, jak lidem kompenzovat čas a jak se vyhnout tomu, že jeden účastník bude mluvčím za každé postižení. Přineste současný seznam účastníků výzkumu, praxi náboru a odměn a poctivý počet studií za poslední rok, které zahrnovaly účastníky s postižením. U velké organizace je právě opakovaný panel s férovou odměnou a pokrytím zrakových, sluchových, motorických i kognitivních potřeb tím, co z jednorázového gesta udělá spolehlivý vstup; ve státní správě bývá zapojení veřejnosti, které sloužíte, součástí zákonné a občanské povinnosti, ne volitelnou přívětivostí.

5. **Když kupujeme nebo vkládáme komponentu třetí strany, vyžadujeme doklad o přístupnosti a kdo ho kontroluje?** Mnoho z toho, co se dodává ve velkém produktu, není psáno vlastními silami: výběr data z knihovny, platební widget v iframe, knihovna grafů, celý modul SaaS. Jediná nepřístupná vložená komponenta může shodit celou cestu bez ohledu na to, jak čistý je váš vlastní kód, a jakmile je zapojená, je drahé ji nahradit. Rozhodněte, že přístupnost je požadavkem zakázky, že dodavatelé musí dodat zprávu o shodě přístupnosti (dokument jako VPAT, který uvádí, jak produkt obstojí proti WCAG) a že někdo technický tvrzení ověří, místo aby ho založil. Přineste inventář komponent třetích stran a ptejte se, které mají aktuální, důvěryhodné doklady shody. V podnikových a státních nákupech zapište do smlouvy shodu s WCAG 2.2 AA a právo na nápravu, protože slib daný před podpisem se vymáhá mnohem levněji než bariéra objevená po spuštění.

6. **Jaká je naše cílová úroveň shody, kdo ji vlastní a jak ji udržíme aktuální, když se standardy posouvají?** WCAG 2.2 AA je dnešní podlaha a většina zákonů se na ni odkazuje, ale 2.2 přidala kritéria, která mnoho týmů nepřijalo, a WCAG 3.0 přichází s jinou strukturou. Bez jmenovaného vlastníka standard driftuje: různé týmy cílí na různé verze, mezeru nikdo nesleduje a shoda mezi audity potichu hnije. Rozhodněte o přesné verzi a úrovni, na níž stavíte, kdo ji smí zvýšit a jak se nová kritéria dostanou do design systému a definice hotového. Přineste současný deklarovaný cíl, doklad, kde ho týmy skutečně plní, a krátkou roadmapu přijetí kritérií 2.2, která jste přeskočili. U velké nebo veřejné organizace jsou vlastník přístupnosti nebo centrum excellence, zveřejněné prohlášení o přístupnosti a zdokumentovaný plán na další verzi standardu tím, co vám umožní odpovědět regulátorovi nebo soudu důkazy místo dobrých úmyslů.

## Pohled podle sektoru

**Startup.** Rychlost tu hraje ve váš prospěch, protože přístupnost je nejlevnější, když je kódová báze malá. Od prvního sprintu přidejte do CI automatizovaný skener a do kontrolního seznamu pull requestů průchod klávesnicí a opřete se o sémantické HTML, abyste dostali podporu klávesnice a čteček zadarmo. Vynechte overlays a těžké nástroje; výnosem je, že když nákupní tým zákazníka uprostřed prodeje požádá o zprávu o shodě, odpovíte za dny, místo abyste se honili.

**Malá firma.** Bez specialisty na přístupnost a s napjatým rozpočtem přístupnost kupujte, nestavte: zvolte platformu, téma nebo knihovnu komponent, která už vyhovuje a tvrdí to, a upřednostňujte dodavatele, kteří zveřejňují prohlášení o přístupnosti. Hodnotné základy zvládněte sami zdarma dostupnými nástroji, kontrolami jen klávesnicí, kontrolou kontrastu a jasnými popisky u každého pole, protože ty zachytí selhání, která nejčastěji vylučují zákazníky. Chybný nebo nepoužitelný automatizovaný tok berte jako ztraceného zákazníka, protože malá firma zřídka nabízí asistovaný kanál jako zálohu.

**Podnik.** V měřítku je prací udělat z přístupnosti vlastnost systému napříč mnoha týmy. Dodávejte v design systému komponenty přístupné ve výchozím stavu, regrese blokujte v CI a postavte vlastníka nebo centrum excellence s procesem nápravy a školením designérů, inženýrů a autorů obsahu. Shodu sledujte v čase jako metriku, shodu s WCAG zapište do zakázek a komponenty třetích stran spravujte jako portfolio, aby jeden vložený widget potichu neshodil sdílenou cestu.

**Státní správa.** Přístupnost je zákonný mandát a občanská povinnost, protože občané s postižením často nemají alternativního poskytovatele dávky, licence ani volby. Stavte podle standardu, na který se vaše jurisdikce odkazuje (například Section 508, EN 301 549 nebo European Accessibility Act mapovaný na WCAG 2.2 AA), zveřejněte prohlášení o přístupnosti s cestou k hlášení bariér a testujte s veřejností s postižením, které sloužíte. Overlays jako náhradu skutečné shody odmítněte a od dodavatelů ve smlouvě vyžadujte důvěryhodné doklady a právo na nápravu.

## Příklady

**Startup.** Tříčlenný startup stavějící nástroj pro nábor přidal od úplně prvního sprintu do sestavení skener přístupnosti a do kontrolního seznamu pull requestů rychlý průchod klávesnicí s tím, že zůstat přístupný je levnější než to později opravovat. Když nákupní tým středně velkého zákazníka během prodejního cyklu požádal o zprávu o shodě přístupnosti, startup už používal sémantické HTML, popsal každé pole a měl všude viditelný fokus, takže odpověděl za dny, místo aby se honil. Tato připravenost vyhrála obchod, který konkurent na témže požadavku prohrál.

**Podnik.** Velký maloobchodník čelil hromadné žalobě, protože nevidomí zákazníci nedokázali se čtečkou obrazovky dokončit nákup. Vedle vyrovnání a právních poplatků musela firma nápravu provést v termínu pod dohledem soudu. Poté přístupnost znovu zabudovala do design systému a CI pipeline, do definice hotového přidala testování čtečkou obrazovky a proškolila týmy. Přestavěná, přístupná pokladna také zlepšila konverzi a snížila kontakty podpory u všech: opravy, které pomohly uživatelům čteček (jasné popisky, chybové hlášky, logické pořadí), pomohly všem.

**Státní správa.** Veřejný úřad pro dávky byl ze zákona povinen splnit u své online žádosti WCAG 2.1 AA. Rané testování s nevidomými a slabozrakými uživateli, uživateli jen klávesnice a uživateli s kognitivními postiženími ukázalo, že indikátor „povinného pole“ jen barvou, nepřístupný výběr data a neoznamované chyby validace brání lidem v dokončení. Jejich opravou pomocí sémantického značkování, viditelného fokusu, oznamování chyb přes živé oblasti a nápovědy ve [srozumitelném jazyce](https://en.wikipedia.org/wiki/Plain_language) mohli občané s postižením poprvé podat žádost sami. Snížilo to závislost na osobní pomoci a náklady na obsluhu a splnilo zákonný mandát.

## Obchodní zdůvodnění: motivace, ROI a TCO

Obchodní zdůvodnění stojí na dosahu trhu, právním riziku, nákladech na obsluhu a kvalitě. Lidé s postižením a jejich rodiny disponují významnou kupní silou; jejich vyloučením se o ni připravíte. Přístupné služby snižují potřebu drahých asistovaných kanálů (telefonické a osobní pomoci), což je přímá provozní úspora, zejména pro stát. A protože zlepšení přístupnosti (jasné popisky, podpora klávesnice, čitelný obsah, robustní značkování) pomáhají všem, obvykle zvyšují celkové dokončení i spokojenost.

Z hlediska TCO jsou náklady přijetí školení, nástroje a zabudování přístupnosti do komponent a pipelines, všechny skromné, když to děláte od začátku. Cena nepřijetí je vážná a přichází z několika směrů: právní odpovědnost (žaloby, vyrovnání, soudem nařízená náprava, regulační sankce), mnohem vyšší cena dodělávání pod tlakem termínu, poškození pověsti a průběžná cena obsluhy vyloučených uživatelů dražšími kanály. Dodělávání obvykle stojí několikrát víc, než by stálo navrhnout to předem.

Při přesvědčování vedení začněte zákonnou povinností tam, kde platí (pro stát je nevyjednatelná a pro soukromý sektor stále častěji). Pak vyčíslete populaci, kterou vylučujete, náklady asistovaných kanálů tohoto vyloučení a výnosy „sníženého obrubníku“ pro všechny. Přístupnost stavte jako řízení rizik plus kvalitu, ne jako charitu.

## Antivzory a úskalí

- **Přístupnost jako zaškrtávací políčko před spuštěním:** audit na konci místo průběžné praxe, který zaručí drahé předělávky na poslední chvíli.
- **„Divová polévka“:** nesémantické značkování s obsluhou kliknutí na obecných prvcích, neviditelné pro asistivní technologie.
- **Zneužití ARIA:** přišroubování ARIA na rozbité značkování, které mate čtečky víc než holé značkování.
- **Informace jen barvou:** stav zobrazený pouze barvou, neviditelný pro barvoslepé.
- **Neviditelný fokus:** odstranění obrysů fokusu z estetických důvodů, které nechá uživatele klávesnice ztracené.
- **Pasti na klávesnici:** modální okna a widgety, které fokus zachytí nebo ztratí.
- **Uspokojení automatizovaným skenem:** projít skenerem a předpokládat, že je produkt přístupný.
- **Překryvné vrstvy přístupnosti:** widgety třetích stran „náprava jedním řádkem“, které nedodají skutečnou shodu a mohou zážitek zhoršit.
- **Vyloučení uživatelů s postižením z výzkumu:** navrhování pro vymyšleného uživatele s postižením místo testování se skutečnými.

## Model zralosti

**Úroveň 1: Zahájení.** Žádná praxe přístupnosti. Problémy se odhalí, až si uživatel postěžuje nebo přijde žaloba, a reakce je reaktivní. Značkování je nesémantické a netestované a problém nikdo nevlastní.

**Úroveň 2: Rozvoj.** Povědomí existuje a některé týmy na něm jednají: tady automatizovaný skener v sestavení, tam průchod klávesnicí, audit před velkým vydáním. Praxe je základní a mezi týmy nekonzistentní, přístupnost je stále kontrolní seznam na konci a pod tlakem termínů se často odsouvá.

**Úroveň 3: Standardizace.** WCAG 2.2 AA je zdokumentovaný standard vynucovaný v celé organizaci. Přístupnost je zabudovaná do design systému, takže komponenty jsou přístupné ve výchozím stavu, testují se automaticky i ručně a je zapsaná v definici hotového. Týmy jsou proškolené, existuje vlastník nebo centrum excellence a je definován proces nápravy.

**Úroveň 4: Řízení.** Přístupnost se měří a řídí daty proti základním hodnotám. Organizace sleduje metriky shody v čase (míry průchodu skenerů, počet otevřených bariér podle závažnosti, pokrytí kritických cest testováním čtečkou a dobu nápravy), hlásí je po týmech na dashboardu a regrese bere jako selhání sestavení, ne jako doporučující upozornění. Cíle se stanovují proti základní hodnotě a pokrok se reviduje, takže tým, který sklouzává, je vidět dřív, než to najde audit.

**Úroveň 5: Orchestrace.** Přístupnost se průběžně zlepšuje a integruje napříč organizací. Lidé s postižením jsou pravidelně součástí výzkumu a testování a přístupnost je zakotvená v zakázkách, návrhových tokenech a CI. Organizace se přizpůsobuje, jak se standardy posouvají (přijímá nová kritéria WCAG a připravuje se na WCAG 3.0), a ovlivňuje dodavatele a partnery, aby vyhovoval celý dodavatelský řetězec.

## Náměty k diskusi

- Jak zabránit, aby se přístupnost odsouvala, když se termíny přiostří?
- Jaká je správná směs automatizovaného, ručního a uživatelského testování pro váš rizikový profil?
- Jak zapsat shodu s přístupností do smluv s dodavateli a zakázek?
- Jak zacházet s mezerou mezi shodou s WCAG a skutečnou použitelností pro lidi s postižením?
- Jak by se týmy měly připravovat na WCAG 3.0 a zároveň dnes stavět na 2.2?
- Jak férově a s respektem nabírat a odměňovat účastníky výzkumu s postižením?

## Hlavní poznatky

- Přístupnost je základní atribut kvality a pro stát zákonný požadavek.
- Navrhujte podle WCAG 2.2 AA jako podlahy; zásady POUR používejte jako mentální model.
- Nejprve sémantické HTML; ARIA jen k zaplnění skutečných mezer a udělaná správně.
- Automatizované nástroje zachytí asi třetinu problémů; ruční testování a asistivní technologie jsou nezbytné.
- Testujte s lidmi s postižením, ne jen pro ně.
- Zabudovat přístupnost předem je levné a trvalé; dodělávat ji je drahé a křehké.
- Přístupný návrh je lepší návrh pro všechny: efekt sníženého obrubníku je skutečný.

## Reference a další četba

- W3C, *Web Content Accessibility Guidelines (WCAG) 2.2* and supporting Understanding/Techniques documents
- W3C, *WAI-ARIA Authoring Practices Guide*
- W3C Web Accessibility Initiative (WAI), introductory and tutorial materials
- Laura Kalbag, *Accessibility for Everyone*
- Sarah Horton and Whitney Quesenbery, *A Web for Everyone*
- Regine Gilbert, *Inclusive Design for a Digital World*
- U.S. Section 508 standards and Section508.gov guidance
- European standard EN 301 549 and the European Accessibility Act
- Government accessibility guidance (e.g., UK GDS accessibility manual)
- WebAIM, research and articles including the annual accessibility analyses
