# 10.5 Etika, odpovědnost a veřejný zájem

## Přehled a motivace

Software už není neutrální nástroj stojící za lidskými rozhodnutími. Stále častěji *je* tím rozhodnutím. Rozhoduje, kdo dostane půjčku, který životopis náborář uvidí, jak dlouho trvá vyřízení žádosti o dávky, zda příznak podvodu zmrazí účet a jaké informace se dostanou k milionům lidí. Když software činí nebo utváří rozhodnutí dotýkající se práv, peněz, bezpečí a důstojnosti lidí, inženýři a organizace, které ho stavějí, na sebe berou odpovědnost přesahující správnost a výkon. Tato kapitola je o těchto odpovědnostech: o [profesní etice](https://en.wikipedia.org/wiki/Professional_ethics), odpovědnosti za to, co systémy dělají, o [přístupnosti](https://en.wikipedia.org/wiki/Web_accessibility) a rovnosti jako povinnostech, ne funkcích, o algoritmické transparentnosti, [udržitelnosti](https://en.wikipedia.org/wiki/Sustainability) a povinnosti sloužit lidem férově a důstojně.

U velkých organizací měřítko a moc sázky zvyšují. Podnikový nebo státní systém nezasahuje jednoho člověka. Zasahuje miliony. Jediná konstrukční volba (zkreslená trénovací sada, nepřístupný formulář, neprůhledné automatické zamítnutí) se opakuje na každém z nich. Státní správa nese zvýšenou povinnost, protože její systémy nejsou volitelné. Občan si pro svůj finanční úřad nebo úřad dávek nemůže vybrat konkurenta. Monopol státu na některé služby znamená, že špatně postavený systém může lidem upřít práva, která jinak uplatnit nemohou. S tímto dosahem přichází odpovídající povinnost být férový, transparentní a odpovědný.

S etikou v softwaru se často zachází jako s měkkým tématem přišroubovaným na konec nebo předaným právnímu kontrolnímu seznamu. Tato kapitola tvrdí opak. Etické ohledy jsou inženýrské požadavky. Odpovědnost je třeba zabudovat do návrhu, ne ji dodatečně deklarovat. A sloužit lidem důstojně je jak morální povinností, tak časem základem důvěry, na které velké organizace závisejí.

## Klíčové zásady

- **Software rozhoduje, takže jeho tvůrci nesou odpovědnost.** Odpovídáte za to, co váš systém dělá lidem, nejen za to, zda splňuje specifikaci.
- **Přístupnost a rovnost jsou povinnosti, ne vylepšení.** Vyloučení lidí je vada a často právní a morální selhání.
- **Závažná automatizovaná rozhodnutí vyžadují odpovědnost.** Lidé zasažení automatizovaným rozhodnutím si zaslouží vysvětlení, možnost nápravy a lidský přezkum.
- **Transparentnost je výchozí stav, utajení výjimka.** Zejména ve veřejném sektoru mají lidé právo rozumět, jak se o nich rozhoduje.
- **Férovost je třeba zkoumat, ne předpokládat.** Systémy dědí a zesilují předsudky ve svých datech a návrhu, pokud je záměrně nekontrolujete.
- **Důstojnost je požadavek na návrh.** S každým uživatelem, včetně zranitelných a netypických, zacházejte jako s člověkem, který si zaslouží respekt.
- **Udržitelnost a společenský dopad se počítají.** Energie, zdroje a společenské účinky softwaru jsou součástí jeho skutečných nákladů.

## Doporučení

### Přijměte a žijte profesní etiku

Ukotvěte organizaci v uznávaném kodexu profesního chování a udělejte z něj skutečnost, ne ozdobu. Inženýři mají chápat, že mají povinnosti vůči veřejnosti, nejen vůči zaměstnavateli. „Jen jsem se držel specifikace“ není obhajoba, když systém lidem ubližuje. Vytvořte skutečné kanály pro vznášení etických obav: způsob, jak říct „tohle bychom neměli stavět, nebo ne takhle“, který nevyžaduje odvahu ohrožující kariéru. Dejte týmům slovník a postavení, aby mohly důsledky vážit. Podpořte to vedením, které bere etické námitky jako cenný signál, ne jako obstrukci. Školení o etice pomáhá jen tehdy, když organizace viditelně jedná podle toho, co učí.

### Berte přístupnost a rovnost jako povinnosti

Od začátku stavějte pro celou škálu lidských schopností a okolností. Dodatečné doplnění přístupnosti je mnohem dražší a obvykle horší. Držte se zavedených standardů přístupnosti (například [WCAG](https://en.wikipedia.org/wiki/Web_Content_Accessibility_Guidelines), zásad přístupnosti webového obsahu) a v mnoha jurisdikcích splňte právní požadavky, které je pro veřejné služby nařizují. Testujte s [asistivními technologiemi](https://en.wikipedia.org/wiki/Assistive_technology) a především se skutečnými uživateli s postižením. Rozšiřte rovnost nad rámec postižení na celou populaci, které sloužíte: lidi s pomalým připojením, na starých zařízeních, s omezenou [digitální gramotností](https://en.wikipedia.org/wiki/Digital_literacy), v menšinových jazycích a v těžkých životních okolnostech. U služeb, z nichž se lidé nemohou vyvázat (zejména státních), je navrhování jen pro sebejistého, připojeného a typického uživatele selháním služby, ne rozumným výchozím stavem.

### Zabudujte algoritmickou odpovědnost a veřejnou transparentnost

U každého systému, který činí nebo podstatně utváří závažná rozhodnutí o lidech, zabudujte do návrhu odpovědnost. U rozhodnutí s vysokými sázkami ponechte člověka smysluplně [ve smyčce](https://en.wikipedia.org/wiki/Human-in-the-loop), místo abyste se slepě podřizovali automatickému výstupu. Umějte srozumitelnými slovy zasaženému člověku vysvětlit, proč se rozhodlo. Poskytněte skutečnou cestu, jak ho napadnout a dostat se k člověku. Testujte systémy na [zkreslení](https://en.wikipedia.org/wiki/Algorithmic_bias) a [nepřiměřený dopad](https://en.wikipedia.org/wiki/Disparate_impact) napříč chráněnými a zranitelnými skupinami před nasazením i během něj a v čase sledujte posun. Ve veřejném sektoru zveřejňujte, jak algoritmické systémy fungují (jejich účel, data a logiku v přiměřené úrovni), mechanismy jako registry algoritmů, aby je občané a dozorové orgány mohli zkoumat. Zdokumentujte zamýšlené použití a známá omezení, aby se systémy neuplatňovaly tam, kde nemají.

### Navrhujte s ohledem na férovost, důstojnost a nápravu

Prověřte, jakými způsoby mohou vaše systémy s lidmi zacházet nespravedlivě nebo nedůstojně. Zkoumejte trénovací data a pravidla na vestavěné předsudky. Pamatujte, že systém optimalizovaný jen na účinnost může být krutý: filtr podvodů vyladěný na minimalizaci falešně negativních výsledků může zmrazit účty tisíců nevinných lidí, z nichž každý je skutečný člověk v tísni. Navrhujte pro případy selhání z pohledu zasaženého. Co se stane, když se systém mýlí? Jak snadno se dostane k člověku, vysvětlení a nápravě? S [osobními údaji](https://en.wikipedia.org/wiki/Personal_data) zacházejte s respektem a zdrženlivostí: sbírejte jen to, co je potřeba, a o jejich využití buďte poctiví. Chybu, zpoždění a zamítnutí neberte jako okrajové případy, ale jako chvíle, kdy je důstojnost nejvíc ohrožena.

### Počítejte s udržitelností a společenskou odpovědností

Uvědomte si, že software má fyzické i společenské náklady. Datová centra, trénovací běhy a neúčinné systémy spotřebovávají skutečnou energii. Účinnost je ctností environmentální stejně jako finanční. Zvažujte širší účinky toho, co stavíte (na práci, veřejnou diskusi, zranitelné skupiny), a buďte ochotni práci, jejíž škody převažují nad přínosy, odmítnout nebo přetvořit. Pro velké organizace, jejichž systémy utvářejí společnost ve velkém, není společenská odpovědnost filantropií vedle byznysu. Je součástí odpovědného stavění a stále víc věcí regulace a očekávání veřejnosti.

## Kompromisy: výhody a nevýhody

| Napětí | Jedna strana | Druhá strana |
|---|---|---|
| Automatizace proti lidskému úsudku | Měřítko, konzistence, rychlost, nižší náklady | Odpovědnost, nuance, milosrdenství, náprava |
| Transparentnost proti ochraně | Veřejná kontrola, důvěra, dohled | Riziko zneužití, bezpečnost, soukromí dat |
| Investice do přístupnosti proti rychlosti | Slouží všem; právní a morální soulad | Pomalejší první dodávka; víc návrhové práce |
| Účinnost proti férovosti | Optimalizované výsledky; nižší náklady | Riziko krutosti vůči jednotlivcům na okrajích |
| Personalizace z bohatých dat proti soukromí | Lepší služba; zkušenost na míru | Riziko sledování; obavy o důstojnost a souhlas |
| Rychlost inovace proti opatrnosti | Rychlejší hodnota; konkurenční náskok | Neprozkoumané škody nasazené ve velkém |

Nejtěžším kompromisem je měřítko proti individuální spravedlnosti. Automatizace přináší konzistenci a účinnost napříč miliony. Její chyby se však dodávají také ve velkém a systém optimalizovaný pro celek může být potichu brutální k jednotlivcům na svých okrajích. Odpovědí není automatizaci opustit. Je jí navrhovat pro individuální případ selhání: kde jsou sázky vysoké, ponechat člověka ve smyčce, zaručit vysvětlení a nápravu a měřit účinek systému na ty, komu slouží nejhůř, nejen na průměr. I transparentnost nese skutečné napětí, protože úplná otevřenost může umožnit zneužití a odhalit soukromá data. Ve veřejných službách se však odpověď silně kloní ke zveřejnění ve výchozím stavu s výjimkou jen toho, co opravdu musí být chráněno, ne k tomu brát neprůhlednost jako bezpečný výchozí stav.

## Otázky k diskusi s týmem

1. **Které z vašich systémů činí nebo podstatně utvářejí závažná rozhodnutí o lidech a nabízí dnes každý vysvětlení, lidský přezkum a nápravu?** Software je stále víc tím rozhodnutím: kdo dostane půjčku, který životopis někdo uvidí, zda se zmrazí účet, jak dlouho trvá žádost. U každého takového systému si zasažený člověk zaslouží vysvětlení, kterému porozumí, skutečnou cestu k napadení a člověka, který může zasáhnout, a v podnikovém nebo státním měřítku se jediná konstrukční vada opakuje na milionech. Přineste doklad: inventarizujte svá závažná automatizovaná rozhodnutí a u každého ověřte, zda se špatně posouzený člověk skutečně může dostat k člověku a dostat důvod srozumitelným jazykem. Kde je odpověď ne, jde o vadu k opravě, ne o funkci na později. U služeb, z nichž se lidé nemohou vyvázat, zejména státních, je to povinnost, ne příjemnost.

2. **Berete přístupnost jako požadavek blokující vydání, testovaný se skutečnými uživateli s postižením, a komu dnes nesloužíte?** Přístupnost a rovnost jsou povinnosti a vyloučení lidí je vada, často právní a morální selhání, a přitom dodatečné doplnění přístupnosti je spolehlivě pomalejší, dražší a horší než její zabudování od první obrazovky. Držte se WCAG a jděte dál než automatické kontroly k testování s asistivními technologiemi a skutečnými uživateli s postižením, plus s lidmi s pomalým připojením, starými zařízeními, menšinovými jazyky a omezenou digitální gramotností. Přineste doklad: projděte svůj nejdůležitější tok se čtečkou obrazovky a na zpomaleném připojení a zjistěte, kde se láme. Odpověď by měla rozhodnout, zda je přístupnost bránou, která blokuje vydání, nebo položkou backlogu, která nikdy nevystoupá, a u služeb, z nichž se lidé nemohou vyvázat, obstojí jen brána. Navrhovat jen pro sebejistého, připojeného a typického uživatele znamená selhat ve službě.

3. **Jaký je váš stálý proces testování závažných systémů na zkreslení a nepřiměřený dopad před nasazením a během něj?** Systémy dědí a zesilují předsudky ve svých datech a návrhu, pokud je záměrně nekontrolujete, a předpokládat férovost, protože nikdo neférovost neměl v úmyslu, je předpojatost z nedbalosti. Filtr podvodů vyladěný jen na minimalizaci falešně negativních výsledků může zmrazit tisíce nevinných účtů, z nichž každý patří skutečnému člověku v tísni, takže účinnost optimalizovaná bez ohledu na férovost může být potichu krutá. Přineste doklad: u každého modelu, který zasahuje lidi, ukažte test nepřiměřeného dopadu napříč chráněnými a zranitelnými skupinami, zdokumentovaná data a známá omezení a sledování posunu, které testuje znovu, jak se populace mění. Odpověď by měla udělat z testování zkreslení rutinu a průběžnou činnost, ne jednorázové odškrtnutí před spuštěním, a měla by změnit váš optimalizační cíl tak, aby vážil škodu jednotlivcům, ne jen souhrnnou přesnost. Navrhujte pro případ selhání z pohledu zasaženého.

4. **Když inženýr soudí, že byste něco neměli stavět, nebo ne takhle, co se s tou námitkou skutečně stane?** Etika se stává skutečnou, jen když větu „tohle bychom neměli vydávat“ může někdo říct, aniž by tím ukončil kariéru, a ve velkém měřítku je člověk nejblíž škodě často ten nejméně zkušený v místnosti. Protilehlým tlakem je dodávka: vznesená námitka zpomaluje roadmapu a vedoucí pod termínem ji mohou brát jako obstrukci místo cenného signálu. Přineste doklad: jmenujte přesný kanál, který by inženýr použil, spočítejte, kolik obav se v minulém roce vzneslo, a vystopujte, co se kvůli nim změnilo, protože kanál, který nikdy nezastavil ani nepřetvořil práci, je ozdoba. U podniku nebo státního orgánu kanál navažte na jmenovaného vlastníka a zdokumentovaný přezkum, protože námitku, kterou nikdo není povinen vyslechnout, se nikdo neodváží vznést a škoda pak nejdřív vyplave jako veřejný skandál.

5. **Znáte environmentální a společenské náklady toho, co provozujete, a přetvořili byste nebo odmítli práci, jejíž škody převažují nad přínosy?** Software má fyzické i společenské náklady: datová centra, trénovací běhy a neúčinné systémy spotřebovávají skutečnou energii a účinky druhého řádu na práci, veřejnou diskusi a zranitelné skupiny jsou součástí skutečných nákladů systému. Napětí je v tom, že měření a snižování těchto nákladů soutěží s rychlostí funkcí a odmítnutí škodlivé práce znamená vzdát se tržeb, za které někdo odpovídá. Přineste doklad: energetickou nebo výpočetní stopu svých největších systémů, upřímný pohled na to, kdo nese následné účinky, a aspoň jeden konkrétní případ, kdy jste z těchto důvodů práci přetvořili nebo odmítli. V podnikovém nebo státním měřítku, kde vaše systémy utvářejí společnost, berte toto jako součást odpovědného stavění a stále víc věc regulace a očekávání veřejnosti, ne filantropii přišroubovanou k byznysu.

6. **Kolik se může člověk zvenčí skutečně dozvědět o tom, jak vaše závažné systémy rozhodují, a je zveřejnění vaším výchozím stavem, nebo výjimkou?** Transparentnost je místem, kde se veřejná důvěra získává, nebo ztrácí, protože lidé mají právo rozumět, jak se o nich rozhoduje, a ve veřejném sektoru je to právo často zákonem. Skutečným protitlakem je, že úplná otevřenost může umožnit zneužití a odhalit soukromá data, takže opravdovou otázkou je, kde vést čáru, ne zda vůbec zveřejňovat. Přineste doklad: u každého závažného systému ukažte, co zveřejňujete (účel, data a logiku v přiměřené úrovni), co zadržujete a z jakého konkrétního důvodu a zda vedle technického popisu stojí i popis srozumitelným jazykem. U státního orgánu zvažte mechanismus jako registr algoritmů oproti úzkým a obhajitelným výjimkám a ověřte, že vaše zveřejnění skutečně vysvětluje, a neinformuje jen technicky, zatímco zasaženému neříká nic.

## Pohled podle sektoru

**Startup.** S hrstkou lidí a krátkou přistávací dráhou etickou komisi neobsadíte, proto zabudujte levné a vysoce pákové návyky přímo do produktu: srozumitelný důvod u každého automatického zamítnutí, cestu k člověku na jedno kliknutí a přístupné formuláře od první obrazovky, protože je doplňovat později je pomalejší a horší. Vyberte jedno místo, kde váš software činí závažné rozhodnutí o člověku, a vysvětlení a nápravu udělejte správně tam, než škodu rozšíříte. Brát férovost a důstojnost jako požadavky při spuštění, ne pozdější leštění, teď stojí málo a ušetří vám pověst, kterou si brzy nemůžete dovolit ztratit.

**Malá firma.** Pravděpodobně nemáte specialistu na přístupnost ani férovost a rozpočet je těsný, proto se opřete o etiku zabudovanou v nástrojích, které kupujete: vybírejte dodavatele, kteří splňují WCAG, dokumentují, jak jejich automatické funkce rozhodují, a umožňují vám ponechat člověka ve smyčce. Svou vlastní povinnost rámujte jako otázku hygieny dat a důstojnosti: vězte, jaké osobní údaje držíte, sbírejte jen to, co potřebujete, a zajistěte, aby špatná automatická odpověď nenechala zákazníka bez možnosti se k vám dostat. Před podpisem po dodavatelích chtějte, aby ukázali svůj postoj k přístupnosti a zkreslení, místo abyste mezeru objevili po stížnosti.

**Podnik.** Ve velkém je problémem správa napříč mnoha týmy: sdílený standard toho, co se počítá jako závažné rozhodnutí, konzistentní brány testování přístupnosti a zkreslení a auditní stopa dokládající, že vysvětlení, lidský přezkum a náprava existují tam, kde musejí. Zřiďte etický přezkum, který blokuje vydání, místo školení, které nic nemění, na práci s přístupností a nepřiměřeným dopadem vyčleňte výslovný rozpočet a u nasazených modelů sledujte posun, aby férovost byla průběžná, ne jednorázové odškrtnutí. Jedinou konstrukční vadu berte jako opakovanou na milionech, protože ve vašem dosahu to tak je.

**Státní správa.** Pravidla zadávání zakázek, povinnosti transparentnosti a veřejná odpovědnost utvářejí každou volbu a občané se z vaší služby nemohou vyvázat odchodem ke konkurenci. Zveřejňujte, jak závažné systémy fungují, mechanismem jako registr algoritmů, od dodavatelů smluvně vyžadujte zveřejnění praxí s daty a známých omezení a každou veřejnou službu stavte podle standardů přístupnosti testovaných s uživateli s postižením, na pomalých připojeních a s mluvčími menšinových jazyků. Zaručte u každého závažného automatizovaného rozhodnutí právo na lidský přezkum a srozumitelné vysvětlení a konečná rozhodnutí, která musejí spočívat na odpovědném úředníkovi, z plné automatizace zcela vyjměte.

## Příklady

**Startup.** Tříčlenný fintechový startup stavějící automatizovanou úvěrovou funkci rozhodne, že férovost a důstojnost jsou požadavky, ne pozdější leštění. Před spuštěním otestují model na nepřiměřený dopad napříč skupinami, které umějí změřit, sepíší, jaká data používá a kde se mu nemá věřit, a zajistí, aby každý zamítnutý žadatel dostal důvod srozumitelným jazykem a cestu k člověku ze zakladatelů na jedno kliknutí. Registrační tok stavějí podle standardů přístupnosti od první obrazovky, protože dodatečné doplnění by bylo pomalejší a horší, a přidají rychlý kanál pro zvrácení rozhodnutí, aby se chybně zmrazený účet dal odmrazit v minutách, místo aby skutečný člověk zůstal na suchu.

**Podnik.** Banka nasazující automatizované úvěrové rozhodování bere férovost jako inženýrský požadavek. Před spuštěním testuje model na nepřiměřený dopad napříč chráněnými skupinami, dokumentuje data a jejich omezení a buduje zařízení pro vysvětlení, takže každý zamítnutý žadatel dostane srozumitelný důvod a jasnou cestu k lidskému přezkumu. Monitorovací proces sleduje posun a znovu testuje zkreslení, jak se populace mění. Když systém odhalování podvodů začal zmrazovat velké množství legitimních účtů, banka přidala rychlý kanál lidského přezkumu a změnila optimalizační cíl tak, aby vážil škodu zákazníkům. Tíseň chybně označených zákazníků brala jako skutečný náklad, ne přijatelnou statistiku.

**Státní správa.** Městská správa zveřejňuje registr algoritmů. Uvádí automatizované systémy, které město používá ve veřejných službách, a popisuje účel každého, data, na která se spoléhá, a jak lze rozhodnutí napadnout. Digitální služby města se stavějí podle standardů přístupnosti a testují s uživateli s postižením, na pomalých připojeních a s mluvčími menšinových jazyků, podle zásady, že služba, z níž se lidé nemohou vyvázat, musí fungovat pro každého. Každé závažné automatizované rozhodnutí nese právo na lidský přezkum a srozumitelné vysvětlení, takže si občané zachovají důstojnost i nápravu, když software státu rozhoduje o něčem z jejich života.

## Obchodní zdůvodnění: motivace, ROI a TCO

Obchodní zdůvodnění etiky a odpovědnosti stojí na důvěře, riziku a dosahu. Důvěra je trvanlivé aktivum. Organizace, jejichž systémy zacházejí s lidmi férově a transparentně, si získávají důvěru, díky níž je lidé ochotní je používat, a zejména veřejné instituce závisejí na legitimitě, kterou může rozbít jediný medializovaný neférový systém. Riziko je krátkodobý motor. Zkreslené, nepřístupné nebo neprůhledné systémy stále častěji nesou regulatorní sankce, soudní spory a reputační škodu, které mohou zastínit náklady odpovědného stavění. Dosah obojí zesiluje. V podnikovém nebo státním měřítku se jediné etické selhání opakuje na milionech a stává se titulkem.

Náklady přijetí jsou skutečné. Práce na přístupnosti, testování zkreslení, mechanismy vysvětlení a nápravy, přezkum s člověkem ve smyčce a návrhový čas na zvážení důsledků přidávají úsilí, zejména zpočátku. Cena *nepřijetí* je větší a stále méně volitelná: odpovědnost za diskriminaci, vyloučení velkých částí populace, které jste povinni sloužit, výdaje za dodatečné doplnění přístupnosti a odpovědnosti po spuštění a eroze důvěry, kterou je po ztrátě drahé a pomalé obnovit. Když argumentujete vedení, rámujte etiku jako řízení rizik a budování důvěry, ne jako altruismus. Zmiňte zpřísňující se regulatorní prostředí kolem [algoritmické odpovědnosti](https://en.wikipedia.org/wiki/Algorithmic_accountability) a přístupnosti. Zdůrazněte celkové náklady vlastnictví: odpovědně stavět od začátku je mnohem levnější než napravovat systém, který už ve velkém ublížil lidem. U veřejných institucí přidejte nejprostší argument: sloužit občanům férově je posláním, ne jeho omezením.

## Antivzory a úskalí

- **Etika jako odškrtnutí.** Jednorázový přezkum nebo školení, které nic nemění na tom, jak se systémy skutečně stavějí.
- **Dodatečné doplňování přístupnosti.** Brát přístupnost jako pozdní přídavek a dosáhnout horších a dražších výsledků než při jejím zabudování od začátku.
- **Neodpovědný algoritmus.** Závažná automatizovaná rozhodnutí bez vysvětlení, lidského přezkumu a cesty k napadení.
- **Optimalizace až ke krutosti.** Ladění jen na souhrnnou účinnost, dokud systém potichu netrýzní lidi na svých okrajích.
- **Předpojatost z nedbalosti.** Předpoklad, že systém je férový, protože nikdo neférovost neměl v úmyslu, aniž by se kdy otestoval.
- **„Počítač říká ne.“** Pracovníci v první linii a uživatelé, kteří nemají možnost zvrátit nebo zpochybnit automatické rozhodnutí, o němž vidí, že je špatné.
- **Navrhování pro sebejistého uživatele.** Stavět pro typického, připojeného a gramotného uživatele a všechny ostatní vyloučit, což u služeb, z nichž se lidé nemohou vyvázat, nelze obhájit.
- **Divadlo transparentnosti.** Zveřejňování neproniknutelných informací, které technicky informují, ale ve skutečnosti nic nevysvětlují.

## Model zralosti

**Úroveň 1: Zahájení.** Etika se neřeší, nebo jen reaktivně po skandálu. Přístupnost je ignorovaná nebo minimální. Automatizovaná rozhodnutí jsou neprůhledná, bez vysvětlení a bez nápravy. Zkreslení se nikdy netestuje a udržitelnost a společenský dopad se neberou v úvahu.

**Úroveň 2: Rozvoj.** Existuje kodex chování a některé standardy přístupnosti se dodržují, často pozdě. Medializovaná automatizovaná rozhodnutí mají nějaký lidský dohled, většina ne. Zkreslení se ověřuje občas, obavy lze vznést slabým procesem a praxe se mezi týmy hodně liší.

**Úroveň 3: Standardizace.** Etický přezkum je zdokumentovanou součástí vývojového procesu a vynucuje se napříč organizací. Přístupnost je zabudovaná v návrhu a testovaná se skutečnými uživateli. Závažná automatizovaná rozhodnutí ve výchozím stavu nesou vysvětlení, lidský přezkum a nápravu. Testování zkreslení a sledování posunu jsou rutinou, veřejné systémy zveřejňují, jak fungují, a udržitelnost se měří podle společného standardu.

**Úroveň 4: Řízení.** Organizace měří a řídí svůj etický postoj daty proti základním hodnotám: skóre shody s přístupností, metriky nepřiměřeného dopadu sledované napříč chráněnými skupinami v čase, míry nápravy a doba, než se u napadeného rozhodnutí ozve člověk, podíl závažných systémů se zveřejněnou dokumentací a energetická nebo výpočetní stopa hlavních systémů. Metriky podmiňují vydání, překročení prahu spouští vyšetřování a vedení přezkoumává čísla v pevném rytmu, místo aby předpokládalo, že se praxe dodržují.

**Úroveň 5: Orchestrace.** Odpovědnost je zakotvená v tom, jak organizace staví a přizpůsobuje se. Přístupnost a rovnost jsou nepřekročitelné výchozí hodnoty ověřené pro celou obsluhovanou populaci, algoritmická odpovědnost (transparentnost, testování férovosti, náprava, lidský dohled) je standardem a průběžně se sleduje a etické obavy jsou ceněným signálem, který práci přetváří nebo zastavuje. Organizace bere důvěru, férovost a důstojnost jako jádro svého poslání, integruje etiku s rozhodnutími o produktu, rizicích a nákupu a s vývojem očekávání a dokladů systémy znovu vymezuje nebo vyřazuje.

## Náměty k diskusi

- Kde vede čára mezi rozhodnutími, která mohou být plně automatizovaná, a těmi, která musejí ponechat člověka smysluplně ve smyčce?
- Kolik algoritmické transparentnosti stačí a jak zveřejňovat smysluplně, aniž by se umožnilo zneužití nebo porušilo soukromí?
- Kdo odpovídá, když automatizovaný systém někomu ublíží: inženýr, manažer, organizace, nebo dodavatel?
- Jak udělat vznášení etické námitky skutečně bezpečným, ne kariéru omezujícím?
- Jaké povinnosti má organizace vůči uživatelům, pro které nenavrhovala, a jak daleko musí sahat rovnost?
- Jak by se měly environmentální náklady výpočtů promítat do architektonických a produktových rozhodnutí?

## Hlavní poznatky

- Když software činí závažná rozhodnutí o lidech, jeho tvůrci odpovídají za to, co dělá, nejen za to, zda splňuje specifikaci.
- Přístupnost a rovnost jsou povinnosti a jejich absence je vada, ne volitelná vylepšení, zejména u služeb, z nichž se lidé nemohou vyvázat.
- Závažná automatizovaná rozhodnutí vyžadují vysvětlení, lidský přezkum, nápravu a průběžné testování zkreslení; odpovědnost zabudujte do návrhu, nedeklarujte ji dodatečně.
- Účinnost optimalizovaná bez ohledu na férovost může být potichu krutá; navrhujte pro individuální případ selhání, nejen pro celek.
- Ve veřejném sektoru by transparentnost fungování algoritmických systémů měla být výchozím stavem a utajení úzkou výjimkou.
- Obchodním zdůvodněním je důvěra a riziko: odpovědně stavět od začátku je mnohem levnější než napravovat škodu ve velkém a pro veřejné instituce je férovost posláním.

## Reference a další četba

- ACM/IEEE-CS, *Software Engineering Code of Ethics and Professional Practice*
- ACM, *Code of Ethics and Professional Conduct*
- Cathy O'Neil, *Weapons of Maths Destruction*
- Virginia Eubanks, *Automating Inequality*
- Safiya Umoja Noble, *Algorithms of Oppression*
- Ruha Benjamin, *Race After Technology*
- Batya Friedman and David G. Hendry, *Value Sensitive Design*
- World Wide Web Consortium (W3C), *Web Content Accessibility Guidelines (WCAG)*
- NIST, *AI Risk Management Framework*
- OECD, *Principles on Artificial Intelligence*
- European Union, *General Data Protection Regulation (GDPR)* and the *AI Act*
- UK Government, *Data Ethics Framework* and the *Algorithmic Transparency Recording Standard*
