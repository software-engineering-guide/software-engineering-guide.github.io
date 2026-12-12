# 2.16 Výkonnostní inženýrství

## Přehled a motivace

Výkonnostní inženýrství je řemeslo dělat kód dost rychlým, záměrně a pomocí měření místo instinktu. Tato kapitola pracuje na úrovni kódu a komponent: funkcí, smyček, datových struktur, dotazů, alokací a toho, jak jediná služba tráví čas. Je protějškem kapitoly 3.5, která řeší výkon na úrovni systému (škálování do šířky, vyvažování zátěže, kapacitu a odolnost). Když je systém pomalý, kapitola 3.5 se ptá, kolik strojů potřebujete; tato se ptá, proč vůbec jeden stroj dělá tolik práce. Obvykle budete potřebovat obojí a právě na úrovni kódu se skrývá překvapivě mnoho nákladů a latence.

U velkých týmů na této disciplíně záleží, protože výkon chátrá potichu. Žádný jednotlivý commit službu nezpomalí, ale tisíc drobných, z nichž každý přidá volání databáze nebo neomezenou smyčku, ano. Bez sdílené metody měření, rozpočtování a hlídání výkonu odhalíte hnilobu teprve, když si stěžuje zákazník nebo se roztaví spuštění. Metoda mění výkon z hrdinského hašení požáru v běžnou vlastnost, kterou chráníte.

Pro podniky je výkon peníze: rychlejší kód znamená méně strojů, nižší účty za cloud a schopnost splnit [dohodu o úrovni služeb](https://en.wikipedia.org/wiki/Service-level_agreement) (SLA) na latenci bez přebytečné kapacity. Pro státní správu je výkon přístupem: stránka, která se načte na starém telefonu přes slabé mobilní připojení, je rozdíl mezi občanem, který dokončí žádost o dávku, a tím, kdo to vzdá. Veřejné systémy potřebují také reprodukovatelné doklady z benchmarků, protože nákupní a dozorové orgány budou chtít čísla prokázat, ne jen tvrdit.

## Klíčové zásady

- **Než optimalizujete, měřte.** Úzké hrdlo skoro nikdy není tam, kde hádáte. Profilujte a pak jednejte.
- **Vyhněte se předčasné optimalizaci.** Varování Donalda Knutha platí: optimalizace kódu, na němž nezáleží, stojí srozumitelnost a nic nekupuje.
- **„Dost rychlé“ definujte číslem.** Výkonnostní rozpočet s cílem a percentilem mění názor v prošel, nebo neprošel.
- **Průměry lžou, percentily říkají pravdu.** Uživatelé pociťují chvost (p99), ne průměr.
- **Algoritmické výhry poráží mikroladění.** Lepší třída složitosti předběhne jakékoli množství chytrosti s konstantním faktorem.
- **Latence a propustnost jsou různé cíle.** Zlepšení jedné může zhoršit druhou; vězte, kterou kupujete.
- **Benchmarkujte poctivě, nebo vůbec.** Zahřátí, rozptyl a reprezentativní zátěž oddělují skutečná čísla od fikce.
- **Výkon hlídejte v CI a sledujte v produkci.** Regrese chycené před sloučením jsou levné; chycené uživateli drahé.

## Doporučení

### Nejdřív měřte a profilujte dřív, než sáhnete na řádek

Nejstarší pravidlo oboru je nejčastěji přehlížené: než začnete optimalizovat, najděte úzké hrdlo. Sáhněte po [profileru](https://en.wikipedia.org/wiki/Profiling_(computer_programming)), nástroji, který vzorkuje nebo instrumentuje běžící program a ukazuje, kde tráví čas a paměť. Profilujte CPU (které funkce pálí cykly), paměť a alokace (co a jak často se alokuje, protože rychlé střídání alokací pohání pauzy garbage collectoru) a vstup a výstup (čas čekání na disk, síť nebo databázi). [Flame graf](https://en.wikipedia.org/wiki/Flame_graph), vrstvená vizualizace, kde každý obdélník je funkce a jeho šířka strávený čas, ukáže dominantní náklad na první pohled: hledejte nejširší obdélníky, ne nejhlubší zásobníky. Nejdřív optimalizujte největší náklad, znovu změřte a zastavte se, když splníte rozpočet. Navazuje to na praxi observability z kapitoly 9.2, protože produkční profil porazí jakýkoli odhad z notebooku.

Chraňte se i před opačnou chybou. Knuthova celá věta říká, že předčasná optimalizace je kořenem mnoha zla, a myslel tím drobné neefektivity, které vás lákají obětovat čitelný kód pro domnělou rychlost. Nejdřív napište jasnou verzi, změřte a optimalizujte jen kód, který profiler obviní.

### „Dost rychlé“ definujte výkonnostními rozpočty

Rychlost není ctnost v abstraktu; je to cíl, který buď splníte, nebo minete. Stanovte **výkonnostní rozpočet**: konkrétní mez, například „latence pokladny p99 pod 300 ms“ nebo „tento endpoint alokuje méně než 1 MB na požadavek“. Svažte ho s něčím, co pociťují uživatelé nebo byznys, a vyjádřete ho jako **percentil**, ne průměr, protože průměr skrývá pomalý chvost, kde žijí skuteční uživatelé. Trvá-li 1 % požadavků 5 sekund, průměr může vypadat v pořádku, zatímco podstatná část zákazníků trpí. Rozpočty dávají týmu sdílenou a nespornou definici hotového a čáru, kterou regrese viditelně překročí.

### Sáhněte po algoritmické efektivitě dřív než po mikrooptimalizaci

Největší a nejlevnější výhry přináší [algoritmická efektivita](https://en.wikipedia.org/wiki/Algorithmic_efficiency), tedy jak roste práce s růstem vstupu, popsaná [notací velkého O](https://en.wikipedia.org/wiki/Big_O_notation) (způsob třídění tempa růstu, takže řazení O(n log n) se škáluje mnohem lépe než O(n²)). Vnořená smyčka neviditelná u deseti položek se u deseti tisíc stane katastrofou. Než ručně vyladíte horkou funkci, ptejte se, zda nedělá zásadně příliš mnoho práce: nechtěný dotaz N+1, lineární průchod místo vyhledání v hašovací tabulce nebo opakovanou práci, kterou lze memoizovat. Souvisí to s algoritmickými základy z kapitoly 2.13. Žádné množství ladění konstantního faktoru nezachrání chybnou třídu složitosti.

### Rozlišujte latenci a propustnost a respektujte chvost

**Latence** je, jak dlouho trvá jedna operace; **propustnost** je, kolik operací se dokončí za jednotku času. Nejsou to tytéž cíle a optimalizace jednoho může uškodit druhému. Dávkování zlepšuje propustnost, ale první položce v dávce přidává latenci; přidání paralelních workerů zvyšuje propustnost, ale soupeřením o zdroje může zhoršit latenci v chvostu. Rozhodněte, kterou uživatelé skutečně potřebují. A vždy sledujte chvost: latenci p95 a p99, nejpomalejších 5 % a 1 % požadavků, protože ve velkém uživatel dělá mnoho požadavků a na chvost naráží často. Hlaste percentily, upozorňujte na ně a rozpočtujte je.

### Znejte meze paralelismu

Když paralelizujete, pamatujte [Amdahlův zákon](https://en.wikipedia.org/wiki/Amdahl%27s_law): zrychlení z přidání procesorů je shora omezené podílem práce, který musí běžet sériově. Je-li 10 % úlohy ze své povahy sekvenčních, žádný počet jader vás nedostane přes desetinásobek. Souběžnost (uspořádání práce tak, aby úlohy postupovaly nezávisle) a paralelismus (skutečné vykonávání současně) přidávají skutečnou složitost, od souběhových chyb po režii koordinace. Než předpokládáte, že vás spasí víc vláken, změřte sériový podíl a upřímně přiznejte, že nejjednodušší správná verze je často dost rychlá.

### Používejte cache a lokalitu dat a respektujte jejich náklady

[Cache](https://en.wikipedia.org/wiki/Cache_(computing)), rychlé úložiště nedávno nebo draze spočítaných výsledků, je nejmocnější a zároveň nejnebezpečnější nástroj výkonu, jaký máte. Bonmot Phila Karltona, že dva těžké problémy informatiky jsou invalidace cache a pojmenovávání věcí, je varování: zastaralá cache podává špatné odpovědi a v logice invalidace se množí nenápadné chyby. Cachujte záměrně, nastavujte vypršení a příběh správnosti mějte dřív, než začnete optimalizovat míru zásahů. Na nejnižší úrovni [lokalita odkazů](https://en.wikipedia.org/wiki/Locality_of_reference), tedy držet data používaná společně blízko v paměti, využívá hierarchii cache procesoru a může bez jakékoli změny algoritmu zrychlit kód několikrát, když z výpadků udělá zásahy. Proto souvislá pole poráží struktury prohledávané skoky po ukazatelích. Protíná se to s volbami uspořádání dat v kapitole 3.4.

### Benchmarkujte poctivě a nedůvěřujte mikrobenchmarkům

Benchmark, který lže, je horší než žádný, protože dává falešnou jistotu. Před měřením zahřejte, abyste měřili ustálené chování, ne jednorázový start a kompilaci za běhu. Spusťte mnoho iterací a hlaste rozptyl, ne jediné šťastné číslo. Používejte reprezentativní zátěž s realistickými velikostmi a rozděleními dat, protože mikrobenchmark na hračkovém vstupu často měří schopnost kompilátoru váš test smazat místo skutečné rychlosti kódu. Pozor na klasické pasti: hodnotu, kterou optimalizátor prokáže jako nepoužitou a odstraní, smyčku, kterou runtime vytáhne ven, nebo cache teplou v benchmarku a studenou v produkci. V pochybnostech měřte celou cestu, ne izolovanou funkci.

### Výkon hlídejte v CI a sledujte v produkci

Z výkonu udělejte vlastnost, kterou chrání pipeline. Do strategie z kapitoly 2.4 přidejte výkonnostní testy s regresními branami, které shodí sestavení, když se klíčový benchmark nebo rozpočet zhorší nad práh. Pomalé plížení to zachytí dřív, než se sloučí. Pak smyčku uzavřete v produkci telemetrií z kapitoly 9.2: sledujte skutečné percentily latence, tempo alokací a pomalé dotazy proti rozpočtům, protože produkční provoz najde případy, které vaše benchmarky nikdy nevymyslely.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Optimalizovat hned podle intuice | Působí produktivně; občasná šťastná výhra | Obvykle ladí špatný kód; přidává složitost bez zisku |
| Nejdřív měřit, pak optimalizovat | Míří na skutečné úzké hrdlo; stojí na dokladech | Vyžaduje nástroje a kázeň; pomalejší na začátku |
| Cachování | Velké zisky latence a propustnosti | Chyby invalidace; zastaralá data; náklad paměti |
| Víc paralelismu | Vyšší propustnost u paralelní práce | Amdahlův strop; soupeření o zdroje; chyby souběžnosti |
| Mikrooptimalizace | Vymačká konstantní faktory | Malý strop; škodí čitelnosti; často jen šum |
| Algoritmické zlepšení | Výhry rostou s velikostí vstupu | Vyžaduje analýzu; někdy větší přepis |
| Výkonnostní brány v CI | Zastaví regrese brzy a levně | Nestabilní benchmarky rozežírají důvěru; potřebují stabilní prostředí |

Ústředním napětím je úsilí proti výnosu a řeší ho měření. Práce na výkonu má prudce klesající výnosy: první oprava vedená profilem může latenci snížit na polovinu, desátá ušetří procento a zdvojnásobí složitost kódu. Vyřešíte to tak, že odmítnete optimalizovat bez čísla v ruce a rozpočtu k splnění. Měřte, abyste našli opravu, která stojí za to, a zastavte se v okamžiku, kdy rozpočet splníte, místo honby za rychlostí pro ni samu.

## Otázky k diskusi s týmem

1. **Máte pro kritické cesty psaný výkonnostní rozpočet a je vyjádřen percentilem?** Mnoho týmů má mlhavý pocit, že věci by měly být „rychlé“, ale žádné číslo, proti němuž by šlo selhat, takže výkon není ničí práce, dokud se nerozbije. Rozpočet jako „p99 pod 300 ms“ cíl zkonkrétní, dá recenzentům co vymáhat a mění regresi ve viditelnou událost místo pomalého klouzání. Nejvíc na tom záleží u velkých týmů, kde se latence vplíží mnoha rukama a žádný jednotlivý autor nevidí kumulativní cenu. Přineste současná data o latenci a ptejte se, zda hlásíte průměry, které vám lichotí, nebo percentily, které říkají pravdu. Neumíte-li říct číslem, co znamená „dost rychlé“, to je první věc k nápravě.

2. **Když jste naposledy něco optimalizovali, řekl vám profiler, kde hledat, nebo jste hádali?** Úzké hrdlo je proslule jinde, než ho zkušení inženýři čekají, a čas strávený laděním špatného kódu je ztracen dvakrát, jednou v práci a jednou v přidané složitosti. Kultura, která nejdřív profiluje, utrácí úsilí tam, kde se vrací, a jasný kód nechává být. Požádejte tým, aby si vybavil poslední tři opravy výkonu a zda každá začala měřením, nebo tušením. Zvažte, zda umíte profilovat v produkci nebo v realistickém testovacím prostředí, protože profil z notebooku může hrubě zavádět. Odpověď prozradí, zda je vaše práce na výkonu inženýrství, nebo folklor.

3. **Co dnes zabrání, aby se výkonnostní regrese dostala do produkce?** V rostoucím týmu je poctivá odpověď často „stížnost zákazníka“, takže uživatelé jsou vaším regresním testem. Brána v CI, která shodí sestavení, když se zhorší benchmark nebo rozpočet, problém zachytí, dokud je levné ho opravit a autor si změnu ještě pamatuje. Proberte, zda jsou vaše benchmarky dost stabilní na hlídání, protože nestabilní výkonnostní test, který křičí „vlk“, se začne ignorovat nebo vypne. Mluvte i o tom, co sledujete v produkci, protože některé regrese se objeví jen při skutečném provozu a datech. Cílem je, aby výkon byl vlastnost, kterou systém brání automaticky, ne kterou znovu objevíte v incidentu.

4. **Optimalizujete na každé kritické cestě latenci, nebo propustnost a zapsal tu volbu někdo?** Jsou to různé cíle, které táhnou opačně: dávkování a paralelní workery zvednou propustnost, ale mohou přidat latenci jednotlivým požadavkům, takže tým optimalizující instinktem často kupuje špatnou osu a nutí uživatele čekat, aby ušetřil strojový čas, kterého nikdo neměl málo. Ve velkém týmu se nebezpečí násobí, protože jedna skupina ladí sdílenou službu na hromadnou propustnost, zatímco jiná na ní závisí kvůli interaktivní latenci, a žádná nezná cíl druhé. Přineste skutečný vzorec využití každé cesty (interaktivní požadavek proti dávce na pozadí), současnou percentilovou latenci a potřebnou trvalou propustnost a o ose rozhodněte výslovně, místo abyste ji nechali vyplynout z výchozího nastavení. U podnikového nebo státního systému pod SLA pojmenujte, proti které metrice je dohoda napsána, protože optimalizace neměřené osy může porušit smlouvu, zatímco dashboardy vypadají zdravě.

5. **Jak víte, že benchmarky měří skutečnou práci, a ne optimalizátor, který váš test smazal?** Benchmark, který lže, je horší než žádný, protože týmu dá falešnou jistotu a regrese se pak stejně dodá. Týmy běžně hlásí jediné šťastné číslo ze studeného běhu na hračkovém vstupu, které měří start, kompilaci za běhu a schopnost kompilátoru odstranit nepoužitý kód místo chování, na něž uživatelé skutečně narážejí. Přineste příklad benchmarku a vyslýchejte ho: zahřívá se, běží mnohokrát, hlásí rozptyl, používá reprezentativní velikosti a rozdělení dat a brání se eliminaci mrtvého kódu nad výsledkem? Protilehlým tahem je, že poctivé benchmarky se píší a běží pomaleji než rychlé mikrobenchmarky, proto se dohodněte, kde jsou levné aproximace přijatelné a kde vyžadujete důslednost. Ve veřejném nebo regulovaném prostředí, kde nákupní a dozorové orgány budou chtít čísla reprodukovat, zachyťte spolu s výsledkem zařízení, zátěž a prostředí, aby tvrzení šlo ověřit, ne jen vyslovit.

6. **Když práce na výkonu soutěží s funkcemi o tytéž inženýry, jak rozhodujete a kdo drží rozpočtovou pravomoc?** Výkon má prudce klesající výnosy, takže první oprava vedená profilem může latenci snížit na polovinu, zatímco desátá ušetří procento za dvojnásobnou složitost kódu, a bez pravidla vyhraje nejhlasitější hlas nebo nejbližší termín. Protilehlé ohledy jsou skutečné: neřešený výkonnostní dluh se potichu skládá a jeho dodatečná náprava zdražuje, ale honba za rychlostí nad rozpočet vyhladoví roadmapu a přidá složitost, která brzdí budoucí práci. Přineste současný stav rozpočtu každé kritické cesty, odhadovaný náklad stávajícího stavu ve strojích nebo ztracené konverzi a mezní výnos další optimalizace, aby se kompromis udělal na dokladech, ne pod tlakem. U velkého podniku nebo státního programu jmenujte, kdo výkonnostní rozpočet vlastní a kdo smí na jeho obranu povolit inženýrský čas, protože cíl, za jehož obranu nikdo neodpovídá, se potichu rozpadá.

## Pohled podle sektoru

**Startup.** Rychlost dodávek poráží proces, proto odolejte přepisům a velkolepým výkonnostním frameworkům. Stravte jedno odpoledne s profilerem na cestě, na kterou si uživatelé skutečně stěžují, opravte největší náklad (často dotaz N+1 nebo nechtěný lineární průchod) a do CI přidejte jeden lehký percentilový rozpočet, aby se výhra nemohla potichu vrátit. Hlubokou optimalizaci si nechte na chvíli, kdy skutečné číslo, ne tušení, řekne, že je kód příliš pomalý.

**Malá firma.** Bez specialisty na výkon a s těsným rozpočtem se opřete o nástroje, za které už platíte: profiler v runtime, percentily latence v dashboardu hostingu a vestavěný analyzátor dotazů v databázi. Stanovte jeden nebo dva prosté rozpočty vázané na něco, co zákazníci pociťují, například dobu načtení stránky nebo pokladny, a porušení berte jako signál koupit rychlejší tarif nebo opravit nejhorší dotaz, ne spustit ladicí projekt, který neobsadíte.

**Podnik.** V rozsahu flotily je výkon přímým nákladem, proto ho řiďte jako sdílenou disciplínu: standardní profilovací nástroje, percentilové rozpočty navázané na obchodní metriky a regresní brány v CI uplatněné konzistentně, aby pomalé plížení jednoho týmu nenafouklo celý účet za cloud. Sledujte latenci, alokace a propustnost proti základním hodnotám napříč službami a držte reprodukovatelné doklady z benchmarků, protože 30% snížení CPU na velké flotile je opakující se úspora, kterou stojí za to auditovat a hájit proti sankcím za SLA.

**Státní správa.** Výkon je zárukou přístupu: stránka, která se načte na starém telefonu přes slabé připojení, rozhoduje, zda občan dokončí žádost o dávku. Stanovte výslovné rozpočty proti realistickým slabým zařízením a přiškrceným sítím a zveřejněte reprodukovatelné výsledky benchmarků, které zachycují zařízení, síť a zátěž, aby je nákupní a dozorové orgány mohly ověřit místo brát na víru. Dávejte přednost transparentnímu a auditovatelnému měření před tvrzeními dodavatelů a od dodavatelů vyžadujte tytéž reprodukovatelné doklady.

## Příklady

**Startup.** Malý SaaS tým si všimne, že dashboard působí pomalu, a je v pokušení přepsat ho do rychlejšího frameworku. Místo toho stráví odpoledne s profilerem a flame grafem, který ukáže, že 70 % času požadavku padá na jediný endpoint, který vydává jeden databázový dotaz na každý řádek, klasický vzorec N+1. Nahradí ho jedním dávkovým dotazem, latence spadne z 1,2 sekundy na 90 milisekund a přidají do lehkého benchmarku v CI rozpočet p99 200 ms, aby se oprava nemohla potichu vrátit. Žádný přepis, jedno odpoledne, desetinásobná výhra.

**Podnik.** Maloobchodní platforma provozuje tisíce instancí a jejímu účtu za cloud vévodí jedna doporučovací služba. Profilovací kampaň najde silné střídání alokací způsobující časté pauzy garbage collectoru a k tomu cache se špatnou mírou zásahů. Vyladění datových struktur pro lokalitu a oprava klíčů cache sníží CPU na požadavek o 40 %, takže tým provozuje týž provoz na o 40 % méně strojích. Úspora inženýrské úsilí zaplatí během týdnů a SLA na latenci p99, které se občas porušovalo, teď pohodlně drží a ušetří smluvní sankce.

**Státní správa.** Národní daňový úřad musí sloužit občanům na starých zařízeních a pomalých venkovských připojeních. Tým stanoví výslovný rozpočet: stránka pro podání přiznání musí být interaktivní do 3 sekund na slabém telefonu přes přiškrcený profil 3G. Stránku profilují, osekají práci blokující interaktivitu a zveřejní reprodukovatelné výsledky benchmarků se zařízením, sítí a zátěží, aby si je dozorové orgány a auditoři přístupnosti mohli ověřit místo brát na víru. Výkon tu není pákou nákladů, ale zárukou přístupu, která udržuje službu použitelnou pro všechny.

## Obchodní zdůvodnění: motivace, ROI a TCO

Výnos z výkonnostního inženýrství se projeví ve třech účtech. Prvním jsou náklady na infrastrukturu: rychlejší kód udělá tutéž práci na méně strojích a u velké flotily je 30% snížení CPU přímá opakující se úspora, která přebíjí jednorázové inženýrské úsilí. Druhým jsou příjmy a spokojenost: latence souvisí s konverzí, odchody a důvěrou uživatelů, takže oholit chvost je páka růstu, nejen hygiena. Třetím je odvrácené riziko: porušení SLA nese sankce a spuštění, které se roztaví pod zátěží, reputační škodu a náklady hašení.

Celkové náklady vlastnictví jsou skromné a soustředěné na začátek. Investujete do profilovacích nástrojů, stabilního prostředí pro benchmarky a bran v CI, plus do kázně psát rozpočty a číst profily. Větším skrytým nákladem je alternativa: výkonnostní dluh se potichu skládá a dodatečné vsazení rychlosti do pomalého systému po spuštění je mnohem dražší než průběžná ochrana. Argument vedení předložte v jeho jednotkách. Latenci přeložte na konverzi nebo míry dokončení občany, CPU na měsíční útratu za cloud a regresní bránu na odvrácené incidenty. Nejsilnějším argumentem je, že výkon je levné chránit commit po commitu a ruinující obnovovat poté, co shnil.

## Antivzory a úskalí

- **Optimalizace bez profilování.** Ladění kódu, který není úzkým hrdlem, zatímco skutečný náklad zůstává nedotčen.
- **Předčasná optimalizace.** Obětování srozumitelnosti pro domnělou rychlost, kterou by profiler nikdy neoznačil.
- **Hlášení průměrů.** Skrývání bolestivého chvostu za pohodlný průměr; uživatelé pociťují p99, ne průměr.
- **Divadlo mikrobenchmarků.** Čísla z hračkové zátěže, kterou optimalizátor napůl smazal, bez zahřátí a rozptylu.
- **Cache bez příběhu invalidace.** Honba za mírou zásahů při podávání zastaralých nebo chybných dat.
- **Předpoklad, že víc vláken pomůže.** Přehlížení Amdahlova zákona a sériového podílu a pak utonutí v soupeření.
- **Žádná regresní brána.** Uživatelé slouží jako výkonnostní test, protože v CI nic nehlídá rozpočet.
- **Optimalizace špatné osy.** Koupě propustnosti dávkováním, když uživatelé potřebovali nízkou latenci, nebo naopak.

## Model zralosti

- **Úroveň 1 (Zahájení):** Výkonem se zabývá, jen když se něco rozbije. Žádné rozpočty, zvyk profilovat ani benchmarky. Optimalizace je hádání vedené intuicí a průměry jsou jedinou metrikou, kterou kdo hlásí.
- **Úroveň 2 (Rozvoj):** Některé týmy profilují při incidentech a drží pár benchmarků, ale praxe je nekonzistentní a závisí na nadšení jednotlivců. Pro jednu dvě kritické cesty existují neformální rozpočty a na některých dashboardech se objevují percentily, ale nic nezastaví regresi před dodáním a každý tým vynalézá vlastní přístup.
- **Úroveň 3 (Standardizace):** Kritické cesty mají psané percentilové rozpočty a profilování je zdokumentovaný a očekávaný první krok, než kdokoli optimalizuje. CI obsahuje výkonnostní testy s regresními branami, pravidla poctivého benchmarkování (zahřátí, rozptyl, reprezentativní data) jsou sepsána a vymáhána v celé organizaci a každý tým se řídí touž metodou, ne vlastní.
- **Úroveň 4 (Řízení):** Organizace měří výkon jako řízenou vlastnost. Percentily latence, propustnost, tempo alokací a počty pomalých dotazů se sledují proti výslovným základním hodnotám v produkci i CI, regrese se vyčíslují proti prahům místo dohadování a rozpočty jsou vázány na obchodní metriky jako konverze nebo útrata za cloud, takže porušení spouští rozhodnutí podložené daty. Doklady z benchmarků jsou reprodukovatelné a zachycené se zařízením, zátěží a prostředím pro audit.
- **Úroveň 5 (Orchestrace):** Výkon se průběžně zlepšuje a je začleněný napříč organizací. Rozpočty, profilování, poctivé benchmarkování a analýza flame grafů jsou běžné dovednosti, regresní brány stabilní a důvěryhodné a data z produkce a CI smyčku uzavírají automaticky. Organizace upravuje rozpočty, jak se mění provoz, hardware a priority byznysu, přesměrovává úsilí na cesty s nejvyšším výnosem a výkon brání jako trvalou vlastnost, ne jako občasnou kampaň.

## Náměty k diskusi

1. Které z vašich kritických cest mají dnes psaný percentilový rozpočet a které chrání jen naděje?
2. Kdy vás naposledy překvapil profiler a co vás to naučilo o tom, kam si myslíte, že jde čas?
3. Zahřívají se vaše benchmarky, hlásí rozptyl a používají reprezentativní data, nebo měří optimalizátor?
4. Kde utrácíte stroje za zakrývání kódu, který by profilovací kampaň dokázala zlevnit?
5. Jaký je sériový podíl u vaší nejparalelnější zátěže a neomezuje Amdahlův zákon zrychlení, za nímž se ženete?
6. Kdyby kolega sloučil změnu, která zdvojnásobí latenci p99, za jak dlouho by si toho někdo všiml a jak by to zjistil?

## Hlavní poznatky

- Než optimalizujete, měřte; úzké hrdlo je málokdy tam, kde hádáte, a předčasná optimalizace stojí srozumitelnost bez zisku.
- „Dost rychlé“ definujte percentilovým rozpočtem, protože průměry skrývají chvost, kde žijí skuteční uživatelé.
- Dávejte přednost algoritmickým výhrám (lepší třída velkého O) před mikroladěním a vězte, zda potřebujete latenci, nebo propustnost.
- Respektujte meze paralelismu (Amdahlův zákon) a nástrahy cachování (invalidaci a zastarávání).
- Benchmarkujte poctivě se zahřátím, rozptylem a reprezentativní zátěží a mikrobenchmarkům nedůvěřujte.
- Výkon hlídejte v CI (kapitola 2.4) a sledujte v produkci (kapitola 9.2); doplňujte pohled na úrovni systému z kapitoly 3.5.
- Výkon je pro podniky náklad, pro státní správu přístup a levné je ho chránit průběžně, drahé dodatečně vsazovat.

## Reference a další četba

- Brendan Gregg, *Systems Performance: Enterprise and the Cloud* (profiling, flame graphs, and method).
- Brendan Gregg, *BPF Performance Tools* (practical observability and profiling on Linux).
- Donald E. Knuth, "Structured Programming with go to Statements" (*ACM Computing Surveys*, 1974): the source of the premature-optimisation maxim.
- Donald E. Knuth, *The Art of Computer Programming* (algorithmic analysis and complexity).
- Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, and Clifford Stein, *Introduction to Algorithms* (Big O and algorithmic efficiency).
- Gene M. Amdahl, "Validity of the Single Processor Approach to Achieving Large-Scale Computing Capabilities" (1967): the origin of Amdahl's law.
- Ulrich Drepper, "What Every Programmer Should Know About Memory" (the memory hierarchy and data locality).
- Martin Kleppmann, *Designing Data-Intensive Applications* (latency, throughput, and tail behaviour in systems).
- Aleksey Shipilev, "JMH and the pitfalls of microbenchmarking" (honest benchmarking practice on managed runtimes).
- Ilya Grigorik, *High Performance Browser Networking* (client-side and network performance for low-bandwidth users).
