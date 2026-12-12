# 9.2 Observabilita a telemetrie

## Přehled a motivace

[Telemetrie](https://en.wikipedia.org/wiki/Telemetry) jsou data, která systém vydává o vlastním chování: metriky, logy, stopy a události sbírané z běžícího softwaru. Monitorování z této telemetrie odpovídá na otázky, na které jste se už uměli zeptat. Je disk plný? Je míra chyb nad prahem? Běží služba? [Observabilita](https://en.wikipedia.org/wiki/Observability_(software)) je širší. Je to schopnost klást nové otázky o vnitřním stavu systému zvenčí, bez dodávání nového kódu, takže můžete porozumět chování, které jste nikdy nepředvídali. Jak systémy rostou do distribuovaných, [mikroslužbových](https://en.wikipedia.org/wiki/Microservices) a [událostmi řízených architektur](https://en.wikipedia.org/wiki/Event-driven_architecture), nejvíc bolí selhání, která nikdo neviděl přicházet, a observabilita je to, co vám dovoluje je ladit. Monitorování vám řekne, že je něco špatně. Observabilita vám pomáhá zjistit proč.

U velkých týmů je toto rozlišení rozhodující. Monolitu jste mohli porozumět čtením logů na jednom stroji. Moderní platforma zahrnuje stovky služeb, mnoho týmů, více regionů a závislosti na třetích stranách, kde se jediný požadavek uživatele může dotknout desítek komponent. Celý systém nedrží v hlavě žádný jednotlivec. Sdílená kvalitní telemetrie se stává pojivovou tkání, která umožňuje kterémukoli inženýrovi sledovat požadavek přes hranice, seřadit příznaky napříč službami a uvažovat o systému, který nikdo nevlastní celý. Bez ní se incidenty vlečou, mezi týmy létá obviňování a kořenové příčiny zůstávají skryté.

Podnikové a státní systémy zvyšují sázky souladem, auditovatelností a veřejnou odpovědností. Regulátoři mohou vyžadovat doklady, kdo k čemu a kdy přistoupil. Bezpečnostní týmy potřebují telemetrii k odhalování průniků. Služby pro občany musejí doložit, že plní zveřejněné výkonnostní závazky. Dobrá observabilita slouží všemu najednou: je inženýrským nástrojem, bezpečnostní kontrolou i mechanismem odpovědnosti v jednom. Standardizace na otevřené instrumentaci se vyhýbá uzamčení u proprietárních agentů jediného dodavatele, na čemž nesmírně záleží, když systémy musejí vydržet desetiletí a přežít zadávací cykly.

*Viz také:* kapitolu 9.1 (site reliability engineering a SLO), kapitolu 9.3 (řízení incidentů) a kapitolu 3.3 (distribuované systémy).

## Klíčové zásady

- **Instrumentujte pro neznámé otázky.** Navrhujte telemetrii tak, abyste mohli zkoumat nová selhání, ne jen ta předpovězená.
- **Tři pilíře, jeden příběh.** Metriky, logy a stopy jsou doplňkové pohledy; jejich hodnota se násobí, když jsou provázané, ne oddělené do sil.
- **Strukturujte všechno.** Strukturovaná, strojově čitelná telemetrie s jednotnými poli poráží volný text, který přečtou jen lidé.
- **Provazujte sdílenými identifikátory.** ID stopy a požadavku šířené všude vám umožní sešít jednu událost napříč službami.
- **Upozorňujte na příznaky, ne na příčiny.** Lidi probouzejte jen kvůli problémům viditelným uživateli; podkladovou příčinu nechte vyplout přes dashboardy a vyšetřování.
- **Každé probuzení musí být akční.** Upozornění, které nevyžaduje lidský zásah, je šum, který nahlodává důvěru a působí únavu.
- **Vysoká kardinalita je vlastnost.** Možnost krájet podle uživatele, požadavku, regionu a verze je to, co umožňuje ladit v produkci.
- **Vlastněte svou instrumentaci.** Standardizujte na otevřené, dodavatelsky neutrální telemetrii, abyste ovládali svá data a mohli měnit backendy.

## Doporučení

### Stavte na třech pilířích a dál

**Metriky** jsou číselné časové řady, levné na uložení a ideální pro dashboardy, trendy a prahy upozornění. **Logy** jsou diskrétní časově orazítkované záznamy událostí, bohaté na detail a nezbytné pro forenzní vyšetřování. **[Stopy](https://en.wikipedia.org/wiki/Tracing_(software))** sledují jediný požadavek, jak prochází službami, a ukazují latenci a závislosti napříč distribuovaným grafem volání. Vedle nich zvažte **události** (významné změny stavu, například nasazení), **profily** (kde kód utrácí CPU a paměť) a **[monitorování skutečných uživatelů](https://en.wikipedia.org/wiki/Real_user_monitoring)** (skutečného klientského zážitku). Žádný pilíř sám nestačí. Cílem je mezi nimi při vyšetřování plynule přecházet.

### Standardizujte na OpenTelemetry a strukturované logování

Přijměte [OpenTelemetry](https://en.wikipedia.org/wiki/OpenTelemetry) jako dodavatelsky neutrální standard pro generování a sběr metrik, logů a stop. Odděluje instrumentaci od analytického backendu, takže můžete měnit dodavatele bez opětovné instrumentace stovek služeb. Tato vlastnost je kritická pro dlouhověké podnikové a státní systémy. Logy vydávejte jako strukturované záznamy (například JSON) s jednotnými názvy polí pro časové razítko, závažnost, službu a identifikátory. ID stopy nebo korelace šiřte od okraje přes každé následné volání a zahrňte ho do každého řádku logu a exempláře metriky, aby se tři pilíře propojily automaticky.

### Navrhujte upozorňování na akčnost a málo šumu

Vaše filozofie upozorňování rozhoduje, zda je pohotovost udržitelná. Upozorňujte hlavně na příznaky, které uživatelé pociťují, vyjádřené jako rychlost spalování SLO ([cíle úrovně služby](https://en.wikipedia.org/wiki/Service-level_objective)). Lidi probouzejte, když rozpočet chyb (povolený odstup od tohoto cíle) spotřebováváte tak rychle, že ho porušíte, pomocí upozornění na rychlost spalování s více okny, která vyvažují rychlé odhalení a falešné poplachy. Buzení si vyhraďte pro problémy vyžadující okamžitý lidský zásah a vše ostatní směrujte do tiketů nebo dashboardů. Bez milosti prořezávejte upozornění, která se spouštějí bez nutnosti zásahu, protože únava z upozornění je hlavní příčinou zmeškaných skutečných incidentů a vyhoření v pohotovosti. Každé upozornění by mělo odkazovat na runbook.

### Zdraví modelujte pomocí dashboardů a sledování SLO

Dashboardy stavte kolem jasného modelu zdraví, ne jako stěnu všech metrik, které máte. Dobrým výchozím rámcem jsou „čtyři zlaté signály“: latence, provoz, chyby a nasycení. Vytvořte dashboardy na úrovni služby, které na první pohled ukazují stav SLO a zbývající rozpočet chyb, a k tomu dashboardy vyšší úrovně, které modelují celkové zdraví systému a cest uživatelů. Kurátorujte je záměrně, protože dashboardy, které ukazují všechno, nesdělují nic. Držte je blízko upozornění a runbooků, aby řešitelé rychle přešli od signálu ke kontextu a k akci.

### Umožněte ladění v produkci s vysokou kardinalitou

Nejtěžší produkční problémy zasahují úzký řez: jednoho zákazníka, jeden region, jednu verzi API, jeden typ zařízení. K jejich vyšetření potřebujete telemetrii s **vysokou kardinalitou**, tedy schopnost seskupovat a filtrovat podle polí s mnoha různými hodnotami, například ID uživatele nebo ID požadavku. Široké, bohatě atributované události, které nesou mnoho dimenzí na záznam, vám dovolují klást dodatečně libovolné otázky. Zachovávejte dost kardinality a věrnosti vzorkování k izolaci odlehlých hodnot a upřednostňujte stopy s odkazy na exempláře, aby vás špička metriky dovedla rovnou k reprezentativním pomalým požadavkům.

### Řiďte náklady, uchovávání a vzorkování

Objem telemetrie roste se systémem a může se stát velkým výdajem. Stanovte politiky uchovávání podle tříd dat: data s vysokým rozlišením držte krátce a agregáty déle. Uplatňujte inteligentní vzorkování stop zkreslené k zachování chyb a pomalých požadavků, abyste udrželi zajímavý konec rozdělení, aniž byste platili za každý rutinní úspěch. Pravidelně přezkoumávejte útratu za telemetrii, protože neřízené náklady observability mohou soupeřit s infrastrukturou, kterou pozorují.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| Události s vysokou kardinalitou | Silné ladění, zeptáte se na cokoli | Vyšší náklady na uložení a dotazy |
| Agresivní vzorkování | Nižší náklady, méně šumu | Může minout vzácné události |
| Upozorňování podle příznaků | Méně probuzení a akční | K dobré funkci potřebuje dobrá SLO |
| Standard OpenTelemetry | Dodavatelsky neutrální, přenositelný | Úsilí migrace, dozrávající nástroje |
| Dlouhé uchovávání logů | Lepší forenzika a audit | Náklady úložiště, expozice soukromí |

Rozhodnutí o observabilitě se sbíhají v napětí mezi věrností a náklady. Zachytit vše v plném rozlišení vám dá dokonalý zpětný pohled, ale ve velkém je to neúnosně drahé. Řežete-li agresivně, ušetříte peníze, ale můžete zahodit právě ten záznam, který by vysvětlil výpadek. Vzorkováním a vrstvami uchovávání po této hraně zralé týmy chodí, zachovávají chyby a odlehlé hodnoty a ředí rutinní data. Kompromis upozorňování je mezi citlivostí a šumem: příliš mnoho upozornění působí únavu a zmeškané incidenty, příliš málo nechá problémy hnisat. Upozorňování řízené SLO a založené na příznacích toho mnoho řeší, ale jen když máte smysluplná SLO.

## Otázky k diskusi s týmem

1. **Jaký je váš plán přesunu starších služeb na OpenTelemetry a jak se vyhnete placení dvou instrumentačních stacků během přechodu?** Dodavatelsky neutrální instrumentace je vlastnost, která vám dovoluje měnit backendy bez opětovné instrumentace stovek služeb, a nejvíc na ní záleží u dlouhověkých podnikových a státních systémů, které přežijí každou jednotlivou dodavatelskou smlouvu. Migrace je místo, kde dobré úmysly váznou: napůl instrumentované krajiny nechávají mezery přesně tam, kde požadavek přechází z nové služby do staré, a přetrhávají stopu od začátku do konce. Do diskuse přineste inventář: které služby vydávají data proprietárních agentů, které OpenTelemetry a kde se na hranici ztrácí kontext stopy. Rozhodněte pořadí, které sleduje skutečné cesty požadavků, ne organizační schémata, a rozpočtujte okno, kdy běží oba kolektory. Odpověď rozhoduje, zda svou telemetrii skutečně vlastníte, nebo zůstáváte uzamčeni u agentů jednoho dodavatele.

2. **Kdy jste naposled auditovali každé upozornění na akčnost a kolik probuzení minulý měsíc nevyžadovalo lidský zásah?** Únava z upozornění je hlavní příčinou zmeškaných skutečných incidentů a vyhoření v pohotovosti, takže probuzení bez potřeby akce není neškodný šum, ale aktivně nahlodává reakci, na níž závisíte. Přineste doklady: stáhněte probuzení za minulý měsíc, u každého označte, zda na něj bylo reagováno, nebo bylo ignorováno, a spočítejte, kolik odpovídalo runbooku. U velkého týmu s mnoha službami hlučná upozornění jednoho týmu otupují sdílenou pohotovost pro všechny. Stanovte standard, že každé probuzení odkazuje na runbook a váže se na rychlost spalování SLO, a zbytek bez milosti smažte. Výsledek tohoto auditu by měl přímo snížit objem vašich probuzení a ukázat vám, které služby nemají za upozorněními žádné smysluplné SLO.

3. **Jaká je vaše strategie vzorkování stop a jak si jste jisti, že zachovává chyby a pomalý konec rozdělení?** Objem telemetrie roste se systémem a neřízené náklady observability mohou soupeřit s infrastrukturou, kterou pozoruje, takže vzorkovat budete, a otázkou je, zda inteligentně. Ořezání kardinality nebo slepé vzorkování odstraní právě záznamy potřebné k ladění úzkých problémů, které zasahují jednoho zákazníka, jeden region nebo jednu verzi API. Přineste současné vrstvy uchovávání a pravidla vzorkování: zkreslujete je k zachování chyb a pomalých požadavků a používáte stopy s odkazy na exempláře, aby špička metriky vedla k reprezentativnímu pomalému požadavku? U auditovaných systémů vázaných soukromím srovnejte uchovávání s pravidly minimalizace dat, abyste k ladění nehromadili osobní údaje. Odpověď určuje, kde utratíte rozpočet na telemetrii a zda bude váš příští těžký výpadek vysvětlitelný, nebo záhadou.

4. **Která z vašich SLO jsou skutečné závazky cest uživatelů a která jsou zástupné metriky, kterým mimo vlastnický tým nikdo nevěří?** Upozorňování podle příznaků funguje jen tehdy, když se příznaky mapují na to, co uživatelé skutečně pociťují, takže upozornění napojené na práh CPU nebo vymyšlený cíl dostupnosti budí lidi kvůli problémům, které nemusejí nic znamenat, a mlčí u těch, které znamenají. U velké organizace jsou SLO také smlouvou, která dovoluje nezávislým týmům sdílet rozpis pohotovosti, aniž by při každém incidentu znovu přetřásaly závažnost. Přineste současný katalog SLO, cestu uživatele, kterou má každý cíl chránit, a porušení za poslední čtvrtletí s tím, zda si zákazníci skutečně stěžovali. V podnikovém a státním prostředí navažte nejviditelnější SLO na zveřejněné výkonnostní závazky, k nimž je služba vázána, aby tentýž signál rychlosti spalování, který budí inženýra, byl i dokladem, který ukážete regulátorovi nebo dozorovému orgánu. Diskuse by měla zástupné metriky vyřadit a zanechat vám krátký seznam cílů, které by i neinženýr poznal jako sliby uživatelům.

5. **Kdo vlastní správu dat telemetrie a umíte doložit, že osobní údaje se redigují dřív, než dopadnou do backendu observability?** Události s vysokou kardinalitou a dlouhé uchovávání logů jsou právě vlastnosti, které umožňují ladění, a právě ty, které mění úložiště observability v neřízenou kopii osobních údajů vašich uživatelů. Protilehlý tah je skutečný: inženýři chtějí bohatší atributy a delší uchovávání, zatímco ochrana soukromí a právní útvar chtějí minimalizaci dat a krátké životnosti. Přineste mapu toků dat ukazující, která pole nesou osobní nebo citlivé údaje, kde v pipeline probíhá redakce nebo tokenizace a jaké jsou vrstvy uchovávání pro jednotlivé třídy dat. U regulovaných a veřejných systémů jmenujte odpovědného vlastníka, namapujte uchovávání na zákonný základ a pravidla minimalizace dat, podle nichž fungujete, a buďte připraveni ukázat auditorovi, že přístup k samotné telemetrii se zaznamenává a řídí. Odpověď rozhoduje, zda je vaše observability platforma aktivem, nebo trvalým únikem, který čeká na odhalení.

6. **Když incident překříží služby několika týmů, dovolí vám telemetrie, aby jediný řešitel sledoval požadavek od začátku do konce, nebo se stopa přetrhne na každé hranici vlastnictví?** Celý slib provázané telemetrie se šířenými ID je, že jeden inženýr může uvažovat o systému, který nikdo nevlastní celý, a tento slib se zhroutí přesně na hranici, kde se ztrácí kontext stopy nebo kde dva týmy používají neslučitelné identifikátory a nástroje. Zvažte tah k autonomii týmů ve volbě observability nástrojů proti sdílené ceně roztříštěné krajiny, kde je každé předání při výpadku slepou uličkou. Přineste časovou osu nedávného mezitýmového incidentu a označte, kde řešitel ztratil nit, a k tomu inventář, které služby šíří společné korelační ID a které ne. U velkého podniku nebo státní platformy složené z mnoha dodavatelů a dlouhověkých systémů rozhodněte, co centrálně nařídíte, sdílený standard kontextu stopy a společné schéma ID, a co necháte na týmech, protože komponenty, které během desetiletí znovu nakupujete, musejí na tomtéž požadavku stále spolupracovat. Odpověď vám řekne, zda bude váš příští incident s více týmy koordinovaným vyšetřováním, nebo kolem vzájemného ukazování prstem.

## Pohled podle sektoru

**Startup.** S hrstkou služeb a bez volných rukou instrumentujte od prvního dne pomocí OpenTelemetry a dodávejte strukturované JSON logy nesoucí jedno ID požadavku od začátku do konce. Tato malá investice změní „aplikace je pomalá“ ve stopu, kterou můžete číst, a nechá vám volnost později přejít z bezplatné úrovně na placený backend bez opětovné instrumentace. Propracované dashboardy a aparát SLO vynechte, dokud nemáte uživatele, jejichž zážitek lze skutečně měřit.

**Malá firma.** Nemáte specialistu na observabilitu a rozpočet je těsný, proto se opřete o spravovaný backend, kde instrumentace, úložiště a dashboardy přicházejí v balíčku, místo abyste skládali vlastní stack. Rozhodnutí koupit, nebo stavět tu skoro vždy zní koupit; vaši vzácnou pozornost je lepší utratit za dvě tři upozornění zlatých signálů, která řeknou, že služba leží, než za provoz pipeline telemetrie. Stanovte tvrdý limit uchovávání, aby náklady na telemetrii potichu nepředběhly infrastrukturu, kterou hlídá.

**Podnik.** Práce spočívá ve správě napříč mnoha týmy: sdílený standard OpenTelemetry, společné schéma korelačních ID a kurátorované dashboardy SLO, aby jediný řešitel mohl sledovat požadavek přes desítky služeb. Telemetrii řiďte jako nákladové středisko s vrstvami uchovávání a politikou vzorkování, standardizujte upozorňování na rychlost spalování SLO, aby sdílená pohotovost zůstala udržitelná, a hlučná upozornění prořezávejte centrálně, aby únava jednoho týmu neotupovala všechny. Instrumentační vrstvu berte jako dodavatelsky neutrální infrastrukturu, která přežije kteroukoli jednotlivou smlouvu o backendu.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí návrh. Standardizujte na otevřené instrumentaci, aby systém, který má běžet desetiletí, přežil opětovné zadání různým dodavatelům bez toho, že by se stal rukojmím proprietárních agentů, a tuto přenositelnost vyžadujte ve smlouvě. Strukturovanými auditními logy dokládejte, kdo ke kterému záznamu a kdy přistoupil, osobní údaje redigujte nebo tokenizujte dřív, než dorazí do úložiště telemetrie, a uchovávání srovnejte se zákonem o minimalizaci dat. Dashboardy SLO pro služby občanům zveřejňujte, aby tytéž signály, které sledují vaši inženýři, byly viditelným dokladem závazků, k nimž jste vázáni.

## Příklady

**Startup.** Čtyřčlenný startup dodá mobilní backend a stále dostává vágní stížnosti „aplikace je pomalá“, které neumí reprodukovat. Tým přidá OpenTelemetry do svých několika služeb a přejde na strukturované JSON logy s ID požadavku přenášeným z aplikace přes každý skok. Další hlášení o pomalosti se vyřeší během minut: jedna stopa ukáže chybějící databázový index na tabulce objednávek u konkrétního dotazu. Protože zvolili otevřenou instrumentaci včas, později přejdou z bezplatné úrovně na placený backend bez opětovné instrumentace čehokoli.

**Podnik.** Velká e-commerce platforma instrumentuje každou službu pomocí OpenTelemetry a šíří ID stopy z prohlížeče zákazníka přes pokladnu, platbu, sklad a dopravu. Když klesne konverze, pohotovostní inženýr začne od upozornění na rychlost spalování SLO, otevře zlaté signály dashboardu pokladny, v jednom regionu spatří zvýšenou latenci a po exemplární stopě dojde k pomalému volání databáze v jediné službě. Atributy s vysokou kardinalitou ukážou, že problém je omezen na jednu kategorii zboží, což vede k cílené opravě v řádu minut místo hodin.

**Státní správa.** Národní zdravotní služba provozuje platformu záznamů pacientů pod přísnými pravidly auditu a soukromí. Strukturované logy zachycují, kdo ke kterému záznamu a kdy přistoupil, a krmí jak bezpečnostní monitorování, tak hlášení souladu, zatímco osobně identifikovatelná pole se v telemetrii redigují nebo tokenizují. Veřejné dashboardy SLO ukazují dostupnost a latenci objednávání pro občany. Díky standardizaci na otevřené instrumentaci se úřad vyhne proprietárnímu uzamčení u systému, který má běžet desetiletí a během svého života ho budou znovu nakupovat různí dodavatelé.

## Obchodní zdůvodnění: motivace, ROI a TCO

Hlavní návratnost observability je dramatický pokles času potřebného k odhalení a vyřešení incidentů. U služby, kde je výpadek drahý, se snížením střední doby řešení z hodin na minuty nástroje mnohonásobně zaplatí v jediném velkém incidentu. Observabilita také šetří inženýrský čas, který byste jinak utratili hádáním, reprodukcí chyb a hádkami, kdo za to může, a zkracuje smyčku zpětné vazby, díky níž týmy dodávají s jistotou. Bezpečnostní hodnota a hodnota pro soulad je také skutečná: tatáž telemetrie podporuje odhalování průniků a auditní doklady.

Celkové náklady vlastnictví zahrnují úsilí instrumentace, náklady na uložení a dotazování telemetrie a disciplínu kurátorovat signál ze šumu. Tyto náklady jsou viditelné a opakované, což svádí vedení k podinvestování. Cena nepřijetí je vyšší, ale hůř viditelná: prodlužované výpadky, nediagnostikované problémy výkonu, bezpečnostní incidenty zjištěné pozdě nebo nikdy a inženýři vyhořelí z upozornění, s nimiž nemohou nic dělat. Argument postavte na konkrétních datech o incidentech. Ukažte dobu řešení a obchodní dopad nedávných výpadků a promítněte snížení, které by lepší telemetrie přinesla. Vyhrává rámování observability jako pojistky, která zároveň zrychluje dodávání, ne jako čistého nákladového střediska.

## Antivzory a úskalí

- **Upozorňování na všechno.** Buzení kvůli každé anomálii učí řešitele upozornění ignorovat, takže skutečné incidenty proklouznou.
- **Buzení podle příčin.** Upozorňování na vnitřní příčiny místo příznaků u uživatelů zaplavuje pohotovost šumem a míjí nová selhání.
- **Nestrukturované logy.** Volný text, který nejde dotazovat ani provázat, nutí při incidentech k pomalému ručnímu grepování.
- **Tři pilíře v silech.** Metriky, logy a stopy v nepropojených nástrojích bez sdílených ID znemožňují sledovat událost od začátku do konce.
- **Rozbujelé dashboardy.** Stovky nekurátorovaných dashboardů znamenají, že nikdo neví, který ukazuje, zda je systém zdravý.
- **Kolaps kardinality.** Ořezání polí s vysokou kardinalitou kvůli úsporám odstraní právě data potřebná k ladění úzkých problémů.
- **Uzamčení u dodavatele.** Proprietární agenti všude dělají změnu backendu neúnosně drahou a drží vaše data jako rukojmí.

## Model zralosti

**Úroveň 1: Zahájení.** Observabilita je ad hoc a reaktivní. Základní kontroly dostupnosti a nestrukturované logy žijí na jednotlivých strojích, ladění znamená přihlásit se na server a grepovat a žádná sdílená telemetrie neexistuje. Upozornění jsou hlučná, založená na příčinách a často ignorovaná, takže skutečné incidenty se vynoří přes stížnosti uživatelů místo signálů.

**Úroveň 2: Rozvoj.** Objevují se základní praxe, ale liší se podle týmů. Některé služby posílají metriky a logy na centrální místo, existuje pár dashboardů a prahových upozornění, ale logy jsou jen polostrukturované a stopy chybí nebo jsou částečné. Provázání napříč službami je ruční a zda inženýr může sledovat požadavek od začátku do konce, závisí na tom, které týmy jsou zapojené.

**Úroveň 3: Standardizace.** Instrumentace je zdokumentovaná a vynucovaná v celé organizaci. OpenTelemetry napříč službami se šířeným ID stopy nebo korelace, strukturované logování s jednotnými názvy polí, distribuované trasování, kurátorované dashboardy zlatých signálů a upozorňování na příznaky podle SLO jsou standardem, který dodržuje každý tým. Každé probuzení odkazuje na runbook a váže se na SLO a pohotovost je udržitelná, ne zdrojem vyhoření.

**Úroveň 4: Řízení.** Samotná krajina observability se měří a řídí proti základním hodnotám. Sledujete pokrytí instrumentací a míru šíření kontextu stopy napříč službami, podíl probuzení, na která se reagovalo, proti ignorovaným, střední dobu odhalení a řešení, plnění SLO a spalování rozpočtu chyb a náklady telemetrie na službu proti rozpočtu. Mezery a šum upozornění se daty tlačí k výslovným cílům, věrnost vzorkování se ověřuje, aby záznamy o chybách a pomalém konci přežily, a rozhodnutí o pokrytí a uchovávání se opírají o doklady, ne o názor.

**Úroveň 5: Orchestrace.** Observabilita se průběžně zlepšuje a je integrovaná napříč organizací. Telemetrie bohatá na události s vysokou kardinalitou umožňuje ad hoc vyšetření libovolného řezu, upozorňování je řízené rychlostí spalování SLO s minimem šumu a vzorkování a uchovávání se přizpůsobují měnícím se nákladům a rizikům. Telemetrie rutinně krmí plánování kapacity, bezpečnostní detekci a produktová rozhodnutí a platforma si znovu ladí vlastní signály, rozpočty a pokrytí, jak se mění systém, obraz hrozeb a regulatorní povinnosti.

## Náměty k diskusi

- Kde leží správná rovnováha mezi věrností telemetrie a náklady u vašich nejkritičtějších služeb?
- Jak rozhodujete, co si zaslouží probuzení, co tiket a co jen záznam na dashboardu?
- Jaká je vaše strategie šíření korelačních ID napříč týmy, které nesdílejí kódovou bázi ani vydávací cyklus?
- Jak zachováte sílu ladění s vysokou kardinalitou a přitom splníte požadavky soukromí a minimalizace dat?
- Mají se nástroje observability centrálně nařizovat, nebo volit po týmech, a jaké jsou důsledky obojího?
- Jak byste auditorům doložili, že vaše telemetrie je úplná a odolná proti manipulaci?

## Hlavní poznatky

- Monitorování odhaluje známé problémy; observabilita vám dovoluje zkoumat neznámé bez dodávání nového kódu.
- Metriky, logy a stopy jsou nejcennější, když jsou provázané sdílenými identifikátory, ne oddělené do sil.
- Standardizujte na OpenTelemetry a strukturované logování, abyste zůstali dodavatelsky neutrální a přenositelní po dlouhou životnost systémů.
- Upozorňujte na příznaky viditelné uživateli přes rychlost spalování SLO, každé probuzení udělejte akčním a šum neúnavně prořezávejte.
- Dashboardy kurátorujte kolem jasného modelu zdraví, jako jsou zlaté signály, místo abyste ukazovali všechny metriky.
- Telemetrie bohatá na události s vysokou kardinalitou je to, co umožňuje ladit úzké produkční problémy.

## Reference a další četba

- Charity Majors, Liz Fong-Jones, George Miranda, *Observability Engineering: Achieving Production Excellence*
- Cindy Sridharan, *Distributed Systems Observability*
- Betsy Beyer et al., *Site Reliability Engineering* (chapters on monitoring and alerting)
- Brendan Gregg, *Systems Performance: Enterprise and the Cloud*
- OpenTelemetry project, specification and documentation (Cloud Native Computing Foundation)
- Google, *The Four Golden Signals* (Site Reliability Engineering, monitoring chapter)
