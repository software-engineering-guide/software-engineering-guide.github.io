# 3.15 Ukládání do mezipaměti a doručování obsahu

## Přehled a motivace

[Mezipaměť (cache)](https://en.wikipedia.org/wiki/Cache_(computing)) je kopie dat uchovávaná někde rychleji dostupném nebo bližším než originál, takže na požadavek odpovíte, aniž znovu uděláte celou drahou práci. Téměř každý systém, který působí rychle, je rychlý díky mezipaměti. Databázový dotaz, který by trval 40 milisekund, se vrátí pod jednu, když jeho výsledek už leží v paměti. Obrázek, který by putoval přes oceán, se vydá ze stroje ve stejném městě. Ukládání do mezipaměti je výkonnostní technika s největší pákou, jakou máte, a zároveň ta, která vám nejpravděpodobněji nadělí jemnou, k šílenství dohánějící chybu.

Tato kapitola jde do hloubky strategie mezipaměti. Kapitola 3.4 (datová architektura a úložiště) zavádí mezipaměti a sítě pro doručování obsahu jako jednu z mnoha starostí úložiště a kapitola 3.13 (sítě a konektivita) pokrývá síťovou cestu, po níž jedou. Zde dostáváte rozhodnutí: kde mezipaměť umístit, jak ji klíčovat, kdy ji zneplatnit, jak ji chránit pod zátěží a jak uvažovat o zastaralosti, kterou vyměňujete za rychlost. Mezipaměť se dotýká výkonnostního inženýrství (kapitola 2.16), škálovatelnosti a odolnosti (kapitola 3.5), reality částečných selhání v distribuovaných systémech (kapitola 3.3) a, protože otrávená mezipaměť může vydávat útok tisícům uživatelů, i aplikační bezpečnosti (kapitola 4.2).

Motivace se soustřeďuje do tří pák. Mezipaměť snižuje latenci, takže uživatelé čekají méně. Snižuje zátěž, takže zdrojový server obslouží víc provozu na stejném hardwaru. A snižuje náklady, protože požadavek vyřízený na okraji se nikdy nedotkne vaší databáze, výpočtu ani účtu za odchozí provoz. Pro velké týmy je sdílená strategie mezipaměti rozdílem mezi platformou, která škáluje předvídatelně, a takovou, kde každá služba vymýšlí zneplatňování znovu a plete se. V podnikových a státních systémech, kde provoz vyskakuje v termínech podání a dnech spuštění, je dobře navržená mezipaměť často tím, co stojí mezi fungujícím portálem a veřejným selháním.

## Klíčové zásady

- Ukládejte do mezipaměti, abyste snížili latenci, zátěž a náklady, a vězte, co z toho kupujete.
- Mezipaměti umisťujte na správnou vrstvu hierarchie, co nejblíž tomu, kde nejvíc pomohou.
- Se zneplatňováním zacházejte jako s těžkou částí; klíče a životnosti navrhněte dřív, než začnete ukládat.
- Mezipaměť chraňte pod zátěží slučováním požadavků, jitterem a obranou proti náporu.
- Vzor zápisu volte záměrně: konzistence a rychlost táhnou proti sobě.
- Měřte míru zásahů, zastaralost a zátěž zdroje; neměřená mezipaměť je závazek.
- S uloženým obsahem zacházejte jako s plochou útoku; otrávená mezipaměť obslouží každého.

## Doporučení

### Porozumějte hierarchii mezipamětí

Mezipaměť není jedna věc na jednom místě. Je to hierarchie kopií, každá blíž uživateli než předchozí, a navrhujete napříč celou. Nejblíž uživateli je klientská mezipaměť: HTTP mezipaměť prohlížeče, místní úložiště mobilní aplikace, mezipaměť v paměti procesu. Následuje [síť pro doručování obsahu](https://en.wikipedia.org/wiki/Content_delivery_network) (CDN), flotila serverů rozptýlených po světě, které drží kopie vašeho obsahu na okraji sítě blízko uživatelů. Za ní sedí reverzní proxy nebo mezipaměť brány, sdílená mezipaměť před vašimi servery. Pak aplikační mezipaměť: rychlé úložiště typu klíč a hodnota, například datová mřížka v paměti držící spočítané výsledky, relace a vykreslené fragmenty. Nakonec vlastní mezipaměť dotazů a bufferů databáze, která drží horké stránky v paměti, takže se disku dotýká méně.

Každá vrstva plní zvláštní úlohu: klientská mezipaměť požadavek úplně odstraní, CDN pohlcuje globální čtecí provoz, reverzní proxy chrání zdrojový server před opakovanou identickou prací, aplikační mezipaměť šetří přepočty a databázová drží úložiště svižné. Požadavek, který mine všechny vrstvy a dorazí až k databázi, je nejpomalejší a nejdražší cesta, takže smyslem hierarchie je odpovědět tak vysoko a daleko od zdroje, jak bezpečně můžete. Navrhujte ji jako systém, protože uložený fragment na aplikační vrstvě a zastaralá kopie v CDN nad ním se mohou rozcházet způsobem, který uživatele mate.

### Se zneplatňováním zacházejte jako s těžkým problémem

Existuje starý vtip, že dva nejtěžší problémy informatiky jsou pojmenovávání věcí, [zneplatňování mezipaměti](https://en.wikipedia.org/wiki/Cache_invalidation) a chyby o jedničku. Vtip přetrvává, protože zneplatňování je skutečně těžké: mezipaměť je kopie a v okamžiku změny originálu je každá kopie potenciální lež. Máte tři široké strategie. Vypršení podle času s dobou života (TTL), tedy po jakou dobu je záznam platný, než se považuje za zastaralý, je nejjednodušší: přijmete omezenou zastaralost a necháte záznamy stárnout. Výslovné zneplatnění vyčistí nebo aktualizuje záznamy, když se podkladová data změní, což je přesné, ale vyžaduje znát každé místo, kde kopie žije. Zneplatnění řízené událostmi přihlásí mezipaměti k odběru událostí o změnách, aby se samy obnovily, což lépe škáluje napříč mnoha mezipaměťmi, ale přidává závislost na zasílání zpráv.

Většina skutečných systémů je kombinuje: krátká TTL pro data, která se často mění a snesou sekundy zastaralosti, delší TTL plus výslovné vyčištění pro data, která se mění zřídka, ale po změně musí být správná, a verzované klíče pro obsah, který je po zveřejnění neměnný. Trik s verzovanými klíči stojí za osvojení: místo zneplatnění změníte klíč. Stylesheet vydávaný jako `app.v187.css` se nikdy nemusí čistit, protože nová verze je nový klíč a starý se prostě přestane žádat. Kdykoli můžete proměnit problém zneplatnění v problém pojmenování, udělejte to.

### Klíče mezipaměti a TTL navrhujte záměrně

Mezipaměť je jen tak dobrá jako její klíč. [Klíč mezipaměti](https://en.wikipedia.org/wiki/Cache_(computing)) je identifikátor, pod nímž se hodnota ukládá a vyhledává, a jeho chybný návrh vede ke dvěma opačným selháním. Je-li příliš hrubý, vydáváte data jednoho uživatele druhému: personalizovaná stránka uložená pod URL, která ignoruje identitu uživatele, je únik dat. Je-li příliš jemný, míra zásahů se zhroutí, protože žádné dva požadavky klíč nesdílejí. Záměrně rozhodněte, co do klíče patří: identita zdroje plus cokoli, co odpověď legitimně mění (jazyk, měna, třída zařízení), a nic, co ne. Klíče normalizujte, aby drobné rozdíly jako pořadí parametrů dotazu mezipaměť netříštily.

TTL si zaslouží stejnou úvahu. TTL je slib o maximální zastaralosti, kterou budete vydávat, proto ho stanovte podle skutečné tolerance dat, ne podle kulatého čísla, které kdosi odhadl: burzovní ticker snese sekundy, katalog produktů minuty, zveřejněný předpis hodiny, nebo verzovaný klíč a žádné vypršení. Přidejte malý náhodný rozptyl, zvaný jitter, aby dávka záznamů zapsaných společně nevypršela v tomtéž okamžiku a neuspořádala nápor na zdroj. Tyto volby zapište, protože TTL bez zdůvodnění je číslo, které se další inženýr bude bát změnit.

### Braňte se náporům a slučujte požadavky

Když vyprší oblíbený záznam, každý požadavek, který ho chtěl, najednou mine a společně se vrhne na zdroj. To je [nápor na mezipaměť](https://en.wikipedia.org/wiki/Cache_stampede) (cache stampede), zvaný též hřímající stádo, a může porazit právě tu databázi, kterou mezipaměť chránila. Obrany postavte jednou a všude je znovu použijte. Slučování požadavků (single-flight) nechá jen první požadavek na chybějící klíč hodnotu přepočítat, zatímco ostatní čekají na jeho výsledek, takže tisíc současných minutí způsobí jedno volání zdroje. Pravděpodobnostní časný přepočet obnoví horký záznam náhodně krátce před vypršením, takže jeden požadavek na pozadí ho obnoví dřív, než dav uvidí minutí. Politika stale-while-revalidate vydá hned mírně zastaralou kopii a obnoví ji asynchronně, takže uživatelé na minutí vůbec nečekají.

Tyto vzory záleží nejvíc právě tehdy, kdy mezipaměť potřebujete nejvíc, pod špičkovou zátěží, proto je ověřujte ve skutečném měřítku: obrana fungující s deseti uživateli může při deseti tisících stále selhat. Spárujte je se vzory odolnosti z kapitoly 3.5, zejména s časovými limity a jističi, aby mezipaměť, když je zdroj skutečně pomalý, ho chránila, místo aby na něj ještě přikládala. Cílem je mezipaměť, která se nejlépe chová pod tlakem, ne taková, která špičku zesílí ve výpadek.

### Vzor zápisu volte záměrně

To, jak řešíte zápisy, rozhoduje, jak čerstvá mezipaměť zůstává a kolik riskujete při selhání. Existují čtyři běžné vzory. Při [cache-aside](https://en.wikipedia.org/wiki/Cache_(computing)) (líném načítání) aplikace zkontroluje mezipaměť, při minutí přečte zdroj, naplní mezipaměť a vrátí hodnotu; zápisy jdou do zdroje a záznam zneplatní. Je to výchozí volba z dobrého důvodu: jednoduchá a mezipaměť drží jen to, co se žádá. Při write-through jde každý zápis do mezipaměti i zdroje současně, takže je mezipaměť vždy aktuální, za cenu latence zápisu a ukládání dat, která se možná nikdy nepřečtou. Při write-back (write-behind) zápisy nejdřív zasáhnou mezipaměť a do zdroje se propíší asynchronně, což zápisy zrychlí, ale riskuje ztrátu, pokud mezipaměť zanikne před propsáním. Při write-around jdou zápisy rovnou do zdroje a mezipaměť obcházejí, čímž se vyhnou zaplavování mezipaměti daty s častými zápisy a vzácným čtením, za cenu zaručeného minutí při prvním čtení.

Vybírejte podle zátěže, ne jednou pro celý systém. Katalog s převahou čtení se hodí pro cache-aside nebo write-through. Proud logů či metrik s převahou zápisů se hodí pro write-around, aby mezipaměť nezaplavovala data, která nikdo znovu nečte. Write-back se hodí pro vysokou propustnost zápisů, kde je malé, pochopené riziko ztráty přijatelné a trvanlivost je zajištěna jinde. Vzor u každé mezipaměti uveďte výslovně, protože čtenář, který předpokládá cache-aside, zatímco kód dělá write-back, špatně odhadne čerstvost i chování při selhání.

### Politiku vyřazování slaďte se vzorem přístupu

Mezipaměť má pevnou velikost, takže když se zaplní, něco musí pryč. Politika vyřazování rozhoduje co. [Nejdéle nepoužitý](https://en.wikipedia.org/wiki/Cache_replacement_policies) (LRU) vyřadí záznam nejdéle nedotčený v sázce, že nedávné použití předpovídá budoucí, a je to rozumná výchozí volba. Nejméně často používaný (LFU) vyřadí záznam s nejméně zásahy, což se hodí pro stabilní horké sady, kde je pár položek trvale oblíbených, ale může lpět na záznamech, které byly horké jednou, a nikdy se nepřizpůsobí. Varianty jako segmentované LRU a adaptivní politiky mísí nedávnost a četnost; fronta (first-in-first-out) a prosté vypršení podle času jsou levnější, ale hrubší.

Politiku slaďte s tím, jak se k datům přistupuje: LFU nebo politiku vědomou četnosti pro malou horkou sadu, která se zřídka mění, LRU tam, kde se popularita v čase posouvá, jako u zpráv či trendového obsahu. Ať zvolíte cokoli, mezipaměť dimenzujte tak, aby se do ní horká sada vešla, protože mezipaměť příliš malá na pracovní sadu se zmítá a vyřazuje záznamy těsně předtím, než jsou znovu potřeba. Míru vyřazování sledujte jako prvotřídní metriku, protože náhlý nárůst obvykle znamená, že mezipaměť je poddimenzovaná nebo ji tříští exploze klíčů.

### Používejte sémantiku HTTP mezipaměti správně

Web má v [HTTP](https://en.wikipedia.org/wiki/HTTP) zabudovaný zralý, standardizovaný model mezipaměti a jeho dobré použití vám dá klientskou mezipaměť i CDN zadarmo. Ovládací plochou je hlavička `Cache-Control`: `max-age` stanoví dobu čerstvosti, `public` a `private` říkají, zda smějí odpověď ukládat sdílené mezipaměti, `no-store` ukládání zakazuje a `stale-while-revalidate` dovoluje vydat zastaralou kopii během obnovy. Validace umožňuje mezipaměti levně ověřit čerstvost bez opětovného stažení těla. [ETag](https://en.wikipedia.org/wiki/HTTP_ETag) (entitní značka) je neprůhledný identifikátor verze, který server připojí k odpovědi; klient ho pošle zpět v hlavičce `If-None-Match` a server odpoví `304 Not Modified` bez těla, pokud se nic nezměnilo. `Last-Modified` s `If-Modified-Since` dělá totéž pomocí časových značek.

Praktickou disciplínou je být výslovný. `Cache-Control` nastavujte u každé odpovědi, místo abyste mezipaměti nechali hádat heuristikami. Soukromé odpovědi po uživatelích označujte `private` nebo `no-store`, aby je sdílená proxy nikdy neuložila, což je běžná a nebezpečná chyba. U statických aktiv používejte verzovaná URL s dlouhým max-age a direktivou `immutable` a u obsahu, který se mění nepředvídatelně, validaci přes ETag. Správné hlavičky promění celou vrstvu klientů a CDN ve správnou, na standardech založenou mezipaměť, kterou jste nemuseli stavět.

### Přesuňte práci na okraj pomocí CDN a edge computingu

CDN začala jako způsob ukládat statické soubory blízko uživatelů a stále to dělá skvěle: obrázky, skripty, video a stahované soubory vydávané z okrajového místa milisekundy daleko místo vzdáleného zdroje. Moderní CDN jdou dál. Ukládají dynamický a personalizovaný obsah s jemnými klíči, ukončují TLS na okraji, pohlcují špičky provozu a distribuované útoky odepřením služby a stále častěji spouštějí váš kód. [Edge computing](https://en.wikipedia.org/wiki/Edge_computing) provádí logiku přímo na okrajových místech, takže můžete personalizovat odpověď, ověřit oprávnění nebo sestavit fragment stránky bez okružní cesty do centrálního regionu.

Opřete se o to u čtení, která dominují většině systémů. Statická aktiva dejte za CDN s dlouho žijícími verzovanými URL, odpovědi API ukládejte na okraji, kde to čerstvost dovolí (s pečlivými klíči, aby personalizace neunikla), a výpočet na okraji použijte pro latenčně citlivou, lehkou logiku blízko uživatelů. Daní je dosah versus kontrola: okraj je rychlý a blízký, ale daleko od vašich dat a hůř se ladí, proto vše, co vyžaduje silnou konzistenci nebo čerstvý autoritativní stav, ponechte ve zdroji a okraj nechte obsluhovat obrovský, uložitelný čtecí provoz.

### S mezipamětí zacházejte jako s plochou útoku

Mezipaměť vydává tutéž uloženou odpověď mnoha uživatelům, což z ní dělá cíl. [Otrava mezipaměti](https://en.wikipedia.org/wiki/Cache_poisoning) (cache poisoning) je útok, při němž je požadavek sestaven tak, aby mezipaměť uložila škodlivou nebo útočníkem ovládanou odpověď a pak ji vydávala všem dalším. Obvykle zneužívá neklíčovaný vstup: hlavičku, kterou aplikace odráží do odpovědi, ale mezipaměť ji při sestavování klíče ignoruje. Příbuzný útok web cache deception přiměje mezipaměť uložit soukromou odpověď oběti pod veřejnou URL. Obojí jsou selhání klíčování a důvěry ve vstupy, šířeji pokrytá v kapitole 4.2.

Braňte se záměrně. Do klíče mezipaměti zahrňte každý vstup, který může odpověď změnit, a odmítejte odrážet neklíčované hlavičky do uložených těl. Nikdy nenechte sdílenou mezipaměť ukládat ověřené odpovědi po uživatelích pod sdíleným klíčem. Před uložením normalizujte a ověřujte cesty a parametry požadavků. Správně nastavte `Vary`, aby mezipaměti dělily odpovědi podle hlaviček, na kterých skutečně záleží, například kódování obsahu nebo jazyka. Protože jediný otrávený záznam poškodí každého navazujícího uživatele, s konfigurací mezipaměti zacházejte jako s bezpečnostně citlivým kódem a tak ji i revidujte.

### Zviditelněte chování mezipaměti

Nemůžete řídit mezipaměť, kterou nevidíte. Hlavní metrikou je míra zásahů: podíl požadavků vyřízených z mezipaměti, ne ze zdroje. Míra zásahů, která tiše klesne z 95 na 70 procent, může zátěž zdroje znásobit a předcházet výpadku a zachytíte to včas jen tehdy, když ji sledujete. Instrumentujte každou vrstvu zvlášť, protože zdravá míra zásahů v CDN může skrývat hroutící se míru zásahů aplikační mezipaměti pod ní. To je tvář praktik pozorovatelnosti z kapitoly 9.2 specifická pro mezipaměti.

Sledujte víc než zásahy: míru vyřazování a tlak na paměť pro odhalení poddimenzování, latenci na každé vrstvě pro potvrzení, že mezipaměť je skutečně rychlejší, četnost požadavků na zdroj pro to, kolik zátěže mezipaměť pohlcuje, a zastaralost (jak staré jsou vydávané záznamy) pro potvrzení, že plníte své sliby čerstvosti. Upozorňujte na poměry předpovídající potíže, zejména klesající míru zásahů nebo rostoucí míru vyřazování, abyste se o degradující mezipaměti dozvěděli z dashboardu, ne od uživatelů. Pozorovaná mezipaměť je aktivum, které lze ladit; nepozorovaná je skrytá závislost čekající, až vás překvapí.

## Kompromisy: výhody a nevýhody

Mezipaměť kupuje rychlost a škálování za měnu čerstvosti a složitosti. Každá mezipaměť je sázka, že pro tato konkrétní data je zastaralé, ale rychlé lepší než čerstvé, ale pomalé, a uměním je uzavřít tu sázku vědomě, ne ve výchozím stavu. Tabulka níže shrnuje hlavní volby.

| Volba | Výhody | Nevýhody |
|---|---|---|
| Cache-aside | Jednoduché; ukládá jen čtené | První čtení vždy mine; riziko krátké zastaralosti po zápisech |
| Write-through | Mezipaměť po zápisu vždy aktuální | Pomalejší zápisy; ukládá data, která se možná nepřečtou |
| Write-back | Velmi rychlé zápisy; pohlcuje nárazy | Riziko ztráty dat, selže-li mezipaměť před propsáním |
| Write-around | Nezaplavuje mezipaměť daty s častými zápisy | Zaručené minutí při prvním čtení |
| Krátké TTL | Omezená, malá zastaralost | Nižší míra zásahů; větší zátěž zdroje |
| Dlouhé TTL / verzované klíče | Vysoká míra zásahů; nízká zátěž zdroje | Zastaralost bez zneplatnění; vyžaduje disciplinované klíče |
| CDN a okraj | Globálně nízká latence; pohlcuje špičky | Daleko od dat; těžší ladění a zneplatňování |
| Vyřazování LRU | Přizpůsobí se posunům popularity | Při zátěži s průchody může vyřadit stabilní horkou sadu |
| Vyřazování LFU | Chrání stabilní horkou sadu | Pomalé přizpůsobení; lpí na dříve horkých záznamech |

Vracejícím se napětím je konzistence versus výkon. Mezipaměť s dlouhým TTL a vysokou mírou zásahů je rychlá a levná a může vydávat zastaralá data; mezipaměť s krátkým TTL a agresivním zneplatňováním je čerstvá a správná a zdroj zatěžuje víc. Neexistuje univerzální správná odpověď, jen správná odpověď pro jednotlivý kus dat, daná jeho skutečnou tolerancí zastaralosti. Druhým napětím je jednoduchost versus dosah: aplikační mezipaměť je blízko dat a snadno se o ní uvažuje, kdežto okraj je daleký, rychlý a hůř se zneplatňuje. Obojí vyřešíte tak, že data klasifikujete podle potřeby čerstvosti a objemu čtení a každou třídu pak záměrně umístíte a nakonfigurujete.

## Otázky k diskusi s týmem

1. **Jaká je skutečná tolerance zastaralosti u každého druhu ukládaných dat a stanovili jsme TTL a zneplatňování podle ní, ne ze zvyku?** Většina týmů ukládá s TTL, které kdosi jednou zvolil a nikdy se k němu nevrátil, takže některá data se vydávají zastaraleji, než byznys unese, a jiná vyprchávají tak agresivně, že mezipaměť sotva pomáhá. Přineste deset nejčastěji ukládaných zdrojů a u každého se zeptejte lidí, kteří data vlastní, jak zastaralá smějí bezpečně být: sekundy, minuty, hodiny, nebo nikdy, jakmile jsou zveřejněná. Obvykle zjistíte, že odpovědi se velmi liší a že vaše současná TTL jim neodpovídají. Chcete krátkou klasifikaci čerstvosti, v níž je každá třída namapována na postup (krátké TTL, dlouhé TTL plus vyčištění, nebo verzované neměnné klíče), aby rozhodnutí o mezipaměti plynula z významu dat, ne z dohadů.

2. **Kdyby náš nejoblíbenější záznam vypršel právě teď pod špičkovým provozem, co by se stalo se zdrojem?** Tato otázka odhalí, zda máte skutečnou ochranu proti náporu, nebo jen naději. Mnoho systémů běží v pořádku, dokud horký klíč nevyprší během špičky a každý požadavek se najednou nevrhne na databázi, čímž mezipaměť ze štítu udělá spoušť. Konkrétně projděte cestu u nejvytíženějšího koncového bodu: existuje slučování požadavků, aby ke zdroji dorazilo jen jedno minutí, je tu jitter, aby záznamy nevypršely v jednom rytmu, a je tu politika stale-while-revalidate, aby uživatelé na doplnění nečekali? Přineste důkazy ze zátěžových testů, ne intuici, protože obrana, která drží při deseti uživatelích, se může zhroutit při deseti tisících. Pokud neumíte s jistotou odpovědět, vaše příští investice do odolnosti vás právě našla.

3. **Jsme si jisti, že žádná sdílená mezipaměť nikdy neuloží soukromá data jednoho uživatele pod klíčem, který trefí jiný?** To je chyba mezipaměti, která se stane bezpečnostním incidentem a titulkem. Stane se, když je personalizovaná nebo ověřená odpověď uložena pod klíčem bez identity uživatele, nebo když chybí hlavička `Cache-Control` určená k zachování soukromí, takže ji sdílená proxy nebo CDN uloží a vydá dalšímu. Zkontrolujte, které odpovědi se dají ukládat na sdílených vrstvách, potvrďte, že každá odpověď po uživatelích je označena `private` nebo `no-store`, a že každý klíč zahrnuje každý vstup, který odpověď mění. Berte to jako bezpečnostní revizi, protože plochou dopadu je každý navazující uživatel, a propojte to s praktikami z kapitoly 4.2.

4. **Jaký vzor zápisu skutečně používá každá naše mezipaměť a zvolil ho někdo záměrně?** Cache-aside, write-through, write-back a write-around dávají opačné sliby o čerstvosti a o tom, co ztratíte, když mezipaměť selže, a přesto je ve většině kódových bází vzor takový, jaký zrovna opsal první autor. U velkého týmu to záleží, protože jedna služba předpokládající čerstvost cache-aside, zatímco druhá potichu běží s write-back, může produkovat data, která vypadají poškozeně, ale jsou jen zastaralá, a inženýr v pohotovosti ztratí hodiny honbou za duchem. Přineste soupis po mezipamětech: vzor zápisu, čerstvost, kterou zaručuje, a co se stane s nepropsanými zápisy, když proces zanikne. Tam, kde nějaká mezipaměť používá write-back, přineste příběh trvanlivosti, který ji jistí. V podnikových a státních systémech pracujících s finančními daty nebo záznamy je mezipaměť write-back bez záruky auditní nález čekající na příležitost, takže diskuse by měla skončit tím, že vzor každé mezipaměti je pojmenován, zdůvodněn a zapsán.

5. **Když nasadíme nebo změníme data, zneplatní se správně každá příslušná vrstva mezipaměti, nebo spoléháme, že si někdo vzpomene vyčistit?** Zneplatňování je těžká část a způsob selhání je tichý: opravená hodnota, která zůstává hodiny špatná, protože jedna vrstva hierarchie, CDN, reverzní proxy nebo aplikační mezipaměť, se zprávu nikdy nedozvěděla. Velká organizace toto riziko násobí, protože jediná logická změna se může muset rozšířit mnoha mezipaměťmi v mnoha regionech vlastněnými různými týmy. Přineste konkrétní dohledání jedné nedávné změny dat a sledujte ji každou vrstvou a u každé se ptejte: co zde spustilo zneplatnění a jak dlouho to trvalo? Upřednostňujte návrhy, které mění zneplatňování v pojmenovávání (verzované klíče) nebo v události (změna publikuje vyčištění), před ručními runbooky. Ve veřejných systémech, kde chybně zveřejněné číslo, daňová sazba či výše dávky, může mít právní váhu, není mezera ve zneplatňování drobnou nepříjemností, ale vystavením se riziku nesouladu, takže výsledkem by měla být zmapovaná cesta zneplatnění pro každou třídu ukládaných dat.

6. **Zacházíme s mezipamětí jako se sdílenou platformní infrastrukturou, nebo každý tým sám vymýšlí klíče, zneplatňování a ochranu proti náporu?** Dobře dělaná mezipaměť je malá sada těžkých problémů vyřešených jednou: normalizované klíče, zneplatňování řízené událostmi, slučování požadavků, správná sémantika HTTP a pozorovatelnost po vrstvách. Když je improvizuje každý tým, velká organizace platí za tytéž chyby opakovaně a chyba s otravou nebo únik soukromých dat opravený v jedné službě tiše přetrvává v deseti dalších. Přineste poctivou mapu toho, kdo dnes vlastní konvence mezipaměti a kolik duplikovaného kódu mezipaměti existuje napříč službami. Protiúvahou je autonomie: týmy se brání povinné sdílené knihovně, takže zvažte vyšlapanou cestu s výchozím nastavením, které se snadno přijímá, proti tvrdému standardu, který se vynucuje. U podnikové nebo státní platformní skupiny je sdílená, dobře otestovaná schopnost mezipaměti také nejlevnější cestou, jak bezpečnostní a auditní požadavky platily jednotně, takže diskuse by měla rozhodnout, co se stane sdílenou infrastrukturou a kdo ji financuje.

## Pohled podle sektoru

**Startup.** Mezipaměť je vaše nejlevnější cesta k přežití špičky provozu, na kterou si zatím nemůžete dovolit škálovat, proto tu trochu času, kterou máte, věnujte několika umístěním s velkou pákou: CDN s verzovanými URL pro statická aktiva a jedinou vrstvu cache-aside s krátkými TTL a jitterem před nejžhavějším dotazem. Opřete se o spravované CDN a služby mezipaměti místo provozu vlastních a slučování požadavků přidejte brzy, protože nápor v den spuštění na malou databázi je selhání, které nejpravděpodobněji zkazí dobrý den. Složitá schémata zneplatňování vynechte, dokud vám data neřeknou, že na nich záleží.

**Malá firma.** Bez specialisty na mezipaměti a s napjatým rozpočtem upřednostněte mezipaměť, kterou dostáváte zdarma v nástrojích, které už provozujete: CDN přibalenou k hostingu, hlavičky HTTP `Cache-Control` v odpovědích webového frameworku a vestavěnou mezipaměť dotazů databáze. Volba postavit, nebo koupit zde téměř vždy mluví pro koupit, protože chybně klíčovaná mezipaměť, která vynese data jednoho zákazníka druhému, stojí mnohem víc než spravovaná služba, které jste se vyhnuli. Zajistěte si dvě levné výhry, správné hlavičky HTTP a nikdy neukládat ověřené stránky na sdílených vrstvách, a exotické vzory nechte být.

**Podnik.** Ve velkém měřítku se riziko přesouvá od jednotlivé mezipaměti k nekonzistenci mezi nimi: rozdílná schémata klíčů, nerovnoměrné zneplatňování a úniky soukromých dat, které se objeví v jedné službě a ne v jiné. Poskytujte mezipaměť jako sdílenou platformní infrastrukturu s vyšlapanými výchozími nastaveními pro klíče, zneplatňování, ochranu proti náporu a pozorovatelnost po vrstvách, aby míra zásahů, vyřazování a zastaralost byly vidět na jednom místě a řízené jednotně. Konfiguraci mezipaměti udělejte revidovatelnou jako bezpečnostně citlivý kód a zneplatňování napříč regiony berte jako prvotřídní návrhový problém, ne runbook po týmech.

**Státní správa.** Omezení zadávání zakázek a transparentnosti utvářejí, co smíte ukládat a jak prokážete, že je to bezpečné. Veřejný obsah, pokyny, formuláře a tabulky sazeb, ukládejte agresivně za CDN s dlouhými TTL, aby se nápor v termínu podání pohltil daleko od zdroje, a tuto konfiguraci zdokumentujte pro audit. Ověřené stránky ukazující vlastní záznamy občana se nikdy nesmí dotknout sdílené mezipaměti a toto pravidlo by mělo být ověřitelné, ne jen tvrzené. Když se CDN nebo služba mezipaměti nakupuje od dodavatele, vyžadujte ve smlouvě vystavení potřebných ovládacích prvků (klíčování, čištění a logování) a vyhněte se uzamčení, které by uvěznilo veřejná data za proprietárními formáty mezipaměti.

## Příklady

**Startup.** Malá spotřebitelská aplikace provozuje katalog produktů přes vrstvu cache-aside se zázemím v paměťovém úložišti, s TTL 60 sekund a jitterem, aby záznamy nevypršely společně. Statická aktiva jdou na CDN s verzovanými názvy souborů a max-age jeden rok, takže nasazení měnící stylesheet vydá novou URL a nikdy nepotřebuje vyčištění. Když uvedení v oblíbeném podcastu pošle špičku provozu, slučování single-flight znamená, že tisíce současných minutí domovské stránky způsobí jedno čtení z databáze, ne tisíce. Zakladatelé neutratí za mezipaměť téměř nic, a přesto zvládnou špičku, která by jejich malou databázi roztavila, protože pár dobře zvolených mezipamětí umístili záměrně.

**Podnik.** Globální maloobchodník obsluhuje miliony nakupujících přes vrstvenou mezipaměť: CDN pro obrázky a uložitelné odpovědi API, sdílenou mezipaměť reverzní proxy v každém regionu a aplikační mezipaměť pro spočítané fragmenty cen a zásob. Klíče mezipaměti jsou normalizované a obsahují měnu, jazyk a třídu zařízení, takže personalizace nikdy neuniká a míra zásahů zůstává vysoká. Produktová data používají krátké TTL se zneplatňováním řízeným událostmi, takže změna ceny se publikuje do sběrnice zpráv, která během sekund vyčistí dotčené klíče napříč regiony. Každá vrstva hlásí míru zásahů, vyřazování a zastaralost na platformu pozorovatelnosti z kapitoly 9.2 a upozornění na klesající míru zásahů jednou zachytilo poddimenzovanou mezipaměť dřív, než se stala výpadkem pokladny.

**Státní správa.** Národní daňový úřad provozuje portál pro podání, který je většinu roku tichý a u termínu zahlcený. Tým ukládá agresivně tam, kde je to bezpečné, a nikdy tam, kde ne. Veřejný obsah (stránky s pokyny, formuláře, tabulky sazeb) se vydává z CDN s dlouhými TTL a verzovanými URL a pohlcuje čtecí nápor v den termínu daleko od zdroje. Ověřené stránky ukazující vlastní podání občana jsou označeny `no-store` a nikdy se nedotknou sdílené mezipaměti, takže žádný poplatník nikdy nedostane data jiného. Konfigurace mezipaměti se reviduje jako bezpečnostně citlivý kód podle praktik z kapitoly 4.2 a ochrana proti náporu se zátěžově testuje v měřítku termínu měsíce předem, takže portál, který se dřív v nejvytíženější den roku hroutil, nyní drží.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratnost mezipaměti je nezvykle přímá a snadno vyčíslitelná. Mezipaměť, která zvýší míru zásahů z 80 na 95 procent, sníží provoz na zdroj o tři čtvrtiny, což může znamenat odložení aktualizace databáze, provoz méně aplikačních serverů nebo přežití špičky, která by jinak vyžadovala nouzové škálování. Zlepšení latence se mění v tržby v obchodě a ve spokojenost a míru dokončení ve veřejných službách, kde výzkum dlouhodobě spojuje rychlejší stránky s vyšší konverzí a nižším opouštěním. Náklady na odchozí provoz a výpočet klesají, protože požadavek vyřízený z okraje nikdy neplatí za šířku pásma zdroje ani za zpracování. U systémů s převahou čtení, jimiž většina systémů je, je mezipaměť často nejlevnější výkon, který si můžete koupit.

Celkové náklady vlastnictví zvažte poctivě. Přímé náklady jsou skromné: infrastruktura CDN a mezipaměti je levná vůči kapacitě zdroje, kterou ušetří. Skutečným nákladem je inženýrská disciplína, protože špatná mezipaměť je horší než žádná. Chyby zastaralosti, chyby zneplatňování a zranitelnosti otravy mezipaměti nesou skutečné náklady a rostou, když se mezipaměť improvizuje po týmech místo poskytování jako sdílené, dobře otestované schopnosti. Nejsilnější obchodní zdůvodnění financuje malé množství sdílené infrastruktury a konvencí mezipaměti (standardní klíče, zneplatňování, ochrana proti náporu a pozorovatelnost), aby každý tým získal přínos bez opakování chyb. Pro vedení rámovaná mezipaměť souvisí s metrikami, které už sleduje: náklady infrastruktury, latence stránek, míry konverze a dokončení a četnost incidentů během špičkových událostí.

## Antivzory a úskalí

- **Mezipaměť bez zneplatňování:** dlouhé TTL bez způsobu vyčištění, takže opravená hodnota zůstává hodiny špatná.
- **Příliš hrubé klíče:** ukládání personalizovaných odpovědí pod sdíleným klíčem, čímž unikají data jednoho uživatele druhému.
- **Příliš jemné klíče:** zahrnutí nestálých vstupů do klíče, takže se žádné dva požadavky neshodnou a míra zásahů se zhroutí.
- **Žádná ochrana proti náporu:** horký klíč vyprší pod zátěží a každý požadavek se najednou vrhne na zdroj.
- **Synchronizované vypršení:** dávka záznamů zapsaných společně vyprší v tomtéž okamžiku bez jitteru a způsobuje periodické hřímající stádo.
- **Ukládání soukromých dat na sdílených vrstvách:** chybějící `Cache-Control: private` nebo `no-store`, takže proxy nebo CDN ukládá ověřené odpovědi.
- **Ignorování neklíčovaných vstupů:** odrážení hlavičky do těla odpovědi, ale její vynechání z klíče, což otevírá dveře otravě mezipaměti.
- **Poddimenzovaná mezipaměť:** mezipaměť příliš malá na pracovní sadu se zmítá a vyřazuje záznamy těsně před potřebou.
- **Neměřená mezipaměť:** žádná metrika míry zásahů ani vyřazování, takže degradující mezipaměť je neviditelná, dokud se nestane výpadkem.
- **Write-back bez trvanlivosti:** rychlé zápisy, které zmizí, když mezipaměť zanikne před propsáním, bez jakékoli záruky.

## Model zralosti

- **Úroveň 1, Zahájení:** Mezipaměť je ad hoc a po vývojářích, přidávaná reaktivně, když něco působí pomalu. TTL se hádají, klíče jsou nekonzistentní, zneplatňování je ruční nebo chybí a zastaralá data a záhadné chyby jsou běžné. Míru zásahů nikdo nesleduje a špička provozu, kterou měla mezipaměť pohltit, místo toho způsobí výpadek.
- **Úroveň 2, Rozvoj:** Týmy ukládají na zřejmých místech a používají CDN pro statická aktiva. Objevují se základní TTL a cache-aside, ale konvence se liší služba od služby, zneplatňování je nekonzistentní, ochrana proti náporu chybí, pravidla soukromého a sdíleného ukládání jsou neformální a pozorovatelnost se omezuje na občasné namátkové kontroly.
- **Úroveň 3, Standardizace:** Strategie mezipaměti je zdokumentovaná a vynucovaná v celé organizaci. Klíče jsou normalizované, TTL se řídí sdílenou klasifikací čerstvosti, zneplatňování je řízené událostmi tam, kde na tom záleží, ochrana proti náporu a správná sémantika HTTP jsou standardem, soukromá data se na sdílených vrstvách nikdy neukládají a každá vrstva hlásí míru zásahů a vyřazování do společného kanálu pozorovatelnosti.
- **Úroveň 4, Řízení:** Mezipaměť se měří a řídí proti základním hodnotám. Každá vrstva má cílové míry zásahů, rozpočty zastaralosti a prahy vyřazování a dashboardy upozorňují, když míra zásahů klesne nebo míra vyřazování překročí základní hodnotu. Obrany proti náporu se zátěžově testují ve špičkovém měřítku, snížení zátěže zdroje se vyčísluje u každé mezipaměti, TTL a politiky vyřazování se ladí podle změřených vzorů přístupu a konfigurace mezipaměti se před vydáním reviduje jako bezpečnostně citlivý kód.
- **Úroveň 5, Orchestrace:** Mezipaměť se průběžně zlepšuje a integruje napříč organizací. Umístění, klíče a TTL se přizpůsobují posunům provozu, výpočet na okraji se používá tam, kde se vyplatí, plánování kapacity a nákladové modely čerpají z metrik mezipaměti a poznatky z incidentů jednoho týmu živí sdílené konvence. Organizace zachází s mezipamětí jako s navrženou, měřenou, přizpůsobivou schopností, ne jako se sbírkou místních hacků.

## Náměty k diskusi

1. Která jediná mezipaměť ve vašem systému by, kdyby teď vychladla, nejvíc ohrozila zdroj a co ji chrání?
2. Dokážete u každé vrstvy hierarchie mezipamětí zpaměti jmenovat současnou míru zásahů, a pokud ne, co vám to říká?
3. Kde jste proměnili problém zneplatnění v problém pojmenování pomocí verzovaných klíčů a kde to ještě můžete udělat?
4. Které z vašich cest zápisu používají cache-aside, write-through, write-back nebo write-around a byla každá zvolena záměrně?
5. Kdyby útočník ovládl jedinou hlavičku požadavku, mohl by otrávit některou uloženou odpověď, kterou sdílejí vaši uživatelé?
6. Jak byste během minut zjistili, že míra zásahů tiše klesla o dvacet bodů?

## Hlavní poznatky

- Mezipaměť snižuje latenci, zátěž i náklady a hierarchie mezipamětí (klient, CDN a okraj, reverzní proxy, aplikace, databáze) vám umožní odpovědět tak vysoko a daleko od zdroje, jak bezpečně můžete.
- Zneplatňování je těžká část; klíče a TTL navrhujte záměrně a problémy zneplatnění proměňujte v problémy pojmenování pomocí verzovaných klíčů, kde jen můžete.
- Mezipaměť pod zátěží chraňte slučováním požadavků, jitterem a stale-while-revalidate, protože je nejpotřebnější právě tehdy, kdy by ji nápor mohl rozbít.
- Vzory zápisu a politiky vyřazování volte podle zátěže a sémantiku HTTP mezipaměti (`Cache-Control`, ETag, validace) používejte výslovně, místo abyste mezipaměti nechali hádat.
- S uloženým obsahem zacházejte jako s plochou útoku a měřte míru zásahů, vyřazování a zastaralost, protože nepozorovaná nebo chybně klíčovaná mezipaměť je skrytý závazek, ne aktivum.

## Reference a další četba

- Martin Kleppmann, *Designing Data-Intensive Applications*
- Andrew S. Tanenbaum and Herbert Bos, *Modern Operating Systems*
- John L. Hennessy and David A. Patterson, *Computer Architecture: A Quantitative Approach*
- Roy T. Fielding and Julian Reschke, "Hypertext Transfer Protocol (HTTP/1.1): Caching," RFC 7234, IETF
- Mark Nottingham, "Caching Tutorial for Web Authors and Webmasters"
- James Kettle, "Practical Web Cache Poisoning," PortSwigger Research
- Betsy Beyer, Chris Jones, Jennifer Petoff, and Niall Richard Murphy (eds.), *Site Reliability Engineering: How Google Runs Production Systems*
- Michael T. Nygard, *Release It! Design and Deploy Production-Ready Software*
