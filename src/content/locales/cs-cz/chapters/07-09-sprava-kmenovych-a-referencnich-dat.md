# 7.9 Správa kmenových a referenčních dat

## Přehled a motivace

Zeptejte se pěti systémů, kolik má organizace zákazníků, a dostanete pět různých čísel. Jeden počítá e-mailové adresy, jeden smlouvy, jeden přihlášení a dva se neshodnou, zda „Acme Corp“ a „ACME Corporation“ jsou táž firma. [Správa kmenových dat](https://en.wikipedia.org/wiki/Master_data_management) (MDM) je disciplína sladění jádrových entit, které byznys sdílí (zákazník, produkt, dodavatel, zaměstnanec, místo), do jedné autoritativní verze, které může věřit každý systém.

Začněte roztříděním dat na tři druhy, protože potřebují různé zacházení. Kmenová data popisují podstatná jména vašeho byznysu: lidi, místa a věci, na něž odkazuje mnoho procesů. Referenční data jsou řízený slovník, který tyto procesy používají: kódy měn, kódy zemí, seznamy měrných jednotek, kategorie produktů. Transakční data zaznamenávají slovesa: zadanou objednávku, provedenou platbu, odeslanou zásilku. Kmenových a referenčních dat je objemem méně než transakcí, ale odkazuje se na ně všude, takže chyba v nich kontaminuje vše po proudu.

Cena za to, že to uděláte špatně, je konkrétní. Když týž zákazník existuje jako čtyři mírně odlišné záznamy, pošlete čtyři katalogy, neuvidíte jeden vztah, který stojí za udržení, a vaše tržby na zákazníka jsou potichu chybné. [Zlatý záznam](https://en.wikipedia.org/wiki/Single_source_of_truth), jediná důvěryhodná verze entity sestavená z mnoha zdrojů, nahrazuje tyto konfliktní kopie, takže každá integrace přestane znovu řešit tentýž problém párování.

Pro podniky slaďující systémy nahromaděné desítkami let růstu a akvizic je MDM rozdílem mezi souvislým pohledem na zákazníka a trvalou daní za slaďování. Pro státní správu sázky rostou: občan, který se jeví jako tři různí lidé ve třech úřadech, může přijít o dávku, být dvakrát zdaněn nebo se ztratit mezi resorty. Tato kapitola doplňuje datovou strategii a správu dat (kapitola 7.1), která stanovuje vlastnictví a pravidla; datové modelování a sémantickou vrstvu (kapitola 7.7), která definuje, co entity znamenají; a kvalitu dat a observabilitu (kapitola 7.8), která udržuje záznamy v čase čisté.

## Klíčové zásady

- Data roztřiďte na kmenová, referenční a transakční; každá vyžadují jiné zacházení.
- Jeden zlatý záznam na reálnou entitu, sestavený záměrně, ne objevený náhodou.
- Architektonický styl MDM volte podle potřeb kontroly a latence, ne podle módy.
- Párování a přežívání hodnot jsou obchodní pravidla, proto je zapište a nechte správce dat je ladit.
- Referenční data jsou sdílený slovník; verzujte je a zveřejňujte jako API.
- Správa a správcovství jsou motorem MDM; software je jen nástroj.
- Zlaté záznamy šiřte jako události, aby navazující systémy zůstaly v souladu, ne zastaralé.
- MDM měřte podle zlepšených rozhodnutí a odstraněných duplicit, ne podle nahraných záznamů.

## Doporučení

### Nejprve roztřiďte kmenová, referenční a transakční data

Nemůžete řídit, co jste neroztřídili, proto začněte klasifikací datových domén. Užitečným testem kmenových dat je, zda se chybná hodnota šíří: pokud jedna špatná adresa projde vlnou do fakturace, dopravy a právních oznámení, díváte se na kmenová data. To řídí investice: párovací engine stavíte pro entitu zákazníka, ne pro položky objednávek. Domény výslovně pojmenujte, seřaďte je podle toho, jak moc jejich duplikace bolí, a začněte jednou nebo dvěma nejbolestivějšími, obvykle zákazníkem a produktem, protože se přímo dotýkají tržeb.

### Architektonický styl MDM volte záměrně

Existují čtyři běžné architektonické styly a ten správný závisí na tom, kolik autority můžete centralizovat a jak rychle se musejí šířit změny. Registrový styl nechává data ve zdrojových systémech a staví jen index spárovaných identifikátorů, takže umí odpovědět „těchto pět záznamů je týž zákazník“, aniž by data přesouval; je levný a málo rizikový, ale jen ke čtení, takže zdroje neopraví. Konsolidační styl stahuje kopie do centrálního uzlu a slučuje je do zlatých záznamů pro výkaznictví, ale neposílá opravy zpět, takže zdroje zůstávají neuklizené. Styl koexistence jde dál: synchronizuje vyčištěné hodnoty zpět do zdrojových systémů, takže se zdroje časem zlepšují a přitom stále fungují nezávisle. Centralizovaný neboli transakční styl s uzlem činí samotný uzel MDM systémem záznamu, kde se entity vytvářejí a upravují přímo a všechny ostatní systémy z něj čerpají; dává nejsilnější konzistenci a kontrolu a je nejtěžší na přijetí, protože mění, kde se odehrává práce. Mnoho organizací postupuje od registru, který doloží hodnotu, ke koexistenci, jak roste důvěra, a v různých doménách provozuje více stylů.

### Výslovně stanovte pravidla párování, slučování a přežívání hodnot

Jádrem MDM je rozhodnout, kdy dva záznamy popisují tutéž reálnou věc. To je [propojování záznamů](https://en.wikipedia.org/wiki/Record_linkage), zřídka tak prosté jako přesná shoda klíče, protože skutečná data jsou plná překlepů, zkratek a chybějících polí. Deterministické párování používá přesná pravidla na zvolených polích (totéž daňové číslo, nebo tentýž e-mail a PSČ). Pravděpodobnostní párování ohodnocuje podobnost napříč mnoha poli pomocí [přibližného porovnávání řetězců](https://en.wikipedia.org/wiki/Approximate_string_matching) a vah, takže „Bob Smith, 12 Main St“ a „Robert Smith, 12 Main Street“ lze nad prahem posoudit jako pravděpodobnou shodu. Rozhodování, které záznamy odkazují na tutéž entitu, se nazývá řešení identit a pohání vše od pohledů na zákazníka po odhalování podvodů.

Jakmile se záznamy spárují, musíte rozhodnout, které hodnoty přežijí do zlatého záznamu. Tato pravidla přežívání jsou obchodní logika, proto je udělejte výslovná: upřednostněte nejnovější hodnotu telefonního čísla, nejúplnější hodnotu adresy, nejdůvěryhodnější zdroj právního názvu. Stanovte pásmo prahů, kde se shody slučují automaticky, nižší pásmo, kde se automaticky odmítají, a prostřední pásmo, kde rozhoduje člověk, a právě tam žije správcovství. Každé sloučení udržujte vratné a zaznamenané, protože chybné sloučení dvou skutečných zákazníků je horší než promeškané.

### S referenčními daty zacházejte jako s verzovaným sdíleným slovníkem

Referenční data jsou sdílený slovník, kterým vaše systémy mluví, a slovník, který se rozjíždí, způsobuje tichý nesoulad: používá-li jeden systém kód země ISO „GB“ a jiný „UK“, spojení selhávají a počty se rozcházejí. Každý referenční seznam udržujte na jednom řízeném místě, zveřejněte ho všem spotřebitelům a hlavně ho verzujte. Kódy se v čase přidávají, vyřazují, rozdělují a slučují, a přepíšete-li seznam na místě, rozbijete historické zprávy, které byly pod starými kódy správné.

S referenční datovou sadou zacházejte jako s API se smlouvou. Zveřejňujte ji s daty platnosti, aby se spotřebitel mohl zeptat „jaké byly platné kódy regionů k tomuto datu“, vyřazené kódy uchovávejte, ne mažte, a zaznamenávejte mapování, když kód změní význam. Kde existují uznávané externí standardy, jako kódy zemí a měn ISO, upřednostněte je, protože standardy dávají interoperabilitu zdarma a navazují na disciplínu otevřených standardů v kapitole 3.8.

### Modelujte hierarchie a vztahy, ne jen ploché záznamy

Kmenová data nejsou hromada nezávislých řádků; jsou to sítě vztahů. Zákazník patří do domácnosti a k mateřské firmě. Produkt se sčítá do kategorie a značky. Tyto hierarchie nesou skutečný obchodní význam: sečtete-li prodeje podle mateřské firmy, obraz se úplně liší od součtu po jednotlivých účtech. Tyto vztahy modelujte výslovně, aby je spotřebitelé procházeli konzistentně, místo aby si každý tým vymyslel vlastní sčítání.

Hlídejte případ, kdy jedna entita potřebuje několik hierarchií současně. Produkt se může sčítat jedním způsobem pro finance a jiným pro nákup zboží a obojí je legitimní, proto podporujte více pojmenovaných hierarchií, místo abyste vnucovali jeden pravý strom. Záleží i na vztazích mezi doménami, například který dodavatel dodává který produkt.

### Zlaté záznamy napojte na sémantickou vrstvu a kvalitu dat

Zlaté záznamy, které MDM produkuje, jsou důvěryhodné entity, na něž sémantická vrstva kapitoly 7.7 odkazuje, když definuje metriky: „aktivní zákazníci“ něco znamenají, jen když je „zákazník“ jednoznačný. Zlaté záznamy krmte do sémantické vrstvy, aby každá metrika počítala tytéž deduplikované, vyřešené entity.

MDM a kvalita dat (kapitola 7.8) jsou dvě strany jedné mince: kontroly kvality odhalují duplicity, prázdné hodnoty a porušení formátu, které MDM pak řeší, a párování MDM vynáší problémy kvality, které kontroly přehlédly. Na kmenových datech provozujte zvlášť průběžné monitorování kvality: míry duplicit, rozdělení jistoty shod, úplnost klíčových polí a velikost revizní fronty, aby drift vyplaval dřív, než ho uvidí spotřebitelé.

### Zlaté záznamy šiřte událostmi

Zlatý záznam, který nevidí žádný navazující systém, nikomu nepomůže. Nejsilnější vzor je šíření řízené událostmi: když se entita vytvoří, sloučí nebo opraví, uzel MDM zveřejní událost změny a odebírající systémy aktualizují svou místní kopii. To staví na [událostmi řízené architektuře](https://en.wikipedia.org/wiki/Event-driven_architecture) a streamových vzorech kapitoly 7.2 a udržuje desítky systémů v souladu bez křehkých nočních dávkových synchronizací, které všechny nechávají o den pozadu.

Události zveřejňujte s dostatkem kontextu, aby byly užitečné: identifikátor entity, co se změnilo, nové přeživší hodnoty a verzi, aby spotřebitelé mohli řadit aktualizace a odhalit ty, které zmeškali. Spotřebitele udělejte idempotentní, aby přehrání události neškodilo, a systémům, které odebírat nemohou, nabídněte API. Platí zásada z datové architektury a úložiště (kapitola 3.4): navrhujte tak, aby zlatý záznam tekl, protože ten, který nikdo nespotřebuje, je jen drahá tabulka.

### Správcovství a správu určete dřív než nástroje

MDM selhává jako technologický projekt a uspívá jako projekt správy. Klíčovou rolí je [správce dat](https://en.wikipedia.org/wiki/Data_steward) (data steward), člověk odpovědný za kvalitu a pravidla konkrétní domény, který řeší nejednoznačné shody, ladí pravidla přežívání a rozhoduje, když se dva útvary neshodnou, co znamená „dodavatel“. Správci bývají lidé z byznysu s hlubokou doménovou znalostí, ne inženýři, a potřebují skutečnou pravomoc a vyhrazený čas, protože správcovství na zkrácený úvazek bez mandátu vytváří přesně ten drift, který mělo MDM zastavit.

Správce dat zasaďte do struktur správy z kapitoly 7.1: vlastníkem dat odpovědným za každou doménu, radou pro spory napříč doménami a jasnými pravidly, kdo smí vytvářet nebo slučovat kmenové záznamy. Rozhodnutí dokumentujte, protože pravidla párování zákazníka jsou institucionální znalost, která musí přežít fluktuaci. Nástroje slouží správě; koupit platformu MDM dřív, než jmenujete správce, je koupit motor bez řidiče.

## Kompromisy: výhody a nevýhody

| Styl MDM | Výhody | Nevýhody |
|---|---|---|
| Registr (jen index) | Levný, málo rizikový, zdroje nedotčené | Jen ke čtení; neopraví zdrojová data |
| Konsolidace (centrální kopie) | Rychle čisté záznamy pro analytiku | Zdroje zůstávají neuklizené; žádný zápis zpět |
| Koexistence (synchronizace zpět do zdrojů) | Zdroje se zlepšují; vyvážená kontrola | Víc integrace; konflikty synchronizace |
| Centralizovaný nebo transakční uzel | Nejsilnější konzistence a kontrola | Nejvyšší náklady; mění, kde se odehrává práce |
| Deterministické párování | Předvídatelné, vysvětlitelné, auditovatelné | Přehlédne překlepy, varianty a neuklizená data |
| Pravděpodobnostní párování | Zachytí reálnou variabilitu | Potřebuje ladění; při nedbalosti falešná sloučení |

Ústředním napětím v MDM je kontrola proti narušení. Styly, které dávají nejčistší a nejkonzistentnější data (koexistence a centralizované uzly), jsou právě ty, které nejvíc zasahují do toho, jak zdrojové systémy a jejich vlastníci pracují, a na tomto zásahu programy MDM váznou. Pragmatická cesta je získat důvěru málo rizikovým stylem a k silnější kontrole postupovat jen tam, kde je obchodní zdůvodnění jasné. Kompromis u párování je souběžný: deterministická pravidla jsou auditovatelná, ale křehká, pravděpodobnostní skórování je mocné, ale vyžaduje správcovství a toleranci k občasnému chybnému sloučení. Většina vyzrálých programů kombinuje obojí.

## Otázky k diskusi s týmem

1. **Které domény kmenových dat nám skutečně působí bolest a seřadili jsme je podle nákladů, místo abychom je brali všechny najednou?** Mnoho programů MDM se zhroutí pod vlastní ambicí, snaží se ovládnout každou entitu v podniku najednou a dva roky nic nedodají. Produktivním tahem je najít jednu nebo dvě domény, kde duplicity a konflikty stojí skutečné peníze nebo důvěru, obvykle zákazníka nebo produkt, a ty náklady vyčíslit: zbytečné zásilky, hodiny slaďování, chybná čísla tržeb, auditní zjištění. Přineste konkrétní příklady téže entity, která se v systémech objevuje několika způsoby, a nechte toto pořadí říct, kde začít, protože úzké a měřitelné vítězství buduje důvěryhodnost potřebnou k rozšíření.

2. **Kdo vlastní každou doménu kmenových dat a mají naši správci pravomoc a čas tu práci skutečně dělat?** Nástroje MDM bez zmocněného správcovství jsou auto bez řidiče a nejčastějším způsobem selhání je jmenovat správce na slajdu a nedat mu žádný skutečný mandát ani vyhrazené hodiny. Lidé, kteří řeší nejednoznačné shody a spory o to, „co se počítá jako zákazník“, potřebují doménovou odbornost, rozhodovací pravomoc a chráněný čas. Přineste organizační schéma a pro hlavní doménu se zeptejte, kdo přesně rozhoduje, když jsou dva záznamy týž člověk, a kdo rozhoduje, když se prodej a finance neshodnou. Neumíte-li toho člověka jmenovat a ukázat jeho vyhrazený čas, našli jste mezeru, která program potopí.

3. **Když sloučíme dva záznamy do zlatého, umíme rozhodnutí vysvětlit a vrátit a odkud pocházejí přeživší hodnoty?** Pravidla přežívání jsou obchodní logika, kterou většina týmů nikdy nezapsala, takže sloučení vznikají náhodou pořadí nahrání nebo výchozím nastavením nástroje, a chybné sloučení dvou skutečných zákazníků se bolestně rozplétá. Přineste skutečný sloučený záznam a každé přeživší pole vystopujte ke zdroji a pravidlu: proč tato adresa, proč toto jméno, proč toto telefonní číslo. Ověřte, že je každé sloučení zaznamenané a vratné a že prostřední pásmo nejistých shod jde k člověku, místo aby se slučovalo automaticky. Neumíte-li konkrétní zlatý záznam vysvětlit, vaši správci ho neobhájí před auditorem ani před poškozeným zákazníkem.

4. **Který architektonický styl MDM sedí každé doméně, kterou plánujeme ovládnout, a obhájíme tu volbu proti narušení, které vlastníkům zdrojových systémů způsobí?** Zvolený styl rozhoduje, jak moc můžete data čistit a jak moc zasahujete do týmů vlastnících zdroje, a volba podle módy nebo nabídky dodavatele místo podle reality kontroly a narušení je způsob, jak programy uvíznou v půli. Registr levně doloží hodnotu, ale zdroj nikdy neopraví; centralizovaný uzel dává nejsilnější konzistenci, ale přesouvá, kde se záznamy vytvářejí, což je organizační změna převlečená za technickou. Pro každou kandidátskou doménu přineste poctivé zhodnocení, kolik pravomoci nad vlastníky zdrojů skutečně držíte, jak čerstvé musejí být navazující kopie a co by zápis zpět rozbil v existujících pracovních postupech. V podnikovém a státním prostředí přidejte náklady migrace a řízení změny při přesunu systému záznamu, protože týmy, jejichž denní práce se přesouvá, se budou bránit uzlu, o němž s nimi nikdo nemluvil, a uvízlé zavádění koexistence je dražší než skromný registr, který se dodá.

5. **Jak ladíme prahy párování a shodli jsme se, jakou míru falešných sloučení a promeškaných shod v každé doméně sneseme?** Každý engine pravděpodobnostního párování směňuje falešná sloučení (spojení dvou skutečných entit) za promeškané shody (ponechání jedné entity rozdělené) a rovnováha je obchodní rozhodnutí, ne výchozí hodnota, kterou někdo nechal v nástroji. Nastavíte-li pásma automatického slučování a odmítání příliš široce, potichu poškodíte zlaté záznamy; nastavíte-li je příliš úzce, fronta lidské revize roste rychleji, než ji správci stíhají čistit. Přineste současné rozdělení jistoty, velikost a stáří revizní fronty a ukázky chyb obou druhů, aby místnost viděla skutečnou cenu každého směru. V doméně státní identity se důrazně přikloňte k promeškaným shodám a lidské revizi, protože chybné sloučení může odepřít dávku nebo odhalit údaje jednoho občana jinému a náklady takové chyby na odvolání a audit dalece převyšují náklady duplicity, kterou správce vyřeší příští týden.

6. **Jak se navazující systémy dozvědí, že se zlatý záznam změnil, a jak zastaralý smí každý být, než se rozhodnutí pokazí?** Dokonale vyřešený zlatý záznam, který nespotřebuje žádný systém, je drahá tabulka a mechanismus šíření, ať to jsou události změn, odběrové API nebo noční dávka, potichu určuje, jak aktuální je každé závislé rozhodnutí. Šíření řízené událostmi udržuje desítky spotřebitelů téměř v reálném čase, ale vyžaduje idempotentní spotřebitele a verzované události; noční synchronizace je jednodušší, ale nechává všechny o den pozadu, což pro marketingový seznam může stačit a pro kontrolu podvodu být nebezpečné. Přineste seznam spotřebitelských systémů, čerstvost, kterou každý skutečně potřebuje, a jak se spotřebitel, který dnes zmešká aktualizaci, zotaví. U velké nebo veřejné organizace jmenujte, kdo vlastní smlouvu o těchto událostech a jak odběratel zjistí ztracenou zprávu, protože změna entity, která tiše nedorazí k jednomu úřadu, znovu vytváří právě tu roztříštěnost, k jejímuž odstranění bylo MDM financováno.

## Pohled podle sektoru

**Startup.** S hrstkou inženýrů a bez volné rezervy platformu MDM nekupujte. Ovládněte jedinou entitu, která kazí vaše čísla, obvykle zákazníka zdvojeného mezi samoobsluhou a prodejem, pomocí párovací úlohy ve skladu, který už provozujete, a jednoho člověka, který týdně reviduje nejisté shody. Každé sloučení udržujte zaznamenané a vratné, aby špatné pravidlo stálo odpoledne, ne vztah se zákazníkem, a těžší nástroje přehodnoťte, až ruční revizní fronta přeroste jediného revizora.

**Malá firma.** Nemáte správce dat a rozpočet je úzký, proto to berte jako rozhodnutí koupit, ne stavět, a opřete se o standardy, které dostanete zdarma. Upřednostněte nástroje, které už deduplikují kontakty a mluví kódy zemí a měn ISO, před zakázkovým uzlem, který neudržíte, a vyberte jedinou doménu, obvykle zákazníky nebo produkty, kde vás duplicity stojí skutečné peníze. Odpovědnost přidělte jmenovanému vlastníkovi, byť je to zlomek týdne jednoho člověka, protože slovník, který se rozjíždí bez dohledu, je to, co potichu rozbíjí vaše zprávy.

**Podnik.** Napříč tuctem systémů ERP a CRM nahromaděných akvizicemi je prací správa portfolia: seřaďte domény podle nákladů jejich duplikace, ustavte v byznysu zmocněné správce dat a standardizujte pravidla přežívání a verzování referenčních dat, aby skupiny přestaly znovu řešit tentýž problém párování. Náklady integrace a trvalého správcovství rozpočtujte výslovně, zlaté záznamy šiřte jako verzované události, aby se zdroje časem zlepšovaly, a MDM řiďte jako měřený program s mírami duplicit a metrikami revizní fronty, ne jako jednorázový úklid.

**Státní správa.** Pravidla zadávání zakázek, přísné právo sdílení dat a veřejná odpovědnost utvářejí každou volbu. Entitu osoby klíčujte na řízený národní identifikátor, referenční data verzujte podle data platnosti, aby historické záznamy zůstaly správné, a řešení identit udělejte záměrně konzervativní: nejisté shody jdou ke školeným správcům, nikdy do automatického slučování, protože chybné sloučení může odepřít dávku nebo prozradit údaje jednoho občana jinému. Každou shodu zaznamenávejte pro audit a odvolání, od dodavatelů vyžadujte přenositelnost dat a zveřejněnou logiku párování a celou schopnost držte uvnitř standardů interoperability, k nimž se veřejný sektor už zavázal.

## Příklady

**Startup.** Rychle rostoucí softwarová firma prodává samoobslužnou registrací i prodejním týmem a oba kanály vytvoří téhož zákazníka dvakrát pod mírně odlišnými názvy. Tržby na účet vypadají špatně a prodejní tým stále volá současným uživatelům. Místo koupě těžké platformy začnou lehkým registrem: párovací úlohou v datovém skladu, která propojuje záznamy podle e-mailové domény a normalizovaného názvu firmy, s jedním správcem na zkrácený úvazek, který týdně reviduje nejisté shody. Stojí to málo, opraví to chybu ve výkaznictví a doloží to hodnotu, která ospravedlní další investice, jak rostou.

**Podnik.** Globální výrobce rostl akvizicemi a provozuje tucet systémů ERP a CRM, každý s vlastními záznamy dodavatelů, takže týž dodavatel se objevuje patnácti způsoby a firma nemůže vyjednávat jako jeden kupující ani vidět skutečné výdaje. Postaví uzel MDM ve stylu koexistence pro domény dodavatelů a produktů s deterministickým párováním na daňových a registračních číslech plus pravděpodobnostním skórováním na názvech a adresách. Jmenovaní správci v nákupu ladí pravidla přežívání a zpracovávají revizní frontu a zlaté záznamy se zveřejňují jako události změn, které tečou zpět do každého ERP, takže vyčištěná data zlepšují zdroje. Konsolidovaný přehled o výdajích odemkne lepší smluvní podmínky a daň za slaďování, která každé čtvrtletí stravovala finance, prudce klesne.

**Státní správa.** Národní vláda chce, aby úřady zacházely s občanem jako s jedním člověkem, ne s cizincem u každé přepážky, a přitom respektovaly přísná právní omezení sdílení dat. Postaví centralizovaný uzel kmenových dat pro entitu osoby, klíčovaný na řízený národní identifikátor, s referenčními daty verzovanými podle data platnosti, aby historické záznamy zůstaly správné. Řešení identit je záměrně konzervativní: nejisté shody jdou ke školeným správcům, ne do automatického slučování, protože chybné sloučení by mohlo někomu odepřít dávku nebo odhalit jeho údaje, a každá shoda se zaznamenává pro audit a odvolání. Odměnou je méně zdvojených záznamů, méně podvodů z rozštěpených identit a občan, který nemusí u každých dveří dokazovat, kdo je, v rámci standardů interoperability z kapitoly 3.8.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost MDM pochází z odstranění daně, kterou většina organizací platí, aniž by ji pojmenovala. Duplicitní a konfliktní záznamy stojí peníze zjevnými způsoby (marketing téže osobě pětkrát, chyby v dopravě kvůli zastaralým adresám, promeškané množstevní slevy) i méně zjevnými (analytici slaďující počty, vedení rozhodující podle potichu chybných čísel, auditoři účtující hodiny za rozplétání, který záznam je pravý). Konsolidovaný pohled na dodavatele často zaplatí celý program jen lepšími smluvními podmínkami.

Celkové náklady vlastnictví mají tři části: platformu nebo stavbu, integraci ke zdrojům a spotřebitelům a, v čase největší, průběžné správcovství. Náklady integrace se snadno podcení, protože právě připojení tuctu stárnoucích zdrojových systémů je místem, kde programy MDM krvácí harmonogram i rozpočet, a na náklady správcovství se snadno zapomíná, protože jsou trvalým provozním výdajem, ne jednorázovou stavbou. Argument vedení postavte tak, že MDM navážete na čísla, která už sledují: přesnost tržeb, účinnost marketingu, úspory v nákupu, náklady auditu a regulatorní riziko, pak začněte úzce a nechte měřené vítězství v jedné velmi bolestivé doméně financovat rozšíření.

## Antivzory a úskalí

- **Rozsah „vařit oceán“:** ovládnout všechny domény najednou, roky nic nedodat a přijít o sponzorství před prvním vítězstvím.
- **Nástroje před správou:** koupit platformu MDM dřív, než jsou jmenováni správci a vlastníci, takže motor nemá řidiče.
- **Správci na zkrácený úvazek bez pravomoci:** přidělit správcovství na slajdu bez skutečného mandátu a chráněného času.
- **Tiché přežívání:** slučovat záznamy podle výchozího nastavení nástroje nebo pořadí nahrání, bez psaných pravidel a bez možnosti zlatý záznam vysvětlit.
- **Nevratná sloučení:** automaticky slučovat nejisté shody bez možnosti vrácení, takže chybné spojení dvou skutečných entit se stane trvalou škodou.
- **Referenční data přepisovaná na místě:** upravovat číselníky bez verzování a rozbít každou historickou zprávu správnou pod starými kódy.
- **Zlaté záznamy, které nikdo nespotřebovává:** postavit čistý uzel, který neodebírá žádný navazující systém, takže čistá data nikdy nedorazí k rozhodnutím.
- **Znovuvynalézání standardních kódů:** razit vlastní seznamy zemí nebo měn, když existují standardy ISO, a bezdůvodně ztratit interoperabilitu.

## Model zralosti

- **Úroveň 1, Zahájení:** Kmenová a referenční data nejsou řízená. Táž entita existuje mnohokrát bez autoritativní verze, číselníky se rozcházejí, párování je ruční a reaktivní a problém nikdo nevlastní, takže počty jádrových entit se neshodují a nikdo neumí říct, který je správný.
- **Úroveň 2, Rozvoj:** Klíčové domény jsou rozpoznány a někdo je deduplikuje, často ve skladu pro výkaznictví. Existuje základní deterministické párování, referenční seznamy se sbírají a několik lidí působí jako neformální správci, ale praxe se liší tým od týmu, zdroje zůstávají neuklizené a pravidla žijí v hlavách lidí, ne na papíře.
- **Úroveň 3, Standardizace:** MDM je řízený program uplatňovaný konzistentně v celé organizaci. Kmenové domény mají jmenované vlastníky a zmocněné správce, pravidla párování a přežívání jsou zdokumentovaná a vynucovaná, zlaté záznamy se vytvářejí a šíří spotřebitelům a referenční data se verzují a zveřejňují s daty platnosti jako API.
- **Úroveň 4, Řízení:** Program se měří a řídí proti základním hodnotám. Míry duplicit, rozdělení jistoty shod, míry falešných sloučení a promeškaných shod, úplnost klíčových polí a velikost a stáří revizní fronty se sledují jako metriky; prahy se ladí podle těchto čísel, ne podle pocitu; a hodnota MDM (přesnost tržeb, úspory v nákupu, náklady revize) se vyčísluje a pravidelně hlásí vlastníkům.
- **Úroveň 5, Orchestrace:** Zlaté záznamy tečou jako verzované události téměř v reálném čase, krmí sémantickou vrstvu a věří se jim v celé organizaci. Párování se průběžně zlepšuje podle měřených výsledků, ovládání se rozšiřuje na nové domény jako opakovatelná schopnost a MDM je integrované se správou a plánováním rizik, takže se program přizpůsobuje, jak se posouvají zdroje, standardy a krajina entit.

## Náměty k diskusi

1. Neshodnou-li se dva vaše systémy, kolik máte zákazníků, který má pravdu a jak byste to doložili?
2. Která doména kmenových dat by přinesla největší měřitelné vítězství, kdybyste ji ovládli jako první, a jakou má to vítězství cenu?
3. Kde by vám dnes pomohlo pravděpodobnostní párování a jste smíření s občasným chybným sloučením, které z něj plyne?
4. Jak verzujete referenční data a co se rozbije v historických zprávách, když kód změní význam?
5. Kdo je jmenovaný správce vaší nejdůležitější entity a má pravomoc a čas tu práci skutečně dělat?
6. Když se zlatý záznam změní, jak se to navazující systémy dozvědí a jak zastaralé smějí být, než to začne bolet?

## Hlavní poznatky

- Data roztřiďte na kmenová, referenční a transakční; do párování a správy investujte tam, kde duplikace stojí nejvíc.
- Pro každou reálnou entitu vytvářejte jeden zlatý záznam, sestavený výslovnými, vratnými a zaznamenanými pravidly přežívání.
- Architektonický styl MDM (registr, konsolidace, koexistence nebo centralizovaný uzel) volte podle chuti na kontrolu a narušení.
- S referenčními daty zacházejte jako s verzovaným sdíleným slovníkem, upřednostňujte uznávané standardy a číselníky nikdy nepřepisujte na místě.
- MDM uspívá díky správě a správcovství, ne nástrojům; zlaté záznamy šiřte jako události a program měřte podle zlepšených rozhodnutí.

## Reference a další četba

- David Loshin, *Master Data Management*
- Alex Berson and Larry Dubov, *Master Data Management and Data Governance*
- Dan Power, *The Definitive Guide to Master Data Management*
- John Talburt, *Entity Resolution and Information Quality*
- Peter Christen, *Data Matching: Concepts and Techniques for Record Linkage, Entity Resolution, and Duplicate Detection*
- Ivan P. Fellegi and Alan B. Sunter, "A Theory for Record Linkage," *Journal of the American Statistical Association*
- DAMA International, *DAMA-DMBOK: Data Management Body of Knowledge*
- Ralph Kimball and Margy Ross, *The Data Warehouse Toolkit*
