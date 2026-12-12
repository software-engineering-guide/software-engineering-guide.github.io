# 4.7 Správa identit a přístupu

## Přehled a motivace

Každý požadavek, který dopadne na vaše systémy, nese nevyslovené tvrzení: *tohle smím udělat*. Správa identit a přístupu (IAM) je disciplína rozhodování, zda je to tvrzení pravdivé. Odpovídá na dvě oddělené otázky, které lidé neustále slévají. [Autentizace](https://en.wikipedia.org/wiki/Authentication) prokazuje, kdo jste. [Autorizace](https://en.wikipedia.org/wiki/Authorization) rozhoduje, co smíte dělat, jakmile jste to prokázali. Udržte tyto dvě myšlenky v hlavě oddělené a polovina zmatku v oboru zmizí.

Pro velké týmy se identita potichu stala nejdůležitější kontrolou, kterou máte. Kapitola 4.3 říká, že identita je nový perimetr, a kapitola 4.1 na ní staví nulovou důvěru: když přestanete důvěřovat síti, zbývá už jen ověřená identita a výslovná politika. Tento posun znamená, že slabý tok obnovy hesla nebo zapomenutý služební účet už není drobná chyba. Jsou to vstupní dveře. Většina skutečných průniků nejsou chytré exploity chyb paměťové bezpečnosti; jsou to ukradené přihlašovací údaje, příliš široká oprávnění a účty, které měly být vypnuté před měsíci.

V podnikovém a státním prostředí sázky rostou. Globální podnik žongluje s desítkami překrývajících se adresářů, tisíci nástupů a odchodů měsíčně a partnery, kteří potřebují omezený přístup k výseči vašich systémů. Státní úřad k tomu přidává přihlašovací údaje na čipové kartě, nařízené úrovně jistoty identity a auditory, kteří se písemně zeptají, kdo přesně se mohl daného dne dotknout daného záznamu. Tato kapitola má vyhraněný názor na to, jak vybudovat vrstvu identit, která na tyto otázky dobře odpovídá, aniž by lidi udřela do zastavení.

## Klíčové zásady

- **Autentizace a autorizace jsou různé problémy.** Prokázání identity a udělení oprávnění potřebují oddělený návrh i oddělené revize.
- **Jedna identita, mnoho systémů.** Sjednoťte na jediný zdroj pravdy pro každou populaci identit; rozrůstání adresářů je bezpečnostní chyba.
- **Nejmenší oprávnění ve výchozím stavu.** Začněte od nulového přístupu a přidávejte záměrně, u lidí i strojů.
- **Každý přihlašovací údaj je dočasný.** Upřednostňujte krátkodobé, automaticky vydávané údaje před dlouhodobými tajemstvími.
- **Odebírání přístupu je stejně důležité jako přidělování.** Přístup, který přežívá svou potřebu, je čisté riziko.
- **Odolnost proti phishingu poráží zapamatovatelnost.** Posouvejte autentizaci k passkeys a faktorům podloženým hardwarem.
- **Stroje jsou také identity.** Zátěže, pipelines a služby potřebují spravovanou identitu, ne sdílené statické klíče.
- **Přístup je životní cyklus, ne událost.** Udělujte, revidujte a odebírejte podle plánu a prokažte, že se to stalo.

## Doporučení

### Oddělte autentizaci od autorizace a obojí centralizujte

Autentizujte přes jednoho poskytovatele identit (IdP), systém, který ověřuje identitu a vydává tokeny, jimž jiné systémy důvěřují. Pak ať si každá aplikace sama rozhoduje o autorizaci podle identity a atributů, které token nese. Toto rozdělení umožňuje zesílit autentizaci jednou, pro všechny, a jemnozrnnou logiku oprávnění držet blízko dat, která chrání. Zaveďte [jednotné přihlášení](https://en.wikipedia.org/wiki/Single_sign-on) (SSO), kdy jedna autentizace otevírá přístup k mnoha aplikacím, aby vaši lidé měli jedno silné přihlášení místo čtyřiceti slabých. Federace rozšiřuje tutéž důvěru přes hranice organizací a umožňuje identitám partnera přistupovat k vašim systémům, aniž byste spravovali jejich hesla.

### Moderní protokoly používejte k tomu, k čemu skutečně slouží

Většinu práce obstarají tři standardy a každý má svůj úkol. **OpenID Connect (OIDC)** je vrstva identity postavená na [OAuth](https://en.wikipedia.org/wiki/OAuth) 2.0; používejte ho k zodpovězení otázky *kdo je tento uživatel* u přihlášení na webu a v mobilu. **OAuth 2.0** je autorizační rámec pro delegovaný přístup; používejte ho k tomu, aby aplikace volala API jménem uživatele, aniž by kdy viděla jeho heslo (kapitola 2.3). **Security Assertion Markup Language (SAML)** je starší federační standard založený na XML; zůstává tahounem podnikového SSO do zavedených obchodních aplikací. Častou chybou je sáhnout po OAuth přímo k autentizaci. OAuth uděluje přístup ke zdrojům; OIDC sedí nad ním a zakládá identitu. Pro nová přihlášení uživatelů zvolte OIDC, SAML ponechte tam, kde to váš podnikový katalog vyžaduje, a nevymýšlejte vlastní formát tokenu.

### Udělejte autentizaci odolnou proti phishingu

Samotná hesla jsou v měřítku neobhajitelná. U každého lidského účtu bez výjimky vyžadujte vícefaktorovou autentizaci (MFA), která kombinuje něco, co znáte, co máte a co jste. Pak se posuňte dál za slabé faktory: jednorázové kódy přes SMS lze vylákat phishingem i výměnou SIM. Silným cílem jsou [passkeys](https://en.wikipedia.org/wiki/Passkey) a jejich základ, standard WebAuthn (API prohlížeče pro autentizaci s veřejným klíčem), které vážou přihlášení na soukromý klíč držený v hardwaru a na skutečný původ webu, takže falešná stránka nemůže vylákat nic, co by stálo za krádež. Passkeys jsou navíc bez hesel, za což vám uživatelé poděkují. S obnovou účtu a resetem hesla zacházejte jako se součástí autentizační plochy, protože útočník, který neporazí vaše MFA, prostě zaútočí na tok resetu.

### Řiďte životní cyklus nástup, přesun, odchod a přístup odebírejte rychle

Identita je životní cyklus. **Nastupující** potřebuje správný přístup první den. **Přesouvaný**, který mění roli, potřebuje nový přístup a, což je zásadní, potřebuje odebrat starý, jinak pomalu nahromadí klíče od celé budovy. **Odcházející** musí přijít o veškerý přístup rychle, ideálně do minut po posledním dni, napříč všemi systémy. Řiďte to z autoritativního zdroje, obvykle personálního systému, takže změna stavu tam automaticky přidělí a odebere přístup v navazujících systémech. Automatizujte to. Ruční kontrolní seznamy odchodů vždy něco minou a účet, který minou, je ten, který se objeví ve zprávě o incidentu.

### Zvolte autorizační model a vyjádřete ho jako politiku jako kód

Oprávnění udělujte pomocí [řízení přístupu podle rolí](https://en.wikipedia.org/wiki/Role-based_access_control) (RBAC), kde oprávnění přiřazujete rolím podle pracovní funkce a lidi přiřazujete rolím, protože se o něm snadno uvažuje a snadno se audituje. Po [řízení přístupu podle atributů](https://en.wikipedia.org/wiki/Attribute-based_access_control) (ABAC) sáhněte tam, kde potřebujete rozhodnutí s ohledem na kontext podle atributů jako oddělení, klasifikace dat, poloha nebo denní doba. Většina vyspělých organizací provozuje hybrid: RBAC pro hrubá udělení, ABAC pro jemné podmínky. Ať zvolíte cokoli, autorizaci vyjádřete jako **politiku jako kód**: pravidla zapsaná ve verzované, testovatelné a revidovatelné podobě, ne naklikaná v konzoli. Politika jako kód dělá rozhodnutí o přístupu auditovatelnými, porovnatelnými a konzistentními napříč prostředími a umožňuje otestovat změnu oprávnění před dodáním.

### Vynucujte nejmenší oprávnění přístupem just-in-time a PAM

Uplatňujte [zásadu nejmenšího oprávnění](https://en.wikipedia.org/wiki/Principle_of_least_privilege): každá identita dostává minimum potřebného přístupu a nic víc. Trvalé oprávnění je nepřítel, protože oprávnění udělené natrvalo je oprávnění dostupné komukoli, kdo na účet kdykoli přistane. Upřednostňujte **přístup just-in-time (JIT)**, kdy člověk požádá o zvýšená práva na ohraničené okno, po schválení je dostane a po uzavření okna o ně automaticky přijde. Pro své nejnebezpečnější účty zaveďte **správu privilegovaného přístupu (PAM)**: systém, který uchovává administrátorské údaje v trezoru, zprostředkovává a nahrává privilegované relace a vydává zvýšení na požádání. Cílem je nula trvalých administrátorských práv, aby ani plně kompromitovaný notebook nic trvalého nevydal.

### Dejte strojům a zátěžím skutečnou identitu

Lidé jsou jen polovinou vašich identit. Služby, pipelines, kontejnery a funkce se všechny někam autentizují a příliš často to dělají dlouhodobým tajemstvím vloženým do konfiguračního souboru. Statické klíče nahraďte spravovanou **identitou zátěží**: krátkodobými údaji vydávanými zátěži automaticky podle toho, kde běží a co je. Pro autentizaci mezi službami používejte vzájemné TLS (mTLS), kdy obě strany spojení předkládají certifikáty. Zbývající tajemství držte ve vyhrazeném správci tajemství s rotací, nikdy ve zdrojovém kódu ani v obrazech (kapitola 4.2). Krátkodobé, automaticky rotované údaje zátěží odstraňují nejčastější příčinu úniků cloudových údajů.

### Udělejte z identity řídicí rovinu a přístup průběžně revidujte

V architektuře nulové důvěry (kapitola 4.1) se právě v identitě politika rozhoduje a vynucuje, proto do ní podle toho investujte. Pak smyčku uzavřete **revizemi přístupů**, zvanými také recertifikace: podle plánu vlastník každého systému potvrzuje, že každý člověk i stroj s přístupem ho stále potřebuje, a odebírá, co nelze zdůvodnit. Každou událost autentizace a autorizace zapisujte do auditní stopy, která odpovídá *kdo k čemu přistoupil, kdy a podle jaké politiky* (kapitola 4.6). Revizemi přístupů bojujete proti plíživému narůstání oprávnění, pomalému hromadění, kdy žádné jednotlivé udělení nevypadalo nerozumně, ale dohromady činí účet příliš mocným.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| Centralizovaný IdP se SSO | Jedno silné přihlášení, konzistentní politika, snadný audit | Jediný bod selhání; výpadek všechny zamkne venku |
| RBAC | Jednoduché, auditovatelné, známé | Exploze rolí; hrubé pro potřeby citlivé na kontext |
| ABAC | Jemnozrnné, vnímavé ke kontextu, škáluje s atributy | Těžší navrhnout, testovat a domýšlet |
| Passkeys / WebAuthn | Odolné proti phishingu, bez hesel, silné | Obnova a ztráta zařízení vyžadují pečlivý návrh |
| Přístup just-in-time | Téměř nulová trvalá oprávnění | Tření; potřebuje rychlé, spolehlivé schvalovací cesty |
| Federace s partnery | Žádná správa cizích hesel; omezená důvěra | Důvěra závisí na hygieně partnera |
| Dlouhodobé služební klíče | Triviálně snadné nastavit | Náchylné k únikům; hlavní příčina průniků přes údaje |

Ústředním napětím je bezpečnost versus tření. Každá kontrola, která zmenšuje plochu útoku (MFA na všem, JIT zvýšení, krátké životnosti údajů), také někomu přidá krok do dne a lidé obcházejí kontroly, které bolí příliš. Vyřešte to tím, že z bezpečné cesty uděláte snadnou: SSO, aby silná autentizace byla na jedno klepnutí, passkeys, aby nebylo co psát, a automatizované přidělování, aby se správný přístup prostě objevil. Rozpočet tření vynakládejte tam, kde je plocha dopadu největší, na privilegovaný a produkční přístup, a každodenní přístup nechte téměř bez tření.

## Otázky k diskusi s týmem

1. **Jak rychle skutečně odeberete veškerý přístup někomu, kdo dnes odchází, a jak víte, že to fungovalo?** Rychlost odebírání přístupu je přímé měřítko vyspělosti identit, protože přetrvávající přístup odcházejícího je nesledovaný účet se skutečnými oprávněními. Ve velké organizaci s desítkami nepropojených systémů je poctivá odpověď často „nejsme si jisti“ a mezerou bývají aplikace, které se nikdy nenapojily na centrálního poskytovatele identit. Přineste nedávný skutečný odchod a dohledejte každý systém, kterého se mohl dotknout, s kontrolou časových značek, kdy každý přístup skutečně skončil. Stanovte cíl, například úplné odebrání do hodiny od změny stavu v personálním systému, a instrumentujte ho, abyste ho mohli prokázat, ne jen doufat. Spoléhá-li nějaký systém na to, že si někdo vzpomene na ruční krok, je to účet, který použije budoucí průnik.

2. **Kde stále máte trvalý privilegovaný přístup a dlouhodobé statické údaje a co by vyžadovalo je odstranit?** Trvalá administrátorská práva a trvalé služební klíče jsou dvě aktiva, která útočníci chtějí nejvíc, protože jsou trvanlivá a mocná. Soupište každého člověka s neustále zapnutým produkčním nebo administrativním přístupem a každou službu autentizující se statickým klíčem a poctivě se ptejte, které z nich by mohly přejít na zvýšení just-in-time nebo krátkodobou identitu zátěží. Protiúvahou je provozní strach: týmy si trvalý přístup ponechávají, protože nouzové chvíle se s ním zdají bezpečnější, proto musíte nouzové zvýšení udělat rychlým a spolehlivým, než trvalá práva odeberete. Přineste seznam na jednání a seřaďte položky podle plochy dopadu s prioritou pro produkční a administrativní přístup. Cílovým stavem je nula trvalých administrátorských práv a žádný statický klíč, který přežije jediné nasazení.

3. **Máte jednu autoritativní identitu na osobu a na zátěž, nebo několik a co vás to rozrůstání stojí?** Rozrůstání adresářů, kdy tentýž člověk existuje jako pět účtů v pěti systémech s rozcházejícími se atributy, je místo, kde se rodí mezery v odebírání přístupu i osiřelé přístupy. Sjednocení na jediný zdroj pravdy pro každou populaci identit je jednou z investic s největší pákou, jakou může velký tým udělat, protože každá navazující kontrola závisí na vědomí, že dva záznamy jsou tentýž člověk. Přineste inventář úložišť identit a zmapujte, které jsou autoritativní a které jsou pohodlné kopie, jež nikdo neřídí. Kompromisem je, že sjednocení je velká, neokázalá migrace soupeřící o pozornost s prací na funkcích. Rozhodněte, zda průběžná cena rozrůstání v auditní bolesti a riziku průniku ospravedlňuje financovat tuto migraci nyní, ne po příštím incidentu.

4. **Jsou vaše nejsilnější autentizační faktory skutečně odolné proti phishingu a co vám brání hesla navždy vyřadit?** Faktor, který útočník nemůže vylákat phishingem, je ten, který ukončí krádeže údajů jako váš dominantní vektor průniku, a passkeys vázané na WebAuthn jsou jediná široce nasaditelná volba, která tuto laťku překoná. Ve velké organizaci bývá poctivý obraz smíšený: passkeys pro někoho, jednorázové kódy přes SMS pro jiné a dlouhý ocas starších aplikací, které stále přijmou samotné heslo. Protiúvaha je skutečná, protože passkeys přesouvají těžký problém na obnovu a ztrátu zařízení a neobratný tok obnovy se stane novým měkkým cílem, na který útočník prostě přesedne. Přineste čísla pokrytí podle typu faktoru, seznam aplikací, které se stále vracejí k heslu, a navrženou cestu obnovy účtu, které byste věřili proti odhodlanému pokusu o sociální inženýrství. V podnikovém a státním prostředí navažte cíl na nařízenou úroveň jistoty, protože systém vysoké jistoty, který stále připouští phishovatelný faktor, má mezeru v souladu i v bezpečnosti.

5. **Jak rozhodujete, jaký přístup dostane každá identita, a dokážete toto rozhodnutí porovnat, otestovat a prokázat před dodáním?** Rozdíl mezi „někdo naklikal oprávnění v konzoli“ a „revidovaná, verzovaná politika“ je rozdílem mezi modelem přístupu, který umíte auditovat, a tím, za který se můžete jen omlouvat. Pro velký tým je tlak nechat každou aplikaci pěstovat vlastní zakázková pravidla, což potichu vytvoří na straně RBAC explozi rolí a na straně ABAC netestovatelné podmínky, dokud nikdo neumí říct, co dané udělení skutečně povoluje. Protiúvahou je rychlost dodávek, protože vyjádření autorizace jako politiky jako kódu přidává krok revize, který kliknutí v konzoli nemá, a týmy pod termíny se na tření zlobí, dokud je nepřesvědčí první neúspěšný audit nebo příliš široké udělení. Přineste skutečnou změnu oprávnění a dohledejte, jak by byla navržena, otestována, zrevidována a vrácena, plus počet rolí a kolik z nich nikdo neumí vysvětlit. V podnikovém a státním prostředí vás auditor požádá ukázat, kdo přesně mohl v daný den přistoupit k záznamu a podle jakého pravidla, a jen porovnatelná, testovatelná politika na to odpoví bez horečnatého shánění.

6. **Kdy naposledy revize přístupů odebrala něco skutečného a kdo odpovídá, když plíživé narůstání oprávnění zůstává bez kontroly?** Revize přístupů jsou kontrola bojující proti pomalému hromadění oprávnění, kdy žádné jednotlivé udělení nevypadalo nerozumně, a revize, která nikdy nic neodebere, je divadlo revizí, které místo bezpečí vyrábí papírování. Ve velké organizaci je způsobem selhání razítkování: vlastníci systémů recertifikují stovky položek najednou a schvalují všechny, protože skutečné posouzení každé je únavné a motivace udržet přístup plynulý je silnější než motivace ho odříznout. Protiúvahou je, že smysluplné revize stojí čas vlastníků a občas někomu rozbijí pracovní postup, když zmizí přístup, na který potichu spoléhal, proto revizi udělejte cílenou a řízenou rizikem, ne jako nerozlišený seznam. Přineste míru odebrání z posledního cyklu, průměrný počet oprávnění na osobu a doklad, kdo vlastní recertifikaci každého systému. V podnikovém a státním prostředí jmenujte pro každou revizi odpovědného úředníka a rytmus, k němuž je zavázán, protože plíživé narůstání oprávnění, které nikdo nemá za úkol zachytit, je přesně stav, který zneužívají auditoři i útočníci.

## Pohled podle sektoru

**Startup.** Identitu kupte, nestavte. Jediný hostovaný poskytovatel identit se SSO, povinnými passkeys a odchodem na jedno kliknutí dá hrstce inženýrů stav na podnikové úrovni za poplatek za uživatele. Opřete se o vestavěnou identitu zátěží poskytovatele, aby v pipeline nebyl ani jeden dlouhodobý cloudový klíč, a používejte OIDC a OAuth 2.0 z police, místo abyste vymýšleli práci s tokeny, kterou neudržíte.

**Malá firma.** Bez specialisty na identitu upřednostňujte SSO a MFA už zahrnuté v nástrojích, za které platíte, a zapněte je, místo nakupování samostatné platformy. Problém nástupu, přesunu a odchodu řešte krátkým sepsaným kontrolním seznamem vázaným na toho, kdo má na starosti nábor, a upřednostňujte passkeys, protože odstraňují zátěž helpdesku s resety hesel, na kterou nemáte koho uvolnit. Vyhněte se sdíleným přihlášením, protože jde o levný návyk, který později znemožní přiřazení i odebrání.

**Podnik.** Jde o sjednocení a správu napříč mnoha adresáři a týmy: jeden autoritativní poskytovatel identit řízený personálním systémem, automatizované toky nástupu, přesunu a odchodu, RBAC pro pracovní funkce s ABAC pro kontext a správa privilegovaného přístupu s nahráváním relací. Autorizaci vyjádřete jako politiku jako kód, aby změny byly porovnatelné a testovatelné, provozujte plánované revize přístupů, které skutečně odebírají, a standardizujte rozhraní, aby se aplikace napojovaly na centrální identitu místo toho, aby si každá pěstovala vlastní přihlášení.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost řídí návrh. Autentizaci vážte na hardwarové údaje jako čipové karty PIV nebo CAC, stanovte úrovně jistoty identity podle NIST SP 800-63, aby rizikovější systémy vyžadovaly faktory s vyšší jistotou, a udržujte neměnné auditní logy, které přesně odpovídají, kdo k čemu a kdy přistoupil. Zveřejňujte srozumitelné informace o zacházení s identitou občanů, držte oddělené zásobníky identit zákazníků a zaměstnanců a zajistěte, aby každá privilegovaná akce na citlivém systému byla zprostředkována a zaznamenána pro auditory, kteří se budou ptát.

## Příklady

**Startup.** Dvacetičlenný startup nemůže obsadit tým identit, proto si ji koupí. Každý zaměstnanec se přihlašuje přes jediného hostovaného poskytovatele identit se SSO do e-mailu, hostingu kódu, cloudové konzole a interní aplikace a passkeys jsou povinné, takže není co vylákat phishingem. Odchod je jedno kliknutí: vypnutí osoby v poskytovateli identit odřízne přístup všude naráz. Pro vlastní produkt používají OIDC k přihlášení uživatelů a OAuth 2.0, aby integrace volaly jejich API s omezenými tokeny. Autentizace služby vůči cloudu využívá vestavěnou identitu zátěží poskytovatele, takže v pipeline nikde není ani jeden dlouhodobý cloudový klíč. Stojí to skromný poplatek za uživatele a dává jim to stav identit silnější než mnoha podnikům.

**Podnik.** Nadnárodní banka deset let hromadila čtyři adresáře a stovky aplikací, některé federované přes SAML, některé s vlastním místním přihlášením. Financuje program sjednocení: jeden autoritativní poskytovatel identit řízený personálním systémem s automatizovanými toky nástupu, přesunu a odchodu, které přidělují při nástupu a odebírají do minut po ukončení. RBAC pokrývá standardní pracovní funkce, ABAC vynucuje rezidenci dat a pravidla prověrek u přeshraničního přístupu. Administrátoři nemají trvalý produkční přístup; žádají o zvýšení just-in-time přes systém správy privilegovaného přístupu, který nahrává každou relaci. Čtvrtletní revize přístupů nutí vlastníky systémů recertifikovat, nebo odebrat, a každé rozhodnutí je vyjádřeno jako politika jako kód, takže auditoři vidí přesně, co se kdy změnilo.

**Státní správa.** Federální úřad vydává svým zaměstnancům čipové karty pro ověření osobní identity (PIV) a armádní obdobu, společnou přístupovou kartu (CAC), takže autentizace je vázána na hardwarový údaj místo hesla. Program identit sleduje federální přístup FICAM (identity, credential, and access management) a stanoví úrovně jistoty identity podle pokynu Národního institutu standardů a technologie NIST SP 800-63, takže rizikovější systémy vyžadují údaje s vyšší jistotou. Služby pro občany používají samostatný zásobník zákaznických identit na nižší úrovni jistoty se silným MFA. Revize přístupů a neměnné auditní logy se přímo napájejí do důkazů průběžné autorizace úřadu (kapitola 4.6) a každá privilegovaná akce na utajovaném systému je zprostředkována a zaznamenána.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost investice do identity pochází z přesunu vašeho dominantního vektoru průniku mimo nebezpečné pásmo. Ukradené údaje a přeoprávněné účty stojí za velkou částí skutečných incidentů a každý nese těžký ocas: reakci na incident, regulační pokuty, oznámení o průniku a trvalé poškození pověsti. Samotné MFA odolné proti phishingu odstraňuje nejčastější cestu vniknutí a automatizované odebírání přístupu zavírá mezeru osiřelých účtů, která z běžného odchodu dělá expozici. Patří to k nejlevnějším snížením rizika na vynaložený dolar.

Celkové náklady vlastnictví jsou skutečné, ale ohraničené. Zahrnují licence poskytovatele identit, platformu pro správu privilegovaného přístupu a tajemství, inženýrskou práci na napojení každé aplikace na centrální identitu a průběžnou práci na revizích přístupů. Větší náklad je organizační: sjednocování adresářů a dodělávání SSO na starší aplikace je pomalá, neokázalá práce soupeřící s funkcemi. Zvažte ji proti alternativě. Roztříštěná identita utrácí tytéž peníze navždy v podobě ručního odchodového procesu, shánění před audity a resetů hesel na helpdesku, plus konečné ceny průniku, který roztříštěnost činí pravděpodobným. Při přesvědčování vedení rámujte identitu jako řídicí rovinu nulové důvěry: sjednocení a automatizace jsou jednorázová investice, která snižuje riziko průniku i opakované náklady auditů, odchodů a podpory přístupu.

## Antivzory a úskalí

- **Osiřelé účty.** Přístup přežívající osobu nebo účel, zejména nesledované služební účty a zapomenutí dodavatelé.
- **Trvalý administrátor všude.** Neustále zapnutý privilegovaný přístup místo zvýšení just-in-time, který dává každému kompromitovanému administrátorskému účtu trvalou moc.
- **Dlouhodobé statické klíče.** Služební údaje vložené do konfigurace nebo CI, které nikdy nevyprší a nakonec uniknou.
- **Rozrůstání adresářů.** Tentýž člověk jako mnoho neřízených účtů, takže se žádná změna nikdy plně nepropíše.
- **Sdílené účty.** Údaje používané několika lidmi, které ničí přiřazení a znemožňují odebrání.
- **SMS jako silný faktor.** Považovat phishovatelné, přes SIM zaměnitelné jednorázové kódy za dostatečné MFA.
- **Exploze rolí.** Tolik úzkých rolí RBAC, že se model stane neauditovatelným a nikdo neví, co role uděluje.
- **Odebírání přístupu jako ruční seznam.** Lidské kroky odchodu, které nevyhnutelně minou právě ten účet, na kterém záleží.
- **OAuth použitý k autentizaci.** Brát přístupový token jako důkaz identity místo použití OIDC.
- **Divadlo revizí.** Recertifikace přístupů orazítkované, aniž by někdo skutečně posoudil potřebu.

## Model zralosti

- **Úroveň 1, zahájení:** Každá aplikace má vlastní přihlášení. Hesla bez konzistentního MFA. Přidělování a odchody jsou ruční, reaktivní a pomalé; hromadí se osiřelé účty. Služební údaje jsou dlouhodobé statické klíče. Žádné revize přístupů; oprávnění udělená a nikdy nepřehodnocená.
- **Úroveň 2, rozvoj:** SSO pokrývá hlavní aplikace přes centrálního poskytovatele identit, ale pokrytí je mezi týmy nerovnoměrné. MFA je vyžadováno u většiny lidského přístupu. Existuje základní RBAC. Nástup, přesun a odchod jsou zčásti automatizované z personálního systému. Některé privilegované účty jsou v trezoru. Revize přístupů probíhají občas a nekonzistentně.
- **Úroveň 3, standardizace:** Sjednocený poskytovatel identit je autoritativní pro zaměstnance, s automatizovaným přidělováním a rychlým odebíráním vynuceným v celé organizaci. MFA odolné proti phishingu je standardem a je zdokumentováno. RBAC plus ABAC je vyjádřeno jako politika jako kód. Funguje správa privilegovaného přístupu s nahráváním relací. Identita zátěží nahrazuje většinu statických klíčů. Plánované revize přístupů jsou vynucované a auditované podle sepsané politiky, kterou dodržuje každý tým.
- **Úroveň 4, řízení:** Program identit se měří proti základním hodnotám a řídí daty. Sledujete dobu od změny stavu v personálním systému po úplné odebrání, pokrytí MFA a passkeys podle populace, počet účtů s trvalým privilegovaným přístupem, počet dlouhodobých statických klíčů stále v užívání, počty osiřelých účtů a míry odebrání při revizích. Metriky nesou cíle, například úplné odebrání do hodiny a nulový čistý přírůstek trvalých administrátorských udělení, a překročení prahu spouští vyšetření, ne pokrčení ramen. Změny autorizace se testují v pipeline a každé ano či ne na udělení přístupu řídí důkazy, ne zvyk.
- **Úroveň 5, orchestrace:** Identita je průběžně zlepšovaná řídicí rovina nulové důvěry, integrovaná s bezpečností, riziky a plánováním nástupů, přesunů a odchodů napříč organizací. Passkeys jsou výchozí a hesla se vyřazují. Nulových trvalých oprávnění se dosahuje zvýšením just-in-time a všechny zátěže používají krátkodobé, automaticky rotované údaje a mTLS. Autorizace je plně politikou jako kódem. Revize přístupů jsou průběžné a řízené rizikem, odebrání je téměř okamžité a každé rozhodnutí automaticky vytváří auditní důkaz. Model se přizpůsobuje, jak se mění signály rizika, a přístup utahuje nebo uvolňuje dynamicky, ne v pevném rytmu.

## Náměty k diskusi

1. Co by vyžadovalo dosažení nulového trvalého administrativního přístupu a jaká nouzová cesta by to udělala bezpečným?
2. Kde ve vašem prostředí stojí ABAC za svou složitost oproti prostému RBAC?
3. Jak agresivně byste měli vyřazovat hesla ve prospěch passkeys a jaký tok obnovy je nahradí?
4. Které aplikace jsou stále mimo vašeho centrálního poskytovatele identit a co je tam drží?
5. Jak dát partnerům a zákazníkům omezený přístup, aniž byste zdědili jejich bezpečnostní hygienu?
6. Která jediná metrika nejlépe vystihuje rychlost odebírání přístupu a měříte ji dnes?

## Hlavní poznatky

- Autentizace prokazuje, kdo jste; autorizace rozhoduje, co smíte. Navrhujte a revidujte je odděleně.
- Sjednoťte na jediného autoritativního poskytovatele identit se SSO; rozrůstání adresářů je bezpečnostní vada, ne pohodlí.
- Automatizujte životní cyklus nástupu, přesunu a odchodu a odebírání přístupu udělejte rychlým a prokazatelným.
- K přihlášení uživatelů používejte OIDC, k delegovanému přístupu k API OAuth 2.0 a SAML tam, kde ho potřebuje podnikový katalog; OAuth nepoužívejte jako autentizaci.
- Posouvejte autentizaci k passkeys a WebAuthn odolným proti phishingu; vyžadujte MFA všude a slabé faktory berte jako provizorium.
- Vynucujte nejmenší oprávnění přístupem just-in-time a správou privilegovaného přístupu; cílem je nula trvalých administrátorských práv.
- Dejte strojům skutečnou identitu s krátkodobými údaji zátěží a mTLS; odstraňte dlouhodobé statické klíče.
- Udělejte z identity řídicí rovinu nulové důvěry (kapitola 4.1) a smyčku uzavřete průběžnými revizemi přístupů a auditními důkazy (kapitola 4.6).

## Reference a další četba

- National Institute of Standards and Technology, *SP 800-63: Digital Identity Guidelines* (identity assurance, authentication, and federation levels)
- National Institute of Standards and Technology, *SP 800-207: Zero Trust Architecture*
- National Institute of Standards and Technology, *SP 800-162: Guide to Attribute Based Access Control (ABAC) Definition and Considerations*
- National Institute of Standards and Technology, *SP 800-53: Security and Privacy Controls*, Access Control (AC) and Identification and Authentication (IA) families
- The OAuth 2.0 Authorisation Framework, IETF RFC 6749, and the OAuth 2.0 Security Best Current Practice
- OpenID Connect Core 1.0 specification, OpenID Foundation
- Security Assertion Markup Language (SAML) 2.0 specification, OASIS
- Web Authentication (WebAuthn) Level 2, W3C Recommendation, and FIDO2 / FIDO Alliance passkey specifications
- Federal Identity, Credential, and Access Management (FICAM) architecture and playbooks, U.S. General Services Administration
- FIPS 201, *Personal Identity Verification (PIV) of Federal Employees and Contractors*
- Open Policy Agent (OPA) documentation, Cloud Native Computing Foundation (policy-as-code for authorisation)
