# 1.7 Inženýrské standardy a výjimky

## Přehled a motivace

**Inženýrský standard** je zdokumentované a dohodnuté pravidlo o tom, jak se dělá práce. Například „všechny služby musejí vystavovat endpoint pro kontrolu zdraví“ nebo „všechny veřejné webové stránky musejí splňovat **[WCAG](https://en.wikipedia.org/wiki/Web_Content_Accessibility_Guidelines) (Web Content Accessibility Guidelines) 2.2 na úrovni AA**“. Standard není doporučení ani pouhá konvence. Je to závazek, na němž organizace trvá, ideálně takový, který se dá zkontrolovat. Tato kapitola je o celém životním cyklu standardů, o tom, jak velká organizace standardy **píše, zveřejňuje, přijímá, vynucuje a rozvíjí**, a stejně důležitě o tom, jak zachází s případy, které do nich oprávněně nespadají, prostřednictvím řízeného **procesu výjimek** (zvaného také **proces prominutí**, waiver): zdokumentovaného, časově omezeného povolení odchýlit se od standardu z uvedeného důvodu.

Motivací je, že ve velkém neformální normy přestávají fungovat. Když pět inženýrů sdílí jednu místnost, „jak tu věci děláme“ se šíří rozhovorem a osmózou. Když pět tisíc inženýrů pokrývá desítky týmů, tři časová pásma a deset let fluktuace, tato tichá znalost se rozpadá na stovky neslučitelných místních zvyků. Standardy jsou způsob, jak těžce získané lekce zapsat jednou, aby je každý tým zdědil, místo aby se každou znovu učil na vlastním výpadku. Snižují [kognitivní zátěž](https://en.wikipedia.org/wiki/Cognitive_load), dělají [recenze kódu](https://en.wikipedia.org/wiki/Code_review) rozhovorem o podstatě místo o stylu, dovolují lidem přecházet mezi týmy a auditorům a regulátorům dávají něco konkrétního k posouzení.

Standardy však nesou vlastní způsob selhání: rigiditu. Standard, který nepřipouští výjimky, dřív nebo později zablokuje oprávněnou práci: experiment, omezení od dodavatele, skutečně nový případ, který autoři nikdy netušili. Týmy pak buď uvíznou, nebo hůř, standard tiše ignorují, což rozkládá důvěryhodnost *každého* standardu. Lékem je staré rčení „výjimka potvrzuje pravidlo“. Viditelný a zásadový proces výjimek udržuje standardy důvěryhodné i lidské. Tato kapitola staví na rozhodování a správě (kapitola 1.5) a záznamech rozhodnutí (kapitola 1.6) a přímo napájí standardy kódování a styl (kapitola 2.1), kontrolní seznamy (kapitola 12.2) a šablony (kapitola 12.3).

## Klíčové zásady

- **Standard uvádí výsledek a dává důvod.** Pravidlo a zdůvodnění; bez *proč* lidé nedokážou posoudit, kdy skutečně platí.
- **Co nelze zkontrolovat, ještě není standard.** Dávejte přednost testovatelným tvrzením před přáními.
- **Standardy jsou živé dokumenty.** Jsou verzované, mají vlastníka, datum a revize, nejsou vytesané do kamene a opuštěné.
- **Vynucování automatizujte, kde to jde; lidskou recenzi nechte pro úsudek.** Stroje kontrolují mechanické, lidé smysluplné.
- **Odchylky se čekají, nejsou hanbou, ale musejí být vidět.** Poctivé prominutí vždy porazí tiché neplnění.
- **Každou výjimku časově omezte.** Trvalá výjimka je vada standardu; vyneste ji na světlo a standard opravte.
- **Slova a příklady před žargonem a příkazy.** Lidé dodržují standardy, kterým rozumějí a z nichž mohou opisovat.

## Doporučení

### Pište standardy jasné, testovatelné a zdůvodněné

Dobrý standard je krátký, samostatný dokument s předvídatelnou podobou, aby čtenář věděl, kde hledat. Přijměte jednu **šablonu standardu** (kapitola 12.3) a používejte ji všude. Podstatné oddíly jsou:

- **Název a identifikátor:** stabilní jméno a referenční číslo pro citaci.
- **Stav:** koncept, platný, nahrazený nebo vyřazený, s datem.
- **Pravidlo:** formulované jako výsledek, srozumitelně a jednoznačně („musí“, „měl by“, „smí“, používané záměrně podle konvencí **RFC 2119** pro klíčová slova požadavků).
- **Zdůvodnění:** *proč* pravidlo existuje; náklad nebo riziko, kterým brání.
- **Příklady:** vyhovující a nevyhovující; konkrétní poráží abstraktní.
- **Jak se kontroluje:** automatizovaný test, pravidlo linteru nebo krok recenze, který ho ověřuje.
- **Vlastník a datum přezkumu:** kdo ho udržuje a kdy se k němu vrátí.

Právě pole zdůvodnění a „jak se kontroluje“ oddělují skutečný standard od přání. Neumíte-li říct, proč pravidlo existuje, ptejte se, zda by mělo. Neumíte-li říct, jak se ověřuje soulad, pravidlo se bude uplatňovat nekonzistentně a lidé ho budou nesnášet.

### Ke každému standardu připojte kontrolní seznam dobré praxe

Standardy určují cíl. **Kontrolní seznam dobré praxe**, krátký seřazený seznam konkrétních kroků nebo položek k potvrzení, pomáhá lidem se tam dostat a dovoluje jim se před recenzí samokontrolovat. Inženýrské příručky veřejného sektoru tento vzorec hojně používají. **[NHS Wales](https://en.wikipedia.org/wiki/NHS_Wales)** a **Digital Health and Care Wales (DHCW)** zveřejňují inženýrské standardy s praktickými seznamy a **[Government Digital Service](https://en.wikipedia.org/wiki/Government_Digital_Service) (GDS)** britské vlády páruje svůj Service Standard a Technology Code of Practice s použitelnými pokyny Service Manualu. Seznam je standard udělaný použitelným: „Přidali jste audit přístupnosti? Testovali jste se čtečkou obrazovky? Pokryli jste ovládání jen klávesnicí?“ Celý vzorec seznamů popisuje kapitola 12.2.

### Zveřejňujte standardy tam, kde lidé už pracují, a ať jsou dohledatelné

Standardy ukládejte do **[správy verzí](https://en.wikipedia.org/wiki/Version_control)** (repozitáře zdrojového kódu) jako Markdown vykreslený na prohledávatelný interní web, takže zdarma získáte historii, recenzi přes pull requesty a rozdíly, tentýž argument jako u záznamů rozhodnutí (kapitola 1.6). Jeden katalog, jedna šablona, jedno vyhledávací pole. Vynášení na světlo je stejně důležité jako uložení. Odkaz na příslušný standard dejte do šablony pull requestu, do chybové zprávy linteru i do kostry služby, aby se správné pravidlo objevilo v okamžiku práce, ne ve složce, kterou nikdo nenavštěvuje.

### Vynucujte nejprve automatizací, lidskou recenzí až potom

Standard lze vynucovat dvěma způsoby a vyzrálé organizace záměrně používají oba:

- **Automatizované vynucování:** [lintery](https://en.wikipedia.org/wiki/Lint_(software)), formátovače, [statická analýza](https://en.wikipedia.org/wiki/Static_program_analysis), politika jako kód (například **Open Policy Agent (OPA)**), brány **[průběžné integrace](https://en.wikipedia.org/wiki/Continuous_integration) (CI)** a **architektonické fitness funkce** (automatizované testy, které tvrdí, že vlastnost návrhu stále platí). Automatizace je konzistentní, neúnavná, okamžitá a nesporná, a proto ideální pro mechanickou většinu standardů (formátování, pojmenování, pravidla závislostí, povinná metadata).
- **Lidská recenze:** recenze kódu, komise pro recenzi architektury a bezpečnostní recenze, vyhrazené tomu, co stroje neposoudí: zda je abstrakce zdravá, zda je kompromis moudrý, zda je splněn *záměr* standardu, i když jeho litera působí neobratně.

Pravidlo palce: **automatizujte to, co lze zkontrolovat, a vzácnou lidskou pozornost utraťte na úsudek.** Každý standard, který přesunete z recenze do CI, uvolňuje recenzentům ruce k přemýšlení, které zvládnou jen oni.

### Řiďte odchylky zdokumentovaným procesem výjimek

Žádný standard se nehodí na každý případ, proto únikový východ navrhněte záměrně. Dobrý proces výjimek určuje:

- **Kdo smí udělit prominutí:** jmenovaná odpovědná autorita přiměřená riziku (technický vedoucí u stylové odchylky s nízkými sázkami; architektonická nebo bezpečnostní komise u prominutí bezpečnostní kontroly). Přímo to navazuje na model správy z kapitoly 1.5.
- **Co se musí zaznamenat:** standard, od něhož se odchylujete, konkrétní důvod, rozsah, kompenzační kontroly nebo zmírnění a přijaté riziko. Zachyťte to jako záznam rozhodnutí (kapitola 1.6), aby se zdůvodnění zachovalo.
- **Povinné vypršení:** každé prominutí je **časově omezené** s výslovným koncem. To je jediné nejdůležitější pravidlo: brání tomu, aby se dočasná výjimka tiše stala trvalou politikou.
- **Pravidelný přezkum:** vlastník otevřená prominutí v rytmu přezkoumává a buď je obnoví s čerstvým zdůvodněním, uzavře, když práce vyhoví, nebo, opakuje-li se tatáž výjimka stále, bere to jako doklad, že *standard sám* je špatně, a reviduje ho.

Poslední bod je jádrem rčení „výjimka potvrzuje pravidlo“. Stálý proud prominutí proti jednomu standardu není selhání disciplíny. Jsou to data. Říkají vám, že je standard špatně nastaven, a nápravou je rozvinout standard, ne dál udělovat výjimky.

### Zacházejte se standardy jako s živými dokumenty s jasným vlastnictvím

Každému standardu dejte **vlastníka** (roli, ne jen osobu) odpovědného za jeho aktuálnost a **rytmus přezkumu** (alespoň ročně). Poskytněte lehkou cestu, jíž může kdokoli navrhnout změnu pull requestem nebo **[RFC](https://en.wikipedia.org/wiki/Request_for_Comments) (request for comments)**, písemným návrhem rozeslaným k připomínkám před přijetím. Standardy verzujte, výslovně je vyřazujte a změny oznamujte. Katalog standardů, který se nikdy nereviduje, zetlí ve folklor, který lidé citují výběrově a málo mu věří.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody |
|---|---|---|
| **Mnoho podrobných standardů** | Konzistence, snadné zaškolení, připravenost k auditu | Rigidita; zátěž údržby; mohou předběhnout praxi |
| **Málo obecných standardů** | Flexibilita; malá údržba | Nekonzistence; víc opakovaných sporů v týmech |
| **Automatizované vynucování** | Konzistentní, okamžité, neúnavné, škálovatelné | Počáteční náklad; falešné poplachy; slepé k záměru |
| **Vynucování lidskou recenzí** | Posoudí záměr i jemnosti | Pomalé, nekonzistentní, ve velkém úzké hrdlo |
| **Přísné, bez výjimek** | Jednoduché sdělení; nic k obcházení | Blokuje oprávněnou práci; žene k tichému neplnění |
| **Řízený proces výjimek** | Udržuje standardy důvěryhodné a lidské | Vyžaduje správu, záznamy a dotažení |

Ústředním napětím je **konzistence proti flexibilitě**. Standard existuje, aby odstranil variabilitu; proces výjimek existuje, aby připustil variabilitu skutečně oprávněnou. Příliš se přikloníte k rigiditě a lidé vaše standardy obejdou. Příliš k benevolenci a standardy nic neznamenají. Proces výjimek je přetlakový ventil, který vám dovolí držet pevnou linii *a zároveň* zůstat poctiví ke skutečnosti.

## Otázky k diskusi s týmem

1. **Kolik standardů je pro váš rozsah správné a ujíždějí ty vaše k rigiditě, nebo k nekonzistenci?** Katalog sám je kompromis: mnoho podrobných standardů kupuje konzistenci, snadné zaškolení a připravenost k auditu za cenu rigidity a údržby, málo obecných zůstává flexibilních, ale dovolí každému týmu znovu se přít o tytéž otázky. U velkého podniku nebo státního orgánu závisí správná velikost na tom, kolik variability skutečně snesete a kolik musejí mít vaši auditoři a zaškolování přibito. Přineste doklady: kolik platných standardů máte, kolik se za poslední rok přezkoumalo a jak často týmy znovu debatují o věcech, které mohl standard urovnat. Katalog, který předbíhá praxi, se stane folklorem, a příliš tenký přesouvá náklady na každý tým. Rozhodněte záměrně, co si zaslouží standard, a prořezávejte ty, které si už nezaslouží místo.

2. **Kde litera standardu automaticky projde, zatímco jeho záměr se tiše porušuje, a jak to zachytíte?** Automatizace je konzistentní, neúnavná a slepá k záměru, takže linter nebo kontrola politik může svítit zeleně, zatímco skutečný cíl (zdravá abstrakce, moudrý kompromis, skutečně přístupná stránka) se míjí. Pravidlem je automatizovat to kontrolovatelné a vzácnou lidskou recenzi utratit na úsudek; těžké je shodnout se, které standardy mají záměr, jejž žádná brána CI nedokáže tvrdit. Přineste příklady: standardy, které lidé naplní do písmene a přitom maří účel, například endpoint zdraví hlásící zdravo, když je služba rozbitá, nebo kód, který projde formátovačem, ale zatemňuje smysl. V regulovaném prostředí na záměru nejvíc záleží u kontrol safety a bezpečnosti, kde zelené políčko může skrýt skutečné riziko. Rozhodněte, které standardy si ponechají lidského recenzenta výslovně k posouzení záměru, a formulujte je kolem výsledku, aby stroj i recenzent mířili na týž cíl.

3. **Kdo vlastní smyčku zpětné vazby od výjimek ke standardu a ve kterém bodě vás opakovaná výjimka donutí pravidlo změnit?** Stálý proud prominutí proti jednomu standardu jsou data, ne nekázeň, a signál přijde nazmar, pokud za jeho čtení a jednání podle něj někdo neodpovídá. Protilehlým ohledem je, že revidovat standard je skutečná práce, takže je snazší výjimky dál razítkovat než opravit špatně nastavené pravidlo pod nimi. Přineste čísla: které standardy plodí nejvíc výjimek, zda jsou prominutí skutečně časově omezená a v rytmu přezkoumávaná a kolik se jich tiše stalo trvalými. U safety a bezpečnostně kritických standardů v podnicích a státní správě musí prominutí zaznamenat kompenzační kontroly, zmírnění, přijaté riziko a tvrdé vypršení, jinak se dočasná odchylka stane nezdokumentovanou politikou, která vypluje při příštím auditu. Přidělte vlastníka přezkumu otevřených výjimek, nastavte práh, při němž opakované výjimky spustí revizi standardu, a trvalou výjimku berte jako vadu standardu k opravě.

4. **Objeví se správný standard v okamžiku práce, nebo žije ve složce, kterou nikdo neotevírá?** Standard, který nikdo nenajde, vynucuje jen štěstí a ve velkém není většina neplnění vzdorem, ale neznalostí: inženýr nevěděl, že pravidlo existuje, nebo ho nedokázal najít, když na něm záleželo. Protilehlým ohledem je námaha, protože vynést standard do šablony pull requestu, chybové zprávy linteru a kostry služby stojí skutečnou integrační práci, kterou jediný centrální web nevyžaduje. Přineste doklady o dohledatelnosti: jak inženýři dnes standardy skutečně hledají, zda nový člověk do minuty najde pravidlo o přístupnosti nebo bezpečnosti, které řídí jeho úkol, a jak často recenzenti citují standard, který autor prostě neviděl. U velkého podniku nebo státního orgánu se auditoři stále častěji ptají nejen, zda standard existuje, ale zda byl sdělen a dostupný v místě rozhodnutí, proto vynášení berte jako součást standardu, ne jako dodatek, a měřte, zda se lidé k pravidlu dostanou, když ho potřebují.

5. **Kdo vlastní každý platný standard, kdy byl naposledy přezkoumán a jak byste poznali ty, které tiše zetlely ve folklor?** Standardy chátrají potichu: pravidlo napsané před třemi lety pro rámec, který už nepoužíváte, stále sedí v katalogu, cituje se výběrově, málo se mu věří a stahuje s sebou důvěryhodnost standardů, které platí. U velké organizace je cenou vlastnictví samotný rytmus přezkumu, který působí jako režie, dokud výpadek nebo audit neodhalí standard, který už neodpovídá skutečnosti. Přineste čísla: kolik standardů má jmenovaného vlastníka (roli, ne jen odešlého člověka), kolik se přezkoumalo za poslední rok, kolik je formálně vyřazeno a kolik jen zastaralo a které se citují nejvíc a nejméně. V podnicích a státní správě auditor čeká, že každý standard bude verzovaný, datovaný a doložitelně aktuální, proto se dohodněte na minimálním rytmu přezkumu, každému standardu přidělte odpovědného vlastníka a ty, které si místo už nezaslouží, vyřaďte, než podkopou důvěru v ostatní.

6. **Je pravomoc udělit prominutí skutečně přiměřená riziku prominovaného standardu?** Stylová odchylka a odchylka od bezpečnostní kontroly nejsou totéž rozhodnutí, a přesto mnoho organizací buď obě posílá těžké komisi (což zastaví oprávněnou práci), nebo obě pustí jedním technickým vedoucím (což dovolí, aby vážné riziko přijal někdo bez mandátu). Napětí je rychlost proti odpovědnosti: příliš tření při schvalování žene k tichému neplnění, příliš málo znamená, že závažné odchylky projdou v chatovém vlákně. Přineste mapu standardů na schvalovací autority a vzorek nedávno udělených prominutí a zkontrolujte, zda někdo prominul kontrolu kritickou pro safety nebo bezpečnost bez odpovídající komise, kompenzační kontroly, zmírnění a zaznamenaného přijetí rizika. U podniků a státní správy jde o otázku oddělení povinností, kterou regulátoři zkoumají přímo, proto každou třídu standardů svažte s jmenovanou autoritou přiměřenou riziku a ujistěte se, že člověk přijímající riziko skutečně nese odpovědnost za důsledky.

## Pohled podle sektoru

**Startup.** Katalog držte maličký: zapište jen hrstku pravidel, jejichž absence by vám skutečně ublížila, jako konfiguraci formátovače, požadavek kontroly zdraví a stránky ovladatelné klávesnicí, a každé vynucujte linterem nebo kontrolou v CI, ne recenzní schůzkou. Komisi pro výjimky úplně vynechte; datované TODO v kódu a jednořádková poznámka v pull requestu jsou v tomto měřítku zcela dobrou časově omezenou výjimkou. Vaším nejvzácnějším zdrojem je inženýrská pozornost, proto odolejte psaní standardů pro problémy, které ještě nemáte.

**Malá firma.** Bez vyhrazeného vlastníka standardů a s těsným rozpočtem standardy nakupte, místo abyste je stavěli: přijměte zveřejněné základy, jako UK GDS Service Standard, bezpečnostní pokyny OWASP nebo doporučená pravidla linteru vašeho rámce, a opřete se o kontroly už zabudované v nástrojích a hostované CI. Držte jednu krátkou stránku místních pravidel pro těch pár věcí skutečně vašich. Kdo vede inženýrství, uděluje a zaznamenává výjimky v tiketu s datem vypršení, takže i lehký proces zůstane poctivý.

**Podnik.** Úkolem je správa napříč mnoha týmy: jeden katalog, jedna šablona, zdůvodnění a příklady u každého standardu a politika jako kód, která pro mechanickou většinu shodí pipeline. Provozujte proces výjimek s autoritou přiměřenou riziku, každou výjimku časově omezte, otevřené výjimky přezkoumávejte v rytmu a opakované výjimky vytěžujte jako signál, že je třeba standard změnit. Měřte podíl standardů vynucovaných automaticky a objem a stáří otevřených výjimek a obojí hlaste funkci správy, aby standardy zůstaly řízeným systémem, ne hřbitovem.

**Státní správa.** Inženýrské standardy zveřejňujte otevřeně v tradici DHCW a GDS a ke každému připojte kontrolní seznam, který týmy vyplní před posouzením služby, aby byl soulad viditelný veřejnosti i dozorovým orgánům. Autoritou pro závažné výjimky jmenujte odpovědného vedoucího úředníka a u každé výjimky požadujte zaznamenání konkrétního kritéria, kompenzační kontroly nebo prozatímního zmírnění, plánu nápravy a tvrdého vypršení. Pravidla nákupu a transparentnosti znamenají, že vaše standardy i odchylky se stávají součástí veřejného záznamu, proto auditovatelnost a sledovatelnost berte jako požadavky návrhu od začátku.

## Příklady

**Startup.** Sedmičlenný startup má přesně tři psané standardy (sdílenou konfiguraci formátovače, požadavek endpointu kontroly zdraví a „všechny veřejné stránky musejí být ovladatelné klávesnicí“), každý vynucovaný linterem nebo kontrolou v CI, ne recenzní schůzkou. Když jedna inženýrka potřebuje dodat jednorázový prototyp, který poruší pravidlo o kontrole zdraví, žádná komise výjimek neexistuje: nechá v kódu datované TODO a v pull requestu jednořádkovou poznámku, proč a kdy to opraví. To je časově omezená výjimka v měřítku startupu, poctivá a viditelná bez procesní režie. Tři kontroly se vyplácejí tím, že recenze kódu zůstává o podstatě, ne o stylu.

**Podnik.** Globální banka udržuje interní inženýrskou příručku asi čtyřiceti platných standardů, každý v jedné šabloně se zdůvodněním, příklady a navázaným kontrolním seznamem dobré praxe. Zhruba 70 % se vynucuje automaticky: formátování, politika závislostí, povinná metadata služeb a bezpečnostní kontroly zakódované jako politika jako kód, která shodí pipeline CI. Platební tým potřebuje dodat na databázi, která zatím nepodporuje nařízenou šifrovací funkci. Místo zablokování vydání podá žádost o prominutí se jménem standardu, kompenzační kontrolou ([šifrování](https://en.wikipedia.org/wiki/Encryption) na aplikační vrstvě) a vypršením za 90 dnů. Bezpečnostní komise ji udělí a zaznamená. Po devadesáti dnech přezkum zjistí, že platforma funkci už nativně podporuje, a výjimka se uzavře. Standard obstál, práce se dodala a odchylka je pro příští audit plně dohledatelná.

**Státní správa.** Národní zdravotní agentura po vzoru DHCW a GDS zveřejňuje své inženýrské standardy otevřeně, každý spárovaný se seznamem, který týmy vyplní před posouzením služby. Přístupnost podle WCAG 2.2 AA je tvrdý standard vynucovaný automatickým auditem v CI a ručním posouzením. Starší klinický systém nemůže jedno kritérium přístupnosti hned splnit, aniž by ohrozil funkce kritické pro bezpečí pacientů. Tým požádá o časově omezenou výjimku. Jmenovaný odpovědný úředník ji udělí a zaznamená konkrétní kritérium, prozatímní zmírnění (telefonní linku asistovaného přístupu), plán nápravy a vypršení za šest měsíců, čímž vznikne právě ten dohledatelný a přezkoumatelný doklad, který dozorové orgány vyžadují (kapitoly 4.6, 10.4).

## Obchodní zdůvodnění: motivace, ROI a TCO

Standard stojí čas na sepsání, automatizaci kontroly a údržbu. Výnos se vyplácí při každém spuštění kontroly a pokaždé, když inženýr nemusí zastavit a přít se o vyřešenou otázku. Standardy mění opakovaný rozptýlený náklad na rozhodování na jednorázový náklad na sepsání, tatáž ekonomika jako u záznamů rozhodnutí (kapitola 1.6), zesílená tím, že standard řídí tisíce budoucích případů, ne jednu minulou volbu.

Na **celkových nákladech vlastnictví (TCO)**, tedy plných nákladech na stavbu, provoz a údržbu systému za celou dobu života, standardy snižují největší položky: zaškolení (noví lidé dědí konzistenci, místo aby ji zpětně luštili), údržbu (jednotný kód se levněji mění) a ujištění (audity jsou levnější, když je soulad strojově ověřitelný a odchylky už zdokumentované). Proces výjimek tento výnos chrání před hlavní hrozbou: rozkladem standardů v ignorovaný folklor. Důvěryhodný proces prominutí udržuje standardy důvěryhodné a důvěryhodné standardy lidé skutečně dodržují. Náklad vynechání toho všeho není vidět na žádném dashboardu. Projeví se pomalým zaškolením, nekonzistentní kvalitou a auditními nálezy a skládá se s každým novým týmem a každým odchodem.

## Antivzory a úskalí

- **Pravidla bez zdůvodnění:** standard, kterému nikdo nerozumí, nikdo neumí správně uplatnit ani poctivě zpochybnit.
- **Přání bez možnosti kontroly:** „kód by měl být udržovatelný“ je hodnota, ne standard; nelze ho vynucovat ani napadnout.
- **Žádný proces výjimek:** vnucuje falešnou volbu mezi blokováním oprávněné práce a snášením tichého neplnění.
- **Trvalé výjimky:** prominutí bez vypršení, která se tiše stávají skutečnou nezdokumentovanou politikou.
- **Výjimky bez záznamů:** odchylky udělené na chodbě nebo v chatu, neviditelné pro příští audit i příštího inženýra.
- **Ignorování signálu:** opakované udílení téže výjimky místo čtení toho jako důkazu, že standard je třeba změnit.
- **Vynucování otravováním:** spoléhání na recenzenty, že chytí to, co má chytit linter, a plýtvání úsudkem na mechaniku.
- **Hřbitov standardů:** katalog napsaný jednou, nikým nevlastněný, nikdy nepřezkoumaný, citovaný výběrově a málokým respektovaný.
- **Žargonové vrátné:** standardy psané pro autory, ne pro čtenáře, bez příkladů k opsání.

## Model zralosti

- **Úroveň 1 (Zahájení):** Standardy jsou kmenová znalost v hlavách zkušených inženýrů uplatňovaná reaktivně. Vynucování je ad hoc hubování v recenzích; odchylky jsou neviditelné; „jak to děláme“ se liší podle týmu a recenzenta.
- **Úroveň 2 (Rozvoj):** Některé standardy jsou sepsány v nekonzistentních formátech a na rozptýlených místech a jejich přijetí se mezi týmy velmi liší. Vynucování je hlavně ruční. Výjimky se dějí neformálně, bez záznamů a vypršení.
- **Úroveň 3 (Standardizace):** Jeden katalog, jedna šablona, zdůvodnění a příklady u každého standardu a kontrolní seznamy dobré praxe, uplatňované konzistentně napříč týmy. Automatizované vynucování pro mechanickou většinu. Zdokumentovaný proces výjimek se jmenovanými schvalovateli, zaznamenaným zdůvodněním a časově omezenými prominutími.
- **Úroveň 4 (Řízení):** Systém standardů se měří proti základním hodnotám. Sledujete podíl standardů vynucovaných automaticky a lidskou recenzí, objem výjimek po standardech, dobu uzavření a kolik prominutí vypršelo, a přesto zůstalo otevřeno, a hlásíte to funkci správy. Schvalovací pravomoc je přiměřená riziku a auditovaná; rytmus přezkumu a vypršení se vynucují podle dokladů, ne dobré vůle; standard s mírou výjimek nad dohodnutým prahem se označí k revizi.
- **Úroveň 5 (Orchestrace):** Standardy se vynášejí v okamžiku práce a vynucují politikou jako kód a fitness funkcemi. Výjimky se vytěžují jako signál, takže opakované průběžně ženou standardy k vývoji a katalog se vyvažuje, jak se mění praxe. Standardy, seznamy a výjimky jsou jeden adaptivní živý systém integrovaný napříč zaškolením, dodáváním a auditem.

## Náměty k diskusi

1. Které z vašich standardů umíte vyjádřit testovatelným pravidlem *a* jasným zdůvodněním a které jsou ve skutečnosti jen přání?
2. Jaký podíl standardů se vynucuje automaticky a jaký tím, že si toho recenzent všimne? Co by bylo třeba, aby se dalších deset přesunulo do CI?
3. Kde dnes vznikají odchylky a věděli byste vůbec? Jsou zaznamenané a časově omezené, nebo tiché?
4. Kdo smí udělit výjimku z vašeho nejkritičtějšího standardu z hlediska safety nebo bezpečnosti a je ta pravomoc přiměřená riziku?
5. Podívejte se na nejčastěji prominovaný standard. Je to problém kázně, nebo je standard prostě špatně?
6. Kdy byl naposledy přezkoumán každý platný standard a kdo ho vlastní? Které se tiše staly folklorem?

## Hlavní poznatky

- Inženýrský standard je **pravidlo formulované jako výsledek, se zdůvodněním, příklady a způsobem kontroly**: nelze-li ho zkontrolovat, ještě to není standard.
- Ke každému standardu připojte **kontrolní seznam dobré praxe**, aby se lidé mohli sami ověřit, po vzoru příruček veřejného sektoru (NHS Wales / DHCW, UK GDS).
- Standardy ukládejte do **správy verzí**, udržujte je **živé** se jmenovanými vlastníky a daty přezkumu a vynášejte je v okamžiku práce.
- **Kontrolovatelné automatizujte** lintery, politikou jako kód a fitness funkcemi; **lidskou recenzi** nechte pro úsudek.
- Odchylky řiďte **zdokumentovaným, časově omezeným procesem výjimek**: jmenovaný schvalovatel, zaznamenané zdůvodnění, povinné vypršení, pravidelný přezkum.
- Opakovaná výjimka je **signál opravit standard**, ne jen dál udílet prominutí: „výjimka potvrzuje pravidlo“. Viz kapitoly 1.5 (správa), 1.6 (záznamy rozhodnutí), 2.1 (standardy kódování), 12.2 (kontrolní seznamy) a 12.3 (šablony).

## Reference a další četba

- UK Government Digital Service, *Government Service Standard*, *Technology Code of Practice*, and *GOV.UK Service Manual*.
- NHS Digital / NHS England, *Service Standard* and engineering guidance.
- Digital Health and Care Wales (DHCW) / NHS Wales, published engineering standards and good-practice checklists.
- Scott Bradner, *RFC 2119: Key Words for Use in RFCs to Indicate Requirement Levels* (IETF, 1997).
- World Wide Web Consortium (W3C), *Web Content Accessibility Guidelines (WCAG) 2.2*.
- Neal Ford, Rebecca Parsons, and Patrick Kua, *Building Evolutionary Architectures* (fitness functions as automated governance).
- Torin Sandall et al., *Open Policy Agent* documentation (policy-as-code).
- GitLab, *The GitLab Handbook*: a public example of living, version-controlled organizational standards.
- Google, *Software Engineering at Google* (Winters, Manshreck, Wright): standards, readability, and automated enforcement at scale.
- Atul Gawande, *The Checklist Manifesto*: the case for checklists as professional practice.
