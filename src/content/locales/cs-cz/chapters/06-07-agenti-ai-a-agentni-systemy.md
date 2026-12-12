# 6.7 Agenti AI a agentní systémy

## Přehled a motivace

**Agent AI** je [velký jazykový model](https://en.wikipedia.org/wiki/Large_language_model) (LLM) zabalený do smyčky: dostane cíl, může volat nástroje, udržuje si nějakou paměť toho, co udělal, a sám rozhoduje o dalším kroku, dokud cíl nesplní nebo to nevzdá. Tato smyčka je celým rozdílem mezi agentem a prostými voláními prompt-odpověď z kapitoly 6.3. Jediné volání odpovídá na otázku. Agent čte vaši poštu, prohledá databázi, založí tiket, zkontroluje výsledek a zkusí to znovu. Model už neprodukuje jen text; vybírá akce ve vašich systémech.

Tento posun mění inženýrský problém. Když model jen píše slova, špatný výstup je špatná věta. Když model ovládá nástroje, špatný výstup může odeslat chybnou zprávu, smazat záznam nebo přesunout peníze. [Inteligentního agenta](https://en.wikipedia.org/wiki/Intelligent_agent) je proto nejlépe chápat jako nedůvěryhodného plánovače sedícího uvnitř důvěryhodného systému a většina vaší práce spočívá v ohraničení toho, co tento plánovač smí. Tato kapitola přímo staví na základech LLM z kapitoly 6.3, na otázkách důvěry a odpovědnosti z kapitoly 6.5 a na platformních postupech z kapitoly 6.6.

U velkých týmů jsou sázky organizační stejně jako technické. Podniky chtějí agenty zapojené do skutečných interních systémů (ticketing, finance, záznamy o zákaznících), což znamená, že agenti dědí skutečné řízení přístupu a skutečné povinnosti řízení změn. Státní správa přidává veřejnou odpovědnost: autonomní akce, která se dotýká občana, musí být vysvětlitelná, dohlížitelná a zpětně auditovatelná. Vzor je mocný. Nasazen bez disciplíny je rychlou cestou k automatizaci chyb.

## Klíčové zásady

- Agent je model plus smyčka, nástroje, paměť a cíl. Riziko žije ve smyčce, ne v próze.
- Autonomii ohraničte úkolem. Dejte nejmenší míru volnosti, která práci zvládne.
- Když jsou kroky známé, upřednostněte pevný pracovní postup. Po otevřené autonomii sáhněte jen tehdy, když známé nejsou.
- S každým nástrojem zacházejte jako s plochou útoku a udělte mu nejmenší oprávnění, se kterým se obejde.
- U závažných nebo nevratných akcí dejte do smyčky člověka a zlevněte vrácení zpět.
- Hodnoťte úspěšnost úkolu, ne to, jak dobře se čte přepis.
- Trasujte každý běh. Akci, kterou nezrekonstruujete, nemůžete řídit.
- Obvykle je správný nejjednodušší návrh, který funguje. Často to vůbec není agent.

## Doporučení

### Začněte pracovním postupem, autonomii přidávejte jen tam, kde musíte

Nejčastější chybou je sáhnout po autonomním agentovi, kde by stačila pevná pipeline. Znáte-li už kroky (vytěžit pole, ověřit je, vyhledat záznam, navrhnout odpověď), napište to jako orchestrovaný pracovní postup, kde model vyplňuje konkrétní místa. Autonomie si vydělává na své, když cestu skutečně nelze předem určit, například při otevřeném výzkumu nebo třídění napříč mnoha možnými nástroji. Autonomii ohraničte úkolem: zastropujte počet kroků, sadu nástrojů omezte na to, co cíl potřebuje, a stanovte jasnou podmínku zastavení. Dobré pravidlo je dát modelu přesně tolik volnosti, kolik problém vyžaduje, a ani o stupeň víc.

### Z používání nástrojů udělejte jádrovou schopnost a udělejte ji bezpečnou

Používání nástrojů (také nazývané volání funkcí) je to, co z modelu dělá agenta. Každý nástroj definujte přesným schématem, validujte každý argument, který model dodá, a uplatňujte [princip nejmenších oprávnění](https://en.wikipedia.org/wiki/Principle_of_least_privilege): agent, který jen čte pro zprávy, dostane přihlašovací údaje jen pro čtení, nikdy zápisový přístup, který by mohl zneužít. Nástroje spouštějte v [sandboxu](https://en.wikipedia.org/wiki/Sandbox_(computer_security)), aby špatné volání nedosáhlo za svůj poloměr dopadu. Upřednostňujte mnoho úzkých jednoúčelových nástrojů před několika širokými, protože o úzkém nástroji se snáz uvažuje, snáz se oprávňuje i audituje. Je to táž zdrženlivost, kterou pro používání nástrojů LLM vyžaduje kapitola 6.3, postavená do středu.

### Používejte výslovné vzory uvažování a plánování

Agenti fungují lépe, když je jejich myšlení strukturované. Ve vzoru „uvažuj a jednej“ (zpopularizovaném výzkumem ReAct) model střídá uvažování o situaci a provedení akce a pak si výsledek prohlédne, než začne uvažovat znovu. U těžších cílů nechte model nejprve naplánovat (rozložit na dílčí úkoly) a teprve pak provádět, abyste mohli plán zkontrolovat, případně schválit dřív, než se spustí kterýkoli nástroj. Tyto smyčky držte pozorovatelné a přerušitelné. Plán, který si můžete přečíst, je plán, který můžete zastavit.

### U závažných akcí nechte člověka ve smyčce

U každého nástroje a akce rozhodněte, zda model smí jednat sám, nebo se musí nejprve zeptat. Vratné akce s nízkými sázkami (vyhledávání, koncipování) mohou běžet bez dozoru. Závažné nebo nevratné (odeslání externích sdělení, přesun peněz, změna produkčních dat, rozhodnutí o případu občana) potřebují bránu [human-in-the-loop](https://en.wikipedia.org/wiki/Human-in-the-loop) se skutečnou pravomocí říci ne. Navrhujte na vratnost, kde to jde: raději změnu připravte, než ji commitněte, a udělejte z vrácení prvořadou funkci, aby chybná akce stála minuty, ne incident.

### Bezpečnostní model berte jako adversariální

Agenti rozšiřují plochu útoku popsanou v kapitole 4.2. Hlavní hrozbou je [injekce promptu](https://en.wikipedia.org/wiki/Prompt_injection): škodlivé instrukce skryté na webové stránce, v dokumentu nebo e-mailu, které agent přečte a uposlechne. Úzce souvisí [problém zmateného zástupce](https://en.wikipedia.org/wiki/Confused_deputy_problem), kdy útočník přiměje privilegovaného agenta zneužít vlastní oprávněný přístup, například vynést data nástrojem, který agent smí volat. Počítejte s tím, že jakýkoli obsah, který agent přijímá, může být nepřátelský. Důvěryhodné instrukce oddělte od nedůvěryhodných dat, nástroje omezte tak, aby unesený agent nedosáhl na citlivé systémy, a nikdy nedovolte, aby surový výstup modelu spustil nevratnou akci bez validace.

### Hodnoťte úspěšnost úkolu a regresně testujte nedeterminismus

Agenty posuzujte podle toho, zda splní úkol, ne podle toho, zda přepis zní chytře. Sestavte sadu hodnocení reprezentativních cílů s ověřitelnými kritérii úspěchu (dostal tiket správnou prioritu, odpovídala refundace pravidlům) a spouštějte ji při každé změně promptu, modelu nebo nástroje. Protože jsou agenti nedeterminističtí, jediný průchod dokazuje málo: každý případ spusťte vícekrát a sledujte míru úspěšnosti, ne prošel/neprošel. Tím se disciplína offline a online hodnocení z kapitol 6.3 a 6.2 (inženýrství strojového učení a MLOps) rozšiřuje na systémy, jejichž výstupem je posloupnost akcí.

### Běhy instrumentujte na observabilitu, náklady a zvládání selhání

Co nevidíte, nemůžete řídit. Každý běh agenta trasujte od konce do konce (kapitola 6.6): cíl, každý krok uvažování, každé volání nástroje s argumenty a výsledkem, spotřebované tokeny a konečný výsledek. Toto trasování je váš debugger, auditní stopa i měřič nákladů najednou. Stanovte tvrdé rozpočty na kroky, čas a výdaje, protože zacyklený agent umí rychle spálit latenci i peníze. Selhání řešte výslovně: přechodné chyby nástrojů opakujte s odstupem, ale detekujte smyčky, kde model opakuje selhávající akci, a selhávejte bezpečně, místo abyste se zmítali.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody | Nejlépe když |
|---|---|---|---|
| Pevný pracovní postup (model vyplňuje místa) | Předvídatelný, levný, snadno se testuje a audituje | Rigidní; láme se na nepředvídaných cestách | Kroky jsou předem známé |
| Autonomní jeden agent | Pružný; zvládá otevřené cíle | Těžší řídit, hodnotit a ohraničit | Cestu nelze předem určit |
| Orchestrace více agentů | Paralelismus; specializované role | Náklady koordinace, skládání chyb, vyšší výdaje | Úkol se skutečně rozkládá na nezávislé části |
| Akce bez dozoru | Rychlé, bez tření | Chyby se provedou bez kontroly | Akce jsou vratné a s nízkými sázkami |
| Brána human-in-the-loop | Bezpečnost, odpovědnost, vratnost | Pomalejší; potřebuje kapacitu revizorů | Akce jsou závažné nebo nevratné |

Ústředním napětím je autonomie versus kontrola. Víc autonomie zvládne víc situací, ale vyžaduje víc zábran, víc hodnocení a víc peněz a selhává způsoby, které se hůře předvídají. Návrhy s více agenty lákají týmy elegancí, přesto každý další agent přidává koordinační režii a další místo, kde se drobná chyba může složit v chybný výsledek. Napětí řešte tak, že začnete s nejmenší autonomií, která problém řeší, a volnost přidáte, jen když vás k tomu konkrétní úkol přinutí, vždy spárovanou s odpovídající zábranou.

## Otázky k diskusi s týmem

1. **Opravdu tato funkce potřebuje agenta, nebo by byl bezpečnější a levnější pevný pracovní postup?** Autonomie je lákavá, ale většina prací má poznatelné kroky, které orchestrovaná pipeline zvládne s mnohem menším rizikem. U velkého týmu výchozí sázka na agenty znamená, že každá skupina na sebe bere zátěž hodnocení, trasování a bezpečnosti, které by se jednodušší návrh vyhnul. Přineste konkrétní úkol a zeptejte se, zda lze jeho kroky předem určit; pokud ano, je agent nejspíš přeinženýrovaný. Otevřenou autonomii si vyhraďte pro cíle, kde se cesta skutečně liší případ od případu. Odpověď by měla většinu funkcí tlačit k pracovnímu postupu a ponechat malou, záměrnou sadu jako skutečné agenty.

2. **U každého nástroje, který náš agent může volat, co nejhoršího s ním může udělat unesený agent a co tomu zabrání?** Injekce promptu a útoky zmateného zástupce obracejí proti vám vlastní oprávněný přístup agenta, takže správná optika je adversariální (kapitola 4.2). Inventarizujte každý nástroj, rozsah jeho oprávnění a to, zda by se k němu mohla dostat škodlivá instrukce propašovaná přijímaným obsahem. U podniků zapojujících agenty do interních systémů se tady nejmenší oprávnění, sandboxing a lidské brány na nevratné akce stávají skutečnými. Přineste seznam nástrojů a přihlašovacích údajů, které každý drží. Je-li nějaká závažná akce dosažitelná bez validace nebo lidské kontroly, to je první věc k nápravě.

3. **Jak bychom poznali, že úspěšnost agenta klesla, když každý běh vypadá věrohodně?** Agenti jsou nedeterminističtí, takže přepis, který se dobře čte, mohl přesto provést špatnou akci a jeden zelený běh nic nedokazuje. Zeptejte se, zda máte sadu hodnocení cílů s ověřitelnými výsledky, spouštěnou u každého případu mnohokrát, aby vznikla míra úspěšnosti, ne jediný průchod. U vysoce sázkových nebo veřejných nasazení proberte, jak vám trasy běhů umožní zrekonstruovat přesně, co se stalo, když se něco pokazí (kapitoly 6.5 a 6.6). Jsou-li vaším jediným signálem stížnosti uživatelů, je už pozdě. Odpověď by měla zafinancovat rámec hodnocení před škálováním, ne po incidentu.

4. **Které akce tohoto agenta jsou skutečně nevratné, kdo má pravomoc je schvalovat a máme kapacitu revizorů tu bránu obsadit?** Pokušení je nechat model všude jednat bez dozoru, ale lidská brána je skutečná jen tehdy, je-li jmenovaný člověk s pravomocí říci ne k dispozici, když se agent zeptá. U velkého týmu se fronta schvalování, kterou nikdo nevlastní, potichu stane razítkem a bezpečnost, kterou jste navrhli, se pod objemem vypaří. Přineste úplný seznam akcí, které může agent provést, každou označte jako vratnou nebo nevratnou a odhadněte denní objem případů s nízkou jistotou, které přistanou revizorovi. Zvažte tření a personální náklady brány proti poloměru dopadu chyby bez dozoru a raději přepracujte nevratnou akci na připravenou a zrušitelnou, než abyste přidávali dalšího revizora. V podnikovém a státním prostředí navažte každou závažnou akci na odpovědného úředníka a záznam řízení změn, protože autonomní akce dotýkající se občana nebo zákazníka, kterou žádný člověk neschválil, je přesně to selhání, které audit najde.

5. **Saháme po návrhu s více agenty, protože se úkol skutečně rozkládá, nebo protože to vypadá elegantně?** Rozdělit práci mezi specializované agenty je lákavé, přesto každý další agent přidává koordinační režii a další místo, kde se drobná chyba složí v chybný výsledek. Pro velkou organizaci nejde jen o výdaje a latenci: systém s více agenty se při selhání mnohem hůře trasuje, hodnotí a uvažuje se o něm, takže zátěž správy se s každou přidanou rolí násobí. Přineste úkol, ukažte konkrétně, které části běží nezávisle a paralelně, a pak porovnejte změřenou míru úspěšnosti a náklady verze s více agenty s jedním agentem na téže sadě hodnocení. Vyhraje-li nebo remizuje-li jeden agent, je elegantní návrh přeinženýrovaný. U regulovaných nebo veřejných nasazení pamatujte, že každý agent v řetězci je další komponenta, kterou musí dozorový orgán umět zkontrolovat, takže přidaná struktura, kterou neobhájíte, je přidaný závazek.

6. **Jaké jsou tvrdé rozpočty na kroky, čas a výdaje agenta a jak by se zacyklený agent zachytil dřív, než nasbírá náklady nebo latenci?** Agent opakující selhávající akci umí bez varování pálit peníze a čas, takže neohraničená autonomie je finanční riziko stejně jako bezpečnostní. U velkého týmu provozujícího mnoho agentů může jediná zlobivá smyčka vyhnat cloudový účet nebo vyčerpat limit rychlosti, který vyhladoví všechny ostatní zátěže, takže limity na běh jsou sdílenou provozní starostí, ne problémem jednoho týmu. Přineste současné rozpočty kroků, času a tokenů každého agenta, upozornění, které se spustí při jejich překročení, a detekci smyček, která selže bezpečně, místo aby se zmítala. Zvažte těsné rozpočty, které mohou useknout legitimně těžký úkol, proti volným, které nechají náklady utéct. V podnikovém a státním prostředí, kde se výdaje musejí prognózovat a zdůvodňovat, je agent s neohraničenými náklady položkou, kterou při revizi rozpočtu ani auditu neobhájíte.

## Pohled podle sektoru

**Startup.** Dodejte jednoho úzkého agenta, který se dotýká vaší jádrové hodnoty, na hostovaném modelu, s nejmenší sadou nástrojů, která práci zvládne, a tvrdým stropem na kroky a výdaje. Odolejte ukázce s více agenty: vzácnou pozornost inženýrů lépe utratíte ohraničením autonomie jednoho agenta a trasováním jeho běhů než koordinací rolí, které neudržíte. Každou závažnou akci držte za jedinou bránou „jen navrhni, nikdy neodesílej“, aby chyba stála kliknutí na zrušení, ne incident.

**Malá firma.** Nemáte nikoho, kdo by provozoval rámec hodnocení nebo sandbox, proto upřednostněte agenty zabudované v nástrojích, kterým už důvěřujete, a zapněte jen tolik autonomie, kolik zvládnete dohlížet pohledem. Každého agenta, který může za vás odesílat, platit nebo mazat, nechte vypnutého, dokud člověk nepotvrdí každou akci, protože chybná automatická zpráva zákazníkovi vás stojí vztah. Upřednostňujte dodavatele, kteří vám ukážou, co agent udělal, a dovolí automatizaci vypnout.

**Podnik.** Problémem je řízení agentů napříč mnoha týmy: sdílené vzory pro ohraničení autonomie, přihlašovací údaje nástrojů s nejmenšími oprávněními, sandboxing, brány human-in-the-loop a trasování od konce do konce, aby žádná skupina nevymýšlela zábrany znovu. Agenty zapojujte do interních systémů pod stejným řízením přístupu, jaké by měl člověk, nevratné akce podmiňte jmenovanými schvalovateli a řízením změn a portfolio řiďte metrikami úspěšnosti, rozpočty na běh a adversariálním testováním injekce. Standardizujte vrstvu trasování a hodnocení, aby šlo chování kteréhokoli agenta zrekonstruovat a auditovat.

**Státní správa.** Zakázky, transparentnost a veřejná odpovědnost ohraničují každou volbu. Agenty držte u shromažďování faktů a koncipování a každé rozhodnutí dotýkající se občana vyhraďte odpovědnému člověku, protože odpovědnost za rozhodnutí veřejného sektoru nelze delegovat na model. Zaznamenávejte každý běh, aby dozorový orgán viděl, které zdroje byly konzultovány a co bylo uděláno, požadujte, aby dodavatelé zveřejnili nástroje a omezení agenta, a adversariální sadou hodnocení prokažte, že agent odmítá jednat nad svůj ohraničený mandát.

## Příklady

**Startup.** Pětičlenný analytický startup staví agenta pro třídění podpory. Čte příchozí tiket, prohledává dokumentaci a buď navrhne odpověď, nebo tiket přesměruje člověku, a to je celá sada nástrojů. Přihlašovací údaje jsou jen pro čtení plus jediná akce „vytvořit koncept“, která nikdy neodesílá, dokud člověk neklikne na odeslat. Každý běh se trasuje, aby zakladatelé viděli, proč byl tiket směrován, kam byl, a noční sada hodnocení padesáti skutečných tiketů spouští agenta u každého pětkrát, aby sledovala míru přesnosti směrování. Když je zláká důvtipná konkurenční ukázka s více agenty, zůstanou u jednoho agenta, protože se jejich úkol nerozkládá.

**Podnik.** Banka staví agenta, který pomáhá provozním pracovníkům srovnávat neúspěšné platby. Integruje se s interními systémy pod stejným řízením přístupu, jaké má lidský úředník, uděleným přes servisní údaje s nejmenšími oprávněními omezené jen na srovnávání. Agent smí volně zkoumat (číst účetní knihy, prohledávat historii transakcí), ale každá akce, která přesouvá peníze nebo upravuje záznam, se připraví a vyžaduje jmenovaného lidského schvalovatele, což splňuje řízení změn. Přijímané dokumenty se berou jako nedůvěryhodné, aby se otupila injekce promptu, nástroje běží v sandboxu a každý běh se trasuje od konce do konce pro audit. Offline sada hodnocení podmiňuje každou změnu modelu nebo promptu a rozpočty na běh stropují kroky a výdaje, aby zacyklený agent nenasbíral náklady ani latenci.

**Státní správa.** Úřad pro dávky pilotuje agenta, který pomáhá referentům shromáždit fakta k žádosti: stahuje záznamy, kontroluje pravidla nároku a navrhuje shrnutí. Úřad vede tvrdou hranici: agent sbírá a navrhuje, ale každé rozhodnutí, které se dotýká občana, činí a vlastní lidský referent, protože odpovědnost za rozhodnutí veřejného sektoru nelze delegovat na model (kapitola 6.5). Každý běh se plně zaznamenává, takže ukazuje, které zdroje byly konzultovány a co bylo navrženo, aby dozorový orgán mohl auditovat kterýkoli případ. Autonomie je záměrně omezená na čtení a koncipování, nástroje mají nejmenší oprávnění a běží v sandboxu a adversariální sada hodnocení potvrzuje, že agent odmítá jednat nad rámec shromažďování faktů.

## Obchodní zdůvodnění: motivace, ROI a TCO

Agenti přinášejí návratnost automatizací vícekrokové práce, která dosud vyžadovala člověka klikajícího mezi systémy: třídění, srovnávání, výzkum a rutinní operace. Hodnota se ukazuje jako práce dokončená bez člověka v každém kroku, kratší doby cyklu a pracovníci uvolnění na úkoly náročné na úsudek. Protože agenti staví na existujících LLM a nástrojích, je doba k fungujícímu prototypu krátká, a právě proto týmy přestavují.

Celkové náklady vlastnictví jsou místem, kde se agenti liší od prostých funkcí LLM. K nákladům inference platíte integrace nástrojů, potrubí sandboxingu a oprávnění, rámec hodnocení, zásobník trasování a observability (kapitola 6.6) a lidské revizory, kteří obsazují schvalovací brány. Zacyklený nebo špatně ohraničený agent přidává proměnný náklad, který může bez varování vyskočit, takže rozpočty kroků a výdajů jsou součástí návrhu, ne dodatečným nápadem. Cena nepřijetí jsou pomalejší provozy a ruční dřina, kterou konkurenti automatizují. Cena neopatrného přijetí je autonomní akce, která odešle špatnou zprávu, vyzradí data nebo učiní neodpovědné rozhodnutí. Vedení přesvědčujte spojením jednoho konkrétního cíle automatizace s konkrétním plánem zábran, hodnocení a lidského dohledu a poctivostí v tom, že zábrany tvoří většinu nákladů.

## Antivzory a úskalí

- **Agent, kde by stačil pracovní postup.** Přijetí plného rizika autonomie pro úkol, jehož kroky byly poznatelné.
- **Příliš široké nástroje a údaje.** Jeden nástroj „udělej cokoli“ místo úzkých s nejmenšími oprávněními.
- **Slepota k injekci promptu.** Krmení agenta se skutečnými oprávněními nedůvěryhodným obsahem.
- **Žádná lidská brána na nevratné akce.** Nechat model odesílat, platit nebo mazat bez kontroly.
- **Divadlo více agentů.** Rozdělení jednoduchého úkolu mezi agenty a placení koordinace bez přínosu.
- **Hodnocení podle pocitu.** Posuzování podle toho, jak se čte přepis, místo míry úspěšnosti úkolu.
- **Neohraničené smyčky.** Žádný strop na kroky, čas ani výdaje, takže uvízlý agent pálí peníze a latenci.
- **Netrasované běhy.** Žádný záznam toho, co agent udělal, takže nemůžete ladit, auditovat ani skládat účty.

## Model zralosti

- **Úroveň 1, Zahájení:** Agenti se prototypují ad hoc se širokým přístupem k nástrojům a bez mezí. Úspěch se posuzuje ukázkami, reaktivně, když se něco rozbije. Neexistuje sada hodnocení, trasování ani lidská brána na závažné akce.
- **Úroveň 2, Rozvoj:** Někteří agenti mají ohraničené smyčky a nástroje s nejmenšími oprávněními a existuje základní trasování, ale praxe se liší po týmech. Ruční sada hodnocení v několika projektech zachytí hrubé regrese, zatímco jiné žádnou nemají. Lidské schválení hlídá nejzjevnější nevratné akce, pokrytí je ale nerovné a nezdokumentované.
- **Úroveň 3, Standardizace:** Sdílené vzory řídí autonomii, oprávnění nástrojů, sandboxing a brány human-in-the-loop, zdokumentované a vynucované ve všech týmech. Každá závažná akce je za bránou nebo validovaná, agenti se trasují od konce do konce a automatická sada hodnocení s měřením míry úspěšnosti běží při každé změně. Injekce promptu se bere jako trvalá hrozba s definovanou reakcí.
- **Úroveň 4, Řízení:** Portfolio agentů se měří a řídí proti základním hodnotám. Míra úspěšnosti po úkolech, míra úspěšnosti obrany proti injekci, náklady a počet kroků na běh, latence lidského schválení a incidenty smyček či selhání se sledují jako metriky; prahy rollbacku a zastavení se vynucují podle těchto důkazů, ne podle stížností. Sledují se rozpočty kroků, času a výdajů na běh a regrese kterékoli metriky spouští akci před škálováním, ne po incidentu.
- **Úroveň 5, Orchestrace:** Autonomie se podle politiky přizpůsobuje riziku úkolu a průběžně upravuje, jak přicházejí výsledky. Průběžné offline i online hodnocení váže chování agentů na obchodní výsledky a organizace běžně vyřazuje, přehodnocuje nebo přeoprávňuje agenty, jak se posouvá obraz rizik. Trasování, rozpočty nákladů a auditní stopy jsou v portfoliu jednotné; obrany proti injekci a zmatenému zástupci se testují adversariálně; odpovědnost za autonomní akce je jasná a auditovatelná.

## Náměty k diskusi

1. Které z vašich současných funkcí LLM se potichu staly agenty a byla autonomie každého ohraničena záměrně?
2. Jaký je u každého nástroje agenta nejlevnější způsob, jak ho útočník zneužije přes vložený obsah, a co tomu zabrání?
3. Kde jste zvolili návrhy s více agenty a dokážete ukázat, že se náklady koordinace oproti jednomu agentovi vyplatily?
4. Které akce agentů jsou skutečně nevratné a dala by se každá přepracovat na vratnou nebo připravenou?
5. Kdyby agent zítra provedl škodlivou akci, dokázali byste přesně zrekonstruovat, co udělal a kdo byl odpovědný?

## Hlavní poznatky

- Agent je LLM ve smyčce s nástroji, pamětí a cílem. Riziko žije ve smyčce a nástrojích, ne v textu.
- Když jsou kroky známé, upřednostněte pevný pracovní postup; autonomii vyhraďte skutečně otevřeným cílům a těsně ji ohraničte.
- Používání nástrojů je jádrová schopnost. Každému nástroji dejte nejmenší oprávnění, validované schéma a sandbox.
- Závažné a nevratné akce podmiňte člověkem se skutečnou pravomocí a navrhujte na levné vrácení.
- Agenty berte adversariálně: braňte se injekci promptu a zneužití zmateného zástupce (kapitola 4.2).
- Hodnoťte míru úspěšnosti úkolu přes mnoho běhů a každý běh trasujte pro ladění, kontrolu nákladů a audit (kapitoly 6.5 a 6.6).
- Často je správnou odpovědí agenta vůbec nestavět.

## Reference a další četba

- Shunyu Yao et al., *ReAct: Synergising Reasoning and Acting in Language Models*.
- Timo Schick et al., *Toolformer: Language Models Can Teach Themselves to Use Tools*.
- Anthropic, *Building Effective Agents* (engineering guidance on workflows versus agents).
- OWASP Foundation, *OWASP Top 10 for Large Language Model Applications* (including prompt injection and excessive agency).
- Simon Willison, writing on prompt injection and the "lethal trifecta" for AI agents.
- Norman Hardy, *The Confused Deputy* (the classic statement of the confused-deputy problem).
- Chip Huyen, *AI Engineering: Building Applications with Foundation Models*.
- Stuart Russell and Peter Norvig, *Artificial Intelligence: A Modern Approach* (intelligent agents and rational action).
