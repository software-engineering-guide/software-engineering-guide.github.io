# 7.8 Kvalita dat a observabilita

## Přehled a motivace

[Kvalita dat](https://en.wikipedia.org/wiki/Data_quality) je vhodnost k použití: míra, v níž data slouží rozhodnutím, produktům a zprávám, které na nich závisejí. Datová sada není dobrá ani špatná sama o sobě. Buď je pro určitý účel dost dobrá, nebo není. Adresa zákazníka, která postačí pro marketingový počet, může být nevhodná pro právní oznámení. Na tomto rámování záleží, protože posouvá rozhovor od „jsou naše data dokonalá“ (nikdy) k „jsou naše data vhodná pro to, co s nimi chceme udělat“ (zodpověditelné a testovatelné). Klasickými dimenzemi jsou přesnost, úplnost, konzistence, včasnost, platnost a jedinečnost a většina skutečných problémů se dá na některou z nich převést.

Tady je pro velké týmy nepříjemná pravda: špatná data jsou horší než žádná. Když žádná data nemáte, víte to a postupujete s přiměřenou opatrností. Když máte chybná data, která vypadají správně, jednáte podle nich s falešnou jistotou. Špatná data korumpují potichu. Tečou do dashboardu, jemuž věří vedoucí pracovník, do modelu [strojového učení](https://en.wikipedia.org/wiki/Machine_learning), který se na nich trénuje a zakóduje jejich chyby, a do rozhodnutí, která nikoho nenapadne zpochybnit, protože to číslo bylo přímo na obrazovce. Škoda je rozptýlená a opožděná, a právě proto drahá. Než si někdo všimne, chybné číslo už bylo citováno v prezentaci představenstva, v regulačním podání nebo ve veřejné statistice.

Datová observabilita je disciplína, která to zachytí dřív než vaši spotřebitelé. Je přímou paralelou softwarové observability a telemetrie (kapitola 9.2): tentýž instinkt, který vám říká sledovat latenci požadavků a míru chyb, vám říká sledovat čerstvost dat, objem, schéma a rozdělení hodnot. Tato kapitola navazuje na datovou strategii a správu dat (kapitola 7.1) a datové inženýrství (kapitola 7.2) a vyživuje datové modelování a sémantickou vrstvu (kapitola 7.7) i zodpovědnou a důvěryhodnou AI (kapitola 6.5). Pro podniky slaďující mnoho zdrojových systémů a pro státní správu zveřejňující zákonné statistiky je zacházení se spolehlivostí dat jako s inženýrským problémem s vlastníky a úrovněmi služeb rozdílem mezi důvěrou a velmi veřejnou opravou.

## Klíčové zásady

- Kvalita dat je vhodnost k použití, ne dokonalost; definujte ji vzhledem k účelu.
- Špatná data jsou horší než žádná, protože potichu korumpují rozhodnutí.
- Data testujte jako kód: tvrzení, očekávání a kontroly schématu v pipeline.
- Smlouvy mezi producenty a spotřebiteli činí očekávání výslovnými a vynutitelnými.
- Sledujte čerstvost, objem, schéma a rozdělení stejně, jako sledujete služby.
- Dohledatelnost promění „něco je špatně“ v „tady se to rozbilo a tohle to zasahuje“.
- S datovými incidenty zacházejte jako s produkčními: s vlastnictvím, závažností a úrovněmi služeb.
- Problémy zachycujte tam, kde vstupují, ne o tři vrstvy níž v dashboardu.

## Doporučení

### Kvalitu definujte po dimenzích a měřte ji

Vágní cíle kvality přinášejí vágní výsledky. Rozložte kvalitu na měřitelné dimenze a ke každé připojte konkrétní kontroly. Přesnost se ptá, zda hodnoty odrážejí realitu (odpovídá tato zaznamenaná tržba zdrojové účetní knize). Úplnost se ptá, zda jsou přítomny očekávané záznamy a pole (chybí nějaké dny, jsou povinné sloupce prázdné). Konzistence se ptá, zda se tentýž fakt shoduje napříč systémy (odpovídá počet zákazníků ve financích počtu ve skladu). Včasnost se ptá, zda data přicházejí včas na to, aby byla užitečná (jsou včerejší data hotová před ranní zprávou). Platnost se ptá, zda hodnoty vyhovují pravidlům a formátům (jsou všechny kódy měn skutečné, jsou data v rozsahu). Jedinečnost se ptá, zda se entity objevují jednou (nenafukují součet duplicitní objednávky). Vyberte dimenze, na nichž u každé datové sady záleží, stanovte prahy a sledujte je v čase. Kvalitu, kterou neměříte, jen hádáte.

### Pipelines testujte tvrzeními a očekáváními

Data si zaslouží stejnou testovací přísnost jako aplikační kód. Používejte [validaci dat](https://en.wikipedia.org/wiki/Data_validation) v každé fázi: testy založené na tvrzeních, které pipeline shodí při porušení invariantu, a testy založené na očekáváních, které deklarují, jak vypadá „normál“ tabulky, a označují odchylky. Tvrďte, že primární klíče jsou jedinečné a neprázdné, že cizí klíče se vyřeší, že kategorické sloupce obsahují jen přijaté hodnoty, že číselné sloupce spadají do věrohodných rozsahů a že počty řádků padnou do očekávaného pásma. Přidejte kontroly schématu, které hlasitě selžou, když se proti proudu přidá, odstraní, přejmenuje nebo přetypuje sloupec. Spouštějte je v continuous integration, aby se špatná transformace zachytila před sloučením, a znovu v produkci na živých datech, aby se špatný zdroj zachytil dřív, než dorazí ke spotřebitelům. Cílem je selhat brzy a hlasitě, protože rozbitá pipeline je bezpečnější než potichu chybná.

### Zaveďte datové smlouvy mezi producenty a spotřebiteli

Většina incidentů kvality dat začíná proti proudu, když produkující tým změní schéma, sémantický význam nebo konvenci hodnot, aniž by věděl, kdo na tom závisí. [Datová smlouva](https://en.wikipedia.org/wiki/Data_contract) to řeší tím, že rozhraní učiní výslovným: schéma, sémantiku každého pole, povolené hodnoty, záruky čerstvosti a postup provedení změny. Producent se ke smlouvě zavazuje, spotřebitel proti ní staví a nekompatibilní změna vyžaduje verzování a oznámení, ne tiché překvapení v pondělí. Smlouvy vynucujte mechanicky, kde to jde, validací příchozích dat proti smlouvě na hranici a odmítnutím nebo karanténou porušení. Smlouvy promění implicitní křehkou závislost ve výslovnou a vyjednanou. Zviditelňují také vlastnictví, což je ve velkém měřítku polovina úspěchu.

### Sledujte čtyři signály datové observability

Datová observabilita sleduje čtyři signály v přímé paralele s tím, jak sledujete běžící službu (kapitola 9.2). Čerstvost: jsou data tak nedávná, jak by měla být, nebo se pipeline zasekla. Objem: je počet řádků v očekávaném rozsahu, nebo tabulka dorazila poloprázdná či dvakrát nahraná. Schéma: změnila se nečekaně struktura. Rozdělení: nezměnily se samotné hodnoty, takže sloupec s 2 procenty prázdných hodnot má najednou 40 procent nebo se průměr posunul způsobem signalizujícím chybu proti proudu. Tyto signály instrumentujte na důležitých tabulkách, naučte se jejich normální vzory a upozorňujte na porušení. Tak nahradíte „vedoucí si všiml, že dashboard vypadá špatně“ za „vlastnický tým dostal upozornění v místě selhání“. Nejhorším možným detektorem problému s daty je člověk po proudu, který číslu věří.

### Přidejte detekci anomálií, ale laďte ji proti únavě z upozornění

Statické prahy zachytí zjevná selhání. Na jemnější drift přidejte [detekci anomálií](https://en.wikipedia.org/wiki/Anomaly_detection), která se naučí normální sezónní vzor každé metriky a označí statisticky neobvyklé odchylky, takže pomalý únik zachytíte dřív, než se změní v povodeň. Buďte v tom disciplinovaní. Hlučná upozornění na anomálie učí lidi upozornění ignorovat, což je horší než žádná upozornění. Začněte u nejcennějších tabulek, upozorňujte jen na věci, na které má člověk reagovat, každé upozornění směrujte jmenovanému vlastníkovi a bezohledně laďte. Upozornění, na které nikdo nereaguje, je chyba vašeho monitorování, ne vlastnost.

### Sledujte dohledatelnost pro analýzu dopadu a hledání příčiny

Když se něco rozbije, okamžitě záleží na dvou otázkách: co to způsobilo a co to zasahuje. [Dohledatelnost dat](https://en.wikipedia.org/wiki/Data_lineage) (data lineage) odpovídá na obě mapováním toho, jak data tečou od zdroje přes každou transformaci do každé navazující tabulky, dashboardu a modelu. Pro hledání příčiny vystopujete chybné číslo zpět proti proudu k transformaci nebo zdroji, který ho zavedl. Pro analýzu dopadu sledujete po proudu a vidíte každého spotřebitele zasaženého špatným nahráním, takže ho můžete upozornit a škodu dát do karantény dřív, než se rozšíří. Dohledatelnost zachytávejte automaticky z transformačních a orchestračních nástrojů, místo abyste udržovali ručně kreslený diagram, protože ten je chybný den po nakreslení. V podnicích s mnoha zdroji zveřejněte dohledatelnost v datovém katalogu, aby každý spotřebitel viděl, odkud pole pochází, a podle toho mu důvěřoval.

### S datovými incidenty zacházejte jako s produkčními

Praxe, které udržují služby spolehlivé, platí přímo i na data. Každé důležité datové sadě dejte vlastníka. Definujte úrovně závažnosti pro „datový výpadek“, tedy období, kdy data chybějí, jsou špatná nebo opožděná. Stanovte úrovně služeb: cíle čerstvosti, přijatelný rozpočet chyb a cílovou dobu na detekci a vyřešení. Za nejkritičtější pipelines postavte datovou pohotovost, napište runbooky a po incidentech veďte bezvinné postmortemy, aby se totéž selhání neopakovalo. Když se zpozdí tabulka plateb nebo je chybná veřejná metrika, je to incident a zaslouží si stejnou vážnost jako výpadek. To je kulturní posun, díky němuž se všechno nástrojové vybavení vyplatí.

### Průběžně profilujte a slaďujte

Profilování znamená pravidelně zkoumat tvar dat: rozdělení hodnot, míry prázdných hodnot, kardinalitu, minima a maxima a vzory formátů. Vynáší problémy, které vás nenapadlo tvrzeními ošetřit, a ukazuje, jak vypadá „normál“, abyste mohli stanovit dobrá očekávání. Slaďování znamená ověřovat, že se nezávislé zdroje shodují: odpovídá součet ve skladu zdrojovému systému záznamu, rovná se součet částí celku. Slaďování automatizujte mezi kritickými systémy a upozorňujte na rozcházení, protože porušení slaďování bývá nejranějším a nejjasnějším signálem, že se něco proti proudu pokazilo.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody | Nejlépe sedí |
|---|---|---|---|
| Testy tvrzení (tvrdé selhání) | Zastaví špatná data hned, jasné invarianty | Mohou blokovat pipelines kvůli drobnostem | Kritické klíče, referenční integrita |
| Testy očekávání (měkké označení) | Zachytí drift, méně křehké | Potřebují ladění, lze je ignorovat | Rozdělení, pásma objemu |
| Datové smlouvy | Brání překvapením proti proudu, jasné vlastnictví | Režie koordinace a správy | Hranice producent a spotřebitel mezi týmy |
| Detekce anomálií | Zachytí jemný nepředvídaný drift | Únava z upozornění, falešné poplachy | Cenné tabulky, sezónní metriky |
| Ruční namátkové kontroly | Levný začátek bez nástrojů | Neškálují, přehlížejí tiché chyby | Jen velmi raná fáze |
| Plná platforma observability | Široké pokrytí, dohledatelnost, upozornění | Náklady, nastavení, další systém k provozu | Mnoho zdrojů, regulované výkaznictví |

Ústředním napětím je pokrytí proti šumu. Neinstrumentujete-li nic, problémy se dostanou nejdřív ke spotřebitelům, což ničí důvěru. Instrumentujete-li vše s upozorněními nastavenými na sebemenší odchylku, utopíte tým ve falešných poplaších, až ztlumí kanál, což také pustí problémy ke spotřebitelům. Vyřešte to seřazením dat podle dosahu škody. Tabulky, které krmí metriky představenstva, produkty pro zákazníky, regulační zprávy a modely strojového učení, dostanou plné zacházení: smlouvy, tvrdá tvrzení, observabilitu a pohotovostní vlastnictví. Dlouhý ocas průzkumných tabulek dostane lehké profilování. Rozpočet spolehlivosti vydejte tam, kde by chybná data bolela nejvíc, a všude jinde buďte záměrně skoupí.

## Otázky k diskusi s týmem

1. **Když se špatná data dostanou do produkce, kdo to zjistí první a jak?** Toto je nejodhalující otázka o vaší datové spolehlivosti, protože poctivou odpovědí obvykle je „spotřebitel, náhodou“. Je-li vaším detekčním systémem analytik, vedoucí nebo zákazník, vaše střední doba detekce se měří na dny a důvěryhodnost pokaždé utrpí. Alternativou je instrumentace, která upozorní vlastnický tým v místě selhání, než se chybné číslo rozšíří. Přineste skutečná čísla: kolik z posledních deseti datových incidentů zachytil monitoring oproti hlášení člověka po proudu a jak dlouho každý zůstal nezjištěný. Odpověď vám řekne, zda máte observabilitu, nebo jen naději, a měla by přímo určit, do kterých kontrol čerstvosti, objemu, schématu a rozdělení investovat jako první.

2. **Které datové sady mají vlastníka, smlouvu a úroveň služby a které jsou sirotky?** Ve velkém měřítku se většina selhání kvality dat dá vysledovat k rozhraní bez vlastníka: produkující tým něco změnil, aniž by tušil, kdo na tom závisí, protože to žádná smlouva neřekla. Vlastnictví je základ, který umožňuje smlouvy, směrování upozornění i reakci na incidenty, a osiřelé datové sady jsou místem, kde žije tichá korupce. Projděte nejdůležitější tabulky a u každé se zeptejte, kdo odpovídá, k čemu se producent zavázal a jakou čerstvost a přesnost mají spotřebitelé přislíbené. Přineste dohledatelnost: tabulky s největším dosahem škody po proudu ji potřebují nejvíc a často ji nemají. Mezera mezi „důležité“ a „má vlastníka“ je váš seznam priorit na příští čtvrtletí.

3. **Jaké jsou pro nás skutečné náklady incidentu kvality dat a podle toho s ním zacházíme?** Týmy do kvality dat podinvestovávají, protože náklady špatných dat jsou rozptýlené a opožděné, takže se nikdy neobjeví jako položka rozpočtu, zatímco náklady stavby nástrojů kvality jsou konkrétní a okamžité. Přerámujte to oceněním skutečného incidentu od začátku do konce: chybné rozhodnutí, předělávky, hodiny inženýrů strávené hledáním příčiny bez dohledatelnosti, nahlodanou důvěru, kvůli níž lidé potichu přestavují vlastní stínové datové sady, a v regulovaném nebo veřejném prostředí opravné oznámení a jeho reputační škodu. Přineste konkrétní příklad z minulého roku a poctivě ho sečtěte. Může-li jediné tiché selhání v platební nebo statistické pipeline stát víc než rok nástrojů observability, obchodní argument se zdůvodní sám a rozhovor se posune od toho, zda investovat, k tomu, kde.

4. **Seřadili jsme datové sady podle dosahu škody a sleduje naše investice do monitorování skutečně toto pořadí?** Ústředním způsobem selhání ve velkém měřítku je rovnoměrné rozprostření úsilí o spolehlivost, takže průzkumná tabulka, které nikdo nevěří, dostane stejnou pozornost jako ta krmící metriky představenstva, zatímco přecitlivělé upozornění na tabulce malé hodnoty učí lidi ztlumit kanál, kterým chodí i kritický poplach. Nedá se instrumentovat vše, aniž byste se utopili v šumu, a nedá se neinstrumentovat nic, aniž byste pustili problémy nejdřív ke spotřebitelům, takže skutečné rozhodnutí je, kam jde plné zacházení (smlouvy, tvrdá tvrzení, observabilita a pohotovostní vlastnictví) a kde stačí lehké profilování. Přineste inventář tabulek označených podle toho, co na nich závisí: metriky představenstva, produkty pro zákazníky, regulační zprávy a modely strojového učení, a porovnejte toto pořadí s tím, kde dnes skutečně sedí vaše kontroly a upozornění. U podniku slaďujícího mnoho zdrojů nebo státní správy zveřejňující zákonná čísla patří tabulky s právní nebo veřejnou expozicí na vrchol seznamu a jakákoli mezera mezi „bolelo by nejvíc, kdyby bylo špatně“ a „sleduje se nejvíc“ je chybou priorit k okamžité nápravě.

5. **Které modely strojového učení a analytiky rozhodují podle dat, která nikdy nevalidujeme, a jaké chyby mohou potichu kódovat?** Dashboard ukáže chybné číslo jednomu člověku, který ho možná zpochybní, ale model se trénuje na chybných příznacích a tyto chyby zakóduje do každé předpovědi, v měřítku a neprůhlednosti, takže škodu je mnohem těžší odhalit či vrátit. Protilehlým tlakem je rychlost: týmy datové vědy chtějí rychle postupovat s novými příznaky a přidávání validace, smluv a záruk čerstvosti ke každému zdroji působí jako tření, dokud model potichu nedegraduje kvůli driftu sloupce proti proudu. Přineste inventář produkčních modelů a analytik, datové sady, které každý spotřebovává, a poctivé označení, které z těchto zdrojů mají testy, smlouvy a observabilitu a které jsou nehlídané. V podnikovém nebo státním prostředí, kde model ovlivňuje rozhodnutí o úvěrech, dávkách nebo vymáhání, se nevalidovaná trénovací data stávají auditní a férovostní odpovědností navrch k riziku kvality, takže otázka, které zdroje hradí vydání modelu, by měla mít vlastníka a zdokumentovanou odpověď (kapitola 6.5).

6. **Když chyba kvality vyplave týdny po události, dokážeme skutečně přepracovat a sladit, nebo jsme už zahodili to, co bychom potřebovali?** Mnoho selhání kvality je v čase nahrání neviditelných a vyjasní se až později, když porušení slaďování nebo podezřelý trend někoho přiměje podívat se, a tehdy schopnost čisté opravy závisí na volbách učiněných mnohem dřív: zda jste uchovali neměnné surové záznamy, zda lze sladit nezávislé zdroje a zda dohledatelnost umožní vystopovat chybné číslo k jeho původu. Napětím jsou náklady a jednoduchost proti reprodukovatelnosti, protože uchovávat surová data a průběžně slaďovat systémy není zadarmo a svádí to smazat surové vstupy, jakmile transformované tabulky vypadají správně. Přineste politiku uchovávání a neměnnosti surových dat, seznam kritických dvojic systémů, které slaďujete automaticky, a skutečný příklad chyby, z níž jste se přepracováním mohli, nebo nemohli dostat. Pro státní úřad se zákonnou povinností vystopovat každé zveřejněné číslo ke zdrojovým záznamům nebo pro podnik čelící regulačnímu přepracování nejsou neměnná surová data a automatizované slaďování volitelnou hygienou, ale mechanismem, který dělá opravu obhajitelnou.

## Pohled podle sektoru

**Startup.** Rychlost a důvěra váží víc než pokrytí. Do transformačního nástroje dejte hrst lehkých testů (jedinečnost a neprázdnost klíčů, přijaté hodnoty ve sloupcích nesoucích význam, pásmo počtu řádků na zdroj) a monitoring čerstvosti a objemu přidejte jen na těch pár tabulek, které krmí firemní metriky. Každé upozornění směrujte do jednoho kanálu vlastněného jedním inženýrem a odolejte nákupu platformy observability dřív, než máte tabulky nebo tým, které to ospravedlní. Cílem je všimnout si špatně označeného pole dřív, než nafoukne číslo, které citují zakladatelé, ne instrumentovat všechno.

**Malá firma.** Bez datového inženýra a s úzkým rozpočtem se opřete o funkce kvality vestavěné v datovém skladu, BI nástroji nebo platformách SaaS, které platíte, místo stavby samostatného zásobníku. Soustřeďte úsilí na hrst čísel, která skutečně řídí rozhodnutí (tržby, obchodní příležitosti, zásoby), pravidelně je ověřujte proti nezávislému zdroji a upozornění dodavatele na čerstvost a schéma berte jako dost dobrá, pokud existují. Koupit kvalitu vestavěnou v nástrojích, které už provozujete, je lepší než stavět pipeline, kterou nemá kdo udržovat.

**Podnik.** Problémem je spolehlivost napříč mnoha týmy a tisíci tabulkami, proto standardizujte rozhraní: datové smlouvy na každé hranici producenta, platformu observability sledující čerstvost, objem, schéma a rozdělení a dohledatelnost zveřejněnou v katalogu pro analýzu dopadu. Datové sady seřaďte podle dosahu škody, na ty cenné nasaďte detekci anomálií a pohotovostní vlastnictví a datové incidenty veďte stejným procesem závažnosti a postmortemu jako výpadky služeb. Úrovně služeb u pipelines krmících regulační zprávy a exekutivní dashboardy mění spolehlivost dat z přání v měřený a řízený závazek.

**Státní správa.** Laťku nastavuje zákonná přesnost a veřejná odpovědnost: surové záznamy z průzkumů a správní záznamy ukládejte neměnně, transformujte je ve vrstvených testovaných fázích a v každém kroku slaďujte se zdrojovými součty. Udržujte plnou dohledatelnost, aby šlo každé zveřejněné číslo pro audit vystopovat ke zdrojovým záznamům, a každé vydání podmiňte validací platnosti, úplnosti a konzistence vůči předchozím obdobím. Zakázky na nástroje by měly vyžadovat transparentnost a přenositelnost dat a s chybnou veřejnou statistikou se musí zacházet jako s vážným incidentem, s vážností, jakou žádá veřejná důvěra v oficiální čísla.

## Příklady

**Startup.** Firma o dvaceti lidech staví své uvádění na trh na datovém skladu krmeném produktovými událostmi a poskytovatelem plateb. Zkraje špatně označené pole měny potichu dva týdny nafukovalo vykazované tržby, než si toho někdo všiml, a to otřáslo důvěrou týmu v každý dashboard. Zareagovali lehkou sadou testů v transformačním nástroji: jedinečnost a neprázdnost klíčů, kontroly přijatých hodnot ve sloupcích měny a stavu a pásmo počtu řádků na zdroj. Přidali základní monitoring čerstvosti a objemu na hrst tabulek krmících firemní metriky, směrovaný do jednoho kanálu na Slacku, který vlastní jeden inženýr. Je to skromné, ale zachytí to selhání, na nichž záleží, a zakladatelé zase číslům věří.

**Podnik.** Nadnárodní banka slaďuje data o zákaznících a transakcích z desítek zdrojových systémů do řízeného skladu, který krmí regulační zprávy, modely rizik a exekutivní dashboardy. Na každé hranici producenta provozuje datové smlouvy, takže změna schématu proti proudu se verzuje a vyjednává, místo aby na spotřebitele spadla. Platforma observability sleduje čerstvost, objem, schéma a rozdělení napříč tisíci tabulkami, s detekcí anomálií na těch cenných a dohledatelností zveřejněnou v datovém katalogu pro analýzu dopadu. Datové incidenty se řídí stejným procesem závažnosti a pohotovosti jako výpadky služeb, s úrovněmi služeb u pipelines krmících regulační podání. Když se zdrojový systém rozjede, vlastnický tým dostane upozornění a dotčené navazující zprávy jsou známé do minut, ne objevené regulátorem.

**Státní správa.** Národní statistický úřad zveřejňuje ekonomické ukazatele, které trhy, tvůrci politik i veřejnost berou jako směrodatné, takže přesnost je zákonnou povinností a každé zveřejněné číslo musí být auditovatelné. Jeho pipelines ukládají neměnné surové záznamy z průzkumů a správní záznamy a transformují je ve vrstvených testovaných fázích se slaďováním proti zdrojovým součtům v každém kroku. Plná dohledatelnost umožňuje analytikům vystopovat každé zveřejněné číslo ke zdrojovým záznamům, což je nástroj kvality i právní požadavek. Před vydáním čísla procházejí validačními branami platnosti, úplnosti a konzistence vůči předchozím obdobím a každá anomálie se vyšetří a zdokumentuje, místo aby se zveřejnila. Chybná veřejná statistika je vážný incident, proto úřad bere datové výpadky s vážností, jakou vyžaduje veřejná důvěra.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost kvality dat a observability pochází ze zachované důvěry, zkrácených incidentů a zamezených chybných rozhodnutí. Důvěryhodná data jsou základem, díky němuž se vyplatí každá navazující investice do analytiky, business intelligence a AI, protože model nebo dashboard je jen tak dobrý jako data pod ním. Když kontroly kvality zachytí špatné nahrání na hranici, vyhnete se mnohem větším nákladům chybného čísla, které dorazí k rozhodnutí, zákazníkovi nebo podání. Dohledatelnost zkracuje hledání příčiny z dnů ručního stopování na minuty, což je čistě získaný inženýrský čas. Observabilita zmenšuje střední dobu detekce z „když si spotřebitel postěžuje“ na „když pipeline selže“, čímž se zabrání většině škody na důvěře.

Celkové náklady vlastnictví zahrnují nástroje pro testování, observabilitu a katalogizaci plus inženýrský čas na instrumentaci pipelines a organizační práci s určováním vlastníků a psaním smluv. To je skutečné, ale zvažte to proti ceně nedělání: tichá korupce objevená vedením, modely strojového učení trénované na špatných příznacích, které kódují chyby v měřítku, analytici potichu přestavující stínové datové sady, protože oficiálním už nevěří, a v regulovaném nebo veřejném prostředí opravná oznámení poškozující důvěryhodnost na léta. Vedení kvalitu dat rámujte jako pojištění každého rozhodnutí organizace založeného na datech. Pojistné je skromné a předvídatelné. Nepojištěná ztráta, jediné vysoce sledované chybné číslo, není ani jedno.

## Antivzory a úskalí

- Pojímat kvalitu dat jako jednorázový úklid místo průběžné inženýrské praxe.
- Dozvídat se o selháních od spotřebitelů po proudu, ne z monitorování v místě selhání.
- Žádné vlastnictví datových sad, takže nikdo neodpovídá, když se něco rozbije, a nikdo nedostane upozornění.
- Producenti měnící schémata nebo sémantiku bez smlouvy, kteří potichu rozbijí každého spotřebitele.
- Tak hlučná upozornění na anomálie, že tým ztlumí kanál a mine skutečný incident.
- Krmení modelů strojového učení nevalidovanými daty, které kóduje chyby v měřítku (kapitola 6.5).
- Udržování dohledatelnosti jako ručně kresleného diagramu, který je chybný den po nakreslení.
- Honba za dokonalými daty všude místo kvality vhodné k použití u tabulek, na nichž záleží.
- Mazání surových dat, takže nelze přepracovat ani sladit, když chyba kvality vyplave později.

## Model zralosti

- **Úroveň 1, Zahájení:** Kvalita není ničí prací. Problémy objevují spotřebitelé, obvykle poté, co chybné číslo dorazí do zprávy. Žádné testy, žádný monitoring, žádné vlastnictví. Opravy jsou ruční hašení a tatáž selhání se opakují.
- **Úroveň 2, Rozvoj:** Některé týmy přidávají základní testy na kritických tabulkách (klíče, prázdné hodnoty, přijaté hodnoty) a trochu monitoringu čerstvosti a objemu na datových sadách, na nichž jim nejvíc záleží. Praxe fungují tam, kde existují, ale pokrytí a přísnost se liší tým od týmu, nic není standardizováno a incidenty se stále řeší reaktivně.
- **Úroveň 3, Standardizace:** Dimenze kvality jsou definované s prahy a stejná očekávání platí napříč týmy, místo aby závisela na tom, kdo pipeline postavil. Datové smlouvy řídí klíčové hranice producentů, observabilita pokrývá čerstvost, objem, schéma a rozdělení u důležitých tabulek a dohledatelnost podporuje analýzu dopadu. Každá důležitá datová sada má jmenovaného vlastníka a datové incidenty se řídí zdokumentovaným procesem závažnosti a reakce v celé organizaci.
- **Úroveň 4, Řízení:** Kvalita a spolehlivost se měří a řídí proti základním hodnotám. Datový výpadek se sleduje skutečnými metrikami: střední doba detekce, střední doba vyřešení, čerstvost a přesnost proti dohodnutým úrovním služeb a rozpočty chyb, které datová sada smí spotřebovat, než to spustí akci. Míry porušení slaďování, úspěšnost testů a míry falešných poplachů anomálií se sledují v čase, upozornění se ladí podle těchto čísel, ne odhadem, a rozhodnutí o vydání dat ano či ne se opírá o změřenou kvalitu proti základní hodnotě, ne o naději.
- **Úroveň 5, Orchestrace:** Kvalita a observabilita jsou všudypřítomné, automatizované a adaptivní. Detekce anomálií zachytí jemný drift, smlouvy se vynucují mechanicky a dohledatelnost se zachytává automaticky a zveřejňuje v katalogu. Data mají úrovně služeb a pohotovostní vlastnictví jako produkční služby, slaďování běží nepřetržitě a bezvinné postmortemy vyživují trvalé snižování datových výpadků. Kvalita je integrovaná se správou dat, strojovým učením a plánováním byznysu a organizace průběžně přehodnocuje prahy, pokrytí a vlastnictví, jak se posouvá datová krajina.

## Náměty k diskusi

1. Která z vašich tabulek by způsobila největší škodu, kdyby byla týden potichu chybná, a sledujete právě ty nejvíc?
2. Kde by datová smlouva zabránila vašemu poslednímu incidentu způsobenému proti proudu a proč tam nebyla?
3. Kolik inženýrského času dnes zabere typické hledání příčiny a kolik by ušetřila automatizovaná dohledatelnost?
4. Trénují se některé z vašich modelů strojového učení na datech, která nevalidujete, a jaké chyby mohou kódovat?
5. Je vaše upozorňování naladěné tak, že lidé reagují na každé upozornění, nebo někdo kanál ztlumil?
6. K jakým úrovním služeb čerstvosti a přesnosti by se vaši nejdůležitější spotřebitelé skutečně přihlásili a splnili byste je dnes?

## Hlavní poznatky

- Kvalita dat je vhodnost k použití napříč přesností, úplností, konzistencí, včasností, platností a jedinečností.
- Špatná data jsou horší než žádná, protože potichu korumpují rozhodnutí a modely.
- Data testujte jako kód: testy tvrzení a očekávání plus kontroly schématu, v CI i v produkci.
- Datové smlouvy činí očekávání producentů a spotřebitelů výslovnými a vynutitelnými.
- Sledujte čerstvost, objem, schéma a rozdělení v paralele se softwarovou observabilitou (kapitola 9.2).
- Zachytávejte dohledatelnost pro rychlé hledání příčiny a analýzu dopadu a zveřejňujte ji spotřebitelům.
- S datovými incidenty zacházejte jako s produkčními: s vlastnictvím, závažností a úrovněmi služeb.
- Instrumentujte tam, kde chybná data bolí nejvíc; cílem je kvalita vhodná k použití, ne dokonalost všude.

## Reference a další četba

- Barr Moses, Lior Gavish, and Molly Vorwerck, "Data Quality Fundamentals."
- Jacek Majchrzak, Sven Balnojan, and Marian Siwiak, "Data Contracts."
- Danette McGilvray, "Executing Data Quality Projects."
- Thomas C. Redman, "Data Driven: Profiting from Your Most Important Business Asset."
- Laura Sebastian-Coleman, "Measuring Data Quality for Ongoing Improvement."
- Joe Reis and Matt Housley, "Fundamentals of Data Engineering."
- DAMA International, "DAMA-DMBOK: Data Management Body of Knowledge."
- ISO/IEC 25012, "Data quality model."
