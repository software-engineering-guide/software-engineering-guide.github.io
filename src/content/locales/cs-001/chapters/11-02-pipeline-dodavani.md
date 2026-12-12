# 11.2 Pipeline dodávání

## Přehled a motivace

Pipeline dodávání je tok práce, který z ověřeného nápadu udělá běžící software v rukou uživatelů (spolehlivě, opakovatelně a měřitelně) a pak výsledná data o výsledcích vrací do discovery (kapitola 11.1). Je to industrializovaná cesta od commitu kódu přes změnu v produkci k měřenému účinku na uživatele a byznys. Zatímco discovery odpovídá na *co a proč*, dodávání odpovídá na *jak to dodáme bezpečně, jak rychle a zda to skutečně fungovalo*.

Tato kapitola je záměrně integrující. Mechaniky jsou podrobně popsány jinde: strategie testování (kapitola 2.4), automatizace testů a procesů (kapitola 8.5), [průběžná integrace](https://en.wikipedia.org/wiki/Continuous_integration) a [průběžné dodávání](https://en.wikipedia.org/wiki/Continuous_delivery) (CI/CD) a strategie nasazování (kapitola 8.1), infrastruktura jako kód (kapitola 8.2), spolehlivost a SLO (cíle úrovně služeb, kapitola 9.1) a experimentování (kapitola 7.4). Zde je skládáme do jedné pipeline od začátku do konce a, což je zásadní, připojujeme **metriky výsledků**, které vám říkají, zda celý stroj vytváří hodnotu, nebo jen vydání.

U velkých týmů je dodávací pipeline investicí do inženýrské efektivity s nejvyšší jedinou pákou. Desetiletí výzkumu, nejvýrazněji program DORA ([DevOps Research and Assessment](https://en.wikipedia.org/wiki/DevOps_Research_and_Assessment)) shrnutý v knize *Accelerate*, ukazuje, že týmy s rychlými, automatizovanými a nízkorizikovými dodávacími pipeline překonávají ostatní v propustnosti *i* stabilitě *i* organizačních výsledcích. Staré přesvědčení, že rychlost a bezpečnost jsou ve vzájemném kompromisu, je empiricky nepravdivé. V podnicích silná pipeline dovoluje stovkám inženýrů integrovat, aniž by se zhroutili do chaosu slučování a ručního divadla vydání. Ve státní správě nahrazuje obřadná čtvrtletní vydání typu všechno, nebo nic „velkým třeskem“ (historicky hlavní příčinu nezdařených programů) malými, vratnými a auditovatelnými změnami, které plní povinnosti řízení změn *díky* automatizaci, ne navzdory ní.

## Klíčové zásady

- **Automatizujte vše opakovatelné.** Ruční kroky jsou pomalé, náchylné k chybám a neauditovatelné.
- **Malé dávky, častá vydání.** Malé změny se snáze revidují, testují, dodávají a vracejí.
- **Kvalitu zabudujte.** Rychlé automatizované testy a brány zachytí vady před produkcí, ne po ní.
- **Oddělte nasazení od vydání.** Kód dodávejte potmě; funkce zapněte vlajkami, až budou připravené.
- **Všechno udělejte vratné.** Rychlý rollback a postupné vystavování mění nasazení ze sázky v experiment.
- **Pipeline je zdrojem pravdy.** Co není ve správě verzí a v pipeline, to se nestalo.
- **Měřte výsledky, nejen výstupy.** Počet nasazení je výstup; pohnutá metrika je výsledek.

## Doporučení

### Automatizujte sadu testů a stavte na ní brány

Automatizace testů je základ, díky němuž je rychlé dodávání bezpečné. Zaveďte vyvážené, převážně automatizované portfolio testů (kapitola 2.4): mnoho rychlých jednotkových testů, méně integračních a kontraktních testů, malý počet testů od začátku do konce a automatizované kontroly bezpečnosti (SAST/DAST/SCA: statická, dynamická analýza a analýza složení softwaru), přístupnosti a výkonu. Spouštějte je jako **kvalitativní brány** v pipeline, aby se žádná změna nedostala do produkce, aniž by prošla. Sadu udržujte rychlou a důvěryhodnou: pomalá nebo nestabilní sada se obchází, což maří její smysl (kapitola 8.5). Miřte na to, aby pipeline vývojáři dala jasný signál prošlo, nebo neprošlo během několika minut po commitu.

### Praktikujte průběžnou integraci a průběžné dodávání

**Průběžná integrace (CI):** každý vývojář často (ideálně denně) slučuje malé změny do hlavní linie a každé sloučení spustí automatizované sestavení a testy. Nejlépe ji podpoří trunk-based development (kapitola 2.6), který drží větve krátkověké a integraci průběžnou. **Průběžné dodávání (CD):** každá změna, která projde pipeline, je *vždy ve vydatelném stavu* a lze ji nasadit na požádání. **Průběžné nasazování** jde o krok dál: každá prošlá změna se nasadí do produkce automaticky. Zvolte úroveň automatizace odpovídající vašemu rizikovému profilu; regulovaná prostředí se mohou zastavit u průběžného dodávání s řízeným krokem povýšení (kapitola 8.1), ale stále by měla automatizovat vše po tuto bránu.

### Nasazujte bezpečně postupnými strategiemi

Oddělte **nasazení** (kód běží v produkci) od **vydání** (uživatelé změnu zažívají) a změny vystavujte postupně:

- **[Feature flagy](https://en.wikipedia.org/wiki/Feature_toggle)** (přepínače funkcí) dovolují nasadit kód potmě, vydávat segmentům na požádání a okamžitě se vrátit přepnutím.
- **Canary releases** (kanárková vydání) pošlou na novou verzi malé procento provozu a před rozšířením sledují metriky zdraví.
- **Modrozelené nasazení** drží dvě prostředí a přepíná provoz atomicky s okamžitým rollbackem.
- **Postupné (rolling) nasazení** nahrazuje instance po částech.
- **Progressive delivery** (postupné dodávání) kombinuje vlajky, kanárky a automatickou analýzu, která povyšuje nebo vrací na základě živých signálů.

Každou strategii spárujte s automatickým rollbackem spouštěným porušením SLO nebo spalováním rozpočtu chyb (rychlostí, jakou selhání spotřebovávají povolený rozpočet nespolehlivosti; kapitola 9.1). Mechaniku popisuje kapitola 8.1.

### Instrumentujte metriky výsledků: měřte pipeline i dopad

Dodávací pipeline, která dodává rychle, ale špatnou věc, je rychlé plýtvání. Měřte na třech úrovních:

1. **Tok dodávání, čtyři metriky DORA:**
   - *Frekvence nasazení:* jak často vydáváte do produkce.
   - *[Doba průchodu](https://en.wikipedia.org/wiki/Lead_time) změn:* od commitu do produkce.
   - *Míra selhání změn:* procento vydání, která způsobí zhoršení.
   - *Doba obnovy po nezdařeném nasazení:* jak rychle obnovíte službu (dříve MTTR, střední doba obnovy).
   Elitní týmy nasazují na požádání s dobou průchodu pod hodinu, nízkou mírou selhání a obnovou v řádu minut. Přidejte **metriky toku** z uvažování o hodnotovém toku (doba cyklu, [rozpracovaná práce](https://en.wikipedia.org/wiki/Work_in_process), efektivita toku), abyste viděli, kde práce čeká.

2. **Spolehlivost a kvalita, SLI a SLO** (ukazatele a cíle úrovně služeb; kapitola 9.1): plní služba po každé změně své cíle spolehlivosti a závazky kvalitativních atributů (kapitola 11.1)?

3. **Obchodní a uživatelské výsledky** (kapitoly 7.3-7.4): pohnula změna klíčovými výsledky a KPI, které stanovilo discovery? Zde se vydání potkává s experimentem: dodejte za vlajkou, měřte proti kontrolní skupině a ponechte jen to, co vyhraje.

### Uzavřete smyčku zpět do discovery

Posledním aktem dodávací pipeline není nasazení; jsou to **doklady**. Metriky výsledků (stoupla aktivace, klesl čas pokladny, ubylo tiketů podpory) proudí zpět do pipeline discovery (kapitola 11.1) jako základ dalšího kola sázek. Když discovery a dodávání spojí tato zpětná vazba, organizace se stává učícím se systémem: hypotézy se dodávají, měří a buď škálují, nebo vracejí, a to průběžně.

### Udělejte dodávání auditovatelným a řízeným

V podnikovém a státním prostředí zacházejte se samotnou pipeline jako s kontrolou souladu. Protože každá změna proudí správou verzí a automatizovanou pipeline, dostáváte neměnnou auditní stopu „zdarma“: kdo co změnil, které testy a schválení ji pustily a kdy se nasadila. Oddělení povinností, povinné revize a kontroly politik zakódujte jako **politiku jako kód** (správní pravidla vyjádřená ve strojově vynutitelné a verzované podobě; kapitola 8.2), aby se řízení změn vynucovalo automaticky a dokládalo průběžně (kapitoly 4.6 a 10.2), místo aby se před auditem ručně rekonstruovalo.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| **Průběžné nasazování (automaticky do produkce)** | Nejrychlejší zpětná vazba; nejmenší dávky; nejméně ruční dřiny | Vyžaduje zralé testy, monitoring a rollback; obtížné v regulovaných branách |
| **Průběžné dodávání s ručním povýšením** | Lidský kontrolní bod pro soulad; přívětivé k auditu | Pomalejší; riziko hromadění změn na bráně |
| **Feature flagy** | Oddělení nasazení a vydání; okamžitý rollback; cílení | Dluh vlajek a kombinatorická složitost, pokud se neprořezávají |
| **Canary a progressive delivery** | Omezuje dosah škody; povýšení podle dat | Potřebuje silnou observabilitu a řízení provozu |
| **Modrozelené** | Okamžité přepnutí a rollback | Zdvojnásobuje náklady prostředí; stavové a datové migrace jsou ošemetné |
| **Těžký ruční proces vydání** | Působí kontrolovaně; auditorům známý | V praxi pomalý, náchylný k chybám, nereprodukovatelný a špatně auditovaný |

Klíčovým přesvědčením k opuštění je historický kompromis *půjdete rychleji a víc rozbijete*. Doklady ukazují, že praxe zvyšující rychlost (automatizace, malé dávky, rychlé testy, vratnost) jsou *tytéž* praxe, které zvyšují stabilitu. Skutečné kompromisy jsou o **investici a zrnitosti kontroly**, ne o rychlosti proti bezpečnosti.

## Otázky k diskusi s týmem

1. **Jaký je váš skutečný rizikový profil a ospravedlňuje zastavit u průběžného dodávání, místo přejít k průběžnému nasazování?** Volba úrovně automatizace je skutečné rozhodnutí, ne výchozí stav. Průběžné nasazování dává nejrychlejší zpětnou vazbu a nejmenší dávky, ale vyžaduje zralé testy, silnou observabilitu a okamžitý rollback, takže regulovaný kontext se může rozumně zastavit u řízené brány povýšení. Přineste doklady: míru selhání změn, dobu obnovy a důvěryhodnost sady testů, protože ty vám říkají, zda je dnes automatika do produkce bezpečná. U podniku a státu automatizujte vše po bránu a samotnou bránu udělejte politikou jako kód, aby lidský krok přidával kontrolu, aniž by přidával ruční dřinu. Nemůžete-li zatím věřit, že pipeline zachytí špatnou změnu, investujte do bran a observability, než přepnete vypínač.

2. **Umí vaše pipeline vytvořit auditní doklady, které by si vyžádal regulátor, aniž by je někdo rekonstruoval ručně?** Se samotnou pipeline zacházejte jako s kontrolou souladu. Každá změna by měla nést neměnnou stopu, kdo co změnil, které testy a schválení ji pustily a kdy se nasadila, vytvořenou automaticky. V podniku a státní správě zakódujte oddělení povinností a povinné revize jako politiku jako kód, aby se řízení změn vynucovalo a dokládalo průběžně, ne skládalo v panice před auditem. Signálem, který přinést: vyberte nedávnou produkční změnu a zkuste za pět minut předložit její úplnou stopu schválení a testů. Neumíte-li to, platíte za ruční přípravu na audit a nesete riziko, které by automatizace odstranila.

3. **Když se vydání v produkci začne zhoršovat, co spustí rollback a je automatický?** Vratnost je to, co dělá rychlost rozumnou místo lehkomyslnou, takže spouštěč rollbacku si zaslouží výslovný návrh. Rozhodněte, zda porušení SLO nebo spalování rozpočtu chyb vrací automaticky, nebo si musí člověk všimnout, rozhodnout a jednat, zatímco uživatelé trpí. Přineste poslední incidenty a změřte mezeru mezi „metrika se začala zhoršovat“ a „změna vrácena“; tato mezera je váš skutečný dosah škody. U velkých týmů dodávajících mnohokrát denně ruční rollback neškáluje a vlajky s analýzou kanárků vám dovolí povýšit nebo vrátit podle živých signálů. Zní-li odpověď „někdo dostane upozornění a přijde na to“, berete každé nasazení jako nevratnou sázku.

4. **Když dodáte funkci, měříte, zda skutečně pohnula metrikou, kterou měla, nebo spočítáte nasazení a jdete dál?** Pipeline, která dodává rychle, ale nikdy nekontroluje dopad, je rychlé plýtvání a mezera mezi výstupem a výsledkem je místo, kde potichu uniká většina investic do dodávání. Ve velké organizaci stovky vydání týdně svádějí brát frekvenci nasazení jako tabuli skóre, ale frekvence měří pohyb, ne hodnotu; protilehlým tahem je, že měření výsledků stojí instrumentaci, kontrolní skupinu a disciplínu nechat prohrávající funkci vypnutou. Přineste hrstku posledních dodaných funkcí a u každé cílovou metriku stanovenou discovery, změřený stav před a po a co jste udělali, když se nepohnula. V podnikových a státních portfoliích jmenujte, kdo v pevném rytmu přezkoumává výsledky a kdo má pravomoc vyřadit funkci, která se dodala, ale nevyplatila, protože změnu, za jejíž měření nikdo neodpovídá, nikdo nikdy nevypne. Poctivým testem je, zda umíte ukázat funkci, kterou jste vrátili *proto*, že doklady řekly, že prohrála.

5. **Jak dlouho vaší pipeline trvá dát vývojáři signál prošlo, nebo neprošlo, a věří testům natolik, aby je neobcházeli?** Rychlost zpětné vazby a důvěra v sadu jsou tím, díky čemu kvalitativní brány skutečně pouštějí, místo aby se obcházely, a obojí potichu eroduje, jak roste kódová báze. U velkého týmu sada, která trvá čtyřicet minut nebo selže jednou z deseti běhů, naučí stovky inženýrů slučovat na červenou, vypínat kontroly nebo pouštět znovu, dokud nezezelená, čímž potichu mizí bezpečnost, která ospravedlňovala jít rychle; protichůdné ohledy jsou pokrytí a realističnost testů proti rychlosti a stabilitě zpětné vazby a přílišné tlačení kterýmkoli směrem podrývá druhý. Přineste současnou dobu běhu pipeline, míru nestabilních opakovaných spuštění a doklady o přeskakovaných nebo neblokujících branách. U podnikových a státních kontextů, kde tyto brány nesou i SAST, DAST a kontroly politik plnící soulad, je obcházená brána jak riziko kvality, tak mezera v auditu, proto změřte, zda je brána skutečně povinná, nebo jen poradní. Neumějí-li vývojáři říct, proč věří zelenému sestavení, je brána ozdobou.

6. **Kdo odpovídá za konzistenci dodávací cesty napříč týmy a za prořezávání dluhu feature flagů, nebo každý tým vynalézá vlastní pipeline?** Jak organizace roste, dodávání se buď sbíhá na sdílenou dlážděnou cestu, nebo se tříští do desítek zakázkových pipeline s neslučitelnými branami, nerovnými auditními stopami a vlajkami, které přežily svůj účel. Napětí je skutečné: centrální dlážděná cesta dává konzistenci, správu a úspory z rozsahu, ale nařízení, které ignoruje skutečná omezení týmu, plodí stínové pipeline a zášť, takže dlážděná cesta musí být dost dobrá, aby se k ní týmy hlásily dobrovolně. Přineste inventář, kolik různých pipeline dnes existuje, jak se řídí vytváření a odstraňování vlajek a jak moc se liší doba průchodu a kvalita auditu mezi nejlepším a nejhorším týmem. V podnikovém a státním prostředí přidejte hledisko souladu: nekonzistentní pipeline znamenají, že se oddělení povinností a doklady řízení změn prokazují v každém týmu jinak (nebo vůbec), a jediná auditovaná dlážděná cesta s politikou jako kód to mění ze sázky po týmech v záruku celé organizace. Neodpovídá-li nikdo za odstraňování zastaralých vlajek, kombinatorický dluh nakonec udělá systém netestovatelným.

## Pohled podle sektoru

**Startup.** Rychlost je přežití, proto pipeline kupte, nestavte: propojte trunk-based development s hostovaným běžcem CI, každé sloučení pusťte jen přes rychlé jednotkové testy a bezpečnostní sken a nasazujte rovnou do produkce za hostovanou službou feature flagů. Vynechte platformní tým a zakázkové nástroje; vaším nejvzácnějším zdrojem je inženýrská pozornost a pipeline, kterou udrží jeden všeuměl, poráží propracovanou, na jejíž opravu nikdo nemá čas. Od prvního dne sledujte čtyři metriky DORA na prostém dashboardu, abyste brzy poznali svůj tok a mohli investorům ukázat, že dodáváte denně, aniž byste něco rozbíjeli.

**Malá firma.** Bez vyhrazeného release inženýra a s napjatým rozpočtem berte dodávání jako něco, co skládáte ze spravovaných služeb, ne jako systém, který obsazujete: spravované CI/CD, hostovaný nástroj na vlajky a cloudovou platformu, která zavádění a rollback obstará za vás. Odolejte stavbě vlastní infrastruktury pipeline, kterou si nemůžete dovolit udržovat, a cestu držte dost prostou, aby jí pod tlakem rozuměl kdokoli v pohotovosti. Upřednostňujte nástroje, které nabízejí progressive delivery a rollback jedním kliknutím hned po vybalení, protože právě tyto schopnosti mění děsivé páteční nasazení v rutinu.

**Podnik.** Jádrem problému je konzistence napříč mnoha týmy: podporovaná pipeline dlážděné cesty s automatizovanými branami testů, bezpečnosti a politik jako kód, ke které se týmy hlásí, místo aby ji vynalézaly znovu. Standardizujte rozhraní, aby metriky DORA a SLO byly srovnatelné v celé organizaci, schopnost platformy udržující dlážděnou cestu rozpočtujte výslovně a feature flagy i regrese doby průchodu řiďte jako spravovaná aktiva, ne jako týmový folklor. Správa a audit jdou automaticky, když každá změna prochází toutéž verzovanou a hlídanou cestou.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí pipeline, proto upřednostňujte průběžné dodávání, které se zastaví u automatizované brány povýšení vynucující oddělení povinností a povinná schválení jako politiku jako kód. Samotnou pipeline udělejte kontrolou souladu: každá změna nese neměnnou auditní stopu, která bez ruční rekonstrukce plní povinnosti řízení změn a povolení k provozu. Obřadná vydání „velkým třeskem“ nahraďte malými, vratnými a oddělenými změnami, abyste mohli proud pro veřejnost pilotovat v jednom regionu, změřit chybovost a dokončení a vrátit ho během minut, pokud se zhorší.

## Příklady

**Startup.** Tříčlenný inženýrský tým dodávající B2B analytický nástroj začíná ručním nasazováním v pátek odpoledne, což znamená děsivé vydání jednou týdně a víkend hrůzy. Během odpoledne propojí trunk-based development s pipeline v GitHub Actions: rychlé jednotkové testy, linter a bezpečnostní sken pouštějí každé sloučení a prošlé sestavení se nasazuje rovnou do produkce za vlajkami LaunchDarkly. Frekvence nasazení vyskočí z týdne na několikrát denně, a protože každá nová funkce jde ven potmě a zapíná se nejdřív pro jednoho přátelského zákazníka, rozbitý export CSV se chytí a vypne během minut, místo aby se stal pondělním incidentem. Čtyři metriky DORA sledují na prostém dashboardu, aby mohli investorům ukázat, že tým dodává denně a nic nerozbíjí.

**Podnik.** Globální pojišťovna sjednotí 40 týmů na sdílenou dlážděnou pipeline (podporovaný, předem integrovaný výchozí řetězec nástrojů, ke kterému se týmy hlásí; kapitola 8.4): trunk-based development, automatizované brány testů a bezpečnosti a kanárkové nasazení s automatickým rollbackem při porušení SLO. Frekvence nasazení stoupne z měsíční na mnohokrát denně; doba průchodu klesne z šesti týdnů pod jeden den; míra selhání změn klesne, protože dávky jsou malé a brány automatické. Zásadně: produktové funkce se teď dodávají za vlajkami a měří proti kontrolní skupině, takže pojišťovna umí každé vydání spojit s jeho účinkem na míru dokončení kalkulace a napojit dodávací pipeline přímo na klíčové výsledky na straně discovery z kapitoly 11.1.

**Státní správa.** Veřejný úřad nahradí čtvrtletní vydání „velkým třeskem“ (každé víkend ručních kroků a častý zdroj výpadků) pipeline průběžného dodávání, která se zastaví u automatizované brány povýšení vynucující oddělení povinností a povinná schválení jako politiku jako kód. Každá změna nese neměnnou auditní stopu, která plní povinnosti úřadu v řízení změn a ATO (povolení k provozu; kapitola 4.6). Vydání jsou malá, častá a vratná; doba obnovy klesne ze dnů na minuty; a protože vlajky oddělují nasazení od vydání, úřad může pilotovat nový proud dávek v jednom regionu před celostátním zavedením a změřit dokončení a chybovost, než se zaváže.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost investice do dodávací pipeline patří k nejlépe doloženým v softwaru. Kratší doba průchodu a vyšší frekvence nasazení znamenají, že nápady dorazí k uživatelům (a začnou vracet hodnotu nebo se opraví) dřív. Nižší míra selhání změn a rychlejší obnova znamenají méně výpadků, méně hašení a menší reputační a regulatorní škodu. Výzkum DORA spojuje tyto schopnosti s lepším obchodním a organizačním výkonem, ne jen s pohodlím inženýrů. Na skládání účinku záleží: tým, který dodává a učí se denně, iteruje 20-30krát častěji než ten, který dodává měsíčně, a tato rychlost učení je za život produktu rozhodující.

Z hlediska **[celkových nákladů vlastnictví](https://en.wikipedia.org/wiki/Total_cost_of_ownership)** automatizace přesouvá náklady z trvalé ruční dřiny na investici do pipeline jednou plus údržbu. Ruční vydání spotřebuje hodiny seniorních inženýrů pokaždé, špatně škáluje a dává slabé auditní doklady. Automatizovaná pipeline tento náklad amortizuje a pak ho s rostoucím objemem *snižuje*, a přitom průběžně vytváří silnější doklady. Vratnost snižuje samotný náklad selhání: když lze jakoukoli změnu vrátit během sekund, očekávaný náklad špatného nasazení se zhroutí, a právě to dělá z rychlého postupu rozum, ne lehkomyslnost.

Chcete-li přesvědčit vedení, změřte současný stav čtyřmi metrikami DORA a ruční hodiny na vydání a pak vyčíslete odstraněnou dřinu a předejité výpadky. Náklad zavedení je skutečný, totiž inženýrská práce na pipeline, investice do testů a schopnost platformy a dlážděné cesty (kapitola 8.4), ale náklad *neinvestování* se platí průběžně pomalou zpětnou vazbou, rizikem v den vydání, vyhořením inženýrů a bolestí z auditu. Rozhodujícím argumentem je vazba na discovery: rychlá a měřená dodávací pipeline je tím, co dělá ověřené sázky z pipeline discovery skutečně testovatelnými v produkci.

## Antivzory a úskalí

- **Měření výstupu místo výsledku:** oslava počtu nasazení, zatímco cílové metriky stojí.
- **Pomalé nebo nestabilní sady testů:** brány, které se vývojáři naučí ignorovat nebo obcházet.
- **Velký třesk a řídká vydání:** velké dávky, které jsou riskantní, těžko se ladí a těžko se vracejí.
- **Slité nasazení a vydání:** žádné feature flagy, takže každé nasazení je nevratná sázka před uživateli.
- **Ruční divadlo vydání:** ručně vedené kontrolní seznamy, které jsou pomalé, nekonzistentní a špatně auditované.
- **Automatizovaná pipeline bez observability:** dodávat rychle bez schopnosti zjistit a diagnostikovat regrese.
- **Dluh feature flagů:** vlajky nikdy neodstraňované, které se hromadí do netestovatelné kombinatorické složitosti.
- **Hraní s metrikami DORA:** dělení nasazení kvůli nafouknutí frekvence místo zlepšení toku.
- **Žádná zpětná vazba:** výsledky se nikdy neměří, takže dodávání nikdy neinformuje další cyklus discovery.

## Model zralosti

- **Úroveň 1, Zahájení:** Ruční, řídká a obřadná vydání; testování převážně ruční a spouštěné rukou; úspěch se měří jako „dodalo se to“; rollbacky jsou bolestné a improvizované; neexistuje sdílená představa, jak má dodávání fungovat.
- **Úroveň 2, Rozvoj:** Některé týmy zavedou CI s automatickým sestavením a několika testy; vydání se plánují; existuje základní monitoring; praxe se mezi týmy liší a metriky DORA se zatím nesledují, takže dodávání je místy lepší, ale napříč organizací nekonzistentní.
- **Úroveň 3, Standardizace:** Zdokumentovaná dlážděná pipeline se vynucuje v celé organizaci: průběžné dodávání s automatizovanými branami testů a bezpečnosti, postupné nasazování s rollbackem a oddělení povinností vynucené jako politika jako kód. Pipeline poskytuje neměnnou auditní stopu a každý tým jde toutéž verzovanou cestou místo zakázkové.
- **Úroveň 4, Řízení:** Pipeline se měří a řídí proti základním hodnotám. Čtyři metriky DORA (frekvence nasazení, doba průchodu, míra selhání změn, doba obnovy), plnění SLO, spalování rozpočtu chyb a metriky toku, jako doba cyklu a rozpracovaná práce, se sledují proti cílům a brány a rollbacky se spouštějí při změřených prazích, ne podle úsudku. Sleduje se dluh vlajek, míra nestabilních testů a regrese doby průchodu a každé rozhodnutí pustit, nebo nepustit padá na dokladech.
- **Úroveň 5, Orchestrace:** Dodávání se průběžně zlepšuje a je integrované s discovery a plánováním rizik. Průběžné nasazování běží tam, kde se hodí, s progressive delivery a automatickým rollbackem; funkce se dodávají jako měřené experimenty, jejichž metriky výsledků se vracejí do dalšího kola sázek; elitní výkon DORA se přes dlážděnou cestu udržuje napříč týmy; a organizace adaptivně ladí brány, prahy a kapacitu, jak se posouvají zátěž, riziko a skladba produktů.

## Náměty k diskusi

1. Jaké jsou vaše současné čtyři metriky DORA a kde je největší úzké hrdlo v toku od commitu do produkce?
2. Umíte dnes oddělit nasazení od vydání? Pokud ne, co by feature flagy změnily na vašem riziku?
3. Jak dlouho běží vaše sada testů a věří jí vývojáři natolik, že ji neobcházejí?
4. Když jste dodali poslední funkci, změřili jste, zda pohnula metrikou, kterou měla?
5. V regulovaném kontextu: zpomaluje váš proces řízení změn dodávání, *nebo* se vynucuje automaticky skrze pipeline?
6. Které feature flagy v kódové bázi měly být odstraněny už před měsíci?

## Hlavní poznatky

- Dodávací pipeline mění ověřené nápady v běžící a měřený software a vrací výsledky do discovery (kapitola 11.1).
- Automatizujte celou cestu: rychlé **testovací brány**, **CI/CD** a **infrastrukturu jako kód**, s pipeline jako zdrojem pravdy.
- **Oddělte nasazení od vydání** a používejte postupné strategie (vlajky, kanárky, modrozelené) s automatickým rollbackem.
- Měřte na třech úrovních: metriky **DORA a toku**, **spolehlivost a SLO** a **obchodní a uživatelské výsledky**.
- Rychlost a stabilita se **doplňují**, nejsou v kompromisu: praxe, které dodávají jednu, dodávají i druhou.
- Pipeline je také **kontrola souladu**: automatizace dává neměnnou a průběžnou auditní stopu.
- ROI je rychlé, dobře doložené (DORA) a kumulující se; hlavní náklad neinvestování se platí průběžně.

## Reference a další četba

- *Accelerate: The Science of Lean Software and DevOps*, by Nicole Forsgren, Jez Humble, Gene Kim (the DORA metrics and evidence).
- *Continuous Delivery*, by Jez Humble and David Farley (the foundational text).
- *The DevOps Handbook*, by Kim, Humble, Debois, Willis.
- *The Phoenix Project*, by Gene Kim, Kevin Behr, George Spafford (narrative on flow).
- *Site Reliability Engineering*, by Beyer, Jones, Petoff, Murphy, eds. (SLIs/SLOs, error budgets).
- *Team Topologies*, by Matthew Skelton and Manuel Pais (paved roads and delivery-team design).
- *Feature Flags / progressive delivery*, writings by Pete Hodgson and the LaunchDarkly/Split communities.
- Google DORA, *Accelerate State of DevOps* reports (annual).
- Kim, Gene, *The Unicorn Project* (developer-experience view of flow).
- Reinertsen, Donald, *The Principles of Product Development Flow* (batch size, queues, flow economics).
