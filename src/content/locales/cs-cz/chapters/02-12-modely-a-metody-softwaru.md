# 2.12 Modely a metody softwaru

## Přehled a motivace

Softwarový model je záměrné zjednodušení systému, vytvořené k zodpovězení konkrétní otázky. Metoda je disciplinovaný způsob tvorby softwaru, včetně modelů, které při něm používá. Dohromady tvoří znalostní oblast SWEBOK (Software Engineering Body of Knowledge), protože jsou to myšlenkové nástroje, jimiž uvažujete o systému před jeho stavbou, během ní i po ní. Třídní diagram UML ([Unified Modelling Language](https://en.wikipedia.org/wiki/Unified_Modeling_Language)), [diagram entit a vztahů](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model) (ERD), [stavový automat](https://en.wikipedia.org/wiki/Finite-state_machine), [formální specifikace](https://en.wikipedia.org/wiki/Formal_specification) i jednorázový prototyp jsou modely. [Vodopád](https://en.wikipedia.org/wiki/Waterfall_model), [prototypování](https://en.wikipedia.org/wiki/Software_prototyping), formální vývoj a [agilní vývoj](https://en.wikipedia.org/wiki/Agile_software_development) jsou metody.

Proč se vůbec modely zabývat? Protože lidská pracovní paměť je malá a softwarové systémy jsou velké. Nikdo nedrží v hlavě systém o stu tisících řádků, proto kreslíme obrázky a píšeme abstrakce, které ukazují vždy jednu stránku: data, tok řízení, stavy, interakce. Model nikdy nemá být věrný kódu; má být vhodný pro rozhodnutí. Dobrý model ukazuje přesně to, co potřebujete k rozhodnutí, a skrývá všechno ostatní.

U velkých týmů jde ve skutečnosti o koordinaci a komunikaci. Když na jednom systému pracují stovky inženýrů, architektů, analytiků a auditorů, jsou sdílené modely společnou půdou, na které vyjednávají návrh, požadavky a riziko. Berte proto modelování jako nástroj s úkolem. Vyplácí se, když je model levnější než chyba, které brání. Stává se plýtváním, když jej kreslíte pro něj samotný, držíte dlouho poté, co zastaral, nebo jej rozpracováváte za hranici rozhodnutí, kterému měl sloužit. Modelování úzce souvisí s požadavky na software (kapitola 2.8), principy návrhu softwaru (kapitola 2.2), architekturou a jejími notacemi jako C4 a arc42 (kapitola 3.1) a agilními způsoby práce (kapitola 10.7).

## Klíčové zásady

- Každý model má účel; pokud nedokážete pojmenovat rozhodnutí, které model podporuje, nekreslete jej.
- Abstrakce je jádrem modelování: zahrňte, na čem pro účel záleží, ostatní vynechte.
- Konzistence záleží uvnitř modelů i mezi nimi; protichůdné modely jsou horší než žádné.
- Modely jsou nejprve komunikační artefakty; publikum určuje jejich notaci a míru detailu.
- Upřednostněte nejlehčí model, který odpoví na otázku; rozpracování má udržovací náklady.
- Model je tak dobrý jako jeho analýza; nezkontrolovaný model je netestovaný předpoklad.
- Metodu vybírejte podle nejistoty problému, rizika a důsledku selhání.

## Doporučení

### Modelujte s abstrakcí, účelem a konzistencí

Každý model začněte pojmenováním jeho účelu a publika. Pak abstrahujte nemilosrdně směrem k tomuto účelu: sekvenční diagram určený k vyřešení souběhu (race condition) má ukazovat časování a zprávy, ne každé pole. Udržujte modely konzistentní mezi sebou, aby entity v ERD, třídy v třídním diagramu a podstatná jména v požadavcích souhlasily, i s realitou, což znamená model aktualizovat nebo smazat, když se systém posune. Zastaralý model, kterému lidé důvěřují, je nebezpečí. Zastaralý model, který všichni ignorují, je plýtvání, které stále stojí pozornost.

### Vybírejte strukturální nebo behaviorální modely podle otázky

Strukturální modely použijte k ukázání, z čeho se systém skládá a jak spolu části souvisejí: třídní diagramy, komponentové diagramy a diagramy entit a vztahů pro strukturu dat. Behaviorální modely použijte k ukázání, co systém dělá v čase: stavové automaty pro objekty se smysluplným životním cyklem, sekvenční diagramy pro interakce napříč komponentami a diagramy aktivit pro pracovní postupy a obchodní procesy. Vyberte tu jednu notaci, která odhalí rozhodnutí před vámi. Většina systémů potřebuje jen hrstku typů diagramů, kreslených výběrově, ne celý katalog UML aplikovaný na všechno.

### Modely analyzujte, nejen kreslete

Model se vyplácí analýzou, ne pouhým kreslením. Zkontrolujte stavový automat na nedosažitelné stavy, chybějící přechody a uváznutí. Zkontrolujte ERD na problémy s normalizací a osiřelé vztahy. Projděte sekvenční diagram proti požadavkům, abyste našli chybějící chybové cesty. Revidujte své modely s doménovými experty, kteří dokážou odhalit, co je špatně. A tam, kde je cena selhání vysoká, sáhněte po analýze podporované nástroji (kontroly modelů, kontroly konzistence, simulace) místo posuzování od oka.

### Jako výchozí používejte heuristické metody

Většina softwaru se staví heuristickými metodami: iterativními přístupy založenými na zkušenosti, které používají modely neformálně a posuzují výsledky podle očekávání, ne podle důkazů. U většiny obchodních a státních systémů je to přesně správně: požadavky se vyvíjejí a vada je obvykle napravitelná. Heuristické metody přirozeně souzní s agilním vývojem (kapitola 10.7): modelujte jen tolik, aby se tým sladil, pak stavte a učte se.

### Formální metody si vyhraďte pro jádra s vysokým důsledkem

[Formální metody](https://en.wikipedia.org/wiki/Formal_methods) vyjadřují specifikace matematikou a používají verifikaci, ať už důkaz, nebo vyčerpávající [kontrolu modelů](https://en.wikipedia.org/wiki/Model_checking), k prokázání vlastností. Stojí skutečnou dovednost a čas a vyplácejí se přesně tam, kde je selhání katastrofální nebo nevratné: řízení kritické pro bezpečnost, kryptografické protokoly, jádra finančního vypořádání a podobně. Aplikujte je na malé kritické jádro, ne na celý systém. A pamatujte, že už samotná formální specifikace, i bez plného důkazu, často přináší hodnotu tím, že vás nutí být přesní.

### Použijte prototypování k odstranění nejistoty

Když jsou požadavky nebo proveditelnost nejasné, postavte prototyp, abyste se učili, a pak se záměrně rozhodněte, zda jej rozvíjet, nebo zahodit. Jednorázové prototypy levně prozkoumají otázku a pak se smažou. Evolučními prototypy se stává produkt a musí se stavět na produkční úrovni. Klasickým selháním je nechat jednorázový prototyp náhodou proklouznout do produkce. Pojmenujte proto typ prototypu dříve, než jej postavíte.

### Metodu přizpůsobte riziku, ne módě

Metody vybírejte podle nejistoty problému a důsledku selhání. Vysoká nejistota favorizuje prototypování a agilní iteraci. Vysoký důsledek favorizuje formální analýzu a důslednou verifikaci. Systém s obojím potřebuje kritické formální jádro uvnitř jinak agilní obálky. Ať děláte cokoli, nepřijímejte metodu jen proto, že je prestižní nebo že ji prodává dodavatel.

## Kompromisy: výhody a nevýhody

| Model nebo metoda | Při dobrém použití | Způsob selhání |
|---|---|---|
| Strukturální modely (UML, ERD) | Sdílený obraz částí a dat | Rozrůstání diagramů; odchylka od kódu |
| Behaviorální modely (stavové, sekvenční, aktivit) | Odhalí časování, stavy a okrajové případy | Příliš podrobné diagramy, které nikdo nečte |
| Heuristické metody | Rychlé, flexibilní, vhodné pro většinu systémů | Nedisciplinované; skryté předpoklady |
| Formální metody | Dokazatelné vlastnosti pro kritická jádra | Vysoká cena; chybně použité na celý systém |
| Prototypování | Levné učení; včas odstraní riziko | Jednorázový kód povýšený do produkce |
| Agilní metody | Přizpůsobí se měnícím se požadavkům | Přeskočí modelování potřebné pro těžké problémy |

Opakujícím se napětím je přísnost versus rychlost. Příliš málo modelování dodá skryté předpoklady do produkce. Příliš mnoho modelování spálí úsilí na diagramy, které nikdy neinformují žádné rozhodnutí a zetlejí ve chvíli, kdy se změní kód. Neexistuje pevná dávka, která to napraví, jen pravidlo přiměřenosti: investujte do modelu nebo metody v poměru k nejistotě, kterou odstraní, a k ceně chybného rozhodnutí. Platební jádro a marketingový mikroweb si zaslouží různé zacházení.

## Otázky k diskusi s týmem

1. **Analyzujeme své modely, nebo je jen nakreslíme a jdeme dál?** Model se vyplácí analýzou, ne pouhou existencí: stavový automat, který nikdy nezkontrolujete na nedosažitelné stavy nebo chybějící přechody, je netestovaný předpoklad převlečený za diagram. U velkého týmu se tu skrývají skutečné vady, protože věrohodně vypadající obrázek se důvěřuje právě tehdy, když jej nikdo neprošel proti požadavkům, aby našel chybějící chybovou cestu nebo osiřelý vztah. Přineste na schůzku svůj nejdůležitější behaviorální model a zkuste jej rozbít: který přechod není definován, který stav nemá východ, která sekvence nemá časový limit? Kde je cena selhání vysoká, odpověď by vás měla posunout k analýze podporované nástroji (kontroly modelů, kontroly konzistence, simulace) místo posuzování od oka, protože celý důvod modelovat kritické jádro je najít chybu na tabuli místo v produkci.

2. **Když se dva naše modely rozcházejí, který vyhrává a kdo si rozporu všimne?** Konzistence záleží uvnitř modelů i mezi nimi a protichůdné modely jsou horší než žádné, protože lidé jednají podle obou. U velkého systému se entity v datovém modelu, třídy v návrhu a podstatná jména v požadavcích tiše rozcházejí, jak různé týmy aktualizují různé artefakty, a prvním znamením bývá produkční chyba, kdy se dvě komponenty neshodly na tom, co věc je. Přineste příklad: vyberte základní pojem a zkontrolujte, zda se ERD, kód a požadavky skutečně shodují na jeho tvaru a životním cyklu. Pokud ne, rozhodněte, který artefakt je autoritativní a kdo odpovídá za udržování ostatních v souladu, a buďte ochotni model smazat, místo abyste nechali zastaralý dál týmu lhát.

3. **Které jádro našeho systému, pokud je špatně, ztratí skutečné peníze nebo někomu ublíží, a dostává přísnost, kterou si zaslouží?** Ústředním tahem této kapitoly je přizpůsobit metodu riziku: heuristické a agilní metody pro napravitelnou většinu, formální specifikaci a verifikaci pro malé jádro s vysokým důsledkem a levné prototypování pro skutečně nejisté. Způsoby selhání jsou symetrické a oba drahé: aplikace formálních metod na marketingový mikroweb pálí peníze, a zacházení s motorem vypořádání nebo sadou pravidel způsobilosti jako s běžnou agilní prací zve katastrofální, nevratnou vadu. Přineste mapu svého systému a označte, kde je chyba katastrofální versus napravitelná a kde jsou požadavky jisté versus neznámé. Odpověď by měla soustředit vaši investici do modelování tam, kde jsou peníze a nejednoznačnost, a výslovně ji odepřít všude jinde, aby kritické formální jádro mohlo sedět uvnitř jinak agilní obálky, aniž by se jedna metoda vlévala na území druhé.

4. **Kolik modelujeme, než napíšeme kód, a mění se tato dávka s nejistotou před námi?** Velký návrh předem i žádný návrh vůbec jsou způsoby selhání a správná dávka leží mezi nimi, řízená tím, kolik nejistoty model skutečně odstraní. U velkého týmu tlak působí oběma směry: proces řízení může požadovat plnou sadu diagramů před jakýmkoli kódem, čímž zafixuje rozhodnutí učiněná s nejmenší informací, zatímco tlak dodávek může tým postrčit k přeskočení jednoho stavového automatu, který by zachytil nákladný okrajový případ. Přineste své poslední dva projekty a roztřiďte vytvořené modely na ty, které informovaly skutečné rozhodnutí, a ty nakreslené jen proto, že to chtěla šablona. V podnikových a státních programech, kde brána fáze nebo schvalovací rada často nařizuje dokumenty předem, přijďte připraveni obhajovat modelování, které sleduje riziko, ne pevný seznam výstupů, aby platební jádro dostalo svou přísnost a interní reportovací nástroj se neutopil v diagramech, které nikdo nečte.

5. **Dohodli jsme se na sdílené notaci a jediném domově pro modely, nebo si každý tým vymýšlí vlastní?** Modely jsou nejprve komunikační artefakty a jejich hodnota se zhroutí, když stavový automat nakreslený v nástroji jednoho týmu nemůže přečíst, najít ani mu důvěřovat tým, který jej zdědí. Pro stovky inženýrů jsou konkurující úvahy skutečné: nařízená notace a úložiště kupují konzistenci a dohledatelnost, ale ukládají i náklad učení a mohou lidi tlačit k těžkopádným nástrojům, kde by posloužila vyfocená tabule. Přineste příklady, kde model skutečně žil (wiki, nástroj na diagramy, prezentace, něčí notebook), a zeptejte se, kdo by jej našel a pochopil za šest měsíců. V podnikovém a regulovaném prostředí tuto věc zostřuje pohled auditu: auditor, který nemůže najít aktuální datový model nebo vysledovat rozhodnutí zpět ke zdokumentovanému stavovému automatu, bude systém považovat za nezdokumentovaný, proto se dohodněte na malé sdílené notaci a trvalém umístění a všude, kde je důsledek nízký, přijměte lehké zachycení místo ceremonie.

6. **Rozhodujeme se před stavbou prototypu záměrně, zda je jednorázový, nebo evoluční, a držíme se této volby?** Klasickým, drahým selháním je jednorázový prototyp, který tiše proklouzne do produkce, protože se dobře předvedl a nikdo předem nepojmenoval jeho typ. Napětí je skutečné: jednorázové prototypy kupují nejlevnější možné učení a měly by se smazat, zatímco evoluční prototypy se stávají produktem a musí se stavět na produkční úrovni od prvního řádku, a záměna obojího buď plýtvá přepracováním, nebo dodá křehký kód do role, pro kterou nebyl navržen. Přineste nedávný prototyp a zeptejte se, co bylo rozhodnuto před jeho stavbou, kdo měl pravomoc jej povýšit nebo zahodit a zda toto rozhodnutí přežilo tlak dodávek. Ve státní správě a dalších odpovědných prostředích, kde systém obrácený k občanům nese závazky transparentnosti a spolehlivosti, zacházejte s náhodným povýšením jako se selháním kontroly: osud prototypu stanovte předem a udělejte ze zahození úspěšného jednorázového prototypu oslavovaný výsledek, ne plýtvání, kterému je třeba se vyhnout.

## Pohled podle sektoru

**Startup.** Modelujte na tabuli, vyfoťte a jděte dál. Vaším nejvzácnějším zdrojem je pozornost inženýrů, takže po modelu sáhněte, jen když je levnější než chyba, které brání: stavový automat předplatného dřív, než nakódujete okrajové případy fakturace, ne celý katalog UML pro produkt, který se může příští měsíc otočit. Zůstaňte heurističtí a agilní, formální metody úplně vynechte a s každým prototypem zacházejte jako s jednorázovým, pokud se vědomě nerozhodnete jinak.

**Malá firma.** Pravděpodobně nemáte nikoho, jehož prací je formální modelování, proto se opřete o modely už zabudované v nástrojích a frameworcích, které kupujete, místo zakládání vlastní praxe modelování. Těch pár modelů, které nakreslíte, zasaďte do konkrétních rozhodnutí: jednoduchý náčrt datového modelu, abyste se shodli, jaká data o zákaznících držíte, stavový diagram pro ten jeden pracovní postup, který vás připraví o zákazníka, když se rozbije. Upřednostněte koupený produkt s ověřeným datovým modelem před budováním a dokumentováním vlastního a držte, co kreslíte, dost lehké, aby to dokázal udržet jeden člověk.

**Podnik.** Jádrem problému je koordinace napříč mnoha týmy, takže sdílené modely se stávají společnou půdou: dohodnutý datový model, konzistentní notace a domov, kde lze ERD, diagramy C4 a stavové automaty najít a důvěřovat jim. Standardizujte malou notaci a vynucujte konzistenci, aby se entity v požadavcích, návrhu a databázi nerozcházely mezi týmy. Formální specifikaci a kontrolu modelů si vyhraďte pro jádra s vysokým důsledkem (vypořádání, odsouhlasení, řízení přístupu), financujte specializovanou dovednost, kterou to vyžaduje, a udržujte auditní stopu od každého zdokumentovaného modelu zpět k rozhodnutí, které ospravedlnil.

**Státní správa.** Pravidla stanovená zákonem musí být dohledatelná k předpisu, a právě tam se formální specifikace vyplatí: přesně specifikujte logiku způsobilosti nebo posouzení, verifikujte klíčové vlastnosti a nechte auditory vysledovat každý výsledek zpět k pravidlu, které jej vytvořilo. Zadávání zakázek přidává vlastní váhu, protože dokumenty a modely jsou často smluvními výstupy, proto se dohodněte, které modely skutečně nesou rozhodnutí a které vznikají jen k uspokojení kontrolního seznamu. Zveřejňujte srozumitelné popisy toho, jak důležité systémy fungují, a používejte jednorázové prototypování k testování příjmu požadavků od občanů se skutečnými uživateli, než se zavážete k produkčnímu sestavení.

## Příklady

**Startup.** Malý startup budující produkt pro fakturaci předplatného načrtne životní cyklus předplatného (zkušební, aktivní, po splatnosti, zrušené, znovu aktivované) jako stavový automat na tabuli, než napíše kód. Při procházení diagramu si všimnou, že nikdy nedefinovali, co se stane, když platba účtu po splatnosti konečně projde, okrajový případ, který by nechal skutečné zákazníky v limbu. Těch pět minut modelu ušetří produkční bolehlav a oni jej vyfotí, místo aby udržovali těžkopádný nástroj na diagramy. Všude jinde zůstávají agilní a modelují jen tolik, aby se sladili, protože v jejich měřítku je vada napravitelná a formální metody by byly čistým nákladem.

**Podnik.** Globální banka staví novou platební platformu. Tým používá diagram entit a vztahů k dohodě o sdíleném datovém modelu napříč týmy účtů, hlavní knihy a zasílání zpráv a diagramy C4 (kapitola 3.1) k ukázání, jak do sebe služby zapadají. Životní cyklus transakce (čekající, zúčtovaná, vypořádaná, stornovaná, sporná) modelují jako výslovný stavový automat a analýza odhalí, že chybí přechod pro částečná storna. Mezera se opraví na tabuli, ne v produkci. Sekvenční diagramy procházejí tok vypořádání proti požadavkům (kapitola 2.8), aby odhalily chybějící cesty pro časový limit a opakování. Každodenní dodávky jsou agilní, ale jádro algoritmu odsouhlasení, kde chyba znamená ztracené skutečné peníze, dostane formální specifikaci a před implementací projde kontrolou modelu. Modelování se soustředí tam, kde jsou peníze a nejednoznačnost, a všude jinde zůstává lehké.

**Státní správa.** Národní daňová agentura modernizuje posuzování dávek. Protože pravidla způsobilosti stanoví zákon a podléhají auditu, tým napíše formální specifikaci pravidel jako čistých transformací a verifikuje klíčové vlastnosti, například že žádný žadatel není zároveň způsobilý a nezpůsobilý a že každý případ dospěje k rozhodnutí, aby auditoři mohli vysledovat výsledky zpět k zákonu. Vedle formálního jádra tým postaví jednorázový prototyp formuláře příjmu pro občany k testování se skutečnými uživateli. Zjistí, že vícekrokový průvodce snižuje chyby, pak prototyp zahodí a příjem přestaví na produkční úroveň. Diagramy aktivit dokumentují celý proces úředníka pro školení a audit. Pravidla s vysokým důsledkem dostanou formální přísnost; nejistá uživatelská zkušenost dostane levné prototypování; žádná z metod se neuplatní tam, kam patří ta druhá.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost modelování pochází z nalezení vad dříve, kde je jejich oprava mnohem levnější. Rozpor nalezený na tabuli stojí minuty. Tentýž rozpor nalezený v produkci může stát výpadek, program přepracování, nebo v regulovaných oblastech právní odpovědnost. Modely také snižují celkové náklady vlastnictví tím, že slouží jako trvalá komunikace. Systém, který přežije své autory, což je v podniku a státní správě normální případ, je mnohem levnější udržovat, když jsou jeho datový model, stavové automaty a klíčové toky přesně zdokumentovány.

Náklady jsou skutečné a musíte je zvážit. Modely zabírají čas na tvorbu, dovednost na dobrou tvorbu a průběžné úsilí na udržování aktuálnosti; formální metody přidávají specializovanou práci. Bod zvratu určuje nejistota a důsledek. Kde jsou obojí nízké, těžké modelování ničí hodnotu a vítězí agilní heuristiky. Kde je kterékoli vysoké, cílené modelování a pro kritické jádro formální verifikace se mnohonásobně vyplatí tím, že zabrání drahé třídě selhání. K přesvědčení vedení svažte investici do modelování s konkrétními odstraněnými riziky a s udržovatelností dlouho žijících systémů. A sledujte, zda se modely skutečně používají, protože nepoužívaný model je čistý náklad.

## Antivzory a úskalí

- **Modelování pro modelování:** tvorba diagramů, protože to proces vyžaduje, ne proto, že informují rozhodnutí.
- **Zastaralé modely brané jako pravda:** diagramy, které už neodpovídají kódu, ale stále se na ně spoléhá.
- **Velký návrh předem:** vyčerpávající modely vytvořené před jakýmkoli kódem, zafixující rozhodnutí učiněná s nejmenší informací.
- **Rozrůstání diagramů:** každý typ UML aplikovaný rovnoměrně, což utápí těch pár užitečných pohledů v šumu.
- **Formální metody všude:** aplikace drahé verifikace na kód, kde důsledek selhání takovou cenu neospravedlňuje.
- **Náhodné povýšení prototypu:** jednorázový prototyp tiše dodaný jako produkt.
- **Notace nad podstatou:** spor o správnost UML místo otázky, zda model odpovídá na otázku.

## Model zralosti

- **Úroveň 1 (Zahájení):** Modelování je ad hoc nebo chybí a je čistě reaktivní; žádná metoda není pojmenována; modely, pokud se vůbec kreslí, jsou nekonzistentní, neanalyzované a opuštěné, jakmile schůzka skončí.
- **Úroveň 2 (Rozvoj):** Některé týmy kreslí běžné diagramy a dodržují pojmenovanou metodu, ale praxe je napříč organizací nerovnoměrná: modely se často tvoří ceremoniálně, odchylují se od kódu a jen zřídka se analyzují na vady.
- **Úroveň 3 (Standardizace):** Sdílená notace, zdokumentovaný průvodce výběrem metody a pravidla konzistence jsou definovány a vynucovány napříč organizací; modely se vybírají podle účelu, udržují se v souladu se systémem, revidují se na vady a metoda se přizpůsobuje riziku každého problému.
- **Úroveň 4 (Řízení):** Modelování se měří a řídí proti základním hodnotám; týmy sledují, kolik vad analýza zachytí před implementací, jak daleko se modely odchylují od kódu, zda byl každý model skutečně použit pro reálné rozhodnutí a kolik přepracování a doby cyklu se ušetřilo oproti definované základní hodnotě; volba metody je kalibrována podle měřené nejistoty a důsledku a kritická jádra jsou formálně verifikována proti dohodnutým cílům pokrytí.
- **Úroveň 5 (Orchestrace):** Modelování a výběr metod se průběžně zlepšují a integrují s plánováním dodávek a rizik napříč organizací; investice se přizpůsobuje, jak se mění nejistota a důsledek, modely se rutinně udržují aktuální, vyřazují nebo prohlubují na základě důkazů a formální, heuristické a prototypovací metody se skládají tak, aby každá seděla přesně tam, kde se vyplácí.

## Náměty k diskusi

- Které modely z vašeho posledního projektu informovaly skutečné rozhodnutí a které byly nakresleny jen proto, že to proces vyžadoval?
- Kde by se ve vašich systémech formální specifikace sama zaplatila a kde by byla plýtváním?
- Jak se rozhodujete, zda je prototyp jednorázový, nebo evoluční, a vynucujete toto rozhodnutí?
- Jak zabráníte, aby se modely rozcházely s kódem, nebo přijímáte, že by se některé měly raději smazat?
- Jaké je správné množství modelování před kódem ve vašem kontextu a jak se mění s nejistotou?
- Který behaviorální model (stavový, sekvenční nebo aktivit) by zachytil váš nejnovější produkční incident?

## Hlavní poznatky

- Model je účelová abstrakce; pokud nedokážete pojmenovat rozhodnutí, které informuje, nekreslete jej.
- Přizpůsobte strukturální a behaviorální modely konkrétní otázce a udržujte je konzistentní a aktuální.
- Modely analyzujte; nezkontrolovaný model je netestovaný předpoklad.
- Heuristické a agilní metody vyhovují většině systémů; formální metody si vyhraďte pro jádra s vysokým důsledkem.
- Používejte prototypy k odstranění nejistoty a předem se rozhodněte, zda jsou jednorázové, nebo evoluční.
- Investujte do modelování v poměru k nejistotě, kterou odstraní, a k ceně chybného rozhodnutí.

## Reference a další četba

- IEEE Computer Society, *SWEBOK Guide (Software Engineering Body of Knowledge), Version 4.0*, Software Engineering Models and Methods knowledge area
- Martin Fowler, *UML Distilled: A Brief Guide to the Standard Object Modelling Language*
- Grady Booch, James Rumbaugh, Ivar Jacobson, *The Unified Modelling Language User Guide*
- Frederick P. Brooks, *The Mythical Man-Month* and *No Silver Bullet: Essence and Accident in Software Engineering*
- Daniel Jackson, *Software Abstractions: Logic, Language, and Analysis* (the Alloy modelling language)
- Leslie Lamport, *Specifying Systems* (TLA+)
- Simon Brown, *Software Architecture for Developers* (the C4 model)
- David Harel, *Statecharts: A Visual Formalism for Complex Systems*
