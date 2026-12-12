# 4.5 Soukromí a ochrana dat

## Přehled a motivace

Bezpečnost chrání data před neoprávněným přístupem. Soukromí klade jinou otázku: máte ta data vůbec sbírat, používat a uchovávat, a mají k tomu co říct lidé, které popisují? Obojí se překrývá, ale není to totéž. Můžete být dokonale zabezpečeni, a přesto soukromí porušovat. Stane se to, když hromadíte data, která nemáte co držet, používáte je k účelům, s nimiž lidé nikdy nesouhlasili, nebo je přesouváte přes hranice způsoby, které zákon zakazuje. Pro velké týmy je soukromí návrhovým omezením. Dotýká se každé služby, která zachází s osobními údaji, což dnes znamená téměř všechny.

Sázky jsou vysoké a rostou. Regulace soukromí se rozšířila po celém světě. Nese pokuty úměrné tržbám a dává jednotlivcům vymahatelná práva k jejich datům. Pro podniky špatné zacházení s osobními daty přivolává regulační zásah, hromadné žaloby a ztrátu zákaznické důvěry, jejíž obnova je drahá. Pro stát je povinnost ještě těžší. Občané si nemohou zvolit jiného poskytovatele pro své daňové a zdravotní údaje nebo údaje o dávkách, takže jim stát dluží zvláštní povinnost péče. A selhání soukromí nahlodávají veřejnou důvěru, na které správa stojí.

Tato kapitola bere soukromí jako inženýrskou disciplínu. Pokrýváme navrhování se soukromím od začátku, odpovědné minimalizování a uchovávání dat, klasifikaci a ochranu citlivých kategorií jako [PII](https://en.wikipedia.org/wiki/Personally_identifiable_information) a [PHI](https://en.wikipedia.org/wiki/Protected_health_information), práci se souhlasem a právním základem a správu požadavků na přeshraniční předávání a rezidenci dat, které stále víc utvářejí architekturu.

*Viz také:* kapitola 4.6 (soulad a správa), kapitola 7.1 (datová strategie a správa) a kapitola 4.1 (základy a kultura bezpečnosti).

## Klíčové zásady

- **[Ochrana soukromí od návrhu](https://en.wikipedia.org/wiki/Privacy_by_design) a jako výchozí stav.** Soukromí zabudujte od počátku a z nejvíce chránícího nastavení udělejte výchozí.
- **[Minimalizace dat](https://en.wikipedia.org/wiki/Data_minimization).** Sbírejte jen to, co skutečně potřebujete, uchovávejte jen po dobu potřeby a sdílejte jen nezbytné.
- **Účelové omezení.** Data používejte jen ke konkrétním účelům sděleným při jejich sběru.
- **Právní základ.** Pro každou činnost zpracování mějte platné právní zdůvodnění.
- **Práva jednotlivců.** Ctěte práva lidí na přístup k datům, jejich opravu, výmaz a přenositelnost.
- **Transparentnost.** Řekněte lidem srozumitelně, co sbíráte, proč a komu to sdílíte.
- **Odpovědnost.** Soulad umějte prokázat, ne pouze tvrdit.

## Doporučení

### Navrhujte se soukromím od začátku

Soukromí přišroubované k hotovému systému je drahé a neúplné. Zapečte ho od začátku.

- U nových systémů a funkcí, které zpracovávají osobní údaje ve velkém nebo s vyšším rizikem, provádějte **[posouzení vlivu na ochranu osobních údajů](https://en.wikipedia.org/wiki/Data_protection_impact_assessment) (DPIA)** a rizika soukromí identifikujte a zmírněte před stavbou.
- Výchozí hodnoty nastavte ve prospěch soukromí: opt-in místo opt-out u nepodstatného zpracování, minimum datových polí a nejkratší rozumnou dobu uchování.
- Odbornost na soukromí zapojte brzy do návrhu, vedle modelování bezpečnostních hrozeb, aby se obojí posuzovalo ve fázi hranic důvěry.
- Udržujte **mapu nebo inventář dat**: jaké osobní údaje držíte, kde žijí, proč a kam tečou. Nemůžete chránit ani vykazovat data, která nevidíte.

### Minimalizujte, uchovávejte a mažte odpovědně

Každý kus osobních údajů, který držíte, je stejně tak závazkem jako aktivem.

- **Minimalizujte sběr:** zpochybněte každé pole. Nepotřebujete-li ho pro uvedený účel, nesbírejte ho.
- **Stanovte plány uchovávání** podle typu dat a účelu a vynucujte je automatickým mazáním. Data uchovávaná „pro jistotu“ jsou data čekající na únik nebo předvolání.
- **Podporujte právo na výmaz:** vybudujte schopnost najít a smazat údaje jednotlivce napříč všemi systémy, včetně záloh a navazujících kopií, v zákonných lhůtách. Je to mnohem snazší, když je to navrženo dopředu, než přišroubováno.
- Data pro analytiku a testování **[anonymizujte](https://en.wikipedia.org/wiki/Data_anonymization)** nebo agregujte, aby se identifikovatelné údaje nešířily do sekundárních prostředí.

### Klasifikujte a chraňte citlivá data

Ne všechny osobní údaje nesou stejné riziko a některé kategorie mají zvláštní právní váhu.

- Data klasifikujte do úrovní a rozlišujte **PII** (osobně identifikovatelné informace), **PHI** (chráněné zdravotní informace), finanční údaje a zvláštní kategorie (například rasa, náboženství, zdraví, biometrika nebo sexualita), které mají zvýšenou právní ochranu.
- Ochranu uplatňujte úměrně citlivosti: silnější kontroly přístupu, šifrování a monitorování pro nejcitlivější úrovně.
- Použijte **[tokenizaci](https://en.wikipedia.org/wiki/Tokenization_(data_security))** k nahrazení citlivých hodnot (například čísel karet nebo národních identifikátorů) necitlivými tokeny, čímž zmenšíte okruh systémů, které se vůbec dotknou surových dat, a tím i rozsah souladu.
- Použijte **[pseudonymizaci](https://en.wikipedia.org/wiki/Pseudonymization)** k oddělení identifikátorů od zbytku záznamu, takže jsou data méně přímo přiřaditelná, a snížíte riziko při zachování užitečnosti.
- Citlivá data maskujte v logách, chybových hláškách, analytice a neprodukčních prostředích.

### Se souhlasem a právním základem zacházejte správně

Zpracování osobních údajů vyžaduje platný právní základ a souhlas je jen jedním z několika.

- U každé činnosti zpracování určete a zdokumentujte **právní základ**: souhlas, smlouvu, právní povinnost, životně důležité zájmy, úkol ve veřejném zájmu nebo oprávněné zájmy, podle použitelného režimu.
- Tam, kde je základem souhlas, ať je **svobodný, konkrétní, informovaný a jednoznačný**, se stejně snadnou možností ho odvolat. Předem zaškrtnutá políčka a svázaný souhlas platné nejsou.
- Souhlas zaznamenávejte: s čím osoba souhlasila, kdy a za jakých podmínek, abyste to mohli prokázat.
- Respektujte **účelové omezení**: nepoužívejte data k něčemu neslučitelnému s tím, proč byla sebrána, bez nového základu.
- Ctěte signály jako [Do Not Track](https://en.wikipedia.org/wiki/Do_Not_Track) / [Global Privacy Control](https://en.wikipedia.org/wiki/Global_Privacy_Control) a žádosti o opt-out tam, kde to zákony vyžadují.

### Spravujte přeshraniční předávání a rezidenci dat

Kde data fyzicky žijí a kam se pohybují, je dnes prvořadá architektonická otázka.

- Pochopte požadavky na **rezidenci dat**: některé jurisdikce vyžadují, aby určitá data zůstala uvnitř státních hranic, a některá státní data musí zůstat v konkrétních suverénních nebo akreditovaných prostředích.
- U **přeshraničních předání** zajistěte, aby byl zaveden a zdokumentován platný právní mechanismus (rozhodnutí o odpovídající ochraně, standardní smluvní doložky nebo jejich obdoba).
- Rezidenci zabudujte do architektury od začátku: úložiště připíchnutá k regionu, lokalizaci dat a pečlivou kontrolu, kam tečou zálohy, logy a analytická data, protože ty často unikají přes hranice nepozorovaně.
- Sledujte subzpracovatele a třetí strany; dodavatel přesouvající data do zahraničí může porušit povinnosti rezidence vaším jménem.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| Agresivní minimalizace dat | Méně rizika, menší dopad úniku, jednodušší soulad | Může omezit analytiku a budoucí možnosti produktu |
| Dlouhé uchovávání | Bohatá historie pro analytiku, ML, spory | Větší závazek, expozice při úniku, složitost mazání |
| Tokenizace | Zmenšuje rozsah souladu, chrání surová data | Přidaná složitost systému, trezor tokenů k zabezpečení |
| Výchozí opt-in | Silnější důvěra, jasný soulad | Nižší objemy dat, těžší růstové metriky |
| Regionální rezidence dat | Splňuje zákonné mandáty, buduje důvěru v suverenitu | Architektonická složitost, vyšší náklady, zdvojená infrastruktura |
| Centralizované datové jezero | Analytická síla, jediný zdroj | Soustředěné riziko, těžší účelové omezení |

Ústředním napětím je mezi obchodní chutí po datech a závazkem, který data představují. Produktové a analytické týmy přirozeně chtějí sbírat víc a držet déle. Disciplína soukromí táhne na opačnou stranu. Vyspělé řešení přerámuje data jako závazek, který je třeba zdůvodnit, ne aktivum k hromadění. Každé rozhodnutí o sběru a uchovávání si musí vydělat na své místo proti riziku, které vytváří. Rezidence dat přidává rozměr nákladů versus souladu. Splnění požadavků suverenity může znásobit infrastrukturu, a přesto je v některých trzích a státních kontextech prostě nevyjednatelné.

## Otázky k diskusi s týmem

1. **Jaký je váš plán uchovávání pro každou třídu osobních údajů a co vynucuje mazání?** Data uchovávaná „pro jistotu“ jsou data čekající na únik nebo předvolání, takže každé pole a každý záznam potřebuje vymezenou životnost vázanou na účel. Plán stanovte podle typu dat a pak ho vynucujte automatickým mazáním, místo abyste spoléhali, že si někdo vzpomene. U podniků to naráz zmenší expozici při úniku i náklady úložiště a u státu to souzní se zákonnou povinností držet data občanů ne déle, než zákon dovoluje. Přineste vzorek nejstarších uložených záznamů a ptejte se, kdo je ještě potřebuje a na jakém základě, protože poctivá odpověď často zní nikdo. Je-li mazání ruční nebo žádné, data se hromadí navždy a váš závazek tiše roste v rozvaze.

2. **Která citlivá pole můžete tokenizovat nebo pseudonymizovat, abyste zmenšili riziko i rozsah souladu?** Nahrazení čísel karet nebo národních identifikátorů tokeny uzavře surové hodnoty do malého, přísně kontrolovaného trezoru, což výrazně zmenší systémy v rozsahu auditů jako PCI-DSS. Pseudonymizace odděluje identifikátory od zbytku záznamu, snižuje riziko a data zůstávají užitečná pro analytiku a testování. Rozhodněte, které vysoce citlivé hodnoty ospravedlní trezor tokenů (přidaná složitost, trezor k zabezpečení) a které stačí maskovat v logách a neprodukci. Přineste mapu, kam dnes tečou surové citlivé hodnoty, protože každý systém, který se jich dotkne, musíte chránit a auditovat. U regulovaných a státních dat je toto zmenšení rozsahu jeden z mála tahů, který snižuje náklady i riziko naráz, proto se nejprve zaměřte na nejcitlivější pole.

3. **Co spouští posouzení vlivu na ochranu osobních údajů před dodáním další funkce a kdo ho provádí?** Soukromí přišroubované k hotovému systému je drahé a neúplné, takže DPIA musí běžet brzy, vedle modelování bezpečnostních hrozeb, dokud lze návrh levně měnit. Rozhodněte o spouštěči (nové zpracování ve velkém, data zvláštní kategorie, nový účel) a jmenujte, kdo posouzení vlastní, aby pod tlakem dodávek nepropadlo škvírami. Skutečné DPIA umí zachytit nadměrný sběr před spuštěním, například přechod z přesné polohy na hrubá regionální data bez ztráty produktu. Přineste chystanou funkci a projděte ji: jaké osobní údaje sbírá, proč a zda méně invazivní návrh dosáhne téhož cíle. U státních služeb, které občané nemohou odmítnout, je tato brzká kontrola součástí povinnosti péče, proto z ní udělejte bránu, ne dodatek.

4. **Když osobní údaje překročí hranici, včetně záloh, logů a subzpracovatelů, jaký právní mechanismus kryje každý přechod a dokážete to prokázat?** Pravidla rezidence a předávání dnes utvářejí architekturu stejně jako jakýkoli výkonnostní požadavek a přechody, na nichž týmy klopýtají, bývají zřídka ty zřejmé: log odeslaný do zahraničního nástroje observability, záloha replikovaná do levnějšího regionu nebo subzpracovatel, který potichu přesune data do zahraničí. Pro velkou organizaci jsou soupeřící tlaky skutečné, protože infrastruktura připíchnutá k regionu stojí víc a zdvojuje provoz, a přesto jediné nezákonné předání může zmařit vstup na trh nebo vyvolat exekuční příkaz. Přineste současnou mapu datových toků, která jmenuje každé místo, kde osobní údaje fyzicky spočívají či putují, právní mechanismus pro každou překročenou hranici (rozhodnutí o odpovídající ochraně, standardní smluvní doložky nebo obdobu) a seznam subzpracovatelů s jejich umístěním. Ve státním a suverénním datovém prostředí berte rezidenci jako tvrdé architektonické omezení, ne jako smluvní doložku, protože některé záznamy nesmějí nikdy opustit akreditovaná národní prostředí a odpovědný orgán tuto povinnost nemůže delegovat na dodavatele.

5. **Který právní základ podpírá každou činnost zpracování a dokázali byste tu volbu zítra obhájit před regulátorem?** Souhlas je jen jedním z několika právních základů a týmy k němu často sahají ve výchozím stavu, ačkoli smlouva, právní povinnost, úkol ve veřejném zájmu nebo oprávněné zájmy by byly poctivější i trvanlivější. V měřítku na tom záleží, protože slabý nebo špatně zvolený základ může znehodnotit celou pipeline a rozplétat zpracování, na které jste neměli právo, je mnohem dražší než správně zvolit základ na začátku. Soupeřící úvahy zvažte otevřeně: souhlas dává jednotlivcům kontrolu, ale lze ho odvolat a musí být svobodný, konkrétní a nesvázaný, zatímco základ jako oprávněné zájmy se vyhne únavě ze souhlasů, ale vyžaduje zdokumentovaný test vyvážení. Přineste registr, který mapuje každou činnost zpracování na uplatňovaný základ, důkazy na jeho podporu a to, jak byste při napadení odvolali nebo přešli. Ve státní správě většina základního zpracování stojí na úkolu ve veřejném zájmu, ne na souhlasu, proto přesně určete, kde volitelný, odvolatelný souhlas začíná, protože rozmazání obojího nahlodává důvěru, kterou občané nemají jinou volbu než poskytnout.

6. **Kdyby dnes někdo uplatnil právo na přístup, výmaz nebo přenositelnost, dokázali byste ho uspokojit napříč všemi systémy v zákonné lhůtě?** Práva jednotlivců se snadno slibují v zásadách ochrany soukromí a těžko ctí v architektuře, která rozházela kopie osobních údajů do záloh, cache, analytických úložišť a navazujících služeb. Pro velký tým je to chvíle, kdy se abstraktní soulad stává konkrétním inženýrským testem, a zmeškaná zákonná lhůta je jak ohlašované selhání, tak signál, že vlastní data ve skutečnosti nevidíte. Protiúvahou jsou náklady a složitost, protože vybudovat skutečný výmaz a export napříč systémy je opravdová práce, ale alternativou je ruční, pomalé, chybové plnění, které neškáluje a tiše porušuje zákon. Přineste poctivý průchod jedné skutečné žádosti od přijetí po dokončení, včetně toho, jak se dosáhne na zálohy a třetí strany, a změřte ho proti zákonné lhůtě. U státních služeb, z nichž lidé nemohou odejít, berte samoobslužné, úplné a auditovatelné plnění práv jako součást povinnosti péče, ne jako funkci naplánovanou na později.

## Pohled podle sektoru

**Startup.** S drobným týmem a malou rezervou berte soukromí jako levnou pojistku, ne jako program, který nemáte z čeho obsadit. Sbírejte jen pole, která vaše jádrová funkce potřebuje, veďte lehkou tabulkovou mapu dat, abyste skutečně zvládli žádost o výmaz, a e-maily a tokeny do logů nedávejte. Jasný tok souhlasu a skutečný výmaz dnes stojí odpoledne; dodělávat je po první žádosti podnikového zákazníka nebo regulátora stojí mnohem víc a nadměrně sebraná data jsou závazek, z jehož držení nic nezískáte.

**Malá firma.** Bez vyhrazeného specialisty na soukromí a s napjatým rozpočtem se opřete o kontroly soukromí už zabudované v nástrojích, které kupujete, a upřednostňujte dodavatele, kteří transparentně nakládají s daty a mají jasnou rezidenci. Rozhodnutí rámujte jako koupit versus stavět: tokenizaci ani plnění práv téměř nikdy nestavíte sami, proto volte platformy, které nabízejí pravidla uchovávání, export a výmaz už v základu. Vězte, jaké osobní údaje držíte a kde by vás chybný nebo ztracený záznam stál zákazníka, a u každého použití sepište právní základ, i kdyby byl dokument krátký.

**Podnik.** V měřítku je problémem konzistence napříč mnoha týmy: sdílená mapa dat, standardizované úrovně klasifikace a vynucené uchovávání, aby se slabým článkem nestala žádná skupina. Inženýrskou práci na výmazu napříč systémy, trezorech tokenů a architektuře vnímavé k rezidenci rozpočtujte výslovně a subzpracovatele řiďte centrálně, aby žádný dodavatel nemohl porušit povinnost předávání vaším jménem. Z DPIA udělejte bránu v dodávacím procesu a měřte stav soukromí, protože auditoři a regulátoři budou chtít soulad prokázat, ne jen tvrdit.

**Státní správa.** Pravidla zadávání zakázek, povinnosti transparentnosti a veřejná odpovědnost utvářejí každou volbu a občané si své daňové, zdravotní údaje ani údaje o dávkách nemohou odnést jinam, takže povinnost péče je zvýšená. Citlivé záznamy připíchněte k akreditovaným národním prostředím včetně záloh a analytiky, každého dodavatele smluvně zavažte ke stejným povinnostem rezidence a výmazu a pro základní zpracování dokumentujte právní základ (často úkol ve veřejném zájmu), zatímco volitelná použití ponechte na samostatném, odvolatelném souhlasu. Zveřejňujte srozumitelné popisy, co sbíráte a proč, a plnění práv udělejte spolehlivým v zákonných lhůtách, protože selhání soukromí tady nahlodává veřejnou důvěru, na níž služba závisí.

## Příklady

**Startup.** Spotřebitelská aplikace v rané fázi sbírá jen data, která skutečně potřebuje, protože každé pole navíc je závazek, který by raději později neobhajovala. Vede jednoduchou tabulkovou mapu, kde osobní údaje žijí, aby skutečně zvládla žádost o výmaz, e-maily a tokeny nedává do logů a nastaví základní pravidlo uchovávání pro mazání dat dávno mrtvých účtů. Jasný tok souhlasu a skutečný výmaz dnes stojí odpoledne; dodělávat je po první žádosti podnikového zákazníka nebo regulátora stojí mnohem víc.

**Podnik.** Globální spotřebitelská aplikace provede DPIA před spuštěním nové doporučovací funkce a zjistí, že by zbytečně sbírala přesnou polohu; tým přejde na hrubá regionální data a sníží riziko bez ztráty produktu. Čísla karet se tokenizují, takže surové hodnoty drží vždy jen malý, přísně kontrolovaný trezor, a firmě se dramaticky zmenší rozsah [PCI](https://en.wikipedia.org/wiki/Payment_Card_Industry_Data_Security_Standard) (odvětví platebních karet). Automatická pravidla uchovávání mažou data neaktivních účtů podle plánu a samoobslužný tok umožňuje uživatelům exportovat a smazat data v zákonné lhůtě napříč všemi systémy včetně záloh.

**Státní správa.** Národní zdravotní služba klasifikuje všechny záznamy pacientů jako PHI a data zvláštní kategorie a vynucuje přísné kontroly přístupu, šifrování a auditní logování. Politika rezidence dat drží všechny záznamy uvnitř státních hranic, včetně záloh a analytiky, a každý dodavatel je k tomu smluvně zavázán. Občané mají pro základní zpracování zdokumentovaný právní základ (úkol ve veřejném zájmu), zatímco volitelná výzkumná použití vyžadují samostatný, odvolatelný souhlas, který se zaznamenává a ctí. Mapa dat podpírá schopnost reagovat na žádosti o přístup a výmaz v zákonných lhůtách.

## Obchodní zdůvodnění: motivace, ROI a TCO

Investice do soukromí se často rámuje jako čistý náklad souladu, ale to ji podceňuje. Celkové náklady vlastnictví zahrnují procesy DPIA, nástroje pro mapování a inventář dat, infrastrukturu tokenizace a uchovávání a inženýrskou práci na podporu práv jednotlivců a rezidence. Porovnejte to s cenou neinvestování, která je vážná a stále pravděpodobnější. Pokuty za soukromí dnes dosahují procent globálních tržeb, po velkých únicích následují hromadné žaloby a regulátoři ukázali, že budou jednat. Vedle pokut špatně zacházené soukromí ničí zákaznickou důvěru, která podpírá tržby. A náprava selhání soukromí po činu (dodělávání mazání, rozplétání nezákonných datových toků) stojí mnohem víc než jeho zabudování předem.

Návratnost má i skutečný pozitivní rozměr. Silné soukromí je konkurenčním odlišovačem a na regulovaných a státních trzích je podmínkou, aby se vůbec dalo získat zakázku. Minimalizace dat přímo snižuje expozici při úniku i náklady úložiště a tokenizace zmenšuje drahý rozsah auditů jako PCI-DSS. Při přesvědčování vedení prezentujte soukromí dvěma způsoby: jako řízení závazků upravené o riziko se skutečnou regulační expozicí a jako aktivum důvěry, které otevírá trhy. Zdůrazněte, že ochrana soukromí od návrhu je levná ve srovnání se soukromím vymoženým žalobou a že data hromaděná bez účelu jsou závazek v rozvaze čekající na realizaci.

## Antivzory a úskalí

- **Sbírat vše, rozhodnout později.** Hromadění dat bez účelu s maximalizací závazku bez užitku.
- **Uchovávání z nedbalosti.** Nikdy nic nemazat, protože žádný plán neexistuje, takže se data hromadí navždy.
- **Divadlo souhlasu.** Předem zaškrtnutá políčka, svázaný souhlas nebo temné vzorce, které jsou právně neplatné a nahlodávají důvěru.
- **Výmaz, který mine zálohy.** Mazání z primárního úložiště, ale kopie v zálohách, logách a analytice zůstávají.
- **PII v logách a testovacích datech.** Šíření citlivých dat do málo chráněných prostředí, kde jsou snadno vystavena.
- **Ignorování datových toků.** Přehlížení, že logy, zálohy, analytika a subzpracovatelé přesouvají data přes hranice.
- **Soukromí jako jen právní věc.** Zacházení s ním jako s papírováním, ne jako s inženýrským návrhovým omezením.
- **Žádná mapa dat.** Neschopnost odpovědět, kde osobní údaje žijí, což znemožňuje žádosti o práva i reakci na únik.

## Model zralosti

**Úroveň 1: Zahájení.** Soukromí se řeší reaktivně, pokud vůbec. Osobní údaje se sbírají volně bez inventáře, minimalizace a limitů uchovávání. Souhlas je dodatek, proces pro žádosti o přístup či výmaz neexistuje a kde data fyzicky žijí, se neřeší.

**Úroveň 2: Rozvoj.** Objevují se základní postupy, ale liší se týmem. Existují zásady ochrany soukromí a zachycuje se základní souhlas, s jistým povědomím o uchovávání. Žádosti o práva se vyřizují ručně a pomalu, klasifikace dat je neformální a jeden tým si data mapuje, zatímco jiný sbírá volně. Nic se v organizaci nevynucuje konzistentně.

**Úroveň 3: Standardizace.** Ochrana soukromí od návrhu je zdokumentovaná a vynucovaná v celé organizaci. U rizikovějších projektů se provádí DPIA, data jsou zmapovaná a klasifikovaná do úrovní a plány uchovávání se vynucují automatickým mazáním. U každé činnosti zpracování je zdokumentován právní základ, fungují platné mechanismy souhlasu, žádosti o práva se plní ve lhůtách a u regulovaných dat se řeší rezidence.

**Úroveň 4: Řízení.** Program soukromí se měří a řídí proti základním hodnotám. Sledujete dobu plnění žádostí o práva proti zákonným lhůtám, pokrytí pravidly uchovávání a stáří nejstarších záznamů, počet polí s osobními údaji v rozsahu a kolik z nich je tokenizováno či pseudonymizováno, míry dokončení DPIA u kvalifikujících funkcí a počet nespravovaných přeshraničních toků nalezených v auditech. Metriky napájejí definované prahy, takže porušení cíle (žádost blížící se lhůtě, nečekané předání, odklon uchovávání) spouští zdokumentovanou reakci místo nepovšimnutí.

**Úroveň 5: Orchestrace.** Soukromí je výchozím inženýrským omezením, které se průběžně zlepšuje a integruje napříč organizací. Minimalizace, tokenizace a automatizované uchovávání jsou standardem, žádosti o práva jsou samoobslužné a úplné napříč všemi systémy včetně záloh a datové toky i rezidence se průběžně sledují a vynucují. Stav soukromí se přizpůsobuje, jak se mění regulace, trhy a architektura, a poučení se vracejí do návrhu, takže základní úroveň dál stoupá, ne jen drží.

## Náměty k diskusi

1. Jak vyřešíte napětí mezi analytickými týmy, které chtějí víc dat, a soukromím, které chce méně?
2. Jaká je realistická architektura pro ctění výmazu napříč primárními úložišti, zálohami a navazujícími kopiemi?
3. Který právní základ se hodí pro každou z vašich činností zpracování a dokážete volbu obhájit?
4. Jak udržet osobní údaje mimo logy a neprodukční prostředí, aniž byste ztížili ladění?
5. Jaké požadavky na rezidenci dat platí pro vaše trhy a jak je komplikují zálohy a analytika?
6. Jak by se mělo modelování hrozeb soukromí a bezpečnosti spojit do jediné návrhové činnosti?

## Hlavní poznatky

- Soukromí určuje, zda a jak osobní údaje používáte; od bezpečnosti se liší a doplňuje ji.
- Soukromí navrhujte od začátku pomocí DPIA a výchozích hodnot chránících soukromí.
- Minimalizujte sběr, vynucujte plány uchovávání a vybudujte skutečnou schopnost výmazu.
- Klasifikujte PII, PHI a zvláštní kategorie a chraňte je úměrně tokenizací a maskováním.
- Stanovte a zdokumentujte právní základ; souhlas ať je svobodný, konkrétní a odvolatelný.
- Rezidenci dat a přeshraniční předávání berte jako prvořadá architektonická omezení.
- Data jsou závazek i aktivum; hromadit je bez účelu je riziko čekající na realizaci.

## Reference a další četba

- Ann Cavoukian, *Privacy by Design: The 7 Foundational Principles*
- European Union, *General Data Protection Regulation (GDPR)* text and guidance
- National Institute of Standards and Technology, *Privacy Framework* and *SP 800-122* (Guide to Protecting PII)
- ISO/IEC 27701, *Privacy Information Management*
- Daniel Solove, *Understanding Privacy*
- OECD, *Privacy Guidelines* and *Fair Information Practice Principles (FIPPs)*
- California Consumer Privacy Act (CCPA/CPRA) statutory text and regulator guidance
