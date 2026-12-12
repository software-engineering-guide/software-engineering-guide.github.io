# 9.5 Obnova po havárii a kontinuita provozu

## Přehled a motivace

Dříve či později něco, co jste neplánovali, položí systém: výpadek celého cloudového regionu, překlep vedoucí k `DROP TABLE`, povodeň v datovém centru, výbuch ransomwaru nebo dodavatel, který přes noc zmizí. Otázka nezní, zda narušení přijde, ale jak rychle se obnovíte a kolik cestou ztratíte. Tato kapitola je o tom, jak být na špatný den připraven dřív, než nastane.

Na tuto připravenost odpovídají dvě disciplíny a nejsou totéž. [Plánování kontinuity podnikání](https://en.wikipedia.org/wiki/Business_continuity_planning) (BCP) udržuje celou organizaci funkční během narušení: lidi, kanceláře, komunikaci, mzdy a kritické obchodní procesy, na nichž závisejí zákazníci. [Obnova po havárii](https://en.wikipedia.org/wiki/Disaster_recovery) (DR) je užší technická práce na obnově IT systémů a dat po jejich selhání. Kontinuita je cíl; obnova je jedním z prostředků. Můžete obnovit každý server, a přesto selhat u zákazníků, když nikdo nevěděl, kdo smí vyhlásit havárii nebo jak se k němu dostat. Tato kapitola pojímá DR jako inženýrskou praxi a BCP jako obchodní rámec, kterému slouží.

U velkých týmů sázky rostou s vámi. Podnik nese regulatorní povinnosti obnovy, stopu v mnoha regionech a koncentrační riziko u hrstky dodavatelů. Státní správa nese zákonnou povinnost udržet základní funkce pro občany, kodifikovanou jako kontinuita provozu (continuity of operations). Obojí funguje pod dohledem, kde je netestovaný plán přítěží, kterou objevíte v nejhorší možnou chvíli. Obnova je místem, kde se spolehlivost (kapitola 9.1) a reakce na incidenty (kapitola 9.3) potkávají s těžší otázkou, jak přežít selhání, která návrhem neodstraníte.

## Klíčové zásady

- **Kontinuita je širší než obnova.** Obnovit servery není totéž jako udržet byznys v chodu.
- **Všechno řídí dvě čísla.** Cílová doba obnovy (RTO) a cílový bod obnovy (RPO), stanovené podle dopadu na podnikání, dimenzují každé rozhodnutí.
- **Netestovaná záloha není záloha.** Obnova, kterou jste nikdy neprovedli, je naděje, ne schopnost.
- **Počítejte s tím, že záloha je cílem.** Ransomware nejprve loví vaše zálohy, proto uchovávejte kopie neměnné a offline.
- **Stavte znovu z kódu, ne z paměti.** Neumíte-li infrastrukturu znovu vytvořit ze zdroje, neumíte ji spolehlivě obnovit.
- **Zmapujte, na čem závisíte.** Obnovíte se jen tak rychle jako vaše nejpomalejší závislost proti proudu.
- **Obnovu měřte jako jakýkoli jiný systém.** Skutečné RTO a RPO z opravdových cvičení, ne čísla, která jste napsali na slajd.

## Doporučení

### Stanovte RTO a RPO z analýzy dopadu na podnikání

Každé rozhodnutí o obnově vychází ze dvou čísel, proto je nejprve udělejte správně. **Cílová doba obnovy (RTO)** je, jak dlouho může být systém mimo provoz, než se škoda stane nepřijatelnou. **Cílový bod obnovy (RPO)** je, o kolik dat si můžete dovolit přijít, měřeno stářím poslední dobré kopie, k níž se lze obnovit. Platební kniha může vyžadovat RTO v řádu minut a RPO blízko nule; interní analytický dashboard může snést den u obojího. V inženýrství je stanovit nemůžete. Odvoďte je z [analýzy dopadu na podnikání](https://en.wikipedia.org/wiki/Business_impact_analysis) (BIA), která řadí obchodní procesy podle ceny jejich narušení a každý dohledává k systémům a datům, které potřebuje. Přísnější cíle stojí víc, takže BIA je to, co vám brání pozlatit triviální službu a nedostatečně chránit kritickou.

### Zálohujte správně: pravidlo 3-2-1, neměnnost a testování

Zálohy jsou podlahou pod každou strategií obnovy a většina organizací je dělá hůř, než si myslí. Řiďte se disciplínou [zálohování](https://en.wikipedia.org/wiki/Backup) známou jako **pravidlo 3-2-1**: uchovávejte aspoň tři kopie dat, na dvou různých médiích nebo systémech, z toho jednu mimo lokalitu. Moderní hrozby přidávají další dva požadavky. Uchovávejte aspoň jednu kopii **neměnnou** (zapiš jednou, po dobu uchovávání nesmazatelnou) a ideálně **offline nebo fyzicky oddělenou**, protože ransomware dnes záměrně šifruje nebo maže dosažitelné zálohy dřív, než se ohlásí. Především testujte obnovu podle plánu. Netestovaná záloha není záloha, je to neověřený předpoklad a selhání, která při cvičení najdete (poškozené archivy, chybějící šifrovací klíče, zálohy nesprávného svazku), jsou přesně ta, která by vás při skutečné události položila.

### Zvolte strategii DR na spektru ceny a rychlosti

Strategie DR směňují peníze za rychlost obnovy a měli byste volit po systémech podle RTO a RPO, ne kupovat jednu úroveň pro všechno. Spektrum kotví čtyři vzory. **Zálohování a obnova** je nejlevnější a nejpomalejší: při havárii stavíte znovu ze záloh s RTO v hodinách až dnech. **Pilot light** (zapálený hořáček) udržuje minimální jádro (replikující se databáze, základní konfiguraci) teplé, ale zmenšené, připravené k rozšíření. **Warm standby** (teplá záloha) provozuje menší stále zapnutou kopii celého stacku, kterou při převzetí zvětšíte, čímž zkrátíte RTO na minuty. **Multi-site active-active** (aktivní ve více lokalitách) provozuje plnou kapacitu ve dvou a více lokalitách obsluhujících živý provoz a dává RTO blízké nule za nejvyšší cenu a složitost. Úroveň slaďte s číslem, které podepsal byznys, a neplaťte ceny active-active za systém, který snese pilot light.

### Replikujte data s vědomím kompromisu konzistence

Rychlost obnovy závisí na tom, jak aktuální jsou data v záloze, a zde dědíte těžké problémy [distribuovaných systémů](https://en.wikipedia.org/wiki/Distributed_computing) (kapitola 3.3). **Synchronní replikace** potvrdí každý zápis ve druhé lokalitě, než ho potvrdí volajícímu, a dává RPO blízko nule za cenu přidané latence zápisu a tvrdého limitu vzdálenosti. **Asynchronní replikace** potvrzuje místně a změny odesílá potom, takže je rychlá a geograficky flexibilní, ale zanechává okno zpoždění replikace, o které při převzetí přijdete. Volná volba neexistuje: silnější konzistence stojí latenci, slabší stojí data. Rozhodujte po datových úložištích podle jejich RPO a znejte své typické zpoždění replikace, protože to zpoždění je vaším skutečným RPO ve špatný den, ne číslo v návrhovém dokumentu.

### Stavte znovu z kódu pomocí infrastruktury jako kódu

Prostředí, které jste zřídili ručně, spolehlivě neobnovíte, protože si nikdo nepamatuje každé kliknutí. Definujte prostředí jako [infrastrukturu jako kód](https://en.wikipedia.org/wiki/Infrastructure_as_code) (kapitola 8.2), aby celý stack šel znovu vytvořit ze zdroje ve správě verzí do známého dobrého stavu. To mění obnovu z archeologického projektu v opakovatelný běh pipeline, udržuje záložní region poctivým (méně se rozjíždí, když jsou oba stavěné ze stejného kódu) a dává čistý způsob, jak po kompromitaci postavit obnovovací infrastrukturu v čerstvém účtu nebo regionu. Kód, odkazy na tajemství a runbooky uchovávejte někde, co přežije ztrátu primárního prostředí.

### Zmapujte závislosti dřív, než je budete potřebovat

Systémy selhávají v sítích, ne izolovaně, a obnova uvázne na závislosti, na kterou jste zapomněli. Zmapujte, co každý kritický systém potřebuje k funkci: služby proti proudu, DNS, identitu a autentizaci, certifikační autority, fronty zpráv a API a poskytovatele SaaS třetích stran. Zaznamenejte pořadí obnovy, protože spustit aplikaci dřív než její databázi nebo poskytovatele identity jen způsobí druhý výpadek. Zvláštní pozornost věnujte vnějším dodavatelům, protože vaše obnova je omezena jejich a do ní možná nevidíte. Toto mapování se přímo váže na odolnost a postupné zhoršování služby (kapitola 3.5): čím méně tvrdých závislostí systém má, tím rychleji se vrátí.

### Testujte obnovu jako praxi, ne jako událost

Plán DR, který jste neprocvičili, je fikce. Postavte žebřík testů. **Stolní cvičení** (tabletop) provede tým scénářem na papíře, aby odhalil mezery v rolích, rozhodnutích a komunikaci. **Herní den** vstříkne skutečné řízené selhání do prostředí podobného živému. **Úplné cvičení převzetí** skutečně přepne na záložní lokalitu a provozuje ji. Provádějte je v rytmu, scénáře střídejte (včetně ztráty klíčového člověka nebo dodavatele) a výsledek měřte: zachyťte **skutečné RTO a RPO**, kterých jste dosáhli, a porovnejte je s cílem. Mezera mezi naměřenou a slíbenou obnovou je nejpoctivější metrikou spolehlivosti, kterou vlastníte, a její uzavření je celým smyslem cvičení.

### Kyberobnovu plánujte jako samostatný scénář

Ransomware a destruktivní kyberútoky bortí předpoklady běžného DR, proto s nimi zacházejte zvlášť. Při přírodní katastrofě jsou data jinde neporušená; při události s [ransomwarem](https://en.wikipedia.org/wiki/Ransomware) jsou data a často i zálohy zbraní a obnovovací prostředí samo může být kompromitované. Naplánujte **obnovu v čisté místnosti**: izolované důvěryhodné prostředí, kde obnovíte z neměnných kopií, prohledáte je na stopy průniku a znovu vybudujete identitu a přihlašovací údaje, než cokoli znovu připojíte. Vězte, která záloha je váš poslední známý čistý bod, a počítejte s tím, že jeho nalezení vyžaduje forenzní čas, který vaše běžné RTO nikdy nerozpočtovalo. Zde si neměnné offline kopie vydělají na sebe a těsně se to váže na řízení incidentů (kapitola 9.3) a na povinnosti souladu a správy při řešení úniků (kapitola 4.6).

## Kompromisy: výhody a nevýhody

| Strategie DR | Výhody | Nevýhody |
|---|---|---|
| Zálohování a obnova | Nejlevnější; jednoduché; nízké průběžné náklady | Pomalé RTO (hodiny až dny); větší RPO |
| Pilot light | Nízké náklady; jádrová data teplá a připravená | Ruční zvětšení; obnova stále trvá |
| Warm standby | Rychlé RTO (minuty); celý stack ověřený | Průběžné náklady běžícího druhého prostředí |
| Multi-site active-active | RTO blízko nule; žádné selhání jediné lokality | Nejvyšší cena a složitost; konzistence je těžká |
| Synchronní replikace | RPO blízko nule | Latence zápisu; omezená vzdáleností; těsnější vazba |
| Asynchronní replikace | Rychlá, flexibilní, geograficky volná | Okno ztráty dat rovné zpoždění replikace |

Ústředním napětím je, že rychlost obnovy i čerstvost dat stojí peníze a složitost a ani jedno není zadarmo v žádné úrovni. Řešte to po systémech, ne po organizaci: nechte analýzu dopadu na podnikání přidělit každému kritickému systému RTO a RPO a pak kupte přesně tu strategii, která je splní. Utratit peníze na active-active za reportovací nástroj znamená připravit o ně knihu, která je potřebovala, a opak je nedbalost. Disciplínou je sladit výdaj s číslem, které vlastní byznys, a toto sladění přezkoumávat, jak se mění důležitost systémů.

## Otázky k diskusi s týmem

1. **Jaká jsou RTO a RPO pro každý z vašich kritických systémů a kdo je v byznysu podepsal?** Vymyslelo-li tato čísla samo inženýrství, jsou to odhady a odhady se financují buď příliš štědře, nebo vůbec. Cílová doba a cílový bod obnovy by měly vypadnout z analýzy dopadu na podnikání, která řadí procesy podle ceny jejich narušení, takže kniha dostane minuty a interní wiki den. Přineste současné rozvrstvení a zeptejte se, zda by člověk odpovědný za každý obchodní proces skutečně přijal ztrátu dat a výpadek, na které jste navrhli. U velké organizace tento rozhovor brání drahé chybě chránit všechno stejně, což nechrání dobře nic. Neumí-li čísla jmenovat nikdo mimo inženýrství, cíle zatím nemáte, máte naděje.

2. **Kdy jste naposled provedli skutečnou obnovu a změřili jste skutečné RTO a RPO, kterých jste dosáhli?** Záloha, kterou jste nikdy neobnovili, je neověřený předpoklad a způsoby selhání, které vás zabijí (poškozené archivy, ztracené šifrovací klíče, snímek nesprávného svazku, závislost, která nenaběhne), se vynoří jen, když to zkusíte. Přineste datum a výsledek posledního úplného cvičení převzetí, ne posledního stolního, a mezeru mezi obnovou, které jste dosáhli, a tou, kterou jste slíbili. U velkého týmu jedna úspěšná obnova jednoho systému neprokazuje ostatní, proto se ptejte, jaký podíl kritických systémů byl v uplynulém roce obnoven od začátku do konce. Naměřená mezera je vaše nejpoctivější číslo spolehlivosti, a neumíte-li ho uvést, je váš plán fikcí, dokud se neprokáže opak.

3. **Kdyby dnes v noci ransomware zašifroval produkci a dosáhl na zálohy, která je vaše poslední známá čistá kopie a kde byste stavěli znovu?** Běžná obnova po havárii předpokládá, že data jsou jinde v bezpečí, a destruktivní kyberútok bortí právě tento předpoklad tím, že z dat a záloh udělá zbraň. Ptejte se, zda je aspoň jedna kopie zálohy neměnná a offline, jak byste identifikovali poslední čistý bod obnovy a odkud by se vzala důvěryhodná čistá místnost, když je sama produkce kompromitovaná. Tento scénář potřebuje forenzní čas, který vaše běžné RTO nikdy nerozpočtovalo, proto přineste poctivý odhad, jak dlouho nalezení čistého bodu skutečně trvá. Pro podnikové a státní týmy je to také událost souladu (kapitola 4.6) se souběžně běžícími lhůtami oznámení úniku. Je-li odpovědí „obnovili bychom nejnovější zálohu“, na toto jste neplánovali vůbec.

4. **Který z vašich systémů platí za úroveň obnovy, kterou jeho analýza dopadu neospravedlňuje, a který je nebezpečně nedostatečně chráněn?** Rychlost obnovy i čerstvost dat stojí peníze v každé úrovni, takže plošná politika buď plýtvá rozpočtem na active-active pro reportovací nástroj, nebo připraví o prostředky platební knihu, která je opravdu potřebovala. Protilehlý tah je skutečný: jedna standardní úroveň je pro mnoho týmů mnohem jednodušší na provoz, zatímco rozvrstvení po systémech sladí výdaj s hodnotou, ale vyžaduje průběžnou péči, jak se mění důležitost systému. Přineste současnou strategii DR pro každý kritický systém, RTO a RPO, na které míří, měsíční náklady jeho zálohy a replikace a datum, kdy se rozvrstvení naposledy přezkoumalo proti čerstvé analýze dopadu. V podnikovém nebo státním prostředí se nesladěná úroveň násobí napříč regiony a audit bude chtít, abyste obhájili jak vynaložené peníze, tak přijatou expozici, takže nevysvětlený účet za active-active a nechráněná kritická služba se hájí stejně těžko.

5. **Znáte skutečně pořadí obnovy svých kritických systémů a jak moc vaše obnova závisí na dodavatelích, které nemůžete otestovat?** Systémy selhávají v sítích, ne izolovaně, a obnova uvázne na závislosti, kterou nikdo nezmapoval: spusťte aplikaci dřív než její databázi, poskytovatele identity nebo DNS a jen vyrobíte druhý výpadek. Mapování závislostí je úmorné a mapa zastarává, ale alternativou je objevovat pořadí obnovy naživo během převzetí, a koncentrační riziko u hrstky poskytovatelů SaaS zůstává neviditelné, dokud neselžou společně a neomezí vaši obnovu na tu svou. Přineste aktuální mapu závislostí, zdokumentovanou posloupnost obnovy a seznam vnějších dodavatelů s jejich deklarovanými závazky obnovy a s tím, zda jste některý z nich kdy ověřili. U velké nebo veřejné organizace jsou kontinuita dodavatelů a koncentrační riziko stále častěji starostí zadávání i regulace, takže tyto povinnosti obnovy patří do smlouvy v auditovatelné podobě, ne do marketingu dodavatele.

6. **Kdybyste dnes v noci obnovili každý server, běžel by byznys dál a kdo smí vyhlásit havárii?** Obnova po havárii obnovuje IT, ale kontinuita provozu udržuje organizaci funkční: lidi, komunikaci, mzdy a rozhodnutí, která závisejí na tom, že někdo má pravomoc je učinit. Můžete obnovit každý systém, a přesto selhat u zákazníků, když nikdo nevěděl, kdo smí vyhlásit havárii nebo jak se dostat k lidem, když jsou mimo provoz i běžné kanály. Inženýrství vlastní obnovu, ale kontinuita zahrnuje správu budov, HR, komunikaci a nástupnictví vedení a tyto švy mezi útvary jsou přesně místa, kde plán potichu hnije. Přineste pravomoc k vyhlášení a eskalační řetěz, záložní komunikační plán, jmenované nástupce a náhradní pracoviště a datum, kdy byznys (nejen IT) plán naposledy procvičil. Státní správa nese zákonnou povinnost kontinuity provozu se jmenovanými nástupci a základními funkcemi a podniky čelí regulatorním povinnostem kontinuity, takže obojí se soudí podle toho, zda špatný den přežije byznys, nejen servery.

## Pohled podle sektoru

**Startup.** S maličkým týmem a krátkou přistávací dráhou si nemůžete dovolit horký druhý region, proto buďte promyšlení u levných částí, které vás přesto zachrání. Stanovte jednu poctivou úroveň obnovy, dodržujte pravidlo 3-2-1 s automatickými snímky a aspoň jednou neměnnou kopií, kterou vlastní administrátoři nemohou smazat, a celé prostředí držte jako infrastrukturu jako kód, abyste ho mohli znovu postavit ze zdroje. Propracovaný plán vynechte a místo toho každé čtvrtletí proveďte jednu skutečnou obnovu do zkušebního prostředí, protože jediné stopované cvičení vás naučí víc než šanon, který nikdo nečte.

**Malá firma.** Bez vyhrazeného specialisty na kontinuitu a s těsným rozpočtem berte obnovu jako něco, co kupujete, ne stavíte. Opřete se o spravované zálohování, snímky a meziregionální replikaci poskytovatele cloudu místo vlastní infrastruktury DR a volte dodavatele, jejichž zálohy jsou neměnné a jejichž proces obnovy skutečně umíte spustit sami. Celé cvičení rámujte kolem dvou otázek, na které odpovíte bez specialisty: o kolik dat můžeme přijít a jak dlouho můžeme stát, a jedné obnově věřte, až ji ověříte.

**Podnik.** V měřítku je problémem portfoliová správa napříč mnoha týmy: analýza dopadu na podnikání, která každé službě přidělí RTO a RPO, strategie obnovy rozvrstvené od zálohování a obnovy po active-active a centrální pohled na závislosti proti proudu i na dodavatelích včetně koncentračního rizika. Náklady na zálohu, replikaci a neměnné kopie rozpočtujte výslovně, úplná převzetí pod dohledem regulátora provádějte v rytmu a skutečnou obnovu proti cíli měřte jako sledovanou metriku spolehlivosti. Kyberobnovu udržujte jako samostatný program s neměnnými kopiemi v trezoru a runbookem čisté místnosti, testovaný nezávisle na cvičeních přírodních katastrof.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí každou volbu a kontinuita je často zákonnou povinností, ne volbou. Vybudujte program kontinuity provozu, který identifikuje základní funkce, seřadí jejich obnovu a jmenuje nástupce a náhradní pracoviště, aby rozhodnutí nikdy neuvázla pro nedostatek oprávněné osoby, a slaďte ho s uznávanými doporučeními, jako je NIST SP 800-34 na podporu povinností podle FISMA. Uchovávejte fyzicky oddělené zálohy, definujte infrastrukturu jako kód pro obnovu v alternativním regionu a provádějte roční úplné cvičení plus stolní cvičení ransomwaru, jejichž naměřené výsledky hlásíte dozorovým orgánům jako doklad, že základní služby přežijí.

## Příklady

**Startup.** Dvanáctičlenná firma SaaS si horký druhý region dovolit nemůže, proto je promyšlená v levných částech. Stanoví jednu poctivou úroveň: RTO čtyři hodiny, RPO patnáct minut pro zákaznickou databázi. Řídí se pravidlem 3-2-1 s automatickými snímky, jedna kopie se replikuje do druhého cloudového regionu a jedna neměnná kopie má uzamčené okno uchovávání, které ani vlastní administrátoři nemohou smazat. Celé prostředí je infrastruktura jako kód (kapitola 8.2), takže ze zdroje postaví čerstvý stack. Jednou za čtvrtletí provede v pátek odpoledne skutečnou obnovu do zkušebního prostředí, stopuje ji a sepíše krátkou poznámku. První cvičení trvalo devět hodin a odhalilo chybějící krok migrace; díky opravě trvalo další tři.

**Podnik.** Nadnárodní banka funguje pod regulatorními požadavky na obnovu, které nařizují testovanou kontinuitu kritických služeb. Pro svou core bankingovou platformu provozuje warm standby ve druhém regionu se synchronní replikací v rámci páru ve stejné metropolitní oblasti pro RPO blízko nule a s asynchronní replikací do vzdáleného regionu pro přežití regionální katastrofy. Analýza dopadu přidělí každé službě RTO a RPO a centrální tým mapuje závislosti proti proudu, včetně dvou poskytovatelů SaaS označených jako koncentrační riziko. Dvakrát ročně provede úplné převzetí pod dohledem regulátora, změří skutečnost proti cíli a mezery zavede do dalšího cyklu. Samostatný program kyberobnovy udržuje neměnné kopie v trezoru a runbook čisté místnosti, testované nezávisle na cvičeních přírodních katastrof.

**Státní správa.** Národní úřad vyplácející dávky udržuje program kontinuity provozu (COOP) postavený tak, aby udržel základní funkce během jakéhokoli narušení. Podle praxe [kontinuity provozu](https://en.wikipedia.org/wiki/Continuity_of_Operations) a doporučení NIST SP 800-34 pro havarijní plánování, které podporuje jeho povinnosti podle FISMA, identifikuje základní funkce, seřadí jejich obnovu a jmenuje nástupce a náhradní pracoviště, aby rozhodnutí nikdy neuvázla pro nedostatek oprávněné osoby. Systémy pro občany mají zdokumentované RTO a RPO, zálohy dodržují pravidlo 3-2-1 s fyzicky oddělenými kopiemi a infrastruktura je definována jako kód pro obnovu v alternativním regionu. Roční úplné cvičení plus stolní cvičení scénáře ransomwaru testují plán proti naměřené obnově a výsledky se hlásí dozorovým orgánům jako doklad, že základní služby přežijí špatný den.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost DR a kontinuity je odvrácená katastrofa, kterou je skutečně těžké ocenit, dokud ji nepotřebujete, a bolestně konkrétní, když ano. Rámujte to jako řízení rizik: očekávaná cena narušení je jeho pravděpodobnost krát dopad a dopad u velké organizace sahá od ztracených tržeb za hodinu výpadku přes regulatorní sankce a náklady oznámení úniku po reputační škodu, která přežije výpadek. Jediná neobnovitelná událost s ransomwarem ukončila existenci firem a ve veřejném sektoru vyřadila základní služby občanům na týdny. Proti tomu jsou náklady otestované schopnosti obnovy skromné a poznatelné.

Celkové náklady vlastnictví (TCO) jsou skutečné a průběžné: záložní infrastruktura, šířka pásma replikace, úložiště záloh (znásobené neměnnými a offline kopiemi) a inženýrský čas na budování automatizace a provádění cvičení. Právě proto rozvrstvujte podle RTO a RPO, místo abyste všude kupovali active-active, takže výdaj sleduje hodnotu každého systému, ne plošnou politiku. Abyste přesvědčili vedení, přeložte plán do jeho jazyka: toto je výpadek a ztráta dat, které dnes přežijeme, toto je mezera k cílům, toto stojí její uzavření a toto je expozice, když to neuděláme. Nejpřesvědčivějším artefaktem je naměřené cvičení, protože obnova, kterou jste předvedli, je číslo, kterému vedení může věřit, a netestovaný plán je přítěž převlečená za aktivum.

## Antivzory a úskalí

- **Netestované zálohy.** Obnova, kterou jste nikdy neprovedli, je naděje; právě při cvičení najdete poškození, chybějící klíč a nesprávný svazek.
- **Zálohy dosažitelné z produkce.** Umí-li ransomware zašifrovat nebo smazat vaše zálohy, máte jednu kopii, ne tři. Jednu držte neměnnou a offline.
- **Jedno RTO a RPO pro všechno.** Plošné úrovně přechraňují triviální a podchraňují kritické; rozvrstvujte z analýzy dopadu na podnikání.
- **Záměna DR a BCP.** Obnovit každý server, zatímco nikdo neví, kdo vyhlašuje havárii nebo jak se dostat k lidem, je obnovený systém a selhaný byznys.
- **Ručně postavená obnovovací prostředí.** Infrastruktura, kterou neumíte znovu postavit z kódu, se rozjíždí a rozjetí se zjistí uprostřed převzetí.
- **Ignorované závislosti.** Obnova aplikace dřív než její databáze, poskytovatele identity nebo DNS jen vyrobí druhý výpadek.
- **Hniloba plánu.** Šanon napsaný jednou a nikdy neprocvičený popisuje systém, který už neexistuje.
- **Slepá místa u dodavatelů.** Vaše obnova je omezena obnovou kritických dodavatelů a koncentrační riziko je neviditelné, dokud neselžou společně.

## Model zralosti

- **Úroveň 1, Zahájení:** Obnova je ad hoc a reaktivní. Zálohy mohou běžet, ale obnovy se netestují. Neexistují dohodnuté RTO ani RPO ani analýza dopadu na podnikání a obnova se během incidentu improvizuje. Vážná ztráta dat nebo ransomware by nejspíš byly neobnovitelné.
- **Úroveň 2, Rozvoj:** Základní praxe existují, ale napříč týmy nekonzistentně. Některé kritické systémy mají zálohy podle pravidla 3-2-1 a zdokumentované RTO a RPO pro nejdůležitější služby a existuje základní plán DR s občas testovanými obnovami. Pokrytí je částečné, závislosti nezmapované, cvičení ad hoc a disciplína jednoho týmu neznamená disciplínu dalšího.
- **Úroveň 3, Standardizace:** Praxe obnovy je zdokumentovaná a vynucovaná v celé organizaci. Analýza dopadu na podnikání pohání rozvrstvené RTO a RPO napříč systémy, strategie obnovy odpovídají těmto úrovním, prostředí jsou infrastruktura jako kód, závislosti a pořadí obnovy jsou zmapované a plánovaná cvičení (stolní, herní den a převzetí) probíhají v definovaném rytmu. Plán kyberobnovy s neměnnými offline kopiemi je zdokumentovaný a uplatňovaný konzistentně, místo aby se ponechal jednotlivým týmům.
- **Úroveň 4, Řízení:** Obnova se měří a řídí proti základním hodnotám. Každé cvičení zachycuje skutečně dosažené RTO a RPO a sleduje mezeru k cíli a metriky jako míra úspěšnosti obnovy, podíl kritických systémů obnovených od začátku do konce za uplynulý rok, pokrytí a neměnnost záloh a sledované zpoždění replikace jako skutečné RPO se vykazují na dashboardech. Odchylky spouštějí akci, rozvrstvení se znovu odvozuje z dat o skutečném využití systémů a rozhodnutí o spuštění se opírají o doklady, ne o čísla na slajdu.
- **Úroveň 5, Orchestrace:** Obnova se průběžně zlepšuje, je integrovaná napříč organizací a adaptivní. Převzetí a obnovy v čisté místnosti po kyberútoku se nacvičují jako rutina, riziko dodavatelů a koncentrace se aktivně řídí a kontinuita je integrovaná se spolehlivostí (kapitola 9.1) a reakcí na incidenty (kapitola 9.3), takže se organizace předvídatelně zotavuje ze selhání, která nikdy neviděla, a svůj postoj k obnově znovu vymezuje, jak se posouvá krajina systémů a obraz hrozeb.

## Náměty k diskusi

1. Který z vašich kritických systémů nebyl nikdy obnoven od začátku do konce a co by stálo dokázat, že to jde?
2. Kdybyste na celý den ztratili primární cloudový region, které obchodní procesy se zastaví a v jakém pořadí byste systémy vraceli?
3. Jak velká část vaší obnovy závisí na dodavatelích, jejichž vlastní obnovu nevidíte ani netestujete?
4. Kde platíte za úroveň obnovy, kterou analýza dopadu neospravedlňuje, a kde chráníte nedostatečně?
5. Kdyby dnes v noci byly vaše zálohy dosažitelné a zašifrované, který je váš skutečně poslední známý čistý bod obnovy?
6. Jaká je poctivá mezera mezi slíbenými RTO a RPO a těmi, které vaše poslední cvičení skutečně dosáhlo?

## Hlavní poznatky

- **Kontinuita je cíl; obnova je prostředek.** Plánování kontinuity udržuje organizaci v chodu; obnova po havárii obnovuje IT systémy, na nichž závisí.
- **Všechno řídí RTO a RPO** a obojí vychází z analýzy dopadu na podnikání, ne z inženýrských odhadů. Systémy rozvrstvěte, místo abyste všechny chránili stejně.
- **Netestovaná záloha není záloha.** Dodržujte pravidlo 3-2-1, proti ransomwaru uchovávejte aspoň jednu neměnnou offline kopii a obnovy testujte podle plánu.
- **Strategii DR slaďte s číslem:** zálohování a obnova, pilot light, warm standby nebo active-active, zvolené podle RTO a RPO každého systému.
- **Replikace směňuje konzistenci za čerstvost** (kapitola 3.3); vaše skutečné RPO je zpoždění replikace, ne návrhový dokument.
- **Stavte znovu z kódu** pomocí infrastruktury jako kódu (kapitola 8.2) a zmapujte závislosti dřív, než je budete potřebovat.
- **Testujte stolními cvičeními, herními dny a úplnými převzetími** a měřte skutečné proti cílovému RTO a RPO.
- **Kyberobnovu plánujte zvlášť** s obnovou v čisté místnosti a celou praxi navažte na spolehlivost (kapitola 9.1), reakci na incidenty (kapitola 9.3) a soulad (kapitola 4.6).

## Reference a další četba

- ISO 22301, *Security and resilience: Business continuity management systems: Requirements* (the international standard for BCP).
- National Institute of Standards and Technology, *SP 800-34 Rev. 1: Contingency Planning Guide for Federal Information Systems* (RTO, RPO, and recovery strategies for government systems).
- National Institute of Standards and Technology, *SP 800-61 Rev. 2: Computer Security Incident Handling Guide* (incident and cyber-recovery handling).
- U.S. Federal Emergency Management Agency, *Continuity Guidance Circular* and federal COOP guidance (essential functions and continuity of operations).
- Federal Financial Institutions Examination Council (FFIEC), *Business Continuity Management* booklet (regulatory recovery expectations for financial institutions).
- Betsy Beyer, Chris Jones, Jennifer Petoff, Niall Richard Murphy, eds., *Site Reliability Engineering: How Google Runs Production Systems* (reliability and disaster testing).
- Kelly Shortridge and Aaron Rinehart, *Security Chaos Engineering* (deliberately exercising failure and recovery).
- Cybersecurity and Infrastructure Security Agency (CISA), *#StopRansomware Guide* (ransomware prevention and recovery practice).
