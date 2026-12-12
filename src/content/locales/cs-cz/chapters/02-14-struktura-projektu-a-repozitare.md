# 2.14 Struktura projektu a repozitáře

## Přehled a motivace

Struktura projektu a repozitáře je fyzická organizace kódu: složky, soubory a jmenné konvence, které rozhodují, kde která věc žije. *Repozitář* („repo“) je kontejner pod [správou verzí](https://en.wikipedia.org/wiki/Version_control), který drží soubory projektu a jejich historii. *Projekt*, někdy zvaný *solution*, když sdružuje několik souvisejících komponent, je logická jednotka softwaru, kterou stavíte. Struktura je mapa, s níž se v softwaru hledá, rozumí mu a mění ho.

V malém týmu drží celé rozvržení v hlavě jeden člověk. Ve velkém, se stovkami či tisíci inženýrů, častými přesuny mezi týmy a přicházejícími a odcházejícími smluvními partnery, účtuje každý jinak uspořádaný repozitář novou kognitivní daň. Když otevřete neznámé repo, měli byste dokázat bez čtení manuálu uhodnout, kde je zdrojový kód, testy, dokumentace a konfigurace nasazení. Když na tyto otázky odpovídá každé repo stejně, je mobilita levná a zaškolení rychlé. Když je každé repo jedinečný exemplář, každé přepnutí kontextu se mění v malý výzkumný projekt.

V podnikovém a státním prostředí je konzistentní struktura také záležitostí kontroly a ujištění. Auditoři, bezpečnostní recenzenti a dlouhodobí správci, často léta po odchodu původních autorů, potřebují spolehlivě najít specifikační dokumenty, licenční soubory, bezpečnostní politiky a definice sestavení. Předvídatelné rozvržení také umožňuje, aby automatizované nástroje (skenery, analyzátory závislostí, compliance kontroly) fungovaly stejně v celém portfoliu systémů. Tato kapitola proto zachází se strukturou jako s konvencí, o které se rozhodne jednou a uplatňuje se všude. Úzce souvisí se standardy kódování a stylem (kapitola 2.1), správou verzí a zdrojového kódu (kapitola 2.6) a dokumentací (kapitola 2.7).

## Klíčové zásady

- Řiďte se *[zásadou nejmenšího překvapení](https://en.wikipedia.org/wiki/Principle_of_least_astonishment)*: rozvržení má odpovídat tomu, co by zkušený inženýr očekával, aby se nic nemuselo memorovat.
- Konzistence napříč repozitáři poráží místní chytrost; dost jednotná struktura všude má větší cenu než dokonalá na jednom místě.
- [README](https://en.wikipedia.org/wiki/README) jsou vstupní dveře; nováček by se měl zorientovat jen z něj.
- Strukturu dělejte sebepopisnou pojmenováním, aby složky a soubory samy ohlašovaly účel.
- Strukturu vynucujte kostrami a šablonami, ne silou vůle a komentáři v recenzích.
- Oblasti oddělujte fyzicky: zdrojový kód, testy, dokumentace, sestavení a nasazení patří na odlišná a předvídatelná místa.
- Závislosti uspořádejte tak, aby tekly jedním směrem, od stabilních jader k proměnlivým okrajům.

## Doporučení

### Přijměte konzistentní rozvržení nejvyšší úrovně

Definujte standardní sadu složek nejvyšší úrovně, které používá každý repozitář tam, kde to dává smysl, a zdokumentujte, k čemu každá slouží. Běžná konvence nezávislá na dodavateli zahrnuje: složku zdrojového kódu (často `src`) pro produkční kód; složku testů (často `test` nebo `tests`) pro automatizované testy; složku `docs` pro dokumentaci; složku `build` pro definice a výstupy sestavení; složku `deploy` pro nasazení a *[infrastrukturu jako kód](https://en.wikipedia.org/wiki/Infrastructure_as_code)* (strojově čitelné definice serverů, sítí a služeb, kapitola 8.2); složku `scripts` pro automatizaci a vývojářské nástroje; složku `examples` pro spustitelné ukázky; a složku `spec` nebo `specification` pro požadavky a návrhové specifikace. Ne každé repo potřebuje každou složku, ale kde oblast existuje, měla by žít na očekávaném místě pod očekávaným jménem.

### Z README udělejte vstupní bod

Požadujte soubor README v kořeni repozitáře jako jediné kanonické výchozí místo. Měl by uvádět, co projekt je, jak ho sestavit a spustit, jak spustit testy, kde najít hlubší dokumentaci, kdo ho vlastní a jak přispívat. README není celá dokumentace; je to rejstřík, který na zbytek odkazuje (kapitola 2.7). Chybějící nebo zastaralé README berte jako vadu, protože je to první věc, kterou si přečte každý nový inženýr, auditor nebo integrátor.

### Standardizujte editorové a konfigurační soubory

Sdílenou konfiguraci editorů a nástrojů vložte do repozitáře, aby každý přispěvatel automaticky dostal konzistentní chování. Soubor `.editorconfig` (jednoduchý soubor nezávislý na editoru s pravidly bílých znaků, odsazení a konců řádků) drží základní formátování jednotné napříč editory a operačními systémy. Přidejte soubor ignorovaných položek pro systém správy verzí (aby se výstupy sestavení a místní artefakty nikdy necommitovaly) spolu se sdílenou konfigurací formátovače a linteru z kapitoly 2.1. Tyto soubory dělají konvence repozitáře aktivními, ne jen zdokumentovanými.

### Definujte konvence pojmenování a složek

Dohodněte se na konvencích pojmenování složek a souborů (velikost písmen, oddělovače, jednotné proti množnému číslu a povinné přípony, například u testů) a uplatňujte je jednotně. Jména by měla prozrazovat záměr a odpovídat doménovému slovníku používanému jinde v organizaci. Cíl je prostý: cesta má sdělovat význam, takže ze jména složky nebo souboru poznáte, co je uvnitř, aniž ho otevřete.

### Vrstvy a závislosti uspořádejte záměrně

Kód strukturujte tak, aby se jeho architektonické vrstvy projevily v rozvržení složek a aby závislosti tekly jediným rozumným směrem. Politika vyšší úrovně by neměla záviset na nízkoúrovňovém detailu. Sdílený stabilní kód by měl ležet tam, kde na něj mnoho modulů dosáhne bez vytváření cyklů. Když vrstvení zhmotníte v adresářovém stromu, inženýři ho spíš respektují a porušení se snáz odhalí v recenzi i automatizovanými kontrolami závislostí.

### Strukturu vynucujte kostrami a šablonami

Poskytněte *[scaffolding](https://en.wikipedia.org/wiki/Scaffold_%28programming%29)*, automatizované generování počátečního projektu, aby nové repozitáře začínaly už správně. *Šablona* nebo *cookiecutter* (parametrizovaná kostra projektu, která z odpovědí na pár otázek vygeneruje hotové repo) kóduje standardní rozvržení, README, konfigurační soubory a nastavení [CI](https://en.wikipedia.org/wiki/Continuous_integration) na jednom místě. Když inženýři zakládají nové služby ze sdílené šablony, konzistence se stane výchozím stavem místo přání a zlepšení šablony protečou do budoucích projektů.

### Udržujte strukturu konzistentní napříč mnoha repozitáři

S rozvržením zacházejte jako s řízeným standardem: spravovaným centrálně jako každý jiný inženýrský standard (kapitola 1.7) a verzovaným jako kód (kapitola 2.6). Zveřejněte ho, poskytněte šablony, které ho uskutečňují, a odchylky povolujte jen přes zdokumentovaný proces výjimek, aby „standard“ neztratil smysl. Ve velkém portfoliu pochází téměř všechna hodnota struktury z její jednotnosti napříč repozitáři, takže hlavním rizikem k řízení je posun.

### Nechte strukturu informovat volbu mezi monorepem a více repozitáři

Strukturu spojte s rozhodnutím o hranicích repozitářů z kapitoly 2.6. *[Monorepo](https://en.wikipedia.org/wiki/Monorepo)* (jeden repozitář s mnoha projekty) potřebuje jasnou vnitřní konvenci oddělení projektů a jejich sdíleného kódu, aby jediný strom zůstal přehledný. Přístup *více repozitářů* (mnoho malých, jeden na projekt nebo službu) potřebuje silnou konzistenci mezi nimi, aby každý působil povědomě, ačkoli stojí sám. V obou případech drží navigaci předvídatelnou zdokumentovaná a šablonovaná struktura. Volba hranic mění, kde konvenci uplatníte, ne zda ji potřebujete.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody |
|---|---|---|
| Přísné jednotné rozvržení v celé organizaci | Okamžitá povědomost; přenositelní inženýři; jednotné nástroje | Občas se u neobvyklého projektu nehodí; vyžaduje správu |
| Volnost rozvržení podle týmu | Místní optimalizace; vysoká autonomie | Rozdrobenost; drahé přepínání kontextu; nekonzistentní nástroje |
| Kostry a šablony | Repa správná už ze startu; změny se propagují | Údržba šablon; riziko posunu od vygenerovaných rep |
| Hluboká vrstvená hierarchie složek | Výslovná struktura; jasné hranice | Režie navigace; dlouhé cesty; riziko přeinženýrování |
| Plochá mělká struktura | Snadno se přehlédne; málo obřadů | Slabé oddělení; s růstem projektu se hroutí |

Hlavním kompromisem je jednotnost proti autonomii. Jediné standardní rozvržení odstraňuje tření pro mnoho inženýrů, kteří přecházejí mezi kódy, za cenu občasného projektu, jehož potřeby do formy čistě nezapadají. Ve velké organizaci kolektivní zisk z povědomosti téměř vždy převáží tuto místní ztrátu. Proto je doporučeným postojem silný výchozí standard plus zdokumentovaná cesta výjimek (kapitola 1.7), místo tuhé jednotnosti nebo neřízené volnosti. Druhotným kompromisem je hloubka proti jednoduchosti: dost struktury na oddělení skutečných oblastí, ale ne tolik, aby se navigace změnila v túru prázdnými složkami.

## Otázky k diskusi s týmem

1. **Když inženýr přejde do našeho neznámého repozitáře, za jak dlouho najde testy, konfiguraci nasazení a vlastníka?** To je daň za navigaci, kterou má struktura odstranit, a ve velkém portfoliu se platí tisíckrát do roka v malých dávkách, které se sčítají ve vážnou ztrátu inženýrského času. Smyslem zásady nejmenšího překvapení je, aby zkušený inženýr uhodl, kde jsou zdrojový kód, testy, dokumentace a nasazení, bez čtení manuálu, takže poctivou zkouškou je, zda to hádání vyjde ve vašich repech. Přineste na schůzku skutečné číslo: změřte si, jak rychle se zorientujete ve dvou nebo třech neznámých interních repozitářích, nebo si z údajů o zaškolení vytáhněte, jak dlouho trvá nováčkům první změna. Měří-li se odpověď dny výzkumu místo minut rozpoznání, vyčíslili jste náklad jedinečných repozitářů a ten zdůvodňuje jednorázovou investici do standardního rozvržení, které sdílí každé repo.

2. **Ukazují se naše architektonické vrstvy ve stromu složek, nebo se v plochém rozvržení skrývají cykly závislostí?** Struktura není jen o dohledatelnosti: když vrstvení zhmotníte, inženýři ho respektují a recenzenti i automatizované kontroly závislostí porušení odhalí, zatímco plochá hromada dovolí nesprávné provázanosti a cyklům vplížit se nepozorovaně, dokud se změna nestane nebezpečnou. U velkého dlouhověkého systému právě to brání, aby politika vyšší úrovně potichu závisela na nízkoúrovňovém detailu, a je to přesně ten druh eroze, který je levné předejít a drahé rozplést. Přineste graf závislostí nebo proveďte rychlou kontrolu: jsou v něm cykly a závisí něco stabilního na něčem proměnlivém? Odpověď by vás měla dotlačit k tomu, abyste vrstvy promítli do adresářů a přidali automatizované kontroly směru závislostí, aby hranice byly vidět ve stromu a vynucovaly se v pipeline, a ne jen žily v něčí hlavě.

3. **Začínají naše nové repozitáře správně ze šablony, nebo spoléháme na stránku na wiki a dobré úmysly?** Struktura vynucovaná kostrou je výchozím stavem; struktura popsaná v dokumentu se posouvá, protože skutečnost se řídí tím, co repa generuje, ne tím, co stránka říká, že mají vypadat. U velké nebo regulované organizace jde i o ujištění: když se každé repo generuje ze sdílené šablony, bezpečnostní skenery, analyzátory závislostí a auditoři najdou licenci, bezpečnostní politiku, specifikaci a definici sestavení pokaždé na témže místě, napříč dodavateli i lety. Přineste doklady: kolik nedávných rep vzniklo ze standardní šablony a kolik se sestavilo ručně a jak daleko se ta šablonová od té doby posunula? Akcí je udělat ze šablony jedinou snadnou cestu založení repa, spravovat ji jako verzovaný standard se zdokumentovanou cestou výjimek a posun zjišťovat automaticky, protože v jednotnosti je téměř všechna hodnota struktury.

4. **Rozhodli jsme, zda náš standard platí pro monorepo nebo mnoho samostatných repozitářů, a drží tatáž konvence opravdu na obou stranách té hranice?** Volba hranic repozitářů mění, kde konvenci uplatníte, ne zda ji potřebujete, a chybné rozhodnutí znamená buď jeden obří strom, v němž se nikdo nevyzná, nebo rozbujení rep, z nichž každé působí cize. Monorepo potřebuje jasnou vnitřní konvenci oddělení projektů a sdíleného kódu, aby strom zůstal přehledný, zatímco přístup více repozitářů potřebuje silnou konzistenci, aby každé samostatné repo působilo povědomě. Přineste současný inventář: kolik rep máte, jak je sdílený kód oddělen uvnitř monorepa, a časově měřenou zkoušku, zda inženýr najde projekt ve velkém stromu stejně rychle jako v samostatném repu. U velkého podniku nebo státního programu, kde různí dodavatelé dodávají oddělené repozitáře, záměrně rozhodněte, které části konvence jsou univerzální a které závisejí na hranici, protože auditoři a platformní nástroje musejí fungovat stejně, ať kód přijde jako jeden strom, nebo padesát.

5. **Kdo vlastní náš standard struktury a co se skutečně stane, když se do něj projekt opravdu nevejde?** Ve velkém portfoliu pochází téměř všechna hodnota struktury z jednotnosti, takže skutečnými riziky jsou standard bez vlastníka, který tlí, a tak mlhavá cesta výjimek, že si každý tým potichu vymyslí vlastní rozvržení. Napětí je mezi tuhou jednotností, do níž se nevejde žádný neobvyklý projekt, a neřízenou volností, která všechno roztříští, a zdravou odpovědí je silný výchozí standard se zdokumentovaným a auditovatelným procesem výjimek řízeným jmenovaným vlastníkem a verzovaným jako kód. Přineste doklady: existuje jeden odpovědný vlastník, verzovaný dokument standardu s protokolem změn, záznam udělených výjimek a důvodů a počet nezdokumentovaných odchylek, které najdete v praxi? V podnicích a státní správě je výjimka, kterou nikdo nezaznamenal, mezerou v kontrole, proto každou odchylku svažte s psaným zdůvodněním a datem přezkumu a ujistěte se, že smlouvy, které rozvržení nařizují, také jmenují, kdo smí schválit odklon.

6. **Jsou naše README a commitované konfigurační soubory aktivní, nebo jen dekorativní?** README je vstupní dveře a commitovaný `.editorconfig`, soubor ignorovaných položek a konfigurace linteru dělají konvence samovynucovanými, a přesto právě tyto věci zastarávají první a nikdo si jich nevšimne, dokud auditor nebo nováček nezjistí, že projekt nejde sestavit. Napětí je mezi štíhlým README, které zůstává aktuální, a důkladným, které se posouvá, a mezi důvěrou, že lidé naformátují kód správně, a sdílenou konfigurací, která to vynutí sama. Přineste vzorek: vytáhněte pět repozitářů a zkontrolujte, kolik README skutečně uvádí, co projekt je, jak ho sestavit, otestovat a spustit a kdo ho vlastní, a kolik nese sdílené konfigurační soubory místo spoléhání na individuální zvyky. U velké nebo regulované organizace, kde integrátoři, bezpečnostní recenzenti a dlouhodobí správci čtou README dřív než cokoli jiného, berte chybějící nebo zastaralé vstupní dveře jako vadu s vlastníkem a přítomnost konfiguračních souborů kontrolujte automaticky, aby soulad nezávisel na dobré vůli.

## Pohled podle sektoru

**Startup.** Vyhrává rychlost, proto se pro první repo dohodněte na jednoduchém, dost plochém rozvržení (src, test, docs, scripts, vyplněné README, `.editorconfig` a soubory ignorovaných položek) a ještě téhož odpoledne ho uložte jako lehkou šablonu. Druhou službu z ní vygenerujte, aby obě repa působila povědomě a nový smluvní partner se zaučil za hodiny místo zpětné rekonstrukce jedinečného exempláře. Odolejte hlubokým hierarchiím a těžké správě, kterou zatím nepotřebujete; celý výnos tady je, že dva zakladatelé a smluvní partner sdílejí jednu mapu.

**Malá firma.** Bez platformního specialisty a s těsným rozpočtem přijměte konvenční rozvržení, které už váš jazyk nebo framework předpokládá, místo abyste vymýšleli vlastní, aby hotové nástroje i nový člověk přišli na něj už vycvičení. Kostru si kupte (generátor frameworku nebo šablonu cookiecutter), nestavějte vlastní, a vzácné úsilí věnujte udržování vyplněného README aktuálního. To README je nejlevnější pojistka na den, kdy jediný člověk, který rozvržení znal, odejde.

**Podnik.** Napříč mnoha týmy a stovkami repozitářů je cílem jednotnost: zveřejněte verzovaný standard struktury, každou novou službu generujte ze sdílených šablon, posun zjišťujte automaticky a odchylky povolujte jen přes zdokumentovaný proces výjimek. Protože každé repo vypadá stejně, inženýr přeřazený do nového týmu je produktivní během hodin a bezpečnostní skenery a analyzátory závislostí pro celé portfolio pokaždé najdou licenci, bezpečnostní politiku a definici sestavení na témže místě. Údržbu šablon a detekci posunu výslovně rozpočtujte, protože právě tato péče drží standard smysluplný ve velkém.

**Státní správa.** Nákup, transparentnost a dlouhodobá odpovědnost utvářejí rozvržení, proto společnou strukturu nařiďte v dodávacích standardech závazných pro každého dodavatele. Požadujte složku `specification` spojující kód se schválenými požadavky, soubor licence a bezpečnostní politiky v kořeni a složku `deploy` s definicemi infrastruktury jako kódu, aby auditoři hledali compliance artefakty v každém systému stejně. Protože smluvní partneři od různých dodavatelů sledují jednu mapu, údržba po skončení smlouvy stojí mnohem méně a veřejnost získá obhajitelnou a prohlédnutelnou stopu od požadavku k běžícímu kódu.

## Příklady

**Startup.** Tříčlenný startup se pro první repo dohodne na jednoduchém standardním rozvržení (src, test, docs, scripts, vyplněné README, .editorconfig a soubory ignorovaných položek) a uloží ho jako lehkou šablonu. Když o měsíc později spouštějí druhou službu, vygenerují ji z té šablony, takže obě repa už působí povědomě a nový smluvní partner se zaučí za odpoledne. Odolají hlubokým hierarchiím, které ještě nepotřebují, a drží strom dost plochý, aby se dal přehlédnout na první pohled. Cenou bylo jedno odpoledne nastavení a ušetří jim rozbujení jedinečných rep, které by jinak z každého budoucího repa udělalo malý výzkumný projekt.

**Podnik.** Nadnárodní maloobchodník provozuje stovky služeb v několika jazycích. Jeho platformní tým zveřejní verzovaný standard struktury repozitáře a sadu šablon projektů, které ho uskutečňují. Každá nová služba se generuje ze šablony, takže přijde se standardními složkami `src`, `test`, `docs`, `deploy` a `scripts`, vyplněným README, souborem `.editorconfig`, soubory ignorovaných položek a funkční CI pipeline. Protože každé repo vypadá stejně, inženýr přeřazený do nového týmu je produktivní během hodin a bezpečnostní skenery a analyzátory závislostí pro celou organizaci běží jednotně, protože soubory vždy najdou tam, kde je čekají.

**Státní správa.** Národní úřad modernizující starší systémy nařizuje v dodávacích standardech pro všechny dodavatele společné rozvržení repozitáře. Každý repozitář musí obsahovat složku `specification` spojující kód se schválenými požadavky, zdokumentované README, soubor licence a bezpečnostní politiky v kořeni a složku `deploy` s definicemi infrastruktury jako kódu (kapitola 8.2). Protože smluvní partneři od různých dodavatelů sledují tutéž strukturu, auditoři úřadu najdou compliance artefakty v každém systému stejným způsobem a dlouhodobá údržba po skončení smlouvy stojí mnohem méně, protože noví správci už mapu znají.

## Obchodní zdůvodnění: motivace, ROI a TCO

Náklad na přijetí standardu struktury je hlavně jednorázový: dohodnout se na rozvržení, postavit šablony a konvenci zdokumentovat. Opakující se náklad je nízký, soustředěný do údržby šablon a správy výjimek. Náklad na *neexistenci* standardu se opakuje a skládá: každý inženýr, který otevře neznámé repo, platí daň za navigaci, každé zaškolení běží pomaleji a automatizované nástroje se musejí konfigurovat repo od repa, protože nic není tam, kde to čekáte. Ve velké organizaci se tato malá tření násobí ve vážné ztráty inženýrského času.

Výnos se projeví rychlejším zaškolením, levnější mobilitou mezi týmy, silnějším signálem z nástrojů pro celé portfolio a v regulovaných prostředích nižšími náklady na audit a dlouhodobou údržbu, protože artefakty jsou vždy k nalezení. *Celkové náklady vlastnictví* (TCO, tedy plné náklady na stavbu, provoz a údržbu systému za celou dobu života) klesají nejvíc u dlouhověkých systémů, kde z předvídatelné struktury mají užitek správci, kteří obvykle nejsou autory. Argument vedení předložte tak, že struktura je levný standard s velkou pákou, který zlepšuje produktivitu vývojářů a připravenost na audit, a dnešní náklad nekonzistence vyčíslete daty o době zaškolení a námaze strávené hledáním v neznámých repozitářích.

## Antivzory a úskalí

- **Jedinečný repozitář:** každé repo uspořádané jinak, takže se každé musí učit od nuly.
- **Chybějící nebo zastaralé README:** žádné vstupní dveře, takže nováčci zpětně luští, jak projekt sestavit a spustit.
- **Struktura dokumentem, ne šablonou:** stránka na wiki popisuje standardní rozvržení, ale nic ho negeneruje ani nevynucuje, takže se skutečnost od ní vzdaluje.
- **Posun od šablony:** repa vygenerovaná ze šablony se v čase rozcházejí a zlepšení šablony se k nim nikdy nedostanou.
- **Přeinženýrovaná hierarchie:** hluboké hnízdo téměř prázdných složek, které přidává obřad a nepomáhá v navigaci.
- **Smíchané oblasti:** zdrojový kód, testy, výstupy sestavení a tajemství zamotané bez jasného oddělení.
- **Commitované výstupy sestavení a místní artefakty:** generované soubory vložené do repozitáře, protože se nikdy nenastavila pravidla ignorování, špiní historii a rozdíly.
- **Porušení vrstev skrytá plochou strukturou:** žádné fyzické hranice, takže se cykly závislostí a nesprávná provázanost vplíží nepozorovaně.

## Model zralosti

- **Úroveň 1 (Zahájení):** Každý repozitář uspořádávají autoři ad hoc podle potřeby okamžiku; rozvržení se velmi liší; README chybějí nebo jsou nespolehlivá; nováčka je třeba každým repem ručně provést.
- **Úroveň 2 (Rozvoj):** Základní konvence existují neformálně a mnoho rep se podobá; některé týmy mají vlastní startovní rozvržení, ale chybí závazný standard i sdílené kostry a struktura se mezi týmy znatelně posouvá.
- **Úroveň 3 (Standardizace):** Zdokumentovaný a verzovaný standard struktury se vynucuje v celé organizaci; nové repozitáře se generují ze sdílených šablon se standardním rozvržením, README, konfiguračními soubory a CI; odchylky jdou zdokumentovaným procesem výjimek, místo aby se děly potichu.
- **Úroveň 4 (Řízení):** Soulad se standardem se měří a řídí daty: automatizované kontroly hlásí, jaká část rep odpovídá rozvržení, jak daleko se šablonová repa posunula, úplnost README a porušení směru závislostí, vše proti základním hodnotám; měří se doba zaškolení a navigace; výjimky se zaznamenávají a přezkoumávají a změny šablon se schvalují na dokladech místo na názoru.
- **Úroveň 5 (Orchestrace):** Struktura se průběžně zlepšuje a přizpůsobuje: zlepšení šablon se do stávajících repozitářů propagují automaticky, správa struktury je integrovaná s bezpečnostními, compliance a platformními nástroji a standard se záměrně vyvíjí, jak se mění jazyky, architektury a portfolio, a drží jednotnost vysokou, zatímco se organizace kolem něj mění.

## Náměty k diskusi

- Které složky nejvyšší úrovně by měly být ve vaší organizaci skutečně univerzální a které volitelné?
- Jak zabráníte, aby se repozitáře vygenerované ze šablony časem od ní vzdálily?
- Kde je čára mezi užitečnou vrstvenou hierarchií a přeinženýrovaným obřadem složek?
- Měl by se váš standard struktury mezi monorepem a přístupem více repozitářů lišit, a pokud ano, jak?
- Jaký je správný proces výjimek pro projekt, jehož skutečné potřeby se do standardního rozvržení nevejdou?
- Kolik ze struktury lze kontrolovat automaticky a co stále spoléhá na lidskou recenzi?
- Kdo vlastní standard struktury a jeho šablony a jak se navrhují a zavádějí změny?

## Hlavní poznatky

- Každý repozitář uspořádejte tak, aby se v libovolném kódu dalo orientovat podle očekávání, v souladu se zásadou nejmenšího překvapení.
- Přijměte konzistentní rozvržení nejvyšší úrovně (source, test, docs, build, deploy, scripts, examples, specification) a z README udělejte vstupní bod.
- Konfiguraci editorů a nástrojů (například `.editorconfig`) commitujte, aby konvence byly aktivní, ne jen zapsané.
- Strukturu vynucujte kostrami a šablonami, aby nové repozitáře byly správné už ze startu.
- Ve velkém je hodnota v jednotnosti: standard řiďte, spravujte posun a odchylky povolujte jen zdokumentovanou výjimkou.

## Reference a další četba

- Robert C. Martin, *Clean Architecture: A Craftsman's Guide to Software Structure and Design*
- Steve McConnell, *Code Complete: A Practical Handbook of Software Construction*
- Andrew Hunt and David Thomas, *The Pragmatic Programmer*
- Titus Winters, Tom Manshreck, and Hyrum Wright (eds.), *Software Engineering at Google*
- Scott Chacon and Ben Straub, *Pro Git*
- EditorConfig project documentation (as a reference standard for editor configuration)
