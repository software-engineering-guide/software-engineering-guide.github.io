# 1.5 Rozhodování a správa

## Přehled a motivace

Každý softwarový systém je součtem tisíců rozhodnutí: jaká [databáze](https://en.wikipedia.org/wiki/Database), jaká architektura, jaká knihovna, zda vytvořit, nebo koupit, kdy na sebe vzít dluh a kdy ho splatit. Správa je způsob, jak tato rozhodnutí činit dobře a konzistentně, zapojit správné lidi bez vytváření úzkých hrdel a uchovat zdůvodnění, aby budoucí týmy nebyly odsouzeny učit se je znovu. V malém týmu se rozhodnutí dějí v rozhovoru a žijí ve sdílené paměti. Ve velkém měřítku se tato paměť vypařuje. Lidé odcházejí, týmy se reorganizují a „proč“ za kritickou volbou se ztrácí, takže nástupci ji buď slepě kopírují, nebo slepě vytrhnou. Dobrá správa je strojovna, která činí rozhodnutí viditelnými, záměrnými a trvalými napříč velkou a proměnlivou organizací.

Ústředním úkolem velkých týmů je vyvažovat autonomii a sladění. Posuňte všechna rozhodnutí nahoru k centrální radě a získáte konzistenci, ale za cenu ochromujících úzkých hrdel a zbavených pravomocí týmů. Posuňte všechna rozhodnutí dolů a získáte rychlost, ale za cenu chaosu: nekompatibilních technologií, zdvojené práce a opakovaných chyb. Zralou odpovědí není centralizace ani anarchie. Je to vrstvený model. Týmy rozhodují většinu věcí lokálně v rámci dobře vyznačené „vyšlapané cesty“, zatímco lehký, transparentní proces řídí skutečně průřezové a těžko vratné volby. Cílem je udělat dobrá rozhodnutí snadnou výchozí volbou a vzácnou pozornost správy vynaložit jen tam, kde skutečně záleží.

Podniky a státní správa nesou zvýšené sázky. Musí uspokojit auditory, regulátory a dohledové orgány, které požadují zdokumentovaná, obhajitelná rozhodnutí. Pracují v dlouhých časových horizontech, kde špatná architektonická volba nebo nespravovaná hromada [technického dluhu](https://en.wikipedia.org/wiki/Technical_debt) může zatěžovat deset let. A jejich povinnosti v zadávání zakázek a souladu činí rozhodnutí mezi vytvořením a koupí obzvlášť významná a těžko vratná. Pro tyto organizace není disciplinované, dobře zaznamenané rozhodování byrokracií pro byrokracii. Je to řízení rizik, institucionální paměť a základ odpovědnosti.

## Klíčové zásady

- Zaznamenávejte rozhodnutí a jejich zdůvodnění; rozhodnutí bez zdůvodnění je závazek.
- Posouvejte rozhodnutí na nejnižší úroveň, která má kontext, v rámci jasných mantinelů.
- Přizpůsobte váhu procesu váze a vratnosti rozhodnutí.
- Rozlišujte vratná („dveře na obě strany“) a nevratná („dveře jedním směrem“) rozhodnutí a řiďte je odlišně.
- Dávejte přednost vyšlapaným cestám a výchozím nastavením před schvalováním případ od případu.
- Berte technický dluh jako spravované portfolio, ne jako morální selhání, které se skrývá.
- Činte správu transparentní; skryté rozhodování plodí nedůvěru a přepracování.

## Doporučení

### Zaveďte záznamy o architektonických rozhodnutích a přiměřený proces RFC

[Záznam o architektonickém rozhodnutí](https://en.wikipedia.org/wiki/Architectural_decision) (ADR) je krátký, neměnný dokument zachycující jedno významné rozhodnutí: jeho kontext, zvažované možnosti, učiněnou volbu a důsledky. Ukládejte ADR do správy verzí vedle kódu, aby zdůvodnění cestovalo se systémem. Pro rozhodnutí, která potřebují vstup před přijetím, použijte lehký proces [RFC](https://en.wikipedia.org/wiki/Request_for_Comments) (žádost o komentáře): rozešlete návrh, vyzvěte k připomínkám po omezenou dobu, pak rozhodněte a zaznamenejte. Držte obojí lehké. Hodnota je v myšlení a trvalém záznamu, ne v propracovaných šablonách. Společně ADR a RFC mění tichá, zapomenutá zdůvodnění ve prohledávatelnou institucionální paměť.

### Řiďte skrze vyšlapané cesty, ne strážce brány

Místo posuzování každého rozhodnutí zvlášť investujte do „vyšlapané cesty“: sady posvěcených, dobře podporovaných výchozích voleb, schválených jazyků, frameworků, nasazovacích pipeline a vzorů, které týmy mohou přijmout s malým třením a dostatkem podpory. Týmy, které zůstanou na vyšlapané cestě, potřebují malou správu, protože bezpečná, vyhovující volba je i snadná. Týmy se skutečným důvodem ji opustit mohou, ale přebírají extra odpovědnost a lehkou revizi. Tento model „zlaté stezky“ škáluje mnohem lépe než centrální rada schvalující všechno, protože posouvá správu od hlídání brány případ od případu k dobře navrženým výchozím hodnotám.

### Používejte architektonické revizní rady střídmě a transparentně

Architektonická revizní rada nebo její ekvivalent má oprávněnou roli u největších, nejvíce průřezových nebo nejméně vratných rozhodnutí a při stanovování standardů, které definují vyšlapanou cestu. Držte její rozsah úzký, kritéria zveřejněná a proces rychlý a poradní, ne povinné úzké hrdlo pro rutinní práci. Úkolem rady je střežit soudržnost a sdílet znalosti, ne schvalovat každou volbu. Když se rada stane frontou, ve které musí čekat každý projekt, selhala. Delegujte agresivně a centrální revizi si ponechte pro těch několik rozhodnutí, která si ji skutečně zaslouží.

### Z rozhodnutí vytvořit-koupit-převzít udělejte záměrnou analýzu

U každé významné schopnosti zvažte tři cesty: vytvořit ji interně, koupit komerční produkt, nebo převzít řešení s [otevřeným zdrojovým kódem](https://en.wikipedia.org/wiki/Open-source_software). Vytvářejte, když je schopnost skutečným diferenciátorem a jádrem vašeho poslání. Kupujte nebo přebírejte nediferencované schopnosti, které jiní dělají lépe. Počítejte [celkové náklady vlastnictví](https://en.wikipedia.org/wiki/Total_cost_of_ownership) (TCO), nejen předběžnou cenu. Koupě přináší náklady na licence, integraci a [uzamčení u dodavatele](https://en.wikipedia.org/wiki/Vendor_lock-in). Vytváření přináší věčnou údržbu a obsazení lidmi. Převzetí open source přináší povinnosti podpory a sledování bezpečnosti. Zaznamenejte rozhodnutí a jeho předpoklady jako ADR, abyste se k němu mohli vrátit, když se okolnosti změní.

### Řiďte technický dluh jako portfolio

Technický dluh není sám o sobě špatný. Někdy je jeho přijetí kvůli dřívějšímu dodání správným tahem. Špatný je nespravovaný, neviditelný, zapomenutý dluh. Veďte výslovný soupis významného dluhu. U každé položky poznamenejte náklad, který způsobuje (průběžný „úrok“), a náklad na její opravu. Pak ho řiďte jako finanční portfolio. Splácejte vysoce úročený dluh, který tým zpomaluje každý den. Tolerujte nízko úročený dluh ve stabilních koutech. Rozhodnutí o dluhu činte vědomě, ne náhodou. Vyhraďte stálý zlomek kapacity na splácení dluhu, aby se nikdy nezvrhl v krizi.

### Rozlišujte vratná a nevratná rozhodnutí

Ne všechna rozhodnutí si zaslouží stejné uvažování. Vratná rozhodnutí „dveře na obě strany“ se dají snadno vzít zpět, takže je činte rychle a lokálně, týmem, s předsudkem k akci. Trápit se nimi plýtvá časem a zpomaluje učení. Nevratná nebo draze vratná rozhodnutí „dveře jedním směrem“, smlouva veřejného [API](https://en.wikipedia.org/wiki/API), datový model ve velkém měřítku, víceletý závazek k dodavateli, si zaslouží pomalé, pečlivé, seniorní uvažování a zaznamenané zdůvodnění. Tato klasifikace rozhodnutí je jedním z nejpůsobivějších návyků správy, které máte. Míří vzácnou pozornost tam, kde se vyplatí, a odblokuje všechno ostatní.

## Kompromisy: výhody a nevýhody

| Přístup ke správě | Výhody | Nevýhody |
| --- | --- | --- |
| Centrální revizní rada pro všechno | Maximální konzistence a dohled | Vážné úzké hrdlo; zbavuje týmy pravomocí; pomalé |
| Vyšlapaná cesta s lokální autonomií | Škáluje, rychlé, bezpečné výchozí nastavení, zmocňuje týmy | Vyžaduje předběžnou investici do platformy; část driftu mimo cestu |
| Plná autonomie týmů, žádná správa | Rychlé, silné vlastnictví | Fragmentace, duplicita, opakované chyby |
| ADR / RFC | Trvalá paměť, lepší rozhodnutí, transparentnost | Režie psaní; ignorováno, pokud se neudržuje |

| Volba zdroje | Výhody | Nevýhody |
| --- | --- | --- |
| Vytvořit | Plná kontrola, sedí přesně, může odlišovat | Věčné náklady na údržbu a obsazení |
| Koupit | Rychlé, podporované, údržbu dělá někdo jiný | Náklady na licence, uzamčení, nedokonalé sedění |
| Převzít (open source) | Žádný licenční poplatek, prozkoumatelné, komunita | Břemeno podpory a bezpečnosti padá na vás |

Sjednocujícím kompromisem je kontrola versus rychlost a centrální konzistence versus lokální autonomie. Každá volba správy leží na tomto spektru. Doporučený postoj, vyšlapané cesty plus delegování podle vratnosti, záměrně kupuje většinu rychlosti autonomie při zachování konzistence, na které záleží. Dělá to tím, že činí sladěnou volbu snadnou a těžký proces vyhrazuje pro vzácné nevratné rozhodnutí.

## Otázky k diskusi s týmem

1. **Kdo rozhoduje, zda je dané rozhodnutí dveřmi jedním směrem, a jak zachytíte chybné zařazení v obou směrech?** Klasifikace rozhodnutí podle vratnosti je jedním z nejpůsobivějších návyků správy a její hodnota se zhroutí, pokud věci označíte špatně: vratnou volbu berete jako nevratnou a utopíte ji v uvažování, nevratnou berete jako vratnou a dodáte datový model nebo smlouvu veřejného API, kterou nelze levně vzít zpět. Konkurujícím rizikem je, že člověk nejblíž práci může být předpojatý k rychlosti, zatímco centrální rada může být předpojatá k opatrnosti. Přineste do diskuse konkrétní příklady: kolik by skutečně stálo, v čase a penězích, každé rozhodnutí vrátit a kdo ten náklad ponese. V podnikovém a státním prostředí mění závazky zadávání zakázek a data ve velkém měřítku mnoho voleb ve dveře jedním směrem, které vypadaly zpočátku vratně. Dohodněte se, kdo klasifikuje, a vybudujte návyk rychlého druhého názoru u čehokoli blízko hranice, aby vzácná pozornost dopadla tam, kde je vrácení skutečně drahé.

2. **Kdo vlastní, financuje a obsazuje vyšlapanou cestu a co brání tomu, aby se zvrhla ve strážce brány?** Vyšlapaná cesta funguje jen tehdy, když jsou posvěcené výchozí volby skutečně dobře podporované a snazší než alternativy, a to vyžaduje trvalou investici, která se snadno podfinancuje. Kompromis je příkrý: podzdrojovaná vyšlapaná cesta se stane sadou nařízení bez podpory, což je přesně hlídání brány, které měl model nahradit, a týmy ji pak obcházejí. Přineste důkazy o zdraví cesty: míry přijetí, jak aktuální jsou schválené nástroje, jak rychle reaguje platformní tým a jak často týmy žádají o odchod mimo cestu. U velkých a regulovaných organizací je vyšlapaná cesta také způsob, jak se vyhovující volba stane snadnou, takže její financování je investice do souladu, ne jen pohodlí. Určete jasného vlastníka a stálý rozpočet a měřte, zda týmy volí cestu, protože je skutečně nejsnazší.

3. **Kde týmy obcházejí vaši správu a co vám říká toto stínové IT?** Týmy se vyhýbají schválené cestě, když je bolestivější než obejití, takže rozšířené stínové IT je méně problémem disciplíny než verdiktem o návrhu vaší správy. Konkurující úvahy jsou skutečné: některé vyhýbání je bezohledné a mnohé je racionálním uhýbáním před revizní radou, která se stala několikatýdenní frontou. Přineste důkazy: která schvalování se přeskakují, které neoficiální nástroje se tiše rozšířily a jak dlouho oficiální cesta skutečně trvá. V podnikovém a státním kontextu jsou sázky vyšší, protože neschválené nástroje mohou porušit povinnosti auditu, bezpečnosti a zadávání zakázek, které mají právní váhu. Pokud vzorec ukazuje, že lidé obcházejí úzké hrdlo, řešením je zrychlit a rozšířit vyšlapanou cestu a zúžit rozsah rady na několik průřezových, nevratných rozhodnutí, ne přidávat další schvalování.

4. **Kolik naší dodávkové kapacity skutečně jde na splácení technického dluhu a dokážeme pojmenovat položky s nejvyšším úrokem, na které by měla mířit nejdřív?** Technický dluh se chová jako složený úrok, tichá daň z každé budoucí změny, a velká organizace ho může nést roky, než si někdo všimne, že se systém stal pomalým a křehkým na úpravy. Konkurující tlak je přímočarý: každá hodina strávená dluhem je hodina nestrávená na funkcích, které vedení vidí, takže se splácení škrtá jako první, když se termín zpřísní. Přineste do diskuse skutečné důkazy, písemný soupis významného dluhu, poctivý odhad průběžného nákladu každé položky a nákladu na její opravu a skutečný zlomek nedávné kapacity, který šel na splácení versus novou práci. U podniků a státních orgánů s desetiletými horizonty nespravovaný dluh nakonec vynutí nákladné přepsání nebo auditní zjištění, takže berte stálou alokaci na splácení jako řízení rizik a rozhodněte, kdo ji hlídá, když se harmonogramy kloužou.

5. **Když potřebujeme zdůvodnění rozhodnutí učiněného před dvěma lety, dokážeme je skutečně najít a udržuje někdo ten záznam naživu?** Celá hodnota záznamu o architektonickém rozhodnutí je, že zdůvodnění přežije lidi, kteří jej učinili, a tato hodnota se zhroutí, pokud se ADR napíšou jednou, nikdy se nehledají a tiše zastarávají. Napětí je mezi disciplínou psaní potřebnou k zachycení kontextu, možností a důsledků v okamžiku rozhodnutí a každodenním tlakem prostě dodat a jít dál. Přineste do diskuse konkrétní zkoušky: vyberte tři důležitá nedávná rozhodnutí a zjistěte, zda někdo dokáže za minuty najít zaznamenané zdůvodnění, a zkontrolujte, zda jsou nahrazená ADR označena jako taková, ne tiše v rozporu se současnou praxí. V podnikovém a státním prostředí je tento prohledávatelný záznam přesně obhajitelný důkaz, který požadují auditoři a dohledové orgány, takže rozhodněte, kde ADR žijí, kdo je revidují a co činí rozhodnutí dost významným k zaznamenání.

6. **Kdy jsme naposledy znovu otevřeli velké rozhodnutí vytvořit-či-koupit proti jeho původním předpokladům a všimli bychom si vůbec, kdy tyto předpoklady vyprší?** Volby zdroje patří mezi nejdražší a nejhůře vratná rozhodnutí, která činíte, a předpoklady za nimi (cenotvorba dodavatele, vaše obsazení lidmi, zralost možnosti open source) tiše zastarávají, zatímco rozhodnutí zůstává zamrzlé na místě. Konkurující úvahy zvažují utopené náklady a narušení přechodu proti rostoucím nákladům uzamčení, nedokonalého sedění nebo údržbového břemene, které už nechcete. Přineste původní ADR a jeho uvedené předpoklady, aktuální odhad celkových nákladů vlastnictví pro každou cestu včetně licencí, integrace, obsazení a nákladů na odchod a jakýkoli signál, změnu ceny nebo snížení podpory, že se některá premisa posunula. U státních a regulovaných kupujících činí pravidla zadávání zakázek a víceleté smlouvy tato rozhodnutí obzvlášť závazná, takže se předem dohodněte na spouštěčích a rytmu, které vynutí záměrné nové rozhodnutí místo slepého obnovení.

## Pohled podle sektoru

**Startup.** Řiďte téměř nic a spoléhejte silně na rychlost: u vratných voleb s dveřmi na obě strany rozhodněte u stolu a pokračujte. Svůj jeden návyk správy si vyhraďte pro hrstku dveří jedním směrem, základní datový model nebo zakládajícího dodavatele, a každé zachyťte v jednom odstavci, aby budoucí kolega nevedl spor od nuly. Revizní rady i vyšlapané cesty zcela přeskočte, protože při vaší velikosti jsou to režie, kterou si nemůžete dovolit, a celý tým už sdílí kontext.

**Malá firma.** Bez architekta ve stavu udělejte z rozhodnutí vytvořit-koupit svou ústřední otázku správy a odpovídejte na ni podle celkových nákladů vlastnictví, ne podle preference. Výchozí je koupit nebo převzít dobře podporované nástroje pro cokoli, co není vaším jádrovým diferenciátorem, protože věčná údržba je náklad, který si nejméně dovolíte nést. Veďte jeden lehký deník rozhodnutí, aby zdůvodnění vašich několika významných voleb přežilo odchod klíčové osoby.

**Podnik.** Váš problém je vyvažování autonomie a sladění napříč mnoha týmy, takže investujte do financované vyšlapané cesty a vyhraďte úzkou, rychlou architektonickou revizní radu pro skutečně průřezová a nevratná rozhodnutí. Standardizujte ADR, aby se zdůvodnění stalo prohledávatelnou institucionální pamětí, a řiďte technický dluh a volby zdroje jako portfolia se stálými rozpočty. Měřte, zda týmy volí cestu, protože je nejsnazší, a zmenšete každou radu, která se zvrhla ve frontu.

**Státní správa.** Zdokumentovaná, obhajitelná rozhodnutí zde nejsou volitelná: auditoři a dohledové orgány očekávají, že uvidí zdůvodnění, zvažované možnosti a předpoklady za každou významnou volbou. Veďte rozhodnutí vytvořit-koupit jako zaznamenanou analýzu celkových nákladů vlastnictví, dodržujte pravidla zadávání zakázek omezující uzamčení na jediného dodavatele a držte ADR jako auditu připravenou stopu důkazů. Berte dlouhé časové horizonty vážně, protože datový model nebo závazek k dodavateli učiněný dnes může organizaci svazovat deset let, takže jej klasifikujte jako dveře jedním směrem a podle toho uvažujte.

## Příklady

**Startup.** Čtyřčlenný startup činí většinu rozhodnutí během minut u společného stolu a u vratných voleb s dveřmi na obě strany je tato rychlost skutečnou výhodou, takže odolává jakékoli režii správy. Ale když si vybírá databázi a datový model, které bude později bolestivé měnit (dveře jedním směrem), zastaví se a napíše jednoodstavcovou poznámku: možnosti, volbu a předpoklady za ní. O rok později, když narazí na limity škálování, ta jedna poznámka je ušetří před vedením sporu od nuly. Řídí téměř nic a svůj jediný lehký návyk si vyhrazují pro těch pár rozhodnutí, která jsou skutečně drahá na vrácení.

**Podnik.** Platformní týmy velkého podniku byly ochromeny architektonickou revizní radou, která musela schvalovat každou technologickou volbu a vytvářela několikatýdenní fronty. Podnik přestavěl správu kolem vyšlapané cesty: kurátorský katalog schválených, plně podporovaných jazyků, datových úložišť a pipeline, které týmy mohly přijmout okamžitě. ADR zaznamenávala každé rozhodnutí o odchylce a rychlá poradní revize řešila jen volby mimo cestu. Rozsah rady se zúžil na stanovování standardů a hrstku skutečně průřezových rozhodnutí. Dodávky se prudce zrychlily. Konzistence se vlastně zlepšila, protože snadná cesta byla nyní vyhovující. A archiv ADR dal organizaci prohledávatelný záznam, proč bylo co postaveno tak, jak bylo.

**Státní správa.** Státní ministerstvo čelilo velkému rozhodnutí vytvořit-koupit pro platformu správy případů pod přísnými pravidly zadávání zakázek a auditu. Místo rozhodování podle preference provedlo zdokumentovanou analýzu celkových nákladů vlastnictví napříč třemi možnostmi: vytvořit na zakázku, koupit komerční produkt a převzít základ s otevřeným zdrojovým kódem. Zvážilo licence, integraci, dlouhodobou údržbu, obsazení a uzamčení a rozhodnutí a jeho předpoklady zaznamenalo jako ADR. O roky později, když se změnily podmínky dodavatele, ministerstvo toto ADR znovu otevřelo, zjistilo, že původní předpoklady už neplatí, a znovu rozhodlo s plnou znalostí předchozího zdůvodnění, čímž se vyhnulo slepé a nákladné migraci. Zaznamenané zdůvodnění bylo také přesně tím obhajitelným důkazem, který auditoři požadovali.

## Obchodní zdůvodnění: motivace, ROI a TCO

Rozhodnutí jsou nejpůsobivějším a nejméně viditelným nákladem v softwaru. Jediná špatná, nevratná architektonická nebo zdrojová volba může způsobit roky zátěže nebo devítimístnou nápravu. Dobrá správa, pár hodin uvažování a písemný záznam, stojí v porovnání téměř nic. Návratnost ADR a delegování podle vratnosti pochází ze dvou zdrojů: vyhnutí se drahým chybám u rozhodnutí s dveřmi jedním směrem a vyhnutí se zbytečnému uvažování a přepracování u všeho ostatního. Zaznamenané zdůvodnění také výrazně snižuje opakující se náklady na znovuotevírání vyřešených otázek a na zpětné zkoumání záměru za zděděnými systémy týmy.

Technický dluh činí argument TCO konkrétním. Nespravovaný dluh se chová přesně jako složený úrok: rostoucí daň z každé budoucí změny, dokud se systém prakticky nestane neudržovatelným a nevyžádá si nákladné přepsání. Řízení dluhu jako portfolia, se stálou alokací kapacity na splácení položek s vysokým úrokem, je mnohem levnější než případná krize. Dobrá správa se levně zavádí, většinou jde o disciplínu zapisování rozhodnutí a předběžnou investici do vyšlapané cesty. Její vynechání je drahé: platíte v zbytečných přepsáních, překvapeních z uzamčení, auditních selháních a ztracené institucionální paměti. K přesvědčení vedení rámujte správu jeho jazykem: snížení rizika, ušetřené přepracování, rychlejší dodávky skrze vyšlapanou cestu a obhajitelnost připravená na audit. Ukažte, že cílem není více procesu, ale lépe zaměřený proces, těžká pozornost jen tam, kde je vrácení drahé, a bezpečné rychlosti všude jinde.

## Antivzory a úskalí

- Nezdokumentovaná rozhodnutí: zdůvodnění ztracené ve chvíli, kdy lidé, kteří je učinili, odejdou.
- Úzké hrdlo schvalovací rady: centrální orgán, za kterým musí stát ve frontě každý projekt.
- Proces jedné velikosti: protlačování triviálních vratných rozhodnutí těžkou revizí.
- Paralýza analýzou: trápení se snadno vratnými rozhodnutími s dveřmi na obě strany.
- [Stínové IT](https://en.wikipedia.org/wiki/Shadow_IT): týmy se správě vyhýbají úplně, protože schválená cesta je příliš bolestivá.
- Neviditelný technický dluh: dluh nikdy nezapsaný, nikdy nesplácený, tiše se kumulující.
- Reflexy vytvořit-všechno nebo koupit-všechno: zdrojování ze zvyku místo analýzy TCO.
- Divadlo správy: dokumenty a rady, které existují pro vzhled, ale nijak nemění rozhodování.

## Model zralosti

- Úroveň 1 (Zahájení): Rozhodnutí jsou ad hoc a nezaznamenaná; správa je buď nepřítomná, nebo plošné úzké hrdlo; technický dluh je neviditelný a zdůvodnění voleb se vypaří, když lidé odejdou.
- Úroveň 2 (Rozvoj): Některá rozhodnutí se dokumentují a existuje nějaká revize, ale praxe je napříč týmy nekonzistentní a proces často neodpovídá váze a vratnosti rozhodnutí.
- Úroveň 3 (Standardizace): ADR, vyšlapaná cesta, delegování podle vratnosti a soupis dluhu jsou zdokumentovány a vynucovány v celé organizaci, takže vyhovující volba je snadným výchozím nastavením a zdůvodnění je prohledávatelné.
- Úroveň 4 (Řízení): Správa se měří proti základním hodnotám: sleduje se přijetí vyšlapané cesty, pokrytí ADR, doba rozhodovacího cyklu, dluh jako podíl kapacity a míry výjimek mimo cestu a rozhodnutí o splácení dluhu nebo přehodnocení zdrojování spouštějí tyto důkazy, ne krize.
- Úroveň 5 (Orchestrace): Správa se průběžně ladí a je integrována s plánováním dodávek a rizik; pozornost míří přesně na nevratná rozhodnutí; volby dluhu a zdrojování se aktivně přerozdělují jako portfolia a znovu se rozhodují na základě důkazů, jak se okolnosti mění.

## Náměty k diskusi

- Dokážeme u našich nejdůležitějších nedávných rozhodnutí najít zaznamenané zdůvodnění?
- Kde je naše správa úzkým hrdlem a kde chybí, když je potřeba?
- Která z našich současných rozhodnutí jsou dveře jedním směrem a zacházíme s nimi tak?
- Kolik naší kapacity jde na splácení technického dluhu a je to dost?
- Sledují naše týmy vyšlapanou cestu, protože je skutečně nejsnazší, nebo ji obcházejí?
- Kdy jsme naposledy přehodnotili velké rozhodnutí vytvořit-či-koupit proti jeho původním předpokladům?

## Hlavní poznatky

- Zaznamenávejte významná rozhodnutí a jejich zdůvodnění pomocí ADR; učiňte zdůvodnění trvalým.
- Řiďte skrze vyšlapané cesty a výchozí hodnoty, ne hlídání brány případ od případu.
- Přizpůsobte váhu procesu váze a vratnosti rozhodnutí; delegujte dveře na obě strany, uvažujte o dveřích jedním směrem.
- Analyzujte vytvořit-koupit-převzít podle celkových nákladů vlastnictví a zaznamenejte předpoklady.
- Řiďte technický dluh jako výslovné portfolio se stálou alokací na splácení.
- Držte správu transparentní a lehkou; zaměřte vzácnou pozornost tam, kde je vrácení drahé.

## Reference a další četba

- Michael Nygard, "Documenting Architecture Decisions" (the original ADR pattern)
- Gregor Hohpe, "The Software Architect Elevator" and "37 Things One Architect Knows"
- Amazon shareholder letters on Type 1 vs Type 2 (one-way vs two-way door) decisions
- Ward Cunningham, the original "technical debt" metaphor
- Martin Fowler, writings on technical debt and evolutionary architecture
- Neal Ford, Rebecca Parsons, Patrick Kua, "Building Evolutionary Architectures"
- Nicole Forsgren, Jez Humble, Gene Kim, "Accelerate" (loosely coupled architecture and autonomy)
- ISO/IEC/IEEE 42010 on architecture description
