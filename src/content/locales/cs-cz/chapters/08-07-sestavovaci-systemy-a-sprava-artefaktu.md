# 8.7 Sestavovací systémy a správa artefaktů

## Přehled a motivace

Sestavení je místem, kde se váš zdrojový kód mění v něco, co lze dodat. Každá pipeline z kapitoly 8.1 začíná zde: než můžete cokoli testovat, skenovat, nasazovat nebo povyšovat, musí sestavovací systém proměnit strom zdrojových souborů v konkrétní artefakt, zkompilovanou binárku, balíček, obraz kontejneru nebo sadu statických prostředků. Je-li tento první krok pomalý, nestabilní nebo nereprodukovatelný, škodu zdědí každý krok po něm. Sestavení, které na dvou strojích dává různý výstup, podkopává každý test, který spustíte, a každé schválení, které získáte, protože to, co jste prověřili, není prokazatelně to, co dodáváte.

Tato kapitola je o tomto prvním kroku a jeho výstupu: o sestavovacím systému, který vytváří artefakty, a o správě artefaktů, která je ukládá, verzuje, zabezpečuje a povyšuje. Je záměrně užší než kapitola 8.1, která pokrývá celou pipeline průběžné integrace a průběžného dodávání (CI/CD). Zde je tématem samo sestavení a artefakty, které vydává. Doplňuje kapitolu 2.10 o správě softwarové konfigurace, která řídí, jak sledujete a kontrolujete vstupy, a kapitolu 2.18 o správě závislostí a dodavatelského řetězce, která řídí cizí kód, který vtahujete. Sestavení je místo, kde se tyto vstupy setkávají: zdroj, závislosti a konfigurace se sbíhají do jediného neměnného výstupu.

U velkých týmů jsou sázky konkrétní. Když stovky inženýrů mnohokrát denně čekají na víceminutová sestavení, úhrnný ztracený čas převyšuje téměř jakýkoli jiný inženýrský náklad. Jsou-li artefakty měnitelné, nesledované nebo znovu sestavované pro každé prostředí, ztrácíte schopnost s jistotou říct, co běží v produkci. V podnikovém a státním prostředí tato dohledatelnost není volitelná. Auditoři a bezpečnostní pracovníci potřebují doklady, že binárka v produkci pochází z revidovaného zdroje, sestaveného důvěryhodným systémem, se zaznamenaným řetězcem správy. Disciplinovaná praxe sestavení a artefaktů mění tyto doklady ve vedlejší produkt běžné práce místo shonu před každým auditem.

## Klíčové zásady

- Sestavení je prvním krokem dodávání: jeho rychlost a správnost berte jako produkční starosti.
- Cílem jsou reprodukovatelná a tam, kde to jde, hermetická sestavení: stejné vstupy, stejný výstup, pokaždé.
- Artefakt sestavte jednou a přesně ten povyšujte napříč prostředími.
- Artefakty udělejte neměnnými a adresovanými obsahem a verzujte je smysluplně.
- Artefakty ukládejte do spravovaného repozitáře s uchováváním, řízením přístupu a doloženým původem.
- Cachujte agresivně, ale cache berte jako bezpečnostní hranici, ne jen jako trik pro rychlost.
- Původ, podpisy a soupis materiálu zachytávejte při sestavení, ne dodatečně.

## Doporučení

### Sestavení berte jako první krok dodávání

Váš sestavovací systém je produkční infrastruktura a tak byste ho měli financovat a udržovat. Rychlé a správné vytvoření artefaktu je základ, na němž CI/CD (kapitola 8.1) stojí. Když týmy berou sestavení jako dodatečný nápad, hromadu shellových skriptů bez vlastníka, platí za to nestabilními pipelines, záhadnými vadami typu „u mě to funguje“ a pomalou zpětnou vazbou, která nahlodává celý inženýrský tok popsaný v části 11. Dejte sestavení vlastníka, definici ve správě verzí vedle kódu (kapitola 2.14 o struktuře repozitáře) a stejnou disciplínu revize jako jakémukoli jinému kritickému systému.

### Sestavení udělejte reprodukovatelnými, a kde to jde, hermetickými

[Reprodukovatelné sestavení](https://en.wikipedia.org/wiki/Reproducible_builds) dává z téhož zdroje bitově identický výstup, takže ho kdokoli může nezávisle sestavit znovu a ověřit, že artefakt odpovídá zdroji. Právě tato vlastnost vám dovoluje věřit, že binárka nebyla mezi commitem a nasazením pozměněna. Dosáhnout toho znamená odstranit zdroje nedeterminismu: vložená časová razítka, absolutní cesty k souborům, náhodné pořadí sestavování a síťové stahování, jehož výsledky se v čase rozjíždějí.

Hermetické sestavení jde dál tím, že předem deklaruje každý vstup a běží v izolovaném prostředí, které nemá přístup k síti ani k okolnímu stavu hostitele. Do sestavení nevstoupí nic, co jste nedeklarovali: fixované verze nástrojového řetězce, fixované závislosti, výslovné zdrojové soubory. Hermetičnost je to, díky čemu je reprodukovatelnost spolehlivá, ne šťastná náhoda. Plná hermetičnost má skutečnou cenu v nástrojích a disciplíně, proto ji berte jako směr, ne jako buď a nebo. I částečný pokrok, fixace verze překladače, zahrnutí nebo zamčení závislostí, odstranění časových razítek, vám koupí většinu důvěry za zlomek úsilí.

### Závislosti řešte deterministicky pomocí lockfilů

Každé sestavení vtahuje cizí kód a způsob jeho rozřešení rozhoduje, zda je vaše sestavení deterministické. [Lockfile](https://en.wikipedia.org/wiki/Lock_file) zaznamenává přesnou rozřešenou verzi a kryptografický otisk každé přímé i tranzitivní závislosti, takže sestavení za několik měsíců se rozřeší do přesně téhož grafu. Lockfile commitujte, jeho změny berte jako revidovatelné události a otisky ověřujte při každém stažení, aby pozměněný balíček proti proudu nemohl proklouznout bez povšimnutí. Je to stavební tvář disciplíny dodavatelského řetězce z kapitoly 2.18. Bez lockfilu vám „včera se to sestavilo“ neříká nic o tom, co se sestaví dnes, protože plovoucí rozsah verzí může potichu stáhnout nové vydání nebo útočník může zveřejnit škodlivé.

### Používejte inkrementální sestavování a cache, místně i vzdáleně

Nikdo by neměl znovu sestavovat to, co se nezměnilo. Inkrementální sestavení sledují, které vstupy krmí které výstupy, a přestaví jen části zasažené změnou. Cache sestavení ukládá výstupy předchozí práce pod klíčem daným otiskem vstupů, takže nezměněný cíl se stáhne místo aby se počítal znovu. Místní cache zrychluje smyčku jednoho vývojáře; vzdálená nebo distribuovaná cache sestavení sdílí výsledky napříč celým týmem a flotilou CI, takže první, kdo daný vstup sestaví, zaplatí cenu a ostatní dostanou zásah v cache. U velkého monorepa je to rozdíl mezi desetiminutovým a desetivteřinovým sestavením.

Odměnou je rychlost zpětné vazby vývojářům, což je jedna z nejvýnosnějších investic, jaké můžete udělat. Rychlá a správná zpětná vazba drží inženýry v tahu a zkracuje smyčku mezi psaním kódu a zjištěním, zda funguje. Správnost cache ale pečlivě střežte: klíč cache, který vynechá skutečný vstup (proměnnou prostředí, verzi nástroje), dává zastaralé výsledky, jejichž ladění dohání k šílenství. Cache je důvěryhodná jen tak, jak úplné je otiskování jejích vstupů.

### Volte sestavovací nástroje podle svého měřítka

Sestavovací nástroje leží na spektru. Na lehkém konci [Make](https://en.wikipedia.org/wiki/Make_(software)) a jazykově nativní nástroje modelují prostý graf závislostí a stačí pro jedinou službu nebo malé repo. Uprostřed nástroje ekosystému, jako Gradle a Maven pro svět Javy nebo standardní řetězce pro Go, Rust a JavaScript, přidávají řešení závislostí a konvence. Na těžkém konci systémy založené na grafech, jako [Bazel](https://en.wikipedia.org/wiki/Bazel_(software)) a podobné nástroje pro monorepa, modelují celé sestavení jako jemný hermetický [orientovaný acyklický graf](https://en.wikipedia.org/wiki/Directed_acyclic_graph) cílů, který umožňuje přesnou inkrementálnost, vzdálenou cache a vzdálené provádění napříč velkou kódovou bází.

Těžší nástroje se vyplatí, máte-li mnoho vzájemně závislých projektů, velké monorepo (kapitola 2.14) nebo doby sestavení, které dusí týmy. Stojí skutečnou investici: strmější křivku učení, úsilí migrace a vyhrazený tým na údržbu definic sestavení. Nástroje třídy Bazel nepřijímejte proto, že jsou v módě. Přijměte je, když je váš graf sestavení natolik velký, že jemná cache a paralelismus získají zpět víc inženýrského času, než kolik provoz nástroje stojí. Pro většinu malých a středních systémů je ideálem dobrý nástroj ekosystému se vzdálenou cache.

### Artefakty ukládejte do spravovaného repozitáře

Jakmile artefakt sestavíte, potřebuje domov. [Repozitář artefaktů](https://en.wikipedia.org/wiki/Software_repository) (také registr) ukládá vaše balíčky, obrazy kontejnerů a binárky s verzováním, řízením přístupu a metadaty. Je protějškem repozitáře zdrojového kódu: zdroj dovnitř, artefakty ven, obojí spravované. Dobrý repozitář vám dává jediné důvěryhodné místo k publikaci a získávání interních artefaktů, zprostředkuje a cachuje externí, abyste při každém sestavení nesahali na veřejný internet, a zaznamenává, kdo co a kdy zveřejnil. Obrazy kontejnerů mají vlastní konvence registrů a jiné typy balíčků své, ale disciplína je stejná: v produkci neběží nic, co nepochází ze spravovaného úložiště s řízeným přístupem.

### Artefakty verzujte, udělejte je neměnnými a adresovanými obsahem

Každému artefaktu dejte smysluplnou verzi. [Sémantické verzování](https://en.wikipedia.org/wiki/Software_versioning) (major.minor.patch) sděluje spotřebitelům povahu změny: navýšení major signalizuje nekompatibilní změnu, minor přidává kompatibilní funkce, patch opravuje chyby. Vedle lidsky čitelné verze identifikujte každý artefakt kryptografickým otiskem jeho obsahu, takže je adresovaný obsahem. Adresa obsahu, často zvaná digest, je otisk, který se změní, změní-li se jediný bajt, což vám umožňuje jednoznačně odkázat na přesný artefakt a odhalit jakoukoli manipulaci.

Zveřejněné artefakty udělejte neměnnými: jakmile je verze zveřejněná, už se nemění. Zveřejnění jiných bajtů pod stejnou verzí je hrozbou dodavatelského řetězce a noční můrou ladění, protože dva lidé mohou mít „verzi 1.4.2“ a různý software. Měnitelné štítky jako „latest“ jsou pro lidi pohodlné, ale pro cokoli, na čem záleží, se musejí vždy rozřešit na konkrétní neměnný digest, který zaznamenáte. Nasazujte podle digestu, ne podle plovoucího štítku, aby to, co jste testovali, bylo prokazatelně to, co provozujete.

### Sestavte jednou, povyšujte všude

Artefakt sestavte jedenkrát a tentýž artefakt posouvejte prostředími: vývoj, staging, produkce. Toto pravidlo „sestav jednou, povyšuj všude“ je nejdůležitější praxí správy artefaktů. Sestavujete-li pro každé prostředí znovu, zahodili jste záruku, že testovaný artefakt je ten nasazený, protože každé nové sestavení může stáhnout jinou závislost nebo běžet na trochu jiném stroji. Povýšení je operace nad metadaty: už sestavený a otestovaný digest označíte za schválený pro další prostředí a nakonfigurujete ho pro to prostředí externalizovanou konfigurací (kapitola 2.10), ne novým sestavením. Binárka tak zůstává konstantní a konfigurace proměnná, což je přesně oddělení, které chcete kvůli spolehlivosti i auditovatelnosti.

### Zachytávejte původ, podepisujte artefakty a vytvářejte SBOM

Při sestavení zaznamenejte, odkud artefakt pochází, a doložte, že nebyl pozměněn. Původ (provenance) je podepsané prohlášení, jak byl artefakt sestaven: z kterého commitu, kterým sestavovačem, z jakých vstupů. Podpis artefaktu umožňuje spotřebitelům ověřit autentičnost a integritu dřív, než ho spustí, a ověřování podpisů při nasazení smyčku uzavírá. [Softwarový soupis materiálu](https://en.wikipedia.org/wiki/Software_supply_chain) (SBOM), úplný inventář komponent a závislostí uvnitř artefaktu, vám umožňuje odpovědět na otázku „jsme zasaženi?“ během minut, když se zveřejní nová zranitelnost, místo abyste dny brouzdali logy sestavení.

Rámce jako SLSA (Supply-chain Levels for Software Artifacts) dávají odstupňovaný model integrity při sestavení: vyšší úrovně vyžadují hermetická izolovaná sestavení a nepadělatelný původ. Vše vytvářejte v sestavení, kde je informace autoritativní a levně získatelná, ne rekonstruovaná dodatečně, kdy je drahá a nespolehlivá. Tato práce přímo slouží životnímu cyklu bezpečného vývoje softwaru z kapitoly 4.9 a starostem o dodavatelský řetězec z kapitoly 2.18.

### Zabezpečte cache a řiďte uchovávání a náklady

Sdílená cache sestavení je sdílenou hranicí důvěry. Umí-li útočník zapsat otrávený záznam, každý spotřebitel, který ho stáhne, spustí kompromitovaný kód a výhoda rychlosti se stane plochou útoku. Cache chraňte autentizací, oprávnění k zápisu úzce vymezte (často jen důvěryhodné CI, nikdy vývojářské notebooky) a zajistěte, aby klíče cache otiskovaly každý skutečný vstup, takže se otrávený nebo zastaralý záznam nemůže tvářit jako legitimní. Otrávení cache berte jako skutečný model hrozby, zejména u vzdálených cache sdílených mezi týmy.

Artefakty také hromadí náklady. Obrazy kontejnerů a výstupy sestavení jsou velké a neomezený registr roste, dokud účty za úložiště a pomalé vyhledávání problém nevynutí. Definujte politiky uchovávání: uchovávejte každý artefakt povýšený do produkce a vše, na co odkazuje běžící systém, staré vývojové a pull request sestavení expirujte automaticky a zaznamenávejte, co jste smazali. Cílem je úložiště, které drží to, co potřebujete k reprodukovatelnosti a auditu, a shazuje šum, za cenu, kterou si vědomě zvolíte, ne takovou, která vás překvapí.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| Těžký grafový sestavovací nástroj (třída Bazel) | Jemná inkrementálnost, vzdálená cache a provádění, škáluje na obrovská monorepa | Strmá křivka učení, náklady migrace, potřebuje vyhrazený tým sestavení |
| Lehký sestavovací nástroj (Make, nativní) | Jednoduchý, malá režie, rychlé přijetí | Slabá inkrementálnost a cache ve velkém, slabá hermetičnost |
| Vzdálená nebo distribuovaná cache sestavení | Sdílené výsledky, dramatické zrychlení napříč flotilou | Plocha pro otrávení cache, správnost závisí na úplném otiskování vstupů |
| Plně hermetická sestavení | Spolehlivá reprodukovatelnost, silný původ | Skutečné náklady nástrojů a disciplíny, těžší místní postupy |
| Sestavit jednou, povyšovat všude | Testovaný artefakt je ten dodaný, čistá auditní stopa | Vyžaduje externalizovanou konfiguraci a disciplinované povyšování |
| Neměnné artefakty adresované obsahem | Odhalitelná manipulace, jednoznačné odkazy | Méně pohodlné než plovoucí štítky, víc úložiště ke správě |
| Dlouhé uchovávání artefaktů | Plná reprodukovatelnost a auditní historie | Náklady úložiště, pomalejší vyhledávání bez politiky úklidu |

Opakujícím se napětím je rychlost proti důvěře. Cache, sdílené sestavovací farmy a plovoucí štítky všechny zrychlují a zpohodlňují sestavení a každé, použito nedbale, oslabuje vaši schopnost přesně říct, co jste sestavili, a doložit, že to nebylo pozměněno. Vyřešte to tak, že důvěryhodná cesta bude tou rychlou. Úplný otisk vstupů dělá cache rychlou i správnou. Nasazení podle digestu je stejně rychlé jako podle štítku a mnohem bezpečnější. Vytvoření SBOM při sestavení stojí vteřiny a šetří dny. Volit mezi rychlostí a integritou musíte zřídka, když integritu do rychlé cesty zabudujete od začátku.

## Otázky k diskusi s týmem

1. **Dokážeme dnes znovu sestavit produkční artefakt z minulého čtvrtletí a dostat tytéž bajty, a pokud ne, co chybí?** Je to nejostřejší zkouška vaší stavební disciplíny, protože reprodukovatelnost závisí na tom, že společně fungují fixované řetězce nástrojů, zamčené závislosti a odstraněný nedeterminismus. Vyberte konkrétní artefakt dodaný před pár měsíci a skutečně ho zkuste znovu sestavit ze zaznamenaného commitu. To, co se z pokusu dozvíte, je cennější než jakýkoli dokument o pravidlech: možná plaval rozsah závislosti, možná nikdy nebyla fixovaná verze překladače, možná je zapečené časové razítko. Nalezené mezery jsou vaším backlogem reprodukovatelnosti a jejich uzavření vám umožňuje věřit, že to, co jste auditovali, je to, co provozujete, na čem v regulovaných a státních prostředích, kde je řetězec správy právním požadavkem, nesmírně záleží.

2. **Sestavujeme každý artefakt jednou a povyšujeme ho, nebo sestavujeme pro každé prostředí znovu, a jak bychom to doložili?** Mnoho týmů věří, že povyšují jediný artefakt, ale při bližším pohledu zjistí, že staging i produkce spouštějí čerstvé sestavení s jemně odlišnými vstupy. Vystopujte jedno skutečné vydání od commitu do produkce a ověřte, zda všemi prostředími prošel přesně týž digest, nebo zda cestou vznikaly nové bajty. Najdete-li nové sestavování, našli jste místo, kde jsou vaše testovací záruky slabší, než jste si mysleli, protože testovaný a nasazený artefakt nejsou prokazatelně totožné. Oprava, externalizace konfigurace, aby binárka zůstala konstantní a nastavení se měnilo, se vyplatí spolehlivostí i mnohem čistším auditním příběhem.

3. **Kdyby byla zítra oznámena kritická zranitelnost v běžné knihovně, jak rychle bychom vypsali každý artefakt, který ji obsahuje?** Tato otázka testuje, zda je vaše praxe původu a SBOM při sestavení skutečná, nebo jen přání. Když se ukáže, že široce používaná komponenta je zneužitelná, organizace, které se zotaví za hodiny, jsou ty, které při sestavení vytvářejí soupis materiálu a ukládají ho s každým artefaktem; ty, které se zotavují týdny, prohledávají logy sestavení a vyslýchají inženýry. Projděte scénář konkrétně s knihovnou, na které skutečně závisíte, a změřte, jak dlouho by dnes odpověď trvala. Mezera mezi tímto časem a „minutami“ je přímou mírou vaší expozice dodavatelského řetězce a přímo navazuje na práci s životním cyklem bezpečného vývoje v kapitole 4.9.

4. **Kolik inženýrského času naše sestavení denně stojí a jaký je obchodní argument pro jejich zrychlení?** Latence sestavení je daň placená z každé změny každým inženýrem a v měřítku velkého týmu se úhrn snadno podcení, protože žádné jednotlivé čekání nepůsobí draze. Dohodou na měření se z vágní stížnosti stane číslo, které můžete zvážit proti ceně vzdálené cache, lepší inkrementálnosti nebo těžších nástrojů. Přineste medián a nejhorší doby místního i CI sestavení, počet sestavení za den a poctivý odhad, jak často pomalé sestavení někoho vytrhne z tahu do přepnutí kontextu. Protilehlým hlediskem je, že rychlejší sestavení nejsou zadarmo: vzdálená cache a distribuované provádění přidávají infrastrukturu k provozu a zabezpečení a těžší nástroje přidávají tým na údržbu. U podnikové nebo státní organizace spočítejte cenu pomalé zpětné vazby pro propustnost a morálku napříč mnoha týmy, která účet za infrastrukturu obvykle zastiňuje a je přesně tím rámováním, které vedení už financuje.

5. **Kdo smí zapisovat do naší sdílené cache sestavení a co brání otrávenému záznamu dostat se do produkce?** Sdílená cache směňuje zisk rychlosti za novou hranici důvěry a týž mechanismus, který nechává výsledek jednoho inženýra sloužit celé flotile, nechává jeden poškozený nebo škodlivý záznam kompromitovat všechny, kdo ho stáhnou. U velkého týmu je dosahem škody celá organizace, takže to si zaslouží záměrné rozhodnutí, ne to, co jsou náhodou výchozí hodnoty nástroje. Přineste seznam, kdo a co má ke každé cache oprávnění k zápisu, zda je zápis omezen na důvěryhodné CI místo vývojářských notebooků a zda klíče cache otiskují každý skutečný vstup, takže se zastaralý nebo otrávený záznam nemůže tvářit jako legitimní. Napětím je, že nejpřísnější kontroly zpomalují pohodlnou cestu, kdy vývojáři posílají záznamy cache z vlastních strojů. V podnikovém a státním prostředí berte otrávení cache jako výslovnou hrozbu ve svém modelu dodavatelského řetězce a vyžadujte stejné řízení přístupu, záznam a revizi jako u každého jiného produkčního systému, který může do vydání vložit kód.

6. **Kdy náš graf sestavení ospravedlňuje těžší nástroje a jak poznáme, že jsme tu mez překročili?** Volba mezi lehkým nástrojem ekosystému a grafovým systémem typu Bazel je jedním z dražších a hůře vratných rozhodnutí v této oblasti, protože migrace velké kódové báze na jemné definice sestavení stojí měsíce a vyhrazený tým. Předem stanovená mez vás chrání před přijetím nepotřebné složitosti jen proto, že je v módě, i před lpěním na lehkém nástroji dlouho poté, co doby sestavení dusí každý tým. Přineste velikost a provázanost grafu sestavení, současné metriky sestavení a zásahů v cache a realistický odhad nákladů migrace a průběžné údržby oproti inženýrskému času, který by nástroj získal zpět. Protilehlým tahem je, že těžké nástroje dodávají přesnou inkrementálnost a vzdálené provádění, jaké v měřítku nic jiného nedorovná, ale jen když je váš graf skutečně dost velký na to, aby je splatil. U velkého podniku nebo úřadu zvažte také, zda hermetičnost a záruky původu nástroje pomáhají naplnit požadavky auditu a dodavatelského řetězce, což může posunout kalkul za hranice pouhé rychlosti.

## Pohled podle sektoru

**Startup.** S maličkým týmem a bez rezervy na sestavovací infrastrukturu to držte lehké: používejte jazykově nativní nástroje, od prvního dne přijměte lockfile a obrazy kontejnerů nasazujte podle digestu místo štítku „latest“, protože tyto návyky nestojí skoro nic a ušetří vám pozdější celou třídu bolesti typu „u mě to funguje“. Odolejte těžkým grafovým nástrojům; nejvzácnějším zdrojem je pozornost inženýrů. Vzdálená cache sestavení je jediné vylepšení, po kterém stojí za to sáhnout, jakmile se sestavení začnou plížit přes pár minut.

**Malá firma.** Bez vyhrazeného inženýra sestavení se opřete o spravované služby místo provozu vlastní infrastruktury artefaktů: hostovaný registr a vestavěná cache vašeho poskytovatele CI dávají verzování, uchovávání a řízení přístupu bez platformového týmu. Rámujte volbu jako koupit před stavět, nastavte automatickou expiraci, aby náklady úložiště zůstaly předvídatelné, a zajistěte základy, zamčené závislosti a neměnná nasazení připnutá k digestu, protože ta vás chrání, i když pipeline nikdo nehlídá na plný úvazek.

**Podnik.** Napříč mnoha týmy je problémem konzistence: sdílená a vlastněná sestavovací platforma, společný repozitář artefaktů a vynucované standardy lockfilů, podpisů, SBOM a „sestav jednou, povyšuj“, aby žádná skupina nevymýšlela znovu nespolehlivou pipeline. Investujte do vzdálené cache a tam, kde to graf sestavení ospravedlňuje, do grafových nástrojů, a cache berte jako řízenou hranici důvěry s vymezeným oprávněním k zápisu a auditním logem. Artefakty spravujte jako řízenou krajinu s politikami uchovávání a doloženým původem, takže jakoukoli produkční komponentu lze na požádání vystopovat k revidovanému zdroji.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost dělají z integrity při sestavení požadavek souladu, ne příjemnost. Slaďte pipeline s odstupňovaným rámcem, jako je SLSA, sestavení provozujte v izolovaných prostředích s omezenou sítí z fixovaných řetězců nástrojů a cizí závislosti zprostředkujte přes interní repozitář, který je před použitím skenuje a schvaluje. Podepsané SBOM a původ ukládejte neměnně po dobu, kterou vyžaduje zákon o uchovávání záznamů, nasazujte jen podepsané artefakty identifikované digestem a buďte připraveni doložit auditorům i veřejnosti, že software v produkci je přesně to, co bylo zrevidováno a schváleno.

## Příklady

**Startup.** Patnáctičlenný startup s malým monorepem začíná s jazykově nativními nástroji a rychlou zpětnou vazbou, což je v jeho měřítku správná volba. Jak roste, doby sestavení se plíží přes pět minut a inženýři při čekání přepínají kontext. Místo skoku k těžkému grafovému nástroji přidá vzdálenou cache sestavení sdílenou mezi vývojářskými stroji a CI, což většinu sestavení zkrátí na vteřiny, protože nezměněné cíle se stahují, ne sestavují. Přijme lockfile pro každý jazyk, obrazy kontejnerů nasazuje podle digestu místo štítku „latest“ a zapne automatickou expiraci pro sestavení obrazů z pull requestů, takže účet za registr zůstává plochý. Celé úsilí trvá pár týdnů a každý den vrací hodiny inženýrského času.

**Podnik.** Globální firma finančních služeb provozuje velké monorepo se stovkami inženýrů a přijme grafový sestavovací systém se vzdálenou cache a vzdáleným prováděním, protože v jejich měřítku jemná inkrementálnost získá zpět mnohem víc inženýrského času, než stojí tým sestavení. Každý artefakt se staví hermeticky v izolovaném prostředí, podepisuje a zveřejňuje do spravovaného registru s připojeným SBOM a podepsaným původem. Nasazuje se podle digestu obsahu a politický engine odmítne spustit obraz, jehož podpis neprojde ověřením. Artefakty se ze stagingu do produkce povyšují a nikdy se znovu nesestavují, takže binárka, která prošla testy, je prokazatelně ta, která obsluhuje zákazníky. Když se auditoři ptají na vystopování produkční komponenty k revidovanému zdroji, řetězec správy je dotaz, ne vyšetřování.

**Státní správa.** Národní daňový úřad modernizující své systémy bere integritu dodavatelského řetězce při sestavení jako požadavek souladu a slaďuje svou pipeline s odstupňovaným rámcem, jako je SLSA. Sestavení běží v izolovaných prostředích s omezenou sítí z fixovaných řetězců nástrojů a zamčených závislostí, takže výstup je reprodukovatelný a nezávisle ověřitelný. Každý artefakt nese podepsaný SBOM a původ, neměnně uchovávané po léta, aby se naplnil zákon o uchovávání záznamů. Cizí závislosti se zprostředkují přes interní repozitář, který je skenuje a schvaluje dřív, než je smí použít jakékoli sestavení, takže neprověřený kód zůstává zcela mimo síť. Protože úřad nasazuje jen podepsané povýšené artefakty identifikované digestem, může regulátorům i veřejnosti doložit, že software zpracovávající daňová přiznání občanů je přesně to, co bylo zrevidováno a schváleno.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost disciplíny sestavení a artefaktů se nejprve projeví jako získaný inženýrský čas. Pomalá sestavení daní každého inženýra při každé změně a náklad se napříč velkou organizací skládá: ukrojením minut ze sestavení, které běží tisíckrát denně, získáte ročně celé člověkoroky a, hůř vyčíslitelně, ale stejně skutečně, udržíte inženýry v tahu místo přepínání kontextu. Vzdálená cache a dobrá inkrementálnost se často zaplatí během týdnů. Reprodukovatelné artefakty povyšované jednou snižují celou třídu incidentů „ve stagingu to fungovalo“, snižují míru neúspěšných změn a střední dobu obnovy, tedy metriky dodávání, které vedoucí už sledují.

Větší, méně viditelná návratnost je snížení rizika. Podepsané artefakty, SBOM a původ mění incident dodavatelského řetězce z vícetýdenní pohotovosti v ohraničenou reakci v řádu hodin a mění audity z požárního poplachu v dotaz. V regulovaných a státních prostředích je tato dohledatelnost předpokladem, aby se vůbec mohlo fungovat, takže investice není volitelná, ale strukturální. Celkové náklady vlastnictví jdou opačným směrem, když to zanedbáte: měnitelné artefakty a nereprodukovatelná sestavení narůstají do krajiny, kterou nikdo plně neumí vysvětlit, úložiště bez politiky uchovávání roste bez hranic a každý audit i incident stojí víc, než musí. Argument vedení postavte tak, že rychlost sestavení navážete na inženýrskou propustnost a integritu artefaktů na náklady auditu a expozici úniku, tedy na to, co už financuje.

## Antivzory a úskalí

- **Nové sestavení pro každé prostředí:** vytváření čerstvých bajtů pro staging a produkci, které zahazuje záruku, že testovaný artefakt je nasazený.
- **Nasazování podle plovoucího štítku:** provozování „latest“ nebo měnitelného štítku místo neměnného digestu, takže to, co běží, je nepředvídatelné a nedohledatelné.
- **Žádný lockfile:** plovoucí rozsahy verzí, díky nimž sestavení časem potichu stáhne jiné nebo škodlivé závislosti.
- **Neúplné klíče cache:** vynechání skutečného vstupu z klíče, které dává zastaralé výsledky a promarní dny ladění.
- **Nezabezpečená sdílená cache:** nedůvěryhodným zapisovatelům dovolit otrávit vzdálenou cache, takže spotřebitelé stahují a spouštějí kompromitované výstupy.
- **Nedeterministická sestavení:** vložená časová razítka, absolutní cesty a nefixované nástroje, které dělají výstup proměnlivým a maří ověření.
- **Předčasné přijetí těžkých nástrojů:** vzít si složitost třídy Bazel dřív, než je graf sestavení dost velký, aby ji ospravedlnil.
- **SBOM a původ jako dodatečný nápad:** rekonstrukce metadat dodavatelského řetězce po sestavení, kdy je drahá a nespolehlivá, místo jejich vytvoření v sestavení.
- **Neomezené uchovávání:** nikdy neexpirovat staré artefakty, dokud náklady úložiště a pomalé vyhledávání nevynutí zpanikařený úklid.

## Model zralosti

- **Úroveň 1, Zahájení:** Sestavení jsou ad hoc skripty bez vlastníka, často spouštěné z vývojářských strojů. Výstup je nedeterministický, závislosti plavou bez lockfilů, artefakty se sestavují znovu pro každé prostředí a nasazují podle měnitelného štítku a neexistuje sdílená cache, podpisy ani soupis materiálu.
- **Úroveň 2, Rozvoj:** Některé týmy přesunuly sestavení do CI ze zapsané definice a přijaly lockfile, ale praxe je napříč organizací nekonzistentní. Artefakty mohou přistávat ve spravovaném repozitáři se základním verzováním a místní nebo jednoduchá vzdálená cache zrychluje běžná sestavení, ale sestavování znovu pro každé prostředí stále probíhá a původ je děravý.
- **Úroveň 3, Standardizace:** Reprodukovatelná, z velké části hermetická sestavení jsou zdokumentovaná a vynucovaná v celé organizaci, s fixovanými řetězci nástrojů a sdílenou vzdálenou cache, jejíž klíče otiskují všechny skutečné vstupy. Artefakty jsou neměnné, adresované obsahem, sémanticky verzované, sestavené jednou a povyšované všude, podepsané a dodávané se SBOM. Přístup k cache je řízený a politiky uchovávání se uplatňují konzistentně napříč týmy.
- **Úroveň 4, Řízení:** Krajina sestavení se měří a řídí proti základním hodnotám. Doby sestavení, míry zásahů v cache, doba zpětné vazby vývojářům a náklady úložiště se sledují s výslovnými cíli, regrese spouštějí akci a ověřování podpisu a původu se vynucuje při nasazení, takže neprošlá kontrola blokuje vydání. Integrita dodavatelského řetězce při sestavení se hodnotí proti odstupňovanému rámci, jako je SLSA, a čísla řídí, kam investujete dál.
- **Úroveň 5, Orchestrace:** Praxe sestavení, cache, artefaktů a dodavatelského řetězce se průběžně zlepšuje a je integrovaná napříč organizací. Nástroje, uchovávání a bezpečnostní postoj se přizpůsobují, jak se učíte z incidentů a auditů, vzdálené provádění a cache se ladí, jak se vyvíjí kódová báze, a integrita při sestavení je vetkaná do širšího životního cyklu bezpečného vývoje, ne přišroubovaná dodatečně.

## Náměty k diskusi

1. Jaký je váš současný medián a nejhorší doba místního sestavení a co by vzdálená cache udělala s každým?
2. Které z vašich artefaktů se dnes nasazují podle měnitelného štítku a co by stálo nasadit každý podle digestu?
3. Kde váš graf sestavení ospravedlňuje těžší nástroje a kde by stály víc, než ušetří?
4. Kdo smí zapisovat do vaší sdílené cache sestavení a co brání otrávenému záznamu dostat se do produkce?
5. Dokážete vytvořit podepsaný SBOM k poslední věci, kterou jste dodali, a pokud ne, jaký je nejmenší krok k tomu?
6. Jaké máte pravidlo uchovávání artefaktů sestavení a co vás úložiště stojí dnes oproti tomu, co by mělo?

## Hlavní poznatky

- Sestavení je prvním krokem dodávání: jeho rychlost a správnost financujte jako produkční starosti, protože všechno po proudu zdědí jeho vady.
- Sestavení udělejte reprodukovatelnými, a kde to jde, hermetickými, s fixovanými řetězci nástrojů a lockfily, aby artefakt, který auditujete, byl prokazatelně ten, který dodáváte.
- Cachujte a sestavujte inkrementálně, místně i vzdáleně, ale otiskujte každý skutečný vstup a cache zabezpečte, protože sdílená cache je sdílenou hranicí důvěry.
- Každý artefakt sestavte jednou, udělejte ho neměnným a adresovaným obsahem, verzujte smysluplně a přesně ten povyšujte napříč prostředími.
- Při sestavení vytvářejte původ, podpisy a SBOM a artefakty ukládejte s uchováváním a řízením přístupu, čímž se integrita dodavatelského řetězce a připravenost na audit stanou vedlejším produktem běžné práce.

## Reference a další četba

- Jez Humble and David Farley, *Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation*
- Nicole Forsgren, Jez Humble, and Gene Kim, *Accelerate: The Science of Lean Software and DevOps*
- Titus Winters, Tom Manshreck, and Hyrum Wright (eds.), *Software Engineering at Google: Lessons Learned from Programming Over Time*
- Betsy Beyer, Chris Jones, Jennifer Petoff, and Niall Richard Murphy (eds.), *Site Reliability Engineering: How Google Runs Production Systems*
- Peter Smith, *Software Build Systems: Principles and Experience*
- The Open Source Security Foundation, *SLSA: Supply-chain Levels for Software Artifacts* (specification)
- National Institute of Standards and Technology, *Secure Software Development Framework (SSDF), SP 800-218*
- Tom Preston-Werner, *Semantic Versioning Specification (SemVer)*
