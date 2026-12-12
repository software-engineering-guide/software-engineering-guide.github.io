# 5.9 Návrh služeb

## Přehled a motivace

[Návrh služeb](https://en.wikipedia.org/wiki/Service_design) je praxe utváření celé služby, kterou člověk zažívá, napříč všemi kanály a po celou dobu, ne jediné obrazovky nebo aplikace. Když si někdo obnovuje pas, otevírá bankovní účet nebo hlásí rozbité veřejné osvětlení, nezažívá váš produkt. Zažívá službu: telefonát, web, dopis poštou, frontu, e-mail, který nikdy nepřijde, úředníka, který musí údaje přepisovat do systému, jenž nevidí to, co web už ví. Kapitola 5.1 pokrývá řemeslo návrhu jednotlivých rozhraní. Návrh služeb se vzdálí na celou cestu a na všechno za přepážkou, co umožňuje přední straně přepážky fungovat.

Právě toto rozlišení „za přepážkou“ je jeho jádrem. Návrh služeb dělí svět na jeviště (front-stage), tedy vše, co uživatel vidí a čeho se dotýká, a zákulisí (back-stage), tedy lidi, systémy a procesy, které službu poskytují, ale zůstávají uživateli neviditelné. Dobré zážitky na jevišti selhávají neustále, protože je zákulisí neunese. Elegantní rezervační formulář, který padá do tabulky, již úředník kontroluje dvakrát denně, je rychlé jeviště přišroubované na pomalé zákulisí a uživatel ten nesoulad cítí jako třídenní ticho. Navrhnout celou službu znamená navrhnout obě poloviny dohromady i švy mezi nimi.

U velkých týmů je to nevyhnutelně organizační problém. Služby téměř vždy překlenují několik týmů, oddělení a systémů a hranice mezi těmito vlastníky jsou přesně tam, kde se uživatelův zážitek rozpadá. V podniku může jediná cesta zákazníka překročit prodej, zřízení služby, fakturaci a podporu, každá se svými nástroji a cíli a nikdo neodpovídá za celek. Ve státní správě jsou sázky ještě vyšší: člověk stojící před životní událostí, jako je úmrtí blízkého nebo narození dítěte, musí projít tuctem samostatných úřadů, které po něm chtějí tytéž doklady, protože služby jsou uspořádány podle struktury státu, ne podle potřeby člověka. Návrhem služeb docílíte, aby to celé drželo pohromadě pro člověka v jeho středu.

## Klíčové zásady

- Navrhujte celou službu napříč kanály a časem, ne jednu obrazovku. Uživateli je jedno, kde jsou hranice vašich týmů.
- Jeviště a zákulisí jsou jeden systém. Zážitek je jen tak dobrý, jak dobře ho dokáže unést provoz za ním.
- Organizační schéma se ve službě projeví. Jsou-li týmy uzavřené, služba bude působit rozděleně, proto se návrh týmů a návrh služby musí hýbat spolu.
- Předávky mezi kanály a týmy jsou místa, kde se služby lámou. Švy navrhujte stejně záměrně jako kroky.
- Nástroje pro zaměstnance jsou součástí služby. Frustrovaný operátor se špatnou konzolí plodí frustrovaného zákazníka.
- Službu měřte od konce do konce, od prvního záměru uživatele po skutečný výsledek, ne místní metrikou jednoho kanálu.
- Organizujte se kolem cíle uživatele nebo životní události, ne kolem vnitřních oddělení.

## Doporučení

### Zmapujte cestu zákazníka napříč všemi kanály

Začněte zakreslením skutečné cesty, kterou člověk k výsledku projde, jako součásti širší [zákaznické zkušenosti](https://en.wikipedia.org/wiki/Customer_experience). Mapa cesty rozkládá fáze, jimiž uživatel prochází, od chvíle, kdy si poprvé uvědomí potřebu, po dosažení cíle a dál, a v každé fázi zaznamenává, o co se snaží, co si myslí a cítí a ve kterém kanálu je. Hodnota pochází z překlenutí kanálů: většina skutečných cest přeskakuje mezi webem, telefonní linkou, e-mailem, aplikací a fyzickým místem a nejhorší bolest žije v mezerách mezi nimi, kde se ztrácí kontext a uživatel musí začít znovu. Mapu stavte na výzkumu (kapitola 5.8), ne na svých předpokladech, protože cesta, kterou si představujete, a cesta, kterou lidé skutečně jdou, bývají zřídka stejné. Označte „okamžiky, na nichž záleží“, těch pár míst, kde zážitek rozhodně uspěje nebo selže, a soustřeďte úsilí tam, místo abyste ho rozprostřeli rovnoměrně. Cesta, která v každém kanálu vypadá hladce, může být od konce do konce mizerná a odhalí to jen pohled napříč kanály.

### Sestavte plán služby spojující jeviště se zákulisím

Jádrovým artefaktem této disciplíny je [plán služby](https://en.wikipedia.org/wiki/Service_blueprint) (service blueprint). Kde mapa cesty bere pohled uživatele, plán přidává vrstvy pod ním. Typický plán běží ve vodorovných drahách: nahoře akce zákazníka, pak [kontaktní body](https://en.wikipedia.org/wiki/Touchpoint) na jevišti, s nimiž interaguje, pak „linie viditelnosti“, pod ní akce, které v zákulisí provádějí zaměstnanci, a nakonec podpůrné systémy a procesy, které umožňují vše výše. Přečtěte sloupec shora dolů a přesně uvidíte, co se musí dít v zákulisí, aby fungoval jeden okamžik na jevišti, a kde se to rozbije, když je systém pomalý nebo předávka rozmazaná. V plánech najdete tichá selhání: ruční přepisování, noční dávkovou úlohu, tým, který neví, že je závislostí. Kreslete je s provozními zaměstnanci, kteří zákulisí skutečně provozují, ne jen s designéry, protože tito zaměstnanci vědí, kde se skutečná práce děje. Plán ukazující jen šťastnou cestu je ozdoba; zakreslete i cesty selhání a zotavení.

### Zákulisí a nástroje pro zaměstnance navrhujte jako prvořadé

Nástroje, které zaměstnanci používají, berte jako součást produktu, protože pro zákazníka jimi jsou. Když operátor call centra, úředník nebo skladník zápasí s pomalou, ošklivou, napůl rozbitou interní konzolí, tření se přímo přenáší na člověka, kterého obsluhují, jako delší čekání, špatné odpovědi a viditelná frustrace. Interní nástroje jsou chronicky podfinancované právě proto, že jejich uživatelé jsou vázaní a nemohou odejít, a právě proto kapitola 5.1 varuje, že software s vázanými uživateli se platí chybami a ztracenou produktivitou, ne odchodem. Dejte systémům pro zaměstnance stejný výzkum, návrh a laťku kvality jako systémům pro zákazníky. Zvláštní pozornost věnujte předávkám, okamžikům, kdy případ přechází z jednoho týmu, systému nebo kanálu do jiného, protože upuštěná předávka je neviditelná všem kromě uživatele, který zůstane čekat. Navrhněte, co vidí přijímající strana, jaký kontext s případem cestuje a co se stane, když předávka selže.

### Slaďte návrh týmů s návrhem služby

Počítejte s tím, že se organizační schéma ve službě projeví. To je [Conwayův zákon](https://en.wikipedia.org/wiki/Conway%27s_law), pozorování, že systémy zrcadlí komunikační struktury organizací, které je staví, podrobně rozebraný v kapitole 1.2. Vlastní-li čtyři kroky cesty čtyři týmy, které spolu málo mluví, uživatel pocítí čtyři nesouvislé kroky s trhlinami mezi nimi. Návrh služeb a návrh týmů jsou tedy tentýž problém ze dvou úhlů a roztříštěný zážitek nelze spravit jen lepšími obrazovkami, je-li roztříštěné vlastnictví pod nimi. Pomocí plánů služeb a map cest se ptejte, zda jsou týmy vymezeny kolem cesty uživatele, nebo kolem vnitřního pohodlí, a buďte ochotni týmy přetvářet nebo vytvořit roli, která výslovně vlastní cestu od konce do konce, aby někdo odpovídal za celek, ne jen za svůj díl. Nelze-li týmy překreslit, alespoň z předávek mezi nimi udělejte výslovné smlouvy s odsouhlaseným kontextem a úrovněmi služeb.

### Kvalitu služby měřte od konce do konce

Vyberte metriky, které sledují uživatele od prvního záměru po skutečný výsledek, ne metriky lichotící jednomu kanálu o samotě. Tým webu může dosáhnout 98procentní míry dokončení formuláře, zatímco třetina těchto dokončení potichu selže v zákulisní frontě, a místní metrika to nikdy neukáže. Měřte dokončení od konce do konce (dostal člověk skutečně to, pro co přišel), dobu od konce do konce (jak dlouho od záměru k výsledku, včetně neviditelných čekání v zákulisí) a námahu (jak to bylo těžké napříč všemi kanály, které musel použít). Provozní data kombinujte s přímým čtením, jak se to cítilo, ať transakčním průzkumem, otázkou ve stylu [Net Promoter Score](https://en.wikipedia.org/wiki/Net_promoter_score) nebo průběžným výzkumem. Zvlášť sledujte propady mezi kanály, protože právě na těchto švech se měřená a pociťovaná kvalita nejvíc rozcházejí. Tyto metriky služby navažte na sledování výsledků v produktovém řízení (kapitola 10.14), aby čísla řídila prioritizaci, místo aby ležela na dashboardu, na který nikdo nereaguje.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
| --- | --- | --- |
| Vlastnictví služby od konce do konce (jeden tým vlastní cestu) | Jasná odpovědnost, soudržný zážitek, švy se navrhují | Jde napříč stávající strukturou, těžko se obsazuje a financuje, může být hrdlem |
| Vlastnictví po kanálech či krocích | Sedí stávajícím týmům, jasný místní rozsah, snadné obsazení | Celek nikdo nevlastní; mezery mezi kanály; místní optimalizace |
| Úplné blueprintování služby předem | Vynese selhání v zákulisí před dodáním, sdílené porozumění | Časově náročné, může zastarat, riziko analýzy před akcí |
| Jen lehké mapování cest | Rychlé, levné, dost na odhalení nejhorších mezer | Mine selhání zákulisí a systémů, která by plán zachytil |
| [Omnichannel](https://en.wikipedia.org/wiki/Omnichannel) konzistence (sjednocení napříč kanály) | Bezešvé předávky, kontext putuje mezi kanály | Drahá integrace, vyžaduje sdílená data a sladěné týmy |

Ústřední napětí je mezi službou, kterou uživatel potřebuje a která teče napříč vašimi hranicemi, a organizací, kterou skutečně máte a která je podél nich nakreslená. Řešte ho úměrně, ne dogmaticky. Nemusíte reorganizovat celou firmu, abyste jednu službu navrhli dobře, ale potřebujete alespoň jednoho člověka nebo tým odpovědný za výsledek od konce do konce, vyzbrojený plánem, který zviditelní zákulisí, a mandátem švy opravit. Nejtěžší blueprintování věnujte cestám s velkým objemem, vysokými sázkami nebo častým selháním a na ostatní použijte lehčí mapy cest. Cílem není dokonalý artefakt, ale služba, která funguje pro člověka v jejím středu.

## Otázky k diskusi s týmem

1. **Kdo vlastní celou službu od konce do konce, od prvního záměru uživatele po skutečný výsledek, a jakou moc skutečně má?** Ve většině velkých organizací je poctivá odpověď „nikdo“, protože vlastnictví je rozdělené po kanálech a odděleních a každý vlastník se měří na svém dílu. V té mezeře služby selhávají, protože švy mezi vlastníky nepatří nikomu a nevěnuje se jim pozornost. Rozhodněte, zda vytvoříte výslovného vlastníka od konce do konce, vlastníka služby nebo cesty, a ujasněte si, zda ten člověk může skutečně měnit zákulisní systémy a hranice týmů, nebo jen odpovídá za metriku, kterou nedokáže pohnout. Přineste současné organizační schéma a plán vaší hlavní cesty, položte je vedle sebe a podívejte se, kdo se cesty dotýká a kdo za ni odpovídá. Neshodují-li se, našli jste zdroj nejhorších selhání předávek. Odpověď by měla změnit, jak práci financujete a obsazujete, ne jen kdo chodí na standup.

2. **Jsou naše týmy vymezeny kolem cesty uživatele, nebo kolem vnitřního pohodlí, a jsme ochotni to změnit?** Conwayův zákon (kapitola 1.2) znamená, že služba bude zrcadlit vaši komunikační strukturu, ať to zamýšlíte, nebo ne, takže cesta rozdělená mezi čtyři nekomunikující týmy bude působit jako čtyři nesouvislé kroky. Pohodlný krok je opravit obrazovky a organizační schéma nechat být, ale to léčí příznak, zatímco příčina ho stále obnovuje. Upřímně se podívejte, zda hranice týmů nevytvářejí právě ty mezery v předávkách, na které si uživatelé stěžují, a porovnejte skutečné náklady přetvoření týmů s průběžnými náklady roztříštěného zážitku. Přineste bolestivá místa z mapy cesty a zkontrolujte, kolik jich leží přesně na hranici týmů. Je-li to většina, lepší UI vás nezachrání a debata musí být o návrhu týmů. To, co tu rozhodnete, určí, zda zlepšení služby vydrží, nebo potichu erodují.

3. **Jak dobře slouží naše nástroje pro zaměstnance lidem, kteří je používají, a jak se to projeví u zákazníka?** Interní nástroje jsou nejspolehlivěji zanedbaným softwarem v jakékoli velké organizaci, protože jejich uživatelé jsou vázaní a rozpočet se řeší až nakonec, přitom úředník nebo operátor zápasící s rozbitou konzolí přenáší tření přímo na zákazníka jako zdržení a chyby. Ptejte se, kdy jste naposledy zkoumali vlastní systémy pro zaměstnance, nebo zda předpokládáte, že když jsou zaměstnanci placeni, aby to zvládli, jsou nástroje v pořádku. Uvažte, že v zákulisí dochází k většině tichých selhání služby, v ručním přepisování a ztraceném kontextu při předávkách, což žádná metrika jeviště nevidí. Přiveďte do místnosti skutečného zaměstnance, sledujte, jak dokončuje běžný úkol, a pak vystopujte, jak jeho zápas doléhá na zákazníka. Pokud jste interní nástroje nikdy nefinancovali jako produkt, je to pravděpodobně vaše nejlevnější velké zlepšení kvality služby od konce do konce.

4. **Která jediná metrika od konce do konce by nám řekla, zda celá služba skutečně funguje, a proč ji dnes nesledujeme?** U velkého týmu je otázka nepříjemná, protože poctivá odpověď obvykle zní, že každý kanál a oddělení mají zelenou místní metriku, zatímco nikdo neměří, zda člověk dostal, pro co přišel. Míry dokončení formulářů, doby vyřízení hovorů a počty uzavřených tiketů všechny lichotí vlastníkovi, který je hlásí, a každá může zůstat zdravá, zatímco spojený výsledek selhává v zákulisní frontě. Rozhodněte o míře dokončení nebo době od konce do konce, která sleduje uživatele od prvního záměru po skutečný výsledek, a ujasněte si, kdo ji bude instrumentovat napříč systémy, které nikdy nebyly stavěny na sdílení dat. Přineste současné dashboardy po kanálech, plán jedné objemné cesty a odhad tichého propadu mezi kanály, aby byla mezera mezi místní zelenou a červenou od konce do konce vidět. V podnikovém a státním prostředí se dohodněte, kdo odpovídá za číslo celé cesty a kdo má pravomoc na něj reagovat, protože metrika, kterou žádný jediný vlastník neposune, nic nezmění.

5. **Kde naše služba nutí uživatele opakovat se a co by stála verze „řekněte nám to jednou“?** Zdvojené sbírání dat je nejjasnějším signálem, že je služba uspořádaná kolem vnitřních hranic, ne potřeby uživatele, a je drahé na obou stranách: uživatel zadává tytéž doklady při každé předávce a každé oddělení platí za jejich opětovné sbírání a ověřování. Soupeřícím hlediskem je, že sdílený záznam, který „řekněte nám to jednou“ umožňuje, vyžaduje integraci napříč systémy a týmy, které si možná nikdy nedůvěřovaly s daty, takže náklady na stavbu i práce na správě dat jsou skutečné. Přineste mapu cesty s vyznačenými místy, kde uživatel dodává informace, které už máte, a hrubý počet samostatných záznamů, které ukládají totéž pole. U státní služby přes několik úřadů přidejte právní základ pro sdílení dat mezi nimi, protože souhlas, právo na soukromí a pravidla správy informací rozhodují, zda je „řekněte nám to jednou“ vůbec dovoleno, dřív než se budete ptát, zda je to dostupné.

6. **Když se kontext předává mezi týmem, systémem nebo kanálem, co s případem skutečně cestuje a co se stane, když předávka selže?** Předávky jsou místa, kde se služby lámou potichu, protože selhání je neviditelné všem kromě čekajícího uživatele a ve velké organizaci každá předávka překračuje hranici, kde se za to, co se upustí, necítí odpovědný žádný jediný vlastník. Záměrně rozhodněte, jaká data, historie a stav se s případem musejí přesouvat, zda je přijímající strana vidí a jaká je cesta zotavení, když převod uvázne nebo dorazí neúplný. Přineste plán služby skutečné cesty a projděte každou linii, kde případ mění ruce, s vyznačením, co kontextu se zachová a co se přepisuje nebo ztrácí. V podnikových a veřejných službách vázaných smlouvami o úrovni služeb nebo zákonnými lhůtami berte každou předávku jako výslovnou smlouvu s odsouhlaseným kontextem a definovanou zálohou, protože nezdokumentovaná předávka je porušení, které čeká na svou chvíli a žádný dashboard vás na ni neupozorní.

## Pohled podle sektoru

**Startup.** S hrstkou lidí a bez času na propracované artefakty nakreslete plán jen pro tu jednu cestu, která nese vaši jádrovou hodnotu, a jen tolik, abyste viděli, kde jeviště předává do pomalého nebo ručního zákulisí. Udělejte to za odpoledne na tabuli, ne jako šestitýdenní studii. Vaší výhodou je, že celá služba žije v několika hlavách, takže oprava rozbité předávky je rozhovor, ne vyjednávání mezi odděleními. Tu výhodu využijte dřív, než vyrostou hranice, kvůli nimž jsou předávky drahé.

**Malá firma.** Nemáte návrháře služeb ani rozpočet na něj, proto je praktické projít vlastní cestu jako zákazník, zaznamenat každé místo, kde někoho nutíte opakovat se nebo čekat na ruční krok, a opravit to nejhorší. Upřednostňujte nástroje, které už vaše kanály propojují (sdílená schránka, rezervační systém, který upozorní zaměstnance), před stavbou integrace, kterou neudržíte. Když kupujete systém, zvažte, jak dobře předává kontext dalšímu kroku, protože levný nástroj, který mezi prodejem a vyřízením upustí údaje zákazníka, vás na ztraceném opakovaném obchodu stojí víc, než ušetří.

**Podnik.** Jádrovým problémem je, že jedna cesta překračuje prodej, zřízení, fakturaci a podporu, každé se zelenými místními metrikami a nikdo neodpovídá za celek. Investujte do úplných plánů služeb pro cesty s velkým objemem a vysokými sázkami, jmenujte vlastníka od konce do konce s pravomocí nad švy a standardizujte metriku od konce do konce, která přežije audit a řídí prioritizaci napříč týmy. Sdílený záznam případu a konzole zaměstnanců berte jako financované produkty a z každé předávky mezi týmy udělejte výslovnou smlouvu s odsouhlaseným kontextem a úrovněmi služeb.

**Státní správa.** Služby musejí být uspořádány kolem životní události občana, ne kolem struktury úřadu, a držet se zveřejněných standardů služeb s transparentností a veřejnou odpovědností. Pravidla zakázek určují, co smíte stavět, proto tam, kde existuje právní základ pro sdílení dat, upřednostňujte sdílené záznamy a vzory „řekněte nám to jednou“ a tento základ zdokumentujte dřív, než navrhnete tok. Zkoumejte se skutečnými uživateli včetně nejzranitelnějších, zakreslete zákulisí napříč úřady a měřte celou cestu, ne díl jednotlivého úřadu, protože veřejnost službu posuzuje podle toho, zda dosáhla výsledku, ne které oddělení uspělo.

## Příklady

**Startup.** Desetičlenný startup prodávající pojištění domácnosti se považoval za firmu s aplikací a jeho aplikace byla skutečně dobrá. Odchody ale byly vysoké a podpora se topila, proto zakladatelé nakreslili plán skutečné cesty likvidace škody. Zjistili, že skutečnou službou je chvíle, kdy zákazníkovi o půlnoci praskne trubka: aplikace předala do e-mailové fronty, ta externímu likvidátorovi, kterého zákazník neviděl a který volal zpět v pracovní době z neznámého čísla, jež spadlo do hlasové schránky. Vypulírované jeviště sedělo na pomalém, neprůhledném zákulisí a „okamžik, na němž záleží“, stresující škoda, byl přesně tím, kde to selhalo. Oprava předávek, zviditelnění kroku likvidátora zákazníkovi a přijetí likvidačního procesu jako součásti produktu udělaly pro udržení víc než jakákoli nová funkce aplikace.

**Podnik.** Telekomunikační firma prodávala firemní internet s dvouminutovou online objednávkou a dvoutýdenní noční můrou dodání. Prodej, zřízení, terénní technici a fakturace každý vlastnil úsek cesty a každý plnil své cíle, zatímco zákazník zažíval opakované žádosti o tytéž informace, zmeškaná okna schůzek a první fakturu neodpovídající nabídce. Blueprintování služby napříč všemi čtyřmi odděleními odhalilo švy: kontext umíral při každé předávce, protože zákazníka neprovázel žádný sdílený záznam objednávky. Firma jmenovala vlastníka od objednávky po aktivaci, postavila sdílený záznam případu, který cestoval s objednávkou, a přepojila pobídky týmů kolem spojeného výsledku. Místní metriky se sotva změnily; doba aktivace od konce do konce i míra stížností prudce klesly.

**Státní správa.** Národní vláda přepracovala službu „úmrtí člena rodiny“, jednu z nejtěžších životních událostí, které občan čelí. Dříve pozůstalí museli zvlášť oznámit úmrtí daňovému úřadu, důchodové službě, úřadu pro vozidla, pasovému úřadu a obci, každý s vlastním formulářem a každý požadující tentýž úmrtní list. Tým uspořádal službu kolem životní události místo kolem úřadů a postavil jedinou cestu „řekněte nám to jednou“, která vzala zadané informace a za linií viditelnosti je rozeslala všem příslušným úřadům. V souladu se standardem služeb veřejného sektoru zkoumal s nedávno pozůstalými, zakreslil zákulisí napříč úřady a měřil celou cestu, ne díl jednotlivých úřadů. Dokončení stouplo, zdvojené kontakty klesly a občané už nemuseli úmrtí prožívat tuctkrát znovu.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost návrhu služeb pochází z uzavření mezer mezi kanály a týmy, protože právě tam uniká hodnota. Selhání od konce do konce jsou drahá způsoby, které dashboardy po kanálech skrývají: cesta, která online dokončí, ale v zákulisí selže, vyvolá kontakt podpory, opakování a často ztraceného zákazníka a žádný z těchto nákladů nedopadne na kanál, který vypadá úspěšně. Když celou službu měříte a opravujete, snižujete zdvojené úsilí (tatáž data sebraná pětkrát), poptávku ze selhání (kontakty vyvolané čistě tím, že služba poprvé selhala) i odchody kvůli zážitkům, které působily rozbitě, i když každá část technicky fungovala. V podniku se výnos projeví kratšími cykly od objednávky po inkaso a menším počtem eskalací; ve státní správě nižšími náklady obsluhy a vyšším úspěšným dokončením služeb, které lidé nikde jinde nedostanou.

Celkové náklady vlastnictví musí vyvážit cenu návrhu služeb proti mnohem větší ceně roztříštěnosti, kterou už nesete. Viditelné náklady jsou výzkum, blueprintování, koordinace napříč týmy a někdy investice do sdílených systémů a nástrojů zaměstnanců. Skryté náklady nedělání jsou rozprostřené po rozpočtech podpory, provozu a poškození pověsti, a právě proto je vedení podceňuje: žádný rozpočet jediného týmu neukazuje plnou cenu rozbité předávky. Při přesvědčování dejte číslo na poptávku ze selhání a zdvojenou práci v jedné objemné cestě, nakreslete její plán a ukažte vedení, kolik nákladů sedí ve švech mezi stávajícími týmy. Pak spusťte ohraničený pilot na té cestě, změřte od konce do konce před a po a výsledkem argumentujte pro těžší strukturální změny. Rámování návrhu služeb jako odstranění nákladů, které už platíte, jen neviditelně, obvykle pohne lidmi od financí a správy víc než jakýkoli apel na eleganci.

## Antivzory a úskalí

- **Kanálové ostrovy.** Každý kanál se navrhuje a měří sám, takže cesta vypadá všude dobře a od konce do konce nikde nefunguje.
- **Rtěnka na jevišti.** Vypulírované UI přišroubované na pomalé nebo ruční zákulisí, takže se zážitek rozbije, jakmile uživatel potřebuje odezvu zákulisí.
- **Organizační schéma jako služba.** Služby strukturované kolem oddělení místo cíle uživatele, které ho nutí navigovat vaše vnitřní hranice.
- **Blueprintové divadlo.** Propracované plány jednou nakreslené, obdivované a nikdy nepoužité ke změně skutečného fungování služby.
- **Mapování jen šťastné cesty.** Cesty a plány ignorující selhání a zotavení, kde skutečné služby skutečně bolí.
- **Zanedbané nástroje zaměstnanců.** Interní systémy brané jako druhořadé, takže jejich tření prosakuje rovnou k zákazníkovi.
- **Amnézie při předávkách.** Kontext ztracený při každém převodu mezi týmem, systémem nebo kanálem, takže uživatel svou situaci vysvětluje znovu a znovu.
- **Lichotivé metriky.** Místní cíle po kanálech, které zůstávají zelené, zatímco výsledek od konce do konce potichu selhává.

## Model zralosti

- **Úroveň 1, zahájení:** Každý kanál a tým se navrhuje a provozuje izolovaně, reaktivně. Službu od konce do konce nikdo nevlastní, chybí mapa cesty i plán služby a selhání v zákulisí zůstávají neviditelná, dokud se neprojeví jako stížnosti. Uživatelé se běžně opakují napříč kanály, protože se na celek nikdo nepodíval.
- **Úroveň 2, rozvoj:** Některé cesty jsou zmapovány a nejhorší mezery mezi kanály známy, ale praxe je záplatovaná a závisí na nadšení jednotlivců. Mapy cest existují, ale do zákulisí zřídka dosáhnou, vlastnictví je stále po kanálech, nástroje zaměstnanců jsou dodatečný nápad a kde se vůbec blueprintuje, liší se to tým od týmu.
- **Úroveň 3, standardizace:** Klíčové cesty jsou zakresleny od jeviště po zákulisí s provozními zaměstnanci zdokumentovanou metodou uplatňovanou konzistentně v celé organizaci. Jmenovaní vlastníci služeb odpovídají od konce do konce, předávky jsou výslovné smlouvy s odsouhlaseným kontextem, nástroje zaměstnanců se navrhují záměrně a přístup je vynucovaný, ne volitelný.
- **Úroveň 4, řízení:** Služba se měří a řídí daty. Dokončení od konce do konce, doba od konce do konce (včetně neviditelných čekání v zákulisí), námaha uživatele, poptávka ze selhání a propady mezi kanály se sledují proti základním hodnotám a selhání předávek i zdvojené sbírání dat se vyčíslují, ne předpokládají. Plány se udržují aktuální, vlastníci služeb se drží cílů od konce do konce a rozhodnutí o změnách stojí na těchto důkazech, ne na místních metrikách kanálů.
- **Úroveň 5, orchestrace:** Návrh týmů a služeb je sladěn, takže vlastnictví následuje cestu a organizace je uspořádána kolem cílů uživatelů a životních událostí, ne oddělení. Metriky od konce do konce řídí prioritizaci, organizace průběžně zakresluje, měří a přetváří zážitek i provoz společně a přizpůsobuje celou službu, jak se posouvají potřeby uživatelů, kanály a hranice mezi týmy.

## Náměty k diskusi

1. Když cesta překračuje několik týmů, je lepší jmenovat jednoho vlastníka od konce do konce, nebo překreslit týmy kolem cesty, a co volbu určuje?
2. Kolik kvality služby lze spravit lepším návrhem jeviště a kolik vyžaduje změnit zákulisí nebo organizační schéma?
3. Kde se ve vaší službě uživatelé nejčastěji musejí opakovat a co by stála verze „řekněte nám to jednou“?
4. Jak financovat a upřednostňovat nástroje zaměstnanců, když jsou jejich uživatelé vázaní a nemohou hlasovat nohama?
5. Měly by se služby organizovat kolem životních událostí nebo cílů uživatelů, i když to přímo protíná vaše linie financování a vykazování?
6. Která jediná metrika od konce do konce by nejlépe řekla, zda celá služba funguje, a proč ji dnes nesledujete?

## Hlavní poznatky

- Navrhujte celou službu napříč kanály a časem, ne jednu obrazovku, a pamatujte, že uživateli je jedno, kde jsou hranice vašich týmů.
- Jeviště a zákulisí jsou jeden systém; skvělý zážitek je jen tak dobrý, jak dobře ho unese provoz za ním.
- Plán služby je vaším jádrovým artefaktem: spojuje kontaktní body na jevišti s lidmi, systémy a předávkami v zákulisí, které je zajišťují.
- Organizační schéma se ve službě projeví (Conwayův zákon), proto se návrh služby a návrh týmů musí hýbat spolu.
- Nástroje zaměstnanců a předávky mezi týmy berte jako prvořadé součásti služby, protože jejich tření doléhá na zákazníka.
- Službu měřte od konce do konce, od prvního záměru po skutečný výsledek, a organizujte se kolem cíle uživatele nebo životní události místo oddělení.

## Reference a další četba

- Marc Stickdorn and Jakob Schneider, *This Is Service Design Thinking*
- Marc Stickdorn, Markus Edgar Hormess, Adam Lawrence, and Jakob Schneider, *This Is Service Design Doing*
- Andy Polaine, Lavrans Lovlie, and Ben Reason, *Service Design: From Insight to Implementation*
- Lynn Shostack, "Designing Services That Deliver," *Harvard Business Review*
- Matthew Skelton and Manuel Pais, *Team Topologies*
- Melvin Conway, "How Do Committees Invent?", *Datamation*
- UK Government Digital Service, *Service Manual* and the *Service Standard*
- U.S. General Services Administration, *18F Methods* and the U.S. Digital Service *Playbook*
- Nielsen Norman Group, articles on service blueprinting and customer journey mapping
