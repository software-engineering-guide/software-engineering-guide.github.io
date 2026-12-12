# 7.6 Data v reálném čase a streamování

## Přehled a motivace

Většina toho, co víte o datových pipelines, předpokládá, že data stojí. Nasbíráte den záznamů, v noci spustíte úlohu a ráno si přečtete výsledky. Data v reálném čase a streamování tento předpoklad převracejí. Místo zpracování hotové hromady dat zpracováváte nekonečný tok událostí, jak přicházejí, a odpovědi produkujete průběžně. To je rozdíl mezi [dávkovým zpracováním](https://en.wikipedia.org/wiki/Batch_processing), které pracuje nad ohraničenou, úplnou datovou sadou, a [zpracováním proudů](https://en.wikipedia.org/wiki/Stream_processing), které pracuje nad neohraničeným, nikdy nekončícím tokem.

U velkých týmů se streamování objeví ve chvíli, kdy na latenci začne záležet byznysu. Rozhodnutí o podvodu, které přijde o hodinu pozdě, je bezcenné. Signál pro personalizaci, který dorazí zítra, nic nepersonalizuje. Provozní dashboard zaostávající za realitou o směnu zavádí ty, kdo se na něj dívají. Kapitola 7.2 (datové inženýrství) tvrdí, že jako výchozí byste měli volit dávku a po streamování sáhnout jen tam, kde se latence opravdu vyplácí, a tato kapitola vás provede zbytek cesty: kdy reálný čas stojí za své náklady a jak ho postavit, aniž byste spálili provozní rozpočet. Streamování má blízko k událostmi řízeným vzorům zpráv v kapitole 3.12 (událostmi řízená architektura a zasílání zpráv), k volbám úložiště v kapitole 3.4 (datová architektura a úložiště) a k telemetrii v kapitole 9.2 (observabilita a telemetrie).

Podnikové a státní prostředí zvedá sázky. Banka ohodnotí transakce z hlediska podvodu dřív, než čtečka karet mrkne. Dopravní úřad sleduje vozidla a předpovídá příjezdy milionům cestujících. Úřad pro dávky hlídá anomálie v žádostech a přitom vede auditovatelný záznam o každém rozhodnutí. Ve všech těchto případech pochází hodnota z jednání nad daty, dokud jsou čerstvá, a riziko z jednání nad daty, která jsou chybná, neúplná nebo nemožná později zrekonstruovat. Tato kapitola má na obojí vyhraněný názor.

## Klíčové zásady

- Po streamování sáhněte, jen když má latence jasnou obchodní hodnotu; dávka je levnější a jednodušší.
- Rozlišujte ohraničená (konečná) a neohraničená (nikdy nekončící) data a podle toho navrhujte.
- Zdrojem pravdy je čas události, ne čas příchodu, a počítejte s opožděnými a neseřazenými daty.
- Okna a watermarky jsou způsob, jak z nekonečných proudů získat konečné odpovědi.
- Upřednostňujte fakticky jednorázové výsledky přes idempotentní cíle před křehkými sliby „přesně jednou“.
- Stavové zpracování potřebuje checkpointování, aby se zotavilo bez ztrát a dvojího započítání.
- Na zpětný tlak (backpressure) a přepracování navrhujte od prvního dne, ne dodatečně.
- Streamovou logiku udržujte pozorovatelnou a auditovatelnou; tichý proud je horší než neúspěšná dávka.

## Doporučení

### Než reálný čas postavíte, ospravedlněte ho

Nejdůležitějším rozhodnutím o streamování je, zda vůbec streamovat. Reálný čas zhruba zdvojnásobí provozní složitost i náklady, protože úlohu, která proběhne a skončí, vyměníte za systém, který musí zůstat zdravý každou vteřinu. Než se zavážete, pojmenujte rozhodnutí, které čerstvá data umožní, a cenu toho, že by přišlo pozdě. Ohodnocení podvodů, provozní upozorňování a živá personalizace obvykle laťkou projdou. Dashboard, na který se člověk podívá dvakrát denně, skoro nikdy, ať zní „reálný čas“ na plánovací schůzce sebelépe. Požadavek na latenci zapište jako číslo, ve vteřinách nebo minutách, a ověřte ho proti realitě. Mnohé z toho, čemu lidé říkají reálný čas, dobře obslouží mikrodávky běžící po pár minutách za zlomek ceny.

### Navrhujte kolem času události, ne času zpracování

Nejtěžší myšlenkou streamování je, že události vznikají v jednom okamžiku a zpracovávají se v jiném. Čas události je okamžik, kdy se věc skutečně stala, například když cestující přiložil kartu. Čas zpracování je, kdy se k ní systém dostal. Ty se neustále rozcházejí: telefon v tunelu ztratí signál a nahraje tři minuty přiložení najednou, síťový zádrhel přeskládá zprávy, některý oddíl zaostává. Počítáte-li podle času zpracování, vaše čísla se kymácí s vaší infrastrukturou místo toho, aby odrážela svět. Tento problém opožděných a neseřazených dat je srdcem disciplíny a přímo navazuje na modelování událostí v [událostmi řízené architektuře](https://en.wikipedia.org/wiki/Event-driven_architecture). Každé události přidělte čas události u zdroje, neste toto časové razítko celou pipeline a výsledky počítejte proti němu.

### Konečné odpovědi získávejte pomocí oken a watermarků

Neohraničený proud nikdy nekončí, takže „spočítej události“ nemá odpověď, dokud ho neohraničíte. To ohraničení dělají okna. Překlápěcí (tumbling) okna krájí čas na pevné nepřekrývající se kbelíky, například po minutě. Klouzavá (sliding) okna se překrývají, takže pětiminutové okno posunované každou minutu dává hladké klouzavé číslo. Relační (session) okna seskupují shluky aktivity oddělené mezerami nečinnosti, což dobře sedí uživatelským relacím. Jakmile máte okna, musíte rozhodnout, kdy je okno hotové, protože opožděná data mohou ještě přijít. Watermark je odhad systému, že už nejspíš viděl všechny události do daného času události. Když watermark překročí konec okna, vyšlete výsledek. Dolaďte, jak dlouho čekáte: necháte-li okna otevřená déle, snesete větší zpoždění za cenu latence a paměti, zavřete-li je dřív, riskujete ztrátu opozdilců. Výslovně rozhodněte, co se stane s daty, která dorazí po zavření okna: zda je zahodíte, zaznamenáte, nebo vyšlete opravu.

### Cíle udělejte idempotentními a upřednostňujte fakticky jednorázové zpracování

Záruky doručení znějí jednoduše a jednoduché nejsou. Doručení alespoň jednou znamená, že se každá událost zpracuje, ale některé po opakování možná vícekrát, takže se počty mohou nafouknout. Přesně jednou zní ideálně, ale je to drahé a doslovně napříč libovolnými externími systémy často nemožné. Praktickým cílem je fakticky jednorázové zpracování: pozorovatelný výsledek je takový, jako by se každá událost zpracovala jednou, i když mechanismus pod tím opakoval. Dosáhnete toho tak, že [idempotentní](https://en.wikipedia.org/wiki/Idempotence) cíle učiníte bezpečné pro opakovaný zápis, pomocí deterministických klíčů a upsertů, takže přehraná událost přepíše, místo aby zdvojila. Spojte doručení alespoň jednou s idempotentními zápisy a získáte správné výsledky, aniž byste všude platili za těžkou transakční koordinaci. Skutečnou mašinerii „přesně jednou“ si nechte pro úzká místa, která ji opravdu potřebují.

### Stavové zpracování checkpointujte, aby se umělo zotavit

Mnoho užitečných streamových výpočtů je stavových: průběžné počty, spojení napříč proudy, deduplikace, modely podvodů pamatující si nedávné chování. Tento stav žije v paměti a při restartu procesu by zmizel. Checkpointování pravidelně ukládá snímek stavu a pozici v proudu dohromady, takže po pádu systém pokračuje z konzistentního bodu, místo aby vše přehrával nebo přišel o paměť. Velikost stavu plánujte záměrně, protože neohraničený stav je běžný způsob, jak streamové úloze v produkci dojde paměť. Nastavte expiraci a dobu života u stavu, který už nepotřebujete, a velikost stavu sledujte jako prvořadou metriku. Doba zotavení po selhání je skutečná starost úrovně služeb, proto ji otestujte dřív než uživatelé.

### Streamujte z provozních databází pomocí zachycování změn dat

Často chcete reagovat na změny v databázi, která nikdy nebyla navržena k vysílání událostí. [Change data capture](https://en.wikipedia.org/wiki/Change_data_capture) (CDC, zachycování změn dat) to řeší čtením transakčního logu databáze a proměnou každého vložení, aktualizace a smazání v proud událostí změn. Je to mnohem lepší než periodické dotazování tabulky, které je pomalé, přichází o mezistavy a zatěžuje zdroj. CDC umožňuje průběžně udržovat vyhledávací index, cache, analytické úložiště nebo navazující službu v souladu se systémem záznamu, a to bez invazivních zásahů do aplikace. S proudem změn zacházejte jako s prvořadým datovým produktem: verzujte jeho schéma, dokumentujte význam a hlídejte zpoždění, protože ho zdědí vše po proudu.

### Upřednostněte streamově orientovanou architekturu před udržováním dvou kódových bází

Klasická [lambda architektura](https://en.wikipedia.org/wiki/Lambda_architecture) provozuje dávkovou vrstvu pro přesnou a úplnou historii vedle rychlé vrstvy pro čerstvé přibližné výsledky a pak je slučuje. Funguje to, ale nutí vás psát a udržovat tutéž obchodní logiku dvakrát, ve dvou systémech, a navěky slaďovat rozdíly. Architektura Kappa to zhroutí do jednoho: udržujte trvalý, přehratelný log událostí a veškeré zpracování veďte jako streamové, historii při změně logiky přepracujte přehráním logu. Obor se k tomuto streamově orientovanému tvaru přiklonil, protože jedna kódová báze je dramaticky levnější na údržbu i uvažování. Umíte-li dávkové potřeby vyjádřit jako přehrávání uchovávaného logu událostí, dani za dvě kódové báze se zcela vyhnete. Používejte brokery založené na logu, které uchovávají historii, aby přepracování bylo otázkou přetočení, ne přestavby.

### Proudy zpřístupněte jako SQL, materializované pohledy a OLAP v reálném čase

Ne každý, kdo potřebuje streamování, by měl psát nízkoúrovňový kód zpracování proudů. Streamové SQL umožňuje analytikům a inženýrům vyjádřit okna, spojení a agregace jazykem, který už znají, a výsledky průběžně udržuje aktuální jako materializované pohledy. Pro analytické dotazy s nízkou latencí nad čerstvými daty proud pojme úložiště [online analytického zpracování](https://en.wikipedia.org/wiki/Online_analytical_processing) (OLAP) v reálném čase a zodpoví řezy a kostky v milisekundách, což pohání opravdu živý provozní dashboard. Spojte to s postupy produktové analytiky z kapitoly 7.4 (produktová analytika a experimentování), když jde o rychlou zpětnou vazbu na funkce a experimenty. Tyto nástroje vyšší úrovně volte tam, kde se hodí, a ručně psané procesory proudů si nechte pro logiku, kterou vyjádřit neumějí.

### Na zpětný tlak a přepracování myslete od začátku

Proud může přicházet rychleji, než ho stíháte zpracovat. Zpětný tlak je mechanismus, který pomalému konzumentovi umožní signalizovat proti proudu, aby zpomalil, místo aby se sesypal nebo potichu zahazoval data. Zajistěte, aby ho respektovala každá fáze pipeline, a zpoždění konzumenta sledujte jako titulní metriku, protože rostoucí zpoždění je nejranějším varováním, že závod prohráváte. Přepracování je druhá schopnost, kterou lidé litují, že ji nezabudovali. Když najdete chybu nebo změníte pravidlo, chcete historii přehrát opravenou logikou. To jde jen tehdy, uchovává-li log událostí dost historie a jsou-li cíle natolik idempotentní, aby přehrávku pohltily. Obojí navrhněte od prvního dne; dodatečné zavádění pod tlakem incidentu je utrpení.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody | Nejlépe sedí |
| --- | --- | --- | --- |
| Dávka | Jednoduchá, levná, snadno se testuje a doplňuje | Vysoká latence, mezi běhy zastaralá | Zprávy, většina analytiky |
| Mikrodávka (minuty) | Téměř reálný čas, mnohem jednodušší než streamování | Není opravdu okamžitá | Dashboardy „v reálném čase“ |
| Skutečné streamování (pod vteřinu) | Okamžitá reakce, průběžné výsledky | Složité, drahé, těžko testovatelné | Podvody, upozorňování, živá personalizace |
| Alespoň jednou + idempotentní cíl | Správné výsledky, cenově dostupné, odolné | Vyžaduje disciplinovaný návrh klíčů | Většina streamových pipelines |
| Mašinerie přesně jednou | Silná záruka od konce do konce | Drahá, napříč systémy omezená | Úzké vysoce sázkové cesty |
| Lambda (dávka + rychlá vrstva) | Přesná historie plus čerstvý pohled | Dvě kódové báze k údržbě | Migrace starších systémů |
| Kappa (streamově orientovaná) | Jedna kódová báze, přehratelná | Potřebuje uchovávaný trvalý log | Nové streamové platformy |

Ústředním napětím je latence proti složitosti. Každý krok k reálnému času vás stojí provozní zátěž, obtíže s testováním a peníze a výnosy nejsou lineární: posun z denní frekvence na pár minut je levný a často stačí, zatímco posun z minut pod vteřinu je místo, kde se náklady soustředí. Napětí řešte oceněním rozhodnutí, ne technologie. Zeptejte se, jakou akci čerstvost umožní a co stojí zpoždění, a pak kupte jen tolik snížení latence, kolik tato akce ospravedlní. Když streamování potřebujete, opřete se o doručení alespoň jednou s idempotentními cíli a o streamově orientovaný log, protože tato kombinace dává správnost a přehratelnost bez nejtěžších záruk.

## Otázky k diskusi s týmem

1. **Jaké rozhodnutí nám data v reálném čase skutečně umožní a co stojí, když dorazí o minutu později místo okamžitě?** Tato otázka by měla podmiňovat každý streamový projekt, protože streamování oproti dávce zhruba zdvojnásobí provozní náklady i složitost. Velký tým může spálit čtvrtletí stavbou platformy v reálném čase, která obsluhuje dashboardy, na které se člověk podívá dvakrát denně, což jsou zapálené peníze. Přineste konkrétní akci, kterou data pohánějí, ať je to zablokování podvodné transakce, přivolání operátora nebo změna toho, co uživatel vidí, a u každé vyčíslete cenu latence. Je-li poctivou odpovědí, že by potřebu obsloužila pětiminutová mikrodávka, je to zjištění, které stojí za oslavu, ne za skrývání. Odpověď by měla přímo změnit, zda stavíte skutečné streamování, spokojíte se s mikrodávkami, nebo zůstanete u dávky.

2. **Jak zacházíme s opožděnými a neseřazenými událostmi a co se stane s daty, která dorazí po zavření okna?** Opožděná a neseřazená data jsou těžkou částí streamování a týmy, které tuto otázku přeskočí, ji objeví v produkci, když jejich čísla odmítnou souhlasit. Soupeřícími tlaky jsou latence a správnost: necháte-li okna otevřená déle, abyste pochytili opozdilce, zdržíte každý výsledek a spotřebujete víc paměti, zavřete-li je dřív, potichu zahodíte skutečná data. Přineste doklady o tom, jak pozdě vaše data skutečně přicházejí, měřené jako mezera mezi časem události a časem zpracování u zdrojů, protože mobilní zdroj v tunelech se chová docela jinak než serverová událost. Výslovně rozhodněte, zda se opožděná data zahazují, zaznamenávají, nebo spouštějí opravu, a zajistěte, aby to všichni po proudu věděli. Ve státním kontextu, kde musejí být čísla obhajitelná, může být tiché zahazování opožděných událostí problémem souladu, takže pravidlo musí být záměrné a zdokumentované.

3. **Jsou naše cíle dost idempotentní, abychom mohli bezpečně přehrát historii, a uchovává náš log událostí dost na to, aby bylo přehrání možné?** Přepracování je schopnost, kterou týmy nejčastěji litují, že ji nezabudovaly, a závisí na dvou věcech současně: idempotentních cílech, které pohltí přehrané události bez duplikace, a trvalém logu, který uchovává dost historie k přehrání. Bez obojího oprava chyby v logice znamená, že dotčené období čistě nepřepočítáte a zůstanete pod tlakem u ručního záplatování čísel. Přineste současné okno uchovávání a konkrétní zkoušku: vyberte skutečnou chybu z minulého čtvrtletí a zeptejte se, zda byste opravenou logiku mohli přehrát přes dotčená data. Tahem proti tomu jsou náklady, protože uchovávat historii a navrhovat idempotentní zápisy stojí úložiště a disciplínu předem. Alternativa však vyplave v nejhorší možné chvíli, během incidentu, takže odpověď utváří, kolik do přehratelnosti investujete dřív, než ji budete potřebovat.

4. **Když streamová úloha spadne, jak rychle se musí zotavit, kolik stavu smí držet a opravdu jsme zotavení pod produkční zátěží změřili?** Dávkovou úlohu, která umře, lze zítra spustit znovu, ale stále běžící proud, který umře, je probíhající výpadek a stavové úlohy s průběžnými počty, spojeními nebo modely podvodů mohou přijít o minuty paměti nebo dlouho po restartu načítat stav. U velkého týmu je to místo, kde nenápadný detail potichu určuje skutečnou dostupnost: neohraničený stav roste, dokud úloze nedojde paměť, a pomalé obnovení z checkpointu promění desetivteřinový zádrhel v desetiminutový. Soupeřícími tlaky jsou čerstvost proti bezpečí, protože častější checkpointy zkracují zotavení, ale přidávají režii, a štědré uchovávání stavu zlepšuje přesnost, ale riskuje vyčerpání paměti. Přineste konkrétní cíl doby zotavení, současnou velikost stavu a jeho růstovou křivku, interval checkpointů a výsledky skutečného cvičení převzetí, ne optimistický odhad. V podnikovém a státním prostředí, kde proud nese ohodnocování podvodů nebo zdroj dat pro veřejnou bezpečnost, je netestovaná cesta zotavení provozní riziko, které jste přijali bez měření, proto cvičení berte jako požadavek, ne jako příjemnost.

5. **Provozujeme jednu streamově orientovanou kódovou bázi, nebo oddělenou dávkovou a rychlou vrstvu, a co nás skutečně stojí udržovat je v souladu?** Lambda s dávkovou vrstvou pro přesnou historii a rychlou vrstvou pro čerstvé výsledky vás nutí psát tutéž obchodní logiku dvakrát ve dvou systémech a navěky slaďovat jejich odpovědi, zatímco streamově orientovaný tvar (Kappa) drží trvalý přehratelný log a veškeré zpracování vede jako streamové. Ve velké organizaci je zdvojená logika místem, kde se rodí drift a sporná čísla, protože pravidlo se změní v jedné vrstvě a v druhé ne a inženýři tráví skutečný čas vysvětlováním, proč se obě neshodují. Tahem k ponechání obou je setrvačnost a pohodlí osvědčené dávkové vrstvy, proto to poctivě zvažte proti dani za údržbu. Přineste seznam výpočtů, které dnes běží na obou místech, incidenty způsobené neshodou obou vrstev a posouzení, zda log událostí uchovává dost historie, aby šlo dávkové potřeby vyjádřit jako přehrávání. Ve státním a auditovaném podnikovém prostředí jsou dvě vrstvy, které mohou vykázat pro totéž období různá čísla, samy závazkem souladu, protože musíte umět říci, které číslo je autoritativní a proč.

6. **Kdo tento stále běžící systém obsluhuje, když se ve tři ráno rozbije, a rozpočtovali jsme zátěž pohotovosti a odborné dovednosti, které vyžaduje, nebo předpokládáme personál v dávkovém tvaru?** Streamování přesouvá náklady ze stavby na provoz: systém musí zůstat zdravý každou vteřinu, což znamená skutečné pokrytí pohotovostí, inženýry zběhlé v čase událostí, watermarcích, stavu a sémantice doručení a testování těžší než u úlohy, která proběhne a skončí. Týmy běžně schvalují streamovou platformu podle jejích schopností a nikdy nezaplatí lidi, kteří ji udržují naživu, takže platforma degraduje a důvěra se rozpadá. Kompromis je rozsah proti udržitelnosti: každá další pipeline v reálném čase je další věc, která může někoho probudit, takže otázkou je, zda latence, kterou koupí, ospravedlňuje trvalý provozní závazek. Přineste poctivý inventář toho, kdo vlastní každý proud v produkci, současný rozvrh pohotovosti a jeho rezervu a to, kde odbornost na čas událostí skutečně sídlí, ať je to nábor, partner, nebo spravovaná služba. U veřejného orgánu nebo velkého podniku přidejte lhůty zakázek a náboru a možnost spravované služby, protože platforma v reálném čase závislá na vzácném talentu, který neumíte naverbovat nebo udržet, je plán provozovat systém náchylný k výpadkům s nedostatkem lidí.

## Pohled podle sektoru

**Startup.** Streamování je zřídka váš první tah a postavit těžkou platformu může maličký tým potopit. Vyberte jediný signál, který se dotýká vaší jádrové hodnoty, dejte události do jednoho uchovávaného brokeru založeného na logu a provozujte lehký procesor s klíčovanými idempotentními cíli, aby opakování „alespoň jednou“ nikdy nezapočítalo dvakrát. Uchovávejte několik dní historie, abyste ji mohli přehrát opravenou logikou, a upřednostněte spravovanou streamovou službu před provozem vlastního klastru, protože nejvzácnějším zdrojem je pozornost inženýrů.

**Malá firma.** Pravděpodobně nemáte specialistu na streamování ani chuť provozovat stále běžící infrastrukturu, proto reálný čas berte jako něco, co kupujete uvnitř nástrojů, které už používáte, ne jako systém, který obsazujete. Potřebu rámujte jako otázku latence s číslem a ve většině případů ji za zlomek ceny a rizika splní mikrodávka obnovovaná po pár minutách. Volte dodavatele, jejichž funkce v reálném čase jsou transparentní ohledně zpoždění a snadno se z nich vrací, a zakázkové streamování si nechte pro vzácný případ, kdy čerstvá data přímo pohánějí tržby nebo bezpečnost.

**Podnik.** Problémem je konzistence a náklady napříč mnoha týmy: sdílená platforma založená na logu, standardní pravidlo pro čas událostí a opožděná data a idempotentní cíle, aby skupiny přestaly vymýšlet křehké pipelines. Zátěž nepřetržitého provozu a pohotovosti rozpočtujte výslovně, standardizujte na streamově orientovaném logu, abyste se vyhnuli zdvojené dávkové kódové bázi, a proudy řiďte jako řízené datové produkty s vlastníky, verzováním schémat a sledovaným zpožděním, ne jako rozptyl zakázkových úloh. Latenci, dobu zotavení a náklady na proud sledujte jako metriky portfolia.

**Státní správa.** Auditovatelnost a veřejná odpovědnost utvářejí každou volbu. Každou zpracovanou událost uchovávejte v trvalém logu, aby čísla hlášená dozorovým orgánům (počty cestujících, anomálie dávek, rozhodnutí o podvodu) šla přesně zrekonstruovat, a pravidlo pro opožděná data udělejte výslovné a zdokumentované, místo abyste události potichu zahazovali. Zakázky by měly vyžadovat přenositelnost dat a zveřejnění záruk doručení a uchovávání spravované služby a jakékoli přepracování po změně pravidla by mělo být obhajitelné přehrání opravenou logikou, ne ruční záplata, kterou nikdo nevystopuje.

## Příklady

**Startup.** Spotřebitelská aplikace chce uživatelům ukázat živý kanál aktivity a v reálném čase označovat podezřelá přihlášení. Tým odolá postavení těžké streamové platformy. Události dá do jednoho uchovávaného brokeru založeného na logu, pro logiku rizika přihlášení provozuje lehký procesor proudů a krmí OLAP úložiště v reálném čase, které pohání kanál aktivity. Každý cíl je klíčovaný a idempotentní, takže opakování „alespoň jednou“ nikdy nezapočítá dvakrát. Když později najdou chybu v pravidle rizika, jednoduše přes noc přehrají log opravenou logikou, protože uchovali týden historie a druhou dávkovou kódovou bázi nikdy nepotřebovali.

**Podnik.** Retailová banka ohodnocuje každou karetní transakci z hlediska podvodu v okně autorizace a spojuje živý proud transakcí se stavovým modelem nedávného chování účtu. Checkpointování umožní ohodnocovací službě zotavit se z výpadku uzlu za vteřiny bez ztráty paměti posledních několika minut. Odděleně zachycování změn dat streamuje aktualizace z jádrové bankovní databáze do vyhledávacího indexu a služby personalizace a obojí udržuje čerstvé bez periodického dotazování. Provozní dashboardy čtou z OLAP úložiště v reálném čase, takže týmy rizik a provozu vidí byznys v pohybu, a celá pipeline vysílá telemetrii zpoždění a propustnosti popsanou v kapitole 9.2.

**Státní správa.** Metropolitní dopravní podnik přijímá polohy vozidel a přiložení jízdenek, aby v reálném čase předpovídal příjezdy a sledoval obsazenost, a krmí veřejné aplikace i operační centrum. Protože cestující v tunelech nahrávají přiložení ve zpožděných dávkách, tým počítá počty cestujících podle času události s watermarky nastavenými na pozorované zpoždění a každou událost, která dorazí po zavření okna, zaznamená, místo aby ji potichu zahodil. Každá zpracovaná událost se uchovává v auditovatelném logu, takže počty hlášené dozorovým orgánům lze přesně zrekonstruovat. Když se změní tarifní pravidlo, přehrají dotčené období opravenou logikou a předloží obhajitelné přepracování.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost dat v reálném čase pochází z jednání, dokud na jednání ještě záleží. Podvod zachycený během autorizace zabrání ztrátě, kterou by noční dávka jen nahlásila. Personalizace reagující v rámci relace zvedá konverzi způsobem, jaký zítřejší doporučení nedokáže. Provozní monitorování odrážející přítomnost vám dovolí zasáhnout dřív, než se malý problém stane výpadkem nebo veřejným incidentem. V každém případě je hodnotou rozdíl mezi jednáním teď a později a ten byste měli vyčíslit, když zdůvodnění předkládáte.

Celkové náklady vlastnictví jsou vyšší než u dávky a upřímnost v tom chrání vaši důvěryhodnost. Platíte za stále běžící infrastrukturu, za inženýry, kteří rozumějí času událostí, watermarkům, stavu a sémantice doručení, a za těžší testování a pohotovost systému, který musí zůstat zdravý nepřetržitě, ne běžet a skončit. Streamově orientovaná architektura na uchovávaném logu snižuje průběžné náklady tím, že vás ušetří zdvojené dávkové kódové báze, a volba doručení alespoň jednou s idempotentními cíli ušetří výdaje za mašinerii přesně jednou od konce do konce. Nejdražší chybou je stavět reálný čas tam, kde by stačila mikrodávka nebo dávka, takže nejsilnějším nákladovým argumentem bývá rozhodnutí nestreamovat. Vedení předložte konkrétní rozhodnutí citlivá na latenci a jejich měřitelný výnos a stejně jasně řekněte, kde zůstání u dávky šetří peníze bez ztráty hodnoty.

## Antivzory a úskalí

- Stavba streamování pro prestiž, když by potřebu splnila mikrodávka po pár minutách.
- Počítání podle času zpracování, takže se čísla kymácí s infrastrukturou místo se světem.
- Ignorování opožděných a neseřazených dat, dokud v produkci neselže slaďování.
- Honba za doslovným „přesně jednou“ všude místo doručení alespoň jednou s idempotentními cíli.
- Neohraničený stav bez expirace, který potichu roste, až úloze dojde paměť.
- Žádné checkpointování, takže restart ztratí stav nebo vynutí plné přehrání.
- Periodické dotazování provozních databází místo zachycování změn dat.
- Udržování dávkové a rychlé vrstvy Lambda se zdvojenou a rozcházející se logikou.
- Okno uchovávání příliš krátké na přehrání historie, když najdete chybu.
- Proudy bez metrik zpoždění, propustnosti a čerstvosti, které selhávají potichu.

## Model zralosti

- **Úroveň 1, Zahájení:** Vše je dávkové, nebo pár ručně postavených streamových úloh běží reaktivně bez monitorování. Čísla se počítají podle času zpracování, opožděná data se ignorují a restart ztratí stav. Nikdo neumí přehrát historii pro opravu chyby a problémy se objeví, když navazující čísla odmítnou souhlasit.
- **Úroveň 2, Rozvoj:** Některé týmy provozují jádrové streamové pipelines na brokeru založeném na logu s checkpointováním a rozlišují čas události od času zpracování a používají základní okna. Praxe je mezi týmy nekonzistentní: doručení je alespoň jednou, ale ne všechny cíle jsou idempotentní, zacházení s opožděnými daty se improvizuje a zpoždění se sleduje neformálně, ne s upozorněním.
- **Úroveň 3, Standardizace:** Čas událostí, watermarky a výslovné pravidlo pro opožděná data jsou zdokumentované a uplatňované v celé organizaci. Cíle jsou idempotentní pro fakticky jednorázové výsledky, stav má expiraci a zachycování změn dat krmí navazující systémy podle konvence. Uchovávaný log umožňuje přehrání a zpoždění, propustnost a čerstvost se monitorují s upozorněními jako celoorganizační standard, ne jako zvyk jednotlivých týmů.
- **Úroveň 4, Řízení:** Streamová krajina se měří a řídí proti základním hodnotám. Každá pipeline nese cíle úrovně služeb pro latenci od konce do konce, zpoždění konzumenta, dobu zotavení, odchylku času událostí, míru opožděných událostí, velikost stavu a náklady na milion událostí, vše sledované proti dohodnutým cílům s upozorněním na regresi. Zotavení se cvičí a měří, ne předpokládá, rezerva zpětného tlaku a růst stavu se hlídají jako signály kapacity a nový proud musí tyto metriky splnit, než půjde do produkce.
- **Úroveň 5, Orchestrace:** Streamově orientovaná architektura obsluhuje čerstvé i historické potřeby z jednoho přehratelného logu a streamové SQL, materializované pohledy a OLAP v reálném čase dělají čerstvá data široce dostupná. Přepracování je rutinní a otestované, platforma se automaticky škáluje a vyvažuje podle změřené zátěže a nákladů a proudy se vyřazují, přehodnocují nebo nahrazují na základě důkazů. Streamování je integrované s plánováním byznysu a rizik a každý proud je od konce do konce pozorovatelný a auditovatelný, jak se posouvá obraz zátěže a nákladů.

## Náměty k diskusi

1. Kde si ve vašem zásobníku „reálný čas“ skutečně vydělává na své náklady a kde je to neprověřené přání?
2. Jak velká je mezera mezi časem události a časem zpracování u vašich zdrojů a měříte ji?
3. Dokázali byste zhroutit uspořádání lambda s dávkovou a rychlou vrstvou do jediné streamově orientované kódové báze a co by tomu bránilo?
4. Které z vašich cílů jsou opravdu idempotentní a mohli byste dnes bezpečně přehrát data minulého čtvrtletí opravenou logikou?
5. Jaké je vaše pravidlo pro data, která dorazí po zavření okna, a vědí o něm všichni po proudu?
6. Jak by zachycování změn dat změnilo způsob, jak udržujete v souladu vyhledávání, cache a analytiku?

## Hlavní poznatky

- Po streamování sáhněte, jen když se vyplatí rozhodnutí citlivé na latenci; dávka a mikrodávka jsou levnější výchozí volby.
- Počítejte podle času události a opožděná a neseřazená data berte jako jádrový problém řešený okny a watermarky.
- Upřednostňujte doručení alespoň jednou s idempotentními cíli pro fakticky jednorázové výsledky před doslovným „přesně jednou“ všude.
- Stavové zpracování checkpointujte, stav ohraničte a zpoždění konzumenta sledujte jako titulní metriku.
- Ke streamování z provozních databází používejte zachycování změn dat místo periodického dotazování.
- Upřednostněte streamově orientovanou architekturu nad uchovávaným přehratelným logem před udržováním dvou kódových bází.
- Proudy zpřístupňujte přes streamové SQL, materializované pohledy a OLAP v reálném čase a každý proud udržujte pozorovatelný a auditovatelný.

## Reference a další četba

- Tyler Akidau, Slava Chernyak, and Reuven Lax, "Streaming Systems."
- Martin Kleppmann, "Designing Data-Intensive Applications."
- Nathan Marz and James Warren, "Big Data" (Lambda architecture).
- Jay Kreps, "Questioning the Lambda Architecture" (O'Reilly Radar).
- Fabian Hueske and Vasiliki Kalavri, "Stream Processing with Apache Flink."
- Ben Stopford, "Designing Event-Driven Systems."
- Tyler Akidau and colleagues, "The Dataflow Model" (VLDB paper on windowing and watermarks).
