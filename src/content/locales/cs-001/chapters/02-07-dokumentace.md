# 2.7 Dokumentace

## Přehled a motivace

[Dokumentace](https://en.wikipedia.org/wiki/Software_documentation) jsou psané znalosti, které lidem umožňují software používat, provozovat a měnit, aniž by museli porozumění skládat jen z kódu. Přichází v mnoha žánrech: jak začít, jak splnit úkol, jak je systém strukturován, jak reagovat na incident, co [API](https://en.wikipedia.org/wiki/API) přijímá a vrací. Každý slouží jinému čtenáři s jinou potřebou. Dobrá dokumentace není volitelná. Je to rozdíl mezi znalostmi, které škálují napříč velkou organizací, a znalostmi, které žijí v hlavách jen několika lidí.

U velkých týmů je dokumentace vaší nejlepší obranou proti riziku klíčové osoby (nebezpečí, když kritické znalosti sedí u jediného nebo několika lidí) a nejrychlejším způsobem zapracování nováčků. Když stovky inženýrů závisejí na systémech, které nepostavili, a lidé neustále přicházejí, přecházejí a odcházejí, organizace může fungovat, jen když jsou znalosti zapsané a snadno dohledatelné. Nezdokumentované systémy se stávají křehkými: bezpečně je mohou měnit jen jejich autoři a když autoři odejdou, organizace ztrácí schopnost udržovat vlastní software. To je jedno z nejčastějších a nejdražších selhání ve velkém měřítku.

Podnikové a státní prostředí sázky dále zvyšuje. Systémy žijí dlouho, takže dokumentace musí sloužit správcům roky, ba desetiletí po odchodu původního týmu. Regulační a auditní režimy často nařizují konkrétní dokumenty jako důkaz kontroly: záznamy architektury, [runbooky](https://en.wikipedia.org/wiki/Runbook) (postupné provozní postupy a postupy reakce na incidenty) a deníky rozhodnutí. Systémy veřejného sektoru předávané mezi dodavateli se zcela spoléhají na dokumentaci, která přenáší znalosti přes hranice smluv. A přesto je dokumentace proslulá sklonem k hnilobě, takže skutečnou výzvou je udržet ji přesnou, jak se software mění.

## Klíčové zásady

- Pište pro konkrétního čtenáře s konkrétní potřebou; různé typy dokumentace slouží různým účelům.
- Držte dokumentaci blízko kódu a zacházejte s ní jako s kódem (dokumentace jako kód).
- Přesnost vítězí nad úplností; malé množství důvěryhodné dokumentace je lepší než velké množství nesprávné.
- Generujte, co se dá generovat; neudržujte ručně to, co nástroj dokáže vyrobit ze zdroje pravdy.
- Aktivně bojujte s hnilobou dokumentace; zastaralé dokumenty jsou horší než žádné, protože zavádějí.
- Učiňte dokumentaci dohledatelnou; nedohledatelná znalost je prakticky nepřítomná.
- Zaznamenávejte rozhodnutí a jejich zdůvodnění, ne jen současný stav.

## Doporučení

### Přijměte dokumentaci jako kód

Držte dokumentaci ve [správě verzí](https://en.wikipedia.org/wiki/Version_control) přímo vedle kódu, který popisuje, pište ji v prostém textovém značkování a revidujte ji týmž procesem pull requestů. Tím zůstane verzovaná, revidovatelná a blízko kódu, takže můžete aktualizovat obojí společně. Publikujte ji automatizovanou pipeline, aby byla vždy k dispozici nejnovější verze. Zacházení s dokumenty jako s kódem přináší stejnou disciplínu, která udržuje kód důvěryhodný: revizi, historii a automatizaci.

### Strukturujte obsah rámcem Diátaxis

Uspořádejte dokumentaci do čtyř odlišných typů, protože jejich míchání neslouží žádnému čtenáři: tutoriály (zaměřené na učení, pro nováčky), návody (zaměřené na úkol, pro konkrétní cíl), reference (zaměřená na informace, přesná a úplná) a vysvětlení (zaměřené na porozumění, proč a kontext). Držte je oddělené a vše se snáze píše, orientuje a udržuje, protože každá stránka má jeden jasný úkol a jednoho jasného čtenáře.

### Udržujte podstatné provozní dokumenty

Dejte každému repozitáři jasný [README](https://en.wikipedia.org/wiki/README) jako vstupní dveře: co to je, jak to sestavit a spustit a kam jít dál. Pište runbooky pro provozní úkoly a reakci na incidenty, aby mohl jednat každý, kdo má pohotovost, ne jen experti. Držte dokumentaci architektury vysvětlující strukturu systému a klíčové komponenty. A poskytněte dokumentaci pro zapracování, která nového inženýra rychle učiní produktivním. To jsou dokumenty, které vám nejvíc chybějí, když tu nejsou.

### Generujte dokumentaci API a changelogy ze zdroje pravdy

Generujte referenční dokumentaci API ze strojově čitelné smlouvy nebo anotací kódu, aby se nemohla rozejít se skutečným rozhraním. Veďte [changelog](https://en.wikipedia.org/wiki/Changelog), ideálně generovaný ze strukturovaných commitů nebo poznámek k vydání, aby konzumenti viděli, co se mezi verzemi změnilo. Jejich automatizace sundá z vašich beder ručně udržovanou dokumentaci nejnáchylnější k hnilobě a udrží ji důvěryhodnou.

### Zaznamenávejte architektonická rozhodnutí

Zachyťte významná architektonická a návrhová rozhodnutí jako lehké, datované záznamy uvádějící kontext, rozhodnutí a jeho důsledky. Tyto záznamy o rozhodnutích uchovávají zdůvodnění, které by se jinak ztratilo, takže budoucí správci vidí, proč je systém takový, jaký je, místo zpochybňování nebo opakování starých chyb. Vyplácejí se zvlášť během dlouhého života podnikových a státních systémů.

### Bojujte s hnilobou dokumentace záměrně

Zacházejte se zastaralou dokumentací jako s vadou. Aktualizujte dokumenty jako součást téže změny, která mění chování, a udělejte z toho očekávání při revizi. Přidělte vlastnictví, aby každý důležitý dokument měl někoho odpovědného. Revidujte vysoce hodnotnou dokumentaci na přesnost čas od času, vyřazujte zastaralé a odstraňte nebo jasně označte vše, čemu už nevěříte. Dokumentace, která hnije nejméně, je živá dokumentace: generovaná nebo testovaná proti samotnému systému.

### Investujte do správy znalostí a dohledatelnosti

Učiňte dokumentaci dohledatelnou dobrým vyhledáváním, jasnou navigací a známým domovem, aby lidé našli, co potřebují, aniž by se museli někoho ptát. Nenechte ji roztříštit do příliš mnoha nesouvisejících wiki a nástrojů. A zachyťte [tichou znalost](https://en.wikipedia.org/wiki/Tacit_knowledge), neformální porozumění žijící ve vláknech chatu a v hlavách lidí, do trvalé, dohledatelné podoby dříve, než se vytratí.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Dokumentace jako kód | Verzovaná, revidovatelná, blízko kódu; nízká hniloba | Vyžaduje disciplínu inženýrů; méně přívětivé pro netechnické autory |
| Wiki / znalostní báze | Snadno se edituje; přístupné všem | Driftuje od kódu; tříští se; tiše hnije |
| Generované dokumenty (API, changelog) | Vždy přesné; nízká údržba | Omezené na to, co zdroj vyjadřuje; potřebuje nástroje |
| Ručně psané vysvětlení | Bohatý kontext a zdůvodnění, které stroje nevyrobí | Pracné; náchylné k zastarávání |
| Struktura Diátaxis | Jasný účel na stránku; snazší orientace a údržba | Předběžné úsilí o strukturování; vyžaduje disciplínu autorů |

Základním kompromisem je úsilí versus přesnost a trvanlivost. Nejlevnější dokumentace na psaní, rychlá stránka wiki, je také nejnáchylnější k hnilobě a roztříštění. Nejtrvanlivější dokumentace, generovaná ze zdroje nebo revidovaná jako kód, stojí předem víc disciplíny, ale zůstává důvěryhodná. Dobré pravidlo: generujte, co můžete, zbytek držte blízko kódu a revidujte jako kód a pracné ručně psané vysvětlení si ušetřete pro zdůvodnění, které mohou poskytnout jen lidé.

## Otázky k diskusi s týmem

1. **Jsou vaše dokumenty odděleny podle potřeby čtenáře, nebo se tutoriály, reference a vysvětlení pletou na jedné stránce?** Tato kapitola doporučuje rozdělení Diátaxis na tutoriály, návody, referenci a vysvětlení a míchání typů uvádí jako antivzor, který neslouží žádnému čtenáři. Ve velkém měřítku potřebují nováček, který se učí systém, a inženýr na pohotovosti hledající přesný fakt různé stránky a jediná smíšená stránka zpomaluje oba. Přineste signál: vyberte nejnavštěvovanější dokumenty a zkontrolujte, zda každý má jeden jasný úkol a jednoho jasného čtenáře. Restrukturalizujte nejhorší případy do odlišných typů, aby se každá stránka snáze psala, orientovala a udržovala aktuální. Tato struktura je to, co činí dokumentaci udržovatelnou, jak organizace roste.

2. **Zachycujete významná architektonická rozhodnutí s jejich zdůvodněním, nebo jen současný stav?** Kapitola doporučuje lehké, datované záznamy o rozhodnutích uvádějící kontext, rozhodnutí a důsledky a poznamenává, že se vyplácejí nejvíc během dlouhého života podnikových a státních systémů. Bez nich správce o roky později nevidí, proč je systém takový, jaký je, takže zpochybňuje rozumné volby nebo opakuje staré chyby. Přineste nedávné těžké rozhodnutí, jehož zdůvodnění žije dnes jen ve vlákně chatu nebo v něčí paměti, jako konkrétní signál. Přijměte krátký formát záznamu o rozhodnutí a učiňte jeho psaní součástí každé významné změny návrhu. Zdůvodnění je přesně ta znalost, kterou mohou poskytnout jen lidé a která hnije nejrychleji, když se nezapíše.

3. **Dokáže každý inženýr na pohotovosti reagovat na incident jen z vašich runbooků, aniž by volal osobu, která systém postavila?** Tato kapitola jmenuje runbooky jako podstatný provozní dokument, aby mohl jednat každý, kdo má pohotovost, ne jen experti, a popisuje státní tým, který mohl systém zdědit jen proto, že runbooky přenesly znalosti přes hranici smlouvy. Riziko klíčové osoby je selhání, před kterým to chrání: když je jediný expert nedosažitelný nebo pryč, nezdokumentovaný postup obnovy promění rutinní incident ve výpadek. Přineste důkazy: vezměte nedávný incident a zkontrolujte, zda by jej runbook sám vyřešil. Pište a testujte runbooky pro postupy, ze kterých mají lidé strach, a zacházejte s runbookem, který nedokáže stát sám, jako s vadou. To je rozdíl mezi obnovou ve 2 ráno a eskalací ve 2 ráno.

4. **Které z vašich referencí API a changelogů jsou generovány ze zdroje pravdy a které se stále udržují ručně a tiše driftují?** Tato kapitola vám říká generovat referenční dokumentaci ze strojově čitelné smlouvy nebo anotací kódu, aby se nemohla rozejít se skutečným rozhraním, a ruční udržování generovatelného obsahu uvádí jako antivzor. U velkého týmu je ručně psaný dokument API, který zaostává za skutečným rozhraním, horší než žádný: každý konzument, který mu důvěřuje, napíše rozbitou integraci a selhání se objeví daleko od zastaralé stránky, která je způsobila. Přineste konkrétní signál: vyberte hrstku nejpoužívanějších rozhraní a porovnejte zveřejněnou referenci se skutečnou smlouvou, abyste zjistili, jak daleko každá ujela. Kde najdete drift, zapojte referenci do buildu, aby se při každé změně regenerovala, a vyřaďte ručně udržovanou kopii. V podnikovém a státním prostředí, kde jsou rozhraní konzumována napříč týmy, dodavateli a hranicemi smluv, které nikdy nevidíte, je autoritativní generovaná reference často jedinou věcí, která integrátorům brání stavět proti fikci.

5. **Kdo vlastní každý vysoce hodnotný dokument a jak byste dnes poznali, že zastaral?** Kapitola bere zastaralou dokumentaci jako vadu a varuje, že nevlastněné dokumenty hnijí, protože jejich aktualizace není ničí práce, zatímco zastaralé dokumenty prezentované jako aktuální ničí důvěru ve všechnu vaši dokumentaci. Ve velkém měřítku nebezpečím není jediná nesprávná stránka, ale pomalá eroze důvěry: jakmile se čtenáři spálí na zastaralých pokynech, přestanou věřit celému korpusu a vrátí se k vyrušování lidí. Přineste mapu vlastnictví svých nejkritičtějších dokumentů a poctivou odpověď, jak se hniloba detekuje, zda rytmem revizí, generováním, testy proti systému, nebo čirou náhodou. Přidělte pojmenovaného vlastníka každému dokumentu, na kterém záleží, a preferujte živou dokumentaci generovanou nebo testovanou, aby se zastarání projevilo mechanicky, ne přes rozpačitého čtenáře. U podnikových a státních systémů, které přežijí své původní týmy, je nevlastněná dokumentace závazek, který vám auditor nebo dědící dodavatel nakonec naúčtuje.

6. **Jak dohledatelná je vaše dokumentace a kolik kritické znalosti stále žije jen ve vláknech chatu a v hlavách lidí?** Tato kapitola říká, že nedohledatelná znalost je prakticky nepřítomná, varuje před roztříštěním dokumentů do příliš mnoha nesouvisejících wiki a nástrojů a nabádá vás zachytit tichou znalost do trvalé, dohledatelné podoby dříve, než se vytratí. Ve velké organizaci se týž fakt často znovuobjevuje, znovu se klade jako dotaz a znovu zodpovídá stokrát, protože nikdo nemůže najít, kde už byl zapsán, a každý odchod odnáší dveřmi nenahraditelný kontext. Přineste důkazy: spočítejte, kolik samostatných domovů dokumentace udržujete, zkuste najít tři důležité fakty jen vyhledáváním a poznamenejte si, kde se skutečné odpovědi ukázaly žít v něčí paměti nebo v zapadlé zprávě. Konsolidujte k známému domovu se skutečným vyhledáváním a jasnou navigací a učiňte zachycování tiché znalosti rutinní součástí práce místo hrdinné záchrany. V kontextech veřejného sektoru a silného outsourcingu, kde systémy putují mezi dodavateli a týmy smlouvou, je dohledatelná psaná znalost jedinou věcí, která předání přežije.

## Pohled podle sektoru

**Startup.** S hrstkou inženýrů a bez rezervy dokumentujte jen to, co by skutečně potřeboval výpadek ve 2 ráno nebo nový zaměstnanec: skutečný README na službu, jeden otestovaný runbook pro nasazení a obnovu, ze kterých se všichni bojí, a pár datovaných poznámek k rozhodnutím, na která byste jinak zapomněli. Generujte dokumentaci API ze smlouvy, abyste ji nikdy neudržovali ručně. Odolejte stavění platformy dokumentace; verzovaná složka značkování vedle kódu stačí, dokud nepocítíte skutečnou bolest.

**Malá firma.** Bez technického pisatele a s napjatým rozpočtem se opřete o dokumentaci, kterou vaše nástroje už generují, a o lehkou dokumentaci jako kód místo obsazeného programu. Rámujte volbu jako koupit versus vytvořit: preferujte platformy, které vyrábějí vlastní aktuální referenci a prohledávatelnou znalostní bázi, před wiki, o kterou se musíte starat ručně. Vzácné úsilí věnujte dvěma nebo třem dokumentům, jejichž absence by zastavila podnikání, a nechte špatnou nebo chybějící stránku spustit opravu vlastnictví.

**Podnik.** Napříč mnoha týmy je problémem konzistence a dohledatelnost: sdílená pipeline dokumentace jako kódu, společná struktura jako Diátaxis, generované reference API a changelogy a záznamy o rozhodnutích uplatňované všude stejně, aby se znalosti netříštily napříč desítkami wiki. Přidělte vlastnictví každému vysoce hodnotnému dokumentu a měřte přesnost, ne jen přítomnost. Berte záznamy architektury, runbooky a deníky rozhodnutí jako auditní důkaz a standardizujte, jak se vyrábějí, aby kontrola nalezla zdokumentovanou, obhajitelnou stopu místo zmatku.

**Státní správa.** Pravidla zadávání zakázek a veřejná odpovědnost činí z dokumentace dodávku, ne zdvořilost. Zapište dokumentaci architektury, runbooky a záznamy o rozhodnutích do smluv jako nařízené artefakty, revidované na přesnost, aby znalosti přežily přechod dodavatele a systém mohl provozovat ten, kdo jej zdědí. Vyžadujte, aby každý oprávněný operátor mohl reagovat na incident jen z runbooku, a držte deníky rozhodnutí jako transparentní veřejný záznam, proč byly volby učiněny. Řídká dokumentace zde není soukromá nepříjemnost; stává se nákladným zpětným inženýrstvím financovaným daňovým poplatníkem.

## Příklady

**Startup.** Pětičlenný startup píše skutečný README pro každou službu a krátký runbook pro jediný postup nasazení a obnovy, ze kterého mají všichni strach, takže výpadek ve 2 ráno nezávisí na probuzení jediného zakladatele, který systém zná. API dokumentaci generují ze smlouvy místo ručního psaní a poznamenají si pár datovaných poznámek vysvětlujících, proč zvolili svou databázi a přístup k autentizaci. Zůstává to lehké, ale znamená to, že šestý a sedmý zaměstnanec se zapracovávají z dokumentů místo vyrušování všech.

**Podnik.** Velká softwarová společnost drží veškerou dokumentaci ve stejných repozitářích jako kód, psanou ve značkování a revidovanou v pull requestech vedle změn, které popisují. Reference API jsou generovány ze smluv služeb, takže nikdy nedriftují. Changelogy jsou generovány ze strukturovaných commitů a záznamy o architektonických rozhodnutích uchovávají zdůvodnění hlavních voleb. Zveřejněný web dokumentace se sestaví automaticky při každém sloučení. Noví inženýři se rychle stávají produktivními, protože příručky zapracování a runbooky jsou aktuální a dohledatelné, a inženýři na pohotovosti se opírají o runbooky místo volání původních autorů.

**Státní správa.** Národní agentura zdědí systém od odcházejícího kontraktora a zcela závisí na dokumentaci, která přenáší znalosti přes hranici smlouvy. Protože předchozí dodavatel udržoval dokumentaci architektury, runbooky a záznamy o rozhodnutích jako nařízené dodávky, nový tým může systém provozovat a upravovat bez původních autorů. Tam, kde byla dokumentace řídká, agentura čelí nákladnému zpětnému inženýrství. Tato zkušenost vede k nové politice: dokumentace je smluvní dodávka, revidovaná na přesnost místo brána jako dodatečný nápad, a runbooky musí umožnit každému oprávněnému operátorovi reagovat na incidenty.

## Obchodní zdůvodnění: motivace, ROI a TCO

Dokumentace se vám vrací v kratší době zapracování, menším riziku klíčové osoby, rychlejší reakci na incidenty a nižších nákladech změn během života systému. Noví inženýři dosahující produktivity za dny místo týdnů, pracovníci na pohotovosti řešící incidenty z runbooku místo eskalace, správci měnící systém s jistotou o roky po jeho postavení: to jsou velké, opakující se úspory, které se kumulují napříč velkou organizací a dlouhou životností systému.

Kolik dokumentace stojí? Úsilí o psaní a údržbu. Kolik stojí *nedokumentování*? Platíte nepřetržitě: v pomalém zapracování, opakovaných dotazech, úzkých hrdlech klíčových osob, pomalejší obnově po incidentech a v extrému v systémech, které nikdo nemůže bezpečně měnit, což vynucuje drahá přepsání nebo zpětné inženýrství. V případě přechodu dodavatele a auditu může chybějící dokumentace nést přímé smluvní náklady a náklady souladu. K přesvědčení vedení vyčíslete dobu zapracování, dobu reakce na incidenty a kolik kritické znalosti sedí v jednotlivých hlavách. Pak rámujte dokumentaci jako kód a generování jako způsoby, jak získat trvanlivou dokumentaci bez odpovídajícího břemene údržby. A zdůrazněte, že nepřesná dokumentace je závazek, takže investice musí zahrnovat její udržování aktuální.

## Antivzory a úskalí

- **Zastaralá dokumentace prezentovaná jako aktuální:** zavádí čtenáře a ničí důvěru ve všechnu dokumentaci.
- **Wiki napsaná jednou:** stránky vytvořené a nikdy neaktualizované, tiše driftující od reality.
- **Roztříštění dokumentace:** znalosti rozptýlené v mnoha nástrojích a wiki, takže nic nelze najít.
- **Míchání typů dokumentace:** tutoriály, reference a vysvětlení promíchané na jedné stránce, neslouží žádnému čtenáři.
- **Ruční udržování generovatelného obsahu:** ručně psané dokumenty API, které se nevyhnutelně rozejdou se skutečným rozhraním.
- **Kmenová znalost:** kritické porozumění držené jen v hlavách lidí a historii chatu, ztracené, když odejdou.
- **Dokumentace jako dodatečný nápad:** psaná na konci, pokud vůbec, místo vedle změny.
- **Žádné vlastnictví:** dokumenty bez odpovědného vlastníka hnijí, protože jejich aktualizace není ničí práce.

## Model zralosti

- **Úroveň 1, Zahájení.** Dokumentace je řídká, rozptýlená a zastaralá a znalosti žijí v hlavách lidí. To, co existuje, bylo napsáno jednou a nikdy se jí nikdo nedotkl, takže výpadek nebo odchod znamená zpětné inženýrství systému.
- **Úroveň 2, Rozvoj.** Klíčové dokumenty existují, například README a několik runbooků, ale udržují se nekonzistentně a hůř se hledají. Některé týmy dokumentují dobře a jiné sotva, a neexistuje sdílené očekávání, co má repozitář nést a kde má žít.
- **Úroveň 3, Standardizace.** Dokumentace jako kód je normou v celé organizaci: společná struktura jako Diátaxis, generované reference API a changelogy, záznamy o rozhodnutích a očekávání při revizi, že se dokumenty mění s kódem, který popisují. Každý vysoce hodnotný dokument má pojmenovaného vlastníka a existuje jeden známý domov se skutečným vyhledáváním.
- **Úroveň 4, Řízení.** Dokumentace se měří, ne jen existuje. Sledujete pokrytí podstatných dokumentů, míru změn dokumentů proti míře změn kódu, dobu zapracování, řešení incidentů jen z runbooků a aktuálnost proti definovanému prahu zastarání a tyto metriky revidujete proti základním hodnotám. Hniloba se zachycuje mechanicky generováním, testy proti systému a kontrolami odkazů a přesnosti a zastaralé stránky se označují nebo vyřazují na základě důkazů, ne náhodou.
- **Úroveň 5, Orchestrace.** Dokumentace se průběžně zlepšuje a integruje napříč organizací: živá, z velké části generovaná nebo testovaná proti systému, vlastněná, dohledatelná a přizpůsobivá. Metriky se vracejí do rozhodnutí, kam investovat, zachycení tiché znalosti je rutinní součástí práce a korpus se aktivně přerozděluje a prořezává, jak se mění systémy, týmy a čtenáři.

## Náměty k diskusi

- Která dokumentace by vaší organizaci nejvíc chyběla, kdyby zítra zmizela, a existuje dnes a zůstává aktuální?
- Jak učiníte aktualizaci dokumentace přirozenou součástí změny kódu místo samostatné povinnosti?
- Kde můžete nahradit ručně psanou dokumentaci generovanou dokumentací svázanou se zdrojem pravdy?
- Jak měříte, zda je vaše dokumentace přesná a používaná, ne jen přítomná?
- Jak by asistenti AI měli změnit způsob, jakým dokumentaci píšete, udržujete a hledáte, a kde mohou zavést věrohodný, ale nesprávný obsah?
- Jak zachytíte tichou znalost dříve, než lidé, kteří ji drží, odejdou?

## Hlavní poznatky

- Zacházejte s dokumentací jako s kódem: verzovanou, revidovanou, blízko zdroje a publikovanou automaticky.
- Strukturujte obsah podle potřeby čtenáře pomocí tutoriálů, návodů, reference a vysvětlení.
- Udržujte vysoce hodnotné podstatné dokumenty: README, runbooky, dokumentaci architektury, zapracování a záznamy o rozhodnutích.
- Generujte dokumentaci API a changelogy, aby se nemohly rozejít se zdrojem pravdy.
- Bojujte s hnilobou vlastnictvím, očekáváními při revizi a prořezáváním; nepřesná dokumentace je horší než žádná.

## Reference a další četba

- Daniele Procida, *Diátaxis* documentation framework
- Andrew Etter, *Modern Technical Writing*
- Anne Gentle, *Docs Like Code*
- Google, *Developer Documentation Style Guide* and Season of Docs guidance (as reference exemplars)
- Michael Nygard, *Documenting Architecture Decisions* (architecture decision records)
- Andrew Hunt and David Thomas, *The Pragmatic Programmer* (on knowledge and documentation)
- *Keep a Changelog* (as a reference convention)
