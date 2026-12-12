# 2.20 Zpracování chyb a vzorce odolnosti

## Přehled a motivace

Každý program, který napíšete, selže. Zaplní se disk, spadne síť, služba vyprší, volající pošle nesmysl, závislost vrátí něco, o čem dokumentace nikdy nemluvila. Otázka nikdy nezní, zda selhání nastane, ale zda ho váš kód potká s plánem, nebo s překvapením. Zpracování chyb je řemeslo rozhodování, řádek po řádku a funkci po funkci, co váš kód udělá, když svět nespolupracuje. Je to nejméně okouzlující část konstrukce a ta, která víc než jakákoli funkce rozhoduje, zda lidé vašemu systému věří.

Tato kapitola je o odolnosti na úrovni kódu a komponent: o volbách uvnitř funkce, modulu nebo API. Doplňuje kapitolu 3.5, která pokrývá odolnost na úrovni systému (vyvažování zátěže, replikaci, převzetí služeb napříč službami). Kapitola 3.5 drží celou platformu na nohou, když zhasne region; tato kapitola brání, aby jediný požadavek poškodil vaše data nebo zmizel beze stopy. Obě se navzájem posilují. Circuit breaker v architektuře znamená málo, když kód za ním polyká výjimky, a obranná funkce vás nezachrání, když okolní systém nemá redundanci. Tato kapitola také staví na kapitole 2.9 (konstrukce softwaru), kde bylo zpracování chyb jednou disciplínou z mnoha; tady se stává celým tématem.

U velkých týmů je cenou konzistence. Když stovky inženýrů zpracovávají chyby stovkami různých způsobů, každá služba je hlavolam a každý incident vykopávky. V podnikovém prostředí tato nekonzistence zvyšuje náklady každého auditu a integrace. Ve státní správě a dalších systémech s vysokými sázkami jsou sázky ostřejší: správnost, bezpečné selhání a jasná auditní stopa nejsou funkce, které přidáte později, ale vlastnosti, které systém musí mít od prvního commitu. Systém dávek, který potichu počítá špatně, nebo systém záznamů, který ztratí selhání bez zalogování, není jen chybový. Je nedůvěryhodný způsobem, který rozežírá instituci za ním.

## Klíčové zásady

- Rozlišujte chyby, závady a selhání a každé zpracujte ve správné vrstvě.
- Mezi fail-fast a fail-safe volte záměrně podle kontextu, nikdy náhodou.
- Smlouvu o zpracování chyb každé funkce a API učiňte výslovnou a poctivou.
- Validujte na hranicích; uvnitř datům věřte; braňte se bez paranoie.
- Chybu nikdy tiše nepolykejte; vyneste ji na povrch, zabalte ji nebo ji záměrně zpracujte.
- Opakované pokusy udělejte bezpečné idempotencí, vypršením, odstupem a náhodným rozptylem.
- Chybové cestě věnujte stejnou návrhovou pozornost jako šťastné.

## Doporučení

### Rozlišujte chyby, závady a selhání

Nedbalý slovník plodí nedbalé zpracování, proto začněte jasnými pojmy. Závada (fault) je vada v systému: chyba v kódu, špatná konfigurace, nefunkční závislost. Chyba (error) je nesprávný vnitřní stav, který závada vyvolá: null tam, kde má být hodnota, zůstatek, který už nesedí. Selhání (failure) je to, co vidí vnější pozorovatel: požadavek vrátí špatnou odpověď, nebo žádnou. Jedna závada může způsobit mnoho chyb a mnoho chyb lze zachytit dřív, než se z některé stane viditelné selhání. Celý smysl zpracování chyb je tento řetěz přerušit, zachytit chybu dřív, než se stane selháním, které zažije uživatel nebo auditor.

Tento slovník také říká, kde jednat. Závady se řeší při revizi, testování a konfiguraci. Chyby se řeší za běhu vzorci z této kapitoly. Selhání řeší observabilita (kapitola 9.2) a odolnost na úrovni systému z kapitoly 3.5. Když tým tato slova sdílí, rozbory incidentů se zostří: přesně řeknete, kde se měl řetěz přerušit a nepřerušil, místo dohadování, co bylo „ta chyba“.

### Mezi fail-fast a fail-safe volte podle kontextu

[Fail-fast](https://en.wikipedia.org/wiki/Fail-fast_system) znamená zastavit v okamžiku, kdy je něco špatně, odmítnout pokračovat na špatném stavu, aby problém vyšel najevo hlasitě a blízko své příčiny. Fail-safe znamená degradovat do známého neškodného stavu a dál poskytovat, co bezpečně lze. Ani jedno není univerzálně správné a dovedností je volit podle kontextu. Při vývoji a na vnitřních hranicích je fail-fast vaším přítelem: program, který se zastaví při porušeném invariantu, vám podá krátký stack trace místo dlouhé záhady. V produkci na okrajích uživatelského systému často vyhrává fail-safe: panel doporučení, který nevrátí nic, je lepší než pokladna, která se nenačte.

Rozhodněte to záměrně pro každou hranici a rozhodnutí zapište. Komponenta řízení letu nebo zdravotnického zařízení selže bezpečně do definovaného stavu, protože pokračování s poškozenými daty by mohlo někomu ublížit. Zaúčtování do účetní knihy selže rychle, protože zaúčtovat špatnou položku je horší než nezaúčtovat žádnou. Špatné spárování je nebezpečné oběma směry: fail-safe tam, kde jste potřebovali fail-fast, skrývá poškození a fail-fast tam, kde jste potřebovali fail-safe, mění kosmetickou škytavku ve výpadek.

### Vyberte mechanismus signalizace chyb a používejte ho konzistentně

Jazyky dávají dva široké způsoby, jak signalizovat, že se něco pokazilo. [Zpracování výjimek](https://en.wikipedia.org/wiki/Exception_handling) vyhodí objekt nahoru po zásobníku volání, dokud ho nějaký handler nezachytí, a odděluje chybovou cestu od hlavní logiky. Alternativou jsou výslovné chybové hodnoty: funkce vrací výsledek i chybu a volající musí zkontrolovat obojí. Mnoho moderních jazyků to druhé formalizuje [typem Result](https://en.wikipedia.org/wiki/Result_type), často zvaným Result nebo Either, který volajícího nutí rozbalit úspěch nebo selhání, než hodnotu použije. Každý přístup má cenu. Výjimky udržují šťastnou cestu čistou, ale mohou skrývat tok řízení a lákají vývojáře k blokům „zachytit vše“, které mažou informace. Výslovné výsledky dělají každé selhání viditelným v typové signatuře, ale přidávají obřadnost a lze je ignorovat, pokud jazyk kontrolu nevynucuje.

Správná odpověď se týká méně toho, který mechanismus, a víc konzistence a poctivosti. Vyberte idiom, který přeje váš jazyk a ekosystém, a uplatňujte ho jednotně napříč službami, aby čtenář vždy věděl, jak selhání putuje. Výjimky si nechte pro skutečně výjimečné stavy, ne pro běžný tok řízení jako „uživatel nenalezen“, který lze lépe modelovat jako běžný výsledek. Ať zvolíte cokoli, nikdy nedovolte, aby se selhání stalo neviditelným: nezkontrolovaná chybová hodnota je stejně nebezpečná jako prázdný blok catch. Ve velké kódové bázi poráží psaná konvence spolu s linterem, který označuje ignorované chyby, preferenci kteréhokoli jednotlivce.

### Smlouvu o zpracování chyb učiňte výslovnou

Každá funkce a každé API má smlouvu o zpracování chyb, ať ji někdo sepsal, nebo ne. Odpovídá: co se tu může pokazit, jak se to dozvíte a co je zaručeno o stavu, když se to stane? Tuto smlouvu učiňte výslovnou. Zdokumentujte, které chyby může funkce vrátit nebo vyhodit, odlište zotavitelné chyby (volající může rozumně zopakovat nebo zvolit náhradu) od nezotavitelných (volající je neopraví a měl by je předat dál nebo přerušit) a uveďte, zda funkce při selhání nechá stav beze změny. Tato poslední vlastnost, někdy nazývaná silná záruka výjimek, znamená, že neúspěšné volání jako by se nikdy nestalo, a právě to dovolí volajícímu bezpečně zopakovat.

U veřejného nebo mezitýmového API je tato smlouva součástí rozhraní, stejně skutečnou jako typy parametrů. Navrhněte malou stabilní taxonomii chyb: ohraničenou sadu kategorií jako chyba validace, nenalezeno, konflikt, neautorizováno, nedostupná závislost a vnitřní chyba. Volající pak větví podle kategorie, aniž by rozebíral řetězce. Jasná taxonomie dělá zpracování chyb skládatelným napříč mnoha službami a selhání auditovatelnými, protože každé se mapuje na známý pojmenovaný druh.

### Validujte na hranicích a braňte se bez paranoie

S daty, která překračují hranici důvěry (síťový požadavek, soubor, uživatelský vstup, zpráva z jiné služby), zacházejte jako s nepřátelskými, dokud nejsou zvalidována, a validujte je na hranici, jednou a důkladně. To je [obranné programování](https://en.wikipedia.org/wiki/Defensive_programming) uplatněné s úsudkem. Uvnitř modulu, jehož vstupy jste už zvalidovali, nadbytečné kontroly na každém řádku skrývají logiku a potlačují právě ta selhání, která byste chtěli vidět. Kázeň zní: tvrdě se braňte na okrajích, uvnitř věřte. Validujte strukturu, rozsahy a invarianty tam, kde data vstupují, převeďte je do typů, které činí nepřípustné stavy nevyjádřitelnými, a vnitřnímu kódu dovolte předpokládat, že pracuje s čistými daty.

Paranoia má skutečnou cenu. Kód zadušený kontrolami na null a obrannými větvemi se hůř čte a, hůř, často mění jasné selhání v tiché pokrčení rameny a vrátí výchozí hodnotu tam, kde měl spustit poplach. Obrannost, která maskuje chyby, není bezpečí, ale odklad.

### Opakované pokusy udělejte bezpečné, ohraničené a zdvořilé

Mnoho závad je přechodných: chvilkový výpadek sítě, restartující se služba, krátké soupeření o zámek. V jakémkoli distribuovaném systému (kapitola 3.3) jsou tato částečná selhání běžným případem, ne výjimkou. Opakování je přirozená reakce, ale naivní smyčka opakování je nabitá zbraň. Za prvé, opakovanou operaci udělejte [idempotentní](https://en.wikipedia.org/wiki/Idempotence), tedy takovou, že provedená dvakrát má stejný účinek jako jednou. Bez idempotence může opakování po vypršení strhnout peníze z karty dvakrát nebo vytvořit dva záznamy, protože nepoznáte, zda první pokus selhal, nebo se jen ztratilo jeho potvrzení. U zápisů používejte idempotentní klíče, aby příjemce rozpoznal a deduplikoval opakování.

Za druhé dejte každému vzdálenému volání vypršení, aby zaseknutá závislost nemohla zaseknout vás. Za třetí opakování rozestupujte [exponenciálním odstupem](https://en.wikipedia.org/wiki/Exponential_backoff), tedy s každým pokusem zdvojnásobte čekání, a přidejte náhodný rozptyl (jitter, malé náhodné zpoždění), aby se tisíc klientů zotavujících se najednou nesynchronizovalo do tlačenice, která zotavující se službu srazí zpět. Za čtvrté zastropujte počet opakování i celkový čas a pak to vlídně vzdejte. Opakování bez mezí, odstupu, rozptylu a idempotence je jeden z nejběžnějších způsobů, jak se malá škytavka stane výpadkem, který si způsobíte sami.

### V kódu přidejte circuit breakery, přepážky a vlídnou degradaci

Je-li závislost skutečně mimo provoz, opakování jen plýtvá úsilím a prohlubuje jámu. [Circuit breaker](https://en.wikipedia.org/wiki/Circuit_breaker_design_pattern) sleduje míru selhání volání závislosti a, jakmile selhání překročí práh, „rozepne“ se a po dobu chladnutí selhává okamžitě místo čekání na odsouzená volání. Po chladnutí pustí zkušební volání a znovu sepne, pokud se závislost zotavila. Chrání tím vaše volající (rychlá a předvídatelná selhání místo nakupených vypršení) i churavějící závislost (prostor k zotavení). Vzor přepážky (bulkhead), pojmenovaný po vodotěsných oddílech lodi, izoluje zdroje, aby jedna zahlcená závislost nespotřebovala všechna vlákna nebo spojení a nepotopila celý proces; každé závislosti dáte vlastní ohraničený pool.

Tyto vzorce se párují s vlídnou degradací na úrovni kódu: když je nedostupná nepodstatná závislost, vraťte omezený, ale užitečný výsledek místo chyby. Ukažte data z cache s poznámkou o zastarání, skryjte panel personalizace, zařaďte zápis do fronty na později. Je to místní doplněk odolnosti na úrovni systému z kapitoly 3.5: architektura poskytuje redundanci napříč stroji a váš kód rozumné chování, když kus chybí.

### Chyby zabalujte s kontextem a nikdy je nepolykejte

Chyba znějící „spojení odmítnuto“ o deset vrstev výš, než vznikla, je téměř k ničemu. Jak chyba putuje nahoru, zabalte ji do kontextu: co jste se snažili udělat, kterou entitu nebo požadavek, kterou závislost, a zachovejte původní příčinu, aby se kořen neztratil. Dobré jazyky a knihovny takové řetězení chyb podporují přímo. Cílem je, aby jediný řádek logu řekl pohotovostnímu inženýrovi, co selhalo, při jaké operaci a pro jaký vstup. To je surovina pro observabilitu z kapitoly 9.2 a ladění z kapitoly 2.15.

Smrtelným hříchem je chybu spolknout: prázdný blok catch, ignorovanou návratovou hodnotu, `catch`, který zaloguje na úrovni debug a pokračuje, jako by se nic nestalo. Spolknutá chyba nezmizí; později se znovu vynoří jako poškozená data nebo nevysvětlitelná vada, už odtržená od své příčiny. Každá chyba musí potkat jeden ze tří osudů: zpracovat ji (zotavit se nebo degradovat), zabalit a předat dál, nebo ji na vrcholu zásobníku zalogovat s plným kontextem a selhat. Zachytíte-li chybu a neuděláte nic z toho, rozhodli jste se skrýt budoucí incident před svým budoucím já.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Výjimky | Čistá šťastná cesta; těžké ignorovat, jsou-li nezkontrolované | Skrytý tok řízení; lákají k plošnému mazání informací |
| Výslovné chybové hodnoty / typy Result | Selhání viditelné v signatuře; nutí zpracovat | Víc obřadnosti; bez vymáhání lze ignorovat |
| Fail-fast | Chyby vynáší hlasitě, blízko příčiny | Špatný uživatelský zážitek, použito na okraji |
| Fail-safe | Dál obsluhuje; chrání uživatele a data | Může maskovat poškození tam, kde bylo třeba fail-fast |
| Opakování s odstupem | Automaticky přestojí přechodné závady | Bez idempotence zesiluje zátěž a zdvojuje zápisy |
| Circuit breaker | Rychlá selhání; nechává závislosti zotavit | Přidaný stav a ladění; může maskovat trvalý problém |
| Obranná validace na hranicích | Chytá špatná data brzy, jednou, hlasitě | Přehnaná zanáší logiku a skrývá skutečná selhání |

Ústředním napětím je viditelnost proti šumu. Zpracujete-li chyby příliš tiše, skryjete problémy, dokud nejsou drahé; zpracujete-li je příliš hlasitě a všude, utopíte signál v obřadnosti a zamaskujete selhání, na nichž záleží. Vyřešte to umístěním a záměrem. Na hranicích, kde vstupují špatná data a selhání závislostí, buďte hlasití a přísní. Uvnitř, kde jsou vstupy už čisté, buďte tiší a důvěřiví. O fail-fast proti fail-safe rozhodněte pro každou hranici a zapište to. Cílem je kód, v němž má každé selhání právě jednoho jasného vlastníka a jeden jasný osud a nic nepadá potichu mezi prsty.

## Otázky k diskusi s týmem

1. **Máme napříč službami jednu sdílenou taxonomii chyb a konvenci zpracování, nebo si každý tým improvizuje?** Ve velkém týmu je to rozdíl mezi selháními, která se skládají, a selháními, která matou. Když jedna služba vrací u validačního problému HTTP 500, jiná vyhazuje typovanou výjimku a třetí vrací null, každá integrace je vyjednávání a každý incident překladatelské cvičení. Přineste příklady téhož logického selhání, třeba „záznam nenalezen“, jak se projeví ve třech vašich službách, a podívejte se, jak různě ho signalizují. Odpovědí by měl být psaný standard: ohraničená sada kategorií chyb, konzistentní způsob signalizace a linter nebo kontrolní seznam revizí, který ho vymáhá. Konzistence se tu vyplácí při každé budoucí integraci, auditu i pohotovosti.

2. **Zvolili jsme pro každou kritickou hranici záměrně fail-fast, nebo fail-safe a odpovídá kód té volbě?** Většina týmů toto rozhodnutí nikdy výslovně neudělala, takže ho za ně udělal ten, kdo kód napsal první, a nekonzistentně. Protilehlé ohledy jsou skutečné: fail-safe udržuje uživatele obsloužené, ale může dovolit šíření poškození, zatímco fail-fast chrání data, ale může z drobného výpadku závislosti udělat viditelné selhání. Přineste historii incidentů a u několika nejhorších se ptejte, zda kód selhal tak, jak byste si vybrali, kdybyste byli dotázáni předem. Dokladem, který chcete, je mapa hranic se záměrným štítkem na každé, zvlášť tam, kde jde o peníze, bezpečnost nebo záznamy občanů. Kde si štítek a kód odporují, našli jste příští opravu.

3. **Kdy jsme naposledy záměrně procvičili chybovou cestu a chovala se podle návrhu?** Chybová cesta bývá nejméně testovaný kód, který vlastníte, a přitom se tam důvěra získává nebo ztrácí a tvrzení „selháváme bezpečně“ nedoložíte, pokud jste to nikdy neviděli. Smyčka opakování bez idempotence, circuit breaker se špatným prahem, spolknutá výjimka ve zřídka projité větvi: to se skrývá, dokud to nenajde skutečný incident za vás. Přineste výsledky záměrného vstřikování selhání (zabité závislosti, vyvolaného vypršení, poškozeného obsahu) do realistického prostředí. Plynoucím krokem je udělat ze vstřikování selhání rutinu, aby se zotavení, degradace a bezpečné selhání ověřovaly průběžně, ne aby se v ně jen doufalo. Každá chybová cesta, kterou jste nikdy nespustili, je netestovaný slib.

4. **Které naše zápisové operace jsou idempotentní a kde by opakování po ztraceném potvrzení zdvojilo skutečný účinek, například platbu nebo záznam?** Opakování je nejběžnější reflex odolnosti a, je-li prováděn nedbale, nejběžnější způsob, jak se přechodná porucha změní ve zdvojené peníze nebo data. Ve velkém týmu žije logika opakování často ve sdílených klientech, middlewaru i jednotlivých službách naráz, takže jediný zápis se může opakovat na několika vrstvách a celkové chování nevlastní nikdo. Protilehlým tahem je, že idempotentní klíče, deduplikace a ukládání výsledků požadavků přidávají úložiště i kód a týmy pod tlakem dodávek je vynechávají u zápisů, které mylně považují za bezpečné. Přineste soupis externě viditelných zápisů s vyznačením, zda nese idempotentní klíč a jak příjemce rozpozná a deduplikuje opakování. V podnikovém a státním prostředí nejdřív označte ty, které pohybují penězi nebo mění záznam občana, protože dvojitá platba nebo zdvojená dávka je nález auditu a někdy právní expozice, ne jen vada.

5. **Pocházejí naše vypršení, circuit breakery a přepážky z jedné sdílené otestované knihovny, nebo si je každý tým vyrábí sám?** Tyto vzorce se snadno popisují a snadno nenápadně pokazí: chybějící vypršení, práh breakeru, který se nikdy nespustí, pool spojení dimenzovaný tak, že jedna pomalá závislost vyhladoví celý proces. Když je každý tým implementuje znovu, hromadíte mnoho lehce rozbitých kopií a žádné jediné místo, kde vadu opravit, jakmile ji najdete. Protilehlým ohledem je, že sdílená knihovna vnucuje společné rozhraní a kadenci aktualizací a týmy s neobvyklými běhovými prostředími nebo nároky na latenci se mohou bránit nebo ji obcházet. Přineste přehled, kolik různých implementací opakování a breakerů skutečně běží v produkci a které služby nemají na odchozích voláních žádné vypršení. U velkého podniku nebo úřadu dává prověřená sdílená knihovna bezpečnostním recenzentům a auditorům k certifikaci jednu komponentu místo desítek, což snižuje náklady každé revize.

6. **Kdyby se v noci stal incident, dokázal by kterýkoli pohotovostní inženýr ho vystopovat z jediného řádku logu a auditor později vidět každé selhání, které systém zaznamenal?** Zabalená, kategorizovaná a dobře zalogovaná chyba je rozdíl mezi desetiminutovou diagnózou a půlnočním vykopáváním a spolknutá je budoucí incident, který jste před sebou skryli. Ve velkém týmu selhání procházejí mnoha skoky mezi službami, takže hodnota plyne z konzistentního kontextu a korelačních identifikátorů, které ty skoky přežijí, ne z píle jediného týmu. Protilehlým napětím je náklad a šum: zalogujete-li všechno, utopíte signál a platíte za uložení; zalogujete-li příliš málo, nezrekonstruujete, co se stalo. Přineste skutečné nedávné selhání a projděte jeho stopu od začátku do konce a zapište každý skok, kde se kontext ztratil nebo byla chyba zachycena a zahozena. V regulovaných a státních systémech to berte jako vlastnost souladu, protože neauditovatelné selhání nebo rozhodnutí, které po letech neumíte vysvětlit, je právní expozice, ne jen provozní mezera.

## Pohled podle sektoru

**Startup.** S hrstkou inženýrů a bez rezervy utraťte rozpočet na zpracování chyb tam, kde selhání stojí zákazníka nebo data: dejte vypršení na každé odchozí volání, zápisy pohybující penězi udělejte idempotentní a přidejte lint pravidlo proti ignorovaným chybám. Propracovaný framework vynechte; typ Result pro jádrové funkce a vlídná degradace u nekritických závislostí koupí většinu bezpečnosti za pár dní práce. Při vývoji selhávejte rychle, aby chyby vyšly hlasitě, a odolejte pokušení psát circuit breaker dřív, než máte závislost, která ho skutečně vyžaduje.

**Malá firma.** Bez specialisty na odolnost a s těsným rozpočtem se opřete o to, co vám jazyk, framework a poskytovatel cloudu už dávají, místo stavění vzorců od nuly: spravované fronty, opakování na straně poskytovatele a vypršení v knihovnách pokryjí víc, než většina týmů čeká. Rozhodnutí rámujte jako koupit, nebo postavit a kupte všude, kde zralá závislost opakování, odstup a idempotenci vyřídí za vás. Vzácnou pozornost soustřeďte na jednu dvě hranice, kde by špatná nebo ztracená transakce skutečně bolela, a zajistěte, aby selhaly bezpečně a zanechaly stopu.

**Podnik.** Napříč mnoha týmy je cenou konzistence: jedna sdílená taxonomie chyb, společná knihovna pro vypršení, opakování, circuit breakery a přepážky a linter s kontrolním seznamem revizí, který je vymáhá v pipeline. Každou chybu veďte do jednotné platformy observability s korelačními identifikátory, aby selhání šlo sledovat napříč skoky mezi službami, a rozhodnutí fail-fast, nebo fail-safe standardizujte pro každou hranici, aby audit našel zdokumentovaný a obhajitelný vzorec místo roztroušených místních zvyků. Sdílenou knihovnu řiďte jako skutečný produkt, protože vada opravená v ní jednou je vada opravená všude.

**Státní správa.** Správnost, bezpečné selhání a trvalá auditní stopa jsou povinnosti, ne preference. Při každém porušeném invariantu, který se týká peněz nebo nároku, selhávejte rychle, každý vstup od občana validujte na hranici a každé selhání zapisujte do neměnného logu s dostatkem kontextu, aby rozhodnutí šlo vysvětlit a přezkoumat po letech. Nákup a dlouhé životnosti systémů znamenají, že chybové smlouvy musejí být zdokumentované, aby je úředníci mohli udržovat dlouho po odchodu původních autorů, a jakákoli komponenta dodavatele musí své chování při selhání odhalit, ne ho skrývat za neprůhledným rozhraním.

## Příklady

**Startup.** Čtyřčlenný startup dodá aplikaci, která volá platebního poskytovatele třetí strany a e-mailovou službu. Zpočátku přidají naivní smyčku opakování a vzápětí zákazníkovi strhnou platbu dvakrát, když vypršení zakryje úspěšnou transakci. Oprava učí lekci: přidají idempotentní klíče ke každému zápisu, vypršení na každé odchozí volání a přejdou na exponenciální odstup s rozptylem. U funkcí jádra služby přijmou typ Result, aby bylo selhání vidět v signatuře, a lint pravidlo označuje každou ignorovanou chybu. Když selže odesílání e-mailu, pokladna vlídně degraduje a zprávu zařadí do fronty, místo aby zablokovala prodej. Kázeň stojí pár dní a ušetří jim třídu incidentů, která by stála mnohem víc na vrácených penězích a důvěře.

**Podnik.** Globální logistická firma provozuje stovky služeb a zpracování chyb napříč všemi standardizuje. Každá služba mapuje selhání na sdílenou taxonomii (validace, nenalezeno, konflikt, nedostupná závislost, vnitřní), takže volající větví podle kategorie, místo aby rozebírali zprávy. Společná knihovna poskytuje circuit breakery, ohraničená opakování s odstupem a rozptylem a pooly spojení s přepážkami, takže nikdo tyto vzorce nevyrábí ručně a špatně. Každá chyba se zaloguje s korelačním kontextem, který napájí platformu observability z kapitoly 9.2, takže pohotovostní inženýr sleduje selhání napříč službami z jediného řádku. Protože je standard jednotný a vymáhaný v pipeline, inženýři se s jistotou pohybují v neznámých službách a auditoři vidí, že každé selhání se zaznamenává, kategorizuje a dá vystopovat.

**Státní správa.** Národní agentura dávek staví systém nároků a plateb, kde špatná odpověď může někomu odepřít peníze na nájem nebo přeplatit z veřejné pokladny. Správnost a bezpečné selhání jsou nepřekročitelné, takže kód rychle selže při každém porušeném finančním invariantu: výpočet, který nesedí, raději odmítne zaúčtovat, než aby zaúčtoval špatné číslo. Každý vstup od občana se validuje na hranici a nepřípustné stavy jsou v doménových typech nevyjádřitelné. Každé selhání se zapíše do neměnného auditního logu s plným kontextem, což splňuje zákonný požadavek, aby rozhodnutí šla vysvětlit a přezkoumat po letech. Kde je nedostupná nekritická závislost, například náhled dokumentu, systém vlídně degraduje, aby referent mohl žádost dál zpracovat. Noví úředníci zdědí kód se zdokumentovanými chybovými smlouvami, takže ho mohou bezpečně udržovat dlouho poté, co původní autoři odešli.

## Obchodní zdůvodnění: motivace, ROI a TCO

Výnos z ukázněného zpracování chyb se projeví jako méně incidentů, kratší a levnější. Většina produkčních výpadků není exotická; vede ke spolknuté výjimce, chybějícímu vypršení, bouři opakování nebo hranici, která věřila datům, jež měla zvalidovat. Každému z toho lze vzorci z této kapitoly předejít a každý odvrácený incident ušetří nejen přímou cenu výpadku, ale i skládající se náklady nouzové reakce, odchodu zákazníků a vyšetřování. Protože zabalenou a dobře zalogovanou chybu lze diagnostikovat za minuty místo hodin, klesá průměrná doba zotavení a s ní i míra selhání změn, protože inženýři se přestanou chybové cesty bát.

Náklad na zavedení je skromný a většinou jednorázový. Sepíšete taxonomii chyb, poskytnete sdílenou knihovnu pro opakování a circuit breakery, aby je týmy neznovuvynalézaly špatně, přidáte lint pravidla proti ignorovaným chybám a vybudujete zvyk vstřikovat selhání. Cena zanedbání se potichu skládá: spolknuté chyby narůstají v poškozená data, která se draze rozmotávají, a nekonzistentní zpracování násobí náklady každé integrace a auditu. V regulovaném a státním prostředí je neauditovatelné selhání expozice v souladu a právní, ne jen inženýrský problém. Argument vedení předložte tak, že kázeň ve zpracování chyb propojíte s metrikami, které už sleduje: četností incidentů, průměrnou dobou zotavení, mírou selhání změn a nálezy auditu.

## Antivzory a úskalí

- **Tiché polykání:** prázdné bloky catch a ignorované návratové hodnoty, které mění selhání v opožděnou, odtrženou záhadu.
- **Plošné mazání:** široký `catch`, který zaloguje obecnou zprávu a zahodí původní chybu i s kontextem.
- **Opakování bez idempotence:** opětovné spuštění neidempotentních zápisů po vypršení, dvojité strhávání nebo zdvojené záznamy.
- **Bouře opakování:** žádný odstup, rozptyl ani strop, takže se klienti synchronizují a zotavující se závislost srazí zpět.
- **Žádná vypršení:** neohraničená vzdálená volání, která dovolí jedné zaseknuté závislosti vyčerpat vlákna a zmrazit celý proces.
- **Výjimky jako tok řízení:** vyhazování a zachytávání běžných výsledků jako „nenalezeno“, skrývání logiky a zpomalování kódu.
- **Obranná paranoia:** kontroly na každém řádku, které zahrabou logiku a mění skutečná selhání v tiché výchozí hodnoty.
- **Řetězcově typované chyby:** volající rozebírají text chybové zprávy, protože není stabilní kategorizovaná taxonomie k větvení.
- **Fail-safe tam, kde bylo třeba fail-fast:** pokračování s poškozeným stavem v systému, kde je špatná odpověď horší než žádná.

## Model zralosti

- **Úroveň 1 (Zahájení):** Zpracování chyb je nahodilé a reaktivní, rozhoduje každý vývojář. Prázdné bloky catch a ignorované návraty jsou běžné, opakování naivní, vypršení chybí a selhání se vynořují jako poškozená data nebo záhadné vady bez konzistentního logování.
- **Úroveň 2 (Rozvoj):** Týmy přijímají základní praxe, ale nekonzistentně. Chyby se logují s trochou kontextu, zjevné polykání revize odrazuje a existují vypršení a jednoduchá opakování, ale konvence se mezi službami liší, idempotence je nesouvislá a chybová cesta se testuje zřídka.
- **Úroveň 3 (Standardizace):** Sdílená taxonomie chyb a konvence zpracování jsou zdokumentovány a vymáhány v celé organizaci. Validace na hranicích, idempotentní opakování s odstupem a rozptylem, circuit breakery, přepážky a zabalování chyb jsou standardem poskytovaným společnými knihovnami a každá chyba napájí jednotnou pipeline observability.
- **Úroveň 4 (Řízení):** Chování zpracování chyb se měří proti základním hodnotám a řídí daty. Po službách se sledují míry opakování, rozepnutí circuit breakerů, počty vypršení, nálezy spolknutých chyb ze statické analýzy, průměrná doba zotavení a míra selhání změn; prahy breakerů a vypršení se ladí podle pozorované latence a dat o selháních místo hádání; vstřikování selhání běží podle plánu; a týmy tyto metriky přezkoumávají, aby chytily regrese a každou volbu fail-fast, nebo fail-safe podložily doklady.
- **Úroveň 5 (Orchestrace):** Odolnost je začleněná do dodávek a plánování rizik a průběžně se zlepšuje. Taxonomie, sdílené knihovny a standardy se vyvíjejí z každého incidentu, chaotické experimenty a vstřikování selhání jsou rutinou a organizace přizpůsobuje vypršení, prahy breakerů, strategie degradace a rozhodnutí o hranicích, jak se mění provoz, závislosti a obraz rizik.

## Náměty k diskusi

1. Kde se v kódové bázi dnes chyba polyká a jak byste poznali, že se mýlíte, když tvrdíte, že ne?
2. Které zápisové operace jsou idempotentní a které by se vykonaly dvakrát, kdyby se po ztraceném potvrzení spustilo opakování?
3. Měl by „uživatel nenalezen“ být výjimka, chybová hodnota, nebo běžný výsledek a odpovídá na to tým konzistentně?
4. Jaké je skutečné pravidlo, kde probíhá validace, a umíte ukázat na hranici, která věří datům, jimž by neměla?
5. Jak rozhodujete o prahu a době chladnutí circuit breakeru a jak byste poznali, že současné nastavení je špatné?
6. Kdyby auditor chtěl vidět každé selhání, které systém minulý měsíc zažil, dokázali byste ho vyrobit, kategorizované a s kontextem?

## Hlavní poznatky

- Rozlišujte závady, chyby a selhání a řetěz přerušte dřív, než se vnitřní chyba stane viditelným selháním.
- Mezi fail-fast a fail-safe volte záměrně pro každou hranici a smlouvu o zpracování chyb každé funkce učiňte výslovnou.
- Na hranicích důvěry validujte tvrdě a uvnitř datům věřte; obrannost, která maskuje selhání, je odklad, ne bezpečí.
- Opakování udělejte bezpečná idempotencí, vypršením, exponenciálním odstupem a rozptylem a v kódu přidejte circuit breakery a vlídnou degradaci.
- Chyby zabalujte s kontextem, veďte je do observability a nikdy je nepolykejte; každou chybu je nutné zpracovat, předat dál, nebo zalogovat a vynést na povrch.

## Reference a další četba

- Michael T. Nygard, *Release It! Design and Deploy Production-Ready Software*
- Andrew Hunt and David Thomas, *The Pragmatic Programmer*
- Steve McConnell, *Code Complete: A Practical Handbook of Software Construction*
- Betsy Beyer, Chris Jones, Jennifer Petoff, and Niall Richard Murphy (eds.), *Site Reliability Engineering: How Google Runs Production Systems*
- Marc Brooker, "Timeouts, Retries, and Backoff with Jitter," Amazon Builders' Library
- Martin Fowler, "CircuitBreaker," martinfowler.com
- Nassim Nicholas Taleb, *Antifragile: Things That Gain from Disorder*
