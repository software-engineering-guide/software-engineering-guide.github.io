# 10.8 Modely zralosti

## Přehled a motivace

[Model zralosti](https://en.wikipedia.org/wiki/Maturity_model) je strukturovaný způsob, jak posoudit, jak schopná a konzistentní je vaše praxe v nějaké oblasti, a popsat cestu ke zlepšení. Definuje malý žebříček úrovní. Dole je práce ad hoc a reaktivní. Nahoře se měří, řídí a průběžně optimalizuje. Každá příčka má pozorovatelné znaky, proti kterým můžete ověřovat.

Modely zralosti mění vágní otázku („jsme v tom dobří?“) v opakovatelnou odpověď („tady jsme na úrovni 2, tam na úrovni 4 a tohle by vyžadovala úroveň 3“). Tato kniha používá v každé kapitole pětistupňový model a shrnuje je v kapitole 12.4. Tato kapitola je o samotné disciplíně: jak modely fungují, kdy pomáhají a jak klamou.

Důvod, proč na nich záleží, je prostý. Velké organizace nemohou zlepšovat to, co nevidí. Napříč desítkami týmů se schopnosti liší obrovsky a neviditelně. Některé týmy mají vynikající testování a slabou bezpečnost; jiné naopak. Model zralosti vám dává společný slovník a společné měřítko, takže mezery se stávají porovnatelnými, investice lze prioritizovat a pokrok sledovat v čase, ne jen tvrdit. Známé příklady jsou CMMI ([Capability Maturity Model Integration](https://en.wikipedia.org/wiki/Capability_Maturity_Model_Integration), pro procesy), model DORA ([DevOps Research and Assessment](https://en.wikipedia.org/wiki/DevOps_Research_and_Assessment), výkon dodávání softwaru), OWASP SAMM (Software Assurance Maturity Model) a BSIMM (Building Security In Maturity Model) pro bezpečnost softwaru, TMMi (Test Maturity Model integration, pro testování), model Agile Fluency a modely zralosti správy dat, a k tomu nespočet interních výsledkových karet.

Pro podniky a zejména státní správu mají modely zralosti zvláštní váhu. Státní zakázky dlouho používají úrovně hodnocení CMMI jako kvalifikaci dodavatele a rámce jako americký CMMC ([Cybersecurity Maturity Model Certification](https://en.wikipedia.org/wiki/Cybersecurity_Maturity_Model_Certification)) vážou zralost kybernetické bezpečnosti přímo na způsobilost pro obranné zakázky. To dává modelům zralosti skutečné zuby. Vytváří to také ústřední riziko této kapitoly: když se úroveň stane bránou nebo cílem, lidé optimalizují pro hodnocení, ne pro podkladovou schopnost. Dobře použité jsou modely zralosti zrcadlem. Špatně použité jsou divadlem.

## Klíčové zásady

- **Zralost je prostředek, ne cíl.** Cílem je schopnost a výsledky, ne číslo úrovně.
- **Posuzujte, abyste se učili, ne abyste bodovali.** Poctivé sebehodnocení poráží lichotivé osvědčení.
- **Vyšší není vždy lepší.** Správný cíl závisí na riziku, kontextu a nákladech.
- **Měřte po oblastech, ne jednou globální známkou.** Schopnost je nerovnoměrná; jediné číslo to skrývá.
- **Nejprve prioritizujte mezery s nejnižší zralostí a nejvyšším rizikem.**
- **Pozor na [Goodhartův zákon](https://en.wikipedia.org/wiki/Goodhart%27s_law).** Jakmile je úroveň cílem, přestává měřit schopnost.
- **Posuzujte pravidelně znovu.** Zralost se posouvá, jak se mění lidé, systémy a hrozby.

## Doporučení

### Zvolte správný model pro oblast

Model slaďte se schopností, kterou chcete zlepšit, a kde existují, upřednostňujte zavedené a doklady podložené modely před vymyšlenými:

- **Procesy a dodávání:** CMMI (široká procesní zralost), model schopností DORA (výkon dodávání, opřený o výzkum, kapitola 11.2).
- **Bezpečnost:** OWASP SAMM a BSIMM (praxe softwarové bezpečnosti), CMMC (obranná kybernetická bezpečnost).
- **Testování a kvalita:** TMMi.
- **Agile a způsoby práce:** model Agile Fluency (kapitola 10.7).
- **Data:** modely zralosti správy dat (DMM, DCAM).

Pro interní použití je jednoduchá čtyř- nebo pětistupňová škála uplatňovaná po schopnostech (jako to dělá tato kniha) často akčnější než těžkotonážní vnější rámec. Formální hodnocené modely si nechte tam, kde je vyžaduje smlouva.

### Posuzujte poctivě a po schopnostech

Provádějte hodnocení, která vytvářejí pravdu, ne pohodlí. Zapojte lidi, kteří práci dělají. Sbírejte doklady, ne názory. Každou schopnost hodnoťte zvlášť, aby obraz odpovídal skutečnosti: tady silní, tam slabí. Sebehodnocení použité jako vodítko zlepšování má větší cenu než vnější hodnocení použité k získání odznaku, protože první odměňuje upřímnost a druhé prezentaci. Kapitola 12.4 nabízí konsolidované sebehodnocení napříč všemi oblastmi knihy; použijte ho jako výchozí nástroj.

### Zralost používejte k prioritizaci, ne k trestání

Výstupem hodnocení je prioritizovaný backlog zlepšení, ne vysvědčení k obviňování. Zralost kombinujte s rizikem. Schopnost na úrovni 1 v oblasti s nízkým rizikem může být v pořádku. Schopnost na úrovni 2 v oblasti kritické pro bezpečnost nebo soulad je naléhavá. Investice směrujte do mezer, kde se nízká zralost potkává s vysokým rizikem, a práci navažte na výsledky (kapitola 11.1), aby se zlepšení měřilo výsledky, ne stoupáním po žebříčku pro stoupání samo.

### Cílové úrovně stanovujte záměrně: výš není zdarma

Každá úroveň navíc stojí úsilí a často přidává váhu procesu. Správný cíl zřídka zní „všude úroveň 5“. Je to úroveň, kde přidaná schopnost ještě ospravedlňuje přidané náklady vzhledem k riziku dané oblasti. Regulované a bezpečnostně kritické schopnosti mohou vrchní příčky opravdu potřebovat a audit často vyžaduje alespoň „definovanou“ úroveň 3. Mnoha dalším dobře poslouží úroveň 3 a dalším tlačením by jen hromadily byrokracii. Cíle rozhodujte po schopnostech a přestaňte stoupat, když se to po zohlednění rizika přestane vyplácet.

### Braňte se divadlu zralosti

Jediný způsob selhání, který ničí hodnotu modelů zralosti, je optimalizace pro skóre. Hlídejte hodnocení, která známkují štědře, doklady sestavené jen kvůli hodnocení nebo tvrzení o „úrovni 5“, kterým odporují produkční incidenty. Hodnocení držte vázané na pozorovatelné chování a skutečné výsledky. Hodnotitele rotujte nebo je nechte zvenčí ověřit. Podezřele vysoké sebehodnocení berte jako varovný zápach. V okamžiku, kdy se úroveň stane cílem, model vám přestane říkat pravdu.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| **Formální hodnocené modely (CMMI, CMMC)** | Porovnatelné, smluvně uznávané, důsledné | Drahé; zvou k manipulaci; mohou zkostnatit proces |
| **Lehké interní výsledkové karty** | Rychlé, akční, malá režie | Zvenčí hůř porovnatelné; snadno zkreslitelné |
| **Modely schopností založené na dokladech (DORA)** | Vázané na skutečné výsledky; podložené výzkumem | Užší rozsah; potřebují skutečné metriky |
| **Jediná souhrnná známka zralosti** | Snadno se sděluje | Skrývá nerovnoměrnou schopnost; klame |
| **Hodnocení po schopnostech** | Přesná a akční prioritizace | Víc úsilí; žádné jediné titulkové číslo |

Ústředním napětím je **hodnocení jako zrcadlo proti hodnocení jako cíli**. Tentýž model, který týmu pomáhá vidět se jasně, se stává kontraproduktivním v okamžiku, kdy se úroveň naváže na odměnu, způsobilost nebo status. Čím víc na úrovni záleží, tím víc energie teče do zdání zralosti místo do podstaty.

## Otázky k diskusi s týmem

1. **Máme vést upřímné interní sebehodnocení odděleně od jakékoli smluvně hodnocené úrovně a kdo vlastní které?** Když úroveň CMMC nebo CMMI rozhoduje o přístupu k tržbám, hodnocení a pravda se rozcházejí, protože energie teče k tomu projít, ne se zlepšit. U velkého podniku nebo dodavatele státu je právě v té mezeře skryté riziko: auditem projdete a zůstanete vystavení. Veďte záměrně dvoje knihy. Formální hodnocení ponechte kvůli způsobilosti a veďte strohou interní výsledkovou kartu, za jejíž nafukování nikoho neodměníte. Každé jmenujte vlastníka a jakoukoli vzdálenost mezi nimi berte jako signál k vyšetření, ne k zalepení. Na schůzku přineste nedávné incidenty, téměř-nehody a úpadek po hodnocení jako doklad, která z knih říká pravdu.

2. **Přebíráme pro každou oblast zavedený a doklady podložený model, nebo si vymýšlíme vlastní výsledkovou kartu, a je to správná volba?** Zavedené modely (DORA pro dodávání, SAMM nebo BSIMM pro bezpečnost, TMMi pro testování) nesou výzkum a vnější porovnatelnost, které domácí mřížka nedorovná. Lehká interní čtyřstupňová škála je rychlejší a akčnější a pro interní řízení je často lepší volbou. Pastí je vymyslet těžkotonážní rámec na míru, který má všechny obřady formálního modelu a žádný doklad za sebou. Rozhodujte po oblastech: formální hodnocené modely si nechte tam, kde je vyžaduje smlouva, modely založené na dokladech použijte, kde existují a sedí, a pro všechno ostatní ponechte jednoduchou škálu po schopnostech. Přineste seznam oblastí, označte, jaký model každá dnes používá, a zpochybněte každou vymyšlenou výsledkovou kartu.

3. **Kdo vede naše hodnocení, jak bychom zachytili štědré známkování a jak často hodnotíme znovu?** Hodnocení, které si samo dává známky, si lichotí, a zralost se posouvá, jak se mění lidé, systémy a hrozby, takže dva roky staré hodnocení je často fikce. Rotujte hodnotitele nebo přizvěte vnější kontrolu a podezřele vysoké sebehodnocení berte jako zápach, který stojí za prověření, ne jako vítězství k oslavě. Stanovte rytmus nového hodnocení podle toho, jak rychle se každá oblast mění: u bezpečnosti častěji než třeba u dokumentace. Sbírejte doklady a zapojte lidi, kteří práci dělají, místo abyste sbírali názory manažerů. Je-li vaše odpověď, že jeden tým se hodnotí jednou ročně bez jakékoli křížové kontroly, měříte pohodlí, ne schopnost.

4. **Jakou cílovou úroveň zralosti každá schopnost skutečně potřebuje a kde by nám tlačení výš koupilo jen váhu procesu?** Výš není zdarma: každá úroveň navíc stojí úsilí a obvykle přidává obřady, takže plošný cíl „všude úroveň 5“ vysává omezený rozpočet na zlepšení do byrokracie, kterou některé oblasti nikdy nesplatí. U velké organizace se správný cíl liší podle schopnosti, protože oblast s nízkým rizikem na úrovni 2 může být zcela bezpečná, zatímco oblast kritická pro bezpečnost nebo soulad na téže úrovni je mimořádná událost. Přineste hodnocení rizika po schopnostech, poctivý odhad, co stojí příští příčka v úsilí a procesu, a jakékoli auditní či smluvní minimum, protože mnoho auditů vyžaduje alespoň definovanou úroveň 3. V podnikovém a státním prostředí některé regulované schopnosti vrchní příčky opravdu potřebují, zatímco většině dobře poslouží úroveň 3, proto cíle rozhodujte záměrně, schopnost po schopnosti, a přestaňte stoupat, jakmile se to po zohlednění rizika přestane vyplácet.

5. **Když jsme naposledy zvýšili úroveň zralosti, zlepšil se skutečně výsledek, který měla chránit, nebo se pohnulo jen skóre?** Úroveň, která stoupá, zatímco incidenty, dodací doba nebo míry chyb zůstávají ploché, je Goodhartův zákon v akci: jakmile se číslo stane cílem, přestává měřit schopnost. U velkého týmu to snadno proklouzne, protože úspěšné hodnocení působí jako pokrok i tehdy, když produkce vypráví jiný příběh. Než investujete, navažte úroveň každé schopnosti na skutečnou výsledkovou metriku a pak do diskuse přineste doklady před a po: incidenty za čtvrtletí, míru neúspěšných změn, dobu obnovy, cokoli, co má schopnost zlepšit. V podnikových a státních portfoliích, kde hodnocená úroveň rozhoduje o způsobilosti, je mezera nebezpečná, protože úroveň může stoupat na sestavených dokladech, zatímco podkladová praxe potichu upadá, a prvním důkazem je pak únik, výpadek nebo neúspěšný audit.

6. **Sdělujeme jednu titulkovou známku zralosti, nebo obraz po schopnostech, a jsou úrovně někdy vázané na odměnu, pořadí nebo postavení týmu?** Jediné souhrnné číslo se vedení snadno ukáže a skrývá právě tu nerovnoměrnost, na které záleží, protože silné dodávání může zakrýt bezpečnostní schopnost na úrovni 1; teplotní mapa po schopnostech je víc práce, ale ukazuje, kde se nízká zralost potkává s vysokým rizikem. Těžší otázkou je, jak se skóre používají, protože v okamžiku, kdy se úroveň naváže na odměnu nebo pořadí týmu, poctivé vykazování umírá a úsilí teče do zdání zralosti místo do podstaty. Přineste teplotní mapu a upřímný výčet všech míst, kde úroveň dnes vstupuje do hodnocení výkonu, rozpočtového rozhodnutí nebo výsledkové karty dodavatele. U podniků a státních dodavatelů, kde hodnocené úrovně mohou bránit v přístupu k tržbám a způsobilosti, výslovně uveďte, které známky mají následky a které existují jen pro řízení, protože obraz zralosti, za jehož nafukování lidé dostávají odměnu, přestává popisovat skutečnost.

## Pohled podle sektoru

**Startup.** Těžkotonážní hodnocený model je režie, kterou si na krátké přistávací dráze nemůžete dovolit. Proveďte hodinové sebehodnocení na jednoduché škále napříč hrstkou schopností, opravte jen mezeru s nejnižší zralostí, která blokuje něco konkrétního (třeba bezpečnostní dotazník od vašeho prvního podnikového zákazníka), a zbytek nechte být. Hodnocení by mělo stát odpoledne, ne konzultanta, a jeho výstupem je jediná další akce, ne rovnoměrně vysoké skóre, které nepotřebujete ani si ho nemůžete dovolit.

**Malá firma.** Bez vyhrazeného hodnotitele a s těsným rozpočtem si vypůjčte lehký veřejný model, místo abyste zadávali rámec na míru: krátký kontrolní seznam dodávání nebo bezpečnosti, který si obodujete sami. Berte ho jako roční rozhovor o tom, kde by vás slabé místo stálo zákazníka, ne jako trvalý program. Držte ho levný a strohý, protože lichotivé skóre, které vám vyrobí zaplacený dodavatel, má menší cenu než upřímné, které si sami uděláte za odpoledne.

**Podnik.** Hodnotou je sdílená výsledková karta po schopnostech uplatňovaná konzistentně napříč mnoha týmy, aby se mezery daly porovnat a rozpočet na zlepšení tekl tam, kde se nízká zralost potkává s vysokým rizikem. Jakmile úrovně krmí rozpočet nebo status, tvrdě se braňte divadlu zralosti: hodnotitele rotujte nebo nechte zvenčí ověřit a výsledky řiďte jako teplotní mapu, která směruje investice do dlážděných cest (kapitola 4.2), ne jako ligovou tabulku, která řadí týmy a zabíjí poctivé vykazování.

**Státní správa.** Úroveň zralosti je tu často doslova brána: CMMC pro obrannou práci, hodnocení CMMI jako kvalifikace dodavatele. Požadovanou úroveň naplňte skutečnou schopností a upřímné interní sebehodnocení veďte odděleně od formálního hodnocení, aby se auditní minimum nikdy potichu nestalo stropem. Doklady pro hodnotitele dokumentujte transparentně a jakoukoli vzdálenost mezi certifikovanou úrovní a skutečnou praxí berte jako odpovědné riziko k uzavření, ne jako papírování k založení.

## Příklady

**Startup.** Desetičlenný SaaS startup provede hodinové sebehodnocení na jednoduché čtyřstupňové škále pokrývající dodávání, testování, bezpečnost a pohotovost. Zjistí, že dodávání a testování jsou na úrovni 3, ale bezpečnost uvízla na úrovni 1, na čemž záleží, protože se chystá podepsat prvního podnikového zákazníka s bezpečnostním dotazníkem. Zakladatelé tedy příští měsíc zvýší jen bezpečnost na obhajitelnou úroveň 2 a zbytek nechají být, místo aby honili rovnoměrně vysoké skóre, které ještě nepotřebují ani si ho nemohou dovolit.

**Podnik.** Firma poskytující finanční služby posoudí svých 40 týmů lehkou výsledkovou kartou po schopnostech (dodávání, testování, bezpečnost, observabilita, pohotovost). Teplotní mapa ukáže, že bezpečnostní zralost nejvíc zaostává tam, kde je regulatorní expozice nejvyšší, takže platformový tým nejprve financuje bezpečnostní nástroje dlážděných cest (kapitola 4.2) pro tyto týmy. Protože se hodnocení používá k prioritizaci investic, ne k řazení týmů, manažeři vykazují poctivě. Nové hodnocení o rok později ukáže skutečný posun a, což je klíčové, méně bezpečnostních incidentů, ne jen vyšší skóre.

**Státní správa.** Dodavatel pro obranu musí dosáhnout požadované úrovně CMMC, aby mohl nabízet zakázky, a systémový integrátor drží hodnocení CMMI jako smluvní kvalifikaci. Tady je úroveň zralosti doslova bránou k tržbám. Dobře vedená verze bere požadovanou úroveň jako minimum skutečné schopnosti a vede upřímné interní sebehodnocení odděleně od formálního hodnocení. Špatně vedená verze sestaví doklady pro hodnocení a druhý den nechá skutečnou praxi upadnout, takže auditem projde a zůstane vystavená.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost hodnocení zralosti pochází z **usměrněné investice**. Rozpočty na zlepšení jsou omezené. Utrácené naslepo financují to, co je nejhlasitější. Hodnocení zralosti vám ukáže, kde je schopnost vzhledem k riziku nejslabší, takže tytéž výdaje koupí větší snížení rizika a větší zlepšení výsledků. Samotné hodnocení je levné, jen pár dní strukturovaného přezkumu založeného na dokladech, ve srovnání s cenou špatně přidělených programů zlepšování nebo hůř s cenou neodhalené mezery ve schopnosti, která vyplave jako únik, výpadek nebo neúspěšný audit.

Co se týče **celkových nákladů vlastnictví**, disciplína je levná, když ji držíte lehkou, a drahá, když ztvrdne v byrokracii hodnocení. Dominantním skrytým nákladem je *divadlo zralosti*: úsilí vynaložené na zdání zralosti nevrací nic a může zakrýt skutečné riziko, což je záporná ROI. Když argumentujete vedení, představte zralost jako čočku rizik a investic, teplotní mapu, která mění „zlepšete všechno“ na „zlepšete nejprve tyto tři věci“, a výslovně vyčleňte rozpočet proti pokušení honit úrovně pro úrovně samé. Kde úroveň vyžaduje smlouva (CMMC, CMMI), je ROI přímá: je to cena způsobilosti a cílem je splnit ji skutečnou schopností, ne drahým předstíráním.

## Antivzory a úskalí

- **Úroveň jako cíl:** honit číslo místo schopnosti, kterou má představovat.
- **Divadlo zralosti:** sestavování dokladů pro hodnocení, zatímco skutečná praxe upadá.
- **Jedna globální známka:** jediné skóre zralosti, které skrývá nebezpečnou nerovnoměrnost.
- **Vyšší je vždy lepší:** tlačit každou schopnost na úroveň 5 bez ohledu na riziko a náklady.
- **Posoudit jednou a nikdy znovu:** jednorázové hodnocení brané jako trvalá pravda.
- **Řazení týmů k obviňování:** používat zralost k trestání, což zabíjí poctivé vykazování.
- **Uctívání modelu:** následovat obřady těžkotonážního rámce za hranici užitečnosti.
- **Ignorování výsledků:** stoupat po žebříčku, zatímco dodávání, spolehlivost ani bezpečnost se nezlepšují.

## Model zralosti

- **Úroveň 1, Zahájení.** Neexistuje sdílený pojem zralosti; schopnost se předpokládá, je nerovnoměrná a neměřená; jakékoli hodnocení je reaktivní, vyvolané incidentem nebo požadavkem auditu, ne plánované.
- **Úroveň 2, Rozvoj.** Několik týmů provádí ad hoc hodnocení proti nějaké škále, ale model, rytmus a důslednost se liší tým od týmu; výsledky se používají nekonzistentně a doklady jsou chudé, takže bodování pro zdání je trvalým rizikem.
- **Úroveň 3, Standardizace.** Jediný model po schopnostech a rytmus hodnocení jsou zdokumentované a uplatňované v celé organizaci; hodnocení stojí na dokladech, zapojuje lidi, kteří práci dělají, a krmí prioritizovaný backlog zlepšení, ne vysvědčení.
- **Úroveň 4, Řízení.** Zralost se měří a řídí daty: úroveň každé schopnosti se sleduje proti základní hodnotě, váže na výsledkovou metriku (incidenty, dodací doba, míra neúspěšných změn) a hodnotí znovu v pevném rytmu, takže posun a štědré známkování se ukazují jako čísla, ne jako názory, a cíle se stanovují záměrně po oblastech proti riziku a nákladům.
- **Úroveň 5, Orchestrace.** Hodnocení je integrované napříč organizací a průběžně se zlepšuje: zralost, riziko a výsledky utvářejí investice jako jediný adaptivní obraz, cíle se převažují, jak se posouvají hrozby a kontext, hodnotitelé se samozřejmě rotují nebo zvenčí ověřují a praxe aktivně vyřazuje obřady, které už nezasluhují své náklady.

## Náměty k diskusi

1. Které ze svých schopností předpokládáte jako zralé bez dokladů?
2. Kde se vaše nejnižší zralost kryje s nejvyšším rizikem a teče tam váš rozpočet na zlepšení?
3. Je ve vaší organizaci některá úroveň zralosti cílem nebo bránou? Jaké chování to vyvolalo?
4. Jaká je správná cílová úroveň pro každou schopnost a kde by další stoupání jen přidalo byrokracii?
5. Vykazovaly by vaše týmy svou zralost poctivě, nebo způsob, jak skóre používáte, trestá upřímnost?
6. Když jste naposledy „zlepšili zralost“, změnily se skutečně výsledky?

## Hlavní poznatky

- Model zralosti posuzuje schopnost proti žebříčku úrovní a popisuje cestu ke zlepšení: zrcadlo, ne trofej.
- Pro každou oblast vybírejte zavedené a doklady podložené modely (CMMI, DORA, SAMM a BSIMM, CMMC); lehká škála po schopnostech bývá nejakčnější.
- **Posuzujte poctivě a po schopnostech** a výsledky používejte k **prioritizaci podle rizika**, ne k řazení či obviňování.
- **Vyšší není vždy lepší:** cílové úrovně stanovujte záměrně proti riziku a nákladům.
- Pozor na **divadlo zralosti** a **Goodhartův zákon**: úroveň, která se stane cílem, přestává měřit schopnost.
- Viz kapitolu 12.4 s konsolidovaným sebehodnocením zralosti této knihy a oddíl zralosti každé kapitoly.

## Reference a další četba

- CMMI Institute / ISACA, *Capability Maturity Model Integration (CMMI)*.
- Watts Humphrey, *Managing the Software Process* (origins of software process maturity).
- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate* (capability, not maturity-level, thinking for delivery).
- OWASP, *Software Assurance Maturity Model (SAMM)*; BSIMM (*Building Security In Maturity Model*).
- U.S. Department of Defence, *Cybersecurity Maturity Model Certification (CMMC)*.
- TMMi Foundation, *Test Maturity Model integration*.
- James Shore and Diana Larsen, *The Agile Fluency Model*.
- Martin Fowler, "Maturity Model" (bliki), on their uses and abuses.
