# 3.6 Modernizace starších systémů

## Přehled a motivace

[Starší (legacy) systémy](https://en.wikipedia.org/wiki/Legacy_system) jsou systémy, které pohánějí svět. Hlavní knihy bank, daňové a dávkové motory, systémy řízení letového provozu a obrany, správa pojistných smluv a státní registry, na nichž společnosti závisejí, jsou často desítky let staré. Mnohé jsou napsány v [COBOLu](https://en.wikipedia.org/wiki/COBOL) (Common Business-Oriented Language) nebo jiných starších technologiích a stále zpracovávají většinu kritických transakcí. „Legacy“ není urážka. Znamená, že systém je dost cenný na to, aby přežil, dost kritický na to, aby selhání bylo katastrofální, a dost starý na to, aby bylo těžké jej bezpečně měnit. Modernizace starších systémů je disciplína jejich zlepšování, migrace nebo nahrazování bez narušení základních služeb, které poskytují.

Jde o problém, který postihuje nepřiměřeně podniky a státní správu, a právě tam dochází k největším a nejveřejnějším selháním IT. Obrovský podíl velkých transakcí na světě se stále dotýká [sálových počítačů](https://en.wikipedia.org/wiki/Mainframe_computer). Velká část produkčního kódu ve velkých institucích je ve starších jazycích, které udržuje stárnoucí, zmenšující se skupina specialistů. Vlády nesou nejtěžší břemeno: zákonné povinnosti zakódované po desetiletí, cykly zadávání zakázek a rozpočtů, které přežívají volební období, a služby občanům, které nelze přerušit. Dominantním rizikem není, že jsou tyto systémy staré, protože mnohé běží skvěle. Je to to, že znalosti k jejich údržbě odcházejí do důchodu, platformy jsou stále dražší a omezenější a pokušení „prostě to přepsat“ vede k jedněm z nejdražších selhání v dějinách oboru.

Tato kapitola pokrývá inkrementální vzory modernizace, které skutečně fungují (škrtič neboli strangler fig a branch-by-abstraction), jak posoudit a prioritizovat riziko starších systémů, správu souborů sálových počítačů a COBOLu, disciplínu [migrace dat](https://en.wikipedia.org/wiki/Data_migration) a souběžného provozu a především to, jak odolat pokušení velkého přepsání. Ústředním přesvědčením je, že úspěšná modernizace je téměř vždy inkrementální, řízená důkazy a průběžně dodává hodnotu. Nikdy není víceletým velkým třeskem.

## Klíčové zásady

- **Legacy znamená cenný a základní, ne pouze starý.** Než se systému dotknete, respektujte, co dělá; kóduje desetiletí těžce vydobytých obchodních pravidel.
- **Inkrementální poráží velký třesk, téměř vždy.** Nahrazujte po kouscích za stabilním rozhraním; dodávejte hodnotu průběžně a držte riziko malé.
- **Velké přepsání je výchozím způsobem selhání.** Plná přepsání pravidelně překračují termíny, dodávají méně a jsou rušena; s tímto nutkáním zacházejte s hlubokým podezřením.
- **Co nechápete, nezmodernizujete.** Před nahrazením [zpětně analyzujte](https://en.wikipedia.org/wiki/Reverse_engineering) a zdokumentujte chování (včetně nezdokumentovaných pravidel).
- **Migrace dat je místo, kde projekty umírají.** Data jsou starší, špinavější a propletenější, než kdokoli čeká; plánujte ji jako prvotřídní úsilí.
- **Provozujte starý a nový souběžně, abyste získali důvěru.** Souběžný provoz a porovnávání odhalí nesrovnalosti před přepnutím.
- **Prioritizujte podle rizika a hodnoty, ne podle stáří.** Modernizujte nejprve to, co je nejrizikovější a nejcennější, ne prostě nejstarší.
- **Udržujte světla rozsvícená, zatímco měníte motor.** Služba musí po celou dobu běžet; u kritických občanských nebo finančních systémů neexistuje přijatelný výpadek.

## Doporučení

### Modernizujte inkrementálně vzorem škrtič (strangler fig)

**Škrtič** (nazvaný po fíkovníku škrtiči, který obrůstá strom a postupně jej nahrazuje) je tahounem bezpečné modernizace. Před starší systém umístěte směrovací vrstvu (API bránu, fasádu nebo proxy). Pak schopnost po schopnosti stavte náhradu v moderním systému a přesměrujte na ni daný díl provozu, zbytek ponechte na starším systému. Postupem času nový systém roste a starý se zmenšuje, až může být vyřazen. Tím dodáváte hodnotu průběžně, každá změna zůstává malá a vratná, vyhnete se riskantnímu přepnutí a můžete kdykoli zastavit nebo změnit priority. Je to opak velkého třesku. Starší systém dál běží a dál si vydělává na chléb, zatímco jej kolem dokola nahrazujete.

### Na vnitřní švy použijte branch-by-abstraction

Tam, kde potřebujete nahradit komponentu, na níž závisí mnoho částí systému, použijte **branch-by-abstraction**. Nad stávající implementací zaveďte abstrakční vrstvu (rozhraní), přemigrujte volající tak, aby záviseli na abstrakci, postavte novou implementaci za touž abstrakcí, přepněte (často za [přepínačem funkce](https://en.wikipedia.org/wiki/Feature_toggle), postupně) a nakonec starou implementaci odstraňte. Tak lze velkou komponentu nahradit inkrementálně na hlavní vývojové větvi bez dlouho žijící větve a systém zůstává po celou dobu vydatelný. Přirozeně se doplňuje se škrtičem: fasáda řeší vnější švy, branch-by-abstraction vnitřní.

### Záměrně posuďte a prioritizujte riziko starších systémů

Před modernizací sestavte jasnozřivý soupis a posouzení rizik celého souboru. U každého systému ohodnoťte obchodní kritičnost, technické riziko (zastaralost, nepodporované platformy, bezpečnostní expozice), četnost změn a zásadně **znalostní riziko** (kolik lidí jej ještě dokáže udržovat a jak blízko mají k důchodu). Zakreslete systémy do mřížky rizika a hodnoty. Upřednostněte modernizaci toho, co má vysoké riziko i vysokou hodnotu. Zvažte ponechat stabilní, málo se měnící, dobře pochopené systémy na pokoji, i když jsou staré, protože fungující systém, který nikdo nepotřebuje měnit, není naléhavostí. Toto posouzení mění „všechno je staré a děsivé“ v obhajitelný, seřazený plán.

### Spravujte soubor sálových počítačů a COBOLu, ne jen jej nahrazujte

Ne každý sálový počítač nebo systém v COBOLu by měl, nebo vůbec může být bezpečně brzy nahrazen. Krátkodobou prioritou často bývá **správa (stewardship)**: zachytit znalosti dřív, než odejdou do důchodu. Zdokumentujte obchodní pravidla, která kód kóduje (mnohá nezdokumentovaná a nenahraditelná), investujte do automatizovaných testů, které zafixují současné chování, aby byla budoucí změna bezpečná, nabírejte a křížově školte správce a modernizujte okolní dodávací postupy (správu verzí, [průběžnou integraci](https://en.wikipedia.org/wiki/Continuous_integration) (CI), automatizované testování), i když jádro zůstává na místě. Když už modernizujete, jako první krok upřednostněte zpřístupnění starších schopností moderními API (zapouzdření). S automatickým překladem z COBOLu do moderního jazyka zacházejte opatrně, protože produkuje kód, který běží, ale často věrně reprodukuje nesrozumitelnou logiku. Nejvzácnějším zdrojem je porozumění, ne výpočetní výkon.

### Zacházejte s migrací dat a souběžným provozem jako s jádrem projektu

Nejtěžší a nejrizikovější částí většiny modernizačních snah jsou **data**. Jsou objemná, špatné a nekonzistentní kvality a plná nezdokumentovaného významu nashromážděného po desetiletí. Profilujte je a čistěte, výslovně mapujte stará schémata na nová a postavte opakovatelnou, automatizovanou migraci s úplným odsouhlasením (počty, kontrolní součty, obchodní kontrolní součty), abyste mohli prokázat, že se nic neztratilo ani nezměnilo. Riziko přepnutí snižte **souběžným provozem**: provozujte starý a nový systém vedle sebe na stejných vstupech a porovnávejte výstupy, dokud se nový systém neshoduje se starým na váš práh důvěry. Teprve pak přepněte a ponechte si možnost vrátit se. U skutečně kritických systémů migrujte a přepínejte po částech, ne najednou.

### Zvládněte pokušení velkého přepsání

Instinkt zahodit nepořádný starý systém a postavit čistý nový od nuly je silný a u velkých kritických systémů je téměř vždy špatný. Plná přepsání podceňují hodnotu skrytou v „ošklivém“ kódu (okrajové případy, regulační pravidla, chování kompatibilní s chybami, na nichž skuteční uživatelé závisejí), trvají mnohem déle, než se předpokládá, nedodávají hodnotu až do konce a často bývají po obrovských výdajích zrušena. Výchozí volbou je inkrementální modernizace. Přepsání si vyhraďte pro případy, kdy je platforma skutečně neudržitelná a inkrementální cesty jsou vyčerpané. I tehdy rozložte přepsání na nezávisle dodatelné kusy vzorem škrtič, ne jediným velkým vydáním. Když vedení tlačí na úplné přepsání, trvejte na otázce: jaká hodnota se dodá v prvních třech měsících a co se stane, když program zastavíme v polovině?

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Škrtič (inkrementální) | Průběžná hodnota, nízké riziko, vratné, služba běží dál | Delší celková doba, nutnost provozovat dva systémy souběžně, režie integrace |
| Přepsání velkým třeskem | Čistý stůl, žádná omezení starého systému v novém kódu | Velmi vysoká míra selhání, žádná hodnota do konce, obrovské náklady, ztracená obchodní pravidla |
| Zapouzdření (obalení API) | Rychlé, málo rizikové, modernizuje přístup bez zásahu do jádra | Jádro zůstává starší; odkládá, neřeší podkladové riziko |
| Ponechat, jak je (správa) | Žádné projektové riziko; krátkodobě nejlevnější | Znalostní a platformní riziko se dál hromadí; nakonec vynucený zásah |

Základním kompromisem je rychlost proměny versus riziko selhání a modernizace starších systémů je oblast, kde je tato výměna nejvíc nevyvážená. „Rychlé a čisté“ přepsání velkým třeskem je přelud, který opakovaně produkuje nejpomalejší a nejdražší výsledek ze všech: zrušený program a stále nezmodernizovaný systém. Inkrementální přístupy působí pomaleji a vyžadují provoz dvou systémů souběžně, ale dodávají hodnotu po celou dobu, drží riziko malé a vratné a jsou empiricky spolehlivou cestou. Skutečné rozhodnutí je mezi správou stabilního staršího systému o něco déle a zahájením inkrementální náhrady nyní. Nechte o tom rozhodnout vývoj rizika, zejména znalostního, ne nepohodlí se starou technologií.

## Otázky k diskusi s týmem

1. **Máte místo, kam před svůj starší systém umístit směrovací vrstvu, a pokud ne, co by stálo jeho vytvoření?** Škrtič závisí na švu: API bráně, fasádě nebo proxy, přes kterou můžete přesměrovávat po jedné schopnosti na novou implementaci. Mnoho starých systémů takový šev nemá, takže prvním modernizačním přírůstkem je často právě vybudování bodu zachycení, a tuto práci je snadné podcenit. Přineste současnou mapu integrací a zeptejte se, kde by se dal provoz zachytit po schopnostech bez přepnutí velkým třeskem. Pokud nikde, může být startovním tahem branch-by-abstraction na vnitřním švu. Bez směrovací vrstvy nemáte inkrementální cestu, a právě tak se organizace dostávají zpět k přepsání, které obvykle selhává.

2. **Zakreslili jste svůj soubor skutečně do mřížky rizika a hodnoty, nebo váš plán řídí to, který systém působí nejstarší?** Kapitola trvá na tom, že nejprve modernizujete to, co má vysoké riziko a vysokou hodnotu, a záměrně necháváte na pokoji stabilní, málo se měnící, dobře pochopené systémy, i když jsou pravěké. Bez výslovné mřížky proudí pozornost k nejhlasitější stížnosti nebo nejméně módní technologii a skutečné časované bomby (kritický systém se dvěma správci před důchodem) čekají. Ohodnoťte každý systém podle obchodní kritičnosti, technického rizika, četnosti změn a znalostního rizika a pak řaďte od pravého horního rohu. Přineste na schůzku tuto mřížku jako sdílenou mapu. Znalostní riziko si zaslouží největší váhu, protože je to jediný vstup, který se jen zhoršuje a nelze jej koupit zpět, jakmile lidé odejdou.

3. **Jak po přepnutí prokážete, že se neztratil ani nezměnil jediný záznam, a kdo tento důkaz stvrdí?** Migrace dat je místo, kde tyto projekty umírají, a důvěra pochází z odsouhlasení: počtů řádků, kontrolních součtů a obchodních kontrolních součtů, které souhlasí mezi starým a novým, plus souběžného provozu porovnávajícího výstupy na stejných vstupech, dokud se neshodují na vysoký práh. U systému dávek nebo hlavní knihy je nesrovnalost občanem vyplaceným méně nebo ztraceným haléřem, takže důkaz musí uspokojit auditora, ne jen inženýra. Rozhodněte teď, které součty budete odsouhlasovat, jaký práh důvěry spustí přepnutí a jak dlouho budete provozovat starý a nový souběžně. Po celou dobu mějte k dispozici možnost návratu a přepínejte po částech, ne najednou. Nesrovnalosti, které najdete při souběžném provozu, jsou obvykle nezdokumentovaná pravidla staršího systému, která musíte zachovat, proto s každou zacházejte jako s objevem, ne jen jako s vadou.

4. **Které ze svých starších systémů spravujete a které aktivně nahrazujete, a kdo rozhodl, který je který?** Kapitola vede záměrnou hranici mezi systémy, které stojí za stabilizaci na místě (dokumentace pravidel, přidání charakterizačních testů, křížové školení správců), a systémy, které stojí za inkrementální náhradu, a oba druhy vyžadují velmi odlišné financování a obsazení. U velké organizace je nebezpečím drift: systém s nálepkou „zatím spravovat“ se tiše stane „spravovat navždy“, dokud neodejde poslední správce a rozhodnutí za vás neudělá krize. Konkurujícími úvahami jsou náklady správy a zastaralost platformy na jedné straně proti riziku a narušení náhrady na druhé a misku vah by mělo převážit znalostní riziko, protože se jen zhoršuje. Přineste mřížku rizika a hodnoty, počet správců a horizont jejich odchodu do důchodu u každého systému a výslovného vlastníka rozhodnutí spravovat, nebo nahradit. V podnikových a státních souborech systémů pojmenujte rytmus revizí a odpovědného činitele pro každý systém, protože klasifikace, kterou nikdo nepřezkoumává, je rozhodnutí, které nikdo nečiní.

5. **Když vedení žádá o úplné přepsání, jaká je vaše stálá odpověď a dokážete ukázat, co inkrementální cesta dodá v prvních třech měsících?** Přepsání velkým třeskem je výchozím způsobem selhání, a přesto se dál financuje, protože čistý stůl se snadno prodává a škrtič ne. Velký tým potřebuje nacvičenou odpověď, aby argument vyhrál na základě důkazů, ne na základě toho, kdo je v místnosti nejvýše postavený. Skutečné napětí je v tom, že některé platformy opravdu jsou neudržitelné a přepsání je oprávněné, takže odpovědí nemůže být plošné odmítnutí: musí zvážit, zda ještě existují inkrementální švy, proti skutečné ceně udržování staré platformy při životě. Přineste hodnotu, kterou by dodal první inkrementální přírůstek, historickou míru selhání srovnatelných přepsání a rozklad jakéhokoli navrhovaného přepsání na nezávisle dodatelné kusy. Ve státní správě, kde zrušený víceletý program pálí veřejné peníze na očích všech, trvejte na tom, aby každé přepsání dodalo hodnotu brzy a přežilo zastavení v polovině bez úplné ztráty.

6. **Jak zachytíte obchodní pravidla uzamčená ve svém nejstarším kódu dřív, než odejdou lidé, kteří jim rozumějí?** Velká část hodnoty staršího systému je nezdokumentované chování, které nashromáždila desetiletí okrajových případů, regulací a oprav kompatibilních s chybami, a žije ve zmenšující se skupině specialistů mířících do důchodu, ne v jakémkoli psaném záznamu. U velké organizace je to jediné riziko, které nelze koupit zpět, jakmile lidé odejdou, a proto si zaslouží financování před viditelnější prací na platformě. Konkurujícím tahem je, že zachycování znalostí (dokumentace, charakterizační testy, zpětná analýza, křížové školení) působí jako režie, která nic nedodává, a právě proto se odkládá. Přineste soupis, kdo drží kritické znalosti, jak blízko mají k odchodu a jaké testovací pokrytí dnes fixuje současné chování. V regulovaném a veřejném prostředí zacházejte se zákonnými pravidly zakódovanými ve starém kódu jako s aktivem souladu: jejich tichá ztráta není technický dluh, je to právní expozice.

## Pohled podle sektoru

**Startup.** Vaším dědictvím je váš vlastní uspěchaný MVP, ne sálový počítač: prototyp, který teď nese tržby a jehož se každý bojí dotknout. Nepřepisujte jej. Obalte nejděsivější modul čistým rozhraním, přidejte charakterizační testy, které fixují jeho chování, a vyřezávejte funkčnost inkrementálně tak, aby každé malé vydání dodalo hodnotu a zmenšilo riziko. Na přestavbu od nuly nemáte finanční rezervu, takže volnost možností záleží víc než elegance.

**Malá firma.** Nemáte tým pro modernizaci a máte napjatý rozpočet, takže praktickým tahem je obvykle udržet fungující systém ve fungování: zachytit, co ví ten jediný člověk, který mu rozumí, dostat jej do správy verzí s několika automatizovanými testy a opřít se o dodavatele nebo hotový produkt místo zakázkové přestavby. Rozhodnutí zarámujte jako koupit, nebo postavit, a upřednostněte koupi, když je schopnost komoditou. Omezené úsilí věnujte tomu jedinému systému, jehož selhání by zastavilo byznys, ne tomu, co prostě vypadá nejstarší.

**Podnik.** Problémem je portfoliové měřítko: desítky systémů, mnoho týmů a znalostní riziko napříč celým souborem. Provádějte sdílené posouzení rizika a hodnoty, standardizujte inkrementální vzory (škrtič a branch-by-abstraction) a s migrací dat a souběžným provozem zacházejte jako s prvotřídními disciplínami s odsouhlasením, kterému všichni věří. Modernizaci řiďte jako průběžné portfolio podle vývoje rizika, ne jako rozptyl hrdinských projektů, a správu a zachycování znalostí rozpočtujte výslovně, aby žádný kritický systém nezávisel na jediném správci před důchodem.

**Státní správa.** Zákonné povinnosti zakódované po desetiletí, pravidla zadávání zakázek a služby občanům, které nelze přerušit, činí náhradu velkým třeskem obzvlášť nebezpečnou. Upřednostněte inkrementální migraci škrtičem s přepínáním po částech, odsouhlasením a dlouhým souběžným provozem prokažte, že se neztratil ani špatně nespočítal jediný záznam občana, a po celou dobu mějte k dispozici návrat. Zadávací dokumentace by měla vyžadovat přenositelnost dat a zveřejnění obchodních pravidel místo neprůhledného překladu a jakýkoli víceletý program musí dodat auditovatelnou hodnotu brzy a přežít veřejný dohled, pokud bude zastaven v polovině.

## Příklady

**Startup.** Původní MVP tříletého startupu se stal svým druhem dědictvím: uspěchaný prototyp, který teď zpracovává skutečné tržby a jehož se všichni bojí dotknout. Místo přepsání tým obalí nejhorší modul čistým rozhraním, přidá charakterizační testy fixující jeho současné chování a během několika měsíců z něj kus po kuse vystěhuje funkčnost. Každé malé vydání dodá hodnotu a zmenší děsivou část, takže startup získá udržovatelný systém, aniž by vsadil firmu na přestavbu od nuly, kterou si nemůže dovolit.

**Podnik.** Velká pojišťovna provozuje správu pojistných smluv na systému v COBOLu na sálovém počítači, který je spolehlivý, ale drahý na změnu a udržovaný hrstkou inženýrů blížících se důchodu. Místo přepsání pojišťovna obalí sálový počítač moderními API a uplatní škrtič: nové schopnosti pro nabídku a nákup a samoobsluhu se staví na moderní platformě a směrují přes fasádu, zatímco klíčové záznamy o smlouvách zůstávají na sálovém počítači. Souběžně tým dokumentuje obchodní pravidla a přidává [charakterizační testy](https://en.wikipedia.org/wiki/Characterization_test) kolem COBOLu. Během několika let se schopnost po schopnosti stěhuje ze sálového počítače, každé vydání dodává hodnotu, až lze zbývající jádro vyřadit za podmínek pojišťovny, ne v krizi.

**Státní správa.** Úřad sociálního zabezpečení musí zmodernizovat desítky let starý systém výpočtu dávek, který platí miliony občanů a nelze jej přerušit ani vyplácet nesprávně. Po prostudování srovnatelných neúspěšných programů náhradu velkým třeskem odmítá. Místo toho profiluje a čistí data, staví automatizovanou migraci s úplným odsouhlasením proti kontrolním součtům a po mnoho měsíců provozuje nový motor dávek souběžně se starým, oběma dodává tytéž nároky, porovnává každý výpočet a každou nesrovnalost vyšetřuje (často odhalí nezdokumentovaná pravidla staršího systému, která je nutné zachovat). Teprve když se nový systém se starým shoduje s velmi vysokou jistotou, přepíná typ dávky po typu dávky a po celou dobu si ponechává možnost návratu. Fasáda škrtiče umožňuje občanům vidět po celou dobu přechodu jednu souvislou službu.

## Obchodní zdůvodnění: motivace, ROI a TCO

Modernizace starších systémů má neobvyklé obchodní zdůvodnění, protože největším nákladem je často cena *nečinnosti* a největším rizikem samotný modernizační projekt. Narůstající náklady nemodernizování jsou konkrétní: rostoucí náklady na údržbu a licence na zastarávajících platformách, stále vzácnější a dražší specializovaná pracovní síla, neschopnost rychle splnit nové regulační nebo servisní požadavky a rostoucí expozice katastrofálnímu selhání, když už nezbývá nikdo, kdo by systém chápal. Proti tomu stojí vysoká cena modernizace, a provedena velkým třeskem nese skutečně vysokou pravděpodobnost selhání. Právě proto na inkrementálním přístupu záleží pro ROI: mění jednu velkou sázku v řadu malých, z nichž každá vrací hodnotu a lze ji zastavit.

Argument pro vedení stavte na přeformulování volby. Otázkou není „modernizovat, nebo ne“. Je to „modernizovat inkrementálně teď, nebo platit stupňující se náklady správy a čelit vynucené, riskantnější modernizaci později v krizi“. Vyčíslete TCO současného stavu (náklady na platformu a licence, příplatek za vzácné dovednosti, rizikem vážená cena nenapravitelného výpadku) a porovnejte ji s fázovaným programem, který s každým přírůstkem snižuje riziko i náklady, zatímco služba běží dál. Zásadně trvejte na tom, aby jakékoli navrhované přepsání bylo strukturováno tak, aby dodávalo hodnotu brzy a často. Program, který tři roky nedodá nic a může být zrušen s úplnou ztrátou, není investice; je to hazard. Nejsilnějším argumentem ROI pro škrtič je volnost možností: hodnota se dodává průběžně a organizace může kdykoli upravit kurz.

## Antivzory a úskalí

- **Přepsání velkým třeskem.** Víceletá náhrada typu všechno, nebo nic, která nedodá hodnotu až do konce a je často s velkými náklady zrušena.
- **Přepisování bez porozumění.** Nahrazení kódu, jehož obchodní pravidla nikdy nebyla zdokumentována, s tichým vypuštěním okrajových případů, na nichž závisejí skuteční uživatelé a zákony.
- **Podceňování dat.** Zacházení s migrací dat jako s dodatečným nápadem, ačkoli je to nejtěžší a nejrizikovější část projektu.
- **Vynechání souběžného provozu.** Přepnutí na nový systém bez paralelního porovnání a zjištění nesrovnalostí až poté, co zasáhnou skutečné lidi.
- **Automatický překlad jako řešení.** Strojový překlad COBOLu do moderního jazyka s vírou, že je hotovo, produkující nesrozumitelný kód, který doslova reprodukuje starou logiku.
- **Modernizace podle stáří, ne rizika.** Vynakládání úsilí na staré, ale stabilní systémy, zatímco vysoce rizikové a často měněné čekají.
- **Ztráta znalostí.** Ponechání posledních správců odejít do důchodu bez zachycení obchodních pravidel a přidání charakterizačních testů.
- **Žádná cesta zpět.** Přepnutí bez možnosti návratu, když se nový systém chová špatně pod skutečnou zátěží a se skutečnými daty.

## Model zralosti

- **Úroveň 1: Zahájení.** Starších systémů se lidé bojí a jsou zmražené; změně se vyhýbá. Neexistuje soupis ani posouzení rizik. Modernizace, pokud se vůbec zkouší, je ad hoc přepsání typu všechno, nebo nic poháněné frustrací. Znalosti žijí v několika hlavách mířících do důchodu a nic není zapsáno.
- **Úroveň 2: Rozvoj.** Některé týmy mají soupis a hrubou představu o riziku a několik starších systémů je obaleno API pro přístup. Inkrementální vzory jsou známé, ale uplatňované nerovnoměrně, a myšlení stále sklouzává k přepsáním velkým třeskem. O migraci dat se pokoušejí, ale podceňují ji, a praxe se tým od týmu velmi liší.
- **Úroveň 3: Standardizace.** Systémy se prioritizují podle rizika a hodnoty zdokumentovanou metodou celé organizace. Inkrementální vzory (škrtič, branch-by-abstraction) jsou vynucovanou výchozí volbou a každá modernizace sleduje standardní příručku. Migrace dat je plánované, odsouhlasované úsilí se souběžným provozem před přepnutím a zachycování znalostí a charakterizační testy jsou povinnou praxí, ne volitelné.
- **Úroveň 4: Řízení.** Modernizace se měří a řídí daty. Soubor nese základní hodnoty: počet správců a horizont odchodu do důchodu na systém, pokrytí charakterizačními testy, míry úspěšnosti odsouhlasení migrací, počty nesrovnalostí při souběžném provozu a hodnota dodaná na přírůstek, to vše sledované proti cílům. Rozhodnutí spravovat, nebo nahradit a rozhodnutí o přepnutí jít, nebo nejít se činí na základě těchto důkazů a systém překračující svůj práh znalostního rizika spouští zásah, místo čekání na krizi.
- **Úroveň 5: Orchestrace.** Modernizace je průběžná, integrovaná s obchodním plánováním a plánováním rizik a přizpůsobivá. Portfolio se převažuje podle vývoje rizika (zejména znalostního), jak se mění, inkrementální náhrada je rutinní a bez dramat, každý přírůstek dodává hodnotu a je vratný a organizace záměrně řídí tempo. Poučení z každé migrace se vracejí do sdílené příručky, takže se celý soubor časem zlepšuje.

## Náměty k diskusi

1. U vašeho nejkritičtějšího staršího systému: kolik lidí jej ještě dokáže udržovat a jak blízko mají k odchodu?
2. Kde vás láká přepsání velkým třeskem a jakou hodnotu by inkrementální přístup místo toho dodal v prvních třech měsících?
3. Jak dobře jsou obchodní pravidla ve vašich nejstarších systémech zdokumentována a co se s nimi stane, pokud bude kód nahrazen?
4. Profilovali jste data, která byste museli migrovat, a víte, jak špinavá a propletená ve skutečnosti jsou?
5. Na které staré, ale stabilní systémy vynakládáte modernizační energii, přestože byste je mohli bezpečně nechat na pokoji?
6. Dokázali byste nový systém provozovat souběžně se starým a prokázat, že se shodují, než přepnete?

## Hlavní poznatky

- Legacy znamená cenný a základní; než systém změníte, respektujte jej a pochopte.
- Modernizujte inkrementálně vzory škrtič a branch-by-abstraction, dodávejte hodnotu průběžně a každou změnu držte malou a vratnou.
- S přepsáním velkým třeskem zacházejte jako s výchozím způsobem selhání; vyhraďte je pro skutečně neudržitelné platformy a i tehdy je rozložte.
- Prioritizujte podle rizika a hodnoty (zejména znalostního rizika), ne podle stáří; některé staré systémy je nejlepší spravovat, ne nahrazovat.
- Migrace dat a souběžný provoz jsou srdcem úsilí; profilujte, odsouhlasujte, provozujte souběžně a ponechte si cestu zpět.
- Nejsilnějším obchodním zdůvodněním je volnost možností: inkrementální modernizace mění jednu velkou, riskantní sázku v mnoho malých, které vracejí hodnotu.

## Reference a další četba

- Michael Feathers, *Working Effectively with Legacy Code*
- Martin Fowler, "StranglerFigApplication" and "BranchByAbstraction"
- Sam Newman, *Monolith to Microservices*
- Nicholas Carr / industry studies on mainframe and COBOL dependency (context on the scale of legacy estates)
- Robert Annett, *Working with Legacy Systems*
- Eric Evans, *Domain-Driven Design* (anti-corruption layer)
- Gregor Hohpe, *Enterprise Integration Patterns* and *The Software Architect Elevator*
- Standish Group *CHAOS Report* (evidence on large project and rewrite failure rates)
