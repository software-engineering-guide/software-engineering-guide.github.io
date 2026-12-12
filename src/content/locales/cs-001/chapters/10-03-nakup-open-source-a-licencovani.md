# 10.3 Nákup, open source a licencování

## Přehled a motivace

Téměř každý moderní softwarový systém je z většiny složen z komponent, které napsal někdo jiný. [Open-source software](https://en.wikipedia.org/wiki/Open-source_software) tvoří základ operačních systémů, jazyků, frameworků, databází a cloudové infrastruktury. Do podniku vstupuje dvěma cestami: záměrným [nákupem](https://en.wikipedia.org/wiki/Procurement) a ledabylými příkazy `import` jednotlivých vývojářů. Tato kapitola pojednává o tom, jak toto spotřebovávání (a kde se to hodí i přispívání) dělat záměrně. To znamená strategii, soulad s licencemi, porozumění povinnostem a riziku copyleftu a plán pro nevyhnutelný [konec životnosti](https://en.wikipedia.org/wiki/End-of-life_(product)) komponent, na kterých závisíte.

Pro velké týmy jsou sázky zároveň právní, provozní i strategické. Právně jsou open-source [licence](https://en.wikipedia.org/wiki/Software_license) vymahatelné smlouvy se skutečnými povinnostmi. Špatně pochopený [copyleft](https://en.wikipedia.org/wiki/Copyleft) (licencování, které může vyžadovat, aby odvozená díla byla sdílena za stejných podmínek) může v nejhorším případě vynutit zveřejnění proprietárního zdrojového kódu nebo spustit soudní spor. Porušení licencí může dokonce zablokovat akvizici nebo vstup na burzu při [due diligence](https://en.wikipedia.org/wiki/Due_diligence). Provozně neřízené závislosti hnijí: komponenty přestávají být udržované, hromadí zranitelnosti a docházejí na konec životnosti, zatímco jsou stále zahrabané hluboko v produkci. Strategicky je open source víc než vstup šetřící náklady. Je to způsob, jak se vyhnout [uzamčení](https://en.wikipedia.org/wiki/Vendor_lock-in), přilákat talenty a utvářet ekosystémy, na kterých závisíte, což jsou výhody, které získáte jen tehdy, když se zapojíte záměrně.

Státní správa přidává další rozměr. Mnoho jurisdikcí dnes má výslovné politiky upřednostňující open source, otevřené standardy a sdílení kódu mezi úřady. Často se vyjadřují jako „veřejné peníze, veřejný kód“: princip, že software financovaný daňovými poplatníky má být ve výchozím stavu dostupný veřejnosti. Inženýři ve veřejném sektoru se tedy musejí orientovat jak v souladu s licencemi, tak v aktivních nařízeních upřednostňovat, zveřejňovat a znovu používat open source. Tato kapitola chce, aby to vše bylo zvládnutelné ve velkém.

## Klíčové zásady

- **Open source je dodavatelský řetězec, ne věc zdarma.** Spotřebovávané komponenty berte se stejnou důsledností jako každého kritického dodavatele.
- **Licence jsou povinnosti, ne povolení je ignorovat.** Každá závislost nese podmínky; poznejte je dřív, než vydáte.
- **Copyleft je konstrukční omezení, ne tabu.** Copyleftové licence jsou použitelné a cenné; jen vyžadují, abyste rozuměli, jak software kombinujete a distribuujete.
- **Spotřebovávejte záměrně, přispívejte strategicky.** Rozhodněte, co přinést dovnitř, a kde vám to poslouží, investujte do odesílání proti proudu místo forkování.
- **Inventarizujte všechno.** Nemůžete dodržovat, zabezpečovat ani aktualizovat to, co nevidíte; SBOM (softwarový soupis materiálu, úplný inventář komponent ve vašem softwaru) je základní vstupenka.
- **Konec životnosti plánujte od začátku.** Každá závislost jednou přestane být udržovaná; vězte, kudy ven, dřív, než vás k tomu donutí okolnosti.
- **Ve státní správě buďte ve výchozím stavu otevření.** Upřednostňujte [otevřené standardy](https://en.wikipedia.org/wiki/Open_standard) a open source a kód za veřejné peníze zveřejňujte, pokud není konkrétní důvod to nedělat.

## Doporučení

### Stanovte open-source strategii a politiku spotřeby

Zveřejněte jasnou politiku, jak smějí vývojáři přinášet open source do organizace: které licence jsou předem schválené, které vyžadují přezkum a které jsou pro vaše případy použití zakázané. Poskytněte rychlou schvalovací cestu s malým třením. Politiku pomalejší než zkopírování kódu lidé prostě budou ignorovat. Rozlišujte kontexty, protože tatáž licence se chová jinak, když se komponenta používá interně jako služba, je vložená do distribuovaného produktu nebo slinkovaná s proprietární aplikací. Udělejte ze snadné cesty cestu v souladu: kurátorované interní úložiště prověřených komponent, automatické skenování v pipeline a jasné pokyny, kterých se vývojáři mohou v běžných případech držet bez volání právníkovi.

### Řiďte soulad s licencemi, povinnosti a riziko copyleftu

Poznejte rodiny licencí a jejich povinnosti. [Permisivní licence](https://en.wikipedia.org/wiki/Permissive_software_license) (jako MIT, BSD a Apache 2.0) vyžadují hlavně uvedení autorství a zachování oznámení; Apache 2.0 přidává výslovný patentový grant. Slabý copyleft (jako [LGPL](https://en.wikipedia.org/wiki/GNU_Lesser_General_Public_License) a MPL) vyžaduje, abyste sdíleli úpravy krytých souborů, ale obecně dovoluje kombinaci s proprietárním kódem. Silný copyleft (jako [GPL](https://en.wikipedia.org/wiki/GNU_General_Public_License)) může vyžadovat, aby se celé distribuované dílo nabízelo za stejných podmínek. Síťový copyleft ([AGPL](https://en.wikipedia.org/wiki/GNU_Affero_General_Public_License)) tuto povinnost rozšiřuje na software nabízený po síti, nejen distribuovaný jako binárky. Nejdůležitější povinnosti se točí kolem dvou věcí: zda software distribuujete a jak těsně komponenty kombinujete. Soulad zautomatizujte: skenujte závislosti na licence, generujte a dodávejte požadované soubory s uvedením autorství a oznámeními a sestavení podmiňte politikou, aby se zakázaná licence nemohla potichu dostat do produkce.

### Založte kancelář programu open source (OSPO)

Spotřebováváte-li open source ve velkém, vytvořte ohnisko, OSPO, které vlastní open-source strategii, politiku, nástroje souladu, správu příspěvků a vztahy s komunitou. OSPO krotí chaos, kdy se každý tým rozhoduje po svém. Poskytuje odbornost, kterou jednotlivé týmy neudrží. A zachycuje strategickou hodnotu: rozhoduje, do kterých projektů investovat, kdy přispívat proti proudu a jak dobře vydávat vlastní open-source projekty. I malé OSPO (někdy jeden člověk a průřezová pracovní skupina) dramaticky zlepšuje konzistenci a snižuje právní riziko oproti volné soutěži všech.

### Spravujte přispívání a kde se to hodí i zveřejňování

Rozhodněte záměrně, kdy přispívat zpět. Posílání oprav a funkcí proti proudu do projektů, na kterých závisíte, snižuje vaši údržbovou zátěž, protože přestanete nosit soukromé záplaty. Zároveň buduje dobrou vůli a vliv a posiluje komponenty, které jsou pro vás kritické. Dejte vývojářům jasný a rychlý proces pro schválené příspěvky, včetně toho, jak se nakládá s duševním vlastnictvím a smlouvami přispěvatelů. Když vydáváte vlastní open-source projekty, dělejte to pořádně: zvolte vhodnou licenci, zdokumentujte správu a zavažte se ke správcovství. Opuštěný projekt poškodí vaši pověst víc než žádný projekt.

### Plňte státní nařízení o open source a „veřejné peníze, veřejný kód“

Týmy veřejného sektoru mají brát otevřenost jako výchozí stav. Upřednostňujte otevřené standardy, abyste se vyhnuli uzamčení a mohli fungovat napříč úřady a dodavateli. Zdrojový kód vyvinutý za veřejné prostředky zveřejňujte otevřeně, pokud neplatí konkrétní zdokumentovaná výjimka: u bezpečnostně citlivých komponent, práv třetích stran nebo ohledů na soukromí. Znovu používejte dřív, než budete stavět: ověřte, zda jiný úřad vhodný kód už nevydal. Tato očekávání zabudujte do zadávání zakázek, aby dodavatelé dodávali otevřený, znovupoužitelný a dobře zdokumentovaný kód s přiměřenými právy pro stát, ne proprietární černé skříňky, které úřad neumí udržovat ani sdílet.

### Řiďte závislosti a software na konci životnosti

Udržujte živý inventář (SBOM) každé komponenty a její verze, licence a stavu údržby. Držte závislosti rozumně aktuální. Malé a časté aktualizace jsou mnohem levnější a bezpečnější než vzácné obří skoky. Sledujte u zdrojových projektů oznámení o konci životnosti a okna bezpečnostní podpory a migrace plánujte dřív, než podpora skončí, ne až zranitelnost vynutí shon. U kritických komponent ohrožených opuštěním rozhodněte předem, zda budete financovat správce, přispívat údržbou sami, forkovat, nebo nahradit. Konec životnosti sledujte u komerčního i open-source softwaru stejně a ztrátu podpory posuzujte podle stejného standardu jako každé jiné provozní riziko.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody |
|---|---|---|
| Spotřebovávat open source volně | Rychlé dodávání; obrovská páka; žádné licenční poplatky | Licenční, bezpečnostní a údržbové povinnosti, které teď vlastníte |
| Přísný seznam povolených licencí | Nízké právní riziko; předvídatelnost | Zpomaluje týmy; může vyloučit skutečně užitečné komponenty |
| Jen permisivní licence | Minimální povinnosti; snadná kombinace | Vzdává se cenných copyleftových projektů; méně reciprocity |
| Přijmout copyleft, kde se hodí | Přístup k silným ekosystémům; přínosy reciprocity | Vyžaduje péči při kombinaci a distribuci |
| Přispívat proti proudu | Méně zátěže ze soukromých záplat; vliv; dobrá vůle | Trvalé úsilí; režie duševního vlastnictví a procesů |
| Raději stavět proprietárně | Plná kontrola; žádné vnější povinnosti | Vysoké náklady; vynalézá komoditu; udržujete ji navždy |
| Státní správa zveřejňuje ve výchozím stavu | Transparentnost; znovupoužití; vyhýbá se uzamčení | Úsilí se zveřejněním; bezpečnostní přezkum; trvalé správcovství |

Ústředním napětím je rychlost vývojářů proti kontrole. Zamkněte-li vše za těžký přezkum, vývojáři politiku obejdou. Tím vznikají neřízené stínové závislosti, které jsou horší než permisivní, ale viditelný přístup. Ponecháte-li to zcela bez kontroly, neviditelně nahromadíte právní a bezpečnostní dluh. Řešením je automatizace a kurátorství: udělejte z cesty v souladu cestu nejrychlejší pomocí předem prověřených komponent, skenování v pipeline a jasných výchozích nastavení, takže máte kontrolu bez tření. U copyleftu není kompromisem „rizikové proti bezpečnému“, ale „pochopené proti nepochopenému“. Copyleft je plně použitelný, jakmile víte, jak kombinujete a distribuujete.

## Otázky k diskusi s týmem

1. **Jaké je vaše výslovné pravidlo pro silný a síťový copyleft v interním, distribuovaném a po síti poskytovaném kontextu?** Copyleft je konstrukční omezení, ne tabu, a povinnosti se točí kolem dvou věcí: zda software distribuujete a jak těsně komponenty kombinujete. GPL v interním nástroji se chová úplně jinak než GPL slinkovaná do produktu, který dodáváte, a AGPL rozšiřuje povinnost zveřejnění na software, který pouze nabízíte po síti, což mění váš kalkul stavět, nebo převzít u všeho, co provozujete jako službu. Pravidlo zapište pro každý kontext, aby vývojář bez volání právníkovi věděl, že (například) permisivní licence jsou předem schválené všude, silný copyleft je v pořádku interně, ale blokovaný v dodávaném produktu, a AGPL vyžaduje přezkum dřív, než se dotkne síťové služby. Přineste doklad: proskenujte svůj současný strom závislostí a zjistěte, kde už copyleftové komponenty leží vůči vaší distribuční hranici. Pak sestavení podmiňte touto politikou, protože pravidlo, které nevynucuje žádný skener, je pravidlo, které vývojáři omylem poruší.

2. **Potřebujete kancelář programu open source a kdo dnes vlastní licenční politiku, skenování a rozhodování o příspěvcích?** Je-li poctivá odpověď „nikdo“ nebo „každý tým rozhoduje sám“, provozujete volnou soutěž všech, která neviditelně hromadí právní a bezpečnostní dluh. OSPO, i kdyby to byl jeden člověk a průřezová pracovní skupina, tento chaos krotí a zachycuje strategickou hodnotu: do kterých zdrojových projektů investovat, kdy přispívat a jak dobře vydávat vlastní projekty. Na schůzku přineste doklady: umí někdo předložit aktuální seznam schválených licencí, SBOM a jméno člověka, který by řešil otázku copyleftu při due diligence k akvizici? Odpověď by měla přidělit jasné vlastnictví a udělat z cesty v souladu cestu nejrychlejší pomocí předem prověřených komponent a skenování v pipeline, takže vývojáři získají kontrolu bez tření. Politiku pomalejší než zkopírování kódu budou lidé prostě ignorovat.

3. **Které závislosti by nejvíc bolely, kdyby je zítra někdo opustil, a jaká je vaše předem rozhodnutá reakce u každé?** Každá závislost jednou dojde na konec životnosti a drahá verze té události je zjistit, že klíčová komponenta ztratila podporu před měsíci, teprve když si pozornost vynutí zranitelnost. U kritických komponent ohrožených opuštěním rozhodněte předem, zda budete financovat správce, přispívat údržbou sami, forkovat, nebo nahradit. Přineste doklad: ze svého SBOM vypište komponenty, jejichž selhání by zastavilo službu kritickou pro tržby nebo poslání, a u každé poznamenejte stav údržby a okno bezpečnostní podpory. Odpověď by měla proměnit konec životnosti z překvapení ve sledované provozní riziko s naplánovanou migrací, posuzované podle stejného standardu jako každé jiné riziko. Držet závislosti aktuální malými a častými kroky je mnohem levnější než vzácný obří vynucený skok.

4. **Umíte vytvořit úplný a aktuální SBOM, který sahá až na dno stromu tranzitivních závislostí, a jak rychle?** Když v široce používané knihovně dopadne medializovaná zranitelnost, první otázka vedení zní „jsme vystaveni a kde?“. Tým, který na ni neumí odpovědět během hodin, už zaostává, protože skutečné riziko se obvykle skrývá několik vrstev hluboko v závislostech, které si nikdo záměrně nevybral. Protilehlým ohledem jsou náklady a šum: úplný tranzitivní inventář napříč mnoha službami vytváří velký a neustále se měnící seznam a přemíra upozornění učí lidi ho ignorovat, takže musíte rozhodnout, jaká hloubka a závažnost skutečně spouštějí akci. Do diskuse přineste doklad: zkuste hned teď vygenerovat čerstvý SBOM pro jednu produkční službu, spočítejte, kolik komponent je přímých a kolik tranzitivních, a změřte, jak dlouho to trvalo. U podniku nebo státního orgánu to navažte na konkrétní cíl reakce na incidenty a na případnou regulatorní povinnost zveřejnit zasažené komponenty, protože nařízení hlásit expozici, kterou neumíte vyjmenovat, je nařízení, které porušíte.

5. **Kdy stojí kritická závislost za to, abyste ji financovali, přispívali do ní nebo ji spravovali, místo abyste ji brali jako zdarma?** Většina organizací spotřebovává open source, jako by to byla komunální služba, a pak je šokována, když se ukáže, že komponentu nesoucí službu s tržbami dělá jeden neplacený dobrovolník. Záměrné rozhodnutí financovat správce, posílat opravy proti proudu nebo vydat a spravovat vlastní projekt promění křehký bezplatný vstup v trvalý a ovlivňovaný a ušetří vašim inženýrům nošení soukromých záplat přes každou aktualizaci. Napětím je, že přispívání a správcovství stojí skutečný a trvalý inženýrský čas a nesou režii duševního vlastnictví a procesů, takže to nejde dělat pro všechno. Přineste doklad: ze svého SBOM označte hrstku komponent, jejichž selhání by zastavilo službu kritickou pro poslání, a u každé poznamenejte počet správců, financování a kolik soukromých záplat proti ní už nesete. U velké nebo veřejné organizace zvažte reputační cenu opuštěného open-source vydání, které jste zveřejnili s fanfárami, a ve státní správě berte trvalé správcovství zveřejněného kódu za veřejné peníze jako součást dodávky, ne volitelný doplněk.

6. **Dodává váš nákup skutečně otevřený, znovupoužitelný a dobře zdokumentovaný kód s právy, která potřebujete, nebo proprietární černé skříňky, které neumíte udržovat ani opustit?** Smlouvy psané bez open-source odbornosti běžně předávají dodavateli kontrolu, které budete litovat: uzavřené formáty, žádné právo zveřejnit nebo upravit a závislosti, které úřad neumí záplatovat, když dodavatel odejde. Udělat to správně brzy je mnohem levnější než při obnově zjistit, že nemůžete odejít. Protilehlými ohledy jsou rychlost a výběr dodavatelů: požadavek na otevřené výstupy a přenositelnost může zúžit pole a zpomalit zadání a někteří skutečně užiteční dodavatelé se mu brání. Přineste doklad: vytáhněte dvě nedávné smlouvy a zkontrolujte, zda stanovují licenční podmínky, dodání zdrojového kódu, standardy dokumentace, poskytnutí SBOM a práva, která si organizace ponechává. U podnikového nákupu to propojte s uzamčením a analýzou celkových nákladů; ve státní správě s nařízeními o otevřenosti ve výchozím stavu a „veřejných penězích, veřejném kódu“ a s procesem zdokumentovaných výjimek, který dovoluje uzavřít jen bezpečnostně citlivé části, ne celý systém.

## Pohled podle sektoru

**Startup.** Skládáte téměř vše z open source a nemáte právníka, proto udržte pravidlo na jedné stránce: permisivní licence jako MIT a Apache 2.0 jsou předem schválené, silný copyleft je v pořádku pro interní nástroje, ale blokovaný v dodávaném produktu, a cokoli neobvyklého rychle přezkoumá zakladatel. Do pipeline přidejte skenování licencí a zranitelností a od prvního dne veďte SBOM, protože nejlevnější chvíle na správné nastavení je dřív, než vám strom závislostí pročeše due diligence nabyvatele. Copyleft ze strachu nezakazujte; pochopte ho a jděte dál.

**Malá firma.** Bez open-source specialisty a s těsným rozpočtem se opřete o nástroje, ne o počet lidí: skener v sestavení a krátký seznam schválených licencí udělají většinu práce, kterou by dělal člověk. Spotřebu rámujte poctivě jako koupit proti postavit, protože znovu vynalézat dobře udržovanou otevřenou komponentu je obvykle ta drahá volba, ale stejně tak záviset na té, kterou jste nikdy neinventarizovali. Veďte jednoduchý záznam o tom, co používáte a pod jakou licencí, aby se bezpečnostní dotazník zákazníka nebo upozornění na zranitelnost nestaly shonem.

**Podnik.** Ve velkém je problémem konzistence napříč mnoha týmy, proto postavte OSPO, které vlastní politiku, automatické skenování, generování uvádění autorství a správu příspěvků, a udělejte z cesty v souladu cestu nejrychlejší pomocí kurátorovaných, předem prověřených komponent. Pravidla copyleftu vynucujte v pipeline podle kontextu, udržujte SBOM napříč službami a aktuálnost závislostí a konec životnosti řiďte jako sledované provozní riziko. Open source berte jako řízení dodavatelského řetězce pro většinu své kódové základny s doklady připravenými na audit pro akviziční due diligence.

**Státní správa.** Otevřenost je často nařízená, ne volitelná, proto si jako výchozí nastavte otevřené standardy a kód za veřejné peníze zveřejňujte, pokud neplatí zdokumentovaná výjimka z důvodů bezpečnosti, práv třetích stran nebo soukromí. Znovu používejte dřív, než budete stavět, tím, že prověříte mezirezortní katalog, a do zadávání zakázek zabudujte otevřené, znovupoužitelné a dobře zdokumentované výstupy a zachovaná práva, abyste dostávali udržovatelný kód, ne proprietární černé skříňky. Zveřejněný kód skutečně spravujte a proces výjimek udržujte úzký a transparentní, aby uzavíral jen to, co musí.

## Příklady

**Startup.** Čtyřčlenný startup stavějící mobilní aplikaci skládá téměř vše z open source a nemá v týmu právníka. Místo zákazu copyleftu ze strachu zakladatelé sepíšou jednostránkovou politiku: permisivní licence jako MIT a Apache 2.0 jsou předem schválené, silný copyleft jako GPL je v pořádku pro interní nástroje, ale v dodávané aplikaci blokovaný, aby nevznikly povinnosti zveřejnění, a cokoli neobvyklého rychle přezkoumá zakladatel. Do pipeline přidají skenování licencí a zranitelností, aby zakázaná licence nemohla proklouznout do vydání, od prvního dne vedou SBOM a malou opravu kritické knihovny pošlou proti proudu, aby přestali nosit soukromou záplatu přes každou aktualizaci. To, že to udělali správně brzy, je navíc ušetří nepříjemného překvapení, až strom závislostí nakonec pročeše due diligence nabyvatele.

**Podnik.** Dodavatel softwaru dodávající distribuovaný produkt provozuje OSPO. OSPO udržuje seznam schválených licencí, interní kurátorované úložiště komponent a automatické skenování licencí a zranitelností v každé pipeline. Když vývojář natáhne novou závislost, pipeline ověří její licenci proti politice, vygeneruje oznámení o autorství dodávaná s produktem a označí vše, co vyžaduje přezkum. Komponenty se silným copyleftem jsou povolené pro interní nástroje, ale blokované v distribuovaném produktu, aby nevznikly povinnosti zveřejnění. Firma posílá opravy proti proudu do několika kritických závislostí. To odstranilo nahromaděné soukromé záplaty, které její inženýři nosili přes každou aktualizaci.

**Státní správa.** Národní digitální služba funguje podle politiky „veřejné peníze, veřejný kód“. Nové služby se ve výchozím stavu stavějí na otevřených standardech, vyvíjejí otevřeně ve veřejném repozitáři kódu a znovu se používají napříč úřady. Její zadávací vzory vyžadují, aby dodavatelé dodávali otevřený, dobře zdokumentovaný a znovupoužitelný kód s tím, že stát si ponechá práva zveřejnit a upravovat. Než týmy začnou novou komponentu, prohledají mezirezortní katalog existujícího znovupoužitelného kódu. Bezpečnostně citlivé moduly jsou ze zveřejnění vyňaté zdokumentovaným procesem, ne tím, že by se uzavřel celý systém.

## Obchodní zdůvodnění: motivace, ROI a TCO

Dobré řízení open source je rozdílem mezi tím, že zachytíte jeho obrovskou páku, a tím, že platíte jeho skryté náklady. Open source dovoluje velké organizaci stát na základu, který by si nikdy nemohla dovolit postavit. [Celkové náklady vlastnictví](https://en.wikipedia.org/wiki/Total_cost_of_ownership) však zahrnují soulad, bezpečnostní záplatování a nakonec migraci, náklady, které přijdou, ať je plánujete, nebo ne. Záměrné řízení proměňuje nepředvídatelné drahé krize v malé, stálé a plánované náklady. Mezi takové krize patří porušení copyleftu objevené při akviziční due diligence, nouzová migrace z opuštěné komponenty nebo zranitelnost v závislosti, o které nikdo nevěděl.

Náklady přijetí jsou ve srovnání s expozicí skromné: OSPO nebo pracovní skupina, skenovací nástroje a disciplína vedení inventáře. Cena *nepřijetí* se ukazuje jako právní odpovědnost, neúspěšná due diligence, bezpečnostní incidenty vystopované k nezáplatovaným závislostem a skládající se výdaje za odložené aktualizace, které nakonec vynutí bolestivé migrace ve stylu velkého třesku. Když argumentujete vedení, rámujte řízení open source jako řízení dodavatelského řetězce pro většinu své kódové základny. Zmiňte i strategický potenciál: předejité uzamčení, rychlejší dodávání, lákání talentů a vliv na ekosystémy, na kterých závisíte. Ve státní správě přidejte rozměr nařízení. Otevřenost je často povinná, ne volitelná, a její dobré provedení zabraňuje jak nesouladu, tak zdvojeným veřejným výdajům.

## Antivzory a úskalí

- **Licencování kopírováním a vkládáním.** Vývojáři natahují komponenty bez kontroly licence a povinnosti objevují až při auditu nebo akvizici.
- **Žádný inventář.** Neschopnost odpovědět na „co používáme a pod jakou licencí?“, když propukne zranitelnost nebo licenční otázka.
- **Panika z copyleftu.** Zákaz veškerého copyleftu ze strachu místo porozumění, a tím vzdání se cenných ekosystémů.
- **Opuštěné open-source vydání.** Zveřejnit projekt s fanfárami a pak ho nikdy neudržovat, což poškozuje pověst.
- **Ignorování tranzitivních závislostí.** Prověřování přímých závislostí, zatímco skutečné riziko se skrývá o několik vrstev hlouběji.
- **Překvapení s koncem životnosti.** Zjištění, že klíčová komponenta ztratila podporu před měsíci, teprve když si pozornost vynutí zranitelnost.
- **Politika pomalejší než kopírování.** Proces souladu tak těžký, že ho vývojáři obcházejí a vytvářejí neviditelné stínové závislosti.
- **Státní černé skříňky.** Nákup proprietárních systémů, které úřad neumí udržovat, sdílet ani opustit, v rozporu se zásadou otevřenosti ve výchozím stavu.

## Model zralosti

**Úroveň 1: Zahájení.** Vývojáři přidávají open source volně bez politiky či inventáře. Licence se nezkoumají a copyleftové povinnosti jsou neznámé. Konec životnosti se objevuje náhodou, obvykle když si pozornost vynutí zranitelnost. Open-source strategii nevlastní nikdo.

**Úroveň 2: Rozvoj.** Existuje základní politika a seznam schválených licencí a některé týmy se jich drží. Skenuje se, ale často ručně, pozdě nebo jen u několika projektů. Inventář se vede pro hlavní systémy, zatímco tranzitivní závislosti zůstávají nezmapované. Přispívání a zacházení s koncem životnosti je ad hoc a mezi týmy nekonzistentní.

**Úroveň 3: Standardizace.** OSPO nebo jeho obdoba vlastní strategii, politiku a nástroje v celé organizaci. Skenování licencí a zranitelností je automatizované v každé pipeline, soubory s uvedením autorství a oznámeními se generují automaticky a sestavení je podmíněné, takže zakázaná licence nemůže dovnitř. SBOM se udržují na dno tranzitivního stromu, přispívání se řídí zdokumentovaným procesem, konec životnosti se sleduje s naplánovanými migracemi a státní týmy ve výchozím stavu zveřejňují.

**Úroveň 4: Řízení.** Program se měří a řídí proti základním hodnotám. Sledujete pokrytí služeb skenováním politiky, střední dobu záplatování zveřejněné zranitelnosti v závislosti, podíl komponent v okně bezpečnostní podpory, míru úniků porušení licencí, zpoždění aktuálnosti závislostí a počet soukromých záplat nesených proti proudu. Umístění copyleftu vůči distribuční hranici se monitoruje a o každém rozhodnutí pokračovat, či ne rozhodují metriky proti cílům, ne názory.

**Úroveň 5: Orchestrace.** Open source je průběžně zlepšované strategické aktivum integrované napříč organizací. Soulad je plně automatizovaný a nevyhovující komponenty se do produkce nedostanou. Záměrně investujete do kritických zdrojových projektů, běžně přispíváte a spravujete vlastní dobře vedené projekty. Aktuálnost závislostí a konec životnosti se řídí adaptivně podle posunu rizik a metrik a otevřenost se stává skutečnou konkurenční i občanskou výhodou.

## Náměty k diskusi

- Kde leží správná hranice mezi rychlým permisivním výchozím nastavením a kontrolou potřebnou k tomu, aby nevznikal právní a bezpečnostní dluh?
- Kdy by organizace měla kritickou zdrojovou závislost financovat nebo udržovat, místo aby ji brala jako zdarma?
- Jak rozhodnete, které vlastní komponenty stojí za to vydat a spravovat jako open source?
- Jaký je ve státní správě obhajitelný proces vynětí komponent ze zveřejňování ve výchozím stavu, aniž by se narušil princip?
- Jak hluboko do tranzitivních závislostí musí realisticky sahat licenční a bezpečnostní přezkum?
- Mění síťový copyleft (AGPL) váš kalkul stavět, nebo převzít u softwaru, který nabízíte jako službu?

## Hlavní poznatky

- Open source tvoří většinu většiny kódových základen a musí se řídit jako dodavatelský řetězec, ne jako něco zdarma a bez následků.
- Licence nesou skutečné povinnosti; rozumějte rodinám licencí (permisivní, se slabým, silným a síťovým copyleftem) a tomu, jak distribuce a kombinace povinnosti spouštějí.
- Udělejte z cesty v souladu cestu nejrychlejší pomocí kurátorství, automatického skenování a jasných výchozích nastavení, jinak vývojáři politiku obejdou.
- Postavte OSPO, které ve velkém vlastní strategii, soulad, přispívání a správcovství.
- Udržujte SBOM, závislosti aktualizujte po malých krocích a konec životnosti plánujte dřív, než vynutí krizi.
- Ve státní správě si jako výchozí nastavte otevřené standardy a kód za veřejné peníze zveřejňujte a znovu používejte dřív, než budete stavět.

## Reference a další četba

- Heather Meeker, *Open (Source) for Business* and *Open Source for Business*
- Van Lindberg, *Intellectual Property and Open Source*
- The Linux Foundation and TODO Group, *OSPO guides* and *Open Source Program Office resources*
- OpenChain (ISO/IEC 5230), *Open Source Licence Compliance*
- Software Package Data Exchange (SPDX, ISO/IEC 5962) specification
- CycloneDX SBOM specification
- Free Software Foundation, *GNU General Public Licence* and *GPL FAQ*
- Open Source Initiative, *The Open Source Definition* and approved licence list
- Free Software Foundation Europe, *Public Money, Public Code*
- U.S. Federal Source Code Policy and Code.gov guidance
- UK Government, *Technology Code of Practice* and open-standards principles
