# 3.9 Systémové inženýrství

## Přehled a motivace

[Systémové inženýrství](https://en.wikipedia.org/wiki/Systems_engineering) je disciplína inženýrství celého složitého systému od začátku do konce, aby všechny jeho části spolupracovaly na splnění skutečné potřeby. Částí je mnohem víc než jen software. Moderní systém obvykle kombinuje software, hardware, lidi, data a procesy a musí fungovat v neuspořádaném skutečném světě. Systémové inženýrství udržuje všechny tyto části v souladu po celý život systému.

Od softwarové architektury se liší. Softwarová architektura (kapitola 3.1) rozhoduje, jak jsou softwarové komponenty strukturovány a jak spolu komunikují. Systémové inženýrství sedí o úroveň výš. Ptá se, co musí systém jako celek dělat, jak si software, hardware a lidští operátoři rozdělí práci a jak prokážete, že hotová věc funguje. Jeho profesním domovem je [INCOSE](https://en.wikipedia.org/wiki/International_Council_on_Systems_Engineering), Mezinárodní rada pro systémové inženýrství, a jeho kotevním standardem je [ISO/IEC/IEEE 15288](https://en.wikipedia.org/wiki/ISO/IEC_15288), který definuje procesy životního cyklu systému.

To záleží pro velké podnikové a státní programy, protože jejich systémy jsou velké, dlouho žijící a kritické pro bezpečnost nebo pro poslání. Obranná platforma, systém řízení letového provozu nebo družicová konstelace mísí zakázkový hardware, díly třetích stran, vestavěný a cloudový software a lidské operátory a žádný jednotlivý tým nedrží celek v hlavě. Často také stavíte [systém systémů](https://en.wikipedia.org/wiki/System_of_systems): mnoho nezávislých systémů, každý sám užitečný, které musí spolupracovat, aby přinesly větší schopnost.

Tato kapitola souvisí s požadavky na software (kapitola 2.8), základy architektury (kapitola 3.1), modely a metodami softwaru (kapitola 2.12), interoperabilitou a otevřenými standardy (kapitola 3.8) a řízením projektů (kapitola 10.6).

## Klíčové zásady

- **Inženýrujte celek, ne části.** Systém uspěje nebo selže jako celek, takže izolovaná optimalizace jednoho podsystému může celek zhoršit.
- **Sledujte životní cyklus.** Systém má život od prvního konceptu po konečné vyřazení. Plánujte jej celý, ne jen stavbu.
- **Dohledávejte každý požadavek.** Každá potřeba by měla být namapována na požadavek, prvek návrhu a test. Co nedohledáte, neprokážete.
- **Spravujte rozhraní záměrně.** Většina selhání vzniká na hranicích mezi částmi, takže si rozhraní zaslouží výslovné vlastnictví a řízení.
- **Verifikujte a validujte odděleně.** Postavit věc správně (verifikace) a postavit správnou věc (validace) jsou různé otázky a potřebujete obě odpovědi.
- **Počítejte s emergentním chováním.** Spojením částí vzniká chování, které žádná jednotlivá část neukazuje. Něco z toho je smyslem a něco nepříjemným překvapením.
- **Hardware a software navrhujte společně.** Když jsou oba zakázkové, rozhodnutí v jednom omezuje druhé, proto je plánujte společně.

## Doporučení

### Řiďte celý životní cyklus systému

Zacházejte se systémem jako s něčím, co má celý život, a plánujte každou fázi. Běžný životní cyklus vede přes: **koncept** (porozumění potřebě a zkoumání možností), **požadavky** (přesné vyjádření, co musí systém dělat), **návrh** (rozhodnutí o architektuře a částech), **integraci** (spojení částí), **verifikaci a validaci** (prokázání, že funguje a je to správný systém), **provoz** (provozování a údržbu) a **vyřazení** (bezpečné vyřazení včetně dat a likvidace). ISO/IEC/IEEE 15288 vám k tomu dává procesní rámec. Fáze nemusí být tuhým vodopádem; můžete iterovat, prototypovat a dodávat přírůstky. Podstatné je, že vědomě řešíte každou fázi, včetně drahých pozdních, které rané plány často ignorují.

### Zachyťte potřeby zainteresovaných stran a alokujte požadavky s dohledatelností

Začněte u lidí, kterým na systému záleží: uživatelů, operátorů, vlastníků, regulátorů a veřejnosti. Sbírejte jejich **potřeby** srozumitelným jazykem a pak je proměňte v inženýrské **požadavky**, které jsou konkrétní a testovatelné (viz kapitola 2.8). Následuje **alokace požadavků**: přiřazení každého systémového požadavku konkrétnímu podsystému, abyste věděli, která část za jeho splnění odpovídá. Udržujte **[matici dohledatelnosti](https://en.wikipedia.org/wiki/Requirements_traceability)**, živý záznam, který propojuje každou potřebu s jejím požadavkem, s prvkem návrhu, který ji uspokojuje, a s testem, který ji ověřuje. Umožňuje vám v kterémkoli okamžiku prokázat, že je každá potřeba pokryta a každá část existuje z nějakého důvodu.

### Spravujte rozhraní výslovně

Rozhraní jsou místa, kde se části setkávají a kde se systémy nejčastěji lámou. Rozhraním může být fyzický konektor, síťový protokol, datový formát nebo lidský postup. Pro každé napište **dokument řízení rozhraní** (ICD): dohodnutou specifikaci toho, jak přesně se dvě části spojují a vyměňují informace. Dejte každému rozhraní na každé straně jasného vlastníka. Opora o sdílené, publikované specifikace místo jednorázových konektorů integraci výrazně usnadňuje, což je argument pro interoperabilitu v kapitole 3.8. Kde můžete, zafixujte rozhraní brzy, protože pozdní změna se rozvlní do každé části, která se ho dotýká.

### Integrujte a pak verifikujte a validujte

**Systémová integrace** spojuje podsystémy ve fungující celek, obvykle po stupních, ne najednou, abyste problémy našli, dokud jsou malé. Po integraci následuje **[verifikace a validace](https://en.wikipedia.org/wiki/Verification_and_validation)** (V&V), dvě odlišné kontroly. **Verifikace** se ptá: postavili jsme systém správně, tedy splňuje stanovené požadavky? Verifikujete inspekcí, analýzou, demonstrací a testem. **Validace** se ptá: postavili jsme správný systém, tedy splňuje skutečné potřeby zainteresovaných stran při skutečném použití? Systém může projít verifikací (splňuje specifikaci), a přesto neprojít validací (specifikace byla špatná). Obojí plánujte brzy a požadavky a rozhraní pište tak, aby je vůbec bylo možné ověřit.

### Přijměte systémové inženýrství založené na modelech

Tradiční systémové inženýrství produkovalo hory dokumentů, které se rozcházely. **[Systémové inženýrství založené na modelech](https://en.wikipedia.org/wiki/Model-based_systems_engineering)** (MBSE) nahrazuje tuto hromadu jediným sdíleným formálním modelem systému, z něhož se generují pohledy a zprávy. Běžným modelovacím jazykem je **[SysML](https://en.wikipedia.org/wiki/Systems_Modeling_Language)** (Systems Modelling Language), grafický jazyk pro popis požadavků, struktury, chování a omezení systému. Protože vše žije v jednom propojeném modelu, změna se projeví všude a dohledatelnost se stává dotazem místo ručního honu. MBSE souvisí s myšlenkami o modelování z kapitoly 2.12. Přijímejte ho postupně, počínaje nejrizikovějšími částmi, kde se sdílený model vyplatí nejrychleji.

### Uplatňujte systémové myšlení na emergentní chování

Praktikujte [systémové myšlení](https://en.wikipedia.org/wiki/Systems_thinking): uvažujte o celku a o vztazích mezi částmi, ne jen o částech po jedné. Tak předvídáte **[emergentní chování](https://en.wikipedia.org/wiki/Emergence)**: vlastnosti, které se objeví, jen když se části spojí, a které žádná jednotlivá část neukazuje. Dobrá emergence bývá smyslem systému (hejno dronů pokryje oblast, kterou by žádný jednotlivý dron nedokázal). Špatná emergence je překvapivé selhání (dva bezpečné podsystémy se vzájemně ovlivní a vytvoří nebezpečný stav). Ze systému, který jste nikdy nemodelovali, emergenci neotestujete, proto použijte simulaci a strukturovanou analýzu nebezpečí, abyste ji našli před provozem.

### Navrhujte hardware a software společně

Když systém obsahuje zakázkový hardware, inženýrujte hardware a software společně; tato praxe se nazývá **[společný návrh hardwaru a softwaru](https://en.wikipedia.org/wiki/Hardware/software_co-design)**. Rozhodnutí se vzájemně vážou: hardware stanoví limity časování, paměti a energie, v nichž software musí žít, a potřeby softwaru utvářejí, co musí hardware poskytnout. Harmonogram také řídí dlouhé dodací lhůty hardwaru. Brzy rozhodněte, které funkce žijí v hardwaru a které v softwaru, a toto rozdělení přehodnocujte, jak se objevují omezení.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody / cena |
|---|---|---|
| Plná přísnost systémového inženýrství | Méně pozdních překvapení, silná dohledatelnost, bezpečnější a auditovatelné | Vysoké počáteční náklady, pomalejší start, těžký proces |
| Lehký / čistě softwarový přístup | Rychlý, levný, flexibilní pro malý rozsah | Hroutí se u velkých víceoborových systémů, míjí rozhraní a emergenci |
| Založený na modelech (MBSE) | Jediný zdroj pravdy, snadná dohledatelnost, konzistentní pohledy | Náklady na nástroje a školení, změna kultury, křivka učení |
| Systémové inženýrství založené na dokumentech | Známé, nízké náklady na nástroje, snadné sdílení | Dokumenty se rozcházejí, dohledatelnost je ruční a chybová |

Základním kompromisem je přísnost versus rychlost. Plné systémové inženýrství přesouvá úsilí dopředu do konceptu, požadavků a práce na rozhraních. Toto úsilí se mnohonásobně splatí u velkých, dlouho žijících, bezpečnostně kritických systémů, kde vada nalezená v provozu může stát tisíckrát víc než tatáž vada nalezená v požadavcích. U malého, krátce žijícího, čistě softwarového produktu je tato přísnost přehnaná. Přizpůsobte váhu procesu velikosti, životnosti a riziku systému. Způsobem selhání je aplikovat návyky z jednorázových projektů na systém, který poběží třicet let a nese riziko ze skutečného světa.

## Otázky k diskusi s týmem

1. **Kde jste postavili přesně to, co požadovala specifikace, a přesto dodali špatný systém, a co by to zachytilo?** Verifikace (postavili jsme to správně) a validace (postavili jsme správnou věc) odpovídají na různé otázky a systém může projít všemi verifikačními testy, a přesto neprojít validací, protože samotná specifikace byla špatná. U velkých programů se obojí slévá do „testování“, takže nikdo nevaliduje proti skutečné potřebě provozovatele až pozdě, kdy oprava stojí tisíckrát víc než změna požadavku. Přineste minulý příklad, kdy dodaný systém splnil požadavky, a přesto minul skutečnou potřebu, a zeptejte se, jaká validační činnost (simulace se skutečnými operátory, raný prototyp v terénu) by to odhalila dřív. Obě kontroly plánujte od začátku a požadavky a rozhraní pište tak, aby je vůbec šlo ověřit. Toto rozlišení rozhoduje, kam vynaložíte vzácné revizní úsilí.

2. **Jak lovíte špatné emergentní chování dříve, než je systém v provozu, ne až potom?** Kombinace bezpečných podsystémů může vytvořit nebezpečné stavy, které žádná jednotlivá část nevykazuje, a ze systému, který jste nikdy nemodelovali, emergenci neotestujete. U programu kritického pro bezpečnost nebo poslání je právě překvapivá interakce ta, která někoho zraní nebo zmaří poslání, takže ji je třeba najít před živým provozem. Přineste svůj přístup k modelování celku (simulaci, strukturovanou analýzu nebezpečí, model SysML zachycující interakce) a zeptejte se, která chování napříč podsystémy jste skutečně prozkoumali a která jste jen předpokládali, že nenastanou. Dobrá emergence bývá smyslem systému a stojí za to k ní navrhovat; špatná emergence je selhání, proti němuž musíte inženýrovat. Pokud je vaší jedinou integrační strategií spojit části a sledovat, co se stane, plánujete objevit emergenci v produkci.

3. **Kdy musí být zafixována hardwarová rozhodnutí s dlouhou dodací lhůtou a jak tento termín řídí harmonogram softwaru?** Když systém obsahuje zakázkový hardware, musí se obojí navrhovat společně: čip stanoví stropy časování, paměti a energie, v nichž software žije, a dodací lhůty hardwaru často dominují celému harmonogramu. Týmy, které považují software za oddělitelný, optimalizují lokálně a pak se při integraci srazí s hardwarovými omezeními a ztratí měsíce. Přineste dodací lhůty hardwaru a datum, do kterého se musí rozhodnout o rozdělení funkcí mezi hardware a software, a toto rozdělení přehodnocujte, jak se objevují omezení, místo abyste je zafixovali naslepo. Čím dřív rozhodnete, které funkce žijí v křemíku a které v softwaru, tím méně drahých obratů vás čeká. Rozhraní mezi nimi si zaslouží dokument řízení rozhraní a vlastníka na každé straně, protože pozdní změna tam se rozvlní vším, co se ho dotýká.

4. **Dokážete dohledat jedinou potřebu zainteresované strany až k požadavku, prvku návrhu a testu, který ji prokazuje, a kdo toto propojení udržuje naživu?** Dohledatelnost je to, co vám umožňuje v kterémkoli okamžiku ukázat, že je každá potřeba pokryta a každá část existuje z nějakého důvodu, a přesto u velkého programu matice hnije v okamžiku, kdy ji nikdo nevlastní. Konkurující tah je skutečný: inženýři vnímají dohledatelnost jako byrokratickou režii a ručně udržovaná matice zastarává rychleji, než se mění návrh. Přineste jedno skutečné vlákno ze současného programu a zkuste je v místnosti projít od začátku do konce, od pojmenované potřeby zainteresované strany přes alokovaný požadavek k podsystému a prvku návrhu, který ji uspokojuje, až po ověřovací test, a poznamenejte, kde se řetězec přetrhne. Rozhodněte, kdo matici vlastní a zda by měla žít v modelu, kde je dohledatelnost dotazem, ne ručním honem. U podnikových a státních programů je matice také auditním artefaktem, který regulátoři a akviziční orgány požadují, takže přetržený řetězec nezpomaluje jen inženýrství; může zdržet certifikaci nebo platbu.

5. **Stojí vám přístup založený na modelech za náklady na nástroje a kulturu, nebo by se z něj stalo drahé ležící harampádí?** Systémové inženýrství založené na dokumentech je známé a levné na nástroje, ale jeho dokumenty se rozcházejí a dohledatelnost je ruční a chybová; MBSE nahradí hromadu jedním propojeným modelem za cenu nástrojů, školení a skutečné změny kultury. Oba extrémy jsou drahé: vynecháte-li MBSE u velkého víceoborového programu, platíte integračními překvapeními, přijmete-li je bez disciplíny udržovat model aktuální, zetlí v nepoužívané harampádí, které je horší než žádný model. Přineste poctivé zhodnocení zralosti svých nástrojů, toho, kdo v týmu skutečně dokáže model SysML vytvářet a udržovat, a který jeden vysoce rizikový podsystém by mohl přístup pilotovat tam, kde se sdílený model vyplatí nejrychleji. Rozhodujte postupně, místo abyste nařídili celé organizaci najednou. U velkého podnikového nebo státního programu s mnoha dodavateli zvažte, zda sdílený model není jediný realistický způsob, jak udržet požadavky, rozhraní a testy konzistentní napříč smluvními partnery, kteří si jinak vyměňují zastaralé dokumenty.

6. **Financuje váš plán životního cyklu vážně provoz a vyřazení, nebo tiše končí spuštěním?** Fáze, které dominují celkovým nákladům dlouho žijícího systému (desetiletí provozu a bezpečné vyřazení), jsou právě ty, které rané plány rutinně ignorují, protože tlak je vždy na dodání. Konkurující úvahou je, že peníze a pozornost jsou nejvzácnější přesně tehdy, kdy tyto pozdní fáze působí nejvzdáleněji, takže provoz, údržba, migrace dat a likvidace se odkládají, dokud z nich není drahý a riskantní spěch. Přineste současný plán životního cyklu a zkontrolujte, zda jmenuje vlastníky, rozpočty a výstupní kritéria pro provoz a vyřazení, nebo zda zachází se spuštěním jako s cílovou čárou. Zeptejte se, co se stane s daty a hardwarem na konci života a kdo zaplatí roky údržby mezi tím. U podnikových a státních systémů, které musí běžet dvacet nebo třicet let a pak odejít pod veřejným dohledem, může neplánované vyřazení porušit regulační, environmentální nebo archivační povinnosti, takže vyřazení patří do plánu i rozpočtu od první revize konceptu.

## Pohled podle sektoru

**Startup.** Drobný tým nedokáže provozovat formální program systémového inženýrství a neměl by se o to pokoušet, ale stále může zacházet s firmwarem, aplikací a cloudem jako s jedním systémem, ne se třemi oddělenými projekty. Napište jeden krátký dokument o rozhraních, který zafixuje, jak spolu části komunikují, udržujte jednoduchou tabulku propojující každou potřebu zákazníka s částí, která ji uspokojuje, a těžký proces vynechte. Vaším nejvzácnějším zdrojem je pozornost inženýrů, takže úsilí o dohledatelnost vynakládejte jen tam, kde by chybný předpoklad na hranici tiše rozbil produkt v terénu.

**Malá firma.** Bez dedikovaného systémového inženýra a s napjatým rozpočtem se opřete o publikované standardy a koupené podsystémy místo zakázkové integrace, kterou byste museli sami navrhnout a ověřit. Upřednostňujte dodavatele, kteří vystavují jasné specifikace rozhraní, aby části zapadly bez vlastního konektoru, který byste museli navěky vlastnit. Volbu postavit, nebo koupit zarámujte podle toho, která rozhraní dokážete realisticky ovládat a ověřovat po dobu života produktu, a zbytek kupte.

**Podnik.** Ve velkém měřítku je problémem konzistence napříč mnoha týmy a dodavateli: sdílený proces životního cyklu sladěný s ISO/IEC/IEEE 15288, dokument řízení rozhraní a jmenovaný vlastník pro každou hranici s dodavatelem a dohledatelnost od začátku do konce, aby změna jedné komponenty nespustila programový zmatek. Investujte do MBSE tam, kde sdílený model udržuje požadavky, rozhraní a testy sladěné napříč smluvními partnery. Řiďte proces tak, aby verifikace a validace zůstaly odlišné a každý požadavek byl alokován odpovědné části.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí každou volbu. Ve smlouvě stanovte proces systémového inženýrství, dohledatelnost a důkazy V&V, vyžadujte po dodavatelích dokumenty řízení rozhraní a artefakty životního cyklu, které můžete auditovat, a bezpečnostní a misijní validaci si vyhraďte pro nezávislou revizi se skutečnými operátory před jakýmkoli živým přepnutím. Provoz a vyřazení plánujte a financujte výslovně, protože veřejný program odpovídá za celý životní cyklus včetně bezpečného vyřazení a uchování záznamů.

## Příklady

**Startup.** Čtyřčlenný hardwarový startup stavějící připojené čidlo si nemůže dovolit formální program systémového inženýrství, ale přesto zachází s produktem jako s jedním systémem firmwaru, mobilní aplikace a cloudového backendu, ne se třemi oddělenými projekty. Napíší jeden krátký dokument o rozhraních, který zafixuje, jak spolu zařízení, aplikace a server komunikují (formáty zpráv, jednotky, kódy chyb), a udržují jednoduchou tabulku propojující každou potřebu zákazníka s částí, která ji uspokojuje. Když levnější čip čidla vynutí změnu firmwaru, toto sdílené rozhraní okamžitě ukáže, co musí aplikace a backend upravit, takže výměna komponenty tiše nerozbije produkt v terénu.

**Podnik.** Globální výrobce automobilů staví novou platformu elektromobilu: systém softwaru (správa baterie, asistence řidiče, infotainment), hardwaru (motory, čidla, čipy) a lidských faktorů plus mnoho dodavatelů, z nichž každý dodává podsystémy. Firma provozuje program systémového inženýrství. Potřeby zainteresovaných stran živí alokované požadavky, každé dodavatelské rozhraní má dokument řízení rozhraní a model SysML váže požadavky k návrhu a testům. Když dodavatel článků baterie změní komponentu, model dohledatelnosti přesně ukáže, které požadavky, rozhraní a testy jsou dotčeny, takže změna se udrží v mezích místo spuštění zmatku napříč programem.

**Státní správa.** Národní úřad pro leteckou navigaci modernizuje svůj systém řízení letového provozu, bezpečnostně kritický systém systémů zahrnující radary, pracoviště řídících, komunikace a software, provozovaný nepřetržitě. Program sleduje ISO/IEC/IEEE 15288 napříč celým životním cyklem. Verifikace prokazuje, že každý podsystém splňuje specifikaci, a validace simulací se skutečnými řídícími prokazuje, že integrovaný systém podporuje bezpečný provoz dřív, než na něm začne záviset živý provoz. Důsledná V&V umožňuje úřadu přepínat po stupních s možností návratu na každém kroku, protože zde by neotestované emergentní selhání bylo událostí ohrožující veřejnou bezpečnost.

## Obchodní zdůvodnění: motivace, ROI a TCO

Motivací je, že vady jsou exponenciálně dražší, čím později je najdete. Chyba požadavku zachycená ve fázi požadavků stojí k opravě téměř nic. Tatáž chyba zachycená v provozu může stát tisíckrát víc a u bezpečnostně kritického systému může stát životy, stažení z trhu nebo zmařené poslání. Systémové inženýrství posouvá objevování vad do levných raných fází.

Co se týče **návratnosti investice** (ROI, hodnota získaná vzhledem k vynaloženým nákladům), návratností jsou odvrácené přepracování, méně integračních selhání a programy, které dodrží harmonogram a rozpočet, místo aby je překročily. Studie velkých programů v oboru opakovaně zjišťují, že silné úsilí o systémové inženýrství koreluje s menšími překročeními. Co se týče **celkových nákladů vlastnictví** (TCO, celoživotní náklad na stavbu, provoz a vyřazení systému), systémové inženýrství počítá s fázemi provozu a vyřazení, které dominují dlouhodobým nákladům, ale které projekty ad hoc ignorují. Navrhování pro udržovatelnost, rozhraní a likvidaci od začátku snižuje náklady desetiletí, která systém stráví v provozu. Viz řízení projektů (kapitola 10.6).

## Antivzory a úskalí

- **Velký návrh předem bez iterací.** Zacházení s životním cyklem jako s tuhým jednosměrným vodopádem, takže se o chybnosti požadavků dozvíte až po postavení všeho.
- **Požadavky bez dohledatelnosti.** Hromada požadavků, které nikdo nepropojuje s návrhem ani testy, takže nedokážete prokázat pokrytí ani ospravedlnit žádnou část.
- **Ignorování rozhraní.** Předpoklad, že podsystémy prostě zapadnou, a pak ztracené měsíce na integraci kvůli neshodám na hranicích, které nikdo nevlastnil.
- **Verifikace bez validace.** Prokázání, že systém splňuje specifikaci, aniž by se kdy zkontrolovalo, že specifikace odpovídala skutečným potřebám, a pak dodání špatného systému.
- **Zacházení se softwarem jako s oddělenou věcí.** Softwarové týmy optimalizující lokálně, zatímco ignorují hardwarová omezení, časování a lidské operátory.
- **MBSE jako ležící harampádí.** Postavit model jednou a pak ho nechat zetlet, takže je horší než žádný model.
- **Vynechání plánování vyřazení.** Žádný plán vyřazení, migrace dat ani likvidace, takže konec života se stane drahým a riskantním spěchem.

## Model zralosti

**Úroveň 1: Zahájení.** Systémové inženýrství je ad hoc a reaktivní. Požadavky žijí v roztroušených dokumentech, rozhraní se objevují při integraci a verifikací je jakékoli testování, které se zrovna udělá. Velké programy pravidelně překračují a tým překvapují pozdě.

**Úroveň 2: Rozvoj.** Na velkých programech existují základní postupy. Požadavky se zachytí a zafixují v základní verzi, klíčová rozhraní mají řídicí dokumenty a existuje plán verifikace. Praxe je mezi týmy nekonzistentní a závisí na jednotlivcích místo na sdílené metodě.

**Úroveň 3: Standardizace.** Systémové inženýrství je zdokumentovaná disciplína celé organizace sladěná s ISO/IEC/IEEE 15288 a vynucovaná napříč týmy. Plánuje se celý životní cyklus, dohledatelnost se udržuje od začátku do konce, rozhraní jsou formálně řízena a verifikace a validace jsou odlišné a plánované. Na složitých programech se používá MBSE.

**Úroveň 4: Řízení.** Systémové inženýrství se měří a řídí daty. Organizace sleduje metriky proti základním hodnotám: nestálost požadavků a pokrytí dohledatelností, vady rozhraní nalezené při integraci, úspěšnost verifikace a validace a unikání vad podle fáze životního cyklu (kolik vad unikne z každé fáze, aby byly zachyceny později za vyšší cenu). Revize řídí programy podle těchto čísel a prahy spouštějí nápravnou akci místo dodatečného hašení.

**Úroveň 5: Orchestrace.** Systémové inženýrství se průběžně zlepšuje a integruje napříč organizací. Živý model MBSE je jediný zdroj pravdy, dohledatelnost je automatizovaná, simulace předpovídá emergentní chování před stavbou a metriky z minulých programů živí další. Hardware a software se samozřejmě navrhují společně a proces se přizpůsobuje, jak se mění programy, dodavatelé a rizika.

## Náměty k diskusi

- Kde ve vaší organizaci leží hranice mezi systémovým inženýrstvím a softwarovou architekturou a kdo vlastní prostor mezi nimi?
- Dokážete u svého největšího programu dohledat jedinou potřebu zainteresované strany až k testu, který ji ověřuje? Pokud ne, co by to vyžadovalo?
- Které z vašich nedávných selhání se stalo na rozhraní a kdo je vlastnil?
- Vyplatilo by se vám MBSE, nebo by se při vaší kultuře a nástrojích stalo drahým ležícím harampádím?
- Řeší váš plán životního cyklu vážně provoz a vyřazení, nebo tiše končí spuštěním?

## Hlavní poznatky

- Systémové inženýrství inženýruje celý systém (software, hardware, lidi a procesy) od začátku do konce a liší se od softwarové architektury.
- Plánujte celý životní cyklus, od konceptu přes požadavky, návrh, integraci, V&V, provoz a vyřazení.
- Dohledávejte každou potřebu k požadavku, prvku návrhu a testu a každý požadavek alokujte odpovědné části.
- Spravujte rozhraní výslovně s jasným vlastnictvím a řídicími dokumenty, protože na hranicích se systémy lámou.
- Verifikace (postavili jsme to správně) a validace (postavili jsme správnou věc) jsou různé kontroly a potřebujete obě.
- Používejte MBSE a SysML jako jediný propojený zdroj pravdy a systémové myšlení k předvídání emergentního chování.
- Přizpůsobte váhu procesu velikosti, životnosti a riziku systému.

## Reference a další četba

- INCOSE, *INCOSE Systems Engineering Handbook: A Guide for System Life Cycle Processes and Activities*
- ISO/IEC/IEEE 15288, *Systems and Software Engineering: System Life Cycle Processes*
- ISO/IEC/IEEE 29148, *Systems and Software Engineering: Requirements Engineering*
- Sanford Friedenthal, Alan Moore, and Rick Steiner, *A Practical Guide to SysML: The Systems Modelling Language*
- NASA, *NASA Systems Engineering Handbook* (NASA/SP-2016-6105)
- Andrew P. Sage and William B. Rouse, *Handbook of Systems Engineering and Management*
- Dennis M. Buede and William D. Miller, *The Engineering Design of Systems: Models and Methods*
- Donella H. Meadows, *Thinking in Systems: A Primer*
- Eberhardt Rechtin and Mark W. Maier, *The Art of Systems Architecting*
- U.S. Department of Defence, *Defence Acquisition Guidebook* (systems engineering guidance)
