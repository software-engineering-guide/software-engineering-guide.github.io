# 9.6 Chaos engineering a testování odolnosti

## Přehled a motivace

[Chaos engineering](https://en.wikipedia.org/wiki/Chaos_engineering) je disciplinovaná praxe provádění experimentů na systému za účelem vybudovat jistotu, že v produkci obstojí v bouřlivých podmínkách. Název zní lehkomyslně a to je první věc, kterou je třeba se odnaučit. Chaos engineering není náhodné rozbíjení věcí v naději, že se něco naučíte. Je pravým opakem: řízená, hypotézami poháněná metoda vstřikování realistických selhání, abyste objevili slabiny dřív než vaši uživatelé. Už víte, že váš systém selhání potká, protože je potká každý skutečný systém. Otázkou je jen, zda je potkáte v úterý odpoledne s připraveným návratem, nebo ve tři ráno v nejrušnější hodinu bez ponětí, co se děje.

U velkých týmů na tom záleží, protože složitost přerostla schopnost kohokoli o ní uvažovat prohlídkou. Moderní služba je síť desítek či stovek komponent, každá s vlastními časovými limity, opakováními, cachemi a způsoby selhání, a jejich interakce vytvářejí emergentní chování, které žádný architektonický diagram nepředpoví. Můžete zrevidovat kód, nakreslit rámečky, a přesto vás zaskočí, když pomalá závislost spustí bouři opakování, která položí službu o tři skoky dál. Chaos engineering je způsob, jak tyto interakce empiricky prozkoumat, aby vaše odolnost byla něco, co jste ověřili, ne něco, co předpokládáte.

Podnikové a státní prostředí zvyšuje sázky a čím dál častěji i mandát. Finanční regulátoři dnes očekávají, že firmy otestují provozní odolnost proti závažným, ale věrohodným scénářům a doloží, že udrží kritické služby v chodu i přes narušení. Státní orgány provádějí cvičení kontinuity provozu, aby základní veřejné služby přežily výpadky, katastrofy a kyberútoky. V obou světech není „myslíme, že to vydrží“ pro auditora ani občana přijatelná odpověď. Chaos engineering vám dává doklady. Tato kapitola staví na site reliability engineeringu (kapitola 9.1) a na vzorech odolnosti z kapitoly 3.5 a těsně se váže na řízení incidentů (kapitola 9.3) a obnovu po havárii (kapitola 9.5).

## Klíčové zásady

- **Budujte jistotu, nevytvářejte chaos.** Cílem je ověřená odolnost, ne podívaná. Každý experiment odpovídá na konkrétní otázku, jak se systém chová pod zátěží.
- **Nejprve definujte ustálený stav.** Bez jasné a měřitelné definice toho, jak vypadá „zdravý“, problém neodhalíte.
- **Vytvořte hypotézu.** Uveďte, co čekáte, než vstříknete poruchu. Překvapení je zjištěním; jeho absence také.
- **Minimalizujte a ohraničte dosah škody.** Začněte v malém, chraňte skutečné uživatele a rozsah rozšiřujte, jen jak roste jistota.
- **Upřednostňujte produkci, opatrně.** Selhání se pod skutečným provozem, skutečnými daty a skutečným měřítkem chovají jinak. Právo testovat tam si zasloužte.
- **Automatizujte k průběžnému ověřování.** Slabina opravená jednou se může vrátit. Odolnost testovaná průběžně zůstává pravdivá.
- **Selhání je učitel, ne verdikt.** Zjištění zlepšují systém; nikdy nejsou důvodem obviňovat toho, kdo experiment provedl.

## Doporučení

### Než vstříknete jedinou poruchu, zaveďte předpoklady

Chaos engineering je násobičem síly pro zralý systém a přítěží pro nezralý. Než začnete, potřebujete mít tři věci. Zaprvé [observabilitu](https://en.wikipedia.org/wiki/Observability_(software)), tedy metriky, logy a stopy, které vám zvenčí ukážou, co systém dělá, protože experiment, který nelze pozorovat, vás nic nenaučí. Zadruhé cíle úrovně služeb nebo rovnocennou definici zdraví ustáleného stavu (kapitola 9.1), abyste v reálném čase rozlišili úspěšný experiment od škodlivého. Zatřetí rychlou a důvěryhodnou cestu návratu nebo přerušení, abyste ve chvíli, kdy experiment ohrožuje skutečné uživatele, ho zastavili a během vteřin obnovili normální službu. Neumíte-li systém měřit, definovat jeho zdravý stav a vytáhnout ho z okraje propasti, zatím experimenty chaosu nespouštějte. Nejprve tyto schopnosti vybudujte. Zaplatí se bez ohledu na chaos.

### Definujte ustálený stav a vytvořte skutečnou hypotézu

Každý experiment začíná sepsáním, jak vypadá normál v měřitelných pojmech: míra úspěšnosti požadavků nad 99,9 procenta, latence pokladny pod 400 milisekund na 95. percentilu, hloubka fronty pod prahem. To je vaše definice ustáleného stavu a měla by odrážet zdraví viditelné uživateli, ne vnitřní instalatérské práce. Pak srozumitelně uveďte hypotézu: „Přidáme-li službě doporučení 300 milisekund latence, stránka produktu se stále vykreslí v rozpočtu latence, protože doporučení bere jako volitelná a po 200 milisekundách vyprší.“ Nyní máte vyvratitelné tvrzení. Když experiment spustíte, stane se jedna ze dvou dobrých věcí. Buď se systém chová, jak jste předpověděli, a vaše jistota je zasloužená, nebo ne, a našli jste skutečnou slabinu levně, za vlastních podmínek a s přihlížejícími inženýry.

### Vstřikujte realistické poruchy, ne libovolné

Poruchy, které zavádíte, by měly zrcadlit selhání, která váš systém skutečně zažívá. [Vstřikování poruch](https://en.wikipedia.org/wiki/Fault_injection), tedy záměrné zavádění chyb k otestování reakce systému, vám dává nabídku čerpanou ze skutečných produkčních incidentů. Vstřikujte latenci, abyste simulovali pomalou závislost nebo zahlcenou síťovou linku. Vstřikujte chyby, vracením HTTP 500 nebo odmítnutých spojení, abyste simulovali selhávající následnou službu. Vstřikujte vyčerpání zdrojů spotřebováním CPU, paměti, disku nebo popisovačů souborů, abyste viděli, jak se systém pod tlakem zhoršuje. Vstřikujte selhání závislostí tím, že celou databázi, cache, frontu nebo API třetí strany učiníte nedostupnou. V [distribuovaném systému](https://en.wikipedia.org/wiki/Distributed_computing), kde komponenty běží na oddělených strojích a komunikují po nespolehlivé síti, jsou to právě tato selhání, která ovládají skutečné výpadky. V praxi věci rozbíjí latence a částečné selhání, ne čisté pády, proto experimenty zaměřte na neuspořádaný střed.

### Ověřte, že vaše mechanismy odolnosti skutečně fungují

Tady si chaos engineering vydělává na živobytí. Váš systém je plný mechanismů, které vás mají chránit: časové limity, které brání volajícímu čekat věčně, opakování, která zakryjí přechodné výkyvy, [jističe](https://en.wikipedia.org/wiki/Circuit_breaker_design_pattern), které přestanou bušit do selhávající závislosti, a [převzetí](https://en.wikipedia.org/wiki/Failover), které přepne na zálohu, když primár zemře. Tyto vzory z kapitoly 3.5 jsou rozdílem mezi ohraničeným problémem a kaskádovým výpadkem. Potíž je, že se zřídka testují v podmínkách, pro něž existují. Časový limit 30 sekund, když má volající vlastní lhůtu 2 sekundy, nedělá nic. Opakování bez prodlevy změní jednu potýkající se službu v hřmící stádo. Jistič, který nikdy neprošel zkouškou, může být špatně nastaven a nikdy nevypadne, nebo vypadává neustále. Experimenty chaosu jsou způsob, jak potvrdit, že se každý z nich chová podle návrhu, když porucha, před kterou chrání, skutečně přijde. Předpokládejte, že každý netestovaný bezpečnostní mechanismus je rozbitý, dokud experiment neprokáže opak.

### Než budete automatizovat, začněte herními dny

Nezačínejte automatizovanou platformou, která vstřikuje poruchy nepřetržitě. Začněte herním dnem: naplánovaným praktickým cvičením, kde se tým sejde, vybere scénář, vstříkne poruchu v řízeném prostředí a společně sleduje. Ještě před tím stolní cvičení, při němž scénář proberete na tabuli, aniž byste se dotkli systému, odhalí mezery v runbookech, upozorňování a vlastnictví s téměř nulovým rizikem. Herní dny jsou vaší nájezdovou rampou. Budují sval vytváření hypotéz, ohraničování dosahu škody a čtení systému pod zátěží a budují důvěru vedení a sousedních týmů, kterou budete potřebovat, než vám někdo dovolí experimentovat v produkci. Přímo také posilují reakci na incidenty, protože dovednosti jsou tytéž, které inženýři v pohotovosti používají při skutečném incidentu (kapitola 9.3). První herní dny provádějte ve stagingu, pak v produkci v klidných hodinách s malým dosahem škody a pak rozšiřujte.

### Dosah škody ohraničujte záměrně

Nejdůležitější bezpečnostní praxí je omezit možnou škodu každého experimentu. Začněte nejmenším rozsahem, který vás něco naučí: jednou instancí, jedním procentem provozu, jednou nekritickou závislostí, jednou zónou dostupnosti. Podmínky přerušení definujte před začátkem, napojte je na metriky ustáleného stavu a zastavení experimentu udělejte jedinou akcí, kterou může spustit kdokoli z přihlížejících. Raději experimentujte v pracovní době, kdy je tým bdělý a obsazený, ne v noci, kdy se z překvapení stane incident, který nikdo nesleduje. Dosah škody rozšiřujte, až když menší experimenty proběhly čistě a vaše jistota je skutečně vyšší. Disciplína ohraničení je to, co odděluje chaos engineering od výpadku, který jste si způsobili sami.

### Směřujte k průběžnému automatizovanému ověřování odolnosti

Občasné herní dny nacházejí slabiny, ale systémy se mění každý den a oprava z minulého čtvrtletí se může potichu vrátit. Zralým cílovým stavem je průběžné ověřování: kurátorovaná sada experimentů odolnosti, které běží automaticky v pipeline nebo podle plánu, takže regrese v časovém limitu, politice opakování nebo cestě převzetí se zachytí během dnů, ne až při příštím skutečném výpadku. Zde si reputaci vydobyly nástroje jako [Chaos Monkey](https://en.wikipedia.org/wiki/Chaos_Monkey) od Netflixu, který v produkci náhodně ukončuje instance, aby inženýry přinutil stavět služby snášející ztrátu instance. Automatizujte jen experimenty, kterým už z ručních běhů rozumíte a věříte. Průběžný chaos nad nezralým systémem je způsob, jak vyrábět incidenty, ne jistotu.

### Propojte experimenty s obnovou po havárii a učením z incidentů

Chaos engineering nežije osamocen. Větší a vzácnější scénáře, ztráta celého regionu, převzetí databáze, obnova ze zálohy, patří do testování obnovy po havárii (kapitola 9.5) a herní den je často nejlepším prostředkem k jejich procvičení místo toho, aby hnily jako netestované dokumenty. Z druhé strany by každý experiment, který odhalí slabinu, měl krmit stejnou učicí smyčku jako skutečný incident (kapitola 9.3): bezviný zápis, sledovanou opravu a navazující experiment, který potvrdí, že oprava drží. Když se zjištění chaosu, cvičení obnovy po havárii a retrospektivy incidentů slévají do jednoho backlogu práce na odolnosti, získáváte skládající se výnosy místo rozptýlených jednorázových cvičení.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| Testování v produkci | Skutečný provoz, data a měřítko; zjištění jsou pravdivá | Riziko pro uživatele, když ohraničení selže; vyžaduje zralost |
| Testování jen ve stagingu | Bezpečné, malé sázky, snadný začátek | Míjí chování v reálném světě; falešná jistota |
| Ruční herní dny | Buduje dovednosti a důvěru; levné nástroje | Zřídkavé; zjištění se mohou nepozorovaně vrátit |
| Průběžný automatizovaný chaos | Rychle chytá regrese; škáluje | Nejprve potřebuje zralé nástroje a observabilitu |
| Široký dosah škody | Odhalí velké systémové slabiny | Vysoké riziko; chyba se stane incidentem |
| Úzký dosah škody | Bezpečný a ovladatelný | Může minout emergentní selhání napříč službami |

Ústředním napětím je realismus proti bezpečnosti. Zjištění, která nejvíc chcete, pocházejí z produkce, protože jen tam váš systém čelí skutečnému provozu, datům a měřítku, a přitom je produkce právě místem, kde zpackaný experiment poškodí uživatele. Řešením není zvolit jednu stranu. Je to postupné vysloužení si cesty do produkce: prokažte předpoklady, nacvičujte ve stagingu, pak v produkci spouštějte malé, dobře ohraničené experimenty s podmínkami přerušení napojenými na živé metriky a rozsah rozšiřujte, jen jak se hromadí doklady. Druhé opakující se napětí, ruční proti automatizovanému, se časem řeší stejně. Začněte ručně, abyste vybudovali porozumění a důvěru, a pak automatizujte experimenty, na které se spoléháte, aby odolnost jednou ověřená zůstala ověřená.

## Otázky k diskusi s týmem

1. **Jsme skutečně připraveni spouštět experimenty chaosu a jak bychom to poznali?** Je lákavé začít vstřikovat poruchy, protože to zní vytříbeně, ale chaos engineering na nepozorovatelném systému bez jasné definice zdraví a bez rychlého návratu je jen sebepoškozující výpadek. Do diskuse přineste poctivé doklady: vidíte v reálném čase míry úspěšnosti požadavků a latenci, máte dohodnutou definici ustáleného stavu a umíte experiment přerušit a během vteřin se zotavit? U velkého týmu se odpověď často liší podle služby, takže užitečným výstupem je laťka připravenosti, kterou musí služba překonat, než je k experimentům způsobilá. V regulovaném prostředí slouží tato laťka zároveň jako kontrola, kterou můžete ukázat auditorovi. Je-li poctivá odpověď, že připraveni nejste, nejcennější práce na chaosu, kterou můžete v tomto čtvrtletí udělat, je vybudovat observabilitu a schopnosti návratu, které vás připraví.

2. **Jaké je naše pravidlo dosahu škody a kdo má pravomoc experiment zastavit?** Každý experiment chaosu nese jisté riziko pro skutečné uživatele a rozdíl mezi cenným zjištěním a incidentem, který jste způsobili, je, jak těsně jste ho ohraničili. Proberte konkrétní limity: jaký podíl provozu, kolik instancí, která prostředí, v kolik hodin a jaké prahy metrik běh automaticky přeruší. Předem rozhodněte, kdo každý experiment sleduje a kdo drží vypínač na jedinou akci, protože experiment, který nikdo neumí rychle zastavit, není ohraničený. U velké organizace je to toto pravidlo, co dovoluje mnoha týmům experimentovat, aniž by některý z nich omylem položil sdílenou závislost. Odpověď by měla být sepsaná, dohodnutá s týmy, jejichž služby byste mohli zasáhnout, a brána jako podmínka pro spuštění čehokoli v produkci.

3. **O kterých mechanismech odolnosti věříme, že nás chrání, a otestovali jsme je někdy skutečně?** Většina systémů je plná časových limitů, opakování, jističů, cachí a cest převzetí, které se jednou nastavily a nikdy neprošly zkouškou pod selháním, pro něž existují. Sepište mechanismy, na které spoléháte, a u každého se ptejte, kdy se naposledy ověřilo, že funguje pod skutečnou vstříknutou poruchou. Protilehlým hlediskem je čas: ověření každého mechanismu stojí inženýrské úsilí a vždy je tu termín funkce. Proti té námitce přineste protidůkaz, totiž cenu minulého výpadku, který by fungující jistič nebo správný časový limit ohraničily. Odpověď by měla změnit uklidňující seznam předpokládaných ochran v prioritizovaný backlog experimentů počínaje mechanismy, jejichž selhání by bolelo nejvíc.

4. **Co musí platit, než spustíme experiment v produkci místo ve stagingu, a které služby si to právo dnes zasloužily?** Zjištění, která nejvíc chcete, pocházejí z produkce, protože jen tam systém potkává skutečný provoz, data a měřítko, a přitom je produkce také jediné místo, kde zpackaný experiment poškodí skutečné uživatele. U velkého týmu je poctivou realitou, že různé služby jsou na různé úrovni připravenosti, takže plošné pravidlo „žádný chaos v produkci“ plýtvá nejlepším učením a plošné „ano“ zve k sebepoškozujícím výpadkům. Přineste doklady po službách: kvalitu observability, zda je ustálený stav definovaný a hlídatelný upozorněním, jak rychlý je návrat a záznam čistých experimentů ve stagingu, který by ospravedlnil postup. V podnikovém a státním prostředí navažte produkční bránu na zdokumentovanou kontrolu, která jmenuje, kdo postup schvaluje a jaké podmínky přerušení jsou napojené na živé metriky, aby auditor viděl záměrné a doložené rozhodnutí, ne tým improvizující se skutečnými uživateli.

5. **Když experiment chaosu odhalí slabinu, kam zjištění jde a jak zabráníme, aby netknuté hnilo?** Program, který slabiny objevuje, ale nikdy neopraví, je horší než žádný program, protože spaluje úsilí, nahlodává důvěru a učí lidi, že experimenty jsou divadlo. Protilehlý tlak je vždy roadmapa funkcí: oprava odolnosti zřídka působí tak naléhavě jako příští vydání, dokud výpadek, kterému by zabránila, skutečně nepřijde. Do diskuse přineste současný stav backlogu odolnosti: kolik zjištění chaosu je otevřených, jak staré je nejstarší a zda se zjištění z experimentů, cvičení obnovy a retrospektiv incidentů slévají do jedné sdílené fronty, nebo se rozpadají po týmech. Dohodněte se, kdo vlastní každou opravu a kdo spouští navazující experiment, který potvrdí, že drží. U velké nebo regulované organizace jmenujte fórum, které backlog v pevném rytmu přezkoumává a má pravomoc upřednostnit opravu odolnosti před funkcí, protože zjištění, za jehož uzavření nikdo neodpovídá, je riziko, které jste jen zdokumentovali, ne odstranili.

6. **Jsme připraveni některé své experimenty zautomatizovat do průběžného ověřování a které konkrétně?** Občasné herní dny nacházejí slabiny, ale systémy se mění denně a oprava z minulého čtvrtletí se může potichu vrátit, takže zralým cílovým stavem je kurátorovaná sada experimentů, které běží automaticky a regrese chytí během dnů. Nebezpečím je automatizovat příliš brzy: průběžný chaos navrstvený na nezralý systém se slabou observabilitou vyrábí incidenty rychleji než poznání. Přineste seznam experimentů, které jste ručně spustili tolikrát, že jim zcela věříte, kontroly dosahu škody a podmínky přerušení, které by je bez dozoru řídily, a monitorování, které by zachytilo automatizovaný běh, jenž se ve tři ráno, kdy se nikdo nedívá, zvrtne. U velkého podniku nebo veřejného úřadu zvažte přidaný dohled, který nehlídané vstřikování poruch vyvolává: schválení v řízení změn, auditní stopu, kterou musí zanechat každý automatizovaný běh, a jasnou odpovědnost za plánovaný experiment, který se sejde se skutečným incidentem. Automatizujte jen experimenty, kterým už rozumíte, a zbytek nechte ruční, dokud si nezaslouží stejnou důvěru.

## Pohled podle sektoru

**Startup.** Dominují rychlost a přežití, proto na platformu chaosu neutrácejte nic. Proveďte jediný devadesátiminutový herní den ve stagingu proti té závislosti, jejíž selhání by vás skutečně zabilo, obvykle platby, autentizace nebo primární úložiště dat. Selhání vstříkněte hrubým proxy nebo zabitým procesem, sledujte, co se rozbije, opravte chybějící časový limit nebo náhradní chování a jděte dál. Jde o to levně zachytit zjevný sebepoškozující výpadek dřív než zákazník, ne vybudovat disciplínu, kterou neumíte obsadit.

**Malá firma.** Bez specialisty na spolehlivost a s těsným rozpočtem berte testování odolnosti jako občasné záměrné cvičení, ne jako program, který obsazujete. Opřete se o funkce vstřikování selhání, které už poskytovatel cloudu nebo spravované nástroje obsahují, místo nákupu vyhrazené platformy a experimenty zaměřte na hrstku závislostí, jichž by si zákazník všiml. Rámujte to jako pojištění: odpoledne strávené ověřením, že se zálohy obnoví a pokladna se zhorší postupně, je mnohem levnější než výpadek, který dokáže, že ne.

**Podnik.** Problémem je koordinace mnoha týmů nad sdílenými závislostmi ve velkém, proto standardizujte laťku připravenosti, pravidlo dosahu škody a napojení podmínek přerušení, které musí každý tým překonat, než v produkci něco spustí. Zjištění chaosu, cvičení obnovy po havárii a retrospektivy incidentů směřujte do jednoho backlogu odolnosti s jasným vlastnictvím a pomocí čtvrtletních herních dnů a kurátorované sady automatizovaných experimentů naplňujte očekávání provozní odolnosti doklady. Spravujte, kdo smí zasáhnout sdílenou službu, aby experiment jednoho týmu nepoložil infrastrukturu, na které závisejí jiní.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí práci. Mandáty kontinuity provozu stejně často vyžadují pravidelná cvičení, proto je provádějte jako živé herní dny, které přinášejí skutečná zjištění, ne šanon, který nikdo neotevře, a veďte auditní stopu každého experimentu, jeho dosahu škody a výsledku. Nakupujete-li nástroje vstřikování poruch, požadujte, aby vyhovovaly pravidlům bezpečnosti a nakládání s daty, a produkční experimenty na službách pro občany vyhraďte pro těsně ohraničená schválená okna. Doklady, které program chaosu vytváří, jsou přesně to, co dozorový orgán nebo auditor očekává.

## Příklady

**Startup.** Patnáctičlenný startup provozuje webovou aplikaci na hrstce služeb a závisí na platebním API třetí strany. Na platformu chaosu nikdo nemá čas, proto tým uspořádá devadesátiminutový herní den ve stagingu. Vytvoří hypotézu: začne-li platební API vracet chyby, pokladna má ukázat jasnou hlášku o opakování a zařadit objednávku do fronty, ne spadnout. Jednoduchým proxy vstříknou odpovědi 500 a zjistí, že frontend visí donekonečna, protože volání klienta nemá časový limit. Přidají časový limit a přívětivé náhradní chování, experiment zopakují, aby opravu potvrdili, a do sdíleného dokumentu napíšou dvouodstavcovou poznámku. Celkové náklady: jedno odpoledne a jedna velmi skutečná chyba zachycená dřív, než na ni narazil zákazník.

**Podnik.** Globální banka musí regulátorům doložit provozní odolnost proti závažným, ale věrohodným scénářům. Její tým spolehlivosti provozuje program čtvrtletních herních dnů a k tomu sadu automatizovaných experimentů v produkci. Jeden scénář převádí primární transakční databázi na zálohu v okně s nízkým provozem, s přísně ohraničeným dosahem škody a podmínkami přerušení navázanými na míru úspěšnosti transakcí. První běh odhalí, že následná odsouhlasovací služba má politiku opakování bez prodlevy, což vytváří špičku zátěže, která zdrží zotavení daleko za cílovou dobu obnovy v plánu obnovy po havárii (kapitola 9.5). Zjištění jde do stejného backlogu jako retrospektivy incidentů, politika opakování se opraví exponenciální prodlevou a navazující experiment potvrdí, že převzetí se nyní dokončí v cíli. Celé cvičení se stane dokladem pro regulátora.

**Státní správa.** Národní úřad provozující portál dávek pro občany musí udržet kontinuitu provozu i přes narušení. Místo aby plán kontinuity bral jako šanon, který nikdo neotevře, úřad provádí roční cvičení kontinuity jako živý herní den. Tým simuluje ztrátu primárního datového centra a projde převzetí na sekundární lokalitu a zvlášť vstřikuje latenci do závislosti ověřování identity, aby viděl, zda se portál zhorší postupně. Zjistí, že neotestovaná mezera v monitorování nechala pohotovostní tým slepý ke zpomalení služby identity, takže upozornění přišla pozdě. Úřad mezeru v observabilitě uzavře, aktualizuje runbooky a totéž cvičení naplánuje na příští rok, čímž mění požadavek souladu ve skutečnou otestovanou odolnost kritické veřejné služby.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost chaos engineeringu pochází z výpadků, které se nikdy nestanou. Jediný velký výpadek velké služby může stát od desítek tisíc po miliony na ztracených tržbách, regulatorních sankcích, práci na nápravě a reputační škodě, která přetrvá dlouho po obnovení služby. Experimenty chaosu mění tato nepředvídatelná a drahá překvapení v levná naplánovaná zjištění, která opravíte podle vlastního harmonogramu, s přihlížejícími inženýry a připraveným návratem. Najít rozbitý časový limit při řízeném herním dni stojí odpoledne. Najít ho při skutečném incidentu stojí výpadek, poplach celého týmu a důvěru uživatelů. Aritmetika mluví pro herní den s velkým náskokem.

Celkové náklady vlastnictví jsou po zavedení předpokladů skromné, protože chaos engineering znovu využívá investice do observability, upozorňování a návratu, které stejně potřebujete. Poctivými náklady je inženýrský čas na provádění experimentů, nějaké nástroje na vstřikování poruch a ohraničení dosahu škody a kulturní práce na tom, aby se vedení smířilo se záměrným zaváděním selhání. To poslední je skutečnou bariérou a cesta skrz ni je začít ve stagingu, ukázat zjištění navázaná na peníze nebo riziko a nechat několik ohraničených produkčních experimentů budovat důvěru. Abyste přesvědčili vedení, rámujte chaos engineering jako pojištění, které lze měřit: předložte náklady nedávných incidentů, ukažte, které z nich by experiment odolnosti zachytil, a navrhněte program, který začne v malém a rozšiřuje se, jen jak se osvědčí. V regulovaném a veřejném sektoru přidejte hledisko souladu, protože testování provozní odolnosti a cvičení kontinuity se stále častěji očekávají a program chaosu je způsobem, jak toto očekávání naplnit doklady, ne papírováním.

## Antivzory a úskalí

- **Chaos bez observability.** Vstřikovat poruchy do systému, do kterého nevidíte, je hádání s extra kroky; způsobíte škodu a nic se nenaučíte.
- **Žádná definice ustáleného stavu.** Bez dohodnuté míry zdraví nepoznáte, zda experiment odhalil problém, nebo ho způsobil.
- **Žádná hypotéza.** Náhodné rozbíjení věcí není chaos engineering; je to vandalismus s honosným názvem a bez zjištění.
- **Neohraničený dosah škody.** Přeskočit malé bezpečné experimenty a jít rovnou k selhání v celé produkci mění test v sebepoškozující výpadek.
- **Žádná cesta přerušení.** Experiment, který nelze okamžitě zastavit, není experiment; je to incident čekající na spoušť.
- **Příliš brzká automatizace.** Průběžný chaos nad nezralým systémem vyrábí incidenty rychleji než poznání.
- **Zjištění, která nikam nevedou.** Objevit slabinu a nikdy ji neopravit promarní cvičení a nahlodá důvěru v celý program.
- **Obviňování po nepovedeném experimentu.** Potrestat inženýra, jehož experiment odhalil skutečnou vadu, zaručí, že další už nikdo nespustí.

## Model zralosti

- **Úroveň 1, Zahájení:** Odolnost se předpokládá, netestuje. Selhání se objevují v produkci při skutečných incidentech. Neexistují herní dny ani vstřikování poruch a často ani jasná definice toho, jak vypadá zdravý stav. Tým se o svých slabinách učí tvrdou cestou, výpadek za výpadkem.
- **Úroveň 2, Rozvoj:** Tým pořádá občasné herní dny, obvykle ve stagingu, s definovaným scénářem a hypotézou. Pro několik klíčových služeb je definovaný ustálený stav a existuje základní observabilita. Zjištění se zachycují a některá opravují, ale praxe je napříč týmy nekonzistentní a závisí na jednotlivých šampionech, ne na zavedené metodě.
- **Úroveň 3, Standardizace:** Experimenty chaosu jsou zdokumentovaná celoorganizační praxe s vynucovanými pravidly dosahu škody, podmínkami přerušení a kritérii připravenosti, které musí služba překonat, než experimentuje v produkci. Experimenty běží v produkci za řízených podmínek, zjištění se slévají do sdíleného backlogu odolnosti spolu s retrospektivami incidentů a cvičeními obnovy a mechanismy odolnosti se ověřují, ne předpokládají. Každý tým se řídí toutéž příručkou.
- **Úroveň 4, Řízení:** Program se měří a řídí daty proti základním hodnotám. Sledujete pokrytí odolnosti (které kritické služby a mechanismy, jako časové limity, opakování, jističe a převzetí, byly ověřeny pod skutečnou vstříknutou poruchou a jak nedávno), míru, s jakou experimenty odhalují zjištění, střední dobu uzavření zjištění a jak často se dříve ověřený mechanismus zhorší. Tyto metriky se v pevném rytmu přezkoumávají, postup do produkce je podmíněn doklady, ne názorem, a experimenty se řadí podle naměřeného rizika dosud neověřených mechanismů.
- **Úroveň 5, Orchestrace:** Kurátorovaná sada experimentů běží průběžně a automaticky, chytá regrese během dnů a program se přizpůsobuje, jak se mění systém a obraz rizik. Chaos engineering je integrovaný napříč organizací s dodávacími pipelines, učením z incidentů a testováním obnovy po havárii, takže nové služby ověřování odolnosti dědí ve výchozím nastavení. Odolnost je průběžně ověřovaná vlastnost systému a vedení program bere jako standardní řízení rizik, které se zpřesňuje podle dokladů, ne jako zvláštní iniciativu.

## Náměty k diskusi

1. Jak rozhodujete, která služba ve vaší organizaci si jako první zaslouží právo spouštět experimenty chaosu v produkci, a co musí platit, než k tomu dojde?
2. Když experiment chaosu odhalí vážnou slabinu, kdo vlastní opravu a jak zabráníte, aby zjištění netknuté leželo v backlogu?
3. Kde ve vašem kontextu vede hranice mezi experimentem chaosu, cvičením obnovy po havárii a herním dnem a záleží vůbec na tom rozlišení pro jejich plánování?
4. Jak byste přesvědčili skeptického vedoucího, že záměrné vstřikování selhání do produkce je bezpečnější než současný stav čekání na skutečné výpadky?
5. Jaký je nejmenší a nejcennější první experiment, který by váš tým mohl příští měsíc spustit, a co by vám v tom bránilo?
6. Jak by se mělo testování odolnosti lišit mezi veřejnou službou pro občany s mandátem kontinuity a interním podnikovým nástrojem s malou uživatelskou základnou?

## Hlavní poznatky

- Chaos engineering je disciplinované, hypotézami poháněné experimentování k vybudování jistoty v odolnost, ne náhodné rozbíjení.
- Než vstříknete jedinou poruchu, zaveďte observabilitu, definici ustáleného stavu a rychlý návrat.
- Vstřikujte realistické poruchy (latenci, chyby, vyčerpání zdrojů, selhání závislostí) a ověřujte jimi, že časové limity, opakování, jističe a převzetí skutečně fungují.
- Začněte stolními cvičeními a herními dny, záměrně ohraničujte dosah škody a cestu do produkce a k automatizaci si vysloužte.
- Experimenty propojte s testováním obnovy po havárii (kapitola 9.5) a učením z incidentů (kapitola 9.3), aby se zjištění skládala do jediného backlogu odolnosti.
- Ke zjištěním přistupujte bez obviňování a opravte je; experiment, jehož poučení zůstane neřešené, je horší než žádný.

## Reference a další četba

- Casey Rosenthal, Nora Jones, *Chaos Engineering: System Resiliency in Practice*
- Russ Miles, *Learning Chaos Engineering: Discovering and Overcoming System Weaknesses Through Experimentation*
- Mikolaj Pawlikowski, *Chaos Engineering: Crash Test Your Applications*
- Ali Basiri et al., *Chaos Engineering* (IEEE Software, 2016)
- Betsy Beyer, Chris Jones, Jennifer Petoff, Niall Richard Murphy, *Site Reliability Engineering: How Google Runs Production Systems*
- Michael T. Nygard, *Release It! Design and Deploy Production-Ready Software*
- Principles of Chaos Engineering, principlesofchaos.org
