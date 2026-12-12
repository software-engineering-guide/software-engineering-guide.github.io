# 10.10 Ekonomika softwarového inženýrství

## Přehled a motivace

Ekonomika softwarového inženýrství je disciplína, jak inženýrská rozhodnutí činit v pojmech hodnoty a nákladů, za nejistoty a v čase. Je to uvažování, které odpovídá na otázky, které vedení skutečně klade. Stojí to za to postavit? Která z těchto tří možností dává nejlepší návratnost? Kolik nás bude stát vlastnit tento systém příštích deset let, nejen ho toto čtvrtletí dodat? Máme splatit tento [technický dluh](https://en.wikipedia.org/wiki/Technical_debt) hned, nebo ho odložit a platit úroky? Každá roadmapa, nákup, investice do platformy a program modernizace je v jádru ekonomickým argumentem. Tato kapitola pojmenovává disciplínu, která tyto argumenty činí výslovnými, porovnatelnými a obhajitelnými.

U jednoho týmu může ekonomické uvažování zůstat neformální, protože cena špatného rozhodnutí je malá a rychle se napraví. Pro podnik nebo státní organizaci jsou sázky vysoké, peníze patří jiným lidem a rozhodnutí zkoumají finance, auditoři i veřejnost. Program, který vypadá levně, protože někdo započítal jen náklady stavby a ignoroval roky provozu, licencí, podpory a nakonec náhrady, přestřelí rozpočet s neúprosnou spolehlivostí. Návrh, který slibuje návratnost, ale nikdy neuvádí své předpoklady, nelze zpochybnit, porovnat ani volat k odpovědnosti. Ekonomika softwarového inženýrství vám dává společný kvantitativní jazyk, takže vzácný kapitál teče k práci, která vytváří nejvíc hodnoty.

Tato kapitola je analytickou páteří uvažování o [návratnosti investic](https://en.wikipedia.org/wiki/Return_on_investment) (ROI) a [celkových nákladech vlastnictví](https://en.wikipedia.org/wiki/Total_cost_of_ownership) (TCO), které tato kniha používá všude. Řízení portfolia a programů (kapitola 10.1) rozhoduje, *co* financovat; tato kapitola dodává ekonomickou metodu, *jak* rozhodovat. Navazuje na nákup (kapitola 10.3), kde tyto výpočty zdůvodňují volbu koupit nebo postavit a volbu smluv; na náklady, FinOps (finanční provoz, tedy disciplinované řízení výdajů na cloud a běh) a zelený software (kapitola 9.4), který ekonomiku provozních nákladů mění v provozní praxi; na pipeline objevování a výsledky (kapitola 11.1), kde se hypotézy o hodnotě tvoří a testují; na technický dluh v rozhodování a správě (kapitola 1.5); a na údržbu softwaru (kapitola 3.7), kam dlouhý ocas nákladů vlastnictví skutečně dopadá.

## Klíčové zásady

- **Hodnota i náklady jsou odhady.** S každým číslem zacházejte jako s rozmezím s předpoklady, ne jako s faktem. Poctivá nejistota poráží falešnou přesnost.
- **Peníze mají časovou hodnotu.** Dolar dnes má větší cenu než dolar příští rok; budoucí peněžní toky diskontujte, než porovnáte možnosti.
- **Rozhodujte podle celkových nákladů vlastnictví, ne podle pořizovací ceny.** Stavba je záloha; provoz, podpora a udržování jsou hypotéka.
- **Na rozhodnutí záleží jen na budoucích nákladech a přínosech.** [Utopené náklady](https://en.wikipedia.org/wiki/Sunk_cost) jsou pryč; při volbě dalšího kroku je ignorujte.
- **Každá volba má [náklady obětované příležitosti](https://en.wikipedia.org/wiki/Opportunity_cost).** Relevantním srovnáním je vždy nejlepší alternativní využití týchž peněz, lidí a času.
- **Zpoždění má cenu.** [Náklady zpoždění](https://en.wikipedia.org/wiki/Cost_of_delay), hodnota ušlá, zatímco rozhodnutí či dodání čeká, bývají největším a nejvíc ignorovaným číslem v modelu.
- **Obchodní zdůvodnění udělejte vyvratitelným.** Předpoklady uveďte tak jasně, aby je skutečnost později mohla potvrdit, nebo vyvrátit.

## Doporučení

### Ukotvěte rozhodnutí v ekonomických základech

Než postavíte tabulky, postavte společný slovník. Rozlišujte *hodnotu* (přínos, který získá zainteresovaná strana) od *nákladů* (toho, co se na její vytvoření spotřebuje) a obojí vyjadřujte jako *peněžní toky*, peníze přitékající nebo odtékající v konkrétních okamžicích. Protože platba příští rok má menší cenu než dnes, uplatněte *[časovou hodnotu peněz](https://en.wikipedia.org/wiki/Time_value_of_money)*: budoucí peněžní toky diskontujte na současnou hodnotu diskontní sazbou, která odpovídá vašim [nákladům kapitálu](https://en.wikipedia.org/wiki/Cost_of_capital) nebo oficiální sazbě. *Návrh* je pak strukturované srovnání proudů peněžních toků soutěžících možností přes definovaný horizont. Trvejte na tom, aby každý významný návrh na jedné stránce uvedl horizont, diskontní sazbu a předpoklady, aby se posuzovatelé přeli o podstatu, ne zpětně odvozovali matematiku.

### Rozhodujte výslovně za nejistoty a rizika

Softwarová rozhodnutí se činí s neúplnými informacemi. Chybou je předstírat opak. Nejistotu modelujte, neskrývejte ji. Místo jediných čísel používejte tříbodové odhady (optimistický, pravděpodobný, pesimistický) a spočítejte *[očekávanou hodnotu](https://en.wikipedia.org/wiki/Expected_value)* vážením výsledků jejich pravděpodobností. U závažných voleb proveďte [analýzu citlivosti](https://en.wikipedia.org/wiki/Sensitivity_analysis): měňte dva nebo tři nejdůležitější vstupy a sledujte, zda se doporučení neobrátí. Rozlišujte *riziko* (vyčíslitelné pravděpodobnosti) od hluboké *nejistoty* (neznámé pravděpodobnosti) a při vysoké nejistotě upřednostňujte možnosti, které zachovávají pružnost. Rozfázovaný závazek, který vám dovolí po poznání zastavit, otočit nebo zdvojnásobit, má často větší cenu než levnější sázka typu všechno, nebo nic.

### Metodu rozhodování slaďte se ziskovým a veřejným kontextem

Ziskové organizace obvykle optimalizují finanční návratnost pomocí [čisté současné hodnoty](https://en.wikipedia.org/wiki/Net_present_value), ROI a doby splacení proti nákladům kapitálu. Neziskové a veřejné instituce optimalizují hodnotu poslání, výsledky služeb, rovnost a správcovství veřejných peněz a nemohou každý přínos zredukovat na tržby. V obou prostředích používejte stejný analytický aparát, ale cílovou funkci volte poctivě. Ve státní správě jsou často nařízené analýza [nákladů a přínosů](https://en.wikipedia.org/wiki/Cost%E2%80%93benefit_analysis) a nákladové efektivnosti, oficiální diskontní sazby a celoživotní kalkulace nákladů. Co lze vyjádřit v penězích, vyjádřete a na zbytek použijte výslovná a zdokumentovaná nefinanční kritéria, místo abyste je pašovali jako umělé korekční faktory. V obou světech je disciplína stejná: cíl i kompromisy udělejte viditelnými.

### Náklady odhadujte více než jednou metodou

Žádný jednotlivý přístup k odhadování není sám o sobě důvěryhodný, proto triangulujte. Kombinujte *analogii* (srovnání s podobnou minulou prací), *odborný úsudek* (strukturovaný vstup zkušených inženýrů, například širokopásmové Delphi nebo plánovací poker), *rozklad* (rozložit práci a svinout odhady zdola nahoru) a *parametrické modely* (řízené vzorcem, například [COCOMO II](https://en.wikipedia.org/wiki/COCOMO) kalibrovaný na vaše data). Kde máte empirickou propustnost, upřednostňujte historická data o toku před spekulativním odhadem velikosti. Odhady vždy vyjadřujte jako rozmezí s mírou jistoty, přeodhadujte, jak se učíte, a odhad *úsilí* oddělujte od závazku k *datu*. Splynutí těchto dvou je cesta, jak se z odhadů stávají porušené sliby.

### TCO, ROI, NPV a dobu splacení počítejte konzistentně

Přijměte malou standardní sadu nástrojů a uplatňujte ji jednotně, aby možnosti byly porovnatelné napříč portfoliem. *Celkové náklady vlastnictví* sčítají všechny náklady po celý život: stavba, nasazení, licence, provoz, podpora, zabezpečení a vyřazení. *ROI* vyjadřuje čistý přínos jako procento nákladů. *Čistá současná hodnota (NPV)* diskontuje každý budoucí peněžní tok na dnešek a sečte je; kladná NPV znamená, že možnost při vaší diskontní sazbě vytváří hodnotu. *[Doba splacení](https://en.wikipedia.org/wiki/Payback_period)* je čas do návratnosti počátečního výdaje. Je prostá a intuitivní, ale slepá ke všemu po bodu zvratu a k časové hodnotě peněz, proto ji používejte jen spolu s NPV. U porovnávaných možností standardizujte horizont a diskontní sazbu, jinak je srovnání bezcenné.

### Oceňte technický dluh a náklady zpoždění

Dva běžně neviditelné náklady udělejte výslovnými. *Technický dluh* se chová jako finanční: zkratky si teď půjčují rychlost a později účtují úrok v podobě pomalejšího dodávání, víc chyb a vyšších provozních nákladů. Odhadněte úrok, tedy jak moc dluh zdaňuje každé budoucí vydání, aby se rozhodnutí ho vzít nebo splatit stalo ekonomickým, ne morálním (viz kapitoly 1.5 a 3.7). *Náklady zpoždění* jsou hodnota ušlá za každou jednotku času, o kterou se cenná věc opozdí. Jejich vyčíslení mění mlhavé instinkty „měli bychom spěchat“ na skutečnou prioritizaci, nejpříměji řazením podle Weighted-Shortest-Job-First. Týmy, které zpoždění ocení, přestanou optimalizovat vytíženost a začnou optimalizovat hodnotu.

### Ohodnoťte nehmotné přínosy a sestavte obchodní zdůvodnění

Mnohé z největších přínosů odolávají čisté částce v penězích: snížené riziko, lepší bezpečnostní postoj, produktivita vývojářů, důvěra ke značce, výsledky poslání, možnost volby. Předstírat, že jsou nulové, vychyluje každé rozhodnutí k hmotnému. Přesto je ohodnoťte. Kde to je věrohodné, vyjádřete je v penězích přes zástupné ukazatele (náklady předejitého úniku, ušetřené hodiny krát plná sazba). Kde to nejde, obodujte je výslovně proti pojmenovaným kritériím a veďte je vedle finančního modelu. Celek sestavte do *obchodního zdůvodnění*: problém, zvažované možnosti (včetně nedělat nic), náklady a přínosy přes horizont, klíčové předpoklady a rizika, doporučení a míry, podle nichž později posoudíte, zda to fungovalo. Udržujte ho živé a vracejte se k němu proti skutečnosti, aby se vaše organizace naučila lépe odhadovat.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Podrobné kvantitativní modelování (NPV, TCO) | Důsledné, porovnatelné, auditovatelné; vynáší předpoklady na světlo | Časově náročné; falešná přesnost při slabých vstupech; může vyloučit nezměřené |
| Lehké heuristiky (doba splacení, náklady zpoždění) | Rychlé, intuitivní, snadno sdělitelné | Ignorují časovou hodnotu nebo náklady dlouhého ocasu; hrubé u velkých závazků |
| Jednočíselné odhady | Jednoduché, rozhodné, dá se podle nich plánovat | Skrývají nejistotu; stávají se falešnými sliby; trestají poctivost |
| Rozmezí a očekávaná hodnota | Poctivé o riziku; podporují fázovaná rozhodnutí | Hůř se sdělují; mohou působit vyhýbavě na ty, kdo chtějí jedno číslo |
| Vyjadřování nehmotných přínosů penězi přes zástupné ukazatele | Udržuje velké přínosy v modelu; umožňuje kompromisy | Zástupné ukazatele lze zpochybnit; riziko výroby pohodlných čísel |
| Úplná celoživotní analýza TCO | Předchází překvapení „levná stavba, drahý provoz“ | Vyžaduje data o provozních nákladech, která mnoha týmům brzy chybějí |

Opakujícím se napětím je důslednost proti rychlosti. Těžké finanční modelování zlepšuje velká, nevratná a drahá rozhodnutí, ale u malých a vratných je ztraceným úsilím, ba škodí, protože jen pere předem danou odpověď do autority tabulky. Zralé organizace úměrně dimenzují analýzu podle sázek: jednostránkový argument o nákladech zpoždění u běžné funkce, plné obchodní zdůvodnění s NPV a TCO u víceleté platformy nebo nákupu. Druhým napětím je přesnost proti poctivosti. Podle jediného sebevědomého čísla se snáz jedná, ale často je mylné. Rozmezí je pravdivé, ale hůř se k němu zavazuje. Řešením je rozhodovat s rozmezími a očekávanou hodnotou a pak se zavazovat po fázovaných přírůstcích, abyste si zachovali možnost opravit kurz, jak přicházejí doklady.

## Otázky k diskusi s týmem

1. **Oddělujeme odhad úsilí od závazku k datu a triangulujeme odhady, místo abychom věřili jednomu číslu?** Podle jediného sebevědomého čísla se snadno plánuje a často je mylné a v okamžiku, kdy odhad úsilí v rozmezích ztvrdne v pevné datum, je poctivost trestána a z odhadu se stane porušený slib. Triangulujte: kombinujte analogii, odborný úsudek, rozklad a historickou propustnost a dávejte přednost skutečným datům o toku před spekulativním odhadem velikosti. Odhady vyjadřujte jako rozmezí s mírou jistoty a přeodhadujte, jak se učíte. U velkého programu pod dohledem financí a auditu je to rozdíl mezi obhajitelnou prognózou a číslem, které nikdo nemůže zpochybnit. Přineste nedávný odhad, který sklouzl, a ptejte se, zda to byl odhad úsilí, který se pak řídil jako termín v kalendáři.

2. **Oceňujeme náklady zpoždění a používáme je k řazení práce, nebo stále optimalizujeme vytíženost?** Náklady zpoždění, hodnota ušlá za každou jednotku času, o kterou se cenná věc opozdí, bývají největším a nejvíc ignorovaným číslem v modelu. Týmy, které je nikdy neoceňují, optimalizují to, aby všichni měli plno, a potichu tím hladoví práci s nejvyšší hodnotou. Vyčíslete je a řaďte podle Weighted-Shortest-Job-First, aby práce, která čekáním ztrácí nejvíc hodnoty, šla první. To přeskládá roadmapy a „měli bychom spěchat“ přerámuje na skutečnou prioritizaci. Přineste dvě nebo tři rozpracované iniciativy a odhadněte, kolik každá stojí za týden zpoždění; neumíte-li to, je to mezera k zaplnění.

3. **Rozhodují naše obchodní zdůvodnění podle celoživotního TCO proti základní variantě nedělat nic a je důslednost dimenzovaná podle sázek?** Stavba je záloha; provoz, licence, podpora a nakonec náhrada jsou hypotéka a program, který počítá jen náklady stavby, přestřelí rozpočet s neúprosnou spolehlivostí. Každý vážný návrh by měl porovnat možnosti (včetně nedělat nic) přes standardní horizont se sdílenou diskontní sazbou a uvést předpoklady na jedné stránce, aby se posuzovatelé přeli o podstatu, ne o aritmetiku. Úsilí dimenzujte úměrně: jednostránkový argument o nákladech zpoždění u běžné funkce, plný případ s NPV a TCO u víceleté platformy nebo nákupu. Těžké modelování malého vratného rozhodnutí jen pere předem danou odpověď do autority tabulky. Přineste nedávné rozhodnutí a ptejte se, zda ho řídily provozní náklady, nebo cenovka.

4. **Jakou diskontní sazbu používáme k porovnání možností v čase a otestovali jsme, zda doporučení přežije jinou sazbu?** Časová hodnota peněz znamená, že dolar v pátém roce není dolar dnes, a přitom mnoho návrhů diskontování buď úplně vynechá, nebo pohřbí sazbu, na které se nikdo neshodl. Standardizujte jednu sazbu a jeden horizont u porovnávaných možností, jinak je srovnání aritmetikou převlečenou za vhled. Protilehlým ohledem je, že samotná sazba je sporná: příliš nízká lichotí dlouhodobým megaprojektům, příliš vysoká hladoví investice, které se splácejí pomalu. Přineste sazbu, kterou jste použili, její původ (vaše náklady kapitálu nebo zveřejněná oficiální sazba) a analýzu citlivosti ukazující, při jaké sazbě se doporučení obrátí. V podnikových financích a zejména ve státní správě je sazba často nařízená, například oficiální hodnotící sazba, a nezdokumentovaná nebo nekonzistentní sazba je právě to, co auditor zpochybní jako první.

5. **Když iniciativa zaostává, rozhodujeme podle očekávané budoucí hodnoty a ignorujeme už utracené a strukturovali jsme financování tak, abychom mohli opravdu zastavit?** Utopené náklady jsou pryč, ale mají silnou přitažlivost: týmy hájí neúspěšné snahy penězi, které už nalily, ne hodnotou, která je ještě před nimi. Protitlak je skutečný, protože zastavení vypadá jako přiznání plýtvání a nese politické náklady, takže disciplínu je třeba zabudovat do způsobu financování, ne ji nechat na tom, jak se kdo v tu chvíli cítí. Upřednostňujte fázované závazky, které jsou nezávisle hodnotné a dovolí vám po každém přírůstku zastavit, otočit nebo zdvojnásobit, místo jediné nevratné sázky. Přineste rozpracovanou snahu, která je pozadu, zbývající náklady na dokončení oproti očekávanému zbývajícímu přínosu a okamžik, kdy nastává další brána financování. V podnikovém nebo státním portfoliu jmenujte, kdo má pravomoc program zastavit a zda mu struktura financování dává skutečný rozhodovací bod, protože závazek bez brány je závazek, který nikdo nemůže zastavit.

6. **Jsme poctiví ohledně své cílové funkce a ohodnocujeme nehmotné přínosy výslovně, místo abychom je brali jako nulové?** Některé z největších přínosů, snížené riziko, bezpečnostní postoj, produktivita vývojářů, výsledky poslání a možnost volby, odolávají čisté částce a předstírat, že jsou nulové, vychyluje každé rozhodnutí k hmotnému a blízkému. Protilehlým rizikem je opačná chyba: vyrobit pohodlné číslo a odhad přestrojit za falešnou přesnost. Záměrně rozhodněte, které přínosy vyjádříte v penězích přes věrohodné zástupné ukazatele (předejitý únik, ušetřené hodiny krát plná sazba) a které obodujete proti pojmenovaným nefinančním kritériím vedeným vedle modelu. Přineste nedávné rozhodnutí, v němž záleželo na nehmotném přínosu, a ptejte se, zda byl oceněn, obodován, nebo potichu vypuštěn. U veřejné instituce je to ještě ostřejší: hodnotu poslání, rovnost a správcovství veřejných peněz nelze všechny zredukovat na tržby, proto cílovou funkci volte otevřeně a nefinanční kritéria zdokumentujte, místo abyste je pašovali jako umělé korekční faktory.

## Pohled podle sektoru

**Startup.** S měsíci přistávací dráhy jsou dominantním ekonomickým číslem náklady zpoždění: každý týden, který vašich pár inženýrů stráví mimo jádrový produkt, je odložený příjem i poznání. Analýzu držte na jedné stránce a komoditní schopnosti raději kupujte, než stavějte, aby vzácná inženýrská pozornost zůstala u toho, čím se odlišujete. Propracované modely NPV vynechte; k zachycení pasti „levná stavba, drahý provoz“ dřív, než kousne, stačí hrubé celoživotní srovnání a tvrdý strop výdajů.

**Malá firma.** Nemáte finančního analytika, proto držte metodu jednoduchou a poctivou: porovnejte plné náklady vlastnictví každé možnosti, předplatné plus hodiny lidí, které spotřebuje, proti nedělání ničeho. Volba koupit, nebo postavit téměř vždy vychází pro koupi, protože systém, který neumíte udržovat, se stane nerozpočtovaným provozním nákladem, který potichu roste. Investice posuzujte podle krátké a intuitivní doby splacení, ne diskontovaných modelů, a hlídejte cenu za uživatele, která vypadá levně, dokud nenarostete.

**Podnik.** Výzvou je porovnatelnost napříč mnoha týmy a dlouhým portfoliem: standardizujte jednu diskontní sazbu, jeden horizont a jednu sadu nástrojů (NPV, TCO, náklady zpoždění), aby se soutěžící návrhy daly seřadit na stejném základě. Úroky technického dluhu a náklady zpoždění oceňte výslovně, protože ve velkém zastiňují titulkové náklady stavby. Obchodní zdůvodnění udělejte živými dokumenty, k nimž se vracíte proti skutečnosti, aby se přesnost odhadů zlepšovala a finance i audit viděly, proč kapitál tekl tam, kam tekl.

**Státní správa.** Analýza nákladů a přínosů, oficiální diskontní sazba a celoživotní kalkulace nákladů jsou často nařízené a cílem je veřejná hodnota, ne tržby, proto vyjadřujte v penězích, co věrohodně umíte, a zbytek obodujte proti výslovným zveřejněným kritériím. Každý předpoklad uveďte otevřeně proti variantě nedělat nic, protože je auditoři i veřejnost prověří. Financování strukturujte do nezávisle hodnotných přírůstků, aby se přínosy každé etapy realizovaly a změřily dřív, než se zaváže další, a aby program šlo zastavit bez uvíznutí utopených veřejných peněz.

## Příklady

**Startup.** Šestičlenný startup s devíti měsíci rezervy debatuje, zda postavit vlastní fakturační systém, nebo platit hostovaný. Zakladatelé na jedné stránce porovnají obě možnosti přes osmnáctiměsíční horizont: stavba vypadá na papíře levněji, ale stojí předem tři inženýrské měsíce a náklady zpoždění (odložený příjem, zatímco tito inženýři nedodávají jádrový produkt) zastiňují předplatné. Hostovanou fakturaci koupí, chrání vzácný inženýrský čas pro to, čím se odlišují, a k rozhodnutí se vrátí jen tehdy, když cena nebo objem změní matematiku.

**Podnik.** Maloobchodník zvažuje přeplatformování e-shopu proti pokračujícímu záplatování stávajícího. Tým inženýrství a financí postaví pětiletý model s korporátní diskontní sazbou a porovná tři možnosti (nedělat nic, přírůstkový refaktoring a úplné přeplatformování) podle TCO napříč stavbou, cloudovými provozními náklady, licencemi a podporou. Vyčíslí úrok technického dluhu současného stavu (rostoucí míru incidentů a zpomalující se rytmus vydání) a náklady zpoždění funkcí, které starý zásobník neunese. Přeplatformování ukáže vyšší počáteční náklady, ale kladnou NPV do třetího roku a poté nižší provozní náklady. Analýza citlivosti potvrdí, že doporučení platí, pokud ceny cloudu prudce nevzrostou. Financují ho po etapách vázaných na milníky, ne jedním nevratným závazkem.

**Státní správa.** Úřad modernizující systém dávek musí předložit analýzu nákladů a přínosů s oficiální diskontní sazbou a celoživotní kalkulací nákladů. Protože hlavními přínosy jsou výsledky poslání (rychlejší, přesnější a spravedlivější služba), tým vyjádří v penězích, co věrohodně umí (menší zátěž call centra, méně chybných plateb, předejité podvody), a zbytek oboduje proti výslovným kritériím veřejné hodnoty, místo aby vymýšlel částky. Obchodní zdůvodnění uvádí základní variantu nedělat nic, otevřeně vyslovuje předpoklady pro audit a strukturuje financování do nezávisle hodnotných přírůstků, aby se přínosy každé etapy realizovaly a změřily dřív, než se zaváže další.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratností praktikování ekonomiky softwarového inženýrství je lepší rozdělení kapitálu: peníze, lidé a čas tečou k práci, která vytváří nejvíc hodnoty. Mechanismus je trojí. Zaprvé předejité plýtvání: návrhy, které neprojdou poctivým testem NPV nebo TCO, se zamítnou dřív, než spotřebují roky výdajů. Zadruhé lepší řazení: ocenění nákladů zpoždění posouvá nejhodnotnější práci dopředu a výnosy se skládají napříč portfoliem. Zatřetí méně drahých překvapení: celoživotní kalkulace nákladů předchází klasickému selhání, kdy se financuje levná stavba a přepadne vás drahý provoz.

Náklady praxe jsou skromné: čas analytiků na stavbu modelů, disciplína vyslovovat předpoklady a kulturní práce na tom, aby vedoucí rozhodovali podle diskontovaných a celoživotních čísel, ne podle titulkových cen. Cena *nepraktikování* je větší, ale rozptýlená. Systematicky přeceňujete hmotné a blízké, podceňujete dluh a zpoždění a provozní náklady objevíte, až když jsou nevyhnutelné. Vedení tuto disciplínu rámujte jako kontrolu kvality nad každým jiným investičním rozhodnutím. Nepřidává ani tak novou výdajovou položku, jako spíš dělá každou stávající odpovědnou. Jediný předejitý program nízké hodnoty nebo jedna přesná prognóza TCO, která zabrání explozi provozních nákladů, zaplatí celou praxi mnohonásobně.

## Antivzory a úskalí

- **Pořizovací cena jako celkové náklady.** Rozhodování podle poplatku za stavbu nebo licenci s ignorováním let provozu, podpory a nakonec náhrady.
- **Závazek z utopených nákladů.** Pokračování v neúspěšné snaze kvůli už utraceným penězům místo očekávané budoucí hodnoty.
- **Divadlo přesnosti.** Tabulky na deset desetinných míst postavené na odhadnutých vstupech, které propůjčují falešnou autoritu předem danému závěru.
- **Ignorování časové hodnoty peněz.** Porovnávání blízkých a vzdálených peněžních toků, jako by dolar v pátém roce byl dolar dnes.
- **Nehmotné přínosy jako nula.** Vyloučení rizika, bezpečnosti, produktivity a hodnoty poslání, protože se těžko oceňují, což vychyluje každé rozhodnutí k měřitelnému.
- **Odhad jako slib.** Brát odhad úsilí v rozmezích jako závazek k pevnému datu a pak řídit na kalendář.
- **Neoceněný technický dluh.** Zkratky bez účtu úroků, dokud se skládající daň na dodávání nestane krizí.
- **Slepota k nákladům zpoždění.** Optimalizace vytíženosti týmů a jednotkových nákladů při ignorování mnohem větší hodnoty ztracené opožděním.

## Model zralosti

**Úroveň 1 (Zahájení).** Rozhodnutí se zdůvodňují titulkovou cenou a pocitem, reaktivně a případ od případu. Žádné diskontování, žádné TCO, žádné vyslovené předpoklady. Odhady jsou jednotlivá čísla brána jako sliby. Technický dluh a náklady zpoždění nejsou v žádném modelu vidět.

**Úroveň 2 (Rozvoj).** Větší investice mají hrubé obchodní zdůvodnění s některými náklady a přínosy a některé provozní náklady se zvažují. Objevuje se prostá doba splacení nebo ROI, ale časová hodnota peněz a celoživotní kalkulace se uplatňují nerovnoměrně a liší se tým od týmu. Odhady někdy nesou rozmezí, praxe však není konzistentní.

**Úroveň 3 (Standardizace).** Standardní sada ekonomických nástrojů (NPV, TCO, ROI, náklady zpoždění) se sdílenou diskontní sazbou a horizontem je zdokumentovaná a konzistentně uplatňovaná napříč portfoliem. Nejistota se modeluje rozmezími a očekávanou hodnotou. Technický dluh se odhaduje a prioritizuje. Obchodní zdůvodnění porovnávají s variantou nedělat nic, vyslovují předpoklady a lze je auditovat.

**Úroveň 4 (Řízení).** Prognózy se měří proti skutečnosti a řídí daty. Přesnost odhadů, realizovaná ROI, provozní náklady oproti projekci a výsledky nákladů zpoždění se sledují proti základním hodnotám a podstatná odchylka spouští přezkum. Obchodní zdůvodnění nesou definované míry úspěchu a kritéria zastavení vynucovaná na dokladech, ne na náladě, a předpoklady o diskontní sazbě a citlivosti se ověřují proti historickým výsledkům, takže se čísla řídí, ne jen vyrábějí.

**Úroveň 5 (Orchestrace).** Ekonomické uvažování je průběžné, kalibrované a integrované s plánováním portfolia, nákupu a rizik. Obchodní zdůvodnění jsou živé dokumenty, k nimž se vrací, jak přicházejí doklady, a přesnost odhadů se v čase zlepšuje, protože výsledky se vracejí zpět. Náklady zpoždění pohánějí řazení, nehmotné přínosy se ohodnocují výslovně a fázované financování zachovává možnost volby, takže organizace adaptivně převažuje kapitál k práci, která vytváří nejvíc hodnoty, jak se mění podmínky.

## Náměty k diskusi

- Kolik finanční důslednosti stojí za to uplatnit na vratné rozhodnutí s nízkými náklady, než analýza stojí víc než rozhodnutí?
- Jakou diskontní sazbu by vaše organizace měla používat a jak moc se doporučení mění, když ji měníte?
- Kdy je vyjádření nehmotného přínosu v penězích skutečným vhledem a kdy výrobou pohodlného čísla?
- Jak ocenit úrok technického dluhu dost přesvědčivě, aby vedení financovalo jeho splacení?
- Jak ve veřejném sektoru zvažovat rovnost a výsledky poslání, které se brání peněžnímu vyjádření, proti možnostem s čistší finanční návratností?
- Mají se obchodní zdůvodnění zpětně porovnávat se skutečností a kdo odpovídá, když se realizovaná hodnota rozejde s prognózou?

## Hlavní poznatky

- Ekonomika softwarového inženýrství dělá kompromisy hodnoty a nákladů výslovnými, porovnatelnými a obhajitelnými: je analytickou páteří uvažování o ROI a TCO v této knize.
- Rozhodujte podle celkových nákladů vlastnictví za celý život, ne podle pořizovací ceny, a budoucí peněžní toky diskontujte, abyste respektovali časovou hodnotu peněz.
- Odhady berte jako rozmezí za nejistoty, náklady triangulujte více metodami a nikdy nedovolte, aby odhad úsilí ztvrdl ve slib pevného data.
- Oceňte běžně neviditelné náklady, technický dluh jako úrok a náklady zpoždění jako ušlou hodnotu, protože bývají největšími čísly v modelu.
- Nehmotné přínosy ohodnoťte výslovně, místo abyste je brali jako nulové, a cílovou funkci ziskovou nebo veřejnou volte poctivě.
- Sestavujte živá obchodní zdůvodnění, která uvádějí předpoklady a možnosti včetně nedělat nic, důslednost dimenzujte podle sázek a prognózy porovnávejte se skutečností, aby se organizace naučila lépe odhadovat.

## Reference a další četba

- Barry W. Boehm, *Software Engineering Economics*
- Barry W. Boehm et al., *Software Cost Estimation with COCOMO II*
- IEEE Computer Society, *SWEBOK Guide* (Software Engineering Economics knowledge area)
- Donald G. Reinertsen, *The Principles of Product Development Flow* (cost of delay, WSJF)
- Steve McConnell, *Software Estimation: Demystifying the Black Art*
- Douglas W. Hubbard, *How to Measure Anything: Finding the Value of Intangibles in Business*
- Ward Cunningham, "The WyCash Portfolio Management System" (the technical-debt metaphor)
- Philippe Kruchten, Robert Nord, and Ipek Ozkaya, *Managing Technical Debt*
- Mark Schwartz, *The Art of Business Value* and *A Seat at the Table*
- U.S. Office of Management and Budget, Circular A-94 (guidelines and discount rates for benefit-cost analysis)
- HM Treasury, *The Green Book: Central Government Guidance on Appraisal and Evaluation*
