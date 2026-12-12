# 2.10 Správa konfigurace softwaru

## Přehled a motivace

[Správa konfigurace softwaru](https://en.wikipedia.org/wiki/Software_configuration_management) (SCM) je disciplína identifikace komponent softwarového systému, řízení jejich změn, zaznamenávání stavu každé změny a ověřování, že to, co jste postavili a dodali, odpovídá tomu, co jste zamýšleli. Odpovídá na otázku, která zní jednoduše, ale ve velkém měřítku se stává těžkou: co přesně je v tomto vydání, jak se tam dostalo a kdo to schválil? [SWEBOK](https://en.wikipedia.org/wiki/Software_Engineering_Body_of_Knowledge) bere SCM jako základní znalostní oblast z jasného důvodu: každá jiná inženýrská činnost potřebuje stabilní, známou konfiguraci, proti které pracuje.

U velkého týmu je SCM pojivovou tkání, která drží tisíce pohyblivých částí soudržné. Zdrojový kód, knihovny, obrazy kontejnerů, definice infrastruktury, konfigurační data, dokumentace a testovací artefakty se všechny mění na vlastních hodinách a dodaný systém je jedna konkrétní kombinace konkrétních verzí všech z nich. Bez záměrné správy konfigurace je tato kombinace neznámá a nelze ji reprodukovat. Nemůžete znovu vytvořit minulé vydání, vysledovat vadu ke změně, která ji způsobila, ani s jistotou říct, co běží v produkci.

Podnikové a státní prostředí zvyšuje sázky. Regulované programy a programy veřejného sektoru musí prokázat, že změny byly povoleny, revidovány a zaznamenány; že dodané sestavení je dohledatelné ke schváleným požadavkům a zdroji; a že do systému nic nevstoupilo nekontrolovaně. SCM je zde stejně tak systémem důkazů jako inženýrským systémem. [Správa verzí](https://en.wikipedia.org/wiki/Version_control) (kapitola 2.6) spravuje historii zdrojového kódu; SCM řídí celou konfiguraci a kontrolovaný proces, kterým se mění. Je těsně svázána s [infrastrukturou jako kódem](https://en.wikipedia.org/wiki/Infrastructure_as_code) (kapitola 8.2), dodávacími pipeline (kapitola 8.1) a auditem a zajištěním (kapitola 10.2).

## Klíčové zásady

- Vše, co určuje chování systému, je [konfigurační položka](https://en.wikipedia.org/wiki/Configuration_item) pod kontrolou, nejen zdrojový kód.
- [Základní verze](https://en.wikipedia.org/wiki/Baseline_(configuration_management)) je známý, dohodnutý referenční bod; změny se provádějí proti základním verzím záměrně, ne nahodile.
- Změna se řídí a zaznamenává, ne brání; cílem je povolená, dohledatelná změna.
- Účetnictví stavu znamená, že vždy dokážete odpovědět, co je v konfiguraci a jaká je její historie změn.
- Audity ověřují, že sestavený a dodaný systém odpovídá zaznamenané konfiguraci a schváleným požadavkům.
- Reprodukovatelnost je nezpochybnitelná: každou vydanou verzi musí jít znovu sestavit z řízených vstupů.
- Automatizujte identifikaci, zaznamenávání a ověřování; ruční vedení záznamů neškáluje a nepřežije audit.

## Doporučení

### Definujte proces SCM a přidělte vlastnictví

Zapište plán SCM, který říká, co je pod kontrolou konfigurace, jak se položky identifikují, jak se změny navrhují a schvalují a jak se stav zaznamenává a audituje. Přidělte jasné vlastnictví, například správce konfigurace nebo odpovědný tým, aby SCM nebyla prací všech, a tedy ničí. Přizpůsobte proces riziku: malý interní nástroj potřebuje lehkou kontrolu, zatímco systém kritický pro bezpečnost nebo regulovaný potřebuje formální rady a záznamy. Ukotvěte plán v uznávaném standardu jako IEEE 828, aby jej auditoři a partneři mohli sledovat.

### Identifikujte konfigurační položky a stanovte základní verze

Sepište konfigurační položky, které určují, jak se systém chová: zdroj, závislosti, skripty sestavení, obrazy kontejnerů, definice infrastruktury, konfigurační data, schémata a klíčové dokumenty. Dejte každé stabilní identifikátor a schéma verzování. Stanovte základní verze v smysluplných bodech (vydaná verze, schválená sada požadavků, certifikované sestavení), abyste měli dohodnutou referenci, vůči které měnit a ke které se vrátit. Základní verze je neměnná: jakmile ji vyhlásíte, neupravujete ji. Pouze ji nahradíte novou základní verzí vytvořenou procesem změn.

### Řiďte změnu definovaným procesem a odpovídajícími radami

Směrujte změny řízených položek definovanou cestou: návrh, posouzení dopadu, schválení, implementace a ověření. U vyššího rizika použijte [radu pro řízení změn](https://en.wikipedia.org/wiki/Change_control_board) (CCB), která zváží náklady, riziko a harmonogram, než změnu povolí. Dimenzujte radu přiměřeně: lehká automatizovaná brána pro rutinní změny kódu a formální mezifunkční CCB pro změny dotýkající se základních verzí, rozhraní nebo regulovaného chování. Zaznamenejte každé rozhodnutí a jeho zdůvodnění a propojte významná konfigurační rozhodnutí se záznamy o rozhodnutích (kapitola 1.6), aby zdůvodnění přežilo.

### Udržujte účetnictví stavu konfigurace

Veďte přesný, dotazovatelný záznam každé konfigurační položky: její aktuální verzi, základní verzi, ke které patří, a žádosti o změnu, které se na ni uplatnily. Toto účetnictví stavu vám umožňuje kdykoli odpovědět, co vydání obsahuje a jak se tam dostalo. Generujte záznam automaticky z nástrojů záznamu (správa verzí, pipeline, registr artefaktů) místo vedení paralelní tabulky, která se rozchází s realitou. Tento záznam je páteří dohledatelnosti od požadavku přes změnu k sestavení a nasazení.

### Provádějte audity konfigurace

Ověřujte dvě věci v pravidelném rytmu. Funkční audit konfigurace potvrzuje, že konfigurace funguje tak, jak určují její požadavky. Fyzický audit konfigurace potvrzuje, že dodané artefakty odpovídají zaznamenané konfiguraci: že sestavení vzešlo ze zaznamenaného zdroje a závislostí a neobsahuje nic nezapočítaného. Automatizujte z toho co nejvíc: [reprodukovatelná sestavení](https://en.wikipedia.org/wiki/Reproducible_builds), kontrolní součty artefaktů, kusovníky softwaru (SBOM) a atestace původu mění audit z ruční inspekce v průběžnou kontrolu.

### Řiďte vydání a dodávky jako řízené události

Zacházejte s vydáním jako s konkrétní, identifikovanou základní verzí dodanou opakovatelným procesem. Verzujte svá vydání výslovně, vytvořte manifest nebo kusovník popisující přesně, co je zahrnuto, a zaznamenejte mapování od vydání ke zdrojové revizi k nasazenému artefaktu. Podepisujte vydané artefakty a opatřete je kontrolními součty, aby kdokoli dále po proudu mohl ověřit jejich integritu. Svažte správu vydání s dodávací pipeline (kapitola 8.1), aby bylo samo postupování mezi prostředími řízené, zaznamenávané a vratné.

### Vyberte a integrujte nástroje SCM

Opřete se o nástroje, které automatizují identifikaci, řízení, účetnictví a audit, místo spoléhání jen na disciplínu: správa verzí pro zdroj, registry artefaktů a obrazů pro binárky, neměnná pipeline pro sestavení, infrastruktura jako kód pro prostředí a nástroje závislostí a SBOM pro původ. Propojte je tak, aby jedna změna plynula dohledatelně od commitu k nasazenému vydání. Cílem je sada nástrojů, kde je záznam konfigurace vedlejším produktem práce, ne samostatnou písařskou povinností.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody |
|---|---|---|
| Formální rady pro řízení změn | Silné povolení a auditní stopa; riziko zváženo před změnou | Nižší propustnost; režie, pokud se uplatní na rutinní změny |
| Lehké automatizované brány | Rychlý tok; nízká režie; škáluje na mnoho změn | Slabší pro vysoce rizikové základní verze; méně uvažování |
| Přísné neměnné základní verze | Reprodukovatelné, auditovatelné referenční body | Vyžaduje disciplínu a nástroje; tření při nadužívání |
| Automatizované účetnictví stavu | Přesný, vždy aktuální záznam; připravené na audit | Předběžná investice do nástrojů a integrace |
| Ruční konfigurační záznamy | Jednoduché na začátek; žádné nástroje | Rozcházejí se s realitou; selhávají ve velkém měřítku a při auditu |

Základním kompromisem je kontrola versus tok. Těžké řízení změn dává silné zajištění, ale zpomaluje dodávky. Lehká kontrola plyne rychle, ale oslabuje dohledatelnost. Odpovědí není vybrat jedno globálně; je to odstupňovat kontrolu podle rizika: rutinní změny automatizovat rychlými branami a formální rady a neměnné základní verze si vyhradit pro položky, kde povolení a auditovatelnost skutečně záleží. Druhým kompromisem je předběžná investice do nástrojů versus průběžné písařské náklady a auditní riziko. Automatizované účetnictví stojí víc na zřízení a mnohem méně na život s ním.

## Otázky k diskusi s týmem

1. **Co přesně patří na náš seznam konfiguračních položek a kdo vlastní rozhodnutí, když se objeví něco nového?** SCM funguje jen tehdy, když seznam řízených položek odpovídá množině věcí, které skutečně určují chování, a u velkého systému je tato množina větší, než si většina týmů myslí: zdroj, závislosti, skripty sestavení, obrazy kontejnerů, definice infrastruktury, schémata, přepínače funkcí a konfigurační data, která tiše mění, co software dělá. Pokud seznam nikdo nevlastní, zastará a položka, která vás v produkci položila, se ukáže být tou jedinou věcí, na kterou nikdo nepomyslel ji řídit. Přineste na schůzku svůj současný soupis a hledejte položky určující chování, které v něm chybějí. Přidělte odpovědného vlastníka (správce konfigurace nebo pojmenovaný tým), aby přidání nové položky bylo záměrným rozhodnutím, ne nehodou, protože SCM, která je prací všech, je prací nikoho.

2. **Dokážeme prokázat, že nasazený artefakt vzešel ze zdroje a pipeline, o nichž si myslíme, a přežil by ten důkaz zásah?** Reprodukovatelnost a dohledatelnost jsou celým smyslem SCM a ostrá verze otázky je, zda dokážete spojit běžící binárku zpět ke konkrétnímu commitu a běhu sestavení s důkazem, ne tvrzením. V regulovaném nebo vysoce hodnotném systému je to také vaše obrana dodavatelského řetězce: podepsané atestace původu, kontrolní součty artefaktů a kusovník softwaru mění „jsme si docela jisti“ v něco, co auditor nebo řešitel incidentu dokáže ověřit. Přineste své poslední vydání a zkuste je projít zpět od nasazeného artefaktu ke schválené změně. Pokud je kterýkoli skok ručním tvrzením místo zaznamenaného, ověřitelného odkazu, je to místo, kde může útočník nebo poctivá chyba nepozorovaně něco propašovat, a jeho uzavření znamená zapojit podepisování a původ do pipeline, aby byl záznam vedlejším produktem dodávek.

3. **Může dnes kdokoli upravit vydání na místě a co by to udělalo s naší schopností mu důvěřovat?** Základní verze je užitečná, jen když je neměnná: ve chvíli, kdy lze „vydání“ dodatečně upravit, už je nemůžete reprodukovat ani na ně spoléhat jako na referenci a každý navazující audit se mění v archeologii. Klasickým selháním je konfigurace upravená přímo v produkci nebo tiše přesunutý tag, což je právě ta zkratka, která působí neškodně a činí vydání později nerekonstruovatelným. Přineste na schůzku poctivou odpověď: kdo má přístup ke změně nasazené základní verze mimo proces změn a stalo se to? Řešením je učinit základní verze skutečně neměnnými a směrovat každou změnu přes návrh, posouzení dopadu, schválení a ověření, přičemž přísnost se odstupňuje tak, aby rutinní změny plynuly rychlými automatizovanými branami, zatímco změny základních verzí a regulované změny jdou na radu.

4. **Je naše účetnictví stavu konfigurace generováno automaticky z nástrojů záznamu, nebo se udržuje ručně, a jak daleko se rozešlo s tím, co je skutečně nasazeno?** Účetnictví stavu je záznam, který vám umožňuje kdykoli odpovědět, co vydání obsahuje a jak se tam dostalo, a u velkého systému je tento záznam důvěryhodný jen tehdy, když vypadne z práce, místo aby se přepisoval do paralelní tabulky. Konkurující tah je, že ručně vedený registr působí na začátku levně a flexibilně, zatímco jeho automatizace znamená integraci správy verzí, pipeline a registru artefaktů, aby se záznam stal vedlejším produktem dodávek. Přineste registr, na který se dnes spoléháte, vyberte náhodně tři nedávná vydání a zkontrolujte, zda zaznamenané verze, základní verze a uplatněné žádosti o změnu odpovídají tomu, co podle nástrojů skutečně šlo ven. U podnikového nebo státního programu není záznam stavu, který se rozchází s realitou, otázkou úhlednosti, je to auditní zjištění čekající na uskutečnění, protože auditor, který zachytí jednu mezeru, přestane věřit celému účtu a požádá vás o jeho ruční rekonstrukci.

5. **Je naše řízení změn odstupňované podle rizika, nebo stejná míra ceremonie řídí každou změnu bez ohledu na to, čeho se dotýká?** Kontrola a tok se přetahují: formální rada pro řízení změn váží náklady, riziko a harmonogram, než změnu povolí, ale aplikace této ceremonie na rutinní úpravu kódu jen přidává zpoždění, zatímco protlačení sdílené základní verze nebo regulovaného platebního toku rychlou automatizovanou branou odstraňuje uvažování právě tam, kde jej potřebujete. Způsoby selhání jsou symetrické: jednotná těžkopádnost, kterou se lidé naučí obcházet, nebo jednotná laxnost, která nechá vysoce rizikovou změnu proklouznout neprozkoumanou. Přineste vzorek změn z minulého čtvrtletí seřazených podle toho, čeho se každá dotýkala, a zkontrolujte, zda přísnost, kterou dostala, skutečně odpovídala jejímu riziku. V regulovaném nebo veřejném prostředí pojmenujte, které třídy položek musí dosáhnout mezifunkční rady a které mohou plynout automatizovanými branami, a toto odstupňování výslovně zaznamenejte, protože „používáme úsudek“ není kontrola, kterou auditor nebo dohledový orgán může ověřit.

6. **Kdy jsme naposledy provedli funkční a fyzický audit konfigurace a kolik důkazů by byl živý záznam místo rekonstrukce?** Funkční audit konfigurace potvrzuje, že systém funguje tak, jak určují jeho požadavky, a fyzický audit konfigurace potvrzuje, že dodané artefakty odpovídají zaznamenané konfiguraci a neobsahují nic nezapočítaného; přeskočte je a důvěřujete, že jsou vaše základní verze a účetnictví stavu poctivé, aniž byste to kdy zkontrolovali. Napětí jsou náklady: ruční audity jsou pomalé a bolestivé, což je přesně důvod, proč je týmy odkládají, a cesta ven je automatizovat kontroly reprodukovatelnými sestaveními, kontrolními součty artefaktů, kusovníky softwaru a atestacemi původu, takže se ověřování stane průběžným. Přineste své nejnovější vydání a zkuste na místě předložit stopu od požadavku přes změnu k sestavení a nasazení a důkaz od artefaktu ke zdroji. U podnikových a státních programů je tato stopa důkazů tím, co certifikace a dohled požadují, takže poctivou otázkou je, zda by zítřejší audit byl zodpovězen ze záznamů, které už držíte, nebo z archeologického cvičení, které si nemůžete dovolit.

## Pohled podle sektoru

**Startup.** Držte SCM lehkou, ale skutečnou. Dejte zdroj, definice infrastruktury a konfigurační data do správy verzí a udělejte z každého vydání označené sestavení vyprodukované jednou pipeline místo ručně sestaveného artefaktu. Rady pro řízení změn a formální základní verze, které jsou ve vaší velikosti přehnané, přeskočte, ale nikdy nenechte nikoho upravovat konfiguraci přímo v produkci, protože právě tato jediná zkratka činí vydání nereprodukovatelným, když zákazník příští úterý narazí na chybu.

**Malá firma.** Bez správce konfigurace a s napjatým rozpočtem se opřete o nástroje, které vám dávají SCM téměř zadarmo: hostovaná platforma správy verzí, její vestavěná pipeline a registr artefaktů, takže je konfigurační záznam vedlejším produktem, ne prací, kterou musíte obsadit. Kupte tuto schopnost zabudovanou v nástrojích, které už platíte, místo budování vlastního procesu. Vzácnou pozornost věnujte dvěma návykům, na kterých záleží nejvíc: reprodukovatelná označená vydání a držení konfigurace měnící chování mimo ruční úpravy v produkci.

**Podnik.** Problémem je konzistence napříč mnoha týmy: sdílený plán SCM, společná taxonomie konfiguračních položek, odstupňované řízení změn a účetnictví stavu generované automaticky ze správy verzí, registru artefaktů a pipeline. Formální rady pro řízení změn a neměnné základní verze si vyhraďte pro sdílené platformní a regulované toky, rutinní změny nechte plynout automatizovanými branami a standardizujte podepsaný původ a SBOM, aby šlo vydání kteréhokoli týmu dohledat a každý auditor se mohl dotazovat živého záznamu místo zadávání rekonstrukce.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí proces. Dodržujte formální plán SCM sladěný s uznávaným standardem jako IEEE 828, zafixujte základní verze konfiguračních položek na smluvních milnících a směrujte každou změnu řízené základní verze radou, která zaznamenává dopad, rozhodnutí a zdůvodnění. Vyžadujte, aby byly dodané artefakty reprodukovatelné z řízených vstupů, opatřené kontrolními součty a dohledatelné od začátku do konce, od schváleného požadavku k dodanému sestavení, protože tato zdokumentovaná stopa důkazů je přesně to, co certifikace, audit a veřejný dohled požadují.

## Příklady

**Startup.** Šestičlenný startup drží svou SCM lehkou, ale skutečnou: zdroj, definice infrastruktury a konfigurační data všechny žijí ve správě verzí a každé vydání je označené, verzované sestavení vyprodukované toutéž pipeline místo ručního sestavení. Když zákazník nahlásí chybu, která se objevila minulé úterý, vysledují nasazený artefakt zpět k přesnému commitu za minuty místo hádání. Rady pro řízení změn a formální základní verze, které by byly v jejich velikosti přehnané, přeskočí, ale odmítají nechat kohokoli upravovat konfiguraci přímo v produkci, protože právě tato jediná zkratka činí vydání později nereprodukovatelným.

**Podnik.** Velká společnost finančních služeb dává všechny nasaditelné artefakty, definice infrastruktury a konfigurační data pod konfigurační kontrolu. Každé vydání je neměnná, verzovaná základní verze s generovaným kusovníkem softwaru a každý nasazený artefakt nese podepsanou atestaci původu spojující jej s konkrétní zdrojovou revizí a během pipeline. Rutinní změny aplikací plynou automatizovanými branami pipeline, zatímco změny sdílených platformních základních verzí nebo regulovaných platebních toků jdou na radu pro řízení změn. Účetnictví stavu se generuje automaticky ze správy verzí, registru artefaktů a pipeline, takže se auditoři dotazují živého záznamu místo žádosti o rekonstrukci.

**Státní správa.** Obranný program dodržuje formální plán SCM sladěný s IEEE 828. Konfigurační položky jsou uvedeny a zafixovány jako základní verze na smluvních milnících a rada pro řízení změn povoluje každou změnu řízené základní verze, zaznamenávajíc dopad, rozhodnutí a zdůvodnění. Funkční audity konfigurace potvrzují, že dodaný systém splňuje specifikované požadavky, a fyzické audity konfigurace potvrzují, že dodané artefakty přesně odpovídají zaznamenané konfiguraci. Vydání jsou reprodukovatelná z řízených vstupů, opatřená kontrolními součty a dohledatelná od začátku do konce, od schváleného požadavku přes žádost o změnu po dodané sestavení, což je přesně ta stopa důkazů, kterou certifikace a dohled požadují.

## Obchodní zdůvodnění: motivace, ROI a TCO

SCM existuje k řízení rizika a nákladů po celý život systému. Návratnost pochází z reprodukovatelnosti a dohledatelnosti: můžete znovu vytvořit jakékoli vydání, vysledovat vady ke změnám, které je způsobily, a odpovídat na auditní otázky ze záznamů místo archeologie. To zkracuje dobu diagnostiky incidentů, snižuje cenu a délku auditů a předchází drahé třídě selhání, kdy nikdo nedokáže říct, co běží nebo jak to znovu sestavit.

Celkové náklady vlastnictví přejí automatizaci. Ruční konfigurační záznamy jsou levné na začátek a stabilně drahé na údržbu a selhávají přesně tehdy, když je potřebujete nejvíc, při incidentu nebo auditu, protože se rozešly s realitou. Automatizovaná identifikace, účetnictví a audit stojí předem víc, ale mění konfigurační záznam v téměř zdarma vedlejší produkt dodávací pipeline. K přesvědčení vedení rámujte SCM jako kontrolu, která činí vydání reprodukovatelnými a změny auditovatelnými, a zvažte ji proti ceně nereprodukovatelných vydání, protahovaných auditů a rizika souladu nekontrolované změny.

## Antivzory a úskalí

- **Konfigurace kmenovou znalostí:** skutečný obsah vydání žije jen v hlavě inženýra, ne v žádném záznamu.
- **Měnitelné základní verze:** „vydání“ se upravuje na místě, takže jej už nelze reprodukovat ani mu důvěřovat jako referenci.
- **Nekontrolovaná konfigurační data:** kód je ve správě verzí, ale konfigurace měnící jeho chování se upravuje ad hoc v produkci.
- **Divadlo řízení změn:** rada, která všechno razítkuje, přidává zpoždění bez skutečné kontroly.
- **Ruční účetnictví stavu:** tabulka verzí, která se tiše rozchází s tím, co je skutečně nasazeno.
- **Nereprodukovatelná sestavení:** vydání, která nelze znovu sestavit z řízených vstupů, takže audity a přestavby jsou hádáním.
- **Nedohledatelná vydání:** žádné mapování od nasazeného artefaktu zpět ke zdrojové revizi, žádosti o změnu a schválení.

## Model zralosti

- **Úroveň 1 (Zahájení):** SCM je ad hoc a reaktivní. Řízen je jen zdroj; vydání se sestavují ručně; neexistují základní verze, spolehlivý záznam toho, co je nasazeno, ani způsob reprodukce minulého sestavení.
- **Úroveň 2 (Rozvoj):** Základní postupy existují, ale liší se tým od týmu. Některé systémy definují konfigurační položky a proces změn a verzují svá vydání, základní verze existují tu a tam, ale záznamy jsou částečně ruční a přísnost kontroly je napříč organizací nekonzistentní.
- **Úroveň 3 (Standardizace):** Postupy jsou zdokumentovány a vynucovány v celé organizaci. Společná taxonomie konfiguračních položek, neměnné základní verze, odstupňované řízení změn a účetnictví stavu jsou zavedeny a z velké části automatizovány; vydání jsou reprodukovatelná a dohledatelná a audity podporují nástroje místo paměti.
- **Úroveň 4 (Řízení):** SCM se měří a řídí daty. Míra reprodukovatelnosti, pokrytí dohledatelností od požadavku k nasazenému artefaktu, doba změny přes každou úroveň kontroly, incidenty driftu konfigurace a auditní zjištění se sledují proti základním hodnotám a cílům. Odchylky spouštějí nápravu a každé rozhodnutí jít, nebo nejít stojí na těchto důkazech, ne na tvrzení.
- **Úroveň 5 (Orchestrace):** SCM se průběžně zlepšuje a integruje napříč organizací. Plně automatizovaná a průběžně ověřovaná reprodukovatelnými sestaveními, SBOM, atestacemi původu a živým účetnictvím stavu, proces je vetkán do dodávek, bezpečnosti i auditu a přizpůsobuje se, jak se mění riziko a výsledky dodávek, a ruší a přerozměřuje kontroly na základě důkazů.

## Náměty k diskusi

- Dokážete dnes přesně reprodukovat své poslední vydání z řízených vstupů a jak dlouho by to trvalo?
- Které konfigurační položky určují chování, ale nejsou skutečně pod kontrolou, zejména konfigurační data a infrastruktura?
- Je vaše řízení změn odstupňované podle rizika, nebo přidává jednotnou režii či jednotnou laxnost všude?
- Kde žije váš konfigurační záznam a jak daleko se rozešel s tím, co je skutečně nasazeno?
- Jaké důkazy byste mohli zítra předložit při auditu a kolik z nich by byla rekonstrukce místo záznamu?
- Jak reprodukovatelná sestavení, SBOM a původ mění to, co mohou vaše audity ověřovat automaticky?

## Hlavní poznatky

- SCM řídí celou konfiguraci (kód, závislosti, infrastrukturu a konfigurační data), ne jen zdroj.
- Základní verze jsou neměnné referenční body; změna se povoluje a zaznamenává proti nim, ne brání.
- Účetnictví stavu musí umožnit kdykoli odpovědět, co vydání obsahuje a jak se tam dostalo.
- Audity ověřují, že to, co bylo sestaveno a dodáno, odpovídá zaznamenané konfiguraci a schváleným požadavkům.
- Odstupňujte kontrolu podle rizika a automatizujte identifikaci, účetnictví a audit, aby byl záznam vedlejším produktem dodávek.

## Reference a další četba

- IEEE Computer Society, *SWEBOK Guide (Guide to the Software Engineering Body of Knowledge)*, Software Configuration Management knowledge area
- IEEE Std 828, *Standard for Configuration Management in Systems and Software Engineering*
- ISO/IEC/IEEE 12207, *Systems and software engineering: Software life cycle processes* (configuration management process)
- Jez Humble and David Farley, *Continuous Delivery*
- Bob Aiello and Leslie Sachs, *Configuration Management Best Practices: Practical Methods that Work in the Real World*
- NIST guidance on software supply chain security, software bills of materials (SBOM), and artifact provenance
- CNCF and open standards for build provenance and attestation (as reference frameworks)
