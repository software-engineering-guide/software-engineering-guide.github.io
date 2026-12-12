# 2.8 Softwarové požadavky

## Přehled a motivace

[Softwarový požadavek](https://en.wikipedia.org/wiki/Software_requirements) je tvrzení o schopnosti nebo podmínce, kterou systém musí poskytovat, splňovat nebo mít, aby byl přijatelný pro své zainteresované strany. [Inženýrství požadavků](https://en.wikipedia.org/wiki/Requirements_engineering), disciplinovaná práce zjišťování, analýzy, specifikace, validace a správy těchto tvrzení, stojí hned na začátku hodnotového řetězce. Vše navazující, od architektury přes kód po [akceptační testování](https://en.wikipedia.org/wiki/Acceptance_testing), je pokusem požadavky splnit. Když jsou tedy požadavky špatné, neúplné nebo nejednoznačné, je veškeré úsilí vynaložené na správné postavení špatné věci čistým plýtváním, a je to plýtvání nejdražší, protože se o něm dozvíte nejpozději. Znalostní oblast Softwarové požadavky z [Software Engineering Body of Knowledge](https://en.wikipedia.org/wiki/Software_Engineering_Body_of_Knowledge) (SWEBOK) s tím zachází jako se skutečnou inženýrskou disciplínou, ne jako s písařským předehrou ke skutečné práci.

U velkých týmů jsou požadavky sdíleným porozuměním, které umožňuje mnoha lidem postavit jeden soudržný systém. Jediný vývojář udrží záměr v hlavě; stovky lidí napříč mnoha týmy ne. Požadavky se stávají smlouvou mezi těmi, kdo schopnost potřebují, a těmi, kdo ji staví, základem pro rozdělení práce mezi týmy a měřítkem pro posouzení, kdy je něco „hotové“. Přímo navazují na zjišťování (kapitola 11.1), kde se objevují problémy a příležitosti; na základy UX (kapitola 5.1), kde rozumíte potřebám uživatelů; na API a návrh rozhraní (kapitola 2.3), kde se fixují povinnosti rozhraní; na architekturu a atributy kvality (kapitola 3.1), kde nefunkční požadavky řídí strukturu; a na řízení projektů (kapitola 10.6), kde se kolem nich plánuje rozsah, cena a harmonogram.

V podnikovém a státním prostředí nesou požadavky právní, smluvní a bezpečnostní váhu. Regulovaný systém musí prokázat, že každá nařízená povinnost (přístupnost, soukromí, bezpečnost, uchovávání záznamů, finanční kontrola) je zachycena jako požadavek, implementována a ověřena důkazy. Státní zakázky bývají postaveny kolem specifikace požadavků a platba, audit i certifikace závisejí na dohledatelnosti každého požadavku k důkazu, že byl splněn. Požadavky zde nejsou jen dobrou praxí: jsou páteří odpovědnosti.

## Klíčové zásady

- Požadavek vyjadřuje potřebu nebo omezení, ne řešení; říká co a proč, ne jak.
- Každý požadavek musí být nezbytný, jednoznačný, ověřitelný, proveditelný a dohledatelný.
- Požadavky se zjišťují a vyjednávají se zainteresovanými stranami, nevymýšlejí se izolovaně.
- Nefunkční požadavky a omezení utvářejí architekturu stejně jako funkčnost.
- Požadavky se vyvíjejí; řiďte změnu záměrně, místo abyste ji zmrazovali nebo ignorovali.
- Dohledatelnost, od potřeby přes požadavek, návrh a test k důkazu, je pojivovou tkání odpovědnosti.
- Správná míra formálnosti závisí na riziku, měřítku a regulačním kontextu, ne na zvyku.

## Doporučení

### Definujte požadavky jasně a kategorizujte je

Kategorie pojmenujte záměrně. **[Funkční požadavky](https://en.wikipedia.org/wiki/Functional_requirement)** říkají, co musí systém dělat: chování, transformace a služby, které poskytuje. **[Nefunkční požadavky](https://en.wikipedia.org/wiki/Non-functional_requirement)** (atributy kvality) říkají, jak dobře to musí dělat: výkon, dostupnost, bezpečnost, použitelnost, přístupnost, udržovatelnost a další; ty se těsně váží na architekturu (kapitola 3.1). **Omezení** jsou nezpochybnitelné hranice řešení: nařízené technologie, standardy, rozpočty, právní pravidla nebo rozhraní na existující systémy. A oddělte **obchodní požadavky** (proč organizace systém chce) od **uživatelských požadavků** (čeho uživatelé potřebují dosáhnout) od **systémových požadavků** (co musí software proto dělat). Smíchejte tyto úrovně a brzy následuje zmatek v rozsahu.

### Zjišťujte ze skutečných zdrojů, ne z předpokladů

Zjišťování je aktivní objevování. Čerpejte požadavky od zainteresovaných stran pomocí rozhovorů, workshopů, pozorování, [prototypů](https://en.wikipedia.org/wiki/Software_prototyping) a analýzy existujících systémů a dokumentů. Vyhledejte každou relevantní zainteresovanou stranu, včetně těch, které se snadno přehlédnou: operátorů, auditorů, podpůrného personálu a lidí dotčených systémem, kteří jej přímo nepoužívají. Svažte zjišťování s pipeline zjišťování (kapitola 11.1) a výzkumem UX (kapitola 5.1), aby se vyslovená přání dala vysledovat k podkladovým potřebám. Zaznamenejte zdroj a zdůvodnění každého požadavku, protože znalost, proč požadavek existuje, je přesně to, co vám později umožní jej bezpečně změnit.

### Analyzujte, vyjednávejte a prioritizujte

Surové zjištěné potřeby si odporují, překrývají se a dohromady dávají víc, než je proveditelné. Analýza je způsob, jak je smířit: klasifikujte požadavky, odhalujte konflikty, vážte proveditelnost a riziko a vyjednávejte priority se zainteresovanými stranami. Prioritizujte otevřeně, například rozlišením musí/měl by/mohl by nebo řazením hodnota versus náklad, abyste při nedostatku času škrtali správný rozsah. A modelujte požadavky všude, kde model přidává jasnost: procesní toky, stavové diagramy, datové modely a definice rozhraní odhalují mezery, které próza skrývá.

### Specifikujte na správné úrovni formálnosti

Zapište požadavky ve formě, která odpovídá riziku a publiku. Vysoce zajištěný státní systém může zasluhovat formální specifikaci strukturovanou podle standardu jako IEEE 29148; rychle se pohybující produktový tým může zachytit požadavky jako [uživatelské příběhy](https://en.wikipedia.org/wiki/User_story) s kritérii přijetí v backlogu. Tak či onak by měl být každý požadavek atomický, ověřitelný a prostý kluzkých slov jako „rychlý“, „uživatelsky přívětivý“ nebo „atd.“. Připojte kritéria přijetí, takže definujete, jak požadavek ověřit, ve stejném okamžiku, kdy jej píšete. A držte jeden autoritativní zdroj, místo aby se požadavky rozptylovaly po e-mailech, tiketech a prezentacích.

### Validujte před stavbou

Validace potvrzuje, že požadavky, které jste specifikovali, jsou ty správné a drží pohromadě. Revidujte je se zainteresovanými stranami, procházejte scénáře a kde můžete, použijte prototypy, aby se abstraktní tvrzení stala konkrétními. Validace je levnější než jakákoli pozdější oprava: vada zachycená při revizi požadavků stojí zlomek téže vady zachycené v produkci.

### Řiďte požadavky a udržujte dohledatelnost

Požadavky se mění. Vaším úkolem je tuto změnu řídit, ne jí vzdorovat. Zaveďte proces změn: každou navrženou změnu zvažte z hlediska dopadu, nákladu a navazujícího účinku, než ji přijmete. Zafixujte základní verze požadavků v dohodnutých bodech a verzujte je. Udržujte **[obousměrnou dohledatelnost](https://en.wikipedia.org/wiki/Requirements_traceability)**, která spojuje každý požadavek dopředu s návrhem, kódem a testy a dozadu s potřebou, ze které vzešel. Dohledatelnost odpovídá na dvě otázky, podle kterých velké týmy žijí: když se tato potřeba změní, co to ovlivní; a pro tuto dodanou funkci, která potřeba ji ospravedlnila? V regulovaných kontextech rozšiřte stopu až k důkazům přijetí (výsledky testů, auditní záznamy, schválení), abyste soulad mohli prokázat, ne jen tvrdit.

### Přizpůsobte se agilnímu i plánem řízenému kontextu

V plánem řízených a regulovaných programech specifikujete a zafixujete požadavky poměrně brzy, s formální kontrolou změn. V agilních kontextech žijí požadavky jako prioritizovaný, vyvíjející se backlog, rozpracovávaný těsně před implementací a průběžně validovaný funkčním softwarem. Základní činnosti jsou v obou stejné; liší se jen načasování, formálnost a artefakty. Velké organizace často oba přístupy míchají: stabilní, vysoce zajištěné povinnosti specifikují a dohledávají formálně, zatímco chování produktu rozpracovávají iterativně. Rovnováhu volte podle rizika, ne podle ideologie.

## Kompromisy: výhody a nevýhody

| Přístup | Nejlepší pro | Výhody | Nevýhody |
|---|---|---|---|
| Formální předběžná specifikace | Vysoce zajištěné, regulované zakázky s pevným rozsahem | Silná dohledatelnost; jasný základ přijetí; auditovatelné | Pomalé na změny; riziko přespecifikování před učením |
| Agilní backlog | Vyvíjející se produkty s angažovanými zainteresovanými stranami | Rychlá zpětná vazba; přizpůsobuje se učení; méně plýtvání na nepostavený rozsah | Slabší dlouhodobá dohledatelnost; hůř se audituje a smluvně zajišťuje |
| Hybrid (formální omezení + agilní chování) | Podniky se smíšenými povinnostmi | Přísnost tam, kde záleží, flexibilita jinde | Vyžaduje úsudek, které části jsou které |

Základním napětím je stabilita versus učení. Včasné zafixování požadavků kupuje pevný základ přijetí a auditovatelnost, ale stojí schopnost přizpůsobit se tomu, co se naučíte při stavbě. Odložení kupuje přizpůsobivost, ale stojí dlouhodobou dohledatelnost a smluvní jasnost. Větší investice do inženýrství požadavků také vyměňuje krátkodobou rychlost za méně přepracování později: výměna, která se vyplácí, jak roste měřítko, dlouhověkost a důsledek selhání systému. Největší projekty a ty nejvíce regulované stojí pevně na straně vysoké investice. Málo rizikový interní nástroj ne.

## Otázky k diskusi s týmem

1. **Kdo se počítá jako zainteresovaná strana u našeho nejrizikovějšího systému a které stále vynecháváme až do přijetí?** U velkého programu lidé, kteří se přeskakují, málokdy bývají zřejmí uživatelé: jsou to operátoři, kteří věc provozují ve 3 ráno, auditoři, kteří ji musí certifikovat, podpůrný personál, který zvládá selhání, a dotčené osoby, které se nikdy nepřihlásí, ale jejichž data držíte. Přehlédněte je a jejich požadavky objevíte v nejdražším okamžiku, při přijetí nebo poté, co se regulátor zeptá. Přineste na schůzku konkrétní mapu zainteresovaných stran a otestujte ji: pro každou nařízenou povinnost (přístupnost, soukromí, uchovávání záznamů, bezpečnost) pojmenujte osobu, která ji vlastní, a požadavek, který ji zachycuje. Pokud nedokážete pojmenovat vlastníka, našli jste mezeru a řešením je přidat tuto zainteresovanou stranu do zjišťování nyní, místo abyste její potřeby dodatečně vtěsnávali do pevné architektury později.

2. **Když se požadavek změní, dokážeme odpovědět, co to ovlivní, dříve než změnu schválíme?** To je praktická zkouška, zda je vaše obousměrná dohledatelnost skutečná, nebo dekorativní. Ve velkém nebo regulovaném systému se jediná změna pravidla může rozšířit do návrhu, kódu, testů i důkazů přijetí a její schválení naslepo je způsob, jak dodat systém vypadající vyhovující, který tiše porušuje pravidlo, které dřív splňoval. Přineste nedávnou žádost o změnu a zkuste ji na schůzce vysledovat dopředu: pokud to zabere odpoledne archeologie, vaše dohledatelnost svou práci nedělá. Odpověď by měla přetvořit váš proces změn tak, aby bylo posouzení dopadu rychlým dotazem proti živé stopě, ne ručním hledáním, a aby základní verze a verzování poskytovaly stabilní bod, vůči kterému měnit.

3. **Kde žije jediný autoritativní zdroj našich požadavků a kolik pravdy je rozptýleno mimo něj?** Rozrůstání požadavků (skutečná specifikace žijící napříč e-maily, tikety, prezentacemi a něčí pamětí) je jedním z nejčastějších selhání velkých týmů a v auditovaných systémech je fatální, kde musíte prokázat, na čem se vše dohodlo. Rozhodněte nahlas, který systém záznamu je kanonický, a cokoli uvedené jinde berte jako koncept, dokud nepřistane tam se svým zdrojem a zdůvodněním. Přineste důkazy: spočítejte, kolik nedávných sporů o rozsah se zvrhlo v to, že dva lidé citovali různé „konečné“ verze. Pokud je počet větší než nula, akcí je konsolidovat do jednoho zdroje a zapsat zdůvodnění každého požadavku, protože znalost, proč požadavek existuje, je přesně to, co vám umožňuje jej později bezpečně změnit nebo zrušit.

4. **Zachycujeme své nefunkční požadavky dost brzy, aby řídily architekturu, nebo je neustále objevujeme poté, co je struktura zafixována?** Povinnosti výkonu, dostupnosti, bezpečnosti a přístupnosti utvářejí architekturu víc než většina funkcí a u velkého programu jsou to požadavky nejčastěji objevené příliš pozdě, když je struktura, která by je musela splnit, už odlita do betonu. Konkurující tah je skutečný: funkční chování je to, o co zainteresované strany žádají nahlas a co se dobře předvádí, zatímco požadavek „odezva pod sekundu při špičkovém zatížení“ nebo „shoda s přístupností WCAG“ je neviditelný, dokud není porušen. Přineste aktuální seznam nefunkčních požadavků u svého nejrizikovějšího systému, bod na časové ose, kdy byl každý napsán, a zda architektura (kapitola 3.1) je obdržela jako výslovné řídicí faktory, nebo je odvodila. V podnikovém a státním prostředí přidejte nařízené povinnosti kvality (šifrování, uchovávání záznamů, zákon o přístupnosti) a zkontrolujte, že každá je psaným, měřitelným požadavkem předaným návrhu, ne předpokladem, protože dodatečné doplnění atributu kvality po přijetí je místo, kde tiše umírají rozpočty a harmonogramy.

5. **Jaká míra formálnosti je správná pro každý systém, který vlastníme, a volíme ji podle rizika, nebo podle zvyku?** Jedna velká organizace obvykle provozuje spektrum systémů, od jednorázového interního nástroje po regulovanou platformu s ohledem na život nebo bezpečnost, a aplikace jedné ceremonie na všechny buď pohřbí málo rizikovou práci v papírování, nebo nechá vysoce rizikovou práci podspecifikovanou. Napětí je mezi auditovatelností a pevným základem přijetí formální předběžné specifikace a rychlou zpětnou vazbou a menším plýtváním vyvíjejícího se backlogu a poctivou odpovědí je pro většinu podniků záměrná směs: formalizovat a dohledávat stabilní, vysoce zajištěné povinnosti, zatímco chování produktu se rozpracovává iterativně. Přineste krátký soupis svých systémů seřazených podle důsledku selhání, regulační expozice a rychlosti změn a u každého pojmenujte formálnost, kterou skutečně používáte, versus formálnost, kterou riziko zasluhuje. U státního programu ukotveného k výzvě a standardu jako IEEE 29148 je formálnost částečně diktována smlouvou, takže diskuse se týká toho, kde můžete navrstvit agilní rozpracování, aniž byste porušili dohledatelnost, na které audit závisí.

6. **Dá se každý požadavek v našem nejrizikovějším systému ověřit a nese každý kritéria přijetí napsaná v okamžiku, kdy byl požadavek napsán?** Požadavek, který nelze ověřit, není požadavek, je to přání, a kluzká slova jako „rychlý“, „bezpečný“ nebo „uživatelsky přívětivý“ projdou revizí právě proto, že je nikdo nemůže neuspět. U velkého týmu to záleží dvakrát: neověřitelné požadavky vyrábějí spory o rozsah při přijetí a znemožňují říct, kdy je funkce skutečně hotová. Konkurující úvaha je rychlost, protože připojení měřitelného kritéria a metody ověření ke každému požadavku je předem pomalejší než psaní prózy, ale je to nejlevnější obrana proti nejdražšímu pozdnímu přepracování. Přineste vzorek nedávných požadavků a otestujte každý jednoduchou laťkou: je atomický, je měřitelný a jmenuje, jak se zkontroluje. V regulovaných a státních kontextech rozšiřte test na důkazy: požadavek bez dohledaných, procházejících důkazů přijetí se nepovažuje za dodaný, ať software vypadá, že dělá cokoli, takže kritéria přijetí jsou zárodkem záznamu o souladu, který budete nakonec muset vytvořit.

## Pohled podle sektoru

**Startup.** S malým týmem a krátkou rezervou držte požadavky tak lehké, jak to jde: uživatelské příběhy s kritérii přijetí v jednom sdíleném backlogu, ne specifikační dokument. Disciplína, která se vyplatí i zde, je mluvit se skutečnými uživateli před stavbou a zaznamenat zdroj a zdůvodnění každého příběhu, takže týden, který byste promarnili stavbou špatné funkce, je týden, který ušetříte. Formální dohledatelnost přeskočte, ale nikdy nepřeskakujte rozhovor, který vám řekne, jaká je skutečná potřeba.

**Malá firma.** Pravděpodobně nemáte obchodního analytika ani specialistu na požadavky, takže práce připadá tomu, kdo je nejblíž zákazníkovi, a otázka koupit versus vytvořit dominuje. Rámujte požadavky jako krátký, prioritizovaný seznam výsledků, které potřebujete, a použijte jej k hodnocení hotových nástrojů místo specifikace zakázkové stavby. Buďte přísní v oddělování podkladové potřeby od seznamu funkcí dodavatele, protože požadavek zapsaný jako „potřebujeme produkt X“ tiše vylučuje levnější možnosti, které by skutečnou potřebu splnily.

**Podnik.** Měřítko mění požadavky ve smlouvu, která mnoha týmům umožňuje postavit jeden soudržný systém, takže prioritou je standardní proces uplatňovaný konzistentně: definované kategorie, obousměrná dohledatelnost od potřeby k testu, jediný autoritativní zdroj a řízená změna se základními verzemi. Oddělte výslovně obchodní, uživatelské a systémové požadavky a předejte nefunkční požadavky architektuře jako řídicí faktory, aby se rozsah a povinnosti kvality nerozptýlily napříč týmy. Kombinujte formální specifikaci pro stabilní, vysoce zajištěné povinnosti s agilním rozpracováním chování produktu a rovnováhu řiďte podle rizika, ne podle preference jednoho týmu.

**Státní správa.** Pravidla zadávání zakázek často budují celou smlouvu kolem specifikace požadavků, často strukturované podle standardu jako IEEE 29148, takže přesnost a úplnost jsou smluvní, ne volitelné. Udržujte matici dohledatelnosti požadavků, která spojuje každý požadavek s návrhem, testovacími případy a důkazy přijetí, protože platba dodavatele, audit i oprávnění k provozu závisejí na prokázaném pokrytí. Transparentnost a veřejná odpovědnost zvyšují laťku dál: nařízené povinnosti přístupnosti, soukromí a uchovávání záznamů se musí každá objevit jako výslovný, ověřitelný požadavek a požadavek bez dohledaných, procházejících důkazů prostě není dodán.

## Příklady

**Startup.** Čtyřčlenný startup budující plánovací aplikaci zachycuje požadavky jako uživatelské příběhy s kritérii přijetí ve sdíleném backlogu, ne ve formální specifikaci. Před psaním funkce synchronizace kalendáře tráví zakladatel odpoledne rozhovory s pěti potenciálními zákazníky a zjistí, že skutečnou potřebou je vyhnout se dvojím rezervacím napříč dvěma nástroji, ne synchronizace, kterou předpokládali. Ten jediný rozhovor přerámuje příběh a ušetří týden stavby špatné věci. I v tomto měřítku zapisují zdroj a zdůvodnění každého příběhu, takže když se priority posunou, mohou rozsah zrušit nebo přepracovat, aniž by znovu vedli spor, proč existoval.

**Podnik.** Nadnárodní banka nahrazuje svou platformu pro zpracování úvěrů. Tým požadavků odděluje obchodní požadavky (zkrátit dobu schválení, splnit regulaci úvěrů), uživatelské požadavky (úvěroví pracovníci potřebují porovnat nabídky v jednom pohledu) a systémové požadavky (platforma se musí integrovat se třemi jádrovými systémy). Nefunkční požadavky (odezva pod sekundu u běžných dotazů, dostupnost 99,95 %, šifrování osobních údajů) jsou zachyceny výslovně a předány architektuře (kapitola 3.1) jako řídicí faktory. Každý požadavek je dohledán přes backlog k automatizovaným akceptačním testům. Když se tedy regulátor zeptá, jak se vynucuje konkrétní pravidlo úvěrování, tým prostě sleduje stopu od pravidla k testu, který je ověřuje.

**Státní správa.** Národní agentura pořizuje systém pro určování nároku na dávky formální výzvou. Smlouva je ukotvena ke specifikaci požadavků strukturované podle IEEE 29148, pokrývající funkční pravidla nároku, nařízenou shodu s přístupností, omezení soukromí a uchovávání záznamů a bezpečnostní kontroly. Matice dohledatelnosti požadavků spojuje každý požadavek s prvky návrhu, testovacími případy a důkazy přijetí. Platby dodavatele i oprávnění k provozu (formální schválení k provozu systému v produkci) závisejí na prokázaném pokrytí. Požadavek bez dohledaných, procházejících důkazů přijetí se prostě nepovažuje za dodaný, ať software vypadá, že dělá cokoli.

## Obchodní zdůvodnění: motivace, ROI a TCO

Ekonomický argument pro inženýrství požadavků stojí na ceně pozdní opravy vad. Průmyslové studie soustavně zjišťují, že vady požadavků patří mezi nejčastější a nejdražší příčiny selhání projektů a že cena opravy vady stoupá o řády od fáze požadavků po produkci. Peníze vynaložené na vyjasnění a validaci požadavků jsou tedy ve skutečnosti pákou: skromná investice předem vás ušetří před stavbou, testováním a provozem špatné věci.

Celkové náklady vlastnictví požadavků zahrnují průběžné úsilí o zjišťování, specifikaci, nástroje a správu změn po celý život systému; není to jednorázový náklad. Proti nim stojí cena špatných požadavků: přepracování, spory o rozsah, překročení harmonogramu, neúspěšné přijetí, smluvní pokuty a v regulovaných prostředích pokuty nebo ztráta oprávnění. Pro vedení rámujte zralost požadavků jako snížení rizika a předvídatelnost. Sledujte volatilitu požadavků, původ vad a podíl dodané práce dohledatelné k validované potřebě a propojte je s předpovídáním v řízení projektů (kapitola 10.6). Návratnost se neprojeví jako funkce. Projeví se jako selhání a přepracování, která se nikdy nestala.

## Antivzory a úskalí

- **Řešení maskovaná jako požadavky:** specifikace zvolené technologie nebo rozložení obrazovky místo podkladové potřeby, vylučující lepší možnosti.
- **Nejednoznačný jazyk:** „rychlý“, „bezpečný“, „intuitivní“ bez měřitelného kritéria, činící požadavek neověřitelným.
- **[Pozlacování](https://en.wikipedia.org/wiki/Gold_plating_(software_engineering)):** zachycování požadavků, které žádná zainteresovaná strana skutečně nepotřebuje, nafukující rozsah a náklady.
- **Chybějící nefunkční požadavky:** objevování povinností výkonu, bezpečnosti nebo přístupnosti až po zafixování architektury.
- **Rozrůstání požadavků:** pravda rozptýlená v e-mailech, tiketech a prezentacích bez autoritativního zdroje.
- **Zmrazená nebo neřízená změna:** buď odmítání všech změn, nebo přijímání každé změny bez posouzení dopadu.
- **Žádná dohledatelnost:** neschopnost odpovědět, co změna ovlivní nebo proč funkce existuje, fatální v auditovaných systémech.
- **Paralýza analýzou:** nekonečná specifikace, která zdržuje učení z funkčního softwaru.
- **Ignorované zainteresované strany:** operátoři, auditoři a dotčené osoby mimo uživatele vynechaní až do přijetí.

## Model zralosti

- **Úroveň 1, Zahájení.** Požadavky jsou implicitní nebo ústní, zachycené nekonzistentně a reaktivně. Spory o rozsah a přepracování jsou běžné; není dohledatelnost, kritéria přijetí ani definovaný proces.
- **Úroveň 2, Rozvoj.** Některé týmy požadavky zapisují a sledují po projektech, se základní prioritizací a ad hoc zpracováním změn. Postupy existují, ale liší se tým od týmu a osoba od osoby, takže kategorie, formálnost a kvalita jsou napříč organizací nekonzistentní.
- **Úroveň 3, Standardizace.** Standardní proces požadavků je zdokumentován a vynucován v celé organizaci: definované kategorie, postupy zjišťování a validace, kritéria přijetí připojená při psaní, jediný autoritativní zdroj a obousměrná dohledatelnost od potřeby k testu, konzistentně přizpůsobená agilnímu nebo plánem řízenému kontextu.
- **Úroveň 4, Řízení.** Proces se měří a řídí daty. Volatilita požadavků, původ vad, pokrytí dohledatelností a podíl dodané práce dohledatelné k validované potřebě se sledují proti základním hodnotám; dohledatelnost se rozšiřuje na důkazy přijetí a soulad; a metriky požadavků živí předpovídání projektů (kapitola 10.6), takže rozhodnutí o změně a kvalitě stojí na důkazech, ne na názoru.
- **Úroveň 5, Orchestrace.** Praxe požadavků se průběžně zlepšuje a integruje napříč organizací. Formálnost se adaptivně ladí podle rizika a výsledku, nástroje zjišťování a dohledatelnosti se propojují se zjišťováním, architekturou a dodávkami a organizace využívá vlastní historii měření k předcházení opakujícím se vadám požadavků dříve, než dosáhnou kódu.

## Náměty k diskusi

- Jak odlišíte skutečný požadavek od předčasného řešení, když ho vyšší zainteresovaná strana vysloví jako řešení?
- Jaká míra formálnosti požadavků je správná pro váš nejrizikovější systém versus ten nejméně rizikový a kdo rozhoduje?
- Jak udržíte obousměrnou dohledatelnost aktuální v rychle se pohybujícím agilním backlogu, aniž by se stala byrokratickou režií?
- Které nefunkční požadavky se ve vaší organizaci nejčastěji objevují příliš pozdě a proč?
- Co v regulovaném programu tvoří dostatečný důkaz přijetí, že byl požadavek splněn?
- Jak by nástroje zjišťování a specifikace podporované AI měly změnit vaši praxi požadavků a jaká nová rizika zavádějí?

## Hlavní poznatky

- Požadavky vyjadřují potřeby a omezení, ne řešení; musí být nezbytné, jednoznačné, ověřitelné a dohledatelné.
- Oddělte funkční požadavky, nefunkční požadavky a omezení a úrovně obchodní, uživatelské a systémové.
- Zjišťujte od skutečných zainteresovaných stran, analyzujte a prioritizujte, specifikujte s odpovídající formálností, validujte před stavbou a řiďte změnu.
- Obousměrná dohledatelnost od potřeby k důkazu přijetí je páteří odpovědnosti, zejména v regulovaných prostředích.
- Agilní a plánem řízené kontexty sdílejí stejné činnosti; liší se načasováním, formálností a artefakty, proto volte podle rizika.
- Cena špatných požadavků se platí pozdě a násobí se; investice předem je pákou proti přepracování a neúspěšnému přijetí.

## Reference a další četba

- IEEE and ISO/IEC, *Guide to the Software Engineering Body of Knowledge (SWEBOK)*, Software Requirements knowledge area
- Karl Wiegers and Joy Beatty, *Software Requirements*
- ISO/IEC/IEEE 29148, *Systems and software engineering: Life cycle processes: Requirements engineering*
- Suzanne Robertson and James Robertson, *Mastering the Requirements Process*
- Dean Leffingwell, *Agile Software Requirements*
- Mike Cohn, *User Stories Applied*
- Ian Sommerville, *Software Engineering* (requirements engineering chapters)
