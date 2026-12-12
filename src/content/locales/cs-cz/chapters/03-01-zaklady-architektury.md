# 3.1 Základy architektury

## Přehled a motivace

[Softwarová architektura](https://en.wikipedia.org/wiki/Software_architecture) je množina významných návrhových rozhodnutí, jejichž změna je nákladná: struktura hlavních komponent, vztahy mezi nimi a vlastnosti, které musí celý systém vykazovat. Berte ji jako sdílený mentální model, který umožňuje mnoha lidem postavit jeden soudržný produkt. U malého týmu může architektura žít v několika hlavách a vyvíjet se za pochodu. Ve velké organizaci (stovky inženýrů, desítky týmů, více produktů, roky plánu) se architektura stává tím, co všechny drží koordinované. Když je jasná, týmy se pohybují nezávisle, aniž by se srážely. Když je vágní, každá závislost mezi týmy se mění ve vyjednávání a každý incident v archeologický projekt.

Pro podniky a státní správu záleží na základech ještě víc, protože systémy jsou dlouho žijící, silně regulované a sdílené mezi odděleními. Daňový systém, platforma dávek, národní zdravotní záznam nebo hlavní kniha banky přežije kariéry lidí, kteří jej postavili. Rozhodnutí, která dnes učiníte o provázanosti, vlastnictví dat a [atributech kvality](https://en.wikipedia.org/wiki/List_of_system_quality_attributes), omezí, co bude možné, na deset let i déle. Regulátoři a auditoři stále více očekávají zdokumentovanou, obhajitelnou architekturu: důkazy, že spolehlivost, bezpečnost, soukromí a přístupnost byly zabudovány při návrhu, ne přidány dodatečně. Správné základy nejsou akademickou záležitostí. Je to rozdíl mezi platformou, která se přizpůsobí novým mandátům, a platformou, kterou je třeba postavit od nuly znovu.

Tato kapitola pokrývá trvalé základy, které přežijí technologické módy: atributy kvality („-ility“), architektonicky významné požadavky, fitness funkce a evoluční architekturu, lehkou dokumentaci s [C4](https://en.wikipedia.org/wiki/C4_model) a arc42 a strukturovanou analýzu kompromisů. Jsou to nástroje, které umožňují velkému týmu uvažovat o architektuře záměrně, ne náhodou.

## Klíčové zásady

- **Architektura je o kompromisech, ne o správných odpovědích.** Každé významné rozhodnutí vyměňuje jednu kvalitu za jinou; úkolem je činit tyto výměny záměrně a transparentně.
- **Atributy kvality jsou požadavky.** Výkon, dostupnost, bezpečnost a udržovatelnost se musí specifikovat se stejnou přísností jako funkce, jinak budou pod tlakem termínu obětovány.
- **Ne každý požadavek je architektonicky významný.** Vzácnou návrhovou pozornost soustřeďte na požadavky, které utvářejí strukturu, těžko se mění nebo nesou vysoké riziko.
- **Architektura musí být schopna se vyvíjet.** Velký návrh předem selhává, protože znalosti jsou na začátku nejnižší; navrhujte inkrementálně a klíčové vlastnosti chraňte automatizovanými kontrolami.
- **Dokumentujte rozhodnutí, nejen diagramy.** Zdůvodnění volby (a zamítnuté možnosti) je cennější než obrázek výsledku.
- **Učiňte architekturu čitelnou pro ty, kdo ji nevytvořili.** Noví členové, auditoři a budoucí správci musí být schopni rekonstruovat záměr.
- **Odložte rozhodnutí, která můžete, rozhodněte ta, která musíte.** Držte možnosti otevřené tam, kde je změna levná; zavazujte se brzy jen tam, kde je pozdní závazek drahý.

## Doporučení

### Specifikujte atributy kvality jako měřitelné scénáře

Vágní cíle jako „systém má být rychlý“ nebo „vysoce dostupný“ nelze testovat ani vynucovat. Místo toho napište každý atribut kvality jako konkrétní scénář s podnětem, kontextem a měřitelnou odezvou: „Když souběžní uživatelé ve špičce dosáhnou 50 000, 95 % požadavků na vyhledávání se dokončí do 300 ms.“ Pokryjte atributy, na kterých ve vaší doméně záleží: dostupnost, výkon, škálovatelnost, bezpečnost, udržovatelnost, pozorovatelnost, přístupnost, přenositelnost a nákladovou efektivitu. Seřaďte je nahlas, protože nemůžete maximalizovat všechny najednou. Systém vyladěný na maximální konzistenci nebude zároveň maximálně dostupný.

### Identifikujte architektonicky významné požadavky (ASR)

Vyhraďte si čas na oddělení ASR od běžných požadavků. Požadavek je architektonicky významný, pokud se dotýká mnoha komponent, je nákladný ke splnění, ukládá přísné omezení nebo je technicky riskantní. Regulační mandáty (umístění dat, uchovávání, auditovatelnost), scénáře vysoké zátěže, integrace se staršími systémy záznamů a tvrdé bezpečnostní hranice bývají obvykle ASR. Veďte krátký, živý seznam a dohledatelně k němu vracejte hlavní návrhová rozhodnutí, aby recenzenti viděli, proč architektura vypadá tak, jak vypadá.

### Přijměte evoluční architekturu a fitness funkce

Zacházejte s architekturou jako s něčím, co se mění krok za krokem řízenými směry, ne jako s pevným plánem. **Fitness funkce** je automatizovaný, objektivní test, že konkrétní architektonická charakteristika drží: kontrola při sestavení, že žádný modul neimportuje ze zakázané vrstvy, test výkonu, který shodí pipeline, pokud se zhorší latence p99, bezpečnostní sken, který blokuje známé zranitelné závislosti, test, který potvrdí, že žádná služba nedrží přímé spojení s databází jiné služby. Fitness funkce mění architektonický záměr v zábradlí vynucovaná průběžně: jediný způsob, jak tento záměr udržet naživu napříč velkým, měnícím se týmem.

### Dokumentujte pomocí C4 a arc42

Použijte **model C4** k popisu struktury na čtyřech úrovních přiblížení (Kontext systému, Kontejnery, Komponenty a Kód), aby každé publikum četlo úroveň, která mu vyhovuje, a žádný jednotlivý diagram nemusel říkat všechno. Použijte **arc42** jako šablonu pro okolní vyprávění: cíle, omezení, kontext, strategie řešení, stavební bloky, scénáře za běhu, nasazení, průřezové záležitosti, rozhodnutí a rizika. Jednotlivá rozhodnutí zaznamenávejte jako krátké **[záznamy o architektonických rozhodnutích (ADR)](https://en.wikipedia.org/wiki/Architectural_decision)**: kontext, rozhodnutí, stav a důsledky, jeden soubor na rozhodnutí, verzovaný vedle kódu. Pokud přijmete jen jeden dokumentační návyk, ať jsou to ADR: u velkých týmů se vyplácejí víc než cokoli jiného.

### Provádějte strukturovanou analýzu kompromisů a veďte návrh podle rizika

U systémů s vysokými sázkami použijte metodu jako **[Architecture Tradeoff Analysis Method (ATAM)](https://en.wikipedia.org/wiki/Architecture_tradeoff_analysis_method)** k poměřování kandidátních architektur proti prioritizovaným scénářům atributů kvality. Odhaluje citlivostní body (kde rozhodnutí silně ovlivňuje jeden atribut) a body kompromisu (kde ovlivňuje několik). Pro lehčí přístup přijměte **návrh řízený rizikem**: věnujte návrhové úsilí v poměru k riziku. Nízkorizikové, dobře pochopené části potřebují málo ceremonie. Nová, vysoce dopadová nebo nevratná rozhodnutí si zaslouží prototypy, průzkumné spiky a formální revizi.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Těžká architektura předem | Jasná koordinace; méně pozdních překvapení v programech s pevným rozsahem | Rozhodnutí učiněná, když jsou znalosti nejnižší; pomalá; křehká vůči změně |
| Emergentní / evoluční architektura | Přizpůsobuje se učení; méně plýtvání; podporuje rychlé dodávky | Riziko odchylky bez fitness funkcí; vyžaduje silnou inženýrskou disciplínu |
| Formální hodnocení ve stylu ATAM | Důkladné, auditovatelné, odhalí skryté konflikty | Náročné na čas a odbornost; zbytečné u malých změn |
| Lehké ADR + C4 | Levné, čitelné, inkrementální, škáluje na mnoho týmů | Jen tak dobré, jak je disciplína udržovat je aktuální |

Základním napětím je jistota versus přizpůsobivost. Státní programy s pevnou cenou a systémy kritické pro bezpečnost se přiklánějí k větší přísnosti předem a formálnímu hodnocení, protože cena pozdní změny nebo selhání je obrovská. Rychle se pohybující produktové organizace se přiklánějí k evolučním přístupům střeženým automatizací. Většina velkých organizací potřebuje obojí: těžší řízení u nevratných, vysoce dopadových rozhodnutí a průřezových záležitostí a lehčí, emergentní návrh všude jinde. Oba extrémy selhávají po svém: přearchitektování plýtvá roky a nic nedodá, zatímco podarchitektování vytvoří změť, kterou nelze škálovat ani auditovat.

## Otázky k diskusi s týmem

1. **Když se dva vaše atributy kvality střetnou pod zátěží, který vyhrává, a zapsali jste toto pořadí priorit?** Každá architektura vynucuje výměny: maximální konzistence podkopává dostupnost, přísná bezpečnost přidává latenci, agresivní cachování bojuje s auditovatelností. U velkého týmu je nebezpečí v tom, že různé týmy tiše předpokládají různé priority, takže jeden optimalizuje propustnost, zatímco druhý střeží přísnou konzistenci, a konflikt vyjde najevo až při incidentu. V podnikovém a státním prostředí se regulátor zeptá, který atribut jste ochránili a proč, takže pořadí musí být výslovné a obhajitelné, ne folklór. Přineste své scénáře atributů kvality a řaďte je nahlas proti sobě, dvojici po dvojici, dokud pořadí není jednoznačné. Pak zakódujte vítěze jako fitness funkci, aby priorita držela pod tlakem termínu místo aby erodovala.

2. **Která z vašich nedávných rozhodnutí byla jednosměrnými dveřmi a dostala větší pozornost než dveře oboustranné?** Návrh řízený rizikem říká věnovat návrhové úsilí v poměru k tomu, jak těžké je rozhodnutí vzít zpět, a přesto většina týmů revidují každou změnu zhruba stejnou ceremonií. To plýtvá pozorností na levné, vratné volby, zatímco nevratné (datový model zapečený do právního záznamu, veřejná smlouva API, hlavní datové úložiště) proklouznou s příliš malou výzvou. Vytáhněte významná rozhodnutí z minulého čtvrtletí a roztřiďte je podle vratnosti, pak se zeptejte, zda nevratná dostala prototypy, spiky nebo formální revizi. V dlouho žijících podnikových a státních systémech se cena chybných jednosměrných dveří skládá deset let, takže se mimořádná přísnost mnohonásobně vyplatí. Přizpůsobte váhu procesu vratnosti rozhodnutí, ne velikosti změny.

3. **U svého příštího rozhodnutí s vysokými sázkami, které se těžko bere zpět, kdo musí být v místnosti a proti kterým scénářům budete možnosti hodnotit?** Strukturovaná revize kompromisů ve stylu ATAM si zaslouží své náklady, když je rozhodnutí nevratné a dotýká se několika atributů kvality najednou, a její síla pochází z přítomných lidí: dodávka, bezpečnost, provoz a vlastníci politik nebo byznysu, kteří cítí důsledky. Vynechejte jeden z těchto hlasů a konflikt objevíte po sestavení, tak jako může volba cachování tiše porušit požadavek na auditovatelnost. Přineste prioritizované scénáře atributů kvality jako hodnoticí rubriku a hledejte citlivostní body, kde jedna možnost silně vychýlí jediný atribut, a body kompromisu, kde pohne několika. Žádoucím výstupem je krátké ADR zaznamenávající zamítnuté možnosti a proč, aby zdůvodnění přežilo lidi, kteří je učinili. Pokud se zdá, že žádné nadcházející rozhodnutí tohle neospravedlňuje, stojí i to za kontrolu, protože velký program bez nevratných rozhodnutí na obzoru obvykle nehledí dost daleko dopředu.

4. **Kdyby měl nový člen týmu nebo externí auditor jen vaši psanou architekturu, dokázal by rekonstruovat, proč je systém tvarován tak, jak je, a kdy jste to naposledy zkoušeli?** Architektura žijící v několika hlavách seniorů je jediný bod selhání: když tito lidé odejdou, odchází s nimi zdůvodnění každého těžko vratného rozhodnutí a další tým se je znovu učí skrze incidenty. U velké organizace je čitelnost architektury (diagramy C4 odpovídající realitě, vyprávění arc42, ADR zaznamenávající zamítnuté možnosti) to, co umožňuje desítkám týmů uvažovat o témže systému bez schůzky. Přineste nedávné ADR a aktuální diagram, dejte je někomu, kdo komponentu nestavěl, a sledujte, jak daleko se dostane, než se bude muset zeptat člověka. V podnikovém a státním prostředí auditor provede přesně toto cvičení a dokumentace popisující systém z minulého roku je horší než žádná, protože uvádí v omyl právě ty, kdo musí systém certifikovat. Zacházejte s aktuálností psaného záznamu jako s měřitelnou vlastností a podložte udržování jeho pravdivosti fitness funkcí nebo rytmem revizí.

5. **Které z vašich architektonických charakteristik jsou dnes chráněny automatizovanou fitness funkcí a které se stále spoléhají na to, že si všichni pamatují pravidlo?** Záměr žijící jen na wiki stránce nebo v paměti recenzenta eroduje ve chvíli, kdy dorazí termín, protože pravidlo vrstvení, hranice bez sdílené databáze a rozpočet latence jsou přesně to, co týmy pod tlakem škrtají. V rozsáhlé, rychle se měnící kódové základně přežije jen záměr, který vynucuje sestavení, takže mezera mezi charakteristikami, které tvrdíte, a těmi, které skutečně kontrolujete, je vaše skutečné architektonické riziko. Vypište své významné charakteristiky, označte každou jako vynucenou, ručně revidovanou nebo nehlídanou a přineste poslední tři případy, kdy revize zachytila odchylku, kterou mohla dříve zachytit fitness funkce. V regulovaných a veřejných systémech to platí dvojnásob, protože regulátor se nezeptá, zda jste zamýšleli umístění dat nebo auditovatelnost, ale jak prokážete, že držely průběžně, a zelená pipeline je mnohem silnější odpověď než dokument politiky. Upřednostněte automatizaci charakteristik, jejichž selhání je pravděpodobné i drahé, a smiřte se s tím, že některé zůstanou ruční.

6. **Když rozhodujete, zda je požadavek architektonicky významný, kdo toto rozhodnutí činí a jak zabráníte, aby se seznam ASR stal buď vším, nebo ničím?** Hodnota pojmenování architektonicky významných požadavků pochází z výběrovosti: považujte každý požadavek za významný a návrh se zastaví, považujte žádný a strukturální, riskantní a těžko měnitelné proklouznou bez ochrany. U velkého týmu je pokušení nechat každý tým rozhodnout lokálně, což vytváří nekonzistentní laťky a překvapení mezi týmy, když „drobná“ volba jedné skupiny omezí strukturu jiné. Přineste svůj současný seznam ASR, kritéria, která jste použili (dotýká se mnoha komponent, nákladné ke splnění, přísné omezení, technicky riskantní), a několik hraničních požadavků k vyzkoušení hranice nahlas. U podniků a státní správy jsou regulační mandáty jako umístění dat, uchovávání a auditovatelnost téměř vždy významné a nepodmíněné, proto pojmenujte, kdo seznam vlastní, jak se revidují a jak se zaznamenává rozhodnutí o přidání nebo vypuštění ASR, protože ASR, který nikdo neřídí, je požadavek, který nikdo nebude hájit pod drobnohledem.

## Pohled podle sektoru

**Startup.** Držte ceremonii téměř nulovou a záznam téměř úplný. Přeskočte formální workshopy ATAM a těžké šablony, ale přesto napište tucet krátkých ADR pro volby, které by bylo bolestivé vracet (datové úložiště, monolit versus služby, poskytovatel autentizace) a ukotvěte dva nebo tři scénáře atributů kvality, které vaši první zákazníci skutečně pociťují. Vaším vzácným zdrojem je pozornost inženýrů, takže chraňte jen charakteristiky, jejichž selhání by vás potopilo, například izolaci klientů, a vše ostatní nechte emergentní a levné ke změně.

**Malá firma.** Bez dedikovaného architekta a s napjatým rozpočtem se opřete o základy, které stojí téměř nic: pojmenujte svou hrstku atributů kvality jako konkrétní čísla, pište ADR pro cokoli, co byste těžko brali zpět, a nechte zvolenou platformu nebo dodavatele nést těžká strukturální rozhodnutí. Upřednostněte koupi dobře podporovaného stacku před budováním zakázkové infrastruktury a zacházejte se zdokumentovanou architekturou dodavatele jako s omezením, které zdědíte, ne s něčím, co musíte vytvořit od nuly.

**Podnik.** Výzvou je soudržnost napříč mnoha týmy a roky plánu, proto investujte do sdíleného aparátu: cechu architektů, společné sady scénářů atributů kvality, ADR uložených vedle kódu a fitness funkcí v CI, které vynucují hranice, jež by žádný jednotlivý recenzent neuhlídal ve velkém měřítku. Použijte strukturovanou analýzu kompromisů pro nevratná, průřezová rozhodnutí, držte diagramy C4 jako sdílenou mapu v návrhových revizích a řiďte seznam ASR centrálně, aby skupiny přestaly dělat lokálně rozumné volby, které globálně kolidují.

**Státní správa.** Dlouho žijící, regulované systémy činí zdokumentovanou, obhajitelnou architekturu požadavkem zadávání zakázek a odpovědnosti, ne okrasou. Zacházejte s umístěním dat, uchováváním, auditovatelností a přístupností jako s architektonicky významnými požadavky zapsanými do popisu arc42, který auditoři mohou číst přímo, a provozujte lehké workshopy kompromisů, které zahrnují politické a bezpečnostní činitele, aby konflikty (například cachování versus auditovatelnost) vyšly najevo na papíře dřív než kód. Držte stopu zdůvodnění dost úplnou, aby odpovědný úředník mohl prokázat náležitou péči, a upřednostněte architektury s jasnými únikovými možnostmi před těmi, které uzamknou veřejný orgán u jediného dodavatele na deset let.

## Příklady

**Startup.** Šestičlenný tým SaaS ve fázi seed drží architekturu ve sdíleném dokumentu místo formálního procesu, ale přesto zapisuje rozhodnutí, která by bylo bolestivé vracet. Zaznamenají asi tucet ADR (proč Postgres místo dokumentového úložiště, proč modulární monolit místo služeb, proč zvolili svého poskytovatele autentizace) a ukotví dva scénáře atributů kvality, na kterých raným zákazníkům skutečně záleží: „registrace se dokončí za méně než dvě sekundy“ a „žádný zákazník nikdy nemůže číst data jiného klienta.“ Když přijmou sedmého a osmého inženýra, tyto poznámky umožní nováčkům dodávat už v prvním týdnu místo vyrušování všech otázkou, proč věci jsou, jak jsou.

**Podnik.** Nadnárodní banka konsoliduje dvanáct regionálních platebních systémů, a proto zřídí malý cech architektů. Cech definuje osm scénářů atributů kvality (včetně „zpracovat 10 000 transakcí za sekundu s nulovou ztrátou transakcí“ a „obnovit region do 15 minut“), zachytí zhruba čtyřicet ADR a vynucuje fitness funkce v CI ([průběžná integrace](https://en.wikipedia.org/wiki/Continuous_integration)): žádná služba nesmí zapisovat do databáze jiné domény, všechna volání mezi službami musí být trasována a jakákoli závislost s kritickým [CVE](https://en.wikipedia.org/wiki/Common_Vulnerabilities_and_Exposures) (Common Vulnerabilities and Exposures) shodí sestavení. Diagramy C4 kontextu a kontejnerů se stanou sdílenou mapou při každé návrhové revizi a spory o integraci mezi týmy výrazně klesnou.

**Státní správa.** Národní agentura modernizuje platformu dávek a zákon po ní vyžaduje garanci umístění dat, sedmileté auditovatelnosti a shody s přístupností. Její architekti s nimi zacházejí jako s ASR a zapisují je do popisu arc42, který auditoři mohou revidovat přímo. Provedou lehký workshop ATAM s dodávacími týmy, bezpečností a politickými činiteli k porovnání dvou kandidátních architektur a zjistí, že strategie cachování preferovaného návrhu je v konfliktu s požadavkem na auditovatelnost. Zachycení tohoto kompromisu na papíře, před jediným řádkem kódu, ušetří měsíce přepracování a dá odpovědnému ministrovi zdokumentovaný důkaz náležité péče.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost základů architektury je většinou ušetřený náklad, což usnadňuje jejich podfinancování a činí drahým jejich přeskočení. Náklady na přijetí jsou skromné: čas hrstky zkušených architektů, několik workshopů, šablona dokumentace a nějaká investice do CI pro fitness funkce, obvykle malé jednociferné procento rozpočtu programu. Náklady na *nepřijetí* přicházejí později a s příplatkem: přepracování, když nespecifikovaný atribut kvality selže v produkci, nouzová re-platforma, když nezdokumentovaná provázanost zablokuje nařízenou změnu, protahované incidenty, protože nikdo nerozumí systému, a neúspěšné audity, které zastaví dodávky nebo spustí pokuty.

Pro vedení zarámujte argument kolem volnosti možností a rizika. Dobré základy architektury snižují cenu budoucí změny (přímá páka na rychlost dodávek a celkové náklady vlastnictví po desetiletou životnost systému), snižují, jak často a jak dlouho trvají závažné incidenty, a vytvářejí stopu dokumentace, kterou regulátoři a auditoři nyní požadují. Samotný návyk ADR se zaplatí poprvé, kdy nový vedoucí tým položí otázku „proč jsme to postavili takhle?“ a dostane odpověď za minuty místo forenzního vyšetřování. Dejte tomu čísla, kde můžete: poměřte cenu jedné velké re-architektury, které jste se vyhnuli, nebo jednoho neúspěšného auditu, kterému jste se vyhnuli, s malými průběžnými náklady na tyto postupy.

## Antivzory a úskalí

- **Architektura ze slonovinové věže.** Architekti, kteří produkují diagramy, ale nikdy nesahají na kód ani nemluví s dodávacími týmy; jejich návrhy se ignorují nebo nelze postavit.
- **Atributy kvality jako přídavná jména.** „Škálovatelný, bezpečný, spolehlivý“ bez čísel, bez scénářů, a tedy bez možnosti ověřit nebo poměřit kompromisy.
- **Velký návrh předem.** Zavázat se ke každému detailu před prvním řádkem kódu a zafixovat rozhodnutí, když je porozumění nejslabší.
- **Dokumentace, která lže.** Diagramy popisující systém z minulého roku; horší než žádné, protože uvádějí v omyl.
- **Návrh řízený životopisem.** Volba technologií k budování kariér místo splnění ASR.
- **Zlacení.** Inženýrství pro škálu, flexibilitu nebo obecnost, o které požadavky nikdy nežádaly, což trvale přidává náklady a složitost.
- **Žádná architektonická zábradlí.** Spoléhání na dobré úmysly místo fitness funkcí k zachování struktury napříč velkým týmem.

## Model zralosti

- **Úroveň 1: Zahájení.** Architektura je implicitní a žije v hlavách jednotlivců. Žádné zdokumentované atributy kvality, žádná ADR, žádné sdílené diagramy. Struktura se objevuje během incidentů a každá závislost mezi týmy se vyjednává znovu od nuly.
- **Úroveň 2: Rozvoj.** Některé týmy zapisují rozhodnutí, která by bolelo vracet, a načrtávají klíčové diagramy, ale praxe je nekonzistentní: jeden tým vede ADR, zatímco jiný žádná, atributy kvality se pojmenovávají jako přídavná jména místo měřitelných scénářů a dokumentace se mezi projekty rozchází s realitou.
- **Úroveň 3: Standardizace.** Scénáře atributů kvality a architektonicky významné požadavky jsou specifikovány a prioritizovány podle zdokumentovaného standardu celé organizace. ADR jsou rutinní a uložená vedle kódu, dokumentace C4 a arc42 se udržuje podle společné šablony a strukturované revize kompromisů jsou vyžadovány pro významná rozhodnutí v každém týmu.
- **Úroveň 4: Řízení.** Architektura se měří proti základním hodnotám, ne jen tvrdí. Fitness funkce v CI hlásí charakteristiky jako latence p99, porušení vrstvení, netrasovaná volání a zranitelné závislosti; pokrytí ADR a aktuálnost dokumentace se sledují jako metriky; revize kompromisů hodnotí možnosti proti prioritizovaným scénářům a odchylka od dohodnutých základních hodnot spouští definovanou reakci místo překvapení. Auditoři se mohou opřít o měřené důkazy, ne jen o vyprávění.
- **Úroveň 5: Orchestrace.** Architektura se vyvíjí průběžně a adaptivně napříč celou organizací. Data z fitness funkcí a incidentů se vracejí do toho, které charakteristiky záleží a kam jde návrhové úsilí; seznamy ASR, priority atributů kvality a zábradlí se přeměřují, jak se mění mandáty a riziko; a praxe je integrována s plánováním dodávek, bezpečnosti a rizik, takže se platforma přizpůsobuje novým požadavkům místo přestavby od nuly.

## Náměty k diskusi

1. Které tři atributy kvality jsou skutečně nepodmíněné pro váš nejkritičtější systém a dokážete každý dnes vyjádřit jako měřitelný scénář?
2. Jak rozhodujete, kdy je rozhodnutí „architektonicky významné“ natolik, aby si zasloužilo ADR, oproti prostému provedení?
3. Kde by fitness funkce zachytily odchylku, kterou vaše současné revize kódu míjejí?
4. Přearchitektovává vaše organizace, nebo podarchitektovává a jaký důkaz vám to říká?
5. Kdo odpovídá za architekturu ve struktuře týmu týmů a jak se vyhnout slonovinovým věžím i totální anarchii?
6. Jak by externí auditor rekonstruoval záměr vaší architektury z toho, co je dnes zapsáno?

## Hlavní poznatky

- Architektura je množina rozhodnutí, která je drahé vzít zpět; činte tyto kompromisy záměrně a zaznamenávejte je.
- Specifikujte atributy kvality jako měřitelné scénáře a identifikujte architektonicky významné požadavky, které utvářejí strukturu.
- Navrhujte inkrementálně a klíčové architektonické charakteristiky chraňte automatizovanými fitness funkcemi.
- Dokumentujte lehce, ale pravdivě pomocí diagramů C4, vyprávění arc42 a ADR pro jednotlivá rozhodnutí uložených vedle kódu.
- Přizpůsobte přísnost riziku: těžká analýza pro nevratná, vysoce dopadová rozhodnutí; lehký proces všude jinde.
- Obchodním zdůvodněním je ušetřené přepracování, kratší incidenty, rychlejší budoucí změna a důkazy připravené k auditu.

## Reference a další četba

- Len Bass, Paul Clements, and Rick Kazman, *Software Architecture in Practice*
- Neal Ford, Rebecca Parsons, and Patrick Kua, *Building Evolutionary Architectures*
- Simon Brown, *Software Architecture for Developers* (and the C4 model)
- Mark Richards and Neal Ford, *Fundamentals of Software Architecture*
- George Fairbanks, *Just Enough Software Architecture: A Risk-Driven Approach*
- Michael Nygard, "Documenting Architecture Decisions" (the ADR pattern)
- Gernot Starke and Peter Hruschka, *arc42* documentation template
- Paul Clements et al., *Evaluating Software Architectures: Methods and Case Studies* (ATAM)
- ISO/IEC 25010, *Systems and software quality models*
