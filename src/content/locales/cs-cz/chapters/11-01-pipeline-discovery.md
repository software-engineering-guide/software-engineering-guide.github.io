# 11.1 Pipeline discovery

## Přehled a motivace

Pipeline discovery je tok práce, který rozhoduje, **co stavět a proč**, a před dodáváním i vedle něj definuje, **jak bude vypadat úspěch**. Zatímco dodávací pipeline (kapitola 11.2) mění ověřené nápady v běžící software, pipeline discovery mění problémy, doklady a strategii v prioritizovanou a testovatelnou sadu zamýšlených výsledků. V moderní praxi obě běží průběžně a souběžně, často jako *dvoukolejný* vývoj, ne jako po sobě jdoucí fáze. Discovery dál zásobuje dodávání připravenou prací s odstraněným rizikem a dobrým zarámováním a dodávání dál vrací do discovery data o výsledcích ze skutečného světa.

U velkých týmů je slabá pipeline discovery nejdražším způsobem selhání v softwaru. Tým s vynikajícím dodáváním a slabým discovery efektivně staví špatnou věc: dodává rychle, plní cíle velocity a přesto nehne žádnou obchodní metrikou. Náklad je na inženýrských dashboardech neviditelný a v rozvaze obrovský. Pipeline discovery je způsob, jak tento náklad zviditelnit: nutí cíle být výslovné, měřitelné a vyvratitelné dřív, než vložíte velké investice.

Podnikové a státní prostředí zvyšuje sázky. Podniky koordinují desítky týmů proti společné strategii, takže nesladěné místní cíle se skládají do promarněných portfolií. Vládní programy vážou víceleté veřejné financování na zákonem uložené mandáty, kde „postavili jsme, co stálo ve smlouvě“ není obhajoba, pokud se výsledek (obsloužení občané, zkrácené čekací doby, předejité podvody) nikdy nedostaví. Disciplinovaná pipeline discovery, vyjádřená cíli, mírami a výslovnými kvalitativními požadavky, je způsob, jak oba udržují svůj záměr auditovatelný.

## Klíčové zásady

- **Výsledky před výstupy.** Měřte změnu, kterou vytváříte pro uživatele a byznys, ne funkce, které dodáváte.
- **Záměr udělejte výslovným a měřitelným.** Cíl, který nezměříte, je názor, který nemůžete řídit.
- **Snižte riziko dřív, než začnete stavět.** Nejlevnější experiment poráží nejsebejistější názor.
- **Discovery a dodávání běží průběžně a souběžně**, ne jako po sobě jdoucí brány.
- **Kvalitativní atributy jsou požadavky, ne dodatečné nápady.** Spolehlivost, bezpečnost a přístupnost se objevují a specifikují, nespoléhá se na naději.
- **Sladění poráží místní optimalizaci.** Vnořené cíle napojují týmovou práci na strategii.
- **Uzavřete smyčku.** Dodané výsledky jsou doklady, které se vracejí do discovery.

## Doporučení

### Směr rámujte pomocí OKR

Strategii s prací týmů propojte pomocí **[cílů a klíčových výsledků](https://en.wikipedia.org/wiki/OKR) (OKR)**. *Cíl* (Objective) je kvalitativní a inspirativní vyjádření žádaného koncového stavu („Udělat první onboarding bez námahy“). *Klíčové výsledky* (Key Results) jsou malý počet (obvykle 2-4) měřitelných výsledků, které dokazují, že se cíl plní („Zvýšit sedmidenní aktivaci ze 40 % na 60 %“; „Snížit počet tiketů podpory o onboardingu o 30 %“). Klíčové výsledky vyjadřují **výsledky**, ne úkoly: „dodat nového průvodce“ je úkol převlečený za výsledek.

OKR kaskádujte *sladěním*, ne diktátem: vedení stanoví malý počet firemních cílů; týmy navrhují klíčové výsledky a vlastní cíle, které na ně navazují. Stanovujte je v pravidelném rytmu (běžně čtvrtletně s ročním rámcem), v polovině cyklu je přezkoumejte a na konci poctivě ohodnoťte. Držte je odděleně od hodnocení výkonu: OKR hodnocené kvůli odměně se rychle podsazují. Jak se OKR napojují na řízení portfolia a programů, viz kapitolu 10.1.

### Zdraví sledujte pomocí KPI

Odlišujte **[klíčové ukazatele výkonnosti](https://en.wikipedia.org/wiki/Performance_indicator) (KPI)** od OKR. OKR popisují *změnu*, kterou v tomto období chcete; KPI popisují *průběžné zdraví*, které musíte udržovat bez ohledu na to, co měníte (dostupnost, míra konverze, náklady na transakci, spokojenost zákazníků). Metrika může být obojím (KPI, kterým se aktivně snažíte pohnout, se stává klíčovým výsledkem), ale většina KPI jsou zábradlí, která sledujete, ne cíle, ke kterým sprintujete.

Každou důležitou metriku klasifikujte jako **předstižnou** (prediktivní a použitelnou hned, jako registrace do zkušební verze), nebo **zpožděnou** (potvrzující a pomalou, jako roční tržby). Discovery se opírá o předstižné ukazatele, aby řídilo dřív, než zpožděné potvrdí. Pozor na ješitné metriky, které spolehlivě rostou, ale nic nepředpovídají (hrubé zobrazení stránek, celkový počet registrovaných uživatelů); upřednostňujte poměrové a kohortové metriky, které odolávají manipulaci. O mašinerii analytiky a experimentování za těmito mírami viz kapitoly 7.3 a 7.4.

### Kvalitativní atributy systému specifikujte výslovně

Funkční požadavky říkají, co systém dělá. **Kvalitativní atributy systému** („-ility“: spolehlivost, výkon, škálovatelnost, bezpečnost, přístupnost, udržovatelnost, provozovatelnost) říkají, jak dobře to musí dělat. Ty se běžně objevují nedostatečně: všichni je předpokládají, nikdo je nespecifikuje a vyplouvají jako produkční incidenty. Berte je jako plnohodnotný výstup discovery. Pro každou iniciativu určete **architektonicky významné požadavky** (kvalitativní nároky, které podstatně utvářejí architekturu). Kvantifikujte je („p99 latence pod 200 ms při desetinásobné současné zátěži“; „WCAG (pokyny pro přístupnost webového obsahu) 2.2 AA“; „cílová doba obnovy 15 minut“). A kde můžete, zakódujte je jako automatizované **fitness funkce** (spustitelné kontroly, které průběžně ověřují kvalitativní atribut), které dodávací pipeline umí zkontrolovat. To je doplněk na straně discovery ke kapitole 3.1 (základy architektury) a kapitole 3.5 (škálovatelnost, výkon, odolnost).

### Každý cíl udělejte SMART

Ať píšete klíčový výsledek, akceptační kritérium, nebo kvalitativní cíl, použijte test **[SMART](https://en.wikipedia.org/wiki/SMART_criteria)**:

- **Specifický (Specific):** pojmenovává jeden jasný a jednoznačný výsledek.
- **Měřitelný (Measurable):** má metriku a zdroj pravdy.
- **Dosažitelný (Achievable):** je realistický vzhledem k omezením a dokladům.
- **Relevantní (Relevant):** navazuje na vyšší cíl a na hodnotu pro uživatele.
- **Časově ohraničený (Time-bound):** má termín nebo datum přezkumu.

„Zlepšit výkon“ selhává v každém písmenu. „Do konce třetího čtvrtletí snížit mediánový čas pokladny z 8 s na 3 s pro mobilní uživatele, měřeno monitoringem skutečných uživatelů“ projde všemi pěti. Kritéria SMART mění vágní ambici ve vyvratitelné tvrzení, které discovery může testovat a dodávání ověřit.

### Veďte průběžné discovery opřené o doklady

Discovery uspořádejte jako opakovatelnou pipeline, ne jednorázovou fázi:

1. **Vnímejte.** Sbírejte signály: uživatelský výzkum, data z podpory, analytiku, podněty z trhu a souladu.
2. **Rámujte.** Mapujte příležitosti (*strom příležitostí a řešení* spojuje žádaný výsledek s potřebami uživatelů a kandidátními řešeními, která by ho mohla pohnout).
3. **Formulujte hypotézy.** Předpoklady uveďte jako vyvratitelná tvrzení: „Věříme, že [změna] způsobí [výsledek] pro [segment], a poznáme to podle toho, zda se pohne [míra].“
4. **Experimentujte.** Nejriskantnější předpoklady ověřte nejlevnějším testem: rozhovory, prototypy, testy falešných dveří (inzerování dosud nepostavené funkce, aby se změřila skutečná poptávka), [A/B experimenty](https://en.wikipedia.org/wiki/A/B_testing) (randomizovaná srovnání dvou variant, kapitola 7.4).
5. **Rozhodněte.** Vytrvejte, změňte směr, nebo zahoďte a přeživší pošlete do dodávacího backlogu s připojenými kritérii úspěchu SMART.

Výstupem pipeline discovery není seznam funkcí; je to proud *ověřených a měřitelných sázek* připravených k dodání.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| **Cíle orientované na výsledky (OKR)** | Slaďují týmy na dopad; posilují autonomii v tom, *jak* | Těžko se dobře píšou; svádí k doplňování úkoly; zašuměná atribuce |
| **Roadmapy výstupů a funkcí** | Předvídatelné, snadno se sdělují a smluvně vážou | Odměňují dodání před dopadem; skrývají riziko špatné věci |
| **Těžké discovery předem** | Snižuje plýtvání stavbou; silné požadavky | Zpomaluje start; riziko paralýzy analýzou; předpoklady stále neověřené |
| **Průběžné dvoukolejné discovery** | Průběžně snižuje riziko; rychlá zpětná vazba | Vyžaduje výzkumnou kapacitu a disciplínu; hůř se plánuje |
| **Výslovné kvalitativní atributy jako cíle SMART** | Předchází překvapením z „-ilit“; auditovatelné | Námaha s kvantifikací; může příliš svazovat rané zkoumání |

Ústředním napětím je **závazek proti učení**. Podniky a zejména státy často potřebují pevné závazky kvůli rozpočtování a smlouvám, což táhne k roadmapám výstupů. Dobré výsledky potřebují prostor k učení, což táhne k OKR a experimentům. Řešte to takto: pevně se zavazujte k *problémům a výsledkům* a *řešení* držte volně.

## Otázky k diskusi s týmem

1. **Kdo ve vašem týmu discovery skutečně vlastní a má kapacitu ho provozovat průběžně, ne jako jednorázový sprint?** Dvoukolejný vývoj funguje jen tehdy, když někdo drží kolej discovery otevřenou každý týden, ne jen na začátku čtvrtletí. Ve velké organizaci discovery často nemá vyhrazeného vlastníka, takže se zhroutí na toho, kdo má volný čas, tedy na nikoho, a tým se sesune ke stavění. Přineste doklady: spočítejte, kolik z posledních deseti funkcí prošlo před stavbou zdokumentovanou hypotézou a levným testem a kolik šlo rovnou do backlogu. V podnikovém a státním prostředí, kde jedna nesladěná iniciativa může promarnit několik týmových čtvrtletí, jmenujte vlastníka produktu nebo trio (produkt, design, inženýrství) odpovědné za smyčku vnímat, rámovat, formulovat, experimentovat a rozhodovat. Nevlastní-li ji nikdo, obsaďte ji dřív, než se budete hádat o čemkoli jiném.

2. **Které ze současných iniciativ mají architektonicky významné požadavky, které jste nikdy nekvantifikovali, a mohli byste některé zakódovat jako fitness funkce?** „-ility“ (spolehlivost, výkon, bezpečnost, přístupnost) se předpokládají a pak vyplavou jako produkční incidenty. Projděte každou aktivní iniciativu, ptejte se, které kvalitativní atributy podstatně utvářejí architekturu, a zkontrolujte, zda má každý číslo a zdroj pravdy: „p99 pod 200 ms při desetinásobné zátěži“, „WCAG 2.2 AA“, „cílová doba obnovy 15 minut“. U podniku a státu nekvantifikované požadavky na přístupnost nebo bezpečnost vytvářejí přímou právní a auditní expozici. Signálem, který přinést, jsou poslední tři incidenty: kolik se vystopovalo ke kvalitativnímu atributu, který nikdo nespecifikoval? Kde můžete cíl proměnit v automatizovanou fitness funkci, kterou dodávací pipeline kontroluje, udělejte to, protože specifikovaný, ale nevynucený cíl se rozjíždí.

3. **Když jste se naposledy zavázali k řešení, otestovali jste nejdřív nejriskantnější předpoklad, nebo ten nejsnazší?** Týmy spolehlivě ověřují předpoklad, se kterým jsou nejpohodlnější, a vynechávají ten, který by nápad skutečně zabil. U každé iniciativy vypište její předpoklady (žádoucnost, životaschopnost, proveditelnost) a seřaďte je podle „jak mrtvý je nápad, pokud se tady mýlíme“, a nejlevnější test namiřte na vrchol seznamu. Ve velkém na tom záleží, protože sebejistý a seniorní tým může zavázat čtvrtletí inženýrství na neověřené přesvědčení a náklad zůstane neviditelný až do spuštění. Přineste artefakt: poslední hypotézu vyjádřenou jako „Věříme, že [změna] způsobí [výsledek] pro [segment], měřeno [metrikou]“, a ptejte se, zda jste ji otestovali, nebo jen postavili. Neumíte-li pojmenovat nejriskantnější předpoklad, nejste připraveni vázat stavební kapacitu.

4. **Kolik z vašich klíčových výsledků jsou skutečné výsledky a kolik úkoly nebo termíny dodání v rouše výsledku?** Jediným nejčastějším selháním plánování orientovaného na výsledky je doplňování klíčových výsledků prací, kterou jste už plánovali udělat („spustit nového průvodce“), místo změny, kterou má ta práce způsobit („zvýšit sedmidenní aktivaci ze 40 % na 60 %“). Ve velkém to potichu maří celý smysl: desítky týmů hlásí zeleně, zatímco se nehne žádná obchodní metrika, protože se všichni ohodnotili za dodání. Protilehlý tah je skutečný, roadmapy výstupů se snáze sdělují, smluvně vážou a prognózují, a právě proto se vkrádají zpět. Přineste současnou sadu OKR, každý klíčový výsledek označte jako výsledek, nebo výstup, a pak zkontrolujte, zda se hodnocení OKR neplete s odměňováním, protože výsledky vázané na plat se rychle podsazují. U podnikových a státních portfolií, kde se financování váže na uvedené cíle, je roadmapa výstupů bez míry výsledku auditním nálezem, který čeká na příležitost; trvejte na tom, aby se každá iniciativa pevně zavázala k problému a měřitelnému výsledku a řešení držela volně.

5. **Které z vašich KPI by dál stoupaly, i kdyby se produkt zhoršoval, a jaká zábradlí chrání metriky, kterými se aktivně snažíte pohnout?** Každá metrika povýšená na cíl zve [Goodhartův zákon](https://en.wikipedia.org/wiki/Goodhart%27s_law): jakmile se míra stane cílem, lidé optimalizují míru, ne to, co měla zastupovat. Ješitné metriky (hrubá zobrazení stránek, kumulativní registrovaní uživatelé) spolehlivě rostou a nic nepředpovídají, zatímco jediný klíčový výsledek honěný bez zábradlí lze splnit zhoršením něčeho, co jste nikdy nepojmenovali. Napětím je, že předstižné ukazatele vám dovolí řídit brzy, ale jsou zašuměné a manipulovatelné, zatímco zpožděné jsou důvěryhodné, ale potvrzují příliš pozdě na to, abyste jednali. Přineste inventář metrik rozdělených na předstižné a zpožděné a na cíl a zábradlí a každý cíl otestujte otázkou „jak by chytrý tým dosáhl tohoto čísla a přitom produkt zhoršil“. V regulovaném a veřejném prostředí zveřejňujte zábradlí vedle cílů, protože dozorový orgán, který vidí jen titulkovou metriku, neodliší skutečnou veřejnou hodnotu od zmanipulovaného čísla.

6. **Když dodávání něco odešle, jak se výsledek ze skutečného světa vlastně vrací do discovery, nebo zůstává smyčka otevřená?** Dvoukolejný vývoj se zhodnocuje, jen když dodané výsledky proudí zpět jako doklady pro další kolo; když smyčka zůstává otevřená, týmy dodávají, slaví a nikdy se nedozvědí, zda se sázka vyplatila, takže se tytéž neověřené předpoklady opakují. Ve velké organizaci je cesta zpětné vazby místem, kde odpovědnost nejspíš propadne mezerou: dodávání vlastní vydání, analytika vlastní dashboard a nikdo nevlastní srovnání slíbeného klíčového výsledku se zjištěným. Přineste posledních deset dodaných iniciativ a u každé se ptejte, zda někdo zkontroloval metriku výsledku proti původnímu cíli SMART a zda tato kontrola změnila následné rozhodnutí. U podnikových a státních programů vážících víceleté financování jmenujte rytmus a vlastníka pro vyřazování nebo přerámování funkcí, které svou metrikou nepohnuly, protože dodaná funkce, kterou nikdo neprohlédne, se stává trvalým nákladem bez odpovědného přezkumu.

## Pohled podle sektoru

**Startup.** S drobným týmem a krátkou přistávací dráhou je vaše pipeline discovery záměrně lehká, ale nikdy nevynechaná: den rozhovorů se zákazníky a test falešných dveří stojí téměř nic proti týdnům, které spálí špatná stavba. Zvolte jeden předstižný ukazatel zastupující vaši základní hodnotu, každou sázku vyjádřete jako jedinou vyvratitelnou hypotézu a nápady zabíjejte dřív, než napíšete kód, ne potom. Formální OKR jsou v pěti lidech přehnané; jeden poctivý měřitelný výsledek za cyklus stačí, aby se rychlost nezměnila v pohyb bez pokroku.

**Malá firma.** Nejspíš nemáte vyhrazeného výzkumníka ani produktového analytika, proto discovery berte jako návyk, ne roli: pár strukturovaných rozhovorů se skutečnými zákazníky a prostá metrika, kterou už sbíráte. Vévodí otázka postavit, nebo koupit, protože většina kvalitativních atributů (spolehlivost, bezpečnost, přístupnost) je levnější od renomovaného dodavatele než specifikovat a vynucovat sami. Napište jeden nebo dva cíle SMART, abyste poznali, zda koupený nástroj nebo malá stavba skutečně pohnuly výsledkem, a nevěnujte vzácný rozpočet funkcím, které nikdo nepotvrdil, že je chce.

**Podnik.** Měřítko mění discovery v problém koordinace napříč desítkami týmů: bez sdíleného rytmu OKR a společné definice „výsledku“ se místní cíle rozjíždějí a zdvojují a nesladěné sázky se skládají do promarněných portfolií. Standardizujte, jak se kvantifikují architektonicky významné požadavky, a zakódujte je jako fitness funkce, aby se kvalitativní atributy řídily, ne předpokládaly. Discovery řiďte jako portfolio s výslovnými kritérii ukončení a smyčkou, která dodané metriky výsledků vrací do dalšího cyklu, aby vedení řídilo podle dopadu, ne podle backlogu funkcí.

**Státní správa.** Nákup a víceleté financování vyžadují pevné závazky, které silně táhnou ke smlouvám o výstupech, a přesto veřejná hodnota žije ve výsledcích: obsloužení občané, zkrácené čekání, snížená zátěž. Programy rámujte kolem měřitelných veřejných výsledků a nepodkročitelných kvalitativních atributů (přístupnost WCAG, srozumitelný jazyk, bezpečnost) a doklady z discovery, včetně testování použitelnosti s uživateli asistenčních technologií, udělejte součástí záznamu, který dozorové orgány mohou auditovat. Úspěch definujte jako výsledky pro poplatníky nebo občany, ne jako dodané moduly, aby „postavili jsme, co stálo ve smlouvě“ nikdy nemohlo nahradit výsledek, který se nedostavil.

## Příklady

**Startup.** Čtyřčlenný tým v seed fázi stavějící plánovací aplikaci pro kadeřnictví je v pokušení postavit widget pro online rezervace, protože o něj žádalo několik hlasitých uživatelů. Místo toho provede týden discovery: pět rozhovorů s majiteli, tlačítko falešných dveří „Rezervovat online“ na marketingovém webu a jediný předstižný ukazatel (procento termínů, na které se zákazník nedostaví). Rozhovory a data o klikání ukáží, že skutečnou bolestí jsou nedostavení, ne rezervace, takže napíšou jeden klíčový výsledek SMART (v tomto čtvrtletí snížit u pilotních salonů nedostavení z 22 % pod 10 %) a nejdřív dodají malou funkci zálohy a připomínky a rezervační widget zruší dřív, než napíšou jediný řádek.

**Podnik.** Platební skupina retailové banky nahradí roadmapu s počtem funkcí třemi čtvrtletními OKR, z nichž jedno je „Ať každodenní platby působí okamžitě“ s klíčovými výsledky pro čas potvrzení převodu na p95, úspěšnost na první pokus a kontakty na podporu kolem plateb. Kvalitativní atributy systému se specifikují předem (dostupnost 99,99 %, potvrzení pod jednu sekundu, minimalizovaný rozsah PCI-DSS (standardu bezpečnosti dat platebních karet)) a zapojí se do dodávání jako fitness funkce. Discovery vede týdenní rozhovory se zákazníky a testy falešných dveří, než se zaváže inženýrská kapacita. Dvě kandidátní funkce discovery zabije, protože nepohnuly předstižnými ukazateli (ušetří odhadem dvě čtvrtletí stavebního úsilí), zatímco menší a neokázalá oprava latence pohne klíčovým výsledkem nejvíc.

**Státní správa.** Národní daňový úřad modernizující online podávání přiznání stanoví programový cíl „Snížit zátěž podávání přiznání pro běžné poplatníky“ s klíčovými výsledky SMART: zkrátit mediánový čas do podání z 45 na 20 minut, zvýšit úspěšné dokončení samoobsluhy z 60 % na 85 % a splnit WCAG 2.2 AA a standardy srozumitelného jazyka jako nepodkročitelné kvalitativní atributy. KPI (dostupnost v sezoně přiznání, objem hovorů v call centru) se sledují jako zábradlí. Discovery před každým vydáním používá moderované testy použitelnosti se skutečnými poplatníky, včetně uživatelů asistenčních technologií. Protože se úspěch definuje jako výsledky pro poplatníky, ne jako dodané moduly, program může dozorovým orgánům ukázat měřitelnou veřejnou hodnotu, ne jen útratu.

## Obchodní zdůvodnění: motivace, ROI a TCO

Výnosu pipeline discovery vévodí **předejité plýtvání**. Zkušenost odvětví, potvrzovaná programy řízených experimentů ve velkých technologických firmách, opakovaně zjišťuje, že velký podíl postavených funkcí, často uváděný kolem poloviny nebo víc, nepřináší měřitelné zlepšení nebo cílovou metriku přímo poškozuje. Předpokládejme, že byť jen čtvrtina stavební kapacity týmu jde na nápady, které by discovery levně zabilo. Pipeline se pak mnohonásobně zaplatí: týden uživatelského výzkumu a test falešných dveří stojí téměř nic proti čtvrtletí inženýrství plus průběžné zátěži údržby nepoužívané funkce.

Na rámování **[celkových nákladů vlastnictví](https://en.wikipedia.org/wiki/Total_cost_of_ownership)** (TCO) záleží, protože neověřené funkce po spuštění nejsou zdarma. Každá dodaná funkce nese trvalé náklady: údržbu, testování, bezpečnostní plochu, podporu a kognitivní zátěž (kapitola 10.4). Zabít špatný nápad v discovery znamená vyhnout se nejen nákladu stavby, ale celému ocasu vlastnictví. Výslovné kvalitativní atributy se řídí stejnou logikou: specifikovat spolehlivost a přístupnost jako cíle SMART předem je mnohem levnější než je doplňovat po výpadku, úniku nebo žalobě.

Chcete-li vedení přesvědčit, posuňte rozhovor z „kolik dodáváme“ na „o kolik hýbeme metrikami, na kterých záleží“, a ukažte pár konkrétních příkladů drahých funkcí, které nepohnuly ničím. Náklady zavedení jsou skromné (výzkumná kapacita, rytmus OKR a disciplína psát kritéria SMART) a hlavní riziko *nezavedení* je tiché, nespočítané a kumulující se.

## Antivzory a úskalí

- **Roadmapy funkcí převlečené za strategii:** seznamy výstupů bez uvedeného výsledku nebo míry.
- **Klíčové výsledky, které jsou úkoly:** „spustit X“ místo „zlepšit Y o Z“.
- **Divadlo OKR:** cíle napsané, založené a nikdy nepřezkoumané ani neohodnocené.
- **Podsazená nebo hrdinská OKR:** cíle nastavené tak, aby zaručily 100 % (nic se nenaučíte), nebo fantazijní napnutí bez plánu.
- **Nespecifikované kvalitativní atributy:** spolehlivost, bezpečnost a přístupnost předpokládané, ne kvantifikované, a pak objevené v produkci.
- **Ješitné metriky:** míry, které vždy rostou a nic nepředpovídají.
- **Discovery jako jednorázová fáze:** „discovery sprint“ na začátku a pak žádné další ověřování.
- **Stavět řešení dřív, než se otestuje předpoklad:** vynechat nejlevnější experiment, protože si tým věří.
- **Fixace na metriku a [Goodhartův zákon](https://en.wikipedia.org/wiki/Goodhart%27s_law):** jakmile se míra stane cílem, přestane být dobrou mírou; vyvažujte zábradelními KPI.

## Model zralosti

- **Úroveň 1, Zahájení:** Práce je definovaná jako funkce na roadmapě a úspěchem je „dodali jsme to“. Neexistují výslovné míry výsledků ani kvalitativní cíle; discovery se děje náhodou, pokud vůbec, a rozhodnutí žene nejhlasitější názor.
- **Úroveň 2, Rozvoj:** OKR a KPI existují v některých týmech, v jiných ne; cíle se uvádějí, ale často mají tvar výstupů; kvalitativní atributy jsou pojmenované, ale nekvantifikované. Tým může provést jednorázový „discovery sprint“ a pak přestat ověřovat, jakmile začne stavba, takže praxe je skutečná, ale napříč organizací nekonzistentní.
- **Úroveň 3, Standardizace:** V celé organizaci jsou zdokumentované a očekávané konzistentní rytmus OKR sladěný se strategií, klíčové výsledky SMART a specifikované a testovatelné kvalitativní atributy. Discovery je uznaná a obsazená činnost s hypotézami a experimenty a architektonicky významné požadavky se pro každou iniciativu určují, ne předpokládají.
- **Úroveň 4, Řízení:** Portfolio se měří proti základním hodnotám. Předstižné a zpožděné ukazatele, úspěšnost discovery a výsledek, kterým každá dodaná sázka skutečně pohnula, se sledují proti jejímu cíli SMART; hypotézy se hodnotí podle dokladů a kritéria ukončení se vynucují; fitness funkce průběžně hlásí soulad s kvalitativními atributy, takže odchylka od specifikovaného cíle spolehlivosti, výkonu nebo přístupnosti se zachytí daty, ne v incidentu.
- **Úroveň 5, Orchestrace:** Průběžné dvoukolejné discovery je integrované s portfoliem, rizikem a rozpočtováním; ověřené sázky plynule proudí do dodávání a metriky výsledků se automaticky vracejí, aby řídily další kolo. Předstižné ukazatele řídí investice a organizace rutinně iniciativy vyřazuje, mění jejich rozsah a převažuje je podle dokladů a přizpůsobuje samu pipeline, jak se posouvají trh a metriky.

## Náměty k diskusi

1. Podívejte se na svou současnou roadmapu: kolik položek uvádí měřitelný výsledek a kolik jen funkci k dodání?
2. Které klíčové výsledky vašeho týmu jsou ve skutečnosti převlečené úkoly a jak byste je přepsali?
3. Na kterých kvalitativních atributech systému váš produkt závisí a nikdy nebyly výslovně kvantifikovány?
4. Jaký nejlevnější experiment mohl zabít vaši poslední nezdařenou funkci dřív, než jste ji postavili?
5. Jak řešíte napětí mezi pevnými závazky, které vyžaduje rozpočtování a nákup, a učením, které vyžadují dobré výsledky?
6. Které z vašich KPI by dál stoupaly, i kdyby se produkt zhoršoval?

## Hlavní poznatky

- Pipeline discovery rozhoduje o *co* a *proč* a definuje úspěch **dřív**, než dodávání zaváže zdroje.
- Pro změnu, kterou chcete, používejte **OKR**, pro zdraví, které udržujete, **KPI** a metriky dělte na předstižné a zpožděné.
- **Kvalitativní atributy systému** berte jako výslovné, kvantifikované a testovatelné požadavky, ne předpoklady.
- Každý cíl, klíčový výsledek a akceptační kritérium udělejte **SMART**.
- Discovery veďte **průběžně a souběžně** s dodáváním; nejriskantnější předpoklady ověřujte levně.
- Dominantním ROI je **předejité plýtvání**: náklad stavby i trvalé TCO nepoužívaných funkcí.
- Uzavřete smyčku: dodané **metriky výsledků** (kapitola 11.2) jsou hlavním dokladem pro další kolo discovery.

## Reference a další četba

- *Measure What Matters*, by John Doerr (on OKRs).
- *Radical Focus*, by Christina Wodtke (on OKRs in practice).
- *Continuous Discovery Habits*, by Teresa Torres (opportunity-solution trees, dual-track discovery).
- *Inspired* and *Empowered*, by Marty Cagan (product discovery and outcome teams).
- *Lean Analytics*, by Alistair Croll and Benjamin Yoskovitz (leading indicators, vanity metrics).
- *The Lean Startup*, by Eric Ries (build-measure-learn, validated learning).
- *Escaping the Build Trap*, by Melissa Perri (outcomes over outputs).
- *Outcomes Over Output*, by Joshua Seiden.
- *Software Architecture in Practice*, by Bass, Clements, Kazman (quality attributes).
- Doran, G. T., "There's a S.M.A.R.T. way to write management's goals and objectives" (*Management Review*, 1981): origin of SMART criteria.
