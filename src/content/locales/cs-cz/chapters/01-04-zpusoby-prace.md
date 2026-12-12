# 1.4 Způsoby práce

## Přehled a motivace

„Způsoby práce“ popisují, jak váš tým skutečně den za dnem koordinuje, plánuje, komunikuje a dodává. Jak se práce dělí? Kdo mluví s kým a kdy? Jak se sleduje postup a jak proudí rozhodnutí a znalosti?

Většina organizací přijme pojmenovanou metodiku, [Scrum](https://en.wikipedia.org/wiki/Scrum_(software_development)), [Kanban](https://en.wikipedia.org/wiki/Kanban_(development)), nějaký škálovací rámec, a předpokládá, že ceremonie jsou totéž co hodnota, která pod nimi leží. Není tomu tak. Metodiky, které proměnily dodávání softwaru, byly reakcí proti těžkopádným procesům založeným na předávání. Jejich cílem byla rychlá zpětná vazba, malé dávky a zmocněné týmy. Přijměte jen rituály, standupy, sprinty, story pointy, bez zásad a dostanete náklady procesu bez jeho přínosů: [kultovní](https://en.wikipedia.org/wiki/Cargo_cult) agile.

U velkých týmů se zde dobré úmysly vydaří, nebo ztroskotají. Tisíc inženýrů nemůže být všichni v jedné místnosti, navštěvovat tutéž schůzku ani sdílet stejný tichý kontext. Čím jste větší, tím víc se musíte opírat o písemnou komunikaci, asynchronní spolupráci a lehkou koordinaci místo schůzek a rozhovorů na chodbě. Měřítko mění fyziku. Postupy, které krásně fungují pro osm lidí na jednom místě, se mohou zhroutit u osmdesáti lidí rozptýlených po světě. A škálovací rámce, které slibují to napravit, často znovu zavádějí právě ta předávání a centralizaci, které měl [agile](https://en.wikipedia.org/wiki/Agile_software_development) odstranit.

Podniky a státní správa pociťují každý z těchto tlaků naplno. Zasahují mnoho časových pásem, kombinují kmenové zaměstnance s kontraktory a dodavateli a často nesou předepsané stage gate a reportování. Zde není způsob práce, kde dokumentace je na prvním místě, je asynchronní a zaměřený na výsledky, zdvořilostí. Je to jediná věc, která škáluje. Níže uvedená doporučení dávají přednost přizpůsobování zásad kontextu před dovážením rámců en bloc a upřednostňují písemné, asynchronní, transparentní postupy, které velkým, rozptýleným, smíšeným pracovním silám umožní skutečně spolupracovat.

## Klíčové zásady

- Přijímejte zásady, ne rituály; pochopte, proč praxe existuje, než ji zkopírujete.
- Malé dávky a rychlá zpětná vazba vítězí nad velkými plány a dlouhými cykly.
- Dávejte přednost toku (omezení rozpracované práce) před strnulým časovým rámcem, kde to sedí.
- Odhadujte, abyste umožnili rozhovor a plánování, ne abyste vyráběli falešnou přesnost.
- Výchozí volbou je asynchronní, písemná komunikace; synchronní čas si ponechte na to, co ho skutečně potřebuje.
- Činte práci a rozhodnutí viditelnými a zdokumentovanými, aby se kdokoli mohl dohnat bez schůzky.
- Optimalizujte pro dodané výsledky, ne pro vykonávanou aktivitu nebo vytíženou kapacitu.

## Doporučení

### Přizpůsobte Agile, Scrum, Kanban a Lean kontextu

Berte je jako sadu nástrojů, ne jako náboženství. Scrumové sprinty s pevným časovým rámcem vyhovují týmům s objevitelskou prací, která těží z pravidelného rytmu plánování a revize. Kanbanův nepřetržitý tok a výslovné limity rozpracované práce vyhovují týmům s nepředvídatelnou, přerušovanou prací, jako jsou platformní a provozní týmy. Zaměření [Lean](https://en.wikipedia.org/wiki/Lean_software_development) na odstraňování plýtvání a zkracování doby průběhu podpírá obojí. Volte záměrně. Kombinujte tam, kde to pomáhá; mnoho týmů provozuje „[Scrumban](https://en.wikipedia.org/wiki/Scrumban)“. Ponechte postupy, které vytvářejí hodnotu, a zahoďte ceremonie, které se staly prázdným rituálem. Test pro jakýkoli postup je jednoduchý. Zkracuje zpětnou vazbu, snižuje velikost dávky nebo zvyšuje jasnost? Pokud ne, zpochybněte ho.

### Škálujte s opatrností, ne kultovně

Škálovací rámce, [SAFe](https://en.wikipedia.org/wiki/Scaled_agile_framework) (Scaled Agile Framework), LeSS (Large-Scale Scrum), popularizovaný „model Spotify“, slibují koordinaci mnoha týmů. Přistupujte k nim skepticky. SAFe přináší strukturu a velké podniky a státní správa ho často volí pro jeho komplexnost a školicí ekosystém, ale může znovu zavést těžké plánování, hierarchii a předávání, které podkopávají agilitu. LeSS zůstává blíž zásadám lean, ale vyžaduje skutečnou organizační změnu. „Model“ Spotify byl momentka vyvíjející se kultury jedné firmy, nikdy ne šablona, a ani Spotify ho neprovozovalo tak, jak si lidé představují. Dávejte přednost škálování snižováním potřeby koordinace prostřednictvím topologií týmů z předchozí kapitoly, než přišroubováním koordinačního rámce ke roztříštěné struktuře.

### Odhadujte poctivě a lehce

Story pointy a velocity pomáhají vašemu týmu plánovat vlastní blízkou práci a mluvit o relativní složitosti. Nejsou metrikou produktivity, měnou mezi týmy ani slibem. Nikdy neměňte velocity v cíl: bude zmanipulována inflací bodů. Pro dlouhodobější předpovědi dávejte přednost počítání propustnosti a používání historických dat o době cyklu, která bývají přesnější než sčítání odhadů. Mnoho zralých týmů snižuje režii odhadování tím, že dělí práci na podobně malé kousky a prostě je počítá. Ať použijete jakoukoli metodu, pamatujte, že odhady jsou předpovědi za nejistoty, ne závazky. Komunikujte je jako rozsahy.

### Výchozí volbou je asynchronní komunikace s dokumentací na prvním místě

Ve velkých, rozptýlených organizacích synchronní schůzky neškálují a vylučují lidi v jiných časových pásmech. Udělejte z psaní výchozí volbu: návrhové dokumenty, [záznamy o rozhodnutích](https://en.wikipedia.org/wiki/Architectural_decision), písemné stavové zprávy a důkladné tikety, které nesou dost kontextu, aby se podle nich dalo jednat bez živého rozhovoru. Schůzky, kterým se nevyhnete, nahrávejte a shrnujte. Kultura s dokumentací na prvním místě umožňuje někomu v jiném časovém pásmu plně přispívat, nově příchozím a kontraktorům zapracovat se čtením a zanechává trvalý záznam. Synchronní čas si ušetřete na skutečnou spolupráci, budování vztahů a rychlé rozptýlení nejasností. Chraňte velké bloky času na soustředění před roztříštěním schůzkami.

### Pracujte dobře napříč časovými pásmy, s kontraktory a dodavateli

Rozptýlené a smíšené pracovní síly jsou ve velkém měřítku normou. Navrhujte pro „[follow-the-sun](https://en.wikipedia.org/wiki/Follow-the-sun)“, kde jsou předávání písemná a úplná, ne ústní. Stanovte několik překrývajících se základních hodin pro synchronní kontakt, který potřebujete, a o nepohodlí nevhodných časů schůzek se spravedlivě dělte, místo abyste vždy zatěžovali tentýž region. U kontraktorů a dodavatelů investujte navíc do písemného kontextu, jasných rozhraní a sdílených nástrojů, protože jim chybí tichá znalost, kterou kmenoví zaměstnanci nasbírali. Přiveďte dodavatele na tytéž viditelné tabule a do téže dokumentace místo řízení skrze samostatný, neprůhledný kanál. Kde to jde, strukturujte smlouvy kolem výsledků, ne hodin.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
| --- | --- | --- |
| Agile (interakce se zainteresovanými stranami) | Vysoká spolupráce a nejrychlejší hodnota | Vyžaduje důvěru a flexibilitu |
| Scrum (sprinty s pevným časovým rámcem) | Pravidelný rytmus, předvídatelný tep, zabudovaná reflexe | Režie ceremonií; špatně sedí na práci s přerušováním |
| Kanban (nepřetržitý tok, limity WIP) | Flexibilní, odhaluje úzká hrdla, dobrý pro provoz | Méně rytmu; vyžaduje disciplínu při omezování WIP |
| SAFe / těžký škálovací rámec | Struktura, školení, známý velkým organizacím a státní správě | Znovu zavádí hierarchii a předávání; může udusit agilitu |
| LeSS / lehké škálování | Zůstává blízko zásadám lean | Vyžaduje hlubokou organizační změnu |
| Asynchronní / dokumentace na prvním místě | Škáluje napříč časovými pásmy; trvalé; inkluzivní | Pomalejší u nejasných témat; vyžaduje disciplínu psaní |

Zastřešujícím kompromisem je koordinace versus autonomie a struktura versus přizpůsobivost. Více rámce a více synchronní koordinace kupuje předvídatelnost a sladění za cenu rychlosti, režie a zmocnění týmů. Méně rámce kupuje rychlost a vlastnictví za cenu možného rozladění napříč mnoha týmy. Pro většinu velkých organizací je nejlepší odpovědí minimální sdílený rytmus plus silné písemné postupy. To snižuje koordinační břemeno u zdroje, místo aby je řídilo těžším procesem.

## Otázky k diskusi s týmem

1. **Pokud vedení chce předvídatelnost, kterou slibuje škálovací rámec, jak mu ji dáte bez znovuzavedení předávání, které měl agile odstranit?** Velké podniky a státní programy často nařizují velké plánování ve stylu SAFe a reportování stage-gate, protože dohledové orgány požadují předpovědi a koordinaci, kterou vidí. Konkurující úvahy jsou skutečné: vedení potřebuje předvídatelnost a sladění napříč mnoha týmy a těžké rámce to kupují za cenu rychlosti, režie a právě těch předávání, která zpomalují dodávky. Přineste do diskuse důkazy, například kolik pracovního týdne mizí v plánovacích událostech a koordinaci závislostí mezi týmy a zda tyto události závislosti odstraňují, nebo jen vynášejí na světlo. Silnějším tahem je škálovat snižováním potřeby koordinace skrze topologii týmů a pak splnit reportování ze živých tabulí a písemných rozhraní místo z plánovacích maratonů. Rozhodněte, která koordinace je skutečná a která ceremonie, a dejte vedení předpověď, kterou potřebuje, z dat o propustnosti a době cyklu místo z režie rámce.

2. **Co skutečně uděláte, aby velocity nebyla přeměněna v metriku produktivity napříč týmy?** Story pointy pomáhají jednomu týmu plánovat jeho vlastní blízkou práci a stanou se bezcennými ve chvíli, kdy se porovnávají mezi týmy nebo stanou cílem, protože inflace bodů je racionální reakcí. Ve velké organizaci je tah sčítat velocity do dashboardu, který vedoucí porovnávají, silný a tiše kazí odhady, na nichž týmy závisejí. Přineste důkazy o driftu: inflují body v čase, nadsazují týmy odhady, je někdo řazen podle velocity? Pro jakoukoli předpověď opouštějící tým dávejte přednost počítání propustnosti a historickým datům o době cyklu a odhady komunikujte jako rozsahy za nejistoty, ne jako sliby. Odpověď by měla přinést výslovnou dohodu, že velocity nikdy neopustí tým a že předpovídání napříč týmy používá metriky toku.

3. **Jaká je vaše konkrétní laťka pro „zapsáno“ a která rozhodnutí skutečně stále potřebují synchronní rozhovor?** Výchozí volba dokumentace na prvním místě je to, co škáluje napříč časovými pásmy, kontraktory a dodavateli, a stojí skutečnou disciplínu psaní, kterou ještě ne všichni mají. Buďte konkrétní u laťky: nese tiket dost kontextu, aby se podle něj dalo jednat bez živého hovoru, přistávají rozhodnutí v trvalém záznamu, jsou schůzky, kterým se nevyhnete, nahrány a shrnuty? U podniků a státních programů, které kombinují kmenové zaměstnance s kontraktory bez tiché znalosti, je písemný kontext to, co umožňuje smíšené, rozptýlené pracovní síle plně přispívat. Kompromisem je, že nejasná nebo sporná témata se často rychleji řeší synchronně, takže je pojmenujte výslovně a vyhraďte pro ně vzácný synchronní čas. Rozhodněte, kdo nese náklady na budování návyku psaní a na nepohodlné časy schůzek, a dělte se o ně spravedlivě, místo abyste vždy zatěžovali týž region.

4. **Které z našich současných ceremonií by přežily, kdybychom každou posuzovali čistě podle toho, zda zkracuje zpětnou vazbu, zmenšuje velikost dávky nebo zvyšuje jasnost?** Ceremonie se hromadí tiše: standup tady, refinement tam, revize a retro a plánovací událost, až velký tým stráví víc týdne v opakujících se schůzkách než v práci, které mají schůzky sloužit. Konkurující úvahy jsou skutečné, protože rituál, který jednomu připadá jako čistá režie, může být jediným místem, kde rozptýlený tým buduje sdílený kontext nebo odhaluje překážku. Přineste do diskuse důkazy: celkové hodiny opakujících se schůzek na osobu a týden, účast a zapojení v každé ceremonii a jaké rozhodnutí nebo signál každá skutečně vytváří, které by nemohlo přijít z písemné zprávy. U podnikového nebo státního programu, kde každý tým provozuje tentýž vnucený rytmus, jsou kumulativní náklady obrovské, takže se dohodněte na výslovném testu, který musí každá ceremonie splnit, aby si udržela místo, a buďte ochotni seknout nebo sloučit ty, které přetrvávají jen ze zvyku.

5. **Když práce vázne, víme, kde skutečně čeká, a řídíme tok, nebo jen obsazujeme lidi?** Ve většině znalostní práce úkol stráví mnohem víc svého života čekáním ve frontách, předáváních a revizích než aktivním zpracováním, a přesto týmy instinktivně reagují na pomalé dodávky přidáváním lidí nebo tlakem na vyšší vytížení, což fronty prodlužuje místo zkracování. Napětí je v tom, že omezení rozpracované práce působí jako ponechání kapacity nevyužité a lidé, kteří vypadají nečinně, znepokojují manažery i dohledové orgány. Přineste důkazy, které odhalí pravdu: rozložení dob cyklu, poměr aktivního času k celkové době průběhu, kde na tabuli stojí zablokované položky a jak limity rozpracované práce (strop počtu položek rozpracovaných současně) mění propustnost, když je vynutíte. U velké nebo státní organizace měřené podle vytížení personálu to přerámcuje cíl z udržování všech zaneprázdněných na udržování toku hotové práce a tento posun je často největší jednotlivou pákou na rychlost dodávek.

6. **Jak náš způsob práce pojme lidi, kteří nejsou kmenovými zaměstnanci sedícími v našem základním časovém pásmu, tedy kontraktory, dodavatele a regiony posunuté o mnoho hodin od ústředí?** Ve velkém měřítku je smíšená, rozptýlená pracovní síla normou a postupy vyladěné pro základní tým na jednom místě tiše vylučují všechny ostatní: dodavatele řízeného soukromým kanálem, kontraktora bez tichého kontextu, region, jehož pracovní den se nikdy nepřekrývá se schůzkou o rozhodnutí. Úvahy se tahají proti sobě, protože těsnější písemná rozhraní a úplná písemná předávání stojí skutečnou disciplínu a zpomalují rychlou neformální koordinaci, které se těší skupina na jednom místě. Přineste důkazy, například kdo běžně chybí na schůzkách, kde se rozhoduje, jak často jsou posunuté regiony zablokovány čekáním na předání a zda dodavatelé pracují na týchž viditelných tabulích jako zaměstnanci, nebo ve zvláštní neprůhledné stopě. U podniků a státních programů, které kombinují kmenové zaměstnance, kontraktory a dodavatele napříč mnoha časovými pásmy pod předepsaným reportováním, berte písemnou, transparentní praxi follow-the-sun jako základ, který umožní celé pracovní síle přispívat, a o nepohodlné hodiny se dělte, místo abyste je vždy vnucovali témuž regionu.

## Pohled podle sektoru

**Startup.** S hrstkou lidí a malou finanční rezervou přeskočte katalog ceremonií a běžte na nejlehčím možném toku: sdílená tabule, krátká písemná denní aktualizace a rozhodnutí zachycená v dokumentu, aby nikdo nebyl zablokován čekáním, až se kolega probudí. Udělejte z psaní výchozí volbu od prvního dne, protože asynchronní návyk je mnohem levnější vybudovat u pěti lidí než dodatečně zavádět u padesáti. Nepřijímejte škálovací rámec, který nebudete roky potřebovat; vaše výhoda je, že nemáte téměř co koordinovat, tak to chraňte.

**Malá firma.** Bez agile kouče nebo manažera dodávek a s napjatým rozpočtem dávejte přednost běžné praxi před nakupovanými rámci, které nesou náklady na školení a certifikaci, jež nemůžete obhájit. Vyberte jednu metodiku, která sedí vaší práci, Kanban pro servisní práci s přerušováním nebo lehký rytmus Scrumu pro projektovou práci, a odolejte tahu koupit těžký nástroj, když práci udělá jednoduchá tabule a jasné tikety. Svou vzácnou koordinační snahu vynaložte na zapisování věcí, aby malý tým nebyl rukojmím paměti jednoho člověka.

**Podnik.** Napříč mnoha týmy je problémem koordinační náklad a konzistence: minimální sdílený rytmus, společná definice toho, co znamená „zapsáno“, a metriky toku, které se sčítají bez přeměny velocity v cíl napříč týmy. Škálujte snižováním potřeby koordinace skrze topologii týmů, ne přišroubováním rámce, který znovu zavádí předávání, a řiďte způsob práce jako něco, co ladíte podle důkazů, ne jednorázové zavedení. Standardizujte rozhraní a reportování, aby byl dohled uspokojen ze živých tabulí, a ne z plánovacích maratonů.

**Státní správa.** Pravidla zadávání zakázek, předepsané stage gate a veřejná odpovědnost utvářejí každou volbu a smíšené pracovní síly kmenových zaměstnanců, kontraktorů a dodavatelů zasahují mnoho časových pásem pod požadovaným reportováním postupu. Dávejte přednost transparentnímu způsobu práce s dokumentací na prvním místě, kde každý kus práce nese úplný písemný kontext na tabuli viditelné zaměstnancům i dodavatelům, takže stavové zprávy pocházejí přímo ze záznamu místo ze samostatných schůzek. Strukturujte smlouvy s dodavateli kolem výsledků a sdílené viditelnosti místo neprůhledného hodinového účtování a berte písemnou, auditovatelnou stopu jako přínos pro soulad s předpisy, ne jako režii.

## Příklady

**Startup.** Rozptýlený osmičlenný startup přeskočí celý katalog ceremonií Scrumu a běží na sdílené Kanbanové tabuli plus krátké písemné denní aktualizaci na Slacku. Protože dva zakladatelé sedí v různých časových pásmech, udělají z psaní výchozí volbu od prvního dne: každé rozhodnutí přistane v dokumentu, takže nikdo není zablokován čekáním, až se druhý probudí. Když později najmou lidi ve třetím časovém pásmu, zapracování je většinou jen čtení a asynchronní návyk škáluje beze změny. Praxe, kterou nikdy nepřijali, synchronní stavová schůzka, je ta, která jim nikdy nechybí.

**Podnik.** Nadnárodní banka zavedla škálovací rámec napříč stovkami týmů, včetně čtvrtletního velkého plánování. Sladění se na papíře zlepšilo, ale dodávky se zpomalily. Týmy trávily dny na plánovacích událostech a koordinací závislostí mezi týmy, které rámec vynesl na světlo, ale neodstranil. Banka to napravila. Ponechala jen lehké sladění mezi týmy, které skutečně potřebovala, přestavěla týmy tak, aby vlastnily své toky hodnoty od začátku do konce, a většinu koordinace přesunula na písemná rozhraní a asynchronní aktualizace. Doba průběhu dodávky klesla a vyčerpávající plánovací maratony se scvrkly na zaměřené, občasné synchronizace.

**Státní správa.** Státní agentura poskytující služby občanům pracovala s kmenovými zaměstnanci v jednom regionu a týmy kontraktorů ve dvou dalších, napříč mnoha časovými pásmy, pod předepsaným reportováním postupu. Přijala způsob práce založený na Kanbanu s dokumentací na prvním místě. Každý kus práce nesl úplný písemný kontext na sdílené tabuli viditelné zaměstnancům i dodavatelům. Předávání mezi regiony byla písemná a úplná. Požadované stavové zprávy pocházely přímo z tabule místo ze samostatných schůzek. Tím se rozptýlená, smíšená pracovní síla mohla nepřetržitě spolupracovat, reportování pro dohled bylo splněno jako vedlejší produkt a agentura se zbavila závislosti na těžko plánovatelných schůzkách napříč časovými pásmy.

## Obchodní zdůvodnění: motivace, ROI a TCO

Ekonomický argument stojí na efektivitě toku. Ve většině znalostní práce je čas, který jednotka práce stráví aktivním zpracováním, malým zlomkem její celkové doby průběhu. Zbytek je čekání: ve frontách, na schůzkách, v předáváních, v mezerách mezi časovými pásmy. Způsoby práce, které zmenšují velikost dávky, omezují rozpracovanou práci a nahrazují synchronní úzká hrdla písemným asynchronním tokem, útočí na toto čekání přímo. Výnosem jsou kratší doby průběhu a vyšší propustnost bez přidání lidí a méně vad, protože zpětná vazba přichází dřív, dokud je kontext čerstvý.

Zvažte cenu zavedení proti ceně statu quo. Dokumentace na prvním místě, asynchronní a štíhlý tok stojí hlavně změnu návyků a trochu předběžné investice do psaní a nástrojů. Nepotřebují drahé licence. Těžké škálovací rámce naproti tomu nesou skutečné náklady: školení, certifikaci, dedikované role a průběžnou režii velkých plánovacích událostí. Ospravedlnit je mohou jen skutečné koordinační potřeby. Cena nicnedělání se projeví jako kalendáře přesycené schůzkami, vyloučení vzdálení přispěvatelé, kultovní ceremonie, které spotřebovávají čas bez zlepšení výsledků, a pomalé dodávky. K přesvědčení vedení měřte dobu průběhu dodávky, četnost nasazení a podíl pracovního týdne ztracený schůzkami s nízkou hodnotou. Malá zlepšení toku napříč velkou pracovní silou se sčítají ve velké zisky kapacity.

## Antivzory a úskalí

- Kultovní agile: provádění ceremonií bez podkladových zásad.
- Velocity jako cíl: zve k inflaci bodů a ničí užitečnost metriky.
- Uctívání rámců: vnucování SAFe nebo šablony „modelu Spotify“ bez ohledu na to, zda sedí.
- Odhady jako závazky: berou se předpovědi za nejistoty jako závazné sliby.
- Kultura řízená schůzkami: výchozí synchronní hovory, které vylučují jiná časová pásma.
- Nezdokumentovaná rozhodnutí: znalosti uvězněné v hlavách lidí a minulých rozhovorech.
- Černé skříňky dodavatelů: řízení kontraktorů neprůhlednými postranními kanály místo sdílené viditelnosti.
- Posedlost vytížením: maximalizace zaneprázdnění všech místo toku hotové práce.

## Model zralosti

- **Úroveň 1, Zahájení.** Proces je ad hoc nebo kultovní; týmy provádějí vypůjčené ceremonie bez zásad, které za nimi stojí, nebo improvizují bez jakékoli sdílené metody. Komunikace je řízená schůzkami a nezdokumentovaná, rozhodnutí žijí v hlavách lidí a odhady se berou jako sliby. Rozptýlení přispěvatelé, kontraktoři a posunutá časová pásma se koordinují ústně a zůstávají zablokovaní, kdykoli správný člověk spí.
- **Úroveň 2, Rozvoj.** Jednotlivé týmy přijmou pojmenovanou metodiku, jako je Scrum nebo Kanban, a drží se jí s určitou konzistencí, ale praxe se mezi týmy liší a ceremonie jsou často mechanické. Některé týmy píší návrhové dokumenty a záznamy o rozhodnutích, jiné se stále spoléhají na schůzky. Odhadování a koordinace probíhají, ale bez sdílené laťky pro to, co znamená „zapsáno“, takže kontext stále uniká a předávání mezi týmy zůstávají těžká.
- **Úroveň 3, Standardizace.** Postupy se volí záměrně, aby seděly práci, a jsou zdokumentovány jako očekávání celé organizace: minimální sdílený rytmus, definovaná laťka pro písemný kontext v tiketech a záznamech o rozhodnutích, asynchronní komunikace s dokumentací na prvním místě jako výchozí a odhadování používané pro rozhovor, ne pro kontrolu. Standard se prosazuje konzistentně, takže kontraktor nebo nově příchozí v kterémkoli týmu se může zapracovat čtením a dodavatelé pracují na týchž viditelných tabulích jako zaměstnanci.
- **Úroveň 4, Řízení.** Způsob práce se měří proti základním hodnotám, ne předpokládá. Týmy sledují dobu průběhu dodávky, rozložení dob cyklu, četnost nasazení, propustnost a podíl pracovního týdne ztracený schůzkami s nízkou hodnotou a hlídají, aby velocity nebyla zmanipulována inflací bodů. Limity rozpracované práce se vynucují na základě důkazů, řídí se tok místo vytížení a o tom, které ceremonie si udrží místo a kde se fronty prodlužují, rozhodují data, ne názor. Reportování vedení a dohledovým orgánům pochází přímo z těchto živých metrik.
- **Úroveň 5, Orchestrace.** Organizace průběžně ladí svůj způsob práce z metrik toku a důkazů z retrospektiv a potřeba koordinace se minimalizuje u zdroje prostřednictvím topologie týmů, ne se řídí těžším procesem. Způsoby práce, metriky dodávek a organizační návrh jsou integrovány a přizpůsobují se, jak se mění pracovní síla, trh a regulační obraz; rozptýlené, smíšené týmy zaměstnanců, kontraktorů a dodavatelů napříč mnoha časovými pásmy spolupracují hladce a postupy, které přestanou vydělávat své náklady, se bez ceremonií ruší.

## Náměty k diskusi

- Které z našich ceremonií bychom si ponechali, kdybychom je posuzovali čistě podle hodnoty, kterou vytvářejí?
- Škálujeme přidáním rámce, nebo snížením potřeby koordinace?
- Je naše velocity plánovací pomůcka, nebo cíl, který tiše hrajeme?
- Která rozhodnutí a stavy žijí jen na schůzkách a v paměti lidí a měla by být zapsána?
- Čí časové pásmo nese náklady našich synchronních schůzek a je to spravedlivé?
- Pracují naši kontraktoři a dodavatelé ve stejném viditelném toku jako naši zaměstnanci?

## Hlavní poznatky

- Přijímejte zásady za metodikami, ne jen jejich rituály.
- Zvolte Agile, Kanban nebo jejich směs podle práce; dávejte přednost malým dávkám a rychlé zpětné vazbě.
- K škálovacím rámcům přistupujte skepticky; škálujte snižováním koordinace, ne přidáváním procesu.
- Odhady používejte pro rozhovor a předpovědi, nikdy jako cíle produktivity ani sliby.
- Výchozí volbou je asynchronní komunikace s dokumentací na prvním místě, aby mohly spolupracovat velké, rozptýlené, smíšené týmy.
- Optimalizujte pro výsledky a tok, ne pro aktivitu nebo vytížení.

## Reference a další četba

- David J. Anderson, "Kanban: Successful Evolutionary Change for Your Technology Business"
- Donald Reinertsen, "The Principles of Product Development Flow"
- Mary and Tom Poppendieck, "Lean Software Development: An Agile Toolkit"
- Craig Larman and Bas Vodde, "Large-Scale Scrum (LeSS)"
- Nicole Forsgren, Jez Humble, Gene Kim, "Accelerate" (delivery metrics)
- The Agile Manifesto and its twelve principles
- Henrik Kniberg, "Scaling Agile @ Spotify" (with the caution that it is a snapshot, not a model)
- GitLab's public Handbook on asynchronous, remote-first working
