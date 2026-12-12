# 4.2 Aplikační bezpečnost

## Přehled a motivace

Aplikační bezpečnost je místo, kde se abstraktní hrozby setkávají s konkrétním kódem. Většina průniků, které se dostanou do titulků, má kořen v chybě na aplikační vrstvě: injekci, rozbitém autentizačním toku, vystaveném tajemství nebo kompromitované závislosti. Pro velké týmy dodávající mnoho služeb není těžké vědět, že tyto chyby existují. Těžké je jim bránit konzistentně napříč rozlehlou kódovou bází napsanou tisíci rukou během mnoha let.

Pro podniky je aplikační bezpečnost věcí důvěry zákazníků a regulační povinnosti. Chyba v přihlašovacím toku nebo platební cestě může spustit podvody, pokuty a povinné ohlášení průniku. Státní systémy čelí stejným technickým rizikům s daty vyšších sázek: nárok na dávky, daňové záznamy, data trestní justice a národní infrastruktura. V obou prostředích je aplikace vstupními dveřmi a útočníci ji neustále a automaticky zkoušejí.

Tato kapitola pokrývá praktiky, které udržují aplikace odolné: znalost běžných tříd zranitelností a obranu proti nim, validaci vstupů a kódování výstupů, správnou autentizaci a autorizaci, správu tajemství a zabezpečení softwarového dodavatelského řetězce, který stále víc určuje vaši skutečnou plochu útoku.

*Viz také:* kapitola 4.1 (základy bezpečnosti, modelování hrozeb a bezpečný životní cyklus vývoje), kapitola 10.3 (dodavatelský řetězec a licencování open source) a kapitola 10.2 (SBOM, rizika a záruky).

## Klíčové zásady

- **Nikdy nedůvěřujte vstupu.** Se všemi daty překračujícími hranici důvěry zacházejte jako s nepřátelskými, dokud nejsou ověřena.
- **Bezpečné výchozí hodnoty.** Bezpečná cesta by měla být snadná; nebezpečné chování by mělo vyžadovat záměrnou, viditelnou námahu.
- **Selhávejte zavřeně.** Když bezpečnostní kontrolu nelze dokončit, přístup odepřete, ne povolte.
- **Obrana do hloubky na aplikační vrstvě.** Kombinujte validaci, kódování, parametrizaci a ochrany frameworku; nespoléhejte na jednu.
- **Nejmenší oprávnění pro identity a tokeny.** Přihlašovací údaje omezujte úzce a nechávejte rychle vypršet.
- **Vaše závislosti jsou váš kód.** Odpovídáte za bezpečnost všeho, co dodáváte, včetně komponent třetích stran a open source.
- **Standardy před improvizací.** Používejte prověřené rámce jako [OWASP](https://en.wikipedia.org/wiki/OWASP) (Open Worldwide Application Security Project) ASVS, místo abyste vymýšleli vlastní bezpečnostní kontroly.

## Doporučení

### Znejte a braňte OWASP Top 10, ověřujte pomocí ASVS

OWASP Top 10 je oborový základní seznam nejkritičtějších rizik webových aplikací: rozbité řízení přístupu, kryptografická selhání, injekce, nebezpečný návrh, chybná bezpečnostní konfigurace, zranitelné komponenty, selhání autentizace, selhání integrity dat, selhání logování a padělání požadavků na straně serveru (SSRF). Berte ho jako povinnou znalost každého inženýra, ne jen jako referenci pro soulad k založení.

Pro důsledný, testovatelný standard přijměte **OWASP Application Security Verification Standard (ASVS)**. ASVS definuje bezpečnostní požadavky na třech úrovních jistoty a dává vám konkrétní, auditovatelné kontroly, podle nichž navrhovat i testovat. Vyberte úroveň odpovídající riziku každé aplikace a ověřujte proti ní.

### Validujte vstupy a kódujte výstupy

Chyby injekce zůstávají mezi nejškodlivějšími právě proto, že se tak snadno zanesou. Braňte se vrstvenými kontrolami:

- **Validujte vstup** proti přísným seznamům povolených hodnot (očekávaný typ, délka, formát, rozsah). Kde můžete, odmítejte, místo abyste čistili.
- **Používejte parametrizované dotazy** a [připravené příkazy](https://en.wikipedia.org/wiki/Prepared_statement) pro veškerý přístup k databázi; nikdy nesestavujte SQL spojováním řetězců. Bezpečné stavitele dotazů a ORM (objektově relační mapovače) používejte správně.
- **Kódujte výstup** podle kontextu. HTML, atributy HTML, JavaScript, URL a CSS vyžadují každé jiné kódování. Spoléhejte na automatické escapování frameworku a znejte jeho meze.
- **Braňte se [cross-site scriptingu](https://en.wikipedia.org/wiki/Cross-site_scripting) (XSS)** kódováním výstupu a silnou politikou Content Security Policy jako druhou vrstvou.
- **Braňte se injekci do příkazů a šablon** tím, že nebudete spouštět shell s nedůvěryhodnými daty a budete používat šablony bez logiky nebo v sandboxu.

### Autentizaci a autorizaci udělejte správně

Autentizace prokazuje, kdo uživatel je. Autorizace rozhoduje, co smí dělat. Obojí selhává často, proto je udělejte správně.

- Upřednostňujte zavedené protokoly: **[OAuth 2.0](https://en.wikipedia.org/wiki/OAuth)** pro delegovanou autorizaci a **[OpenID Connect](https://en.wikipedia.org/wiki/OpenID_Connect) (OIDC)** pro autentizaci. Nestavte je od nuly.
- Vynucujte **[vícefaktorovou autentizaci](https://en.wikipedia.org/wiki/Multi-factor_authentication) (MFA)**, zejména u privilegovaného a administrátorského přístupu.
- Hesla ukládejte jen jako solené hashe moderním, pomalým, paměťově náročným algoritmem (například [Argon2](https://en.wikipedia.org/wiki/Argon2) nebo [bcrypt](https://en.wikipedia.org/wiki/Bcrypt)). Přihlašovací údaje v čitelné podobě nikdy neukládejte ani nelogujte.
- **Relace** spravujte pečlivě: generujte kryptograficky silné tokeny, nastavujte příznaky cookie Secure a HttpOnly, rotujte při změně oprávnění a nechávejte vypršet nečinné relace.
- Vynucujte **autorizaci na serveru u každého požadavku** a ověřujte, že ověřený subjekt daný zdroj vlastní nebo k němu smí. Rozbitá autorizace na úrovni objektu (přístup k cizímu záznamu změnou ID) je jednou z nejčastějších a nejzávažnějších chyb API.
- Kde je to praktické, autorizační logiku centralizujte, aby politika byla konzistentní a auditovatelná.

### Spravujte tajemství a rotujte klíče

Tajemství zapsaná natvrdo ve zdrojovém kódu jsou trvalou příčinou průniků. Vybudujte disciplinovaný zvyk správy tajemství:

- Tajemství ukládejte do specializovaného správce tajemství nebo trezoru, nikdy do zdrojového kódu, konfiguračních souborů ani proměnných prostředí zapsaných do správy verzí.
- Commity a repozitáře automaticky kontrolujte na uniklá tajemství a blokujte sloučení, která je zavádějí.
- Klíče a přihlašovací údaje rotujte pravidelně a ihned při jakémkoli podezření na vystavení. Upřednostňujte krátkodobé, automaticky vydávané údaje před dlouhodobými statickými.
- Na každé tajemství uplatněte nejmenší oprávnění: omezte ho přesně na to, co potřebuje.
- Tajemství šifrujte v klidu i při přenosu a auditujte přístup k nim.

### Zabezpečte softwarový dodavatelský řetězec

Moderní aplikace se většinou skládají z komponent třetích stran, což z dodavatelského řetězce dělá primární plochu útoku.

- U každé aplikace udržujte **[soupis softwarových komponent](https://en.wikipedia.org/wiki/Software_bill_of_materials) (SBOM)**, abyste přesně věděli, co dodáváte, a mohli rychle reagovat, když se objeví nová zranitelnost.
- Závislosti průběžně skenujte (analýza složení softwaru, SCA) a známě zranitelné komponenty rychle napravujte.
- Verze závislostí připínejte a ověřujte; používejte zámkové soubory a důvěryhodné registry.
- Pro zvýšení integrity sestavení přijměte **SLSA** (Supply-chain Levels for Software Artifacts) a generujte atestace **provenance** popisující, jak artefakty vznikly.
- **Artefakty podepisujte** a podpisy před nasazením ověřujte, abyste mohli věřit, že běží to, co jste postavili.
- Zabezpečte samotný sestavovací systém; kompromitovaná CI pipeline může vstříknout škodlivý kód do každého navazujícího konzumenta.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| Koupit/přijmout poskytovatele identit (OIDC) | Prověřený praxí, vestavěné MFA, méně kódu k zabezpečení | Závislost na dodavateli, integrační úsilí, náklady |
| Postavit vlastní autentizaci | Plná kontrola, žádná externí závislost | Mimořádně snadné udělat chybu, vysoká údržba |
| Přísná validace seznamem povolených | Zablokuje celé třídy zranitelností | Může rozbít legitimní okrajové případy, víc práce předem |
| Krátkodobé přihlašovací údaje | Malé okno průniku, automatické odvolání | Vyžaduje robustní infrastrukturu vydávání |
| Agresivní aktualizace závislostí | Méně známých zranitelností | Neklid, možné rozbíjející změny, zátěž testování |
| SBOM + podepisování + provenance | Rychlá reakce na incidenty, ověřitelná důvěra | Investice do nástrojů a procesu, kulturní změna |

Opakujícím se kompromisem je důslednost předem versus průběžná expozice. Postavit vlastní autentizaci nebo vynechat hygienu závislostí působí dnes rychleji a později stojí ohromně. Přijmout prověřené standardy a automatizované kontroly dodavatelského řetězce stojí úsilí nyní, ale promění neomezené, nepředvídatelné riziko v řízené a omezené. U velkých týmů záleží nejvíc na násobiteli automatizace: kontrola uplatněná jednou v šabloně vyšlapané cesty chrání každou službu, která ji použije.

## Otázky k diskusi s týmem

1. **Které kontroly ASVS zapečete do frameworku vyšlapané cesty, aby je inženýři dostali zadarmo?** Tah s největší pákou pro velký tým je udělat z bezpečné cesty výchozí, aby kontrola napsaná jednou ve sdíleném frameworku chránila každou službu, která ho přijme. Rozhodněte, které požadavky ASVS (parametrizované dotazy, kódování výstupu, příznaky bezpečných relací, autorizační kontroly na serveru) patří do šablony, ne do paměti každého inženýra. U podnikových a státních portfolií také rozhodněte, které aplikace potřebují ASVS úrovně 2 a které úrovně 3, a navažte to na citlivost dat, jichž se každá dotýká. Přineste seznam služeb a označte, které už tyto výchozí hodnoty dědí a které implementují bezpečnost ručně, protože právě v ručně psaných se skrývá injekce a rozbité řízení přístupu. Žijí-li bezpečné výchozí hodnoty jen na wiki stránce, pod tlakem dodávek se přeskočí, proto je vložte do kódu.

2. **Jak najdete a opravíte rozbitou autorizaci na úrovni objektu napříč všemi API, ne jen novými?** Přístup k cizímu záznamu změnou ID je jednou z nejčastějších a nejzávažnějších chyb API a skrývá se ve starších koncových bodech vzniklých před vašimi současnými standardy. Autorizace na serveru u každého požadavku a každého objektu je pravidlo, ale těžké je ověřit, že platí napříč rozlehlou, lety starou kódovou bází psanou mnoha rukama. Rozhodněte, zda autorizační logiku centralizujete, přidáte automatizované testy zkoušející přístup mezi nájemci, nebo nejprve provedete cílené testování nejrizikovějších API. Přineste soupis koncových bodů vystavujících identifikátory objektů a seřaďte je podle citlivosti toho, co vracejí. Bez záměrného průzkumu budete tuto chybu dál dodávat a objevíte ji, až když to udělá výzkumník nebo útočník.

3. **Jaký máte plán na příští rozšířenou zranitelnost závislosti: jak rychle najdete a záplatujete každou dotčenou službu?** Když se v oblíbené knihovně objeví kritická chyba, firmy s přesným SBOM identifikují dotčené služby za hodiny, zatímco jiné tráví týdny hledáním, a tento rozdíl v rychlosti rozhoduje o výši škody. Rozhodněte nyní, zda vytváříte soupis softwarových komponent pro každý artefakt, zda skenování závislostí běží v každé pipeline a kdo vlastní rozhodnutí o nouzové záplatě. U regulovaných a státních kupujících jsou SBOM a podepsaná provenance stále častěji podmínkou obchodu, takže tato připravenost chrání i tržby. Přineste poctivou odpověď na cvičení: vyberte knihovnu, kterou široce používáte, a změřte, jak dlouho trvá vyjmenovat každou službu, která ji dodává. Měří-li se odpověď ve dnech, investujte do inventáře a podepisování dřív, než vás k tomu donutí příští incident.

4. **Jak přejdete od dlouhodobých statických tajemství ke krátkodobým, automaticky vydávaným údajům a které systémy tomu dnes brání?** Zapsaná natvrdo a dlouhodobá tajemství jsou trvalou příčinou průniků a náprava, krátkodobé údaje vydávané na požádání, závisí na infrastruktuře vydávání, kterou starší systémy často neumějí používat. U velkého týmu je nebezpečím nerovnoměrné přijetí: moderní platforma rotuje klíče každou hodinu, zatímco starší služba stále dodává statické heslo k databázi v konfiguračním souboru. Rozhodněte, které zátěže už umějí konzumovat správce tajemství nebo systém identit zátěží, které potřebují nejdřív investici a kdo vlastní runbook rotace v okamžiku podezření na únik klíče. Přineste soupis všech používaných přihlašovacích údajů, jejich životnost, plochu dopadu při vystavení a to, zda by je kontrola commitů zachytila před sloučením. V podnikovém a státním prostředí to svažte s auditem: kontroloři stále více očekávají důkaz rotace, omezeného přístupu a logování přístupu u každého tajemství a statický údaj, který neumíte rotovat bez výpadku, je nález čekající na sepsání.

5. **Kde stále provozujete doma vyrobenou nebo nekonzistentní autentizaci a jaký je plán sjednotit na prověřené protokoly?** Stavba autentizace je jedním z nejsnazších způsobů, jak zanést jemné, zneužitelné chyby, a přesto většina velkých souborů systémů nese aspoň jeden starý přihlašovací tok, který předchází rozhodnutí standardizovat na OAuth 2.0 a OIDC. Soupeřící tlaky jsou skutečné: migrace starého toku riskuje rozbití existujících uživatelů a integrací, kdežto jeho ponechání nechává cíl vysoké hodnoty nedostatečně bráněný. Rozhodněte, zda sjednotíte na jediného poskytovatele identit, jednotně vynutíte MFA a stanovíte termín vyřazení každého zakázkového toku, nebo přijmete zdokumentované výjimky s kompenzačními kontrolami. Přineste mapu všech autentizačních cest ve flotile, které vynucují MFA, které ukládají hesla moderním paměťově náročným hashem a které jsou vlastní. U podnikových a státních portfolií přidejte úhel souladu: standardy jako NIST SP 800-63 stanoví konkrétní očekávání pro jistotu identity a doma vyrobený tok, který je neumí prokázat, neprojde auditem ani revizí oprávnění k provozu.

6. **Jak ověřujete, že tyto kontroly v produkci skutečně drží, a dokážete to prokázat důkazy, ne tvrzením?** Napsat bezpečnou výchozí hodnotu není totéž jako vědět, že ji každá služba stále ctí, a kontroly tiše hnijí, jak se mění kód, hromadí výjimky a dodávají nové koncové body. U velkého týmu je otázkou pokrytí: které služby provádějí statickou analýzu, skenování závislostí a dynamické nebo penetrační testování a jak víte, že ty, které je vynechávají, nejsou vaše nejrizikovější aplikace? Rozhodněte, co ověření je povinné v pipeline a co periodické, kdo třídí nálezy a jaké důkazy uchováváte, abyste ukázali, že kontrola byla k danému datu otestována a prošla. Přineste současnou mapu pokrytí, střední dobu nápravy podle závažnosti a seznam aplikací bez nedávného testu. V regulovaném a státním kontextu tento důkaz není volitelný: auditoři, schvalující úředníci i vyšetřovatelé průniků všichni žádají důkaz, že kontroly byly ověřeny, a politika bez záznamů o testech je uspokojí zřídka.

## Pohled podle sektoru

**Startup.** Se dvěma či třemi inženýry a bez bezpečnostního specialisty je vaší pákou bezpečnost zdědit, ne postavit: přijměte spravovaného poskytovatele identit OIDC, opřete se o framework, jehož ORM ve výchozím stavu parametrizuje dotazy, a tajemství držte ve správci tajemství platformy, ne v souborech `.env`, které by kolega omylem commitnul. Zapněte automatické skenování závislostí, které otevírá záplatovací pull requesty, a to považujte zatím za dost. Nestavte vlastní autentizaci ani kryptografii, protože jediný vstříknutý dotaz nebo jeden uniklý klíč může firmu ukončit dřív, než bude mít zákazníky.

**Malá firma.** Specialistu na aplikační bezpečnost pravděpodobně nemáte a rozpočet je napjatý, proto kupujte kontroly zabudované v nástrojích a platformách, za které už platíte, místo obsazování vyhrazené funkce. Zvolte hostovaného poskytovatele identit s MFA v ceně, spravovanou databázi, která vás vede k parametrizovanému přístupu, a hostitele repozitářů, který v základu kontroluje commity na uniklá tajemství. Vzácnou pozornost soustřeďte na základy OWASP Top 10, které způsobují většinu skutečných průniků, a upřednostňujte dodavatele dodávající bezpečné výchozí hodnoty, které nelze nedbale vypnout.

**Podnik.** Napříč mnoha týmy je výzvou konzistence: zapečte kontroly ASVS do frameworků vyšlapané cesty, aby každá nová služba zdědila parametrizované dotazy, kódování výstupu, bezpečné relace a serverovou autorizaci zadarmo. Provozujte přesné SBOM a skenování závislostí v celé flotile, aby příští rozšířená zranitelnost knihovny byla věcí hodin, ne týdnů, a autorizační politiku centralizujte, aby byl přístup mezi nájemci testovatelný. Standardizujte na jednoho poskytovatele identit s vynuceným MFA a aplikační bezpečnost spravujte jako řízené portfolio s úrovněmi ASVS podle rizika a auditovanými důkazy.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí kontroly, které musíte prokázat, nejen implementovat. Služby pro občany ověřujte proti OWASP ASVS na úrovni odpovídající citlivosti dat, každý nasazovaný artefakt podepisujte a jeho provenance atestujte podle SLSA pro splnění mandátů dodavatelského řetězce a krátkodobé údaje vydávejte z centrálního trezoru s plným logováním přístupu. Počítejte s tím, že auditorům a schvalujícím úředníkům ukážete zdokumentovaný řetězec nakládání od zdroje k produkci, a jistotu identity sladěte s publikovanými standardy jako NIST SP 800-63.

## Příklady

**Startup.** Tříčlenný tým SaaS nestaví vlastní přihlašování a od prvního dne přijímá spravovaného poskytovatele OIDC, čímž získá MFA a bezpečné obnovy hesla, aniž píše bezpečnostně kritický kód, u něhož si nemůže dovolit chybu. Spoléhá na ORM frameworku, takže dotazy jsou ve výchozím stavu parametrizované, tajemství drží ve správci tajemství platformy, ne v souborech `.env`, které by kolega omylem commitnul, a zapíná automatické skenování závislostí, které otevře pull request, když knihovna potřebuje záplatu. Nic z toho tým nezpomaluje a znamená to, že jeden uniklý klíč nebo vstříknutý dotaz firmu neukončí dřív, než bude mít zákazníky.

**Podnik.** Maloobchodní platforma obsluhující desítky milionů nakupujících standardizuje autentizaci na OIDC přes jediného poskytovatele identit, vynucuje MFA pro zaměstnance a step-up autentizaci u vysoce hodnotných změn účtu. Veškerý přístup k databázi jde přes ORM nakonfigurované k parametrizaci dotazů a kódování výstupu jistí Content Security Policy. Po široce medializované zranitelnosti v oblíbené logovací knihovně SBOM firmě umožnil během hodin identifikovat každou dotčenou službu a během dvou dnů je záplatovat, zatímco konkurenti bez inventáře týdny hledali.

**Státní správa.** Federální úřad pro dávky staví služby pro občany ověřené proti OWASP ASVS úrovně 2, s úrovní 3 pro komponenty nakládající s nejcitlivějšími záznamy. Tajemství žijí v centrálním trezoru vydávajícím krátkodobé údaje; kontrola commitů blokuje jakýkoli uniklý klíč. Každý nasazovaný artefakt je podepsán a jeho provenance atestována podle SLSA, čímž se splňuje federální mandát ověřitelných softwarových dodavatelských řetězců a auditoři dostávají jasný řetězec nakládání od zdroje k produkci.

## Obchodní zdůvodnění: motivace, ROI a TCO

Výdaje na aplikační bezpečnost snižují nejpravděpodobnější a nejdražší kategorii průniků. Celkové náklady vlastnictví zahrnují nástroje (skenery, správce tajemství, poskytovatele identit), inženýrský čas na nápravu nálezů a mírné tření bezpečných výchozích hodnot. Proti tomu postavte cenu vynechání: průniky injekcí a rozbitým řízením přístupu rutinně vystavují miliony záznamů a spouštějí regulační pokuty, povinná oznámení, ztráty z podvodů, sprinty nápravy a poškození pověsti, které roky tlumí tržby.

Návratnost je nejsilnější, když jsou kontroly automatizované a znovu použité. Jediná dobře nakonfigurovaná integrace identit, jedna zpevněná dotazovací vrstva ve sdíleném frameworku a jedna pipeline blokující zranitelné závislosti chrání celou flotilu za mezní náklad na službu. Zejména kontroly dodavatelského řetězce se z volitelných staly nezbytnými: kompromitovaná závislost může z každého vašeho zákazníka udělat oběť a regulátoři i podnikoví kupující stále častěji vyžadují SBOM a podepsanou provenance jako podmínku obchodu. Při přesvědčování vedení investici navažte na konkrétní pojmenovaná rizika a na požadavky zadávání zakázek a souladu, které zablokují tržby, pokud je nesplníte.

## Antivzory a úskalí

- **Vlastní kryptografie nebo autentizace.** Téměř vždy vytvoří jemné, zneužitelné chyby.
- **Validace jen na straně klienta.** Triviálně obejitelná; server musí vše ověřit znovu.
- **Čištění seznamem zakázaných.** Snaha odstranit „špatné“ znaky místo povolení dobrých; útočníci mezery najdou.
- **Tajemství ve zdrojovém kódu nebo souborech prostředí.** Nejčastější jediná příčina úniků přihlašovacích údajů.
- **Ignorování autorizace při přístupu k objektům.** Předpoklad, že ověřený uživatel smí přistoupit k jakémukoli objektu, jehož ID uhádne.
- **Závislosti nastav a zapomeň.** Nikdy neaktualizovat komponenty třetích stran, dokud to nevynutí průnik.
- **Považovat Top 10 za cílovou čáru.** Je to podlaha, ne komplexní standard; pro hloubku použijte ASVS.
- **Logování citlivých dat.** Hesla, tokeny a PII (osobně identifikovatelné informace) v logách jsou průnik čekající na příležitost.

## Model zralosti

**Úroveň 1: Zahájení.** Aplikační bezpečnost závisí na znalostech jednotlivých vývojářů a reaguje jen po incidentech. Žádné standardní kontroly. Tajemství sedí ve zdrojovém kódu. Závislosti se aktualizují zřídka. Autentizace je vlastní a ad hoc a chyby injekce či rozbitého řízení přístupu se nacházejí náhodou, ne procesem.

**Úroveň 2: Rozvoj.** Objevují se základní postupy, ale liší se tým od týmu. Šíří se povědomí o OWASP Top 10, existují některé ochrany na úrovni frameworku a správce tajemství je, ale používá se nerovnoměrně. Skenování závislostí běží občas. Nové systémy přijímají standardního poskytovatele identit, zatímco starší služby si ponechávají nedotčené vlastní přihlašovací toky.

**Úroveň 3: Standardizace.** Kontroly jsou zdokumentované a vynucované v celé organizaci. Požadavky založené na ASVS se stanoví podle úrovně rizika, parametrizované dotazy a kódování výstupu jsou normou a je vyžadován centrální poskytovatel identit s MFA. Tajemství se spravují a kontrolují automaticky, vytvářejí se SBOM a skenování závislostí běží v každé pipeline.

**Úroveň 4: Řízení.** Praxe se měří a řídí proti základním hodnotám. Pokrytí skeny a testy, střední doba nápravy podle závažnosti, podíl služeb dědících výchozí hodnoty vyšlapané cesty, stáří rotace údajů a tajemství a shoda s ASVS se sledují na dashboardech. Výjimky se zaznamenávají s datem vypršení, odchylka od základní hodnoty spouští zásah a vydání hlídají definované bezpečnostní prahy, ne úsudek.

**Úroveň 5: Orchestrace.** Bezpečnost se průběžně zlepšuje a integruje napříč organizací. Bezpečné výchozí hodnoty jsou zabudovány do frameworků vyšlapané cesty, takže bezpečná cesta je automatická, všude se používají krátkodobé údaje a plné záruky dodavatelského řetězce s podepisováním a provenance (SLSA) jsou standardem. Ověřování je průběžné, reakce na nové zranitelnosti je rychlá a měřená a každý incident se vrací do sdílených šablon, takže jedna oprava zpevní celou flotilu.

## Náměty k diskusi

1. Kde by měla autorizační logika žít, aby byla konzistentní i udržovatelná napříč mnoha službami?
2. Jak agresivně byste měli aktualizovat závislosti vzhledem ke kompromisu mezi expozicí a neklidem?
3. Jaká úroveň ASVS je vhodná pro každou třídu aplikací ve vašem portfoliu?
4. Jak odstranit dlouhodobá tajemství, aniž vytvoříte křehkou infrastrukturu vydávání?
5. Co by vyžadovalo, aby vaše organizace vytvářela a konzumovala SBOM a provenance pro každý artefakt?
6. Jak zabránit tomu, aby se bezpečné výchozí hodnoty pod tlakem dodávek vypínaly?

## Hlavní poznatky

- OWASP Top 10 je nezbytná znalost; ASVS poskytuje testovatelný standard.
- Vrstvěte validaci vstupu, parametrizaci a kódování výstupu, abyste porazili injekci a XSS.
- Používejte prověřené protokoly (OAuth 2.0, OIDC) a vynucujte MFA; autentizaci nikdy nestavte od nuly.
- Autorizaci vynucujte na serveru u každého požadavku a každého objektu.
- Tajemství nedržte ve zdrojovém kódu, spravujte je centrálně a přecházejte na krátkodobé údaje.
- Dodavatelský řetězec je primární plochou útoku; používejte SBOM, SCA, podepisování a provenance (SLSA).
- Automatizované, znovu použitelné kontroly chrání celou flotilu za mezní náklad na službu.

## Reference a další četba

- OWASP, *Top 10 Web Application Security Risks*
- OWASP, *Application Security Verification Standard (ASVS)*
- OWASP, *Cheat Sheet Series* (Input Validation, Authentication, Authorisation, Secrets Management)
- Dafydd Stuttard and Marcus Pinto, *The Web Application Hacker's Handbook*
- Aaron Parecki, *OAuth 2.0 Simplified*
- National Institute of Standards and Technology, *SP 800-63: Digital Identity Guidelines*
- Cloud Native Computing Foundation and OpenSSF, *SLSA framework* and *Supply-chain Security guidance*
