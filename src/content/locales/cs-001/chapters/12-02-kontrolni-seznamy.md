# 12.2 Kontrolní seznamy

Tyto kontrolní seznamy jsou praktické a hotové rychlé reference. Kterýkoli si zkopírujte do šablony pull requestu, na wiki stránku, do tiketu nebo do programu recenzní schůzky a položky upravte podle svého kontextu. Každou položku berte jako něco, co člověk dokáže ověřit a odpovědět ano, nebo ne. Kontrolní seznam je pomůcka paměti a sdílený standard, ne náhrada úsudku; položky, které se nehodí, smažte a přidejte ty, které vyžaduje vaše doména.

Jak je dobře používat:

- Seznamy držte dost krátké, aby je lidé skutečně vyplnili. Pokud se seznam běžně přeskakuje, je příliš dlouhý nebo příliš obecný.
- Automatizujte každou položku, kterou umí ověřit stroj (formátování, testy, skeny), aby lidé věnovali pozornost položkám vyžadujícím úsudek.
- Seznamy verzujte a pravidelně je přezkoumávejte. Seznam, který se nikdy nemění, se nejspíš nepoužívá.
- Tam, kde na tom pro váš proces záleží, rozlišujte blokující a doporučující položky.

## Kontrolní seznam recenze kódu

Pro recenzenta, který zkoumá cizí změnu.

- [ ] Změna dělá to, co tvrdí její popis a navázaný tiket.
- [ ] Rozsah je soustředěný na jednu logickou záležitost; nesouvisející změny jsou oddělené.
- [ ] Návrh zapadá do stávající architektury a nezavádí provázanost, které by se dalo snadno vyhnout.
- [ ] Ošetřeny jsou okrajové případy, chybové cesty a způsoby selhání, ne jen šťastná cesta.
- [ ] Testy existují, mají smysl a selhaly by, kdyby se chování zhoršilo.
- [ ] Pojmenování, struktura a komentáře dělají kód srozumitelným pro budoucího čtenáře.
- [ ] Nejsou commitnuta žádná tajemství, přihlašovací údaje, tokeny ani osobní údaje.
- [ ] Bezpečnostně citlivý vstup je náležitě validován, kódován nebo parametrizován.
- [ ] Veřejná rozhraní, kontrakty a zpětná kompatibilita jsou zachovány nebo záměrně verzovány.
- [ ] Logování, metriky a hlášení chyb stačí k provozu změny v produkci.
- [ ] Dokumentace, runbooky a konfigurace jsou aktualizovány podle změny.
- [ ] Zpětná vazba odděluje blokující problémy od návrhů a je formulována o kódu.

## Kontrolní seznam autora pull requestu

Pro autora před vyžádáním recenze.

- [ ] PR je dost malý a soustředěný, aby se dal pečlivě zrecenzovat na jedno posezení.
- [ ] Popis uvádí, co se změnilo, proč a jak to bylo ověřeno.
- [ ] Navázaný tiket, problém nebo návrhový dokument dává recenzentům potřebný kontext.
- [ ] Všechny automatické kontroly procházejí lokálně nebo v CI (sestavení, lint, formát, testy, skeny).
- [ ] Nové a změněné chování je pokryto testy.
- [ ] Mechanické refaktoringy jsou odděleny od změn chování.
- [ ] Vlastní recenze je hotová: svůj diff jste přečetli řádek po řádku.
- [ ] Nezůstal žádný ladicí kód, zakomentované bloky, tajemství ani zatoulané soubory.
- [ ] Migrace databází, feature flagy a změny konfigurace jsou zdokumentované a vratné.
- [ ] Zpětně nekompatibilní změny jsou výslovně uvedeny s migrační cestou.
- [ ] Tam, kde pomáhají recenzi, jsou přiloženy snímky obrazovky, nahrávky nebo ukázky výstupu.
- [ ] Jsou vyžádáni vhodní recenzenti a všichni potřební schvalovatelé podle rolí.

## Definice hotového (Definition of Done)

Sdílený standard, který musí pracovní položka splnit, než se považuje za dokončenou.

- [ ] Všechna akceptační kritéria v tiketu jsou splněna a doložitelná.
- [ ] Kód zrecenzovali kolegové a schválili požadovaní recenzenti.
- [ ] Automatizované testy jsou napsané, procházejí a jsou sloučeny se změnou.
- [ ] Kód je sloučen do hlavní větve a čistě se nasazuje přes pipeline.
- [ ] Nezůstávají otevřené žádné známé vady dohodnuté závažnosti.
- [ ] Dokumentace, nápověda a runbooky jsou aktualizovány.
- [ ] Observabilita je na místě: existují příslušné logy, metriky a upozornění.
- [ ] Dopady na bezpečnost a soukromí byly zváženy a ošetřeny.
- [ ] U částí viditelných uživateli jsou splněny požadavky na přístupnost.
- [ ] Feature flagy jsou nastaveny a plán zavádění je dohodnut.
- [ ] Product owner nebo zainteresovaná strana výsledek přijali.
- [ ] Veškerá navazující práce je zachycena jako sledované tikety, ne ponechána mlčky.

## Připravenost na produkční spuštění

Před dodáním významné změny nebo nové služby do produkce.

- [ ] Plán zavádění je zdokumentován, včetně postupných nebo canary kroků a kritérií úspěchu.
- [ ] Plán návratu je zdokumentován, otestován a lze ho rychle provést.
- [ ] Kapacitní a zátěžové testy ukazují, že systém zvládne očekávanou i špičkovou poptávku.
- [ ] Sledování, dashboardy a upozornění běží a jsou ověřené před spuštěním.
- [ ] Pohotovost je naplánována a zasahující systém znají.
- [ ] Pro nejpravděpodobnější selhání a provozní scénáře existují runbooky.
- [ ] Závislosti, integrace a třetí strany jsou potvrzeny jako připravené a jejich limity rychlosti jsou známy.
- [ ] Bezpečnostní recenze a požadovaná schválení jsou hotová.
- [ ] Případná migrace dat je otestována od začátku do konce s ověřeným návratem.
- [ ] Feature flagy dovolují změnu vypnout bez nového nasazení.
- [ ] Právní, soukromoprávní a compliance schválení jsou získána tam, kde jsou vyžadována.
- [ ] Komunikační plán pokrývá zainteresované strany, podporu a zákazníky.
- [ ] O spuštění nebo nespuštění rozhodují jmenovaní vlastníci podle výslovných kritérií.

## Bezpečnostní recenze a model hrozeb

Pro posouzení bezpečnostního stavu změny nebo systému.

- [ ] Hranice důvěry a datové toky jsou identifikovány a zdokumentovány.
- [ ] Autentizace je vynucena na každém vstupním bodě, který ji vyžaduje.
- [ ] Autorizační kontroly vynucují nejmenší oprávnění pro každou akci a zdroj.
- [ ] Veškerý vnější vstup je validován a výstup kódován pro své určení.
- [ ] Tajemství jsou ve spravovaném trezoru, nikdy v kódu ani konfiguraci, a lze je rotovat.
- [ ] Data jsou šifrována při přenosu i v klidu, jak vyžaduje klasifikace.
- [ ] Závislosti jsou skenovány na známé zranitelnosti a udržovány aktuální.
- [ ] Rizika injekcí, deserializace a SSRF jsou pro nedůvěryhodný vstup zmírněna.
- [ ] Bezpečnostně relevantní události se logují bez zaznamenávání citlivých dat.
- [ ] Vystavené endpointy chrání limity rychlosti, kvóty a ochrany proti zneužití.
- [ ] Chybové zprávy neprozrazují výpisy zásobníku, vnitřnosti ani citlivé podrobnosti.
- [ ] Hrozby identifikované pomocí STRIDE nebo podobně jsou zaznamenány se zmírněními nebo přijatým rizikem.
- [ ] Bezpečnostní testování (SAST, DAST nebo penetrační) je naplánováno nebo dokončeno.

## Ochrana soukromí a osobních údajů (ve stylu DPIA)

Pro zpracování, které zahrnuje osobní nebo citlivá data.

- [ ] Sbírané osobní údaje jsou inventarizovány, klasifikovány a omezeny na nezbytné minimum.
- [ ] Zákonný základ nebo oprávnění pro každý účel zpracování je zdokumentován.
- [ ] Účelové omezení je vynuceno: data se používají jen k uvedeným účelům.
- [ ] Lhůty uchování jsou definovány a mazání nebo anonymizace jsou automatizovány.
- [ ] Práva subjektů údajů (přístup, oprava, výmaz, přenositelnost) lze naplnit.
- [ ] Souhlas, pokud se o něj opíráte, je svobodný, konkrétní a odvolatelný.
- [ ] Třetí strany a zpracovatele vážou přiměřená ujednání o ochraně údajů.
- [ ] Přenosy přes hranice mají vhodný právní mechanismus.
- [ ] Přístup k osobním údajům je omezen, logován a přezkoumáván.
- [ ] Rizika pro soukromí jednotlivců jsou posouzena a zmírněna nebo eskalována.
- [ ] Procesy detekce a oznamování úniků dat jsou definovány.
- [ ] Volby ochrany soukromí záměrně a ve výchozím nastavení jsou u funkce zdokumentovány.
- [ ] Pověřenec pro ochranu údajů nebo recenzent soukromí schválil tam, kde je to vyžadováno.

## Přístupnost (WCAG)

Pro rozhraní viditelná uživatelům, v souladu se zásadami WCAG.

- [ ] Veškerý obsah je dosažitelný a ovladatelný pouze klávesnicí.
- [ ] Pořadí zaměření je logické a je přítomen viditelný ukazatel zaměření.
- [ ] Kontrast barvy textu splňuje cílový poměr (obvykle 4,5:1 pro běžný text).
- [ ] Obrázky a netextový obsah mají smysluplný alternativní text.
- [ ] Pole formulářů mají přiřazené popisky a jasné chybové zprávy.
- [ ] Nadpisy, orientační body a struktura jsou označeny sémanticky.
- [ ] Interaktivní komponenty asistivním technologiím vystavují správný název, roli a stav.
- [ ] Obsah se přelévá a zůstává použitelný při 200% zvětšení a na malých obrazovkách.
- [ ] Časové limity lze upravit a pohyb nebo automaticky přehrávaný obsah lze pozastavit.
- [ ] Barva není jediným prostředkem sdělení informace.
- [ ] Média mají titulky a v případě potřeby přepisy nebo zvukový popis.
- [ ] Rozhraní je otestováno se čtečkou obrazovky a automatizovanými nástroji přístupnosti.

## Recenze návrhu API

Před zveřejněním nebo změnou API.

- [ ] Pojmenování zdrojů a operací je konzistentní a předvídatelné.
- [ ] Kontrakt je popsán strojově čitelným schématem (například OpenAPI).
- [ ] Strategie verzování je definována a zpětná kompatibilita zachována nebo řízena.
- [ ] Stránkování, filtrování a řazení se řídí konzistentními konvencemi.
- [ ] Chybové odpovědi mají konzistentní strukturu, kódy a použitelné zprávy.
- [ ] Autentizace a autorizace jsou určeny pro každou operaci.
- [ ] Validace vstupu a limity velikosti jsou definovány a vynucovány.
- [ ] U operací, kde se očekává opakování, je definována idempotence.
- [ ] Limity rychlosti, kvóty a chování při omezování jsou zdokumentovány.
- [ ] Časové limity, opakování a sémantika selhání jsou klientům jasné.
- [ ] Vystavení citlivých dat v odpovědích je minimalizováno a zdůvodněno.
- [ ] Dokumentace obsahuje příklady pro každou operaci a chybový případ.
- [ ] Politika ukončování podpory a termíny vyřazení jsou definovány.

## Recenze architektonického rozhodnutí (ADR)

Pro recenzi navrhovaného záznamu architektonického rozhodnutí.

- [ ] Kontext a řešený problém jsou jasně uvedeny.
- [ ] Rozhodnutí je jednoznačně uvedeno jako jediná volba.
- [ ] Byly zváženy a porovnány alespoň dvě realistické alternativy.
- [ ] Důsledky, kladné i záporné, jsou zdokumentovány.
- [ ] Nefunkční dopady (výkon, bezpečnost, náklady, provozovatelnost) jsou řešeny.
- [ ] Rozhodnutí je v souladu s existujícími zásadami a dřívějšími ADR, nebo je výslovně nahrazuje.
- [ ] Dotčené týmy a zainteresované strany byly konzultovány.
- [ ] Je posouzena vratnost a cena změny.
- [ ] Předpoklady a omezení jsou výslovné.
- [ ] Stav (navrženo, přijato, nahrazeno) je nastaven a datován.
- [ ] Rozhodnutí je dohledatelné a odkázané z příslušných systémů.
- [ ] Veškeré navazující akce nebo migrace jsou zachyceny jako sledovaná práce.

## Reakce na incident

Během aktivního produkčního incidentu.

- [ ] Vyhlaste incident a určete jediného velitele incidentu.
- [ ] Posuďte a sdělte závažnost, rozsah a dopad na zákazníky.
- [ ] Otevřete vyhrazený komunikační kanál a záznam o incidentu.
- [ ] Přidělte jasné role: velitele, vedoucího komunikace a vedoucího provozu.
- [ ] Upřednostněte zmírnění a obnovu služby před analýzou kořenové příčiny.
- [ ] V pevném rytmu posílejte zainteresovaným stranám pravidelné aktualizace stavu.
- [ ] Zaznamenávejte časovou osu událostí, akcí a rozhodnutí, jak se dějí.
- [ ] V případě potřeby eskalujte na další zasahující nebo dodavatele.
- [ ] Jde-li o data nebo regulaci, informujte právní, bezpečnostní a compliance útvary.
- [ ] Ověřte opravu a potvrďte, že se systém plně zotavil.
- [ ] Incident formálně uzavřete a sdělte vyřešení.
- [ ] Naplánujte bezvinný postmortem dřív, než se lidé rozejdou.

## Postmortem

Pro retrospektivní přezkum po incidentu.

- [ ] Přezkum je bezvinný a zaměřuje se na systémy a přispívající faktory.
- [ ] Je zdokumentována věcná časová osa incidentu s časovými razítky.
- [ ] Dopad na zákazníky a podnikání je vyčíslen (trvání, rozsah, náklady).
- [ ] Je analyzována detekce: jak a kdy byl problém zpozorován.
- [ ] Je analyzována reakce: co pomohlo a co zpomalilo obnovu.
- [ ] Jsou určeny přispívající příčiny, ne jen jediná kořenová.
- [ ] Zaznamenává se, co šlo dobře, i co se pokazilo.
- [ ] Akční body jsou konkrétní, přiřazené vlastníkům a mají termíny.
- [ ] Akční body řeší prevenci, detekci i zmírnění.
- [ ] Navazující položky se sledují do dokončení v běžném backlogu.
- [ ] Postmortem se široce sdílí, aby se z něj mohli učit ostatní.
- [ ] Systémové vzorce napříč incidenty se pravidelně přezkoumávají.

## Připravenost na pohotovost

Než někdo nastoupí do pohotovostní směny.

- [ ] Zasahující má přístup ke všem systémům, dashboardům a nástrojům, které potřebuje.
- [ ] Upozornění se k zasahujícímu spolehlivě dostanou a je to otestováno.
- [ ] Eskalační cesty a záložní kontakty pohotovosti jsou známé a aktuální.
- [ ] Pro nejčastější a nejzávažnější upozornění existují runbooky.
- [ ] Zasahující absolvoval zaškolení nebo stínování pro tyto systémy.
- [ ] Nedávné změny, probíhající incidenty a známé problémy jsou předány.
- [ ] Prahy upozornění jsou vyladěné, aby minimalizovaly šum a falešné poplachy.
- [ ] Zasahující ví, jak vyhlásit incident a spojit se s velitelem.
- [ ] Z pracovního prostředí zasahujícího je možný přístup do produkce.
- [ ] Komunikační kanály a kontakty na zainteresované strany jsou zdokumentované.
- [ ] Rozvrh pohotovosti je zveřejněn a pokrytí nemá mezery.
- [ ] Odměňování, očekávání a meze zátěže u pohotovosti jsou jasné.

## Definice SLO

Při definování cíle úrovně služby.

- [ ] Cesta uživatele nebo schopnost, kterou SLO chrání, je jasně určena.
- [ ] Ukazatele úrovně služby (SLI) jsou definovány jako jasné a měřitelné veličiny.
- [ ] SLI se, kde to jde, měří z pohledu uživatele.
- [ ] Cílová hodnota je nastavena na úroveň, kterou uživatelé skutečně potřebují, ne na 100 %.
- [ ] Je určeno měřicí okno (například klouzavých 28 dnů).
- [ ] Rozpočet chyb odvozený z cíle je spočítán a pochopen.
- [ ] Politika určuje, co se stane po vyčerpání rozpočtu chyb.
- [ ] Zdroje dat pro SLI jsou spolehlivé a instrumentované.
- [ ] Upozornění jsou navázána na rychlost spalování rozpočtu, ne jen na překročení prahů.
- [ ] Vlastníci a zainteresované strany se shodují, že SLO je realistické a smysluplné.
- [ ] SLO je zdokumentováno a viditelné na dashboardu.
- [ ] Existuje plán přezkumu a úprav SLO, jak se služba vyvíjí.

## CI/CD pipeline

Pro pipeline průběžné integrace a dodávání.

- [ ] Každý commit spustí automatizované sestavení a testy.
- [ ] Pipeline selže rychle a autorům jasně hlásí výsledky.
- [ ] Lintování, formátování a statická analýza běží automaticky.
- [ ] V pipeline běží jednotkové, integrační a příslušné testy od začátku do konce.
- [ ] Skeny bezpečnosti a závislostí běží při každém sestavení.
- [ ] Artefakty sestavení jsou verzované, neměnné a uložené v registru.
- [ ] Tajemství se vkládají bezpečně a nikdy se netisknou do logů.
- [ ] Nasazení je automatizované a opakovatelné napříč prostředími.
- [ ] Strategie nasazování (canary, blue-green, postupná) je definována a používána.
- [ ] Návrat je automatizovaný nebo jedna zdokumentovaná akce.
- [ ] Oprávnění pipeline se řídí nejmenším oprávněním a jsou auditovatelná.
- [ ] Konfigurace pipeline je uložena ve správě verzí jako kód.
- [ ] Kde je to vyžadováno, vzniká doklad o původu sestavení a softwarový kusovník.

## Recenze infrastruktury jako kódu

Pro recenzi infrastruktury definované jako kód.

- [ ] Změny jsou vyjádřeny zcela v kódu a aplikovány přes pipeline.
- [ ] Výstup plánu nebo zkušebního běhu se přezkoumá před aplikací.
- [ ] Stav je uložen bezpečně se zamykáním, které brání souběžným změnám.
- [ ] Zdroje se řídí konvencemi pojmenování, štítkování a vlastnictví.
- [ ] Používají se role a politiky IAM s nejmenšími oprávněními, bez zástupných znaků, kde se tomu dá vyhnout.
- [ ] Síťová expozice je minimalizována; žádný nezamýšlený veřejný přístup.
- [ ] Tajemství a citlivé hodnoty se odkazují z trezoru, nejsou zapsány napevno.
- [ ] Šifrování je zapnuto pro úložiště, databáze i přenos.
- [ ] Změny jsou idempotentní a bezpečné k opětovné aplikaci.
- [ ] Dosah škody je pochopen; destruktivní změny jsou výslovně uvedeny.
- [ ] Dopad změny na náklady je zvážen.
- [ ] Moduly jsou znovupoužitelné, verzované a testované.
- [ ] Je zavedena detekce odchylek, která zachytí změny mimo proces.

## Vydání modelu AI/ML

Před vydáním modelu strojového učení do produkce.

- [ ] Zamýšlené použití, rozsah a omezení modelu jsou zdokumentovány.
- [ ] Původ, licencování a souhlas trénovacích a hodnoticích dat jsou ověřeny.
- [ ] Data a model jsou verzované a reprodukovatelné.
- [ ] Výkon je vyhodnocen na reprezentativních, odložených testovacích datech.
- [ ] Férovost a zkreslení jsou posouzeny napříč příslušnými podskupinami.
- [ ] Model je porovnán se stávajícím nebo se základní linií.
- [ ] Způsoby selhání, okrajové případy a chování mimo rozdělení dat jsou pochopeny.
- [ ] Rizika bezpečnosti, zneužití a škodlivých výstupů jsou posouzena a zmírněna.
- [ ] Je zavedeno sledování odchylek, kvality dat a poklesu výkonu.
- [ ] Existuje návrat nebo záložní cesta na dřívější model nebo cestu založenou na pravidlech.
- [ ] U závažných rozhodnutí je zajištěn lidský dohled nebo odvolání.
- [ ] Recenze soukromí pokrývá trénovací data i vstupy a výstupy inference.
- [ ] Zainteresovaným stranám je zveřejněna karta modelu nebo rovnocenná dokumentace.

## Kvalita datové pipeline

Pro datovou pipeline, která napájí analytiku nebo produkty.

- [ ] Schémata zdrojových dat se validují a změny schématu se detekují.
- [ ] Příjem správně zvládá pozdní, duplicitní a zpřeházené záznamy.
- [ ] Kontroly kvality dat (úplnost, jedinečnost, rozsahy) běží automaticky.
- [ ] Vadné záznamy se ukládají do karantény a vynášejí se najevo, ne tiše zahazují.
- [ ] Transformace jsou otestovány na reprezentativních i okrajových vstupech.
- [ ] Pipeline je idempotentní a po selhání ji lze bezpečně spustit znovu.
- [ ] Čerstvost a latence výstupů se sledují proti očekáváním.
- [ ] Původ dat (lineage) je zdokumentován, takže konzumenti vědí, odkud data pocházejí.
- [ ] Osobní a citlivá data jsou náležitě klasifikována, maskována nebo omezena.
- [ ] Zpětné doplnění a přepracování jsou podporovány a zdokumentovány.
- [ ] Upozornění informují vlastníky o selháních a porušeních kvality.
- [ ] Na uložených datech jsou vynuceny politiky uchovávání a mazání.
- [ ] Konzumenti dále po proudu a SLA jsou zdokumentováni.

## Příjem a licenční recenze open source

Před převzetím open-source komponenty.

- [ ] Licence komponenty je identifikována a je na schváleném seznamu.
- [ ] Licenční povinnosti (uvedení autorství, copyleft, oznámení) jsou pochopeny a splněny.
- [ ] Je potvrzena slučitelnost licence s vaším modelem distribuce.
- [ ] Projekt je aktivně udržován a má zdravou komunitu.
- [ ] Známé zranitelnosti jsou zkontrolovány a verze je aktuální.
- [ ] Závislost i její tranzitivní závislosti jsou inventarizovány.
- [ ] Bezpečnostní stav a historie minulých incidentů jsou přezkoumány.
- [ ] Komponenta naplňuje skutečnou potřebu bez výrazného zdvojení.
- [ ] Jsou zváženy náklady odchodu a nahraditelnost komponenty.
- [ ] Komponenta je zapsána v softwarovém kusovníku.
- [ ] Jmenovaný vlastník odpovídá za sledování aktualizací a bezpečnostních oznámení.
- [ ] Při úpravách se dodržují politiky přispívání zpět a interních forků.

## Riziko dodavatele / třetí strany

Před zapojením externího dodavatele nebo služby.

- [ ] Obchodní potřeba a data, k nimž bude mít dodavatel přístup, jsou jasně vymezeny.
- [ ] Bezpečnostní stav dodavatele je posouzen (certifikace, audity, dotazník).
- [ ] Podmínky zpracování dat, vlastnictví a mazání při ukončení jsou smluvně jasné.
- [ ] Subzpracovatelé dodavatele a umístění dat jsou zveřejněny a přijatelné.
- [ ] Soulad s příslušnými předpisy je ověřen.
- [ ] Závazky dostupnosti, podpory a SLA jsou zdokumentovány.
- [ ] Povinnosti a lhůty oznamování úniků jsou ve smlouvě.
- [ ] Přístup je omezen na nejmenší oprávnění a lze ho odvolat.
- [ ] Kontinuita provozu a dopad selhání dodavatele jsou posouzeny.
- [ ] Existuje plán odchodu a migrace dat, který brání uzamčení.
- [ ] Náklady, podmínky obnovy a doložky o změně ceny jsou pochopeny.
- [ ] Dodavatel je zapsán do registru rizik s datem přezkumu.

## Připravenost na státní compliance (ve stylu ATO / FedRAMP)

Pro systémy vyžadující formální autorizaci k provozu.

- [ ] Hranice systému a datové toky jsou definovány a zakresleny.
- [ ] Data jsou kategorizována podle úrovně dopadu a citlivosti.
- [ ] Je vybrána a přizpůsobena příslušná základní sada kontrol.
- [ ] Plán bezpečnosti systému dokumentuje, jak je každá kontrola realizována.
- [ ] Kontroly jsou zavedeny, doloženy a namapovány na plán.
- [ ] Průběžné sledování a skenování zranitelností jsou v provozu.
- [ ] Plán opatření a milníků sleduje otevřená zjištění až po nápravu.
- [ ] Řízení přístupu, auditní logování a správa identit splňují požadavky.
- [ ] Šifrování používá schválené algoritmy a validované moduly.
- [ ] Plán reakce na incidenty je zdokumentován a otestován.
- [ ] Plán krizového řízení a obnovy po havárii je zdokumentován a otestován.
- [ ] Je dokončeno nezávislé posouzení nebo audit kontrol.
- [ ] Autorizující úředník má posouzení rizik potřebné k udělení autorizace.
- [ ] Jsou definovány spouštěče opětovné autorizace a rytmus průběžné autorizace.
