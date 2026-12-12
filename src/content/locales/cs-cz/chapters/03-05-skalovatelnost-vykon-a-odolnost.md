# 3.5 Škálovatelnost, výkon a odolnost

## Přehled a motivace

[Škálovatelnost](https://en.wikipedia.org/wiki/Scalability), výkon a odolnost jsou tři odlišné kvality a lidé je často směšují. **Výkon** je to, jak rychle systém odpovídá a kolik práce udělá na jednotku zdroje. **Škálovatelnost** je to, jak dobře si udržuje výkon, když roste zátěž. **Odolnost** je to, jak dobře dál funguje, nebo se ladně zhoršuje, když věci selhávají. Systém může být rychlý, ale neškálovatelný (skvělý při nízké zátěži, zhroutí se při vysoké), škálovatelný, ale křehký (zvládne objem, ale spadne, když selže jedna komponenta), nebo odolný, ale pomalý. Velká organizace potřebuje všechny tři, navržené od začátku, protože dodatečné doplnění kterékoli po spuštění je drahé a rušivé.

U podnikových a státních systémů jsou následky jejich selhání veřejné a závažné. Představte si portál dávek, který se zhroutí první den nového programu, systém podávání daní, který vyprší na termínu, nebo platební platformu, která spadne v nákupní špičce. To jsou selhání, která se dostávají na titulní stránky, spouštějí vyšetřování a narušují důvěru veřejnosti. Tyto systémy také čelí velmi nárazové, často zákonem načasované zátěži (termíny podání, okna registrace, výplatní dny) a přísným závazkům dostupnosti a obnovy. Musíte plánovat kapacitu pro předvídatelné špičky, ladně se zhoršovat pod nepředvídatelnými a po havárii se zotavit v definovaných mezích času a ztráty dat. To je inženýrství s rozměrem veřejné odpovědnosti.

Tato kapitola pokrývá horizontální versus vertikální škálování, bezstavovost a [sharding](https://en.wikipedia.org/wiki/Shard_(database_architecture)) jako předpoklady škály, [vyvažování zátěže](https://en.wikipedia.org/wiki/Load_balancing_(computing)), [automatické škálování](https://en.wikipedia.org/wiki/Autoscaling) a plánování kapacity, výkonnostní inženýrství s výslovnými rozpočty, vzory odolnosti a [chaos engineering](https://en.wikipedia.org/wiki/Chaos_engineering) a víceregionální [obnovu po havárii](https://en.wikipedia.org/wiki/Disaster_recovery) zarámovanou RTO, RPO a kontinuitou podnikání. Sjednocující poselství je, že tyto kvality jsou produktem záměrného návrhu a průběžného testování, ne naděje.

*Viz také:* kapitola 3.3 (distribuované systémy), kapitola 9.1 (inženýrství spolehlivosti služeb) a kapitola 9.2 (pozorovatelnost a monitoring).

## Klíčové zásady

- **Navrhujte pro rozšiřování do šířky, ne do výšky.** Vertikální škálování má strop a [jediný bod selhání](https://en.wikipedia.org/wiki/Single_point_of_failure); horizontální škálování je cesta k velké, odolné škále.
- **Bezstavovost umožňuje horizontální škálu.** Pokud může kterýkoli požadavek jít na kteroukoli instanci, můžete kapacitu volně přidávat a odebírat.
- **Co neměříte, nezlepšíte.** Práci na výkonu řídí profilování a zátěžové testy proti výslovným rozpočtům, nikdy odhady.
- **Všechno selhává; navrhujte s tím.** Předpokládejte, že komponenty selžou, a stavte tak, aby systém jejich selhání přežil.
- **Ladné zhoršení je lepší než tvrdé selhání.** Částečně fungující systém, který odhazuje nepodstatné funkce, je lepší než úplný výpadek.
- **Kapacita se plánuje, špičky se pohlcují.** Předvídatelnou zátěž prognózujte; pro zbytek používejte automatické škálování a rezervu.
- **Cíle obnovy jsou obchodní rozhodnutí.** RTO a RPO volí byznys vůči nákladům a pak se na ně inženýruje.
- **Odolnost testujte záměrně.** Nevíte, že je systém odolný, dokud jste ho záměrně nerozbili.

## Doporučení

### Upřednostněte horizontální škálování a navrhujte bezstavové služby

Vertikální škálování (větší stroje) je jednoduché a někdy správný první krok, ale naráží na tvrdý strop, na horním konci se neúměrně prodražuje a zanechává jediný bod selhání. **Horizontální škálování** (více strojů za vyvažovačem zátěže) škáluje mnohem dál a zlepšuje dostupnost, protože ztráta jedné instance je přežitelná. Předpokladem je **bezstavovost**. Nedržte na instanci žádný stav klientské relace ani požadavku; přesuňte jej do sdíleného úložiště (databáze, cache, token). Bezstavové služby lze volně přidávat, odebírat, nahrazovat a vyvažovat, což je to, co umožňuje automatické škálování i postupné nasazování. Kde se stav musí dělit, **shardujte** podle klíče, který rozkládá zátěž rovnoměrně a drží související data na tomtéž shardu.

### Vyvažujte zátěž, automaticky škálujte a plánujte kapacitu

Před každou škálovanou vrstvu postavte **vyvažovač zátěže**, který rozděluje provoz a pomocí kontrol zdraví obchází nezdravé instance. Nakonfigurujte **automatické škálování**, aby přidávalo kapacitu, když vedoucí ukazatel (CPU, hloubka fronty požadavků, latence) překročí práh, a odebíralo ji, když zátěž klesne. Vylaďte rychlost škálování a dobu vychladnutí, abyste nezaostávali za špičkou ani neustále neoscilovali. Automatické škálování nenahrazuje **plánování kapacity**. Pro předvídatelné, pro byznys kritické špičky (daňové termíny, registrační období, prodejní akce) prognózujte zátěž, kapacitu předem zřiďte nebo zahřejte a zátěžově testujte na tento cíl s předstihem. Samo automatické škálování nedokáže reagovat okamžitě na skokovou změnu a studené starty přidávají latenci přesně tehdy, kdy si ji můžete dovolit nejméně. Vždy si nechte rezervu. Provoz na 100 % nenechává prostor na pohlcení špiček ani selhání.

### Inženýrujte výkon proti výslovným rozpočtům

Nastavte **výkonnostní rozpočty** (konkrétní cíle jako p95 latence API pod 200 ms, stránka interaktivní do 2 sekund nebo cena na transakci pod prahem) a vynucujte je v testování a monitoringu, aby regrese shodily pipeline místo toho, aby dorazily k uživatelům. Optimalizaci řiďte **měřením**. Profilujte, abyste našli skutečné úzké hrdlo, které málokdy leží tam, kde tušíte, a zátěžově testujte, abyste našli, kde se systém rozbije a jak se chová u této meze. Zaměřte se na kritickou cestu a chvost (p95/p99), protože ve velkém měřítku chvostové latence dominují uživatelské zkušenosti. Nejprve optimalizujte největší úzké hrdlo, změřte znovu a přestaňte, když splníte rozpočet. Přílišná optimalizace už dostatečného kódu je plýtvané úsilí.

### Zabudujte vzory odolnosti a ověřujte je chaos engineeringem

Uplatněte vzory odolnosti z distribuovaných systémů: časové limity, omezená opakování s odstupňováním, [jističe](https://en.wikipedia.org/wiki/Circuit_breaker_design_pattern) (které selžou rychle, když je závislost nezdravá) a přepážky (které izolují fondy zdrojů, aby jedno selhání nemohlo vyčerpat zbytek), plus **ladné zhoršení** (pod stresem odhoďte nebo zjednodušte nepodstatné funkce: vypněte doporučení, poskytujte cachovaný obsah, zařaďte neurgentní práci do fronty) a **odhazování zátěže** (odmítejte nebo omezujte nadbytečné požadavky, abyste ochránili jádro místo úplného zhroucení). Redundancí na každé vrstvě odstraňte jediné body selhání. Pak odolnost **ověřte** chaos engineeringem. Záměrně vstřikujte selhání (zabijte instance, přidejte latenci, přerušte závislost, shoďte zónu) v řízených experimentech, počínaje testem a dozráváním k produkčním herním dnům, abyste prokázali, že se systém chová, jak byl navržen. Odolnost, která nikdy nebyla testována, je jen hypotéza.

### Plánujte víceregionální provoz, obnovu po havárii a kontinuitu podnikání

Cíle obnovy rozhodněte výslovně: **RTO** (Recovery Time Objective, jak dlouho můžete být mimo provoz) a **RPO** (Recovery Point Objective, kolik dat si můžete dovolit ztratit). Jsou to obchodní rozhodnutí s přímými nákladovými důsledky a řídí architekturu. Možnosti se liší cenou a rychlostí: zálohování a obnova (nejlevnější, nejpomalejší), pilot light, warm standby a active-active víceregionální provoz (nejdražší, téměř nulové RTO/RPO). Vyberte úroveň, kterou kritičnost každého systému opodstatňuje. Ne všechno potřebuje active-active. Replikujte data mezi regiony v souladu se zvoleným RPO, automatizujte přepnutí a především **pravidelně přepnutí testujte**. Netestovaná obnova po havárii spolehlivě selže, když je konečně potřeba. To vše zabalte do **plánu kontinuity podnikání** pokrývajícího lidi, komunikaci a ruční záložní postupy, nejen technologii.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody |
|---|---|---|
| Vertikální škálování | Jednoduché, bez změny kódu, malé počáteční úsilí | Tvrdý strop, drahé nahoře, jediný bod selhání |
| Horizontální škálování | Téměř neomezená škála, zlepšuje dostupnost | Vyžaduje bezstavovost, vyvažování zátěže, víc provozu |
| Automatické škálování | Sladí náklady s poptávkou, zvládá proměnlivou zátěž | Reaguje se zpožděním; studené starty; při špatném ladění oscilace |
| Active-active víceregionální | Téměř nulové RTO/RPO, přežije ztrátu regionu | Nejvyšší cena a složitost, těžká konzistence dat |
| Obnova ze zálohy | Nejlevnější, nejjednodušší | Dlouhé RTO, větší okno ztráty dat |

Základním kompromisem je náklad versus jistota. Každý přírůstek rezervy škálovatelnosti, výkonu a schopnosti obnovy stojí peníze a složitost a výnosy jsou nelineární. Přechod z dostupnosti 99,9 % na 99,99 %, nebo z hodinového RTO na sekundy, může náklady znásobit. Disciplínou je dimenzovat každou investici podle skutečné kritičnosti systému a tolerance byznysu k výpadku a ztrátě dat, ne reflexivně inženýrovat vše na nejvyšší úroveň. Platební systém obrácený k občanům si zaslouží redundanci active-active; interní reportovací nástroj ne.

## Otázky k diskusi s týmem

1. **Když se stal váš poslední vážný incident, která ze tří (výkon, škálovatelnost, odolnost) skutečně selhala, a opravili jste tu správnou?** Kapitola je záměrně odděluje: systém může být rychlý, ale zhroutit se pod zátěží, škálovat, ale spadnout, když umře jedna komponenta, nebo přežít selhání, ale být pomalý. Týmy často špatně diagnostikují, přidávají kapacitu k problému odolnosti nebo otužují systém, který byl pro špičku prostě poddimenzovaný. Projděte poslední dva vážné incidenty a pojmenujte, která kvalita se rozbila a co reakce skutečně zlepšila. Rozlišení mění opravu: bezstavovost a sharding pro škálu, redundance a jističe pro odolnost, profilování a rozpočty pro výkon. Správná kategorie je rozdíl mezi utrácením za lék a utrácením za symptom.

2. **Shodí výkonnostní regrese vaši pipeline, nebo dorazí k uživatelům dřív, než si jich někdo všimne?** Výkonnostní rozpočet (p95 latence, doba do interaktivity stránky, cena na transakci) chrání uživatele, jen když se vynucuje automaticky, takže změna, která jej poruší, shodí sestavení místo dodání. U velkého týmu s mnoha přispěvateli se latence plíží tisícem drobných commitů a bez brány chvost pomalu hnije, dokud jej neodhalí spuštění. Přineste své současné rozpočty a zkontrolujte, zda jsou zapojené do CI a monitoringu a zda míří na p95 a p99, ne na průměry, protože chvost je to, co uživatelé ve velkém měřítku pociťují. Kde rozpočet neexistuje, je jeho stanovení prvním krokem. Vynucování je to, co mění dobrý úmysl ve vlastnost, která přežije růst týmu.

3. **Co se pod stresem odhodí první, a navrhli jste to pořadí, nebo je objevíte ve výpadku?** Ladné zhoršení a odhazování zátěže znamenají, že systém vzdá nepodstatnou práci, aby ochránil jádro, ale jen pokud jste předem rozhodli, co je podstatné. U služby obrácené k občanům bývá toto pořadí často rozhodnutím politiky: podání daňového přiznání musí přežít, i když stavové přehledy a historická vyhledávání zhasnou. Pokud nikdo nevybral, systém odhodí, co selže jako první, a to může být právě ta věc, kterou uživatelé potřebují nejvíc. Vypište své funkce v pořadí priority a potvrďte, že architektura dokáže odhodit ty s nízkou prioritou (cachované odpovědi, vypnutá doporučení, neurgentní práce ve frontě), aniž by s nimi vzala kritickou cestu. Pak to vyzkoušejte pod skutečnou zátěží, protože netestované zhoršení je jen naděje.

4. **Jaké jsou RTO a RPO vašeho nejkritičtějšího systému, kdo ta čísla skutečně zvolil a kdy jste naposledy prokázali, že je dokážete splnit?** Recovery Time Objective (jak dlouho můžete být mimo provoz) a Recovery Point Objective (kolik dat si můžete dovolit ztratit) jsou obchodní rozhodnutí s přímými nákladovými důsledky, a přesto je u velkého týmu často vymyslí ten, kdo psal runbook, místo aby je vlastnili lidé odpovědní za službu. Konkurujícím tahem je náklad proti jistotě: zkrácení RTO z hodiny na sekundy nebo RPO z minut na nulu může znásobit účet za infrastrukturu, takže správné číslo je to, které byznys skutečně zaplatí, ne to nejpůsobivější. Přineste zdokumentované cíle, datum posledního skutečného testu přepnutí a změřený čas a ztrátu dat, které test vykázal, protože netestovaný cíl je přání. V podnikovém a státním prostředí mohou tato čísla stanovit zákon, smlouva nebo SLA, proto pojmenujte, kdo je schvaluje a zda poslední zkouška závazek splnila, nebo jej tiše minula.

5. **U své největší předvídatelné špičky: spoléháte, že automatické škálování zareaguje v daný okamžik, nebo jste zátěž prognózovali, předem zřídili kapacitu a zátěžově otestovali na tento cíl?** Automatické škálování reaguje se zpožděním a studené starty přidávají latenci přesně tehdy, kdy si ji můžete dovolit nejméně, takže známá skoková změna (termín podání, registrační okno, prodejní akce) je právě případem, kdy reaktivní škálování selhává a záměrné plánování kapacity vítězí. Napětím jsou náklady: zahřátí kapacity pro špičku znamená platit za rezervu, která většinu roku leží ladem, a pokušením je doufat, že automatické škálování to pokryje zadarmo. Přineste loňská čísla špičky, letošní prognózu s růstem a výsledky zátěžového testu spuštěného na násobek této prognózy, ne na dnešní průměrný provoz. U státní nebo podnikové služby čelící zákonem načasované špičce přidejte důsledek chyby, protože portál dávek nebo daňový systém, který se zhroutí první den, se stane veřejným vyšetřováním, ne jen pomalým odpolednem.

6. **Selhali jste někdy záměrně komponentu v produkci a odpovídá skutečně úroveň redundance každého systému jeho kritičnosti a ceně?** Odolnost, která nikdy nebyla testována, je hypotéza a úrovně, které si můžete koupit, sahají od levného zálohování a obnovy přes warm standby po drahé active-active víceregionální provozy, takže disciplínou je utrácet jistotu tam, kde je opodstatněná, místo abyste zlatili vše, nebo nechránili nic. Konkurujícími úvahami jsou dosah dopadu a rozpočet: experimenty chaosu musí mít zábradlí a vypínač a active-active pro interní reportovací nástroj je plýtvání, zatímco jen záloha pro platební platformu je nedbalost. Přineste inventář svých jediných bodů selhání, úroveň redundance každého kritického systému a důkaz o posledním řízeném vstříknutí selhání a o tom, co odhalilo. V podnikových a státních portfoliích namapujte každou úroveň na zdokumentované hodnocení kritičnosti, aby auditor viděl, že peníze sledují riziko, a aby nikdo nemusel výdaj poprvé obhajovat během výpadku.

## Pohled podle sektoru

**Startup.** Nedokážete předvídat, zda spuštění přinese padesát registrací, nebo padesát tisíc, proto škálu kupujte, ne stavte: provozujte bezstavové služby za spravovaným vyvažovačem zátěže a nechte platformu automaticky škálovat podle četnosti požadavků. Nastavte jeden skromný výkonnostní rozpočet a vyberte spravovaná datová úložiště, aby špička nevynutila přestavbu architektury ve dvě ráno. Víceregionální obnovu po havárii a programy chaosu zatím přeskočte; udržujte otestované zálohy a vzácnou pozornost inženýrů věnujte produktu, ne redundanci, kterou váš provoz zatím neopodstatňuje.

**Malá firma.** Bez specialisty na spolehlivost a s napjatým rozpočtem se volba koupit, nebo postavit prudce naklání ke koupi: spravovaná platforma nebo serverless stack činí škálování a přepnutí prací poskytovatele a jediný dobře provozovaný region obvykle stačí. Odolnost zarámujte jako malý počet konkrétních slibů, které dokážete splnit, například noční zálohu, ze které jste skutečně jednou obnovili, a realistické okno obnovy, které jste sdělili zákazníkům. Neplaťte za active-active ani za průběžné zátěžové testy, pro které nemáte ani provoz, ani lidi.

**Podnik.** Problémem je konzistence napříč mnoha týmy: standardizujte výkonnostní rozpočty vynucované v CI, sdílenou knihovnu vzorů odolnosti (časové limity, jističe, přepážky) a zdokumentovanou úroveň redundance pro každý systém vázanou na jeho kritičnost. Active-active víceregionální provoz si vyhraďte pro služby nejvyšší úrovně, provozujte program chaos engineeringu se zábradlím a produkčními herními dny a s plánováním kapacity pro známé špičky zacházejte jako s plánovanou disciplínou, ne dodatečným nápadem. RTO a RPO řiďte centrálně, aby každý kritický systém měl vlastněné a otestované cíle, které auditor dokáže ověřit.

**Státní správa.** Zátěž bývá zákonem načasovaná a závazky dostupnosti jsou dané zákonem, takže plánování kapacity nemůže spoléhat na to, že automatické škálování zareaguje v daný okamžik: prognózujte špičku termínu, předem zřiďte kapacitu a zátěžově testujte výrazně nad prognózu. Zadávací dokumentace by měla stanovit RTO, RPO a plán nacvičených přepnutí jako smluvní požadavky, ne sliby dodavatele, a měla by se u kritických služeb vyhnout uzamčení na jediný region. Předem rozhodněte, která cesta je právně podstatná (podání přiznání, žádost o dávku), aby zhoršení nejprve odhodilo stavové přehledy a vyhledávání, a buďte k veřejnosti transparentní o výpadcích a obnově, místo abyste doufali, že si nikdo nevšimne.

## Příklady

**Startup.** Malý startup spouštějící se na Product Hunt nedokáže předvídat, zda dostane padesát registrací, nebo padesát tisíc, proto drží své služby bezstavové za spravovaným vyvažovačem zátěže a nechá platformu automaticky škálovat podle četnosti požadavků. Nastaví jeden skromný výkonnostní rozpočet (stránky odpovídají do 300 ms v 95. percentilu) a vybere spravovanou databázi, aby špička provozu nevynutila přestavbu ve dvě ráno. Když nápor v den spuštění skutečně dorazí, web se trochu zpomalí, místo aby spadl, a tým stráví den rozhovory s novými uživateli, ne bojem s výpadkem.

**Podnik.** Firma provozující streamovaná média provozuje bezstavové služby ve více regionech za globálním vyvažováním zátěže a automaticky škáluje podle četnosti požadavků, aby sledovala denní vlnu hlavního vysílacího času. Výkonnostní rozpočty hradlují každé vydání podle latence startu na p99. Při regionálním selhání se provoz automaticky přesouvá do zdravých regionů a nepodstatné funkce (personalizované obrázky, obnovování doporučení) se zhoršují jako první, aby se ochránilo přehrávání. Firma v produkci provozuje průběžné experimenty chaosu, rutinně ukončuje instance a vstřikuje latenci, takže skutečná selhání jsou od cvičení nerozlišitelná a nezpůsobí výpadek viditelný zákazníkům.

**Státní správa.** Daňový úřad ví, že jeho systém podávání čelí každý rok masivní, zákonem pevně dané špičce termínu. Místo spoléhání na to, že automatické škálování zareaguje v daný okamžik, prognózuje špičku z předchozích let, týdny předem zřizuje kapacitu a zátěžově testuje na 150 % prognózy. Architektura je bezstavová za vyvažovači zátěže s druhým regionem v režimu warm standby. RTO a RPO stanoví politika (nejvýše 15 minut výpadku a téměř nulová ztráta dat u podaných přiznání) a přepnutí se čtvrtletně nacvičuje. Pod extrémní zátěží se nejprve odhazují nekritické funkce (stavové přehledy, historická vyhledávání), aby podání přiznání, právně podstatná cesta, zůstalo dostupné.

## Obchodní zdůvodnění: motivace, ROI a TCO

Škálovatelnost, výkon a odolnost jsou klasické případy, kdy cena selhání nesmírně převyšuje cenu prevence. Jenže prevence je vidět v rozpočtu a selhání je jen potenciální, proto jsou chronicky podfinancované až do první katastrofy. Náklady na přijetí jsou skutečné: redundantní infrastruktura, víceregionální kapacita, nástroje pro zátěžové testy a chaos a čas inženýrů na vybudování bezstavovosti a vzorů odolnosti. Náklady na *neinvestování* jsou výpadek na veřejnosti během špičkové poptávky: ušlé tržby za každou minutu v obchodě, zmeškané zákonné povinnosti a veřejné vyšetřování ve státní správě, pokuty ze [smlouvy o úrovni služeb](https://en.wikipedia.org/wiki/Service-level_agreement) (SLA) a trvalé poškození reputace.

Argument pro vedení stavte na číslech, kterým byznys už rozumí. Odhadněte cenu jedné hodiny výpadku ve špičce (ztracené transakce, pokuty, náprava, reputace) a porovnejte ji s ročními náklady na redundanci a testování, které ji zabrání. U kritických systémů je prevence téměř vždy zlomkem jediného velkého incidentu. Svažte RTO a RPO s konkrétními penězi: kolik tržeb nebo transakcí za hodinu výpadku a kolik ztráty dat je právně či obchodně tolerovatelné. Výkon prezentujte jako páku tržeb a spokojenosti, protože rychlejší systémy lépe konvertují a stojí méně na transakci, a odolnost jako pojistku, jejíž pojistné je malé vzhledem ke kryté ztrátě. Nejsilnější argument je, že tyto kvality se levně navrhují dovnitř a zničujícím způsobem doplňují po výpadku, který si to vynutí.

## Antivzory a úskalí

- **Lepivé relace a stav v instanci.** Ukládání stavu relace na serveru, což brání volnému horizontálnímu škálování a bezpečné výměně instancí.
- **Automatické škálování jako plánování kapacity.** Předpoklad, že automatické škálování pohltí známou skokovou špičku, na kterou je příliš pomalé.
- **Provoz na doraz bez rezervy.** Provoz blízko 100 % využití, takže nezbývá nic na pohlcení špiček nebo selhání.
- **Optimalizace bez profilování.** Ladění kódu, který není úzkým hrdlem, zatímco skutečné zůstává netknuté.
- **Ignorování chvostu.** Hlášení průměrné latence, zatímco uživatelé na p99 trpí; průměry ve velkém měřítku skrývají bolest.
- **Netestovaná obnova po havárii.** Plán DR a zálohy, které nikdy nebyly vyzkoušeny a selžou, až budou potřeba.
- **Jediné body selhání.** Jeden vyvažovač, jeden primár databáze, jeden region: neredundantní komponenta, která položí vše.
- **Chaos engineering bez zábradlí.** Vstřikování selhání bez řízení dosahu dopadu a bez vypínače, čímž vznikne právě ten výpadek, kterému jste chtěli zabránit.

## Model zralosti

- **Úroveň 1: Zahájení.** Ad hoc a reaktivní. Jediná instance nebo vertikální škálování se stavem drženým na serveru. Žádné zátěžové testy, žádné výkonnostní rozpočty a žádná obnova po havárii kromě občasných záloh, z nichž nikdo neobnovil. Selhání jakékoli komponenty způsobí úplný výpadek a problémy se škálou se objevují v produkci.
- **Úroveň 2: Rozvoj.** Objevují se základní postupy, ale tým od týmu se liší. Některé služby jsou horizontálně škálované a bezstavové za vyvažovačem, u několika je základní automatické škálování. Zátěžové testy se dělají před velkými spuštěními, ne rutinně, a zálohy existují, zatímco obnova po havárii je zdokumentovaná, ale zřídka zkoušená. Co jeden tým dělá dobře, jiný ještě nezačal.
- **Úroveň 3: Standardizace.** Postupy jsou zdokumentované a vynucované napříč organizací. Kapacita se plánuje pro známé špičky s rezervou, výkonnostní rozpočty se vynucují v CI, takže regrese shodí sestavení, a vzory odolnosti (časové limity, omezená opakování, jističe, přepážky) spolu s ladným zhoršením jsou výchozím stavem. RTO a RPO jsou definovány pro každý systém, úrovně redundance přiděleny podle kritičnosti a přepnutí při obnově po havárii se napříč týmy pravidelně testuje.
- **Úroveň 4: Řízení.** Kvality se měří a řídí proti základním hodnotám. Týmy sledují latenci p95 a p99, chybové rozpočty a využití a rezervu vůči prognóze a na porušení upozorňují, místo aby je objevili při spuštění. Změřené doby přepnutí se porovnávají s cílovými RTO a RPO, prahy zhoršení a odhazování zátěže se ověřují metrikami a rozhodnutí o vydání a kapacitě jít, nebo nejít řídí data. Kde se čísla odchylují od základu, mezera je viditelná a vlastněná, ne skrytá za průměry.
- **Úroveň 5: Orchestrace.** Škálovatelnost, výkon a odolnost se průběžně zlepšují a integrují napříč organizací. Active-active víceregionální provoz se používá všude, kde to kritičnost opodstatňuje, chaos engineering běží průběžně včetně produkčních herních dnů a prognóza kapacity se přímo vrací do plánování a zadávání zakázek. Odolnost se průběžně ověřuje, cíle obnovy se soustavně plní a prokazují a architektura se přizpůsobuje, jak se mění vzory zátěže a obraz rizik, v návaznosti na kontinuitu podnikání a plánování rizik.

## Náměty k diskusi

1. Které z vašich služeb stále drží stav na instanci a co brání jejich převedení na bezstavové?
2. Jaké jsou RTO a RPO vašeho nejkritičtějšího systému, kdo je stanovil a kdy jste naposledy prokázali, že je dokážete splnit?
3. Chrání vás automatické škálování skutečně proti vaší největší známé špičce, nebo na něj spoléháte v něčem, co neumí?
4. Kde je váš zbývající jediný bod selhání a jaký je plán jej odstranit?
5. Měříte a rozpočtujete latenci p99, nebo se schováváte za průměry?
6. Selhali jste někdy záměrně komponentu v produkci? Pokud ne, jak víte, že vaše odolnost funguje?

## Hlavní poznatky

- Rozlišujte výkon, škálovatelnost a odolnost; velký systém potřebuje všechny tři, navržené od začátku.
- Horizontální škálování a bezstavové služby jsou základem škály, dostupnosti a bezpečného nasazování.
- Kombinujte automatické škálování se skutečným plánováním kapacity a rezervou pro předvídatelné, pro byznys kritické špičky.
- Řiďte výkon profilováním a zátěžovými testy proti výslovným rozpočtům se zaměřením na kritickou cestu a chvost.
- Budujte odolnost časovými limity, jističi, přepážkami, ladným zhoršením a redundancí a pak ji ověřujte chaos engineeringem.
- Stanovte RTO a RPO jako obchodní rozhodnutí, inženýrujte obnovu po havárii podle kritičnosti každého systému a přepnutí pravidelně testujte.

## Reference a další četba

- Martin Kleppmann, *Designing Data-Intensive Applications*
- Michael Nygard, *Release It!: Design and Deploy Production-Ready Software*
- Betsy Beyer et al. (Google), *Site Reliability Engineering* and *The Site Reliability Workbook*
- Casey Rosenthal and Nora Jones, *Chaos Engineering*
- Brendan Gregg, *Systems Performance: Enterprise and the Cloud*
- John Allspaw, *The Art of Capacity Planning*
- Ilya Grigorik, *High Performance Browser Networking*
- Nassim Nicholas Taleb, *Antifragile*
