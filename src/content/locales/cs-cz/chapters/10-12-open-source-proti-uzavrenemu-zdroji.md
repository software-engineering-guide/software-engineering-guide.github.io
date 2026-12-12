# 10.12 Open source proti uzavřenému zdroji

## Přehled a motivace

Téměř každý moderní systém je směsí softwaru, který jste napsali, softwaru, který jste koupili, a softwaru, který jste si vzali zdarma. Dva z těchto tří přicházejí se zásadní volbou: je software **open source**, nebo **uzavřený**? **[Open-source software](https://en.wikipedia.org/wiki/Open-source_software) (OSS)** se šíří pod licencí, která všem dává právo používat, studovat, upravovat a dále šířit zdrojový kód, lidsky čitelné instrukce, které program definují. **Software s uzavřeným zdrojem**, nazývaný také **[proprietární software](https://en.wikipedia.org/wiki/Proprietary_software)**, se šíří jako hotový produkt, jehož zdrojový kód si dodavatel nechává pro sebe. Dostanete právo ho pod licencí provozovat, ne však zkoumat nebo měnit, jak funguje. Prostřední kategorie, **[software s dostupným zdrojem](https://en.wikipedia.org/wiki/Source-available_software)**, zveřejňuje zdroj ke čtení, ale omezuje užití, úpravy nebo šíření. Je *viditelný*, ale podle standardní definice ne *otevřený*.

Než je porovnáte, záleží na dvou upřesněních. Zaprvé, slovo „free“ je dvojznačné. Komunita rozlišuje **svobodu** (volnost upravovat a sdílet, někdy psáno „libre“) od **bezplatnosti** (nulová cena, „gratis“). Open source je o svobodě, ne nutně o ceně. Zadruhé, open-source licence se dělí na dvě rodiny. **[Permisivní licence](https://en.wikipedia.org/wiki/Permissive_software_license)** (jako [MIT](https://en.wikipedia.org/wiki/MIT_License), BSD a Apache 2.0) vám dovolují téměř cokoli, včetně zabudování kódu do uzavřeného produktu. **[Copyleftové](https://en.wikipedia.org/wiki/Copyleft) licence** (jako [GNU General Public License](https://en.wikipedia.org/wiki/GNU_General_Public_License), GPL) vyžadují, aby odvozená díla, která šíříte, byla také vydána za stejných otevřených podmínek, pravidlo reciprocity, které kritici někdy nazývají „virové“ a zastánci „share-alike“ (zachovejte stejné podmínky).

Tato kapitola se na volbu dívá ze dvou stran. Jako **spotřebitel** rozhodujete, zda přijmout open-source, nebo proprietární komponentu. Jako **výrobce** rozhodujete, zda otevřít zdroj softwaru, který jste postavili. Pro velké podniky a zejména státní správu nesou obě rozhodnutí váhu daleko za souborem s licencí. Dotýkají se nákupu (kapitola 10.3), digitální suverenity (kapitola 10.11), bezpečnosti dodavatelského řetězce (kapitola 4.2), interoperability (kapitola 3.8) a kalkulu postavit, nebo koupit (kapitola 6.1).

## Klíčové zásady

- **„Otevřenost“ určuje licence, ne cena.** Licenci si přečtěte; bezplatnost a open source jsou různá tvrzení.
- **Žádný z modelů není ze své podstaty bezpečnější.** Oba mohou být vynikající i nedbalé; na praxi kolem kódu záleží víc než na jeho otevřenosti.
- **Otevřenost je pákou snižování závislosti.** Přístup ke zdrojovému kódu je nejvyšší ochranou proti [uzamčení u dodavatele](https://en.wikipedia.org/wiki/Vendor_lock-in).
- **Provozní zátěž vždy vlastníte vy.** To, co je zdarma k pořízení, nikdy není zdarma k provozu; skutečný příběh vypráví [celkové náklady vlastnictví](https://en.wikipedia.org/wiki/Total_cost_of_ownership).
- **To, co vás odlišuje, zůstává uzavřené; komodity se mohou otevřít.** Otevřete, co vás neodlišuje; strážte, co ano.
- **Copyleft má důsledky.** Než copyleftový kód zabudujete do produktu, který šíříte, pochopte povinnosti reciprocity.
- **Živá komunita je aktivum; opuštěný repozitář je přítěž.** Posuzujte projekt, ne jen licenci.

## Doporučení

### Komponentu hodnoťte podle projektu, ne jen podle licence

Než přijmete jakoukoli závislost, open-source či proprietární, posuďte její zdraví: rytmus vydání, počet a rozmanitost správců, vstřícnost k hlášením bezpečnostních chyb a šíři přijetí. Knihovna open source s jediným správcem i malý proprietární dodavatel nesou stejné **riziko bus factoru** (nebezpečí, že se projekt zhroutí, když odejde jeden nebo pár klíčových lidí). Upřednostňujte komponenty se širokou základnou přispěvatelů nebo finančně zdravého dodavatele a posouzení zaznamenejte jako součást due diligence (kapitoly 10.2, 4.2).

### Čtěte a sledujte licence jako povinnost první třídy

Udržujte inventář každé komponenty a její licence a vynucujte politiku, které rodiny licencí jsou pro která užití přijatelné. Kritickým rozlišením je copyleft. **Permisivní** kód (MIT, Apache 2.0) lze obvykle volně zabudovávat do uzavřených produktů. **Silný copyleft** (GPL) vás může zavázat vydat vlastní distribuované odvozené dílo za stejných podmínek. Používejte automatizovanou **analýzu složení softwaru (SCA)**, nástroje, které skenují závislosti a určují komponenty, licence a známé zranitelnosti, a generujte **softwarový soupis materiálu (SBOM)**, formální seznam všech komponent v produktu (kapitoly 10.3, 4.2).

### Bezpečnost posuzujte podle praxe, ne podle otevřenosti

Nepředpokládejte, že open source je bezpečný díky argumentu **„mnoha očí“** ([Linusův zákon](https://en.wikipedia.org/wiki/Linus%27s_law): „s dostatkem očí jsou všechny chyby mělké“). A nepředpokládejte, že proprietární kód je bezpečný díky **[bezpečnosti skrze utajení](https://en.wikipedia.org/wiki/Security_through_obscurity)** (mylné víře, že skrytím zdroje skryjete chyby). Mnoho očí pomáhá jen tehdy, když se kvalifikovaní lidé skutečně dívají, a mnoho široce používaných projektů je udržováno jen chabě. Oba modely nesou **riziko dodavatelského řetězce**: open source přes kompromitované nebo opuštěné závislosti, proprietární přes neprůhledný kód a aktualizační kanály, které nemůžete prozkoumat. Verze fixujte, původ ověřujte, průběžně skenujte a sledujte bezpečnostní oznámení bez ohledu na model (kapitola 4.2).

### Navrhujte pro odchod a interoperabilitu

Upřednostňujte komponenty, které mluví otevřenými standardy a přenositelnými datovými formáty, abyste je později mohli nahradit (kapitoly 3.8, 10.11). U open source máte nejvyšší cestu ven: uvázne-li projekt, můžete ho **[forknout](https://en.wikipedia.org/wiki/Fork_(software_development))** (vytvořit a udržovat vlastní kopii). U proprietárního softwaru si ochrany vyjednejte předem: export dat v otevřených formátech, zdokumentovaná API a **[úschovu zdrojového kódu](https://en.wikipedia.org/wiki/Source_code_escrow)** (právní uspořádání, kdy dodavatel uloží zdroj u třetí strany, a ten vám bude uvolněn, pokud dodavatel selže). Navrhujte tak, aby žádná jediná komponenta kteréhokoli druhu nemohla váš systém držet jako rukojmí.

### Važte celkové náklady vlastnictví, ne cenovku

Možnosti porovnávejte podle **celkových nákladů vlastnictví (TCO)**, plných celoživotních nákladů zahrnujících pořízení, integraci, provoz, podporu, školení, aktualizace a nakonec náhradu, ne jen podle licenčních poplatků. Open source často vyměňuje licenční náklady za vyšší provozní a personální. Proprietární software často vyměňuje předvídatelné poplatky za uzamčení a menší kontrolu. Započítejte i náklady samotného modelu: vlastní podpora open source vyžaduje interní dovednosti, zatímco proprietární software vyžaduje kapacitu na řízení dodavatele.

### Jako výrobce otevírejte to, co vás neodlišuje

Vlastní software rozdělte na to, co vám dává konkurenční nebo posláním danou výhodu, a na nerozlišující instalatérskou práci. Rozlišující části držte proprietární. Zvažte otevření zdroje komoditní infrastruktury, kde komunita může sdílet údržbu a zlepšování. Ve státní správě zvažte jako motor transparentnosti, znovupoužití a suverenity zásadu **„veřejné peníze, veřejný kód“** (že software financovaný daňovými poplatníky má být ve výchozím stavu veřejně dostupný; kapitoly 10.5, 10.11). Licenci zvolte záměrně: permisivní pro maximální přijetí, copyleft pro udržení otevřeného ekosystému.

## Kompromisy: výhody a nevýhody

| Rozměr | Open source | Uzavřený a proprietární |
|---|---|---|
| **Pořizovací náklady** | Obvykle nulové | Licenční poplatek nebo předplatné |
| **Celkové náklady vlastnictví** | Náklady se přesouvají na provoz a lidi | Předvídatelnější, ale s přirážkou za uzamčení |
| **Kontrola a přizpůsobení** | Plná: zdroj můžete číst i měnit | Omezená na to, co dodavatel zpřístupní |
| **Podpora a odpovědnost** | Komunita nebo placená třetí strana; chybí jediný, na kom lze odpovědnost vymáhat | Smluvní podpora a jasná odpovědná strana |
| **Bezpečnostní postoj** | Auditovatelný; „mnoho očí“, je-li skutečně udržován | Řízený dodavatelem; neprůhledný; utajení není ochrana |
| **Dlouhověkost a opuštění** | Lze forknout, je-li udržován; může přesto uvadnout | Závisí na životaschopnosti a roadmapě dodavatele |
| **Uzamčení u dodavatele** | Nízké: zdroj a otevřené formáty umožňují odchod | Vysoké, pokud ho nezmírní standardy a úschova |
| **Ekosystém** | Otevřená komunita a interoperabilita | Kurátorovaný, integrovaný, někdy ohrazený |

Opakujícím se napětím je **kontrola proti pohodlí a odpovědnosti**. Open source maximalizuje kontrolu, auditovatelnost a svobodu od uzamčení, ale žádá, abyste schopnosti, integraci a podporu dodali sami. Proprietární software přináší podporovaný, integrovaný a odpovědný produkt se smlouvou, kterou lze vymáhat, ale vzdáváte se kontroly a zvete uzamčení. Řešení je zřídka typu všechno, nebo nic. Většina zralých majetků mísí open-source základy s proprietárními systémy tam, kde podpora, odpovědnost nebo specializovaná schopnost tuto výměnu ospravedlňují.

## Otázky k diskusi s týmem

1. **Vynucujeme licenční politiku s automatizovanou SCA a SBOM v pipeline, zejména abychom zachytili silný copyleft dřív, než se dodá?** Zabudovat GPL knihovnu do distribuovaného proprietárního produktu vás může zavázat vydat vlastní zdroj a toto překvapení obvykle vyplouvá pozdě, kdy je drahé ho rozplétat. Udržujte inventář každé komponenty a její licence, vynucujte, které rodiny licencí jsou pro která užití přijatelné, a analýzu složení softwaru spouštějte automaticky, aby porušení blokovala pipeline, ne právník při dodání. SBOM generujte samozřejmě. U velkého nebo státního majetku je to také hygiena dodavatelského řetězce a často požadavek nákupu. Přineste svůj současný licenční inventář, nebo fakt, že ho nemáte, a rozhodněte, kdo politiku vlastní.

2. **Posuzujeme při přijímání závislosti zdraví projektu a bus factor jako due diligence?** Knihovna open source s jediným správcem i malý proprietární dodavatel nesou stejné riziko: projekt se zhroutí, když odejde jeden nebo pár klíčových lidí. Než cokoli přijmete, posuďte rytmus vydání, počet a rozmanitost správců, vstřícnost k hlášením bezpečnostních chyb a šíři přijetí a posouzení zaznamenejte. Žádný z modelů není ve výchozím stavu bezpečnější; „mnoho očí“ pomáhá, jen když se kvalifikovaní lidé skutečně dívají, a mnoho široce používaných projektů je udržováno chabě. Přineste tři nebo čtyři závislosti, na nichž váš produkt nejvíc stojí, a u každé se ptejte, kolik lidí by muselo odejít, než by se to stalo vaším problémem. Neumíte-li odpovědět, je to posouzení, které si dlužíte.

3. **Zajišťujeme si při koupi proprietárního softwaru ochrany pro odchod předem?** Proprietární software nabízí odpovědnost a pohodlí výměnou za kontrolu a skrytým nákladem je uzamčení: náklady přechodu, které dodavateli dovolují zdražit nebo zhoršit službu s malou možností obrany. Ochrany vyjednejte před podpisem, dokud máte páku: export dat v otevřených formátech, zdokumentovaná API a úschovu zdrojového kódu, která uvolní zdroj, pokud dodavatel selže. U open source je vaší cestou ven možnost forknout; u proprietárního musíte odchod zapsat do smlouvy. Přineste své nejkritičtější proprietární systémy a ptejte se, co se skutečně stane, když dodavatel zdvojnásobí cenu nebo zkrachuje. Zní-li odpověď „uvízli jsme“, opravte smlouvu při obnově.

4. **Jak u softwaru, který stavíme sami, rozhodujeme, co otevřít a co držet uzavřené, a kdo má pravomoc tuto volbu učinit?** Spletete-li to jedním směrem, rozdáte právě ten kód, který vás odlišuje; spletete-li to druhým, hromadíte komoditní instalatérskou práci, jejíž údržbu by komunita ráda sdílela. Soutěžící tlaky jsou skutečné: inženýři chtějí náborový a reputační potenciál veřejného repozitáře, zatímco produkt a právníci se obávají, že rivalům předají výhodu nebo vystaví bezpečnostně citlivou heuristiku. Přineste poctivou klasifikaci svých systémů na posláním rozlišující a nerozlišující infrastrukturu a jmenujte osobu nebo radu, která vydání schvaluje, protože ad hoc rozhodnutí toho, kdo zrovna poslal repozitář do světa, je cestou, jak unikají korunovační klenoty. U velkého podniku je otázkou strategie portfolia a ve státní správě se střetává se zásadou „veřejné peníze, veřejný kód“, že software placený daňovými poplatníky má být ve výchozím stavu veřejný, proto předem rozhodněte, které výjimky (národní bezpečnost, odhalování podvodů, osobní údaje) ospravedlňují držet kód uzavřený.

5. **Zachycují naše srovnání postavit, nebo koupit plné celkové náklady vlastnictví, nebo stále bereme nulový licenční poplatek jako nulový náklad?** Nejčastější finanční chybou s open source je číst „zdarma k pořízení“ jako „zdarma k provozu“ a pak zjistit, že integrace, provoz, bezpečnostní reakce a placená podpora zastiňují jakoukoli ušetřenou licenci. Napětím je, že proprietární předplatné na faktuře vypadá draho a skrývá přirážku za uzamčení a otevřená komponenta vypadá na faktuře zdarma a přesouvá náklady na vaše vlastní lidi. Přineste srovnatelný model TCO pro dvě nebo tři skutečná rozhodnutí: pořízení, integraci, provoz, podporu, školení, aktualizace, bezpečnostní reakci a nakonec náhradu, oceněné přes plný život, ne jen první rok. V podnikovém nebo státním majetku přidejte náklady samotného provozního modelu, protože vlastní podpora open source vyžaduje interní dovednosti, které musíte naverbovat a udržet, a srovnání, které tyto řádky vynechá, berte jako doklad, ne jako analýzu.

6. **Posuzujeme bezpečnost komponenty podle její praxe, nebo se opíráme o nálepku otevřenosti, ať jde o „mnoho očí“, nebo o utajení uzavřeného kódu?** Obě výchozí polohy jsou pastí: „mnoho očí“ vás chrání jen tehdy, když kvalifikovaní lidé kód skutečně revidují, a mnoho široce používaných otevřených projektů stojí na jediném vyčerpaném správci, zatímco uzavřený zdroj, který spoléhá na to, že ho útočníci nevidí, je bezpečnost skrze utajení, ne kontrola. Na debatě záleží, protože mění, kde utratíte vzácné bezpečnostní úsilí, a poctivou odpovědí je, že oba modely nesou riziko dodavatelského řetězce, open source přes kompromitované nebo opuštěné závislosti a proprietární přes neprůhledné aktualizační kanály, které nemůžete prozkoumat. Přineste doklady ke svým nejkritičtějším komponentám: kdo je skutečně reviduje, jak rychle se záplatují bezpečnostní oznámení, zda jsou verze zafixované a původ ověřený a zda generujete SBOM. U velkého nebo státního majetku to navažte na nákup a povinnosti průběžného skenování, protože regulátor se zeptá, co jste prozkoumali, ne zda byl zdroj veřejný.

## Pohled podle sektoru

**Startup.** S krátkou přistávací dráhou stavíte na open-source základech, protože si nemůžete dovolit licenční poplatky a chcete mít volnost forknout, když projekt uvázne. Před dodáním spusťte analýzu složení, aby vás silně copyleftová knihovna potichu nezavázala zveřejnit vlastní zdroj, a svou jedinou skutečnou odlišnost držte přísně uzavřenou. Otevřete zdroj malého nekritického nástroje, pokud to pomáhá náboru, ale neberte si údržbovou zátěž, kterou neunesete.

**Malá firma.** Bez vlastního právníka nebo platformového specialisty berte licenci jako riziko, které nesmíte špatně přečíst, spíš než jako téma, které ovládnete. Upřednostňujte podporované proprietární nástroje nebo komerční open-source distribuce, kde záplaty a odpovědnost vlastní dodavatel, protože vlastní podpora zásobníku, který neumíte provozovat, je falešná úspora. Když přesto přijmete bezplatnou komponentu, ověřte, že její licence vaše užití dovoluje a že je projekt skutečně udržován, ne opuštěný.

**Podnik.** Ve velkém je problémem konzistence napříč mnoha týmy: psaná licenční politika, automatizovaná analýza složení softwaru a generování SBOM v každé pipeline a rozhodnutí postavit, nebo koupit založená na TCO místo zvyku jednotlivých týmů. Otevřený i proprietární software řiďte jako jedno portfolio, v nákupu standardizujte ochrany pro odchod, jako jsou otevřené formáty a úschova zdrojového kódu, a sledujte zdraví kritických závislostí, aby se jediný opuštěný projekt nestal incidentem. Řiďte i stranu výrobce jasným pravidlem, co organizace otevírá a co drží uzavřené.

**Státní správa.** Pravidla zadávání zakázek, povinnosti transparentnosti a veřejná odpovědnost utvářejí každou volbu. Zvažte zásadu „veřejné peníze, veřejný kód“, tedy že software placený daňovými poplatníky má být ve výchozím stavu veřejný, pro podporu znovupoužití mezi úřady a digitální suverenity a vyčleňte úzké výjimky pro bezpečnostně citlivý kód a kód s osobními údaji. Od každého proprietárního dodavatele vyžadujte export dat v otevřených formátech a úschovu zdrojového kódu, aby selhání dodavatele nemohlo veřejnou službu nechat na suchu, a necitlivý zdroj zveřejněte, aby si občané mohli auditovat pravidla, která je řídí.

## Příklady

**Startup.** Startup se třemi zakladateli staví celý produkt na open-source základech (Linux, open-source databáze, webový framework), protože si nemůže dovolit licenční poplatky a chce mít volnost forknout, když projekt uvázne. Před dodáním jeden ze zakladatelů spustí analýzu složení a zachytí silně copyleftovou knihovnu, která by je donutila zveřejnit proprietární párovací algoritmus, takže ji vymění za permisivně licencovaný ekvivalent. Tento algoritmus, svou jedinou odlišnost, drží přísně uzavřený a otevřou zdroj jen malého interního logovacího nástroje, aby budovali dobrou vůli a lákali inženýry.

**Podnik.** Velká pojišťovna provozuje jádrovou platformu na open-source základech: Linux, široce používaná open-source databáze a orchestrátor kontejnerů. Kupuje ale proprietární sadu pro pojistně-matematické modelování, protože doménová odbornost dodavatele, regulatorní certifikace a smlouva o podpoře za poplatek stojí a srovnatelná otevřená alternativa není. Platí předplatné **komerčního open source** (dodavatelem podporované distribuce otevřených komponent), aby získala odpovědnost a záplaty pro instalatérskou vrstvu, zatímco cenový algoritmus, který ji odlišuje, drží přísně proprietární a interní. Každou volbu řídí analýza TCO (kapitola 10.10), ne ideologie.

**Státní správa.** Národní daňový úřad podle politiky „veřejné peníze, veřejný kód“ staví novou službu způsobilosti k dávkám z open-source komponent a otevřených standardů (kapitola 3.8), aby ji ostatní úřady mohly znovu použít a občané mohli auditovat pravidla. Necitlivý kód zveřejňuje ve veřejném repozitáři a z bezpečnostních důvodů si ponechává uzavřené jen heuristiky odhalování podvodů. To snižuje uzamčení u dodavatele a posiluje digitální suverenitu (kapitola 10.11). Pravidla zadávání zakázek (kapitola 10.3) vyžadují, aby každá proprietární komponenta poskytovala export dat v otevřených formátech a úschovu zdrojového kódu, které zaručí kontinuitu, pokud dodavatel selže.

## Obchodní zdůvodnění: motivace, ROI a TCO

Finanční přitažlivost open source, tedy chybějící licenční poplatek, je nejméně spolehlivou částí zdůvodnění, protože pořízení je malý zlomek TCO. Trvanlivé výnosy jsou strategické: svoboda od uzamčení (možnost změnit nebo opustit dodavatele bez přepracování architektury), auditovatelnost pro bezpečnost a soulad, rychlejší přijetí, protože si inženýři mohou vyzkoušet, než se zaváží, a sdílená údržba komoditního kódu napříč celým odvětvím. Protilehlé náklady jsou skutečné. Integraci, provoz, bezpečnostní reakci a často i placenou podporu musíte dodat vy a špatně zvolený neudržovaný projekt může na incidentech stát víc, než by stála kterákoli licence.

Obchodní zdůvodnění proprietárního softwaru je odpovědnost a pohodlí: jediný dodavatel odpovědný za produkt, vymahatelná smlouva o podpoře, integrované funkce a předvídatelné rozpočtování. Skrytým nákladem je uzamčení, náklady přechodu, které dodavateli dovolují zdražit nebo zhoršit službu s malou možností obrany, plus závislost na solventnosti a roadmapě dodavatele. Běžné **obchodní modely** tuto hranici rozmazávají: **[open core](https://en.wikipedia.org/wiki/Open-core_model)** (otevřený základ s proprietárními placenými doplňky), **duální licencování** (tentýž kód nabízený pod copyleftovou i placenou komerční licencí), **[software jako služba](https://en.wikipedia.org/wiki/Software_as_a_service) (SaaS)** (software běží jako hostovaná služba, kterou si pronajímáte a u níž může být zdroj irelevantní, protože binárku nikdy nevlastníte) a modely **podpory a předplatného**, které prodávají službu kolem jinak bezplatného kódu.

Pro výrobce může být ROI z **otevření zdroje vlastního nerozlišujícího softwaru** podstatná. Vnější přispěvatelé snižují vaši údržbovou zátěž. Projekt se stává náborovým a reputačním aktivem. Vnější přijetí dělá z vašeho standardu standard de facto. Státní správě přináší transparentnost a znovupoužití napříč veřejným sektorem. Strategické pravidlo je prosté: otevřete komoditu, abyste sdíleli její náklady a vypěstovali ekosystém, a to, co vás odlišuje, držte uzavřené, abyste chránili výhodu, která financuje všechno ostatní.

## Antivzory a úskalí

- **„Zdarma znamená zdarma“:** brát nulové pořizovací náklady jako nulové TCO a pak podfinancovat provoz a podporu.
- **Slepota k licencím:** zabudovat silně copyleftový kód do distribuovaného proprietárního produktu a spustit povinnosti, se kterými jste nikdy nepočítali.
- **Víra v „mnoho očí“:** předpoklad, že otevřený projekt je auditovaný, když má jednoho přetíženého správce a žádný bezpečnostní přezkum.
- **Bezpečnost skrze utajení:** víra, že uzavřený zdroj je bezpečný jen proto, že ho útočníci nemohou číst.
- **Ideologický absolutismus:** nařízení „vše otevřené“ nebo „vše proprietární“ místo volby po komponentách podle zásluh a TCO.
- **Ignorování původu:** natahování závislostí bez SBOM, fixace verzí a ověření dodavatelského řetězce (kapitola 4.2).
- **Otevření korunovačních klenotů:** vydání právě toho kódu, který vás odlišuje, a rozdání výhody.
- **Forknout a zapomenout:** forknutí opuštěného projektu bez kapacity fork skutečně udržovat.

## Model zralosti

**Úroveň 1 (Zahájení).** Open-source i proprietární komponenty vstupují do majetku ad hoc. Licence se nečtou, neexistuje inventář ani SBOM a volba mezi modely se dělá ze zvyku nebo jen podle ceny. Riziko opuštění a licenční riziko vyplouvají, až když se něco rozbije, a každý tým reaguje po svém.

**Úroveň 2 (Rozvoj).** Některé týmy začínají se základními praxemi: inventář komponent a licencí, hrubý přehled přijatelných licencí a občasná analýza složení softwaru. Rozhodnutí postavit, nebo koupit a otevřít, nebo uzavřít se zapisují, ale disciplína je skvrnitá a mezi týmy nekonzistentní, takže překvapení z copyleftu nebo bus factoru může proklouznout tam, kde se návyk neuchytil.

**Úroveň 3 (Standardizace).** Zdokumentovaný rámec řídí spotřebu i produkci v celé organizaci. Komponenty se vybírají podle TCO a zdraví projektu, licence se v pipeline vynucují automaticky, takže porušení zablokuje sestavení, SBOM se generují samozřejmě a výslovná politika uvádí, co organizace otevírá a co drží uzavřené. Ochrany pro odchod, jako otevřené formáty a úschova zdrojového kódu, jsou v nákupu standardem a každý tým se řídí stejnými pravidly, ne vlastními.

**Úroveň 4 (Řízení).** Program se měří a řídí proti základním hodnotám. Organizace sleduje metriky jako pokrytí produktů SBOM, podíl závislostí porušujících politiku, střední dobu záplatování zveřejněné zranitelnosti v závislosti, skóre bus factoru a zdraví kritických projektů a realizované TCO proti odhadu, který každou volbu zdůvodnil. Prahy spouštějí akci: komponenta, jejíž údržba vázne nebo jejíž zpoždění záplat se posune za cíl, se na základě dokladů označí k náhradě a rozhodnutí o otevřenosti a o tom, zda stavět, či koupit, se přezkoumávají proti číslům, místo aby se hájila ze zvyku.

**Úroveň 5 (Orchestrace).** Open-source strategie je záměrná obchodní schopnost, integrovaná napříč organizací a průběžně zlepšovaná. Organizace přispívá do projektů, na kterých závisí, a někdy je i spravuje, samozřejmě otevírá svůj nerozlišující software a data o zdraví závislostí a TCO vrací do nákupu, bezpečnosti a produktového plánování. Běžně převažuje portfolio otevřeného a proprietárního softwaru a přizpůsobuje se posunům nákladů, rizik, suverenity a strategické výhody dřív, než si vynutí krizi.

## Náměty k diskusi

- Kde ve vašem majetku by ztráta jediného dodavatele nebo správce byla existenční a jaký je váš plán odchodu?
- Které z vašich systémů jsou komodity, které byste mohli otevřít, a které skutečné odlišnosti k ochraně?
- Bere vaše organizace „mnoho očí“ jako skutečnou bezpečnostní kontrolu, nebo jako neprověřený předpoklad?
- Pro čtenáře z veřejného sektoru: co by výchozí zásada „veřejné peníze, veřejný kód“ změnila ve vašem příštím nákupu?
- Jak dobře vaše srovnání TCO zachycují provozní a podpůrné náklady, které na vás open source přesouvá?

## Hlavní poznatky

- **Otevřené, nebo uzavřené určuje licence**, ne cena; znejte rozdíl mezi svobodou a bezplatností a mezi permisivní a copyleftovou licencí.
- **Žádný model není ze své podstaty bezpečnější ani levnější.** Posuzujte praxi projektu a jeho plné TCO, ne nálepku otevřenosti.
- **Otevřenost je nejsilnější protilátkou na uzamčení** a přináší auditovatelnost, přenositelnost a možnost forknout; proprietární software nabízí odpovědnost a pohodlí výměnou za kontrolu.
- **Rozhodujte po komponentách podle zásluh** a modely mísete záměrně, ne podle ideologie.
- **Jako výrobce otevírejte komoditu a to, co vás odlišuje, držte uzavřené** a ve státní správě zvažte „veřejné peníze, veřejný kód“ kvůli transparentnosti, znovupoužití a suverenitě.

## Reference a další četba

- Eric S. Raymond, *The Cathedral and the Bazaar*
- Nadia Eghbal, *Working in Public: The Making and Maintenance of Open Source Software*
- Karl Fogel, *Producing Open Source Software: How to Run a Successful Free Software Project*
- Adrian Cockcroft and others, various O'Reilly titles on open-source strategy and operations
- Free Software Foundation, *The Free Software Definition* (and the GNU General Public Licence texts)
- Open Source Initiative, *The Open Source Definition* and approved-licence list
- Free Software Foundation Europe, *Public Money, Public Code* campaign materials
- Yochai Benkler, *The Wealth of Networks*
