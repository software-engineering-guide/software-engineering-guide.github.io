# 11.3 Teorie front

## Přehled a motivace

[Teorie front](https://en.wikipedia.org/wiki/Queueing_theory) je matematické studium čekacích řad. V softwarovém inženýrství je tichou teorií za obrovským množstvím praxe. Vstřícnost zákaznické služby, plánování [kanbanem](https://en.wikipedia.org/wiki/Kanban_%28development%29) (metodou tahu, která omezuje [rozpracovanou práci](https://en.wikipedia.org/wiki/Work_in_process), aby zlepšila tok), meziprocesové fronty zpráv, pipeline průběžného nasazování: to všechno jsou fronty a všechny se řídí týmiž zákony. Jejich porozumění dovoluje týmu uvažovat o [dobách průchodu](https://en.wikipedia.org/wiki/Lead_time), [propustnosti](https://en.wikipedia.org/wiki/Throughput), kapacitě a skutečné ceně provozu systémů blízko mezí, místo aby jimi byl zaskočen v produkci. Tato kapitola patří do části o toku, protože teorie front je formálním základem toku: vysvětluje, *proč* práce čeká a co čekání skutečně zkracuje.

Motivace je tato: intuice o frontách se spolehlivě mýlí a mýlí se drahým způsobem. Lidé předpokládají, že server vytížený na 90 % je „10 % od potíží“, zatímco ve skutečnosti doby čekání nelineárně explodují, jak se vytížení blíží 100 %. Předpokládají, že přidání rozpracované práce (WIP) zrychlí dodávání, když ve skutečnosti prodlužuje doby průchodu. Plánují kapacitu kolem průměrů a pak je zničí variabilita. Trocha teorie front nahradí tyto drahé intuice malým počtem robustních vztahů, především **[Littleovým zákonem](https://en.wikipedia.org/wiki/Little%27s_law)**, které platí stejně pro fronty zákazníků, nástěnky úkolů i CI/CD pipeline.

Velkým týmům, podnikům a státní správě dává teorie front společný jazyk pro kapacitu a tok, který spojuje role, jež se jinak míjejí. Produktové manažery zajímá doba průchodu od nápadu k zákazníkovi. SRE vytížení serverů a latence. DevOps týmy frekvence nasazení. Vedoucí podpory doby odezvy. To všechno jsou metriky front a vyjádřit je v jednom rámci (míra příchodů, míra obsluhy, vytížení, doba čekání) dovolí organizaci plánovat kapacitu, stanovovat realistická SLO (cíle úrovně služeb) a zdůvodňovat investice matematikou, ne anekdotami.

## Klíčové zásady

- **Všechno s čekáním je fronta:** tikety, úkoly, zprávy i nasazení.
- **Littleův zákon je kotva:** položky v systému = míra příchodů × doba v systému (κ = λτ).
- **Vytížení a doba čekání jsou nelineární:** posledních 15 % kapacity je nejdražších.
- **Variabilita je nepřítelem toku:** průměry bolest skrývají; rozptyl vytváří fronty.
- **Snížení rozpracované práce zkracuje dobu průchodu:** cílem je tok, ne zaneprázdněnost.
- **Měřte celý tok:** příchody, obsluhu, úspěchy, selhání, přeskočení a čekání.
- **Proces je fronta front:** modelujte stupně a pak optimalizujte ten omezující.

## Doporučení

### Naučte se základní značení a používejte ho konzistentně

Každou frontu popisuje hrstka veličin. Standardizace (obvyklá jsou řecká písmena) odstraňuje nejednoznačnost mezi týmy:

- **λ (lambda), míra příchodů:** jak rychle vstupují nové položky.
- **μ (mí), míra obsluhy:** jak rychle se položky vyřizují. Protože se „míra obsluhy“ používá nejednoznačně, často se vyplatí propustnost rozdělit výslovně na **celkovou míru (χ)**, **míru úspěchu (α)**, **míru selhání (β)** a **míru přeskočení (σ)**, kde χ = α + β + σ.
- **ρ (ró), vytížení neboli intenzita provozu = λ / μ:** nejdůležitější jediné shrnutí. ρ &lt; 1 znamená, že se fronta vyprazdňuje; ρ ≥ 1, že roste bez omezení.
- **Časy:** doba průchodu (τ, od začátku do konce), čas práce (φ, vlastní zpracování), čas čekání (ω, v nevyřízeném stavu) a krokový čas (θ, mezi dokončeními).
- **ε (epsilon), poměr chyb:** selhání ÷ celkem.

Na výslovném pojmenování selhání a *přeskočení* v softwaru záleží: položka, která se opustí (zákazník, který to vzdá, opuštěný košík, zamítnutý pracovní tiket), odejde z fronty bez obsluhy a předstírat, že byla „obsloužena“, kazí vaše metriky. **Balking** (rozhodnutí se nepřipojit), **reneging** (vzdát to po čekání) a **jockeying** (přeskakování mezi frontami) sledujte jako plnohodnotné výsledky.

### Plánování ukotvěte na Littleově zákonu

Littleův zákon říká, že dlouhodobý průměrný počet položek ve stabilním systému se rovná průměrné míře příchodů krát průměrná doba, kterou v něm každá stráví: **κ = λ τ** (klasicky L = λW). Je udivujícím způsobem obecný (nepotřebuje žádný předpoklad o rozdělení příchodů ani pořadí obsluhy), a proto je tažným koněm plánování toku. Po úpravě vám říká, že **doba průchodu = rozpracovaná práce ÷ propustnost**. To je matematický základ kanbanu a štíhlého řízení: chcete-li kratší doby průchodu a nemůžete zvýšit propustnost, musíte snížit WIP. Dává také rychlé kontroly zdravého rozumu. Je-li otevřeno 40 tiketů a zavíráte 8 denně, průměrný tiket trvá asi 5 dní, ať se kdokoli cítí jakkoli zaneprázdněný. Jediným požadavkem je *stabilita*: příchody nesmějí trvale převyšovat odchody (ρ &lt; 1), jinak se fronta i předpoklady zákona zhroutí.

### Respektujte nelineárnost vytížení

Nejdůležitější provozní poučení z teorie front je, že doba odezvy roste prudce, ne postupně, jak se vytížení blíží 100 %. *Sedm postřehů o teorii front* Boba Wescotta zachycuje praktické důsledky živě:

1. Čím pomalejší je obslužné centrum, tím nižší špičkové vytížení byste měli plánovat.
2. Posledních 15 % čehokoli se využívá velmi těžko.
3. Čím blíž k okraji běžíte, tím vyšší je cena za omyl.
4. Růst doby odezvy je omezen tím, kolik položek může čekat.
5. Jsou to průměry, ne maxima: plánujte na chvost.
6. Pozor na lidský efekt popírání napříč více obslužnými centry.
7. Malá zlepšení ukazujte v nejlepším světle.

Důsledek pro návrh: **záměrně si ponechte rezervu.** Mířit u systémů citlivých na latenci na vytížení 70-80 % není plýtvání; je to nákup předvídatelné doby odezvy. To přímo ovlivňuje plánování kapacity a SLO (kapitoly 3.5 a 9.1).

### Procesy modelujte jako frontu front

Skutečná práce prochází stupni a vícestupňový proces je prostě fronta, jejíž položky samy čekají ve frontě na každém kroku. Modelujte ho tak: míra příchodů procesu je mírou příchodů prvního stupně; míra úspěchu procesu je mírou úspěchu posledního; počty chyb a přeskočení procesu jsou součty přes stupně. Opakují se dva běžné tvary:

- **Trychtýře**, kde počty položek na každém stupni klesají (nábor: oslovení → pohovor → nabídka; nákup: prohlížení → košík → platba; dodávání: integrace → UAT → produkce). Optimalizujte stupeň, na kterém nejvíc záleží: maximalizujte příchody na vrchu trychtýře, minimalizujte přeskočení uprostřed (opuštění košíku), nebo minimalizujte chyby na konci (špatná nasazení do produkce).
- **Toky discovery a dodávání ve tvaru dvojitého diamantu** (objevit → definovat → vyvinout → dodat), kterými se tato část knihy o toku zabývá přímo (kapitola 11.1).

Zlepšování toku se vyplácí tam, kde najdete a uvolníte **omezující stupeň** (úzké hrdlo); optimalizace toho, co omezením není, frontu jen přesune.

### Propojte metriky front s KPI, které týmy už používají

Veličiny teorie front se čistě mapují na metriky dodávání a spolehlivosti jinde v této knize, a proto je teorie praktická, ne akademická:

- **Doba průchodu dodávání (Dτ)**, „od konceptu k zákazníkovi“, je mírou doby průchodu (τ) a metrikou DORA ([DevOps Research and Assessment](https://en.wikipedia.org/wiki/DevOps_Research_and_Assessment)) (kapitola 11.2).
- **Frekvence nasazení (Dμ)** je mírou obsluhy.
- **Míra selhání změn (Dε)** je poměrem chyb.
- **Čas obnovy (Rτ)** je doba průchodu obnovy, tedy MTTR (kapitola 9.3).

Rozlišujte několik **MTTR** (střední doba do *reakce*, *opravy*, *obnovy* a *vyřešení*), protože měří různé úseky fronty incidentů a běžně se směšují. Ukotvení SLI, SLO a SLA (kapitola 9.1) v pojmech front udržuje cíle poctivé a srovnatelné.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| **Provozovat systémy s vysokým vytížením** | Nižší náklady na hardware a na jednotku | Nelineární výbuchy latence; křehké vůči špičkám |
| **Ponechat štědrou rezervu** | Předvídatelná latence; odolnost vůči rozptylu | Vyšší ustálené náklady; vypadá „nevyužitě“ |
| **Omezit WIP (kanban)** | Kratší doby průchodu; méně přepínání kontextu | Působí pomaleji; limit vyžaduje disciplínu |
| **Formální modelování front** | Vyčíslená rozhodnutí o kapacitě; méně překvapení | Křivka učení; modely zjednodušují neuspořádanou realitu |
| **Jen pravidla palce** | Rychlé, bez matematiky | Mýlí se právě tam, kde je to nejdražší (u kapacity) |

Opakujícím se kompromisem je **efektivita proti předvídatelnosti**: zvyšování vytížení šetří peníze, dokud náhle nepřestane, a pak náklady latence, selhání a hašení zastíní úspory. Přínosem teorie front je říct vám, *kde* ten útes je, aby byl kompromis volbou, ne náhodou.

## Otázky k diskusi s týmem

1. **Jaký je váš výslovný cíl vytížení u každého systému citlivého na latenci a kdo ho schválil?** Rezerva je záměrný nákup předvídatelné latence, takže by měla být vyslovenou politikou, ne náhodou té zátěže, která zrovna přišla. Protože doba odezvy roste nelineárně, běh na 85 % už může znamenat zvýšenou latenci chvostu, a přesto finance vidí rezervu jako plýtvání a tlačí vytížení nahoru. Přineste čísla: současné vytížení, změřenou křivku latence a náklad posledního incidentu s latencí a pak ukažte, kde leží útes každé služby. U podnikových a státních systémů se sezónními špičkami (sezona přiznání, okna zápisů) nastavte cíl od útesu pro špičku, ne pro průměr. Nevlastní-li nikdo cíl vytížení, incidenty latence se budou dál objevovat „odnikud“.

2. **Kde ve vašich systémech je fronta neomezená, bez zpětného tlaku, který by při přetížení odhazoval zátěž?** Neomezená fronta neselhává elegantně; degraduje do kolapsu, protože příchody trvale převyšující odchody (ró &gt;= 1) znamenají, že fronta roste bez omezení. Inventarizujte fronty zpráv, fondy vláken a vyrovnávací paměti požadavků a u každé se ptejte, co se stane, když míra příchodů převýší míru obsluhy: odhodí zátěž, vyvine zpětný tlak, nebo spadne? Na tom ve velkém podniku ostře záleží, protože jeden zahlcený navazující systém může kaskádovat napříč službami. Přineste výsledek zátěžového testu nebo minulý incident, kdy se fronta nahromadila, a zkontrolujte, zda systém přebytečnou práci odmítl, nebo se snažil držet všechnu. Řešením jsou ohraničené fronty s výslovným zpětným tlakem a časovými limity odvozenými z Littleova zákona, aby přetížení odhazovalo, místo aby shodilo.

3. **Modelujete tok od nápadu do produkce jako frontu front a míří vaše zlepšení na skutečné omezení?** Vícestupňový proces je fronta, jejíž položky čekají ve frontě na každém stupni, a optimalizace čehokoli jiného než omezujícího stupně frontu jen přesune. Zmapujte dodávací trychtýř (integrace, UAT, produkce, nebo objevit, definovat, vyvinout, dodat) a na každém stupni změřte míry příchodů, obsluhy, čekání a přeskočení, abyste zjistili, kde se práce skutečně hromadí. Týmy rutinně optimalizují stupeň, kterému nejlépe rozumějí, ne úzké hrdlo, a tím utrácejí úsilí a nehnou ničím. Přineste data o čekání po stupních, ne pocit, protože úzkým hrdlem bývá stav čekání (revize, schválení, dostupnost prostředí), ne stav práce. Jakmile omezení znáte, miřte na něj a ostatní nechte být.

4. **Používáte Littleův zákon k nastavení limitů WIP, nebo přidáváte kapacitu, abyste vyléčili doby průchodu, které napraví jen víc disciplíny?** Littleův zákon říká, že doba průchodu se rovná rozpracované práci dělené propustností, takže nemůžete-li zvýšit propustnost, jedinou zbývající pákou na kratší doby průchodu je snížit WIP, což nestojí nic než zdrženlivost. Protilehlý tah je skutečný: omezování rozpracované práce působí pomaleji a jako nečinnost a manažeři pod tlakem raději najmou nebo koupí hardware, než aby řekli týmům méně začínat a víc dokončovat. Přineste tvrdá čísla, současné otevřené položky a míru dokončení po stupních, spočtěte odvozenou průměrnou dobu průchodu a porovnejte ji s tím, co si lidé myslí; mezera bývá velká a trapná. Ve velkém podniku nebo úřadě by se žádost o nábor nebo nákup zdůvodněná opravou doby průchodu měla nejdřív otestovat proti této aritmetice, protože navýšení počtu lidí, které zvedne WIP, může prodloužit právě doby průchodu, které mělo zkrátit.

5. **Plánujete kapacitu kolem průměrů, nebo jste vyčíslili variabilitu, která vaše fronty skutečně vytváří?** Fronty vznikají z rozptylu, ne z průměru, takže dva systémy se stejnou průměrnou zátěží se mohou chovat úplně jinak, má-li jeden shlukované příchody nebo dlouhý chvost časů obsluhy. Napětím je, že průměry se snadno sbírají a uklidňují v hlášení, zatímco rozptyl a chvost se měří hůře a ve stavové aktualizaci nejsou vítané. Přineste rozdělení, ne průměr: shlukovitost příchodů, 95. a 99. percentil časů obsluhy a čekání a velikosti dávek, které soustřeďují práci do špiček. U podnikových a státních systémů s předvídatelnými návaly (sezona přiznání, výplatní běhy, okna zápisů, zátěž konce čtvrtletí) plánujte rezervu a cíl vytížení podle rozptylu ve špičce, protože návrh dimenzovaný na roční průměr selže přesně ve chvíli, kdy se veřejnost dívá.

6. **Které z vašich front potichu počítají opuštění a odmítnutí jako obsloužené a jakou nenaplněnou poptávku to skrývá?** Položka, která se nepřipojí, odejde po čekání nebo je zamítnuta, odchází z fronty bez vyřízení a zaznamenat ji jako „obslouženou“ zkazí propustnost, poměr chyb i plán kapacity naráz. Protilehlým ohledem je, že „přijaté hovory“ nebo „uzavřené tikety“ vypadají na dashboardu lépe než „volající, kteří to vzdali“, takže poctivé číslo je to, které nikdo sám nevynese. Přineste míru přeskočení (σ), počty balkingu a renegingu a rozdíl mezi nabídnutou a obslouženou zátěží, aby se zviditelnila skutečná poptávka. Na tom ve veřejných službách ostře záleží, protože občané, kteří opustí telefonní frontu nebo žádost o dávku, jsou nesplněnými povinnostmi, ne vyřešenými případy, a vykazovat je jako vyřízené jak zkresluje výkon, tak podceňuje kapacitu, kterou stát veřejnosti dluží.

## Pohled podle sektoru

**Startup.** Na formální modelování front nemáte čas a nepotřebujete ho. Nejdřív sáhněte po dvou nejlevnějších výhrách: uplatněte na backlog Littleův zákon, abyste viděli skutečnou dobu průchodu, kterou naznačuje vaše WIP, a sledujte na kanbanové nástěnce stupeň, kde se práce hromadí, než najmete proti úzkému hrdlu, které možná neexistuje. Vytížení držte od útesu na každé cestě citlivé na latenci tím, že necháte rezervu místo jejího ladění, protože výpadek během růstové špičky stojí mnohem víc než trocha nečinné kapacity.

**Malá firma.** Bez specialisty na fronty metriky kupte, nestavte modely. Zvolte helpdesk, message broker nebo hostingovou platformu, která už hlásí míru příchodů, dobu čekání a opouštění, a čtěte tato čísla, místo abyste je odvozovali. Rozhodnutí rámujte jako sledování dvou příznaků: čekání, které roste nelineárně, jak máte víc práce, a zákazníků, kteří to vzdají před obsluhou, protože ztracený zákazník je náklad fronty, který malou firmu bolí nejvíc.

**Podnik.** Práce spočívá v tom udělat z uvažování o frontách sdílenou disciplínu napříč mnoha týmy: jednotné dohodnuté značení (λ, μ, ρ, doba průchodu), konzistentní politiky WIP a rezervy vytížení a standardy zpětného tlaku, aby zahlcený navazující systém nemohl kaskádovat napříč službami. SLO a kapacitu stanovujte z analýzy front, ne odhadem, a fronty řiďte jako portfolio se základními hodnotami a přezkumy, aby žádný tým neběžel v izolaci na horko. Analýzu zapečte do správy kapacity a auditu, aby byl cíl rezervy zdokumentovaným rozhodnutím, které někdo vlastní.

**Státní správa.** Nákup, transparentnost a veřejná odpovědnost utvářejí každou volbu kapacity. Kontaktní centra a systémy pro občany dimenzujte podle rozptylu ve špičce (sezona přiznání, okna zápisů), ne podle ročního průměru, a obsaďte je tak, aby vytížení zůstalo od útesu, když poptávka vzroste. Balking a reneging sledujte jako nenaplněnou poptávku veřejnosti, místo abyste je skrývali uvnitř „přijatých hovorů“, a výdaje na kapacitu zdůvodněte odhady doby čekání z Littleova zákona, které auditorům a voleným zástupcům dávají obhajitelný a matematikou podložený argument místo anekdoty.

## Příklady

**Startup.** Pětičlenný SaaS tým topící se v backlogu podpory předpokládá, že potřebuje najmout dalšího agenta. Než peníze utratí, uplatní Littleův zákon: 60 otevřených tiketů a 12 uzavřených denně znamená, že průměrný tiket čeká asi 5 dní, což odpovídá rozzlobeným e-mailům. Na kanbanové nástěnce si všimne, že tikety se hromadí v čekání na inženýrství, ne na podporu, takže omezí rozpracovanou práci a hlášení chyb posílá rovnou do sprintu místo do fronty. Doba průchodu klesne pod dva dny bez nového náboru a uvolněný rozpočet utratí na skutečné úzké hrdlo.

**Podnik.** Platební platforma dimenzující autorizační službu změří λ ≈ 850 požadavků za sekundu a μ ≈ 200 za sekundu na uzel. Naivně je to asi 5 uzlů (ρ = 0,85), ale protože tým ví, že ρ = 0,85 už znamená prudce zvýšenou latenci chvostu, dimenzuje na ρ ≈ 0,65 a podle Littleova zákona předpovídá počty rozpracovaných požadavků a nastavuje hloubky front a časové limity. Incidenty v hlavní sezoně, které se dřív objevovaly „odnikud“, zmizí, protože tým už nepracoval na strmé části křivky.

**Státní správa.** Kontaktní centrum daňového úřadu modeluje podporu v sezoně přiznání jako frontu: špičky příchodů (λ), kapacitu agentů (μ) a zásadně **míru přeskočení (σ)** občanů, kteří po dlouhém čekání hovor vzdají. Tím, že se sleduje balking a reneging, ne jen „přijaté hovory“, vidí vedení skutečnou nenaplněnou poptávku, obsazuje tak, aby vytížení během špiček zůstalo od útesu, a dodatečnou kapacitu zdůvodňuje odhady doby čekání z Littleova zákona, tedy obhajitelným a matematikou podloženým argumentem pro veřejné výdaje místo anekdotického.

## Obchodní zdůvodnění: motivace, ROI a TCO

Teorie front se vyplácí tím, že brání dvěma drahým chybám: **přebytečnému dimenzování** (platbě za nečinnou kapacitu, kterou jste nepotřebovali) a, mnohem škodlivější, **poddimenzování u útesu** (kdy malé zvýšení zátěže způsobí velkou latenci, porušené SLA, opuštěné zákazníky a nouzové výdaje). Protože náklad běhu blízko 100% vytížení je nelineární, úspory z „jen trochu víc zátěže“ jsou malé a stinná stránka katastrofální, právě ta asymetrie, kterou trocha matematiky mění v záměrné rozhodnutí. Výnos se měří v předejitých výpadcích, splněných SLA, udržených zákaznících, kteří by jinak odešli, a klidnějších pohotovostních směnách.

Z hlediska **celkových nákladů vlastnictví** je rámec levný na osvojení (je to znalost, ne nástroj) a zlepšuje téměř každé rozhodnutí o kapacitě, latenci a toku, které velká organizace za život systému učiní. Littleův zákon a limity WIP zkracují doby průchodu, aniž by se cokoli kupovalo (čistá výhra v procesu), zatímco disciplína vytížení vyměňuje skromný a předvídatelný ustálený náklad za odstranění drahých a nepředvídatelných selhání. Chcete-li přesvědčit vedení, přeložte nedávný incident s latencí do křivky vytížení, ukažte, jak by mu cíl rezervy zabránil, a Littleovým zákonem spojte snížení WIP přímo s rychlejším dodáváním.

## Antivzory a úskalí

- **Plánovat kapacitu kolem průměrů:** ignorovat rozptyl, který fronty skutečně vytváří.
- **Běžet na horko:** mířit na 90 % a víc u systémů citlivých na latenci a být šokován latencí chvostu.
- **Počítat přeskočení jako obsluhu:** brát opuštěné zákazníky nebo zamítnuté tikety jako vyřízené a kazit metriky.
- **Vršit WIP:** plést si zaneprázdněnost s propustností a prodlužovat doby průchodu.
- **Optimalizovat neúzké hrdlo:** zlepšovat stupně, které omezením nejsou, a přesouvat frontu jinam.
- **Směšovat MTTR:** hlásit „obnovu“, když se měří „oprava“, nebo naopak.
- **Neomezené fronty:** bez zpětného tlaku, takže přetížený systém degraduje do kolapsu, místo aby odhazoval zátěž.
- **Průměry jako maxima:** navrhovat na průměr a nechat se budit chvostem.

## Model zralosti

- **Úroveň 1, Zahájení:** Fronty (tikety, úkoly, zprávy, nasazení) se neřídí a řeší reaktivně; kapacita se hádá; vytížení běží tam, kde zátěž dopadne; problémy s latencí tým překvapují a hasí se dodatečně.
- **Úroveň 2, Rozvoj:** Několik týmů sbírá základní metriky (propustnost, průměrné čekání), ale čte je jako průměry a uplatňuje nekonzistentně; některé skupiny omezují WIP nebo nechávají rezervu, zatímco jiné běží na horko; neexistuje sdílené značení, takže praxe mezi týmy necestují.
- **Úroveň 3, Standardizace:** Společné značení (λ, μ, ρ, doba průchodu) je zdokumentované a vynucované v celé organizaci; limity WIP a cíle rezervy vytížení se záměrně stanovují u každého systému citlivého na latenci; několik MTTR se rozlišuje; ohraničené fronty se zpětným tlakem jsou výchozím stavem napříč službami.
- **Úroveň 4, Řízení:** Fronty se měří a řídí proti základním hodnotám: míra příchodů, míra obsluhy, vytížení, latence chvostu (p95/p99) a doba průchodu se sledují proti stanoveným cílům a SLO; hloubky front, časové limity a rezerva se odvozují z Littleova zákona, ne hádají; balking, reneging a míra přeskočení se počítají, takže se nabídnutá zátěž odlišuje od obsloužené; rozhodnutí o kapacitě se přezkoumávají na těchto dokladech, ne podle pocitu.
- **Úroveň 5, Orchestrace:** Tok se průběžně modeluje jako fronta front; úzká hrdla se jako trvalá praxe nacházejí a uvolňují; kapacita, SLO a zpětný tlak se přizpůsobují posouvající se poptávce a rozptylu; metriky front se přímo váží na DORA a obchodní KPI a organizace převažuje kapacitu napříč celým tokem, jak se mění obraz zátěže a rizik.

## Náměty k diskusi

1. Na jakém vytížení skutečně běží vaše systémy citlivé na latenci a kde je jejich útes?
2. Uplatněte Littleův zákon na svůj současný backlog: jakou dobu průchodu naznačuje WIP ÷ propustnost a odpovídá realitě?
3. Které z vašich front potichu počítají „přeskočení“ (opuštění, odmítnutí) jako obsloužené?
4. Kde by snížení WIP zkrátilo dobu průchodu levněji než přidání kapacity?
5. Který stupeň toku od nápadu do produkce je skutečným úzkým hrdlem a míří tam vaše zlepšení?
6. Ukazují vaše dashboardy průměry tam, kde vám ve skutečnosti škodí chvost?

## Hlavní poznatky

- Fronty zákazníků, kanbanové nástěnky, fronty zpráv a nasazovací pipeline jsou fronty, které se řídí týmiž zákony.
- **Littleův zákon (κ = λτ)** ukotvuje plánování toku: doba průchodu = WIP ÷ propustnost.
- Vytížení a doba čekání jsou **nelineární**: ponechte rezervu; posledních 15 % je nejdražších.
- Sledujte celý obraz: příchody, obsluhu, úspěchy, **selhání a přeskočení** a čekání; nedovolte, aby se opuštění skrylo.
- Procesy modelujte jako **frontu front** a opravujte **úzké hrdlo**, ne zaneprázdněnost.
- Metriky front se přímo mapují na míry **DORA a toku** a **SLI a SLO** (kapitoly 11.1, 11.2, 9.1) a celé organizaci dávají jeden jazyk pro kapacitu a tok.

## Reference a další četba

- Bob Wescott, *Seven Insights into Queueing Theory* (and *The Every Computer Performance Book*).
- John D. C. Little, "A Proof for the Queuing Formula L = λW" (1961): Little's Law.
- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate*: flow-based DORA metrics that align with queue KPIs.
- Donald Reinertsen, *The Principles of Product Development Flow*: queues, batch size, and WIP economics.
- Daniel Vacanti, *Actionable Agile Metrics for Predictability*: Little's Law applied to kanban.
- Joel Parker Henderson, *Queueing Theory*: notation, KPIs, and queue-of-queues (github.com/joelparkerhenderson/queueing-theory).
- Dan Slimmon, "The most important thing to understand about queues" (2016).
- Wikipedia: "Queueing theory," "M/M/1 queue," "Little's law," "Markov chain."
