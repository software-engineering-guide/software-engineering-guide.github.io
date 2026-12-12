# 3.7 Údržba softwaru

## Přehled a motivace

Většina softwaru tráví drtivou většinu svého života ne stavbou, ale údržbou. Ve chvíli, kdy systém přejde do produkce, vstupuje do fáze (trvající často roky nebo desetiletí) opravování vad, přizpůsobování se měnícímu se prostředí, zlepšování toho, co už funguje, a předcházení budoucím potížím. Ve velkých podnicích a zejména ve státní správě tato fáze dominuje. Daňové motory, systémy dávek, obranné platformy a klíčové finanční hlavní knihy se rutinně udržují mnohem déle, než kdokoli, kdo je zadal, očekával. [Údržba softwaru](https://en.wikipedia.org/wiki/Software_maintenance) je disciplína udržování dodaného softwaru správným, aktuálním a hodnotným po celou dobu jeho provozního života.

Údržba je chronicky podceňována a nedoceňována a tato chyba je drahá. Studie za studií, napříč desetiletími, kladou údržbu na výrazně více než polovinu celoživotních nákladů na software, obvykle uváděných v rozmezí 60 až 90 procent u dlouho žijících systémů. Přesto organizace plánují, rozpočtují, obsazují a oslavují počáteční sestavení, jako by bylo celým podnikem. Pak zacházejí se vším poté jako s dodatečným nápadem, financovaným ze smršťujícího se hrnce a přiděleným komukoli, kdo je po ruce. Výsledek je předvídatelný: křehké systémy, demoralizovaní správci, stupňující se cena změny a nakonec krize, která se zarámuje jako „problém starších systémů“ (kapitola 3.6), ačkoli šlo celou dobu o problém neřízené údržby.

Tato kapitola sleduje znalostní oblast Software Maintenance podle [SWEBOK](https://en.wikipedia.org/wiki/Software_Engineering_Body_of_Knowledge) (Software Engineering Body of Knowledge) a ISO/IEC 14764. Pokrývá základy údržby a čtyři uznávané kategorie; klíčové problémy, které údržbu ztěžují, včetně nákladů, obsazení a morálky; proces údržby; základní techniky porozumění programu, reengineeringu a refaktoringu; jak odhadnout náklady údržby; a (myšlenka kapitoly s nejvyšší pákou) jak od začátku navrhovat pro udržovatelnost. Ústředním přesvědčením je, že údržba není menší činnost následující po inženýrství. Je to největší část softwarového inženýrství a tak ji musíte plánovat, zajistit zdroji a respektovat.

## Klíčové zásady

- **Údržba je většina životního cyklu, ne epilog.** Plánujte a rozpočtujte ji od prvního dne; bude stát víc než sestavení.
- **Čtyři kategorie jsou různá práce.** Nápravná, adaptivní, zdokonalující a preventivní údržba mají různé hnací síly a rytmy; většina úsilí není opravování chyb.
- **Co nechápete, nezměníte.** Porozumění programu je největší jednotlivá činnost v údržbě; učiňte kód a jeho historii čitelnými.
- **Udržovatelnost je vlastnost návrhu.** Cenu budoucí změny z velké části určují rozhodnutí učiněná při konstrukci; navrhujte pro ni záměrně.
- **Malá, bezpečná, průběžná změna poráží odloženou velkou změnu.** Refaktorujte a modernizujte inkrementálně pod testovací záchrannou sítí, místo abyste hromadili dluh změn.
- **Software stárne, i když stojí.** Prostředí se hýbe (závislosti, platformy, regulace), takže statický systém tiše hnije; preventivní údržba je skutečná práce.
- **Správci si zaslouží prvotřídní postavení.** Morálka, uchování znalostí a obsazení týmů údržby přímo určují dlouhodobé náklady a riziko.

## Doporučení

### Rozlišujte čtyři kategorie údržby a obsaďte je všechny

ISO/IEC 14764 a SWEBOK uznávají čtyři kategorie a jejich záměna je častou plánovací chybou. **Nápravná** údržba opravuje vady nalezené v provozu. **Adaptivní** údržba udržuje software funkční, když se mění jeho prostředí: nové operační systémy, prohlížeče, závislosti, hardware, regulace nebo propojené systémy. **Zdokonalující** údržba zlepšuje software pro uživatele i správce novými funkcemi, lepším výkonem, lepší použitelností a vyšší udržovatelností. **Preventivní** údržba opravuje latentní chyby a snižuje budoucí riziko dřív, než se projeví, zodolněním, úklidem a modernizací křehkých míst. Užitečné další dělení spojuje nápravnou a preventivní jako *opravu* (řešení chyb) a adaptivní a zdokonalující jako *rozvoj* (řešení nových požadavků). Zásadní je, že empirické studie soustavně zjišťují, že většina údržby *není* nápravná; dominuje rozvoj a adaptace. Podle toho rozpočtujte a obsazujte a sledujte, do které kategorie vaše úsilí skutečně spadá, abyste je mohli řídit.

### Investujte do porozumění programu

Největší jednotlivou činností v údržbě je porozumět stávajícímu systému dost dobře, abyste ho mohli bezpečně změnit. Správci rutinně tráví víc času čtením a uvažováním o kódu než jeho úpravou. Zlevněte to záměrně. Držte dokumentaci blízko kódu a aktuální (kapitola 2.7). Zachovávejte historii rozhodnutí pomocí záznamů o architektonických rozhodnutích (kapitola 1.6) a čisté historie commitů (kapitola 2.6). Použijte [statickou analýzu](https://en.wikipedia.org/wiki/Static_program_analysis), grafy závislostí a nástroje pro navigaci v kódu k mapování neznámého území. [Charakterizační testy](https://en.wikipedia.org/wiki/Characterization_test) (testy, které zafixují současné chování včetně zvláštností) mění tiché porozumění ve spustitelné, trvanlivé znalosti. Když je porozumění drahé, je každá změna pomalá a riskantní. Když je levné, údržba se stává rutinou.

### Refaktorujte průběžně pod testovací záchrannou sítí

[Refaktoring](https://en.wikipedia.org/wiki/Code_refactoring) je disciplinované přeuspořádání kódu, které zlepšuje jeho vnitřní kvalitu, aniž by měnilo vnější chování. Prováděn průběžně a po malých krocích působí proti přirozenému sklonu ke složitosti a udržuje cenu změny plochou místo rostoucí. Nepodmíněným předpokladem je spolehlivá automatizovaná sada testů (kapitola 2.4). Bez ní je „refaktoring“ jen riskantní přepisování. Zapracujte refaktoring do každodenní práce: zanechte každý modul o něco čistší, než jste ho našli, místo abyste si to šetřili na vzácné, velké, nebezpečné úklidy. To je preventivní údržba v praxi a je to ta nejlevnější údržba, jaká existuje.

### Reengineering, když inkrementální změna už nestačí

Když se komponenta zhoršila tak, že je rutinní změna příliš nákladná nebo riskantní, je těžším nástrojem **reengineering** (zkoumání a přeměna systému tak, aby byl znovu sestaven v nové podobě). Reengineering typicky kombinuje [zpětnou analýzu](https://en.wikipedia.org/wiki/Reverse_engineering) (rekonstrukci návrhu a záměru z implementace) s dopředným reengineeringem (přestavbou do lepší struktury při zachování chování). Dejte přednost reengineeringu v ohraničených, inkrementálních částech pomocí vzorů jako škrtič a branch-by-abstraction (kapitola 3.6) před celoplošným přepsáním. Reengineering leží na kontinuu od údržby k modernizaci: refaktoring pro malé a lokální, reengineering pro strukturální a modernizace pro úroveň platformy.

### Provozujte definovaný proces údržby

Údržbě prospívá výslovný, opakovatelný proces, jak jej popisuje ISO/IEC 14764: implementace procesu (stanovení plánů a postupů), analýza problémů a změn (třídění, reprodukce, posouzení dopadu a nákladů), implementace změny, revize a přijetí údržby, migrace a vyřazení. Obalte jej disciplinovaným řízením změn: každý požadavek na údržbu (hlášení vady i vylepšení) by se měl zaznamenat, zařadit do kategorie, posoudit z hlediska dopadu, prioritizovat, implementovat pod správou verzí s testy, zrevidovat a vydat běžnou pipeline (kapitola 11.2). Analýza dopadu, tedy porozumění všemu, čeho by se navrhovaná změna mohla dotknout, je ústřední a zaslouží si skutečné úsilí. Vyřazení je také součástí procesu: bezpečné vyřazení systému, migrace jeho dat a uživatelů a uchování záznamů je práce údržby, kterou je třeba plánovat, ne improvizovat.

### Odhadujte náklady údržby výslovně a financujte je

Nezacházejte s údržbou jako s něčím zdarma nebo jako se šumem v rozpočtu sestavení. Odhadněte ji. Běžné přístupy zahrnují poměry údržbového úsilí (široce používané pravidlo palce, že roční údržba činí zhruba 15 až 25 procent původních vývojových nákladů, ačkoli dlouho žijící kritické systémy za svůj život nahromadí mnohem víc), parametrické modely jako [COCOMO II](https://en.wikipedia.org/wiki/COCOMO) (Constructive Cost Model) s rozšířeními pro údržbu a znovupoužití a prognózy řízené metrikami z vlastních historických dat o míře vad, objemu změn a ceně změn. Tyto odhady vraťte do analýzy [celkových nákladů vlastnictví](https://en.wikipedia.org/wiki/Total_cost_of_ownership) a do ekonomiky probírané v kapitole 10.10. Kupní cena nebo náklady sestavení systému jsou jen záloha. Hypotékou je údržba a měla by se objevit v každém obchodním zdůvodnění.

### Navrhujte pro udržovatelnost od začátku

Největší páka na náklady údržby se uplatňuje dřív, než údržba začne. Udržovatelnost (analyzovatelnost, měnitelnost, testovatelnost a modularita ve slovníku ISO/IEC 25010) je kvalita návrhu, která musí být výslovným požadavkem, ne šťastnou náhodou. Upřednostňujte modulární, volně provázané návrhy s vysokou soudržností (kapitola 2.2); jasná rozhraní a oddělení zájmů; silné automatizované testy; čitelný kód a aktuální dokumentaci; a bohatou pozorovatelnost, aby provozovatelé a správci viděli, co systém dělá (část 9). Každé z těchto rozhodnutí vyměňuje o něco víc úsilí teď za velké, skládající se úspory po desetiletí, která systém skutečně prožije. Stavět pro udržovatelnost je nejvýnosnější investice v celém životním cyklu.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Průběžný refaktoring / preventivní údržba | Udržuje cenu změny plochou, snižuje riziko, vysoká ROI | Průběžné úsilí bez viditelných nových funkcí; potřebuje silné testy |
| Odkládání údržby („jen udržet v chodu“) | Toto čtvrtletí nejlevnější; uvolňuje kapacitu pro funkce | Dluh změn se skládá; nakonec krize a vynucený drahý zásah |
| Reengineering zhoršené komponenty | Obnovuje udržovatelnost a prodlužuje užitečný život | Značné úsilí a riziko; chování je třeba pečlivě zachovat |
| Navrhování pro udržovatelnost předem | Skládající se úspory po celý život; každá budoucí změna snazší | Vyšší počáteční náklady a disciplína; přínosy jsou odložené a méně viditelné |

Opakujícím se kompromisem v údržbě je současný náklad versus budoucí náklad a pokušení vždy míří k odkladu. Vynechání refaktoringu, ponechání závislostí stárnout a vyhladovění týmu údržby vypadají toto čtvrtletí zdarma, protože účet přijde později: jako pomalejší, riskantnější a dražší systém a nakonec jako „krize starších systémů“. Disciplínou dobré údržby je platit malé, průběžné, viditelné náklady teď, abyste se vyhnuli velkým, náhlým, kariéru určujícím nákladům později. Protože úspory jsou odložené a neviditelné, vyžaduje tato výměna vedení, které chápe ekonomiku životního cyklu, ne jen data spuštění.

## Otázky k diskusi s týmem

1. **Kdo ve vašem rozpočtu vlastní číslo pro údržbu a je to prvotřídní položka, nebo zbytek vyškrábaný z toho, co neutratilo sestavení?** Údržba je většinou celoživotních nákladů, obvykle 60 až 90 procent u dlouho žijících systémů, a přesto se rutinně financuje jako dodatečný nápad a obsazuje tím, kdo je volný. Když je rozpočet zbytkový, preventivní práce se škrtá jako první, dluh změn se skládá a následuje předvídatelný sklouz do „krize starších systémů“. Přineste skutečný odhad (poměr údržbového úsilí, parametrický model nebo vlastní historická data o ceně změn) a pojmenujte osobu odpovědnou za její financování po celý život systému. Řešením je rozpočtovat údržbu výslovně v každém obchodním zdůvodnění, tak jako hypotéka stojí vedle kupní ceny. Vedení, které oslavuje jen spuštění, bude dál podfinancovávat fázi, kde ve skutečnosti žije většina peněz a rizika.

2. **Vyhrazujete kapacitu pro preventivní údržbu, nebo vždy prohrává s další funkcí?** Preventivní práce (refaktoring pod testovací sítí, udržování aktuálních závislostí, zodolňování křehkých míst) je nejlevnější údržbou, protože udržuje křivku ceny změny plochou, místo aby ji nechala stoupat. Je také nejsnáze odložitelná, protože její vynechání toto čtvrtletí vypadá zdarma a účet přijde později jako pomalejší, riskantnější systém. Pomáhá konkrétní mechanismus: stálé přidělení, a mnoho silných týmů chrání zhruba pětinu kapacity, které se hlídá, místo aby se každý sprint vyjednávalo pryč. Jako důkaz přineste trend ceny změny; pokud roste, už nyní investujete málo. Disciplínou je platit malé, viditelné náklady teď, abyste se vyhnuli velkým, náhlým, kariéru určujícím později, a to vyžaduje vedení, které čte ekonomiku životního cyklu, ne data spuštění.

3. **Jaký je váš plán vyřazení systému a kdy jste skutečně naposledy nějaký vyřadili?** Vyřazení je výslovnou součástí procesu údržby (migrace dat, přepnutí uživatelů, uchování záznamů, bezpečné vypnutí), a přesto organizace roky nesou mrtvé a redundantní systémy, protože vyřazování je neokázalé a nerozpočtované. Každý zombie systém stále spotřebovává licence, bezpečnostní záplatování, integrační plochu a pozornost lidí, kteří by mohli být jinde. Přineste soupis a označte systémy bez aktivních uživatelů nebo s již běžící plnou náhradou a pak jejich vypnutí naplánujte jako jakoukoli jinou práci: migrujte data, zachovejte, co vyžaduje zákon, a potvrďte, že na nich už nic nezávisí. Zejména ve státní správě zákon o uchovávání záznamů utváří, jak vyřazujete, proto brzy zapojte compliance. Signál zralosti, který stojí za sledování: kdy vaše organizace naposledy něco záměrně vypnula?

4. **Kolik z každé změny se stráví porozuměním systému před zásahem a jaký je váš bus factor u systémů, na kterých záleží nejvíc?** Porozumění programu je největší jednotlivou činností v údržbě a jeho cena je dána tím, jak čitelné jste udrželi kód, jeho historii a chování. Když porozumění žije jen v několika dlouholetých hlavách, každý odchod nebo důchod zdražuje každou budoucí změnu a jediná nepřítomnost může zdržet kritickou opravu. Přineste důkazy: poměr času na čtení a uvažování k času na úpravy u nedávných změn, počet lidí, kteří mohou bezpečně upravit každý klíčový modul, a zda jsou obchodní pravidla a rozhodnutí zdokumentována vedle kódu, nebo se pokaždé rekonstruují z paměti. Konkurující úvahou je, že dokumentace a charakterizační testy stojí úsilí teď za úspory, které se ukážou jen později, takže je snadné je vynechat. V podniku a státní správě, kde systémy přežijí své původní autory o desetiletí a zákonná pravidla jsou pohřbena ve výpočetním motoru, který si nikdo plně nepamatuje, zacházejte se zachyceným porozuměním (záznamy o architektonických rozhodnutích, charakterizační testy, aktuální dokumentace) jako s aktivem, které financujete záměrně, ne jako se zdvořilostí, která se stane, když má někdo volný čas.

5. **Kdo ve skutečnosti obsazuje vaši práci údržby a odpovídá její postavení a morálka její důležitosti?** Údržba je většinou celoživotních nákladů a nejtěžším inženýrstvím, jaké existuje (bezpečná změna systémů, které jste nepostavili a možná plně nechápete), a přesto se rutinně předává nejméně zkušeným lidem a rámuje jako nízkostatusové „udržování v chodu“. Tento signál je zžíravý: vaši nejlepší inženýři se práci vyhýbají, znalosti se soustředí a pak odejdou dveřmi ven a cena změny stoupá, zatímco nikdo nesleduje. Přineste profil seniority těch, kdo udržují vaše nejdéle žijící systémy, data o fluktuaci a uchovávání znalostí a poctivé zhodnocení, zda je údržba v organizaci slepou kariérní uličkou, nebo respektovanou specializací. Napětí je skutečné, protože ambiciózní inženýři chtějí stavět nové věci a vedoucí chtějí oslavovat spuštění, takže respekt k údržbě vyžaduje záměrnou strukturu. Pro velký podnik nebo veřejný orgán provozující systémy, které po desetiletí nesou regulační a finanční riziko, je obsazení údržby respektovanými seniorními inženýry rozhodnutím o řízení rizik a nechat údržbu stát se trestným přidělením znamená vyrábět další krizi starších systémů.

6. **Sledujete, do které ze čtyř kategorií vaše úsilí skutečně spadá, a měříte cenu změny jako vedoucí ukazatel?** Týmy rutinně plánují údržbu, jako by byla hlavně opravováním chyb, ačkoli empirické studie ukazují, že dominuje rozvoj a adaptace, takže portfolio financované jen na nápravnou práci je od začátku špatně vymezené. Bez sledování kategorií nevidíte, že systém přetváří stálý proud regulačních adaptací, a bez metriky ceny změny (dodací doba změny, míra selhání změn, trendy složitosti) nepoznáte, zda je vaše křivka plochá, nebo tiše stoupá ke krizi. Přineste skutečné rozdělení do kategorií za poslední rok, trend ceny změny, pokud jej máte, a poctivou poznámku, zda je analýza dopadu skutečným krokem, nebo formalitou vynechávanou pod tlakem termínu. Konkurujícím tahem je, že samo měření stojí úsilí a může působit jako režie, když systém stále funguje. V podnikových a státních portfoliích, kde mnoho týmů udržuje mnoho systémů a rostoucí křivka nákladů u kteréhokoli z nich je včasným varováním hodným zásahu, jsou sdílené sledování kategorií a ukazatele ceny změny tím, co vedení umožňuje modul zrekonstruovat dřív, než se zhorší, ne až po veřejném selhání.

## Pohled podle sektoru

**Startup.** S hrstkou inženýrů a krátkou finanční rezervou si nemůžete dovolit těžkopádný proces údržby, ale nemůžete si dovolit ani kódovou základnu, které se nikdo nedotkne. Vyřízněte v každém cyklu malý stálý díl (zhruba jeden den z pěti) pro preventivní práci: záplatujte závislosti, odstraňujte malé vady dřív, než se složí, a refaktorujte kouty, kterých se už teď bojíte, pod jakýmikoli testy, které máte. Cílem je udržet kód levným na změnu, zatímco se otáčíte, abyste se nikdy neprobudili ve dvaceti inženýrech a nepletli si odloženou údržbu s „problémem starších systémů“.

**Malá firma.** Bez specialisty na údržbu a s napjatým rozpočtem se přikloňte ke koupi a hostingu před stavbou, aby adaptivní údržba (bezpečnostní záplaty, aktualizace platformy a závislostí) byla z velké části prací někoho jiného. Kde kód vlastníte, udržujte ho malý, nudný a dobře zdokumentovaný a zajistěte, aby cokoli, na čem byznys závisí, chápali alespoň dva lidé. Sledujte hrstku systémů, které si nemůžete dovolit ztratit, a rozpočtujte skromnou, výslovnou položku na jejich udržování, místo abyste předstírali, že údržba je zdarma.

**Podnik.** Ve velkém měřítku udržujete mnoho dlouho žijících systémů napříč mnoha týmy, takže prioritou je definovaný, opakovatelný proces: zaznamenaná a tříděná fronta požadavků, zařazení do čtyř kategorií, rutinní analýza dopadu a stálé preventivní přidělení, které se hlídá, místo aby se vyjednávalo pryč. Financujte údržbu jako prvotřídní program, měřte ukazatele ceny změny napříč portfoliem a rostoucí křivku použijte jako spouštěč pro reengineering modulu dřív, než se stane závazkem. Očekávání řízení a auditu znamenají, že sledování kategorií a záznamy o změnách nejsou režie, jsou to důkazy, že soubor systémů je pod kontrolou.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí údržbu stejně jako inženýrství. Adaptivní údržba vynucená zákonem přichází na tvrdých ročních termínech, které nelze posunout, proto rozpočtujte údržbu jako trvalý provozní náklad a obsaďte stabilní odborný tým, který udrží znalosti pravidel, jejichž autoři jsou dávno v důchodu. Vyřazení je omezeno zákonem o uchovávání záznamů, proto vyřazování plánujte s compliance od začátku a upřednostňujte smlouvy a architektury, které udržují systém udržovatelným a přenositelným, místo aby vás na desetiletí uvěznily u jediného dodavatele.

## Příklady

**Startup.** Startup, který právě dodal svůj MVP, je v pokušení nalít každou hodinu do nových funkcí, ale jeho zakládající inženýr od prvního měsíce vyřízne z každého sprintu stálý díl (zhruba jeden den z pěti) na údržbu. Tento rozpočet udržuje závislosti záplatované, odstraňuje malé vady dřív, než se složí, a refaktoruje kouty, kterých se tým už bojí, takže kódová základna zůstává levná na změnu, zatímco se produkt otáčí. Startupy, které to vynechají, dorostou do dvaceti inženýrů s kódovou základnou, které se nikdo nechce dotknout, a zamění to za „problém starších systémů“, ačkoli to byla celou dobu odložená údržba.

**Podnik.** Globální banka provozuje platební platformu, která je v produkci patnáct let. Údržbu financuje jako trvalý, prvotřídní program, ne jako zbytkovou rozpočtovou položku. Práce se třídí do čtyř kategorií: stálý proud adaptivních změn sleduje nové regulace a aktualizace rozhraní partnerských bank, zdokonalující práce přidává funkce a zlepšuje propustnost, nápravná práce odstraňuje vady podle přísných smluv o úrovni služeb (SLA) a stálé preventivní přidělení (zhruba pětina kapacity týmu) splácí složitost průběžným refaktoringem pod komplexní sadou testů. Tým měří dodací dobu změny a míru selhání změn a rostoucí cenu změny bere jako včasné varování k reengineeringu modulu dřív, než se stane závazkem. Správci jsou seniorní, uznávaní inženýři, ne junioři odložení na „udržování v chodu“.

**Státní správa.** Národní daňová správa udržuje systém, který běží přes třicet let a každý rok se upravuje, jak se mění daňové právo. Dominantní kategorií je zde adaptivní údržba vynucená zákonem, s tvrdými ročními termíny, které nelze posunout. Správa hodně investuje do porozumění programu: obchodní pravidla jsou zdokumentována vedle kódu, charakterizační testy fixují chování pravidel, jejichž původní autoři jsou dávno v důchodu, a analýza dopadu je formálním krokem před jakoukoli změnou výpočetního motoru. Protože se prostředí (zákon) mění neustále, systém nemůže být nikdy „hotový“, takže správa rozpočtuje údržbu jako trvalý provozní náklad, obsazuje stabilní odborný tým k uchování znalostí a modernizuje okolní dodávací postupy jako správu verzí, průběžnou integraci (CI) a automatizované testování, i když jádro přetrvává.

## Obchodní zdůvodnění: motivace, ROI a TCO

Základním obchodním faktem softwaru je, že peníze jdou do údržby, ne do konstrukce. Napříč oborem a desetiletími studií tvoří údržba jasnou většinu celoživotních nákladů, často uváděnou na 60 až 90 procentech u systémů s dlouhým životem, což v podniku a státní správě je většina z nich. Jakákoli analýza celkových nákladů vlastnictví, která skončí u spuštění, se mýlí několikanásobně. Primárním obchodním zdůvodněním, proč brát údržbu vážně, je prostě přesnost: rozpočtujte celý život systému, nebo vás účet bude opakovaně překvapovat.

Návratnost investice pochází z ohnutí křivky nákladů. V zanedbaném systému cena každé změny časem roste, jak se hromadí složitost a upadá porozumění, až se změna stane neúnosně pomalou a riskantní. V dobře udržovaném systému průběžná preventivní práce (refaktoring, aktuálnost závislostí, pokrytí testy, dokumentace) udržuje křivku plochou, takže tisící změna stojí zhruba tolik co desátá. Investice do udržovatelnosti a preventivní údržby tedy není nákladem k minimalizaci. Je to páka, která určuje, zda systém zůstane cenově dostupný na změnu, nebo sklouzne do stupňujících se nákladů a rizik zastaralého souboru (kapitola 3.6) a udržovacích výzev kapitoly 10.4. Financujte údržbu záměrně, měřte cenu změny jako vedoucí ukazatel a rostoucí křivku berte jako signál k jednání, ne jako přírodní zákon. Ekonomika je dál rozebrána v kapitole 10.10.

## Antivzory a úskalí

- **Údržba jako dodatečný nápad.** Rozpočtování a oslavování pouze sestavení a pak vyhladovění mnohem větší a delší fáze údržby.
- **Obsazení údržby nejméně zkušenými lidmi.** Přidělení nejtěžší práce (bezpečná změna systémů, které plně nechápete) těm nejméně vybaveným a signalizace, že údržba je nízkostatusová.
- **Záměna údržby za opravování chyb.** Plánování pouze nápravné práce, ačkoli úsilí ve skutečnosti dominuje adaptace a rozvoj.
- **Nekonečné odkládání preventivní údržby.** Nikdy nerefaktorovat, nikdy neaktualizovat závislosti, dokud dluh změn nevynutí drahou krizi.
- **Změny kódu bez analýzy dopadu.** „Drobná oprava“, která se rozvlní do nepředvídaných selhání jinde.
- **Refaktoring bez testovací záchranné sítě.** Přeuspořádání kódu bez možnosti prokázat, že chování zůstalo zachováno: to je jen riskantní přepisování.
- **Nechat znalosti odejít dveřmi.** Nezdokumentovat obchodní pravidla a rozhodnutí, takže každý odchod nebo důchod zdražuje každou budoucí změnu.
- **Nikdy nic nevyřadit.** Navěky nést mrtvé a redundantní systémy, protože vyřazování je neokázalé a neplánované.

## Model zralosti

- **Úroveň 1: Zahájení.** Údržba je neplánovaná a nefinancovaná, reaktivně ji řeší ten, kdo je volný. Vnímá se jako opravování chyb a nízkostatusová práce. Kategorie se nesledují, neexistuje odhad nákladů a znalosti žijí v několika hlavách. Cena změny nepozorovaně roste, dokud oprava neuvázne nebo krize nevynutí pozornost.
- **Úroveň 2: Rozvoj.** Některé týmy začaly zaznamenávat a třídit požadavky na údržbu a mají rozpočtovou položku, ale praxe je napříč organizací nekonzistentní a rozpočet bývá zbytkový. Nápravná práce se sleduje, zatímco adaptivní a zdokonalující úsilí není jasně odlišeno. Některé testy a dokumentace existují po kapsách, takže změna je částečně kontrolovaná, ale porozumění zůstává drahé a tým od týmu nerovnoměrné.
- **Úroveň 3: Standardizace.** Definovaný proces údržby (podle ISO/IEC 14764) je zdokumentován a vynucován napříč organizací: práce se třídí do čtyř kategorií, analýza dopadu a řízení změn jsou rutinní a údržba se výslovně odhaduje a financuje v každém obchodním zdůvodnění. Preventivní údržba a refaktoring jsou standardní praxí pod pevnou sadou testů a udržovatelnost (analyzovatelnost, měnitelnost, testovatelnost, modularita) je výslovným návrhovým požadavkem, ne lokálním zvykem.
- **Úroveň 4: Řízení.** Údržba se měří a řídí daty proti základním hodnotám. Ukazatele ceny změny (dodací doba změny, míra selhání změn, trendy složitosti a vad) se sledují po systémech, rozdělení úsilí do čtyř kategorií se vyčísluje vůči očekáváním a poměry údržbového úsilí a parametrické odhady se ověřují proti skutečné historické ceně změn. Rostoucí křivka nákladů se detekuje jako vedoucí ukazatel a spouští zásah a preventivní přidělení se dimenzuje podle důkazů, ne odhadem. Rozhodnutí refaktorovat, zrekonstruovat nebo vyřadit se činí podle měřených prahů, ne intuice.
- **Úroveň 5: Orchestrace.** Údržba se průběžně zlepšuje a integruje napříč organizací a ekonomikou životního cyklu. TCO životního cyklu řídí portfoliové investice, reengineering se uplatňuje záměrně dřív, než komponenty zchátrají, znalosti se aktivně uchovávají a vyřazování se plánuje a rutinně provádí. Organizace převažuje údržbové úsilí, jak se mění prostředí (regulace, platformy, závislosti), správci jsou respektovaní seniorní inženýři a celý soubor se přizpůsobuje, takže cena změny zůstává plochá napříč systémy, které žijí desetiletí.

## Náměty k diskusi

1. Jaký zlomek inženýrského úsilí ve skutečnosti jde do údržby a odpovídá tomu váš rozpočet a obsazení?
2. Dokážete rozložit práci údržby do čtyř kategorií a odpovídá ta směs vašim předpokladům?
3. Kolik z typické změny se stráví porozuměním systému oproti jeho úpravě a co by porozumění zlevnilo?
4. Roste vaše cena změny, je plochá, nebo klesá v čase, a měříte ji vůbec?
5. Mají vaše týmy spolehlivou testovací záchrannou síť, která činí průběžný refaktoring bezpečným, nebo je přeuspořádání příliš riskantní na to, aby se o něj pokusily?
6. Kdo udržuje vaše nejdéle žijící systémy, jak se zachycují jejich znalosti a jaké je postavení a morálka této práce?

## Hlavní poznatky

- Údržba je většinou celoživotních nákladů softwaru (obvykle 60 až 90 procent u dlouho žijících systémů) a musí se plánovat, rozpočtovat a obsazovat jako prvotřídní činnost.
- Čtyři kategorie (nápravná, adaptivní, zdokonalující, preventivní) jsou odlišná práce a obvykle dominuje rozvoj a adaptace, ne opravování chyb.
- Porozumění programu je největší jednotlivou činností údržby; učiňte kód, historii a chování čitelnými, aby každá změna zůstala levná.
- Refaktorujte průběžně pod testovací záchrannou sítí a zhoršené komponenty rekonstruujte inkrementálně, abyste udrželi cenu změny plochou.
- Odhadujte náklady údržby výslovně a vraťte je do celkových nákladů vlastnictví a ekonomických rozhodnutí.
- Navrhujte pro udržovatelnost od začátku (je to nejvýnosnější investice v celém životním cyklu) a zacházejte se správci jako se seniorními profesionály, kterými musejí být.

## Reference a další četba

- IEEE Computer Society, *SWEBOK Guide* (Software Engineering Body of Knowledge), Software Maintenance knowledge area
- ISO/IEC 14764 / IEEE 14764, *Software Engineering: Software Life Cycle Processes, Maintenance*
- ISO/IEC 25010, *Systems and software Quality Requirements and Evaluation (SQuaRE)*: maintainability quality characteristics
- Martin Fowler, *Refactoring: Improving the Design of Existing Code*
- Michael Feathers, *Working Effectively with Legacy Code*
- Thomas M. Pigoski, *Practical Software Maintenance*
- Penny Grubb and Armstrong A. Takang, *Software Maintenance: Concepts and Practice*
- Barry Boehm et al., *Software Cost Estimation with COCOMO II* (maintenance and reuse models)
- Meir M. Lehman, "Laws of Software Evolution" (on why software must continually change or become less useful)
- Robert C. Seacord, Daniel Plakosh, and Grace A. Lewis, *Modernising Legacy Systems*
