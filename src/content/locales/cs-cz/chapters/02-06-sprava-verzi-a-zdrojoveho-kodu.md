# 2.6 Správa verzí a zdrojového kódu

## Přehled a motivace

Berte [správu verzí](https://en.wikipedia.org/wiki/Version_control) jako systém záznamu své kódové základny. Zachycuje každou změnu, včetně toho, kdo ji udělal, kdy a proč, a umožňuje mnoha lidem pracovat na témže softwaru, aniž by si navzájem přepisovali práci. Pro velkou organizaci je to mnohem víc než záloha. Je to základ, na kterém spočívá spolupráce, [průběžná integrace](https://en.wikipedia.org/wiki/Continuous_integration) (CI), audit i správa vydání. Volby, které činíte ohledně větvení, struktury repozitářů a disciplíny commitů, utvářejí, jak rychle a jak bezpečně se může váš tým pohybovat.

U velkých týmů je správa zdrojového kódu ve skutečnosti koordinačním problémem ve velkém měřítku. Když stovky inženýrů tlačí změny do sdíleného kódu, potřebují strategii, která drží sloučení malá, hlavní větev vždy připravenou k vydání a historii čitelnou. Tým, který integruje průběžně, plyne hladce. Tým, který nechá větve rozcházet se týdny, se potácí od jedné integrační krize k další. Struktura vašich repozitářů, jeden velký nebo mnoho, také utváří, jak týmy sdílejí kód a koordinují se.

Podnikové a státní prostředí přidává několik dalších požadavků: dohledatelnost, řízení přístupu a uchovávání. Změna může potřebovat odkaz na schválenou pracovní položku pro audit. Tajné údaje nesmějí nikdy vstoupit do historie. Přístup do repozitáře musí respektovat bezpečnostní hranice. Zde se vaše postupy správy verzí stávají součástí kontrolního rámce organizace a chyba, jako je uniklé tajemství nebo neauditovatelná historie, může mít vážné důsledky.

## Klíčové zásady

- Integrujte malé změny často; dlouhé rozchodnutí je kořenem bolesti ze slučování.
- Udržujte hlavní větev vždy připravenou k vydání.
- Historie je dokumentace; pište commity pro budoucího čtenáře, který musí pochopit proč.
- Nikdy necommitujte tajné údaje; berte jakékoli tajemství, které se dostane do historie, za kompromitované.
- Automatizujte vynucování hygieny (háky, kontroly CI) místo spoléhání se na samotnou disciplínu.
- Strukturu repozitářů (mono vs poly) volte podle toho, jak týmy skutečně sdílejí kód a koordinují se, ne podle módy.
- Propojte změny s jejich zdůvodněním (pracovní položky, tikety nebo rozhodnutí) pro dohledatelnost.

## Doporučení

### Preferujte vývoj na kmeni s krátce žijícími větvemi

Nakloňte se k [vývoji na kmeni](https://en.wikipedia.org/wiki/Trunk-based_development): integrujte do sdílené hlavní větve často, pomocí krátce žijících funkčních větví měřených v hodinách nebo dnech, ne týdnech. Krátké větve udržují sloučení malá a integraci průběžnou a tento návyk je silně spojen s vysokým výkonem dodávek. Když práce ještě není hotová, neodkládejte ji na dlouho žijící větev. Použijte [přepínače funkcí](https://en.wikipedia.org/wiki/Feature_toggle), runtime přepínače, které skrývají nedokončenou práci, abyste ji mohli bezpečně sloučit. Dlouho žijící větve vydání si ponechte pro skutečnou podporu více verzí a jděte do toho s vědomím nákladů údržby, které nesou.

### Zvolte model větvení, který odpovídá rytmu vydání

Přizpůsobte svůj [model větvení](https://en.wikipedia.org/wiki/Branching_(version_control)) tomu, jak skutečně vydáváte. Pokud nasazujete průběžně, dobře vám poslouží vývoj na kmeni s minimálním větvením. Pokud dodáváte verzovaná vydání zákazníkům nebo podporujete několik živých verzí najednou, můžete potřebovat větve vydání a zpětné portování. Vyhněte se těžkým modelům s mnoha dlouho žijícími větvemi, pokud je váš model vydávání skutečně nevyžaduje, protože násobí režii slučování a údržby.

### Rozhodněte monorepo versus polyrepo záměrně

Sáhněte po [monorepu](https://en.wikipedia.org/wiki/Monorepo), jediném repozitáři držícím mnoho projektů, když týmy silně sdílejí kód, potřebují atomické změny napříč projekty a chtějí jednotné nástroje a viditelnost. Na oplátku přijímáte potřebu škálovaných nástrojů sestavení a řízení přístupu. Sáhněte po polyrepech, samostatných repozitářích na projekt nebo službu, když jsou týmy a služby skutečně nezávislé, chtějí izolovaný přístup a cykly vydání a nepotřebují atomické změny napříč repozitáři. Na oplátku přijímáte náklad koordinace změn zasahujících více repozitářů. Obojí funguje ve velkém měřítku. Neustálé tření vytváří volba špatná pro váš vzor vazby.

### Vynucujte hygienu commitů a konvenční commity

Žádejte zprávy commitů, které vysvětlují, proč byla změna provedena, ne jen co. Přijměte konvenci jako konvenční commity, aby byly zprávy strukturované a strojově parsovatelné, což vám umožní automatizovat changelogy a verzování. Držte commity atomické, každý jedna logická změna, aby byla historie půlitelná a snadno vratná. Nechte háky a kontroly CI vynucovat formát zprávy a základní hygienu místo spoléhání na paměť.

### Držte velké binární soubory a generovaný kód mimo běžnou historii

Necommitujte velké binární soubory přímo do hlavní historie, protože nafukují každý klon navždy. Použijte raději mechanismus úložiště velkých souborů nebo repozitář artefaktů. Pravidlem je vyhnout se i commitování generovaného kódu; generujte jej při sestavení. Když skutečně musíte commitovat generovaný artefakt, izolujte jej a jasně označte, aby neznečišťoval revize a diffy.

### Zabraňte vstupu tajných údajů do repozitáře

Zařaďte automatizované skenování tajných údajů do pre-commit háků a CI, aby byly přihlašovací údaje zablokovány dříve, než kdy přistanou. Dejte inženýrům řádný systém správy tajných údajů, aby nikdy nepotřebovali zadrátovat přihlašovací údaje. A zacházejte s jakýmkoli tajemstvím, které se do historie dostane, jako s kompromitovaným: okamžitě je rotujte. Jakmile je tajemství odesláno a naklonováno, jeho odstranění z historie je obtížné a nespolehlivé.

### Zaveďte řízení přístupu a dohledatelnost

Nastavte přístup do repozitáře tak, aby respektoval bezpečnostní hranice a [nejmenší oprávnění](https://en.wikipedia.org/wiki/Principle_of_least_privilege). Propojte commity nebo pull requesty s pracovními položkami, aby se každá změna dala dohledat k svému zdůvodnění, což pomáhá jak každodennímu inženýrskému kontextu, tak auditu. Chraňte klíčové větve povinnými kontrolami a revizemi, aby se nic nesloučilo, aniž by prošlo branami, na kterých jste se dohodli.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody |
|---|---|---|
| Vývoj na kmeni | Průběžná integrace; malá sloučení; vysoký tok | Vyžaduje přepínače funkcí a disciplínu; méně izolace |
| Dlouho žijící funkční větve | Silná izolace rozpracované práce | Bolestná sloučení; zpožděná integrace; drift |
| Monorepo | Atomické změny napříč projekty; sdílené nástroje; viditelnost | Potřebuje škálované nástroje sestavení; hrubé řízení přístupu ve výchozím stavu |
| Polyrepo | Nezávislá vydání; izolovaný přístup; jednoduché nástroje na repozitář | Těžké změny napříč repozitáři; režie koordinace verzí |
| Konvenční commity | Automatizované changelogy a verzování; konzistentní historie | Předběžná konvence; potřeba vynucování |

Hlavním kompromisem je zde frekvence integrace versus izolace. Dlouho žijící větve působí bezpečněji, protože vaše práce sedí stranou, ale právě tato izolace způsobuje drahá sloučení a integrační překvapení později. Vývoj na kmeni se vzdává pocitu izolace výměnou za průběžnou, levnou integraci a žádá po vás přepínače funkcí a disciplínu. Rozhodnutí monorepo/polyrepo vyměňuje snadnost napříč projekty za nezávislost týmů. Vyberte to, které odpovídá tomu, jak těsně je váš kód skutečně svázán.

## Otázky k diskusi s týmem

1. **Jaké kontroly musí projít, než se cokoli sloučí do chráněné hlavní větve, a je tato větev skutečně vždy připravená k vydání?** Tato kapitola bere připravenou hlavní větev jako základní zásadu a nechráněnou hlavní větev, kde se rozbitý nebo nezrevidovaný kód dostane na větev, na které všichni závisejí, nazývá antivzorem. U velkého týmu červená hlavní větev zablokuje všechny najednou, takže brána, kterou vyžadujete, je sdílená bezpečnostní vlastnost, ne osobní. Přineste důkazy: co vaše ochrana větve dnes skutečně vynucuje a jak často je hlavní větev právě rozbitá. Rozhodněte požadovanou sadu, procházející testy, bezpečnostní skeny a revizi, a učiňte hlavní větev připravenou politikou, ne nadějí. Tato brána je to, co mnoha lidem umožňuje integrovat průběžně bez strachu.

2. **Stojí přijetí konvenčních commitů za režii konvence pro váš tým, vzhledem k tomu, co automatizují?** Kapitola doporučuje strukturované, strojově parsovatelné zprávy commitů právě proto, že vám umožňují automatizovat changelogy a verzování, a žádá atomické commity, aby historie zůstala půlitelná a vratná. Kompromis je skutečný: platíte předběžnou konvenci a potřebujete vynucování výměnou za generované poznámky k vydání a spolehlivou historii. Přineste signál, co dnes děláte ručně, například ruční psaní changelogů nebo hledání, který commit zavedl regresi. Pokud vydáváte často nebo udržujete více verzí, automatizace se obvykle zaplatí; pokud vydání dělíte zřídka, může stačit lehčí konvence. Nechte háky a CI vynucovat formát, aby se nespoléhal na paměť.

3. **Přijali jste provozní náklad, který vaše struktura repozitářů vyžaduje, ať už nástroje monorepa, nebo koordinaci napříč repozitáři?** Tato kapitola říká, že monorepo i polyrepo fungují ve velkém měřítku a že neustálé tření vytváří volba špatná pro váš vzor vazby. Monorepo potřebuje škálované nástroje sestavení a jemnější řízení přístupu, zatímco polyrepa činí každou změnu zasahující repozitáře koordinačním projektem s rizikem rozdílu verzí. Přineste konkrétní signál: jak často vaše změny překračují hranice projektů a zda vaše nástroje sestavení a přístupu dokážou nést strukturu, kterou máte. Pokud jsou atomické změny napříč projekty běžné, investujte do nástrojů monorepa; pokud jsou týmy a služby skutečně nezávislé, přijměte náklad koordinace napříč repozitáři záměrně. Smyslem je přizpůsobit strukturu tomu, jak těsně je váš kód skutečně svázán, a pak financovat nástroje, které tato struktura vyžaduje.

4. **Kdyby byly právě teď do rušného repozitáře commitnuty živé přihlašovací údaje, jak rychle byste to zjistili a je rotace skutečně automatická, ne naděje?** Tato kapitola bere jakékoli tajemství, které se dostane do historie, za kompromitované a varuje, že jeho pozdější odstranění je obtížné a nespolehlivé, takže prevence a rychlá rotace jsou jedinou skutečnou obranou. U velkého týmu se expozice kumuluje: tajemství odeslané do sdíleného repozitáře se během minut naklonuje na desítky strojů a zrcadlí do cache CI, takže pomalá lidská reakce zaručuje průnik. Konkurující úvaha je tření: agresivní pre-commit skenování a vynucená rotace lidi zpomalují a produkují falešně pozitivní nálezy, takže kontroly musíte ladit, ne vypínat. Přineste důkazy: zda skenování tajných údajů běží v pre-commit hácích i v CI, vaši střední dobu detekce a rotace známého úniku a zda inženýři vůbec mají systém správy tajných údajů, který odstraňuje pokušení zadrátovat. V podnikovém a státním prostředí navažte toto na váš proces incidentů a pravidla uchovávání, protože uniklé přihlašovací údaje v auditovatelné historii jsou současně bezpečnostní událostí i událostí souladu a regulátor se zeptá, kdo o tom věděl a jak rychle jednal.

5. **Jsou vaše větve skutečně krátce žijící, a kde nejsou, proč je nedokončená práce odložena na větvi místo skrytí za přepínačem funkce?** Kapitola se silně nakloní k vývoji na kmeni, protože dlouhé rozchodnutí je kořenem bolesti ze slučování, a nabízí přepínače funkcí jako mechanismus, který vám umožní bezpečně sloučit nedokončenou práci místo její izolace na týdny. U velkého týmu je to koordinační vlastnost, ne osobní preference: každá větev žijící týdny se stává soukromým rozštěpem reality, který musí někdo nakonec sladit, a cena tohoto sladění roste s počtem lidí. Konkurující úvaha je, že přepínače funkcí nesou vlastní náklady, včetně složitosti za běhu, testování kombinací a zastaralých přepínačů, které je třeba vyřadit. Přineste data: vaše skutečné rozložení životností větví, jak často integrace produkuje konflikty nebo překvapení a kolik dlouho žijících větví právě existuje a proč. U velké nebo regulované organizace přidejte obraz vydání, protože skutečná podpora více verzí může ospravedlnit dlouho žijící větve vydání s disciplinovaným zpětným portováním, a to je jiné rozhodnutí než odkládání každodenní práce na funkcích mimo hlavní větev.

6. **Dá se každá změna ve vaší historii dohledat k autorovi a zdůvodnění v rámci správných bezpečnostních hranic a obstálo by to při auditu?** Tato kapitola bere řízení přístupu, nejmenší oprávnění a propojení změn s pracovními položkami jako součást kontrolního rámce organizace, ne volitelný lesk. U velkého týmu je dohledatelnost to, co mění neprůhledný proud commitů v něco, o čem lze uvažovat při incidentu nebo kontrole souladu, a hranice přístupu jsou to, co brání jedinému kompromitovanému účtu dosáhnout kódu, kterého by se nikdy dotknout neměl. Konkurující úvaha je rychlost vývojářů: povinné odkazy na pracovní položky, jemně členěná oprávnění a povinné revize přidávají ceremonii, kterou by malý, rychle se pohybující tým mohl rozumně přeskočit. Přineste důkazy: zda chráněné větve vyžadují kontroly a revize, které tvrdíte, zda commity skutečně odkazují na schválené pracovní položky a jak se přístup dnes mapuje na vaše skutečné bezpečnostní hranice. V podnikovém a státním kontextu navažte toto na klasifikaci, uchovávání a auditní povinnosti, protože neauditovatelná historie nebo příliš široké přidělení přístupu se stane zjištěním, které může zastavit program nebo zmařit akreditaci.

## Pohled podle sektoru

**Startup.** Vítězí rychlost a přežití. Použijte jeden repozitář, pracujte na kmeni, slučujte krátce žijící větve několikrát denně a nedokončenou práci skrývejte za jednoduchými přepínači funkcí místo dlouhých větví. Zapněte skenování tajných údajů od úplně prvního commitu, protože uniklý klíč ve veřejném repozitáři může potopit firmu bez bezpečnostního týmu, který by ho zvládl uhasit. Přeskočte propracované modely větvení a těžký proces; chráněná hlavní větev a smysluplné zprávy commitů jsou dost disciplíny k rychlému pohybu.

**Malá firma.** Bez dedikovaného specialisty na platformu nebo DevOps a s napjatým rozpočtem kupte spravované výchozí volby místo jejich stavění. Hostovaný poskytovatel Gitu vám dá ochranu větví, povinné revize a skenování tajných údajů hned po vybalení, takže se o ně opřete místo vlastního hostování serveru, který nedokážete udržovat. Rámujte rozhodnutí jako datovou hygienu: vězte, které repozitáře drží citlivou konfiguraci, držte přihlašovací údaje ve správci tajných údajů poskytovatele a nechte platformu vynucovat těch pár pravidel, která skutečně potřebujete.

**Podnik.** Těžkým problémem je konzistence napříč mnoha týmy. Standardizujte ochranu větví, konvence commitů a skenování tajných údajů jako politiku celé organizace, aby skupiny přestaly vymýšlet vlastní, a rozhodněte monorepo versus polyrepo záměrně podle vzoru vazby, financujíc škálované nástroje sestavení nebo koordinaci napříč repozitáři, kterou vyžaduje. Směrujte změny ke správným recenzentům pravidly vlastnictví kódu, propojte commity s pracovními položkami pro dohledatelnost a berte hygienu správy verzí jako řízenou kontrolu s vlastníky a metrikami, ne věc individuálních návyků.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí celé nastavení. Vyžadujte, aby každý commit odkazoval na schválenou pracovní položku, řiďte přístup podle hranice klasifikace a učiňte skenování tajných údajů a okamžitou rotaci povinnými podle zdokumentovaného procesu incidentů. Podporujte více nasazených verzí dlouho žijícími větvemi vydání a disciplinovaným zpětným portováním tam, kde se všechna místa nemohou upgradovat najednou, a udržujte historii auditovatelnou a uchovávanou, aby akreditace, žádosti podle zákona o svobodném přístupu k informacím a dohledu bylo možné vyřídit bez zmatku.

## Příklady

**Startup.** Tříčlenný startup pracuje na kmeni z návyku i nutnosti, slučuje krátce žijící větve do main několikrát denně a rozpracované funkce skrývá za jednoduchými přepínači. Skenování tajných údajů zapnou v CI od prvního commitu, protože uniklý klíč API ve veřejném repozitáři by mohl potopit firmu, která nemá bezpečnostní tým k zvládnutí následků. Jeden repozitář, chráněná hlavní větev a smysluplné zprávy commitů jim dávají dost disciplíny k rychlému pohybu, aniž by zakopli o vlastní historii.

**Podnik.** Velká technologická společnost provozuje monorepo se stovkami služeb a sdílených knihoven. Škálované nástroje sestavení a pravidla vlastnictví kódu směrují každou změnu ke správným recenzentům. Jediný commit může atomicky aktualizovat sdílenou knihovnu i všechny konzumenty najednou, čímž se vyhne problémům s rozdílem verzí, které sužují distribuované repozitáře. Vývoj na kmeni s přepínači funkcí udržuje hlavní větev připravenou k vydání a skenování tajných údajů blokuje přihlašovací údaje při commitu v celém repozitáři.

**Státní správa.** Národní obranný dodavatel dodržuje přísnou dohledatelnost. Každý commit musí odkazovat na schválenou pracovní položku. Ochrana větví vyžaduje procházející bezpečnostní skeny a nezávislou revizi a přístup je přísně řízen podle hranice klasifikace. Skenování tajných údajů je povinné a jakékoli odhalené přihlašovací údaje spustí okamžitou rotaci podle procesu incidentů. Dlouho žijící větve vydání podporují více nasazených verzí napříč místy, která se nemohou všechna upgradovat najednou, s disciplinovaným zpětným portováním bezpečnostních oprav.

## Obchodní zdůvodnění: motivace, ROI a TCO

Rozumná správa zdrojového kódu je téměř zdarma na přijetí a drahá, když chybí. Vývoj na kmeni a průběžná integrace patří mezi postupy nejsilněji spojené s vysokým výkonem dodávek softwaru, který zase koreluje s lepšími organizačními výsledky. Čistá, dohledatelná historie zkracuje dobu diagnostiky incidentů a splnění auditů a disciplinované větvení vám ušetří opakující se, nerozpočtované náklady integračních krizí a slučovacích maratonů.

Největším nerovnoměrným rizikem jsou tajné údaje ve správě verzí. Jediné uniklé přihlašovací údaje mohou způsobit průnik, jehož cena převyšuje jakoukoli investici do nástrojů, a historie způsobuje, že takové úniky přetrvají. Jejich prevence je levná; úklid po nich ne. Špatné volby struktury se projevují jako chronické tření: každá změna napříč repozitáři se stává koordinačním projektem nebo každé sestavení monorepa se stává úzkým hrdlem. K přesvědčení vedení propojte strategii větvení s metrikami dodávek a dobou diagnostiky incidentů a rámujte skenování tajných údajů a řízení přístupu jako levné kontroly proti drahému riziku průniku a auditu.

## Antivzory a úskalí

- **Dlouho žijící rozcházející se větve:** týdny izolované práce, které se slévají do bolestných, rizikových integračních událostí.
- **Tajné údaje v historii:** zadrátované přihlašovací údaje, které přetrvávají v klonech navždy a po odhalení vyžadují rotaci.
- **Commitování velkých binárních souborů do hlavní historie:** trvalé nafukování každého klonu a zpomalování všech operací.
- **Nesmyslné zprávy commitů:** „fix“, „wip“, „changes“, které ničí hodnotu historie jako dokumentace.
- **Commitování generovaného kódu, jako by byl psaný ručně:** hlučné diffy, konflikty při slučování a zmatek ohledně zdroje pravdy.
- **Špatná struktura repozitářů pro danou vazbu:** polyrepa pro těsně svázaný kód nebo monorepa bez škálovaných nástrojů.
- **Nechráněná hlavní větev:** žádné povinné kontroly, takže se rozbitý nebo nezrevidovaný kód dostane na větev, na které všichni závisejí.

## Model zralosti

- **Úroveň 1, Zahájení:** Ad hoc a reaktivní. Větvení je improvizované, větve žijí týdny, zprávy commitů říkají „fix“ nebo „wip“, neexistuje skenování tajných údajů a integrace se potácí od jedné slučovací krize k další.
- **Úroveň 2, Rozvoj:** Základní postupy se objevují, ale liší se podle týmu. Model větvení a konvence zpráv existují na místech, přesto větve stále žijí příliš dlouho, vynucování je částečné, skenování tajných údajů je záplatové a struktura repozitářů byla zděděna, ne zvolena.
- **Úroveň 3, Standardizace:** Postupy jsou zdokumentovány a vynucovány v celé organizaci: vývoj na kmeni s krátkými větvemi, chráněná a vždy k vydání připravená hlavní větev, vynucované konvence commitů, skenování tajných údajů v hácích i CI, přístup s nejmenším oprávněním a záměrná volba monorepa nebo polyrepa.
- **Úroveň 4, Řízení:** Postupy správy zdrojového kódu se měří a řídí daty. Sledujete životnost větví, frekvenci integrace, míru rozbití hlavní větve, střední dobu detekce a rotace uniklého tajemství a dohledatelnost změny k pracovní položce proti dohodnutým základním hodnotám a jednáte, když čísla driftují, místo čekání na další incident.
- **Úroveň 5, Orchestrace:** Postupy se průběžně zlepšují a integrují napříč organizací. Větvení, struktura repozitářů a nástroje se přizpůsobují, jak se mění týmy a vazba kódu, automatizace vynucuje hygienu od začátku do konce a data správy verzí živí rozhodnutí o dodávkách, bezpečnosti a rizicích v celé organizaci.

## Náměty k diskusi

- Je životnost větví vašeho týmu skutečně krátká, a pokud ne, co brání průběžné integraci?
- Odpovídá vaše volba monorepa nebo polyrepa tomu, jak je váš kód skutečně svázán?
- Jak dnes zacházíte s velkými binárními soubory a generovanými artefakty a co vás to stojí?
- Co by se stalo, kdyby byly právě teď commitnuty živé přihlašovací údaje, a jak rychle byste je zjistili a rotovali?
- Kolik disciplíny zpráv commitů a dohledatelnosti stojí za to vynucovat ve vašem kontextu?
- Jak přepínače funkcí mění vaši strategii větvení a jaká nová rizika zavádějí?

## Hlavní poznatky

- Integrujte často s krátce žijícími větvemi; dlouhé rozchodnutí způsobuje bolest, které se zdánlivě vyhýbá.
- Udržujte hlavní větev připravenou k vydání a chráněnou povinnými kontrolami.
- Nikdy nenechte tajné údaje vstoupit do historie; skenujte automaticky a pokud vstoupí, okamžitě rotujte.
- Volte monorepo nebo polyrepo podle své skutečné vazby a koordinačních potřeb.
- Zacházejte s historií commitů jako s dokumentací, se smysluplnými, konvenčními, atomickými commity.

## Reference a další četba

- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate: The Science of Lean Software and DevOps*
- Jez Humble and David Farley, *Continuous Delivery*
- Scott Chacon and Ben Straub, *Pro Git*
- Paul Hammant and others, writings on trunk-based development
- Conventional Commits specification (as a reference standard)
- Martin Fowler, articles on branching patterns and continuous integration
