# 3.3 Distribuované systémy

## Přehled a motivace

[Distribuovaný systém](https://en.wikipedia.org/wiki/Distributed_computing) je jakýkoli systém, jehož komponenty běží na více než jednom stroji a koordinují se přes síť. Ve chvíli, kdy po síti překročíte hranici procesu, zdědíte několik tvrdých pravd, které uvnitř jediného procesu prostě neexistují. Síť je nespolehlivá a její latence kolísá. Zprávy se mohou ztratit, zduplikovat, zpozdit nebo přeuspořádat. Vzdálené komponenty selhávají samy od sebe. Neexistují sdílené hodiny. Klasické „[omyly distribuovaných výpočtů](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing)“ (síť je spolehlivá, latence je nulová, šířka pásma je nekonečná, topologie se nikdy nemění) pojmenovávají přesně ty předpoklady, které způsobují výpadky. Vaším úkolem je navrhovat pro tyto reality od začátku, ne je znovu objevovat při incidentu.

Pro velkou organizaci není distribuce volitelná. Každý systém, který slouží v národním nebo globálním měřítku, propojuje více oddělení nebo potřebuje vysokou dostupnost, bude zahrnovat mnoho strojů, datových center a často regionů. Podniky provozují distribuované transakční systémy, pipeline událostí a víceregionální nasazení. Státní správy provozují integrace mezi agenturami, kde každá agentura vlastní své systémy a nikdo neovládá celek. Rozdíl mezi robustním a křehkým návrhem se zde projevuje jako výpadky na titulních stránkách, nevyplacené dávky a regulační následky. Techniky v této kapitole (úvahy o konzistenci, [idempotence](https://en.wikipedia.org/wiki/Idempotence), opakování s odstupňovanou prodlevou, [jističe](https://en.wikipedia.org/wiki/Circuit_breaker_design_pattern), [ságy](https://en.wikipedia.org/wiki/Long-running_transaction) a distribuovaná pozorovatelnost) jsou vaše standardní obrana.

Nejtěžší na distribuovaných systémech je, že selhání jsou částečná a občasná. Program na jednom stroji buď funguje, nebo spadne. Distribuovaný systém může fungovat napůl: některé požadavky uspějí, některým vyprší čas a některé se tiše ztratí, vše najednou. Tato kapitola se soustředí na uvažování a vzory, které umožňují velkému týmu budovat systémy, jež se při částečném selhání zhoršují ladně a zůstávají srozumitelné.

## Klíčové zásady

- **Síť není spolehlivá.** Navrhujte každou vzdálenou interakci s předpokladem, že může být pomalá, selhat, zduplikovat se nebo se přeuspořádat.
- **Během rozdělení sítě nemůžete mít dokonalou konzistenci i dokonalou dostupnost.** Volte záměrně pro každou interakci (CAP/PACELC) a pamatujte, že latence je náklad i tehdy, když k rozdělení nedojde.
- **Učiňte operace idempotentními.** Pokud lze operaci bezpečně zopakovat, většina zvládání distribuovaných selhání se stává řešitelnou.
- **Každé vzdálené volání potřebuje časový limit.** Neomezené čekání mění jednu pomalou závislost ve výpadek celého systému.
- **Kde to byznys dovolí, upřednostněte eventuální konzistenci, ale učiňte ji výslovnou.** Uživatelé i auditoři musí chápat, kdy mohou vidět zastaralá data.
- **Izolujte selhání.** Přepážky a jističe zabraňují, aby se jedna selhávající komponenta kaskádovitě přelila do všech.
- **Co nevidíte, to nedokážete ladit.** Distribuované toky vyžadují korelované trasování, metriky a logy na každém skoku.
- **„Doručení právě jednou“ je mýtus; *zpracování* právě jednou je inženýrský výkon.** Navrhujte pro doručení alespoň jednou s deduplikací.

## Doporučení

### Uvažujte o konzistenci pomocí CAP a PACELC

[Věta CAP](https://en.wikipedia.org/wiki/CAP_theorem) říká, že během rozdělení sítě musí systém volit mezi konzistencí (každé čtení vidí poslední zápis) a dostupností (každý požadavek dostane odpověď). [PACELC](https://en.wikipedia.org/wiki/PACELC_design_principle) přidává druhou výměnu: **E**lse (jinak, když k rozdělení nedojde) stále vyměňujete **L**atenci za **C**onsistency (konzistenci). Nelepte to jako nálepku na celý systém. Rozhodujte po operacích. Převod zůstatku v bance potřebuje silnou konzistenci a raději odmítne, než aby riskoval dvojí utracení. Sociální kanál nebo počítadlo zobrazení produktu může přijmout zastaralost výměnou za dostupnost a rychlost. Zapište, který model konzistence používá každý datový tok (silná, kauzální, čtení vlastních zápisů nebo eventuální), aby nikdo nepředpokládal záruku, kterou systém ve skutečnosti neposkytuje.

### Budujte idempotenci, časové limity, opakování a odstupňované prodlevy společně

Zacházejte s těmito čtyřmi technikami jako s jedním balíčkem. Dejte každé vzdálené operaci **časový limit**, aby zaseknutá závislost nemohla navždy zablokovat vlákno. Při selhání **opakujte**, ale jen u operací, které je bezpečné zopakovat. Bezpečné k opakování znamená **idempotentní**: přiřaďte každému požadavku jedinečný klíč a příjemce ať deduplikuje, takže zopakované „strhnout z karty“ nestrhne dvakrát. Rozestupujte opakování s **[exponenciálním odstupňováním](https://en.wikipedia.org/wiki/Exponential_backoff) a jitterem**, abyste se vyhnuli synchronizované bouři opakování, která z krátkého zaškobrtnutí udělá vlastní [odepření služby](https://en.wikipedia.org/wiki/Denial-of-service_attack). Omezte počet opakování i celkový časový rozpočet, protože opakování donekonečna selhání jen přesouvá. Bez idempotence jsou opakování nebezpečná. Bez odstupňování jsou opakování ničivá.

### Přidejte jističe a přepážky k zastavení kaskád

**Jistič** sleduje volání závislosti a po prahu selhání se „rozepne“: po dobu vychladnutí selže rychle, místo aby hromadil další požadavky na potýkající se službu, a pak se „napůl sepne“, aby otestoval zotavení. To zastaví kaskádu, kdy pomalá podřízená služba vyčerpá vlákna každého volajícího, dokud se celý systém nezasekne. **Přepážky** (bulkheads) rozdělují zdroje (fondy vláken, fondy spojení), takže nasycení v jedné závislosti nemůže sežrat kapacitu, kterou potřebují ostatní. Obojí spárujte s ladným zhoršením: když je nekritická závislost nedostupná, vraťte cachované nebo výchozí odpovědi místo selhání celého požadavku.

### Distribuované transakce řešte ságami, ne dvoufázovým commitem

Obvykle nemůžete držet jedinou transakci [ACID](https://en.wikipedia.org/wiki/ACID) (atomicita, konzistence, izolace, trvanlivost) napříč více službami nebo databázemi. Distribuovaný [dvoufázový commit](https://en.wikipedia.org/wiki/Two-phase_commit_protocol) je pomalý, zamyká zdroje a snižuje dostupnost. Místo toho použijte **vzor sága**. Obchodní transakci modelujte jako posloupnost lokálních transakcí, z nichž každá publikuje událost spouštějící další, s **kompenzační akcí** pro každý krok, která jej vrátí, pokud pozdější krok selže. Ságy existují ve dvou podobách. Při **choreografii** služby reagují na události jedna druhé, bez centrálního řadiče. Při **orchestraci** centrální koordinátor řídí kroky, což se snadněji promýšlí a sleduje. Ságy přijímají eventuální konzistenci: systém prochází mezistavy a pak konverguje. Navrhněte proto uživatelskou zkušenost i auditní stopu tak, aby počítaly se stavy „probíhá“ a „kompenzováno“.

### Chápejte „právě jednou“ jako „alespoň jednou“ plus deduplikaci

[Zprostředkovatelé zpráv](https://en.wikipedia.org/wiki/Message_broker) nemohou napříč selháními skutečně garantovat doručení právě jednou. To, čeho oni i vy *můžete* dosáhnout, je **doručení alespoň jednou s idempotentním zpracováním**, které dává *účinky* právě jednou. Navrhujte konzumenty tak, aby bezpečně zpracovali duplicitní zprávy pomocí idempotenčních klíčů nebo logu zpracovaných zpráv. Přesně znejte záruky pořadí a doručení svého zprostředkovatele. U streamování používejte skupiny konzumentů, oddíly a správu offsetů záměrně a zajistěte, aby přehrávání bylo bezpečné, abyste po opravě chyby mohli stream přehrát, aniž byste poškodili navazující stav.

### Instrumentujte distribuované toky od začátku do konce

Přijměte tři pilíře pozorovatelnosti, korelované přes hranice služeb. Šiřte **ID trasy/korelace** každým skokem, abyste mohli sledovat jediný uživatelský požadavek napříč všemi službami, jichž se dotýká (distribuované trasování). Vydávejte strukturované **metriky** (percentily latence, míry chyb, saturaci, propustnost) na službu a na závislost. Vydávejte strukturované **logy** nesoucí korelační ID. To vše použijte k nastavení cílů úrovně služeb a k upozorňování na symptomy, které uživatelé skutečně pociťují, jako je míra chyb a latence, ne jen na zdraví jednotlivých strojů. V distribuovaném systému není pozorovatelnost volitelným nástrojem. Je to jediný způsob, jak pochopit chování při částečném selhání.

## Kompromisy: výhody a nevýhody

| Technika | Výhody | Nevýhody / cena |
|---|---|---|
| Silná konzistence | Jednoduchý mentální model, žádná zastaralá čtení | Nižší dostupnost při rozdělení, vyšší latence, náklady koordinace |
| Eventuální konzistence | Vysoká dostupnost, nízká latence, škálovatelná | Zastaralá čtení, složité uvažování, potřeba řešení konfliktů |
| Opakování s odstupňováním | Automaticky překlene přechodná selhání | Při zneužití zesiluje zátěž; vyžaduje idempotenci a stropy |
| Jističe / přepážky | Zabraňují kaskádovému selhání, selhávají rychle | Přidaná složitost, ladění prahů, riziko předčasného vypnutí |
| Sága (vs 2PC) | Škálovatelná, dostupná, bez distribuovaných zámků | Eventuální konzistence, kompenzační logika, těžší na promyšlení |

Hlavním kompromisem je koordinace versus nezávislost. Každá záruka, kterou chcete napříč stroji (konzistence, pořadí, právě jednou), stojí latenci, dostupnost nebo složitost. Vyžaduje, aby se stroje shodly, a shoda přes nespolehlivou síť je drahá. Dovedností je kupovat jen záruky, které byznys skutečně potřebuje, operaci po operaci, a vše ostatní navrhovat pro ladné zhoršení. Koupíte příliš mnoho konzistence a vaše systémy zpomalí a zkřehnou. Koupíte málo a dostanete tiché poškození dat, které se po měsících projeví jako auditní selhání.

## Otázky k diskusi s týmem

1. **Dodáváte vzory odolnosti jako sdílené výchozí hodnoty platformy, nebo každý tým znovu vymýšlí časové limity a opakování?** Kapitola považuje idempotenci, časové limity, omezená opakování, jističe a trasování za nejlevnější a nejspolehlivější, když se jednou zabudují do sdílených knihoven a výchozích hodnot platformy. Ve velké organizaci nechat každý tým, aby si je ručně vyrobil, zaručuje nekonzistenci: některé cesty opakují neidempotentní operace, některé nemají časový limit, některé nevydávají korelační ID. Přineste důkazy auditem vzorku služeb a spočítejte, kolik jich nastavuje výslovný časový limit na každé vzdálené volání a šíří ID trasy od začátku do konce. Pokud je číslo nízké, řešením je investice do platformy, ne školicí oběžník. Standardní výchozí hodnoty také činí odolnost testovatelnou a auditovatelnou, což regulátoři ve financích a státní správě stále více očekávají, že prokážete.

2. **Skládají se vaše časové limity a rozpočty opakování napříč celým řetězcem volání, nebo hluboký požadavek sám sebe zopakuje do výpadku?** Jediný požadavek často prochází mnoha skoky, a pokud každá vrstva nezávisle opakuje třikrát s vlastním časovým limitem, nejvnitřnější selhání se znásobí a vnější volající čeká daleko za jakoukoli snesitelnou mez. Stanovte celkový časový rozpočet pro uživatelský požadavek a rozdělte jej dolů řetězcem, aby vnitřní služba věděla, jak málo času jí zbývá, a selhala rychle místo opakování do bouře. Přineste graf závislostí a skutečnou trasu, pak sečtěte nejhorší kombinaci časových limitů a opakování a porovnejte ji s tím, co uživatel skutečně počká. Exponenciální odstupňování s jitterem a strop na celkový počet pokusů brání, aby krátké zaškobrtnutí přešlo ve vlastní odepření služby. Hluboké, upovídané synchronní řetězce jsou zde nepřítelem, takže odpověď vás může tlačit k asynchronním tokům nebo k méně skokům.

3. **Kdy jste naposledy vstříkli selhání, která váš návrh údajně přežije, a co se rozbilo, co jste nečekali?** Vzory odolnosti jsou hypotézy, dokud systém záměrně nerozbijete: zabijte instanci, přidejte latenci k závislosti, zahoďte zlomek zpráv, doručte dávku dvakrát. V distribuovaném systému jsou zajímavá selhání částečná a občasná, takže jistič nebo kompenzace ságy, které v kódu vypadají správně, se stále mohou špatně chovat při skutečném časovém limitu, kdy operace možná proběhla. Přineste výsledky skutečného herního dne nebo experimentu se vstřikováním chyb, ne návrhový dokument, a poznamenejte, která upozornění se spustila, jak dlouho trasování trvalo, než lokalizovalo chybu, a zda vznikla bouře opakování. V regulovaných odvětvích je důkaz, že jste selhání otestovali, součástí prokazování provozní odolnosti auditorům. Pokud jste nikdy žádný neprovedli, první experiment patří do testovacího prostředí s úzkým dosahem dopadu a vypínačem.

4. **Dokáže u každého hlavního datového toku vlastnický tým pojmenovat model konzistence, který poskytuje, a odpovídá tato volba tomu, co byznys skutečně potřebuje?** CAP a PACELC vynucují záměrnou volbu na operaci, a přesto ve velké organizaci je výchozím stavem drift: tok, který začal jako eventuálně konzistentní pro počítadlo s nízkými sázkami, se použije znovu pro něco, co nyní schvaluje platby nebo uděluje přístup, a nikdo záruku nepřezkoumá. Konkurující úvahy jsou skutečné, protože silná konzistence stojí dostupnost při rozdělení a latenci i tehdy, když k němu nedojde, zatímco eventuální konzistence kupuje rychlost za cenu zastaralých čtení a řešení konfliktů, pro které musíte navrhnout. Přineste katalog svých hlavních datových toků, každý označený současným modelem (silná, kauzální, čtení vlastních zápisů nebo eventuální) a obchodním důsledkem zastaralého nebo ztraceného čtení, a pak hledejte nesoulady, kde je záruka silnější nebo slabší, než sázky opodstatňují. V podnikových financích a ve státních systémech dávek nebo identit je eventuálně konzistentní čtení za autoritativním rozhodnutím ten druh tiché vady, který se po měsících projeví jako auditní zjištění nebo neoprávněné zamítnutí, takže samotná revize je důkazem, který auditoři budou chtít vidět.

5. **Jak se chovají vaše vícesložkové obchodní transakce v polovině a kdo odpovídá za kompenzace, které je rozplétají?** Nahrazení dvoufázového commitu ságami znamená, že systém prochází viditelnými mezistavy a krok může uspět, zatímco pozdější krok selže a spustí kompenzační akci, která jej zvrátí. U velkého týmu to vyvolává těžké otázky vlastnictví: řetězec autorizace, debet, kredit, zápis do hlavní knihy často prochází několika týmy a kompenzace, kterou jeden tým zapomene implementovat, zanechá peníze nebo záznamy trvale nekonzistentní. Zvažte choreografii, kde služby reagují na události jedna druhé bez centrálního řadiče a tok je těžké vidět, proti orchestraci, kde koordinátor řídí a sleduje kroky za cenu další komponenty k provozování. Přineste stavový diagram své nejdůležitější ságy, seznam kompenzačních akcí a jejich vlastníků a důkaz, že stavy „probíhá“ a „kompenzováno“ jsou ošetřeny v uživatelské zkušenosti i v auditní stopě. V bankovnictví a při správě případů ve veřejném sektoru regulátoři očekávají, že dokážete přesně rekonstruovat, co se stalo transakci, která selhala v polovině, takže nemodelovaný mezistav je mezera v souladu, ne jen chyba.

6. **Přežijí vaši konzumenti zpráv duplicitní a přeuspořádané doručení a dokážete to prokázat, než vás k té otázce donutí zprostředkovatel?** Doručení právě jednou je mýtus, takže vaší skutečnou zárukou je alespoň jednou, a konzument, který předpokládá, že každá zpráva přijde jednou a ve správném pořadí, zpracuje dvakrát v den, kdy zprostředkovatel po přepnutí doručí dávku znovu. Napříč mnoha týmy se riziko násobí, protože jeden neidempotentní konzument na sdíleném streamu může poškodit navazující stav, na němž závisejí jiné týmy, a selhání je neviditelné, dokud přehrání nebo rozdělení nepřeuspořádá události. Kompromisem je inženýrská cena idempotenčních klíčů, logu zpracovaných zpráv a výslovného zacházení s offsety a oddíly proti ceně tichého poškození. Přineste seznam konzumentů na svých kritických streamech, poznamenejte, kteří deduplikují a kteří jen doufají, a přineste výsledek skutečného testu opětovného doručení nebo přehrání místo ujištění, že by to mělo být v pořádku. U meziagenturní výměny státních dat i u podnikových pipeline událostí je schopnost bezpečně přehrát stream po opravě chyby bez vytváření duplicitních případů nebo plateb jak provozní nezbytností, tak něčím, co auditoři budou chtít vidět prokázané.

## Pohled podle sektoru

**Startup.** Se dvěma nebo třemi pohyblivými částmi a bez platformního týmu odolejte budování distribuované mašinerie, kterou nedokážete obsadit. Kupujte odolnost tam, kde sídlí v SDK, které vám už dává váš poskytovatel plateb nebo zpráv, a vzácnou pozornost věnujte dvěma vzorům, které brání nevratné škodě: idempotenčnímu klíči na každém volání, které hýbe penězi nebo mění účet, a časovému limitu s omezeným opakováním, aby vratké spojení nikdy neprovedlo akci dvakrát. Udržujte počet síťových skoků malý, protože každá synchronní závislost, kterou přidáte, je další věc, která může selhat dřív, než máte někoho v pohotovosti, aby si toho všiml.

**Malá firma.** Pravděpodobně nemáte specialistu na distribuované systémy a máte napjatý rozpočet, proto to berte jako otázku koupit, nebo postavit: upřednostněte spravované fronty, spravované databáze a platformy, které za vás řeší opakování, pořadí a deduplikaci, před infrastrukturou, kterou musíte provozovat. Riziko formulujte srozumitelně, s vědomím, které operace by zákazníkovi ublížily, kdyby proběhly dvakrát nebo vrátily zastaralá data, a zapněte funkce idempotence a doručení alespoň jednou, které vaši dodavatelé už nabízejí. Vyhněte se sešívání služeb přes sdílenou databázi pro napodobení transakce, protože to tiše znovu vytváří nejtěžší distribuovaný problém bez nástrojů k jeho zvládnutí.

**Podnik.** Jádrem problému je konzistence napříč mnoha týmy, proto dodávejte idempotenci, časové limity, omezená opakování, jističe a korelované trasování jako sdílené výchozí hodnoty platformy, místo abyste nechali každou skupinu, aby si je vyrobila sama. Standardizujte, jak se pro každý tok deklarují modely konzistence a záruky doručení, pravidelně provádějte vstřikování chyb a herní dny a zajistěte, aby se celkové časové rozpočty skládaly napříč hlubokými řetězci volání, aby jedna služba nemohla zopakováním položit platformu. Řiďte odolnost jako měřenou schopnost s cíli úrovně služeb na symptomech viditelných uživatelům, protože ve vašem měřítku se jediný chybějící časový limit může kaskádou proměnit ve výpadek na titulní stránce.

**Státní správa.** Systémy mezi agenturami znamenají, že nikdo nevlastní celek, proto navrhujte pro hranice, které neovládáte: trvalé fronty s doručením alespoň jednou, deduplikaci podle stabilního ID zprávy a korelační ID, která procházejí přes linie agentur a dávají auditorům stopu od začátku do konce. Pravidla zadávání zakázek a transparentnosti vás tlačí zdokumentovat model konzistence a záruku doručení každé integrace a držet autoritativní rozhodnutí (identita, způsobilost, dávka) na silně konzistentních čteních místo na cachovaných koncových bodech. Zacházejte s důkazem otestovaného selhání a rekonstruovatelnou historií transakcí jako s dodávkami, protože provozní odolnost a odpovědnost vůči veřejnosti jsou smluvní a zákonné povinnosti, ne interní okrasy.

## Příklady

**Startup.** Malý fintech startup má jen dvě pohyblivé části, které spolu komunikují po síti: svou aplikaci a poskytovatele plateb třetí strany. I v této velikosti dává každému požadavku na stržení idempotenční klíč a obaluje volání opakováním s odstupňováním, takže ztracená odpověď na vratkém spojení zákazníkovi nikdy nestrhne dvakrát. Vynechat to v první den vypadá levně, ale první duplicitní stržení, které zasáhne skutečného uživatele, stojí hašení na podpoře, vrácení peněz a šrám na důvěře, který si mladá firma nemůže dovolit.

**Podnik.** Globální platforma pro sdílení jízd zpracovává platby za cesty ságou: autorizace karty, debet jezdci, kredit řidiči, zápis do hlavní knihy, každé je lokální transakcí s kompenzačním stornem. Každý krok nese idempotenční klíč, takže opakování po síťovém časovém limitu nikdy nestrhne dvakrát. Volání služby pro skórování podvodů sedí za jističem; když se služba ve špičce zhorší, jistič se rozepne a cesty přejdou na konzervativní skóre místo blokování každé jízdy. Když zákazník cestu rozporuje, distribuované trasování umožňuje inženýrům sledovat ji napříč tuctem služeb během sekund.

**Státní správa.** Národní služba identity slouží mnoha agenturám k ověřování. Nabízí silně konzistentní čtení pro autoritativní kontroly stavu (dávku nesmíte schválit proti zastaralým údajům o identitě) a eventuálně konzistentní, cachovaný koncový bod pro velkoobjemová, nekritická vyhledávání. Meziagenturní výměna dat běží přes trvalou frontu zpráv s doručením alespoň jednou a konzument každé agentury deduplikuje podle ID zprávy, takže znovu doručený záznam nevytvoří duplicitní případ. Korelační ID procházejí přes hranice agentur a dávají auditorům stopu od začátku do konce, jak se údaje občana pohybovaly mezi odbory.

## Obchodní zdůvodnění: motivace, ROI a TCO

Disciplína distribuovaných systémů se kupuje levně a za její absenci se platí katastrofálně. Cena přijetí je inženýrský čas na zabudování idempotence, časových limitů, opakování, jističů a trasování do sdílených knihoven a výchozích hodnot platformy. To je skromná, převážně jednorázová investice, která pak prospívá každému týmu. Cena *nepřijetí* se měří velkými výpadky: jediný chybějící časový limit, který se kaskádou promění ve výpadek celé platformy, neidempotentní platební cesta, která dvakrát strhne tisícům zákazníků, nebo distribuovaná transakce bez ságy, která zanechá data trvale nekonzistentní. Každé z toho je incident na titulní stránce s přímými náklady na ušlé tržby, nápravu a reputaci a v regulovaných odvětvích i pokuty.

Argument pro vedení stavte na dostupnosti a dosahu dopadu. Vzory odolnosti přímo snižují četnost i délku závažných incidentů, metriky, které už vedení sleduje jako dobu provozu a střední dobu obnovy. Distribuovaná pozorovatelnost je největší jednotlivá páka na MTTR: týmy s korelovaným trasováním řeší incidenty napříč službami za zlomek času. Protože se tyto schopnosti nejlépe dodávají jako sdílené výchozí hodnoty platformy, jsou jejich mezní náklady na tým nízké a jejich přínos pro celou organizaci se skládá. Argument o TCO je prostý: zabudovat odolnost od začátku stojí zlomek ceny dodatečného doplnění po výpadku, který si to vynutí.

## Antivzory a úskalí

- **Žádné časové limity.** Jediná zaseknutá závislost vyčerpá všechna vlákna a položí celý systém.
- **Opakování neidempotentních operací.** Duplicitní vedlejší účinky: dvojí stržení, duplicitní záznamy, zdvojené e-maily.
- **Bouře opakování.** Synchronizovaná opakování bez odstupňování a jitteru, která zesílí malé zaškobrtnutí do výpadku.
- **Předpoklad doručení právě jednou.** Stavění konzumentů, které rozbijí duplicitní zprávy, jež zprostředkovatel nakonec doručí.
- **Distribuované transakce přes sdílenou databázi.** Propojení služeb jednou databází k napodobení ACID, čímž se znovu vytvoří distribuovaný monolit.
- **Ignorování částečného selhání.** Kód, který předpokládá, že vzdálené volání buď zcela uspěje, nebo zcela selže, bez ošetření „vypršel čas, ale možná proběhlo“.
- **Žádná korelační ID.** Ladění incidentu napříč službami grepováním nesouvisejících logů na deseti strojích.
- **Upovídané synchronní řetězce volání.** Hluboké synchronní grafy závislostí, kde jakýkoli pomalý skok zdrží celý požadavek.

## Model zralosti

- **Úroveň 1: Zahájení.** Se vzdálenými voláními se zachází jako s lokálními. Časové limity chybějí nebo jsou naivní, opakování chybějí nebo jsou lehkomyslná a selhání se kaskádují systémem. Neexistuje sdílený pohled na konzistenci ani doručení a ladění incidentu napříč službami znamená dodatečné prohrabávání logů po strojích.
- **Úroveň 2: Rozvoj.** Některé týmy přidávají časové limity, základní opakování a trochu idempotence, ale postupy jsou mezi službami nekonzistentní. Logy jsou centralizované, ale nekorelované, takže trasování požadavku napříč skoky je ruční. Na distribuované transakce se doufá místo jejich modelování a záruky konzistence žijí v hlavách jednotlivých inženýrů.
- **Úroveň 3: Standardizace.** Idempotence, omezená opakování, odstupňování s jitterem, jističe a přepážky jsou standardem v celé organizaci prostřednictvím sdílených knihoven. Ságy s kompenzačními akcemi zvládají transakce přes více služeb, distribuované trasování s korelačními ID je zavedeno a každý hlavní datový tok dokumentuje svůj model konzistence a záruku doručení. Pravidla jsou zapsána a vynucována v celé organizaci místo ponechání každému týmu.
- **Úroveň 4: Řízení.** Odolnost se měří proti základním hodnotám, není jen přítomná. Sledujete míru chyb, percentily latence, saturaci a propustnost na službu a závislost, hlídáte poměry opakování a četnost rozepnutí jističů a nastavujete cíle úrovně služeb na symptomech viditelných uživatelům. Ověřuje se, že se celkové časové rozpočty skládají napříč řetězci volání, střední doba obnovy u incidentů napříč službami je sledovaná metrika a výsledky vstřikování chyb a herních dnů živí čísla, která hradlují každou změnu.
- **Úroveň 5: Orchestrace.** Odolnost je průběžně zlepšovaná výchozí hodnota platformy, integrovaná napříč celou organizací a přizpůsobivá podmínkám. Vstřikování chyb běží rutinně v produkci s úzkým dosahem dopadu, systémy se ze své podstaty zhoršují ladně a volby konzistence a doručení se přehodnocují, jak se mění zátěž a obchodní sázky. Metriky z úrovně 4 pohánějí automatické reakce a soustavný vývoj architektury, takže distribuovaný soubor systémů je s každým incidentem robustnější, místo aby jej jen přežil.

## Náměty k diskusi

1. Které z vašich kritických operací jsou dnes skutečně idempotentní a které tiše nejsou?
2. Dokáže váš tým u každého hlavního datového toku z paměti uvést model konzistence a záruku doručení?
3. Kde by jistič zabránil vašemu poslednímu kaskádovému výpadku?
4. Jak dlouho dnes trvá vysledovat jediný selhávající požadavek napříč všemi službami, jichž se dotýká?
5. Které z vašich „distribuovaných transakcí“ ve skutečnosti spoléhají na štěstí a které jsou pravé ságy s kompenzacemi?
6. Kdyby váš zprostředkovatel zpráv hodinu doručoval každou zprávu dvakrát, co by se rozbilo?

## Hlavní poznatky

- Předpokládejte, že síť je nespolehlivá a selhání částečná; navrhujte každou vzdálenou interakci pro pomalost, ztrátu, duplikaci a přeuspořádání.
- Rozhodujte o konzistenci versus dostupnosti na operaci pomocí CAP/PACELC; dokumentujte model, který každý tok poskytuje.
- Idempotence, časové limity, omezená opakování a odstupňování s jitterem jsou jeden balíček; nikdy nepřijímejte opakování bez ostatních tří.
- Jističe a přepážky zadržují selhání; ságy s kompenzacemi nahrazují nefunkční distribuované transakce.
- Zacházejte s doručením jako s alespoň jednou a zpracování čiňte idempotentním, abyste dosáhli účinků právě jednou.
- Korelované trasování, metriky a logy jsou jediným způsobem, jak distribuované toky pochopit a provozovat.

## Reference a další četba

- Martin Kleppmann, *Designing Data-Intensive Applications*
- Andrew Tanenbaum and Maarten van Steen, *Distributed Systems: Principles and Paradigms*
- Michael Nygard, *Release It!: Design and Deploy Production-Ready Software*
- Sam Newman, *Building Microservices*
- Chris Richardson, *Microservices Patterns* (sagas, transactional messaging)
- Eric Brewer, "CAP Twelve Years Later" and Daniel Abadi on PACELC
- Leslie Lamport, "Time, Clocks, and the Ordering of Events in a Distributed System"
- Cindy Sridharan, *Distributed Systems Observability*
- Nassim Nicholas Taleb's notion of antifragility (as applied by resilience-engineering literature)
