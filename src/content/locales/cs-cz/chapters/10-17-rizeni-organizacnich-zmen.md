# 10.17 Řízení organizačních změn

## Přehled a motivace

[Řízení změn](https://en.wikipedia.org/wiki/Change_management) je disciplína, která pomáhá lidem přijmout nové způsoby práce. Všimněte si důrazu: lidem. Není to technická změna sama, nová platforma, reorganizace, přechod na trunk-based development. Je to lidská polovina té práce, část, která rozhoduje, zda se blyštivá novinka, kterou jste dodali, skutečně používá, nebo potichu zahnívá, zatímco všichni dál dělají to, co dřív. Nástroj nasadíte za odpoledne. Přimět tisíc inženýrů, aby změnili návyk, trvá měsíce a neděje se to náhodou.

U velkých týmů na tom záleží, protože měřítko násobí lidskou cenu změny. Pětičlenný startup může změnit směr u oběda. Pětitisícový podnik to neumí, a přesto se mění neustále: nové architektury, nové režimy compliance, nové provozní modely, noví vedoucí s novými prioritami. Většina těchto úsilí nedodá, co slibovala, a důvodem je zřídka technologie. Je to odpor, který nikdy nevyplul na povrch, komunikace, která nikdy nedopadla, sponzorství, které se vypařilo, a upevnění, které nikdy nepřišlo, takže lidé sklouzli zpět ke starému způsobu v okamžiku, kdy se pozornost posunula dál. Vedete-li technickou změnu a ignorujete lidskou stránku, sázíte svůj rozpočet na naději.

Podnikové a státní prostředí zvyšuje sázky ještě víc. Velký podnik může provozovat desítky transformačních programů najednou a nasytit své lidi změnou, až na žádnou z nich přestanou reagovat. Státní správa přidává omezení, kterým soukromé firmy zřídka čelí: vedení se střídá s politickými cykly, pravidla zadávání zakázek omezují, jak rychle můžete koupit nebo stavět, odborově organizovaní zaměstnanci mají vyjednanou ochranu toho, jak se práce mění, a každý přešlap podléhá veřejné odpovědnosti. Ve všech těchto prostředích odděluje zacházení s řízením změn jako se skutečnou disciplínou, s vlastním plánem, vlastníky a metrikami, transformaci, která se uchytí, od drahého oznámení, které vybledne.

## Klíčové zásady

- **Změňte lidi, nejen systém.** Nasazení není přijetí. Práce je hotová, když se změní chování.
- **Změnu veďte i řiďte.** Vize a energie lidi rozhýbou; plány a upevnění je udrží.
- **Sponzorství je kyslík.** Změna bez angažovaného seniorního sponzora potichu zemře, pokaždé.
- **Vysvětlete „proč“ před „co“.** Lidé přijímají změny, kterým rozumějí, a brání se změnám, které se jim vnutí.
- **Zavádějte po přírůstcích a měřte přijetí.** Pilotujte, učte se, rozšiřujte. Sledujte užívání, nejen vydání.
- **Upevňujte, nebo se vrátíte.** Bez dotažení se lidé vracejí ke starému způsobu. Udržení je to těžké.
- **Kultura je nejhlubší vrstva.** Struktura a proces se mění rychleji než přesvědčení; plánujte s tím.

## Doporučení

### Za cílovou čáru berte přijetí, ne nasazení

Jediným nejčastějším selháním technické změny je vyhlásit vítězství při spuštění. Nástroj je nainstalovaný, oznámení odesláno, program označen zeleně a všichni jdou dál. Po šesti měsících polovina týmů stále jede po starém postupu a slíbené přínosy se nikdy nenaplnily. Problém je, že nasazení je událost a přijetí je proces. Úspěch definujte v pojmech chování: co budou lidé skutečně dělat jinak, kolik z nich a do kdy. Zavádíte-li novou nasazovací pipeline, cílem není „pipeline existuje“, ale „osmdesát procent služeb se nasazuje přes ni a průměrná doba průchodu klesla“. Zapište si to dřív, než začnete.

Toto přerámování přímo souvisí s tím, jak měříte. Metriky nasazení (nainstalováno, zavedeno, licencováno) jsou snadné a zavádějící. Metriky přijetí (aktivní uživatelé, migrované postupy, vyřazené staré cesty) vám říkají pravdu. Výsledky změny vztáhněte k toku od discovery k dodání v kapitole 11.1, abyste viděli, zda změna skutečně pohnula výsledky, které slibovala, ne jen proběhla.

### Vytvořte vedoucí koalici a zajistěte skutečné sponzorství

Žádná smysluplná změna nepřežije na nadšení jediného zastánce. Potřebujete koalici: skupinu s dostatečnou pravomocí, důvěryhodností a mezifunkčním dosahem, aby změnu protáhla částmi organizace, které se jí budou bránit. Tato myšlenka stojí v centru modelu změny popularizovaného [Johnem Kotterem](https://en.wikipedia.org/wiki/John_Kotter), jehož osmikrokový rámec začíná vytvořením naléhavosti a vedoucí koalice právě proto, že osamocení reformátoři se izolují a přehlasují.

Sponzorství je část, do které lidé investují nejméně. Sponzor je seniorní vedoucí, který změnu viditelně chce, vynakládá na ni vlastní politický kapitál, odstraňuje překážky a po spuštění se dál ukazuje. Sponzor, který propůjčí jméno úvodnímu e-mailu a pak zmizí, je horší než žádný sponzor, protože jeho mlčení signalizuje, že na změně vlastně nezáleží. Než začnete, jmenujte sponzora, získejte konkrétní závazek, co bude dělat a jak dlouho, a mějte plán pro případ, že odejde, což v prostředích s vysokou fluktuací počítejte jako jisté.

### Opakovaně sdělujte přesvědčivé „proč“

Lidé se nebrání ani tak změně, jako tomu, že jsou měněni bez vysvětlení. Nejspolehlivějším způsobem, jak snížit odpor, je dosáhnout, aby důvodu změny skutečně rozuměli, ne aby byl jen oznámen. To je ono „A“ a „D“ z modelu ADKAR, který individuální změnu rámuje jako posloupnost: povědomí (Awareness) o proč, touha (Desire) se účastnit, znalost (Knowledge) jak, schopnost (Ability) to dělat a upevnění (Reinforcement), aby to vydrželo. Na pořadí záleží. Skočíte-li ke školení (znalost) dřív, než lidé pochopí, proč jim změna pomáhá (povědomí a touha), školení se neuchytí.

„Proč“ sdělujte víckrát, než se zdá nutné. Lidé potřebují slyšet sdělení mnohokrát a několika kanály, než uvěří, že je skutečné a trvalé. Říkejte ho na celofiremních setkáních, na stand-upech, písemně a především viditelným chováním vedoucích. Otázku „co to znamená pro mě“ řešte přímo a poctivě, včetně částí, které se lidem nebudou líbit. Komunikace o změně, která uvádí jen přínosy a skrývá náklady, učí lidi příští komunikaci nevěřit.

### Zavádějte po přírůstcích a před škálováním pilotujte

Zavedení velkým třeskem, kdy všichni přepnou v týž den, je svůdné a nebezpečné. Soustředí všechno riziko do jediného okamžiku, nedá vám šanci se učit a nenechá žádnou zálohu, když se něco rozbije. Upřednostňujte zavádění po přírůstcích: pilotujte s několika ochotnými týmy, zjistěte, co se kazí, opravte to a rozšiřujte po vlnách. Každá vlna vám dá doklady, referenční zákazníky uvnitř vlastních zdí a rostoucí základnu lidí, kteří mohou pomoct další skupině. To je praktická páteř roadmapy přijetí popsané v kapitole 12.6 a přirozeně se pojí s uvažováním o modelech zralosti v kapitole 10.8: skupiny posouváte po žebříku záměrně, neprohazujete vypínač.

Pilotování také chrání vaši důvěryhodnost. První vlna vynese problémy, které jste nečekali, a je mnohem lepší na ně narazit s padesáti přátelskými uživateli než s pěti tisíci skeptickými. Rané piloty vybírejte podle ochoty a vlivu, aby se jejich úspěch stal příběhem, kterému další vlna uvěří.

### Upevňujte a udržujte, nebo sledujte, jak se změna vrací

Nejtěžší a nejzanedbávanější fází změny je ta po spuštění, kdy se pozornost přirozeně stáčí k další iniciativě. Bez upevnění se lidé vracejí. Starý postup zůstává ve svalové paměti, nový je stále namáhavý a cesta nejmenšího odporu je táhne zpět. Klasický model spojovaný se sociálním psychologem [Kurtem Lewinem](https://en.wikipedia.org/wiki/Kurt_Lewin) to zachycuje jako tři fáze: rozmrazit současný způsob, změnit na nový a znovu zmrazit, aby se nový způsob stal výchozím. Většina organizací udělá první dvě a třetí vynechá.

Opětovné zmrazení je konkrétní práce. Vyřaďte starou cestu, aby už nebyla možností (často nejúčinnější jediná páka). Zabudujte nové chování do onboardingu, výchozích nastavení, kontrolních seznamů a nástrojů, aby se noví lidé starý způsob nikdy nenaučili. Oslavujte a zviditelňujte týmy, které přijaly změnu dobře. Přijetí měřte ještě měsíce po spuštění a pokles berte jako živý problém k opravě, ne jako vyřízenou věc. Změnu, kterou neupevníte, zaplatíte dvakrát.

### Slaďte strukturu a kulturu se změnou

O tom, zda se změna udrží, rozhodují dvě hlubší vrstvy. První je struktura. Žádáte-li po týmech, aby pracovaly novým způsobem, ale necháte linie podřízenosti, pobídky a hranice týmů, které vytvořily ten starý, struktura vyhraje. Myšlenka zachycená [Conwayovým zákonem](https://en.wikipedia.org/wiki/Conway%27s_law), že systémy zrcadlí komunikační struktury organizací, které je staví, řeže na obě strany: chcete-li změnit, jak se staví software, často musíte změnit, jak jsou nakreslené týmy, téma rozvinuté v kapitole 1.2. Druhou a nejhlubší vrstvou je [organizační kultura](https://en.wikipedia.org/wiki/Organizational_culture), sdílené předpoklady a hodnoty, jimiž se zabývá kapitola 1.1. Kultura se mění nejpomaleji ze všeho, protože žije v tom, čemu lidé věří, ne v tom, co se jim říká. Nemůžete ji nařídit; posouváte ji změnou toho, co vedoucí odměňují, tolerují a ukazují příkladem, a pak čekáte. Časový plán podle toho: proces v týdnech, struktura v měsících, kultura v letech.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| **Zavedení velkým třeskem** | Rychlé; jediný přechod; žádné náklady na souběžný provoz | Soustředěné riziko; žádná smyčka učení; těžko se vrací |
| **Zavádění po přírůstcích** | Učí se za pochodu; omezuje riziko; buduje vnitřní zastánce | Pomalejší; režie souběžného provozu; změna může uvíznout uprostřed |
| **Důsledné sledování pojmenovaného modelu (Kotter, ADKAR, Lewin)** | Sdílený slovník; nic se nezapomene; důvěryhodné pro zainteresované strany | Rituál místo obsahu; falešná jistota; při rigidním použití špatně sedí |
| **Pragmatický přístup informovaný modely** | Sedí vašemu kontextu; soustředí energii tam, kde na tom záleží | Vyžaduje úsudek; snadno se vynechají nepohodlné kroky |
| **Vyhrazená funkce řízení změn** | Konzistence; kapacita; stráží před nasycením změnou | Režie; může se stát bránou na odškrtávání; vzdálenost od práce |

Ústředním napětím je rychlost proti trvanlivosti. Zavedení velkým třeskem a vynechané upevnění působí rychle, protože stlačují viditelnou práci, ale tlačí náklad do budoucnosti v podobě nezdařeného přijetí a přepracování. Zavádění po přírůstcích se skutečným upevněním působí pomalu, protože náklad platíte předem, v pilotech, komunikaci a dotažení, a je jediným spolehlivým způsobem, jak změnu udržet. Napětí řešte tím, že lidskou práci záměrně nasadíte na začátek: rozpočtujte ji, obsaďte ji a měřte přijetí ještě dlouho po spuštění, které jste měli chuť nazvat koncem. Pojmenované modely používejte jako kontrolní seznam proti zapomínání, ne jako scénář k odehrání.

## Otázky k diskusi s týmem

1. **Jak poznáme, že tato změna byla přijata, ne jen nasazena, a kdo tu metriku sleduje za šest měsíců?** Většina týmů umí říct datum spuštění a téměř žádný křivku přijetí o čtvrtletí později. Než začnete, shodněte se na konkrétním chování, které se počítá jako úspěch, na metrice, která ho zachytí, a na osobě odpovědné za jeho sledování ještě dlouho po spuštění. Do diskuse přineste tři poslední významné změny a poctivě se ptejte, jaký podíl zamýšleného publika skutečně změnil chování a dělá to dodnes. Neumíte-li na to u minulých změn odpovědět, měřili jste nasazení a říkali mu přijetí. Odpověď by měla přetvořit, jak u současného úsilí definujete „hotovo“ a kdo po oslavě zůstává odpovědný.

2. **Kdo je angažovaný sponzor této změny, k čemu se přesně zavázal a co se stane, když odejde?** Sponzorství je nejsilnější jednotlivý prediktor toho, zda se změna uchytí, a je to věc, kterou týmy nejčastěji předpokládají, místo aby ji zajistily. Buďte konkrétní: sponzor není jméno na slajdu, je to seniorní vedoucí, který vynakládá politický kapitál, odklízí překážky a po spuštění se opakovaně ukazuje. V organizacích s častou fluktuací vedení, zejména ve státní správě napříč politickými cykly, musíte počítat s tím, že se sponzor v polovině vymění, a postavit koalici natolik širokou, aby to přežila. Přineste na schůzku skutečný závazek, pokud možno písemně, a otestujte ho: co se se změnou stane, když bude ten člověk příští čtvrtletí přeřazen? Je-li poctivou odpovědí, že se zhroutí, máte jediný bod selhání, který je třeba opravit hned.

3. **Kolik změn po týchž lidech žádáme, aby vstřebali najednou, a nejsme už za bodem nasycení změnou?** Každá iniciativa soutěží o tutéž konečnou pozornost a dobrou vůli a velké organizace rutinně provozují tolik změn najednou, že lidé na žádnou z nich přestanou reagovat. To je únava ze změn a je důvodem, proč zcela dobrá změna může selhat z příčin, které nemají nic společného s jejími přednostmi. Inventarizujte každou významnou změnu, která na dané týmy právě dopadá, nejen tu vaši, a počítejte je z pohledu příjemce. Přineste doklady o tom, jak byly přijaty poslední změny, zda jsou lidé zapojení, nebo potichu čekají, až poslední věc přejde. Jsou-li týmy nasycené, správným tahem může být sled, pauza nebo sloučení, ne hlasitější komunikace.

4. **Jaký je náš plán upevnění na šest až dvanáct měsíců po spuštění a kterou starou cestu se zavazujeme vyřadit, aby se lidé nemohli vrátit?** Opětovné zmrazení je nejzanedbávanější fází, protože pozornost se už posunula k další iniciativě, zatímco starý postup je stále ve svalové paměti a nový stále namáhavý. U velkého týmu je vyřazení staré cesty obvykle nejsilnější jedinou pákou a také tou s největším politickým třením, protože nějaká skupina má vždy důvod, proč musí starý způsob zůstat otevřený o něco déle. Přineste konkrétní datum, kdy starý systém hodláte vyřadit z provozu, seznam odmítačů a jejich uvedené důvody a práh přijetí, který bude vypnutí podmiňovat. Zvažte riziko příliš brzkého odstranění staré cesty (rozbití a odpor) proti riziku nechat ji otevřenou donekonečna (trvalý souběžný provoz a tiché vracení). V podnikovém a státním prostředí, kde starý systém může stále napájet compliance reporting nebo stát na postupech vyjednaných s odbory, jmenujte, kdo má pravomoc vyřazení schválit a s jakým předstihem je třeba dotčené zaměstnance konzultovat.

5. **Zavádíme to po přírůstcích se skutečným pilotem, nebo potichu plánujeme přechod velkým třeskem, protože působí rychleji?** Jediný přechod soustředí každé riziko do jednoho okamžiku a nedá vám šanci se učit, a přesto se stále volí, protože zavádění po přírůstcích v plánu vypadá pomaleji. U velké organizace vlny také vytvářejí vnitřní referenční týmy, jejichž úspěch přesvědčí další skupinu, což jediné přepnutí nikdy nevytvoří. Přineste navrhovaný sled zavádění, kritéria výběru prvních pilotních týmů (ochota a vliv, ne pohodlí) a záložní plán pro případ selhání vlny. Zvažte režii souběžného provozu a delší časový plán vln proti soustředěnému a těžko vratnému riziku přepnutí všech najednou. V regulovaném nebo vládním kontextu, kde je nezdařený přechod systému pro občany nebo systému s bezpečnostním významem veřejně viditelný a těžko vratný, je postupné zavádění po regionech nebo po službách často jedinou obhajitelnou volbou a měli byste umět říct proč.

6. **Měníme strukturu a pobídky, které vytvořily staré chování, nebo jen žádáme lidi, aby se uvnitř téhož systému chovali jinak?** Chování následuje strukturu: odměňují-li linie podřízenosti, pobídky a hranice týmů stále starý způsob, struktura vyhraje a změna eroduje, ať komunikujete sebelépe. U velkého týmu je to rozdíl mezi změnou, která drží, a tou, která se potichu vrátí, jakmile se reflektor posune, protože struktura a kultura jsou nejpomalejší a nejhlubší vrstvy k posunutí. Přineste poctivou mapu toho, které pobídky, metriky a hranice týmů dnes táhnou proti novému způsobu a kdo za změnu každé z nich odpovídá. Zvažte narušení a čas restrukturalizace proti marnosti žádat nové chování uvnitř nezměněného systému. V podniku a státní správě, kde jsou hranice týmů, popisy pracovních míst a role státní služby nebo odborové dohody formalizované a pomalu měnitelné, brzy určete, které strukturální změny vyžadují vyjednávání nebo schválení, protože tyto lhůty, ne technologie, stanoví váš skutečný harmonogram.

## Pohled podle sektoru

**Startup.** Změna je ve vaší velikosti levná a neformální, proto vzácné úsilí utraťte na jedinou nejdůležitější páku: vyřaďte starou cestu, jakmile nová funguje. Nechte respektovaného inženýra změnu pilotovat a přijetí šířit příkladem, ne nařízením. Formální sponzorské prezentace a vícekanálové komunikační plány vynechte; zakladatel veřejně se zavazující a tvrdé datum smazání udělají tutéž práci téměř bez režie.

**Malá firma.** Bez vyhrazeného specialisty na změnu a s malými rezervami se opřete o nástroje, které už kupujete: přijímejte změny, které dodavatelé navrhli tak, aby se snadno zapnuly, a upřednostňujte výchozí nastavení a onboarding, které z nového způsobu dělají cestu nejmenšího odporu. „Proč“ držte krátké a navázané na náklad nebo bolest, kterou váš tým už cítí. Neprovozujte víc než jednu smysluplnou změnu najednou, protože propad produktivity z několika najednou neunesete.

**Podnik.** Vaším ústředním problémem je nasycení změnou na úrovni portfolia napříč mnoha týmy s mnoha iniciativami najednou. Postavte dost schopnosti řízení změn na to, aby řadila soutěžící úsilí, standardizovala očekávání od sponzorů a koalic a měřila přijetí ještě dlouho po spuštění, místo aby počítala nasazení. Disciplínu chraňte před tím, aby se stala bránou na odškrtávání: jejím smyslem je chránit hodnotu velkých technických investic a auditní stopa by měla ukazovat, že k přijetí skutečně došlo, ne jen že se provedly kroky.

**Státní správa.** Pravidla zadávání zakázek udávají tempo, vedení se střídá s politickými cykly a odborově organizovaní zaměstnanci mají vyjednanou ochranu toho, jak se práce mění. Zapojte odbory a zaměstnance jako skutečné účastníky koalice místo předkládání hotového plánu, fázujte zavádění s ohledem na omezení školení a personálu a přijetí dokumentujte kvůli veřejné odpovědnosti a auditu. Především navrhněte změnu tak, aby přežila přechod vedení, tím, že ji zabudujete do standardních provozních postupů a rolí státní služby, ne do jednoho jmenovaného úředníka, který může po příštích volbách odejít.

## Příklady

**Startup.** Čtyřicetičlenný startup se rozhodne přejít od nasazování ad hoc ke standardizované pipeline průběžného dodávání. Místo aby to nařídil, dva nejrespektovanější inženýři ji dva týdny pilotují na vlastních službách, vyhladí drsné hrany a na celofiremním setkání předvedou nasazování za poloviční čas. Zakladatel (sponzor) se veřejně zaváže, že všechny nové služby budou pipeline používat a že staré skripty budou za devadesát dní smazány. Přijetí se šíří závistí a termínem, ne nařízením, a protože je stará cesta skutečně vyřazena, nikdo se nevrací. Celé úsilí „řízení změn“ je lehké a většinou neformální, což je v této velikosti přesně správně.

**Podnik.** Firma ve finančních službách se třemi tisíci inženýry spouští migraci platformy vedle čtyř dalších transformačních programů. Malá centrální funkce řízení změn si všimne, že týmy jsou nasycené, a programy seřadí místo souběžného provozu a každému dá jasné okno. U samotné migrace jmenují výkonného sponzora, postaví koalici inženýrských ředitelů, opakovaně sdělují „proč“ (regulatorní riziko a náklady) a zavádějí po vlnách deseti týmů. Sledují migrované postupy a vyřazené staré systémy, ne koupené licence, a křivku přijetí hlásí ještě rok. Seřazené programy dopadnou; dřívější, provedený velkým třeskem a nikdy neupevněný, se potichu vrátil.

**Státní správa.** Národní úřad modernizuje desítky let starý systém správy spisů používaný odborově organizovanými zaměstnanci. Změnu tu ohraničují skutečnosti, které startup nikdy nevidí: pravidla zadávání zakázek udávají tempo nákupu, odborové dohody upravují, jak se mohou měnit pracovní role, a vyžadují skutečnou konzultaci a celý program se zodpovídá veřejnosti a auditorům. Tým zapojí odbory brzy jako součást koalice místo předkládání hotového plánu, fázuje zavádění po regionech s ohledem na omezení školení a personálu a přijetí dokumentuje kvůli veřejné odpovědnosti. A zásadně: navrhne změnu tak, aby přežila přechod vedení, zabuduje ji do standardních provozních postupů a rolí státní služby, místo aby ji opřel o jednoho jmenovaného úředníka, který může po příštích volbách odejít.

## Obchodní zdůvodnění: motivace, ROI a TCO

Obchodní zdůvodnění řízení změn je nepohodlné, protože jeho výnos se projevuje jako předejitá ztráta, ne viditelný zisk. Zvažte jmenovatele, kterého většina vedoucích nikdy nespočítá: peníze už utracené za nástroje, platformy a reorganizace, které byly nasazeny a nikdy přijaty. To je čisté plýtvání a ve velkých organizacích je obrovské. Řízení změn tuto útratu mění v realizovanou hodnotu. Návratnost investice je přímočará: skromná a záměrná investice do sponzorství, komunikace, pilotování a upevnění dramaticky zvyšuje pravděpodobnost, že se mnohem větší technická investice vyplatí. Utratit o deset procent víc, aby dopadlo zbylých devadesát, se zjevně vyplatí, a přesto se to škrtá jako první.

Z hlediska celkových nákladů vlastnictví poctivé účetnictví zahrnuje lidské náklady, které se v rozpočtu zřídka objeví: propad produktivity během přechodu, období souběžného provozu, kdy běží starý i nový systém, školení a průběžné upevňování. Ty jsou skutečné a je třeba je plánovat, ale zastiňuje je náklad nezdařeného přijetí: promrhaná kapitálová investice, přepracování a žíravý účinek na důvěru, protože každá nezdařená změna ztěžuje prodej té další. Chcete-li přesvědčit vedení, přerámujte volbu: otázkou není, zda utratit za řízení změn, ale zda chránit hodnotu mnohem větší investice, nebo ji vsadit na naději. Ukažte jim hřbitov minulých nasazení, která nikdy nebyla přijata, a zdůvodnění se udělá samo.

## Antivzory a úskalí

- **Vyhlášení vítězství při spuštění:** brát nasazení jako cílovou čáru, takže se přijetí nikdy netlačí ani neměří a změna potichu selže.
- **Sponzor jen podle jména:** seniorní vedoucí, který propůjčí jméno zahájení a pak zmizí a tím signalizuje, že na změně vlastně nezáleží.
- **Všechno velkým třeskem:** přepnout všechny najednou a soustředit všechno riziko do jednoho okamžiku bez smyčky učení a zálohy.
- **Jen přínosy, žádné náklady:** komunikace, která prodává jen kladnou stránku a učí lidi nevěřit příštímu oznámení.
- **Nasycení změnou:** vrstvit tolik iniciativ na tytéž lidi, že na žádnou přestanou reagovat, a pak vinit odpor.
- **Vynechání zmrazení:** spustit a jít dál bez vyřazení staré cesty nebo zabudování nové, takže se lidé vracejí.
- **Model jako rituál:** odehrát osm kroků nebo pět písmen ADKAR jako obřad a minout podstatu pod nimi.
- **Ignorování struktury a kultury:** žádat nové chování, zatímco pobídky, hranice týmů a přesvědčení, které vytvořily to staré, zůstávají nedotčené.

## Model zralosti

- **Úroveň 1, Zahájení:** Změna je jen technická a řeší se ad hoc. Nové nástroje a reorganizace se oznamují a nasazují; přijetí se předpokládá a neměří; za nezdařené změny se viní vzdorující lidé. Není role sponzora, komunikační plán ani upevnění.
- **Úroveň 2, Rozvoj:** Základní praxe se objevují, ale mezi týmy se liší. Některé změny mají sponzora a komunikační plán a zavádění se občas pilotuje místo velkého třesku. Přijetí se u významných úsilí sleduje neformálně, upevnění je ale slabé a vracení časté. Nasycení změnou se neřídí a co jeden tým dělá dobře, další vynalézá od nuly.
- **Úroveň 3, Standardizace:** V celé organizaci je zdokumentovaný a očekávaný konzistentní přístup informovaný zavedenými modely, ale uplatňovaný pragmaticky. Významné změny vyžadují jmenovaného sponzora a koalici, jasné „proč“, zavádění po přírůstcích a metriky přijetí. Upevnění se plánuje a portfolio souběžných změn je viditelné a seřazené, takže stejná disciplína platí bez ohledu na to, který tým změnu vede.
- **Úroveň 4, Řízení:** Přijetí se měří a řídí proti základním hodnotám, ne předpokládá. Křivky přijetí, čas do cílového přijetí, míry vracení a zátěž nasycením na tým se sledují na dashboardech; prahy pro pauzu a zastavení se stanovují předem a vynucují na dokladech; závazky sponzorů a upevnění po spuštění se auditují; a každá změna se porovná se zamýšlenou metrikou změny chování, než ji někdo nazve hotovou.
- **Úroveň 5, Orchestrace:** Schopnost změny je organizační síla integrovaná se strategií a plánováním portfolia. Nasycení se průběžně vyvažuje napříč celou organizací; struktura a kultura se berou jako součást každé změny; sponzorství z návrhu přežívá fluktuaci vedení; poučení z každé změny se vrací ke zlepšení té další; a organizace adaptivně mění sled a rozsah portfolia změn, jak se posouvají priority.

## Náměty k diskusi

1. Podívejte se na posledních pět významných změn. Kolik z nich bylo skutečně přijato a jak byste to vůbec poznali? Co vám poctivé číslo říká o vaší výchozí definici „hotovo“?
2. Kde je teď ve vaší organizaci únava ze změn nejvyšší a co by stálo pauzu nebo sloučení místo přidání další iniciativy?
3. Který pojmenovaný model, pokud vůbec, sedí vaší kultuře nejlépe a používáte ho jako kontrolní seznam proti zapomínání, nebo ho odehráváte jako rituál?
4. Co se stane, když sponzor uprostřed změny odejde? Stojí některá současná změna na jediném bodu selhání, který byste měli rozšířit hned?
5. Které staré cesty stále necháváte otevřené, takže se lidé mohou vrátit, a co by stálo jejich vyřazení nadobro?
6. Jak dlouho po spuštění dál měříte přijetí a co by se změnilo, kdybyste toto okno zdvojnásobili?

## Hlavní poznatky

- Řízení změn je o tom, že lidé přijmou nové způsoby práce, odlišně od technické změny samotné; nasazení není přijetí.
- Úsilí o změnu selhávají z předvídatelných lidských příčin (chybějící sponzorství, nevysvětlené „proč“, riziko velkého třesku, nasycení změnou a chybějící upevnění), zřídka z technologie.
- Zavedené modely (Kotter, ADKAR, Lewin) používejte pragmaticky jako kontrolní seznam proti zapomínání, ne jako rituál k odehrání.
- Postavte koalici, zajistěte angažovaného sponzora, „proč“ sdělujte opakovaně, zavádějte po přírůstcích (kapitola 12.6) a měřte přijetí, ne jen nasazení (kapitola 11.1).
- Neúnavně upevňujte, nebo sledujte, jak se týmy vracejí; vyřaďte starou cestu a novou zabudujte do výchozích nastavení.
- Strukturu (kapitola 1.2) a kulturu (kapitola 1.1) slaďte se změnou; kultura je nejpomalejší vrstva a nelze ji nařídit.
- V podniku řiďte celé portfolio, abyste se vyhnuli nasycení změnou; ve státní správě navrhněte změnu tak, aby přežila politické cykly, meze nákupu a konzultace s odbory.

## Reference a další četba

- John P. Kotter, *Leading Change*.
- John P. Kotter, "Leading Change: Why Transformation Efforts Fail," *Harvard Business Review*.
- Jeff Hiatt, *ADKAR: A Model for Change in Business, Government and Our Community* (Prosci).
- Kurt Lewin, *Field Theory in Social Science*.
- Chip Heath and Dan Heath, *Switch: How to Change Things When Change Is Hard*.
- William Bridges, *Managing Transitions: Making the Most of Change*.
- Everett M. Rogers, *Diffusion of Innovations*.
- Edgar H. Schein, *Organizational Culture and Leadership*.
- Todd Jick and Maury Peiperl, *Managing Change: Cases and Concepts*.
