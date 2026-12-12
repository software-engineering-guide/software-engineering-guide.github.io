# 6.5 Odpovědná a důvěryhodná AI

## Přehled a motivace

Odpovědná a důvěryhodná AI je praxe stavby a provozu systémů AI, které jsou spravedlivé, transparentní, odpovědné, bezpečné a respektující soukromí. Znamená to také umět toto všechno ukázat dotčeným lidem a regulátorům. Jak AI přebírá rozhodnutí, která utvářejí životy lidí (přijímání do práce, úvěry, nárok na dávky), otázka už není jen „funguje to?“, ale „je to správné a umíme to zdůvodnit?“ Systém, který je v průměru přesný, může být stále nespravedlivý k podskupině, nevysvětlitelný pro člověka, kterého se týká, nebo nebezpečný při zneužití. Důvěru si získáte tím, že tyto rozměry řešíte záměrně, ne doufáním, že se o sebe postarají samy.

U velkých týmů nemůže být odpovědná AI prací jednoho člověka ani zaškrtávacím políčkem na konci. Vetkejte ji do toho, jak systémy navrhujete, hodnotíte, nasazujete a řídíte, s jasným vlastnictvím a eskalací. V měřítku drobná zkreslení a mezery v dohledu zasahují mnoho lidí. Jediné nápadné selhání může poškodit vaši pověst a přivolat regulaci. Rámce správy existují právě proto, že dobré úmysly ad hoc se neškálují.

Státní a regulované organizace čelí závazným povinnostem. Vznikající právo, například [akt o umělé inteligenci EU (EU AI Act)](https://en.wikipedia.org/wiki/Artificial_Intelligence_Act), ukládá požadavky odstupňované podle rizika. Standardy jako NIST AI Risk Management Framework a ISO/IEC 42001 vám dávají strukturované způsoby, jak je splnit. Veřejné orgány se musejí vyhýbat protiprávní diskriminaci, poskytovat cesty k napadení automatizovaných rozhodnutí a být transparentní v tom, jak se AI používá při výkonu veřejné moci. Odpovědná AI je v tomto prostředí etickou povinností i právní nutností.

*Viz také:* kapitola 6.1 (strategie a připravenost na AI), kapitola 10.5 (etika, odpovědnost a veřejný zájem) a kapitola 4.5 (soukromí a ochrana dat).

## Klíčové zásady

- Spravedlnost je návrhový cíl, který se měří a řídí, ne předpokládá.
- Lidé zasažení rozhodnutími AI si zaslouží vysvětlení a cestu, jak je napadnout.
- Odpovědnost leží na lidech a organizaci, nikdy na modelu.
- Soukromí a bezpečnost se musejí navrhnout dovnitř, včetně ochrany před zneužitím.
- Správa má následovat uznávané rámce, aby byla obhajitelná a auditovatelná.
- Lidský dohled musí být smysluplný, se skutečnou pravomocí přepsat a zastavit.
- Zvažte širší náklady AI, včetně environmentální stopy.

## Doporučení

### Odhalujte a zmírňujte zkreslení a nespravedlnost

Definujte, co spravedlnost znamená ve vašem kontextu. Existuje více matematických definic, někdy vzájemně protichůdných, a správná závisí na rozhodnutí a zákonu. Testujte modely na rozdílný výkon napříč chráněnými a zranitelnými skupinami s reprezentativními daty. Dělejte to před nasazením a dál i po něm, protože [zkreslení](https://en.wikipedia.org/wiki/Algorithmic_bias) se může objevit, jak se populace posouvají. Zmírňujte ho lepšími daty, převažováním, omezeními nebo změnou způsobu použití systému a zdokumentujte kompromisy, které jste přijali. Odstranění chráněného atributu zkreslení neodstraní, protože zůstávají zástupné proměnné. Se spravedlností zacházejte jako s průběžnou disciplínou měření a řízení, ne jako s jednorázovým odbavením.

### Poskytujte vysvětlitelnost, interpretovatelnost a transparentnost

Úroveň vysvětlení slaďte se sázkami a publikem. U závažných rozhodnutí dejte dotčeným lidem jasný důvod ve srozumitelném jazyce, kterému rozumějí a na nějž mohou reagovat. Pro vnitřní správu udržujte dost technické [interpretovatelnosti](https://en.wikipedia.org/wiki/Explainable_artificial_intelligence), abyste systém mohli ladit a obhájit. Tam, kde jsou sázky vysoké a interpretovatelnost dosažitelná, upřednostňujte modely interpretovatelné ze své podstaty. Kde jsou složité modely nezbytné, používejte techniky vysvětlování a buďte upřímní ohledně jejich limitů. Buďte transparentní v tom, zda se AI vůbec používá, zejména v interakcích s veřejností.

### Řiďte pomocí uznávaných rámců

Přijměte strukturovaný přístup ke správě místo vymýšlení vlastního. **NIST AI Risk Management Framework** organizuje práci kolem řízení, mapování, měření a správy rizik AI. **EU AI Act** klasifikuje systémy podle rizika a podle toho ukládá povinnosti s přísnými požadavky na vysoce rizikové použití. **ISO/IEC 42001** definuje systém managementu AI, který lze auditovat a certifikovat. Své systémy na tyto rámce namapujte. Udržujte dokumentaci, například karty modelů a dat (standardizovaná shrnutí účelu, výkonu a omezení modelu nebo datové sady). Před nasazením proveďte posouzení rizik a veďte inventář systémů AI s úrovněmi rizika a vlastníky. Dobrá správa přiděluje jasné role, rozhodovací práva a eskalační cesty.

### Zajistěte lidský dohled, odpovědnost a možnost odvolání

Nechte člověka smysluplně v kontrole nad závažnými rozhodnutími, se skutečnou pravomocí a informacemi potřebnými k přepsání systému, ne jako razítko. Přidělte jasnou odpovědnost: jmenujte vlastníka odpovědného za chování každého systému. Lidem zasaženým automatizovanými rozhodnutími dejte právo na vysvětlení a fungující proces odvolání k člověku, který může výsledek změnit. Rozhodnutí a jejich základ zaznamenávejte, abyste mohli odvolání a audity vyřizovat spravedlivě a rychle.

### Chraňte soukromí, bezpečnost a před zneužitím

Minimalizujte osobní data, která sbíráte a používáte, stanovte zákonný základ a uplatňujte techniky ochrany soukromí přiměřené citlivosti. Systémy podrobujte [red teamingu](https://en.wikipedia.org/wiki/Red_team) před nasazením i po něm, abyste našli způsoby, jak je lze zmanipulovat, obejít (jailbreak) nebo zneužít ke škodě, a opravte, co najdete. Zabudujte pojistky proti generování škodlivého obsahu, úniku citlivých dat a umožňování zneužití. Plánujte incidenty: monitorování, reakce a oznamování. Zvažte [dvojí použití](https://en.wikipedia.org/wiki/Dual-use_technology) (stejná schopnost slouží prospěšným i škodlivým účelům) a zneužití po proudu, nejen zamýšlené použití.

### Počítejte s environmentálními náklady

Trénování a obsluha velkých modelů spotřebovávají značné množství energie a vody. Měřte a vykazujte stopu hlavních zátěží AI. Upřednostňujte úsporné modely a hardware tam, kde potřebu splní. Velikost modelu přizpůsobte úkolu místo automatické volby největšího a environmentální náklady zahrňte do architektonických a nákupních rozhodnutí.

## Kompromisy: výhody a nevýhody

| Napětí | Jedna strana | Druhá strana |
|---|---|---|
| Přesnost vs. spravedlnost | Nejvyšší průměrná přesnost | Rovné výsledky napříč skupinami |
| Výkon vs. interpretovatelnost | Složité, mocné modely | Vysvětlitelné, obhajitelné modely |
| Automatizace vs. dohled | Efektivita a měřítko | Lidská kontrola a odpovědnost |
| Užitečnost dat vs. soukromí | Bohatší modely z více dat | Minimalizace a ochrana dat |
| Schopnost vs. bezpečnost | Široká, otevřená funkčnost | Omezené, hlídané chování |
| Rychlost vs. správa | Rychlé nasazení | Důkladná revize a dokumentace |

Oběd zadarmo zřídka existuje. Zlepšení spravedlnosti může stát něco přesnosti. Interpretovatelnost může stát něco výkonu. Správa stojí čas. Odpovědnou cestou je činit tyto kompromisy vědomě, zdokumentovat je a při vysokých sázkách volit ve prospěch dotčených lidí a obhajitelnosti. Líčit správu jako brzdu inovací je falešná dichotomie. Neřízené riziko AI je samo hrozbou pro udržitelné inovace.

## Otázky k diskusi s týmem

1. **Které z našich nasazených systémů AI by EU AI Act klasifikoval jako vysoce rizikové a plníme dnes tyto povinnosti?** Právo odstupňované podle rizika je dnes závazné, ne hypotetické, a systém, který rozhoduje o přijetí do práce, úvěrech nebo nároku na dávky, může nést přísné požadavky, které možná už porušujete. U velké organizace tato otázka vynutí poctivý inventář místo pohodlného předpokladu, že správa je „vyřešena“. Přineste seznam systémů AI s úrovněmi rizika a vlastníky namapovaný na EU AI Act, NIST AI Risk Management Framework a kde je to relevantní ISO/IEC 42001. Signálem je jakýkoli závažný systém bez klasifikace rizika, posouzení dopadů nebo karty modelu či dat. U veřejných orgánů vykonávajících veřejnou moc nejsou chybějící povinnosti položkou v backlogu, ale právní expozicí, a odpověď by měla spustit posouzení a dokumentaci, které tyto systémy vyžadují.

2. **Když některý z našich modelů někomu odmítne, může ten člověk dostat důvod ve srozumitelném jazyce a dostat se k člověku, který může výsledek skutečně zvrátit?** Právo na vysvětlení a fungující odvolání oddělují odpovědnou AI od černé skříňky, která lidem škodí bez nápravy. Spravedlnost měřená v průměru může stále selhat u jednotlivce a interpretovatelnost zvolená po nasazení bývá divadlem. Přineste konkrétní nasazené rozhodnutí a vystopujte ho: důvod, který dotčený člověk dostane, odvolací kanál a to, zda má člověk na druhém konci skutečnou pravomoc a zaznamenaný základ k přepsání. Ve státní správě a regulovaném prostředí je odvolací cesta často zákonným požadavkem, ne zdvořilostí. Je-li důvod nesrozumitelný nebo odvolání vede k razítku, to je mezera, kterou je třeba zacelit před dalším vydáním.

3. **Kdo je jediný jmenovaný člověk odpovědný, když model způsobí škodu, a má skutečnou pravomoc ho zastavit?** Odpovědnost leží na lidech a organizaci, nikdy na modelu, ale tato zásada je prázdná, dokud ke každému systému není připojeno jméno a ten člověk skutečně nemůže vytáhnout zástrčku. U velkého týmu rozptýlené vlastnictví znamená, že když vyplave selhání spravedlnosti nebo jailbreak, každý předpokládá, že se dívá někdo jiný. Přineste mapu vlastnictví, eskalační cesty a doklad, že dohled je smysluplný: dostává jmenovaný vlastník informace a moc systém přepsat nebo zastavit, nebo jen přikyvuje? Proberte, jak red teamingem hledáte zneužití, které jste si ještě nepředstavili, protože testování jen zamýšleného použití mine selhání, která dělají titulky. Odpověď by neměla nechat žádný závažný systém bez odpovědného vlastníka, který ho může zastavit.

4. **Kterou definici spravedlnosti jsme u každého závažného modelu zvolili, kdo ji schválil a drží naše metriky podskupin skutečně i v produkci?** Spravedlnost má několik matematických definic, které si vzájemně odporují, takže model splňující rovné míry falešné pozitivity může porušit rovné výsledky, a volba definice je hodnotový soud, který by neměl zůstat na tom, kdo napsal trénovací smyčku. U velkého týmu neprozkoumaný výchozí stav skrývá volbu uvnitř kódu a každá skupina po proudu dědí rozhodnutí, o němž nikdo nedebatoval. Přineste metriku spravedlnosti, kterou jste optimalizovali, chráněné a zranitelné skupiny, napříč nimiž jste testovali, reprezentativní data, která jste použili, a drift, který jste viděli od spuštění, protože odstranění chráněného atributu nechává zástupné proměnné, které zkreslení udržují naživu. V podnikovém a státním prostředí jmenujte osobu s pravomocí přijmout kompromis spravedlnosti a zaznamenejte to, protože regulátor nebo ombudsman se zeptá, kdo rozhodl, že tato definice spravedlnosti je správná pro lidi, kterým byl odepřen úvěr, dávka nebo práce. Nesledují-li se po nasazení žádné metriky podskupin, berte model jako nezměřený, ne spravedlivý.

5. **Na jak málo osobních dat může každý systém běžet a podrobili jsme ho red teamingu na zneužití a dvojí použití, na které bychom raději nemysleli?** Soukromí a bezpečnost se musejí navrhnout dovnitř a nejlevnějším způsobem, jak snížit riziko úniku i plochu zneužití, je sbírat a uchovávat od začátku méně dat, přesto týmy běžně hromadí vstupy „pro případ, že by se hodily“. U velké organizace je každé další pole otázkou zákonného základu, povinností uchovávání a větší cenou pro útočníka nebo jailbreak. Přineste inventář dat a zákonný základ každého systému, výsledky red teamingu na manipulaci, úniky a škodlivé generování a poctivý seznam schopností dvojího použití, kde tatáž funkce, která pomáhá oprávněnému uživateli, pomáhá i tomu se zlým úmyslem. V regulovaném a veřejném kontextu to navažte na plán incidentů: monitorování, reakce a oznamování, protože veřejný orgán, který vyzradí citlivá data nebo vydá snadno obejitelný systém, čelí zákonným povinnostem, nejen rozpakům. Pokud red teaming kdy procvičil jen zamýšlenou cestu, otestovali jste ukázku, ne systém.

6. **Měříme a vlastníme environmentální stopu hlavních zátěží AI, nebo je „použij největší model“ neoceněná výchozí volba?** Trénování a obsluha velkých modelů spotřebovávají skutečnou energii a vodu a automatická volba největšího modelu pro úkoly, které by zvládl menší, mění inženýrskou zkratku ve stálý náklad, který organizace nikdy neuvidí na dashboardu. U velkého týmu provozujícího mnoho zátěží se malé neefektivity na volání skládají do stopy, která se s přísnějšími očekáváními zveřejňování stane nákupním a výkazním závazkem. Přineste změřenou stopu nejtěžších zátěží, porovnání velikostí modelů vůči přesnosti, kterou úkol skutečně potřebuje, a volby hardwaru a obsluhy, které můžete správně dimenzovat. V podnikovém a státním prostředí to propojte se závazky udržitelnosti a nákupními kritérii, protože veřejné orgány musejí stále častěji vykazovat environmentální dopad a zdůvodňovat výdaje a nezměřená stopa je číslo, které po vás jednou budou chtít a vy ho nebudete mít. Rozhodněte, zda jsou environmentální náklady formálním vstupem volby modelu, nebo přiznejte, že dnes nejsou.

## Pohled podle sektoru

**Startup.** Nemůžete obsadit radu pro správu, proto udělejte lehkou verzi, která se přesto počítá. Kde je rozhodnutí závažné, volte interpretovatelné modely, napište jednostránkovou kartu modelu, testujte rozdílné výsledky napříč skupinami, které dokážete měřit, a zaznamenávejte rozhodnutí, abyste se ke spravedlnosti mohli vracet, jak porostete. Každému nepříznivému rozhodnutí dejte prostý důvod a cestu k člověku. Přeskočit to není rychlost, je to závazek, který si nemůžete dovolit, pokud se jediné nespravedlivé rozhodnutí dostane do tisku nebo k regulátorovi.

**Malá firma.** Bez specialisty berte odpovědnou AI jako otázku nákupu: upřednostňujte dodavatele, kteří dokumentují testování spravedlnosti, zpřístupňují karty modelů a dat a dovolí vám zákazníkům sdělit, že se používá AI. Vězte, jaká osobní data vaše nástroje sbírají a zda k jejich použití máte zákonný základ. Kde by chybná automatizovaná odpověď mohla zákazníkovi ublížit, nechte člověka ve smyčce, místo abyste důvěřovali nástroji, který nemůžete zkontrolovat ani vysvětlit.

**Podnik.** Úkolem je správa v měřítku napříč mnoha týmy: namapujte každý systém na NIST AI Risk Management Framework, EU AI Act a ISO/IEC 42001, veďte inventář s úrovněmi rizika a jmenovanými vlastníky a vyžadujte testování spravedlnosti, bezpečnosti a soukromí před spuštěním i po něm. Standardizujte karty modelů a dat, red teaming a odvolací procesy, aby je skupiny přestaly vymýšlet znovu. Náklady na správu, dohled a interpretovatelnost rozpočtujte výslovně a neřízené riziko AI berte jako hrozbu pro licenci k provozu.

**Státní správa.** Pravidla zakázek, transparentnost a veřejná odpovědnost utvářejí každou volbu. Zveřejněte oznámení o transparentnosti ve srozumitelném jazyce, před nasazením proveďte posouzení dopadů a u každé akce dotýkající se občana udržujte smysluplné lidské rozhodování s fungující odvolací cestou. Po dodavatelích požadujte zveřejnění omezení modelu a přenositelnost dat, vyhýbejte se protiprávní diskriminaci, pro každý systém jmenujte odpovědného úředníka a vykazujte environmentální stopu hlavních zátěží.

## Příklady

**Startup.** Malý úvěrový startup, který stavěl ranou funkci úvěrového skórování, nemohl obsadit radu pro správu, a tak udělal lehkou verzi, na níž záleželo. Dva zakladatelé model společně schválili, otestovali ho na rozdílné výsledky napříč skupinami, které dokázali měřit, a napsali krátkou jednostránkovou kartu modelu pokrývající data, limity a známá rizika. Zvolili jednodušší, lépe interpretovatelný model, aby mohli kterémukoli odmítnutému žadateli dát prostý důvod a cestu k lidské revizi, a zaznamenávali rozhodnutí, aby se ke spravedlnosti mohli při růstu vracet.

**Podnik.** Banka nasazující úvěrový model zřídila radu pro správu AI, zařadila model do kategorie vysokého rizika a vyžadovala testování spravedlnosti napříč demografickými skupinami před spuštěním i po něm. Model zdokumentovala kartou modelu. Odmítnutým žadatelům dávala důvod ve srozumitelném jazyce a odvolání k lidskému posuzovateli úvěrů a systém podrobila red teamingu na manipulaci. Zvolila o něco méně přesný, ale lépe interpretovatelný model, protože musela vysvětlit a obhájit každé rozhodnutí před regulátory.

**Státní správa.** Veřejný úřad používající AI k pomoci s rozdělováním inspekčních zdrojů sladil program s NIST AI RMF a příslušnými ustanoveními platného práva o AI. Zveřejnil oznámení o transparentnosti popisující, jak systém funguje a jaké má pojistky. Před nasazením provedl posouzení dopadů, u každé akce dotýkající se občana udržel smysluplné lidské rozhodování a zajistil odvolací proces. Spravedlnost se sledovala průběžně, environmentální náklady zátěže se vykazovaly a za systém byl jmenován odpovědný úředník.

## Obchodní zdůvodnění: motivace, ROI a TCO

Odpovědná AI hodnotu chrání stejně, jako ji vytváří. ROI je z velké části zamezená újma: méně diskriminačních žalob, regulačních sankcí a reputačních katastrof, hladší audity a větší důvěra uživatelů a veřejnosti, která pohání přijetí. Důvěryhodné systémy jsou také robustnější, protože disciplína, která vytváří spravedlnost a bezpečnost, vytváří i lepší inženýrství.

TCO zahrnuje pracovníky správy, testování spravedlnosti a bezpečnosti, dokumentaci, red teaming, procesy dohledu a výkon, který se někdy vymění za interpretovatelnost nebo spravedlnost. Zvažte to proti ceně neinvestování: právní odpovědnost, vynucená vypnutí, ztracená veřejná důvěra a mnohem vyšší náklady na dodatečné zavádění správy po selhání. V regulovaném prostředí je investice do odpovědné AI stále častěji nevyjednatelná. Vedení přesvědčujte tak, že ji rámujete jako řízení rizika a licenci k provozu: předpoklad nasazení AI ve velkém vůbec.

## Antivzory a úskalí

- **Spravedlnost vynecháním.** Předpoklad, že model je spravedlivý, protože ignoruje chráněné atributy.
- **Divadlo vysvětlitelnosti.** Produkce vysvětlení, která ve skutečnosti neodrážejí, jak se rozhoduje.
- **Razítkovací dohled.** Nominální lidská revize bez skutečné pravomoci nebo informací k přepsání.
- **Správa jako dodatečný nápad.** Přišroubování dokumentace a revize po návrhu a nasazení.
- **Žádná odvolací cesta.** Ponechání dotčených lidí bez možnosti napadnout automatizované rozhodnutí.
- **Ignorování zneužití.** Testování jen zamýšleného použití a míjení jailbreaků a zneužití.
- **Slepota ke stopě.** Automatická volba největšího modelu bez ohledu na environmentální náklady.

## Model zralosti

1. **Zahájení.** Žádné testování spravedlnosti, vysvětlení ani správa; odpovědnost není definována; zkreslení, zneužití a problémy se soukromím vyplouvají až po škodě a neexistuje inventář systémů AI ani jejich rizik.
2. **Rozvoj.** U jednotlivých systémů probíhá nějaké testování zkreslení, karty modelů a red teaming, ale praxe je mezi týmy nekonzistentní; dohled je ad hoc; rámce jako NIST AI Risk Management Framework a EU AI Act jsou známé, ale přijaté jen částečně.
3. **Standardizace.** Správa je zdokumentovaná a vynucovaná v celé organizaci: systémy jsou namapované na uznávané rámce a ISO/IEC 42001, každý má úroveň rizika a jmenovaného vlastníka a testování spravedlnosti, bezpečnosti a soukromí, karty modelů a dat, odvolací cesty a red teaming vysoce rizikových systémů jsou povinné, ne volitelné.
4. **Řízení.** Program se měří a řídí daty: metriky spravedlnosti po podskupinách, nálezy bezpečnosti a jailbreaků, objemy odvolání a míry zvrácení, míry přepsání při dohledu a stopa zátěží se sledují proti základním hodnotám a prahům; drift a rozdílné výsledky spouštějí definované kroky; rozhodnutí pokračovat či nepokračovat stojí na důkazech, ne na ujištěních.
5. **Orchestrace.** Odpovědná AI se průběžně zlepšuje a integruje napříč organizací: monitorování spravedlnosti, bezpečnosti a zneužití běží v produkci, správa je zabudovaná do dodávek, environmentální náklady jsou formálním vstupem volby modelu a organizace přizpůsobuje kontroly, jak se posouvá právo, riziko a schopnosti, s odpovědností vlastněnou všemi, ne jedním týmem.

## Náměty k diskusi

- Která definice spravedlnosti platí pro dané rozhodnutí a kdo rozhoduje?
- Kolik přesnosti nebo výkonu je přijatelné vyměnit za spravedlnost nebo interpretovatelnost?
- Co dělá lidský dohled smysluplným, a ne razítkem?
- Jak navrhnout odvolání proti automatizovaným rozhodnutím, aby bylo spravedlivé a včasné?
- Jak red teamingem hledat zneužití, které jste si ještě nepředstavili?
- Měly by environmentální náklady ovlivňovat volbu modelu a jak byste je zvážili?

## Hlavní poznatky

- Důvěryhodná AI je ze své podstaty spravedlivá, vysvětlitelná, odpovědná, bezpečná a respektující soukromí.
- Spravedlnost a bezpečnost jsou průběžné disciplíny měření a řízení, ne jednorázové kontroly.
- Slaďte správu s NIST AI RMF, EU AI Act a ISO/IEC 42001, abyste byli obhajitelní a auditovatelní.
- Udržujte smysluplný lidský dohled, jasnou odpovědnost a skutečné právo na odvolání.
- Navrhujte pro soukromí a proti zneužití a počítejte s environmentálními náklady.

## Reference a další četba

- National Institute of Standards and Technology, *AI Risk Management Framework (AI RMF 1.0)*.
- European Union, *Artificial Intelligence Act (Regulation on Artificial Intelligence)*.
- ISO/IEC 42001, *Information technology, Artificial intelligence, Management system*.
- Solon Barocas, Moritz Hardt, and Arvind Narayanan, *Fairness and Machine Learning: Limitations and Opportunities*.
- Christoph Molnar, *Interpretable Machine Learning*.
- Cathy O'Neil, *Weapons of Maths Destruction*.
- Emma Strubell, Ananya Ganesh, and Andrew McCallum, *Energy and Policy Considerations for Deep Learning in NLP*.
