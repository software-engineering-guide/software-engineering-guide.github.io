# 6.3 Generativní AI a aplikace LLM

## Přehled a motivace

[Generativní AI](https://en.wikipedia.org/wiki/Generative_artificial_intelligence), a zejména [velké jazykové modely](https://en.wikipedia.org/wiki/Large_language_model) (LLM), umějí z pokynů v přirozeném jazyce vytvářet plynulý text, kód, shrnutí a strukturovaná data. To z nich dělá mocné stavební bloky asistentů, vyhledávání, zpracování dokumentů a automatizace. Tyto přednosti ale přicházejí s osobitým rizikovým profilem. LLM jsou pravděpodobnostní. Umějí vyrábět sebejisté nepravdy ([halucinace](https://en.wikipedia.org/wiki/Hallucination_(artificial_intelligence))). Jsou citlivé na to, jak je promptujete. A otevírají nové plochy útoku, například [injekci promptu](https://en.wikipedia.org/wiki/Prompt_injection) (škodlivé instrukce propašované do vstupů, aby unesly chování modelu). Stavba spolehlivých aplikací LLM je tedy méně o modelu a více o inženýrství kolem něj: o tom, jak dodáváte kontext, ukotvujete odpovědi v důvěryhodných znalostech, omezujete výstupy a hodnotíte kvalitu.

U velkých týmů aplikace LLM volají po nových vzorech, které se liší od tradičního softwaru i klasického strojového učení. Často neexistuje trénovací krok. Chování utvářejí prompty, vyhledaný kontext, definice nástrojů a zábrany (kontroly za běhu, které omezují vstupy a výstupy modelu). Tím se inženýrské úsilí přesouvá ke správě kontextu, kvalitě vyhledávání, orchestraci a hodnocení. Podniky přijímající LLM v měřítku potřebují sdílené vzory, aby každý tým neobjevoval tytéž způsoby selhání znovu a po těžké cestě.

Státní a regulované organizace čelí dalším nárokům. LLM, které si vymyslí citaci politiky nebo vyzradí citlivá data, není jen chyba; může to být právní nebo bezpečnostní incident. Tato prostředí potřebují ukotvení v autoritativních zdrojích, přísnou validaci výstupů, lidský dohled nad závažnými výstupy a jasné záznamy o tom, na co byl systém tázán a co vydal. Techniky této kapitoly (retrieval-augmented generation, zábrany a důsledné hodnocení) jsou tím, co dělá LLM dost bezpečné pro nasazení v kontextech s vysokými sázkami. Modely Claude od společnosti Anthropic jsou jednou z předních možností mezi několika schopnými poskytovateli; popsané postupy platí bez ohledu na to, který model zvolíte.

## Klíčové zásady

- Ukotvěte model v důvěryhodných znalostech místo spoléhání na to, co si zapamatoval.
- Prompty a kontext berte jako navržené, verzované artefakty, ne jako jednorázové řetězce.
- Počítejte s tím, že se model může mýlit nebo být zmanipulovaný; validujte výstupy a omezujte akce.
- Dejte modelu jen kontext a nástroje, které potřebuje, nic navíc, abyste snížili chyby a plochu útoku.
- Hodnoťte průběžně offline testovacími sadami, online metrikami a lidským úsudkem.
- U závažných výstupů nechte člověka ve smyčce.
- Navrhujte model jako nedůvěryhodnou komponentu uvnitř důvěryhodného systému.

## Doporučení

### Prompty navrhujte a kontext řiďte záměrně

S prompty zacházejte jako s kódem: ukládejte je ve správě verzí, změny revidujte a testujte proti sadě příkladů. Každý prompt strukturujte jasně: role a úkol, omezení, požadavky na formát a tam, kde pomáhají, příklady. S kontextovým oknem (pevným rozsahem textu, který model umí najednou zvážit) zacházejte jako se vzácným zdrojem. Zařaďte nejrelevantnější informace, promyšleně je seřaďte a odstraňte šum, protože nerelevantní nebo nadměrný kontext zhoršuje kvalitu a zvyšuje náklady. U vícekrokových aplikací spravujte stav konverzace výslovně, shrnováním nebo ořezáváním historie, abyste se vešli do limitů a zachovali to podstatné. Upřednostňujte jasné instrukce a příklady few-shot (hrstku předvedených ukázek zahrnutých do promptu) před důmyslnými triky, které se rozbijí, jakmile se změní model.

### Odpovědi ukotvěte pomocí retrieval-augmented generation (RAG)

U úkolů náročných na znalosti vyhledejte relevantní dokumenty z důvěryhodného korpusu a dodejte je modelu jako kontext s pokynem, aby odpovídal jen z tohoto materiálu a citoval zdroje. RAG udržuje znalosti aktuální bez přetrénování, omezuje odpovědi na schválený obsah a umožňuje citace a ověření. Investujte do kvality vyhledávání: dokumenty rozumně rozdělujte na úseky, volte [embeddingy](https://en.wikipedia.org/wiki/Word_embedding) (číselné vektorové reprezentace, které podobné významy kladou blízko sebe) vhodné pro vaši doménu a ověřujte, zda vyhledané pasáže skutečně obsahují odpověď, protože plynulá odpověď postavená na špatné pasáži je horší než žádná. A když se nic relevantního nenajde, ať to systém řekne, místo aby si obsah vymyslel.

### Agenty a nástroje stavte zdrženlivě

LLM umějí volat nástroje (vyhledávání, databáze, kalkulačky, interní API) a lze je skládat do agentů, kteří plánují a jednají ve více krocích. To přidává skutečnou schopnost, ale také násobí riziko: každý nástroj je další cestou, jak může chybný nebo zmanipulovaný model způsobit škodu. Nástroje definujte přesnými schématy, validujte každý argument, uplatňujte nejmenší oprávnění a u závažných akcí, jako je odeslání sdělení nebo přesun peněz, vyžadujte potvrzení nebo schválení člověkem. Smyčky agentů držte ohraničené, pozorovatelné a přerušitelné. Začněte s úzce vymezenými jednoúčelovými nástroji dřív, než sáhnete po otevřené autonomii.

### Přidejte zábrany a validujte výstupy

Obalte model vrstvami obrany. Na vstupu filtrujte a detekujte injekci promptu, zejména když do kontextu vstupuje nedůvěryhodný obsah (webové stránky, dokumenty uživatelů). Na výstupu validujte strukturu proti schématu, tvrzení ověřujte proti zdrojům, filtrujte nebezpečný nebo nevyhovující obsah a při selhání validace odmítněte nebo zopakujte. U strukturovaných výstupů parsujte a ověřujte, místo abyste důvěřovali formátování modelu. Nikdy nedovolte, aby surový výstup modelu spustil nevratné akce bez validace. Zmírňování halucinací berte jako vlastnost systému, kterou dosáhnete ukotvením, citacemi, validací a lidskou revizí, ne jako něco, co model zvládne sám.

### Hodnoťte offline, online i s lidmi

Sestavte sadu hodnocení z reprezentativních vstupů se známými správnými nebo podle rubriky ohodnocenými výstupy a spouštějte ji při každé změně promptu či modelu (offline hodnocení). Skutečné chování v produkci měřte metrikami jako úspěšnost úkolu, míra eskalace a zpětná vazba uživatelů (online hodnocení). Pro subjektivní kvalitu používejte lidské revizory a opatrně i hodnocení modelem. Hodnocení je záchrannou sítí, která umožňuje prompty a modely měnit s jistotou. Bez něj letíte naslepo.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody | Nejlépe když |
|---|---|---|---|
| Čisté promptování | Jednoduché, rychlé, levně se mění | Omezené ukotvení, může halucinovat | Široké úkoly, nízké sázky |
| RAG | Aktuální, ukotvené, citovatelné | Vyhledávání je těžké udělat správně | Úkoly náročné na znalosti a fakta |
| Agenti s nástroji | Mocní, umějí jednat | Větší plocha útoku, těžší kontrola | Dobře vymezená automatizace se zábranami |
| Větší, silnější model | Lepší kvalita a uvažování | Vyšší náklady a latence | Složité nebo vysoce sázkové úkoly |
| Menší, levnější model | Rychlý a levný | Slabší na těžké úkoly | Velký objem, jednoduché úkoly |

Jádrové napětí je schopnost versus kontrola a náklady. Víc autonomie a větší modely přinášejí víc hodnoty, ale vyžadují víc zábran, víc hodnocení a víc peněz. Ukotvení přes RAG zlepšuje důvěryhodnost za cenu inženýrské práce na vyhledávání. Správná rovnováha závisí na sázkách: aplikace s vysokými sázkami se přiklánějí k ukotvení, validaci a lidskému dohledu, i když to stojí víc.

## Otázky k diskusi s týmem

1. **Jakou laťku přesnosti a ukotvení musí funkce LLM překonat, než předstoupí před veřejnost, a kdo to schvaluje?** Plynulá odpověď citující špatný zdroj nebo vymýšlející politiku je horší než žádná a ve státní správě je vymyšlená citace právním incidentem, ne chybou. Pro velký tým výslovná laťka brání tomu, aby si každá skupina nastavovala soukromý práh podle pocitu. Přineste svou definici „dost ukotveného“: zda musí být každé tvrzení dohledatelné k vyhledanému, ověřenému zdroji, zda systém musí odmítnout, když vyhledávání nic nenajde, a co vaše sada adversariálního hodnocení skutečně pokrývá. Signálem je, zda dnes někdo může dodat změnu promptu rovnou uživatelům bez regresního běhu. Jsou-li sázky právní nebo bezpečnostní, odpověď by měla nejrizikovější výstupy před vydáním poslat přes lidského revizora se skutečnou pravomocí.

2. **Které naše funkce LLM jsou ve skutečnosti agenti a dostal každý nástroj nejmenší oprávnění a lidskou bránu na nevratné akce?** Jakákoli funkce, která modelu dovolí volat nástroje nebo jednat ve více krocích, překročila na území agentů a každý nástroj je další cestou, jak chybný či zmanipulovaný model způsobí škodu. U podniků napojujících LLM na interní API tato otázka vynáší riziko, které nálepka „jen asistent“ skrývá. Přineste inventář všech nástrojů, které může model vyvolat, jejich validaci argumentů, rozsah oprávnění a které akce (odeslání sdělení, přesun peněz, změna záznamů) vyžadují potvrzení. Proberte, zda jsou smyčky agentů ohraničené, pozorovatelné a přerušitelné. Odpověď by měla zúžit rozsahy a přidat lidské schvalovací brány všude, kde je dnes závažná nebo nevratná akce dosažitelná bez nich.

3. **Jak bychom do dne poznali, že kvalita našeho vyhledávání klesla, když sebejistá odpověď postavená na špatné pasáži vypadá v pořádku?** RAG dělá odpovědi důvěryhodnými, jen když vyhledávání skutečně vyplaví pasáž obsahující odpověď, a vyhledávání potichu hnije, jak se dokumenty mění, úseky zastarávají nebo embeddingy driftují od vaší domény. Protože model i nad špatným kontextem píše plynule, uživatelé si nemusejí stěžovat, dokud se důvěra už neztratí. Přineste současná měření latence a recall vyhledávání, způsob, jak ověřujete, zda vyhledané pasáže skutečně obsahují odpověď, a jak čerstvost indexu drží krok se změnami dokumentů. U veřejných nebo vysoce sázkových nasazení proberte záznam vyhledaných zdrojů pro audit, abyste dokázali vystopovat špatnou odpověď ke špatné pasáži. Nemáte-li vůbec hodnocení vyhledávání, ukotvujete na víře.

4. **Bereme prompty, kontext a sady hodnocení jako verzované, revidované artefakty, nebo jako řetězce rozházené po zápisnících a chatových záznamech?** Když se prompty rozlézají po týmech neverzované a zdvojené, oprava na jednom místě se k ostatním nikdy nedostane a nikdo nezreprodukuje, co byl systém minulé čtvrtletí žádán udělat. U velkého týmu umožňuje sdílený registr promptů a regresní sada spouštěná při každé změně vyměnit model nebo upravit instrukci, aniž by se potichu rozbila funkce o dva týmy dál. Protilehlým tahem je rychlost: inženýři iterují nejrychleji, když vloží prompt a dodají, proto se dohodněte, kde vede hranice mezi rychlými experimenty a čímkoli, co se dotýká uživatelů. Přineste, kde vaše prompty dnes skutečně žijí, zda sada hodnocení podmiňuje změny a jak vedle promptu verzujete vyhledávací korpus. V podnikovém a státním prostředí přidejte požadavek auditu: možná budete muset po měsících přesně ukázat, který prompt a které zdroje vytvořily daný výstup, a prompt, který nezrekonstruujete, je záznam, který neobhájíte.

5. **Jak při rostoucím objemu udržíme náklady inference, aniž bychom potichu zhoršili kvalitu, a kdo vlastní rozhodnutí o volbě modelu?** TCO funkcí LLM dominuje inference za volání a náklady, které v pilotu vypadají nepatrně, se v produkčním měřítku rychle skládají, což týmy láká potichu sestoupit na slabší model a doufat, že si nikdo nevšimne propadu kvality. U velké organizace vede volba modelů a limitů nákladů podle pocitu po týmech k překvapivým účtům i nekonzistentní kvalitě. Skutečný kompromis je schopnost versus náklady a latence: větší model lépe uvažuje u těžkých úkolů, menší je levnější a rychlejší u jednoduchých a cachování, směrování i rozsah vyhledávání číslo posouvají. Přineste náklady na vyřešený úkol, kvalitu po úrovních modelů na své sadě hodnocení a místa, kde nafouknutý prompt nebo kontext zvyšuje spotřebu tokenů. V podnikovém a státním rozpočtování jmenujte, kdo schvaluje volbu modelu a strop výdajů, protože nákladovou linii, kterou nikdo nevlastní, nikdo neovládá, až se provoz ztrojnásobí.

6. **Jaká citlivá data se mohou dostat k modelu, kam tato data jdou a umíme dokázat, že zůstala v mezích?** Každý prompt, vyhledaný dokument a výsledek nástroje může do modelu, a u hostovaného poskytovatele i mimo váš perimetr, nést osobní nebo důvěrná data a únik je tu právní nebo bezpečnostní incident, ne tiket vady. U velkého týmu napojujícího LLM na interní systémy se riziko skrývá v potrubí: vyhledávací korpus, který obsahuje záznamy, které by daný uživatel nikdy neměl vidět, nebo logy zachytávající surové vstupy. Napětí je mezi schopností a expozicí, protože redakce a těsné vymezení mohou otupit funkci, kterou se snažíte postavit. Přineste mapu toků dat, co vstupuje do kontextu, podmínky poskytovatele o uchovávání a trénování a způsob redakce, vymezení a logování citlivých polí. V regulovaném a veřejném prostředí to navažte na pravidla umístění dat, povinnosti uchovávání záznamů a smluvní limity použití vašich dat dodavatelem, protože dohled, který nemůžete doložit, je dohled, který nemáte.

## Pohled podle sektoru

**Startup.** Dodejte jednu úzkou funkci LLM, která se dotýká vaší jádrové hodnoty, na hostovaném modelu s vyhledáváním nad vlastním obsahem a prompty držte v gitu za tenkým rozhraním, abyste mohli měnit poskytovatele. Před každou změnou pusťte malý soubor skutečných otázek na hodnocení, filtrujte text vkládaný uživateli, abyste otupili injekci promptu, a tvrdě zastropujte měsíční výdaje. Odolejte agentům a vlastnímu hostování: neohraničená smyčka volání nástrojů, kterou nedokážete dohlížet, je závazek, ne ukázka.

**Malá firma.** Pravděpodobně nemáte specialistu na strojové učení, proto kupujte funkce LLM zabudované v nástrojích, které už používáte, místo obsazování stavby. Riziko rámujte jako prostou otázku: kde by vás sebejistá špatná odpověď stála zákazníka a kdo zkontroluje výstup, než odejde. Upřednostňujte dodavatele, kteří ukazují zdroje, nechají člověka ve smyčce a umožní AI snadno vypnout, když se chová špatně.

**Podnik.** Problémem je měřítko napříč mnoha týmy: zveřejněte sdílené vzory pro RAG, zábrany a schémata nástrojů plus společný rámec hodnocení a registr promptů, aby každá skupina přestala objevovat tytéž způsoby selhání. Náklady inference a lidské revize rozpočtujte výslovně, standardizujte vrstvu rozhraní, aby modely zůstaly vyměnitelné, a agenty řiďte centrálně s nejmenšími oprávněními, ohraničenými smyčkami a auditním logováním. Funkce LLM spravujte jako portfolio s metrikami a kritérii zrušení, ne jako rozptyl pilotů.

**Státní správa.** Transparentnost, pravidla zakázek a odpovědnost utvářejí každou volbu. Ukotvujte přísně ve schválených zdrojích s citacemi, odmítejte, když vyhledávání nic nenajde, a zakažte modelu tvrdit právo, které nemůže citovat. Závažné výstupy nechte revidovat odpovědného úředníka, vstupy a vyhledané zdroje logujte pro audit, před každým vydáním pusťte sadu adversariálního hodnocení a ve smlouvě vyžadujte zveřejnění omezení modelu a podmínek nakládání s daty.

## Příklady

**Startup.** Tříčlenný startup vývojářských nástrojů přidal nad vlastní dokumentaci chatového pomocníka, aby uživatelé přestali e-mailem posílat základní otázky. Použil RAG, takže každá odpověď citovala konkrétní stránku dokumentace, modelu nařídil říct „nejsem si jistý, zeptejte se...“, když vyhledávání nic nenašlo, a prompty držel v gitu. Před každou změnou pustil prompty proti malému souboru skutečných otázek uživatelů, aby zachytil regrese, a filtroval text vkládaný uživateli, aby otupil injekci promptu. Pomocník vyřídil běžné otázky a zbytek potichu předal do sdílené schránky zakladatelů.

**Podnik.** Softwarová firma postavila interního asistenta podpory nad produktovou dokumentací. Použila [RAG](https://en.wikipedia.org/wiki/Retrieval-augmented_generation), takže odpovědi citují konkrétní stránky dokumentace, modelu nařídila říct „nevím“, když vyhledávání selhalo, a ověřovala, že každý citovaný zdroj skutečně existuje. Prompty byly verzované a při každé změně testované proti sadě skutečných otázek podpory. Asistent odklonil rutinní tikety a vše s nízkou jistotou eskaloval k lidem, zatímco online metriky sledovaly míry vyřešení a oprav.

**Státní správa.** Veřejný úřad nasadil asistenta s LLM, který zaměstnancům pomáhá koncipovat odpovědi na dotazy občanů. Ukotvení bylo přísné: model směl odpovědi skládat jen ze schválených pokynů s citacemi a měl zakázáno tvrdit politiku, která se nevyskytovala ve vyhledaných zdrojích. Každý koncept před odesláním zkontroloval odpovědný úředník. Filtrování vstupů chránilo před injekcí promptu z dokumentů zaslaných občany, výstupy se logovaly pro audit a před každým vydáním běžela sada adversariálních a okrajových dotazů, která ověřila, že systém odmítá spekulovat v otázkách práva.

## Obchodní zdůvodnění: motivace, ROI a TCO

Aplikace LLM přinášejí ROI automatizací jazykově náročné práce: odpovídání na otázky, shrnování dokumentů, koncipování obsahu a vytěžování struktury z nestrukturovaného textu. Hodnota se ukazuje jako odkloněné tikety, rychlejší koncipování, méně ruční revize a nové samoobslužné schopnosti. Protože často není trénovací krok, je doba do první hodnoty krátká, což je velký magnet.

TCO však dominuje průběžná cena inference, infrastruktura vyhledávání, pipelines hodnocení, systémy zábran a lidská revize. Náklady za volání se v měřítku rychle sčítají a nesledovaná aplikace může sklouznout do nebezpečného nebo drahého chování. Cena nepřijetí je zaostávání v kvalitě služby a produktivitě zaměstnanců. Cena neopatrného přijetí je veřejný incident s halucinací nebo únik dat. Vedení přesvědčujte spojením konkrétního cíle produktivity s konkrétním plánem bezpečnosti a hodnocení a rozpočtováním zábran a lidského dohledu, které udržují hodnotu trvalou.

## Antivzory a úskalí

- **Důvěra v plynulý výstup.** Záměna sebejistého, dobře napsaného textu za správný.
- **RAG bez hodnocení vyhledávání.** Předpoklad, že vyhledávání funguje, bez ověření, zda vynáší správné pasáže.
- **Slepota k injekci promptu.** Krmení promptů nedůvěryhodným obsahem bez obrany.
- **Neohraničení agenti.** Nechat agenty provádět závažné akce bez limitů a lidského schválení.
- **Žádný rámec hodnocení.** Změny promptů a modelů podle pocitu bez regresního testování.
- **Rozlézání promptů.** Prompty rozházené, neverzované a zdvojené napříč týmy.
- **Přehnaná automatizace.** Vyřazení lidí z rozhodnutí s právní nebo bezpečnostní vahou.

## Model zralosti

1. **Zahájení.** Ad hoc promptování v izolovaných projektech; žádné ukotvení, zábrany ani hodnocení; prompty žijí tam, kam je někdo vložil, a halucinace se objevují v produkci.
2. **Rozvoj.** Některé týmy přidávají RAG a verzování promptů, základní validaci výstupů a malou ruční sadu hodnocení, ale praxe se liší po týmech a stojí na jednotlivých šampionech, ne na sdíleném očekávání.
3. **Standardizace.** Zdokumentované vzory pro RAG, zábrany, schémata nástrojů a verzování promptů se vynucují v celé organizaci; automatizované offline hodnocení běží při každé změně promptu či modelu; vysoce sázkové toky nesou online metriky a lidskou revizi.
4. **Řízení.** Portfolio se měří proti základním hodnotám: recall vyhledávání, míry halucinací a odmítnutí, pokrytí obrany proti injekci, náklady a latence za volání a míry eskalace a oprav se sledují na dashboardech; brány vydání a kritéria zrušení se spouštějí podle důkazů, ne názorů, a regresní běh blokuje každou změnu, která metriku posune špatným směrem.
5. **Orchestrace.** Průběžné offline i online hodnocení je navázané na obchodní výsledky; obrana proti injekci, agenti a ukotvení jsou řízené a pozorovatelné; organizace běžně vyřazuje, přelaďuje a přehodnocuje funkce LLM a mění modely, jak se posouvá kvalita, náklady a rizika.

## Náměty k diskusi

- Jak rozhodnete, které výstupy vyžadují před použitím lidskou revizi?
- Jaký je váš standard „dost ukotveného“, než lze odpověď ukázat uživatelům?
- Jak se bránit injekci promptu, když do kontextu musí vstoupit nedůvěryhodný obsah?
- Kdy agent stojí za přidané riziko oproti jednoduššímu návrhu s jediným voláním?
- Jak hodnotit subjektivní kvalitu v měřítku bez přílišného spoléhání na hodnocení modelem?
- Jak udržet prompty udržovatelné a konzistentní napříč mnoha týmy?

## Hlavní poznatky

- Spolehlivost pochází z inženýrství kolem modelu: kontext, ukotvení, zábrany a hodnocení.
- RAG ukotvuje odpovědi v důvěryhodných zdrojích a umožňuje citace a ověření.
- S modelem zacházejte jako s nedůvěryhodnou komponentou; validujte výstupy a omezujte používání nástrojů.
- Agentům dávejte nejmenší oprávnění, ohraničené smyčky a lidské schválení závažných akcí.
- Hodnoťte průběžně offline, online i s lidmi; to je to, co dělá změnu bezpečnou.

## Reference a další četba

- Patrick Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*.
- Jason Wei et al., *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models*.
- OWASP Foundation, *OWASP Top 10 for Large Language Model Applications*.
- Chip Huyen, *AI Engineering: Building Applications with Foundation Models*.
- Anthropic, *Building Effective Agents* (engineering guidance).
- Louis-François Bouchard and Louie Peters, *Building LLMs for Production*.
