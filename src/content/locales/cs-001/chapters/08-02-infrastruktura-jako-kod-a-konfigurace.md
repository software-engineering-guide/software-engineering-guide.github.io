# 8.2 Infrastruktura jako kód a konfigurace

## Přehled a motivace

[Infrastruktura jako kód](https://en.wikipedia.org/wiki/Infrastructure_as_code) (IaC) znamená definovat a zřizovat infrastrukturu (sítě, servery, databáze, load balancery, oprávnění) pomocí strojově čitelných definičních souborů místo ručního klikání v konzoli nebo ad hoc skriptů. [Správa konfigurace](https://en.wikipedia.org/wiki/Configuration_management) rozšiřuje tutéž myšlenku na nastavení a stav systémů, jakmile existují. Společně mění infrastrukturu z ručně tvořeného křehkého artefaktu na verzovaný, revidovatelný a reprodukovatelný produkt téže inženýrské disciplíny, jakou používáte pro aplikační kód.

Pro velké týmy není IaC pohodlí, ale nutnost. Když stovky inženýrů potřebují prostředí a tisíce zdrojů musejí zůstat konzistentní napříč regiony a účty, ruční zřizování nestíhá a nedokáže zůstat správné. Infrastruktura konfigurovaná lidmi dříve či později driftuje do unikátních serverů typu „sněhová vločka“, kterým nikdo plně nerozumí a které po selhání nelze spolehlivě znovu postavit. Kodifikace infrastruktury ji dělá konzistentní, auditovatelnou a zahoditelnou. Jakékoli prostředí lze znovu vytvořit z definice a jakákoli změna je revidovatelný rozdíl.

Podnikové a státní organizace získávají ještě jednu, rozhodující výhodu: vynutitelnou správu. Požadavky bezpečnosti a souladu, jako šifrování v klidu, segmentaci sítě, schválené regiony a štítky pro rozúčtování nákladů, lze zabudovat přímo do kódu a automaticky zkontrolovat dřív, než se cokoli zřídí. Místo auditu infrastruktury po události a honby za porušeními zabráníte, aby nevyhovující infrastruktura vůbec vznikla. Tento posun od odhalování k prevenci je hlavním důvodem, proč se IaC stala základem moderní platformové praxe.

## Klíčové zásady

- Upřednostňujte deklarativní definice popisující žádaný stav před imperativními skripty popisujícími kroky.
- Všechny definice infrastruktury ukládejte do správy verzí a revidujte jako jakýkoli jiný kód.
- S infrastrukturou zacházejte jako s neměnnou: nahrazujte, neupravujte na místě.
- Zřizování udělejte idempotentní, aby opakované uplatnění téže definice dalo tentýž výsledek.
- Průběžně odhalujte a slaďujte drift, tedy odchylování živého prostředí od deklarované definice; zdrojem pravdy je kód, ne živý systém.
- Infrastrukturu skládejte z opakovaně použitelných verzovaných modulů místo kopírování a vkládání.
- Pravidla zapisujte jako kód (policy as code), tedy organizační pravidla vyjádřená strojově kontrolovatelně, aby mantinely byly automatické, ne doporučující.
- Tajemství do definic nepatří; odkazujte na ně ze specializovaného správce tajemství.

## Doporučení

### Zvolte deklarativní nástroj a strukturujte ho kolem modulů

Přijměte deklarativní nástroj IaC, jako je [Terraform](https://en.wikipedia.org/wiki/Terraform_(software)), Pulumi nebo cloudovou nativní volbu jako CloudFormation, a standardizujte na něm v celé organizaci, abyste se vyhnuli roztříštěné nástrojové krajině. Klíčovou architektonickou praxí je modularita: stavějte malé, dobře zdokumentované a verzované moduly zachycující běžné vzory (vyhovující síť, zabezpečenou databázi, standardní službu). Týmy pak skládají prostředí z těchto modulů, místo aby psaly surové zdroje. Tím se dobré výchozí hodnoty a bezpečnostní nastavení šíří automaticky a duplicita dramaticky klesá.

### Stav spravujte záměrně

Deklarativní nástroje sledují mapování mezi kódem a skutečnými zdroji ve stavovém souboru. Stav ukládejte vzdáleně do sdíleného, šifrovaného, přístupově řízeného úložiště a používejte zamykání, aby ho souběžné úpravy nepoškodily. Stav nikdy nedržte na notebooku a nikdy ho neupravujte ručně, leda jako krajní akci obnovy. Stav je citlivý, protože může obsahovat metadata zdrojů a tajemství, proto ho chraňte odpovídajícím způsobem.

### Stavějte neměnnou infrastrukturu se zlatými obrazy

Místo záplatování běžících serverů upečte verzovaný „zlatý obraz“ (předem nakonfigurovaný zabezpečený obraz stroje nebo kontejneru) a nasazujte z něj čerstvé instance. Potřebujete-li změnu nebo záplatu, sestavte nový obraz a zaveďte ho a staré instance vyřaďte. Tím odstraníte drift konfigurace, rollback je triviální a každá instance zůstává identická a dohledatelná k ověřenému sestavení. Automatizované pipeline obrazů by měly zahrnovat bezpečnostní zpevnění a skenování, takže soulad je vestavěn na úrovni obrazu.

### Odhalujte a slaďujte drift konfigurace

Drift nastává, když se živé prostředí odchýlí od definice, obvykle proto, že někdo provedl nouzovou ruční změnu. Pravidelně provozujte detekci driftu, která porovnává skutečný stav s deklarovaným a rozdíly označí. Drift berte jako vadu: slaďte aktualizací kódu a novým uplatněním, ne ponecháním ruční změny. U systémů, které potřebují průběžné vynucování konfigurace, použijte nástroj správy konfigurace, který hostitele neustále přibližuje k deklarovanému stavu.

### Přijměte GitOps a nasazování založené na stahování

V modelu GitOps drží repozitář Gitu deklarovaný žádaný stav systému a automatizovaný agent běžící uvnitř cílového prostředí tento stav neustále stahuje a slaďuje s ním živý systém. To obrací tradiční model tlačení. Žádný externí systém nepotřebuje trvalé přihlašovací údaje ke změně prostředí, protože prostředí si konfiguraci stahuje samo. GitOps dává úplnou auditní stopu (každá změna je commit), snadný rollback (vraťte commit) a silnou korekci driftu (agent neustále znovu prosazuje žádaný stav). Je obzvlášť silný pro [Kubernetes](https://en.wikipedia.org/wiki/Kubernetes) a pro organizace, které chtějí jediný revidovatelný zdroj pravdy.

### Mantinely vynucujte pravidly jako kódem

Organizační pravidla, jako povolené regiony, povinné šifrování, požadované štítky a zakázané veřejné vystavení, vyjadřujte jako strojově kontrolovatelné politiky pomocí nástroje jako Open Policy Agent (OPA) nebo platformně nativního politického enginu jako Sentinel. Tyto kontroly spouštějte v pipeline před zřízením, aby porušení byla automaticky blokována. Pravidla jako kód mění záměr bezpečnostního týmu ve vykonatelnou, jednotně uplatňovanou kontrolu a škálují na tisíce změn způsobem, jaký ruční revize nikdy nedokáže.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody | Nejlépe sedí |
|---|---|---|---|
| Deklarativní IaC (Terraform/Pulumi) | Reprodukovatelné, revidovatelné, drift odhalitelný | Křivka učení; složitost správy stavu | Téměř všechny týmy ve velkém |
| Imperativní skripty | Známé; flexibilní na jednorázovky | Nejsou idempotentní; těžko auditovat a opakovat | Úzké přechodné případy |
| Neměnné + zlaté obrazy | Žádný drift; triviální rollback | Režie pipeline sestavování obrazů | Flotily vyžadující konzistenci |
| Měnitelná správa konfigurace | Jemné průběžné řízení | Riziko driftu; pomalejší konvergence | Starší nebo dlouhožijící hostitelé |
| GitOps (založený na stahování) | Silná auditní stopa; samoopravnost | Vyžaduje agenta v klastru a disciplínu v Gitu | Kubernetes a cloud-native |
| Pravidla jako kód | Automatické jednotné mantinely | Úsilí psát politiky předem | Regulovaná prostředí |

Hlavním napětím je flexibilita proti kontrole. Ruční a imperativní přístupy působí u jediné změny rychleji, ale hromadí skrytou nekonzistenci, která v měřítku ochromuje. Deklarativní, neměnná, politikami řízená infrastruktura žádá větší počáteční investici a skutečný kulturní posun, protože inženýři musejí přestat dělat rychlé změny v konzoli, ale tu investici mnohonásobně splatí spolehlivostí, auditovatelností a schopností postavit cokoli znovu na požádání.

## Otázky k diskusi s týmem

1. **Kdo vlastní sdílenou knihovnu modulů a jak se zlepšení modulu dostane do každého týmu, který ho používá?** Moduly se vyplatí jen tehdy, když se opravy a zpevněné výchozí hodnoty šíří, a to vyžaduje jasné vlastnictví a skutečné verzování, ne složku, z níž všichni kopírují. Rozhodněte, kdo udržuje moduly vyhovující sítě a zpevněné databáze, jak je verzujete (sémantické verzování s přehledem změn) a jak týmy stahují aktualizace bez poplachu. V měřítku je to rozdíl mezi opravou chybné konfigurace jednou a jejím honěním po tisíci ručně upravených zdrojích. Přineste doklady: kolik různých kopií téhož vzoru dnes existuje, jak dlouho trvá, než bezpečnostní oprava dorazí do všech prostředí, a zda týmy verze modulů fixují, nebo je nechávají volné. Nedorazí-li kritická záplata do celé krajiny během dnů, je vaše modularita jen kosmetická.

2. **Jaký je váš rytmus detekce driftu a co se skutečně stane, když se drift najde?** Drift je tiché odchylování živého prostředí od deklarovaného stavu, obvykle z nouzové změny v konzoli, a jeho tolerování mění váš kód ve fikci. Rozhodněte, jak často porovnáváte skutečný stav s deklarovaným (noční běh je rozumný výchozí), a hlavně rozhodněte o reakci: slaďte aktualizací kódu a novým uplatněním, nikdy ne ponecháním ruční změny. V regulovaných prostředích je to kontrolní požadavek, protože auditoři potřebují, aby deklarovaný stav neustále odpovídal realitě. Přineste současná čísla: kolik zdrojů driftuje týdně, jak dlouho zůstávají odchýlené a zda za jejich uzavření někdo odpovídá. Každý drift berte jako vadu s vlastníkem, jinak záruka zdroje pravdy eroduje, až kódu nikdo nevěří.

3. **Přešli jste na GitOps a slaďování založené na stahování, nebo externí systém stále drží trvalé přihlašovací údaje ke změně produkce?** V modelu stahování agent uvnitř cílového prostředí neustále slaďuje živý systém s Gitem, což odstraňuje potřebu, aby jakýkoli vnější systém měl oprávnění k zápisu, a znovu prosazuje žádaný stav, takže drift se sám opraví. To je silná bezpečnostní a auditní pozice, protože každá změna je commit a žádný operátor nepotřebuje trvalé produkční přihlašovací údaje. Cena je skutečná: agent v klastru k provozu a přísná disciplína v Gitu, proto ji zvažte proti současné automatizaci založené na tlačení. Přineste seznam, kdo a co dnes může produkci přímo měnit a jakou auditní stopu tyto změny nechávají. U Kubernetes a vysoce zajištěných enkláv se tento posun obvykle vyplatí; u hrstky statických zdrojů může být přehnaný.

4. **Jak je stav vaší infrastruktury uložený, zamčený a přístupově řízený a co se stane v den, kdy se poškodí nebo ztratí?** Stav je mapa mezi kódem a skutečnými zdroji, takže ztracený nebo poškozený stavový soubor může nechat nástroj slepý ke zdrojům, které vytvořil, a někoho svést k destruktivnímu novému uplatnění. U velkého týmu se riziko násobí, protože mnoho inženýrů uplatňujících proti sdílenému stavu potřebuje vzdálené, šifrované, zamykané úložiště, aby se souběžné běhy navzájem nepřepisovaly. Zvažte pohodlí jednoho velkého stavu proti dosahu škody, který vytváří, a zvažte rozdělení stavu po prostředích nebo doménách, aby jediná chyba nestrhla všechno. Přineste fakta: kde dnes stav žije, zda se vynucuje zamykání, kdo ho může číst (může obsahovat tajemství) a zda jste obnovu vůbec někdy nacvičili. V podnikovém a státním prostředí berte stavové úložiště jako citlivé, přístupově řízené aktivum s vlastní zálohou, auditním logem a runbookem obnovy, protože jeho ztrátou ztrácíte záznam o tom, co existuje.

5. **Když skutečná nouze vyžaduje ruční změnu, jaká je schválená nouzová cesta (break-glass) a jak se ta změna vrátí do kódu?** Každá vyzrálá praxe IaC jednou narazí na incident ve tři ráno, kde čekání na pipeline není přijatelné, a poctivou otázkou není, zda k ručním změnám někdy dojde, ale jak je ohraničíte. Rozhodněte předem, kdo smí pipeline obejít, na co smí sáhnout, jak se akce zaznamenává a do kdy musí být změna sladěna do kódu nebo vrácena. Bez této dohody se nouzová výjimka potichu stane každodenním zvykem a ClickOps se vrátí zadními vrátky. Přineste doklady: kolik změn mimo proces proběhlo minulé čtvrtletí, jak dlouho každá zůstala nesladěná a zda ji detekce driftu skutečně zachytila. U regulovaných a veřejných orgánů je zdokumentovaný postup break-glass s automatickým záznamem často kontrolním požadavkem, protože auditoři očekávají, že nouze jsou možné a že každá zanechá stopu a vrátí systém do deklarovaného stavu.

6. **Kolik z vaší bezpečnostní a souladové základny je vyjádřeno politikou, která špatnou změnu automaticky blokuje, oproti pravidlům v dokumentu spoléhajícím, že si je někdo pamatuje?** Mantinely psané prózou ve wiki se porušují běžně, protože závisejí na tom, že je každý inženýr přečte a uplatní pod tlakem termínu, zatímco tatáž pravidla vyjádřená jako kód odmítnou nevyhovující změnu dřív, než se vůbec zřídí. Pro velkou organizaci je to jediný způsob, jak záměr bezpečnostního týmu škáluje na tisíce změn, aniž by se stal úzkým hrdlem revizí. Zvažte počáteční náklady psaní a údržby politik proti opakovaným nákladům ruční revize a nápravy po události a rozhodněte, které kontroly (šifrování, schválené regiony, povinné štítky, žádné veřejné vystavení) jsou natolik nesmlouvavé, že se vynucují jako tvrdé brány. Přineste seznam současných základních pravidel a označte, která jsou automatizovaná a která jen doporučující, a jak často se v praxi porušují. V podnikovém a státním kontextu mění automatizovaná politika audit z týdnů ručního sběru dokladů v dotaz na vynucované kontroly a mění soulad z odhalování v prevenci.

## Pohled podle sektoru

**Startup.** Vyhrává rychlost, proto dejte celý zásobník do jednoho deklarativního repozitáře (Terraform je běžná výchozí volba), stav držte ve spravovaném šifrovaném úložišti a každou změnu veďte přes pull request, i ve tříčlenném týmu. Těžký platformový aparát vynechte: žádný centrální tým modulů, zatím žádný politický engine, jen správa verzí a disciplína nikdy neklikat v konzoli. To samo vám dá reprodukovatelná prostředí, která můžete zbourat pro úsporu a postavit znovu na další demo.

**Malá firma.** Bez specialisty na platformu se opřete o spravované služby a jakékoli IaC, které už váš cloudový poskytovatel nebo dodavatel podporuje, místo stavby zakázkových nástrojů, které neudržíte. Upřednostněte nákup hostované platformy, jejíž rozumné výchozí hodnoty (šifrování, zálohy, záplaty) jsou vyřízené za vás, před stavbou pipeline zlatých obrazů, kterou nemá kdo provozovat. Cíl rámujte úzce: dostaňte hrst kritických zdrojů do kódu, abyste je mohli po selhání nebo odchodu kontraktora postavit znovu.

**Podnik.** Jádrovým problémem je konzistence napříč mnoha týmy, účty a regiony, proto investujte do verzované sdílené knihovny modulů, vzdáleného zamykaného stavu a pravidel jako kódu vynucovaných v pipeline. Centrální platformový tým zveřejňuje zpevněné moduly a mantinely, produktové týmy se v nich obsluhují samy a detekce driftu běží nepřetržitě, takže tisíce zdrojů zůstávají ve známém stavu. Rozpočtujte průběžné náklady údržby modulů a politik, protože jejich hodnota pochází z toho, že se oprava nebo zpevněná výchozí hodnota šíří všude najednou.

**Státní správa.** Pravidla zadávání zakázek, akreditace a veřejná odpovědnost vás tlačí k neměnné infrastruktuře, podepsaným commitům a slaďování GitOps uvnitř akreditované enklávy, takže žádný operátor nedrží trvalé přihlašovací údaje ke změně produkce. Požadovanou bezpečnostní základnu zakódujte do zlatých obrazů a pravidel jako kódu a historii commitů nechte sloužit jako doklad odolný proti manipulaci a neustále dostupný. Volte otevřené přenositelné nástroje před proprietárními formáty, které vás uvězní, a postup break-glass a jeho záznam udělejte výslovné, aby nouzové změny stále splňovaly požadavky řízení konfigurace.

## Příklady

**Startup.** Pětičlenný startup definuje celé nastavení AWS, tedy VPC, databázi a kontejnerovou službu, v jediném repozitáři Terraformu se stavem drženým v šifrovaném úložišti S3 a zamykáním přes DynamoDB. Každá změna jde přes pull request, takže i sólový inženýr v pohotovosti vidí přesně, co se změní, než spustí apply. Když potřebují čerstvé stagingové prostředí na velké demo, zkopírují malý modul, postaví ho za minuty a stejně rychle zbourají, aby účet za cloud zůstal nízký.

**Podnik.** Nadnárodní maloobchodník spravuje infrastrukturu napříč několika cloudovými účty a regiony. Centrální platformový tým zveřejňuje verzované moduly Terraformu pro vyhovující sítě, databáze a kostry služeb a vynucuje politiky OPA, které odmítnou jakýkoli zdroj bez šifrování nebo štítků pro rozúčtování. Produktové týmy si prostředí zřizují samoobslužně, ale každá změna protéká pipeline, kde se politika automaticky zkontroluje. Detekce driftu běží každou noc a otevírá tikety na jakoukoli ruční změnu, takže tisíce zdrojů zůstávají neustále ve známém vyhovujícím stavu.

**Státní správa.** Obranný úřad provozující vysoce zajištěné prostředí staví zpevněné zlaté obrazy se zabudovanou požadovanou bezpečnostní základnou a nasazuje z nich jen neměnné instance. Veškerá infrastruktura je deklarovaná v Gitu a slaďuje ji agent GitOps uvnitř akreditované enklávy, takže žádný operátor nedrží trvalé přihlašovací údaje k přímé změně produkce. Každá změna je podepsaný commit. To dává auditorům úplnou historii odolnou proti manipulaci a splňuje požadavky na nepřetržité monitorování a řízení konfigurace bez ručního sběru dokladů.

## Obchodní zdůvodnění: motivace, ROI a TCO

ROI IaC pochází z rychlosti, spolehlivosti a snížení rizika. Prostředí, která dřív trvala týdny ručního zřizování přes tikety, lze vytvořit za minuty, což uvolňuje inženýry a urychluje projekty. Reprodukovatelnost drasticky zkracuje dobu obnovy po selhání, protože jakékoli prostředí lze postavit z kódu. Automatizované vynucování politik snižuje četnost i cenu bezpečnostních incidentů a auditních zjištění, které u regulovaných organizací mohou být značné.

Na straně TCO náklady přijetí zahrnují nástroje, školení, stavbu knihovny modulů a politik a disciplínu přestat dělat ruční změny. Cena nepřijetí je strmější a v čase se skládá: unikátní infrastruktura, kterou nikdo neumí postavit znovu, pomalé a chybové zřizování, bezpečnostní chybné konfigurace vedoucí k únikům a audity pohlcující týdny ruční práce. Vedení IaC rámujte jako proměnu infrastruktury z neřízeného závazku v řízené reprodukovatelné aktivum a jako mechanismus, který dělá bezpečnost a soulad automatickými, ne jen přáním.

## Antivzory a úskalí

- **ClickOps v produkci.** Ruční změny v konzoli zaručují drift a ničí reprodukovatelnost.
- **Tajemství v kódu.** Natvrdo zapsané přihlašovací údaje v definičních souborech je vyzradí do historie verzí i stavu.
- **Monolitické nemodulární definice.** Jedna obrovská konfigurace, kterou se nikdo neodváží měnit, je stejně křehká jako ruční nastavení, které nahradila.
- **Neřízený stav.** Místní nebo nezamčené stavové soubory vedou k poškození a ztrátě infrastruktury.
- **Tolerovaný drift.** Ponechání ručních změn nahlodává záruku zdroje pravdy, až je kód fikcí.
- **Politika jako dokumentace.** Pravidla žijící ve wiki místo automatické kontroly se běžně porušují.
- **Bujení kopírováním.** Duplikování konfigurace mezi týmy znamená, že opravy a zlepšení se nikdy nerozšíří.

## Model zralosti

**Úroveň 1: Zahájení.** Infrastruktura se zřizuje ručně přes konzoli a ad hoc skripty. Prostředí jsou nekonzistentní, nezdokumentovaná a nelze je spolehlivě reprodukovat a obnova po selhání je pomalá a nejistá.

**Úroveň 2: Rozvoj.** Část infrastruktury je kodifikovaná, ale praxe se liší mezi týmy. Správa stavu je nekonzistentní, drift je běžný, tajemství občas uniknou do definic a politika se vynucuje, pokud vůbec, ruční revizí.

**Úroveň 3: Standardizace.** Deklarativní IaC je zdokumentovaným standardem v celé organizaci, postavená ze sdílených verzovaných modulů se spravovaným vzdáleným zamykaným stavem. Pravidla jako kód vynucují mantinely v pipeline, tajemství se odkazují ze specializovaného správce a detekce driftu běží v pravidelném rytmu.

**Úroveň 4: Řízení.** Praxe se měří proti základním hodnotám. Sledujete míru driftu a střední dobu do sladění, přijímání verzí modulů napříč týmy, porušení politik zablokovaná oproti proklouzlým, dobu zřízení a podíl zdrojů skutečně pod kódem. Tyto metriky podmiňují změny a řídí, kam investujete, takže rozhodnutí spočívají na důkazech, ne na historkách.

**Úroveň 5: Orchestrace.** Infrastruktura je neměnná a řízená GitOps, samoopravná vůči driftu, s automaticky vznikajícími doklady o souladu. Knihovna modulů a politik se průběžně zlepšuje ze skutečného používání a incidentů a infrastrukturní praxe je integrovaná s bezpečností, náklady a plánováním dodávek, takže se celá krajina přizpůsobuje, jak se posouvají požadavky.

## Náměty k diskusi

- Kde má vést hranice mezi centrálně řízenými moduly a autonomií týmů definovat vlastní infrastrukturu?
- Jak zvládáte skutečnou nouzovou změnu, která musí obejít pipeline, aniž byste znormalizovali ClickOps?
- Jaká je správná strategie správy a zabezpečení stavu napříč mnoha účty a týmy?
- Kdy je měnitelná správa konfigurace stále oprávněná oproti plně neměnné infrastruktuře?
- Jak udržovat knihovnu pravidel jako kódu v souladu s vyvíjejícími se bezpečnostními a regulačními požadavky?
- Jak vypadá realistická cesta migrace starší infrastruktury předcházející IaC?

## Hlavní poznatky

- Infrastrukturu definujte deklarativně, verzujte ji a berte jako revidovatelný reprodukovatelný kód.
- Stavějte z malých verzovaných modulů, abyste šířili dobré výchozí hodnoty a odstranili duplicitu.
- Upřednostňujte neměnnou infrastrukturu a zlaté obrazy, abyste zrušili drift a zjednodušili rollback.
- Stav spravujte záměrně a tajemství nedávejte do definic.
- Přijměte GitOps pro silnou auditní stopu a samoopravné slaďování.
- Mantinely vynucujte pravidly jako kódem, aby se soulad zajistil prevencí, ne auditem po události.

## Reference a další četba

- Kief Morris, *Infrastructure as Code: Dynamic Systems for the Cloud Age*.
- Yevgeniy Brikman, *Terraform: Up & Running*.
- Betsy Beyer, Chris Jones, Jennifer Petoff, and Niall Richard Murphy (eds.), *Site Reliability Engineering*.
- Gene Kim, Jez Humble, Patrick Debois, and John Willis, *The DevOps Handbook*.
- Weaveworks, "GitOps" foundational writings (Alexis Richardson et al.).
- Open Policy Agent documentation and the Rego policy language.
- NIST Special Publication 800-53, security and privacy controls (configuration management family).
