# 6.8 Hodnocení a testování AI

## Přehled a motivace

Testování běžného softwaru spočívá na uklidňujícím předpokladu: při stejném vstupu vrací program stejný výstup a vy můžete přesně tvrdit, jaký by ten výstup měl být. Umělá inteligence tento předpoklad bourá. Model může tutéž otázku zodpovědět dvěma různými způsoby, oba přijatelnými. Lze ho hodnotit na spektru od chybného po brilantní, ne jen prošel či neprošel. A často neexistuje jediná správná odpověď, proti níž by se dalo tvrdit. Disciplína hodnocení, tedy měření toho, jak dobře se model chová napříč mnoha reprezentativními případy, místo ověřování jednoho výstupu proti jedné očekávané hodnotě, se proto stává páteří každého důvěryhodného systému AI. Když týmy dodají funkce AI, za které se pak stydí, kořenovou příčinou je téměř vždy to, že neměly žádný vážný způsob, jak před vydáním změřit kvalitu.

U velkých týmů je hodnocení tím, co dělá změnu bezpečnou. Budete měnit modely, přepisovat prompty, ladit vyhledávání a přidávat nástroje a každá z těchto změn může potichu zhoršit chování, které jste považovali za pevné. Bez opakovatelného způsobu měření kvality je každá změna hazardem a každou regresi objeví uživatel. Tato kapitola je měřicím protějškem stavebních kapitol: generativní AI a aplikace LLM (kapitola 6.3), agenti AI a agentní systémy (kapitola 6.7) a inženýrství strojového učení a MLOps (kapitola 6.2). Rozšiřuje vaši obecnou strategii testování (kapitola 2.4) do pravděpodobnostního světa.

Podnikové a státní prostředí zvedá sázky ještě výš. Podnik provozující desítky funkcí AI potřebuje sdílenou platformu hodnocení, aby každý tým nevymýšlel známkování od nuly. Státní úřad potřebuje hodnocení zdokumentované a auditovatelné, protože „testovali jsme to“ se musí změnit v „tady je důkaz, datová sada, metrika a schválení“. Hodnocení je místo, kde odpovědná a důvěryhodná AI (kapitola 6.5) přestává být prohlášením o hodnotách a stává se něčím, co můžete ukázat regulátorovi.

## Klíčové zásady

- Hodnocení berte jako prvořadý produkt, ne jako dodatečný nápad přišroubovaný před spuštěním.
- Měřte na reprezentativních datech, která zrcadlí skutečné používání, ne na hračkových příkladech, které modelu lichotí.
- Kombinujte offline hodnocení pro rychlé iterace s online hodnocením pro skutečnost.
- Lidský úsudek berte jako kotvu a proti němu kalibrujte každého automatického hodnotitele.
- Sady hodnocení chraňte před kontaminací, jinak vám čísla budou lhát.
- Hodnocení zapojte do průběžné integrace jako brány, aby kvalita nemohla potichu klesnout.
- Měřte dál i v produkci, protože kvalita se posouvá, i když se kód nemění.

## Doporučení

### Přijměte vývoj řízený hodnocením

Než začnete ladit prompt nebo vybírat model, napište hodnocení. Zrcadlí to vývoj řízený testy: definujete v měřitelných pojmech, co znamená „dobré“, a k tomu pak stavíte. Hodnocení zde znamená datovou sadu vstupů spárovaných s metodou bodování, která pro každý výstup vrací číslo nebo známku. Začněte v malém. Dvacet pečlivě vybraných případů odrážejících skutečný záměr uživatelů porazí tisíc náhodných. Sadu rozšiřujte, jak zjišťujete, kde systém selhává, a každé produkční selhání přidávejte zpět jako trvalý případ, aby se táž chyba nemohla nepozorovaně vrátit.

Vývoj řízený hodnocením mění chování týmu. Když je definice dobrého zapsaná a spustitelná, spory o to, zda změna pomohla, se stávají ověřitelnými, a nejsou otázkou vkusu. Sada hodnocení ať je revidovaný artefakt ve správě verzí, hned vedle promptů a kódu, který měří.

### Oddělte offline a online hodnocení a používejte obě

Offline hodnocení projede pevnou datovou sadu vaším systémem v řízeném prostředí, rychle, levně a opakovatelně, takže můžete porovnat verze dřív, než se cokoli dodá. Online hodnocení měří živý systém se skutečnými uživateli metrikami jako dokončení úkolu, míra eskalace, hodnocení palcem nahoru a dolů a navazující obchodní výsledky. Offline vám řekne, zda je změna nejspíš bezpečná; online vám řekne, zda skutečně fungovala. Potřebujete obě, protože offline sady nikdy realitu nezachytí celou a online signály přicházejí příliš pozdě na to, aby byly vaší jedinou zábranou.

Propojte je do smyčky. Když online metriky klesnou nebo uživatelé označí špatnou odpověď, ten případ zachyťte, označte a zařaďte do offline sady. Experimenty veďte stejným řízeným srovnáním jako u jakékoli produktové změny, což je území produktové analytiky a experimentování (kapitola 7.4). A/B test ukazující, že nový model zvedá úspěšnost úkolů, má větší cenu než jakékoli offline skóre, přesto právě offline skóre vám dovolilo ten test spustit.

### Sestavujte reprezentativní sady hodnocení a chraňte se před kontaminací

Vaše hodnocení je jen tak poctivé jako jeho data. Sestavujte zlaté datové sady, kurátorované kolekce vstupů s prověřenými očekávanými výstupy nebo bodovacími rubrikami, které zrcadlí skutečné rozdělení toho, na co se uživatelé ptají: běžné případy, vzácné, ale kritické případy, adversariální případy a ty, které váš systém momentálně zvládá špatně. Stratifikujte je, abyste mohli číst kvalitu po segmentech, a ne schovávat selhávající kategorii ve slušném průměru. Očekávané odpovědi nechte prověřit doménovými experty, protože zlatá sada postavená na chybných odpovědích je horší než žádná.

Pak tato data chraňte před kontaminací. Kontaminace testovací sady nastává, když se vaše hodnoticí příklady dostanou do trénovacích dat modelu nebo přímo do promptu, takže model vypadá, že si vede dobře, protože odpovědi fakticky viděl. Proto může model brilantně bodovat ve veřejném benchmarku a klopýtnout na vašem skutečném provozu. Část hodnoticích dat držte soukromou a nikdy ji neposílejte třetí straně, které nemůžete důvěřovat. Sady časem obnovujte. Hlídejte si i jemnější únik, kdy vývojáři ručně ladí prompty proti sadě hodnocení, až skóre nic neznamená, což je forma přeučení na test místo skutečného zlepšení. Držte stranou čerstvou sadu, do které se díváte jen občas.

### Volte metriky, které sedí k úkolu

Měření slaďte s tvarem výstupu. U klasifikace a extrakce, kde existuje správný štítek, platí klasické metriky: [přesnost a úplnost (precision a recall)](https://en.wikipedia.org/wiki/Precision_and_recall) (kolik z označených položek bylo správně a kolik ze správných jste našli), [F-míra](https://en.wikipedia.org/wiki/F-score), která je vyvažuje, a přesnost shody. U všeho, kde záleží na sebejisté pravděpodobnosti, měřte [kalibraci](https://en.wikipedia.org/wiki/Calibration_(statistics)), tedy zda je uváděná osmdesátiprocentní jistota správná zhruba v osmdesáti procentech případů, protože dobře kalibrovaný model, který ví, kdy si není jistý, je mnohem bezpečnější než přehnaně sebejistý.

Generativní výstupy jsou těžší. Metriky založené na referenci jako [BLEU](https://en.wikipedia.org/wiki/BLEU) a ROUGE, původně postavené pro strojový překlad a shrnování, porovnávají vygenerovaný text s referenčním počítáním překrývajících se slov a frází. Jsou levné a opakovatelné a jsou slabými zástupci kvality: odměňují povrchové překrytí a trestají správnou odpověď formulovanou jinak než reference. Používejte je jako hrubé regresní signály, ne jako definici dobrého. U otevřených úkolů funguje lépe bodování podle rubriky: definujte výslovná kritéria (je ukotvené, úplné, bezpečné a správně naformátované) a každé obodujte. Rubriky dělají subjektivní kvalitu čitelnou a revidovatelnou.

### Používejte LLM jako soudce, ale kalibrujte ho proti lidem

Ruční známkování generativních výstupů neškáluje, proto týmy stále častěji používají silný [velký jazykový model](https://en.wikipedia.org/wiki/Large_language_model) jako automatického soudce: dají mu vstup, výstup a rubriku a požádají ho o skóre. Tento přístup LLM-as-a-judge je rychlý a překvapivě schopný a nese skutečná zkreslení, která musíte řídit. Soudci mají sklon upřednostňovat delší odpovědi, v párovém srovnání přát první zobrazené možnosti (poziční zkreslení), odměňovat vlastní styl psaní a dají se strhnout plynulým, ale chybným uvažováním. Neošetřený zkreslený soudce vám dá sebejistá, přesná a chybná čísla.

Soudce kalibrujte proti lidským štítkům. Nechte lidi ohodnotit vzorek, pak ověřte, jak dobře s nimi model-soudce souhlasí, a prompt soudce dolaďujte, dokud shoda není dost vysoká na to, aby se jí dalo věřit. Známá zkreslení snižujte záměrně: náhodně měňte pořadí možností, kontrolujte délku a žádejte skóre ukotvené v rubrice s odůvodněním, ne holé číslo. Se soudcem zacházejte jako s měřicím přístrojem, který potřebuje pravidelnou rekalibraci, ne jako s pevným orákulem. Při stavbě soudce zvolte jako výchozí nejschopnější dostupný model, protože slabý soudce je slabé měřítko.

### Pro skutečnost nechte lidi ve smyčce

Lidské hodnocení zůstává kotvou, proti níž se měří každá automatická metrika, proto do něj investujte, aby bylo dobré. Napište jasné anotační pokyny, školte anotátory a měřte shodu mezi anotátory, míru, do jaké nezávislí revizoři dávají témuž případu stejnou známku. Nízká shoda obvykle znamená, že je vaše rubrika nejednoznačná, ne že jsou revizoři nedbalí, proto opravte rubriku. U vysoce sázkových domén používejte kvalifikované experty, ne davové pracovníky, kterým chybí kontext k posouzení právní nebo lékařské odpovědi.

### Red teamingem ověřujte bezpečnost a odolnost

Standardní sady hodnocení měří, zda systém dělá správnou věc na rozumných vstupech. [Red teaming](https://en.wikipedia.org/wiki/Red_team), tedy záměrné útočení na vlastní systém, abyste zjistili, kde se chová špatně, měří, co se děje pod tlakem. Zkoušejte injekci promptu, jailbreaky, nebezpečný obsah, úniky soukromí a zkreslené výstupy. Udělejte z toho opakovatelnou sadu, ne jednorázové cvičení: každý úspěšný útok proměňte v trvalý regresní případ, aby opravená zranitelnost zůstala opravená. Tato práce se přímo napojuje na odpovědnou a důvěryhodnou AI (kapitola 6.5) a v regulovaném prostředí bývá právě důkazem, který uspokojí bezpečnostní revizi.

### Agenty hodnoťte podle úspěšnosti celého úkolu

Agenty, kteří plánují a jednají ve mnoha krocích, nelze posuzovat po jednom výstupu. Záleží na tom, zda uspěl celý úkol: domluvil agent schůzku, vyřešil tiket nebo správně a bezpečně dokončil pracovní postup? Sestavte hodnocení na úrovni úkolů v sandboxovaném prostředí, kde může agent jednat proti realistickým, ale bezpečným přípravkům, a bodujte konečné výsledky i trajektorii, tedy posloupnost kroků a volání nástrojů, jimiž se tam dostal. Správná odpověď dosažená nebezpečnou nebo plýtvavou cestou je stále problém. To je zásadní pro agenty AI a agentní systémy (kapitola 6.7), kde jediná chybná akce může mít skutečné důsledky.

### Zapojte hodnocení do CI a sledujte produkci

Udělejte hodnocení automatickým. Offline sadu spouštějte v [průběžné integraci](https://en.wikipedia.org/wiki/Continuous_integration) (CI) při každé změně promptu, modelu nebo vyhledávání a podmiňujte jí slučování stejně jako jednotkovými testy, což je postup zakořeněný v širší strategii testování (kapitola 2.4). Protože jsou skóre zašuměná, podmiňujte prahy a trendy, místo abyste vyžadovali dokonalý běh, a build nechte selhat, když klíčová metrika klesne pod svou podlahu nebo se zhorší nad stanovenou mez. Pak sledujte produkci: monitorujte signály kvality, rozdělení výstupů a drift vstupů, abyste zachytili pomalou degradaci, kterou offline testy míjejí, což navazuje na postupy observability inženýrství strojového učení a MLOps (kapitola 6.2). Model, který byl přesný při spuštění, může chátrat, jak se svět, který popisuje, pod ním mění.

## Kompromisy: výhody a nevýhody

| Přístup k hodnocení | Výhody | Nevýhody | Nejlépe když |
|---|---|---|---|
| Lidské hodnocení | Nejvyšší věrnost, zachytí nuance | Pomalé, drahé, těžko se škáluje | Skutečnost, vysoké sázky, kalibrace soudců |
| LLM jako soudce | Rychlý, levný, škáluje na velké sady | Zkreslený, potřebuje kalibraci | Časté offline běhy nad generativním výstupem |
| Metriky podle reference (BLEU, ROUGE) | Levné, deterministické, opakovatelné | Slabý zástupce skutečné kvality | Hrubé regresní signály, ne konečné verdikty |
| Klasické metriky (precision, recall, F-míra) | Objektivní, dobře pochopené | Sedí jen na úkoly se správnými štítky | Klasifikace, extrakce, vyhledávání |
| Veřejné benchmarky | Srovnatelné napříč modely, bez nastavení | Kontaminace, špatná shoda s vaším úkolem | Raný užší výběr modelů, ne brány vydání |
| Online hodnocení (A/B, zpětná vazba) | Odráží skutečné uživatele a výsledky | Pomalé, přichází po vystavení | Potvrzení, že změna skutečně pomohla |

Ústředním napětím je rychlost versus věrnost. Lidské hodnocení je nejdůvěryhodnější a nejméně škálovatelné; automatické známkování je opakem. Řešením je vrstvit: na stálé iterace používejte rychlé a levné metody, ukotvujte je pravidelnou kalibrací k lidskému úsudku a plnou lidskou revizi vyhraďte pro nejvíce sázková rozhodnutí a pro ověřování, že levné metriky stále sledují realitu. Druhým napětím je offline pohodlí versus online pravda. Offline sady umožňují rychlý pohyb, ale nikdy plně nezrcadlí produkci, proto silné offline skóre berte jako povolení spustit opatrný online test, ne jako důkaz, že máte hotovo.

## Otázky k diskusi s týmem

1. **Kde je naše laťka „dost dobré“ a kdo vlastní sadu hodnocení, která ji definuje?** Každá funkce AI má implicitní práh kvality, a zůstane-li implicitní, každý inženýr si nastavuje vlastní podle pocitu a spory rozhoduje ten, kdo je v místnosti nejseniornější. Zapsání laťky jako spustitelné sady hodnocení s cílovými skóre po segmentech mění tyto spory v měřitelné otázky. Přineste současnou definici úspěchu, data za ní a poctivou odpověď, kdo ji skutečně udržuje, protože sada bez vlastníka hnije stejně rychle jako jakýkoli jiný neopečovávaný kód. Rozhodněte, zda se laťka liší podle úrovně rizika, protože veřejná právní odpověď by měla překonat vyšší laťku než interní pomůcka k brainstormingu. Odpověď by měla říci, zda dnes někdo může dodat změnu AI bez jakéhokoli měření mezi sebou a uživateli.

2. **Jak víme, že jsou naše hodnoticí čísla poctivá, ne kontaminovaná nebo přeučená?** Skóre je užitečné jen tehdy, předpovídá-li kvalitu v reálném světě, a existuje mnoho způsobů, jak to přestane dělat: data z benchmarku prosakující do tréninku, vývojáři ladící prompty proti testovací sadě, až číslo nic neznamená, nebo zlatá sada postavená na nikdy neověřených odpovědích. Přineste doklady, odkud vaše hodnoticí data pocházejí, kolik z nich je drženo soukromě a jak často se obnovují. Proberte, zda držíte čerstvou odloženou sadu, do které se díváte zřídka, abyste měli alespoň jedno číslo, proti němuž nikdo neoptimalizoval. Neumíte-li vysvětlit, proč by vaše skóre platila i na datech, která model nikdy neovlivnil, měříte vlastní odraz.

3. **Kde zůstávají lidé ve smyčce a jak udržujeme automatické soudce kalibrované podle nich?** LLM jako soudce a referenční metriky umožňují známkovat v měřítku a odchylují se od lidského úsudku způsoby, které nejsou vidět, dokud je nezkontrolujete. Přineste současnou míru shody automatického známkování s lidskou revizí, kdy jste ji naposledy měřili a na která zkreslení (délka, pozice, styl) jste testovali. Rozhodněte, která rozhodnutí vyžadují lidského hodnotitele bez ohledu na cenu, typicky ta s nejvyššími sázkami a ta, která slouží k rekalibraci automatického soudce. Mluvte i o kvalitě anotací, protože soudce kalibrovaný podle nekonzistentních lidských štítků tuto nekonzistenci zdědí. Odpověď by měla přinést harmonogram rekalibrace, ne jednorázové požehnání.

4. **Které změny AI jsou dnes podmíněny hodnocením a které se stále dostávají k uživatelům jen na něčí sebevědomí?** Brána, která běží u některých změn a u jiných ne, dává iluzi bezpečí a skutečné regrese propouští neřízenou cestou: tiché upravení promptu, doladění vyhledávání, zvednutí verze modelu, které nikoho nenapadlo počítat za změnu. U velkého týmu nebezpečí roste s počtem lidí, kteří se mohou dotknout promptu, protože každá neřízená cesta je způsob, jak dodat regresi, kterou žádná datová sada neviděla. Přineste seznam typů změn, které dnes spouštějí offline sadu v průběžné integraci, těch, které ne, a posledních několik incidentů dohledaných k neřízené změně. Rozhodněte, jaký práh a trend brána vynucuje, protože zašuměné skóre vyžaduje podlahu a regresní mez, ne požadavek na dokonalý běh. V podnikovém a státním prostředí navažte bránu přímo na záznam o vydání, aby důkaz, že změna byla změřena, byl součástí auditní stopy, ne screenshot, který někdo jednou udělal.

5. **Kolik na hodnocení utrácíme a odpovídá to riziku každé funkce?** Hodnocení není zadarmo: práce anotátorů, výpočet, který automatičtí soudci pálí při každém běhu, a stálá práce na udržování zlatých sad reprezentativními stojí skutečné peníze a tým, který tyto náklady nikdy nepojmenuje, má sklon buď podinvestovat vysoce sázkovou funkci, nebo pozlatit jednorázovou. Protilehlým tahem je věrnost proti rozpočtu, protože nejdůvěryhodnější metoda, odborná lidská revize, je i nejméně škálovatelná, takže si ji všude nemůžete dovolit a musíte rozhodnout, kde si svou cenu vydělá. Přineste současné náklady na běh hodnocení, hodiny anotací na funkci a poctivou úroveň rizika každého systému, aby místnost viděla, kam peníze jdou a kde žije nebezpečí. U podniku je to nejsilnější argument pro sdílenou platformu hodnocení, která amortizuje anotace a výpočet napříč mnoha týmy; u státního úřadu by se úroveň rizika měla přímo mapovat na hloubku důkazů, které bude dozorový orgán později požadovat.

6. **Když dorazí lepší model, jak rychle dokážeme ověřit, zda pomáhá, a kdo smí přepnout?** Hodnota sady hodnocení se nejostřeji projeví v den, kdy vyjde silnější model, protože tým, který dokáže své zlaté sady a red teamingovou sadu pustit na nový model za odpoledne, může přijmout zlepšení, která tým známkující ručně bude míjet celé měsíce. Napětí je mezi rychlostí a opatrností: chcete se pohnout v den, kdy se objeví lepší model, a nemůžete dovolit, aby výměna potichu zhoršila kategorii odpovědí, kterou váš průměr skrývá. Přineste, jak dlouho dnes trvá plné offline srovnání s novým poskytovatelem, zda jsou vaše sady přenositelné mezi modely a ve kterých segmentech by regrese záležela nejvíc. V regulovaném a veřejném prostředí jmenujte, kdo má pravomoc schválit změnu modelu a jaké zdokumentované důkazy požaduje, protože nezdokumentovaná výměna modelu za rozhodnutím obráceným k občanovi je přesně změna, kterou po vás auditor bude chtít obhájit.

## Pohled podle sektoru

**Startup.** Sestavte nejmenší poctivé hodnocení, jaké zvládnete, a nechte ho růst s produktem. Tabulka dvaceti až čtyřiceti skutečných případů, každý s prověřenou očekávanou odpovědí, spouštěná skriptem před každým sloučením, porazí pro vaši niku jakýkoli veřejný benchmark a skoro nic nestojí. Sdílenou platformu a LLM jako soudce přeskočte, dokud ruční známkování skutečně nebolí, ale od prvního dne vracejte do sady každé selhání nahlášené uživatelem, protože právě tento reflex zabrání téže trapnosti podruhé.

**Malá firma.** Pravděpodobně nemáte specialistu na hodnocení a AI kupujete zabudovanou v nástrojích, takže vaším úkolem je vyžadovat důkazy, ne je stavět. Každého dodavatele se ptejte, jak měřil kvalitu, zda testuje na datech podobných vašim a jak byste si všimli regrese po aktualizaci, kterou jste si nevybrali. Držte malou soukromou sadu vlastních skutečných případů na namátkovou kontrolu nástroje, protože chybná automatická odpověď, která dorazí k zákazníkovi, stojí mnohem víc než minuty, které kontrola zabere.

**Podnik.** Cenou je sdílená platforma hodnocení, aby tucet týmů nevymýšlel známkování každý zvlášť: společné úložiště zlatých sad, offline sady jako brány v průběžné integraci, registrované prompty LLM soudců s jejich skóre kalibrace a online metriky po funkcích. Nad to přidejte správu s úrovněmi rizika, které stanoví požadovanou laťku a schválení před vydáním, takže vysoce sázková funkce překonává vyšší bránu než interní pomůcka. Platforma amortizuje anotace a výpočet napříč týmy, což je nejsilnější důvod ji postavit, místo abyste nechali každou skupinu improvizovat.

**Státní správa.** Hodnocení musí být auditovatelné, ne jen provedené, proto archivujte verzi datové sady, metriky, jméno revizora a schválení jako důkaz odpovědnosti u každého vydání. Red teamingová sada by měla prokázat, že systém odmítá vymýšlet politiku nebo tvrdit právo, které v jeho zdrojích není, a zakázky by měly od dodavatelů vyžadovat zveřejnění, jak model hodnotili, a přenositelnost vašich hodnoticích dat. Když se dozorový orgán zeptá, jak víte, že je nástroj bezpečný, odpovědí musí být datovaný záznam, ne ujištění.

## Příklady

**Startup.** Čtyřčlenná firma stavějící asistenta pro revizi smluv s AI začala tabulkou čtyřiceti skutečných klauzulí, z nichž každou interní právník označil rizikem, které má být zachyceno. Každá změna promptu běžela skriptem proti této sadě před sloučením a skóre se vytisklo v pull requestu. Když uživatelé nahlásili přehlédnutou klauzuli, šla rovnou do tabulky, takže sada rostla s produktem. Jak rostl objem, přidali LLM jako soudce pro hodnocení kvality vysvětlení, ale až po ověření, že na vzorku souhlasí s právníkem. Levné, soukromé a poctivé porazilo pro jejich niku jakýkoli veřejný benchmark.

**Podnik.** Velká banka provozovala tucet funkcí AI napříč podporou, vyhledáváním a interními nástroji a každý tým známkoval jinak. Postavila sdílenou platformu hodnocení: společné místo pro zlaté datové sady, offline sady v CI, registraci promptů LLM soudců s jejich skóre kalibrace a sledování online metrik po funkcích. Nad tím seděla správa s úrovněmi rizika, které stanovily požadovanou laťku a schválení potřebné před vydáním. Nová funkce vysvětlování podvodů nemohla být dodána, dokud nebyla zrevidovaná její sada hodnocení, neprošla red teamingová sada a odpovědný vlastník výsledky nepodepsal. Opětovné využití platformy znamenalo, že se týmy hádaly o svou doménu, ne o to, jak měřit.

**Státní správa.** Úřad veřejného zdraví nasadil asistenta, který zaměstnancům pomáhá odpovídat na dotazy k dávkám ze schválených pokynů. Protože chybná odpověď mohla ovlivnit něčí nárok, hodnocení muselo být auditovatelné. Každé vydání spustilo zdokumentovanou sadu hodnocení pokrývající běžné otázky, okrajové případy a adversariální prompty a výsledky, verze datové sady, metriky a jméno revizora se archivovaly jako důkaz odpovědnosti. Red teamingová sada ověřovala, že systém odmítá vymýšlet politiku nebo tvrdit právo, které v jeho zdrojích chybí. Když se dozorový orgán zeptal, jak úřad věděl, že je nástroj bezpečný, odpovědí byl datovaný záznam, ne ujištění.

## Obchodní zdůvodnění: motivace, ROI a TCO

Hodnocení se zaplatí tím, že dělá každou další investici do AI bezpečnější a rychlejší. Jeho návratnost investice (ROI) se ukazuje jako méně produkčních incidentů, rychlejší iterace, protože týmy mohou měnit prompty a modely s jistotou, a schopnost přijmout lepší modely v den, kdy dorazí, protože umíte dokázat, zda pomáhají. Nejjasnější způsob, jak ho ocenit, je cena jeho absence: jediná veřejná halucinace, zkreslený výstup nebo únik dat mohou stát na nápravě, ztracené důvěře a regulační expozici mnohem víc než roky hodnoticí infrastruktury. Je to rozdíl mezi tím, najít regresi v CI zadarmo, a najít ji v novinách.

Celkové náklady vlastnictví (TCO) jsou skutečné a stojí za to je pojmenovat. Platíte za práci anotátorů, za výpočet, který spotřebují automatičtí soudci, a za průběžnou práci na udržování sad reprezentativními, jak se posouvá používání. V podnikovém měřítku sdílená platforma většinu amortizuje napříč mnoha týmy, což je nejsilnější argument postavit jednu, místo abyste nechali každou skupinu improvizovat. Vedení přesvědčujte spojením konkrétního rizika (cena jedné špatné veřejné odpovědi ve vaší doméně) s konkrétní schopností (rychlost bezpečného přijetí každého nového modelu) a rámováním hodnocení jako kontroly, která organizaci umožňuje pohybovat se rychle, aniž by se pohybovala bezhlavě.

## Antivzory a úskalí

- **Dodávání podle pocitu.** Posuzování změn AI ručním zkoušením pár promptů, bez datové sady a opakovatelného skóre.
- **Divadlo benchmarků.** Důvěra v silné veřejné skóre jako důkaz, že systém sedí na váš úkol, s ignorováním kontaminace a nesouladu rozdělení.
- **Přeučení na sadu hodnocení.** Ladění promptů proti téže pevné sadě, až je číslo vysoké a bezcenné, bez čerstvé odložené sady.
- **Nekalibrovaní soudci.** Nasazení LLM jako soudce a důvěra v jeho skóre bez ověření shody s lidskými hodnotiteli.
- **Uctívání metrik.** Optimalizace BLEU nebo ROUGE, jako by šlo o kvalitu, a dodávání horších odpovědí, které se náhodou překrývají s referenčním textem.
- **Jednorázový red teaming.** Útok na systém jednou před spuštěním bez proměny nálezů v trvalé regresní testy.
- **Sebevědomí jen z offline.** Víra, že dobré offline skóre znamená, že funkce funguje, bez online měření skutečných výsledků.
- **Osiřelé sady hodnocení.** Datové sady, které nikdo nevlastní, nikdy nevstřebávají produkční selhání a pomalu přestávají odrážet realitu.

## Model zralosti

- **Úroveň 1, Zahájení:** Změny AI se posuzují ručně na pár příkladech, reaktivně, když se někdo náhodou zneklidní. Neexistuje datová sada, opakovatelné skóre ani brána. Regrese nacházejí uživatelé a nikdo neumí říci, zda je systém lepší, nebo horší než minulý měsíc.
- **Úroveň 2, Rozvoj:** Některé týmy udržují malé zlaté sady a před velkými změnami je ručně spouštějí a existuje pár klasických nebo referenčních skóre. Důležité funkce procházejí lidskou revizí, ale známkování je mezi týmy nekonzistentní, hodnocení není automatizované ani jako brána a každá skupina to dělá jinak.
- **Úroveň 3, Standardizace:** Offline sady běží v průběžné integraci při každé změně promptu, modelu nebo vyhledávání a podmiňují slučování podle jedné zdokumentované praxe v celé organizaci. LLM jako soudce je kalibrovaný proti lidským štítkům, red teaming je opakovatelná sada a datové sady mají vlastníky, verze, krmí se produkčními selháními a aktivně se chrání před kontaminací.
- **Úroveň 4, Řízení:** Hodnocení se měří a řídí daty proti základním hodnotám. Míry shody soudce s člověkem, míry úspěšnosti v red teamingu, skóre po segmentech, online úspěšnost úkolů a drift se sledují v čase a slučování se podmiňuje prahy a regresními mezemi, ne jediným dokonalým během. Náklady anotací a výpočtu na běh se rozpočtují po funkcích, rekalibrace probíhá podle harmonogramu a každý výsledek má odpovědného vlastníka a schválení.
- **Úroveň 5, Orchestrace:** Sdílená platforma hodnocení slouží celé organizaci a offline a online hodnocení tvoří průběžnou smyčku navázanou na obchodní výsledky. Nové modely se ověřují proti přenositelným sadám v den, kdy dorazí, portfolio se přizpůsobuje, jak se posouvá používání a riziko, důkazy z hodnocení jsou auditovatelné pro regulátory a dozor a poučení ze selhání jednoho týmu proudí do sad všech týmů.

## Náměty k diskusi

1. Jak rozhodnete, kdy je offline skóre dost silné, aby ospravedlnilo online experiment, a kdy ne?
2. Jaký je pro váš profil rizika správný poměr lidského hodnocení a automatického známkování a jak často byste ho měli přehodnocovat?
3. Když se veřejný benchmark a vaše soukromá sada neshodnou, který model je lepší, čemu věříte a proč?
4. Jak udržet sadu hodnocení reprezentativní, když se posouvá chování uživatelů, aniž by se nafoukla do něčeho příliš pomalého pro CI?
5. Co patří do red teamingové sady pro vaši doménu a kdo je kvalifikovaný útoky navrhnout?
6. Jak hodnotit trajektorii agenta, nejen jeho konečnou odpověď, aniž byste se utopili v nákladech na známkování každého kroku?

## Hlavní poznatky

- Hodnocení AI se liší od testování softwaru, protože výstupy jsou nedeterministické a zřídka existuje jediná správná odpověď, takže měříte kvalitu napříč reprezentativními případy, místo abyste tvrdili přesné hodnoty.
- Praktikujte vývoj řízený hodnocením: nejprve definujte měřitelnou kvalitu, pak k ní stavte a každé produkční selhání vracejte do sady.
- Vrstvěte metody podle rychlosti a věrnosti: levné automatické známkování na stálé iterace, lidský úsudek jako kotvu a kalibraci, která je drží v souladu.
- Chraňte se před kontaminací a přeučením, jinak vám čísla budou lichotit, zatímco skutečný systém zklame uživatele.
- Zapojte offline hodnocení do CI jako bránu a sledujte kvalitu a drift v produkci, protože model, který byl dobrý při spuštění, může chátrat.

## Reference a další četba

- Chip Huyen, *AI Engineering: Building Applications with Foundation Models*.
- Lianmin Zheng et al., *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*.
- Kishore Papineni et al., *BLEU: A Method for Automatic Evaluation of Machine Translation*.
- Chin-Yew Lin, *ROUGE: A Package for Automatic Evaluation of Summaries*.
- Percy Liang et al., *Holistic Evaluation of Language Models (HELM)*.
- Deep Ganguli et al., *Red Teaming Language Models to Reduce Harms: Methods, Scaling Behaviours, and Lessons Learned*.
- OWASP Foundation, *OWASP Top 10 for Large Language Model Applications*.
- National Institute of Standards and Technology, *AI Risk Management Framework*.
