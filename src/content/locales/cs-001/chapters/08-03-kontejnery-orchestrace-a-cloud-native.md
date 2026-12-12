# 8.3 Kontejnery, orchestrace a cloud-native

## Přehled a motivace

[Kontejner](https://en.wikipedia.org/wiki/OS-level_virtualization) balí aplikaci spolu s jejími závislostmi do jediné přenositelné izolované jednotky. Běží stejně na notebooku, v testovacím prostředí i v produkci. Orchestrační platformy, především [Kubernetes](https://en.wikipedia.org/wiki/Kubernetes), plánují a spravují velké množství kontejnerů napříč flotilami strojů. Řeší umisťování, škálování, zdraví, síť a zotavení. [Cloud-native](https://en.wikipedia.org/wiki/Cloud-native_computing) je širší architektonický styl postavený na těchto základech: aplikace navržené jako volně provázané, nezávisle nasaditelné, horizontálně škálovatelné služby, které předpokládají dynamickou, samoopravnou infrastrukturu.

Velkým týmům kontejnery a orchestrace řeší jeden těžký problém. Potřebujete spolehlivě a efektivně provozovat mnoho služeb od mnoha týmů na sdílené infrastruktuře. Kontejnery dávají každému týmu konzistentní smlouvu o balení a běhu, což posílá do penze selhání typu „u mě to funguje“. Orchestrace skrývá jednotlivé stroje za společný podklad, takže týmy nasazují na platformu, ne na servery. Tato standardizace vám umožňuje provozovat stovky nebo tisíce služeb, aniž by každý tým znovu vynalézal nasazování, škálování a odolnost.

Podnikoví a státní uživatelé získávají přenositelnost, odolnost a cestu pryč od uzamčení. Na oplátku dědí skutečnou složitost a nové bezpečnostní odpovědnosti. Kontejnerová platforma je mocná právě proto, že je programovatelná a dynamická, a to znamená, že ji musíte pečlivě řídit. Původ obrazů, izolace více nájemců, síťová politika a náklady se všechny stávají starostmi na úrovni platformy. Uživatelé z veřejného sektoru stále častěji přidávají požadavky na suverenitu: kontrolu nad tím, kde data sídlí a kdo k nim má přístup. Proto je schopnost provozovat konzistentní zátěže napříč zvolenými prostředími strategickou schopností, ne jen technickým detailem.

## Klíčové zásady

- Aplikace balte jako malé, jednoúčelové, neměnné obrazy kontejnerů.
- Dodržujte hygienu obrazů: minimální základní obrazy, fixované verze, skenování zranitelností a podpisy.
- Kde to jde, navrhujte aplikace jako bezstavové a horizontálně škálovatelné a stav externalizujte.
- Model žádaného stavu orchestrační platformy berte jako zdroj pravdy a nechte ji opravovat samu sebe.
- Mezi nájemci, zátěžemi a jmennými prostory vynucujte izolaci a nejmenší oprávnění.
- Řiďte se zásadami [dvanácti faktorů](https://en.wikipedia.org/wiki/Twelve-Factor_App_methodology), metodikou pro stavbu zahoditelných, horizontálně škálovatelných aplikací s externalizovanou konfigurací, a rozšiřte je o realitu distribuovaných systémů.
- Udělejte z nákladů prvořadou a viditelnou inženýrskou starost, ne dodatečný nápad.
- Upřednostňujte přenositelné abstrakce založené na standardech, abyste si zachovali strategickou flexibilitu.

## Doporučení

### Dodržujte přísnou hygienu obrazů

Obraz kontejneru je vaše základní jednotka důvěry a nasazení, proto s ním podle toho zacházejte. Vycházejte z minimálních důvěryhodných základních obrazů, abyste zmenšili plochu útoku. Fixujte verze závislostí a základních obrazů kvůli reprodukovatelnosti. Každý obraz v sestavovací pipeline skenujte na známé zranitelnosti a ty s kritickými nálezy blokujte. Obrazy podepisujte a podpisy ověřujte při nasazení, aby běžely jen schválené a nezměněné. Udržujte kurátorovaný interní registr zpevněných základních obrazů, ze kterých týmy staví. Tím se dobré bezpečnostní výchozí hodnoty šíří automaticky.

### Používejte vzory Kubernetes, místo abyste je vynalézali znovu

Kubernetes odměňuje týmy, které přijmou jeho zavedené vzory, a trestá ty, které s jeho modelem bojují. Pro žádaný stav používejte deklarativní manifesty. Přidejte sondy zdraví, aby platforma uměla odhalit a nahradit nezdravé instance. Nastavte požadavky a limity zdrojů, aby plánovač mohl zátěže bezpečně skládat. Pro elastickou poptávku používejte horizontální automatické škálování. Pro provozní logiku, která musí běžet nepřetržitě, například správu databáze, rotaci certifikátů nebo slaďování vlastních zdrojů, použijte vzor operátora, který kóduje lidskou provozní znalost do softwaru, jenž sleduje stav a jedná. Odolejte nutkání stavět nad platformou vlastní orchestraci. Upřednostněte nativní konstrukce.

### Víceuživatelský nájem navrhujte záměrně

Když cluster sdílí mnoho týmů, je izolace požadavkem bezpečnosti a spolehlivosti, ne příjemností. Jako hranice nájmu používejte jmenné prostory. Vynucujte kvóty zdrojů, aby žádný nájemce neuměl vyhladovět ostatní. Uplatňujte síťové politiky, které omezí provoz na to, co je výslovně povoleno. Pomocí [řízení přístupu na základě rolí](https://en.wikipedia.org/wiki/Role-based_access_control) (RBAC) omezte, co každý tým smí. U zátěží se silnější potřebou izolace zvažte samostatné clustery nebo silnější sandboxing. Brzy rozhodněte, zda je váš model měkký víceuživatelský nájem (důvěryhodné interní týmy), nebo tvrdý (vzájemně si nedůvěřující zátěže), protože oba vyžadují velmi odlišné kontroly.

### Stavějte cloud-native, dvanáct faktorů a dál

Metodika dvanácti faktorů s výslovnými závislostmi, konfigurací v prostředí, bezstavovými procesy, zahoditelností a dalšími zůstává výbornou základnou pro služby, kterým se na dynamické platformě daří. Rozšiřte ji o další reality distribuovaných systémů. Navrhujte na částečné selhání. Operace udělejte idempotentními a opakovatelnými. Vystavujte zdraví a telemetrii. Observabilitu berte jako vestavěnou vlastnost, ne jako doplněk. Veškerý stav externalizujte do spravovaných datových služeb, aby instance aplikací zůstaly zahoditelné a horizontálně škálovatelné.

### Multicloud, hybridní a suverénní strategie plánujte pragmaticky

Přenositelnost je cenná, ale usilujte o ni s otevřenýma očima. Standardizujte na přenositelných abstrakcích, jako jsou kontejnery, Kubernetes a otevřená API, aby se zátěže mohly v případě potřeby přestěhovat. Vyhněte se ale pasti odmítání každé spravované služby, které směňuje skutečnou produktivitu za hypotetickou přenositelnost. U hybridních a suverénních požadavků navrhujte tak, aby tytéž zátěže a pipelines běžely ve zvoleném regionu, v soukromém datovém centru nebo v suverénním cloudu splňujícím pravidla jurisdikce a rezidence dat. Hranice suverenity a rezidence udělejte výslovné v architektuře i politice.

### Náklady zviditelněte pomocí FinOps

V elastických cloudových prostředích jsou náklady přímým důsledkem inženýrských rozhodnutí, proto dejte inženýrům viditelnost i odpovědnost. Zdroje štítkujte pro rozúčtování. Útraty přiřazujte týmům a službám. Údaje o nákladech ukazujte vedle metrik výkonu. Zátěže dimenzujte správně, automatickým škálováním slaďte kapacitu s poptávkou a nečinné zdroje odeberte. Zaveďte praxi FinOps, která spojuje inženýrství, finance a produkt, aby se cloudové útraty staly sdílenou a průběžnou odpovědností, ne čtvrtletním překvapením.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody | Nejlépe sedí |
|---|---|---|---|
| Kubernetes | Mocný, přenositelný, obrovský ekosystém | Strmá složitost; provozní zátěž | Mnoho služeb ve velkém |
| Spravovaná kontejnerová služba | Méně provozu; rychlejší start | Trochu uzamčení; méně kontroly | Týmy, které chtějí jednoduchost |
| Jeden sdílený cluster | Efektivní využití zdrojů | Těžší izolace; dosah škody | Důvěryhodní interní nájemci |
| Cluster pro každého nájemce | Silná izolace | Vyšší náklady a režie | Nedůvěřující si nebo regulované zátěže |
| Multicloudová přenositelnost | Flexibilita; vyhne se uzamčení | Služby nejmenšího společného jmenovatele | Zmírňování strategického rizika |
| Hluboké spravované služby jednoho cloudu | Maximální produktivita | Závislost na dodavateli | Týmy zaměřené na rychlost |

Zastřešujícím kompromisem je schopnost proti složitosti. Kubernetes a cloud-native architektury přinášejí elasticitu, odolnost a rychlost. Ukládají však značnou provozní a kognitivní zátěž, kterou malé týmy běžně podceňují. Stejně tak honba za plnou [multicloudovou](https://en.wikipedia.org/wiki/Multicloud) přenositelností směňuje produktivitu za možnost volby. Správná odpověď závisí na měřítku a riziku. Velké organizace s mnoha týmy a silnými požadavky na správu si investici obvykle ospravedlní. Menším snahám často lépe poslouží spravované služby, které složitost skryjí.

## Otázky k diskusi s týmem

1. **Podepisujete obrazy a ověřujete podpisy při nasazení a blokuje kritická zranitelnost opravdu sestavení?** Obraz je vaše jednotka důvěry, takže dodavatelský řetězec kolem něj si zaslouží tvrdé brány, ne varování. Rozhodněte, zda smějí běžet jen podepsané a ověřené obrazy, zda skenování kritické nálezy blokuje, nebo jen zaznamenává, a kdo udržuje kurátorovaný registr zpevněných základních obrazů, z nichž týmy staví. U podnikových a státních zátěží je to často požadavek souladu a také nejlepší obrana před tím, aby se do produkce dostala otrávená závislost. Přineste současný stav: jaký podíl běžících obrazů pochází ze zpevněného základu, kolik jich nese nezáplatovaná kritická CVE a zda lze dnes naplánovat jakýkoli nepodepsaný obraz. Nezastaví-li kritický nález nasazení, je váš skener jen dekorace.

2. **Jak požadavky, limity a kvóty zdrojů brání jedné zátěži vyhladovět sousedy, aniž by nechávaly drahou kapacitu nečinnou?** Na sdíleném clusteru může zátěž bez limitů shodit nebo přiškrtit vše kolem a příliš štědré kvóty promarní zisky z využití, které platformu ospravedlňují. Rozhodněte o rozumných výchozích hodnotách, o tom, kdo je ladí, a jak zachytíte zátěže bez nastavených požadavků. Ve velkém je to kontrola spolehlivosti i nákladů, protože správné dimenzování je místem, kde žije velká část úspor FinOps. Přineste data: současné využití clusteru, jak často se zátěže vyhazují nebo přiškrcují a které jmenné prostory nemají kvóty. Cílem je husté a bezpečné balení, proto chybějící limity berte jako vadu, kterou platforma odmítne.

3. **Jaký stav smí žít uvnitř kontejneru a kam jde všechno ostatní?** Odolnost cloud-native závisí na zahoditelných instancích, které platforma může kdykoli přeplánovat, a to platí jen tehdy, žije-li důležitý stav ve spravovaných datových službách, ne na místním disku kontejneru. Pravidlo rozhodněte výslovně, protože stav uložený do kontejneru omylem se při příštím přeplánování stane ztrátou dat. U týmů migrujících starší aplikace je to často nejtěžší část, protože starší služby předpokládají stabilní místní souborový systém. Přineste inventář: které služby zapisují místní stav, které se spoléhají na lepivé relace (sticky sessions) nebo afinitu k uzlu a co by stálo každou externalizovat. Dokud stav není externí, máte kontejnery, které vypadají elasticky, ale ve skutečnosti je nelze přestěhovat.

4. **Když cluster sdílí mnoho týmů, je váš model izolace záměrně zvolený jako měkký, nebo tvrdý nájem a odpovídají kontroly té volbě?** Jmenné prostory oddělují důvěryhodné interní týmy, ale neudrží zátěž aktivně nepřátelskou nebo kompromitovanou a zacházet s měkkým nájmem, jako by byl tvrdý, je bezpečnostní incident čekající na svou chvíli. U každé zátěže rozhodněte, zda nájemcům stačí spravedlivé sdílení, nebo je nutné předpokládat, že si nedůvěřují, a podle toho slaďte kontroly: jmenné prostory, kvóty, síťové politiky a RBAC pro měkký případ, samostatné clustery nebo silnější sandboxing pro tvrdý. U velké organizace toto rozhodnutí přímo řídí náklady, protože cluster pro každého nájemce je mnohem dražší než sdílené jmenné prostory, takže rozpočet izolace chcete vydat jen tam, kde to model hrozeb vyžaduje. Přineste inventář nájemců: které zátěže dnes sdílejí cluster, které obsluhují regulovaný nebo veřejně vystavený provoz a kde je síťová politika stále ve výchozím stavu povolující vše. V podnikovém a státním prostředí je míchání nedůvěřujících si zátěží pod měkkým nájmem přesně tím nálezem, který auditor vytkne, proto hranici pojmenujte dřív, než to udělá on.

5. **Kolik platíte za multicloudovou přenositelnost a budete ji někdy skutečně používat?** Standardizace na kontejnerech, Kubernetes a otevřených API udržuje zátěže přestěhovatelné, ale odmítání každé spravované služby kvůli zachování této možnosti směňuje skutečnou každodenní produktivitu za přenositelnost, kterou organizace možná nikdy neuplatní. Rozhodněte, kde je přenositelnost skutečným požadavkem, například suverénní nebo odchodový závazek, který jste podepsali, a kde je to uklidňující deka, která zpomaluje každý tým. Protilehlým hlediskem je rychlost: hluboké spravované služby dodávají funkce rychleji a architektura nejmenšího společného jmenovatele je trvalá daň každého týmu. Přineste doklady: kterým spravovaným službám jste se vyhnuli a co to stálo na inženýrském čase, zda jste někdy zátěž mezi poskytovateli přestěhovali a k čemu vás smlouvy skutečně zavazují. U státních a regulovaných uživatelů mohou pravidla rezidence dat a suverénního cloudu učinit přenositelnost nesmlouvavou, proto navrhujte tak, aby tytéž manifesty a pipelines běžely v suverénním regionu i v soukromé enklávě, ale buďte upřímní, že je to náklad souladu, ne pojištění zdarma.

6. **Vidí každý tým, co utrácí, a vlastní někdo účet dřív, než se stane překvapením?** Na elastické platformě jsou náklady přímým výstupem inženýrských rozhodnutí, a přesto bez štítků pro rozúčtování a viditelných dashboardů útrata narůstá do společné kasy, za niž se nikdo necítí odpovědný, dokud finance neeskalují. Rozhodněte, jak náklady přiřazujete týmům a službám, kdo je reviduje a zda inženýři vidí náklady vedle metrik výkonu, nebo se o nich dozvědí jednou za čtvrtletí. Napětí je mezi odpovědností a třením: tlačíte-li na náklady příliš, každé rozhodnutí se mění v rozpočtové vyjednávání, ignorujete-li je, nečinné a předimenzované zátěže se potichu hromadí. Přineste čísla: současné útraty po týmech, kolik kapacity je nečinné nebo předimenzované a jak rychle by si někdo všiml splašené zátěže. U podnikových a státních rozpočtů jsou nepřiřazené cloudové útraty selháním správy i skutečným finančním rizikem, proto ustavte praxi FinOps, která dostane inženýrství, finance a produkt do jednoho rozhovoru místo slaďování po události.

## Pohled podle sektoru

**Startup.** Sáhněte po spravované kontejnerové službě, ne po samostatně provozovaném clusteru Kubernetes: s pár službami a bez platformového inženýra jsou řídicí roviny rozptýlením, které si nemůžete dovolit. Balte malé obrazy z minimálního základu, fixujte verze, do sestavení přidejte jedno skenování zranitelností a veškerý stav posuňte do spravované databáze, aby instance zůstaly zahoditelné. Jmenné prostory, operátory a multicloudovou přenositelnost vynechte, dokud nemáte služby a lidi, které je ospravedlní.

**Malá firma.** Bez specialisty na platformu a s úzkým rozpočtem se tvrdě opřete o spravované služby a nechte poskytovatele provozovat orchestraci, kterou byste jinak museli obsadit. Základy kontejnerů berte jako bezpečnostní podlahu: minimální obrazy, fixování verzí a skenování v pipeline dávají většinu ochrany za málo úsilí. Upřednostněte koupi podporované platformy před stavbou vlastní a zachovejte dost přenositelnosti, standardní kontejnery a otevřená API, abyste nebyli v pasti, když se změní ceny nebo podmínky.

**Podnik.** Úkolem je správa platformy napříč mnoha týmy: centrální platformový tým dodávající zpevněné základní obrazy, brány podpisu a skenování, nájem po jmenných prostorech s kvótami, síťovou politiku a RBAC, plus štítky pro rozúčtování a dashboard FinOps. Standardizujte smlouvu o nasazení, aby stovky služeb fungovaly stejně, a bezpečnost, víceuživatelský nájem a náklady řiďte centrálně, zatímco týmy nasazují samoobslužně. Platformový tým financujte řádně, protože poddimenzovaná platforma se stane úzkým hrdlem, na něž čeká celá organizace.

**Státní správa.** Suverenita, rezidence dat a veřejná odpovědnost utvářejí architekturu. Zátěže provozujte na standardních kontejnerech a Kubernetes, aby tytéž pipelines běžely v suverénním regionu i v akreditované enklávě on-premises, a hranice rezidence a přístupu kódujte jako politiku, ne jako konvenci. Obrazy berte z interního zpevněného registru, na nejcitlivější data uplatňujte tvrdý víceuživatelský nájem a zachovejte přenositelnost, která dává odolnost a vyjednávací sílu, protože pravidla zakázek často zakazují uzamčení u jediného dodavatele.

## Příklady

**Startup.** Šestičlenný startup balí své dvě služby do malých obrazů kontejnerů postavených z minimálního základu a provozuje je na spravované kontejnerové službě, ne na vlastním clusteru Kubernetes, takže nikdo nemusí hlídat řídicí roviny. Fixují verze základních obrazů a do sestavení přidávají skenování zranitelností, ale záměrně vynechávají těžší funkce orchestrace, dokud nemají víc než hrst služeb. Stav žije ve spravované databázi Postgres, takže kontejnery zůstávají zahoditelné a platforma je může restartovat nebo škálovat bez jakékoli ztráty dat.

**Podnik.** Telekomunikační firma provozuje několik set [mikroslužeb](https://en.wikipedia.org/wiki/Microservices) na sdílených clusterech Kubernetes. Platformový tým poskytuje zpevněné základní obrazy, vynucuje podepisování a brány zranitelností a izoluje obchodní jednotky do jmenných prostorů s kvótami, síťovými politikami a RBAC. Štítky pro rozúčtování a dashboard FinOps přiřazují útraty jednotlivým produktovým řadám a automatické škálování dimenzuje kapacitu podle poptávky. Produktové týmy nasazují na konzistentní platformu mnohokrát denně, aniž by spravovaly servery. Firma si drží centrální kontrolu nad bezpečností a náklady.

**Státní správa.** Národní zdravotní služba musí uchovávat data občanů uvnitř státních hranic a pod národní právní kontrolou. Zátěže provozuje v suverénním cloudovém regionu na standardních kontejnerech a Kubernetes, takže tytéž pipelines a manifesty běží i v akreditovaném on-premises prostředí pro nejcitlivější data. Hranice rezidence dat a přístupu jsou zakódované jako politika, obrazy pocházejí z interního zpevněného registru a tvrdý víceuživatelský nájem izoluje citlivé zátěže. Přenositelnost mezi suverénním regionem a soukromou enklávou dává službě odolnost a vyjednávací sílu, aniž by obětovala soulad.

## Obchodní zdůvodnění: motivace, ROI a TCO

ROI kontejnerů a orchestrace pochází z vyššího využití zdrojů, rychlejšího a spolehlivějšího nasazování, elastického škálování, které slaďuje útraty s poptávkou, a lepší odolnosti díky samoopravě. Standardizace na společné platformě omezuje duplicitní úsilí mezi týmy a zrychluje zaučení, protože každá služba se řídí stejnou smlouvou o nasazení a provozu.

Analýza TCO musí být upřímná ohledně provozní zátěže. Náklady přijetí zahrnují lidi platformového inženýrství, školení, bezpečnostní nástroje pro obrazy a clustery a průběžné úsilí o provoz samotné platformy. Cena nepřijetí zahrnuje nekonzistentní zakázkové nasazování napříč týmy, špatné využití drahé infrastruktury, křehké ruční škálování a potíže se splněním požadavků na odolnost a suverenitu. Argument pro vedení stojí na měřítku. Pod určitým počtem služeb se složitost nemusí vyplatit a moudřejší je spravovaná služba. V podnikovém a státním měřítku je však řízená cloud-native platforma obvykle nákladově nejefektivnější a nejodolnější základ, za předpokladu, že platformový tým financujete tak, aby ji provozoval pořádně.

## Antivzory a úskalí

- **Tlusté neskenované obrazy.** Nafouklé obrazy z nedůvěryhodných základů nesou zbytečné zranitelnosti a vše zpomalují.
- **Kubernetes na všechno.** Přijetí složitého orchestrátoru pro hrst jednoduchých služeb kupuje složitost bez přínosu.
- **Ignorování limitů zdrojů.** Bez požadavků a limitů může jedna zátěž vyhladovět nebo shodit sousedy.
- **Měkký nájem pro nepřátelské zátěže.** Spoléhat se jen na jmenné prostory při izolaci nedůvěřujících si nájemců je bezpečnostní incident čekající na svou chvíli.
- **Stavové kontejnery omylem.** Ukládání důležitého stavu do zahoditelných kontejnerů vede ke ztrátě dat při přeplánování.
- **Slepota k nákladům.** Brát cloudové útraty jako pevnou režii místo výstupu inženýrství vede ke splašeným účtům.
- **Divadlo přenositelnosti.** Odmítání všech spravovaných služeb kvůli zachování přenositelnosti, kterou organizace nikdy skutečně nevyužije.

## Model zralosti

**Úroveň 1: Zahájení.** Kontejnery se používají ad hoc, pokud vůbec. Obrazy se staví ručně a neskenují, nasazování je ruční a reaktivní a neexistuje sdílená platforma, viditelnost nákladů ani model izolace.

**Úroveň 2: Rozvoj.** Týmy kontejnerizují aplikace a přijímají orchestrátor, ale praxe se mezi skupinami liší. Skenování obrazů, limity zdrojů a podepisování jsou nekonzistentní a náklady ani víceuživatelský nájem se systematicky neřídí.

**Úroveň 3: Standardizace.** Standardizovaná platforma je zdokumentovaná a vynucovaná v celé organizaci: zpevněné základní obrazy, brány podpisu a skenování, nájem po jmenných prostorech s kvótami a síťovou politikou, RBAC a rozúčtování nákladů. Vzory cloud-native a dvanácti faktorů jsou očekávanou normou, ne místní volbou.

**Úroveň 4: Řízení.** Platforma se měří a řídí proti základním hodnotám. Sledujete využití clusteru, podíl běžících obrazů postavených ze zpevněného základu, nezáplatované kritické zranitelnosti, frekvenci nasazení a míru neúspěšných změn, míry vyhazování a přiškrcování a náklady na tým a službu proti rozpočtu. Brány se vynucují podle těchto dokladů: chybějící limity zdrojů a nepodepsané obrazy se automaticky odmítají a odchylka od standardu spouští akci, ne varování.

**Úroveň 5: Orchestrace.** Platforma je samoobslužná a samoopravná, integrovaná napříč organizací a adaptivní. FinOps průběžně dimenzuje a získává zpět kapacitu, přenositelná architektura podporuje hybridní a suverénní požadavky a platforma se neustále zlepšuje z měřeného používání a vyřazuje a nahrazuje komponenty, jak se posouvají zátěže, náklady a obraz rizik.

## Náměty k diskusi

- V jakém měřítku přestává být přijetí Kubernetes složitostí pro ni samu a začíná se vyplácet?
- Kde je u vašich zátěží správná hranice mezi měkkým a tvrdým víceuživatelským nájmem?
- Kolik investovat do multicloudové přenositelnosti oproti produktivitě hlubokých spravovaných služeb?
- Jak dát inženýrům skutečnou odpovědnost za náklady, aniž by se každé rozhodnutí změnilo v rozpočtové vyjednávání?
- Jaký máte model správy základních obrazů a kdo udržuje zpevněný registr?
- Jak požadavky na suverenitu a rezidenci dat utvářejí vaši platformovou architekturu?

## Hlavní poznatky

- Kontejnery standardizují balení a běh; orchestrace standardizuje provoz ve velkém.
- Hygiena obrazů, tedy minimální, fixované, skenované a podepsané obrazy, je základem bezpečnosti.
- Používejte nativní vzory Kubernetes a operátory místo stavby vlastní orchestrace.
- Model víceuživatelského nájmu volte záměrně podle toho, nakolik si zátěže důvěřují.
- Řiďte se dvanácti faktory a rozšiřte je o reality distribuovaných systémů, jako jsou částečné selhání a observabilita.
- S náklady zacházejte jako s inženýrským výstupem a průběžně je řiďte přes FinOps.

## Reference a další četba

- Adam Wiggins, *The Twelve-Factor App* (methodology).
- Brendan Burns, Joe Beda, and Kelsey Hightower, *Kubernetes Up & Running*.
- Bilgin Ibryam and Roland Huß, *Kubernetes Patterns*.
- Cornelia Davis, *Cloud Native Patterns*.
- J.R. Storment and Mike Fuller, *Cloud FinOps*.
- Liz Rice, *Container Security*.
- Cloud Native Computing Foundation (CNCF), cloud-native definition and landscape.
