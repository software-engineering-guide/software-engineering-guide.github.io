# 2.19 Refaktorování a technický dluh

## Přehled a motivace

[Refaktorování](https://en.wikipedia.org/wiki/Code_refactoring) je změna vnitřní struktury kódu bez změny toho, co dělá navenek. Přejmenujete proměnnou, rozdělíte dlouhou funkci, vyčleníte třídu, zhroutíte spleť podmínek do něčeho, co čtenář dokáže sledovat, a program se chová přesně jako předtím. Ta poslední část je celá disciplína. Refaktorování z definice zachovává chování a v okamžiku, kdy měníte i chování, už nerefaktorujete, ale děláte dvě rizikové věci naráz a každou skrýváte za druhou. Tato kapitola s nimi záměrně zachází jako s oddělenými činy, protože právě v záměně obou se většina refaktorování pokazí.

Ve velkém týmu na tom záleží víc než u samostatného vývojáře, protože kód, který uklízíte, čtou stovky jiných lidí, závisí na něm a bojí se na něj sáhnout. Refaktorování udržuje sdílenou kódovou bázi obyvatelnou napříč lety a fluktuací. Přímo souvisí s konstrukcí softwaru (kapitola 2.9), kde se určuje každodenní kvalita kódování, a se strategií testování (kapitola 2.4), která je záchrannou sítí, jež refaktorování vůbec činí bezpečným. Souvisí i s těžší otázkou [technického dluhu](https://en.wikipedia.org/wiki/Technical_debt): nahromaděných nákladů zkratek, stárnoucích návrhů a odloženého úklidu, které zpomalují každou budoucí změnu. Refaktorování je hlavní způsob, jak tento dluh splácíte, a proto obě témata patří do jedné kapitoly.

V podnikovém a státním prostředí sázky rostou. Tyto systémy jsou dlouhověké, často desítky let staré a často pod režimy auditu a řízení změn, které každou změnu kódu berou jako řízenou událost. Systém dávek pro občany prostě přes dlouhý víkend nepřepíšete; modernizujete ho po malých, vratných a doklady podložených krocích, a přesně to vám dává ukázněné refaktorování. Koordinace této práce napříč mnoha týmy a dlouhověkými systémy (kapitola 10.4) je jednou z určujících výzev velkého inženýrství a její zvládnutí špatně je způsob, jak organizace skončí zmrzlé, neschopné měnit software, kterému už nerozumí.

## Klíčové zásady

- Refaktorování zachovává chování; měníte-li, co kód dělá, je to jiná změna, provedená zvlášť.
- Důvěryhodná testovací sada je předpokladem bezpečného refaktorování, ne volitelný doplněk.
- Pracujte po malých, pojmenovaných, vratných krocích a po každém udržujte kód funkční.
- Technický dluh zviditelněte a sledujte, a jeho splácení financujte jako stálou kapacitu, ne hrdinské výkony.
- Refaktorujte kód, který už měníte, kde si úklid vydělá na sebe.
- Ne každý dluh se vyplatí splácet; stabilní, zřídka dotčený nebo brzy vyřazovaný kód můžete nechat být.
- Vnitřní kvalitu měřte, abyste informovali úsudek, nikdy jako cíl k obcházení.

## Doporučení

### Refaktorování a změnu chování držte striktně oddělené

Než začnete, rozhodněte, které z obojího děláte, a nikdy je nesměšujte v jednom commitu. Když refaktorujete, testy, které prošly předtím, musí projít potom beze změny, protože pozorovatelné chování se nepohnulo. Když měníte chování, udělejte to jako samostatný commit s vlastními testy. Důvod je praktický: rozbije-li něco smíšená změna, nepoznáte, zda chybu zavedla vaše restrukturalizace, nebo změna chování, a při revizi kódu (kapitola 2.5) recenzent neumí čistě uvažovat ani o jedné polovině. Zvyk, který funguje, je pravidlo dvou klobouků Martina Fowlera: vždy máte na hlavě buď refaktorovací, nebo funkční klobouk, víte který a měníte ho záměrně. Oddělené commity navíc dělají historii [správy verzí](https://en.wikipedia.org/wiki/Version_control) čitelnou, takže inženýr, který selhání půlí, může s jistotou přeskočit čistě refaktorovací commity.

### Než začnete restrukturalizovat, zřiďte důvěryhodnou záchrannou síť

Refaktorování bez testů je jen editace a doufání. Než přestavíte cokoli závažného, potřebujete sadu, které věříte, že zachytí změnu chování, pokud ji způsobíte, což je jádro argumentu strategie testování (kapitola 2.4). U kódu, který už dobré pokrytí má, spusťte testy, refaktorujte po malých krocích a po každém je spusťte znovu. U starého kódu bez testů je poctivým tahem nejdřív napsat [charakterizační testy](https://en.wikipedia.org/wiki/Characterization_test). Charakterizační test netvrdí, co by kód měl dělat; zachycuje, co skutečně dělá právě teď, i s jeho zvláštnostmi, takže jakákoli změna chování se projeví jako selhávající test. Michael Feathers tento přístup popularizoval právě pro situaci, v níž velké organizace žijí: kód, který funguje, záleží na něm a nemá testy. Jakmile je současné chování přibité, můžete pod ním bezpečně refaktorovat a teprve pak nahoře měnit chování.

### Naučte se rozpoznávat pachy kódu a uplatňujte malá pojmenovaná refaktorování

[Pach kódu](https://en.wikipedia.org/wiki/Code_smell) (code smell) je povrchový příznak, že pod ním možná něco vyžaduje pozornost: funkce příliš narostlá, třída, která ví příliš mnoho, duplicitní logika, dlouhý seznam parametrů, jména, která lžou o tom, co dělají. Pach je nápověda, ne verdikt, takže ho vyšetřujete, ne slepě poslechnete. Odpovědí je malé pojmenované refaktorování z Fowlerova katalogu: Extract Function, Rename Variable, Move Method, Replace Conditional with Polymorphism a desítky dalších. Hodnota pojmenovaných tahů je v tom, že každý je malý, pochopený, mechanicky bezpečný a často přímo podporovaný vaším IDE. Velká zlepšení skládáte z mnoha drobných spolehlivých kroků a kód po celou dobu držíte zelený, místo abyste udělali jeden velký skok, který neumíte ověřit.

### Dávejte přednost příležitostnému refaktorování a kampaně si nechte pro skutečnou strukturální potřebu

Většina refaktorování by měla být příležitostná, složená do práce, kterou už děláte. Vystihuje to skautské pravidlo: nechte kód o trochu čistší, než jste ho našli. Když se dotknete souboru, abyste přidali funkci nebo opravili chybu, ten kout už chápete a malé úklidy se v něm časem skládají, aniž by potřebovaly něčí povolení nebo zvláštní rozpočet. Plánované refaktorovací kampaně, kdy tým zastaví práci na funkcích, aby přestavěl velkou oblast, jsou někdy nutné, ale drahé, těžko plánovatelné proti produktovému tlaku a riskantní, je-li oblast špatně testovaná. Kampaně si nechte na strukturální problémy, na které příležitostný úklid nedosáhne, a argumentujte doklady o nákladech změn, které platíte. Dávejte přednost stálému kapání drobných úklidů; je trvanlivější než občasný hrdinský přepis.

### U velkých strukturálních změn použijte vzor strangler fig

Když je třeba vyměnit celý subsystém, nepokoušejte se o přepis velkým třeskem, který běží rok a sloučí se na konci; tak modernizační projekty umírají. Použijte [vzor strangler fig](https://en.wikipedia.org/wiki/Strangler_fig_pattern), který Martin Fowler pojmenoval po liáně, jež obroste strom a postupně ho nahradí. Před starý systém postavíte fasádu, po jednom řezu funkčnosti směrujete za ní na nový kód, ověříte ho v produkci a opakujete, dokud starý systém není úplně obklopený a lze ho odstranit. Každý řez je malý, dodatelný a vratný, takže riziko zůstává ohraničené a hodnota přichází průběžně. Blízký příbuzný, branch by abstraction, dělá totéž uvnitř jediné kódové báze: nad tím, co chcete nahradit, zavedete abstrakční vrstvu, novou implementaci postavíte za ní, zatímco obě koexistují, spotřebitele postupně přepínáte a starou implementaci smažete, až na ní nic nezávisí. Obojí nechává [starší systém](https://en.wikipedia.org/wiki/Legacy_system) se vyvíjet za života, což je jediný druh modernizace, který si většina velkých organizací skutečně může dovolit.

### Technický dluh berte jako portfolio a zviditelněte ho

Metafora dluhu, kterou razil Ward Cunningham, odděluje dvě věci: jistinu (samotný neuklizený kód nebo zkratku) a úrok (námahu navíc, kterou kvůli ní platí každá budoucí změna). Ne každý dluh je stejný. Fowlerův kvadrant ho třídí podle dvou os: záměrný proti nechtěnému a obezřetný proti lehkomyslnému. Obezřetně záměrný dluh („dodáme teď, uklidíme v příštím sprintu a cenu známe“) je legitimní obchodní rozhodnutí. Lehkomyslně nechtěný dluh („co je to návrhový vzor?“) je prostě poškození. Úkolem řízení, které souvisí s rozhodováním a správou (kapitola 1.5) a jejím zacházením s dluhem jako portfoliem, je dluh zviditelnit, aby šlo o něm uvažovat: významné položky sledujte tam, kde žije práce, kód označujte a zaznamenávejte úrok, který platíte, aby splácení soutěžilo o kapacitu na dokladech, ne podle toho, kdo si stěžuje nejhlasitěji. Dluh, který nevidíte, neřídíte.

### Splácení financujte jako stálou kapacitu, ne hrdinské výkony

Selháním je brát úklid jako něco, co uděláte, „až se věci uklidní“, což je nikdy. Trvanlivý vzorec je pevná, chráněná kapacita na splácení: výslovný díl každého cyklu nebo trvalá dohoda, že úklid jede spolu s funkční prací v téže oblasti. Nefunguje periodický hrdinský sprint, v němž někdo spálí víkend na opravu všeho, protože je neudržitelný, nezrecenzovaný a obvykle se sám rozpadne. Stálá kapacita drží splátky úroků nízké a brání cyklu boomu a krachu, kdy dluh narůstá, dokud krize nevynutí drahý přepis. Je to závazek řízení stejně jako inženýrská praxe a patří do toho, jak plánujete údržbu softwaru (kapitola 3.7) po celou dobu života systému.

### Vnitřní kvalitu měřte, ale nedovolte, aby se měření stalo cílem

Vnitřní kvalitu můžete měřit signály jako [cyklomatická složitost](https://en.wikipedia.org/wiki/Cyclomatic_complexity) (počet nezávislých cest funkcí), duplicita, pokrytí testy, míra selhání změn a doba trvání změn v podezřelých oblastech. Tato čísla jsou užitečná pro nalezení míst, kde se dluh soustředí, a sledování trendu v čase. Nebezpečím je Goodhartův zákon: stane-li se míra cílem, přestane měřit cokoli skutečného. Nařiďte číslo pokrytí a dostanete testy, které nic netvrdí; odměňte nízké skóre složitosti a dostanete logiku rozmazanou po více funkcích, aby metriku obešla. Metriky používejte k zahájení rozhovorů a nalezení horkých míst a nikdy nepřipojujte metriku kvality k bráně, kterou mají lidé motivaci obcházet.

### Vězte, kdy nerefaktorovat

Refaktorování je investice a některý kód se nikdy nesplatí. Je-li modul stabilní, zřídka dotčený a pochopený natolik, že ho při vzácné potřebě změníte, je jeho úklid námaha na úrok, který jste neplatili. Je-li kód určen k vyřazení, refaktorování je leštění toho, co zanedlouho zahodíte. Kázní je utrácet úklidový rozpočet tam, kde jsou změny časté a bolestivé, kde se snížení úroku skutečně skládá, a tiché kouty nechat být.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
| --- | --- | --- |
| Příležitostné refaktorování (skautské pravidlo) | Levné, průběžné, bez zvláštního rozpočtu, skládá se časem | Nerovnoměrné pokrytí; horké soubory se zlepšují, studené hnijí |
| Plánovaná refaktorovací kampaň | Opraví strukturální problémy, na které úklid nedosáhne | Drahá; soutěží s funkcemi; riskantní bez dobrých testů |
| Strangler fig / branch by abstraction | Postupné, vratné, systém běží, riziko ohraničené | Na papíře pomalejší než přepis; vyžaduje kázeň k dokončení |
| Přepis velkým třeskem | Čistý list; bez starých omezení | Vysoká míra neúspěchu; dlouho bez hodnoty; mezery v chování |
| Záměrný obezřetný dluh | Dodá hodnotu teď; výslovná plánovaná splátka | Zlehkomyslní, pokud splátka nikdy nepřijde na řadu |
| Kvalita hlídaná metrikami | Objektivní, viditelná, chytí posun brzy | Zve k obcházení; trestá nuance; může zhoršit skutečnou kvalitu |

Ústředním napětím je rychlost teď proti měnitelnosti později a je skutečné. Dodat zkratku může být správné, je-li termín opravdový a dluh obezřetný a sledovaný. Chybou je předstírat, že dluh je zadarmo, nebo ho nechat neviditelně narůstat, dokud systém není příliš drahý na změny. Vyřešíte to tím, že směnu pokaždé učiníte výslovnou: pojmenujte dluh, odhadněte úrok, rozhodněte záměrně a rozhodnutí zaznamenejte, aby splácení šlo naplánovat, ne zapomenout. Tým, který si půjčuje vědomě a splácí stále, zůstává rychlý roky; tým, který si půjčuje naslepo, se zastaví.

## Otázky k diskusi s týmem

1. **Jak bráníme tomu, aby refaktorování a změna chování prosákly do téhož commitu, a vymáhá to naše revize skutečně?** To je základní kázeň celé kapitoly a nejčastěji porušovaná pod tlakem termínu, protože „ukliďme to, když už tu jsem“ a dodat vše najednou působí efektivně. Cena přijde později: když smíšený commit rozbije produkci, nikdo neřekne, zda to způsobila restrukturalizace, nebo funkce, a půlení historie přestane být důvěryhodné. Přineste hrst nedávných pull requestů a poctivě zkontrolujte, kolik smíchalo oba klobouky. Protilehlým ohledem je tření, protože rozdělit práci do samostatných commitů je trochu víc úsilí na začátku. Odpověď by měla utvořit vaše konvence commitů a kontrolní seznam revizí.

2. **Kde je náš technický dluh, kolik úroků na něm platíme a kdo rozhoduje, co se splatí?** Většina týmů na to neodpoví, což je vlastně problém, protože neviditelný dluh řídí ten, kdo si stěžuje nejhlasitěji, ne místo, kde náklad skutečně vzniká. Zviditelnit ho znamená sledovat významné položky, označovat kód a sbírat doklady, které oblasti zpomalují změny a jsou náchylné k selháním. Protilehlým tahem je, že každá hodina na splácení není hodina na funkcích, takže rozhodnutí musí být portfoliové rozhodnutí s vedením, spojené s tím, jak řídíte inženýrskou práci (kapitola 1.5). Přineste data o míře selhání změn a seznam souborů, na které se všichni bojí sáhnout. Odpověď by se měla změnit v chráněnou, stálou kapacitu na splácení, ne v mlhavý úmysl uklidit, až se věci uklidní.

3. **Které části kódové báze bychom záměrně neměli refaktorovat a jak to poznáme?** Refaktorovat všechno je stejné selhání jako nerefaktorovat nic, protože námaha na úklid stabilního, zřídka dotčeného nebo brzy vyřazovaného kódu je úrok zaplacený za půjčku, kterou jste nedlužili. Úsudek je skutečný: modul může vypadat ošklivě a stejně být špatným místem k investování, pokud ho nikdo nikdy nemění. Přineste data o četnosti změn spolu se signály složitosti, protože průnik vysokého ruchu a vysoké složitosti je tam, kde se úklid skládá, zatímco kód s malým ruchem je obvykle nejlépe nechat být. Protilehlým rizikem je, že „necháme to“ se stane výmluvou, proč nikdy na nic těžkého nesáhnout. Odpověď by vám měla dát výslovný užší seznam horkých míst hodných investice a povolení ignorovat tiché kouty.

4. **Věříme testovací sadě natolik, abychom refaktorovali kód, který nejvíc potřebujeme měnit, a kde bychom nejdřív museli napsat charakterizační testy?** Záchranná síť, které nevěříte, mění refaktorování v editaci a doufání a ve velkém týmu bývá nejděsivější kód ten nejméně testovaný, tedy přesně tam, kde by se úklid nejvíc vyplatil. Přineste data o pokrytí a míře selhání změn pro horká místa a upřímně řekněte, které kritické moduly by vám nedaly žádné varování, kdyby restrukturalizace změnila chování. Protilehlým ohledem je, že psaní charakterizačních testů pro starý kód je pomalá, nevděčná práce, která nedodá žádnou funkci, takže se snadno odkládá navždy. V podnikových a státních systémech pod auditem a řízením změn jsou tyto přibité testy také dokladem, že změna zachovala chování, takže jejich financování je opatřením bezpečnosti i souladu zároveň; odpověď by měla jmenovat, které oblasti dostanou testovací postroj, než na ně kdokoli sáhne.

5. **Když subsystém skutečně potřebuje výměnu, jak rozhodujeme mezi postupným přístupem strangler fig a přepisem a kdo má pravomoc přepisu říct ne?** Přepis velkým třeskem je nejsvůdnější a nejnáchylnější k selhání ze všech možností, protože čistý list na papíře vždy vypadá levněji než život se starými omezeními. Pro velkou organizaci postupná cesta (fasáda, jeden řez po druhém, ověřený v produkci) udržuje systém naživu a ohraničuje riziko, ale je pomalejší, vyžaduje kázeň k dokončení a soutěží s chutí začít znovu. Přineste mapu četnosti změn subsystému, poctivý odhad, jak dlouho by přepis běžel, než by přinesl hodnotu, a mezery v chování, které by paralelní přepis musel uzavřít. Ve státním a regulovaném prostředí víceletý přepis, který se sloučí na konci, pod auditem obvykle nepřežije, takže výchozí odpovědí by měl být strangler fig nebo branch by abstraction a každý přepis by měl být výjimkou, kterou je nutné obhájit doklady.

6. **Jak používáme metriky vnitřní kvality, abychom našli, kde se soustředí dluh, aniž by se z čísla stal cíl, který lidé obcházejí?** Metriky jako složitost, duplicita, pokrytí a míra selhání změn jsou jediný způsob, jak velká organizace vidí napříč kódem, který nikdo jednotlivě nečte, ale jakmile je některá připojena k bráně nebo hodnocení výkonu, nastoupí Goodhartův zákon a číslo přestane měřit cokoli skutečného. Přineste příklady, kde už metrika řídí chování, a ptejte se, zda zahajuje rozhovory, nebo potichu odměňuje testy, které nic netvrdí, a logiku rozmazanou po funkcích, aby se vyhnula prahu. Protilehlým tahem je, že vedení chce jednoduché číslo na dashboard a „použijte úsudek“ se prodává hůř než zelený ukazatel. V podnikových a státních souvislostech, kde metriky napájejí vykazování pro správu, buďte výslovní, že signály kvality informují investice a nacházejí horká místa, ale nikdy neslouží jako brána pro jednotlivce; odpověď by měla nakreslit pevnou čáru mezi měřením k učení a měřením k souzení.

## Pohled podle sektoru

**Startup.** S hrstkou inženýrů a bez rezervy refaktorujte jen příležitostně: v jednom commitu jeden klobouk, aby historie šla půlit, a veďte krátký poctivý seznam záměrných zkratek. Nezahajujte úklidové kampaně ani neleštěte stabilní moduly; vzácnou pozornost věnujte tomu jedinému souboru, kterého se všichni bojí, a charakterizační testy pište jen tam, kde vás změna skutečně děsí. Záměrný viditelný dluh je v této fázi v pořádku; zabíjí vás lehkomyslný neviditelný.

**Malá firma.** Bez vyhrazené platformy nebo specialisty na nástroje a s těsným rozpočtem se opřete o to, co vám IDE a ekosystém jazyka dávají zdarma: automatizované přejmenování a vyčlenění, linter a základní signál pokrytí. Většinu dluhu berte jako něco, co spravujete v běžné práci, ne co si najmete konzultanta opravit, a raději kupte dobře udržované knihovny, než abyste stavěli vlastní a pak je museli refaktorovat. Vzácné placené úsilí si nechte na jediný systém, jehož pomalost vás přímo stojí zákazníky.

**Podnik.** Napříč mnoha týmy je problémem správa portfolia: sdílený registr dluhu, konzistentní označování horkých míst podle četnosti změn a složitosti a chráněný díl kapacity každého týmu na splácení, aby úklid přestal standardně prohrávat s funkcemi. Standardizujte pravidlo dvou klobouků a praxi charakterizačních testů, aby inženýr při přestupu mezi týmy našel tatáž pravidla, a strukturální změny koordinované napříč skupinami provádějte přes strangler fig a branch by abstraction. Metriky kvality nechte informativní, aby dluh nacházely a nebyly v hodnoceních výkonu obcházeny.

**Státní správa.** Dlouhověké systémy pod přísným auditem a řízením změn dělají z ukázněného refaktorování aktivum souladu, nejen inženýrství: striktní oddělení restrukturalizace od změny chování dovolí auditorům přesně vidět, které commity změnily chování a které jen uklidily. Pravidla nákupu a transparentnosti přejí malým, vratným a doklady podloženým krokům před přepisy velkým třeskem, proto za výchozí volte strangler fig s charakterizačními testy, které dokládají zachování chování. Registr dluhu a plán jeho splácení udělejte součástí záznamu o údržbě systému, aby dozorové orgány dostaly potřebnou dohledatelnost.

## Příklady

**Startup.** Šestičlenný startup dodává rychle a ví, že na sebe bere dluh, a tak dělá dobře dvě levné věci. Každý pull request má jeden klobouk: refaktorovací commity jsou oddělené od funkčních, takže historie zůstává půlitelná i při velké rychlosti. A vedou krátký poctivý seznam záměrných zkratek s jednořádkovou poznámkou o úroku každé z nich. Když se platební modul stane souborem, kterého se všichni bojí, tento seznam a jejich historie selhání změn obhájí strávit dva dny vyčleněním čistší hranice. Napíšou charakterizační testy, aby přibili současné chování, pod nimi refaktorují přejmenováním a vyčleněním v IDE a nikdy nesáhnou na stabilní moduly, které nikdo nemění. Dluh, který nesou, je záměrný a viditelný, takže se nikdy nezmění v lehkomyslný.

**Podnik.** Globální logistická firma provozuje patnáct let starý objednávkový systém, který mnoho týmů mění každý týden. Místo přepisu přijmou vzor strangler fig: před monolitem sedí fasáda a po jedné ohraničené schopnosti se přesměrovává na nové služby za ní, ověřené v produkci dřív, než začne další řez. Koordinovat to napříč týmy a dlouhověkým systémem (kapitola 10.4) je ta těžká část, a tak vedou sdílený registr dluhu, označují horká místa podle četnosti změn a složitosti a vyhrazují pevný díl kapacity každého týmu na splácení. Metriky vnitřní kvality informují, kde hledat, ale nikdy neslouží jako brána pro hodnocení výkonu kohokoli, což drží čísla poctivá. Během dvou let se monolit stabilně zmenšuje a žádná jednotlivá změna nikdy neohrozí celý systém.

**Státní správa.** Národní daňový úřad musí modernizovat desítky let starou platformu pro vyměřování pod přísnými pravidly auditu a řízení změn, kde je každá změna kódu řízená a doklady podložená událost. Přepis velkým třeskem je nemožný, proto použijí branch by abstraction: nad starým výpočetním jádrem zavedou abstrakční vrstvu, za ní postaví novou implementaci a spotřebitele přesouvají po jednom daňovém pravidle, každý přesun zdokumentovaný jako malá vratná změna s charakterizačními testy, které dokazují, že chování se nezměnilo. Protože je refaktorování drženo striktně odděleně od jakékoli legislativní změny chování, auditoři přesně vidí, které commity změnily chování a které jen přestavěly. Registr dluhu a plán jeho splácení se stanou součástí záznamu o údržbě systému (kapitola 3.7) a dozorovým orgánům dají potřebnou dohledatelnost.

## Obchodní zdůvodnění: motivace, ROI a TCO

Výnosem refaktorování a splácení dluhu je trvalá schopnost měnit software levně a u většiny systémů je většina nákladů za život údržba, takže se tu z velké části rozhoduje o celkových nákladech vlastnictví. Úrok z technického dluhu se platí v měně, kterou vedení už sleduje: pomalejším dodáváním, vyšší mírou selhání změn, delší dobou zotavení z incidentů a inženýry, kteří se vyhýbají nejděsivějšímu kódu. Když dluh zviditelníte a splácení stabilně financujete, snížíte cenu každé budoucí změny v nejdůležitějších oblastech a vyhnete se cyklu boomu a krachu, kdy zanedbaný dluh vynutí drahý nouzový přepis.

Náklad na zavedení je skromný a hlavně kulturní: zavést pravidlo dvou klobouků, postavit záchrannou síť tam, kde potřebujete refaktorovat, vést registr dluhu a chránit stálý díl kapacity na splácení. Cena zanedbání se potichu skládá. Úrok narůstá s každou změnou, dokud se rychlost nezhroutí a organizace nezjistí, že zmrzla a neumí bezpečně upravit systém, kterému už nerozumí, což je nejdražší výsledek ze všech. Argument vedení předložte tak, že dluh propojíte přímo s metrikami dodávání, které už sledují, a splácení rámujte jako portfoliové rozhodnutí s měřitelným výnosem, ne jako inženýry, kteří žádají o čas na úklid.

## Antivzory a úskalí

- **Směšování refaktorování se změnou chování:** jeden commit dělá obojí, takže rozbití nejde přičíst a historie se stane nedůvěryhodnou.
- **Refaktorování bez záchranné sítě:** přestavba netestovaného kódu a doufání, tedy editace na víru.
- **Přepis velkým třeskem:** výměna fungujícího systému naráz, vzorec s vysokou mírou neúspěchu a dlouhou dobou do hodnoty.
- **Refaktorování jako hrdinský víkend:** nezrecenzovaný, neudržitelný úklid, který se sám rozpadá místo stálé kapacity.
- **Neviditelný dluh:** zkratky, které nikdo nesleduje, takže splácení řídí hlasitost stížností místo skutečného nákladu.
- **Obcházení metrik kvality:** dosažení cíle pokrytí nebo složitosti, zatímco skutečná kvalita klesá, protože se míra stala cílem.
- **Refaktorování špatného kódu:** leštění stabilních nebo brzy vyřazovaných modulů, zatímco skutečná horká místa vás dál stojí.
- **Věčné refaktorování:** nekonečná přestavba, která nikdy nedodá hodnotu, zrcadlový obraz toho, že se nikdy neuklízí.

## Model zralosti

- **Úroveň 1 (Zahájení):** Refaktorování je nahodilé a reaktivní, často smíšené se změnou chování v témže commitu. Důvěryhodná záchranná síť chybí, technický dluh je neviditelný a nesledovaný a úklid probíhá jen v občasných hrdinských výbuších, nebo vůbec.
- **Úroveň 2 (Rozvoj):** Některé týmy oddělují refaktorování od změny chování a opírají se o testy tam, kde jsou, a pojmenovaná refaktorování a charakterizační testy se objevují v kapsách. Praxe je napříč týmy nekonzistentní, o dluhu se mluví a někdy se zaznamenává a splácení nahodile soutěží s funkcemi a obvykle prohrává.
- **Úroveň 3 (Standardizace):** Pravidlo dvou klobouků, charakterizační testy pro starý kód a malá pojmenovaná refaktorování jsou zdokumentovány a očekávány v celé organizaci. Dluh se sleduje ve sdíleném registru, který odděluje jistinu od úroku, a v každém cyklu se plánuje a při revizi vymáhá chráněná kapacita na splácení.
- **Úroveň 4 (Řízení):** Dluh a úklid se měří a řídí daty proti základním hodnotám. Sledujete četnost změn a složitost, abyste nacházeli horká místa, sledujete míru selhání změn a dobu průchodu změn v refaktorovaných oblastech a zaznamenáváte úrok každé významné položky, takže rozhodnutí o splácení stojí na dokladech a o ukončení, nebo investici se rozhoduje podle trendů, ne podle hlasitosti stížností. Signály kvality informují investice, aniž by byly připojeny k branám, které lze obcházet.
- **Úroveň 5 (Orchestrace):** Dluh se řídí jako průběžně přerovnávané portfolio začleněné do plánování produktu a údržby v celé organizaci. Strukturální změny běžně používají strangler fig a branch by abstraction koordinované napříč týmy, splácení je průběžné a sladěné s místy, kde je změna častá a bolestivá, a praxe se přizpůsobuje, jak se mění systém a obraz rizik, takže dlouhověký kód zůstává měnitelný po desítky let.

## Náměty k diskusi

1. Jaké je skutečné, vymáhané pravidlo týmu pro oddělení refaktorování od změny chování a kde se láme pod tlakem termínu?
2. Jak s doklady rozhodujete, který kód si zaslouží úklid a který je nejlépe nechat být?
3. Kde by vám charakterizační testy dovolily bezpečně refaktorovat starou oblast, které se dnes vyhýbáte?
4. Jak by u příští velké modernizace vypadal přístup strangler fig a kterou fasádu nebo abstrakci byste zavedli jako první?
5. Kdo vlastní registr technického dluhu a jak splácení skutečně vyhraje kapacitu proti funkční práci?

## Hlavní poznatky

- Refaktorování zachovává chování; držte ho striktně odděleně od změny chování v samostatných commitech.
- Důvěryhodná testovací sada je předpokladem bezpečného refaktorování a charakterizační testy ji dají starému kódu.
- Pracujte po malých, pojmenovaných, vratných krocích, dávejte přednost příležitostnému úklidu a na velké strukturální změny použijte strangler fig nebo branch by abstraction.
- Technický dluh zviditelněte, oddělte jistinu od úroku a splácení financujte jako stálou kapacitu, ne hrdinstvím.
- Vnitřní kvalitu měřte, abyste vedli úsudek, nikdy jako cíl k obcházení, a nerefaktorujte kód, který je stabilní nebo určený k vyřazení.

## Reference a další četba

- Martin Fowler, *Refactoring: Improving the Design of Existing Code*, second edition
- Michael Feathers, *Working Effectively with Legacy Code*
- Ward Cunningham, *The WyCash Portfolio Management System* (OOPSLA 1992 experience report, origin of the debt metaphor)
- Martin Fowler, "TechnicalDebtQuadrant" and "StranglerFigApplication" (martinfowler.com)
- Kent Beck, *Tidy First? A Personal Exercise in Empirical Software Design*
- Steve McConnell, *Code Complete: A Practical Handbook of Software Construction*
- Robert C. Martin, *Clean Code: A Handbook of Agile Software Craftsmanship*
