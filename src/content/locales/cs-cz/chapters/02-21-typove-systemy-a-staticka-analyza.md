# 2.21 Typové systémy a statická analýza

## Přehled a motivace

Většina vad se chytí pozdě, za běhu, testem, uživatelem nebo incidentem. Celá jejich třída se tak daleko vůbec nemusí dostat. [Typový systém](https://en.wikipedia.org/wiki/Type_system) a dobrý nástroj [statické analýzy programu](https://en.wikipedia.org/wiki/Static_program_analysis) čtou váš kód dřív, než běží, a dokazují, že určité chyby nemohou nastat: řetězec použitý tam, kde je třeba číslo, dereference null, proměnná čtená před zápisem, neošetřený případ. Tato kapitola je o posouvání správnosti doleva, blíž k okamžiku, kdy řádek píšete, kde oprava stojí vteřiny místo stránky v rozboru incidentu.

Statická analýza je jakákoli technika, která zkoumá zdrojový nebo zkompilovaný kód bez spuštění. Nejrozšířenější podobou je typová kontrola, ale do rodiny patří i lintery (nástroje označující stylistické a správnostní vzorce), analyzátory toku dat a na druhém konci formální verifikace. Společným příslibem je třída záruk, kterou dostanete zdarma při každém sestavení, navždy, bez testu, který byste psali, a recenzenta, který by si musel vzpomenout. Proto tato disciplína stojí vedle standardů kódování (kapitola 2.1), zásad návrhu softwaru (kapitola 2.2) a strategie testování (kapitola 2.4): je to další automatizovaný způsob, jak udělat velkou kódovou bázi bezpečnou ke změnám.

U velkých týmů se hodnota skládá. Když na sdíleném systému pracují stovky inženýrů, typová signatura je smlouva, kterou kompilátor vymáhá na každém z nich, a kontrola v pipeline je recenzent, který se neunaví a nikdy nenadržuje. V podnikovém prostředí to snižuje náklady zaškolení a integrace, protože typy dokumentují záměr a analyzátory chytají chyby, které dělají nováčci. Ve státní správě a dalších systémech s vysokými sázkami, kde špatná odpověď může odepřít dávku nebo odhalit data, jsou strojově ověřené záruky dokladem: ukazují auditorovi, že celé kategorie vad jsou z konstrukce nemožné, ne jen neotestované. To přímo souvisí s kvalitou softwaru (kapitola 2.11) a bezpečností aplikací (kapitola 4.2).

## Klíčové zásady

- Posouvejte správnost doleva: chytejte vadu při psaní, ne v produkci.
- Dávejte přednost zárukám, které ověřuje stroj, před konvencemi, které si musí pamatovat lidé.
- Zakódujte záměr do typů, aby nepřípustné stavy vůbec nešly vyjádřit.
- V dynamickém kódu zavádějte typy postupně; nemusíte všechno, nebo nic.
- S varováními zacházejte jako s chybami a základní hodnotu utahujte, aby se jen zlepšovala.
- Spouštějte tytéž analyzátory v editoru i v pipeline s totožnými pravidly.
- Falešné poplachy řešte ukázněným, zdůvodněným a zrecenzovatelným potlačením.

## Doporučení

### Mezi statickým a dynamickým typováním volte s otevřenýma očima

Ve staticky typovaném jazyce se typy kontrolují dřív, než program běží; v [dynamicky typovaném](https://en.wikipedia.org/wiki/Dynamic_programming_language) se kontrolují za běhu, pokud vůbec. Ani jedno není univerzálně správné a poctivé zarámování je směna záruk za pružnost. Statické typování koupí strojově ověřené smlouvy, refaktorování, kterému lze věřit, a nástroje (automatické doplňování, bezpečné přejmenování, skok na definici), které vědí, co věci jsou. Dynamické typování koupí rychlé prototypování, úsporný kód a nízkou obřadnost, která svědčí skriptům a průzkumné práci. Čím větší, dlouhověkější a sázkově vyšší systém, tím víc se vyplácí statická strana, protože cena refaktorování celé kódové báze i cena typové chyby za běhu roste s rozsahem.

Buďte přesní v druhé, ortogonální ose: silné proti slabému typování. Silně typovaný jazyk odmítá tiše přetypovat neslučitelné typy (přičtení čísla k řetězci vyvolá chybu); slabě typovaný tiše konvertuje a plodí překvapení jako `"3" + 4` s výsledkem, který jste nezamýšleli. Můžete mít statické a slabé, nebo dynamické a silné. Když hodnotíte jazyk, ptejte se na obě otázky zvlášť, protože „silné“ je často to, co lidé skutečně chtějí, když říkají „typované“.

### Opřete se o odvozování typů, aby typy zůstaly levné

Běžnou námitkou proti statickému typování je šum psaní typu na každý řádek. [Odvozování typů](https://en.wikipedia.org/wiki/Type_inference) většinu té ceny odstraní: kompilátor odvodí typy z kontextu, takže anotujete hranice (signatury funkcí, veřejná rozhraní) a vnitřek necháte odvodit. Moderní jazyky odvozují agresivně a dávají bezpečí statické kontroly se stručností dynamického kódu. Přijměte domácí pravidlo, které anotuje části, na něž se čtenář spoléhá jako na smlouvu, exportované funkce a veřejné typy, a místní proměnné nechává odvozování. Signatury tak zůstávají poctivé a samodokumentující a vnitřek je bez nepořádku, což navazuje na cíle čitelnosti z kapitoly 2.1.

### Udělejte nepřípustné stavy nevyjádřitelnými

Nejmocnější myšlenkou praktického návrhu typů je utvářet typy tak, aby špatný stav nešel zapsat. Je-li objednávka buď „koncept“ bez platby, nebo „podaná“ s platbou, nemodelujte ji jako jednu strukturu s nulovatelnými poli, kde koncept může omylem nést platbu a podaná objednávka žádnou. Modelujte ji jako [součtový typ](https://en.wikipedia.org/wiki/Tagged_union) (také tagované sjednocení, diskriminované sjednocení nebo variantu): hodnotu, která je právě jedním z pevné sady tvarů, z nichž každý nese vlastní data. Neplatné kombinace teď neexistují a kód zpracovávající hodnotu musí počítat s každým případem, jinak si kompilátor stěžuje. Z běhového „tohle by se nikdy nemělo stát“ se stane kompilační „tohle se stát nemůže“, a o to přesně jde.

Tentýž instinkt pohání několik každodenních nástrojů. Pro pevnou sadu stavů použijte výčtový typ místo magického řetězce. Zvalidovanou hodnotu zabalte do odlišného typu (`EmailAddress` místo holého řetězce), aby „nezvalidovaný vstup“ a „zvalidovaný e-mail“ byly různé typy, které kompilátor drží od sebe. Je to typové vyjádření kázně validace na hranicích ze zpracování chyb (kapitola 2.20): zvalidujte jednou na okraji, převeďte do typu, který záruku zakóduje, a vnitřek ať jí věří.

### Nulovatelnost a generika berte vážně

[Nulový ukazatel](https://en.wikipedia.org/wiki/Null_pointer), jehož vynálezce ho nazval svou „chybou za miliardu dolarů“, je nejběžnější způsob, jakým statický typový systém dřív lhal: hodnota typovaná jako řetězec mohla být tajně null a zjistili jste to pádem. Moderní typové systémy to opravují výslovnou nulovatelností. Hodnota je buď `String`, který nikdy není null, nebo `Option`/`Maybe`/nulovatelný typ, který před použitím musíte rozbalit, a kompilátor vás nutí ošetřit prázdný případ. Nabízí-li jazyk nenulovatelné typy nebo volitelný typ, používejte je všude a holý nulovatelný berte jako pach. Odstraní to celý rod produkčních pádů.

[Generika](https://en.wikipedia.org/wiki/Generic_programming), také zvaná parametrický polymorfismus, dovolí psát kód fungující nad mnoha typy bez opuštění typového bezpečí: `List<T>` je seznam nějakého konkrétního typu `T` ověřeného při kompilaci, ne seznam netypovaných věcí, které přetypováváte a modlíte se. Sahejte po generikách, abyste stavěli opakovaně použitelné kontejnery, funkce a abstrakce, které zůstanou silně typované. Spojení součtových typů, nenulovatelných typů a generik je to, co modernímu typovému systému dovoluje vyjádřit skutečná doménová pravidla, ne jen značkovat primitiva.

### Do stávajícího dynamického kódu zavádějte typy postupně

Abyste získali přínosy typování, nemusíte dynamickou kódovou bázi přepisovat. [Postupné typování](https://en.wikipedia.org/wiki/Gradual_typing) dovoluje soužití typovaného a netypovaného kódu, takže typy přidáváte po částech tam, kde se nejvíc vyplatí. Mnoho ekosystémů to dnes přímo podporuje: typové nápovědy v Pythonu kontrolované samostatným typovým kontrolorem, typovanou nadmnožinu překládanou do dynamického jazyka nebo typové anotace navrstvené na stávající runtime. Začněte na hranicích a v nejkritičtějších modulech (peněžní kód, bezpečnostní kód, datový model), kontrolu zapněte v benevolentním režimu a časem ji zpřísňujte. Přidejte pravidlo, že nový kód musí být typovaný, i když starý teprve dohání. Během několika čtvrtletí se velká netypovaná kódová báze dostane do bodu, kde je většina změn typově kontrolována, a nejdůležitější části jsou pokryty nejdřív.

### Spouštějte lintery, typové kontrolory a hlubší analyzátory dohromady

Typová kontrola je jedna vrstva; přidejte další. Nástroj [lint](https://en.wikipedia.org/wiki/Lint_(software)) chytá podezřelé vzorce, které typový kontrolor přehlíží: přiřazení, které je vždy pravdivé, nepoužitou proměnnou, propadnutí ve switchi, zdroj, který se nikdy nezavře. Hlubší analyzátory uvažují o chování programu. [Analýza toku dat](https://en.wikipedia.org/wiki/Data-flow_analysis) sleduje, jak hodnoty putují kódem, aby odpověděla na otázky typu „použije se tato proměnná někdy před přiřazením“ nebo „může tento popisovač souboru uniknout chybovou cestou“. Mnoho těchto nástrojů stojí na [abstraktní interpretaci](https://en.wikipedia.org/wiki/Abstract_interpretation), technice, která program spouští abstraktně nad množinami možných hodnot (například „kladné“, „nula“ nebo „záporné“ místo přesných čísel), aby dokázala vlastnosti všech běhů naráz, aniž by jediný spustila.

Některé analyzátory sedí vedle bezpečnostních nástrojů. Statické testování bezpečnosti aplikací (SAST) prohledává zdroj kvůli vzorcům zranitelností jako injekce, nebezpečná deserializace nebo nedůvěryhodná data dosahující nebezpečného místa a sdílí zde popsanou mašinérii toku dat; berte ho jako součást této rodiny a koordinujte s bezpečností aplikací (kapitola 4.2). Praktickým doporučením je vrstvená sada: rychlý linter na styl a zjevné chyby, typový kontrolor na smlouvy a jeden nebo více hlubších analyzátorů na vlastnosti důležité pro vaši doménu. Konfigurujte je ze souborů ve správě verzí, aby pravidla byla pro všechny stejná.

### S varováními zacházejte jako s chybami a základní hodnotu utahujte

Varování, které neshodí sestavení, bude ignorováno. Jakmile se log naplní stovkami tolerovaných varování, nikdo ho nečte a to podstatné se skryje v šumu. Přijměte politiku „varování jsou chyby“, aby nové varování shodilo sestavení a opravilo se v okamžiku, kdy je to nejlevnější. U staré kódové báze s tisíci existujících varování ten přepínač přes noc nepřehodíte, proto použijte rohatku: současný počet zaznamenejte jako základní hodnotu, blokujte každou změnu, která ho zvýší, a postupně ho snižujte. Základní hodnota smí jen klesat. Dovolí to zapnout přísné pravidlo dnes bez obřího úklidu předem a zaručí, že situace se nikdy nezhorší a stabilně se zlepšuje.

### Zapojte analýzu do editorů a CI s rychlou zpětnou vazbou

Statická analýza se vyplácí nejvíc, když je zpětná vazba okamžitá. Tytéž kontroly spouštějte v editoru, přes [Language Server Protocol](https://en.wikipedia.org/wiki/Language_Server_Protocol) nebo ekvivalent, aby vývojář viděl chybu při psaní, ještě před uložením. Pak spusťte totožnou sadu pravidel v průběžné integraci (CI), aby se nic nesloučilo bez projití, a propojte ji s pipeline z kapitoly 8.1. Obojí se musí shodovat: je-li editor shovívavý a CI přísná, nebo naopak, lidé ztratí důvěru v obě. Analýzu držte dost rychlou, aby běžela při každé změně, cachujte výsledky a kde to jde, analyzujte jen to, co se změnilo, aby kontrola byla pomocí, ne daní. Když editor a pipeline vymáhají tatáž pravidla stejně, standard přestane být dokumentem, na který se zapomíná, a stane se vlastností prostředí.

### Formální verifikaci si nechte pro kód, který ji ospravedlňuje

Na druhém konci spektra leží [formální verifikace](https://en.wikipedia.org/wiki/Formal_verification): matematický důkaz, že program splňuje přesnou specifikaci, ne jen že projde testy. Techniky sahají od model checkingu (vyčerpávající prozkoumání stavů systému) po dokazování vět a závislé typy (typy dost výrazné, aby zakódovaly celé specifikace). Je to nejhlubší dostupná záruka a nejdražší na výrobu, takže si své místo zaslouží jen tam, kde je vada katastrofální nebo ji certifikace vyžaduje: kryptografické knihovny, kód řízení letu, hypervizor, kritický protokol. Pro většinu softwaru jsou správnou investicí silné typy a dobré analyzátory, které zachytí většinu přínosu za zlomek nákladů. Vězte, že formální metody (uvedené v kapitole 2.12) existují a kde leží čára, abyste po nich sáhli záměrně u vzácné komponenty, která je potřebuje.

### Potlačení udržujte poctivé

Žádný analyzátor není dokonalý a kázeň, která odlišuje důvěryhodný nástroj od ignorovaného, je to, jak zacházíte s jeho chybami. Každý seriózní nástroj dovoluje nález potlačit. Vyžadujte, aby každé potlačení bylo úzké (jeden řádek nebo jeden nález, nikdy celý soubor nebo pravidlo), neslo v komentáři důvod a bylo vidět v revizi jako jakýkoli jiný kód. Plošné vypnutí na vrcholu souboru je způsob, jak pokrytí potichu shnije. Potlačení pravidelně auditujte a jejich rostoucí hromadu berte jako signál, že pravidlo je špatně nastavené nebo kód má skutečný problém, který někdo skrývá. Poctivé potlačování udržuje nástroj důvěryhodný; tiché a plošné ho mění v divadlo.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Statické typování | Strojově ověřené smlouvy; bezpečné refaktorování; bohaté nástroje | Víc obřadnosti na začátku; pomalejší rané prototypování |
| Dynamické typování | Rychlé psaní; pružné; málo obřadnosti | Typové chyby vyplavou za běhu; refaktorování je riskantní |
| Odvozování typů | Bezpečí se stručností; méně šumu anotací | Odvozené typy mohou při přehnaném použití zastřít záměr |
| Postupné typování | Postupné zavádění; kritický kód pokryt nejdřív | Netypované okraje dál prosakují; částečné záruky |
| Lintování a analýza toku dat | Chytají chyby, které typy minou; levné na spuštění | Falešné poplachy; šum, nejsou-li nakonfigurované |
| Varování jako chyby s rohatkou | Nové problémy blokovány; základní hodnota se jen zlepšuje | Může působit překážkově; potřebuje politiku potlačení |
| Formální verifikace | Nejsilnější záruka; dokazuje vlastnosti pro všechny vstupy | Drahá, specializovaná; zřídka ospravedlněná |

Opakujícím se napětím jsou záruky proti tření. Každý stupeň k přísnějšímu typování a hlubší analýze koupí třídu chyb, které se stanou nemožnými, a každý stupeň přidá obřadnost, dobu běhu nástroje a občasný falešný poplach, který vývojáře stojí minuty. Vyřešte to podle sázek a životnosti. Jednorázový skript nebo pokusný prototyp chce lehký, rychlý, dynamický konec. Účetní kniha plateb, kontrola oprávnění nebo systém, který bude státní správa provozovat patnáct let, chce silné typy, vrstvené analyzátory, varování jako chyby a pro své nejnebezpečnější jádro možná formální důkaz. Přizpůsobte důslednost ceně omylu a odvozování a postupným zaváděním udržte tření dostupné.

## Otázky k diskusi s týmem

1. **Kde v naší kódové bázi by typový systém předešel posledním několika produkčním incidentům a víme to?** Většina týmů se o typování hádá v abstraktu, ačkoli doklady leží v jejich vlastní historii incidentů. Vytáhněte posledních deset až dvacet produkčních vad a roztřiďte je: kolik z nich byl null tam, kde se čekala hodnota, špatný tvar předaný přes hranici, neošetřený případ, řetězcově typovaná hodnota, která se rozjela? Přesně tyto vady typový kontrolor a linter chytí zdarma. Spadá-li do té skupiny velký díl incidentů, máte konkrétní argument vyjádřitelný v penězích pro silnější typování v modulech, kde nastaly. Spadá-li jich tam téměř nic, vaše chyby žijí jinde (logika, souběžnost, požadavky) a těžší typování nemusí být nejcennější tah. Tak či onak nahradíte názor daty.

2. **Kdybychom zavedli postupné typování, kde bychom začali a co by znamenalo „hotovo dost“?** Zapnout kontrolu nad velkou dynamickou kódovou bází je program, ne přehození vypínače, a o úspěchu, nebo uvíznutí rozhoduje pořadí. Proberte, které moduly nesou největší riziko (peníze, ověřování, jádrový datový model), a proto si zaslouží typy nejdřív, a které jsou stabilní a s nízkými sázkami, takže zatím mohou zůstat netypované. Dohodněte se na pravidle pro nový kód (typovaný od prvního dne), aby netypovaná plocha přestala růst, zatímco ukrajujete z backlogu. Definujte cíl: třeba typovaná signatura každé veřejné funkce, každá hranice zvalidovaná do typu a kontrola v přísném režimu na kritických balíčcích. Bez definované cílové pásky se postupné typování stane věčným a napůl pokrytým, což je to nejhorší z obou světů.

3. **Jaká je naše politika, když se statický analyzátor mýlí, a udržuje nástroj důvěryhodný?** Každý analyzátor dává falešné poplachy a způsob, jak s nimi zacházíte, určuje, zda nástroj zůstane užitečný, nebo ho z frustrace vypnou. Proberte konkrétní případy: když je nález skutečný falešný poplach, je potlačení úzké, okomentované důvodem a viditelné v revizi, nebo někdo vypne celé pravidlo pro celý repozitář? Podívejte se na současná potlačení: kolik jich je, nesou zdůvodnění a kdy je naposledy někdo auditoval? Hromada nevysvětlených širokých potlačení znamená, že pokrytí je potichu duté. Cílem je sdílená a vymáhaná kázeň, která udržuje analyzátor věrohodný, aby se jeho nálezům věřilo a jednalo se podle nich, místo reflexivního umlčování.

4. **Na kterých jazycích a analyzátorech se standardizujeme a jak udržíme jednu sadu pravidel, když se náš stack tříští mezi týmy?** Když stovky inženýrů pracují v několika jazycích, sklouznutí každého týmu k vlastnímu kontroloru, vlastním pravidlům lintu a vlastnímu nastavení přísnosti potichu ničí záruku, protože smlouva vymáhaná v jednom repozitáři je v dalším jen návrh. Protilehlý tah je skutečný: centrální standardizace dává přenositelné inženýry a jednotné auditní doklady, ale sada pravidel vnucená z centra může bojovat s idiomy jazyka nebo zpomalit tým, který měl pro vlastní konfiguraci dobré důvody. Přineste soupis jazyků v produkci, analyzátorů a verzí, které každý tým používá, a diff jejich sad pravidel, aby posun byl vidět, ne předpokládán. V podnikovém nebo státním prostředí svažte odpověď s nákupem a auditem: jediná konfigurace ve správě verzí, kterou dědí každý repozitář, dovolí auditorovi potvrdit, že tytéž kontroly proběhly všude, a brání dodavateli dodat kód za slabších pravidel, než jaká musí plnit vaši lidé.

5. **Jak rychlá je naše analýza a ve kterém bodě ji lidé začnou obcházet?** Kontrola je zárukou, jen když běží při každé změně, a v okamžiku, kdy činí smyčku úprava a sestavení bolestivou, inženýři se ji naučí přeskakovat, místně vypínat nebo slučovat s červenou a slibovat, že to opraví později. Napětí je mezi hloubkou a rychlostí: hlubší průchod toku dat nebo bezpečnosti najde chyby, které rychlý linter mine, ale trvá-li celá sada dvacet minut, lidé na ni přestanou čekat, a kontrola, na kterou nikdo nečeká, nechrání nic. Přineste do diskuse skutečná čísla: latenci zpětné vazby v editoru, čas fáze analýzy v CI, míru zásahů cache, jak často se sestavení sloučí s přeskočenými nebo přebitými kontrolami a kolik běhu je inkrementální proti plnému. U velké nebo veřejné organizace přidejte účet za výpočty a náklad propustnosti, protože ve velkém je pomalá povinná fáze analýzy zároveň rozpočtová položka i fronta, která zdržuje každé vydání, a poctivou nápravou bývá inkrementální analýza a cache, ne tiché uvolnění pravidel.

6. **Jaké strojově ověřené doklady dokážeme skutečně předložit auditorovi a které kritické invarianty pokrývají?** V regulovaných systémech a systémech s vysokými sázkami je smyslem typování a statické analýzy prokazatelný důkaz, že celé třídy vad jsou z konstrukce nemožné, nad rámec každodenních chyb, kterým brání, a to tvrzení je bezcenné, neumíte-li ukázat, které invarianty se vymáhají a kde. Kompromis je rozsah proti nákladům: dokázat víc (nenulovatelnost všude, součtové typy pro každý legální stav, formální verifikaci jádrového výpočtu) koupí silnější doklady, ale každý krok v důslednosti nahoru stojí anotační námahu, čas specialistů a složitost sestavení, které u kódu s nízkými sázkami možná nepotřebujete. Přineste mapu bezpečnostně kritických modulů se zárukami, které každý dnes nese, seznam otevřených potlačení se zdůvodněním a mezery, kde kritické pravidlo vymáhá konvence místo kompilátoru. U státu nebo regulovaného podniku to rámujte jako certifikační doklady: auditor by měl umět vystopovat požadovanou vlastnost ke strojově ověřenému typu nebo důkazu a vidět log potlačení, který dokumentuje každou výjimku, takže soulad stojí na artefaktech vytvářených nástroji, ne na ruční revizi dodatečně.

## Pohled podle sektoru

**Startup.** Vyhrává rychlost, proto sáhněte po nejlevnějším bezpečí, které vás nebrzdí: silně typovaný jazyk nebo typový kontrolor v benevolentním režimu a rychlý linter v editoru, a nejdřív otypujte peněžní a ověřovací kód. Formální verifikaci a hluboké sady toku dat úplně vynechte; stojí čas, který nemáte. Výnosem, který chcete brzy, je refaktorování, kterému lze věřit u deseti tisíc řádků, proto kontrolu zapněte dřív, než je kódová báze na zkrocení příliš velká.

**Malá firma.** Bez specialisty na statickou analýzu dávejte přednost jazyku a sadě nástrojů, kde dobrá výchozí nastavení přicházejí vestavěná, ne sadě, kterou musíte ladit a opatrovat. Kupte analýzu vestavěnou v IDE a hostované CI místo stavění vlastní platformy a držte sadu pravidel blízko komunitnímu standardu, aby ji dodavatel nebo nový zaměstnanec poznal. Varování jako chyby a malé typované jádro berte jako tahy s největší pákou, které váš omezený rozpočet může udělat.

**Podnik.** Práce spočívá ve správě napříč mnoha týmy: jedna konfigurace ve správě verzí, kterou dědí každý repozitář, totožná pravidla v editoru i pipeline a utahovaná základní hodnota, aby pokrytí žádného týmu nemohlo potichu klesnout. Standardizujte analyzátory, sledujte typové pokrytí a počty potlačení jako portfoliové metriky a potlačení auditujte v pevné kadenci, aby strojově ověřené záruky zůstaly natolik jednotné, že se na ně auditor spolehne. Rozpočtujte platformní tým, který vlastní sdílenou konfiguraci, protože konzistence napříč tisíci inženýry se sama neudrží.

**Státní správa.** Vévodí nákup, transparentnost a dlouhé životnosti. Ve smlouvách požadujte, aby dodavatelé splnili tatáž pravidla analýzy jako vaši lidé a předali konfiguraci a logy potlačení jako dodávky, aby záruka přežila výměnu dodavatele. U logiky nároků a plateb dávejte přednost strojově ověřeným dokladům před ručním ujišťováním, formální verifikaci si nechte pro výpočty, jejichž selhání by nezákonně odepřelo dávku, a každé potlačení dokumentujte pro audit po desetiletí a déle, kdy bude systém běžet.

## Příklady

**Startup.** Šestičlenný startup staví produkt v dynamickém jazyce kvůli rychlosti, což mu dobře slouží, dokud refaktorování u deseti tisíc řádků nezačne vyvolávat typové chyby za běhu, které najdou až v produkci. Zavedou postupné typování: zapnou typový kontrolor v benevolentním režimu, nejdřív přidají typové nápovědy do jádrového doménového modelu a platebního kódu a stanoví pravidlo, že všechny nové moduly jsou plně typované. Kontrolor a linter zapojí do editoru a CI s totožnou konfigurací, nová varování berou jako chyby a stávající utahují dolů. Během dvou čtvrtletí zmizí pády z neshodných tvarů, refaktorování přestane děsit a automatické doplňování nováčka skutečně ví, co každá funkce vrací. Investice stála pár inženýrských týdnů a odstranila opakující se zdroj chyb viditelných zákazníkům.

**Podnik.** Globální banka standardizuje statickou analýzu napříč tisíci inženýry. Každý repozitář dědí sdílenou konfiguraci: typový kontrolor v přísném režimu, linter, analyzátor toku dat a skener SAST na bezpečnostní vzorce, vše běžící v editoru a vymáhané v pipeline, takže nic se nesloučí bez projití. Doménové typy v kódu, který pohybuje penězi, dělají nepřípustné stavy nevyjádřitelnými: zaúčtovaná a čekající transakce jsou různé typy, měny jsou typované, takže nelze sčítat dolary s eury, a zvalidované vstupy jsou odlišné typy od surových. Varování jsou chyby a základní hodnota každého týmu smí jen klesat. Potlačení vyžadují zdůvodnění a auditují se čtvrtletně. Protože jsou záruky strojově ověřené a jednotné, auditoři vidí, že celé třídy vad jsou z konstrukce nemožné, a inženýři se s jistotou pohybují v neznámých službách.

**Státní správa.** Národní daňový úřad modernizuje systém výpočtu dávek, který musí být správný a vysvětlitelný po léta. Jádrová logika nároků je napsaná v silně typovaném jazyce, kde doménový model zakódovává pravidla: status žadatele je součtový typ pokrývající každý právní případ, peněžní částky jsou vyhrazený typ, který nelze zaměnit s počty, a žádná hodnota, která by mohla chybět, nezůstává holým nulovatelným typem. Statická analýza běží v CI jako brána a bezpečnostně nejkritičtější výpočetní modul je navíc ověřen formálními metodami, které dokazují, že klíčové invarianty platí pro všechny vstupy, čímž splňuje certifikační požadavky. Každé potlačení je zdokumentované pro audit. Když původní autoři odejdou, nástupci zdědí kód, jehož smlouvy vymáhá kompilátor, takže ho mohou bezpečně měnit o desetiletí později.

## Obchodní zdůvodnění: motivace, ROI a TCO

Výnosem typování a statické analýzy je posun místa, kde za vady platíte. Vada chycená typovým kontrolorem v editoru stojí vteřiny; tatáž vada chycená v produkci stojí incident, vyšetřování, možnou újmu zákazníků a regulatorní nález. Studie ekonomiky vad opakovaně ukazují, že cena roste řádově v každé fázi, kterou chyba přežije, od psaní přes revizi a test po produkci. Statická analýza přesouvá celou kategorii vad do nejlevnější fáze, při každém sestavení, bez práce na jednotlivé vadě. To je pevný, většinou jednorázový náklad na nastavení, který koupí neomezený proud odvrácených vad, a to je blízko nejlepší páce v inženýrství.

Náklady jsou skutečné, ale skromné a soustředěné na začátek. Vybíráte a konfigurujete nástroje, platíte nějakou obřadnost v anotacích (zmírněnou odvozováním), trávíte inženýrský čas postupným typováním starého kódu a přijímáte občasné falešné poplachy. Proti tomu zvažte celkové náklady vlastnictví alternativy: každou typovou chybu, která dorazí do produkce, každé riskantní refaktorování, kterému se vyhnete, protože nic nezaručuje správnost, každé pomalé zaškolení, protože kód nedokumentuje vlastní smlouvy, a v regulovaném prostředí každý audit, který je nutné splnit ruční revizí místo strojově ověřených dokladů. Argument vedení předložte tak, že ho svážete s metrikami, které už sleduje: mírou selhání změn, mírou uniklých vad, průměrnou dobou zotavení a podílem incidentů způsobených odvratitelnými typovými a nulovými chybami. Graf, který přesvědčí, je vaše vlastní historie incidentů roztříděná podle toho, zda by je kontrola chytila.

## Antivzory a úskalí

- **Únikový poklop jako zvyk:** přetypování na `any`, `dynamic` nebo netypovaný ekvivalent, aby se umlčela kontrola, což maže záruku přesně tam, kde jste ji nejvíc potřebovali.
- **Všechno řetězcově typované:** předávání holých řetězců a netypovaných map přes hranice místo modelování stavů skutečnými typy, takže kompilátor nemůže pomoci.
- **Standardně nulovatelné:** nechávat hodnoty nulovatelnými, ačkoli jazyk nabízí nenulovatelné a volitelné typy, a tak uchovávat chybu za miliardu dolarů.
- **Varování, která nikdy neselžou:** tisíce tolerovaných varování, v nichž je to důležité neviditelné, protože sestavení nikdy nic neshodí.
- **Editor a CI se neshodují:** shovívavé místně a přísné v pipeline nebo naopak, takže vývojáři nevěří ani jednomu a sloučení lidi překvapují.
- **Plošné potlačení:** vypnutí celého pravidla nebo souboru místo jednoho zdůvodněného nálezu, které potichu vyprázdní pokrytí.
- **Divadlo analýzy:** spouštění nástrojů, jejichž nálezy nikdo nečte ani podle nich nejedná, takže zprávy se hromadí a hodnota je nulová.
- **Typování všechno, nebo nic:** odmítání začít, protože nelze otypovat vše najednou, a tím vzdání se velkých zisků z otypování kritického kódu nejdřív.
- **Verifikace všude:** sahání po formálních metodách u běžného kódu a utrácení vzácného úsilí specialistů tam, kde by stačily silné typy.

## Model zralosti

- **Úroveň 1 (Zahájení):** Typování a analýza jsou nahodilé a podle vývojáře. Dynamický kód nemá kontrolu, nebo statický jazyk běží s ignorovanými varováními. Typové chyby (null, špatné tvary, neošetřené případy) pravidelně dorazí do produkce a refaktorování budí strach, protože nic neověřuje správnost.
- **Úroveň 2 (Rozvoj):** Na některých projektech běží linter a případně typový kontrolor, ale pravidla se mezi týmy liší, varování neshazují sestavení a únikové poklopy a široká potlačení jsou běžné. Určitý přínos se dostavuje, ale pokrytí je nekonzistentní a důvěra v nástroje děravá.
- **Úroveň 3 (Standardizace):** Sdílená konfigurace ve správě verzí vymáhá typovou kontrolu a lintování v editoru i CI s totožnými pravidly v celé organizaci. Varování jsou chyby s utahovanou základní hodnotou, nulovatelnost a součtové typy se používají k tomu, aby nepřípustné stavy na hranicích byly nevyjádřitelné, a každé potlačení vyžaduje zdokumentovaný zrecenzovatelný důvod.
- **Úroveň 4 (Řízení):** Analýza se měří a řídí proti základním hodnotám. Typové pokrytí kritických modulů, počty varování, míry falešných poplachů, počty potlačení a podíl produkčních incidentů, které by kontrola chytila, se sledují proti výslovným cílům. Metriky fungují jako brána změn: pokrytí peněžního a ověřovacího kódu nesmí klesnout, rostoucí míra falešných poplachů spouští přenastavení pravidel a dashboardy ukazují, zda záruky skutečně drží, ne jen že jsou nakonfigurované.
- **Úroveň 5 (Orchestrace):** Analýza se průběžně zlepšuje a je začleněná napříč organizací. Postupné typování dosáhlo kritických modulů, analyzátory toku dat a bezpečnosti běží rutinně, pravidla se přizpůsobují vývoji jazyků a hrozeb a formální verifikace se záměrně uplatňuje na několik komponent, jejichž selhání by bylo katastrofální. Nástroje, metriky a sada pravidel se vracejí do návrhu, náboru a nákupu, takže se celá organizace stává stále bezpečnější ke změnám.

## Náměty k diskusi

1. Které nedávné produkční chyby by chytil typový kontrolor nebo linter a jaký podíl z celku představují?
2. Kde v doménovém modelu by součtový typ nebo zvalidovaný obalový typ proměnil běhové „nikdy by se nemělo stát“ v kompilační „stát se nemůže“?
3. Kdybyste zítra udělali z varování chyby, kolik by jich shodilo sestavení a jaká základní hodnota s rohatkou by vám dovolila politiku zavést bez úklidové křížové výpravy?
4. Spouštějí váš editor a pipeline úplně stejná pravidla a jak by vývojář zjistil, že se rozešly?
5. Kolik potlačení dnes žije v kódové bázi, kolik z nich nese zdůvodnění a kdy byla naposledy auditována?
6. Je v systému komponenta, jejíž selhání je dost katastrofální, aby ospravedlnilo formální verifikaci, a jak to poznáte?

## Hlavní poznatky

- Statické typování a analýza posouvají celou třídu vad do nejlevnější chvíle k opravě: při psaní kódu, při každém sestavení, bez práce na jednotlivé vadě.
- Dávejte přednost zárukám ověřovaným strojem před konvencemi, které si musí pamatovat lidé, a záměr kódujte do typů, aby nepřípustné stavy vůbec nešly vyjádřit.
- Nemusíte všechno, nebo nic: postupné typování dovolí pokrýt nejdřív kritický kód (peníze, ověřování, datový model), zatímco zbytek dohání.
- Varování berte jako chyby s utahovanou základní hodnotou, v editoru i CI spouštějte totožná pravidla a potlačení držte úzké, zdůvodněné a auditované.
- Přizpůsobte důslednost sázkám: silné typy a vrstvené analyzátory pro většinu systémů a formální verifikaci pro vzácnou komponentu, jejíž selhání je katastrofální.

## Reference a další četba

- Benjamin C. Pierce, *Types and Programming Languages*
- Simon Peyton Jones (ed.), *The Implementation of Functional Programming Languages*
- Flemming Nielson, Hanne Riis Nielson, and Chris Hankin, *Principles of Program Analysis*
- Patrick Cousot and Radhia Cousot, "Abstract Interpretation: A Unified Lattice Model for Static Analysis of Programs by Construction or Approximation of Fixpoints"
- Scott Wlaschin, *Domain Modelling Made Functional*
- Steve McConnell, *Code Complete: A Practical Handbook of Software Construction*
- Michael Barr and the MISRA Consortium, *MISRA C: Guidelines for the Use of the C Language in Critical Systems*
- Al Bessey et al., "A Few Billion Lines of Code Later: Using Static Analysis to Find Bugs in the Real World," Communications of the ACM
