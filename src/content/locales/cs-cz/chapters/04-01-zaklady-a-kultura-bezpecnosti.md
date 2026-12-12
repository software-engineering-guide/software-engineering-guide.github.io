# 4.1 Základy a kultura bezpečnosti

## Přehled a motivace

Bezpečnost není funkce, kterou přišroubujete na konci, a není to práce jediného specializovaného týmu stojícího stranou od inženýrství. Ve velké organizaci je bezpečnost vlastností toho, jak je celý systém navržen, postaven, provozován a řízen. Když tisíce inženýrů dodávají kód do stovek služeb, o rozsahu škody incidentu rozhoduje nejslabší článek. Jediné špatně nakonfigurované úložiště, nezáplatovaná závislost nebo služební účet s přílišnými oprávněními mohou vystavit miliony záznamů. Základy a kultura jsou tím, co tomu ve velkém měřítku brání.

Pro podniky jsou sázky finanční a reputační: náklady průniků, regulační pokuty, ztracení zákazníci a snížené ocenění. Pro stát sahají k národní bezpečnosti, veřejné důvěře a kontinuitě základních služeb. Obě prostředí sdílejí tvrdou pravdu: bezpečnost nelze vynutit jen kontrolami a branami. Musí si ji zvnitřnit lidé, kteří práci vykonávají. Kultura, kde inženýři rozumějí hrozbám, cítí vlastnictví a jsou odměňováni za to, že upozorňují na obavy, přináší mnohem lepší výsledky než ta, která se opírá o přepracovaný bezpečnostní tým hrající brankáře.

Tato kapitola vykládá mentální modely a kulturní praktiky, na nichž stojí každá další bezpečnostní kapitola této příručky. Zabývá se tím, jak udělat z bezpečnosti práci každého, [modelováním hrozeb](https://en.wikipedia.org/wiki/Threat_model), bezpečným životním cyklem vývoje, základními architektonickými zásadami jako [obrana do hloubky](https://en.wikipedia.org/wiki/Defense_in_depth_(computing)) a [nulová důvěra](https://en.wikipedia.org/wiki/Zero_trust_security_model) a tím, jak prioritizovat bezpečnostní práci podle skutečného rizika, ne podle strachu nebo módy.

*Viz také:* kapitola 4.2 (aplikační bezpečnost), kapitola 4.3 (bezpečnost infrastruktury a cloudu), kapitola 4.4 (bezpečnostní provoz) a kapitola 4.6 (soulad a správa) na těchto základech staví.

## Klíčové zásady

- **Bezpečnost je práce každého.** Každý inženýr, produktový manažer i provozovatel vlastní bezpečnost toho, co staví. Bezpečnostní tým umožňuje, radí a audituje; sám práci neudělá a udělat nemůže.
- **Předpokládejte průnik.** Navrhujte, jako by útočníci už byli uvnitř. Minimalizujte, kam dosáhne kompromitovaná komponenta.
- **Obrana do hloubky.** Žádná jediná kontrola nestačí. Vrstvěte nezávislé kontroly, aby selhání jedné neznamenalo selhání všech.
- **[Nejmenší oprávnění](https://en.wikipedia.org/wiki/Principle_of_least_privilege).** Udělujte minimální potřebný přístup, na minimální dobu, a automaticky ho odebírejte, když už není potřeba.
- **Posun doleva (shift left).** Nalézejte a opravujte problémy co nejdřív, když je náprava nejlevnější.
- **Prioritizace podle rizika.** Úsilí vynakládejte tam, kde je kombinace pravděpodobnosti a dopadu nejvyšší, vedeni triádou CIA (důvěrnost, integrita a dostupnost), ne tím, co tento týden bylo ve zprávách.
- **Učení bez obviňování.** S bezpečnostními incidenty a téměř-nehodami zacházejte jako s příležitostmi k učení, ne k trestání.

## Doporučení

### Zaveďte program bezpečnostních ambasadorů

Do každého inženýrského týmu začleňte určeného bezpečnostního ambasadora (security champion). Ambasadoři nejsou bezpečnostní specialisté na plný úvazek. Jsou to inženýři s dodatečným školením a přímou linkou na centrální bezpečnostní tým. Revidují návrhy, třídí nálezy, odpovídají na otázky kolegů a vnášejí bezpečnostní kontext do plánování. Tak se bezpečnostní odbornost šíří organizací bez najímání specialisty do každého týmu a buduje důvěru, protože rada přichází od kolegy, který kódovou bázi skutečně zná.

Dejte ambasadorům skutečnou podporu: pravidelné fórum ke sdílení, co se naučili, rozpočet na školení a konference, uznání v hodnocení výkonu a čas vyčleněný z jejich dodávacích závazků. Program ambasadorů existující jen na papíře nic nepřinese.

### Modelování hrozeb provozujte rutinně

Modelování hrozeb je ukázněný zvyk ptát se „co by se mohlo pokazit?“ dřív, než stavíte. Dělejte ho u nových služeb, velkých funkcí a jakékoli změny hranic důvěry. Držte ho dost lehké, aby se skutečně dělalo často.

- **[STRIDE](https://en.wikipedia.org/wiki/STRIDE_model)** je praktický kontrolní seznam namapovaný na bezpečnostní vlastnosti: falšování identity (spoofing; autentizace), neoprávněná úprava (tampering; integrita), popírání (repudiation; nepopiratelnost), prozrazení informací (důvěrnost), odepření služby (dostupnost) a eskalace oprávnění (autorizace). Projděte každý datový tok a ptejte se, jak se každá kategorie uplatní.
- **PASTA** (Process for Attack Simulation and Threat Analysis) je těžší, na riziko zaměřená sedmistupňová metoda, která váže technické hrozby na obchodní dopad; použijte ji u systémů vysoké hodnoty.
- **[Stromy útoků](https://en.wikipedia.org/wiki/Attack_tree)** rozkládají cíl („ukrást data zákazníků“) na rozvětvené kroky, které by útočník udělal, a pomáhají cesty najít a prořezat.

Modely hrozeb udržujte jako živé dokumenty vedle kódu a vracejte se k nim, kdykoli se mění architektura.

### Vybudujte bezpečný životní cyklus vývoje softwaru

Vetkněte bezpečnost do každé fáze, místo abyste ji brali jako závěrečnou bránu:

- **Požadavky:** zachycujte bezpečnostní požadavky a požadavky na soukromí vedle funkčních.
- **Návrh:** modelujte hrozby a revidujte hranice důvěry.
- **Implementace:** vynucujte standardy bezpečného programování, revize kódu a kontrolu tajemství před commitem.
- **Testování:** spouštějte v pipeline [SAST](https://en.wikipedia.org/wiki/Static_application_security_testing) (statické testování bezpečnosti aplikací), [DAST](https://en.wikipedia.org/wiki/Dynamic_application_security_testing) (dynamické testování bezpečnosti aplikací) a kontrolu závislostí (viz kapitola 4.4).
- **Vydání:** ověřujte původ, podepisujte artefakty a kontrolujte konfiguraci.
- **Provoz:** monitorujte, záplatujte a reagujte.

Smyslem posunu doleva není nahrnout veškerou práci dřív a zahltit inženýry. Jde o zachycení druhů vad, jejichž brzká oprava je mnohem levnější.

### Přijměte zásady architektury nulové důvěry

Tradiční perimetrová bezpečnost předpokládá, že všechno uvnitř sítě je důvěryhodné. Tento předpoklad padá v okamžiku, kdy útočník získá oporu. Nulová důvěra nahrazuje implicitní důvěru v síť výslovným, průběžným ověřováním: každý požadavek autentizujte a autorizujte podle identity, stavu zařízení a kontextu, bez ohledu na to, odkud v síti přichází. Kombinujte silnou identitu, autorizaci s nejmenším oprávněním, mikrosegmentaci a [šifrování](https://en.wikipedia.org/wiki/Encryption) všude. Nulová důvěra je cesta, ne produkt, proto k ní postupujte po krocích.

### Prioritizujte podle rizika pomocí triády CIA

Každé aktivum a kontrolu rámujte kolem **důvěrnosti**, **integrity** a **dostupnosti**. Ne všechna data potřebují stejnou ochranu: veřejná marketingová stránka a databáze zdravotních záznamů mají divoce odlišné potřeby důvěrnosti. Klasifikujte svá aktiva, odhadněte pravděpodobnost a dopad kompromitace a vzácné bezpečnostní úsilí namiřte na kombinace s nejvyšším rizikem. Rozhodnutí o rizicích zapisujte, aby je ostatní mohli později přezkoumat a obhájit.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Veškerou bezpečnost vlastní centrální tým | Hluboká odbornost, konzistentní standardy | Úzké hrdlo, inženýři se odpojí, neškáluje |
| Distribuovaná bezpečnost (ambasadoři) | Škáluje, buduje vlastnictví, rychlejší zpětná vazba | Vyžaduje investici, nerovné dovednosti, potřebuje koordinaci |
| Těžké modelování hrozeb předem pro všechno | Důkladné, zachytí chyby v návrhu | Zpomaluje dodávky, může se stát zaškrtáváním políček |
| Lehké modelování hrozeb zaměřené na riziko | Rychlé, soustředěné na to, na čem záleží | Může minout hrozby v „nízkorizikových“ systémech |
| Přísné brány blokující vydání | Vynucuje soulad | Tření, motivuje k obcházení |

Ústředním napětím je rychlost versus jistota. Nakloníte-li se příliš k branám a centrální kontrole, vytvoříte tření, které inženýři obcházejí, a zrodí se stínové IT a zášť. Nakloníte-li se příliš k autonomii bez podpory, získáte nekonzistentní, neauditovanou bezpečnost. Udržitelnou odpovědí je silná kultura s umožňujícími ochrannými zábradlími: automatizovanými, kde to jde, lidskými tam, kde je potřeba úsudek, a vždy vysvětlenými, ne prostě vnucenými.

## Otázky k diskusi s týmem

1. **Které z vašich systémů si zaslouží těžké modelování hrozeb a kdo rozhoduje o úrovni?** Ve velkém souboru systémů nemůžete na každé službě provést sedmistupňovou analýzu PASTA, proto potřebujete výslovné pravidlo, kdy stačí třicetiminutový průchod STRIDE a kdy si systém vysoké hodnoty zaslouží hluboké modelování řízené obchodním dopadem. Rozhodnutí ukotvěte v klasifikaci CIA: systémy držící regulované záznamy, platební toky nebo autentizační logiku jsou nahoře a veřejná marketingová stránka ne. U podnikové a státní práce vás auditor požádá obhájit, proč byl daný systém modelován právě takto, proto kritéria úrovní zapište a jmenujte vlastníka, který je uplatňuje. Na jednání přineste současnou klasifikaci aktiv a seznam služeb bez modelu hrozeb, protože mezera mezi nimi je vaše skutečné riziko. Pokud se na laťce nedokážete shodnout, skončíte tak, že budete modelovat všechno lehce, nebo nic do hloubky, a obojí vás zradí.

2. **Když se bezpečnostní ambasador srazí s termínem dodávky, kdo skutečně může zastavit vydání?** Program ambasadorů mění výsledky, jen když má ambasador skutečnou pravomoc, ne jen školení navíc a dobré úmysly. Předem rozhodněte, zda ambasador může zablokovat vydání, zda eskaluje na centrální tým AppSec a jaká závažnost nálezu ospravedlňuje zastavení dodávky versus jeho sledování. Nejvíc to záleží pod tlakem, když chce produktový manažer týden před spuštěním prominout chybu v návrhu, což je přesně chvíle, kdy je neřešené chyby nejdražší opravit. Přineste nedávný příklad, kdy se bezpečnostní obava setkala s termínem, a dohledejte, kdo rozhodl a jak, protože tento příběh odhalí vaši skutečnou eskalační cestu. Je-li poctivou odpovědí, že dodávka vyhrává vždy, jsou vaši ambasadoři dekorací a měli byste napravit motivaci dřív, než jich přidáte.

3. **Co „předpokládejte průnik“ konkrétně změní na vaší příští revizi návrhu?** Se zásadou se snadno souhlasí a těžko se uvádí do praxe, proto ji připněte ke konkrétním závazkům: které hranice důvěry zpřísníte, kam přidáte mikrosegmentaci a jak zmenšíte to, kam dosáhne jediný kompromitovaný služební účet. Pro velký tým je výnosem zmenšení plochy dopadu, takže útočník, který přistane v jedné službě, se nemůže přesunout k datovému úložišti za ní. V podnikovém a státním prostředí to také utváří rozhodnutí o nejmenším oprávnění a krátkodobých přihlašovacích údajích, která se do návrhu zabudují levně a dodatečně bolestivě. Přineste jeden skutečný diagram služby a zeptejte se, co útočník udělá poté, co ovládne webovou vrstvu, a pak se zavažte ke dvěma změnám zadržení v tomto čtvrtletí. Vágní souhlas, že k průnikům dochází, nemá cenu, dokud neposune oprávnění, síťové pravidlo nebo životnost přihlašovacího údaje.

4. **Jak zjistíte, že se bezpečnostní kultura skutečně zlepšuje, a kterou metriku byste obhájili před představenstvem?** Míry absolvování školení a počty tiketů se snadno sbírají a jsou téměř k ničemu, protože měří aktivitu, ne snížení rizika, a velká organizace se v nich topí. Vyberte metriky výsledků, na které byste skutečně vsadili rozpočet: střední dobu nápravy nálezů vysoké závažnosti, podíl služeb s aktuálním modelem hrozeb, zlomek incidentů zachycených před produkcí a četnost samostatně hlášených téměř-nehod, která by měla s rostoucí důvěrou stoupat, ne klesat. Protiúvahou je, že každou dobrou metriku lze zmanipulovat, proto každou spárujte s protimetrikou a revidujte trend místo okamžitého snímku. Přineste současný dashboard a zeptejte se, která čísla by se změnila, kdyby se bezpečnost skutečně zhoršila; ta, která ne, jsou dekorace. V podnikovém a státním prostředí si regulátor nebo auditní výbor vyžádá důkaz, že kontroly fungují, proto volte metriky, které obhájíte pod dohledem, ne ty, které jen vypadají zeleně.

5. **Co se skutečně stane, až příště inženýr nahlásí chybu, a je váš proces bez obviňování v praxi, nebo jen na slidu?** Učení bez obviňování je zásada nejčastěji vyznávaná a nejméně žitá, protože první vážný incident otestuje, zda to vedení myslí vážně. Předem rozhodněte, jak oddělíte odpovědnost za opravu problému od trestu za jeho způsobení a kdo vede poincidentní revizi, aby byla o rozbitých systémech, ne o jmenovaných jednotlivcích. Napětí je skutečné: zainteresované strany chtějí, aby někdo nesl odpovědnost, ale potrestání ohlašovatele zaručí, že příští chyba zůstane skrytá, dokud se nestane průnikem. Přineste poslední dvě revize incidentů a zkontrolujte, zda obvinily osobu, nebo kontrolu, a zda se inženýrovi, který spustil poplach, poděkovalo, nebo tiše odsunut. U státu a regulovaných podniků povinnost hlásit průniky sázky dál zvyšuje, protože kultura, která skrývá chyby, také zmešká termíny hlášení nesoucí právní sankce.

6. **Kdo vlastní tření nástrojů posunu doleva a kupujete je, stavíte je, nebo se v nich topíte?** Automatizovaná statická a dynamická analýza, kontrola závislostí a kontrola tajemství jsou páteří bezpečného životního cyklu vývoje, ale pipeline, která zaplavuje inženýry falešnými poplachy, je naučí bezpečnostní výstupy ignorovat, což je horší než žádné skenování. Rozhodněte, kdo nástroje ladí, kdo třídí nálezy a zda koupíte integrovanou platformu, nebo poskládáte open-source skenery, které pak musíte sami udržovat. Soupeřícími úvahami je pokrytí versus šum a kontrola versus náklady: levný skener, který volá na vlka, spálí důvěru, kterou program ambasadorů budoval roky. Přineste současnou míru falešných poplachů, střední čas, jaký inženýři čekají na blokující kontrolu, a seznam týmů, které bránu potichu vypnuly. Ve velkých podnicích a státní správě přidejte úhel zadávání zakázek a rozrůstání nástrojů, protože deset týmů, z nichž každý koupí vlastní skener, vytvoří nekonzistentní pokrytí, které žádný auditor nesrovná.

## Pohled podle sektoru

**Startup.** Bez bezpečnostního týmu a s malou rezervou je kultura jediná kontrola, kterou si můžete dovolit. Udělejte ze třicetiminutového modelování hrozeb u tabule zvyk před každou funkcí, která se dotýká autentizace nebo plateb, zapněte všude nejmenší oprávnění a MFA, protože nic nestojí, a udržujte kanál bez obviňování, kde může kdokoli upozornit na obavu. Těžké procesy a nástroje vynechte; zakládající inženýři je neudrží a disciplína, kterou nyní budujete, je to, co vám později umožní získat důvěru podnikových kupujících.

**Malá firma.** Nemáte dedikovaného bezpečnostního specialistu a máte napjatý rozpočet, proto se opřete o bezpečné výchozí hodnoty v nástrojích, které už kupujete, místo stavby vlastní pipeline. Upřednostňujte spravované platformy, které za vás vynucují MFA, záplatování a nejmenší oprávnění, a s bezpečností zacházejte jako s otázkou hygieny dat: vězte, jaká citlivá data držíte a kdo k nim dosáhne. Když musíte volit mezi postavit a koupit, kupte, protože spravovaná kontrola, kterou udržujete aktuální, poráží zakázkovou, kterou necháte zetlet.

**Podnik.** V měřítku stovek služeb a tisíců inženýrů je výzvou konzistence a správa napříč mnoha týmy. Provozujte program bezpečnostních ambasadorů, standardizujte úrovně modelování hrozeb vázané na klasifikaci CIA a poskytujte šablony vyšlapané cesty a automatizované kontroly v pipeline, aby každý tým zdědil dobré výchozí hodnoty. Sledujte metriky nápravy a pokrytí proti základním hodnotám a veďte auditní stopu ukazující, proč byl každý systém modelován a kontrolován právě takto.

**Státní správa.** Pravidla zadávání zakázek, povinnosti transparentnosti a veřejná odpovědnost utvářejí každou volbu. Zásady nulové důvěry a krátkodobé přihlašovací údaje často nařizuje politika exekutivy a musíte umět ukázat auditorovi zdokumentované zdůvodnění podle rizika, kam šel rozpočet na zpevnění. Nejprve upřednostněte systémy držící nejcitlivější záznamy občanů, ochranná opatření zveřejněte tam, kde má veřejnost právo vědět, a vyžadujte po dodavatelích sdělování omezení místo přijímání neprůhledných černých skříněk.

## Příklady

**Startup.** Desetičlenný startup nemá bezpečnostní tým ani rozpočet na něj, takže dva zakládající inženýři udělají z modelování hrozeb třicetiminutový zvyk u tabule před každou funkcí, která se dotýká autentizace nebo plateb, a ptají se, co se může pokazit a kdo by si to přál. Přijímají několik základních návyků, které nic nestojí: nejmenší oprávnění u každé cloudové role, MFA na každém účtu a kanál bez obviňování, kde může kdokoli upozornit na obavu beze strachu z obvinění. Když později získají investiční kolo a podnikoví kupující se ptají, jak řeší bezpečnost, tato raná kultura jim umožní odpovědět poctivě, místo aby ji narychlo vymýšleli.

**Podnik.** Globální banka s 6 000 inženýry provozuje program bezpečnostních ambasadorů s jedním vyškoleným ambasadorem v každém squadu. Ambasadoři navštěvují měsíční cech, absolvují čtvrtletní školení a vedou modelování hrozeb u každé nové služby pomocí STRIDE. Centrální tým AppSec udržuje šablony vyšlapané cesty a automatizované kontroly v pipeline. Za dva roky střední doba nápravy nálezů vysoké závažnosti klesla ze 45 dnů na 9 a modelování hrozeb ve fázi návrhu zachytilo chybu autorizace v platebním API dřív, než se dostala do produkce, a tím se předešlo pravděpodobnému ohlašovanému incidentu.

**Státní správa.** Národní daňový úřad modernizující starší systémy přijímá zásady nulové důvěry nařízené politikou exekutivy. Každé volání vnitřní služby se ověřuje krátkodobými přihlašovacími údaji a autorizuje na požadavek; síťové segmenty už nedávají důvěru. Úřad modeluje hrozby každé služby pro občany proti stromům útoků zakořeněným ve „vynést záznamy poplatníků“ a „upravit podání“. Prioritizace podle rizika sladěná s úrovněmi dopadu CIA soustřeďuje rozpočet na zpevnění nejprve na systémy držící nejcitlivější záznamy.

## Obchodní zdůvodnění: motivace, ROI a TCO

Náklady na budování bezpečnostní kultury jsou skutečné: čas ambasadorů, školení, nástroje a mírné brzdění kvůli modelování hrozeb a revizím. Ale tyto náklady jsou malé vedle nákladů toho, když to neděláte. Průměrný velký únik dat jde do milionů, jakmile započítáte vyšetřování, oznámení, nápravu, regulační pokuty, právní expozici a ztracené obchody. Státní průniky přidávají narušení poslání a erozi veřejné důvěry, kterou žádná faktura plně nezachytí.

Návratnost investice do bezpečnosti pochází ze tří míst: **odvrácené incidenty** (průnik, který nikdy nenastane), **nižší náklady nápravy** (vady opravené v návrhu stojí zlomek vad opravených v produkci) a **rychlejší dodávky** (vyšlapané cesty a automatizované kontroly umožňují týmům dodávat s jistotou místo čekání na ruční revizi). Při přesvědčování vedení rámujte bezpečnost jako řízení rizik s cenovkou, ne jako abstraktní dobro. Ukažte očekávanou ztrátu (pravděpodobnost krát dopad) hlavních rizik, náklady na jejich snížení a riziko, které ještě zbývá. Vedoucí financují snížení rizika, které mohou změřit.

## Antivzory a úskalí

- **Bezpečnostní divadlo.** Kontroly, které vypadají impozantně, ale nesnižují skutečné riziko, přijaté pro uspokojení auditu místo ochrany čehokoli.
- **Bezpečnostní tým jako brána na konci.** Objevení chyb v návrhu týden před spuštěním, kdy je nejdražší je opravit a nejpravděpodobnější je prominout.
- **Kultura obviňování.** Trestání inženýra, který nahlásí chybu, zaručí, že příští chyba zůstane skrytá.
- **Modelování hrozeb jako zaškrtávání.** Vyplňování šablony, kterou nikdo nečte, s dokumenty odtrženými od skutečné architektury.
- **Jedna velikost kontrol pro všechny.** Uplatnění téhož těžkého procesu na veřejný web i platební systém, což plýtvá úsilím a plodí zášť.
- **Prioritizace poháněná strachem.** Honba za zranitelností, o níž se právě mluví ve zprávách, místo za tím, co skutečně ohrožuje vaše aktiva.
- **Ambasadoři jen podle jména.** Jmenování ambasadorů bez času, školení a pravomoci.

## Model zralosti

**Úroveň 1: Zahájení.** Bezpečnost je reaktivní a centralizovaná. Revize se konají pozdě, pokud vůbec, a modelování hrozeb neprobíhá. Incidenty vyvolávají opravy ad hoc. Inženýři vidí bezpečnost jako problém někoho jiného a žádný sdílený standard neexistuje.

**Úroveň 2: Rozvoj.** Bezpečnostní tým existuje a stanoví standardy, ale praxe je mezi týmy nekonzistentní. Modelování hrozeb se koná u některých velkých projektů a u jiných vůbec. K dispozici je základní školení. Bezpečnost je stále vnímána jako brána a posun doleva je spíš přání než skutečnost.

**Úroveň 3: Standardizace.** V každém týmu jsou začleněni bezpečnostní ambasadoři. Modelování hrozeb je u nových služeb rutinou, rozvrstvené podle klasifikace CIA, a bezpečný životní cyklus vývoje je zdokumentovaný a vynucovaný v celé organizaci. Práci řídí prioritizace podle rizika, standardy bezpečného programování a kontroly v pipeline jsou výchozí vyšlapanou cestou a poincidentní revize bez obviňování jsou normou.

**Úroveň 4: Řízení.** Bezpečnostní výsledky se měří a řídí proti základním hodnotám. Organizace sleduje střední dobu nápravy nálezů vysoké závažnosti, pokrytí modely hrozeb, podíl incidentů zachycených před produkcí a četnost hlášení téměř-nehod, rozpadlé po týmech. Pravomoc ambasadorů zastavit vydání je definována a skutečně uplatňována. Rozhodnutí o rizicích se kvantifikují jako pravděpodobnost krát dopad, zaznamenávají a revidují v pevném rytmu, takže mezery v kontrolách vyplouvají jako data, ne jako překvapení.

**Úroveň 5: Orchestrace.** Bezpečnost je skutečně práce každého a je integrovaná s dodáváním, riziky a obchodním plánováním. Modelování hrozeb a bezpečný návrh jsou zvykem a lehké a zásady nulové důvěry jsou z velké části uskutečněny. Metriky pohánějí neustálé zlepšování, organizace se učí z téměř-nehod napříč týmy a kontroly se automaticky přizpůsobují, jak se mění obraz hrozeb i architektura.

## Náměty k diskusi

1. Jak měříte, zda se bezpečnostní kultura skutečně zlepšuje, nad rámec počítání absolvovaných školení?
2. Kde leží správná hranice mezi tím, co řeší bezpečnostní ambasadoři, a tím, co vlastní centrální tým?
3. Jak udržet modelování hrozeb hodnotné, aniž by se stalo byrokratickým zaškrtáváním?
4. Je plná architektura nulové důvěry pro váš starší soubor systémů realistická, a pokud ne, jaká je pragmatická podmnožina?
5. Jak by měla být bezpečnostní práce prioritizována vůči dodávání funkcí, když obojí soupeří o tytéž inženýry?
6. Jaké pobídky skutečně mění chování inženýrů směrem k vlastnictví bezpečnosti?

## Hlavní poznatky

- Bezpečnost je kulturní vlastností velkých organizací, ne úkolem delegovaným jednomu týmu.
- Bezpečnostní ambasadoři šíří odbornost a vlastnictví inženýrstvím.
- Modelování hrozeb (STRIDE, PASTA, stromy útoků) odhaluje chyby v návrhu brzy a levně.
- Bezpečný SDLC a přístup posunu doleva zachytí vady, když stojí nejméně.
- Obrana do hloubky, nejmenší oprávnění a nulová důvěra jsou základními architektonickými zásadami.
- Triáda CIA a prioritizace podle rizika směrují vzácné úsilí tam, kde na něm nejvíc záleží.
- Náklady na budování bezpečnostní kultury jsou mnohem menší než náklady průniků, kterým brání.

## Reference a další četba

- Adam Shostack, *Threat Modelling: Designing for Security*
- Ross Anderson, *Security Engineering: A Guide to Building Dependable Distributed Systems*
- Michael Howard and Steve Lipner, *The Security Development Lifecycle*
- Betsy Beyer et al. (Google), *Building Secure and Reliable Systems*
- National Institute of Standards and Technology, *SP 800-207: Zero Trust Architecture*
- National Institute of Standards and Technology, *Secure Software Development Framework (SSDF), SP 800-218*
- OWASP, *Threat Modelling* and *Security Champions* guidance
