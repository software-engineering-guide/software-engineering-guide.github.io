# 9.8 Pohotovost a provozní připravenost

## Přehled a motivace

Někdo je právě teď vzhůru, protože ho váš systém může probudit. Pohotovost je lidské uspořádání, které drží kvalifikovanou osobu v kteroukoli hodinu na dosah produkčního problému, a provozní připravenost je práce, kterou uděláte předem, aby ta osoba měla reálnou šanci. Tato kapitola je o této připravenosti a o tomto lidském systému: jak navrhnout rozpis, který lidé vydrží roky, jak rozhodnout, kvůli čemu stojí za to někoho budit, a jak zajistit, že je služba skutečně připravená k provozu, než ji pustíte na skutečný provoz.

Udržujte to odlišené od dvou sousedek. Kapitola 9.3 pokrývá řízení incidentů, tedy proces reakce, když je něco aktivně rozbité: velitelské role, úrovně závažnosti, koordinaci a postmortemy. Kapitola 9.1 pokrývá [site reliability engineering](https://en.wikipedia.org/wiki/Site_reliability_engineering) (SRE), širší disciplínu inženýrské spolehlivosti s cíli úrovně služeb a rozpočty chyb. Tato kapitola stojí proti proudu od incidentu a vedle této disciplíny. Ptá se na užší a osobnější otázku: je služba připravená k provozu a je člověk s pagerem nastaven k úspěchu, a ne k utrpení? Organizace může mít vynikající proces incidentů, a přesto přivést své inženýry k vyhoření, protože o bolesti pohotovosti se rozhoduje dávno před jakýmkoli incidentem, kvalitou upozornění, stavem runbooků a lidskostí rozpisu.

U velkých týmů přestává být pohotovost neformální laskavostí a stává se infrastrukturou. Platforma se stovkami služeb a desítkami týmů se nemůže spoléhat na jediného člověka, který náhodou ví, jak všechno funguje. Potřebuje rozpisy, eskalační cesty a standardy připravenosti, které vydrží, i když původní autoři odešli jinam. V podnikovém a státním prostředí sázky dále rostou. Regulované služby nesou závazky dostupnosti a povinnost péče o lidi, kteří je provozují. Systém dávek nebo zdravotní péče pro občany nemůže v noci zhasnout jen proto, že jediný, kdo mu rozuměl, byl na dovolené. Provozní připravenost je způsob, jak instituce dodržuje sliby po skončení spouštěcí oslavy, a humánní pohotovost je způsob, jak si udrží lidi, kteří ty sliby dodržují.

## Klíčové zásady

- Člověka probouzejte jen kvůli problémům, které jsou naléhavé, akční a skutečné.
- Rozpis navrhujte pro člověka, který má život, ne pro stále dostupný stroj.
- Prokažte, že je služba připravená k provozu, dřív než ponese produkční provoz.
- Upozorňujte na příznaky viditelné uživateli a na SLO, ne na každou vnitřní příčinu.
- Runbooky a revize připravenosti berte jako živé dokumenty, které se používají, ne zakládají.
- Kdo službu staví, měl by ji pomáhat provozovat v humánních a podporovaných mezích.
- Měřte zdraví pohotovosti a snižujte dřinu, aby zátěž klesala, ne rostla.

## Doporučení

### Navrhněte humánní a udržitelný rozpis

Začněte tvarem rozpisu, protože o udržitelnosti rozhoduje víc než jakýkoli nástroj. Běžným vzorem je týdenní rotace s primárním řešitelem, který bere probuzení první, a sekundárním, který zastupuje, když primární nepotvrdí nebo potřebuje pomoc. Udržujte skupinu dost velkou, aby byl kterýkoli inženýr v pohotovosti nejvýš jeden týden ze čtyř a ideálně jeden ze šesti a méně. Rotace čtyř a méně lidí je varovný signál: nemoc, dovolené a odchody ji zhroutí na tytéž dva vyčerpané hrdiny.

Kde fungujete napříč časovými pásmy, upřednostňujte model [follow-the-sun](https://en.wikipedia.org/wiki/Follow-the-sun) (za sluncem), v němž týmy v různých regionech kryjí každý své denní hodiny, takže nikdo není běžně buzen ve tři ráno. Respektuje to [cirkadiánní rytmus](https://en.wikipedia.org/wiki/Circadian_rhythm), vnitřní cyklus spánku a bdění těla, jehož narušení je přímou zdravotní cenou, ne drobnou nepříjemností. Když follow-the-sun není možné, bolest zhušťujte: kratší bloky nočních směn, zaručený čas na zotavení po špatné noci a výslovné pravidlo, že inženýr hodně buzený přes noc nedluží druhý den celý den práce na funkcích.

Eskalace je záchrannou sítí pod rozpisem. Sepište, co se stane, když primární nepotvrdí probuzení ve stanoveném okně: přejde na sekundárního, pak na vedoucího týmu nebo manažera a pak na širší skupinu. [Eskalační politika](https://en.wikipedia.org/wiki/Escalation), která je automatická a dobře pochopená, znamená, že žádné probuzení nespadne tiše na zem a že jediný unavený člověk není jedinou obrannou linií.

### Politiku buzení postavte na akčních, naléhavých a skutečných problémech

Nejrychlejší způsob, jak zničit rozpis pohotovosti, je budit lidi kvůli věcem, na které nemohou nebo nemusejí reagovat. Přijměte jedno pravidlo a zuřivě ho braňte: probuzení je tvrzení, že člověk musí něco udělat hned. Nesplňuje-li upozornění všechny tři zkoušky, naléhavé, akční a popisující skutečný problém viditelný uživateli, probuzení si nezaslouží. Směrujte ho místo toho do tiketu, na dashboard nebo do denního přehledu.

Nepřítelem je tu [únava z poplachů](https://en.wikipedia.org/wiki/Alarm_fatigue), dobře zdokumentovaný jev, při němž lidé vystavení častým poplachům otupí a začnou je ignorovat, včetně těch, na kterých záleží. Je to pojem bezpečnosti pacientů z nemocnic a přenáší se na software přesně. Když každá směna přinese dvacet probuzení a devatenáct je šum, řešitelé se naučí je v polospánku odklikávat a dvacáté, to skutečné, dostane totéž reflexivní odbytí. Každé hlučné upozornění, které tolerujete, je malou daní z důvěryhodnosti všech ostatních.

Kvalitu upozornění berte jako plnohodnotný inženýrský výstup. Sledujte poměr potvrzení k akci: z probuzení, která se spustila, kolik vedlo k tomu, že člověk udělal něco, na čem záleželo? Upozornění, které za čtvrtletí ani jednou nevyžadovalo akci, je kandidátem na smazání nebo snížení závažnosti. Upozornění přezkoumávejte v pravidelném rytmu a dejte každému inženýrovi právo zpochybnit hlučné. Cílem je rozpis, kde je probuzení natolik vzácné, že ještě něco znamená.

### Upozorňujte na příznaky a SLO, ne na příčiny

Nejúčinnější způsob, jak omezit šum, je změnit, na co upozorňujete. Upozorňování na příčiny, jako vysoké CPU, plný disk nebo jediný restartovaný proces, vyrábí záplavu probuzení kvůli stavům, které se uživatele možná nikdy nedotknou a které se systém často sám vyléčí. Místo toho upozorňujte na příznaky: dělá služba to, co uživatelé potřebují? Upozornění, která budí, navažte na své [cíle úrovně služeb](https://en.wikipedia.org/wiki/Service-level_objective) (SLO), číselné cíle spolehlivosti z kapitoly 9.1, a lidi probouzejte, když rozpočet chyb spalujete dost rychle na to, abyste cíl minuli, nebo když ukazatel viditelný uživateli, jako latence či míra úspěšnosti, překročí mez, kterou lidé skutečně pocítí.

Tento přístup založený na příznacích a řízený SLO závisí na observabilitě a telemetrii z kapitoly 9.2, protože upozorňování na rychlost spalování funguje jen tehdy, když jsou metriky, logy a stopy strukturované a důvěryhodné. Odměna je dramatická: hrstka smysluplných upozornění na příznaky nahradí stovky upozornění na příčiny a probuzení opět koreluje s problémem, kvůli němuž stojí za to se probudit. Na příčinách stále záleží, ale patří na diagnostické dashboardy, které řešitel konzultuje poté, co se spustí upozornění na příznak, ne do cesty buzení.

### Před spuštěním vyžadujte provozní připravenost

Služba by si do produkce měla cestu vysloužit. Než ponese skutečný provoz, proveďte s ní revizi produkční připravenosti: strukturovanou kontrolu, ideálně někým mimo stavějící tým, že službu lze skutečně provozovat. Revizi kodifikujte jako kontrolní seznam, který se stane sdíleným standardem napříč týmy. Silný seznam pokrývá monitorování a SLO, upozorňování odpovídající politice buzení, dashboardy, runbooky pro pravděpodobná selhání, definované vlastnictví a rozpis pohotovosti, očekávání kapacity a zátěže, analýzu závislostí a způsobů selhání, zálohování a obnovu, bezpečnost a řízení přístupu a plán návratu.

Revize je rozhovor, ne brána k obelstění. Její hodnota je v tom, že nutí stavějící tým čelit provozovatelnosti, dokud má ještě kontext, místo aby za šest měsíců ve dvě ráno zjistil, že nikdo nenapsal runbook ani nenastavil upozornění. Připravenost navažte na testování odolnosti z kapitoly 9.6: služba, do níž se před spuštěním nikdy nevstříklo selhání závislosti, dává neověřený slib o tom, jak selže. U podnikových a státních spuštění s vysokými sázkami udělejte z revize připravenosti povinný zdokumentovaný krok, protože cena, když nepřipravená služba pro občany veřejně selže, se měří v důvěře stejně jako v penězích.

### Pište runbooky a příručky, které se opravdu používají

Runbook je provozní dokument krok za krokem: jak restartovat tuto službu, rotovat tyto přihlašovací údaje, vyprázdnit tuto frontu, vyložit toto upozornění. Playbook (příručka reakce) je širší návod pro třídu situací. Obojí je k ničemu, když je nikdo nečte, a většina runbooků zůstává nepřečtená, protože jsou zastaralé, vágní nebo se ve tři ráno nedají najít. Způsoby selhání opravte přímo. Runbook prolinkujte ze samotného upozornění, aby se k němu řešitel dostal z probuzení jedním kliknutím. Runbooky držte ve správě verzí vedle kódu, jak doporučuje dokumentační praxe kapitoly 2.7, aby se revidovaly a aktualizovaly jako každý jiný artefakt. Pište je pro vystresovaného a ospalého cizího člověka, s konkrétními příkazy a očekávanými výstupy, ne prózou, která předpokládá autorův kontext.

Zkouškou runbooku je, zda ho pod tlakem úspěšně projde někdo jiný než autor. Ověřujte to při zaškolování a herních dnech a runbook aktualizujte ve chvíli, kdy incident ukáže, že byl chybný. Runbook, který lže, je horší než žádný, protože unaveného řešitele s jistotou pošle špatným směrem.

### Vlastněte, co stavíte, v humánních mezích

Hnutí [DevOps](https://en.wikipedia.org/wiki/DevOps) zpopularizovalo „kdo staví, ten provozuje“: tým, který službu napíše, nese i její pager. Přínos je skutečný a stojí za obranu. Když stavitelé pocítí vlastní probuzení, investují do spolehlivosti, opravují hlučná upozornění a navrhují na provozovatelnost, protože zpětná vazba k nim doputuje osobně, místo aby přistála u oddělného provozního týmu, který kořenovou příčinu opravit neumí.

Model má meze, které musíte respektovat. Vyžaduje, aby týmy byly skutečně vybavené provozovat své služby: dostaly nástroje, platformu, školení a čas dělat provoz dobře, jak žádá jak inženýrská efektivita kapitoly 1.10, tak způsoby práce kapitoly 1.4. Plné vlastnictví je kruté, když se uvalí na tým příliš malý na obsazení rozpisu nebo bez platformní podpory, díky níž je pohotovost snesitelná. Některé organizace provozují hybrid, kde centrální tým SRE nebo platformy spoluvlastní nejtěžší úrovně nebo poskytuje mimopracovní krytí pro služby splňující vysokou laťku spolehlivosti, čímž uvolňuje produktové týmy od rutinního nočního buzení. Zachovat je třeba zásadu zpětné vazby; tvar se může přizpůsobit velikosti týmu, zralosti a humánnosti zátěže.

### Inženýry v pohotovosti zaškolujte záměrně a provádějte herní dny

Nikdo by neměl poprvé vzít pager sám a nepřipravený. Postavte cestu zaškolení: stínování zkušeného řešitele po jednu rotaci, obrácené stínování, kde vede nováček a mentor sleduje, průchod dashboardy a runbooky a jasnou mapu, ke komu eskalovat. Připravenost k pohotovosti učiňte výslovným milníkem, ne předpokladem.

Herní dny jsou nácvik, díky němuž je pohotovost skutečná. Při herním dni záměrně procvičíte selhání, ideálně v realistickém prostředí, a necháte inženýra v pohotovosti reagovat jen s nástroji a runbooky, které by měl při skutečném incidentu. Tady zjistíte, že runbook je zastaralý, dashboardu chybí signál nebo se upozornění nikdy nespustí. Herní dny budují svalovou paměť a jistotu, které z prvního skutečného probuzení udělají postup místo paniky, a přirozeně se vážou na chaos engineering z kapitoly 9.6.

### Provádějte čisté předávky a měřte zdraví pohotovosti

Při předávání směn kontext prosakuje. Zaveďte krátkou strukturovanou předávku: co je právě zhoršené, která upozornění se spustila a byla potlačena, jaké změny jsou rozpracované, na co dávat pozor. Spojte to se základní hygienou pohotovosti, včetně pravidla, že odcházející řešitel nenechá příchozímu nepořádek a že vše napůl opravené se zapíše.

Především měřte. Zátěž, kterou nevidíte, řídit nemůžete. Sledujte probuzení na směnu, podíl probuzení mimo pracovní dobu (večery, noci, víkendy), dobu do potvrzení a jak často se spouští sekundární a eskalační úroveň. Sledujte trend, ne jen číslo: rozpis, jehož mimopracovní probuzení čtvrtletí za čtvrtletím stoupají, spěje k vyhoření bez ohledu na aktuální absolutní počet. Tyto metriky zavádějte do pravidelného provozního přezkumu, kde tým rozhodne, jakou dřinu zautomatizovat, která upozornění zabít a kde připravenost zaostala. Snižování dřiny, opakované ruční provozní práce, která roste s provozem místo aby se opravila jednou, je způsob, jak udržet zátěž pohotovosti plochou, zatímco systém roste.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody |
|---|---|---|
| Kdo staví, ten provozuje | Těsná smyčka zpětné vazby spolehlivosti; vlastníci opravují kořenové příčiny | Kruté k nedostatečně vybaveným či maličkým týmům; nerovnoměrná noční zátěž |
| Centrální pohotovost SRE nebo platformy | Chrání produktové týmy před rutinním nočním buzením; hluboká provozní dovednost | Oslabuje zpětnou vazbu stavitelům; může se stát skládkou |
| Rotace follow-the-sun | Nikdo není buzen v noci; humánní a zdravá | Potřebuje lidi ve více regionech; větší režie předávek |
| Malá místní rotace | Jednoduchá; všichni systém znají | Zhroutí se nemocí nebo odchodem; rychlé vyhoření |
| Upozorňování na příznaky a SLO | Málo smysluplných probuzení; malá únava | Potřebuje zralou telemetrii; může minout pomalu se budující příčiny |
| Upozorňování na příčiny | Zachytí problémy brzy a konkrétně | Zaplavuje řešitele; pohání únavu z poplachů |
| Přísné revize připravenosti | Méně ošklivých překvapení v produkci | Zpomaluje spuštění; při obcházení může působit byrokraticky |

Ústředním napětím je krytí proti lidskosti. Tlačte na maximální krytí a dostanete velké rozpisy, agresivní upozorňování a všude plné vlastnictví, což chrání systém a zároveň drtí lidi. Optimalizujte jen pohodlí řešitele a hrozí mezery, kde skutečný problém čeká bez povšimnutí. Neřešte to půlením rozdílu, ale zvýšením kvality: výborná upozornění, funkční runbooky a připravené služby umožní menší a klidnější rotaci bezpečně pokrýt víc. Organizace, které fungují nejlépe, jsou obvykle ty, jejichž řešitelé jsou buzeni nejméně, protože investovaly do připravenosti, ne do výdrže. Každá hodina strávená odstraněním hlučného upozornění nebo opravou runbooku vrátí mnoho hodin lidské pozornosti a chrání důvěryhodnost celého systému.

## Otázky k diskusi s týmem

1. **Byli byste sami ochotni nést tento rozpis rok a co byste změnili, je-li odpověď ne?** Tato otázka prořeže abstrakci, protože zátěž činí osobní. Do rozhovoru přineste skutečná čísla: kolik probuzení se spustilo minulý měsíc, kolik přistálo po půlnoci nebo o víkendu a jak dlouho trvalo průměrné potvrzení. Zeptejte se každého v rotaci, zda je současný tvar takový, že ho vydrží bez obav z týdne pohotovosti, a naslouchejte tichým odpovědím stejně jako hlasitým. Je-li poctivou odpovědí, že rozpis přežívá jen proto, že pár hrdinů pohlcuje to nejhorší, našli jste křehkost, která se zlomí při prvním odchodu jednoho z nich. Chcete konkrétní seznam změn, ať už větší skupinu, rozdělení follow-the-sun, omezení nočního buzení nebo úklid upozornění, u každé s vlastníkem a datem.

2. **Umíte u každého upozornění, které může probudit člověka, jmenovat akci, která se od řešitele čeká?** Většina rozpisů tohle nikdy neauditovala a cvičení je odhalující. Vytáhněte úplný seznam budících upozornění a u každého se ptejte, co má řešitel udělat, když se spustí, a jak často se minulé čtvrtletí spustilo bez skutečné akce. Upozornění, která zkouškou neprojdou, ta, k nimž nikdo neumí přiřadit akci nebo která se sama vyřeší dřív, než se jich kdokoli dotkne, jsou šum, který nahlodává důvěru ve všechna ostatní. Přineste data o poměru potvrzení k akci, máte-li je, a buďte připraveni mazat nebo snižovat závažnost agresivně. Cílem je cesta buzení, kde je každé upozornění skutečnou žádostí o lidskou pomoc, a schůzka by měla skončit kratším a ostřejším seznamem, než s jakým začala.

3. **Když do této rotace nastoupí nový inženýr, co přesně ho připraví a ověřili jste, že to funguje?** Zaškolení do pohotovosti se často předpokládá, místo aby se navrhlo, a mezera se ukáže, jakmile je nováček poprvé sám buzen kvůli selhání, které nikdy neviděl. Projděte skutečnou cestu nového řešitele: co stínuje, které runbooky čte, zda je někdo nedávno prošel, aby potvrdil, že stále fungují, a ke komu eskaluje, když uvázne. Zkuste vybrat skutečný nedávný incident a zeptejte se, zda by ho nový zaměstnanec vyzbrojený jen současnými runbooky a dashboardy dokázal vyřešit. Poctivá odpověď obvykle odhalí zastaralou dokumentaci a chybějící signály, což je přesně to, co mají herní dny vynést na povrch dřív než skutečný incident. Odcházejte s definovaným milníkem připravenosti k pohotovosti a plánem herních dní, které ho udrží poctivým.

4. **Kam skutečně dopadají naše mimopracovní probuzení a jsme ochotni změnit obsazení nebo krytí, abychom chránili spánek lidí?** Noční a víkendová probuzení nesou zdravotní cenu, kterou holý počet probuzení skrývá, takže rozpis, který v průměru vypadá snesitelně, může přitom potichu ničit několik lidí, na které náhodou padají selhání ve tři ráno. Přineste rozpad probuzení podle hodiny a dne v týdnu, rozdělený podle služby a řešitele, a hledejte koncentraci, ne průměr. Protilehlé hledisko je skutečné: krytí follow-the-sun potřebuje lidi ve více než jednom regionu a přidává režii předávek, zatímco malá místní rotace je jednodušší, ale někoho nechává vlastnit noci. Rozhodněte záměrně, zda je opravou rotace ve druhém regionu, centrální platformový tým přebírající mimopracovní úrovně, kratší noční bloky se zaručeným zotavením, nebo úklid upozornění, který odstraní noční šum u zdroje. U podnikových a státních provozovatelů berte povinnost péče o lidi v pohotovosti jako formální závazek s vlastníkem a vykazovanou metrikou, ne jako heslo o pohodě, protože regulátor nebo rada zaměstnanců po vás jednou mohou chtít, abyste ji ukázali.

5. **Je naše revize produkční připravenosti opravdový rozhovor o tom, jak služba selhává, nebo kontrolní seznam obelhávaný kvůli průchodu branou?** Revize připravenosti se vyplatí jen tehdy, když mění to, co se dodá, a způsobem jejího selhání je formulář vyplněný odpoledne před spuštěním, aby se naplnil proces, kterému nikdo nevěří. Přineste posledních několik dokončených revizí a ptejte se, co každá skutečně zachytila: chybějící runbook, netestovaný návrat, upozornění, které se nikdy nespustilo, nebo vůbec nic. Napětím je rychlost spuštění proti provozní důslednosti a revize, která působí byrokraticky, se bude obcházet, zatímco ta, která vynáší skutečné způsoby selhání, bude nenáviděná, dokud poprvé někomu nezachrání noc. Rozhodněte, kdo revizi vede, zda je to někdo mimo stavějící tým, a jaký doklad, například vstříknuté selhání závislosti nebo runbook, který prošel cizí člověk, se počítá jako splnění. U podnikových a státních spuštění uchovejte dokončenou revizi jako auditní artefakt a navažte ji na testování odolnosti z kapitoly 9.6, protože veřejné selhání nepřipravené služby pro občany stojí důvěru, kterou žádný návrat verze nevrátí.

6. **Kde nám „kdo staví, ten provozuje“ skutečně slouží a kde je potichu kruté k týmu, který jsme nevybavili k provozu jeho služby?** Plné vlastnictví vytváří smyčku zpětné vazby, díky níž stavitelé opravují hlučná upozornění a navrhují na provozovatelnost, ale uvalené na tým bez zdrojů na humánní rozpis se stává pomalým motorem vyhoření převlečeným za odpovědnost. Přineste mapu, které týmy vlastní které pagery, jak velká je každá rotace po odečtení lidí, kteří nikdy neberou těžké probuzení, a jakou platformu, nástroje a školení má každý tým k dobrému provozu. Protilehlý tah je mezi čistou zásadou univerzálního vlastnictví a neuspořádanou realitou, že některé úrovně potřebují centrální tým SRE nebo platformy, který spoluvlastní nejtěžší práci na spolehlivosti nebo poskytuje mimopracovní krytí. Chcete poctivé zařazení každé služby do plně vlastněné, spoluvlastněné nebo centrálně kryté s pojmenovanou mezerou ve zdrojích u každého týmu, který žádáte o provoz něčeho, co neudrží. U velké nebo veřejné organizace přidejte dodací lhůty nákupu a náboru pro platformní podporu a lidi, které humánní vlastnictví předpokládá, protože tým, který v příslušném okně neumíte obsadit, nastavujete k selhání.

## Pohled podle sektoru

**Startup.** S hrstkou inženýrů je v pohotovosti každý a není kam se schovat s rotací hrdinů. Vzácný čas utraťte za dvě změny, které se nejrychleji zaplatí: smažte upozornění založená na příčinách a lidi probouzejte jen kvůli dvěma SLO, která sledují vaši jádrovou cestu, a ke každému zbývajícímu upozornění připojte jednostránkový runbook. Propracované nástroje a follow-the-sun vynechte; sdílená tabulka, automatická eskalace od primárního k sekundárnímu a tvrdé pravidlo, že špatná noc kupuje volné dopoledne, vás dovedou dál než jakýkoli nákup platformy.

**Malá firma.** Pravděpodobně nemáte vyhrazené SRE a neumíte obsadit noční rotaci, proto se opřete o to, co kupujete, ne stavíte. Upřednostňujte spravované služby a hosting, jejichž poskytovatel nese hluboká infrastrukturní probuzení, a místo vlastní eskalace použijte hostovaný pagingový nástroj. Připravenost rámujte jako krátký kontrolní seznam a hrstku smysluplných upozornění navázaných na to, čeho by si zákazník všiml, a buďte upřímní, že některé služby by člověka v noci budit neměly, když stačí ranní tiket.

**Podnik.** Problémem je konzistence napříč mnoha týmy: sdílená revize produkční připravenosti, společná politika buzení a repozitář runbooků ve správě verzí, aby inženýr přecházející mezi týmy systému pohotovosti hned rozuměl. Zdraví pohotovosti udělejte řízenou metrikou s prahy mimopracovních probuzení, které spouštějí přezkum, standardizujte eskalaci a předávky, aby žádné probuzení tiše nespadlo, a nechte centrální platformový tým spoluvlastnit nejtěžší úrovně. Portfolio rozpisů řiďte tak, jako řídíte portfolio služeb, s daty o dřině, zátěži probuzeními a riziku vyhoření, která krmí pravidelný provozní přezkum.

**Státní správa.** Uspořádání utvářejí pravidla zadávání zakázek, transparentnost a povinnost péče. Zdraví lidí v pohotovosti berte jako formální auditovatelný požadavek a tam, kde je noční obsazení omezené, nasmlouvejte provozního partnera follow-the-sun, aby žádný státní zaměstnanec nebyl běžně buzen ve tři ráno. Každou dokončenou revizi připravenosti uchovávejte jako auditní artefakt, runbooky pište tak, aby je provedl řešitel, který systém nestavěl, protože lidé, kteří ho budou provozovat za pět let, nebudou jeho autory, a sezonní špičku nacvičte herními dny dřív, než ji občané potkají naostro.

## Příklady

**Startup.** Dvanáctičlenný startup spustí první placený produkt a všech šest inženýrů zařadí do týdenní rotace s primárním a sekundárním. V prvním měsíci pager zvoní každou noc, hlavně kvůli upozorněním na CPU a disk, která se sama vyřeší, a dva inženýři začnou potichu hledat práci. Tým se zastaví a postaví to znovu: smaže každé upozornění založené na příčině, definuje dvě SLO pro pokladnu a vyhledávání a budí jen kvůli spalování rozpočtu chyb. Probuzení klesnou ze zhruba čtyřiceti týdně na tři. Přidá jednostránkový kontrolní seznam připravenosti, kterým musí projít každá nová služba, a každý runbook prolinkuje přímo z upozornění. Pohotovost přestane být důvodem odchodů a stane se zvládnutelnou součástí práce a dosáhli toho s tabulkou a disciplínou, ne s drahým nástrojem.

**Podnik.** Globální platební firma provozuje stovky služeb v modelu „kdo staví, ten provozuje“, podpořeném centrálním platformovým týmem, který poskytuje pagingový systém, proces revize připravenosti a sdílený repozitář runbooků ve správě verzí. Každá služba před spuštěním projde zdokumentovanou revizí produkční připravenosti pokrývající SLO, upozorňování, runbooky, kapacitu a návrat. Zdraví pohotovosti je sledovaná metrika: týmy, jejichž mimopracovní probuzení překročí práh, spustí automatický přezkum a platformový tým nabídne spoluvlastnictví práce na spolehlivosti, dokud zátěž neklesne. Herní dny se konají čtvrtletně proti realistickému vstřikování selhání. Protože je standard jednotný a nástroje sdílené, může inženýr přejít mezi týmy a systému pohotovosti hned rozumět a vedení vidí po týmech, zda je lidská zátěž udržitelná.

**Státní správa.** Národní daňový úřad provozuje systém podávání s tvrdými sezonními špičkami a zákonnou povinností zůstat dostupný občanům. Protože je pracovní síla soustředěná v jednom časovém pásmu a noční obsazení omezené, úřad nasmlouvá s provozním partnerem uspořádání follow-the-sun, takže žádný státní zaměstnanec není běžně buzen uprostřed noci, a zdraví a povinnost péče o lidi v pohotovosti bere jako formální požadavek. Každá změna služby před nasazením projde revizí provozní připravenosti a kontrolní seznam se uchovává pro audit. Runbooky se píšou tak, aby je provedl řešitel, který systém nestavěl, protože lidé, kteří ho budou provozovat za pět let, nebudou ti, kdo ho napsali. Během období podávání úřad provádí herní dny na scénář špičkové zátěže, takže řešitelé potkají nápor při nácviku dřív než naostro.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost provozní připravenosti a humánní pohotovosti se projevuje ve dvou účetních knihách: ve spolehlivosti systému a v udržení týmu. Na straně spolehlivosti služby, které projdou revizí připravenosti a nesou upozornění na příznaky, selhávají méně často a zotavují se rychleji, protože runbook existuje, upozornění je smysluplné a řešitel byl nacvičený. Střední doba potvrzení i střední doba obnovy klesají, když probuzení dorazí k připravenému člověku s prolinkovaným runbookem, ne ke zmatenému, který honí kontext. Na lidské straně je pohotovost hlavní příčinou odchodů inženýrů a nahrazení seniorního inženýra stojí mnohonásobek investice, kterou by stálo rozpis opravit. [Profesní vyhoření](https://en.wikipedia.org/wiki/Occupational_burnout), stav chronického pracovního vyčerpání, který Světová zdravotnická organizace uznává jako jev spojený s povoláním, je drahé právě proto, že bere nejzkušenější lidi, ty, kteří systému rozumějí, a vyhání je.

Náklady přijetí jsou převážně jednorázové a skromné. Sepíšete kontrolní seznam připravenosti, přesunete upozornění z příčin na příznaky, runbooky dáte do správy verzí a zavedete metriky zdraví pohotovosti. Opakovaným nákladem je disciplína přezkoumávat upozornění, pořádat herní dny a ctít humánní plánování. Cena zanedbání se potichu skládá: hlučná upozornění plodí únavu, únava plodí zmeškané skutečné incidenty a odchody a každý odchod odnáší provozní znalost, což zvyšuje zátěž těm, kdo zůstávají. Abyste přesvědčili vedení, navažte zdraví pohotovosti na metriky, které už sleduje: četnost a trvání incidentů, dobu do potvrzení, neplánovanou fluktuaci a trend mimopracovních probuzení. Rozpis, jehož mimopracovní probuzení klesají, zatímco systém roste, je přímým dokladem, že vaše investice do spolehlivosti funguje a že vaši inženýři tu budou i příští rok.

## Antivzory a úskalí

- **Rotace hrdinů:** dva či tři lidé potichu pohlcují každé těžké probuzení, takže rozpis vypadá na papíře dobře a zhroutí se ve chvíli, kdy jeden z nich odejde.
- **Buzení podle příčin:** upozorňování na CPU, paměť a disk místo příznaků viditelných uživateli zaplavuje řešitele probuzeními, která člověka nikdy nepotřebovala.
- **Tolerovaná únava z upozornění:** známá hlučná upozornění ponechaná v cestě buzení po měsíce, protože je smazat působí riskantně, dokud řešitelé neignorují všechno.
- **Hniloba runbooků:** dokumenty napsané jednou při spuštění, nikdy neaktualizované a sebejistě chybné, když se jimi ve tři ráno řídí unavený řešitel.
- **Vlastnictví bez podpory:** vnucovat „kdo staví, ten provozuje“ týmu příliš malému na rozpis nebo bez platformy a nástrojů k humánnímu provozu.
- **Divadlo připravenosti:** kontrolní seznam revize vyplněný kvůli průchodu branou, ne aby se opravdu čelilo tomu, jak služba selhává.
- **Spusť a opusť:** dodat službu bez rotace, upozornění a runbooků a mezeru objevit při prvním výpadku.
- **Neměřená zátěž:** žádná data o probuzeních na směnu ani mimo pracovní dobu, takže vyhoření je neviditelné, dokud lidé neodejdou.
- **První probuzení bez nácviku:** zařadit nového inženýra do pohotovosti bez stínování a herního dne a pak se divit, že zamrzne.

## Model zralosti

- **Úroveň 1, Zahájení:** Pohotovost je neformální a reaktivní. Několika lidem se volá, když se věci rozbijí, upozornění se spouštějí podle příčin a jsou hlavně šum, runbooky chybějí nebo jsou zastaralé, služby se spouštějí bez kontroly připravenosti a lidskou zátěž nikdo neměří, dokud někdo nevyhoří nebo neodejde.
- **Úroveň 2, Rozvoj:** Objevují se základní praxe, ale liší se podle týmů. Některé rotace mají definovaného primárního, sekundárního a eskalaci, některá upozornění jsou vyladěná a některé runbooky napsané a kontrolní seznam připravenosti existuje, ale uplatňuje se nekonzistentně. Probuzení se počítají v týmech, které se obtěžují, noční jsou běžná a zaškolení do pohotovosti se improvizuje, místo aby se navrhovalo.
- **Úroveň 3, Standardizace:** Revize připravenosti jsou zdokumentovaný krok před spuštěním vynucovaný napříč týmy. Buzení je založené na příznacích a SLO podle společné politiky, runbooky žijí ve správě verzí a linkují se z upozornění, zaškolení zahrnuje stínování a herní dny, předávky mají strukturovaný formát a eskalace je dost jednotná, aby inženýr přecházející mezi týmy systém hned poznal.
- **Úroveň 4, Řízení:** Pohotovost se měří a řídí proti základním hodnotám. Probuzení na směnu, podíl mimo pracovní dobu, doba potvrzení, četnost eskalací a poměr potvrzení k akci se sledují po týmech a porovnávají s cíli, takže rozpis sklouzávající k vyhoření je vidět dřív, než lidé odejdou, ne potom. Prahy spouštějí přezkum, kvalita upozornění se audituje na dokladech o tom, která probuzení vedla ke skutečné akci, a rozhodnutí o obsazení a vlastnictví pohánějí data, ne anekdoty.
- **Úroveň 5, Orchestrace:** Zdraví pohotovosti je průběžně zlepšovaný výsledek integrovaný napříč organizací. Trendy probuzení a mimopracovních probuzení klesají, jak systém roste, dřina se systematicky automatizuje, follow-the-sun nebo rovnocenné řešení chrání spánek, herní dny a vstřikování selhání jsou rutinou a organizace přizpůsobuje vlastnictví, krytí a standardy připravenosti, jak se učí z každé směny, a převažuje zátěž napříč týmy a regiony, jak se posouvá obraz rizik.

## Náměty k diskusi

1. Jaký je váš současný poměr probuzení, která vedla ke skutečné akci, k probuzením, která se vyřešila sama, a co by stálo ho měřit?
2. Kdyby zítra odešel váš nejznalejší řešitel, které služby by se staly nebezpečnými k provozu a proč?
3. Kde vám „kdo staví, ten provozuje“ dobře slouží a kde je potichu kruté k nedostatečně vybavenému týmu?
4. Kdy jste naposledy sledovali nového inženýra, jak se řídí některým z vašich runbooků v realistických podmínkách, a co se pokazilo?
5. Rostou, nebo klesají vaše mimopracovní probuzení za poslední čtyři čtvrtletí a vlastní někdo to číslo?
6. Která položka revize připravenosti by, kdybyste ji přísně vynucovali, zabránila vašemu poslednímu nepovedenému spuštění?

## Hlavní poznatky

- O připravenosti na pohotovost se rozhoduje před jakýmkoli incidentem, kvalitou upozornění, runbooků a rozpisu, ne hrdinstvím během výpadku.
- Člověka probouzejte jen kvůli naléhavým, akčním a uživateli viditelným problémům; upozorňujte na příznaky a SLO a vše ostatní směrujte do tiketů a dashboardů.
- Rozpisy navrhujte pro lidi se životem: dost velké skupiny, follow-the-sun tam, kde to jde, automatickou eskalaci a dodržovaný čas na zotavení.
- Před spuštěním prokazujte připravenost služeb revizí produkční připravenosti, runbooky držte ve správě verzí a linkujte z upozornění a nacvičujte herními dny.
- Měřte zdraví pohotovosti, zejména mimopracovní probuzení a dobu potvrzení, a zátěž snižujte omezováním dřiny a šumu, ne tím, že po lidech chcete víc vydržet.

## Reference a další četba

- Betsy Beyer, Chris Jones, Jennifer Petoff, and Niall Richard Murphy (eds.), *Site Reliability Engineering: How Google Runs Production Systems*
- Betsy Beyer, Niall Richard Murphy, David K. Rensin, Kent Kawahara, and Stephen Thorne (eds.), *The Site Reliability Workbook: Practical Ways to Implement SRE*
- Rob Ewaschuk, "My Philosophy on Alerting," in *Site Reliability Engineering* appendix
- John Allspaw and Jesse Robbins (eds.), *Web Operations: Keeping the Data on Time*
- Nicole Forsgren, Jez Humble, and Gene Kim, *Accelerate: The Science of Lean Software and DevOps*
- Gene Kim, Jez Humble, Patrick Debois, and John Willis, *The DevOps Handbook*
- Michael T. Nygard, *Release It! Design and Deploy Production-Ready Software*
- World Health Organisation, *ICD-11*, entry on burn-out as an occupational phenomenon
