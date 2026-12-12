# 5.8 Výzkum návrhu a testování použitelnosti

## Přehled a motivace

[Uživatelský výzkum](https://en.wikipedia.org/wiki/User_research) je disciplína poznávání lidí, pro které stavíte: jejich cílů, kontextů, úkolů a překážek, o které zakopávají. Jeho jádrovou hodnotou je snížení rizika. Nejdražší chybou v softwaru není bug ani zmeškaný termín; je to dobře postavená špatná věc a pak po spuštění zjištění, že ji nikdo nepotřeboval nebo ji nikdo neuměl použít. Výzkum toto riziko levně odkupuje, dřív než nalijete inženýrskou práci do směru, který se ukáže jako špatný. Kapitola 5.1 klade základy UX; tato jde do hloubky ke dvěma motorům, které tyto základy udržují poctivé: ke generativnímu výzkumu, který řekne, co stavět, a k hodnoticímu, který řekne, zda to, co jste postavili, skutečně funguje.

U velkých týmů se sázky násobí. Když do jednoho produktu dodává mnoho squadů, každý sprint sází na uživatele a bez sdíleného výzkumného zvyku jsou ty sázky jen názory převlečené za jistotu. Malý, stálý proud důkazů dává všem stejnou realitu, z níž se dá argumentovat, takže debaty končí slovy „pojďme se podívat na pár uživatelů“, ne tím, kdo má nejvíc let praxe nebo nejhlasitější hlas. Výzkum také cestuje: jedna dobře provedená studie může opravit předpoklady tuctu týmů naráz, pokud ji dobře zachytíte a nasdílíte.

Podnik a stát laťku znovu zvyšují. Podnikový software mívá vázané uživatele, kteří nemohou odejít, takže za nepoužitelné nástroje se platí chybami, školením a ztracenými hodinami, ne odchodem, který by bylo vidět na dashboardu. Státní služby dosahují na celou veřejnost, včetně lidí v krizi, na starých telefonech, s nízkou digitální jistotou nebo bez jiné možnosti. Mnoho národních standardů digitálních služeb právě proto dnes uživatelský výzkum nařizuje, protože formulář, který nikdo nedokončí, odpírá lidem dávky, na něž mají nárok. Výzkum tu není příjemnost. Je to způsob, jak držet veřejný slib.

## Klíčové zásady

- Výzkum snižuje riziko postavení špatné věci; nejlevnější je před stavbou, ne po ní.
- Generativní výzkum hledá správný problém; hodnoticí ověřuje řešení. Potřebujete oba.
- Pozorujte, co lidé dělají, ne jen co říkají; deklarovaná preference a skutečné chování se rozcházejí.
- Kvalitativní metody vysvětlují proč; kvantitativní měří, kolik. Spárujte je.
- Malé a průběžné poráží vzácné a těžkopádné. Pár uživatelů týdně naučí víc než jedna velká studie ročně.
- Zjištění jsou jen tak reprezentativní, jak reprezentativní jsou účastníci, proto nabírejte záměrně, včetně uživatelů s postižením a těžko dosažitelných.
- Poznatek, který žije na slidech jednoho týmu, je ztracen. Výzkum zachycujte, aby ho mohla znovu použít celá organizace.
- Zkreslení se vplíží sugestivními otázkami a toužebnou syntézou; navrhujte proti němu záměrně.

## Doporučení

### Oddělte generativní výzkum od hodnoticího

Buďte jasní v tom, na kterou otázku se ptáte, protože metody se liší. Generativní (objevovací) výzkum je otevřený a prozkoumává prostor problému, než máte řešení: Čeho se lidé skutečně snaží dosáhnout? Kde současný zážitek bolí? Co obcházejí? Hodnoticí výzkum testuje konkrétní návrh proti úkolu: Dokážou ho lidé dokončit a kde klopýtají? Záměna obou plýtvá oběma. Provozovat přísně scénované sezení [testování použitelnosti](https://en.wikipedia.org/wiki/Usability_testing), když ještě problému nerozumíte, vám dá vypulírované odpovědi na špatnou otázku, zatímco nestrukturované povídání, když potřebujete ověřit nákupní tok, vás nechá hádat. Nejprve pojmenujte výzkumnou otázku, pak vyberte metodu a generativní zjištění napájejte do objevování produktu (kapitola 10.14), kde se skutečně utváří roadmapa.

### Metodu slaďte s otázkou

Univerzální metoda neexistuje, jen vhodné volby. Rozhovory s uživateli vyplaví motivace, mentální modely a historii a jsou vaším tahounem objevování. [Kontextový průzkum](https://en.wikipedia.org/wiki/Contextual_inquiry), kdy pozorujete lidi při skutečné práci v jejich prostředí, odhalí obcházky a vyrušení, které v zasedačce nikdo nezmíní. Dotazníky měří postoje a četnosti ve velké populaci, ale neumějí vysvětlit jejich důvody a nedbalý návrh otázek krutě trestají. [Card sorting](https://en.wikipedia.org/wiki/Card_sorting) a tree testing odvozují a ověřují informační architekturu z mentálních modelů uživatelů: card sorting žádá lidi, aby pojmy seskupili a pojmenovali, tree testing ověřuje, zda v navržené struktuře věci najdou. Deníkové studie zachycují chování odvíjející se během dnů či týdnů, například zaškolení nebo vytváření návyků, které žádné jediné sezení neuvidí. Jednoduché pravidlo: rozhovory a kontextový průzkum k porozumění lidem, card sorting a tree testing ke struktuře informací, dotazníky a deníkové studie k pohledu přes čas a měřítko a testování použitelnosti ke kontrole návrhu.

### Testujte použitelnost brzy, často a v malém

Testování použitelnosti je hodnoticí metodou s největší pákou a začít s ním můžete s papírovými skicami dávno před kódem. Známé pravidlo praví, že zhruba pět uživatelů na kolo odhalí většinu závažných, zjevných problémů použitelnosti, takže je lepší provést tři kola po pěti, jak se návrh vyvíjí, než jednu velkou studii s patnácti na konci. Ale rozumějte jeho limitům. Pět uživatelů stačí jen na jedinou homogenní skupinu odhalující velké problémy; neměří míry úspěšnosti, nepokrývá odlišné segmenty uživatelů (každá smysluplně odlišná skupina potřebuje vlastní hrstku) a nezachytí vzácné, ale závažné problémy. Moderované testování volte, když chcete sondovat uvažování, za pochodu se přizpůsobovat a řešit složité či citlivé úkoly, a nemoderované, když chcete u přímočarých toků rychlost, objem, geografický dosah a nižší náklady. Vyzrálé týmy obvykle provozují obojí: moderované k porozumění, nemoderované k potvrzení ve velkém.

### Pište úkoly a otázky, které nevedou svědka

Studie je jen tak důvěryhodná jako její protokol a nejrychlejší cesta ke zkáze je naznačit odpověď, v kterou doufáte. Dávejte účastníkům realistické cíle, ne instrukce: řekněte „právě jste se přestěhovali a potřebujete aktualizovat adresu“, ne „klikněte na tlačítko Upravit profil a změňte adresu“. Ptejte se na minulé chování místo budoucích záměrů, protože „použili byste to?“ spolehlivě plodí zdvořilé lži, kdežto „řekněte mi o poslední chvíli, kdy jste to dělali“ plodí fakta. Vyhýbejte se otázkám, které předpokládají svůj závěr, a hlídejte [konfirmační zkreslení](https://en.wikipedia.org/wiki/Confirmation_bias), lidský sklon všímat si a pamatovat si důkazy podporující to, čemu už věříte. Výzkumník, který návrh napsal, by neměl účastníky potichu koučovat k úspěchu a přihlížející tým by měl zaznamenat, co se stalo, než se pustí do sporu o význam. Když oddělíte návrh a sdělení úkolů od návrhu produktu (kapitola 5.4), dostanete čistší signál.

### Nabírejte účastníky, kteří skutečně reprezentují uživatele

Zjištění zdědí zkreslení vašeho náboru. Testujete-li jen se sebejistými, připojenými, technicky zběhlými dobrovolníky, dodáte něco, co krásně funguje pro lidi, kteří pomoc sotva potřebovali, a selže lidem, kteří ji potřebovali nejvíc. Definujte segmenty a pak proti nim nabírejte záměrně, včetně uživatelů s postižením spoléhajících na asistivní technologie (kapitola 5.3) a těžko dosažitelných skupin, jako jsou lidé v krizi, s nízkou digitální jistotou, starší uživatelé a ti s pomalým připojením či starými zařízeními. Oslovit tyto účastníky stojí víc úsilí a často partnerství s komunitními organizacemi, vhodné pobídky a pružnou logistiku, ale vynechání neznamená, že uživatelé zmizí; jen se objev přesune do produkce, kde je mnohem dražší a mnohem škodlivější. Pečlivě prověřujte, abyste dostali skutečné členy segmentu, ne profesionální testery, kteří hrají pobídky.

### Zjištění syntetizujte do rozhodnutí, ne jen do zpráv

Surová pozorování nejsou poznatek. Prací syntézy je proměnit hromadu poznámek ze sezení v malý počet rozhodnutí, podle nichž může tým jednat. Afinitní mapování, shlukování jednotlivých pozorování do témat (praxe za [afinitním diagramem](https://en.wikipedia.org/wiki/Affinity_diagram)), je standardní krok k zviditelnění vzorů napříč sezeními. U studií s mnoha rozhovory vás lehká [tematická analýza](https://en.wikipedia.org/wiki/Thematic_analysis) drží poctivé v tom, která témata data skutečně podporují. Trvalé vzory začleňte do sdílených modelů z kapitoly 5.1, person založených na důkazech a map cesty, aby se poznatek skládal místo vypařoval. Test dobré syntézy je prostý: změnilo se rozhodnutí? Studie, která vyrobí krásnou prezentaci a žádnou změněnou položku roadmapy, byla divadlo. Každou studii ukončete krátkým seřazeným seznamem zjištění a doporučenou akcí ke každému.

### Kvalitativní výzkum triangulujte s analytikou a experimentováním

Kvalitativní výzkum a kvantitativní data odpovídají na různé poloviny téže otázky a každé kryje slepé místo druhého. Výzkum vysvětluje, proč se uživatelé chovají tak, jak se chovají, ale vidí jen hrstku lidí v místnosti; analytika a experimentování (kapitola 7.4) vidí celou populaci, ale neumějí vysvětlit motivaci ani zachytit problémy lidí, kteří se uživateli nikdy nestali. Používejte je jako smyčku: analytika ukáže propad, výzkum ho vysvětlí, přepracování ho řeší a experiment změří, zda oprava pohnula číslem. Když se kvalitativní a kvantitativní signál neshodnou, berte rozpor jako stopu, ne nepříjemnost, protože obvykle jeden z nich měří něco, o čem jste nevěděli, že to měříte. Ani jeden zdroj není nadřízený druhému; rozhodnutí vzejde ze společného čtení.

### Vybudujte výzkumné operace, aby se výzkum škáloval

Jakmile výzkum dělá víc než pár týmů, hrdlem přestane být metoda a stane se logistika: nábor, plánování, souhlas, odměny, ukládání poznámek a najít studii z minulého čtvrtletí dřív, než ji někdo zopakuje. Výzkumné operace (ResearchOps) jsou praxí, jak tento stroj udělat spolehlivým. Investujte do prohledatelného úložiště poznatků, aby zjištění byla otagovaná, dohledatelná a znovu použitelná napříč týmy; do systému správy účastníků, který respektuje souhlas, soukromí a to, jak často lidi kontaktujete; a do pravidelného rytmu výzkumu, aby studie byly stálým zvykem, ne honičkou. Demokratizace výzkumu, kdy některé studie provádějí nevýzkumníci, stojí za to, ale jen se zábradlím: šablonami, školením a revizí, aby se škáloval objem učení bez škálování objemu špatných protokolů a zkreslených závěrů.

## Kompromisy: výhody a nevýhody

| Metoda | Nejlepší na | Výhody | Nevýhody |
| --- | --- | --- | --- |
| Rozhovory s uživateli | Objevování, motivace | Hluboké proč, pružné, levný začátek | Malé N, náchylné ke zkreslení tazatele |
| Kontextový průzkum | Skutečné chování | Odhalí obcházky a kontext | Časově náročný, těžko naplánovat |
| Dotazníky | Postoje ve velkém | Velké N, kvantifikovatelné | Nevysvětlí proč, snadno se napíší špatně |
| Card sorting a tree testing | Informační architektura | Staví strukturu na mentálních modelech | Úzký záběr, potřebuje pečlivou analýzu |
| Deníkové studie | Chování v čase | Zachytí dlouhodobé vzory | Vysoké odpadání, námaha účastníka |
| Moderované testování použitelnosti | Porozumění návrhu | Sondující, přizpůsobivé, bohaté | Pomalejší, dražší, náročné na plánování |
| Nemoderované testování použitelnosti | Potvrzení ve velkém | Rychlé, levné, geograficky široké | Žádné doplňující otázky, mělké u složitých úkolů |

Ústřední napětí je hloubka versus měřítko a řeší se spíše řazením než volbou. Hluboké, kvalitativní metody s malým N používejte k porozumění a tvorbě hypotéz, pak široké kvantitativní k jejich změření a potvrzení. Druhé napětí je rychlost versus důslednost: průběžný lehký výzkum drží tým v týdenním učení, ale stejná rychlost, která ho dělá cenným, usnadňuje šetřit na náboru a protokolu. Vyřešte to sladěním důslednosti s vratností. Skutečnou metodologickou péči věnujte rozhodnutím, která je drahé vrátit (jádrové toky, informační architektura, sázky na platformu), a rychle a volně se pohybujte u detailů, které můžete příští sprint změnit.

## Otázky k diskusi s týmem

1. **Když sázíme na produkt, jaký je nejmenší kus výzkumu, který by nás přiměl změnit názor, a jsme ochotni ho provést, než se zavážeme?** Týmy výzkum v zásadě milují a pod tlakem termínů ho vynechávají, takže skutečnou otázkou je, zda důkazy mají nad roadmapou vůbec nějakou moc. Rozhodněte předem, co by se počítalo jako vyvracející důkaz, protože studie, kterou budete ignorovat bez ohledu na výsledek, je plýtváním času všech a formou divadla. Nejvíc na tom záleží u rozhodnutí drahých k vrácení, kde je týden objevování drobností proti měsícům stavby špatné věci. Přineste současné rozhodnutí a nahlas jmenujte zjištění, které by vás přimělo změnit kurz. Kdyby ho žádné zjištění změnit nemohlo, neděláte výzkum, sbíráte ujištění a měli byste se buď poctivě zavázat, nebo rozhodnutí znovu otevřít.

2. **Vypadají lidé, s nimiž testujeme, skutečně jako lidé používající produkt, zejména ti, kteří bojují nejvíc?** Je pohodlné nabírat sebejisté, připojené, dostupné dobrovolníky a to pohodlí dává lichotivý a falešný obraz, jak použitelný produkt skutečně je. Uživatele, kteří software potřebují nejvíc, lidi s postižením, v krizi, s nízkou digitální jistotou, je obvykle nejtěžší nabrat, takže potichu vypadnou ze vzorku, pokud o ně nebojujete. Vytáhněte demografii účastníků z posledních tří studií a položte ji vedle skutečné uživatelské základny nebo povinností veřejné služby. Vychyluje-li se k snadno dosažitelným, je vaše jistota neopodstatněná a měli byste napravit náborovou pipeline, spojit se s komunitními organizacemi a upravit pobídky, než uvěříte dalšímu kolu zjištění.

3. **Kde žijí zjištění našeho výzkumu a dokázal by je za šest měsíců najít a znovu použít jiný tým?** Ve velké organizaci se táž otázka zkoumá znovu a znovu, protože nikdo nenašel odpověď, kterou první tým už zaplatil, což je čisté plýtvání převlečené za pečlivost. Rozhodněte, kdo vlastní úložiště poznatků, jak se studie tagují a shrnují a jaký je minimální životaschopný zápis, aby zachycení zjištění bylo dost rychlé, že to lidé skutečně udělají. Zvažte, co se děje se souhlasem a soukromím účastníků, když se zjištění znovu používají a sdílejí, protože opětovné použití bez péče je problém souladu a důvěry. Přineste nedávné rozhodnutí a pokuste se vystopovat důkazy za ním. Nenajdete-li studii za pár minut, vypařuje se váš výzkum rychleji, než ho vyrábíte.

4. **Když citujeme pravidlo „zhruba pěti uživatelů“, kolik odlišných segmentů tento produkt skutečně obsluhuje a testujeme skutečný vzorek každého?** Heuristika pěti uživatelů se stává pastí, když má produkt několik smysluplně odlišných skupin uživatelů, protože pět účastníků z jedné skupiny neřekne nic o ostatních, přitom se číslo cituje, jako by jedno kolo věc vyřešilo za všechny. U velkého týmu dodávajícího do sdíleného produktu se segmenty rychle násobí: různé role, regiony, zařízení, potřeby přístupnosti a úrovně zkušenosti a každá smysluplně odlišná skupina potřebuje vlastní hrstku. Soupeřícím tlakem jsou náklady a harmonogram, protože testovat každý segment v každém kole je drahé, proto rozhodněte, které segmenty nesou největší riziko, pokryjte je v každém kole a ostatní střídejte. Přineste skutečnou mapu segmentů a počty účastníků na segment z nedávných kol a upřímně řekněte, které skupiny jste nikdy nepozorovali. V podnikovém a státním prostředí, kde vázaní uživatelé a povinnosti veřejné služby znamenají, že zanedbaný segment prostě nemůže odejít, je netestovaný segment populací, které potichu selháváte, a tato mezera patří do plánu jako výslovné pokrytí, ne jako zprůměrovaná statistika.

5. **Kdo tu smí provádět studii a co zabrání netrénovanému nadšenci vyrábět sebevědomé nesmysly ve velkém?** Demokratizace výzkumu umožňuje více týmům učit se rychleji, ale bez šablon, školení a revize také škáluje zkreslené protokoly, sugestivní otázky a toužebnou syntézu, takže objem učení a objem špatných závěrů rostou spolu. Napětí je mezi propustností a důvěrou: veďte vše přes pár výzkumníků a stanou se hrdlem, otevřete brány bez zábradlí a zaplavíte organizaci zjištěními, podle nichž by nikdo neměl jednat. Rozhodněte, které typy studií je bezpečné delegovat, například rychlý nemoderovaný test úkolu, a které vyžadují zkušenou ruku, například citlivá témata, zranitelné účastníky nebo sázky na informační architekturu, a přineste šablony, krok revize a poctivý audit nedávných samoobslužných studií, abyste viděli, kolik by přežilo zkoumání. U velkého podniku nebo státního orgánu přidejte hledisko zakázek a soukromí: sdílené výzkumné nástroje se často kupují a samoobslužná platforma, která komukoli umožní kontaktovat účastníky bez evidence souhlasu, je incident souladu čekající na svou chvíli, takže zábradlí se týká stejně zákonného nakládání s daty jako kvality metody.

6. **Když nám analytika a rozhovory o téže funkci vypravují opačné příběhy, jak tým rozhoduje, čemu věřit?** Kvalitativní a kvantitativní signály odpovídají na různé poloviny jedné otázky a brát rozpor mezi nimi jako nepříjemnost k vyřešení podle služebního stáří zahazuje nejužitečnější stopu, kterou máte, protože obvykle jeden zdroj měří něco, o čem jste nevěděli, že to měříte. U velké organizace je rizikem kmenovost: datový tým věřící jen dashboardům a výzkumný tým věřící jen sezením, každý odmítá druhého místo společného čtení. Přineste skutečný nedávný rozpor, propad z analytiky položený vedle důvodů z výzkumu, a projděte smyčku, kde analytika ukáže kde, výzkum vysvětlí proč a experiment změří, zda oprava pohnula číslem. V podnikovém a státním kontextu, kde jediná metrika může řídit financování nebo veřejný závazek, předem jmenujte, kdo rozsuzuje, když se oba neshodnou, a který důkaz spor uzavře, aby rozhodnutí stálo na triangulovaném čtení, ne na tom, která funkce má v místnosti hlasitějšího zastánce.

## Pohled podle sektoru

**Startup.** S hrstkou lidí a bez rezervy na plýtvání berte výzkum jako nejlevnější pojištění, jaké můžete koupit, ne jako fázi. Zakladatel ať provede pět moderovaných sezení s papírovými prototypy, než napíše mnoho kódu, úkoly ať rámuje jako cíle, ne instrukce, a ať to, co uvidí, nápad zabije nebo přesměruje, dokud jsou to ještě skicy. Úložiště a panel vynechte; celý smysl je učit se dost rychle, abyste nepostavili špatnou věc.

**Malá firma.** Pravděpodobně nemáte vyhrazeného výzkumníka a rozpočet je napjatý, proto se opřete o levné nemoderované testovací nástroje a lehké rozhovory místo obsazené výzkumné funkce. Kupujete-li software pro testování použitelnosti, upřednostněte nástroje, které za vás řeší nábor a souhlas, protože ten stroj se ve vašem měřítku sotva vyplatí stavět sami. Testujte těch pár toků, které vám zákazníka vydělají nebo ztratí, a disciplinovaně pište úkoly, které nevedou svědka, protože špatný protokol plýtvá malým rozpočtem, který máte.

**Podnik.** Když mnoho squadů dodává do sdílených produktů, omezením je správa: prohledatelné úložiště poznatků, řízený panel účastníků s evidencí souhlasu a rytmus výzkumu, aby studie byly zvykem, ne honičkou. Výzkum demokratizujte v zábradlí šablon, školení a revize, aby se objem škáloval bez škálování špatných protokolů, a zajistěte, aby zjištění byla otagovaná a auditovatelná, aby dva squady nikdy neplatily dvakrát za tutéž odpověď. S daty účastníků zacházejte jako s regulovanými: uchovávání, souhlas i četnost kontaktu potřebují politiku.

**Státní správa.** Mnoho národních standardů digitálních služeb dělá uživatelský výzkum povinným a podrobeným hodnocení, proto ho berte jako bránu, kterou služba musí s důkazy projít. Pravidla zakázek utvářejí vaše nástroje a dodavatele náboru, transparentnost znamená dokumentovat, s kým jste testovali a co jste zjistili, a veřejná odpovědnost znamená nabírat nejhůře dosažitelné uživatele včetně uživatelů s asistovaným přístupem a s postižením, protože služba, která je vylučuje, lidem odpírá nároky. Veďte jasné záznamy o souhlasu a metodě, aby hodnotitel, auditor nebo veřejnost viděli, že výzkum byl skutečný.

## Příklady

**Startup.** Šestičlenný startup stavějící výdajový software pro nezávislé pracovníky byl přesvědčen, že hlavní funkcí bude automatické skenování účtenek, a postavil hrubou verzi. Než investovali dál, dva zakladatelé provedli pět moderovaných sezení testování použitelnosti se skutečnými nezávislými pracovníky s papírovými prototypy a úkoly formulovali jako cíle („zapiš kávu, za kterou jsi právě zaplatil“), ne instrukce. Čtyři z pěti skenování zcela ignorovali a částky psali ručně, protože jejich skutečnou úzkostí nebyla rychlost zadávání, ale to, zda výdaj přežije daňový audit. Tým produkt otočil kolem kategorizace připravené na audit a jasné papírové stopy, při iteracích provedl další dvě malá kola a stagnující bezplatný zkušební provoz proměnil v platící předplatitele, to vše za cenu týdne skic a rozhovorů.

**Podnik.** Globální logistická firma standardizující skladový software napříč závody zřídila trvalou funkci výzkumných operací, aby desítky produktových squadů držela poctivé. Postavila otagované úložiště poznatků, řízený panel skladníků, kteří souhlasili s pravidelnými sezeními, a čtrnáctidenní rytmus výzkumu. Když dva squady nezávisle navrhly přepracovat tentýž skenovací proces, hledání v úložišti vyplavilo kontextový průzkum z předchozího čtvrtletí, který ukázal, že většinu chyb skenování způsobují rukavice a podmínky chladírny, ne rozvržení obrazovky. To jediné znovu použité zjištění přesměrovalo oba squady k větším dotykovým cílům a interakcím přívětivým k rukavicím, zabránilo zdvojenému objevování a po dodání měřitelně snížilo chybná skenování.

**Státní správa.** Národní zdravotní služba přepracovávající rezervaci termínů brala uživatelský výzkum jako povinný podle standardu digitálních služeb, ne volitelný. Vedle moderovaného testování použitelnosti s demograficky širokým vzorkem tým provedl sezení s asistovaným přístupem s lidmi, kteří se běžně spoléhají na příbuzného nebo knihovníka, a prostřednictvím partnerství s charitami nabral účastníky s postižením používající čtečky obrazovky a přepínačový přístup (kapitola 5.3). Testování ukázalo, že klinický žargon v nadpisech sekcí vede starší a méně jisté uživatele k opuštění dřív, než narazili na skutečnou bariéru. Přeuspořádání obsahu kolem cílů pacientů ve srozumitelném jazyce a následné potvrzení zisku nemoderovanou studií ve velkém a porovnáním živé analytiky (kapitola 7.4) zvýšilo úspěšné samoobslužné rezervace a snížilo zátěž call centra, čímž zlepšilo náklady obsluhy i rovnost přístupu.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost výzkumu pochází ze tří pák. Zaprvé odvrácené plýtvání: zachytit špatný směr během týdne objevování místo po čtvrtletí inženýrské práce je největší a nejvíc podceňovaná úspora, právě protože zmařená stavba nikdy neproběhne, a tak se nikdy neobjeví v žádné zprávě. Zadruhé vyšší úspěšnost: více uživatelů dokončí cenné úkoly, což se ve spotřebitelských produktech projeví konverzí a v podnikových, kde jsou uživatelé vázaní, produktivitou a méně chybami. Zatřetí nižší náklady obsluhy: použitelné služby plodí méně kontaktů podpory, méně školení a méně navazujících chyb k opravě.

Celkové náklady vlastnictví musí vyvážit cenu provádění výzkumu proti ceně jeho vynechání. Náklady provádění jsou viditelné a skromné: výzkumníci, nábor a odměny, nástroje, úložiště a čas v harmonogramu. Náklady vynechání jsou větší, ale rozptýlené po jiných rozpočtech: opuštěné transakce, tikety podpory, dny školení, drahé pozdní přepracování, neúspěšná spuštění a ve veřejném sektoru vyloučení občanů s následnou právní a reputační expozicí. Protože se tyto náklady skrývají v podpoře, školení a provozu, ne v produktové linii, vedení je pravidelně podceňuje, a právě proto výzkum vypadá volitelný, dokud spuštění neselže.

Při přesvědčování navažte výzkum na čísla, která vedoucí už sledují: míry dokončení a konverze, náklad na transakci, objem podpory, dobu školení a míry chyb a předělávek. Proveďte malé instrumentované porovnání před a po na skutečném toku, ukažte posun a extrapolujte na portfolio. Výzkum rámujte jako snížení rizika u nevratných rozhodnutí, jazykem, který rezonuje s lidmi od financí a správy, kteří možná nikdy nečtou zprávu o použitelnosti, ale rozumějí sázce, která se může zvrtnout.

## Antivzory a úskalí

- **Výzkumné divadlo:** studie prováděné k ospravedlnění už přijatého rozhodnutí, nepohodlná zjištění se potichu ignorují.
- **Vedení svědka:** úkoly a otázky, které telegrafují žádoucí odpověď a plodí lichotivá data bez významu.
- **Syntéza s konfirmačním zkreslením:** slyší se jen pozorování, která se hodí do plánu, ostatní se zahodí.
- **Klam pěti uživatelů:** brát „zhruba pět uživatelů“ jako univerzální zákon bez toho, že předpokládá jeden segment a nachází jen závažné problémy, ne míry úspěšnosti.
- **Nábor z pohodlnosti:** testovat, koho je snadné oslovit, takže ze vzorku zmizí uživatelé s postižením a těžko dosažitelní.
- **Důvěra v deklarované preference:** věřit „ano, to bych používal“ místo pozorování, co lidé skutečně dělají.
- **Hřbitovy poznatků:** zjištění pohřbená na slidech jednoho týmu, takže se táž otázka zkoumá znovu a znovu.
- **Demokratizace bez zábradlí:** nechat kohokoli provádět studie bez šablon a revize, což škáluje zkreslené protokoly a vratké závěry.
- **Kvalitativně-kvantitativní kmenovost:** vybrat oblíbený datový zdroj a druhý odmítnout místo triangulace.

## Model zralosti

- **Úroveň 1, zahájení:** Výzkum je ad hoc nebo chybí a rozhodnutí stojí na názorech a služebním stáří. Testování použitelnosti, pokud proběhne, je reaktivní jednorázovka před spuštěním s tím, kdo je po ruce, a zjištění zřídka něco změní.
- **Úroveň 2, rozvoj:** Některé týmy provádějí testy použitelnosti a občasné rozhovory, ale nábor je z pohodlnosti, protokoly neformální a poznatky žijí na rozptýlených slidech. Praxe se mezi squady široce liší a výzkum je fáze, která se pod tlakem termínů škrtá.
- **Úroveň 3, standardizace:** Generativní i hodnoticí výzkum jsou zdokumentované a provozované průběžně napříč týmy a sdíleným procesem napájejí prioritizaci. Nábor cílí na skutečné segmenty včetně uživatelů s postižením a těžko dosažitelných, existuje prohledatelné úložiště poznatků, syntéza dává seřazená rozhodnutí a výzkumné operace řídí rytmus, šablony a účastníky v celé organizaci.
- **Úroveň 4, řízení:** Výzkumný program se měří proti základním hodnotám. Týmy sledují pokrytí segmentů uživatelů, úspěšnost a míry dokončení úkolů, dobu od poznatku k dodané změně a navazující dopad na objem podpory, dobu školení a míry chyb a předělávek a stanovují prahy, které spustí akci, když metrika sklouzne. Sleduje se opětovné použití úložiště a kvalita studií, takže vedoucí vidí návratnost výzkumu, místo aby ji předpokládali.
- **Úroveň 5, orchestrace:** Výzkum je nepřetržitá triangulovaná smyčka s analytikou a experimentováním, uzavírající se od poznatku přes dodanou změnu ke změřenému účinku, integrovaná se strategií produktu a plánováním rizik napříč organizací. Demokratizovaný výzkum běží bezpečně v zábradlí, zjištění se skládají a přizpůsobují, jak se posouvá produkt a jeho uživatelé, a výzkum prokazatelně utváří strategii, ne jen obrazovky.

## Náměty k diskusi

1. Kolik objevování „stačí“, než se zavážete ke stavbě, a kdo má pravomoc říci, že jste se dozvěděli dost?
2. Když vám analytika a rozhovory o téže funkci vypravují opačné příběhy, jak má tým rozhodnout, podle čeho jednat?
3. Kudy vede hranice mezi zodpovědnou demokratizací výzkumu a netrénovaným nadšením vyrábějícím zkreslené studie ve velkém?
4. Jak měřit návratnost studie, jejíž hodnotou je chyba, kterou jste proto nikdy neudělali a nikdy na ni nemůžete ukázat?
5. Jak eticky zkoumat s lidmi v krizi nebo zranitelných okolnostech, aniž byste jim přidali zátěž?
6. Měl by povinný uživatelský výzkum, jako ve státních standardech služeb, být bránou, která může zablokovat spuštění, a kdo ji vynucuje?

## Hlavní poznatky

- Výzkum existuje, aby snížil riziko postavení špatné věci, a nejlevnější je před stavbou.
- Oddělte generativní výzkum (najít správný problém) od hodnoticího (ověřit řešení); metodu vybírejte z otázky.
- „Zhruba pět uživatelů“ najde většinu závažných problémů v jednom segmentu na kolo, ale neměří úspěšnost ani nepokrývá odlišné skupiny.
- Úkoly pište jako realistické cíle, ptejte se na minulé chování a navrhujte proti sugestivním otázkám a konfirmačnímu zkreslení.
- Nabírejte účastníky, kteří skutečně reprezentují uživatele, včetně lidí s postižením a těžko dosažitelných, jinak jsou zjištění potichu falešná.
- Syntetizujte do seřazených rozhodnutí, ne slidů; testem je, zda se rozhodnutí skutečně změnilo.
- Kvalitativní výzkum triangulujte s analytikou a experimentováním a zjištění zachycujte ve sdíleném úložišti, aby se učení skládalo.

## Reference a další četba

- Erika Hall, *Just Enough Research*
- Steve Krug, *Rocket Surgery Made Easy*
- Jakob Nielsen, *Usability Engineering*
- Mike Kuniavsky, *Observing the User Experience*
- Steve Portigal, *Interviewing Users*
- Tomer Sharon, *Validating Product Ideas: Through Lean User Research*
- Hugh Beyer and Karen Holtzblatt, *Contextual Design*
- Donna Spencer, *Card Sorting: Designing Usable Categories*
- Kathy Baxter, Catherine Courage, and Kelly Caine, *Understanding Your Users*
- Kate Towsey, *Research That Scales: The Research Operations Handbook*
- Nielsen Norman Group, articles on usability testing, sample size, and research methods
- UK Government Digital Service, *Service Manual*: user research guidance
