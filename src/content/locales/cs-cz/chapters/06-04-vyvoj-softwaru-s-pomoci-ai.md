# 6.4 Vývoj softwaru s pomocí AI

## Přehled a motivace

Asistenti kódování s AI dnes umějí generovat kód, doplňovat funkce, psát testy, vysvětlovat neznámé systémy a pomáhat vám [refaktorovat](https://en.wikipedia.org/wiki/Code_refactoring). Dobře používaní zrychlují rutinní práci. Snižují bariéru neznámých jazyků a frameworků. Berou dřinu z opakujícího se kódu.

Špatně používaní působí skutečnou škodu. Mohou zaplavit kódovou bázi věrohodně vypadajícím, ale jemně chybným kódem. Mohou vnést bezpečnostní díry, vytvořit licenční expozici a nahlodat dovednosti inženýrů, kteří se o ně opírají. Vývoj s pomocí AI je zároveň skutečný nástroj produktivity i skutečné riziko. Rozdíl spočívá téměř zcela v inženýrské disciplíně kolem něj.

U velkých týmů je výzvou konzistence a bezpečnost v měřítku. Když asistenty s AI používají stovky vývojářů, drobné individuální zvyky se sčítají do organizačních výsledků. Přijímá-li každý návrhy nekriticky, roste zátěž revizí i míra defektů. Poskytnete-li jasné normy, dobré výchozí hodnoty a silné ověřování, tytéž nástroje zvýší propustnost bez snížení kvality. Příběh produktivity je také jemnější, než naznačují tvrzení dodavatelů. Skutečné přínosy se po úkolech široce liší a naivní měření, například počítání přijatých návrhů, vás zavede.

Podnikové a státní prostředí přidává ostřejší omezení. Kódu, který se dotýká regulovaných systémů, zpracovává citlivá data nebo běží v kritické infrastruktuře, nelze věřit jen proto, že ho vyrobila AI. Na původu licence záleží, když vygenerovaný kód může ozvěnou opakovat trénovací data pod restriktivními licencemi. Některé organizace musejí zdrojový kód držet lokálně a externím službám ho vůbec posílat nesmějí. Stanovit jasné, vymahatelné normy pro pomoc AI je dnes součástí zodpovědného inženýrského vedení. Mezi dostupnými asistenty jsou nástroje postavené na modelech Claude od společnosti Anthropic jednou z předních možností vedle ostatních; popsané postupy platí, ať přijmete kterýkoli.

*Viz také:* kapitola 2.5 (revize kódu a spolupráce), kapitola 2.4 (strategie testování) a kapitola 6.5 (odpovědná a důvěryhodná AI).

## Klíčové zásady

- Za každý commitnutý řádek odpovídá inženýr, ne asistent.
- Kód vygenerovaný AI je koncept k revizi a ověření, nikdy hotový produkt k důvěře.
- Úsilí o ověření má růst s rizikem kódu, ne s tím, jak sebejistě výstup vypadá.
- Produktivitu měřte výsledky, na nichž záleží (dodaná hodnota, kvalita, doba cyklu), ne počty návrhů.
- Chraňte se před bezpečnostními a licenčními riziky vnesenými vygenerovaným kódem.
- Zachovávejte a rozvíjejte lidské inženýrské dovednosti; nedovolte, aby je asistenti vyprázdnili.
- Buďte transparentní v tom, kde a jak se pomoc AI používá.

## Doporučení

### Párové programování s AI používejte k psaní konceptů a průzkumu

Asistenty nasměrujte na úkoly, kde vynikají a chyby se levně zachytí: opakující se kód, kostry testů, převody formátů, vysvětlování neznámého kódu a zkoušení přístupů. Jejich výstup berte jako první koncept. Zůstaňte za volantem. Každý návrh přečtěte, pochopte a upravte, místo abyste ho přijímali na autopilota. V neznámých doménách se s asistentem učte, ale jeho tvrzení ověřujte proti autoritativní dokumentaci. Asistenti umějí s naprostou jistotou vymýšlet API a mylně popisovat chování.

### Kód vygenerovaný AI revidujte, testujte a ověřujte jako nedůvěryhodný vstup

Kód vygenerovaný AI podrobte stejné kontrole, jakou byste věnovali kódu od nového člena týmu, nebo přísnější. Lidský revizor by ho měl chápat natolik, aby ho dokázal vysvětlit a udržovat. „Napsala to AI“ nikdy není přijatelná odpověď na „proč to funguje?“. Trvejte na testech a hlídejte testy vygenerované AI, které jen tvrdí současné chování místo zamýšleného. Spouštějte [statickou analýzu](https://en.wikipedia.org/wiki/Static_program_analysis), bezpečnostní skenování a kontroly závislostí. U vysoce rizikového kódu (autentizace, [kryptografie](https://en.wikipedia.org/wiki/Cryptography), finanční logika, bezpečnostně kritické systémy) berte výstup AI jako výchozí bod, který vyžaduje ověření lidským expertem, nikdy jako autoritu.

### Produktivitu měřte poctivě a nastavte realistická očekávání

Vynechte marnivé metriky jako míru přijetí nebo počet vygenerovaných řádků. Sledujte v čase signály dodávek a kvality: dobu cyklu, míru selhání změn, míru úniku defektů a efektivitu, jak ji hlásí vývojáři. Přínosy jsou skutečné, ale nerovné: u některých úkolů velké, u jiných zanedbatelné nebo záporné. Čas ušetřený psaním se může znovu ztratit revizí a laděním. Podle toho nastavte očekávání s vedením, aby investice stála na důkazech, ne na humbuku, a aby týmy nikdy nebyly tlačeny přijímat nebezpečné návrhy jen kvůli metrice.

### Řiďte bezpečnostní a licenční rizika

Vygenerovaný kód skenujte na zranitelnosti a nebezpečné vzory. Asistenti mohou reprodukovat nebezpečné idiomy ze svých trénovacích dat. Nikdy nevkládejte tajemství, přihlašovací údaje ani citlivá data do promptů posílaných externím službám. Upřednostňujte nástroje splňující vaše požadavky na nakládání s daty, včetně lokálního nebo soukromého nasazení tam, kde zdrojový kód nesmí opustit prostředí. Řešte i licence. Vygenerovaný kód se může podobat licencovaným trénovacím datům, proto používejte nástroje a politiky, které toto riziko snižují, kde to jde, uchovávejte původ a cokoli sporného posílejte právní revizi. Sledujte původ závislostí, které asistent navrhne, protože může doporučit opuštěné nebo škodlivé balíčky.

### Stanovte týmové normy, zveřejňování a udržování dovedností

Zveřejněte jasné pokyny, kdy a jak smí být pomoc AI použita, jaká data se nikdy nesmějí sdílet a jaké ověření vyžaduje každá úroveň rizika. Podporujte transparentnost o příspěvcích s pomocí AI tam, kde na ní záleží pro revizi a odpovědnost. Lidské dovednosti udržujte ostré záměrně. Zajistěte, aby se inženýři, zejména junioři, stále učili základy, místo aby si porozumění outsourcovali. Lidi rotujte přes práci, která buduje hlubokou odbornost, a přílišnou závislost berte jako skutečné dlouhodobé riziko pro schopnost týmu.

## Kompromisy: výhody a nevýhody

| Rozměr | Přínos pomoci AI | Riziko pomoci AI |
|---|---|---|
| Rychlost | Rychlejší opakující se kód a koncepty | Čas ztracený revizí chybného kódu |
| Zaškolení | Snazší vstup do nových jazyků a frameworků | Mělké porozumění, vymyšlená API |
| Kvalita | Více testů, rychlejší refaktoring | Věrohodný, ale jemně chybný kód |
| Bezpečnost | Může navrhnout opravy a skenování | Může vnést zranitelnosti |
| Dovednosti | Uvolňuje čas na hodnotnější práci | Při nadužívání nahlodává základy |
| Licence | Rychlejší znovupoužití běžných vzorů | Expozice kvůli původu a licencím |

Ústředním kompromisem je rychlost versus ověřování. AI přesouvá úsilí z psaní na revizi. Čistý přínos závisí na tom, zda jsou vaše postupy revize a ověřování dost silné, aby zachytily, co asistent udělá špatně. Slabá revize vede k úpadku kvality. Silná revize a jasné normy zachytí přínos.

## Otázky k diskusi s týmem

1. **Které části kódové báze jsou pro pomoc AI zcela zapovězené a jak tuto hranici vynucujeme?** Jednotná důvěra je past: uplatnit na autentizaci, kryptografii, finanční logiku a bezpečnostně kritické systémy stejně lehkou kontrolu jako na opakující se kód je způsob, jak se jemné, sebejisté chyby dostanou na kritické cesty. U velkého týmu výslovný seznam vyloučených modulů nebo modulů jen s odbornou revizí mění individuální úsudek v organizační pojistku. Přineste mapu rizik kódové báze, současnou politiku (existuje-li) a to, jak byste skutečně zabránili vygenerovanému kódu přistát v omezeném modulu: kontroly pipeline, pravidla vlastnictví nebo revizní brány. V obraně, regulovaném a bezpečnostně kritickém prostředí by některé moduly měly pomoc AI zcela vyloučit. Odpověď by měla škálovat úsilí ověřování podle rizika kódu, nikdy podle toho, jak sebejistě výstup vypadá.

2. **Jaké jsou naše skutečné trendy selhání změn a úniku defektů od přijetí asistentů a měříme je, nebo hádáme?** Tvrzení dodavatelů o produktivitě a počty přijatých návrhů jsou marnivé metriky, které zavádějí, protože čas ušetřený psaním se může znovu ztratit revizí a laděním. Aby vedení investovalo na důkazech, ne na humbuku, potřebujete signály dodávek a kvality v čase: dobu cyklu, míru selhání změn, míru úniku defektů a efektivitu hlášenou vývojáři. Přineste jakákoli skutečná čísla a upřímně řekněte, kde žádná nemáte. Sledovaným rizikem jsou týmy tlačené přijímat nebezpečné návrhy jen kvůli metrice. Odpověď by měla nahradit počty návrhů měřením výsledků a nastavit očekávání, že přínosy jsou skutečné, ale nerovné, u některých úkolů velké a u jiných záporné.

3. **Pokud vygenerovaný kód ozvěnou opakuje restriktivně licencovaná trénovací data nebo vtáhne rizikovou závislost, kdo to zachytí a kdy?** Vygenerovaný kód se může podobat licencovanému materiálu nebo doporučit opuštěné či škodlivé balíčky a ta expozice dopadne do vašeho produktu, ať si jí někdo všiml, nebo ne. Pro podniky a stát nesou licenční původ a riziko dodavatelského řetězce právní váhu, kterou pokrčení rameny „napsala to AI“ neustojí. Přineste současné skenování tajemství, kontroly licencí a sledování původu závislostí a určete, kde v pipeline každé běží. Proberte, co posílá sporný kód na právní revizi a kdo to rozhodnutí vlastní. Lze-li tajemství vkládat do externích nástrojů nebo nezkontrolované balíčky slučovat bez odporu, uzavřete tyto mezery dřív, než rozšíříte používání asistentů v týmu.

4. **Jak zajistíme, aby se inženýři, zejména junioři, učili základy, místo aby porozumění outsourcovali asistentovi?** Atrofie dovedností je pomalé riziko, které se v rychlosti tohoto čtvrtletí nikdy neukáže a pak se po letech projeví jako tým, který neumí ladit, navrhovat ani revidovat bez promptu. U velké organizace je soupeřící tah skutečný: asistenti umožní juniorům dodávat rychleji už dnes a tlak na plnění cílů dodávek bojuje proti pomalejší práci budování hluboké odbornosti. Přineste doklady, jak lidé skutečně rostou: jaký podíl juniorů umí vysvětlit kód, který sloučili, kolik samostatného řešení problémů ještě vyžaduje zaškolení a zda revize zachytí mělké porozumění, nebo jen razítkují fungující výstup. Lidi záměrně rotujte přes práci budující mistrovství a přílišnou závislost berte jako riziko pro schopnost, ne osobní selhání. Ve státní správě a u dlouhověkých kritických systémů může pracovní síla po desetiletí potřebovat stavět a ověřovat systémy bez nástrojů dodavatele, takže vzdělávací cesta zaručující přímé základy je požadavek kontinuity, ne příjemnost.

5. **Které asistenty skutečně smíme používat, když uvážíme, kde musí zůstat zdrojový kód a data, a jak zabráníme, aby se tajemství kdy dostalo do promptu?** Omezení nakládání s daty rozhodují o nástroji dřív než produktivita: asistent, který streamuje váš zdrojový kód externí službě, může být rovnou diskvalifikován, ať umí cokoli. U velkého týmu je napětí mezi pohodlím nejlepšího hostovaného nástroje a požadavkem, aby proprietární kód, přihlašovací údaje a citlivá data nikdy neopustily vaši hranici. Přineste mapu klasifikace dat, možnosti nasazení každého kandidátního nástroje (hostované, soukromé, lokální) a konkrétní kontroly, které drží tajemství mimo prompty: skenování před commitem, filtrování promptů a školení inženýrů. Rozhodněte, které nástroje jsou povolené pro které třídy kódu, a hranici udělejte vymahatelnou, ne jen doporučenou. V regulovaném, obranném a utajovaném prostředí může být lokální nebo vzduchovou mezerou oddělené (air-gapped) nasazení jedinou zákonnou možností a odesílání zdrojového kódu jakékoli externí službě musí být zakázané a technicky blokované, ne jen nedoporučené.

6. **Jak z rozptýlených individuálních zvyků udělat konzistentní normy pro celou organizaci a kdo vlastní politiku, jak se nástroje vyvíjejí?** Když si stovky vývojářů každý improvizuje vlastní přístup, drobné zvyky se skládají do organizačních výsledků a nekonzistentní ověřování je místo, kudy prokluzují defekty a expozice. Soupeřícím hlediskem je autonomie: týmy nesnášejí těžké centrální mandáty, přesto volná zábava plodí nerovnou kvalitu a žádnou sdílenou pojistku. Přineste současné pokyny (existují-li), doklad, jak jednotně se dodržují, a návrh dobrých výchozích hodnot zapečených do pipeline, aby bezpečná cesta byla ta snadná. Jmenujte vlastníka, který udržuje politiku aktuální, jak se asistenti mění každých pár měsíců, a normu zveřejňování, aby revizoři věděli, kdy pomoc AI utvářela příspěvek. U podniku nebo veřejného orgánu navažte normy na audit a odpovědnost: zdokumentovaný, vynucovaný standard, který auditor může zkontrolovat, poráží lidovou praxi, která se liší po týmech a zmizí, když klíčový člověk odejde.

## Pohled podle sektoru

**Startup.** S hrstkou inženýrů a bez rezervy na plýtvání se pro opakující se kód, testy a neznámé frameworky opřete o hostované asistenty a nechte je zrychlit rutinu. Držte jedno nevyjednatelné pravidlo: každé sloučení reviduje člověk, který změně rozumí, protože jemně chybný řádek v pětičlenné kódové bázi se nemá kam schovat a nikdo jiný ho nezachytí. Brzy přidejte skener tajemství a kontrolu licencí; jsou levné a předejdou drahým chybám, jejichž pozdější úklid si nemůžete dovolit.

**Malá firma.** Pravděpodobně nemáte bezpečnostního specialistu a rozpočet je napjatý, proto upřednostněte asistenty zabudované v nástrojích, kterým už důvěřujete, před zakázkovým uspořádáním, které musíte udržovat. Riziko rámujte prostě: nikdy nevkládejte data zákazníků ani přihlašovací údaje do externího promptu a vygenerovaný kód, který se dotýká fakturace nebo autentizace, berte jako koncept k ověření, ne jako hotovou odpověď. Volte dodavatele, jejichž podmínky nakládání s daty skutečně přečtete a jejichž funkce AI můžete vypnout, když se chovají špatně.

**Podnik.** Problémem je konzistence a bezpečnost napříč mnoha týmy: sdílené normy podle úrovně rizika, povinná revize a skenování v pipeline a poctivé metriky dodávek a kvality místo počtů přijetí. Standardizujte volbu nástrojů a model nasazení, aby proprietární kód zůstal uvnitř vaší hranice, rozpočtujte náklady na revizi a opravu, které asistenti přesouvají na revizory, a vysoce rizikové moduly výslovně vylučte nebo podmiňte bránou. Pomoc AI řiďte jako spravovanou schopnost s vlastníkem, ne jako rozptyl individuálních zvyků.

**Státní správa.** Pravidla zakázek, transparentnost a veřejná odpovědnost utvářejí každou volbu. Upřednostňujte lokální nebo soukromé nasazení tam, kde zdrojový kód a citlivá data nesmějí opustit prostředí, zakažte posílání kódu externím službám a vyžadujte zveřejnění příspěvků s pomocí AI, aby rozhodnutí zůstala auditovatelná. Povinně skenujte bezpečnost a licence u všeho vygenerovaného kódu, vylučte pomoc AI z bezpečnostně kritických a utajovaných modulů a udržujte vzdělávací cestu, která zaručí, že veřejná pracovní síla bude po dlouhý život vlastněných systémů umět stavět a ověřovat i bez nástrojů dodavatele.

## Příklady

**Startup.** Šestičlenný SaaS startup přijal asistenty kódování s AI, aby se v rutinní práci pohyboval rychleji. Opíral se o ně u opakujícího se kódu, testů a neznámého kódu frameworků, ale držel pevné pravidlo, že každý pull request musí revidovat člověk, který změně rozumí, a do pipeline přidal skener tajemství a kontrolu licencí. U kódu fakturace a autentizace brali inženýři výstup AI jako hrubý koncept k ověření řádek po řádku, ne k důvěře. Sledovali dobu cyklu a uniklé defekty místo počítání přijatých návrhů a udrželi přínosy, aniž by kvalita sklouzla.

**Podnik.** Velká e-commerce firma zavedla asistenty kódování s AI se zábranami. Zakázala tajemství v promptech. Vyžadovala lidskou revizi s očekáváním, že revizor kódu rozumí. Do pipeline přidala bezpečnostní skenování a zvolila soukromé nasazení, takže proprietární kód nikdy neopustil její prostředí. Dopad měřila dobou cyklu a mírou selhání změn místo počtu přijetí. Našla solidní přínosy u opakujícího se kódu a testů, ale u platebního kódu trvala na odborné revizi a výstup AI brala jako nedůvěryhodný.

**Státní správa.** Organizace vyvíjející obranný software povolila pomoc AI jen přes lokální nástroj, který držel utajovaný a citlivý kód uvnitř své hranice. Zakázala posílat zdrojový kód jakékoli externí službě. Vyžadovala zveřejnění příspěvků s pomocí AI při revizi kódu a nařídila skenování bezpečnosti a licencí u všeho vygenerovaného kódu. Z některých bezpečnostně kritických modulů pomoc AI zcela vyloučila. Juniorní inženýři šli vzdělávací cestou, která zaručovala, že se základy naučí přímo, aby pracovní síla neztratila schopnost stavět a ověřovat systémy bez pomoci.

## Obchodní zdůvodnění: motivace, ROI a TCO

Motivací je rychlejší dodávání a méně dřiny, aby se vzácný inženýrský talent mohl soustředit na návrh, úsudek a těžké problémy. ROI se ukazuje jako kratší doba cyklu u vhodných úkolů a lepší zkušenost vývojářů, ale jen tam, kde ověřování udržuje vysokou kvalitu. Naivní tvrzení o ROI založená na počtech návrhů zavádějí a měli byste je odmítnout.

TCO zahrnuje licencování nástrojů, bezpečné nebo lokální nasazení, skenování bezpečnosti a licencí a často podceňovanou cenu revize a oprav výstupu AI. Cena *nepřijetí* je konkurenční: ostatní mohou dodávat rychleji a přitahovat talenty, které očekávají moderní nástroje. Cena neopatrného přijetí je eroze kvality, bezpečnostní incidenty a právní expozice. Vedení přesvědčujte pilotem, který měří skutečné výsledky dodávek a kvality, spárovaným s konkrétním plánem norem, ověřování a ochrany dat.

## Antivzory a úskalí

- **Přijímání na autopilota.** Commitování návrhů bez přečtení a porozumění.
- **Marnivé metriky.** Posuzování úspěchu podle míry přijetí nebo počtu vygenerovaných řádků.
- **Tajemství v promptech.** Vkládání přihlašovacích údajů nebo citlivých dat do externích nástrojů.
- **Důvěra v testy od AI.** Přijímání vygenerovaných testů, které zafixují současné chování místo zamýšleného.
- **Ignorování původu.** Přehlížení licenčních a závislostních rizik ve vygenerovaném kódu.
- **Atrofie dovedností.** Nechat juniory outsourcovat porozumění a nikdy se nenaučit základy.
- **Jednotná důvěra.** Stejně nízká kontrola bezpečnostně kritického kódu jako opakujícího se.

## Model zralosti

1. **Zahájení.** Jednotlivci používají asistenty ad hoc a reaktivně; žádná politika ani měření; tajemství a duševní vlastnictví jsou v ohrožení a vygenerovaný kód se slučuje s takovou kontrolou, jakou mu kdo náhodou věnuje.
2. **Rozvoj.** Existují základní pokyny k používání a pravidla pro data a běží nějaké bezpečnostní skenování, ale praxe je mezi týmy nekonzistentní: hloubka ověřování se liší po lidech, tvrzení o produktivitě jsou anekdotická a vysoce rizikový kód není spolehlivě pod bránou.
3. **Standardizace.** Normy podle úrovně rizika jsou zdokumentované a vynucované v celé organizaci: povinná lidská revize, skenování bezpečnosti a licencí v pipeline, bezpečné nebo lokální nasazení, kde je třeba, praxe zveřejňování a výslovný seznam vyloučených modulů nebo modulů jen s odbornou revizí.
4. **Řízení.** Praxe se měří a řídí proti základním hodnotám: doba cyklu, míra selhání změn a míra úniku defektů se sledují před přijetím i po něm, náklady na revizi a opravu se vyčíslují, počítají se incidenty úniku tajemství a licenční expozice a rozhodnutí pokračovat v nástrojích a rozšiřování stojí na těchto důkazech, ne na tvrzeních dodavatelů.
5. **Orchestrace.** Pomoc AI se průběžně zlepšuje a integruje napříč organizací: ověřování je zabudované v pipeline jako výchozí cesta, rozvoj dovedností je záměrný a sledovaný, politika se přizpůsobuje, jak se nástroje mění každých pár měsíců, a organizace běžně přehodnocuje, nahrazuje a přeměřuje asistenty, jak se posouvají důkazy a obraz rizik.

## Náměty k diskusi

- Jak by se měly lišit požadavky na ověřování u opakujícího se a bezpečnostně kritického kódu?
- Které metriky produktivity ve vašem kontextu skutečně odrážejí hodnotu pomoci AI?
- Kdy, pokud vůbec, by se měly příspěvky s pomocí AI zveřejňovat?
- Jak předejít erozi dovedností, zejména u juniorů?
- Jaká omezení nakládání s daty určují, které nástroje smíte používat?
- Jak řídit riziko licencí a původu z vygenerovaného kódu?

## Hlavní poznatky

- Odpovědný zůstává inženýr; výstup AI je nedůvěryhodný koncept k ověření.
- Ověřování škálujte podle rizika a nikdy nevěřte bezpečnostně kritickému kódu od AI bez odborné revize.
- Měřte skutečné výsledky dodávek a kvality, ne počty návrhů.
- Chraňte se před riziky bezpečnosti, úniku dat a licencí politikou i nástroji.
- Stanovte jasné normy a záměrně zachovávejte lidskou inženýrskou dovednost.

## Reference a další četba

- Nicole Forsgren, Jez Humble, and Gene Kim, *Accelerate: The Science of Lean Software and DevOps*.
- Andrew Ng, *Machine Learning Yearning* (on realistic expectations and measurement).
- OWASP Foundation, *OWASP Top 10 for Large Language Model Applications*.
- Peter Naur, *Programming as Theory Building* (on understanding versus code artifacts).
- Titus Winters, Tom Manshreck, and Hyrum Wright, *Software Engineering at Google*.
- GitClear and related industry studies on AI-assisted code quality trends.
