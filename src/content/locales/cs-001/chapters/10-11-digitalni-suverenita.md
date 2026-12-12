# 10.11 Digitální suverenita

## Přehled a motivace

[Digitální suverenita](https://en.wikipedia.org/wiki/Digital_sovereignty) je míra, v jaké si organizace, národ nebo blok zachovávají smysluplnou kontrolu nad vlastními daty, softwarem a infrastrukturou. Znamená to kontrolu nad tím, kde data fyzicky leží, které zákony a vlády k nim mohou vynutit přístup a zda kritické systémy mohou dál fungovat, aniž by závisely na cizí mocnosti nebo jediném dodavateli. Má několik rozměrů: **[datovou suverenitu](https://en.wikipedia.org/wiki/Data_sovereignty)** (čí jurisdikce a zákony data řídí), **provozní suverenitu** (schopnost systémy provozovat a spravovat bez svolení nebo přítomnosti třetí strany), **softwarovou suverenitu** (přístup ke zdrojovému kódu a jeho vývoji a kontrolu nad ním) a **suverenitu dodavatelského řetězce** (svobodu od úzkých hrdel v hardwaru, službách a závislostech). Tato kapitola patří do části o řízení, protože suverenita je v zásadě rozhodnutí o strategii, nákupu a riziku (kapitoly 10.1–10.3) s hlubokými technickými důsledky.

Motivace se posunula od teoretické k naléhavé. [Cloud computing](https://en.wikipedia.org/wiki/Cloud_computing) soustředil velkou část světové infrastruktury do hrstky poskytovatelů, většinou pod jurisdikcí jediné země. Extrateritoriální zákony, jako je americký [CLOUD Act](https://en.wikipedia.org/wiki/CLOUD_Act) (který může poskytovatele donutit vydat data bez ohledu na to, kde jsou uložena), se střetávají s režimy, jako je evropské [GDPR](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation), a toto napětí vykrystalizovalo v rozsudku *[Schrems II](https://en.wikipedia.org/wiki/Schrems_II)*, který zrušil štít na ochranu soukromí mezi EU a USA. Přidejte geopolitické šoky, sankce a riziko odříznutí poskytovatele a závislost se stává strategickou zranitelností, ne jen poznámkou pod čarou ke správě dodavatelů. Suverenita je disciplína, jak záměrně rozhodnout, kolik této závislosti mohou vaše nejkritičtější systémy a data bezpečně nést.

Pro podniky a zejména státní správu jsou sázky bezprostřední. Nadnárodní firmy musejí sladit protichůdné režimy ochrany dat a vyhnout se uzamčení, které by regulátor nebo geopolitická událost mohly proměnit v existenční migraci. Státy drží data (zdravotní záznamy, daně, obrana, identitu občanů), jejichž vystavení cizí jurisdikci je otázkou národní bezpečnosti a veřejné důvěry. Proto vznikly nabídky „suverénního cloudu“, iniciativy jako evropská [Gaia-X](https://en.wikipedia.org/wiki/Gaia-X) a národní certifikace, jako je francouzská SecNumCloud. Cílem není autarkie. Je to přiměřená kontrola odpovídající citlivosti toho, co je v sázce.

## Klíčové zásady

- **Suverenita je spektrum, ne přepínač.** Míru kontroly slaďte s citlivostí dat a zátěže.
- **Umístění není jurisdikce.** Lokálně uložená data mohou být pro cizí vládu právně dosažitelná; rezidence sama není suverenita.
- **Navrhujte pro odchod.** Schopnost opustit poskytovatele je nejpravdivější mírou suverenity.
- **[Otevřené standardy](https://en.wikipedia.org/wiki/Open_standard) a [open source](https://en.wikipedia.org/wiki/Open-source_software) snižují závislost:** jsou to nástroje strategické autonomie, nejen úspory.
- **Ovládejte klíče.** Kdo drží a ovládá šifrovací klíče, má často větší význam než to, kde bajty leží.
- **Nevyměňujte jedno uzamčení za druhé.** Jediný „suverénní“ dodavatel může být stejnou klecí jako hyperscaler.
- **Buďte přiměření.** Suverenita má skutečné náklady; přehnat ji všude plýtvá penězi a zpomaluje dodávání.

## Doporučení

### Klasifikujte data a zátěže podle citlivosti na suverenitu

Ne všechno potřebuje stejnou ochranu. Data a systémy klasifikujte podle důsledku přístupu cizí jurisdikce nebo ztráty poskytovatele. Veřejné a nízkorizikové zátěže mohou běžet na globální infrastruktuře hyperscalerů kvůli měřítku a ceně. Vysoce citlivá data (národní bezpečnost, zdraví, identita občanů, regulované záznamy) si zasluhují silnější kontroly suverenity. Toto rozvrstvení, stejná logika podle rizika jako klasifikace dat v kapitole 4.5, udržuje suverenitu dostupnou a soustřeďuje drahé kontroly tam, kde jsou oprávněné, místo aby lokalizovalo všechno.

### Rozumějte jurisdikci, ne jen rezidenci

**Rezidence dat** (fyzické nebo geografické místo uložení) je nutná, ale nestačí. Právně záleží na *jurisdikci*: které vlády mohou vynutit zveřejnění a podle kterých zákonů. Datová sada držená v tuzemském datovém centru provozovaném poskytovatelem se sídlem v zahraničí může být stále dosažitelná podle zákona jeho domovské země (problém CLOUD Act). Zmapujte právní expozici každého systému: sídlo poskytovatele, platné zákony a případná rozhodnutí o přiměřenosti nebo mechanismy přenosu (standardní smluvní doložky, rámec ochrany soukromí údajů mezi EU a USA). Pak tuto právní mapu berte jako součást architektury první třídy (kapitoly 4.5, 4.6).

### Navrhujte pro přenositelnost a vratnost

Nejtrvanlivější kontrolou suverenity je věrohodný odchod. Upřednostňujte otevřené standardy a přenositelné formáty (kapitola 3.8). Zátěže kontejnerizujte, aby se daly přesouvat. Udržujte infrastrukturu jako kód (kapitola 8.2), aby šlo prostředí postavit jinde. U nejkritičtějších systémů se vyhněte hluboké závislosti na proprietárních službách jediného poskytovatele. Udržujte a pravidelně *testujte* plán odchodu, úschovu dat a konfigurace a nacvičenou cestu k alternativě, aby „kdybychom museli, mohli bychom odejít“ byl prokázaný fakt, ne naděje. Je to protilátka na **[uzamčení u dodavatele](https://en.wikipedia.org/wiki/Vendor_lock-in)**, stav, kdy nelze změnit poskytovatele bez neúnosných nákladů nebo narušení.

### Kde je to odůvodněné, použijte suverénní infrastrukturu a kontrolu klíčů

Pro nejcitlivější úroveň existují silnější technické kontroly: nabídky **suverénního cloudu** (cloudové regiony provozované subjekty v dané jurisdikci nebo ve spolupráci s nimi, někdy certifikované jako SecNumCloud), **[důvěrné výpočty](https://en.wikipedia.org/wiki/Confidential_computing)** (hardwarově zajištěné důvěryhodné provádění, které drží data zašifrovaná i během zpracování) a šifrovací klíče pod kontrolou zákazníka: **bring your own key (BYOK)** a silněji **hold your own key (HYOK)**, kde poskytovatel ke klíčům odemykajícím data nikdy nemá přístup. Ovládání klíčů může přinést velkou část praktického užitku suverenity i na sdílené infrastruktuře. Data, která poskytovatel nedokáže dešifrovat, nemůže smysluplně vydat.

### Pro strategickou autonomii upřednostňujte open source a otevřené ekosystémy

Open-source software a otevřené standardy patří k nejsilnějším pákám suverenity, protože odstraňují vypínač v rukou jediného dodavatele. Zdrojový kód lze provozovat, auditovat, forkovat a udržovat nezávisle na kterémkoli dodavateli (kapitoly 10.3, 3.8). Odráží to politiky veřejného sektoru „veřejné peníze, veřejný kód“ a iniciativy jako Gaia-X. Open source není automaticky suverénní. Pořád potřebuje zkušené lidi, kteří ho provozují a podporují, a jeho dodavatelský řetězec je třeba zabezpečit (kapitola 4.2). Mění však závislost na dodavateli v závislost na komunitě a vlastní schopnosti, která se ovládá mnohem snáz.

### Suverenitu řiďte jako přiměřené riziko, ne jako absolutum

Vedle ostatní správy (kapitoly 10.2, 1.5) zaveďte rámec rizik suverenity. Posuďte koncentrační a jurisdikční riziko hlavních platforem. Rozhodněte o cílových úrovních suverenity pro každou úroveň dat a zvažte je proti nákladům, schopnostem a rychlosti dodávání. Cílem je obhajitelný a zdokumentovaný postoj („tyto zátěže přijímají závislost na hyperscaleru; tyto vyžadují kontrolu v jurisdikci; zde je náš postoj k odchodu“), přezkoumávaný, jak se mění geopolitika a regulace, ne jednorázový absolutní postoj.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| **Globální cloud hyperscalera** | Měřítko, funkce, nízká cena, rychlost | Jurisdikční expozice; koncentrace a riziko uzamčení |
| **Suverénní cloud a poskytovatel v jurisdikci** | Právní kontrola; vhodné pro národní bezpečnost; důvěra | Vyšší cena; méně funkcí; často menší měřítko; nové uzamčení |
| **Kontrola klíčů (BYOK/HYOK) na sdílené infrastruktuře** | Velká část užitku za nižší cenu; zachovává měřítko | Provozní složitost; riziko správy klíčů; není absolutní |
| **Open source a vlastní hosting** | Auditovatelnost, forkovatelnost, žádný vypínač dodavatele | Vyžaduje vlastní schopnosti; provoz i bezpečnost jsou vaše |
| **Nařízení lokalizace dat** | Regulatorní soulad; politické ujištění | Drahé; tříští data; mohou snížit odolnost a užitečnost |

Určujícím napětím je **kontrola proti schopnostem a nákladům**. Maximální suverenita (vlastní hosting, v jurisdikci, open source, plná přenositelnost) obětuje měřítko, funkce a rychlost globálních platforem. Maximální schopnosti přijímají závislost a jurisdikční expozici. Řešením je rozvrstvení: za suverenitu platit tam, kde to důsledek ospravedlňuje, a pragmatickou závislost přijmout tam, kde ne.

## Otázky k diskusi s týmem

1. **Rozvrstvili jsme data a zátěže podle citlivosti na suverenitu, aby drahé kontroly dopadly jen tam, kde jsou oprávněné?** Suverenita je spektrum, ne přepínač, a lokalizovat vše pálí peníze, vzdává se schopností a může dokonce snížit odolnost tím, že vám zúží možnosti. Každý systém klasifikujte podle důsledku přístupu cizí jurisdikce nebo ztráty poskytovatele: veřejné a nízkorizikové zátěže mohou běžet na globální infrastruktuře hyperscalerů, zatímco data národní bezpečnosti, zdraví nebo identity občanů si zasluhují silnější kontroly. Je to stejná logika podle rizika jako u klasifikace dat a udržuje suverenitu dostupnou. Přineste své korunovační klenoty a jejich současný hosting a ptejte se, zda ochrana odpovídá citlivosti. Chráníte-li vše stejně, téměř jistě někde přeplácíte a jinde jste vystavení.

2. **Jsou otevřené standardy a open source součástí naší strategie suverenity, nebo je bereme jen jako úsporu?** Zdrojový kód, který můžete provozovat, auditovat, forkovat a udržovat, odstraňuje vypínač jediného dodavatele, a to je jedna z nejsilnějších pák autonomie, jaké máte. Otevřené standardy a přenositelné formáty jsou to, co věrohodný odchod umožňuje, a věrohodný odchod je nejpravdivější mírou suverenity. Jemnější pastí je utéct hyperscalerovi jen proto, abyste se stali zcela zajatcem jediného „suverénního“ dodavatele bez cesty ven: vyměnili jste jedno uzamčení za druhé. Přineste své nejkritičtější platformy a ptejte se, jak těsně je každá svázaná s proprietárními službami jednoho poskytovatele. Kde zní odpověď „velmi“, jsou otevřené standardy a kontejnerizovaná, znovu postavitelná prostředí nejlevnější cestou, jak sevření uvolnit.

3. **Kdo vlastní náš rámec rizik suverenity a jak často postoj přezkoumáváme, když se mění právo a geopolitika?** Postoj k suverenitě stanovený jednou a nikdy nepřezkoumaný se stává fikcí ve chvíli, kdy dopadne rozsudek, sankce nebo nový zákon, a tyto šoky teď přicházejí pravidelně. Vedle ostatní správy zaveďte živý rámec: posuďte koncentrační a jurisdikční riziko hlavních platforem, stanovte cílové úrovně suverenity pro každou úroveň dat a zdokumentujte obhajitelný postoj, který můžete ukázat regulátorovi. Jmenujte vlastníka a rytmus přezkumu. Přineste otázku, jak by sankce nebo nepříznivý rozsudek proti vašemu hlavnímu poskytovateli zasáhly kritické služby příští týden; neumí-li nikdo odpovědět, rámec zatím neexistuje.

4. **Kdo drží šifrovací klíče k našim nejcitlivějším datům a mohl by být náš poskytovatel donucen tato data vydat v čitelné podobě?** Rezidence a dokonce „suverénní“ region mají malou cenu, když si klíče nechá provozovatel, protože příkaz k vydání pak dosáhne na dešifrovaná data, ať bajty leží kdekoli. Ovládat klíče sami, přes bring your own key nebo silnější hold your own key, kde je poskytovatel nikdy neuvidí, často přinese většinu praktického užitku suverenity na sdílené infrastruktuře za zlomek nákladů na přestěhování všeho. Protilehlý ohled je provozní: správa klíčů neodpouští a ztracený nebo špatně zacházený klíč vás může od vlastních dat odříznout stejně spolehlivě jako sankce. Přineste inventář toho, které datové sady jsou zašifrované, kdo skutečně drží každý klíč a jaká je vaše cesta obnovy při ztrátě klíče, a zmapujte to proti svým úrovním suverenity. V podnikovém a státním prostředí berte úschovu klíčů jako čáru, která rozhoduje, zda cizí příkaz k vydání vrátí šifrovaný, nebo otevřený text, a udělejte z toho požadavek nákupu, ne pozdější dodatek.

5. **Mohli bychom skutečně opustit hlavního poskytovatele v čase, na kterém záleží, a kdy jsme to naposledy nacvičili?** Věrohodný odchod je nejpravdivější mírou suverenity, a přitom většina plánů odchodu žije na papíře a nikdy neproběhla, takže přenositelnost zůstává nadějí místo prokázaného faktu. Napětím jsou náklady a soustředění: nácvik odchodu, kontejnerizace zátěží a úschova dat a konfigurace spotřebovávají inženýrskou pozornost, kterou by tlak na dodávání raději utratil jinde. Přineste svůj nejkritičtější systém, poctivý odhad, jak dlouho by trvala vynucená migrace, seznam proprietárních služeb, na kterých závisí, a datum posledního skutečného nácviku (pokud nějaký byl). U velké nebo veřejné organizace se smluvními víceletými závazky odchodu je nenacvičený odchod závazek, který možná právně nedokážete splnit, proto rytmus nácviků berte jako součást nákladů na provoz systému, ne jako volitelné cvičení.

6. **Víme u každého korunovačního klenotu, které vlády k němu dnes mohou právně vynutit přístup bez ohledu na to, kde data fyzicky leží?** Umístění není jurisdikce: data v tuzemském datovém centru mohou být stále dosažitelná podle domovského práva provozovatele se sídlem v zahraničí a týmy rutinně zaměňují rezidenci za právní ochranu. Těžké je, že odpověď vyžaduje vstup právníků a nákupu, ne jen architektonický diagram, a mapa se posouvá, jak se mění rozhodnutí o přiměřenosti, rozsudky a mechanismy přenosu. Přineste u každé kritické datové sady sídlo poskytovatele, zákony, které na ni dosahují, a mechanismus přenosu, na který se spoléháte, a buďte poctiví tam, kde to nikdo ve skutečnosti neví. V regulovaném a veřejném prostředí je nezmapovaná právní expozice dat občanů nebo národní bezpečnosti nález, který čeká na příští audit, proto právní mapování financujte stejně výslovně jako infrastrukturu.

## Pohled podle sektoru

**Startup.** Dominují rychlost a rezerva, proto suverenitu kupujte jako tenkou funkci, ne stavbou suverénního zásobníku, který neobsadíte. Je-li omezením jurisdikce zákazníka, nasaďte do regionu svého stávajícího poskytovatele, držte si vlastní šifrovací klíče, aby provozovatel nemohl dešifrovat citlivé záznamy, a zátěž držte kontejnerizovanou, aby zůstala přenositelná. To uzavře obchod s náklady seed fáze a vyhne se přepracování architektury, na které nemáte rezervu.

**Malá firma.** Bez specialisty na suverenitu a s těsným rozpočtem berte toto jako otázku revize smluv a výběru dodavatele, ne inženýrský program. Upřednostňujte dodavatele, kteří jako standardní funkce nabízejí regiony v jurisdikci, transparentní podmínky zpracování dat a klíče držené zákazníkem, a před podpisem si přečtěte ustanovení o dalších zpracovatelích a o vydávání dat. Vlastní hosting kvůli suverenitě se tu vyplatí zřídka: zdědili byste zátěž provozu a bezpečnosti bez lidí, kteří ji unesou.

**Podnik.** Úkolem je správa portfolia napříč mnoha týmy: sdílené rozvrstvení dat podle citlivosti na suverenitu, pohled na koncentrační riziko toho, kolik kritické zátěže leží u jednoho poskytovatele nebo v jedné jurisdikci, a standardizovaná kontrola klíčů, přenositelnost a nácviky odchodu, aby každá skupina přestala sázet po svém. Vyšší náklady a provozní zátěž citlivé úrovně rozpočtujte výslovně a držte zdokumentovaný auditovatelný postoj, který můžete ukázat regulátorovi. Suverenitu řiďte jako živé riziko s metrikami a rytmem přezkumu, ne jako jednorázovou migraci.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí každou volbu. Upřednostňujte certifikovanou suverénní infrastrukturu (například kvalifikaci typu SecNumCloud), otevřené standardy a open source, aby šlo platformu udržovat nezávisle na kterémkoli jediném dodavateli, a do samotné smlouvy zapište požadavek přenositelnosti a zveřejnění právní expozice. Zveřejněte srozumitelný popis toho, kde data občanů leží a kdo se k nim může dostat, drahé suverénní kontroly si nechte pro skutečně citlivou úroveň a méně citlivé veřejné služby ponechte na levnější globální infrastruktuře.

## Příklady

**Startup.** Malý health-tech startup získá prvního nemocničního zákazníka v Německu, který vyžaduje, aby údaje pacientů zůstaly pod jurisdikcí EU. Místo aby přebudoval suverénní zásobník, který si nemůže dovolit, zakladatelé nasadí do regionu EU svého stávajícího poskytovatele cloudu, drží vlastní šifrovací klíče, takže poskytovatel nedešifruje citlivé záznamy, a zátěž drží kontejnerizovanou, aby zůstala přenositelná. To přinese většinu užitku suverenity, který zákazník potřebuje, za cenu, kterou tým v seed fázi unese, a uzavře obchod bez celkového přepracování architektury.

**Podnik.** Nadnárodní banka musí určitá zákaznická data držet v EU a mimo dosah cizích zákonů o vydávání dat. Místo aby opustila globálního poskytovatele cloudu, rozvrství svůj majetek. Obecné zátěže zůstanou v regionech hyperscaleru kvůli měřítku. Regulovaná zákaznická data běží v regionech EU se šifrováním **hold your own key** (poskytovatel je nedešifruje) a s otestovaným plánem odchodu k alternativnímu poskytovateli. To uspokojí regulátory i vlastní apetit banky ke koncentračnímu riziku (kapitola 10.2) bez celkové migrace ničící schopnosti.

**Státní správa.** Národní zdravotní služba drží zdravotní záznamy občanů a posoudí expozici cizí jurisdikci jako nepřijatelnou. Pořídí suverénní cloud, tedy infrastrukturu provozovanou tuzemským subjektem pod národní certifikací (například ve stylu SecNumCloud), s důvěrnými výpočty pro nejcitlivější zpracování, a nařídí otevřené standardy (kapitola 3.8) a open-source komponenty, aby šlo platformu udržovat nezávisle na kterémkoli jediném dodavateli. Vyšší náklady a užší sadu funkcí přijme jako cenu za kontrolu národní bezpečnosti a veřejnou důvěru. Méně citlivé služby (veřejný informační portál) zatím zůstávají na levnější globální infrastruktuře.

## Obchodní zdůvodnění: motivace, ROI a TCO

Ekonomika digitální suverenity je asymetrická a nejlépe se rámuje jako pojištění proti událostem s nízkou pravděpodobností a vysokým dopadem. Náklady jsou viditelné a opakující se: suverénní infrastruktura a infrastruktura v jurisdikci bývá dražší, nabízí méně spravovaných služeb a vyžaduje víc vlastní provozní schopnosti, což vše zvyšuje celkové náklady vlastnictví a může zpomalit dodávání. Přínosy jsou většinou předejité katastrofy: regulatorní pokuty a vynucené přepracování architektury po rozsudku typu *Schrems II*, existenční ztráta přístupu, je-li poskytovatel sankcionován nebo odříznut, nebo reputační a bezpečnostní škoda z cizího vydání citlivých dat. Protože jsou tato rizika na chvostu rozdělení vážná a stále věrohodnější, má přiměřená investice do suverenity, zejména levné, ale mocné kontroly jako vlastnictví klíčů, přenositelnost a otevřené standardy, často silně kladnou očekávanou hodnotu, i když v ustáleném stavu vypadá v tabulce jako čistý náklad.

Pastí na obou stranách je nepřiměřenost. *Nedostatečné* investice nechávají kritická data a systémy vystavené jediné jurisdikci nebo dodavateli bez cesty ven a mění zvládnutelné riziko v existenční. *Přehnané* investice, tedy lokalizace všeho a odmítnutí všech globálních platforem, pálí peníze, vzdávají se schopností a mohou odolnost *snížit* tím, že zúží vaše možnosti. Když argumentujete vedení, navažte výdaje na suverenitu na rozvrstvení rizik dat a zátěží. Vyčíslete koncentrační a jurisdikční expozici korunovačních klenotů. Oceňte levné kontroly (klíče, přenositelnost, nácviky odchodu), které jejich riziko snižují. Drahou suverénní infrastrukturu si nechte pro úroveň, která ji skutečně zasluhuje.

## Antivzory a úskalí

- **Divadlo suverenity:** inzerovat rezidenci dat v zemi, zatímco poskytovatel se sídlem v zahraničí si ponechává právní přístup k datům.
- **Zaměňování šifrování se suverenitou:** šifrovat data, ale nechat klíče poskytovateli, takže ho lze stále donutit je dešifrovat.
- **Přehnaná reakce:** lokalizovat a vlastně hostovat všechno za zničující náklady a se sníženou schopností bez ohledu na citlivost.
- **Nové jediné uzamčení:** uniknout hyperscalerovi tím, že se stanete zcela zajatcem jednoho „suverénního“ dodavatele bez cesty ven.
- **Netestovaný odchod:** plán odchodu, který existuje na papíře, ale nikdy se nenacvičil, takže přenositelnost není prokázána.
- **Ignorování lidského dodavatelského řetězce:** předpoklad, že open source nebo vlastní hosting dávají suverenitu bez zkušených lidí, kteří je provozují.
- **Statický postoj:** stanovit postoj k suverenitě jednou a nikdy ho znovu neotevřít, když se mění právo a geopolitika.

## Model zralosti

- **Úroveň 1 (Zahájení):** O suverenitě se neuvažuje a jednání je reaktivní; data a kritické systémy sedí tam, kde je to nejlevnější, bez mapy jurisdikčního či koncentračního rizika a bez vlastníka.
- **Úroveň 2 (Rozvoj):** Rezidence dat se u některých projektů řeší pro nejzjevnější regulovaná data, ale jurisdikce, kontrola klíčů a odchod se systematicky nezvažují; praxe se mezi týmy liší a závislost na jediných poskytovatelích se nezkoumá.
- **Úroveň 3 (Standardizace):** Data a zátěže jsou rozvrstvené podle citlivosti na suverenitu podle zdokumentované politiky uplatňované v celé organizaci; jurisdikce je zmapovaná; na citlivých úrovních se vyžaduje kontrola klíčů, přenositelnost a otevřené standardy; plány odchodu existují a jsou povinné, ne volitelné.
- **Úroveň 4 (Řízení):** Postoj se měří a řídí proti základním hodnotám: koncentrační riziko (podíl kritických zátěží u jediného poskytovatele nebo v jedné jurisdikci), pokrytí vlastnictvím klíčů u citlivých datových sad, úplnost mapování jurisdikcí a nacvičené doby odchodu se sledují jako metriky, hlásí správě a vynucují proti prahům, takže narůstající závislost spouští akci na dokladech, ne až po šoku.
- **Úroveň 5 (Orchestrace):** Suverenita se průběžně zlepšuje a je integrovaná napříč organizací: živý rámec rizik ve výchozím stavu krmí architekturu, nákup a plánování rizik, odchody se běžně nacvičují a organizace adaptivně znovu vymezuje úrovně, převažuje poskytovatele a reviduje postoj, jak se mění rozsudky, sankce a regulace.

## Náměty k diskusi

1. Které vlády by k vašim nejcitlivějším datům dnes mohly právně vynutit přístup a víte to?
2. Je vaše rezidence dat skutečnou suverenitou, nebo klíče a právní expozici stále drží poskytovatel se sídlem v zahraničí?
3. Mohli byste skutečně opustit hlavního poskytovatele cloudu, kdybyste museli, a vyzkoušeli jste to někdy?
4. Které z vašich zátěží skutečně potřebují suverénní infrastrukturu a které zbytečně draze přehnaně chráníte?
5. Kde by vám ovládání vlastních šifrovacích klíčů dalo většinu užitku suverenity za zlomek nákladů?
6. Jak by vaše kritické služby příští týden zasáhly sankce, výpadek nebo právní rozsudek proti hlavnímu poskytovateli?

## Hlavní poznatky

- Digitální suverenita je přiměřená kontrola nad vlastními daty, softwarem a infrastrukturou v rozměru datovém, provozním, softwarovém i dodavatelském.
- **Umístění není jurisdikce:** rezidence sama nebrání cizímu právnímu přístupu; zmapujte, kdo může vynutit vydání.
- **Navrhujte pro odchod** a **ovládejte klíče:** přenositelnost a vlastnictví klíčů jsou kontroly s největší pákou a nejnižší cenou.
- **Otevřené standardy a open source** jsou nástroje strategické autonomie; drahý **suverénní cloud** si nechte pro úroveň, která ho zasluhuje.
- Suverenitu řiďte jako **přiměřené a živé riziko** (kapitoly 10.2, 10.3, 4.5, 4.6, 3.8) a vyhněte se jak nedostatečné ochraně, tak zničující přehnané reakci.
- ROI je pojištění proti vážným rizikům na chvostu rozdělení (regulatorním, geopolitickým a uzamčení), oceněné proti skutečným opakujícím se nákladům.

## Reference a další četba

- European Court of Justice, *Data Protection Commissioner v. Facebook Ireland and Maximillian Schrems* ("Schrems II", 2020).
- Regulation (EU) 2016/679, *General Data Protection Regulation (GDPR)*; Regulation (EU) 2023/2854, *Data Act*.
- U.S. *Clarifying Lawful Overseas Use of Data (CLOUD) Act* (2018).
- ANSSI, *SecNumCloud* qualification framework (France).
- Gaia-X European Association for Data and Cloud (Gaia-X initiative).
- ENISA, reports on cloud security and EU cybersecurity certification (EUCS).
- Julia Pohle and Thorsten Thiel, "Digital Sovereignty" (*Internet Policy Review*, 2020).
- Bert Hubert, writings on European digital autonomy and dependency on foreign providers.
- Kai Zenner and others, analyses of EU digital sovereignty policy (for context; verify current sources).
