# 2.11 Kvalita softwaru

## Přehled a motivace

[Kvalita softwaru](https://en.wikipedia.org/wiki/Software_quality) je to, jak dobře systém splňuje stanovené potřeby a rozumná očekávání. To znamená víc než zda funguje: znamená to, zda je systém spolehlivý, bezpečný, udržovatelný, použitelný, výkonný a vhodný pro svůj účel v čase. Kvalita je širší než testování. Testování (kapitola 2.4) je jedna činnost, která odhaluje vady. Kvalita je celá disciplína budování správné věci dobře a vědění, s důkazy, že jste to udělali. Systém může projít každým testem a přesto být nízké kvality, pokud je neudržovatelný, nepřístupný nebo špatně vhodný pro to, co uživatelé skutečně potřebují.

U velkého týmu nemůže kvalita žít v hlavě jedné osoby ani v návycích jednoho týmu. Stovky inženýrů, více produktů a dlouho žijící systémy potřebují sdílenou definici kvality, výslovné procesy k jejímu zajištění a měření, která říkají, zda se zlepšuje, nebo zhoršuje. Bez toho se „kvalita“ stává vágním přáním, které prohrává každý spor s termínem, a vady se hromadí, dokud se změna nestane pomalou a riskantní.

V podnikovém a státním prostředí sázky stoupají výš. Regulované systémy, systémy kritické pro bezpečnost a systémy obrácené k občanům musí kvalitu prokazovat, ne jen tvrdit: zdokumentované procesy, dohledatelné důkazy a nezávislé ověření jsou často povinné. Špatná kvalita nese přímé finanční, právní a reputační náklady a v některých oblastech ohrožuje lidi. Záměrná disciplína kvality, vystavěná z modelů, procesů, měření a kultury, je to, co mění kvalitu z náhody ve spravovaný výsledek.

## Klíčové zásady

- Kvalita je vhodnost pro účel plus shoda s požadavky; definujte obojí výslovně.
- Kvalita se zabudovává, ne testuje dovnitř; ověřování nachází vady, ale prevence se jim vyhýbá.
- Odlišujte [zajištění kvality](https://en.wikipedia.org/wiki/Quality_assurance) (jsou naše procesy zdravé?) od [kontroly kvality](https://en.wikipedia.org/wiki/Quality_control) (je tento produkt dobrý?).
- Verifikace se ptá „postavili jsme to správně?“; validace se ptá „postavili jsme správnou věc?“
- Měřte kvalitu malou sadou smysluplných metrik; zacházejte s metrikami jako se signály, ne cíli.
- Cena vady roste, čím později se najde, proto posouvejte činnosti kvality dříve.
- Kvalita je vlastnost celé organizace a její kultury, ne brána na konci.

## Doporučení

### Přijměte sdílený model kvality, například ISO/IEC 25010

Dejte své organizaci společný slovník kvality přijetím uznávaného modelu kvality produktu. [ISO/IEC 25010](https://en.wikipedia.org/wiki/ISO/IEC_25010) definuje charakteristiky včetně funkční vhodnosti, výkonové efektivity, kompatibility, použitelnosti, spolehlivosti, bezpečnosti, udržovatelnosti a přenositelnosti. Použijte jej ke konkretizaci kvality: pro každý systém rozhodněte, které charakteristiky záleží nejvíc a co pro každou znamená „dost dobré“. Tyto charakteristiky kvality produktu jsou tytéž **atributy kvality**, které řídí architekturu (kapitola 3.1). Kvalita a architektura jsou dva pohledy na jeden zájem, takže je nechte sdílet jeden seznam priorit místo dvou konkurujících.

### Oddělte zajištění kvality od kontroly kvality

Zacházejte se zajištěním kvality (QA) a kontrolou kvality (QC) jako s odlišnými, ale doplňujícími se činnostmi. QA je zaměřené na proces a preventivní: zlepšuje způsob, jakým se práce dělá, skrze standardy, revize, definice hotového a školení, takže vady se s menší pravděpodobností vůbec objeví. QC je zaměřená na produkt a detekční: kontroluje skutečné pracovní produkty, jako je testování, [revize kódu](https://en.wikipedia.org/wiki/Code_review) a audity, aby zachytila vady, které se dostaly dovnitř. Zralá organizace investuje do obojího, ale nakloní se k QA, protože prevence vad je levnější než jejich hledání a oprava.

### Provozujte výslovné procesy řízení kvality softwaru

Učiňte z kvality řízený proces, ne tichou naději. U významné práce napište plán kvality, který uvádí cílové charakteristiky kvality, činnosti zajištění a kontroly, kritéria přijetí a kdo odpovídá. Vetkejte jej do postupů, které už máte: revize kódu (kapitola 2.5) jako kontrola i způsob sdílení znalostí, strategie testování (kapitola 2.4) jako automatizovaná záchranná síť a [statická analýza](https://en.wikipedia.org/wiki/Static_program_analysis) jako průběžná inspekce. Revidujte data o kvalitě pravidelně a jednejte podle trendů, místo abyste reagovali jen na incidenty.

### Praktikujte verifikaci a validaci jako odlišné disciplíny

Verifikace potvrzuje, že pracovní produkty splňují své specifikace, takže správné vstupy každé fáze dávají správné výstupy, skrze revize, statickou analýzu a testování proti požadavkům. Validace potvrzuje, že hotový systém skutečně splňuje potřeby uživatelů a zamýšlené použití, skrze testování uživateli, akceptační testování, pilotní provozy a zpětnou vazbu z terénu. Potřebujete obojí. Systém může být správný vůči chybné specifikaci (verifikovaný, ale nevalidní), nebo může řešit skutečnou potřebu a přitom obsahovat vady (validní, ale neverifikovaný). V regulovaných prostředích může být vyžadována nezávislá [verifikace a validace](https://en.wikipedia.org/wiki/Verification_and_validation) (IV&V) stranou oddělenou od vývojářů.

### Měřte kvalitu smysluplnými metrikami

Vyberte malou sadu metrik, které odrážejí výsledky kvality a jejich hnací síly, a sledujte je v čase. Užitečná měření zahrnují hustotu vad, míru uniklých vad (vady nalezené v produkci versus před vydáním), střední dobu detekce a opravy, míru selhání změn, signály zdraví kódu jako složitost a duplikace a validační signály jako problémy hlášené uživateli a shoda s přístupností. Vyhněte se okázalým a manipulovatelným metrikám: metrika, která se stane cílem, přestane měřit realitu. Spárujte čísla s kvalitativními signály z revizí a zpětné vazby uživatelů.

### Charakterizujte a řiďte vady systematicky

Zacházejte s vadami jako s daty, ne jen jako s požáry k uhašení. Klasifikujte je podle závažnosti, typu a kořenové příčiny. Sledujte je od objevení po vyřešení. Hledejte vzorce, abyste mohli předcházet opakování. Používejte techniky jako [analýza kořenových příčin](https://en.wikipedia.org/wiki/Root_cause_analysis) a kategorizace vad k rozlišení ojedinělých chyb od systémových slabin. Vracejte, co se naučíte, do QA, skrze aktualizované standardy, přidané testy a vylepšené revize, aby se táž třída vad nevrátila. Vada opravená bez pochopení příčiny je vada, kterou jste pozvali zpět.

### Řiďte cenu kvality záměrně

Pochopte ekonomiku kvality skrze klasické kategorie: náklady prevence (školení, standardy, dobrý návrh, nástroje), náklady hodnocení (revize, testování, audity) a náklady selhání (vnitřní přepracování před vydáním plus vnější selhání nalezená uživateli, která stojí mnohem víc). Posuňte svou investici k prevenci a včasnému hodnocení, protože každý dolar tam se vyhne mnoha dolarům nákladů selhání později. Učiňte tyto náklady viditelnými, aby bylo „nemáme čas na kvalitu“ vidět tím, čím je: volbou utratit víc za selhání.

### Budujte kulturu kvality

Učiňte kvalitu odpovědností všech, vlastněnou týmy, které software staví, místo předání po proudu oddělení QA, které jej kontroluje na konci. Vedoucí by měli odměňovat výsledky kvality, činit bezpečným hlásit vady a téměř-nehody a zacházet s daty o kvalitě jako s nástrojem učení, ne s holí. Přístup bez obviňování k vadám přivádí problémy na světlo brzy. Obviňující je skrývá, dokud nejsou drahé.

## Kompromisy: výhody a nevýhody

| Praxe / volba | Výhody | Nevýhody |
|---|---|---|
| Formální model kvality (ISO 25010) | Sdílený slovník; výslovné priority | Režie při dogmatické aplikaci |
| Silné zajištění kvality (prevence) | Méně vad; nižší celkové náklady | Předběžná investice; pomalejší projev návratnosti |
| Silná kontrola kvality (inspekce) | Zachytí vady, které proklouzly | Drahá; nachází vady pozdě |
| Nezávislá V&V | Vysoká jistota; objektivní | Nákladná; pomalejší; může působit konfrontačně |
| Bohaté metriky kvality | Viditelnost; včasné varování | Riziko manipulace; režie měření |
| Dedikovaný tým QA | Zaměření a odbornost | Může zbavit vývojáře odpovědnosti |
| Kvalita vlastněná týmy | Vlastnictví; rychlá zpětná vazba | Vyžaduje disciplínu a dovednost všude |

Základním kompromisem je investice versus jistota, utvářená načasováním. Prevence stojí peníze nyní, aby se vyhnula větším nákladům selhání později. Ekonomicky správná úroveň kvality tedy není maximum; je to bod, kde mezní náklad další jistoty rovná se nákladu selhání, kterému se vyhne. Tento bod leží vysoko u systémů kritických pro bezpečnost a níže u nízce sázkových interních nástrojů. Druhým opakujícím se napětím je vlastnictví. Centrální skupiny QA budují odbornost, ale mohou vývojářům dovolit odložit odpovědnost. Kvalita vlastněná týmy buduje vlastnictví, ale vyžaduje dovednost a disciplínu všude.

## Otázky k diskusi s týmem

1. **Když se tatáž třída vad objeví podruhé, provedeme analýzu kořenových příčin, nebo ji jen znovu opravíme?** Vada opravená bez pochopení příčiny je vada, kterou jste pozvali zpět, a u velkého týmu se tatáž kořenová příčina může objevit napříč mnoha službami, než někdo spojí body. Zacházení s vadami jako s daty (klasifikovanými podle závažnosti, typu a příčiny, pak těžených pro vzorce) je to, co odděluje tým, který se stává stabilně spolehlivějším, od týmu, který zůstává zaneprázdněn opravováním téže chyby. Přineste na schůzku sledovač vad a hledejte opakující se podpisy: kolik nedávných incidentů sdílí příčinu, kterou jste nikdy neřešili systémově? Odpověď by měla živit prevenci, takže opakující se příčina vede k aktualizovanému standardu, novému sdílenému pomocníku, přidanému testu nebo lepšímu kontrolnímu seznamu revize, protože tak oprava na jednom místě zastaví návrat celé třídy.

2. **Je u nás bezpečné nahlásit vadu nebo téměř-nehodu a co se stane osobě, která ji vznese?** Kvalita je vlastnost kultury a přístup bez obviňování přivádí problémy na světlo brzy, zatímco obviňující je skrývá, dokud nejsou drahé, což v regulovaném systému nebo systému obráceném k občanům může znamenat veřejné selhání nebo pokutu. Nejvíc na tom záleží ve velkém měřítku, kde inženýr nejblíž riziku bývá junior a motivace mlčet je silná. Přineste poctivé signály: zaznamenávají se téměř-nehody a diskutují se, nebo mizí? Pojmenovávají postmortemy příčiny, nebo lidi? Akcí je učinit z dat o kvalitě nástroj učení místo hole, odměňovat lidi, kteří problémy vynášejí na povrch, a vést postmortemy bez obviňování, protože nemůžete předcházet tomu, co se váš tým bojí hlásit.

3. **Může validace skutečně zastavit vydání a kdo drží tuto pravomoc, když se blíží termín?** Verifikace (postavili jsme to správně?) a validace (postavili jsme správnou věc?) jsou odlišné disciplíny a validace má zuby jen tehdy, když neúspěšná kontrola přístupnosti, neúspěšný akceptační test nebo usvědčující uživatelský výzkum mohou skutečně zablokovat dodání. V podnikovém a státním prostředí je to často povinné, někdy skrze nezávislou verifikaci a validaci stranou oddělenou od vývojářů, a „stejně jsme to dodali“ není odpověď, kterou dohledový orgán přijme. Přineste své posledních několik vydání: zastavil někdy nějaký signál kvality skutečně některé z nich, nebo brána vždy ustoupí datu? Pokud validace nikdy vydání nezablokovala, je to dekorace a řešením je zapsat kritéria přijetí předem do plánu kvality, pojmenovat, kdo vlastní rozhodnutí jít/nejít, a dát tomuto rozhodnutí skutečnou pravomoc nezávislou na tlaku dodávek.

4. **Víme skutečně, jaká je naše cena špatné kvality, a záměrně posouváme výdaje od selhání k prevenci?** Cena špatné kvality (COPQ) jsou peníze ztracené na vnitřní přepracování, produkční incidenty, nouzové opravy, zátěž podpory, ztracené uživatele a pokuty a je téměř vždy větší než viditelné výdaje na revize a testování. U velkého týmu jsou náklady selhání rozptýleny po kanálech incidentů, frontách podpory a přepracování, které nikdo nezaznamenává jako přepracování, takže zůstávají neviditelné, dokud je někdo nesečte. Napětí je v tom, že prevence stojí peníze nyní, v rozpočtovém cyklu, aby se vyhnula nákladům selhání, které dopadnou později a na rozpočet někoho jiného, což činí tuto výměnu snadno odložitelnou navždy. Přineste skutečná čísla: počet a cenu incidentů, hodiny přepracování, míru uniklých vad a aktuální rozdělení výdajů mezi prevenci, hodnocení a selhání a pak rozhodněte, zda by se směs měla posunout dříve. U podnikových a státních systémů, kde většina celoživotních nákladů dopadá po prvním vydání, předložte COPQ lidem, kteří drží rozpočet, protože číslo, které dohledový orgán vidí, je mnohem těžší vyměnit než vágní apel na „kvalitu“.

5. **Které z našich metrik kvality se tiše staly cíli a jaké chování nyní řídí?** Metrika, která se stane cílem, přestane měřit realitu: honíte procento pokrytí a dostanete testy psané k pohnutí čísla, ne testy zachycující vady. Ve velkém měřítku je to nebezpečné, protože hlavní dashboard sdílený napříč desítkami týmů nastavuje pobídky všem a manipulovatelná metrika šíří manipulaci všude najednou. Konkurující úvaha je, že měření stále potřebujete, takže odpověď málokdy zní „zahodit metriku“, ale „spárovat ji s protisignálem a číst ji vedle kvalitativních důkazů z revizí a od uživatelů“. Přineste svou současnou sadu metrik a u každé se zeptejte, co by mohl někdo pod tlakem udělat k jejímu pohnutí bez zlepšení kvality a zda jste to viděli nastat. V regulovaných prostředích a prostředích obrácených k občanům buďte obzvlášť ostražití vůči metrikám souladu, které vypadají zeleně, zatímco podkladová validace (přístupnost, skutečné výsledky pro uživatele) nikdy nebyla skutečně provedena, protože auditor nakonec otestuje realitu za číslem.

6. **Kdo u nás vlastní kvalitu: týmy, které píší kód, nebo samostatná skupina na konci, a co skutečně obsazujeme?** Vlastnictví utváří vše navazující, protože silo QA po proudu dovoluje vývojářům odložit odpovědnost za kód, který píší, zatímco kvalita vlastněná týmy buduje vlastnictví za cenu nároku na dovednost a disciplínu v každém týmu. U velkého týmu to není buď-anebo: udržitelným vzorem je obvykle týmy vlastnící kvalitu skrze revizi kódu a automatizované testy, podporované malou centrální skupinou, která udržuje standardy, provozuje zajištění kvality jako zlepšování procesu a koučuje, místo aby kvalitu kontrolovala na konci. Přineste poctivou mapu, kde se práce na kvalitě dnes děje, kdo odpovídá, když vada unikne, a kde skutečně sedí rozpočet a počty lidí versus kde rétorika říká, že kvalita žije. U podnikových a státních organizací přidejte požadavek nezávislé verifikace a validace: některé režimy zajištění vyžadují samostatnou stranu, takže rozhodněte záměrně, které kontroly patří dodávacím týmům a které musí zůstat nezávislé pro splnění auditu.

## Pohled podle sektoru

**Startup.** Rychlost záleží víc než ceremonie, proto pojmenujte dvě nebo tři charakteristiky kvality, které skutečně chrání váš produkt, obvykle spolehlivost a udržovatelnost, a leštění nechte počkat. Vlastněte kvalitu napříč celým týmem revizí kódu a skromnou automatizovanou sadou testů místo zřizování samostatné skupiny QA, kterou nedokážete obsadit. Když se tatáž třída chyb objeví podruhé, věnujte dvacet minut kořenové příčině a přidejte jednoho sdíleného pomocníka plus test, aby prevence zůstala levná a míra selhání změn nízká, zatímco se rychle pohybujete.

**Malá firma.** Bez dedikovaného specialisty na kvalitu a s napjatým rozpočtem se opřete o kvalitu zabudovanou v nástrojích a platformách, které kupujete, místo procesu, který musíte provozovat. Když vybíráte software, berte důkazy kvality dodavatele jako součást nákupu: bezpečnostní postoj, přístupnost, reakce podpory a jak často jejich vydání něco rozbijí. Sledujte hrstku levných, poctivých signálů (produkční incidenty, problémy hlášené zákazníky, čas opravy) místo propracovaného programu metrik, který nemáte komu udržovat.

**Podnik.** Úkolem je konzistence napříč mnoha týmy: přijměte sdílený model kvality jako ISO/IEC 25010, oddělte zajištění kvality (proces) od kontroly kvality (produkt) a provádějte revize ceny kvality, které posouvají výdaje k prevenci. Držte kvalitu vlastněnou dodávacími týmy, podporovanou malou centrální skupinou, která udržuje standardy a dashboardy pro míru uniklých vad, míru selhání změn a trendy zdraví kódu. Standardizujte slovník a brány, aby skupiny přestaly vymýšlet postupy kvality znovu, a přitom nechte týmům prostor splnit tyto laťky po svém.

**Státní správa.** Zadávání zakázek, transparentnost a veřejná odpovědnost nastavují rámec, proto zapište požadavky na kvalitu do smluv a vyžadujte zdokumentované, dohledatelné důkazy kvality místo tvrzení. Očekávejte nezávislou verifikaci a validaci stranou oddělenou od vývojářů, povinnou shodu s přístupností a záznamy o vadách se závažností a kořenovou příčinou udržované jako součást auditní stopy. Hlaste údaje o ceně špatné kvality (přepracování, odvolání, selhání služeb) dohledovým orgánům a dejte validaci skutečnou pravomoc zablokovat vydání, které by selhalo vůči občanům, kteří na něm závisejí.

## Příklady

**Startup.** Pětičlenný startup rozhodne, že pro jeho raný produkt jsou charakteristikami kvality, na kterých záleží, spolehlivost a udržovatelnost, a nechá dokonalé leštění počkat. Kvalitu vlastní celý tým: revize kódu a skromná automatizovaná sada testů jsou kontroly a neexistuje samostatná skupina QA, které by se vady předávaly. Když se tatáž třída chyb objeví podruhé, stráví dvacet minut rychlým pohledem na kořenovou příčinu a přidají jednoho sdíleného pomocníka plus test, takže se přestane opakovat, místo aby se pokaždé ručně opravovala. Tento malý návyk prevence udržuje jejich míru selhání změn nízkou, zatímco se stále rychle pohybují.

**Podnik.** Velká firma finančních služeb přijme ISO/IEC 25010 jako svůj slovník kvality a pro každý produkt zaznamenává cílové úrovně spolehlivosti, bezpečnosti a udržovatelnosti. Týmy vlastní kvalitu: revize kódu a automatizované testy jsou kontroly v pipeline, zatímco malá centrální skupina provozuje QA udržováním standardů a koučováním. Dashboard kvality sleduje míru uniklých vad, míru selhání změn a trendy zdraví kódu. Vady se klasifikují a zjišťují se jejich kořenové příčiny a opakující se příčiny vedou k aktualizacím sdílených knihoven a kontrolních seznamů. Vedení čtvrtletně reviduje data o ceně kvality a posunulo výdaje k prevenci, čímž snížilo jak produkční incidenty, tak cenu jejich oprav.

**Státní správa.** Národní agentura dodávající platformu dávek obrácenou k občanům pracuje pod režimem zajištění, který vyžaduje zdokumentované důkazy kvality. Provozuje formální proces řízení kvality s plánem kvality na vydání plus nezávislou verifikací a validací týmem odděleným od vývojářů. Verifikace kontroluje každý pracovní produkt proti požadavkům dohledatelným k politice. Validace zahrnuje testování shody s přístupností a uživatelský výzkum se skutečnými občany a kterákoli z nich může vydání zablokovat. Vady se sledují se závažností a kořenovou příčinou jako součást auditní stopy a údaje o ceně špatné kvality (přepracování, odvolání a selhání služeb) putují dohledovým orgánům k ospravedlnění pokračující investice do prevence.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratností kvality jsou nižší celkové náklady vlastnictví a stálá rychlost dodávek. Cena kvality má dvě strany. Dobré výdaje, prevence a hodnocení, jsou viditelné a ovladatelné: návrh, standardy, revize, testování a nástroje. Cena špatné kvality (COPQ) je větší, ale často skrytá: vnitřní přepracování, produkční incidenty, nouzové opravy, zákaznická podpora, ztracení uživatelé, regulační pokuty a reputační škody. Studie sahající k Crosbyho „Quality Is Free“ soustavně zjišťují, že celková cena špatné kvality převyšuje cenu jejího předcházení a že vady jsou tím dražší, čím později je zachytíte: problém nalezený v návrhu stojí zlomek téhož problému nalezeného v produkci.

Pro vedení argument nezní „utrácejte víc za kvalitu“. Zní „utrácejte dříve, abyste celkově utratili méně“. Vyčíslete COPQ z vlastních dat (počet a cena incidentů, hodiny přepracování, míra uniklých vad) a ukažte, jak ji prevence a včasné hodnocení snižují. Propojte kvalitu s obchodními výsledky: spolehlivost udržuje zákazníky, udržovatelnost drží budoucí změnu levnou a bezpečnost a přístupnost vás drží mimo právní potíže. V dlouho žijících podnikových a státních systémech, kde většina nákladů dopadá po prvním vydání, dominují celoživotním nákladům rozměry kvality udržovatelnost a spolehlivost. To činí včasnou investici do kvality jedním z rozhodnutí s nejvyšší pákou, která můžete učinit.

## Antivzory a úskalí

- **Kvalita jako závěrečná brána:** kontrola kvality na konci místo jejího zabudování, takže se vady nacházejí, když jsou nejdražší.
- **Pletení testování s kvalitou:** předpoklad, že procházející testy znamenají vysokou kvalitu, s ignorováním udržovatelnosti, použitelnosti a vhodnosti pro účel.
- **QA jako samostatné silo:** tým po proudu, který „vlastní kvalitu“, což vývojářům dovoluje odložit odpovědnost za kód, který píší.
- **Divadlo metrik:** honba za procenty pokrytí nebo počty vad jako cíli, což zve k manipulaci a skrývá skutečnou kvalitu.
- **Verifikace bez validace:** správné postavení specifikace bez kontroly, že specifikace splňuje skutečné potřeby.
- **Žádná analýza kořenových příčin:** oprava vad jednotlivě bez řešení systémové příčiny, takže se táž třída opakuje.
- **Ignorování ceny špatné kvality:** zacházení s kvalitou jako s čistým nákladem, protože náklady selhání jsou skryté a neměřené.

## Model zralosti

**Úroveň 1 (Zahájení).** Kvalita je nedefinovaná a ad hoc. Spoléhá na píli jednotlivců, kontroluje se hlavně ručním testováním na konci a vady se řeší reaktivně, jak se objeví. Neexistuje sdílený model, metriky ani čára mezi zajištěním a kontrolou.

**Úroveň 2 (Rozvoj).** Objevují se základní postupy: revize kódu, automatizované testy a sledovač vad. Některá data o kvalitě se sbírají, ale nerovnoměrně a každý tým to dělá po svém. Kvalita se stále většinou vidí jako testování, prevence je minimální, verifikace probíhá a validace je neformální.

**Úroveň 3 (Standardizace).** Organizace přijme sdílený model kvality (například ISO/IEC 25010), odděluje QA od QC a provozuje procesy řízení kvality s plány kvality a kritérii přijetí, zdokumentované a konzistentně uplatňované napříč týmy. Verifikace a validace jsou odlišné a záměrné a vady se klasifikují a zjišťují se jejich kořenové příčiny podle dohodnutého schématu.

**Úroveň 4 (Řízení).** Kvalita se měří a řídí proti základním hodnotám. Malá sada smysluplných metrik se sleduje v čase (hustota vad, míra uniklých vad, střední doba detekce a opravy, míra selhání změn a signály zdraví kódu jako složitost a duplikace) a cena kvality se vyčísluje napříč prevencí, hodnocením a selháním. Brány přijetí a kvality se vynucují na základě důkazů, ne názoru, trendy se revidují v pevném rytmu a validace může skutečně zablokovat vydání.

**Úroveň 5 (Orchestrace).** Kvalita je průběžně zlepšovaná, kulturně vlastněná disciplína integrovaná s obchodním plánováním a plánováním rizik. Důraz je na prevenci, data o ceně kvality řídí, kam investice míří, a zjištění kořenových příčin systematicky předcházejí opakování. Týmy vlastní kvalitu od začátku do konce, metriky živí průběžné zlepšování a organizace přizpůsobuje svou praxi kvality, jak se mění produkty, rizika a regulace. To odpovídá vyšším úrovním modelů zralosti v kapitole 10.8.

## Náměty k diskusi

- Které charakteristiky kvality ISO/IEC 25010 záleží nejvíc u vašich systémů a co pro každou znamená „dost dobré“?
- Kde se vaše organizace nachází ve směsi výdajů prevence-hodnocení-selhání a měla by se posunout?
- Rozlišujete v praxi verifikaci od validace, nebo obojí spojujete do „testování“?
- Je kvalita vlastněna týmy, které software staví, nebo delegována samostatné skupině, a co by se změnilo, kdybyste ji přesunuli?
- Jaká je vaše skutečná cena špatné kvality a dokázali byste ji změřit dost dobře k podpoře obchodního zdůvodnění?
- Které z vašich metrik kvality jsou skutečné signály a které se staly manipulovatelnými cíli?

## Hlavní poznatky

- Kvalita je širší než testování: je to vhodnost pro účel plus shoda, napříč charakteristikami jako spolehlivost, bezpečnost a udržovatelnost.
- Používejte sdílený model kvality (ISO/IEC 25010), aby byly atributy kvality výslovné a sladěné s architekturou (kapitola 3.1).
- Oddělte zajištění kvality (předcházet, proces) od kontroly kvality (odhalovat, produkt) a nakloňte se k prevenci.
- Praktikujte verifikaci (postavili jsme to správně) a validaci (postavili jsme správnou věc) jako odlišné disciplíny.
- Měřte kvalitu několika smysluplnými metrikami a charakterizujte vady podle závažnosti a kořenové příčiny, abyste předcházeli opakování.
- Řiďte cenu kvality: prevence a včasné hodnocení jsou mnohem levnější než selhání, zejména u dlouho žijících systémů.
- Budujte kulturu kvality bez obviňování, kde týmy vlastní kvalitu, podporovanou revizí kódu (kapitola 2.5) a strategií testování (kapitola 2.4).

## Reference a další četba

- IEEE Computer Society, *SWEBOK Guide (Guide to the Software Engineering Body of Knowledge)*, Software Quality knowledge area.
- ISO/IEC 25010, *Systems and software engineering: Systems and software Quality Requirements and Evaluation (SQuaRE): System and software quality models*.
- ISO/IEC 25000 series (SQuaRE), *Software product quality requirements and evaluation*.
- Philip B. Crosby, *Quality Is Free: The Art of Making Quality Certain*.
- W. Edwards Deming, *Out of the Crisis*.
- Capers Jones and Olivier Bonsignour, *The Economics of Software Quality*.
- Gerald Weinberg, *Quality Software Management*.
- ISO/IEC/IEEE 12207, *Systems and software engineering: Software life cycle processes* (quality assurance and V&V process context).
