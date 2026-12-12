# 10.4 Udržování velkých a dlouhověkých systémů

## Přehled a motivace

Většina textů o softwarovém inženýrství pojednává o stavění nových věcí. Většina důležitého softwaru na světě je však stará, velká a stále běží: daňové systémy, výplaty dávek, řízení letového provozu, jádrové bankovnictví, průmyslové řízení a infrastruktura každodenního života. Tyto systémy běžně fungují deset, dvacet nebo třicet let. To je mnohem déle než působení kohokoli, kdo je postavil, a často déle, než vydržely firmy a jazyky, které je vytvořily. Udržovat takové systémy znamená zachovat je spolehlivé, bezpečné, pochopené a schopné změny napříč desetiletími a generacemi lidí. Je to jedna z nejtěžších a nejméně okázalých disciplín v oboru a velké podniky a státní správa v ní nesou nejtěžší břemeno.

Proč na tom velkým organizacím záleží víc? Kvůli kontinuitě závazku. Startup může svůj software přepsat nebo opustit. Národní vláda nemůže přestat vyplácet důchody, zatímco refaktoruje. Podniky a úřady vlastní systémy, jejichž selhání má důsledky měřené v živobytí, bezpečnosti nebo veřejné důvěře. A vlastní jich mnoho najednou a obsazují je lidé, kteří po desetiletí přicházejí a odcházejí. Ústřední hrozby nejsou exotické. Je to pomalá eroze lidí, kteří systému rozumějí ([bus factor](https://en.wikipedia.org/wiki/Bus_factor), tedy kolik lidí by muselo odejít, než se znalost systému ztratí), hromadění nezdokumentovaných znalostí v několika hlavách, chátrání technologického zásobníku směrem ke [konci životnosti](https://en.wikipedia.org/wiki/End-of-life_(product)) a ochromení, které nastává, když je systém příliš kritický na to, aby se na něj sahalo, a příliš málo pochopený na to, aby se dal bezpečně měnit.

Tato kapitola je o správcovství: o záměrné a neokázalé práci, která systému pomáhá důstojně přežít své autory. Zahrnuje kontinuitu vlastnictví a snižování rizika bus factoru, plánované [vyřazování](https://en.wikipedia.org/wiki/Deprecation) a ukončování, přenos znalostí, zvláštní výzvy systémů starých desítky let a neustálé vyvažování mezi inovací a zachováním stability, na které závisejí občané i zákazníci.

## Klíčové zásady

- **Každý kritický systém potřebuje vlastníka, vždy.** Vlastnictví je průběžné přidělení, ne vzpomínka na to, kdo ho napsal.
- **Znalost žijící v jedné hlavě je riziko, ne aktivum.** Porozumění institucionalizujte dřív, než ten člověk odejde.
- **Nudnost je vlastnost.** U dlouhověkých kritických systémů stabilita a předvídatelnost často převažují nad novinkou.
- **Konec plánujte na začátku.** Každý systém bude jednou vyřazen nebo nahrazen; navrhujte a dokumentujte s ohledem na ten den.
- **Změnou zůstáváte v bezpečí.** Systém, na který se všichni bojí sáhnout, už selhává; schopnost změny je vlastnost nutná k přežití.
- **Kontinuita přežívá jednotlivce.** Týmy, dokumentaci a procesy navrhujte tak, aby žádný jediný odchod nebyl krizí.
- **Skutečným produktem je důvěra.** U systémů pro občany a zákazníky je posláním spolehlivost a férovost udržované v čase.

## Doporučení

### Zaveďte správcovství a kontinuitu vlastnictví

Každému systému, na kterém záleží, přiřaďte výslovné a aktuální vlastnictví. Vlastnictví dejte na úroveň týmu, ne jednotlivce, aby přežilo odchody. Veďte [katalog služeb](https://en.wikipedia.org/wiki/Service_catalog), který u každého systému zaznamenává, kdo ho vlastní, co dělá, na čem závisí a jak je kritický. Vlastnictví pravidelně přezkoumávejte a nikdy nedopusťte, aby systém osiřel. Kritický systém bez vlastníka je mimořádná událost čekající na příležitost. Když se týmy reorganizují, vlastnictví předávejte záměrně s předáním, ne mlčky. U nejkritičtějších dlouhověkých systémů zajistěte, aby vlastnictví zahrnovalo nejen provoz, ale i schopnost systému rozumět a měnit ho, aby se správcovství nezměnilo v pouhé hlídání.

### Snižujte bus factor a riziko klíčových lidí

Aktivně měřte a snižujte koncentraci znalostí. Umí-li systém nasadit, ladit nebo měnit jen jeden člověk, je to [jediný bod selhání](https://en.wikipedia.org/wiki/Single_point_of_failure) stejně skutečný jako jakýkoli hardware. Snižujte ho párováním a rotací, povinnou revizí kódu, sdílenou pohotovostí a záměrným pravidlem, že žádný kritický úkol nemá právě jednoho schopného člověka. Školte napříč, aby každou zásadní funkci uměli vykonávat nejméně dva (raději tři) lidé. Odchod klíčového člověka berte jako předvídatelnou událost, na kterou se průběžně připravujete, ne jako šok, který musíte vstřebat. Dokumentace pomáhá. Pracovní znalost rozprostřená v týmu skutečnou praxí je však mnohem trvanlivější než dokumenty, které nikdo neprověřil.

### Institucionalizujte přenos znalostí

Zachyťte znalosti, které by jinak odešly s lidmi. Zaměřte se nejprve na ty, které se těžko rekonstruují: proč se rozhodlo, jaké alternativy se zamítly a proč, kde jsou ostré hrany a kritické triky, na které zbytek systému potichu spoléhá, a jak se systém chová pod zátěží. Pomocí záznamů o architektonických rozhodnutích uchovávejte úvahy za volbami, nejen volby samotné. [Runbooky](https://en.wikipedia.org/wiki/Runbook) a provozní dokumentaci držte blízko systému a pravidelně je procvičujte, aby zůstaly pravdivé. Budujte zaškolovací cesty, které dovedou nové správce ke skutečné kompetenci. Odchody berte jako události přenosu znalostí se skutečným časem na předání. Pamatujte, že [tacitní znalost](https://en.wikipedia.org/wiki/Tacit_knowledge), cit pro systém, se přenáší hlavně prací po boku někoho, kdo ho má, proto kde to jde překrývejte odcházející a nastupující správce.

### Řiďte vyřazování, ukončování a konec životnosti

Konce plánujte záměrně. Když se rozhodnete systém vyřadit nebo nahradit, berte ukončení jako samostatný projekt: identifikujte každého spotřebitele a závislost, poskytněte migrační cestu a realistický časový plán, jasně a opakovaně komunikujte a spotřebitele přechodem podporujte. Vyhněte se pasti, kdy starý a nový systém běží paralelně donekonečna, protože nikdo neodvede těžkou práci s vypnutím toho starého. Za dokončení vyřazení přidělte výslovnou odpovědnost. Data, záznamy i schopnost odpovídat na otázky o vyřazeném systému uchovejte dlouho po jeho vypnutí, zejména tam, kde platí zákonná pravidla uchovávání. Špatně provedené ukončení zanechává zombie systémy, které nikdo neudržuje, a přesto se na ně spoléhá: nejhorší ze všech světů.

### Udržujte systémy po desetiletí

U systémů, které musejí běžet dvacet nebo třicet let, plánujte, že přežijí všechno: původní tým, dodavatele, jazykový ekosystém i hardware. Upřednostňujte [otevřené standardy](https://en.wikipedia.org/wiki/Open_standard) a zdokumentovaná rozhraní před proprietárními černými skříňkami, aby budoucí správci měli šanci. Modularizujte, aby se části daly nahrazovat po jedné, ne přepisem typu všechno, nebo nic, tedy [přepisem](https://en.wikipedia.org/wiki/Rewrite_(programming)), který je tak riskantní, že se o něj nikdy nelze odvážit. Systém udržujte průběžně. Systém držený aktuální malými kroky zůstává udržitelný. Systém zmrazený „protože funguje“ se potichu stává neudržovatelným, jak jeho zásobník stárne mimo podporu. Udržujte také dovednosti k jeho provozu: u opravdu staré technologie záměrně školte nástupce, místo abyste doufali, že poslední odborník nikdy neodejde do důchodu.

### Vyvažujte inovaci se stabilitou a důvěrou

Rozlišujte části svého majetku, kde hodnotu vytváří novinka, od částí, kde hodnotou je stabilita. Jádrové systémy, na kterých občané a zákazníci denně závisejí, obvykle odměňují spolehlivost, zpětnou kompatibilitu a opatrnou změnu víc než vzrušující přepisy. Inovaci investujte na okraje (nové kanály, nové funkce, nová rozhraní) a trvanlivé jádro držte stabilní a dobře pochopené. Jádro měňte, ano, ale po malých, vratných a dobře otestovaných přírůstcích, ne hrdinskými skoky. Cílem je systém spolehlivý i schopný vývoje: nikdy tak zmrazený, aby [shnil](https://en.wikipedia.org/wiki/Software_rot), nikdy tak rozviklaný, aby se stal nespolehlivým.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Ponechat a udržovat starý systém | Zachovává institucionální znalost; malé narušení; prověřená spolehlivost | Stárnoucí zásobník; vzácné dovednosti; rostoucí riziko, pokud se neudržuje |
| Přepis velkým třeskem | Čerstvý zásobník; zbaví se nahromaděného balastu | Velmi vysoká míra selhání; ztrácí těžce získanou znalost okrajových případů |
| Přírůstková modernizace | Průběžné snižování rizika; vše dál běží | Pomalá; vyžaduje trvalé financování a disciplínu |
| Přenos přes dokumentaci | Výslovný a prohledávatelný záznam | Chátrá, pokud se neudržuje; mine tacitní znalost |
| Přenos přes lidi (párování a rotace) | Trvanlivá pracovní znalost; odolné týmy | Stojí současnou produktivitu; vyžaduje záměrné plánování |
| Zmrazit kritické jádro | Maximální stabilita krátkodobě | Zásobník stárne do neudržovatelnosti; narůstá strach na něj sáhnout |

Určujícím kompromisem je stabilita proti vývoji a naivní řešení obou stran selhávají. Zmrazíte-li kritický systém, abyste ho chránili, zaručíte, že se nakonec stane neudržovatelným a nebezpečným. Přepíšete-li ho vcelku kvůli modernizaci, pozvete vysokou míru selhání, kterou jsou náhrady velkým třeskem proslulé, a zahodíte desítky let zakódované znalosti okrajových případů, o které si nikdo nepamatuje, že tam je. Trvanlivou cestou je průběžná přírůstková změna: udržujte systém živý a v pohybu po malých krocích, takže nikdy nevystárne z podpory a nikdy nepotřebuje děsivý skok. Přenos znalostí je podobným kompromisem mezi snadností dokumentů a trvanlivostí prožité zkušenosti. Odpovědí je obojí: prožitá znalost držená týmem jako páteř a dokumenty jako reference.

## Otázky k diskusi s týmem

1. **Které z vašich kritických systémů nemají právě teď aktuálního a jmenovaného týmového vlastníka?** Vlastnictví je průběžné přidělení, ne vzpomínka na to, kdo kód napsal, a kritický systém bez vlastníka je mimořádná událost čekající na příležitost, které si všimnou, až když se rozbije. Projděte svůj katalog služeb (nebo ho postavte) a ověřte, že u každého systému je zaznamenáno, kdo ho vlastní, na čem závisí a jak je kritický. Přineste doklad: vyberte tři důležité systémy a zkuste jmenovat odpovědný tým a dobu, kdy se vlastnictví naposled přezkoumávalo. Kde je systém osiřelý nebo kde ho reorganizace potichu upustila, přidělte vlastnictví záměrně se skutečným předáním, ne mlčky. Zajistěte, aby vlastnictví zahrnovalo schopnost systému rozumět a měnit ho, aby se správcovství nezměnilo v pouhé hlídání.

2. **Když systém nahrazujete, kdo odpovídá za to, že se ten starý opravdu vypne?** Věčný souběh je běžné a drahé selhání: starý a nový systém běží vedle sebe donekonečna, protože vypnutí nikdo nevlastní, takže udržujete dva systémy a nemáte bezpečí ani jednoho. Každé ukončení berte jako řízený projekt se jmenovanou odpovědností za dokončení vyřazení, zmapovaným seznamem spotřebitelů, migrační cestou a realistickým časovým plánem. Přineste doklad: kolik „dočasných“ souběhů nebo napůl vyřazených systémů dnes ve vašem majetku stále čerpá údržbu? Data a záznamy uchovávejte, abyste splnili zákonná pravidla uchovávání dlouho po vypnutí systému, ale nedovolte, aby se uchovávání stalo výmluvou, proč to nikdy nedokončit. Špatně provedené ukončení zanechává zombie systémy, které nikdo neudržuje, a přesto se na ně spoléhá, nejhorší ze všech světů.

3. **Které dovednosti pro vaše dlouhověké systémy přestane dodávat pracovní trh a jaký je váš plán nástupnictví?** Systémy běžící dvacet nebo třicet let přežijí své jazykové ekosystémy, dodavatele i kariéry lidí, kteří rozumějí starému zásobníku, a trh vám náhradu spolehlivě nepodá. Bus factor snižujte záměrně, aby žádná kritická funkce neměla právě jednoho schopného člověka, a školte napříč, aby každou zásadní úlohu uměli vykonávat nejméně dva, raději tři lidé. Přineste doklad: u každého stárnoucího kritického systému spočítejte, kolik lidí ho umí bezpečně změnit a jak blízko důchodu jsou ti nejznalejší. Odpověď by měla pohánět záměrné školení nástupců a skutečný překryv mezi odcházejícími a nastupujícími správci, protože tacitní znalost (cit pro systém) se přenáší hlavně prací po boku někoho, kdo ji má. Dokumenty jsou referencí; prožitá znalost držená týmem je páteří.

4. **Kdy jste naposledy měnili svůj nejkritičtější dlouhověký systém a troufá si na to ještě někdo?** Systém, na který rok nikdo nesáhl, není stabilní, klouže do pasti „příliš děsivé na dotek“, kde se bojíte každé změny, a tak zásobník potichu stárne mimo podporu. U velké organizace na tom záleží, protože ochromení se skládá: čím déle zmrazení trvá, tím víc znalost bledne a tím riskantnější je nakonec nevyhnutelná změna. Přineste doklad: u každého kritického systému datum poslední záměrné změny, velikost nejmenší změny, o kterou by se dnes někdo pokusil, a zda by šla tento týden bez hrdinství dodat běžná záplata závislosti nebo bezpečnosti. Protilehlý ohled je skutečný, protože i změna přináší riziko, takže cílem není neustálé přehrabování, ale stálý rytmus malých, vratných a dobře otestovaných kroků. V podnikových a státních majetcích, kde zmrazené jádro může desítku let ležet pod službou pro občany, berte „nikdy to neměníme“ jako varovný signál, ne uklidnění, a financujte průběžnou údržbu, která udržuje možnost změny naživu.

5. **Kolik z vašeho majetku běží na technologii, která je na konci životnosti nebo blízko něj, a kdo sleduje ty hodiny?** Stárnoucí běhová prostředí, nepodporované databáze a frameworky bez údržby jsou pomalým způsobem selhání, který se v den, kdy přestanou chodit bezpečnostní záplaty, mění v náhlou krizi. Nebezpečím pro velký tým je, že horizont nikdo nevlastní: jednotlivé týmy záplatují, co se rozbije, ale nikdo neudržuje pohled portfolia na to, které zásobníky kdy ztratí podporu dodavatele. Přineste doklad: inventář klíčových technologií každého kritického systému, jejich zveřejněná data konce životnosti nebo konce podpory a současnou mezeru mezi tím, co provozujete, a tím, co je ještě podporováno. Napětím je cena průběžných aktualizací proti riziku odkladu a odklad obvykle vyhrává, dokud katastrofálně neprohraje. V podnikovém a státním prostředí, kde nákupní a akreditační cykly mohou trvat rok i víc, je datum konce životnosti, které vypadá vzdáleně, často už uvnitř vaší dodací doby, takže práce na nástupnictví a aktualizaci musí začít dlouho předtím, než hodiny doběhnou.

6. **Kde ve vašem majetku je stabilita hodnotou a novinka přítěží a jak tuto hranici udržíte poctivou?** Ne každý systém odměňuje stejný přístup: jádrové systémy, na kterých občané a zákazníci denně závisejí, obvykle odměňují spolehlivost a opatrnou změnu, zatímco okraje odměňují experimentování, a jejich záměna plýtvá penězi nebo zve výpadky. U velké organizace je rizikem, že ambice a kariérní pobídky tlačí vzrušující přepisy právě do trvanlivého jádra, které by mělo zůstat nudné. Přineste doklad: mapu svého majetku, která vyznačuje, kde je posláním spolehlivost a kde hodnotu vytváří novinka, plus nedávné změny, které tuto čáru překročily v kterémkoli směru, a kolik stály. Protilehlým ohledem je, že i stabilní jádro se musí vyvíjet, takže „stabilní“ se nesmí stát výmluvou pro zmrazení. V podnikovém a státním kontextu navažte tuto hranici na výslovné úrovně kritičnosti a jmenovanou autoritu, která může vetovat riskantní přepis systému, jehož selhání si veřejnost nemůže dovolit, aby se úsudek neposouval podle toho, kdo je toto čtvrtletí nejhlasitější.

## Pohled podle sektoru

**Startup.** S hrstkou inženýrů a krátkou přistávací dráhou se vaše riziko udržování soustředí do jednoho či dvou lidí, kteří napsali systémy, o něž nemůžete přijít, například fakturaci nebo autentizaci. Na procesy neutrácejte téměř nic, ale levné a vysoce hodnotné věci udělejte hned: proveďte druhého člověka párově každým kritickým systémem, sepište jednostránkový záznam o architektonickém rozhodnutí k překvapivým částem a veďte runbook, který skutečně používáte. Odolejte chuti přepsat něco jen proto, že je to staré, protože ve vaší velikosti může nezdařený přepis jádrového systému firmu skončit.

**Malá firma.** Nemáte vyhrazený tým údržby a rozpočet je těsný, proto upřednostňujte nákup a hosting před stavěním čehokoli, co byste museli sami udržovat. Dávejte přednost dodavatelům a otevřeným standardům, které vám umožní odejít, a veďte jednoduchý záznam o tom, který vnější systém provozuje kterou kritickou funkci a komu volat, když se rozbije. Kde vlastníte vlastní kód, zajistěte, aby mu rozuměli aspoň dva lidé (nebo důvěryhodný externista a jeden zaměstnanec), aby vás jediný odchod nebo propadlá smlouva o podpoře nenechaly na suchu.

**Podnik.** Vaší výzvou je měřítko portfolia: mnoho dlouhověkých systémů, mnoho týmů a lidé, kteří se střídají po desetiletí. Standardizujte týmové vlastnictví v katalogu služeb, měřte bus factor napříč majetkem a financujte průběžnou přírůstkovou modernizaci místo sázek na přepisy velkým třeskem. Horizonty konce životnosti spravujte centrálně, aby žádný kritický zásobník potichu nevystárnul z podpory, a každé ukončení provozujte jako auditovaný projekt se jmenovanou odpovědností za dokončení vyřazení.

**Státní správa.** Kontinuita závazku je absolutní: nemůžete přestat vyplácet dávky nebo řídit letový provoz, zatímco refaktorujete, a selhání jsou veřejná a s následky. Pravidla zadávání zakázek vás tlačí k otevřeným standardům, přenositelnosti dat a zdokumentovaným rozhraním, aby budoucí správci i budoucí dodavatelé měli šanci. Financujte záměrné školení nástupců pro starší technologie, které pracovní trh už nedodává, uchovávejte záznamy o vyřazených systémech podle zákonných lhůt a udržovanou spolehlivost služeb pro občany berte jako odpovědné poslání, ne režii.

## Příklady

**Startup.** Pětičlenný startup už má systém, o který nemůže přijít: fakturační službu, kterou jeden zakladatel napsal v prvním měsíci a která dnes provádí každé zpoplatnění zákazníka. Rozumí jí jen tento zakladatel, takže tým bere bus factor jako skutečné riziko, ne jako lichotku. Provedou párově druhého inženýra celým fakturačním cyklem, sepíší krátký záznam o architektonickém rozhodnutí vysvětlující, proč existuje zvláštní logika opakování, a vedle kódu vedou runbook, který skutečně procvičují při incidentu. Odolávají chuti ji přepsat jen proto, že je stará a neokázalá, a místo toho ji zlepšují po malých vratných krocích, takže službě, která drží firmu naživu, rozumí víc než jedna hlava.

**Podnik.** Velká pojišťovna provozuje systém správy pojistek napsaný před desítkami let a dodnes pro její podnikání zásadní. Místo riskantního celkového přepisu ho modularizovala za dobře definovanými rozhraními a teď nahrazuje po jedné komponentě, přičemž každá změna je malá a vratná. Každou kritickou funkci umějí vykonávat nejméně tři lidé. Pohotovost se sdílí. Záznamy o architektonických rozhodnutích zachycují, proč systém funguje tak, jak funguje. Kurátorovaný interní kurz dovádí nové inženýry ke kompetenci na [zastaralém](https://en.wikipedia.org/wiki/Legacy_system) zásobníku a odcházející odborníci se překrývají s nástupci, takže tacitní znalost se přenáší praxí.

**Státní správa.** Národní správa sociálního zabezpečení provozuje systémy výplaty dávek, které běží přes třicet let a nemohou se zastavit. Výslovné týmové vlastnictví zaznamenává v katalogu služeb. Financuje průběžnou údržbu, místo aby systémy zmrazila. Nástupce ve starších technologiích školí záměrně, protože trh práce je nedodá. Když vyřazuje zastaralý subsystém, vede ukončení jako řízený projekt: mapuje každého spotřebitele, poskytuje migrační podporu, uchovává záznamy podle zákonných lhůt a přiděluje odpovědnost za skutečné dokončení vyřazení, aby nezůstal žádný zombie systém.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost udržování dlouhověkých systémů pochází z předcházení dvěma katastrofickým způsobům selhání, které dominují jejich [celkovým nákladům vlastnictví](https://en.wikipedia.org/wiki/Total_cost_of_ownership). Prvním je náhlá krize: klíčový člověk odejde, nepodporovaná komponenta je prolomena nebo osiřelý systém selže a nikdo mu nerozumí. Druhým je nezdařený megaprojekt: uspěchaný celkový přepis, který přestřelí, nedodá, nebo se zhroutí. Obě selhání jsou obrovsky drahá a obě lze z velké části předejít stálým správcovstvím. Náklady na jediný předejitý nezdar přepisu nebo jediný předejitý dlouhý výpadek kritické služby pro občany obvykle převyšují roky trvalé investice do údržby.

Náklady přijetí jsou průběžné a neokázalé: financování údržby, která nepřináší nové funkce, placení času na školení napříč a dokumentaci, který snižuje krátkodobý výstup, a investice do přírůstkové modernizace, o které se nikdy nepíše v titulcích. Cena *nepřijetí* je odložená a větší: rostoucí riziko s tím, jak zásobník stárne, nafukující se expozice na klíčové lidi a nakonec vynucená, riskantní a drahá náhrada v nouzových podmínkách. Když argumentujete vedení, přerámujte údržbu z „nákladového střediska“ na „řízení rizik u systémů, o které organizace nemůže přijít“. Ukažte celkové náklady vlastnictví napříč celým víceletým životem (včetně udržování a nakonec vyřazení), ne jen stavby. A zdůrazněte to hlavní: u systémů pro občany a zákazníky není trvalá spolehlivost režie. Je to důvěra, která je skutečným produktem.

## Antivzory a úskalí

- **Hrdinný správce.** Jeden nenahraditelný člověk, který systému rozumí; jeho odchod je existenční událost.
- **Zmrazit a zapomenout.** Prohlásit kritický systém za „hotový“, zastavit údržbu a sledovat, jak jeho zásobník stárne do neudržovatelnosti.
- **Odsouzený přepis.** Vsadit organizaci na celkovou náhradu, která zahodí zakódovanou znalost a obvykle přestřelí nebo selže.
- **Osiřelé systémy.** Kritický software bez současného vlastníka, kterého si všimnou, až když se rozbije.
- **Divadlo dokumentace.** Hromady dokumentů, které jsou zastaralé, neprověřené a nikdo jim nevěří.
- **Věčný souběh.** Starý a nový systém běžící vedle sebe donekonečna, protože za vypnutí nikdo neodpovídá.
- **Ztráta tacitní znalosti.** Nechat odborníky odejít bez překryvu, takže cit pro systém se vypaří.
- **Příliš děsivé na dotek.** Systém tak málo pochopený, že se bojíte každé změny, což zaručuje, že bude chátrat.

## Model zralosti

**Úroveň 1: Zahájení.** Udržování je ad hoc a reaktivní. Systémy závisejí na jednotlivých hrdinech, vlastnictví si lidé pamatují, místo aby ho přidělovali, a znalost žije nezdokumentovaná v několika hlavách. Staré systémy zůstávají zmrazené, dokud se nerozbijí, stárnoucí zásobníky nepozorovaně kloužou ke konci životnosti a vyřazení se oznamují, ale nikdy nedokončí.

**Úroveň 2: Rozvoj.** Objevují se základní praxe, ale liší se tým od týmu. U nejzjevnějších hlavních systémů je vlastnictví sepsané, existují některé runbooky a dokumentace a několik kritických funkcí má druhého schopného člověka. Údržba je financovaná, ale reaktivní, školení napříč nastává, když si někdo vzpomene, a žádný sdílený způsob v celé organizaci neexistuje.

**Úroveň 3: Standardizace.** Správcovské praxe jsou zdokumentované a vynucované v celé organizaci. Týmové vlastnictví je zaznamenané v katalogu služeb a přežívá reorganizace. Snižování bus factoru rotací a školením napříč je stálým pravidlem, očekávají se záznamy o architektonických rozhodnutích a procvičované runbooky, modernizace je z politiky přírůstková a každé ukončení běží jako řízený projekt se jmenovanou odpovědností za dokončení vyřazení.

**Úroveň 4: Řízení.** Udržování se měří a řídí daty proti základním hodnotám. Sledujete bus factor u kritických systémů, počet lidí, kteří umějí každý bezpečně změnit, stáří každé klíčové technologie vůči datu konce životnosti, podíl majetku v průběžné a v odložené údržbě a počet zaseknutých souběhů a nedokončených vyřazení. Tyto metriky mají prahy spouštějící akci: systém, který klesne pod minimum bus factoru nebo překročí horizont konce podpory, dostane financovanou nápravu a zdraví správcovství se hlásí vedení spolu s dodáváním.

**Úroveň 5: Orchestrace.** Správcovství se průběžně zlepšuje a je integrované napříč organizací. Žádný kritický systém není jediným bodem lidského selhání, přenos znalostí včetně tacitní překryvem je rutina a systémy se vyvíjejí po malých vratných krocích, takže žádný nevystárne z podpory. Vlastnictví, sledování konce životnosti, nástupnictví a plánování ukončení jsou vetkané do plánování portfolia a rizik, majetek se převažuje, jak se posouvají technologie a závazky, a víceleté systémy se udržují při zachování důvěry lidí, kteří na nich závisejí.

## Náměty k diskusi

- Jak smysluplně měřit bus factor a jaký cíl je správný pro různé úrovně kritičnosti?
- Kdy je přírůstková modernizace skutečně neproveditelná, takže přepis je menším rizikem?
- Jak financovat a odměňovat údržbovou práci, aby správcovství bylo respektovanou kariérní cestou, ne slepou uličkou?
- Jak správně uchovat tacitní znalost, když poslední odborník brzy odchází do důchodu a překryv není možný?
- Jak dlouho si ponechat schopnost odpovídat na otázky o vyřazeném systému a kdo to platí?
- Kde ve vašem majetku je stabilita hodnotou a novinka přítěží a jak tento úsudek v čase udržíte poctivý?

## Hlavní poznatky

- Nejdůležitější software je většinou starý a dlouhověký; udržovat ho přes desetiletí a generace lidí je disciplína první třídy.
- Každý kritický systém potřebuje aktuální týmové vlastnictví; osiřelé kritické systémy jsou skryté mimořádné události.
- Bus factor snižujte záměrně (žádný kritický úkol by neměl mít právě jednoho schopného člověka) a tacitní znalost přenášejte překryvem, ne jen dokumenty.
- Dlouhověké systémy udržujte průběžně a přírůstkově; zmrazení i sázka na celkový přepis jsou způsoby selhání.
- Konce plánujte jako řízené projekty s odpovědným dokončením a uchovávejte data a záznamy kvůli plnění povinností.
- U systémů pro občany a zákazníky je posláním trvalá spolehlivost a férovost a údržba je řízení rizik u toho, o co nemůžete přijít.

## Reference a další četba

- Michael Feathers, *Working Effectively with Legacy Code*
- Titus Winters, Tom Manshreck, and Hyrum Wright, *Software Engineering at Google*
- Frederick P. Brooks Jr., *The Mythical Man-Month*
- Nat Pryce and Steve Freeman, *Growing Object-Oriented Software, Guided by Tests*
- Sam Newman, *Monolith to Microservices*
- Martin Fowler, *Refactoring* and writings on the Strangler Fig pattern
- Betsy Beyer et al., *Site Reliability Engineering* and *The Site Reliability Workbook* (Google)
- Diomidis Spinellis, *Code Reading: The Open Source Perspective*
- U.S. Government Accountability Office, reports on federal legacy IT modernisation
