# 7.5 Rozhodovací věda a kultura založená na datech

## Přehled a motivace

Rozhodovací věda je praxe propojování dat se skutečnými rozhodnutími, která čerpá ze statistiky, behaviorální vědy a úsudku, aby lidem pomohla dobře volit za nejistoty. Kultura založená na datech je organizační stav, v němž se to děje samo od sebe: lidé sahají po důkazech, pečlivě uvažují o příčině a následku, poctivě sdělují nejistotu a mění přesvědčení, když to data opravňují. Tato kapitola je záměrně završením datové posloupnosti, protože veškerá strategie, inženýrství, analytika a experimentování, které jí předcházejí, jsou bezcenné, pokud nemění rozhodnutí k lepšímu.

U velkých týmů právě zde datové investice nejčastěji selhávají, ne v pipelines, ale na poslední míli od poznatku k akci. Podniky hodně utrácejí za platformy a dashboardy a zásadní rozhodnutí stále činí podle hierarchie, zvyku nebo nejsebejistějšího přednášejícího. Běžným způsobem selhání je datové divadlo: propracované dashboardy a analýzy vyrobené tak, aby vypadaly důsledně, zatímco skutečné rozhodnutí padlo předem a data byla vybrána, aby ho ospravedlnila. Státní správa přidává vysoké sázky a dohled. Politická rozhodnutí ospravedlněná slabými kauzálními tvrzeními mohou špatně rozdělit veřejné peníze a poškodit občany a požadavek odpovědnosti dělá z poctivého uvažování o důkazech občanskou povinnost, ne jen dobrou praxi.

Těžké problémy zde jsou kognitivní a kulturní, ne technické. Lidé si pletou [korelaci s kauzalitou](https://en.wikipedia.org/wiki/Correlation_does_not_imply_causation), ignorují [zavádějící proměnné](https://en.wikipedia.org/wiki/Confounding) (confoundery: skryté veličiny, které pohánějí domnělou příčinu i následek), ukotvují se na prvním čísle, které vidí, a bodové odhady čtou jako jistoty. A v honbě za řízením daty mohou organizace sklouznout do sledování: měřit jednotlivce tak vtíravě, že zničí důvěru a vyprovokují manipulaci. Budovat skutečnou kulturu měření znamená uvažovat správně, věrně sdělovat nejistotu a měřit systémy a výsledky, aniž by se z dat stal nástroj kontroly nad lidmi.

## Klíčové zásady

- Účelem dat jsou lepší rozhodnutí, ne výroba zpráv.
- Rozhodněte, co by změnilo váš názor, dřív než se podíváte na data.
- Korelace není kauzalita; prověřte zavádějící proměnné, než začnete jednat.
- Nejistotu sdělujte poctivě; bodový odhad bez rozpětí zavádí.
- Buďte daty informovaní, ne daty zotročení; úsudek a kontext stále platí.
- Měřte, abyste se učili a zlepšovali systémy, ne abyste sledovali a trestali jednotlivce.
- Měňte přesvědčení, když to důkazy opravňují; změnit názor je síla.
- [Psychologické bezpečí](https://en.wikipedia.org/wiki/Psychological_safety) je předpokladem poctivé analýzy a nesouhlasu.

## Doporučení

### Propojte data s rozhodnutími a vyhněte se datovému divadlu

Analýzu od počátku navažte na konkrétní rozhodnutí: co uděláme jinak podle toho, co zjistíme? Než začnete sbírat data, vyslovte rozhodnutí, možnosti a to, jaký důkaz by mluvil pro kterou, ideálně i to, jaký výsledek by změnil váš názor. To chrání před datovým divadlem, kde analýza jen zdobí už učiněné rozhodnutí. Pokud žádné realistické zjištění volbu nezmění, na analýzu neutrácejte. Učiňte úsudek poctivě a řekněte to. Trvejte na tom, aby prezentace začínaly rozhodnutím a doporučením, ne prohlídkou grafů.

### O kauzalitě uvažujte pečlivě

Většina obchodních a politických otázek je kauzálních (povede tato akce k tomuto výsledku), ale většina dostupných dat je observačních a plných zavádějících proměnných. Učte týmy rozdíl mezi korelací a kauzalitou i pasti: zavádějící proměnné, [výběrové zkreslení](https://en.wikipedia.org/wiki/Selection_bias), obrácenou kauzalitu a falešnou korelaci. U kauzálních tvrzení upřednostňujte randomizované experimenty, kde jsou proveditelné. Kde experimenty nejdou, používejte pečlivé techniky [kauzální inference](https://en.wikipedia.org/wiki/Causal_inference) a své předpoklady uvádějte výslovně, místo abyste sklouzávali od „souvisí s“ ke „způsobuje“. Zvlášť skeptičtí buďte k přesvědčivému příběhu postavenému na jediné korelaci.

### Sdělujte nejistotu zainteresovaným stranám

Čísla podaná jako přesné bodové odhady vyvolávají falešnou jistotu. Sdělujte rozpětí, intervaly spolehlivosti nebo kredibility a klíčové předpoklady za každým údajem. Používejte srozumitelný jazyk a poctivé vizualizace (chybové úsečky, rozpětí, scénářová pásma), aby rozhodující osoby pochopily, co se ví a neví. Rozlišujte, co data ukazují, co z nich vyvozujete a co předpokládáte. Jistotu kalibrujte podle důkazů: prognózu z řídkých dat předkládejte přesně jako takovou. Poctivě sdělená nejistota buduje víc důvěry než falešná přesnost, protože přežije střet s realitou.

### Budujte kulturu měření bez sledování

Vytvořte prostředí, kde týmy běžně definují metriky úspěchu, měří výsledky a učí se z nich, ale měření miřte na systémy, procesy a výsledky, ne na monitorování jednotlivců. Metriky používané ke sledování a řazení lidí se manipulují, plodí strach a ničí poctivost, kterou dobrá rozhodnutí vyžadují (dynamika vystižená [Goodhartovým zákonem](https://en.wikipedia.org/wiki/Goodhart's_law): měřítko, které se stane cílem, přestane být dobrým měřítkem). Upřednostňujte agregované metriky zaměřené na výsledky. Zapojte týmy do volby jejich vlastních měřítek a oddělte metriky pro učení od hodnocení výkonu. Chraňte psychologické bezpečí, aby lidé vynášeli špatné zprávy a nesouhlas brzy.

### Pěstujte zdravé datové návyky a gramotnost

Zvyšujte datovou gramotnost široce, aby lidé uměli kriticky číst graf, zpochybnit definici metriky a rozpoznat zavádějící tvrzení. Udělejte z otázek „jak to víme?“ a „co by změnilo náš názor?“ samozřejmost. Odměňujte lidi za úpravu názorů ve světle důkazů a za experimenty, které informativně selžou. Udělejte bezpečným říct „data nám to neřeknou“ místo vyrábění jistoty. Tón udávají lídři: když na základě důkazů mění rozhodnutí a přiznávají nejistotu, kultura je následuje.

### Chraňte se před zkreslením a zneužitím

Hlídejte předvídatelná zkreslení: [konfirmační zkreslení](https://en.wikipedia.org/wiki/Confirmation_bias) při výběru podporujících dat, [zkreslení přeživších](https://en.wikipedia.org/wiki/Survivorship_bias) při ignorování toho, co chybí, ukotvení na počátečním čísle a zpětnou jasnozřivost (hindsight bias) v postmortemech. Zabudujte revizi ďáblovým advokátem, předregistraci toho, co očekáváte zjistit, a různé pohledy u důležitých analýz. Datovou etiku (spravedlnost, transparentnost a neškození) berte vážně, zejména když rozhodnutí zasahují do živobytí, dávek nebo práv lidí.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody | Nejlépe sedí |
|---|---|---|---|
| Řízení daty (rozhodují data) | Snižuje zkreslení, konzistentní | Ignoruje kontext, manipulovatelné, křehké | Dobře pochopené domény |
| Informování daty (data plus úsudek) | Vyvažuje důkazy a kontext | Pomalejší, vyžaduje úsudek | Složitá nebo nová rozhodnutí |
| Experiment pro kauzalitu | Silný kauzální důkaz | Drahý, pomalý, ne vždy proveditelný | Vysoce sázkové vratné volby |
| Observační inference | Využívá dostupná data | Riziko záměn, slabší tvrzení | Když experimenty nejdou |
| Metriky výsledků a systémů | Pohánějí zlepšení, málo manipulace | Menší individuální odpovědnost | Učící se kultury |
| Sledování jednotlivců | Jemná viditelnost | Manipulace, strach, nahlodaná důvěra | Zřídka oprávněné |

Určujícím napětím je přísnost versus rychlost a proveditelnost. Randomizované experimenty dávají nejsilnější kauzální důkaz, ale stojí čas a u jednorázových strategických nebo politických voleb často nejdou, takže musí stačit pečlivý úsudek o zavádějících proměnných a výslovné předpoklady. Druhé napětí je mezi měřením a důvěrou: čím jemněji měříte jednotlivce, tím víc vidíte a tím méně poctivého chování dostanete. Vyzrálá kultura se kloní k úsudku informovanému daty a k agregovanému měření zaměřenému na výsledky. Přijme o něco menší zdánlivou přesnost výměnou za rozhodnutí, která vydrží, a pracovníky, kteří říkají pravdu.

## Otázky k diskusi s týmem

1. **Říkáte si, co by změnilo váš názor, dřív než se podíváte na data, a je tato otázka zapsaná v rozhodovacích dokumentech?** Nejsilnější obranou kapitoly proti datovému divadlu je před sběrem dat jmenovat rozhodnutí, možnosti a důkaz, který by mluvil pro kterou, ideálně výsledek, který by volbu překlopil. Pokud žádné realistické zjištění rozhodnutí nezmění, poctivé je analýzu vynechat a úsudek učinit otevřeně. Pro podniky a úřady, kde jediná strategická nebo politická volba může promarnit víc, než stojí celý analytický program, má tato disciplína velkou páku. Přineste nedávné rozhodnutí a zeptejte se, zda ho mohlo změnit nějaké zjištění, nebo grafy jen zdobily už dosažený závěr. Není-li otázka „co by změnilo náš názor?“ standardní položkou rozhodovacích dokumentů, udělejte z ní takovou a trvejte na tom, aby prezentace začínaly doporučením, ne prohlídkou grafů.

2. **Když se objeví přesvědčivá korelace, jak prověřujete zavádějící proměnné, než začnete jednat, a upřednostňujete experiment, kde je proveditelný?** Kapitola varuje, že většina obchodních a politických otázek je kauzálních, zatímco většina dostupných dat je observačních a plných zavádějících proměnných, výběrového zkreslení a obrácené kauzality. Její vlastní příklady opakují jednu past: angažovaní zákazníci se sami vybírají do funkce nebo programu, takže surová korelace s nižším odchodem nebo vyšším nalezením práce se při řízeném srovnání rozplyne. Jednat podle takové korelace znamená drahou, špatně zacílenou kampaň nebo politiku. Přineste nedávné rozhodnutí, které stálo na jediné korelaci, a zeptejte se, jaká skrytá proměnná by mohla pohánět obě strany. Kde je experiment proveditelný, upřednostněte ho; kde není, použijte pečlivé metody kauzální inference a předpoklady uveďte výslovně, místo abyste sklouzli od „souvisí s“ ke „způsobuje“.

3. **Jsou vaše metriky zaměřené na zlepšování systémů a výsledků, nebo na monitorování jednotlivců, a oddělili jste metriky pro učení od hodnocení výkonu?** Kapitola vede ostrou čáru: měření namířené na lidi se manipuluje, plodí strach a ničí poctivost, kterou dobrá rozhodnutí vyžadují, což je dynamika, kterou Goodhartův zákon předpovídá, jakmile se měřítko stane cílem. Upřednostňuje agregované metriky zaměřené na výsledky, zapojení týmů do volby vlastních měřítek a ochranu psychologického bezpečí, aby lidé vynášeli špatné zprávy brzy. Ve státním a podnikovém prostředí sledování pracovníků v první linii nahlodává důvěru, která vůbec umožňuje přesná data. Přineste konkrétní otázku: které z vašich metrik by se daly použít k řazení nebo trestání jednotlivců a manipulovali by je lidé pod tlakem? Jsou-li metriky pro učení a hodnocení výkonu propletené, oddělte je, aby měření pohánělo zlepšení, ne obranné chování.

4. **Když číslo dorazí k rozhodující osobě, přichází jako rozpětí s připojenými předpoklady, nebo jako bodový odhad vyvolávající falešnou jistotu?** Kapitola tvrdí, že poctivě sdělená nejistota buduje víc důvěry než falešná přesnost, protože přežije střet s realitou, přesto je tah k jedinému sebejistému číslu silný, když lídr chce čistou odpověď. U velkého týmu je protilehlý tlak skutečný: rozpětí a chybové úsečky mohou na vedoucí, kteří odměňují rozhodnost, působit vyhýbavě, takže se analytici naučí výhrady vypouštět, aby byli slyšeni. Přineste nedávnou zprávu a ověřte, zda rozlišovala, co data ukazují, co jste vyvodili a co jste předpokládali, a zda byla prognóza z řídkých dat označená přesně jako taková. V podnikovém a státním prostředí, kde číslo může skončit v materiálech představenstva, rozpočtovém návrhu nebo veřejném svědectví, je bodový odhad podaný jako jistota závazkem, proto se dohodněte na domácím standardu, že závažná čísla nesou rozpětí, klíčové předpoklady a prosté vyjádření jistoty.

5. **Je tu skutečně bezpečné říct „data nám to neřeknou“ a kdo smí zpochybnit, jak je metrika definovaná?** Kapitola bere datovou gramotnost a psychologické bezpečí jako předpoklady: lidé musejí umět kriticky číst graf, ptát se „jak to víme?“ a přiznat nejistotu bez postihu, jinak kultura ve výchozím stavu vyrábí falešnou jistotu. Napětím pro velkou organizaci je, že široká gramotnost stojí skutečný čas a rozpočet na školení a zpochybnit oblíbenou metriku služebně staršího člověka může působit kariérně nebezpečně, takže neprozkoumaná čísla putují nahoru bez odporu. Přineste doklady, kdo v místnosti skutečně umí prověřit definici a původ metriky, a vzpomeňte, kdy byl naposledy někdo odměněn, ne potrestán, za změnu názoru nebo ohlášení informativního selhání. U podnikových a státních orgánů, kde špatně definované měřítko může pohánět financování nebo veřejné výkaznictví, výslovně jmenujte, kdo má právo metriku zpochybnit, a chraňte ho, když ho využije.

6. **Jak chráníte důležité analýzy před předvídatelným zkreslením a zabudováváte nesouhlas před rozhodnutím, ne po něm?** Kapitola vyjmenovává pasti, které potichu kazí důkazy: konfirmační zkreslení při výběru podporujících dat, zkreslení přeživších při ignorování chybějícího, ukotvení na počátečním čísle a zpětnou jasnozřivost v postmortemech. Protilehlým hlediskem je rychlost, protože ďáblův advokát, předregistrace očekávání a různé pohledy rozhodnutí zpomalují a jako první se vyškrtávají pod tlakem termínu. Přineste nedávnou vysoce sázkovou analýzu a zeptejte se, co by vyplavalo, kdyby byl někdo pověřen hájit opačný názor, a zda si tým zapsal očekávání dřív, než viděl výsledky. V podnikovém a zejména státním prostředí, kde rozhodnutí zasahují do živobytí, dávek nebo práv lidí, berte datovou etiku a strukturovaný nesouhlas jako stálé požadavky na závažné analýzy, ne jako doplňky, které rušné čtvrtletí může potichu vypustit.

## Pohled podle sektoru

**Startup.** Bez analytiků a s několika týdny rezervy na každou sázku je vaše rozhodovací věda jeden návyk, ne funkce: před velkým závazkem se zeptejte, jaký výsledek by změnil váš názor a zda ho levný experiment zodpoví rychleji než porada. Tvrdě se chraňte před vsazením čtvrtletí na jedinou oslnivou korelaci, protože maličký tým se ze špatně zacílené roadmapy nezotaví. Držte to lehké, jeden zapsaný řádek v rozhodovacím dokumentu se signálem, po němž byste skončili, ne formální revize, kterou nikdy neuspořádáte.

**Malá firma.** Pravděpodobně nemáte datového specialistu a analytiku kupujete uvnitř nástrojů, které už používáte, takže rizikem je důvěra v dashboard dodavatele bez otázky, jak je metrika definovaná nebo zda je srovnání férové. Vzácnou pozornost vydejte na uvažování, ne na nástroje: oddělte korelaci od kauzality u jednoho nebo dvou rozhodnutí, která skutečně hýbou byznysem, a řekněte si poctivé rozpětí dřív, než vsadíte hotovost, kterou nedostanete zpět. Když nástroj nabízí automatizaci rozhodnutí, nechte člověka ve smyčce všude, kde by chybná volba stála zákazníka.

**Podnik.** Napříč mnoha týmy je problémem konzistence a správa: sdílené očekávání, že analýzy předem jmenují rozhodnutí a kritéria zastavení, že kauzální tvrzení uvádějí předpoklady a že závažná čísla nesou rozpětí do materiálů představenstva a auditů. Metriky pro učení oddělte od hodnocení výkonu v celé organizaci, aby se měření nezvrtlo ve sledování a manipulaci. Investujte do široké datové gramotnosti a do revizních praxí, jako je ďáblův advokát a předregistrace, aby sebejistý přednášející v měřítku nemohl nahradit důkazy.

**Státní správa.** Zakázky, transparentnost a veřejná odpovědnost zvedají sázky na každé kauzální tvrzení, protože politika ospravedlněná falešnou korelací špatně rozděluje veřejné peníze a může poškodit občany. U evaluace programů upřednostňujte důsledné srovnávací návrhy, účinky sdělujte dozorovým orgánům jako rozpětí s uvedenými předpoklady a uvažování dokumentujte, aby ho audit mohl sledovat. Měření miřte na výsledky programů, ne na sledování referentů, a veřejnosti podejte jasný popis, jak důkazy utvářely rozhodnutí.

## Příklady

**Startup.** Startup před investičním kolem série A si všiml, že uživatelé, kteří se přidali na komunitní fórum, odcházejí mnohem méně, a zakladatelé byli připraveni namířit celou roadmapu na funkce fóra. Než se zavázali, jeden se zeptal, co by změnilo jejich názor, a letmý pohled ukázal, že se na fórum přidávali prostě už oddaní zákazníci. Místo vsazení čtvrtletí na korelaci spustili malý experiment a z otázky „co by změnilo náš názor?“ udělali standardní položku rozhodovacích dokumentů.

**Podnik.** Firma finančních služeb si všimla, že zákazníci používající určitou funkci mají mnohem nižší odchod, a málem spustila drahou kampaň, která na ni měla dotlačit všechny. Revize rozhodovací vědy upozornila na zjevnou zavádějící proměnnou: do funkce se sami vybírali už angažovaní zákazníci. Řízený experiment pak ukázal, že sama funkce má na odchod malý kauzální vliv. Firma se vyhnula velké špatně zacílené investici a vedení zavedlo otázku „co by změnilo náš názor?“ jako standardní před velkými výdaji.

**Státní správa.** Veřejný úřad hodnotící program zaměstnanosti odolal vyhlásit úspěch ze surové statistiky, že účastníci nacházeli práci s vysokou mírou, a uznal, že motivovaní lidé se do takových programů sami vybírají. Použil důsledný srovnávací návrh a odhadovaný účinek sdělil dozorovým orgánům jako rozpětí s uvedenými předpoklady. Měření se zaměřilo na výsledky programu, ne na sledování referentů, což zachovalo důvěru v první linii a přitom stále pohánělo odpovědnost a zlepšování.

## Obchodní zdůvodnění: motivace, ROI a TCO

ROI rozhodovací vědy jsou zamezené náklady sebejistých chybných rozhodnutí a lepší kvalita rozhodnutí, která organizace činí tisíckrát. Jediná zásadní strategická nebo politická volba ospravedlněná falešnou korelací může promarnit mnohem víc, než stojí celá stavba dobrých rozhodovacích praxí. Lepší kalibrace (vědět, co víte a nevíte) vám umožňuje přiměřeně velké sázky a vyhnout se jak lehkomyslným závazkům, tak ochromení. V souhrnu se kultura informovaná daty skládá: každý tým s o něco lepšími, lépe zdůvodněnými rozhodnutími je ohromná páka.

Náklady na přijetí jsou většinou kulturní a vzdělávací: školení datové gramotnosti, čas na pečlivou analýzu a revizi a ochota vedení měnit rozhodnutí a přiznávat nejistotu. V penězích je levnější než platformy z dřívějších kapitol, ale těžší ji zavést, protože od mocných lidí žádá, aby se nechali řídit důkazy. Zvažte ji proti ceně nepřijetí: datové divadlo, které plýtvá analytickým úsilím, rozhodnutí poháněná nejsebejistějším hlasem, kauzální tvrzení hroutící se při střetu s realitou a tam, kde se uchytí sledování, pracovníci manipulující metriky a skrývající špatné zprávy. Argument pro vedení je prostý. Veškerá dřívější datová investice se vyplatí jen tehdy, je-li poslední míle od poznatku k rozhodnutí v pořádku, a rozhodovací věda je právě tou poslední mílí.

## Antivzory a úskalí

- Datové divadlo: analýza vyrobená k ospravedlnění už učiněného rozhodnutí.
- Sklouznutí od „koreluje s“ ke „způsobuje“ bez prověření zavádějících proměnných.
- Podávání bodových odhadů jako jistot se skrytým rozpětím nejistoty.
- Konfirmační zkreslení: hledání jen dat podporujících preferovaný závěr.
- Rozhodnutí HiPPO, kdy názor nejlépe placené osoby přebije důkazy.
- Proměna metrik v individuální sledování, které provokuje manipulaci a strach.
- Goodhartův zákon v praxi: cílová metrika, která přestává měřit to, na čem záleží.
- Trestání lidí za informativní selhání, které zabíjí poctivost a experimentování.

## Model zralosti

1. **Zahájení.** Rozhoduje se podle hierarchie a intuice a vyhrává nejhlasitější nebo nejseniornější hlas. Korelace se volně považuje za kauzalitu, nejistota se ignoruje a těch pár používaných metrik sleduje jednotlivce a manipuluje se.
2. **Rozvoj.** Některé týmy se dívají do dat a vnímají kauzální pasti, ale analýza bývá selektivní, vyrobená k ospravedlnění už učiněného rozhodnutí. Nejistota se sděluje zřídka a praxe měření jsou mezi týmy nekonzistentní.
3. **Standardizace.** Organizace dokumentuje a vynucuje sdílenou praxi: analýzy jsou navázané na jmenované rozhodnutí s předem danými kritérii, týmy rozlišují korelaci od kauzality a u kauzálních tvrzení upřednostňují experimenty, čísla nesou rozpětí a uvedené předpoklady a měření míří na výsledky, ne na jednotlivce, s chráněným psychologickým bezpečím.
4. **Řízení.** Kvalita rozhodnutí se měří a řídí proti základním hodnotám. Organizace sleduje, jak často analýzy jmenovaly signál zastavení dřív, než přišla data, jaký podíl závažných údajů vyšel se sděleným rozpětím, kolik kauzálních tvrzení stálo na experimentech oproti holé korelaci a zda se rozhodnutí obracela podle důkazů. Praxe chránící před zkreslením, jako předregistrace a revize ďáblovým advokátem, se auditují a metriky, které se začínají manipulovat, se zachytí a vyřadí.
5. **Orchestrace.** Zdravé uvažování se průběžně zlepšuje a integruje napříč organizací. Otázka „co by změnilo náš názor?“ je před každým zásadním rozhodnutím rutinou, kauzální přísnost a poctivá nejistota jsou kulturními normami a lídři viditelně mění názor podle důkazů a přiznávají, co neznají. Měření pohání učení bez sledování, rozhodovací praxe se přizpůsobuje, jak se posouvá organizace a její rizika, a díky tomu se na všech úrovních rozhoduje lépe.

## Náměty k diskusi

- Kde ve vaší organizaci data jen zdobí už učiněná rozhodnutí?
- Které nedávné rozhodnutí stálo na korelaci, která nemusí být kauzální?
- Jak poctivě vaše zprávy sdělují nejistotu a kdo se rozpětím brání?
- Míří vaše metriky na zlepšování systémů, nebo na monitorování jednotlivců?
- Kdy naposledy lídr viditelně změnil rozhodnutí kvůli datům?
- Jak zabránit, aby honba za měřením sklouzla do sledování?

## Hlavní poznatky

- Smyslem dat jsou lepší rozhodnutí; chraňte se před datovým divadlem.
- Řekněte, co by změnilo váš názor, dřív než se podíváte na data.
- Nikdy si nepleťte korelaci s kauzalitou; prověřujte zavádějící proměnné a upřednostňujte experimenty.
- Nejistotu sdělujte poctivě; falešná přesnost zničí důvěru, když selže.
- Buďte daty informovaní, ne daty zotročení; úsudek a kontext stále platí.
- Měřte systémy a výsledky pro učení, ne jednotlivce pro sledování.
- Chraňte psychologické bezpečí, aby lidé měnili názory a vynášeli špatné zprávy.

## Reference a další četba

- Daniel Kahneman, "Thinking, Fast and Slow."
- Judea Pearl and Dana Mackenzie, "The Book of Why."
- Douglas W. Hubbard, "How to Measure Anything."
- Nate Silver, "The Signal and the Noise."
- Cathy O'Neil, "Weapons of Maths Destruction."
- Darrell Huff, "How to Lie with Statistics."
- Philip Tetlock and Dan Gardner, "Superforecasting."
- Charles Wheelan, "Naked Statistics."
