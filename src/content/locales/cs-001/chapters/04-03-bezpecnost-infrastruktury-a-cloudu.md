# 4.3 Bezpečnost infrastruktury a cloudu

## Přehled a motivace

Aplikace běží na infrastruktuře a tu dnes z velké části tvoří cloud, je softwarově definovaná a neustále se mění. Jediný inženýr teď může jedním příkazem zřídit databázi, otevřít síťovou cestu nebo udělit oprávnění, a to v měřítku a rychlostí, které tradiční řízení změn nikdy nepředpokládalo. Právě tato moc je důvodem, proč je hlavní příčinou cloudových průniků chybná konfigurace, ne exotické exploity. Omylem veřejné úložiště nebo příliš široká přístupová role mohou během sekund vystavit data celé organizace.

U velkých podniků cloudová infrastruktura zahrnuje více poskytovatelů, tisíce účtů a směs spravovaných služeb, kontejnerů a serverless funkcí. Plocha útoku není statický perimetr. Je to živý, rozlehlý soubor zdrojů a identit. U státu se stejná složitost setkává s přísnými režimy autorizace, mandáty rezidence dat a hranicemi utajení, které utvářejí každou architektonickou volbu. V obou se vrstva identit stala novým perimetrem: kdo smí co, s jakým zdrojem a za jakých podmínek.

Tato kapitola pokrývá, jak tento základ zabezpečit: [správu identit a přístupu](https://en.wikipedia.org/wiki/Identity_management) (IAM), [segmentaci sítě](https://en.wikipedia.org/wiki/Network_segmentation), [šifrování](https://en.wikipedia.org/wiki/Encryption) a [správu klíčů](https://en.wikipedia.org/wiki/Key_management), bezpečnost kontejnerů a [serverless](https://en.wikipedia.org/wiki/Serverless_computing) zátěží a průběžné řízení bezpečnostního stavu, které brání tomu, aby se rychle se měnící cloudové prostředí sunulo do nebezpečí.

## Klíčové zásady

- **Identita je perimetr.** Rozhodnutí o přístupu závisejí na silné identitě a jemnozrnné autorizaci, ne na umístění v síti.
- **Nejmenší oprávnění, vždy.** Každá identita, lidská i strojová, dostává minimum potřebných oprávnění a ne víc.
- **Segmentujte, abyste zadrželi.** Rozdělte sítě a zátěže, aby se kompromitace v jedné oblasti nemohla volně šířit.
- **Šifrujte všude.** Data při přenosu i v klidu chraňte ve výchozím stavu, s dobře spravovanými klíči.
- **Neměnnost a deklarativnost.** Infrastrukturu definujte jako kód (IaC), nasazujte neměnně a odchylku (drift) berte jako vadu.
- **Průběžné ověřování.** Bezpečnostní stav není jednorázový audit; skenujte a vynucujte neustále.
- **Bezpečná výchozí konfigurace.** Výchozí stav každého zdroje by měl být uzamčený, ne otevřený.

## Doporučení

### Navrhujte správu identit a přístupu záměrně

IAM je nejdůležitější část cloudové bezpečnosti a nejčastěji špatně spravovaná.

- Používejte **[řízení přístupu podle rolí](https://en.wikipedia.org/wiki/Role-based_access_control) (RBAC)** k udělování oprávnění podle pracovní funkce a **[řízení přístupu podle atributů](https://en.wikipedia.org/wiki/Attribute-based_access_control) (ABAC)** tam, kde jsou potřeba jemnější rozhodnutí s ohledem na kontext (podle štítků, prostředí, klasifikace dat nebo času).
- Zbavte se dlouhodobých statických přihlašovacích údajů ve prospěch krátkodobých, automaticky vydávaných tokenů a federace identit zátěží.
- U veškerého lidského přístupu vynucujte [MFA](https://en.wikipedia.org/wiki/Multi-factor_authentication) (vícefaktorovou autentizaci) a u privilegovaných akcí vyžadujte silnou autentizaci.
- Nejmenší oprávnění uplatňujte důsledně: začněte od nuly a oprávnění přidávejte záměrně. Nepoužívaná oprávnění pravidelně kontrolujte a prořezávejte; přístup má sklon se hromadit.
- Oddělte povinnosti, aby žádná jediná identita nemohla citlivou změnu zároveň provést i schválit.
- Pomocí vyhrazených účtů nebo projektů vytvářejte tvrdé hranice mezi prostředími (produkce, staging, vývoj) a mezi obchodními jednotkami.

### Segmentujte sítě a mikrosegmentujte zátěže

Ploché sítě umožňují útočníkům po průniku volně bloudit do stran. Rozdělte a zadržte.

- Segmentujte na úrovni sítě do vrstev a zón a povolte jen provoz, který každá vrstva legitimně potřebuje.
- Uplatňujte **mikrosegmentaci**, aby jednotlivé zátěže komunikovaly jen s konkrétními protějšky, které potřebují, vynucovanou politikou založenou na identitě místo širokých pravidel podsítí.
- Provoz východ-západ ve výchozím stavu zakazujte; vyžadujte výslovná pravidla povolení.
- Citlivá datová úložiště umísťujte do privátních podsítí bez přímé expozice do internetu, dostupných jen kontrolovanými cestami.
- Kde to jde, používejte ke spravovaným službám privátní konektivitu místo směrování přes veřejný internet.

### Data šifrujte a klíče spravujte řádně

Šifrování je vždy jen tak silné jako správa klíčů za ním.

- Šifrujte **při přenosu** aktuálním [TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security) (Transport Layer Security) všude, včetně vnitřního provozu mezi službami.
- Šifrujte **v klidu** ve výchozím stavu všechna úložiště, databáze a zálohy.
- Klíče spravujte pomocí **služby správy klíčů (KMS)** a pro klíče s nejvyššími nároky na jistotu a pro regulační požadavky použijte **[hardwarový bezpečnostní modul](https://en.wikipedia.org/wiki/Hardware_security_module) (HSM)**.
- Klíče rotujte podle plánu a podporujte rychlou rotaci při podezření na kompromitaci.
- Kdo smí klíče používat a spravovat, řiďte a auditujte odděleně od toho, kdo smí přistupovat k datům, aby péče o klíče vynucovala oddělení povinností.
- Zvažte klíče spravované zákazníkem tam, kde regulace nebo smluvní důvěra vyžaduje, aby klíče držela organizace, ne poskytovatel.

### Zabezpečte kontejnery, Kubernetes a serverless

Každý výpočetní model přináší vlastní rizika.

- **Kontejnery:** stavte z minimálních, důvěryhodných základních obrazů; před nasazením obrazy skenujte na zranitelnosti; spouštějte je bez práv roota; kde to jde, udělejte souborový systém jen pro čtení; a nikdy nezapékejte tajemství do obrazů.
- **[Kubernetes](https://en.wikipedia.org/wiki/Kubernetes):** zapněte RBAC a služební účty omezujte úzce; uplatňujte síťové politiky pro mikrosegmentaci; standardy vynucujte pomocí admission controllerů a enginů politik; omezujte privilegované kontejnery; izolujte citlivé zátěže; a řídicí rovinu i uzly udržujte záplatované.
- **Serverless:** na výkonnou roli každé funkce uplatněte nejmenší oprávnění (častý zdroj přílišných oprávnění); ověřujte všechny vstupy událostí; tajemství spravujte v úložišti tajemství platformy; a sledujte neobvyklé vzorce volání.

Ať je model jakýkoli, udržujte běhové prostředí záplatované a obrazy čerstvé. Kontejner je bezpečný jen tak, jak je bezpečný software uvnitř.

### Bezpečnostní stav cloudu řiďte průběžně

Cloud se mění příliš rychle na to, aby to zvládly periodické ruční audity.

- Zaveďte nástroje **Cloud Security Posture Management (CSPM)**, které průběžně odhalují chybné konfigurace, veřejnou expozici a porušení politik napříč účty.
- Bezpečnostní politiku definujte jako kód a vynucujte ji při nasazení, aby se špatné konfigurace zablokovaly dřív, než dopadnou.
- Upřednostňujte prevenci (zábradlí, která chybné konfiguraci zabrání) před detekcí (upozorněními po činu) a obojí kombinujte.
- Udržujte přesný inventář zdrojů a identit; nemůžete zabezpečit to, co nevidíte.
- Sledujte a napravujte odchylky mezi deklarovanou infrastrukturou jako kódem a skutečným běžícím stavem.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| RBAC | Jednoduché, srozumitelné, snadno auditovatelné | Hrubé, exploze rolí ve velkém měřítku |
| ABAC | Jemnozrnné, vnímavé ke kontextu, škáluje se štítky | Složité navrhnout a domýšlet |
| Klíče spravované poskytovatelem (KMS) | Snadné, integrované, nízká provozní zátěž | Péči má poskytovatel; menší kontrola |
| Klíče spravované zákazníkem/HSM | Plná kontrola, splňuje přísné mandáty | Provozní režie, riziko ztráty klíčů |
| Preventivní zábradlí | Zastaví chybnou konfiguraci dřív, než nastane | Může blokovat legitimní práci, vyžaduje ladění |
| Jen detekční CSPM | Flexibilní, neblokuje | Škoda může vzniknout před odhalením |
| Mikrosegmentace | Silné zadržení laterálního pohybu | Provozní složitost, rozrůstání politik |

Dominantním kompromisem je kontrola versus provozní zátěž. Přísnější kontroly (klíče spravované zákazníkem, striktní mikrosegmentace, ABAC) snižují riziko, ale vyžadují odbornost a údržbu, které malé týmy těžko udržují. Správná úroveň závisí na citlivosti dat a platných regulacích. Pragmatický přístup vrství silné bezpečné výchozí hodnoty pro všechny a zvláštní přísnost si rezervuje pro nejrizikovější systémy, a dává přednost automatizovaným zábradlím, která z bezpečné volby dělají výchozí chování, ne ruční disciplínu.

## Otázky k diskusi s týmem

1. **Kam narýsujete tvrdé hranice účtů či projektů a co patří dovnitř každé z nich?** Vyhrazené účty a projekty vytvářejí nejsilnější zadržení, jaké cloud nabízí, takže kompromitace ve vývoji nedosáhne na produkci a jedna obchodní jednotka nemůže sahat na data jiné. Schéma hranic rozhodněte dřív, než váš soubor naroste na tisíce účtů, protože dodatečné zavádění izolace do ploché struktury je pomalé a rizikové. U podnikové a státní práce tyto hranice také čistě odpovídají oddělení prostředí, klasifikaci dat a omezením plochy dopadu, které auditoři očekávají. Přineste současný diagram, které zátěže dnes sdílejí účet, a vyznačte, kde jediná příliš široká role překlenuje produkci i neprodukční prostředí. Sedí-li citlivá data ve stejném účtu jako experimentální zátěže, je to hranice, kterou napravit jako první.

2. **Jaký je váš standard, kdo smí spravovat klíče versus kdo smí přistupovat k šifrovaným datům?** Šifrování je jen tak silné jako správa klíčů a oddělení péče o klíče od přístupu k datům promění vaše KMS v bod vynucování oddělení povinností. Rozhodněte, kdo smí klíče vytvářet, rotovat a používat, a zajistěte, aby se tento okruh nepřekrýval s lidmi, kteří mohou číst data, jež klíče chrání. U regulovaných a státních systémů to často určuje volbu mezi klíči spravovanými poskytovatelem a klíči spravovanými zákazníkem či HSM, které nesou víc kontroly i víc provozního rizika ztráty klíčů. Přineste současné politiky klíčů a zkontrolujte, zda některá jediná identita může klíč spravovat i číst data za ním, protože to je častá tichá mezera. Nejsou-li péče o klíče a přístup rozděleny, šifrování v klidu vás chrání méně, než dashboard napovídá.

3. **Jak ve své landing zone uděláte bezpečné výchozí hodnoty nevyhnutelnými, ne pouze doporučenými?** Chybná konfigurace, ne exotické exploity, je hlavní příčinou cloudových průniků a nápravou jsou preventivní zábradlí, která zablokují veřejnou databázi nebo nešifrované úložiště dřív, než dopadne, ne upozornění po činu. Rozhodněte, které politiky budete vynucovat při nasazení (žádné veřejné úložiště, šifrování ve výchozím stavu zapnuté, povinné štítky) a které budete jen detekovat a hlásit. U velkého týmu zakódování těchto pravidel do landing zones a šablon infrastruktury jako kódu znamená, že každý nový účet dědí ochranu bez práce týmů, a z opakované daně se stává jednorázová investice. Přineste nálezy chybných konfigurací za poslední měsíc a ptejte se, které by preventivní zábradlí rovnou zastavilo. Je-li vaše řízení stavu jen detekční, škoda může vzniknout dřív, než upozornění někdo uvidí, proto přesuňte kontroly s nejvyšším dopadem na prevenci.

4. **Jak odstraníte dlouhodobé statické přihlašovací údaje, aniž rozbijete automatizaci, která na nich potichu závisí?** Vložené přístupové klíče, které nikdy nevyprší, patří k nejčastějším příčinám cloudových průniků, protože jediný uniklý klíč ve skriptu, logu nebo repozitáři dává útočníkovi trvalý přístup. Proti tomu stojí provozní tlak: starší CI úlohy, úlohy cron a integrace třetích stran často předpokládají existenci statického klíče a přechod na krátkodobé tokeny nebo federaci identit zátěží stojí inženýrský čas, který nikdo nenaplánoval. U velkého týmu sdílená migrační cesta (automaticky vydávat tokeny, stanovit standard vypršení a alarmovat na každý nový dlouhodobý klíč) zabrání, aby si každá skupina vymýšlela vlastní slabší odpověď. Přineste soupis všech používaných statických údajů, jejich stáří, plochu dopadu a to, zda systém, který je dostává, umí dnes přijmout federovanou identitu. V podnikovém a státním prostředí termín navažte na cykly auditu a autorizace, protože údaj, který přežije člověka, který ho vytvořil, je přesně nález, který zastaví průběžnou autorizaci.

5. **Když je zdroj chybně nakonfigurován nebo klíč kompromitován, jak rychle to odhalíte, zadržíte a napravíte a změřili jste to?** Veřejné úložiště nebo příliš široká role je nebezpečná jen tak dlouho, jak dlouho zůstává otevřená, takže střední doba odhalení a nápravy je číslo, které skutečně ohraničuje vaši expozici. Napětí je mezi preventivními zábradlími, která chybu zastaví při nasazení, a detekčním řízením stavu, které zachytí, co proklouzne, a o obojím potřebujete poctivá čísla, ne útěšný předpoklad, že zábradlí pokrývají vše. Přineste nálezy chybných konfigurací a odchylek za poslední čtvrtletí s časovými značkami, střední dobu od zavlečení k nápravě a záznam o nácviku rotace při kompromitaci klíče. U podnikových a státních souborů o tisících účtech se dohodněte, kdo vlastní nápravu nálezu, který zjevně nepatří žádnému týmu, protože upozornění bez odpovědného řešitele je upozornění, které zraje v incident.

6. **Jak udržíte bezpečnostní stav konzistentní napříč více cloudy, účty a týmy, aniž všechny zpomalíte na plazení?** Prostředí s více cloudy a účty se tříští rychle: každý poskytovatel má vlastní model IAM, vlastní výchozí hodnoty i vlastní nástroje stavu, takže politika vynucovaná na jednom místě potichu vyprší na jiném. Kompromis je mezi centrální kontrolou zaručující konzistenci a místní autonomií umožňující týmům rychle postupovat a příliš velký náklon k jedné straně buď udusí dodávky, nebo nechá standardy rozplynout. Přineste současnou mapu pokrytí: které účty dědí zábradlí landing zone, které jsou nespravované a kde je táž kontrola vyjádřena třemi různými způsoby napříč poskytovateli. U velké nebo veřejné organizace přidejte úhel auditu, protože auditoři očekávají jeden obhajitelný standard uplatněný všude a kontrola existující v hlavním cloudu, ale ne ve vedlejším, je mezera, kterou odhodlaný útočník nebo posuzovatel najde jako první.

## Pohled podle sektoru

**Startup.** Vítězí rychlost a přežití, proto se zcela opřete o bezpečné výchozí hodnoty, které jsou zdarma: šifrování v klidu zapnuté, úložiště privátní, dokud ho neotevře člověk, MFA na kořenovém účtu a vestavěná identita zátěží poskytovatele místo vkládaných přístupových klíčů. Nestavte platformu CSPM ani ručně sestavenou mikrosegmentaci, kterou neudržíte; jediné zábradlí, které zablokuje databázi otevřenou do internetu, koupí většinu ochrany za odpoledne práce. Vše od začátku držte v infrastruktuře jako kódu, aby zpevnění rostlo s vámi, místo aby se z něj později stala přestavba.

**Malá firma.** Bez vyhrazeného bezpečnostního inženýra a s napjatým rozpočtem upřednostňujte spravované služby, jejichž výchozí hodnoty jsou už zpevněné a správu klíčů řeší za vás, místo budování vlastní disciplíny KMS. S cloudovou bezpečností zacházejte jako s otázkou hygieny konfigurace: vězte, jaká úložiště a databáze existují, držte je privátní, vyžadujte MFA a zapněte nativní kontroly stavu poskytovatele, které nic navíc nestojí. Při nákupu nástrojů upřednostňujte ty, které v základu označí veřejnou expozici a nešifrované úložiště, protože tyto dvě chyby způsobují většinu odvratitelných průniků.

**Podnik.** Skutečným problémem je konzistence napříč tisíci účty a mnoha týmy, takže jde o platformovou práci: landing zones, které každý účet zřizují zpevněný, zábradlí vynucovaná jako politika jako kód a CSPM průběžně skenující odchylky. Standardizujte model IAM, pravidla péče o klíče a základ segmentace, aby skupiny přestaly vymýšlet slabší verze, a měřte stav napříč celým souborem místo důvěry ve slovo každého týmu. Počítejte s průběžnou inženýrskou prací na udržování politik aktuálních, jak poskytovatelé přidávají služby a soubor roste.

**Státní správa.** Pravidla zadávání zakázek, mandáty rezidence dat a režimy autorizace utvářejí každou volbu, takže bezpečnostní kontroly zároveň slouží jako auditní důkazy. Upřednostňujte správu klíčů validovanou podle FIPS s péčí oddělenou od přístupu k datům, izolované regiony držící data uvnitř státních hranic a podepsané, skenované obrazy kontejnerů s přísnou kontrolou přijetí. Ochranná opatření, která můžete, zveřejňujte, průběžné řízení stavu napojte přímo na probíhající autorizaci a od dodavatelů vyžadujte sdělení výchozích konfigurací a podporu segmentace a péče o klíče, které vaše hranice utajení požadují.

## Příklady

**Startup.** Malý startup provozuje vše v jediném cloudovém účtu a nemůže obsadit platformový tým, proto se opírá o výchozí hodnoty, které jsou bezpečné od dodání: šifrování v klidu zapnuté, úložiště privátní, dokud je člověk výslovně neotevře, a MFA vyžadované na kořenovém účtu. Místo dlouhodobých přístupových klíčů vložených do CI používá vestavěnou identitu zátěží poskytovatele, takže pipeline automaticky dostává krátkodobé údaje. Jediné bezplatné zábradlí, které označí každou databázi otevřenou do internetu, je uchrání před nejčastější a nejdražší cloudovou chybou za cenu jednoho odpoledne nastavení.

**Podnik.** Mediální společnost provozující tisíce účtů u dvou cloudových poskytovatelů vynucuje vzor landing zone: každý účet se zřizuje ze šablony se šifrováním v klidu ve výchozím stavu, bez veřejného přístupu k úložišti, s povinnými štítky a základem zábradlových politik. CSPM průběžně skenuje odchylky a federace identit zátěží odstranila dlouhodobé klíče u systémů CI. Když se vývojář omylem pokusí otevřít databázi do internetu, preventivní politika změnu zablokuje a automaticky založí tiket.

**Státní správa.** Úřad blízký obraně provozuje izolovaný cloudový region s rezidencí dat vynucenou politikou, takže žádná data neopustí státní hranice. Nejcitlivější klíče žijí v HSM validovaných podle FIPS (Federal Information Processing Standards), s péčí o klíče oddělenou od přístupu k datům pro vynucení oddělení povinností. Klastry Kubernetes používají přísné síťové politiky a admission controllery; každý obraz kontejneru se skenuje a podepisuje, než smí běžet. Průběžné řízení stavu se přímo napájí do důkazů probíhající autorizace úřadu.

## Obchodní zdůvodnění: motivace, ROI a TCO

Bezpečnost cloudové infrastruktury je místo, kde malá investice odvrátí katastrofické ztráty hodné titulků. Celkové náklady vlastnictví zahrnují nástroje CSPM, služby správy klíčů, inženýrský čas na návrh IAM s nejmenším oprávněním a segmentace a průběžné úsilí udržovat politiky aktuální. Tyto náklady jsou skutečné, ale skromné. Cena jejich vynechání je jediný chybně nakonfigurovaný zdroj vystavující celou zákaznickou databázi, spolu s regulačními pokutami, náklady na oznámení a trvalým poškozením značky, které následují. Průniky z chybné konfigurace cloudu patří k nejčastějším a nejodvratitelnějším incidentům v oboru.

Automatizace a opakované použití násobí návratnost. Zakódujte bezpečné výchozí hodnoty do landing zones a šablon infrastruktury jako kódu a každý nový účet a zátěž zdědí ochranu bez práce týmů, čímž se z opakované ruční daně stane jednorázová platformová investice. U státu a regulovaných podniků silné řízení stavu také snižuje náklady auditů a průběžné autorizace, protože automaticky vytváří důkazy. Při přesvědčování vedení zdůrazněte, že vrstva identit a konfigurace je nyní hlavním vektorem průniku, že chybné konfiguraci lze předejít a že zábradlí snižují riziko i tření ruční revize.

## Antivzory a úskalí

- **Zástupná oprávnění.** Udělit široký přístup `*` „ať to funguje“ a nikdy ho nezúžit.
- **Dlouhodobé statické klíče.** Přístupové klíče vložené do skriptů a CI, které nikdy nevyprší a nakonec uniknou.
- **Ploché sítě.** Žádná segmentace, takže jeden kompromitovaný host dosáhne na všechno.
- **Veřejné omylem.** Úložiště a databáze vystavené do internetu kvůli výchozímu nebo nedbalému nastavení.
- **Šifrování bez disciplíny klíčů.** Zapnuté šifrování, ale přístup ke klíčům dokořán nebo žádná rotace.
- **Tajemství zapečená do obrazů.** Přihlašovací údaje vložené do obrazů kontejnerů, které se šíří všude, kde obraz běží.
- **Přeoprávněné serverless role.** Funkce s mnohem víc oprávněními, než potřebují, protože se vymezení vynechalo.
- **Stav jen pro audit.** Odhalování chybných konfigurací po činu místo jejich prevence při nasazení.
- **Ignorování odchylek.** Nechat běžící prostředí rozejít se s infrastrukturou jako kódem, dokud skutečný stav nikdo nezná.

## Model zralosti

**Úroveň 1: Zahájení.** Ruční zřizování řízené tím, kdo zdroj potřebuje. Široká zástupná oprávnění a dlouhodobé statické klíče. Ploché sítě bez segmentace. Šifrování uplatňované nekonzistentně, pokud vůbec. Žádné řízení stavu; chybné konfigurace se objevují, až otázku vynutí incident.

**Úroveň 2: Rozvoj.** Objevují se některé role IAM a MFA a šifrování v klidu je zapnuté u hlavních úložišť, ale praxe se liší tým od týmu. Existují základní síťové vrstvy bez výchozího zákazu. Revize konfigurace se konají periodicky a ručně. Infrastruktura je částečně definována jako kód, takže zpevnění závisí na tom, která skupina účet zřídila.

**Úroveň 3: Standardizace.** RBAC a ABAC s nejmenším oprávněním a krátkodobými údaji jsou zdokumentované a vynucované v celé organizaci. Segmentace používá výchozí zákaz východ-západ. Šifrování při přenosu i v klidu je ve výchozím stavu zapnuté, klíče jsou v KMS s plánem rotace a péčí oddělenou od přístupu k datům. Zpevnění kontejnerů a Kubernetes je standard a CSPM běží proti definovaným politikám uplatňovaným konzistentně na všechny účty.

**Úroveň 4: Řízení.** Bezpečnostní stav se měří, nepředpokládá. Sledujete pojmenované metriky proti základním hodnotám a cílům: podíl identit v rámci jejich základu nejmenšího oprávnění, střední dobu odhalení a nápravy chybných konfigurací a odchylek, pokrytí účtů zábradlími a CSPM, dodržování rotace klíčů a počet přežívajících dlouhodobých údajů. Nálezy se třídí podle plochy dopadu, náprava má vlastníka a cílovou úroveň služby a trendy těchto čísel řídí, kam půjde příští zpevňovací úsilí.

**Úroveň 5: Orchestrace.** Bezpečné výchozí hodnoty jsou zapečeny do landing zones a infrastruktury jako kódu, takže se každý zdroj rodí zpevněný, a kontroly se přizpůsobují, jak se mění soubor a obraz hrozeb. Mikrosegmentace používá politiku založenou na identitě; klíče spravované zákazníkem a HSM chrání systémy s nejvyššími nároky s oddělenou péčí. Preventivní zábradlí blokují chybnou konfiguraci při nasazení, odchylky se automaticky odhalují a napravují a důkazy stavu automaticky napájejí průběžnou autorizaci. Bezpečnost je integrovaná s dodáváním a plánováním rizik a organizace rutinně vyřazuje a přehodnocuje kontroly, jak se mění poskytovatelé, služby a regulace.

## Náměty k diskusi

1. Kde ve vašem prostředí stojí ABAC za svou složitost oproti setrvání u RBAC?
2. Jak odstraníte dlouhodobé údaje, aniž rozbijete starší automatizaci?
3. Jaké je správné rozdělení mezi preventivními zábradlími a detekčním řízením stavu?
4. Které systémy ospravedlňují klíče spravované zákazníkem nebo HSM vzhledem k provozním nákladům?
5. Jak zabránit tomu, aby se oprávnění s nejmenším rozsahem potichu nahromadila zpět do přílišných?
6. Jak by měla složitost více cloudů změnit váš přístup ke konzistentnímu stavu a politice?

## Hlavní poznatky

- Identita je nový perimetr; investujte do IAM s nejmenším oprávněním a krátkodobými údaji.
- Segmentujte sítě a mikrosegmentujte zátěže, abyste zadrželi kompromitaci.
- Šifrujte při přenosu i v klidu ve výchozím stavu a klíče spravujte pomocí KMS/HSM s oddělenou péčí.
- Zpevňujte kontejnery, Kubernetes a serverless; běhová prostředí a obrazy udržujte záplatované.
- Upřednostňujte preventivní zábradlí před detekcí po činu a stav řiďte průběžně.
- Bezpečné výchozí hodnoty zapečte do landing zones a infrastruktury jako kódu, aby se ochrana škálovala automaticky.
- Hlavní příčinou cloudových průniků je chybná konfigurace, ne exotické exploity, a lze jí předejít.

## Reference a další četba

- National Institute of Standards and Technology, *SP 800-207: Zero Trust Architecture*
- Centre for Internet Security, *CIS Benchmarks* (cloud providers, Kubernetes, Docker)
- Cloud Security Alliance, *Cloud Controls Matrix* and *Security Guidance for Cloud Computing*
- NIST, *SP 800-190: Application Container Security Guide*
- Liz Rice, *Container Security*
- Marco Lancini and others, *Cloud security posture and detection* engineering literature
- Provider Well-Architected security pillars (as vendor-neutral architectural guidance)
