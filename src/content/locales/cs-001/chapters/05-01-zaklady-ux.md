# 5.1 Základy UX

## Přehled a motivace

[Uživatelská zkušenost](https://en.wikipedia.org/wiki/User_experience) (UX) je o porozumění lidem (jejich cílům, kontextům a omezením) a o utváření softwaru tak, aby jim pomohl uspět s co nejmenším třením. Není to výzdoba, kterou nanesete na konci. Je to způsob práce, který začíná před prvním řádkem kódu a pokračuje dlouho po vydání. Tato kapitola pokrývá výzkum, modelování a praktiky [design thinkingu](https://en.wikipedia.org/wiki/Design_thinking), které umožňují velké organizaci dělat produktová rozhodnutí na základě důkazů, ne hádání.

U velkých týmů je UX stejně tak problémem koordinace jako řemeslem. Když desítky squadů dodávají do jednoho sdíleného produktu, rozcházející se mentální modely, zdvojené toky a protichůdná terminologie se kupí v matoucí celek, který žádný jediný tým nevlastní. Sdílený základ UX, postavený na společných personách, odsouhlasených mapách cesty a zdokumentované [informační architektuře](https://en.wikipedia.org/wiki/Information_architecture), dává každému týmu stejnou mapu uživatele, takže se jejich oddělená rozhodnutí skládají do soudržného zážitku. Bez něj každý tým optimalizuje lokálně a produkt jako celek nedává smysl.

Podnik a stát sázky zvyšují. Podnikový software mívá uživatele, kteří nemohou odejít, takže za špatnou UX se platí školením, tikety podpory, chybami a ztracenou produktivitou, ne odchodem lidí. Státní služby často zasahují celou veřejnost, včetně lidí v krizi, na starých zařízeních, s nízkou digitální jistotou nebo bez alternativního poskytovatele. Kvalita UX je tu otázkou rovnosti a občanské důvěry: špatně navržená žádost o dávku může někomu odepřít jídlo nebo bydlení, ne proto, že by na ně neměl nárok, ale proto, že nedokázal dokončit formulář.

## Klíčové zásady

- Navrhujte pro skutečné lidi, kteří dělají skutečné úkoly ve skutečných podmínkách, ne pro idealizovaného uživatele s rychlým připojením a plnou pozorností.
- Výzkum snižuje riziko. Nejlevnější chvíle objevit chybný předpoklad je dřív, než na něm začnete stavět.
- Uživatelé vám neumějí spolehlivě říct, co udělají; pozorujte chování, ne jen deklarované preference.
- Soustřeďte se na práci, kterou se uživatel snaží udělat, ne na funkci, kterou chcete dodat.
- Konzistence je funkce: soudržný mentální model napříč produktem snižuje kognitivní zátěž.
- [Přístupnost](https://en.wikipedia.org/wiki/Accessibility) a inkluze jsou součástí dobré UX od začátku, ne pozdějším průchodem kvůli souladu.
- Kvalitativní a kvantitativní metody odpovídají na různé otázky; používejte obě.
- Malý, častý výzkum poráží vzácné, těžkopádné studie.

## Doporučení

### Zaveďte průběžný výzkum smíšenými metodami

Usilujte o lehkou, ale nepřetržitou výzkumnou praxi místo občasných velkých studií. Rozhovory odhalují motivace a mentální modely. [Testování použitelnosti](https://en.wikipedia.org/wiki/Usability_testing) ukazuje, kde návrhy selhávají; pět až osm účastníků na kolo vyplaví většinu závažných problémů. Průzkumy měří postoje ve velkém, ale neumějí vysvětlit „proč“. Analytika a instrumentace ukazují, co lidé v celé populaci skutečně dělají. Spárujte kvalitativní metodu (proč) s kvantitativní (kolik), aby byla zjištění vysvětlená i změřená. A veďte výzkumné úložiště, aby poznatky zůstaly prohledatelné a znovu použitelné napříč týmy, místo aby se ztratily na slidech jednoho squadu.

### Modelujte uživatele pomocí person, map cesty a jobs-to-be-done

Sestavte malou sadu person založených na důkazech, které zachycují cíle, kontexty a omezení, ne demografické karikatury. Potřeby rámujte jako „práce, kterou je třeba udělat“ (jobs-to-be-done), základní výsledek, kterého se uživatel snaží dosáhnout, ne funkci („když přijdu o práci, chci rychle pochopit, na jakou podporu mám nárok, abych mohl dál platit nájem“). Udržuje to pozornost na výsledcích, ne na funkcích. Mapy cesty zakreslují celý zážitek napříč kanály a v čase a odhalují mezery a předávky, které žádná jediná obrazovka neukáže. U služeb s těžkým zázemím (call centra, úředníci, vyřizování) použijte [plány služeb](https://en.wikipedia.org/wiki/Service_blueprint) (service blueprints), které propojují zážitek na jevišti se systémy a lidmi za ním.

### Informační architekturu navrhujte záměrně

Informační architektura (IA) je to, jak jsou obsah, funkce a navigace uspořádány a pojmenovány. Pomocí [card sortingu](https://en.wikipedia.org/wiki/Card_sorting) a tree testingu odvoďte tuto strukturu z mentálních modelů uživatelů, ne z organizačního schématu. Častým selháním velkých organizací je vystavit vnitřní hranice oddělení jako navigaci nejvyšší úrovně. Zaveďte řízený slovník, aby týž pojem měl všude týž název. [Návrh interakce](https://en.wikipedia.org/wiki/Interaction_design) pak definuje chování okamžik po okamžiku: stavy, zpětnou vazbu, zotavení z chyb a tok mezi kroky.

### Design thinking uplatňujte pragmaticky

Model dvojitého diamantu (rozbíhat a pak sbíhat, abyste definovali správný problém, a pak rozbíhat a sbíhat, abyste navrhli správné řešení) je užitečný rámec. Berte ho ale jako způsob myšlení, ne jako tuhý proces s branami. V praxi provozujte těsné smyčky: zformulujte hypotézu, načrtněte, otestujte s hrstkou uživatelů a učte se během dnů. Těžší objevování si nechte na opravdu nové nebo vysoce rizikové problémy. A pozor na „inovační divadlo“, kdy workshopy vyrobí lepicí papírky, ale žádnou dodanou změnu.

### Začleňte UX do dodávek

Designéry a výzkumníky začleňte do dodávacích týmů, místo abyste provozovali oddělené „oddělení UX“, které předává specifikace přes zeď. Zjištění výzkumu udělejte trvalým vstupem do prioritizace. Do definice hotového vložte brány kvality UX, například měřítka použitelnosti a kontroly přístupnosti. A sledujte metriky výsledků (úspěšnost úkolů, čas na úkol, chybovost, spokojenost) hned vedle dodávacích metrik.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Průběžný objevovací výzkum | Zachytí problémy brzy, buduje sdílené porozumění | Trvalé náklady, potřebuje náborovou pipeline a zkušené lidi |
| Těžkopádný výzkum předem | Hluboký vhled před velkou investicí | Pomalý, může zdržet učení, které odhalí jen dodání |
| Rozhodnutí jen z analytiky | Škáluje, objektivní, po instrumentaci levné | Vysvětlí co, ne proč; slepé vůči neuživatelům a okrajovým případům |
| Persony a mapy cesty | Sladí mnoho týmů na jednom modelu uživatele | Zastarávají, bez obnovy daty se mohou stát fikcí |
| Začlenění designéři | Rychlá zpětná vazba, sdílené vlastnictví | Těžší udržet konzistentní řemeslo napříč mnoha týmy |

Každá organizace vyvažuje investici do výzkumu proti rychlosti dodávek. Chybou je brát to jako buď, anebo. Produktivní postoj je úměrnost: více objevování věnujte rozhodnutím, která je drahé vrátit (jádrová IA, hlavní toky, volby platformy), a méně detailům, které později snadno změníte. Cena výzkumu je téměř vždy malá vedle ceny dobře postavené špatné věci.

## Otázky k diskusi s týmem

1. **Kdo vlastní sdílenou informační architekturu a řízený slovník a co se stane, když se tým chce odchýlit?** V měřítku je nejčastějším selháním nechat každý squad vystavit vlastní strukturu organizačního schématu a vlastní názvy pro týž pojem, takže produkt skončí se třemi slovy pro jednu věc a s navigací zrcadlící oddělení místo úkolů uživatelů. Rozhodněte nyní, zda jsou IA a slovník vlastněny centrálně, odvozeny z card sortingu a tree testingu místo vnitřní politiky, a jak tým požádá o změnu. V podnikovém a státním prostředí na tom záleží víc, protože uživatelé, kteří nemohou odejít, za nesoudržnost platí školením, tikety podpory a chybami, ne odchodem. Přineste jako důkaz současný seznam zdvojených termínů a protichůdných toků. Neumíte-li jmenovat vlastníka, je to váš první úkol.

2. **Jaká je naše pipeline pro nábor účastníků výzkumu a dosahuje na uživatele s asistovaným přístupem, nízkou jistotou a neuživatele digitálních služeb?** Průběžné objevování funguje, jen když se dostanete před skutečné uživatele každý týden, a nejhůře se nabírají často ti, kdo službu potřebují nejvíc: lidé v krizi, na starých zařízeních nebo ti, kdo se běžně spoléhají na pomoc. Testování jen se sebejistými, připojenými dobrovolníky dává lichotivý, ale falešný obraz, zejména u veřejných služeb, kde je rovnost přístupu celým smyslem. Dohodněte se, kdo řídí nábor, jaké pobídky nabízíte a jak pozorujete sezení s asistovaným přístupem, aniž byste zranitelnému člověku přidali zátěž. Přineste demografii účastníků z posledních tří studií a porovnejte ji se skutečnou uživatelskou základnou. Vychyluje-li se k snadno dosažitelným, napravte pipeline dřív, než zjištěním uvěříte.

3. **Které brány kvality UX patří do naší definice hotového a jak zabráníme, aby se staly divadlem?** Začlenění designérů a výzkumníků se vyplácí, jen když je výzkum trvalým vstupem do prioritizace a kontroly použitelnosti a přístupnosti skutečně blokují dodání příběhu, ne sada slidů, na které všichni kývnou a ignorují ji. Vyberte konkrétní metriky výsledků, které budete sledovat vedle dodávacích: úspěšnost úkolů, čas na úkol, chybovost a spokojenost. Rizikem je výzkum prováděný k ospravedlnění už přijatých rozhodnutí, proto se dohodněte, kdo může na bráně UX vetovat spuštění a jaký důkaz přebije názor vedoucího. Přineste nedávnou funkci a ptejte se, zda její výzkum rozhodnutí změnil, nebo ho jen ozdobil. Neposunou-li zjištění nikdy roadmapu, jsou vaše brány kosmetické.

4. **Jak zabráníme, aby naše persony, mapy cesty a IA zchátraly ve fikci, když je výzkum, který je vytvořil, rok starý?** Sdílené modely jsou tím, co umožňuje desítkám týmů navrhovat k jednomu soudržnému zážitku, ale fungují, jen dokud popisují skutečné uživatele, a v okamžiku, kdy se persona stane artefaktem citovaným k vyhrávání sporů místo shrnutím důkazů, aktivně škodí. Rozhodněte, kdo vlastní obnovu každého modelu, v jakém rytmu a proti jakým datům (čerstvé rozhovory, analytika, témata podpory), a dohodněte viditelné datum „naposledy ověřeno“, aby zastaralé modely byly zřejmé. Protiúvahou jsou náklady: neustálá obnova všeho je plýtvání, proto frekvenci obnovy važte na to, jak rychle se daná část uživatelské základny nebo cesty skutečně mění. Přineste původ svých současných hlavních person a ptejte se, kdy byla každá naposledy ověřena se skutečným uživatelem. V podnikovém a státním prostředí, kde se uživatelská základna vázaná nebo veřejná posouvá pomalu, ale závažně (stárnoucí obyvatelstvo, nová dávka, přechod na jiná zařízení), může model tiše zastarávající roky řídit investice k uživatelům, kteří už neexistují.

5. **Kde v našem procesu žije přístupnost a dokážeme, že ji vydání splňuje před dodáním, ne až po stížnosti?** Brát přístupnost jako pozdní průchod kvůli souladu je jak nejčastější, tak nejdražší selhání, protože dodělávat sémantiku, pořadí fokusu a kontrast do hotového rozhraní stojí mnohem víc než je navrhnout předem. Rozhodněte, jakým standardem se vážete (například WCAG, Web Content Accessibility Guidelines), zda je shoda blokující branou v definici hotového a kdo odpovídá, když se nepřístupná funkce dostane do produkce. Napětí je rychlost versus inkluze a týmy pod tlakem termínů potichu vypustí kontroly, které nejsou vynucené. Přineste poslední audit, automatizované a ruční pokrytí za ním a počet problémů s přístupností nalezených po vydání místo před ním. Zejména pro stát to není volitelná zdvořilost: často je to zákonná povinnost a věc rovnosti, protože veřejná služba, která vylučuje uživatele s postižením nebo s asistovaným přístupem, selhala ve svém jádrovém, ne vedlejším účelu.

6. **Když se naše analytika a kvalitativní výzkum neshodnou, jak rozhodneme, čemu věřit, a kdo rozsuzuje?** Velké organizace hromadí jak dashboardy ukazující, co dělají tisíce uživatelů, tak rozhovory vysvětlující, proč se hrstka chová, jak se chová, a obojí bude běžně ukazovat opačnými směry: tok s vysokým dokončením, který lidi potichu ponižuje, nebo funkci, kterou uživatelé na sezeních chválí, ale ve velkém se jí nedotknou. Předem se dohodněte, jak triangulovat, na kterou otázku se každé metodě věří (analytika na velikost a dosah, výzkum na příčinu a význam) a kdo má pravomoc rozhodnout, když se střetnou. Rizikem je vybírat zdroj, který lichotí už zvolenému plánu. Přineste konkrétní nedávný rozpor a projděte, jak byl skutečně vyřešen. V podnikovém a veřejném prostředí jsou sázky ostřejší, protože analytika systematicky podhodnocuje právě ty, na nichž nejvíc záleží: neuživatelé, odcházející a ti s asistivní technologií se v trychtýři objevují zřídka, takže věřit jen číslům může vyloučené udělat neviditelnými.

## Pohled podle sektoru

**Startup.** Nemáte výzkumníka ani čas na úložiště, proto udělejte z výzkumu zvyk zakladatelů: posaďte se odpoledne vedle pěti skutečných uživatelů, než postavíte další věc. Formální persony a mapy cesty vynechte; sdílené porozumění té jedné práci, kterou řešíte, obnovované týdenním pozorováním lidí, poráží dokumentaci, kterou nikdo neudržuje. Vaší výhodou je, že celý tým vstřebá poznatek ve stejný den, kdy se objeví, proto tuto rychlost chraňte a odolejte obřadům.

**Malá firma.** Bez specialisty na UX a s napjatým rozpočtem se opřete o konvence, které vaši uživatelé už znají, místo abyste vymýšleli vlastní, a kupujte nástroje s rozumnými výchozími hodnotami místo navrhování toků od nuly. Levný a hodnotný výzkum dělejte sami: hrstka sezení testování použitelnosti přes videohovor a pročtení tiketů podpory vyplaví většinu závažných problémů. Základy přístupnosti (kontrast, popisky, ovládání klávesnicí) berte jako samozřejmost, kterou získáte z dobré knihovny komponent, ne jako projekt, který obsazujete.

**Podnik.** Jádrovým problémem je soudržnost napříč mnoha týmy, proto investujte do sdílených základů: vlastněných person, udržovaných map cesty, řízeného slovníku a zdokumentované informační architektury, k nimž squady navrhují, ne kolem nich. Designéry a výzkumníky začleňte do dodávacích týmů, ale řemeslo řiďte centrálně, aby se produkt neroztříštil do nekonzistentních dialektů. Financujte výzkumné úložiště a brány kvality v definici hotového a metriky výsledků UX sledujte jako portfolio, aby lokální optimalizace žádného týmu nezhoršila celek.

**Státní správa.** Přístupnost a rovnost přístupu jsou povinnosti, ne preference, proto držte vydání k publikovanému standardu a zkoumejte s celou šíří veřejnosti, včetně uživatelů s asistovaným přístupem, nízkou jistotou a neuživatelů digitálních služeb. Zadávání zakázek a transparentnost utvářejí dodávání: zveřejněte zásady návrhu a výzkumné metody, služby strukturujte kolem životních událostí občanů místo vnitřních oddělení a uchovávejte důkazy testování pro audit. Protože uživatelé často nemají alternativního poskytovatele, tok, který nedokončí, odpírá službu, proto berte dokončení nejhůře dosažitelným uživatelem jako skutečné měřítko úspěchu.

## Příklady

**Startup.** Čtyřčlenný startup stavějící plánovací nástroj pro malé ordinace měl silné názory na to, co recepční potřebují, ale žádný důkaz. Než napsali další funkce, zakladatelé se vedle pěti recepčních posadili, každému na odpoledne, a sledovali, jak pracují. Zjistili, že skutečnou bolestí není rychlost rezervace, ale dvojité rezervace kvůli matoucímu kalendářnímu zobrazení, o které se při dřívějších prodejních hovorech nikdo nezmínil. Přerámování produktu kolem té jedné práce a načrtávání a testování oprav se stejnými pěti lidmi během týdne proměnily stagnující zkušební provoz v první platící zákazníky.

**Podnik.** Nadnárodní banka sloučila sedm regionálních vnitřních nástrojů pro poskytování úvěrů do jedné platformy. Místo slučování sad funkcí tým provedl mapování cest a tvorbu plánů služeb s úvěrovými analytiky napříč regiony. Zjistil, že „regionální rozdíly“, které všichni předpokládali, jsou většinou nekonzistentní terminologie a pořadí obrazovek, ne skutečné rozdíly v procesu. Sjednocená IA a sdílený slovník výrazně zkrátily dobu školení analytiků a snížily chyby zpracování, protože zaměstnanci nyní sdíleli jeden mentální model.

**Státní správa.** Národní daňový úřad přepracovávající online službu podávání provedl moderované testování použitelnosti s poplatníky různého věku, zařízení a úrovně digitální jistoty a navíc pozorování asistovaného přístupu u lidí, kteří se běžně spoléhají na pomoc. Testování ukázalo, že nadpisy sekcí plné žargonu vedly lidi k opuštění nebo chybnému podání. Přerámování obsahu kolem „prací“ poplatníků a přestavba IA kolem životních událostí místo vnitřních daňových kódů zvýšily úspěšné samoobslužné dokončení a snížily objem volání na call centrum, což přímo snížilo náklady na obsluhu a zlepšilo rovnost přístupu.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost UX pochází ze tří pák: větší úspěšnost (více uživatelů dokončí cenné úkoly), nižší náklady na obsluhu (méně kontaktů podpory, méně školení, méně chyb) a méně předělávek (zachycení špatných směrů před stavbou). V podnikovém prostředí, kde uživatelé nemohou odejít, se výnos projevuje jako produktivita a méně chyb, ne konverze; pár sekund ušetřených na transakci u tisíců zaměstnanců se složí do velkých ročních úspor.

Celkové náklady vlastnictví musí zvážit cenu přijetí proti ceně nepřijetí. Náklady přijetí jsou dobře vidět: výzkumníci a designéři, nábor a pobídky pro účastníky, nástroje a čas v plánu. Cena nepřijetí je větší, ale hůř viditelná: opuštěné transakce, režie podpory a školení, drahé pozdní přepracování, neúspěšná spuštění a reputační nebo právní expozice, když veřejné služby vylučují lidi. Protože jsou tyto náklady rozprostřeny po rozpočtech podpory, školení a provozu, ne v produktové linii, vedení je často podceňuje.

Při přesvědčování vedení navažte UX na metriky, které vedoucí už sledují: míry dokončení a konverze, náklad na transakci, objem tiketů podpory, dny školení a míry chyb a předělávek. Proveďte malý instrumentovaný pilot s měřitelným stavem před a po a pak ho extrapolujte na portfolio. Rámování výzkumu jako snížení rizika u nevratných rozhodnutí obvykle rezonuje s lidmi od financí a správy.

## Antivzory a úskalí

- **Design řízený HiPPO:** rozhodnutí podle názoru nejlépe placeného člověka místo důkazů.
- **Výzkumné divadlo:** studie prováděné k ospravedlnění už přijatých rozhodnutí se zjištěními ignorovanými.
- **Persony jako fikce:** vymyšlené profily nikdy neověřené se skutečnými uživateli, používané k vyhrávání sporů.
- **Organizační schéma jako IA:** navigace zrcadlící vnitřní oddělení místo úkolů uživatelů.
- **Výzkum velkým třeskem:** vzácné, drahé studie, které přijdou příliš pozdě, aby něco změnily.
- **Testování jen šťastné cesty:** ignorování chybových stavů, okrajových případů a uživatelů ve stresu.
- **Design jako poslední nátěr:** přizvat UX jen k tomu, aby hotové sestavení „pěkně vypadalo“.
- **Ignorování asistovaných a nedigitálních uživatelů:** navrhování jen pro sebejisté, připojené uživatele.

## Model zralosti

**Úroveň 1: Zahájení.** Žádná vyhrazená praxe UX. Rozhodnutí se dělají podle názorů a instinktu nejlépe placeného člověka. Výzkum, pokud vůbec, je ad hoc a reaktivní, vyvolaný nepovedeným spuštěním. Toky a terminologie jsou mezi týmy nekonzistentní a celý zážitek nikdo nevlastní.

**Úroveň 2: Rozvoj.** Některé týmy mají designéry a občas provádějí testování použitelnosti a existuje pár person nebo map cesty, ale praxe se mezi squady široce liší a neudržuje se. UX se bere jako fáze, ne jako nepřetržitá disciplína, a pod tlakem termínů se často obchází. Dobrá práce se děje v kapsách, ale nesčítá se napříč produktem.

**Úroveň 3: Standardizace.** Průběžný výzkum smíšenými metodami napájí prioritizaci a sdílené persony, mapy cesty a IA s řízeným slovníkem jsou zdokumentované a používané napříč týmy. Brány kvality UX, včetně měřítek použitelnosti a kontrol přístupnosti, sedí v definici hotového a vynucují se v celé organizaci. Prohledatelné výzkumné úložiště udržuje poznatky znovu použitelné, ne uvězněné na slidech jednoho squadu.

**Úroveň 4: Řízení.** Praxe se měří proti základním hodnotám, ne jen provozuje. Sledujete úspěšnost úkolů, čas na úkol, chybovost, spokojenost a shodu s přístupností jako odsouhlasené metriky, stanovujete cíle a sledujete je napříč vydáními. Vzorky účastníků výzkumu se ověřují proti skutečné uživatelské základně, aby zjištění byla reprezentativní, brány kvality hlásí míry průchodu místo názorů a cena výzkumu se váží proti změřenému snížení kontaktů podpory, školení a předělávek. Rozhodnutí dodat nebo zadržet stojí na důkazech proti těmto základním hodnotám.

**Úroveň 5: Orchestrace.** Výzkum je průběžný, vázaný na výsledky a integrovaný s plánováním produktu, obchodu a rizik v celé organizaci. Týmy provádějí řízené experimenty, uzavírají smyčku od poznatku přes dodanou změnu ke změřenému účinku a vyřazují nebo přehodnocují modely uživatelů, jak se posouvá populace a její cesty. Základ UX se průběžně přizpůsobuje: persony, cesty, IA a standardy se obnovují na důkazech a organizace přehodnocuje, kam investuje objevování, jak se mění vratnost a riziko.

## Náměty k diskusi

- Kolik objevování „stačí“, než se přihlásíte ke směru, a kdo rozhoduje?
- Jak udržet persony a mapy cesty živé, aby se nestaly zastaralými artefakty?
- Když se kvantitativní analytika a kvalitativní výzkum neshodnou, čemu věříte a proč?
- Jak by velká organizace měla vyvážit centrální standard UX s autonomií každého týmu?
- Jaký je správný způsob, jak zkoumat služby používané lidmi v krizi, aniž byste jim přidali zátěž?
- Jak měřit ROI výzkumu, který zabrání chybě, kterou jste proto nikdy neudělali?

## Hlavní poznatky

- UX je způsob práce od začátku, ne výzdoba na konci.
- Kombinujte kvalitativní metody (proč) s kvantitativními (kolik).
- Uživatele modelujte personami založenými na důkazech, mapami cesty, jobs-to-be-done a plány služeb.
- Informace uspořádejte kolem mentálních modelů uživatelů, ne kolem organizačního schématu.
- Design thinking berte jako pragmatický způsob myšlení s těsnými učicími smyčkami, ne jako tuhý proces.
- Cena výzkumu je malá ve srovnání s cenou postavení špatné věci.
- V podnikovém a státním prostředí se kvalita UX přímo promítá do produktivity, nákladů na obsluhu a rovnosti přístupu.

## Reference a další četba

- Don Norman, *The Design of Everyday Things*
- Steve Krug, *Don't Make Me Think*
- Erika Hall, *Just Enough Research*
- Kim Goodwin, *Designing for the Digital Age*
- Louis Rosenfeld, Peter Morville, and Jorge Arango, *Information Architecture: For the Web and Beyond*
- Clayton Christensen et al., *Competing Against Luck* (jobs-to-be-done)
- Alan Cooper, *The Inmates Are Running the Asylum*
- Jakob Nielsen, *Usability Engineering*
- UK Government Digital Service, *Service Manual* and *Design Principles*
- U.S. General Services Administration, *18F Methods* and the *U.S. Web Design System* research guidance
- Nielsen Norman Group, research method articles and reports
