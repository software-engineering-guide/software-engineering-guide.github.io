# 1.10 Efektivita inženýrství a produktivita vývojářů

## Přehled a motivace

Každý vedoucí velké softwarové organizace nakonec položí nějakou verzi téže otázky: zlepšujeme se ve stavbě softwaru a jak bychom to poznali? Tato kapitola je o poctivé odpovědi. **Efektivita inženýrství** je, jak dobře vaše organizace mění inženýrské úsilí v hodnotný a spolehlivý software. **Produktivita vývojářů** je její individuální a týmová stránka: kolik užitečného výstupu dokáže vývojář vytvořit a kolik času a pozornosti mu pracovní prostředí vrací, místo aby ho bralo.

Potíže začnou ve chvíli, kdy to někdo zkusí zredukovat na jediné číslo. Počítejte řádky kódu a lidé napíšou víc kódu. Počítejte story pointy a odhady se nafouknou. Počítejte commity, pull requesty nebo hodiny u stolu a odměníte pohyb místo pokroku. Produktivita znalostního pracovníka není počet součástek. Vývojář, který smaže deset tisíc řádků mrtvého kódu nebo stráví den párováním, aby kolega nezpůsobil produkční výpadek, odvedl skvělou práci, kterou žádná naivní metrika nezachytí. Poctivá odpověď na „jak jsme produktivní?“ je vícerozměrná a zkušenost vývojáře s prací bere jako skutečný signál, ne jako měkký.

S růstem na tom záleží víc, ne méně. V podniku s desítkami týmů se malá tření (pomalé sestavení, nestabilní testovací sada, dvoudenní čekání na prostředí) přes stovky inženýrů znásobí v obrovskou ztracenou kapacitu. Ve státní správě, kde výstup nemá tržní cenu, hrozí „divadlo výstupu“: měří se vytvořené dokumenty nebo uzavřené tikety, zatímco veřejná hodnota se neměří. Cílem této kapitoly je pomoci vám měřit a zlepšovat efektivitu inženýrské organizace a každodenní zkušenost jejích vývojářů bez ohýbání metrik, dozoru a žebříčků lidí proti sobě.

## Klíčové zásady

- **Produktivita je vícerozměrná.** Jediné číslo ji nezachytí. Jakákoli metrika nabízená jako *ta* míra je špatně.
- **Měřte, abyste odstranili tření, ne abyste řadili lidi.** Předmětem měření je systém, ne jednotlivec.
- **Triangulujte.** Spojte to, jak vývojáři říkají, že práce působí, s tím, co systémy skutečně zaznamenávají.
- **Zkušenost vývojáře jsou data.** Zpětnovazební smyčky, kognitivní zátěž a flow se dají měřit a stojí za zlepšení.
- **Předpokládejte, že se každá metrika bude ohýbat.** Navrhujte proti Goodhartovu zákonu více rozměry a poctivým záměrem.
- **S výsledky spojujte opatrně.** Efektivita by měla navazovat na obchodní hodnotu, aniž se stane cílem, který kazí.

## Doporučení

### Odmítněte past jediné metriky

První kázní je odmítnout jmenovat jedno číslo jako produktivitu. Řádky kódu, počty commitů, [velocity](https://en.wikipedia.org/wiki/Velocity_(software_development)) v story pointech a odpracované hodiny sdílejí osudovou vadu: měří aktivitu, ne hodnotu, a aktivitu lze nafouknout triviálně. To je [Goodhartův zákon](https://en.wikipedia.org/wiki/Goodhart%27s_law) v praxi: stane-li se míra cílem, přestane být dobrou mírou. Velocity vznikla jako vlastní pomůcka týmu pro předpovídání; jakmile manažer srovná body jednoho týmu s druhým, týmy tiše přeškálují odhady a číslo ztratí smysl. Když někdo žádá jediný KPI produktivity, berte to jako požadavek, který musíte přeformulovat, ne splnit. Nabídněte místo toho malou vyváženou sadu a vysvětlete, proč by je jedno číslo svedlo.

### Strukturujte měření rámcem SPACE

**Rámec SPACE** dává pět rozměrů, které stojí za to držet pohromadě: spokojenost a pohodu (**S**atisfaction), výkon (**P**erformance), aktivitu (**A**ctivity), komunikaci a spolupráci (**C**ommunication) a efektivitu a flow (**E**fficiency). Smyslem SPACE je vybrat alespoň několik rozměrů, nikdy jen jeden a nikdy všechny z téže kategorie. Metriky aktivity (commity, nasazení) lákají tím, že se snadno sbírají, ale samy zkreslují. Spojte je se signálem spokojenosti a signálem výkonu, aby se jeden rozměr nedal ohnout, aniž ho ostatní odhalí. Tým s víc nasazeními, u něhož spokojenost padá a míra selhání změn roste, není produktivnější a vyvážená sada to ukáže okamžitě.

### Zkušenost vývojářů berte jako smyčky zpětné vazby, kognitivní zátěž a flow

**Zkušenost vývojáře (DevEx)** je, jaké to je dělat tady inženýrskou práci, a je konkrétnější, než zní. Stojí na třech věcech, které lze měřit a zlepšovat. **Zpětnovazební smyčky** jsou, jak dlouho vývojář čeká, než zjistí, zda něco fungovalo: doba místního sestavení, trvání testovací sady, doba recenze kódu, doba nasazení. Pomalé smyčky nutí přepínat kontext a nečinně čekat. **[Kognitivní zátěž](https://en.wikipedia.org/wiki/Cognitive_load)**, celkové duševní úsilí, jaké úkol vyžaduje, roste, když vývojář musí kvůli drobné změně žonglovat s příliš mnoha nástroji, nezdokumentovanými systémy a zamotanými závislostmi. **[Flow](https://en.wikipedia.org/wiki/Flow_(psychology))** je stav soustředěného, produktivního ponoření, který ničí rozdrobené kalendáře a neustálá vyrušení. Když zkrátíte smyčku, odstraníte pojem, který musel vývojář držet v hlavě, nebo ochráníte blok soustředění, zlepšili jste produktivitu způsobem, který by žádné počítání aktivity nezaznamenalo. Je to tentýž ohled na DevEx, kterému platformní inženýrství slouží dlážděnými cestami a samoobsluhou (kapitola 8.4).

### Triangulujte vnímání se systémovými metrikami

Žádný jediný zdroj dat není sám důvěryhodný, proto kombinujte dva druhy. **Vnímaná data** přicházejí od vývojářů z **průzkumu zkušenosti vývojářů**: pravidelného, převážně anonymního dotazníku, který se ptá, jak sebejistě dodávají, kde ztrácejí čas a co je frustruje. **Systémová data** přicházejí z nástrojů: časy pipeline, latence recenzí, frekvence incidentů. Jedna opravují druhá. Průzkumy zachytí bolest, kterou přístroje minou, například demoralizující rotaci pohotovosti nebo obávanou starší službu. Systémové metriky zachytí problémy, které lidé znormalizovali a přestali hlásit. Když průzkum říká, že sestavení bolí, a data z pipeline potvrzují medián patnáct minut, máte prioritizovanou a obhajitelnou investici. Průzkum spouštějte v pravidelném rytmu, držte ho krátký a vždy uzavřete smyčku tím, že ukážete, co se kvůli němu změnilo.

### DORA používejte jako signál dodávání, ne jako žebříček

Čtyři metriky **[DevOps Research and Assessment](https://en.wikipedia.org/wiki/DevOps_Research_and_Assessment) (DORA)** (frekvence nasazení, doba průchodu změn, míra selhání změn a čas obnovy služby) jsou silné a výzkumem podložené čtení vaší schopnosti dodávat a párují rychlost se stabilitou, aby se jedna neobětovala druhé. Jejich hloubku vlastní kapitola 11.5 a dodávací pipeline, kterou měří, pokrývá kapitola 11.2; použijte je tam. Zde jde o to, jak je držet. DORA berte jako signál zdraví na úrovni týmu, který ukazuje, zda se váš systém dodávání zlepšuje, ne jako tabuli pro řazení týmů či jednotlivců. Ve chvíli, kdy se čísla DORA objeví v něčím hodnocení výkonu, začnou týmy dělit nasazení, aby nafoukly frekvenci, a skrývat incidenty, aby ochránily míru selhání, a signál zemře.

### Měřte systém, nikdy nedozorujte jednotlivce

Toto je čára, kterou nesmíte překročit. Metriky agregujte na úroveň týmu a organizace a používejte je k nalezení a odstranění tření. Nestavějte dashboardy, které řadí vývojáře podle commitů, hodin nebo „skóre produktivity“, a nedovolte, aby individuální telemetrie vstupovala do platů či povýšení. Dozor ničí psychologické bezpečí a důvěru, na nichž efektivní inženýrství stojí, a učí lidi optimalizovat metriku místo práce. Individuální růst a hodnocení patří do oddělených lidských mechanismů kariérních žebříčků a rozhovorů s manažerem (kapitola 1.3). Měření efektivity se ptá „co zpomaluje naše týmy?“. Nikdy se neptá „kdo je náš nejpomalejší inženýr?“.

### Útočte přímo na dřinu a tření

Jakmile vidíte, kde čas uniká, utraťte ho zpět. Velká část toho, co efektivitu omezuje, je **dřina**: ruční, opakovaná, automatizovatelná práce, která roste s rozsahem a nepřináší trvalou hodnotu (kapitola 9.1). Pomalé recenze jsou také tření, takže zeštíhlení recenzí kódu (kapitola 2.5) menšími změnami a jasnými očekáváními zkracuje ústřední smyčku zpětné vazby. Dlážděné cesty a samoobslužné platformy (kapitola 8.4) odstraňují celé kategorie čekání a kognitivní zátěže naráz. Rozpočtujte i proti [technickému dluhu](https://en.wikipedia.org/wiki/Technical_debt), nahromaděnému nákladu minulých zkratek, který zdaňuje každou budoucí změnu, protože kód, který nikdo nedokáže bezpečně upravit, je nejhlubší propadliště produktivity.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
| --- | --- | --- |
| Jediná metrika produktivity (řádky kódu, velocity, commity) | Levná, snadná, jedno číslo pro vedení | Okamžitě se ohne; měří aktivitu, ne hodnotu; rozežírá důvěru |
| Vyvážená sada ve stylu SPACE | Odolává ohýbání; odráží skutečnost | Víc práce se sběrem; hůř se shrnuje do jednoho údaje |
| Průzkum DevEx (vnímání) | Zachytí pociťovanou bolest, kterou přístroje minou | Subjektivní; vyžaduje důvěru a dotažení, aby zůstal poctivý |
| Systémové metriky (DORA, časy pipeline) | Objektivní, průběžné, v souhrnu těžko zfalšovatelné | Slepé k morálce a kontextu; nebezpečné na jednotlivce |
| Triangulace obojího | Každý zdroj opravuje druhý; robustní | Vyžaduje investici do nástrojů a kázně v průzkumu |

Ústředním napětím je důslednost proti poctivosti. Jediné číslo se snadno hlásí a snadno kazí; bohatý vícerozměrný obraz je poctivý, ale zaneprázdněnému vedoucímu se hůř sděluje. Vyřešte to volbou malé vyvážené sady (několik rozměrů SPACE plus průzkum plus DORA jako čtení dodávání), hlaste trendy místo momentek a výslovně říkejte, že čísla existují ke zlepšení systému, ne k bodování lidí. Chce-li vedení „jeden graf“, dejte mu trend několika doplňujících se signálů a odmítněte pokušení je zhroutit do falešného složeného ukazatele.

## Otázky k diskusi s týmem

1. **Kdyby si vedoucí zítra vyžádal jediné číslo produktivity, co byste mu dali?** Tato otázka odhalí, zda vaše organizace pasti rozumí. Poctivá odpověď je, že žádné jediné číslo není bezpečné a vaším úkolem je přeformulovat požadavek do malé vyvážené sady odolné vůči ohýbání. Přineste metriky, které už hlásíte, a u každé se ptejte: „Jak by ji chytrý, cynický tým nafoukl, aniž by odvedl lepší práci?“ Je-li odpověď snadná, metrika je nebezpečná ve chvíli, kdy se stane cílem. Proberte, co byste nabídli místo ní a jak byste vedení vysvětlili, proč by ho jedno číslo svedlo k optimalizaci špatné věci. Kvalita tohoto rozhovoru předpovídá, zda vám měření pomůže, nebo vás zkazí.

2. **Která je vaše nejpomalejší zpětnovazební smyčka a co vás denně stojí?** Smyčky jsou místa, kudy produktivita tiše uniká: patnáctiminutové sestavení, dvoudenní čekání na recenzi, nestabilní sada testů, která podrývá důvěru v každou zelenou. Přineste skutečná čísla z průzkumu i z přístrojů pipeline a zjistěte, zda se vnímaná bolest a naměřená latence shodují. Denní náklad odhadněte vynásobením čekání počtem vývojářů, kteří na něj narazí, a jak často, a argument pro investici se obvykle napíše sám. Rozhodněte, kterou smyčku zkrátíte nejdřív a kdo opravu vlastní. Tým, který neumí pojmenovat svou nejpomalejší smyčku, ještě nezačal měřit to nejdůležitější.

3. **Kde vaše měření hrozí, že bude působit jako dozor, a jak tomu zabráníte?** Rozdíl mezi měřením systému a sledováním lidí je rozdíl mezi důvěrou a strachem a snadno se překročí bez povšimnutí. Projděte každý dashboard a report a ptejte se, zda by některý mohl řadit jednotlivce nebo vstoupit do hodnocení výkonu. Výslovně rozhodněte, co zůstane agregované, co anonymní a co je zapovězené, a řekněte to týmům, které se měří, otevřeně. V podnicích a státní správě, kde je tlak dozoru a auditu silný, je pokušení sestoupit k jednotlivcům trvalé, takže zábradlím musí být vyslovená zásada, ne naděje. Věří-li vývojáři, že se čísla používají proti nim, budou optimalizovat čísla a pravda zmizí.

4. **Když jsme se vývojářů naposledy ptali, jak práce působí, co se kvůli tomu změnilo a dozvěděli se to vůbec?** Průzkum bez viditelné akce učí vývojáře přestat odpovídat poctivě, takže druhý tichý průzkum získá méně a mdlejších odpovědí než první a nástroj, na který spoléháte, chátrá právě s rostoucím rozsahem. Ve velké organizaci se plýtvání skládá: stovky lidí tráví čas hlášením tření, koluje report a nic se nedodá. Přineste tři hlavní zjištění z posledního průzkumu, konkrétní práci, kterou každé vyvolalo, a jak jste výsledek sdělili zpět lidem, kteří ho nadnesli. Zvažte protilehlý tah mezi reakcí na nejhlasitější a na nejrozšířenější stížnost, protože jde často o různé problémy. V podnicích a státní správě, kde je únava z průzkumů a přetížení konzultacemi už velké, berte uzavření smyčky jako závazek správy: jmenujte, kdo vlastní reakci, zveřejněte, co se změnilo, a přijměte, že nezodpovězený průzkum je horší než žádný.

5. **Jak bychom týmy porovnávali, aniž bychom postavili žebříček, který trestá poctivost?** Vedoucí velkých organizací přirozeně chtějí vědět, kterým týmům se daří a které uvízly, ale řazení podle hrubé velocity, frekvence nasazení nebo čísel DORA přehlíží, že platební tým pod těžkou regulací a tým prototypu na zelené louce žijí v různých světech. Protilehlý ohled je skutečný: potřebujete odhalit týmy v potížích a šířit, co funguje, ale jakmile se srovnání stane tabulí skóre, týmy přeškálují odhady, skryjí incidenty a rozdělí nasazení, aby si ochránily postavení. Přineste konkrétní příklady, jak se ve vaší organizaci liší kontexty týmů, spolu s návrhem srovnávat každý tým s jeho vlastní trajektorií v čase, ne se sousedy. V podnicích a státní správě, kde auditní a dozorový tlak silně žene k řazení napříč týmy, se dohodněte předem, co smí být srovnáváno, co se bude číst jen jako trend daného týmu a kdo smí nespravedlivé srovnání odmítnout.

6. **Jak spojit efektivitu se skutečnými výsledky, aniž se metrika dodávání stane cílem, který kazí?** Efektivita, která nikdy nenavazuje na hodnotu, působí vedení jako sebezahleděnost, ale jakmile se signál dodávání, jako doba průchodu nebo frekvence nasazení, stane cílem v hodnocení výkonu, týmy optimalizují číslo a opustí výsledek, který mělo zastupovat. U velké organizace je napětí ostré, protože vedoucí chtějí čistou linii od inženýrského úsilí k obchodním výsledkům, zatímco poctivá linie je neuspořádaná a zpožděná. Přineste současné míry výsledků, signály dodávání, které byste s nimi spojili, a výslovný popis, jak by se každý dal ohnout, kdyby se stal cílem. Zvažte tah mezi prostým příběhem, který vedení umí převyprávět, a pravdivým obrazem odolným vůči zkreslení. Ve státní správě nebo na netržní interní platformě, kde hodnotu neukotvují příjmy, buďte připraveni definovat výsledky jako spolehlivost služby, dobu cyklu oprav a veřejný užitek místo hrubé aktivity a tuto volbu hájit před dozorovými orgány, které mohou dávat přednost snáze spočitatelným artefaktům.

## Pohled podle sektoru

**Startup.** S hrstkou inženýrů a malou rezervou dashboardy úplně vynechte a měřte dvě věci, které hýbou nejrychleji: desetiotázkový průzkum zkušenosti vývojářů a základní časy pipeline. Největším rizikem produktivity je pomalá nebo nestabilní sada testů a neustálé přepínání kontextu, takže najděte nejhorší smyčku, zkraťte ji a jděte dál. Nezakládejte měřicí program, který nemá kdo provozovat, protože jeden poctivý rozhovor o tom, kde den uniká, porazí jakékoli nástroje, které byste pak museli udržovat.

**Malá firma.** Bez specialisty na měření a s těsným rozpočtem se opřete o to, co už vaše nástroje zaznamenávají: časy sestavení, latence recenzí a počty incidentů ze systémů, za které už platíte. Lehký nástroj na průzkumy kupte, nestavějte, a odolejte nabídce dodavatele na dashboard individuální produktivity, který vás bude stát důvěru, již nemáte nazbyt. Celé úsilí rámujte jako odstraňování tření pro malý tým, který si nemůže dovolit promarnit ničí den.

**Podnik.** Napříč desítkami týmů je odměnou získaná kapacita ve velkém a nebezpečím centrální dashboard, který tiše sklouzne k řazení lidí. Standardizujte vyvážený program (čtvrtletní průzkum DevEx, několik rozměrů SPACE a DORA čtená jako trend dodávání daného týmu) a řiďte ho tak, aby se individuální telemetrie vůbec nesbírala. Každý tým srovnávejte s jeho vlastní trajektorií, investice do platformy (kapitola 8.4) zdůvodněte třením, které data odhalí, a jednomu odpovědnému vlastníkovi dejte pravomoc odmítnout každou metriku, která by se stala žebříčkem.

**Státní správa.** Bez tržní ceny výstupu a se silným tlakem dozoru je tah k divadlu výstupu (počítání dokumentů a uzavřených tiketů) stálý a tah k dozoru nad jmenovanými jednotlivci v auditu ještě silnější. Měřte místo toho výsledky a schopnost dodávat: jak rychle služba dodá opravu, jak je spolehlivá a jak zaměstnanci i smluvní partneři práci zažívají v anonymním průzkumu. Státní zaměstnance i dodavatele měřte na stejném systémovém základě, zveřejněte, k čemu měření slouží, a buďte připraveni zákonodárcům obhájit, že trend dodávání po týmech je poctivějším čtením veřejné hodnoty než jakékoli individuální skóre.

## Příklady

**Startup.** Dvacetičlenný startup si všimne, že dodávání zpomalilo, ač jsou všichni vytížení. Místo instalace dashboardu produktivity vedoucí inženýrství spustí desetiotázkový průzkum DevEx a vytáhne základní časy pipeline. Průzkum a data se shodnou: sada testů trvá dvacet dva minuty a náhodně selhává, takže lidé sdružují změny a při čekání přepínají kontext. Tým dva týdny opravuje nestabilní testy a sadu paralelizuje a zkrátí ji na čtyři minuty. Frekvence nasazení sama stoupne, spokojenost v dalším průzkumu vyskočí a nikdo nebyl kvůli tomu řazen ani bodován.

**Podnik.** Banka se čtyřiceti inženýrskými týmy chce zdůvodnit pokračující investici do interní platformy. Platformní skupina přijme vyvážený měřicí program: čtvrtletní průzkum DevEx napříč všemi týmy, signály ve stylu SPACE a metriky DORA čtené na úrovni týmu jako trend zdraví dodávání (kapitola 11.5). Klíčové je, že týmy poměřuje spravedlivě srovnáním každého s jeho vlastní trajektorií v čase, ne mezi sebou, protože kontexty týmů se výrazně liší. Data ukazují, že týmy na dlážděných cestách (kapitola 8.4) zaučují nové inženýry za dny místo týdnů a hlásí mnohem nižší kognitivní zátěž. Tento doklad, rámovaný jako získaná kapacita napříč stovkami vývojářů, financuje platformu na další rok. Individuální telemetrie se záměrně nikdy nesbírá.

**Státní správa.** Federální agentura digitálních služeb musí zákonodárcům ukázat, že její výdaje na inženýrství přinášejí hodnotu, v prostředí bez tržní ceny výstupu. Odmítne divadlo výstupu (počítání dokumentů nebo uzavřených tiketů) a měří místo toho výsledky a schopnost dodávat: jak rychle služby dokážou dodat opravu, jak jsou spolehlivé a jak pracovní síla i její dodavatelé práci zažívají v anonymním průzkumu. Signály dodávání ve stylu DORA ukazují, zda modernizace skutečně zlepšuje propustnost a stabilitu, s vazbou na veřejné výsledky místo na hrubou aktivitu (kapitola 11.5). Protože měření nikdy neřadí jednotlivce a smluvní i státní zaměstnanci se měří na stejném systémovém základě, agentura se vyhne problémům dozoru a morálky, které takové snahy potápějí, a dává dozorovým orgánům poctivé čtení hodnoty.

## Obchodní zdůvodnění: motivace, ROI a TCO

Výnos z měření a zlepšování efektivity je získaná kapacita a ve velkém jde o velká čísla. Malá tření se ve velké organizaci znásobí: desetiminutové sestavení, na které sto inženýrů narazí několikrát denně, znamená za rok tisíce hodin čekání. Zkraťte tu smyčku a přidali jste smysluplnou kapacitu, aniž byste někoho přijali. Dominantní ROI je tady stejný jako u platformního inženýrství (kapitola 8.4): drahý inženýrský čas přesměrovaný z čekání a dřiny na hodnotnou práci.

Celkové náklady vlastnictví jsou skromné, ale skutečné. Platíte za nástroje průzkumu a kázeň ho provozovat, za instrumentaci pipeline a za pozornost vedení ke čtení trendů a jednání podle nich. Větším rizikem pro ROI je dělat měření špatně. Jediná ohnutá metrika nebo program dozoru mohou přinést záporný výnos: měsíce optimalizace čísla, zatímco skutečné výsledky stagnují, a k tomu rozežírání důvěry, které ztěžuje každou budoucí změnu. Náklad neměření je rozptýlený a obrovský: tření a dřina se hromadí neviditelně, zkušení inženýři vyhoří na odvratitelném plýtvání a vedení nepozná, zda investice pomáhají. Argument vedení předložte jako páku a poctivost: malý, důvěryhodný a vyvážený měřicí program, který najde, kde velká pracovní síla ztrácí čas, a mnohonásobně se zaplatí ve chvíli, kdy zareagujete na první zjištění.

## Antivzory a úskalí

- **Jediná metrika produktivity.** Kterékoli číslo (řádky kódu, velocity, commity, hodiny) se ohne v den, kdy se stane cílem.
- **Řazení jednotlivců.** Žebříčky a individuální „skóre produktivity“ ničí důvěru a učí optimalizovat metriku.
- **Měření jako dozor.** Jemná individuální telemetrie vstupující do hodnocení rozežírá psychologické bezpečí, které efektivní práce potřebuje.
- **Průzkumy bez dotažení.** Ptát se, jak práce působí, a nic nezměnit učí vývojáře přestat odpovídat poctivě.
- **Srovnávání hrubých čísel týmů.** Kontexty se liší; srovnání velocity či DORA napříč týmy trestá poctivost a odměňuje ohýbání.
- **Divadlo výstupu.** Počítání vytvořených artefaktů (dokumentů, tiketů, dodaných funkcí), zatímco skutečné výsledky se neměří, časté tam, kde chybí tržní cena.
- **DORA v hodnocení výkonu.** Jakmile metriky dodávání bodují lidi, týmy skrývají incidenty a dělí nasazení a signál zemře.

## Model zralosti

- **Úroveň 1 (Zahájení):** Produktivita se posuzuje pocitem nebo jedinou ohnutelnou metrikou, jako řádky kódu, velocity nebo hodiny. Měření je ad hoc a reaktivní, tření neviditelné, stížnosti anekdotické a nikdo neumí říct, zda se organizace zlepšuje.
- **Úroveň 2 (Rozvoj):** Některé týmy přijmou základní praxe: pár metrik, často počtů aktivit, a občasný průzkum zkušenosti vývojářů. Praxe se liší tým od týmu, data se sbírají, ale málokdy se podle nich jedná, vplíží se hrubá srovnání mezi týmy a neexistuje sdílená zásada chránící jednotlivce před řazením.
- **Úroveň 3 (Standardizace):** Vyvážený měřicí program je zdokumentovaný a uplatňovaný v celé organizaci: rozměry ve stylu SPACE, pravidelný průzkum DevEx a DORA jako signál dodávání (kapitola 11.5). Metriky se podle politiky agregují na týmy, jednotlivci se nikdy neřadí a zjištění vedou ke konkrétní práci na zkracování smyček a osekávání dřiny (kapitola 9.1).
- **Úroveň 4 (Řízení):** Program se měří a řídí proti základním hodnotám. Časy smyček, skóre průzkumu a trendy DORA mají dohodnuté cíle a sledují se v čase; každý tým se srovnává se svou trajektorií, ne se sousedy; investice do platformy a snižování dřiny se zdůvodňují daty o získané kapacitě před a po; a zhoršení kteréhokoli signálu spustí přezkum, místo aby prošlo bez povšimnutí.
- **Úroveň 5 (Orchestrace):** Měření je důvěryhodné, běžné a přizpůsobivé. Vnímaná a systémová data se triangulují, trendy napájejí průběžné zlepšování, tření a kognitivní zátěž se aktivně vyhledávají a odstraňují, sada měření se sama reviduje, jak se organizace mění, a efektivita je propojena s obchodními a veřejnými výsledky, aniž se kterákoli metrika smí stát kazícím cílem.

## Náměty k diskusi

1. Které z vašich současných metrik by cynický tým nafoukl, aniž by pracoval lépe, a čím byste je nahradili?
2. Kdybyste mohli v celé organizaci zkrátit přesně jednu zpětnovazební smyčku, která by vrátila nejvíc kapacity?
3. Jak byste spravedlivě poměřovali mnoho týmů s odlišnými kontexty, aniž by vznikl žebříček trestající poctivost?
4. Kde je čára mezi měřením systému a dozorem nad jednotlivcem a kdo ve vaší organizaci má pravomoc ji prosadit?
5. Jak v prostředí bez tržní ceny výstupu, například ve státní správě nebo na interní platformě, měříte skutečnou hodnotu místo aktivity?
6. Co byste vývojáři ukázali jako důkaz, že průzkum tohoto čtvrtletí něco změnil?

## Hlavní poznatky

- Produktivita inženýrů je vícerozměrná. Odmítněte jakékoli jediné číslo (řádky kódu, velocity, commity, hodiny) jako *tu* míru, protože Goodhartův zákon zaručuje, že se ohne.
- Používejte **rámec SPACE** (spokojenost a pohodu, výkon, aktivitu, komunikaci a spolupráci, efektivitu a flow) a držte víc rozměrů najednou, aby se žádný nedal ohnout sám.
- **Zkušenost vývojáře** se skládá ze smyček zpětné vazby, kognitivní zátěže a flow. Zkracování smyček a odnímání zátěže je skutečná produktivita, kterou počty aktivit neukážou.
- **Triangulujte** vnímaná data z průzkumu DevEx se systémovými daty z nástrojů; jedna opravují druhá.
- Metriky **DORA** berte jako signál dodávání na úrovni týmu, ne jako žebříček; jejich hloubka je v kapitole 11.5 a pipeline v kapitole 11.2.
- Měřte **systém**, nikdy jednotlivce. Agregujte na týmy, hodnocení ponechte v oddělených lidských kanálech z kapitoly 1.3 a nikdy nedovolte, aby se měření stalo dozorem.
- Získaný čas investujte do osekávání dřiny (kapitola 9.1), zrychlení recenzí kódu (kapitola 2.5) a dláždění cest (kapitola 8.4). Efektivitu spojte s obchodními výsledky, aniž se kterákoli metrika stane kazícím cílem.

## Reference a další četba

- Nicole Forsgren, Margaret-Anne Storey, Chandra Maddila, Thomas Zimmermann, Brian Houck, and Jenna Butler, "The SPACE of Developer Productivity" (*ACM Queue*, 2021): the multidimensional framework.
- Abi Noda, Margaret-Anne Storey, Nicole Forsgren, and Michaela Greiler, "DevEx: What Actually Drives Productivity" (*ACM Queue*, 2023): feedback loops, cognitive load, and flow.
- Nicole Forsgren, Jez Humble, and Gene Kim, *Accelerate: The Science of Lean Software and DevOps* (the DORA metrics and their research basis).
- DORA, *Accelerate State of DevOps Report* (annual): the ongoing research programme behind the four metrics.
- Betsy Beyer, Chris Jones, Jennifer Petoff, and Niall Richard Murphy, eds., *Site Reliability Engineering* (toil and its elimination).
- Matthew Skelton and Manuel Pais, *Team Topologies* (cognitive load as a first-class design concern).
- Mihaly Csikszentmihalyi, *Flow: The Psychology of Optimal Experience* (the origin of flow state).
- Tom DeMarco and Timothy Lister, *Peopleware: Productive Projects and Teams* (focus, interruption, and the human side of productivity).
- Goodhart, C. A. E., "Problems of Monetary Management: The UK Experience" (1975): the origin of Goodhart's law; see also Marilyn Strathern's widely quoted formulation.
- U.S. Government Accountability Office (GAO) guidance on performance measurement: measuring value in non-market public-sector settings.
