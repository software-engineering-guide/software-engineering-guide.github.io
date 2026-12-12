# 6.2 Inženýrství strojového učení (MLOps)

## Přehled a motivace

Inženýrství strojového učení, obvykle nazývané [MLOps](https://en.wikipedia.org/wiki/MLOps), je disciplína, která dostává [strojové učení](https://en.wikipedia.org/wiki/Machine_learning) ze zápisníků a experimentů do spolehlivých, pozorovatelných, udržovatelných produkčních systémů. Tradiční software se chová tak, jak říká jeho kód. Systém strojového učení se chová tak, jak dohromady říkají jeho kód, data a naučené parametry modelu. Proto se systémy strojového učení hůře testují, hůře reprodukují a jsou náchylné selhávat potichu, jak svět ujíždí od dat, na nichž byly trénovány. MLOps přináší do této trojdílné reality kódu, dat a modelů přísnost softwarového inženýrství (správu verzí, testování, průběžné dodávání a monitorování).

U velkých týmů je MLOps tím, co odděluje jednorázový model, který oslní v ukázce, od flotily modelů, které mnoho týmů bezpečně staví, nasazuje a provozuje. Bez sdílených platforem a postupů si každý tým znovu vymýšlí datové pipelines, trénovací smyčky i nasazení a skončíte s křehkými systémy, které za šest měsíců nikdo nezreprodukuje. Podniky se na MLOps spoléhají, aby škálovaly desítky modelů, plnily cíle úrovně služeb a uspokojily auditory, kteří se ptají, jak daná predikce vznikla.

Ve státní správě a regulovaných odvětvích je MLOps často převlečeným požadavkem souladu. Reprodukovatelnost, původ (lineage) a verzování jsou tím, co úřadu umožní odpovědět na právně významnou otázku: který přesně model, trénovaný na kterých datech, s jakým kódem, vydal rozhodnutí, které zasáhlo občana? Vyzrálá praxe MLOps drží tuto otázku zodpověditelnou i po letech, což je dobré inženýrství i právní pojistka.

*Viz také:* kapitola 8.1 (CI/CD a dodávání), kapitola 9.2 (observabilita a monitorování) a kapitola 6.6 (infrastruktura a provoz AI).

## Klíčové zásady

- Data, kód a modely berte jako společně verzované artefakty; změna kteréhokoli mění chování systému.
- Automatizujte cestu od dat přes natrénovaný model po nasazení, aby byla opakovatelná a auditovatelná.
- Každý model udělejte dohledatelným k přesným datům, kódu a konfiguraci, které ho vytvořily.
- Modely hodnoťte na reprezentativních odložených datech před nasazením a hodnoťte dál i po něm.
- Počítejte s tím, že se modely zhoršují; od prvního dne sledujte drift (postupné rozcházení živých dat nebo vztahů vstup-výstup od toho, na čem byl model trénován), problémy kvality dat a úpadek výkonu.
- Upřednostňujte nudné, reprodukovatelné pipelines před chytrými, nereprodukovatelnými experimenty.
- Oddělte starosti o rychlost experimentování a spolehlivost produkce a záměrně je propojte.

## Doporučení

### Celý životní cyklus strojového učení řiďte výslovně

Definujte a instrumentujte každou fázi: přijímání a validaci dat, [inženýrství příznaků](https://en.wikipedia.org/wiki/Feature_engineering), trénování, hodnocení, nasazení a monitorování. Hranice mezi fázemi udělejte výslovnými, aby šlo každou testovat, opakovat a auditovat. Vyhněte se běžnému selhání, kdy se model natrénuje v ad hoc zápisníku a přehodí se přes zeď provozu. Místo toho zabalte životní cyklus do orchestrované pipeline, kterou může kterýkoli oprávněný inženýr spustit z čistého checkoutu.

### Používejte úložiště příznaků, sledování experimentů a registry modelů

**Úložiště příznaků (feature store)** centralizuje definice příznaků, takže stejné transformace běží při trénování i obsluze. Odstraňuje to zkreslení mezi trénováním a obsluhou (nesoulad mezi tím, jak se příznaky počítají pro trénování a pro živé predikce) a umožňuje týmům příznaky znovu používat, místo aby je přepočítávaly. **Sledování experimentů** zaznamenává parametry, verzi kódu, verzi dat a metriky každého trénovacího běhu, takže výsledky lze porovnávat a reprodukovat. **Registr modelů** je systém záznamu natrénovaných modelů, který drží verze, původ, výsledky hodnocení, stav schválení a fázi nasazení. Dohromady vám umožní odpovědět na „co se změnilo?“, když se chování posune, a povyšovat nebo vracet modely řízenými fázemi.

### Data a modely udělejte reprodukovatelné a verzované s původem

Verzujte datové sady, nejen kód. Používejte obsahově adresované úložiště nebo nástroje verzování dat, aby se trénovací běh odkazoval na neměnný snímek. Kód připněte gitovými commity a prostředí zamknutými závislostmi a obrazy kontejnerů. Zachytávejte původ od konce do konce: která surová data krmila které příznaky, které příznaky a kód vytvořily který model a kde je ten model nasazen. Když přijde incident nebo audit, původ mění forenzní noční můru v prostý dotaz. Kde na náhodě a hardwaru závisí výsledky, zaznamenejte náhodu (seedy) i hardware.

### Vzor nasazení volte podle zátěže

- **Dávkové** skórování běží podle plánu nad velkými datovými sadami; nejjednodušší na provoz, snese latenci, ideální pro zprávy a periodická rozhodnutí.
- **Online (v reálném čase)** obsluha odpovídá na jednotlivé požadavky v těsném rozpočtu latence; potřebuje nízkolatenční získávání příznaků a pečlivé plánování kapacity.
- **Streamové** zpracování skóruje události průběžně, jak přicházejí; hodí se na odhalování podvodů a monitorování, kde je čerstvost kritická.
- **Edge** spouští modely na zařízeních nebo místním hardwaru kvůli latenci, soukromí, konektivitě nebo datové suverenitě, běžné ve státní správě a v terénu.

Volte nejjednodušší vzor, který splní požadavek, a nasazování navrhněte se stínovými nasazeními, canary verzemi a okamžitým rollbackem.

### Sledujte drift, degradaci a kvalitu dat

Instrumentujte vstupy a výstupy v produkci. Hlídejte **datový drift** (posun rozdělení vstupů), **[drift konceptu](https://en.wikipedia.org/wiki/Concept_drift)** (změnu vztahu mezi vstupy a cílem), selhání **kvality dat** (prázdné hodnoty, změny schématu, rozbité zdroje proti proudu) a **úpadek výkonu** měřený proti zpožděné skutečnosti, kde ji máte. Nastavte prahy upozornění, napište runbooky a monitorování napojte na spouštěče přetrénování. Tichá degradace je klasický způsob selhání strojového učení a monitorování je jediná obrana proti němu.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Možnost A | Možnost B | Kompromis |
|---|---|---|---|
| Vzor obsluhy | Dávková | Online | Jednoduchost a náklady versus čerstvost a latence |
| Výpočet příznaků | Úložiště příznaků | Pipelines po modelech | Konzistence a znovupoužití versus režie zavedení |
| Platforma | Koupit spravovanou platformu MLOps | Poskládat open-source nástroje | Rychlost a podpora versus pružnost a uzamčení |
| Přetrénování | Plánované | Spuštěné driftem | Předvídatelnost versus reaktivnost a složitost |
| Přísnost reprodukovatelnosti | Plné verzování dat | Lehké sledování | Síla auditu versus úložiště a úsilí |

Zastřešujícím kompromisem je investice nyní versus křehkost později. Těžká infrastruktura reprodukovatelnosti a monitorování stojí úsilí předem, ale brání mnohem větším nákladům nevysvětlitelných selhání, nereprodukovatelných modelů a nahlodané důvěry. Spravované platformy zrychlují týmy, ale mohou uzamknout; open-source zásobníky dávají kontrolu za cenu integrační práce. Velkým organizacím se obvykle vyplatí sdílený platformní tým, který tuto složitost skryje za výchozími hodnotami vyšlapané cesty.

## Otázky k diskusi s týmem

1. **Jak bychom se dozvěděli, že nasazený model potichu degradoval, dřív než poškodí zákazníka nebo občana, a kdo to upozornění vlastní?** Tichý úpadek je klasický způsob selhání strojového učení: kód stále běží, model stále vrací sebejistá skóre a kvalita klouže, jak svět ujíždí od trénovacích dat. Pro velký tým provozující mnoho modelů na to potřebujete odpověď po modelech, ne jednou pro flotilu, protože každý má vlastní profil driftu a vlastní zpoždění skutečnosti. Přineste současné monitory datového driftu, driftu konceptu a selhání kvality dat, prahy upozornění a runbook, který říká, kdo reaguje. V regulovaném prostředí, kde štítky přicházejí o týdny později, proberte zástupné signály, které můžete mezitím sledovat, protože čekat na zpožděnou skutečnost znamená čekat na objevení škody. Není-li pro drift modelu jmenován jediný vlastník, model fakticky není monitorován.

2. **Kdyby nás auditor požádal o reprodukci konkrétní predikce z doby před osmnácti měsíci, dokázali bychom to skutečně od konce do konce?** Reprodukovatelnost je požadavek souladu schovaný v dobrém inženýrství: umožňuje úřadu přesně odpovědět, který model, trénovaný na kterých datech, s jakým kódem, vydal rozhodnutí, které někoho zasáhlo. Přineste skutečný příklad a pokuste se ho vystopovat: neměnný snímek dat, gitový commit, zamknuté závislosti a obraz kontejneru, zaznamenané seedy a původ od surových dat přes příznaky po nasazený model. Signálem je, zda některý článek tohoto řetězu chybí nebo je ruční. Ve státní správě a regulovaných odvětvích rozhodněte o době uchovávání, kterou zákon skutečně vyžaduje, a ověřte, že úložiště udrží původ zodpověditelný po celé toto okno, protože mezera mění rutinní dotaz ve forenzní nouzi.

3. **Jaké je naše pravidlo pro povýšení modelu do produkce a jeho rollback a vynucuje ho registr, nebo jen důvěra?** Neřízené povyšování je způsob, jak experimenty ze zápisníků unikají do produkce a jak špatný model přetrvává, protože ho nikdo nedokáže čistě vrátit. U mnoha týmů je rozdílem mezi vyzrálým a křehkým to, zda registr modelů bránou podmiňuje povýšení povinným schválením a hodnocením, nebo zda inženýr může váhy nahrát ručně. Přineste současnou cestu povyšování, mechanismus rollbacku a doklad, že stínová nasazení nebo canary verze skutečně běží před plným provozem. Proberte, zda je přetrénování plánované, nebo spuštěné driftem, a zda přetrénované modely před nasazením projdou validačními branami, protože přetrénování na živých datech bez validace zesiluje drift nebo otravu dat. Odpověď by měla být vynucená platformou, ne wiki stránkou, jíž se má věřit.

4. **Stavíme platformu MLOps na open-source nástrojích, kupujeme spravovanou, nebo obojí kombinujeme, a kdo zvážil uzamčení?** Tato volba určuje strop rychlosti, s níž se bude dodávat každý budoucí model, i míru kontroly nad daty a pipelines. Spravovaná platforma dostane týmy do produkce rychle a nese podporu, ale může uvěznit definice příznaků, záznamy o původu a artefakty modelů v proprietárním formátu, který snadno neopustíte; poskládaný open-source zásobník udržuje přenositelnost za cenu skutečné integrační a údržbové práce. Přineste celkové náklady vlastnictví každé cesty (licence nebo stavba, úložiště, výpočet na přetrénování a platformní lidé k provozu), poctivé čtení kapacity týmu provozovat infrastrukturu a konkrétní test odchodu: dokázali byste exportovat registr, úložiště příznaků a původ a postavit je jinde? V podnikovém a státním prostředí přidejte omezení zakázek a pravidla datové suverenity, protože platforma, která ukládá trénovací data v regionu nebo formátu, který váš regulátor zakazuje, je diskvalifikovaná bez ohledu na pohodlnost.

5. **Mělo by být naše úložiště příznaků a registr modelů jednou centralizovanou platformou, nebo federovanou po týmech, a co nás dnes stojí zkreslení mezi trénováním a obsluhou?** Centralizace definic příznaků odstraňuje zkreslení, kdy se příznak počítá jinak při trénování a jinak při obsluze, což je tichý a drahý zdroj ztráty přesnosti, ale jediná platforma se může stát hrdlem, které zpomaluje každý tým. Federace dává týmům autonomii a násobí potrubí i šanci, že dva týmy definují tentýž příznak nekonzistentně. Přineste doklady, kde vás zkreslení už kouslo, kolik týmů příznaky znovu používá místo přestavování a jaké výchozí hodnoty vyšlapané cesty by mohl sdílený platformní tým nabídnout. U velké organizace zvažte přínos správy jediného auditovatelného systému záznamu proti nákladům centrální fronty a v regulovaném prostředí upřednostněte centralizovaný původ, který auditorovi umožní vystopovat kteroukoli predikci k přesnému kódu příznaků, který ji vytvořil.

6. **Sladili jsme vzor nasazení každého modelu s jeho skutečnými potřebami latence, čerstvosti a suverenity, nebo jsme vše automaticky tvarovali stejně?** Dávka, online, streaming a edge nesou velmi odlišné provozní náklady a složitost a volba špatného buď přeplácí infrastrukturu v reálném čase, kterou noční zpráva nikdy nepotřebovala, nebo hladoví odhalovač podvodů po čerstvosti, na níž závisí. Po zátěžích rozhodněte, který vzor požadavek skutečně ospravedlňuje, a odolejte standardizaci na nejsložitější možnost, protože působí moderně. Přineste rozpočet latence, objem, cenu zastaralé odpovědi a zpoždění skutečnosti u každého modelu. Ve státní správě a v terénu záměrně zvažte edge a lokální nasazení, protože pravidla datové suverenity nebo přerušovaná konektivita mohou modely vytlačit na místní hardware a tato volba přetváří, jak každý model tam posílaný verzujete, sledujete a vracíte.

## Pohled podle sektoru

**Startup.** Vaším nejvzácnějším zdrojem je pozornost inženýrů, proto MLOps udržujte lehké a kupujte ho. Experimenty sledujte v jednoduchém hostovaném nástroji, každý nasazený model připněte ke snímku trénovacích dat a gitovému commitu a přidejte jednu levnou kontrolu driftu místo platformy. Úložiště příznaků a zakázkové pipelines vynechte, dokud druhý nebo třetí model znovupoužití neospravedlní; křehký zásobník, který neudržíte, vás potopí rychleji než chybějící schopnost.

**Malá firma.** Pravděpodobně nemáte specialistu na platformu strojového učení a rozpočet je napjatý, proto berte MLOps jako něco zabudovaného v nástrojích, které už provozujete, ne jako systém, který obsazujete. Upřednostněte spravovanou službu, která za vás řeší verzování, nasazení a monitorování, a disciplínu rámujte jako otázku datové hygieny a reprodukovatelnosti: vězte, který model a data daly daný výsledek, a udržte si možnost rollbacku. Upřednostňujte dodavatele, kteří umožní export dat a modelů, aby pozdější změna zůstala možná.

**Podnik.** Problémem je měřítko napříč desítkami modelů a mnoha týmy: sdílené úložiště příznaků, sledování experimentů a registr modelů s řízeným povyšováním, aby skupiny přestaly znovu vymýšlet pipelines. Rozpočtujte platformní tým, který nabízí výchozí hodnoty vyšlapané cesty, standardizujte původ a monitorování, aby byl každý model auditovatelný a každý incident vysvětlitelný, a rozhodnutí stavět versus koupit i uzamčení řiďte záměrně za rozhraním, které udržuje podkladové nástroje vyměnitelné. Validační brány a rollback vynucujte v platformě, ne konvencí.

**Státní správa.** Reprodukovatelnost, původ a verzování jsou převlečené požadavky souladu, proto s nimi od prvního dne zacházejte jako s prvořadými. Verzujte přesnou datovou sadu a kód za každým nasazeným modelem, tento původ uchovávejte po zákonem požadovanou dobu a buďte schopni reprodukovat kteroukoli historickou predikci, která zasáhla občana. Závažná rozhodnutí nechte revidovat člověka, zvažte edge a lokální nasazení tam, kde to pravidla datové suverenity vyžadují, a u každé platformy dodavatele požadujte plnou přenositelnost dat, příznaků a původu.

## Příklady

**Startup.** Malý analytický startup dodal první model predikce odchodu s jedním datovým vědcem a lehkým uspořádáním. Experimenty sledoval v jednoduchém hostovaném nástroji, každý nasazený model připnul ke snímku trénovacích dat a gitovému commitu a přidal jednoduchou týdenní úlohu, která porovnávala čerstvé vstupy s trénovacím rozdělením. Když zdroj dat změnil formát data a predikce začaly driftovat, ta prostá kontrola to zachytila za dny, ne po naštvaném telefonátu zákazníka, a tým dokázal reprodukovat poslední dobrý model a vrátit se k němu.

**Podnik.** Retailová banka provozuje desítky modelů úvěrového rizika a podvodů. Standardizovala sdílené úložiště příznaků napříč týmy, službu sledování experimentů a registr modelů s povinnými schvalovacími branami. Každý produkční model lze dohledat k jeho snímku trénovacích dat a commitu. Modely podvodů se nasazují jako streamové skórovače; úvěrové běží v dávkách. Monitorovací vrstva hlídá drift vstupů a upozorní, když se změní schéma zdroje dat, což jednou zachytilo rozbitý vstupní proud dřív, než poškodil rozhodnutí.

**Státní správa.** Veřejný úřad pro dávky používá model strojového učení k upřednostnění kontrol spisů. Protože tato rozhodnutí ovlivňují přístup občanů ke službám, úřad verzuje přesnou datovou sadu a kód za každým nasazeným modelem, uchovává tento původ po zákonem požadovanou dobu a umí na požádání reprodukovat kteroukoli historickou predikci. Modely se nasazují dávkově, označené spisy reviduje člověk a monitor driftu vynutí povinné přehodnocení, kdykoli se příchozí populace posune, takže se model nikdy potichu neuplatňuje mimo podmínky, pro které byl ověřen.

## Obchodní zdůvodnění: motivace, ROI a TCO

MLOps se zaplatí tím, že z křehkých experimentů dělá spolehlivé zdroje. ROI pochází z rychlejší cesty nových modelů do produkce, menšího počtu drahých incidentů, méně zdvojené infrastruktury a schopnosti provozovat mnoho modelů s malým platformním týmem. Sdílené úložiště příznaků a registr mohou dramaticky zkrátit dobu dodání na model, protože týmy přestanou přestavovat totéž potrubí.

TCO pokrývá stavbu nebo licenci platformy, úložiště verzovaných dat a modelů, výpočet na přetrénování a lidi k provozu všeho. Zvažte to proti ceně nepřijetí: modely, které nelze reprodukovat ani auditovat, tichá selhání poškozující zákazníky nebo občany a regulační nálezy. V regulovaném prostředí může cena nevysvětlitelného modelu při auditu převýšit celou investici do MLOps. Při přesvědčování vedení rámujte MLOps jako snížení rizika a zrychlení dodávek, ne režii: vyšlapanou cestu, kterou půjde každý budoucí model.

## Antivzory a úskalí

- **Skok ze zápisníku do produkce.** Nasazování modelů trénovaných v neřízených zápisnících bez reprodukovatelnosti.
- **Zkreslení mezi trénováním a obsluhou.** Jiný kód příznaků při trénování a obsluze, způsobující tichou ztrátu přesnosti.
- **Žádné verzování dat.** Verzuje se kód, ale ne data, takže běhy nelze reprodukovat.
- **Nasaď a zapomeň.** Dodání modelu bez monitorování a objevení degradace až po stížnostech uživatelů.
- **Přetrénování na autopilota.** Automatické přetrénování na živých datech bez validace, které zesiluje drift nebo otravu dat.
- **Jednorázová infrastruktura.** Každý tým staví vlastní pipeline a násobí náklady i křehkost.
- **Ignorování zpožděných štítků.** Předpoklad, že přesnost lze měřit okamžitě, když skutečnost přijde o týdny později.

## Model zralosti

1. **Zahájení.** Modely se staví ad hoc v zápisnících; ruční nasazení; žádné verzování dat ani modelů; žádné monitorování; reprodukovat minulou predikci je hádání.
2. **Rozvoj.** Objevuje se něco sledování experimentů a registr modelů, ale praxe se liší po týmech; nasazení je poloautomatické; základní monitorování pokrývá pár modelů; verzování dat je částečné a původ má mezery.
3. **Standardizace.** Sdílená platforma s úložištěm příznaků, registrem, reprodukovatelnými pipelines a původem od konce do konce je zdokumentovaná a vynucovaná v celé organizaci; monitorování driftu a kvality dat běží napříč modely; povyšování a rollback jdou řízenou cestou, kterou používá každý tým.
4. **Řízení.** Flotila se měří proti základním hodnotám: míry driftu, selhání kvality dat, přesnost modelů proti zpožděné skutečnosti, zkreslení mezi trénováním a obsluhou, doba do produkce a provozní náklady na model se sledují jako metriky; prahy upozornění a validační brány se vynucují na důkazech a zdraví každého modelu se reviduje v pevném rytmu se jmenovaným vlastníkem.
5. **Orchestrace.** Životní cyklus je plně automatizovaný, auditovatelný a adaptivní; přetrénování spuštěné driftem běží za validačními branami; samoobslužné vyšlapané cesty umožňují týmům bezpečně dodávat; průběžné hodnocení váže výkon modelu na obchodní metriky a platforma se integruje s dodávkami, riziky a souladem, takže modely se běžně vyřazují, nahrazují a přehodnocují, jak se posouvají data a podmínky.

## Náměty k diskusi

- Jak vyvážit svobodu experimentování s reprodukovatelností produkce?
- Jaký je pro vaše případy užití správný spouštěč přetrénování (plán, drift, nebo úpadek výkonu)?
- Jak dlouho musíte uchovávat původ dat a modelů a co ten požadavek řídí?
- Měly by úložiště příznaků a registry být centralizované platformy, nebo federované po týmech?
- Jak sledovat přesnost, když štítky skutečnosti přicházejí s dlouhým zpožděním?
- Kdy edge nasazení stojí za přidanou provozní složitost?

## Hlavní poznatky

- Chování strojového učení vzniká z kódu, dat a modelů; verzujte a řiďte všechny tři společně.
- Úložiště příznaků, sledování experimentů a registry jsou páteří reprodukovatelného strojového učení.
- Původ dělá modely auditovatelnými a incidenty vysvětlitelnými: v regulovaném prostředí zásadní.
- Volte dávku, online, streaming nebo edge podle potřeb latence, čerstvosti a suverenity.
- Modely degradují; monitorování driftu, kvality dat a úpadku není volitelné.

## Reference a další četba

- Chip Huyen, *Designing Machine Learning Systems*.
- Andriy Burkov, *Machine Learning Engineering*.
- D. Sculley et al., *Hidden Technical Debt in Machine Learning Systems*.
- Mark Treveil et al., *Introducing MLOps*.
- Valliappa Lakshmanan, Sara Robinson, and Michael Munn, *Machine Learning Design Patterns*.
- Emmanuel Ameisen, *Building Machine Learning Powered Applications*.
