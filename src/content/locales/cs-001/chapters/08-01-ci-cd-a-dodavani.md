# 8.1 CI/CD a dodávání

## Přehled a motivace

[Průběžná integrace](https://en.wikipedia.org/wiki/Continuous_integration) a [průběžné dodávání](https://en.wikipedia.org/wiki/Continuous_delivery) (CI/CD) jsou pojivem mezi psaním kódu a jeho bezpečným předáním uživatelům. Průběžná integrace znamená, že se každá změna často slučuje do sdílené hlavní větve a pak se automaticky sestaví a otestuje, takže problémy integrace vyplavou za minuty, ne na konci dlouhého vydávacího cyklu. Průběžné dodávání znamená, že každá změna, která projde pipeline, se udržuje v nasaditelném stavu, takže vydání do produkce je obchodní rozhodnutí místo inženýrského shonu. [Průběžné nasazování](https://en.wikipedia.org/wiki/Continuous_deployment) jde o krok dál a automaticky vydává každou prošlou změnu bez lidské brány.

Pro velké týmy na těchto rozdílech ohromně záleží. Když stovky inženýrů commitují do překrývajících se systémů, náklady ruční integrace a ručního testování rostou nelineárně. Sdílená automatizovaná pipeline je jediný praktický způsob, jak dát mnoha přispěvatelům rychlou a důvěryhodnou zpětnou vazbu a zabránit, aby změna jednoho týmu potichu rozbila práci druhého. Pipeline se stává jediným zdrojem pravdy o tom, zda je software zdravý, a vynucuje konzistenci, kterou v měřítku nezaručí žádné množství dokumentace ani dobrých úmyslů.

Podnikové a státní prostředí přidává další rozměr: auditovatelnost a řízení změn. Regulátoři, bezpečnostní pracovníci a auditoři potřebují doklady, že změny byly zrevidovány, otestovány a schváleny a že artefakt běžící v produkci je přesně ten, který byl sestaven a prověřen. Dobře navržená CI/CD pipeline mění tyto povinnosti souladu z papírového břemene v samočinný vedlejší produkt běžného inženýrského postupu. Je-li provedena dobře, dodávání se zrychlí a současně zbezpeční, což je výsledek, na kterém vedení záleží nejvíc.

*Viz také:* kapitola 8.4 (platformové inženýrství a vývojářská zkušenost), kapitola 8.5 (automatizace testů a procesů) a kapitola 7.4 (produktová analytika a experimentování) pro postupy s [příznaky funkcí](https://en.wikipedia.org/wiki/Feature_toggle) (běhové přepínače, které zpřístupní funkci uživatelům bez nového nasazení) a experimentování, které umožňuje progresivní dodávání (postupné vydávání změny při automatickém sledování metrik jejího zdraví).

## Klíčové zásady

- Integrujte malé změny často; dlouhožijící větve jsou nepřítelem průběžné integrace.
- Artefakt sestavte jednou a tentýž artefakt povyšujte všemi prostředími.
- Udělejte z pipeline autoritativní bránu: je-li zelená, změnu lze dodat; je-li červená, práce se zastaví, dokud se neopraví.
- Neúnavně optimalizujte pro rychlou zpětnou vazbu, aby vývojáři zůstali v tahu a vady se zachytily, dokud je kontext čerstvý.
- Automatizujte vše, co se opakuje, včetně testů, bezpečnostních skenů, zřizování a nasazování.
- S definicemi pipeline zacházejte jako s kódem ve správě verzí podléhajícím revizi, ne jako s naklikanou konfigurací v konzoli.
- Navrhujte bezpečná a vratná vydání, aby šlo jakékoli nasazení rychle vrátit.
- Oddělte nasazení (instalaci kódu) od vydání (zpřístupnění uživatelům) pomocí příznaků funkcí.

## Doporučení

### Navrhněte pipeline jako řadu bran kvality

Uspořádejte pipeline do fází, které postupují od levných a rychlých k drahým a důkladným: nejprve kompilace a jednotkové testy, pak integrační testy, bezpečnostní a licenční skenování a nakonec nasazení do stagingu a produkce. Každá fáze je brána, kterou změna musí projít. Brány seřaďte tak, aby nejrychlejší a nejpravděpodobněji selhávající kontroly běžely jako první, takže vývojáři dostanou zpětnou vazbu v co nejkratší době. Smyčku zpětné vazby commitové fáze držte pod deseti minutami, kdekoli to jde. Nad tuto mez vývojáři přepínají kontext a produktivita klesá.

### Sestavte jednou, povyšujte všude

Ve fázi sestavení vytvořte jediný neměnný artefakt a přesně ten povyšujte testem, stagingem a produkcí. Nikdy nesestavujte pro každé prostředí znovu, protože nové sestavení může potichu zavést rozdíly. Konfiguraci lišící se podle prostředí vkládejte při nasazení, nezapékejte ji do samostatných sestavení. Tato praxe vám také umožní s jistotou říct auditorovi, že binárka v produkci je ta, která prošla každou branou.

### Udělejte z pipeline místo vynucování pravidel

Požadované kontroly (schválení revize kódu, prahy pokrytí testy, výsledky bezpečnostních skenů, podepsané commity) zakódujte přímo do pipeline a pravidel ochrany větví. Ruční pravidlo žijící ve wiki se pod tlakem termínu běžně obchází. Pravidlo zakódované v pipeline se uplatňuje jednotně a automaticky na každou změnu.

### Udržujte hlavní větev stále vydatelnou

Používejte trunk-based vývoj, který integruje všechnu práci do jediné sdílené větve s minimem dlouhožijících větví nebo úplně bez nich, případně krátkožijící funkční větve, a nedokončenou práci skrývejte příznaky funkcí, ne dlouhými větvemi. Tím zůstávají konflikty při slučování malé a hlavní větev stále v nasaditelném stavu, což je předpokladem skutečného průběžného dodávání.

### Strategie nasazení volte záměrně

Strategii nasazení slaďte s rizikem a dosahem škody služby:

- **Postupné (rolling)** nasazení nahrazuje instance po částech a je rozumným výchozím řešením pro bezstavové služby.
- **[Modro-zelené (blue-green)](https://en.wikipedia.org/wiki/Blue-green_deployment)** udržuje dvě identická prostředí a přepne provoz najednou, takže poskytuje okamžitou cestu návratu.
- **Kanárková** vydání pošlou malé procento provozu na novou verzi, sledují metriky zdraví a rozšíří ji jen tehdy, jsou-li signály dobré.
- **Příznaky funkcí** oddělují vydání od nasazení a umožňují zapnout funkci konkrétním uživatelům nebo skupinám bez nového nasazení.

### Zaveďte progresivní dodávání s automatickým rollbackem

Progresivní dodávání spojuje kanárková vydání s automatickou analýzou metrik jako míra chyb, latence a saturace. Předem definujte objektivní kritéria zdraví a nechte systém automaticky povýšit nebo vrátit podle těchto signálů. Automatický rollback odstraňuje lidské váhání, které z malého incidentu dělá velký.

### V regulovaných prostředích zajistěte řízení vydání a změn

V regulovaných prostředích veďte lehký, ale skutečný záznam řízení změn. Automaticky zachytávejte, kdo každou změnu schválil, jaké testy proběhly a jaký artefakt byl nasazen. Poradní procesy pro změny používejte u skutečně vysoce rizikových změn, ale jen u nich. Vést každou rutinní změnu přes týdenní komisi ničí hodnotu automatizace. Mířte místo toho na standardní, předem schválené typy změn, které protékají pipeline bez obřadů.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody | Nejlépe sedí |
|---|---|---|---|
| Průběžné dodávání (ruční brána vydání) | Byznys řídí načasování; silné pro regulovaná okna vydání | Vyžaduje disciplínu udržet hlavní větev vydatelnou | Podniky s okny pro změny |
| Průběžné nasazování (plně automatické) | Nejrychlejší zpětná vazba; nejmenší dávky | Vyžaduje vyzrálé testy a observabilitu | Týmy s vysokou důvěrou a frekvencí |
| Modro-zelené | Okamžitý rollback; jednoduchý mentální model | Během přepnutí zdvojnásobí náklady prostředí | Kritické služby potřebující rychlý návrat |
| Kanárek + progresivní dodávání | Omezuje dosah škody; řízené daty | Složité postavit; potřebuje dobré metriky | Velké systémy pro uživatele |
| Příznaky funkcí | Oddělují nasazení od vydání | Dluh příznaků, když se neuklízejí | Týmy bezpečně dodávající nedokončenou práci |

Ústředním kompromisem je rychlost proti kontrole, ale to bývá falešná volba. Vyzrálá automatizace dodává obojí: vydání jsou rychlejší, protože menší, a bezpečnější, protože každé je ověřené a vratné. Skutečnou cenou je počáteční investice do pokrytí testy, observability a inženýrství pipeline plus průběžná disciplína udržovat je zdravé. Organizace, které na této investici šetří, dostanou rychlost bez bezpečí, což je horší než pomalý ruční proces.

## Otázky k diskusi s týmem

1. **Jaký je váš cíl pro dobu zpětné vazby commitové fáze a co se vyškrtne, až sada přeroste deset minut?** Pomalá commitová fáze potichu zabíjí průběžnou integraci, protože vývojáři přestanou čekat na zelenou a začnou změny dávkovat. Číslo rozhodněte hned (tato kapitola obhajuje pod deset minut) a rozhodněte i mechanismus, jak ho držet: paralelní pracovníky, přísnou testovací pyramidu a přesun pomalých integračních kontrol do pozdější fáze. V podnikovém měřítku je to rozhodnutí o platformě, protože stovky inženýrů sdílejí tutéž pipeline a každá přidaná minuta se násobí každým commitem. Přineste na poradu skutečná data: současné trvání pipeline p50 a p95, deset nejpomalejších testů a jak často lidé spouštějí znovu místo čekání. Neumíte-li cíl vyslovit a obhájit čísly, vaše pipeline sklouzává k dávkovému procesu v kostýmu CI.

2. **Jakou strategii nasazení používá každá služba a kdo za tu volbu odpovídá?** Postupné, modro-zelené a kanárkové nasazení nejsou zaměnitelné: různě směňují náklady, rychlost rollbacku a složitost a správná volba závisí na dosahu škody služby. Modro-zelené kupuje okamžitý rollback za cenu zdvojeného prostředí při přepnutí, což se vyplatí u platebního systému a je plýtváním u interního dashboardu. Kanárek omezuje expozici, ale vyžaduje dobré metriky zdraví a víc inženýrství pipeline. U velké nebo regulované krajiny vede ponechání volby zvyku každého týmu k nekonzistenci, která se vynoří během incidentu, proto se dohodněte na výchozích hodnotách pro jednotlivé úrovně služeb a rozhodnutí zaznamenejte. Přineste katalog služeb a u každé označte strategii, cestu návratu a osobu, která o ní rozhoduje.

3. **Jak doložíte, že artefakt v produkci je přesně ten, který prošel každou branou?** Sestavit jednou a povyšovat tentýž artefakt je celá hra auditovatelnosti a rozbije se ve chvíli, kdy někdo sestaví pro prostředí znovu nebo záplatuje běžící stroj. V podnikovém a státním prostředí vás auditor požádá vystopovat běžící binárku k jejímu commitu, revizi a schválením a vy chcete, aby odpověď trvala vteřiny, ne týden. Rozhodněte, jak to vynutíte: neměnnými artefakty, podepsanými obrazy, ověřením podpisu při nasazení a konfigurací vkládanou při nasazení místo zapečenou do samostatných sestavení. Přineste současné mezery, například každou fázi, která sestavuje znovu, každou ruční cestu hotfixu a každé místo, kde konfigurace větví artefakt. Odpověď rozhodne, zda jsou vaše doklady o souladu vedlejším produktem pipeline, nebo ručním shonem před každým auditem.

4. **Když hlavní větev zčervená, co se skutečně zastaví a jak zacházíte s nestabilními testy?** Pipeline je autoritativní branou jen tehdy, když červené sestavení skutečně zastaví práci, přesto mnoho organizací potichu toleruje rozbitou hlavní větev a hromadu občasných selhání, což vývojáře učí spouštět znovu do zelena a dodávat navrch na selhání. U velkého týmu se tato hniloba násobí, protože ignorovaný nestabilní test jednoho týmu se stane výmluvou všech k obejití brány, a udržet důvěru v pipeline je mnohem levnější než ji znovu budovat. Zvažte protilehlé tahy: přísné pravidlo zastavit linku chrání kvalitu, ale jediný špatný commit může zablokovat stovky inženýrů, zatímco mírné pravidlo zachovává propustnost a bránu nahlodává. Přineste doklady: současnou dobu červené hlavní větve, počet testů v karanténě nebo nestabilních, míru opakovaných spuštění a jak často se slučují změny přes neprošlou kontrolu. V podnikovém a státním prostředí jmenujte, kdo vlastní třídění nestabilních testů a kdo má pravomoc zmrazit slučování, protože branu, za jejíž vynucování nikdo neodpovídá, auditoři shledají jako běžně obcházenou.

5. **Jaký je životní cyklus vašich příznaků funkcí a kdo má na starost jejich vyřazení?** Příznaky jsou tím, co vám umožní oddělit nasazení od vydání a skrýt nedokončenou práci, ale každý příznak je větvení v kódu, které se samo neuklidí, a neřízené příznaky se hromadí do podmíněné složitosti, na niž se nikdo neodváží sáhnout. Ve velké krajině je tento dluh nebezpečný, protože zastaralý příznak může potichu blokovat bezpečnostní opravu nebo přepnout netestované cesty kódu do produkce a jeho autor už často odešel jinam. Vyvažte napětí: příznaky vám koupily bezpečné postupné dodávání, takže cílem není méně příznaků, ale disciplinovaný životní cyklus s vlastníkem, očekávanou expirací a nástroji, které vynášejí zastaralé. Přineste na poradu současný inventář: kolik příznaků žije, jak starý je nejstarší, které nemají vlastníka a zda některý dlouhožijící neslouží jako trvalá konfigurace, která patří jinam. U regulovaných prostředí přidejte, kdo smí změnit příznak v produkci a zda se ta změna zaznamenává stejně přísně jako nasazení, protože přepnutí příznaku je vydáním, i když pipeline vůbec neběží.

6. **Kde vede hranice mezi průběžným dodáváním s lidskou branou a plným průběžným nasazováním a kdo stanovuje prahy rollbacku?** Průběžné dodávání nechává člověka řídit načasování vydání, což sedí zákonným oknům pro změny a systémům s velkým dosahem škody, zatímco průběžné nasazování dodává každou prošlou změnu automaticky a pro bezpečnost vyžaduje vyzrálé testy, observabilitu a automatický rollback. U velké nebo regulované organizace je odpověď zřídka jednotná: marketingový web se může nasazovat průběžně, zatímco jádro plateb si drží zdokumentovanou lidskou bránu, a nakreslení této čáry po úrovních služeb brání zbytečnému tření i lehkomyslné automatizaci. Protilehlými hledisky jsou rychlost a velikost dávky proti kontrole a auditovatelnosti plus inženýrské náklady metrik zdraví, které automatický rollback vyžaduje. Přineste doklady: míru neúspěšných změn po službách, střední dobu obnovy, současný rytmus vydávání a objektivní signály (míru chyb, latenci, saturaci), jimž byste důvěřovali povýšit nebo vrátit bez člověka. Ve státním a podnikovém prostředí svažte každou úroveň s tím, kdo vlastní prahy rollbacku a kdo schvaluje jakýkoli posun od vydání s branou k plné automatizaci, aby rozhodnutí bylo záměrné, ne dílem setrvačnosti.

## Pohled podle sektoru

**Startup.** Od prvního dne se opřete o spravované CI/CD: hostovaný runner, jednu pipeline, jeden neměnný obraz a automatické nasazení do stagingu po sloučení. Nestavte infrastrukturu pipeline, kterou pak budete muset udržovat. Příznaky funkcí umožní dvěma nebo třem inženýrům bezpečně slučovat rozpracovanou práci a dodávat několikrát denně a produkční nasazení na jeden klik s rychlým vypnutím příznaku je veškeré řízení změn, které potřebujete, dokud si měřítko nevynutí víc.

**Malá firma.** Bez specializované platformy a inženýra vydání upřednostněte pipeline, kterou vám dává hostitel zdrojového kódu (vestavěné Actions nebo obdobu), a její výchozí strategii nasazení před čímkoli zakázkovým. Volbu koupit, nebo postavit rámujte poctivě: spravovaná pipeline a hostingová platforma s vestavěným rollbackem stojí méně než hodiny inženýra, které sežere zakázkové řešení. Držte to podstatné, tedy sestavit jednou, povyšovat tentýž artefakt a snadný návrat, a mašinerii progresivního dodávání vynechte, dokud ji objem neospravedlní.

**Podnik.** Jádrovým problémem je konzistence napříč mnoha týmy: standardizujte sdílenou šablonu pipeline, která vynucuje revizi, skenování, podepsané neměnné artefakty a strategie nasazení po úrovních, aby se kvalita nelišila tým od týmu. S definicemi pipeline zacházejte jako s revidovaným kódem, doklady řízení změn zachytávejte automaticky a příznaky funkcí a prahy rollbacku spravujte jako řízená aktiva, ne jako soukromý zvyk každého týmu. Odměnou je rychlejší dodávání a auditní doklady vznikající jako vedlejší produkt místo čtvrtletního shonu.

**Státní správa.** Pravidla zadávání zakázek, zákonná okna pro změny a veřejná odpovědnost utvářejí pipeline. U závažných systémů upřednostněte průběžné dodávání se zdokumentovanou lidskou branou vydání před plnou automatizací, rutinní práci klasifikujte jako předem schválené standardní změny a u služeb, na nichž občané během úzkých ročních oken závisejí, udržujte okamžitou cestu návratu (modro-zelenou nebo automatizovaného kanárka). Zajistěte, aby pipeline zaznamenávala, kdo každou změnu schválil, jaké testy proběhly a který artefakt byl nasazen, takže povinnosti transparentnosti a auditu naplní běžný postup, ne ruční papírování.

## Příklady

**Startup.** Čtyřčlenný SaaS startup propojí jedinou pipeline v GitHub Actions, která spustí jednotkové testy, sestaví jeden obraz Dockeru a tentýž obraz automaticky nasadí do stagingu po každém sloučení do hlavní větve. Produkční nasazení je na jeden klik a zakladatelé se opírají o příznaky funkcí, takže mohou slučovat rozpracovanou práci za příznakem, místo aby udržovali větev týdny naživu. Když proklouzne špatné vydání, příznak vypnou za vteřiny a opraví ho v klidu, což maličkému týmu umožňuje dodávat několikrát denně bez vyhrazené osoby pro provoz.

**Podnik.** Globální banka sloučí desítky týmově specifických úloh v Jenkins do standardizované šablony pipeline, kterou dědí každý produktový tým. Šablona vynucuje statickou analýzu, skenování závislostí a podepsaný neměnný artefakt a nasazuje kanárkem s automatickým rollbackem navázaným na prahy míry chyb a latence. Protože se tentýž artefakt povyšuje z testu do produkce a každá brána se zaznamenává, auditoři banky umějí za vteřiny vystopovat jakoukoli produkční binárku k jejímu commitu, revizi a schválení, což nahradilo čtvrtletní ruční sběr dokladů.

**Státní správa.** Národní daňový úřad modernizující systém pro podávání přiznání zavede průběžné dodávání s výslovnou lidskou branou vydání, aby mohl respektovat zákonná okna pro změny v období podávání. Rutinní změny se klasifikují jako standardní předem schválené změny, které automaticky tečou do stagingu. Produkční vydání vyžaduje jediné zdokumentované schválení, které pipeline zaznamená. Modro-zelené nasazení dává úřadu okamžitou cestu návratu, dorazí-li vada do produkce, což je klíčové, když na službě během úzkého ročního okna závisejí miliony občanů.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost investice do CI/CD se projeví kratší dodací dobou změn, nižší mírou neúspěšných změn a rychlejší obnovou po incidentech: metrikami, které výzkum opakovaně spojuje s výkonem dodávání i s organizačními výsledky. Rychlejší a menší vydání snižují koordinační režii, která v měřítku pohlcuje inženýrskou kapacitu, a automatizované ověřování snižuje drahou a morálku ničící práci hašení produkčních vad.

Celkové náklady vlastnictví váží náklady přijetí proti nákladům nepřijetí. Náklady přijetí zahrnují stavbu a údržbu pipelines, rozšiřování pokrytí testy a investice do observability a lidí platformy. Cena nepřijetí je větší, ale méně viditelná: pomalá ruční vydání, bolest integrace, produkční incidenty poškozující pověst a v regulovaných prostředích neúspěšné audity a nápravy. Vedení argument nejlépe rámujte pojmy snížení rizika a kapacity. Automatizace mění vzácný čas seniorních inženýrů z opakované vydávací dřiny na produktovou práci a přitom dělá výpadky vzácnějšími a kratšími.

## Antivzory a úskalí

- **Unikátní pipelines.** Každý tým si ručně staví vlastní pipeline, takže zlepšení a opravy nelze sdílet a kvalita se divoce liší.
- **Nové sestavení pro každé prostředí.** Sestavování znovu v každé fázi ruší záruku „sestav jednou“ a pustí jemné rozdíly do produkce.
- **Ignorovaná červená sestavení.** Tolerování trvale rozbité hlavní větve ničí důvěru v pipeline a normalizuje dodávání navrch na selhání.
- **Neřešené nestabilní testy.** Občasná selhání učí vývojáře spouštět znovu do zelena a ruší smysl brány.
- **Divadlo ručního schvalování.** Komise pro změny, která všechno odklepne, přidává zpoždění bez bezpečí.
- **Dluh příznaků.** Příznaky funkcí, které se nikdy neodstraní, se hromadí do neudržovatelné podmíněné složitosti.
- **Nasazení rovná se vydání.** Spojení obou znamená, že každá změna viditelná uživatelům vyžaduje riskantní nové nasazení.

## Model zralosti

**Úroveň 1: Zahájení.** Sestavování a nasazování jsou z velké části ruční, ad hoc a reaktivní. Integruje se pozdě, vydání jsou vzácná a stresující, rollback znamená ruční nové nasazení staré verze a neexistuje sdílené pojetí brány pipeline.

**Úroveň 2: Rozvoj.** Na každém commitu běží automatizovaná sestavení a jednotkové testy, ale praxe se liší tým od týmu. Nasazení jsou skriptovaná, ale stále se spouštějí a dozorují ručně, některá prostředí jsou konzistentní a artefakty se stále mohou sestavovat znovu v každé fázi. Kde pipeline existuje, bývá unikátní a nesdílitelná.

**Úroveň 3: Standardizace.** Zdokumentovaná standardizovaná šablona pipeline se vynucuje napříč týmy. Povyšuje jediný neměnný artefakt všemi prostředími, uplatňuje automatizované brány kvality a bezpečnosti, kóduje požadované kontroly jako schválení revize a výsledky skenů a automaticky zachytává záznamy o změnách. Strategie nasazení jako kanárek nebo modro-zelené se volí záměrně po úrovních služeb.

**Úroveň 4: Řízení.** Dodávání se měří a řídí proti základním hodnotám. Organizace sleduje dodací dobu změn, frekvenci nasazení, míru neúspěšných změn a střední dobu obnovy, spolu s trváním pipeline p50 a p95, mírou nestabilních testů a opakovaných spuštění a stářím příznaků funkcí. Prahy rollbacku se stanovují z pozorovaných dat o míře chyb, latenci a saturaci, brány se vynucují na základě důkazů, ne zvyku, a každá metrika má vlastníka, který jedná, když se odchýlí od cíle.

**Úroveň 5: Orchestrace.** Dodávání se průběžně zlepšuje a je integrované napříč organizací. Progresivní dodávání s automatickým rollbackem řízeným metrikami je normou, vydání je od nasazení oddělené dobře řízenými příznaky a doklady o souladu vznikají automaticky jako vedlejší produkt. Pipeline se přizpůsobuje, jak se krajina mění, a metriky dodávání vyživují plánování byznysu a rizik, takže investice tečou do nejvýnosnějších zlepšení.

## Náměty k diskusi

- Kde je u vašich nejkritičtějších systémů správná hranice mezi průběžným dodáváním s lidskou branou a plným průběžným nasazováním?
- Jak udržet povinný proces řízení změn smysluplný, aby se nezměnil v divadlo odklepávání?
- Jaké objektivní metriky zdraví mají řídit automatický rollback a kdo vlastní jejich prahy?
- Jak mají platformové týmy vyvažovat standardizované šablony pipeline s legitimními potřebami týmů s neobvyklými požadavky?
- Jaké máte pravidlo a nástroje pro vyřazování příznaků funkcí dřív, než se z nich stane dluh?
- Jak změříte, zda rychlejší dodávání skutečně zlepšuje obchodní výsledky, ne jen dodává víc?

## Hlavní poznatky

- CI, CD a průběžné nasazování jsou odlišné věci; úroveň automatizace volte podle své tolerance k riziku a zralosti.
- Artefakt sestavte jednou a tentýž povyšujte všemi prostředími.
- Navrhněte pipeline jako seřazené brány kvality optimalizované pro rychlou zpětnou vazbu a berte ji jako autoritativní rozhodnutí o dodání.
- Strategie nasazení volte záměrně a zaveďte progresivní dodávání s automatickým rollbackem, abyste omezili dosah škody.
- Vydání od nasazení oddělte příznaky funkcí a řiďte dluh příznaků.
- V regulovaných prostředích zachytávejte doklady řízení změn automaticky, ne ručním papírováním.

## Reference a další četba

- Jez Humble and David Farley, *Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation*.
- Nicole Forsgren, Jez Humble, and Gene Kim, *Accelerate: The Science of Lean Software and DevOps*.
- Gene Kim, Jez Humble, Patrick Debois, and John Willis, *The DevOps Handbook*.
- Gene Kim, Kevin Behr, and George Spafford, *The Phoenix Project*.
- Betsy Beyer, Chris Jones, Jennifer Petoff, and Niall Richard Murphy (eds.), *Site Reliability Engineering*.
- Pete Hodgson, "Feature Toggles (Feature Flags)" (essay).
- ITIL (Information Technology Infrastructure Library), change management guidance.
