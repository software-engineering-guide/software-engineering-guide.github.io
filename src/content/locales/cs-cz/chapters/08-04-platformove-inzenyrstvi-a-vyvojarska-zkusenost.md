# 8.4 Platformové inženýrství a vývojářská zkušenost

## Přehled a motivace

[Platformové inženýrství](https://en.wikipedia.org/wiki/Platform_engineering) je disciplína stavby a provozu interního produktu, interní vývojářské platformy (IDP), kterou ostatní inženýři používají ke stavbě, dodávání a provozu svého softwaru. Místo aby si každý tým skládal pipelines, infrastrukturu a nástroje od nuly, poskytuje specializovaný platformový tým kurátorované samoobslužné schopnosti podél dobře podporovaných „vyšlapaných cest“, tedy vyhraněných a podporovaných tras s rozumnými výchozími hodnotami. [Vývojářská zkušenost](https://en.wikipedia.org/wiki/Developer_experience) (DevEx) je úzce související starost o to, jaké to je být v organizaci inženýrem: jak snadno a rychle se vývojář dostane od nápadu k běžícímu softwaru a kolik tření mu stojí v cestě.

Pro velké týmy na tom záleží, protože [kognitivní zátěž](https://en.wikipedia.org/wiki/Cognitive_load) a tření neškálují elegantně. Máte-li mnoho týmů, počet nástrojů, systémů a rozhodnutí, s nimiž každý inženýr žongluje, stále roste. Netrvá dlouho a velký podíl času padne na infrastrukturní instalatérství a koordinaci místo dodávání hodnoty. Bez platformy řeší každý tým tytéž problémy, jako zřizování, nasazování, observabilitu a soulad, nekonzistentně a opakovaně. Dobrá platforma tuto sdílenou složitost vstřebá. Týmy se pak mohou soustředit na svou doménu a přitom stále dědit standardy organizace pro bezpečnost, spolehlivost a náklady.

Podniková a státní relevance je velká, protože tyto organizace spojují měřítko s přísnou správou. Platforma je přirozeným místem, kde jednou zakódovat požadavky souladu, bezpečnosti a auditu jako vydlážděné cesty, po nichž týmy jdou ve výchozím nastavení. To je lepší než očekávat, že si každý tým pravidlo sám správně vyloží a uplatní. Mění správu ze zdroje tření v neviditelnou vlastnost standardního postupu, což velké regulované organizace potřebují právě tak, aby postupovaly rychle a neztratily kontrolu.

## Klíčové zásady

- S platformou zacházejte jako s produktem s uživateli, roadmapou a úkolem si přijetí zasloužit, ne ho vynucovat.
- Poskytujte vyšlapané cesty: vyhraněné, dobře podporované trasy, díky nimž je správná cesta tou snadnou.
- Schopnosti udělejte samoobslužné, aby týmy nečekaly na tikety a lidská předávání.
- Dlážděte cesty místo stavění bran; vestavte mantinely, které vedou, aniž by blokovaly legitimní práci.
- Neúnavně snižujte kognitivní zátěž aplikačních vývojářů.
- Vývojářskou zkušenost a produktivitu měřte vyváženými, vícerozměrnými signály.
- Vyšlapané cesty nechte volitelné, ale tak dobré, aby si je týmy vybíraly.

## Doporučení

### Stavějte platformu jako produkt

Nejdůležitější posun je zacházet s platformou jako s produktem sloužícím interním zákazníkům, ne jako s povinným standardem uloženým shora. V praxi to znamená pochopit potřeby vývojářů průzkumem a zpětnou vazbou, udržovat roadmapu, měřit přijetí a spokojenost a odpovídat za zkušenost. Platforma, kterou týmy musejí používat, ale která je zpomaluje, bude vzbuzovat nevoli a bude se obcházet. Platforma, která týmy skutečně zrychluje, se rozšíří díky pověsti. Přijetí zasloužené kvalitou je nejpravdivějším měřítkem úspěchu platformy.

### Nabídněte vyšlapané a vydlážděné cesty

Definujte vyšlapané cesty pro běžné trasy: vytvoření nové služby, její nasazení, přidání databáze, zapojení observability, splnění požadavků souladu. Vyšlapaná cesta je podporovaná, vyhraněná trasa od začátku do konce se zabudovanými rozumnými výchozími hodnotami. Do těchto cest vložte mantinely, tedy bezpečnostní skenování, kontroly politik a osvědčené postupy, takže tým jdoucí po cestě je automaticky v souladu a zabezpečený. Cíl je prostý: nejsnazší způsob, jak něco udělat, má být zároveň správný, bezpečný a vyhovující. Cesty nechte volitelné, aby týmy se skutečně neobvyklými potřebami mohly odbočit. Udělejte je však tak přesvědčivé, aby většina týmů nikdy nechtěla.

### Dodejte skutečnou samoobslužnou infrastrukturu

Odstraňte předávání typu „tiket a čekej“ tím, že infrastrukturu a schopnosti zpřístupníte přes samoobslužná rozhraní: portál, nástroj příkazové řádky, API nebo šablonované repozitáře. Vývojář by měl umět zřídit vyhovující prostředí, spustit novou službu ze šablony nebo vyžádat databázi v řádu minut, bez žádosti a čekání dny na jiný tým. Samoobsluha mění platformu z úzkého hrdla v urychlovač. A funguje jen proto, že samoobsluhu činí bezpečnou mantinely pod ní.

### Nabídněte vývojářské portály, katalogy služeb a skórkarty

Vývojářský portál dává jediné okno pohledu: katalog všech služeb s jejich vlastníky, dokumentací, závislostmi a zdravím. Katalogy služeb dělají vlastnictví a architekturu zjistitelnými. To je v měřítku, kde nikdo neudrží celý systém v hlavě, neocenitelné. Skórkarty měří každou službu proti standardům, jako jsou pokrytí testy, bezpečnostní postoj, připravenost na pohotovost a dokumentace, a dávají týmům jasný a objektivní obraz, kde stojí a co zlepšit. Společně tyto nástroje zkracují čas, který inženýři tráví hledáním informací, a vyjasňují odpovědnost.

### Vývojářskou zkušenost měřte vyváženými rámci

Odolejte metrikám produktivity v podobě jediného čísla. Snadno se manipulují a zavádějí. Pro zachycení skutečné textury vývojářské zkušenosti používejte vícerozměrné rámce jako SPACE (spokojenost a pohoda, výkon, aktivita, komunikace a spolupráce, efektivita a flow). Kombinujte vnímané údaje z dotazníků se systémovými daty z nástrojů. Sledujte metriky dodávání jako dodací dobu a frekvenci nasazení vedle nálady vývojářů. Cílem je pochopit a odstranit tření, ne řadit jednotlivce. Měření, které působí jako sledování, naleptá důvěru, na níž platforma závisí.

### Snižování kognitivní zátěže berte jako prvořadý cíl

Kognitivní zátěž, tedy celkové duševní úsilí, které musí vývojář vynaložit na svou práci, je skrytá daň, kterou mají platformy snižovat. Minimalizujte počet nástrojů, pojmů a přepnutí kontextu, které aplikační vývojář musí zvládnout. Poskytujte rozumné výchozí hodnoty, aby týmy činily méně rozhodnutí malé hodnoty. Vlastnictví strukturujte tak, aby každý tým vlastnil ohraničený a pochopitelný výsek systému. Při hodnocení jakékoli funkce platformy si položte jedinou otázku: snižuje, nebo zvyšuje zátěž týmů, které ji budou používat?

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody | Nejlépe sedí |
|---|---|---|---|
| Platforma jako produkt (volitelná) | Zaslouží si přijetí; zůstává užitečná | Pomaleji dosáhne plného pokrytí | Většina organizací |
| Povinná platforma | Rychlá standardizace | Nevole; obcházení | Jen silné požadavky na správu |
| Koupit portál či platformu | Rychlejší hodnota | Méně na míru; licenční náklady | Týmy chtějící náskok |
| Stavět vlastní | Sedí přesně potřebám | Vysoké náklady stavby a údržby | Velké, svébytné organizace |
| Jen tuhé vyšlapané cesty | Maximální konzistence | Blokují legitimní okrajové případy | Vysoce uniformní zátěže |
| Flexibilní cesty s únikovými východy | Vyvažují konzistenci a autonomii | Trochu odchylek k řízení | Rozmanité potřeby týmů |

Jádrovým napětím je standardizace proti autonomii. Při příliš malé standardizaci každý tým nekonzistentně vynalézá kolo. Při příliš velké udusíte týmy, jejichž potřeby se skutečně liší. Filozofie platformy jako produktu to řeší tím, že standardizaci činí přitažlivou, ne povinnou. Druhým skutečným kompromisem je stavět, nebo koupit. Vlastní platforma sedí přesně vašim potřebám, ale nese značné průběžné náklady. Přijetí existujících nástrojů urychlí hodnotu za cenu části přizpůsobení.

## Otázky k diskusi s týmem

1. **Jak poznáte, že platforma kognitivní zátěž snižuje, a nepřidává další nástroj k naučení?** Kognitivní zátěž je celkové duševní úsilí, které inženýr vynakládá na práci, a platforma přidávající pojmy a přepnutí kontextu ji může zhoršit, i když vypadá působivě. Pro každou funkci přijměte jediný test: snižuje, nebo zvyšuje zátěž týmů, které ji používají? V měřítku to rozhoduje, protože platforma stojí před stovkami inženýrů a matoucí abstrakce daní všechny každý den. Přineste doklady: kolik nástrojů a portálů vývojář při dodání změny otevírá, dobu do prvního nasazení nového člena týmu a kvalitativní zpětnou vazbu, kde lidé uvíznou. Pokud platforma nástrojový řetězec nafukuje místo zmenšování, postavili jste daň, ne vydlážděnou cestu.

2. **Jaké standardy vaše skórkarty vynucují a co se skutečně stane se službou, která skóruje špatně?** Skórkarty měří každou službu proti očekáváním, jako jsou pokrytí testy, bezpečnostní postoj, připravenost na pohotovost a dokumentace, a jejich hodnota se zhroutí, když červené skóre nemá žádný důsledek. Rozhodněte, zda jsou skórkarty čistě doporučující, vstupují do revize, nebo hradí některé schopnosti, a rozhodněte, kdo standardy vlastní. V regulovaných organizacích mohou skórkarty dát dozorovým orgánům nepřetržitý přehled o souladu a nahradit ruční výkaznictví, takže na laťce, kterou nastavíte, záleží. Přineste návrh standardů a vzorek skutečných služeb ohodnocených proti nim a proberte, kde by týmy legitimně odporovaly. Skórkarta, podle níž nikdo nejedná, je dashboard; skórkarta svázaná s jasnými očekáváními mění chování.

3. **Provozujete platformu jako skutečný produkt s roadmapou, uživatelským výzkumem a metrikami přijetí, nebo jako mandát?** Ústřední sázka této kapitoly je, že standardizace má být přitažlivá, ne vynucená, a to platí jen tehdy, zacházíte-li s interními inženýry jako se zákazníky, které musíte získat. Rozhodněte, kdo dělá produktového manažera platformy, jak sbíráte potřeby vývojářů a která čísla přijetí a spokojenosti definují úspěch. Ve velkých organizacích je mandát lákavý, protože rychle standardizuje, ale plodí obcházení a nevoli, když nástroje lidi zpomalují. Přineste současné míry dobrovolného přijetí, signály spokojenosti a hlavní zdroje tření, které dnes týmy hlásí. Opustily-li by týmy platformu v okamžiku, kdy mandát padne, nepostavili jste produkt, postavili jste politiku.

4. **Když tým dojde na okraj vyšlapané cesty, jaký je únikový východ a kdo rozhoduje, zda cestu rozšířit, nebo držet linii?** Vyšlapaná cesta je podporovaná vyhraněná trasa s rozumnými výchozími hodnotami a její hodnota plyne z toho, že na ní většina týmů zůstane, ale cesta bez východu se mění v bránu, která skutečně neobvyklou práci z platformy zcela vytlačí. Předem se dohodněte, jak tým žádá o odchylku, kdo ji reviduje a jak rozlišíte jednorázovou výjimku od signálu, že se má změnit sama cesta. Pro velkou organizaci je to rozdíl mezi platformou, která rozmanitost vstřebá, a platformou, která se roztříští do stínových nástrojů ve chvíli, kdy se tým cítí zablokovaný. Přineste současný počet týmů, které odbočily, uvedené důvody a jak dlouho schválení výjimky trvá. V podnikovém a státním prostředí svažte každý únikový východ s kontrolami souladu, které obchází, aby odchylka od vydlážděné cesty nikdy potichu nebyla odchylkou od bezpečnostní nebo akreditační základny.

5. **Stavíte platformu sami, nebo ji kupujete, a poctivě jste ocenili průběžné náklady obou cest?** Platforma je sama produkt s životním cyklem a volba stavět, nebo koupit nastavuje nákladovou strukturu na léta: vlastní portál sedí přesně vašim potřebám, ale vyžaduje financovaný tým na údržbu, zatímco koupená platforma dosáhne hodnoty rychleji za cenu licencí a sedění, které nikdy není dokonalé. Rozhodněte, které schopnosti vás odlišují natolik, že je postavíte, a které jsou komodita ke koupi, a tuto hranici přehodnocujte, jak dodavatelé zrají. Pro velký tým je sázkou páka: chybné rozhodnutí stavět utopí vzácné seniorní inženýry v instalatérství, které by zvládl produkt, zatímco chybné rozhodnutí koupit uzamkne stovky vývojářů do cizí roadmapy. Přineste realistický odhad celkových nákladů každé volby včetně údržby, upgradů a nákladů odchodu. Ve veřejných zakázkách podniků a státu přidejte akreditaci a podmínky přenositelnosti dat a upřednostněte smlouvy, které vám dovolí odejít, aniž byste opustili katalog služeb a skórkarty, které jste postavili navrch.

6. **Jak je platformový tým financován a dimenzován vůči vývojářům, jimž slouží, a co se s ním stane, když se rozpočty zúží?** Platforma se vyplácí pákou, protože malý tým násobí produktivitu mnohem větší populace aplikačních vývojářů, ale stejné rámování z ní dělá snadný terč, když finance hledají škrty a přínos je rozptýlený, ne přiřaditelný k jedné produktové řadě. Rozhodněte o modelu financování, o poměru platformových inženýrů k podporovaným vývojářům a o tom, jak tuto investici obhájíte doklady místo víry. Pro velkou organizaci je podfinancovaná platforma horší než žádná: týmy na ní závisejí, ona chátrá a tření se vrací, tentokrát s připojenou závislostí. Přineste stav lidí platformy, trend jejího přijetí a spokojenosti a odhad vývojářských hodin získaných napříč organizací. Ve státní správě a regulovaných podnicích rámujte platformu jako místo, kde se soulad zakóduje jednou, takže její seškrtání peníze neušetří, jen znovu rozptýlí auditní a bezpečnostní práci po každém týmu, který ji teď bude dělat ručně.

## Pohled podle sektoru

**Startup.** S hrstkou inženýrů a bez volné rezervy platformový tým nestavte; vytvořte jeden šablonový repozitář vyšlapané cesty, které si nová služba naklonuje a za hodinu spustí. Předdrátujte ho s CI, sestavením kontejneru, lintingem a kontrolou zdraví a nechte ho, ať se šíří proto, že zjevně šetří čas, ne proto, že ho někdo nařizuje. Každou komoditní schopnost, kterou můžete, koupte, nástrojový řetězec držte malý a jako věc k ochraně berte kognitivní zátěž, ne pokrytí.

**Malá firma.** Nemáte specialistu na platformu a rozpočet je úzký, proto se opřete o spravovanou platformu nebo vyhraněnou cloudovou nabídku místo stavby vlastní interní vývojářské platformy. Rozhodnutí rámujte jako koupit, nebo postavit a ve výchozím nastavení kupujte: koupený portál a jeho šablony dají vašim univerzálním inženýrům vyšlapané cesty bez týmu, který by je udržoval. Volte nástroje, které jsou samoobslužné a snadno se z nich odchází, aby po změně dodavatele neuvázla hrstka služeb, které provozujete.

**Podnik.** Měřítko a mnoho týmů dělají z konzistence portfolia cenu: financovaný platformový tým, vyšlapané cesty s mantinely, samoobslužné zřizování, katalog služeb a skórkarty, které zviditelní vlastnictví a kvalitu napříč stovkami služeb. Platformu provozujte jako produkt, který si zaslouží dobrovolné přijetí, ne jako mandát plodící obcházení, a bezpečnost a soulad zakódujte jednou jako vydlážděné cesty, aby se správa vezla ve výchozím nastavení. Vývojářskou zkušenost měřte vyváženými rámci a financování platformy obhajte získanými vývojářskými hodinami.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí platformu. Povinné bezpečnostní kontroly a akreditační požadavky zakódujte jako mantinely podél vyšlapaných cest, takže tým zřizující přes samoobslužný portál zdědí prostředí, které už kontrolní základnu splňuje, a z měsíců ruční akreditace se stane převážně automatizovaný krok. Skórkarty používejte k tomu, aby dozorové orgány měly nepřetržitý auditovatelný přehled o souladu, a v zakázkách vyžadujte přenositelnost dat a otevřená rozhraní, aby katalog a vydlážděné cesty, které stavíte, nebyly uzamčeny u jednoho dodavatele.

## Příklady

**Startup.** Dvanáctičlenný startup nemá platformový tým, proto jeden seniorní inženýr stráví pár pátků stavbou jediného šablonového repozitáře „nová služba“, který přichází předdrátovaný s CI, Dockerfilem, lintingem a kontrolou zdraví. Kterýkoli inženýr si ho naklonuje a do hodiny má službu běžící ve stagingu, místo aby kopíroval konfiguraci ze staršího projektu a hádal mezery. Šablona je vyšlapaná cesta, a protože zjevně šetří všem čas, celý tým ji přijme, aniž by komukoli něco nařizoval.

**Podnik.** Velká pojišťovna zformuje platformový tým, který dodá interní vývojářský portál. Ten katalogizuje každou službu s vlastníkem, dokumentací a skórkartou zdraví. Nové služby vznikají ze šablon vyšlapaných cest předdrátovaných s CI/CD, bezpečnostním skenováním, observabilitou a kontrolami souladu. Databáze a prostředí se zřizují samoobslužně přes portál. Doba zaučení nového inženýra klesne z týdnů na dny a doklady pro audit vznikají automaticky, protože každá služba jde po stejné vydlážděné cestě. Přijetí platformy je dobrovolné a šíří se, protože týmy, které ji používají, dodávají znatelně rychleji.

**Státní správa.** Federální úřad provozující desítky digitálních služeb postaví sdílenou platformu. Ta zakóduje povinné bezpečnostní kontroly a akreditační požadavky jako mantinely podél vyšlapaných cest. Tým, který zřídí infrastrukturu přes samoobslužný portál, zdědí prostředí, které už kontrolní základnu splňuje. To mění měsíce trvající ruční akreditační cvičení v převážně automatizované. Skórkarty sledují postoj k souladu každé služby, dávají dozorovým orgánům nepřetržitý přehled bez ručního výkaznictví a uvolňují vzácné odborníky od opakované revize.

## Obchodní zdůvodnění: motivace, ROI a TCO

ROI platformového inženýrství pochází ze získaného vývojářského času a dosažené konzistence. Když inženýři stráví méně času bojem s infrastrukturou a hledáním informací, víc jejich drahého času jde na dodávání produktové hodnoty. Rychlejší zaučení, méně duplicitních řešení a automatizovaný soulad se všechny promítají do měřitelné kapacity a sníženého rizika. Protože platforma slouží mnoha týmům, každé její zlepšení se pákou přenáší na celou organizaci.

Pokud jde o TCO, náklady přijetí jsou skutečná průběžná investice: financovaný platformový tým, nástroje (postavené nebo koupené) a disciplína provozovat platformu jako produkt s průběžným zlepšováním. Cena nepřijetí je rozptýlená, ale velká: každý tým platí opakovaně tutéž infrastrukturní daň, nekonzistentní bezpečnost a soulad, pomalé zaučení a seniorní inženýři vyhořívající na dřině. Vedení se argument nejlépe podá pojmy páky. Skromný, dobře vedený platformový tým násobí produktivitu mnohem větší populace aplikačních vývojářů a kóduje správu jednou, místo aby spoléhal, že ji každý tým trefí sám.

## Antivzory a úskalí

- **Platforma vnucená, ne nabídnutá.** Nařídit platformu, která se vývojářům nelíbí, plodí obcházení a nevoli.
- **Platformový tým ve slonovinové věži.** Stavba bez pochopení skutečných potřeb vývojářů vyrobí nástroje, které nikdo nechce.
- **Brány místo vydlážděných cest.** Mantinely blokující legitimní práci tlačí týmy platformu zcela obejít.
- **Jediná metrika produktivity.** Zúžení produktivity na jedno manipulovatelné číslo deformuje chování a nahlodává důvěru.
- **Měření jako sledování.** Metriky DevEx používané k řazení jednotlivců ničí psychologické bezpečí, které platforma potřebuje.
- **Vyšlapaná cesta bez únikového východu.** Tuhé cesty, které se neumějí ohnout u skutečných okrajových případů, se stávají překážkami.
- **Podfinancovaná platforma.** Pojímat platformu jako vedlejší projekt ji vyhladoví a zaručí špatnou zkušenost.

## Model zralosti

**Úroveň 1: Zahájení.** Žádná platforma neexistuje. Každý tým si reaktivně skládá vlastní nástroje a infrastrukturu, s těžkými předáváními přes tikety, duplicitními řešeními a vysokou kognitivní zátěží. Každý tým řeší zřizování, nasazování a soulad po svém, nekonzistentně.

**Úroveň 2: Rozvoj.** Objevují se některé sdílené nástroje, šablony a startovací repozitáře, často postavené nadšeným inženýrem, ale jsou roztříštěné a zčásti ruční. Několik týmů přijme vyšlapanou cestu, zatímco jiné ji ignorují, samoobsluha je omezená a vývojářská zkušenost se neměří, takže hodnota platformy spočívá na historkách.

**Úroveň 3: Standardizace.** Platformový tým provozuje zdokumentované vyšlapané cesty, samoobslužné zřizování, vývojářský portál s katalogem služeb a skórkarty, uplatňované v celé organizaci. Mantinely bezpečnosti, politiky a souladu jsou vloženy do vydlážděných cest, takže standardní postup je ten vyhovující a tytéž konvence platí napříč týmy, místo aby se lišily po skupinách.

**Úroveň 4: Řízení.** Platforma se měří a řídí daty proti základním hodnotám. Přijetí, spokojenost, doba do prvního nasazení, dodací doba a frekvence nasazení se sledují vyváženými rámci jako SPACE a kombinovanými signály z dotazníků a systémů; výsledky skórkaret vstupují do revize a kognitivní zátěž, doba zaučení a získané vývojářské hodiny se sledují proti cílům. Rozhodnutí investovat do schopnosti nebo ji vyřadit stojí na dokladech, ne na přesvědčování.

**Úroveň 5: Orchestrace.** Platforma je vyzrálý produkt s vysokým dobrovolným přijetím, průběžně zlepšovaný podle zpětné vazby vývojářů a metrik a integrovaný s bezpečností, souladem a plánováním dodávek napříč organizací. Vyšlapané cesty se přizpůsobují, jak se posouvají potřeby, správa je neviditelnou vlastností standardního postupu a platformový tým běžně vyřazuje, nahrazuje a přehodnocuje schopnosti, jak se vyvíjejí technologie a organizace.

## Náměty k diskusi

- Jak si platforma zaslouží přijetí bez mandátu a kdy, pokud vůbec, je mandát oprávněný?
- Které vyšlapané cesty by vašim týmům přinesly největší hodnotu jako první?
- Jak měřit vývojářskou zkušenost, aby nepůsobila jako sledování?
- Kde by měly existovat únikové východy, aby neobvyklé týmy nebyly z platformy zcela vytlačeny?
- Jaká je správná velikost a model financování platformového týmu vůči vývojářům, jimž slouží?
- Jak rozhodujete, co u vývojářského portálu a nástrojů postavit a co koupit?

## Hlavní poznatky

- Platformu provozujte jako produkt, který si přijetí zaslouží tím, že týmy skutečně zrychlí.
- Poskytujte vyšlapané a vydlážděné cesty, díky nimž je správný, bezpečný a vyhovující způsob tím snadným.
- Dodejte skutečnou samoobsluhu, aby týmy přestaly čekat na tikety a předávání.
- Portály, katalogy a skórkartami zviditelněte vlastnictví, architekturu a kvalitu.
- Vývojářskou zkušenost měřte vyváženými rámci jako SPACE, nikdy jediným manipulovatelným číslem.
- Snižování kognitivní zátěže berte jako ústřední účel platformy.

## Reference a další četba

- Matthew Skelton and Manuel Pais, *Team Topologies*.
- Nicole Forsgren, Margaret-Anne Storey, Chandra Maddila, et al., "The SPACE of Developer Productivity" (paper).
- Nicole Forsgren, Jez Humble, and Gene Kim, *Accelerate*.
- Gregor Hohpe, *The Software Architect Elevator*.
- Camille Fournier, *The Manager's Path*.
- Cloud Native Computing Foundation, platform engineering white paper.
