# 10.6 Řízení projektů

## Přehled a motivace

[Řízení projektů](https://en.wikipedia.org/wiki/Project_management) je disciplína, která proměňuje záměr v dodané výsledky za daných omezení. Koordinujete lidi, rozsah, harmonogram, náklady, rizika a kvalitu, aby se práce skutečně dokončila a přinesla hodnotu. V softwaru se k němu často přistupuje s podezřením, spojuje se s těžkými plány a [Ganttovými diagramy](https://en.wikipedia.org/wiki/Gantt_chart), které realita ignoruje. Základní potřeba však nikdy nezmizí. Někdo musí zajistit, aby se správná práce dělala ve správném pořadí, závislosti se řídily, rizika vyplouvala brzy a [zainteresované strany](https://en.wikipedia.org/wiki/Project_stakeholder) věděly, co čekat. Otázkou není, *zda* projekty řídit, ale *jak lehce a adaptivně* to dokážete a přitom dostát svým povinnostem.

Proč to brát výslovně? Softwarové projekty selhávají v alarmující míře a mnohem častěji selhávají z manažerských důvodů než z čistě technických: nejasný rozsah, neřízené závislosti, neošetřené riziko, chybějící zainteresované strany a fantazie o přesných dlouhodobých odhadech. Velké programy jsou zvlášť vystavené: s mnoha týmy, dodavateli a horizonty přes několik čtvrtletí se malá koordinační selhání skládají. Dobré řízení projektů je z velké části praxí poctivě přijímat závazky, rozumně rozkládat práci a vytvářet rychlou zpětnou vazbu, aby problémy vyplouvaly, dokud je jejich oprava ještě levná.

Podnikový a státní kontext sázky zvyšuje a mění omezení. Podniky řídí portfolia provázaných iniciativ vůči strategii a rozpočtovým cyklům (kapitola 10.1). Státy přidávají pravidla zadávání zakázek, víceleté rozpočtové prostředky, řízení dodavatelů a veřejnou odpovědnost. Tam má historický výchozí přístup (velké [vodopádové](https://en.wikipedia.org/wiki/Waterfall_model) smlouvy s pevným rozsahem) dlouhý záznam drahých a viditelných selhání. Tato kapitola pokrývá základy platné napříč prediktivními, adaptivními i hybridními přístupy. Kapitola 10.7 (Agile) jde do hloubky v adaptivním dodávání a kapitola 10.1 pokrývá řízení portfolia a programů nad úrovní jednotlivého projektu.

## Klíčové zásady

- **Řiďte výsledky, ne činnost.** Hotovo znamená dodanou hodnotu, ne uzavřené úkoly.
- **Rozkládejte a řaďte.** Malá, seřazená práce s ohledem na závislosti poráží plány velkého třesku.
- **Odhady jsou rozmezí, ne sliby.** O nejistotě komunikujte poctivě.
- **Riziko vynášejte brzy a průběžně.** Nejlevnější problém je ten, který zachytíte jako první.
- **Metodu slaďte s prací.** Prediktivní, adaptivní, nebo hybridní: odpovídejte nejistotě a omezením.
- **Udělejte stav transparentním.** Viditelný tok poráží uklidňující zprávy.
- **Zainteresované strany jsou součástí týmu.** Nepřítomnost zákazníka je projektové riziko.

## Doporučení

### Volte prediktivní, adaptivní, nebo hybridní přístup záměrně

Univerzálně správný model dodávání neexistuje; existuje soulad mezi metodou a kontextem:

- **Prediktivní (řízený plánem, „vodopád“):** rozsah se pevně stanoví předem a z něj se odvodí harmonogram a náklady. Hodí se pro práci se skutečně stabilními a dobře pochopenými požadavky a tvrdými vnějšími omezeními (regulatorní certifikace, fyzická integrace). Jeho způsobem selhání je předstírat, že softwarové požadavky jsou stabilní, když nejsou.
- **Adaptivní ([agilní](https://en.wikipedia.org/wiki/Agile_software_development)):** rozsah se ohýbá; čas a náklady jsou pevné v krátkých iteracích, které dodávají fungující software a vstřebávají poznání. Hodí se pro většinu produktové práce a digitálních služeb, kde se požadavky objevují (kapitoly 11.1, 10.7).
- **Hybridní:** adaptivní jádro uvnitř prediktivní skořápky správy, v podnicích a státní správě běžné a často správné, kde financování, soulad a smlouvy vyžadují milníky a audit, zatímco dodávání těží z iterace.

Rámce jako [PMBOK](https://en.wikipedia.org/wiki/Project_Management_Body_of_Knowledge) (soubor znalostí o řízení projektů od [Project Management Institute](https://en.wikipedia.org/wiki/Project_Management_Institute)) a [PRINCE2](https://en.wikipedia.org/wiki/PRINCE2) (PRojects IN Controlled Environments, projekty v řízeném prostředí) kodifikují prediktivní a hybridní praxi. Smyslem je vypůjčit si jejich disciplínu (role, rizika, brány mezi fázemi), aniž byste přejímali obřady, které práce nepotřebuje.

### Řiďte rozsah vůči trojímu omezení

Rozsah, harmonogram a náklady se pohybují spolu a jsou ohraničeny kvalitou: klasický [„železný trojúhelník“](https://en.wikipedia.org/wiki/Project_management_triangle). Nemůžete zafixovat všechny tři a zdarma přidávat rozsah. Něco povolí a předstírat opak je cesta, jak začínají [pochody smrti](https://en.wikipedia.org/wiki/Death_march_(project_management)). Kompromisy pojmenujte výslovně a rozhodněte, *která* proměnná se ohne. Adaptivní metody fixují čas a náklady a ohýbají rozsah. Smlouvy za pevnou cenu fixují rozsah a náklady a ve skutečnosti ohýbají kvalitu nebo harmonogram, pokud je neřídíte. [Rozlézání rozsahu](https://en.wikipedia.org/wiki/Scope_creep) kontrolujte lehkým změnovým procesem (kapitola 12.3) a upřednostňujte *zúžení rozsahu na cenné jádro* před skluzem všeho.

### Odhadujte poctivě, v rozmezích, a prognózujte znovu

Odhadování je místo, kde si projekty nejčastěji lžou. Odhady berte jako pravděpodobnostní rozmezí, ne jako jediná čísla, a rozšiřujte je u vzdálené a málo pochopené práce ([„kužel nejistoty“](https://en.wikipedia.org/wiki/Cone_of_Uncertainty)). Upřednostňujte relativní a empirické metody: historická propustnost a doba cyklu (kapitoly 11.2, 11.3) prognózují lépe než hrdinské odhady zdola nahoru. Kde můžete, nahraďte odhadování *měřením*. Tým, který uzavírá 8 položek týdně, bude na 40 položek potřebovat asi 5 týdnů bez ohledu na body příběhů (opět [Littleův zákon](https://en.wikipedia.org/wiki/Little%27s_law): dobu dodání určují propustnost a rozpracovanost, ne odhady). Prognózujte průběžně znovu, jak přichází realita. Plán, který se nikdy nemění, se neřídí.

### Řiďte závislosti a kritickou cestu

Ve velkém je dominantním rizikem zřídka rychlost jediného týmu. Jsou to *závislosti mezi týmy a dodavateli*. Výslovně je zmapujte, určete [kritickou cestu](https://en.wikipedia.org/wiki/Critical_path_method) (posloupnost, která určuje nejbližší možné dokončení) a zaútočte nejprve na nejdelší a nejrizikovější závislosti. Kde můžete, snižujte provázanost (odstraněná závislost má větší cenu než sledovaná) a používejte jasná rozhraní a smlouvy, aby týmy mohly postupovat paralelně (kapitoly 1.2, 2.3). U mezitýmových programů poráží pravidelná synchronizace závislostí a rizik zprávu o stavu, kterou nikdo nečte.

### Veďte živý registr rizik

Řízení rizik je projektově manažerská činnost s největší pákou a nejčastěji vynechávaná. Veďte jednoduchý a živý **[registr rizik](https://en.wikipedia.org/wiki/Risk_register)**: u každého rizika pravděpodobnost, dopad, vlastník a zmírnění nebo náhradní plán (kapitola 12.3). Přezkoumávejte ho pravidelně, vyřazujte rizika, která pominula, a přidávejte nová, jak vznikají. Rozlišujte rizika (mohou nastat), problémy (už nastávají) a rozhodnutí (kapitola 1.6). Cílem není dokument. Je to návyk dívat se dopředu, abyste problémy předvídali, místo abyste je objevovali v termínu.

### Zapojujte zainteresované strany a komunikujte transparentně

Většina „překvapivých“ selhání projektů byla brzy viditelná někomu, koho nikdo nevyslechl. Identifikujte zainteresované strany, pochopte jejich obavy a skutečně je zapojujte. Nepřítomnost zákazníka je sama špičkové riziko. Stav sdělujte *transparentním tokem* (viditelné tabule, burn-up grafy, předvedený fungující software) místo zeleno-žluto-červených zpráv, které odměňují optimismus. Eskalujte poctivě a včas. Dobře vedený projekt nechává špatné zprávy cestovat rychle.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| **Prediktivní / vodopád** | Předvídatelný rozsah a náklady; vyhovuje smlouvám a auditu | Špatně se hodí pro nejisté požadavky; pozdní zpětná vazba; riziko velkého třesku |
| **Adaptivní / agilní** | Rychlá zpětná vazba; vstřebává změnu; brzká hodnota | Těžší zafixovat rozsah a náklady předem; vyžaduje zapojeného zákazníka |
| **Hybridní** | Iterace uvnitř správy; hodí se pro podniky a státní správu | Napětí mezi rytmy; může zdědit režii obou |
| **Podrobné odhady předem** | Pohodlí pro plánovače a financující | Přesně špatně; drahé na vytvoření; rychle stárnou |
| **Empirická prognóza (metriky toku)** | Ukotvená v datech, sama se koriguje | Vyžaduje historii a disciplínu; působí méně „jistě“ |
| **Těžké obřady kolem rizik a procesu** | Důkladné; dobré u programů s vysokými sázkami | Zpomalují malé týmy; mohou se změnit v odškrtávání |

Ústředním napětím je **předvídatelnost proti přizpůsobivosti**. Financující, smlouvy a audity chtějí pevné závazky. Nejistá softwarová práce potřebuje prostor k učení. Vyřešte to tak, jak to dělá Agile (kapitola 10.7): pevně se zavažte k výsledkům a termínům a nechte rozsah ohýbat se a hybridní správou uspokojte dohled, aniž byste zmrazili dodávání.

## Otázky k diskusi s týmem

1. **Jak obalíte adaptivní dodávací týmy prediktivní skořápkou správy, aniž byste zdědili režii obou?** Hybrid je v podnicích a státní správě běžný a často správný, protože cykly financování, soulad a smlouvy vyžadují milníky a audit, zatímco dodávání těží z iterace. Riziko je skutečné: špatně navržený hybrid zdědí zároveň těžkou dokumentaci vodopádu a obřady agilního vývoje a týmy cítí tření dvou rytmů, které spolu bojují. Přineste doklad: zmapujte, kde skutečně leží vaše brány financování, kontrolní body souladu a smluvní milníky, a u každého ověřte, zda vyžaduje dokument, který dodávací práce jinak nevytváří. Odpověď by měla nechat iteraci dohled uspokojit, ne s ním bojovat, tím, že do rytmu správy vkládá předvedené fungující přírůstky a živý registr rizik, místo aby se zastavovala kvůli sestavování samostatných zpráv. Vypůjčte si disciplínu rámce jako PRINCE2, aniž byste přejímali obřady, které práce nepotřebuje.

2. **Je váš stav projektu transparentním tokem, nebo zeleno-žluto-červenými zprávami, které odměňují optimismus?** Většina překvapivých selhání byla brzy viditelná někomu, koho nikdo nevyslechl, a „melounový“ stav (zvenku zelený, uvnitř červený) je způsob, jak poctivá špatná zpráva zůstává pohřbená až do termínu. Uklidňující zprávy nahraďte viditelnými tabulemi, burn-up grafy a předvedeným fungujícím softwarem a udělejte z včasné eskalace bezpečný čin, ne kariérní riziko. Přineste doklad: podívejte se na svůj poslední problémový projekt a zeptejte se, kdy existoval první varovný signál a kdy ho slyšelo vedení. Nepřítomnost zákazníka je sama špičkové riziko, proto ověřte, zda je zapojená zainteresovaná strana skutečně ve smyčce, nebo zda sebevědomě stavíte nesprávnou věc. Dobře vedený projekt nechává špatné zprávy cestovat rychle a oprava je kulturní stejně jako nástrojová.

3. **Znáte minimální cenné jádro, na které byste rozsah zúžili, kdyby se harmonogram a náklady přestaly pohybovat?** Rozsah, harmonogram a náklady se pohybují spolu ohraničené kvalitou, a když financující zafixují všechny tři, stane se kvalita tichým pojistným ventilem a začnou pochody smrti. Adaptivní metody fixují čas a náklady a ohýbají rozsah, což funguje jen tehdy, když jste už rozhodli, který řez přináší skutečnou hodnotu a které funkce jsou vyjednatelné. Přineste doklad: umíte u svého současného vydání jmenovat jádro, které musí vyjít, a seznam, co byste škrtli jako první, nebo se každá funkce potichu bere jako povinná? Odpověď by vám měla dovolit zúžit rozsah na cenné jádro místo skluzu všeho a měla by být vyřešená dřív, než přijde tlak, ne improvizovaná v termínu. Zbytek kontrolujte lehkým změnovým procesem, aby vám rozlézání rozsahu nesnědlo rezervu, se kterou jste počítali.

4. **Která mezitýmová závislost je právě teď na vaší kritické cestě a kdo odpovídá za její odstranění nebo zmírnění rizika?** Ve velkém je dominantní hrozbou zřídka rychlost jediného týmu; je to posloupnost závislostí mezi týmy a dodavateli, která určuje nejbližší možné dokončení. Neumí-li nikdo jmenovat současnou závislost na kritické cestě, řídíte místní pokrok, zatímco věc, která skutečně určuje vaše datum, se bez dozoru posouvá. Přineste doklad: mapu závislostí ukazující, která předání napájejí která, kde běží nejdelší řetěz a které články jsou ještě nepostavené nebo smluvně zablokované, a u každého rizikového článku jmenovaného vlastníka. Snažte se zaútočit nejprve na nejdelší a nejrizikovější závislosti a kde můžete, odstraňte provázanost, protože smazaná závislost má větší cenu než sledovaná. V podnikových a státních programech nejtěžší články často překračují hranice dodavatelů nebo úřadů, proto na každé straně jmenujte odpovědného vlastníka a ověřte, že mu smlouva dovoluje jednat, jinak závislost zůstane nevyřešená, dokud se z ní nestane veřejné zpoždění.

5. **Jak prognózu obnovujete, když přichází realita, a jak rychle se skluz stane viditelným lidem, kteří práci financují?** Plán, který se nikdy nemění, se neřídí; hájí se a jednočíselné datum hájené proti dokladům je způsob, jak projekty potichu kloužou až do termínu. Kde můžete, nahraďte odhadování měřením, prognózujte z historické propustnosti a doby cyklu místo z hrdinských odhadů zdola nahoru a u vzdálené a málo pochopené práce rozmezí rozšiřujte. Přineste doklad: svou skutečnou týdenní míru dokončování, velikost současného backlogu a z nich vyplývající projektovaný konec oproti datu, kterému dnes věří vedení. Odpověď by měla financujícím dávat poctivou a zužující se projekci, kterou vidí v každém cyklu, ne pevné datum, které drží, dokud se nezhroutí. Ve státní správě a jiných prostředích vázaných rozpočtovými prostředky vám prognóza, která vynáší skluz brzy, dovolí v mezích pravidel znovu vymezit rozsah nebo přenastavit základnu, zatímco skrytý skluz se stane selháním dohledu a titulkem.

6. **Jaký je nejlehčí proces, který ještě splňuje vaše skutečné povinnosti, a kde se obřady odtrhly od snižování rizika?** Nedostatečné i přehnané řízení nese skutečné náklady: na jedné straně chaos, přepracování a zmeškané závislosti, na druhé odškrtávání, které zpomaluje dodávání a riziko nesnižuje. Napětím je, že audit, soulad a smluvní podmínky ukládají skutečné požadavky, a přitom mají týmy sklon držet každý rituál dlouho po tom, co přestal zasloužit své místo. Přineste doklad: u každé opakující se zprávy, brány a schůzky jmenujte konkrétní povinnost nebo riziko, které řeší, a označte ty, které nikdo neumí dohledat ani k jednomu. Odpověď by vám měla dovolit vyřadit obřady, které vytvářejí jen uklidnění, a zachovat artefakty, které uspokojí skutečného auditora nebo financujícího. V podnikovém a státním prostředí zmapujte každý obřad na jmenované rozpočtové, nákupní nebo regulatorní pravidlo, kterému slouží, abyste zbytek mohli dohledu obhájit jako zbytečný, místo abyste hádali, co soulad požaduje.

## Pohled podle sektoru

**Startup.** Řiďte skoro bez obřadů, ale se skutečnou disciplínou. Vydání rozdělte na malé seřazené řezy, zavažte se k datu spuštění a rozsah nechte ohýbat se k cennému jádru a zakladatelům dávejte rozmezí místo jediného data s týdenní reprognózou podle toho, kolik řezů skutečně uzavíráte. Desetiřádkový registr rizik ve sdíleném dokumentu, který jmenuje jedinou závislost, jež by mohla potopit termín, s vlastníkem a náhradním řešením, má větší cenu než jakýkoli nástroj, protože vaším nejvzácnějším zdrojem je pozornost a pozdě spatřený skluz může firmu položit.

**Malá firma.** Nemáte projektového manažera a máte málo rezervy, proto se opřete o nástroje, které už provozujete, místo budování kanceláře správy. Práci sledujte na jedné viditelné tabuli, veďte krátký živý seznam rizik a raději kupte plánovací nebo tiketovací produkt, než abyste stavěli proces od nuly. Předem rozhodněte, která jediná funkce musí vyjít, aby vydání mělo smysl, protože až se harmonogram přitáhne, nebudete mít volné lidi na vyjednávání o rozsahu za pochodu.

**Podnik.** Problémem je koordinace napříč mnoha týmy, dodavateli a cykly financování. Obalte adaptivní týmy prediktivní skořápkou správy, vkládejte předvedené přírůstky a živý registr rizik do rytmu milníků místo sestavování samostatných zpráv a udržujte mezitýmovou mapu závislostí, aby se kritická cesta řídila, ne objevovala. Napříč portfoliem standardizujte odhady v rozmezích s empiricky obnovovanou prognózou, aby vedení porovnávalo projekty na poctivých a zužujících se projekcích místo na optimistických pevných datech.

**Státní správa.** Pravidla zadávání zakázek, víceleté rozpočtové prostředky a veřejná odpovědnost utvářejí každou volbu. Upřednostňujte modulární přírůstky založené na výsledcích a dodávané adaptivně v rámci správy, která uspokojí rozpočtové i dozorové požadavky, před jedinou vodopádovou smlouvou s pevnou cenou a pevným rozsahem a vzdáleným spuštěním. Živý registr rizik a transparentní předvedené přírůstky dávají auditorům a zákonodárcům skutečný přehled a ohýbání rozsahu k cennému jádru v rámci pevného financování vám dovolí dodat užitečnou schopnost brzy, místo abyste vše riskovali na jediném datu.

## Příklady

**Startup.** Sedmičlenný startup spěchající s prvním placeným produktem řídí projekt skoro bez obřadů, ale se skutečnou disciplínou. Vydání rozdělí na malé seřazené řezy, zaváže se k datu spuštění s tím, že rozsah se ohýbá k cennému jádru, místo aby sliboval každou funkci, a zakladatelům dává rozmezí místo jediného data s týdenní reprognózou podle toho, kolik řezů tým skutečně uzavře. Desetiřádkový registr rizik ve sdíleném dokumentu jmenuje jedinou závislost, která by mohla potopit termín, nedokončenou platební integraci, s vlastníkem a náhradním řešením, takže největší hrozba se sleduje, místo aby se objevila v termínu.

**Podnik.** Banka nahrazující platformu pro zakládání úvěrů provozuje hybridní program: prediktivní skořápku se čtvrtletními milníky financování a bránami souladu, která obaluje adaptivní týmy dodávající fungující přírůstky každé dva týdny. Mezitýmová mapa závislostí odhalí, že sdílená služba identit je na kritické cestě. Program ji proto zařadí jako první a sníží její riziko, čímž se vyhne pozdní kaskádě. Odhady se vyjadřují jako rozmezí a měsíčně se znovu prognózují ze skutečné propustnosti, takže vedení vidí poctivou a zužující se projekci místo pevného data, které potichu klouže.

**Státní správa.** Úřad opustí jedinou vodopádovou smlouvu s pevnou cenou a pevným rozsahem (vzorec stojící za několika veřejnými selháními) ve prospěch modulárního zadávání: menší přírůstky založené na výsledcích, dodávané adaptivně v rámci správy, která uspokojí rozpočtové i dozorové požadavky. Živý registr rizik a transparentní předvedené přírůstky dávají auditorům a zákonodárcům skutečný přehled. Protože se rozsah v rámci pevného financování ohýbá k cennému jádru, program umí dodat užitečnou schopnost brzy, místo aby vše riskoval na jediném vzdáleném spuštění (kapitoly 10.1, 10.3).

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnosti dobrého řízení projektů dominuje **předejité selhání**. Velké softwarové projekty mají mnohem větší pravděpodobnost, že budou pozdě, přes rozpočet nebo zrušené, než že trefí původní pevný plán, a ztráty jsou obrovské: utopené náklady plus ušlá hodnota plus ve státní správě veřejná a politická škoda. Disciplíny zde popsané (poctivé odhadování, řízení závislostí, včasná práce s riziky, zapojené zainteresované strany a adaptivní rozsah) jsou přesně ty, které projekt posouvají z křivky selhání. I skromné snížení pravděpodobnosti velkého přestřelení nebo zrušení zastíní náklady na dobré řízení projektu.

Co se týče **celkových nákladů vlastnictví**, lehké adaptivní řízení snižuje náklady po celou dobu práce. Rychlá zpětná vazba chytá drahé chyby brzy. Přírůstkové dodávání začíná vracet hodnotu dřív, což zlepšuje časování ROI. Transparentní tok snižuje režii vykazování, kterou ukládá těžká správa. Jak *nedostatečné* řízení (chaos, přepracování, zmeškané závislosti), tak *přehnané* řízení (obřady zpomalující dodávání) nese skutečné náklady. Cílem je nejlehčí proces, který splní vaše skutečné povinnosti. Argumentujte vedení tím, že porovnáte plně zatížené náklady nedávného problémového projektu s téměř nulovými náklady registru rizik, mapy závislostí a poctivých prognóz v rozmezích.

## Antivzory a úskalí

- **Plány se vším pevným:** rozsah, harmonogram i náklady zamčené a kvalita jako tichý pojistný ventil.
- **Odhady jako sliby:** jednočíselná data brána jako závazky a pak hájená proti dokladům.
- **Ignorování závislostí:** řízení rychlosti každého týmu, zatímco mezitýmová kritická cesta klouže.
- **Divadlo registru rizik:** dokument vytvořený jednou a nikdy znovu neotevřený.
- **Melounový stav:** zvenku zelený, uvnitř červený; odměňuje se optimismus místo poctivosti.
- **Nepřítomný zákazník:** žádná zapojená zainteresovaná strana, takže se sebevědomě staví nesprávná věc.
- **Dodávání velkým třeskem:** vše se integruje a vydá na konci, čímž se riziko maximalizuje (srovnej kapitolu 11.2).
- **Proces pro proces:** obřady a zprávy, které spotřebovávají úsilí a riziko nesnižují.

## Model zralosti

- **Úroveň 1 (Zahájení):** Projekty stojí na hrdinství a naději; rozsah, rizika a závislosti se řídí ad hoc, pokud vůbec; odhady jsou jednotlivá čísla hájená proti dokladům; překvapení přicházejí v termínu.
- **Úroveň 2 (Rozvoj):** U některých projektů existuje základní plánování, vykazování stavu a seznam rizik, u jiných ne; způsob dodávání se volí ze zvyku, ne podle vhodnosti; odhadování a sledování závislostí se liší tým od týmu, takže praxe je napříč organizací nekonzistentní.
- **Úroveň 3 (Standardizace):** Zdokumentovaný přístup se vynucuje v celé organizaci: způsob dodávání se volí podle práce, rozsah se řídí vůči trojímu omezení, u každého projektu se očekává živý registr rizik a mapa závislostí a odhady jsou v rozmezích a znovu prognózované se zapojenými zainteresovanými stranami.
- **Úroveň 4 (Řízení):** Dodávání se měří a řídí proti základním hodnotám. Propustnost, doba cyklu, přesnost prognóz, míry uzavírání závislostí a rizik a odchylka harmonogramu a nákladů se sledují po projektech a svinují napříč portfoliem; projekce jsou empirické a zužují se; skluzy vyplouvají brzy a spouštějí nové vymezení rozsahu nebo základny na dokladech, ne na optimismu.
- **Úroveň 5 (Orchestrace):** Řízení projektů je integrované s plánováním portfolia, financování a rizik a průběžně se zlepšuje. Hybridní správa uspokojuje dohled, aniž by zpomalovala dodávání, mezitýmové a mezidodavatelské závislosti se řídí proaktivně, retrospektivy vracejí změřenou změnu do praxe a organizace přizpůsobuje metody a převažuje práci, jak se posouvají omezení a priority.

## Náměty k diskusi

1. Který způsob dodávání (prediktivní, adaptivní, hybridní) skutečně potřebuje každá z vašich současných iniciativ a odpovídá tomu, co používáte?
2. Když jste se naposledy zavázali k datu, bylo to rozmezí, nebo jediné číslo, a jak to utvářelo očekávání?
3. Jaká je právě teď závislost na kritické cestě napříč vašimi týmy a kdo odpovídá za snížení jejího rizika?
4. Je váš registr rizik živým návykem, nebo jednorázovým dokumentem?
5. Kde kvalita potichu vstřebává tlak, když jsou rozsah, harmonogram a náklady všechny pevné?
6. Jak by se změnily vaše prognózy, kdybyste odhadování nahradili změřenou propustností?

## Hlavní poznatky

- Řízení projektů proměňuje záměr v dodané výsledky za omezení rozsahu, harmonogramu, nákladů a kvality.
- **Metodu slaďte s prací:** prediktivní, adaptivní, nebo hybridní a v podnicích a státní správě upřednostňujte hybridní správu.
- **Odhady berte jako rozmezí**, prognózujte znovu z **empirických metrik toku** a nedovolte, aby se jednočíselná data stala lžemi.
- **Závislosti a rizika** jsou ve velkém dominantní způsoby selhání: obojí průběžně mapujte a řiďte.
- Udržujte **zainteresované strany zapojené** a stav **transparentní**; nechte špatné zprávy cestovat rychle.
- ROI je předejité selhání; vítězí nejlehčí proces, který splní vaše povinnosti. Viz kapitoly 10.7 (Agile), 10.1 (řízení portfolia a programů), 11.2 (dodávání) a 11.3 (teorie front).

## Reference a další četba

- Project Management Institute, *A Guide to the Project Management Body of Knowledge (PMBOK Guide)*.
- AXELOS, *Managing Successful Projects with PRINCE2*.
- Frederick Brooks, *The Mythical Man-Month* (why adding people to a late project makes it later).
- Tom DeMarco and Timothy Lister, *Peopleware* and *Waltzing with Bears* (risk management).
- Steve McConnell, *Software Estimation: Demystifying the Black Art*.
- Daniel Vacanti, *Actionable Agile Metrics for Predictability* (empirical forecasting).
- Standish Group, *CHAOS Report* (software project outcomes, read critically).
- U.S. Digital Service, *Digital Services Playbook*; UK Government, *Government Service Standard* (modern public-sector delivery).
- Bent Flyvbjerg and Dan Gardner, *How Big Things Get Done* (megaproject delivery).
