# 10.2 Rizika, audit a ujištění

## Přehled a motivace

Rizika, audit a ujištění jsou praxí porozumění tomu, co se může pokazit: s vaším softwarem i s organizací, která ho staví a provozuje. Rozhodnete, co s tím. Pak doložíte, že kontroly, které tvrdíte, že máte, skutečně fungují. Doložíte to vedení, regulátorům, auditorům i veřejnosti. V malém týmu je [řízení rizik](https://en.wikipedia.org/wiki/Risk_management) většinou implicitní. Pár lidí drží celý obraz v hlavě. Ve velkém podniku nebo státním úřadu musíte riziko udělat výslovným a systematickým. Celý povrch nevidí žádný jednotlivec. Důsledky selhání jsou velké a často regulované. Důvěru je třeba prokázat, ne předpokládat.

Na velkých organizacích na tom záleží víc ze tří důvodů. Zaprvé, měřítko násobí expozici. Víc systémů, dodavatelů, dat, lidí a propojení znamená víc způsobů selhání a větší dosah škody, když selhání přijde. Zadruhé, velké organizace se zodpovídají lidem zvenčí (regulátorům, auditorům, představenstvům, soudům a občanům), kteří chtějí doklady, ne ujišťování. Zatřetí, koncentrace se potichu vkrádá. Sdílené platformy, společní dodavatelé a znovupoužité komponenty vytvářejí [jediné body selhání](https://en.wikipedia.org/wiki/Single_point_of_failure), kterých si žádný jednotlivý tým nevšimne, a přitom mohou položit celý podnik naráz.

Tato kapitola chce vnést disciplínu podnikového řízení rizik do softwaru, aniž by dusila dodávání byrokracií. Dobře provedené řízení rizik a ujištění nejsou daní z inženýrství. Jsou způsobem, jak si velká organizace vyslouží právo fungovat ve velkém. Mění „věřte nám“ v „zde je doklad“.

## Klíčové zásady

- **Riziko se řídí, neodstraňuje.** Úkolem je riziko identifikovat, posoudit, ošetřit a sledovat na přijaté úrovni, ne předstírat, že ho lze snížit na nulu.
- **Vlastněte riziko tam, kde vzniká.** Tým, který systém staví a provozuje, vlastní jeho riziko; centrální funkce stanovují standardy a kontrolují, odpovědnost nepohlcují.
- **Doklady před tvrzením.** Kontrola, kterou neumíte předvést, je kontrola, kterou nemáte.
- **Průběžně před jednorázově.** Roční [audity](https://en.wikipedia.org/wiki/Audit) chytají posun příliš pozdě; kontroly se mají sledovat průběžně a kde to jde automaticky.
- **Třetí strany dědí vaše riziko.** Slabiny dodavatelů se stávají vašimi; riziko dodavatelského řetězce je vaše riziko.
- **Koncentrace je riziko první třídy.** Účinnost konsolidací potichu vytváří jediné body selhání, které je třeba pojmenovat a řídit.
- **Přiměřenost.** Hloubku kontroly slaďte s důsledkem; brát každý systém jako maximálně kritický plýtvá úsilím a plodí obcházení.

## Doporučení

### Uplatněte podnikové řízení rizik na software

Přijměte v celé organizaci společný rámec a slovník rizik, abyste mohli rizika porovnávat a sčítat. Pro každý významný systém veďte [registr rizik](https://en.wikipedia.org/wiki/Risk_register) a jednotlivé registry svinujte do pohledu portfolia. U každého rizika zaznamenejte pravděpodobnost, dopad, vlastníka, současné kontroly a rozhodnutí o ošetření (přijmout, zmírnit, přenést, nebo se vyhnout). Použijte model [„tří linií“](https://en.wikipedia.org/wiki/Three_lines_of_defence) k oddělení povinností: týmy vlastní a řídí svá rizika (první linie), funkce rizik a souladu stanovují politiku a kladou otázky (druhá linie) a interní audit nezávisle ujišťuje (třetí linie). Nahoře stanovte výslovný [apetit k riziku](https://en.wikipedia.org/wiki/Risk_appetite), aby týmy věděly, kolik rizika je organizace ochotna nést, místo aby to každý tým hádal.

### Ujistěte se o riziku třetích stran a dodavatelského řetězce

Inventarizujte své dodavatele a neméně důležitě své softwarové závislosti, včetně tranzitivních open-source komponent. Každého dodavatele posuďte úměrně přístupu a kritičnosti, které nese. Opřete se o uznávaná potvrzení (například SOC 2, nezávislou auditní zprávu o bezpečnostních kontrolách poskytovatele, nebo zprávy [ISO 27001](https://en.wikipedia.org/wiki/ISO/IEC_27001)), místo abyste znovu vymýšleli dotazníky tam, kde dobré doklady už existují. Od komponent, které spotřebováváte, vyžadujte softwarový soupis materiálu (SBOM), abyste ve chvíli, kdy se objeví zranitelnost, odpověděli na otázku „jsme zasaženi?“. Do pipeline zabudujte integritu dodavatelského řetězce: ověřujte původ, fixujte a podepisujte artefakty a řiďte, co vstupuje do sestavení. Do smluv zapište podmínky bezpečnosti, oznamování úniků, práva na audit a ukončení. Dodavatele posuzujte znovu v pravidelném rytmu, ne jen při zapojení.

### Budujte auditní stopy, doklady a průběžné sledování kontrol

Navrhujte systémy tak, aby doklady vznikaly jako vedlejší produkt provozu. Zachytávejte neměnné, časově orazítkované a proti manipulaci odolné auditní logy významných akcí: kdo udělal co, s čím, kdy a s jakým oprávněním. Tyto logy chraňte před změnou od právě těch lidí, které zaznamenávají. Upřednostňujte kontroly, které jsou automatizované a průběžně sledované: pravidla jako kód, která blokují nevyhovující změny, brány v pipeline vynucující povinné revize a dashboardy ukazující stav kontrol v reálném čase. Průběžné sledování kontrol mění audit z pravidelného shonu po rekonstrukci dokladů ve stálý proud ujištění. Posun zachytí během hodin, ne až při dalším ročním přezkumu.

### Řiďte kontinuitu podnikání a obnovu po havárii

Vězte, co vaše organizace musí dál dělat a jak rychle, když systémy selžou. Proveďte analýzu dopadu na podnikání, abyste pro každou službu stanovili cílové doby a body obnovy (RTO/RPO) podle potřeby byznysu, ne podle inženýrského pohodlí. Pak udržujte plány [kontinuity podnikání](https://en.wikipedia.org/wiki/Business_continuity_planning) a [obnovy po havárii](https://en.wikipedia.org/wiki/Disaster_recovery) (DR) a (to je část, kterou organizace vynechávají) skutečně je testujte. Provádějte pravidelná cvičení zahrnující úplné převzetí a nácvik obnovy ze zálohy. Netestované zálohy a netestované převzetí jsou předpoklady, ne schopnosti. Spravujte to na úrovni podniku, abyste mezisystémovým závislostem porozuměli před skutečnou katastrofou, ne během ní.

### Řiďte koncentrační riziko a jediné body selhání

Záměrně vyhledávejte místa, kde mnoho služeb závisí na jediné věci: jeden cloudový region, jeden poskytovatel autentizace, jeden klíčový dodavatel, jedna databáze, jeden člověk. Tyto koncentrace zmapujte na úrovni portfolia, protože je jednotlivé týmy nevidí. U těch nejkritičtějších koncentraci snižujte redundancí, strategiemi více regionů nebo dodavatelů a postupným zhoršováním služby a přitom poctivě zvažte přidané náklady a složitost. Kde koncentraci kvůli účinnosti přijímáte, udělejte z ní vědomé, zdokumentované a vlastněné rozhodnutí s otestovaným záložním plánem. Nedovolte, aby šlo o náhodu, které si nikdo nevšiml, dokud neselhala.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Těžké formální kontroly | Silné ujištění; připravené na audit i regulátora | Zpomalují dodávání; zvou k odškrtávání a obcházení |
| Lehké kontroly podle rizika | Rychlé; úsilí soustředěné na skutečnou expozici | Vyžadují zralý úsudek; mezery, je-li riziko posouzeno špatně |
| Jednorázový audit | Známý; jasný okamžik prošel, či neprošel | Chytá posun pozdě; pobídka připravovat se jen na den auditu |
| Průběžné sledování kontrol | Včasné odhalení posunu; méně shonu před auditem | Počáteční investice do automatizace; náklady nástrojů a instrumentace |
| Konsolidace a jeden dodavatel | Nižší náklady; jednodušší; páka objemu | Koncentrační riziko; jediný bod selhání; uzamčení |
| Redundance a více dodavatelů | Odolnost; žádný jediný bod selhání | Vyšší náklady a složitost; víc k údržbě a zabezpečení |

Opakujícím se kompromisem je ujištění proti rychlosti. Řešením je přiměřenost plus automatizace. Plošné těžké kontroly zpomalují všechny a hůř, učí týmy brát soulad jako divadlo k obelstění. Čistě lehké kontroly závisejí na úsudku, který nemá každý tým. Cesta skrz: hloubku kontroly slaďte s důsledkem a kontroly zautomatizujte do dodávací pipeline, takže ujištění vzniká samým stavěním, místo aby se přišroubovávalo dodatečně. Kompromis koncentrace (účinnost proti odolnosti) nemá univerzální odpověď. Rozhodujte o něm u každé kritické závislosti vědomě, s přijatým rizikem zdokumentovaným a záložním plánem otestovaným.

## Otázky k diskusi s týmem

1. **Jak budete klasifikovat systémy podle kritičnosti, aby hloubka kontroly odpovídala důsledku?** Přiměřenost je řešením napětí mezi ujištěním a rychlostí: berete-li každý systém jako maximálně kritický, plýtváte úsilím a učíte týmy obcházet soulad, neberete-li nic jako kritické, přistihnou vás nechráněné. Potřebujete výslovné rozvrstvení, které každý systém váže na apetit k riziku stanovený nahoře, aby interní nástroj s nízkými sázkami a systém dávek pro občany nenesly tytéž kontroly. Do diskuse přineste doklady: vypište své systémy, data a dosah škody každého a kontroly, které se dnes uplatňují, a hledejte nesoulady oběma směry. Odpověď by měla změnit, co zautomatizujete do pipeline a co necháte na lidském úsudku, a týmům dát jasný základ pro každodenní kompromisy místo hádání. Bez dohodnutých úrovní je přiměřenost jen slovo.

2. **Umíte během minut odpovědět na otázku „jsme zasaženi?“, až příště kritická závislost zveřejní zranitelnost?** Když se rozbije široce používaná komponenta, organizace, které reagují rychle, už mají inventář SBOM, který mapuje každé místo použití komponenty, včetně tranzitivních open-source závislostí. Je-li vaše poctivá odpověď „dny“ nebo „museli bychom se jít podívat“, je ta mezera rozdílem mezi ohraničenou reakcí a shonem. Přineste doklad: vyberte skutečnou knihovnu, na které závisíte, a změřte, jak dlouho trvá vypsat každou službu, která ji dodává. Odpověď by měla pohánět investici do generování SBOM v pipeline, fixace a podepisování artefaktů a ověřování původu, aby expozice byla dotazem, ne vyšetřováním. Je to riziko dodavatelského řetězce a slabiny vašich dodavatelů už jsou vašimi slabinami.

3. **Které služby dostávají úplná cvičení převzetí a obnovy ze zálohy, jak často a kdo podepisuje, že prošly?** Netestované zálohy a netestované převzetí jsou předpoklady, ne schopnosti, a organizace to objevují při skutečné katastrofě, ne před ní. Proveďte analýzu dopadu, abyste z potřeby byznysu stanovili pro každou službu cílové doby a body obnovy, a pak na tyto úrovně navažte četnost cvičení. Přineste doklady: kdy byla u vaší nejkritičtější služby naposled skutečně procvičena úplná obnova od začátku do konce a splnila uvedené RTO? Odpověď by měla vytvořit plán rutinních mezisystémových cvičení DR, jejichž výsledky se hlásí vedení, protože právě správa na úrovni podniku vynáší mezisystémové závislosti, které jediný tým nevidí. Kde kvůli účinnosti přijímáte koncentraci v jediném regionu nebo u jediného dodavatele, udělejte z ní vědomé, zdokumentované a vlastněné rozhodnutí s otestovaným záložním plánem.

4. **Které vaše kontroly vytvářejí doklady automaticky jako vedlejší produkt provozu a které stále závisejí na tom, že někdo doklady sestaví při auditu?** Kontrola, kterou neumíte předvést, je kontrola, kterou nemáte, a organizace, které audity přežijí v klidu, jsou ty, jejichž pipelines vydávají neměnné, časově orazítkované záznamy významných akcí, aniž by si někdo musel pamatovat je sbírat. Protilehlý tah je skutečný: automatizace kontrol do pravidel jako kód a průběžného sledování stojí počáteční inženýrské úsilí, zatímco jednorázové shromažďování dokladů působí levněji, dokud nepřijde roční shon a neukáže se, že se posun celé měsíce hromadil. Do diskuse přineste doklady: u hrstky hlavních kontrol se ptejte, zda důkaz právě teď existuje v úložišti odolném proti manipulaci, zda ho mohou změnit lidé, které logy zaznamenávají, a kolik hodin by trvala rekonstrukce čtvrtletní činnosti. Odpověď by měla směrovat investice k průběžnému sledování kontrol a branám v pipeline před ručním potvrzováním. V podnikovém a státním prostředí je nejsilnější pozicí dát auditorům přístup ke čtení živých dashboardů kontrol, čímž se audit mění z pravidelné rekonstrukce v průběžné vzorkování stálého proudu dokladů.

5. **Fungují tři linie obrany skutečně jako oddělené povinnosti, nebo se vlastnictví rozmazalo tak, že lidé, kteří systém staví, o něm zároveň ujišťují?** Nezávislost je celý smysl modelu: týmy vlastní a řídí svá rizika v první linii, rizika a soulad stanovují politiku a kladou otázky ve druhé a interní audit nezávisle ujišťuje ve třetí, a když se tyto role zhroutí jedna do druhé, ujištění se mění v úkol, který si známkujete sami. Napětím je, že vytlačení vlastnictví rizika na dodávací týmy může působit pomaleji a svárlivěji než jeho pohlcení centrální funkcí, a přitom centrální pohlcení potichu odstraňuje odpovědnost tam, kde riziko skutečně vzniká. Přineste doklad: zmapujte nedávné významné rozhodnutí o riziku a jmenujte, kdo ho vlastnil, kdo ho zpochybnil a kdo o něm nezávisle ujistil, a pak ověřte, zda některá skupina nehrála dvě z těchto rolí. Diskuse by také měla vynést, zda je nahoře apetit k riziku stanoven výslovně, protože bez něj každý tým hádá, kolik rizika nést. U regulovaného podniku nebo státního úřadu je odpovědný úředník, který formálně přijímá zbytkové riziko a je odlišný od týmu, jenž systém postavil, často tvrdým požadavkem, ne příjemností.

6. **Kde mnoho vašich služeb potichu závisí na jediné věci a kdo na úrovni portfolia tuto koncentraci vlastní?** Konsolidace na jediný cloudový region, jednoho poskytovatele autentizace, jednoho klíčového dodavatele, jednu databázi nebo jednoho člověka přináší skutečnou účinnost a páku objemu a stejně spolehlivě vyrábí jediné body selhání, které žádný jednotlivý tým nevidí, protože každý vidí jen svůj řez. Poctivým kompromisem je účinnost proti odolnosti a nemá univerzální odpověď: redundance a strategie více regionů nebo dodavatelů kupují odolnost za peníze, složitost a větší povrch k zabezpečení. Přineste doklad: pokuste se o mapu sdílených závislostí na úrovni portfolia a hledejte úzká místa, kde se jediný výpadek kaskádovitě šíří na mnoho služeb, a pak ověřte, které z těchto koncentrací někdo skutečně vlastní. Odpověď by měla proměnit náhodnou koncentraci ve vědomá, zdokumentovaná a záložním plánem otestovaná rozhodnutí u nejkritičtějších závislostí. V podnikových a státních portfoliích je regionální výpadek, který odhalí službu pro občany vázanou na jediný region, přesně tím selháním, které budou regulátoři i veřejnost zpětně zkoumat, proto ho zmapujte před katastrofou, ne během ní.

## Pohled podle sektoru

**Startup.** S hrstkou lidí a bez rezervy na oddělení rizik udělejte z ujištění vedlejší produkt stavění, ne samostatnou funkci. Veďte jeden krátký registr rizik s vlastníkem a rozhodnutím o ošetření u každé položky, opřete se o zprávu SOC 2 svého poskytovatele cloudu místo psaní kontrol od nuly a generujte SBOM v pipeline, aby „jsme vystaveni?“ byl v den, kdy se objeví vada závislosti, dotaz. Svou jedinou do očí bijící koncentraci pojmenujte nahlas, obvykle jde o jediného člověka, který umí nasazovat, a dejte k němu do dvojice někoho dalšího, aby znalost neuvízla v jedné hlavě.

**Malá firma.** Nemáte vyhrazeného specialistu na rizika či audit a rozpočet je těsný, proto ujištění kupujte, nestavte: upřednostňujte dodavatele, jejichž potvrzení SOC 2 nebo ISO 27001 už nesou doklady, které byste jinak museli vytvářet sami. Omezené úsilí utraťte tam, kde je důsledek nejvyšší, jeden registr rizik a měsíční cvičení obnovy ze zálohy poráží propracovaný rámec, který nikdo neudržuje. Smlouvy berte jako kontrolu a do dohod s dodavateli pište podmínky oznamování úniků a ukončení, abyste jejich riziko nedědili naslepo.

**Podnik.** Určujícím problémem je měřítko napříč mnoha týmy: provozujte model tří linií, veďte po službách registry rizik, které se svinují do pohledu portfolia na úrovni představenstva, a nahoře stanovte výslovný apetit k riziku, aby týmy přestaly hádat. Klíčové kontroly zakódujte jako pravidla jako kód vynucovaná v pipeline, dejte auditorům přístup ke čtení živých dashboardů kontrol místo přípravy na roční audity a koncentrační riziko mapujte na úrovni portfolia, protože žádný jednotlivý tým sdílená úzká místa nevidí. Hloubku kontroly slaďte s důsledkem výslovnými úrovněmi kritičnosti, aby přiměřenost byla skutečná, ne heslo.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí každou volbu. Řiďte se formálním autorizačním procesem, v němž odpovědný úředník přijímá zbytkové riziko, udržujte průběžné monitorování, aby autorizace byla trvalým stavem, ne jednorázovým certifikátem, a do smluv s dodavateli pište práva na audit a přenositelnost dat. Protože se regionální výpadek, který odhalí službu pro občany vázanou na jediný region, stane veřejnou záležitostí, nařiďte u nejkritičtějších služeb převzetí ve více regionech a otestované obnovy a výsledky cvičení obnovy po havárii hlaste vedení v pevném rytmu.

## Příklady

**Startup.** Šestičlenný health-tech startup pracující s údaji pacientů si oddělení rizik dovolit nemůže, proto dělá z ujištění vedlejší produkt stavění. Vede jeden krátký registr rizik ve sdíleném dokumentu s vlastníkem a rozhodnutím o ošetření u každé položky a přezkoumává ho na pátečním standupu. Opírá se o zprávu SOC 2 svého poskytovatele cloudu místo psaní vlastních kontrol od nuly, v pipeline generuje SBOM, takže v den, kdy se objeví vada závislosti, umí odpovědět na „jsme vystaveni?“, a každý měsíc provádí cvičení obnovy ze zálohy, protože netestovaná záloha je jen naděje. Svou jedinou do očí bijící koncentraci také pojmenuje nahlas: jediného zakladatele, který umí nasazovat, a dá k němu do dvojice druhého inženýra, aby znalost neuvízla v jedné hlavě.

**Podnik.** Platební firma funguje pod trvalým regulatorním dohledem. Provozuje model tří linií. Udržuje po službách registry rizik svinuté do dashboardu na úrovni představenstva. Své klíčové kontroly kóduje jako pravidla jako kód vynucovaná v nasazovací pipeline. Schválení změn, udělení přístupů a změny konfigurace vydávají neměnné auditní události do úložiště odolného proti manipulaci. Místo přípravy na roční audity firma dává auditorům přístup ke čtení živých dashboardů kontrol, čímž mění audit ve vzorkování průběžných dokladů. Když široce používaná open-source knihovna zveřejní kritickou vadu, inventář SBOM firmy odpoví na „kde jsme vystaveni?“ během minut.

**Státní správa.** Státní úřad se řídí formálním autorizačním procesem, než smí jakýkoli systém běžet. Vyžaduje zdokumentované kontroly, nezávislé posouzení a odpovědného úředníka, který přijímá zbytkové riziko. Udržuje průběžné monitorování, takže autorizace je trvalým stavem, ne jednorázovým certifikátem. Regionální výpadek cloudu jednou odhalil závislost na jediném regionu v systému dávek pro občany. V reakci na to úřad zmapoval [koncentrační riziko](https://en.wikipedia.org/wiki/Concentration_risk) napříč portfoliem, nařídil převzetí ve více regionech a otestované obnovy u svých nejkritičtějších služeb a nyní provádí pravidelná cvičení obnovy po havárii, jejichž výsledky hlásí vedení.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnosti rizik a ujištění dominuje předejitá katastrofická ztráta: velký únik, regulatorní sankce, dlouhý výpadek kritické služby nebo kompromitace dodavatelského řetězce. Tyto události jsou jednotlivě vzácné, ale jednotlivě obrovské. Jediný předejitý incident může převýšit víceleté náklady celého programu ujištění. Vedle předcházení ztrátám zralé ujištění snižuje průběžnou cenu souladu, protože doklady vznikají automaticky, místo aby se sestavovaly v panice. Usnadňuje získávání regulovaných zakázek a procházení due diligence zákazníků. A zrychluje reakci na incidenty, protože svou expozici už znáte.

Náklady přijetí zahrnují lidi pro rizika a audit, nástroje pro sledování a doklady a inženýrské úsilí na automatizaci kontrol do pipelines. Cena *nepřijetí* je očekávaná hodnota katastrof, kterým jste nezabránili, plus pomalá daň ruční přípravy auditů a reputační škoda, která se po jakémkoli veřejném selhání skládá. Když argumentujete vedení, vyčíslete malý počet věrohodných nejhorších případů a jejich pravděpodobnost. Průběžné sledování kontrol rámujte jako výměnu velké, nepředvídatelné a občasné ztráty za malý, stálý a předvídatelný náklad. Zdůrazňujte celkové náklady vlastnictví: kontrola zautomatizovaná jednou splácí náklady auditu každý další rok.

## Antivzory a úskalí

- **Soulad odškrtáváním.** Vytváření dokumentů, které uspokojí auditora, zatímco skutečná kontrola nefunguje.
- **Divadlo dne auditu.** Systémy, které vyhovují jen v týdnech před ročním auditem a po zbytek roku se rozjíždějí.
- **Registr rizik jako hřbitov.** Registr, který se jednou vyplní a nikdy znovu neotevře, odpojený od skutečných rozhodnutí.
- **Netestované DR.** Plány zálohování a převzetí, které nikdy neprošly cvičením, a proto při potřebě nefungují.
- **Důvěra dodavateli podle loga.** Předpoklad, že známý dodavatel je bezpečný bez dokladů, a úplné ignorování tranzitivních závislostí.
- **Neviditelná koncentrace.** Konsolidace na jeden region, dodavatele nebo člověka kvůli účinnosti, aniž by někdo vlastnil vzniklý jediný bod selhání.
- **Ujištění jako brzda dodávání.** Těžké centrální kontroly bez přiměřenosti, které týmy obcházejí a vytvářejí stínové systémy bez jakéhokoli ujištění.
- **Logy, které umí upravit aktér.** Auditní stopy, které mohou měnit auditovaní lidé a které nic nedokazují.

## Model zralosti

**Úroveň 1: Zahájení.** Riziko se řeší reaktivně po incidentech. Neexistuje sdílený rámec ani registr. Kontroly jsou nezdokumentované a neověřené a audity jsou bolestivé ruční shony. Koncentrace a riziko dodavatelů se nezkoumají a jediné body selhání vyplouvají, až když selžou.

**Úroveň 2: Rozvoj.** Objevují se základní praxe, ale liší se podle týmů. Pro hlavní systémy existují nějaké registry rizik a přijímá se rámec kontrol, aby audity prošly, ale příprava je ruční a jednorázová. Klíčoví dodavatelé se posuzují při zapojení, ne potom. Zálohy existují, ale zřídka se testují a známé jsou jen některé jediné body selhání.

**Úroveň 3: Standardizace.** Model tří linií a společný rámec jsou zdokumentované a vynucované v celé organizaci a dávají jeden slovník rizik, který umožňuje porovnávat a svinovat expozici. Mnoho kontrol je zautomatizováno do pipelines a průběžné sledování pokrývá klíčové kontroly. Vedou se inventáře dodavatelů a závislostí včetně SBOM; DR se testuje podle plánu; a koncentrační riziko se mapuje na úrovni portfolia, místo aby se ponechalo jednotlivým týmům.

**Úroveň 4: Řízení.** Ujištění se měří a řídí proti základním hodnotám, nejen dokumentuje. Pokrytí kontrolami, doba odhalení posunu, míry úspěšnosti cvičení DR proti stanoveným RTO a RPO, střední doba odpovědi na „jsme zasaženi?“ po zveřejnění a zbytkové riziko oproti stanovenému apetitu se sledují jako metriky a hlásí vedení. Odchylky od základní hodnoty spouštějí akci, kritéria zastavení a lhůty nápravy se vynucují na dokladech a každé významné rozhodnutí pokračovat, či ne se dělá proti číslům, ne tvrzením.

**Úroveň 5: Orchestrace.** Ujištění se průběžně zlepšuje a je integrované napříč organizací. Auditoři vzorkují živé doklady, apetit k riziku pohání přiměřené kontroly, které se přizpůsobují posunu rizikového profilu, a integrita dodavatelského řetězce se ověřuje v pipeline. Cvičení DR jsou rutinní a mezisystémová, rozhodnutí o koncentraci jsou vědomá, vlastněná a otestovaná záložním plánem a riziko a ujištění jsou vetkané do plánování portfolia a strategie, takže organizace kontroly převažuje, jak se mění její expozice.

## Náměty k diskusi

- Jak stanovit smysluplný apetit k riziku, který týmy skutečně využijí ke každodenním kompromisům?
- Kde leží správná hranice mezi kontrolami zautomatizovanými v pipeline a kontrolami, které vyžadují lidský úsudek?
- Kdy je přijetí koncentračního rizika kvůli účinnosti správnou volbou a jak to rozhodnutí v čase udržet poctivé?
- Kolik ujištění o dodavatelském řetězci je přiměřené pro malou tranzitivní závislost proti kritickému dodavateli s hlubokým přístupem?
- Může průběžné sledování kontrol někdy plně nahradit nezávislý audit, nebo nezávislost vyžaduje člověka zvenčí?
- Jak zabráníte, aby se funkce rizik a ujištění staly úzkým hrdlem dodávání, které týmy obcházejí?

## Hlavní poznatky

- Riziko se řídí na přijatou úroveň, vlastní se tam, kde vzniká, a dokládá doklady, ne tvrzením.
- Upřednostňujte průběžné automatizované sledování kontrol před jednorázovými audity, aby se posun zachytil brzy a doklady vznikaly jako vedlejší produkt provozu.
- Riziko třetích stran a dodavatelského řetězce (včetně tranzitivních open-source závislostí) je vaše riziko; inventarizujte ho, vyžadujte SBOM a ověřujte původ.
- Kontinuita podnikání a DR jsou schopnosti jen tehdy, jsou-li otestované; netestované zálohy a převzetí jsou předpoklady.
- Koncentrační riziko a jediné body selhání jsou starosti úrovně portfolia neviditelné jednotlivým týmům; zmapujte je a konsolidaci udělejte vědomým a záložním plánem otestovaným rozhodnutím.
- Obchodnímu zdůvodnění dominuje předejitá katastrofa; vyměňte velkou nepředvídatelnou občasnou ztrátu za malý stálý předvídatelný náklad.

## Reference a další četba

- ISO 31000, *Risk Management: Guidelines*
- ISO/IEC 27001 and 27005, *Information Security Management* and *Information Security Risk Management*
- NIST, *Risk Management Framework (SP 800-37)* and *Security and Privacy Controls (SP 800-53)*
- NIST, *Secure Software Development Framework (SP 800-218)* and *Cybersecurity Framework*
- Committee of Sponsoring Organisations of the Treadway Commission (COSO), *Enterprise Risk Management: Integrating with Strategy and Performance*
- AICPA, *SOC 2 Trust Services Criteria*
- The Open Group, *FAIR (Factor Analysis of Information Risk)*
- Betsy Beyer et al., *Site Reliability Engineering* (Google)
- Institute of Internal Auditors, *The Three Lines Model*
