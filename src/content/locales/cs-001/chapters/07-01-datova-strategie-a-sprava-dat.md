# 7.1 Datová strategie a správa dat

## Přehled a motivace

Datová strategie je váš záměrný plán, jak zacházet s daty jako s aktivem: jak se vytvářejí, popisují, vlastní, chrání, sdílejí a spotřebovávají, aby vytvářela hodnotu. [Správa dat (data governance)](https://en.wikipedia.org/wiki/Data_governance) je operační systém, díky němuž se strategie stává skutečností: role, politiky, standardy a kontroly, které udržují data v čase důvěryhodná a v souladu. V malých týmech jsou tyto starosti často implicitní a nosí je v hlavě pár inženýrů. V měřítku velkých vývojářských organizací, podniků a státních úřadů se tato neformálnost rozpadá. Stovky týmů vytvářejí tisíce tabulek. Desítky systémů si nárokují, že drží „skutečný“ záznam o zákazníkovi. A nikdo neumí s jistotou říci, které číslo v prezentaci pro představenstvo nebo ve veřejné zprávě je správné.

U velkých týmů není cena špatné správy dat abstraktní. Regulátoři očekávají prokazatelnou dohledatelnost a kontrolu nad osobními, finančními a zdravotními daty podle režimů jako [GDPR](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation) (obecné nařízení EU o ochraně osobních údajů), [HIPAA](https://en.wikipedia.org/wiki/Health_Insurance_Portability_and_Accountability_Act) (americký zákon o přenositelnosti a odpovědnosti zdravotního pojištění) a odvětvových pravidel. Podniky čelí přímé finanční expozici kvůli chybně vykázaným metrikám, neúspěšným auditům a zdvojeným datovým platformám. Státní úřady nesou další povinnosti kolem uchovávání záznamů, přístupu podle zákonů o svobodném přístupu k informacím, veřejné odpovědnosti a rovného zacházení s občany. Ve všech těchto prostředích jsou data, kterým nelze věřit, horší než žádná data, protože vedou k sebejistým, ale chybným rozhodnutím.

Myšlenka, která v měřítku žene pokrok, je prostá: zacházejte s daty jako s produktem. Místo aby data byla výfukovými zplodinami aplikací, každá důležitá datová sada má vlastníka, zdokumentované rozhraní, záruky kvality a spotřebitele, se kterými se jedná jako se zákazníky. Tato kapitola pokrývá tento produktový přístup spolu s klasickými disciplínami správy: stewardshipem, katalogizací, [správou kmenových dat](https://en.wikipedia.org/wiki/Master_data_management) a kvalitou. Pokrývá také organizační volby, které určují, který model vašemu týmu sedí: [data mesh](https://en.wikipedia.org/wiki/Data_mesh) (decentralizovaná data ve vlastnictví domén publikovaná jako produkty), datový lakehouse (správa a řízení ve stylu datového skladu vrstvené nad pružným [datovým jezerem](https://en.wikipedia.org/wiki/Data_lake)) a [datový sklad](https://en.wikipedia.org/wiki/Data_warehouse) (řízené centrální úložiště modelovaných dat připravených k dotazování).

*Viz také:* kapitola 4.5 (soukromí a ochrana dat), kapitola 7.2 (datové inženýrství) a kapitola 4.6 (soulad a správa).

## Klíčové zásady

- Data jsou trvalé aktivum s vlastníky, ne jednorázový vedlejší produkt aplikací.
- Každá důležitá datová sada má jmenovaného odpovědného vlastníka a zdokumentovaný kontrakt.
- Správa umožňuje důvěryhodné využití; není to byrokratická brána, která jen říká ne.
- Pro každou kritickou obchodní entitu má existovat jediný autoritativní zdroj.
- Kvalita, soukromí a dohledatelnost se navrhují dovnitř, ne dodatečně kontrolují.
- Spotřebitelé dat jsou zákazníci, jejichž potřeby utvářejí produkt.
- Politiky se všude, kde to jde, kódují a vynucují automaticky, neponechávají se dobré vůli.
- Federované vlastnictví se s růstem organizace škáluje lépe než jediný centrální tým.

## Doporučení

### Zacházejte s daty jako s produktem

Každé významné datové sadě dejte produktového vlastníka, který odpovídá za její způsobilost k použití. Datový produkt má název, zdokumentované schéma, popis významu a původu, definovanou kadenci obnovy a zveřejněná očekávání kvality. Spotřebitelé ho musejí umět najít, pochopit a spolehnout se na něj, aniž by producentskému týmu položili jedinou otázku. Uplatňujte stejnou disciplínu jako u softwarových API: verzování, oznámení o ukončení, záznamy změn a zpětnou kompatibilitu.

### Zaveďte datové kontrakty a SLA

Datový kontrakt je výslovná, strojově kontrolovatelná dohoda mezi producentem a jeho spotřebiteli. Pokrývá schéma, sémantiku, čerstvost, objem a povolené změny. Kontrakty vynucujte v pipeline, aby lámavá změna proti proudu selhala rychle u zdroje, místo aby o týdny později potichu poškodila navazující zprávy. Kontrakty spárujte s dohodami a cíli úrovně služeb. Například „dimenze zákazníků obnovená do 06:00 denně, 99,5 % dní, s méně než 0,1 % prázdných obchodních klíčů.“ Zveřejněte je a při porušení upozorňujte.

### Vybudujte stewardship a provozní model správy

Odpovědnost držte odděleně od provádění. Vlastníci dat (často obchodní lídři) odpovídají za doménu. Datoví stewardi (odborníci na věc) udržují definice, řeší problémy kvality a schvalují přístupy. Lehká rada pro správu dat stanovuje průřezové standardy a rozhoduje spory. Model držte federovaný: centrální podpůrný tým poskytuje nástroje, standardy a koučink, zatímco doménové týmy vlastní svá data. Tím se vyhnete jak úzkému hrdlu plné centralizace, tak chaosu bez jakékoli správy.

### Investujte do datového katalogu a dohledatelnosti

Prohledávatelný katalog je vstupní branou do vaší datové krajiny. Měl by obsahovat obchodní glosáře, technická schémata, vlastnictví, klasifikace citlivosti, skóre kvality a dohledatelnost od konce do konce od zdrojového systému přes transformace po dashboardy. Sběr metadat automatizujte místo spoléhání na ruční dokumentaci, která rychle hnije. Dohledatelnost je zásadní pro analýzu dopadů, reakci na incidenty, audit a regulační žádosti, například o přístup subjektu údajů a o výmaz.

### Správa kmenových dat a jediný zdroj pravdy

U klíčových entit (zákazník, občan, produkt, dodavatel, zaměstnanec) používejte správu kmenových dat ke sladění duplicit a protichůdných záznamů do jednoho zlatého záznamu. Architekturu (registr, konsolidace, koexistence, nebo centralizovaná) volte podle toho, jak autoritativní musí být centrum. Pravidla párování a přežití (survivorship) definujte výslovně a udělejte je auditovatelnými. [Jediný zdroj pravdy](https://en.wikipedia.org/wiki/Single_source_of_truth) brání klasickému selhání, kdy finance, prodej a provoz vykazují každý jiné tržby.

### Měřte kvalitu dat napříč dimenzemi

Kvalitu řiďte po pojmenovaných dimenzích: přesnost, úplnost, konzistence, včasnost, platnost a jedinečnost. Pipelines instrumentujte automatickými testy a průběžnou datovou observabilitou (kontroly čerstvosti, objemu, driftu schématu a rozdělení), abyste anomálie zachytili dřív, než zasáhnou spotřebitele. S datovými incidenty zacházejte jako s produkčními výpadky: detekce, třídění, analýza kořenové příčiny a postmortem.

### Klasifikujte, chraňte a řiďte přístup

Data klasifikujte podle citlivosti a kontroly uplatňujte úměrně: šifrování, maskování, tokenizace, zabezpečení na úrovni řádků a sloupců a přístup s nejmenšími oprávněními pravidelně revidovaný. Udržujte harmonogram uchovávání a mazání, který splní požadavky minimalizace i zákony o uchovávání záznamů. Ve státním prostředí slaďte povinnosti transparentnosti s ochranou soukromí záměrně, ne případ od případu.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody | Nejlépe sedí |
|---|---|---|---|
| Centralizovaný tým správy | Konzistentní standardy, jasná odpovědnost | Úzké hrdlo, odtržený od domén | Malé nebo silně regulované organizace |
| Federovaná správa | Škáluje se, doménová odbornost, vlastnictví | Vyžaduje silné nástroje a kulturu | Velké podniky s mnoha doménami |
| Datový sklad | Vyzrálý, řízený, výkonné SQL | Rigidní, drahý pro nestrukturovaná data | Stabilní zátěže s těžištěm v BI |
| Datový lakehouse | Pružný, sjednocený, zvládá všechny typy dat | Mladší nástroje, nároky na správu | Smíšená analytika a strojové učení |
| Data mesh | Vlastnictví domén, škáluje se organizačně | Vysoká laťka vyzrálosti, náklady koordinace | Velmi velké, decentralizované organizace |

Správa vždy vyměňuje rychlost za důvěru. Lehká správa dovolí týmům pohybovat se rychle, dokud audit, únik nebo trapné chybné vykázání nevynutí drahé zúčtování. Těžká správa chrání důvěru, ale může udusit experimentování a vytlačit týmy ke stínovým systémům. Trvanlivou odpovědí je zakódovat správu jako automatizované samoobslužné mantinely, aby cesta v souladu byla zároveň ta snadná. Architektonicky sklady upřednostňují řízenou jednoduchost, mesh organizační měřítko a lakehouse rozděluje rozdíl. Správná volba se řídí mnohem víc strukturou vaší organizace než jakýmkoli technickým benchmarkem.

## Otázky k diskusi s týmem

1. **Která datová architektura (sklad, lakehouse, nebo mesh) skutečně sedí k tomu, jak je vaše organizace uspořádána, a jste upřímní ohledně laťky vyzrálosti, kterou každá vyžaduje?** Tabulka kompromisů ukazuje, že tato volba se řídí strukturou organizace, ne benchmarky: sklad odměňuje stabilní zátěže s těžištěm v BI, lakehouse zvládá smíšenou analytiku a strojové učení a mesh se škáluje napříč mnoha autonomními doménami, ale vyžaduje vysokou vyzrálost a silné nástroje. U velkého podniku nebo státního úřadu s desítkami domén vede skok na mesh dřív, než máte samoobslužné platformy a kulturu správy, k chaosu převlečenému za decentralizaci. Přineste konkrétní signály: kolik domén vytváří data, zda jsou centrální týmy už úzkým hrdlem a zda mají doménové týmy schopnosti a motivaci produkty vlastnit. Chybějí-li vám dnes federované nástroje, poctivou odpovědí může být řízený sklad nebo lakehouse teď a mesh později. Zvolte model, který vaši lidé skutečně zvládnou provozovat, a pak investujte do vyzrálosti, kterou potřebuje další model.

2. **Umíte dnes vyřídit žádost o výmaz od konce do konce a prokazuje vaše dohledatelnost, kam každá kopie osobního záznamu putovala?** Podle GDPR a podobných režimů je žádost subjektu údajů o výmaz nebo přístup zákonnou povinností s tvrdými lhůtami a široké kopírování dat bez dohledatelnosti ji znemožňuje splnit. Velké týmy běžně rozvětvují data do datových tržišť, extraktů, cache a tabulek, takže skutečnou otázkou je, zda umíte vystopovat a dosáhnout na každou kopii, ne zda umíte smazat originál. Přineste důkaz: vyberte jednoho skutečného zákazníka nebo občana a zkuste vyjmenovat každé místo, kde jeho data žijí. Pokud to neumíte, je ta mezera zároveň rizikem nesouladu i problémem poloměru dopadu úniku. Odpověď by měla pohánět investici do automatizované dohledatelnosti a přísnějších kontrol nad neřízeným kopírováním, protože cesta v souladu se musí postavit dřív, než žádost dorazí.

3. **Je vaše správa snadná cesta, nebo brána, kterou lidé obcházejí, a kde jsou stínové systémy, které to dokazují?** Trvanlivou odpovědí této kapitoly je zakódovat správu jako automatizované samoobslužné mantinely, aby cesta v souladu byla zároveň ta nejrychlejší, protože těžká ruční správa tlačí týmy ke stínovým tabulkám a neřízeným kopiím. Pro podniky a úřady jsou stínové systémy místem, kde se rodí úniky, chybná čísla a neúspěšné audity, právě proto, že je nikdo nesleduje. Přineste konkrétní inventář: které týmy si drží vlastní kopie, které zprávy obcházejí katalog a kde lidé říkají, že oficiální proces je příliš pomalý. Každý stínový systém je signálem, že řízená cesta stojí víc než obchvat. Odstraňte tření místo vydávání další politiky, aby používání certifikovaných dat a kontraktů bylo skutečně snazší než jejich obcházení.

4. **Která kritická obchodní entita nejvíc potřebuje jediný autoritativní zdroj a kdo jmenovitě dnes odpovídá za její zlatý záznam?** Správa kmenových dat existuje, aby zabránila tomu, že finance, prodej a provoz vykážou každý jiného zákazníka nebo jiné tržby, a v měřítku mění absence jednoho autoritativního zdroje každé číslo napříč doménami v hádku. Soupeřícími hledisky jsou míra autoritativnosti centra (registr, konsolidace, koexistence nebo plná centralizace) a to, kolik logiky párování a přežití jste ochotni postavit a auditovat, protože těžší centrum stojí víc, ale vyřeší víc konfliktů. Přineste entity, které se objevují v nejvíce zprávách (zákazník, občan, produkt, dodavatel, zaměstnanec), počet systémů, které si u každé nárokují skutečný záznam, a pravidla párování, která dnes používáte, pokud nějaká. U banky nebo národního úřadu jmenujte odpovědného vlastníka a pravidla přežití výslovně, protože regulátor sledující číslo z veřejné zprávy zpět ke zdroji se zeptá, kdo rozhodl, který duplikát vyhrál, a „nikdo“ není odpověď, která přežije audit.

5. **Jak víte, že je kritická datová sada způsobilá k použití, dřív než spotřebitel zjistí, že je rozbitá?** V nezralých krajinách kvalitu najde analytik, jemuž se rozbije dashboard, nebo vedoucí, jemuž je v představenstvu špatně číslo, což je nejdražší možný bod detekce. Napětí je mezi náklady na instrumentaci kvality (testy, kontroly čerstvosti a objemu, sledování rozdělení a driftu schématu napříč pojmenovanými dimenzemi jako přesnost, úplnost a platnost) a náklady incidentů, kterým zabráníte, a týmy běžně podinvestovávají, protože selhání zůstávají neviditelná, dokud se nezmění v katastrofu. Přineste poslední tři datové incidenty, způsob jejich odhalení a jak dlouho běžely, než si jich někdo všiml, plus SLA kvality, které dnes skutečně zveřejňujete a upozorňujete na ně. U podnikového a státního reportingu navažte každý kritický datový produkt na výslovné prahy kvality a porušení berte jako produkční výpadek s tříděním a postmortem, protože chybné číslo v regulačním podání nebo veřejné statistice nese právní a reputační náklady, které zastíní účet za monitorování.

6. **Je vaše správa skutečně federovaná s vlastnictvím domén, nebo je to centrální tým odpovídající za data, kterým nerozumí?** Kapitola tvrdí, že federované vlastnictví s centrální podporou se škáluje tam, kde čistá centralizace vytváří hrdlo a čistá decentralizace sklouzává do chaosu, přesto mnoho organizací federaci jen tvrdí, zatímco malý centrální tým zůstává nominálně odpovědný za tisíce tabulek, o jejichž doméně nic neví. Protichůdný tah je skutečný: centrální týmy dávají konzistenci a jediný bod zodpovědnosti, zatímco vlastnictví domén dává odbornost a odpovědnost, ale vyžaduje, aby obchodní vlastníci přijali odpovědnost, kterou možná nechtějí. Přineste poctivou mapu toho, kdo odpovídá a kdo skutečně udržuje definice a řeší problémy kvality u hlavních domén, a zda mají stewardi pravomoc a čas, které role vyžaduje. Ve velkém podniku nebo úřadu ověřte, že vlastnictví leží u lidí, kteří mají doménové znalosti i mandát říci ne, protože správa přidělená centrálnímu týmu bez pravomoci vytváří politiky, které nikdo nedodržuje, a radu, která nic nerozhodne.

## Pohled podle sektoru

**Startup.** Rychlost a přežití mají přednost před procesem. Pro každou klíčovou datovou sadu jmenujte jednoho vlastníka, z jednoho úložiště udělejte jediný zdroj pravdy pro entity jako „aktivní zákazník“ a katalogy, rady i mesh úplně vynechejte. Jednostránkový kontrakt na hrstku kritických tabulek (schéma, čas obnovy, jediné očekávání kvality) ukončí za odpoledne spor o to, „čí číslo je správné“. Opřete se o správu už zabudovanou ve vašem skladu místo obsazování funkce, kterou si nemůžete dovolit.

**Malá firma.** Bez specialisty na data a s napjatým rozpočtem berte správu jako datovou hygienu, ne jako platformní projekt: vězte, jaká osobní data držíte, kde leží a kdo se jich smí dotýkat. Upřednostňujte spravovaný sklad nebo BI nástroj, který poskytuje dohledatelnost, řízení přístupu a uchovávání rovnou, abyste správu koupili zabudovanou v nástrojích, které už provozujete, místo abyste ji stavěli. Vlastní pipeline si nechte pro jedinou datovou sadu, která opravdu pohání byznys.

**Podnik.** V měřítku napříč mnoha týmy jde o federované vlastnictví s centrální podporou: sdílený katalog s automatizovanou dohledatelností, vynucované datové kontrakty, kmenová data klíčových entit a SLA kvality měřené proti základním hodnotám. Správu zakódujte jako samoobslužné mantinely, aby cesta v souladu byla i ta rychlá, a data řiďte jako portfolio produktů se jmenovanými vlastníky. Tak auditoři dokážou vystopovat jakékoli číslo ze zprávy ke zdroji a skupiny přestanou vymýšlet tytéž pipelines a definice.

**Státní správa.** Pravidla zakázek, transparentnost a veřejná odpovědnost utvářejí každou volbu. Zveřejňované ukazatele berte jako datové produkty se zdokumentovanou metodikou, verzovanými vydáními a branami kvality a povinnosti svobodného přístupu k informacím a otevřených dat slaďujte se soukromím a minimalizací záměrně, ne případ od případu. Ve smlouvách s dodavateli požadujte přenositelnost dat a zveřejnění dohledatelnosti, abyste se vyhnuli uzamčení, udržujte obhajitelný harmonogram uchovávání a mazání a sdílené definice nechte držet radu stewardů, aby „domácnost“ nebo „nezaměstnanost“ znamenala ve všech útvarech totéž.

## Příklady

**Startup.** SaaS firma ve fázi seed zjistila, že její fakturační tabulka, prodejní nástroj a produktová databáze vykazují každá jiný počet zákazníků a nikdo neuměl říci, který je pro investorskou zprávu správný. Čtyřčlenný tým jmenoval pro každou klíčovou datovou sadu jednoho vlastníka, ze skladu udělal jediný zdroj pro „aktivního zákazníka“ a napsal jednostránkový kontrakt popisující schéma a čas denní obnovy. Zabralo to odpoledne a ukončilo to týdenní hádku o to, čímu číslu věřit.

**Podnik.** Nadnárodní banka sjednotila desítky protichůdných záznamů o zákaznících napříč divizemi drobného bankovnictví, úvěrů a správy majetku do centra správy kmenových dat s pravidly přežití a zlatým záznamem. Každá doména publikovala datové produkty s kontrakty a SLA čerstvosti, vystavené v centrálním katalogu s dohledatelností. Doba regulačního výkaznictví prudce klesla, protože auditoři nyní dokázali vystopovat jakékoli číslo ze zprávy ke zdroji. Banka také vyřadila několik nadbytečných výkaznických platforem.

**Státní správa.** Národní statistický úřad zachází se zveřejňovanými ukazateli jako s datovými produkty se zdokumentovanou metodikou, verzovanými vydáními a přísnými branami kvality. Rada stewardů slaďuje definice napříč útvary, takže „nezaměstnanost“ nebo „domácnost“ znamená všude totéž. Klasifikace a řízený přístup chrání důvěrnost respondentů a veřejný katalog podporuje transparentnost a povinnosti svobodného přístupu k informacím.

## Obchodní zdůvodnění: motivace, ROI a TCO

Motivací správy dat je zhruba stejným dílem snižování rizika a vytváření hodnoty. Na straně rizik zahrnují zamezené náklady regulační pokuty, odpovědnost za úniky, neúspěšné audity a reputační škody ze zveřejnění chybných čísel. Na straně hodnoty důvěryhodná a dohledatelná data urychlují každou navazující analytiku i strojové učení, omezují zdvojené pipelines a zkracují cestu od otázky k odpovědi.

Náklady na přijetí jsou skutečné: nástroje katalogu a kvality, čas stewardů a vlastníků a organizační změna, která vlastnictví udrží. Zvažte TCO (celkové náklady vlastnictví) proti ceně nepřijetí, která je obvykle větší, jen skrytá. Neměřená se projevuje tak, že analytici tráví většinu času hledáním a čištěním dat, týmy staví tytéž pipelines znovu a vedoucí rozhodují podle čísel, která nikdo neobhájí. Vedení přesvědčujte jeho jazykem: správa mění data ze závazku s neohraničeným rizikem v aktivum se skládajícími se výnosy a je předpokladem důvěryhodné AI. Začněte tam, kde je bolest a regulační expozice nejvyšší, abyste hodnotu ukázali rychle.

## Antivzory a úskalí

- Správa komisemi bez automatizace, vytvářející politiky, které nikdo nedodržuje.
- Katalogizace všeho najednou místo datových sad, na kterých skutečně záleží.
- Projekty kmenových dat, které chtějí všechno najednou a zlatý záznam nikdy nedodají.
- Zacházení s [kvalitou dat](https://en.wikipedia.org/wiki/Data_quality) jako s jednorázovým úklidem místo průběžné observability.
- Vlastnictví přidělené centrálnímu týmu bez doménových znalostí či pravomoci.
- Kontrakty zdokumentované na wiki, ale nevynucené v pipelines.
- Široké kopírování dat bez dohledatelnosti, které znemožňuje vyřídit žádosti o výmaz.
- Koupit nástroj a nazvat to strategií; nástroje bez provozního modelu selhávají.

## Model zralosti

1. Zahájení: Data jsou nezdokumentovaná a bez vlastníků, zacházení je ad hoc a reaktivní. Definice si mezi týmy odporují. Kvalitu objevují spotřebitelé, když se zprávy rozbijí. Neexistuje katalog ani dohledatelnost.
2. Rozvoj: Objevují se základní postupy, ale jsou mezi týmy nekonzistentní. Některé datové sady mají vlastníky a dokumentaci a existuje částečný katalog. Kontroly kvality jsou ruční a reaktivní. Politika správy je sepsaná, ale vynucuje se slabě a nerovnoměrně.
3. Standardizace: Vlastnictví, kontrakty a SLA jsou zdokumentované a vynucované v celé organizaci. Kritické datové produkty mají jmenované vlastníky; katalog s automatizovanou dohledatelností pokrývá klíčové domény; pro klíčové entity existují kmenová data; správa je federovaná s centrální podporou a uplatňuje se konzistentně, ne tým od týmu.
4. Řízení: Krajina se měří a řídí proti základním hodnotám. Dimenze kvality (přesnost, úplnost, včasnost, platnost, jedinečnost) se sledují proti zveřejněným cílům SLA; míry porušení kontraktů, pokrytí dohledatelnosti a katalogu, čerstvost a doba vyřízení žádosti o výmaz se vykazují na dashboardech; observabilita upozorňuje na drift schématu a anomálie objemu; incidenty procházejí tříděním, analýzou kořenové příčiny a postmortem; rozhodnutí o přístupu a pokračovat či ne stojí na metrikách proti základním hodnotám, ne na názorech.
5. Orchestrace: Správa se průběžně zlepšuje a integruje napříč organizací. Data jako produkt jsou napříč doménami normou; kontrakty se vynucují automaticky a lámavé změny selhávají rychle; samoobslužné mantinely kódují politiky; kvalita a dohledatelnost krmí proaktivní řízení rizik; definicím se důvěřuje v celém podniku a podporují regulované výkaznictví i AI. Organizace běžně přeskupuje vlastnictví, vyřazuje nadbytečné platformy a přizpůsobuje správu, jak se posouvá byznys a regulace.

## Náměty k diskusi

- Která z vašich obchodních entit nejnaléhavěji potřebuje jediný zdroj pravdy a proč je dnes roztříštěná?
- Kde by vynucované datové kontrakty zabránily nedávnému incidentu?
- Je vaše organizace uspořádaná pro federované vlastnictví, nebo by teď lépe seděla centralizace?
- Jak slaďujete státní povinnosti transparentnosti se soukromím a minimalizací?
- Jaké procento času analytiků připadá na hledání a čištění dat a jakou cenu by mělo jeho zpolovičení?
- Kdo jmenovitě odpovídá za vaši nejdůležitější datovou sadu a ví o tom?

## Hlavní poznatky

- Zacházejte s daty jako s produktem s vlastníky, kontrakty a SLA, ne jako s výfukem aplikací.
- Federovaná správa s centrální podporou se škáluje lépe než čistá centralizace.
- Katalog s automatizovanou dohledatelností je vstupní branou do důvěryhodné datové krajiny.
- Pomocí správy kmenových dat zaveďte jediný zdroj pravdy pro klíčové entity.
- Kvalitu řiďte průběžně po pojmenovaných dimenzích s observabilitou a reakcí na incidenty.
- Správu zakódujte jako automatizované mantinely, aby cesta v souladu byla snadná.
- Sklad, lakehouse nebo mesh volte podle organizace, ne podle humbuku.

## Reference a další četba

- DAMA International, "DAMA-DMBOK: Data Management Body of Knowledge."
- Zhamak Dehghani, "Data Mesh: Delivering Data-Driven Value at Scale."
- Ralph Kimball and Margy Ross, "The Data Warehouse Toolkit."
- Piethein Strengholt, "Data Management at Scale."
- David Loshin, "Master Data Management."
- Chad Sanderson and colleagues, writings on data contracts.
- ISO/IEC 38505, "Governance of data."
- ISO 8000, "Data quality" standard series.
