# 10.18 Kancelář programu open source (OSPO) a příspěvky proti proudu

## Přehled a motivace

Vaše organizace už na [open-source softwaru](https://en.wikipedia.org/wiki/Open-source_software) běží: operační systémy, jazyky, databáze a knihovny, které nesou váš produkt, píší hlavně lidé, kteří u vás nepracují. Kapitola 10.3 pokrývá nákup a soulad s licencemi a kapitola 10.12 rozhodnutí otevřený proti uzavřenému. Tato kapitola je o funkci, která to všechno dělá soudržným: o [kanceláři programu open source](https://en.wikipedia.org/wiki/Open_Source_Program_Office) (OSPO), týmu, který vlastní, jak firma open source spotřebovává, přispívá do něj a vydává ho. OSPO je těžištěm vztahu, který je jinak rozprostřený po každém inženýrovi, který napíše `import`.

Většina organizací do open source nacouvá po jedné závislosti a pak objeví nahromaděnou expozici naráz: licenční otázku při due diligence akvizice, kritickou knihovnu s jedním vyčerpaným správcem, bezpečnostní oznámení v kódu, o němž nikdo nevěděl, že ho dodává. OSPO z tohoto zmatku dělá řízenou schopnost. Stanovuje politiku spotřeby, která umožňuje, místo aby blokovala, rozhoduje, kdy přispívání proti proudu slouží byznysu, spravuje projekty, které vydáváte, a uplatňuje otevřenou spolupráci uvnitř firmy přes [InnerSource](https://en.wikipedia.org/wiki/Inner_source). Je to strategická funkce napojená na vaše hodnoty softwarového inženýrství (kapitola 1.1), ne políčko k odškrtnutí pro compliance.

U podniků je hnací silou měřítko: tisíce závislostí, exportní a licenční povinnosti napříč jurisdikcemi a stovky inženýrů, z nichž každý denně činí drobná rozhodnutí o open source. Jediná kancelář dává této rozlezlosti páteř. Ve státní správě je hnací silou politika a důvěra veřejnosti. „Open source ve výchozím stavu“ a „veřejné peníze, veřejný kód“ jsou stále častěji zákonem, takže veřejné orgány potřebují někoho, kdo umí bezpečně zveřejňovat kód, znovu ho používat mezi úřady a držet dodavatele u otevřených standardů. V obou prostředích se OSPO zaplatí tím, že neviditelné a neoceněné riziko mění v záměrnou a rozpočtovanou práci.

## Klíčové zásady

- **Open source je obousměrný vztah, ne bezplatný sklad.** Spotřebováváte, přispíváte a vydáváte a OSPO vlastní všechny tři.
- **Přispívání je strategie, ne charita.** Posílání změn proti proudu snižuje náklady na vláčení soukromých záplat a kupuje vám vliv.
- **Umožněte rychlou cestu, nestřežte bránu.** Politiku pomalejší než zkopírování kódu lidé ignorují, proto udělejte z cesty v souladu s pravidly tu nejrychlejší.
- **Financujte správce, na nichž závisíte.** Společný statek se sám neudrží a vaše nejkritičtější knihovna může mít jediného neplaceného autora.
- **Spravujte, co vydáváte, nebo to nevydávejte.** Opuštěný projekt poškodí vaši pověst víc, než by ji poškodilo nevydat nic.
- **Zapojení měřte, abyste ho mohli zlepšovat.** Počítejte příspěvky, zdraví závislostí a čas do schválení, ne tiskové zprávy.
- **Ve státní správě otevírejte a zveřejňujte ve výchozím stavu.** Otevřenost je norma; uzavření je zdokumentovaná výjimka.

## Doporučení

### Postavte OSPO velikosti odpovídající vaší realitě

Na začátek nepotřebujete velký tým. Ve startupu může být OSPO jeden inženýr se psaným mandátem a několika hodinami týdně. V podniku je to malá centrální skupina plus federovaná síť zastánců zapuštěných v produktových týmech. Ať je velikost jakákoli, dejte jí jasnou chartu pokrývající čtyři odpovědnosti: politiku spotřeby a soulad, příspěvky proti proudu, vydávání a správu vlastních projektů a vztahy s komunitou a financováním. Umístěte ji tam, kde vidí jak inženýrství, tak právo, často s podřízeností technickému řediteli nebo viceprezidentovi pro inženýrství s tečkovanou čarou k právníkům a bezpečnosti. Způsobem selhání je OSPO, která žije celá v právním oddělení a stává se brzdou; nápravou je obsadit ji inženýry, kteří dodávají, aby její rady měly v týmech, kterým slouží, důvěryhodnost.

### Spotřebovávejte zodpovědně a z bezpečné cesty udělejte snadnou

Spotřeba je místo, kudy vstupuje nejvíc rizika, proto dobré chování udělejte bez námahy. Poskytněte kurátorovaný interní katalog předem prověřených komponent, automatizované skenování licencí a zranitelností v pipeline a jasné výchozí volby, které vývojář může následovat bez podání tiketu. Opřete se o licenční disciplínu z kapitoly 10.3 a praxe dodavatelského řetězce a zdraví závislostí z kapitoly 2.18: fixujte verze, generujte softwarový soupis materiálu, sledujte [softwarový dodavatelský řetězec](https://en.wikipedia.org/wiki/Software_supply_chain) kvůli kompromitovaným nebo opuštěným balíčkům a hlídejte konec životnosti dřív, než si vynutí migraci. Úkolem OSPO není schvalovat každou závislost ručně. Je to postavit zábrany tak, aby devadesát pět procent voleb bylo bezpečných automaticky a k člověku se dostaly jen skutečně neobvyklé případy.

### Přispívejte proti proudu, protože se to vyplácí, ne protože je to hezké

Příspěvky proti proudu berte jako ekonomické rozhodnutí. Každá soukromá záplata, kterou vláčíte proti závislosti, je daň, kterou platíte při každé aktualizaci, navždy, dokud se změna nedostane proti proudu nebo se fork nerozejde tak daleko, že ho vlastníte úplně. Vrácení opravy tu daň maže. Posílání změn proti proudu také kupuje vliv na směr, takže se roadmapa komponenty, na které stojíte, ohýbá k vašim potřebám, a ukazuje kompetenci inženýrům, které chcete nabrat. Dejte vývojářům rychlou zdokumentovanou cestu: předem schválenou smlouvu o licenci přispěvatele nebo developer certificate of origin, lehké schválení, které potvrdí, že změnu je bezpečné sdílet, a manažerský čas rozpočtovaný na tu práci. Je-li alternativou udržovat trvalý [fork](https://en.wikipedia.org/wiki/Fork_(software_development)) projektu, který neovládáte, je vrácení příspěvku téměř vždy levnější.

### Vlastní projekty vydávejte se skutečnou správou

Otevíráte-li zdroj softwaru, který jste postavili, dělejte to záměrně, nebo vůbec. Nejdřív rozhodněte, zda je kód komoditou, kterou stojí za to sdílet, nebo odlišovačem, který stojí za to držet uzavřený, podle úvahy v kapitole 10.12. Pokud vydáváte, zvolte licenci odpovídající vašemu záměru (permisivní pro maximální přijetí, copyleft pro udržení reciprocity ekosystému), zdokumentujte, kdo o čem rozhoduje, psaným modelem správy a zaregistrujte [ochrannou známku](https://en.wikipedia.org/wiki/Trademark) na jméno projektu, abyste ho mohli chránit před zneužitím a přitom nechat kód volný. Zavažte se ke skutečné správě: veřejný sledovač problémů, příručka pro přispěvatele, kodex chování a bezpečnostní politika s koordinovaným zveřejňováním, aby ohlašovatelé věděli, jak vás kontaktovat (kapitola 4.2). Jmenujte správce a rozpočtujte jeho čas. Projekt, který spustíte s fanfárou a za rok opustíte, udělá vaší pověsti větší škodu než ten, který jste nikdy nevydali.

### Uplatněte InnerSource pro spolupráci uvnitř firmy

Návyky, díky kterým open source funguje (veřejné repozitáře, jasné příručky pro přispěvatele, revize podle zásluh, nízké bariéry pro první záplatu), fungují stejně dobře za firewallem. InnerSource znamená, že kterýkoli inženýr může najít, používat a vylepšovat jakýkoli interní projekt a poslat pull request přes hranice týmu, místo aby podal tiket a čekal. To boří sila, šíří znovupoužití kódu a učí vaše lidi přesně tomu postupu, který použijí, až budou přispívat navenek. OSPO je přirozeným domovem InnerSource, protože už vlastní nástroje i kulturní příručku. Začněte s několika hodnotnými sdílenými knihovnami, jejich příručky pro přispěvatele zveřejněte interně a odměňujte týmy, které přijímají cizí záplaty s grácií.

### Financujte a udržujte správce, na nichž závisíte

Váš produkční systém může stát na knihovně, kterou udržuje jeden člověk ve volném čase. To je riziko dodavatelského řetězce a poctivou odpovědí je pomoct nést zátěž. Ze soupisu materiálu určete své nejkritičtější závislosti, najděte ty s tenkou základnou správců a pro každou zvolte reakci: přímo sponzorovat správce, přispět inženýrským časem, vstoupit do nadace, která projekt financuje, nebo jako poslední možnost se připravit na fork nebo náhradu. Financovat společný statek je levnější než pohotovost, která následuje po jeho zhroucení, a udržuje komponenty, na nichž stojíte, zdravé a pohybující se směrem, který můžete ovlivnit.

### Stanovte politiku příspěvků, která schvaluje rychle

Politika příspěvků existuje, aby rychle řekla ano, ne aby pomalu řekla ne. Vypište, co inženýr smí přispět bez ptaní (opravy chyb, dokumentaci, malé funkce do projektů, které už používáte), co potřebuje lehkou kontrolu (cokoli, co se dotýká odlišovače nebo patentu) a jak se duševní vlastnictví a smlouvy přispěvatelů řeší jednou, centrálně, ne po příspěvku. Zautomatizujte nudné části: kontroly licencí, předem podepsanou firemní smlouvu přispěvatele a bota, který označí vzácné podání vyžadující lidské oko. Měřte čas do schválení a pomalou frontu berte jako chybu v politice.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
| --- | --- | --- |
| Centrální OSPO | Konzistentní politika, hluboká odbornost, jasné vlastnictví | Může se stát hrdlem láhve, když jen hlídá a nikdy neumožňuje |
| Federovaná OSPO (zastánci v týmech) | Škáluje, rozhodnutí drží blízko inženýrů | Potřebuje silnou koordinaci, jinak se politika rozejde |
| Přispívat proti proudu | Maže daň ze soukromých záplat, kupuje vliv, pomáhá náboru | Trvalé úsilí, revize duševního vlastnictví, práce v cizím harmonogramu |
| Vláčet soukromé forky | Plná kontrola, dodáváte po svém | Trvalá údržbová daň, vzdalování od bezpečnostních oprav proti proudu |
| Vydat vlastní projekt | Ekosystém, pověst, sdílená údržba | Skutečné náklady správy; opuštění poškozuje pověst |
| Financovat správce | Chrání kritické závislosti, kupuje dobrou vůli | Přímý náklad a výběr, koho financovat, je politický |
| Žádná OSPO (ad hoc) | Nulové náklady na zřízení | Neviditelný dluh v právu, bezpečnosti a udržitelnosti |

Ústředním napětím je mezi kontrolou a umožňováním. OSPO, která ručně reviduje každou závislost a každý příspěvek, působí bezpečně, ale stane se tím, co inženýři obcházejí, a to vytváří neviditelné stínové závislosti, kterým jste chtěli zabránit. OSPO, která jen zveřejňuje veselé rady bez jakéhokoli automatického vynucování, se ignoruje v okamžiku, kdy se přiblíží termín. Řešení je totéž, které prochází kapitolou 10.3: zautomatizovat běžný případ, aby cesta v souladu byla nejrychlejší cestou, a lidský úsudek rezervovat pro skutečně nové. Trefíte-li rovnováhu, je kancelář násobičem síly; minete-li ji kterýmkoli směrem, je buď brzdou, nebo ozdobou.

## Otázky k diskusi s týmem

1. **Kdo dnes vlastní váš vztah s open source a uměl by zítra odpovědět na těžkou otázku?** Kdyby si právníci potenciálního kupce vyžádali váš soupis licencí nebo se novinář zeptal, která neudržovaná knihovna sedí ve vaší platební cestě, je u odpovědi něčí jméno? Ve většině organizací je poctivou odpovědí „nikdo“, což znamená, že každý inženýr potichu tvoří politiku a nikdo neodpovídá za součet. Přineste na schůzku doklady: zkuste sestavit seznam schválených licencí, softwarový soupis materiálu a osobu, která by při due diligence zodpověděla otázku o copyleftu. Neexistují-li tyto artefakty nebo neukazují na nikoho, našli jste první úkol OSPO. Rozhodnutím není, zda funkci mít, ale kdo ji vlastní a jaký mandát nese, i kdyby kanceláří byl jeden člověk jeden den v týdnu.

2. **Vláčíte soukromé záplaty, které byste mohli poslat proti proudu, a co vás to stojí?** Mnoho týmů udržuje tichou hromádku místních úprav svých závislostí, ručně je znovu aplikuje při každé aktualizaci a bolest slučování vstřebává, jako by to byl přírodní zákon. Každá z těch záplat je opakovaná daň a každá je kandidátem na vrácení, aby daň zmizela. Přineste konkrétnosti: vypište forky a místní záplaty, které vaše sestavení skutečně vláčí, odhadněte roční inženýrské hodiny, které každá stojí, a poznamenejte, které projekty proti proudu by změnu pravděpodobně přijaly. Protilehlý ohled je skutečný, protože posílání změn proti proudu teď stojí úsilí a běží v harmonogramu správce, ale srovnání je s placením daně ze záplat navždy. Odpověď by měla změnit „vždycky to prostě znovu aplikujeme“ v záměrnou volbu s cestou příspěvku dost rychlou, aby ji inženýři používali.

3. **Která závislost by bolela nejvíc, kdyby její správce odešel, a co s tím uděláte?** Někde ve vašem zásobníku je komponenta, která by zastavila službu nesoucí příjem nebo poslání, kdyby se rozbila, a udržuje ji člověk nebo pár lidí, které jste nikdy nefinancovali ani jim nepoděkovali. Společný statek působí zdarma až do chvíle, kdy není, a drahou verzí této lekce je zmatek po opuštění nebo nezáplatované zranitelnosti. Přineste soupis materiálu, seřaďte závislosti podle dosahu škody a u prvních několika poznamenejte počet správců a stav financování. U každé kritické a slabě obsazené předem rozhodněte, zda budete sponzorovat, přispívat časem, vstoupíte do nadace, nebo se připravíte na náhradu. Tím se ze skrytého jediného bodu selhání stane řízený vztah na stejném standardu jako jakékoli jiné provozní riziko (kapitola 2.18).

4. **Jste před otevřením zdroje dalšího interního nástroje připraveni ho léta spravovat, nebo dodáváte spuštění a budoucí omluvu?** Veřejné vydání je trvalý závazek: sledovač problémů, který někdo musí třídit, bezpečnostní schránka, kterou někdo musí sledovat, a jméno, které někdo musí bránit. Týmy sahají po otevírání zdroje kvůli náboru nebo dobré vůli a pak zjistí, že opuštěný projekt se zastaralými problémy poškodí pověst, kterou chtěly budovat, víc, než by ji poškodilo nevydat nic. Přineste doklady: vypište projekty, které jste už vydali, a u každého ukažte stáří otevřených problémů, zda má jmenovaný správce rozpočtované hodiny, zda má model správy, registrovanou ochrannou známku a politiku koordinovaného zveřejňování a zda je kód komoditou, kterou stojí za to sdílet, nebo odlišovačem, který byste měli držet uzavřený (kapitola 10.12). Protilehlým ohledem je, že skutečná správa stojí inženýrský čas, který byste mohli dát produktu, takže poctivou volbou je často vydat méně věcí a spravovat je pořádně. Pro podnik to znamená právní a značkový přezkum před spuštěním; pro státní správu, že ochranná známka, kanál pro hlášení a proces výjimek ze zveřejnění ve výchozím stavu jsou vyřešené, než se repozitář zveřejní.

5. **Jak dlouho inženýrovi skutečně trvá nechat schválit závislost nebo příspěvek a je to pomalejší než vás obejít?** Politika open source přímo soutěží s nejrychlejší obchvatnou cestou, kterou inženýr najde, a každý proces pomalejší než zkopírování kódu se obchází, a to vytváří neviditelné stínové závislosti, kterým měla kancelář zabránit. Napětím je kontrola proti umožňování: každá ruční revize přidá auditní stopu a zachytí vzácný skutečný problém, ale přidá i latenci, která mediánový případ vytlačí z cesty v souladu. Přineste na schůzku čísla: změřený čas do schválení u standardní závislosti a standardního příspěvku, podíl rozhodnutí řešených automaticky proti člověkem a počet výjimek, které v minulém čtvrtletí skutečně vyžadovaly úsudek. V podniku se stovkami inženýrů, kde každý denně činí drobná rozhodnutí, se dvoudenní fronta potichu mění v tisíce obejitých revizí; ve státní správě se tatáž latence sráží s povinnostmi nákupu a auditu, které vyžadují papírovou stopu, kterou obchvat vynechá, takže nápravou je zautomatizovat běžný případ, ne obsadit větší bránu.

6. **Které interní projekty by z InnerSource měly největší užitek a co dnes brání jinému týmu poslat vám pull request?** Praxe, díky kterým open source funguje (veřejné repozitáře, příručky pro přispěvatele, revize podle zásluh, nízká bariéra pro první záplatu), se za firewallem vyplácejí tím, že boří sila, šíří znovupoužití a učí lidi přesně tomu postupu, který použijí při přispívání navenek. Protilehlým ohledem je, že otevření interního projektu vyžaduje příručku pro přispěvatele, volnou kapacitu na revize a rozhodnutí, který kód musí zůstat omezený z bezpečnostních nebo regulatorních důvodů. Přineste konkrétnosti: jmenujte hodnotné sdílené knihovny, poznamenejte, které už zveřejňují interní příručku pro přispěvatele, a popište, jak se dnes zachází s pull requestem přes týmy, zda je vítaný, nebo se ztratí ve frontě. Pro podnik se výnos měří v předejitých zdvojených interních stavbách napříč mnoha týmy; pro státní správu se tentýž návyk rozšiřuje přes hranice úřadů jako meziresortní znovupoužití, takže zveřejnění ve výchozím stavu a sdílené komponenty zdvojené veřejné výdaje snižují, místo aby je násobily.

## Pohled podle sektoru

**Startup.** Kancelář svěřte jednomu jmenovanému inženýrovi na několik hodin týdně s jednostránkovou chartou, ne komisi. Ve výchozím stavu volte permisivní licence se skenerem v pipeline, proti proudu pošlete jen hrstku soukromých záplat, které při každé aktualizaci skutečně bolí, a zřiďte malé měsíční sponzorství pro knihovnu jediného správce, bez které opravdu nemůžete žít. Rychlost tu má větší význam než pokrytí: cesta v souladu rychlejší než zkopírování kódu poráží důkladnou politiku, kterou nikdo nenásleduje.

**Malá firma.** Vyhrazenou OSPO neobsadíte, proto kupte schopnost zabudovanou do nástrojů, které už provozujete: skener, který označí problémy s licencemi a zranitelnostmi, a kurátorovaný katalog předem prověřených komponent. Práci rámujte jako hygienu souladu s licencemi a zdraví závislostí, ne jako program: vězte, co je ve vašem softwarovém soupisu materiálu, vězte, k čemu každá licence zavazuje, a vězte, která závislost s jediným správcem by bolela, kdyby zmizela. Koupi skenování a katalogizace upřednostněte před stavbou vlastních.

**Podnik.** Provozujte malou centrální kancelář plus federovanou síť zastánců zapuštěných v produktových týmech, aby politika zůstala konzistentní a rozhodnutí blízko inženýrů. Zautomatizujte skenování licencí, zranitelností a exportu, každého inženýra pokryjte předem schválenou smlouvou přispěvatele a čas do schválení sledujte jako vykazovanou metriku. Financujte nadace za svými kritickými závislostmi, provozujte InnerSource napříč mnoha repozitáři a celý majetek řiďte jako portfolio s metrikami zdraví a zapojení, ne jako změť jednotlivých rozhodnutí.

**Státní správa.** Fungujte podle „open source ve výchozím stavu“ a „veřejné peníze, veřejný kód“: nové služby zveřejňujte ve veřejném repozitáři, pokud neplatí zdokumentovaná bezpečnostní nebo soukromostní výjimka. Provozujte meziresortní katalog, aby týmy znovu používaly dřív, než staví, do zadávacích podmínek zapište požadavky na open source a otevřené standardy, aby dodavatelé dodávali znovupoužitelný kód s ponechanými právy, a u toho, co zveřejňujete, obsluhujte koordinované zveřejňování. Financujte údržbu sdílených knihoven, na kterých závisí několik úřadů, aby žádný jediný tým potichu nevlastnil infrastrukturu, na kterou spoléhá celá vláda.

## Příklady

**Startup.** Dvacetičlenný startup udělá z vedoucího platformního inženýra částečného vlastníka OSPO s jednostránkovou chartou. Nastaví prostou politiku spotřeby (permisivní licence předem schválené, copyleft revidovaný, skener v pipeline) a všimne si, že tým vláčí tři soukromé záplaty open-source frontové knihovny, které se bolestně znovu aplikují při každé aktualizaci. Všechny tři pošle proti proudu; dvě jsou do měsíce přijaty a daň z aktualizací zmizí nadobro. Otevře zdroj jednoho malého interního nástroje se skutečným README, licencí a bezpečnostním kontaktem, hlavně kvůli lákání inženýrů, a zřídí měsíční sponzorství pro parser jediného správce, na kterém produkt závisí. Nic z toho nepotřebuje nová místa, jen jmenovaného vlastníka a jasný mandát.

**Podnik.** Globální banka provozuje centrální OSPO o šesti lidech plus federovanou síť zastánců open source zapuštěných v každé produktové skupině. Centrální tým vlastní politiku, automatizované skenování licencí a exportního souladu a smlouvu o licenci přispěvatele, která od prvního dne pokrývá každého inženýra. Zastánci řeší místní revize a koučují týmy v přispívání. Banka financuje několik nadací, jejichž projekty podpírají její obchodní systémy, posílá opravy proti proudu do široce používaného datového frameworku, takže přestala udržovat fork, a provozuje InnerSource napříč dvěma sty interními repozitáři, takže kterýkoli tým může poslat pull request kterémukoli jinému. Čas do schválení standardního příspěvku je pod dva dny a sleduje se jako metrika, kterou OSPO vykazuje čtvrtletně.

**Státní správa.** Národní digitální agentura funguje pod mandátem „open source ve výchozím stavu“ a „veřejné peníze, veřejný kód“. Její OSPO zveřejňuje nové služby ve veřejném repozitáři, pokud neplatí zdokumentovaná bezpečnostní nebo soukromostní výjimka, provozuje celovládní katalog, aby úřady kód znovu používaly dřív, než ho staví, a do nákupu zapisuje požadavky na open source a otevřené standardy, aby dodavatelé dodávali znovupoužitelný a dobře zdokumentovaný kód se zachovanými právy státu. Kancelář také obsluhuje koordinované zveřejňování bezpečnostních chyb u vydávaného kódu a financuje údržbu sdílené knihovny identity, na které už závisí několik úřadů, aby žádný jediný tým potichu nevlastnil komponentu, na kterou spoléhá celá vláda.

## Obchodní zdůvodnění: motivace, ROI a TCO

Nejjasnějším výnosem je odstranění zbytečných a drahých překvapení. Neřízený open source vytváří krize, které přicházejí ve vlastním termínu: porušení copyleftu, které vyplave při due diligence akvizice, nouzovou migraci z mrtvé komponenty, únik vystopovaný k závislosti, kterou žádný soupis neuváděl. OSPO tyto málo pravděpodobné a velmi drahé události mění v ustálenou a rozpočtovanou práci. K tomu přidejte opakované úspory z posílání změn proti proudu: každá vyřazená soukromá záplata přestane zdaňovat každou budoucí aktualizaci a ve velkém majetku se to složí do skutečné inženýrské kapacity vrácené produktové práci.

V účtu [celkových nákladů vlastnictví](https://en.wikipedia.org/wiki/Total_cost_of_ownership) je kancelář vůči tomu, co chrání, levná. Jejím nákladem je malý tým, nějaké nástroje pro skenování a katalog a skromné financování správců. Postavte to proti nákladům, když ji nemáte: právní odpovědnost, nezdařená nebo zpožděná due diligence, bezpečnostní incidenty, zdvojené interní stavby věcí, které už existují jako open source, a pomalé krvácení forků, které si nikdo nevybral. Jsou i výnosy, které se hůř oceňují, ale jsou skutečné: vliv na směr komponent, na nichž stojíte, náborová a pověstová výhoda z důvěryhodné přítomnosti v open source a rychlejší dodávání, protože inženýři znovu používají, místo aby stavěli od nuly. Při přesvědčování vedení rámujte OSPO jako řízení dodavatelského řetězce pro většinu vaší kódové báze se strategickou dividendou navrch. Ve státní správě přidejte rozměr souladu, protože otevřenost je často povinná a dělat ji dobře se vyhne nesouladu i zdvojeným veřejným výdajům.

## Antivzory a úskalí

- **OSPO jako brána.** Kancelář, která jen reviduje a blokuje a nikdy neumožňuje, se obchází a vytváří stínové závislosti, kterým měla zabránit.
- **Divadlo přispívání.** Oznámit open-source strategii a schvalovací proces udělat tak pomalým, že nikdo skutečně nepřispívá.
- **Opuštěné vydání.** Zveřejnit projekt s blogovým článkem o spuštění a pak nikdy neroztřídit problém a poškodit pověst víc, než by ji poškodilo mlčení.
- **Forknout a zapomenout.** Forknout závislost kvůli jedné opravě a vláčet ji navždy a vzdalovat se bezpečnostním záplatám proti proudu.
- **Parazitování na křehkých správcích.** Záviset na kritické knihovně jediného správce a nikdy nefinancovat, nepoděkovat ani nepomoct tomu, kdo za ní stojí.
- **Zanedbání ochranné známky.** Vydat projekt bez ochrany jména a pak sledovat, jak fork nebo dodavatel těží z vaší pověsti.
- **Vlastnictví jen právníky.** Umístit OSPO celou do právního oddělení, takže její rady nemají inženýrskou důvěryhodnost a týmy je přestanou vnímat.
- **Ješitné metriky.** Počítat hvězdičky a zmínky v tisku místo zdraví závislostí, času do schválení a vyřazených soukromých záplat.

## Model zralosti

- **Úroveň 1, Zahájení:** Inženýři open source přidávají, záplatují a občas zveřejňují bez politiky a vlastníka. Spotřeba, příspěvky a vydávání jsou reaktivní a ad hoc a žene je individuální iniciativa. Soukromé forky se nepozorovaně hromadí, nikdo nefinancuje žádný projekt proti proudu a nikdo by při due diligence neuměl odpovědět na licenční otázku.
- **Úroveň 2, Rozvoj:** Základní praxe se objevují, ale mezi týmy se liší. Existuje hrubá politika spotřeby a seznam schválených licencí a někdo je volně odpovědný, přispívání je ale pomalé a případ od případu a některé skupiny dělají mnohem víc než jiné. Několik kritických závislostí je známých, udržitelnost, vydávání a správa ale zůstávají nekonzistentní.
- **Úroveň 3, Standardizace:** Chartrovaná OSPO vlastní spotřebu, příspěvky, vydávání a komunitu a praxe jsou zdokumentované a vynucované v celé organizaci. Skenování a softwarový soupis materiálu jsou automatizované, existuje předem schválená smlouva přispěvatele a rychlá schvalovací cesta, vydané projekty nesou skutečnou správu, ochranné známky a bezpečnostní politiky a InnerSource se šíří. Vládní týmy zveřejňují ve výchozím stavu.
- **Úroveň 4, Řízení:** Funkce open source se měří a řídí proti základním hodnotám. Čas do schválení se sleduje proti cíli, vykazuje se objem příspěvků a míra přijetí proti proudu, dashboardy zdraví závislostí a počtu správců označují jediné body selhání, sleduje se pokrytí financovaných správců u nejrizikovějších závislostí a inventář soukromých záplat a forků čtvrtletí po čtvrtletí klesá. U vydaných projektů se měří doba reakce na problémy, výjimky se přezkoumávají v rytmu a ješitné metriky jako hvězdičky se vyřazují ve prospěch těchto.
- **Úroveň 5, Orchestrace:** Open source je řízená strategická schopnost integrovaná s plánováním inženýrství, práva, bezpečnosti a nákupu a průběžně přizpůsobovaná. Přispívání je rutina, kritičtí správci a nadace se financují, organizace spravuje dobře vedené projekty a řídí ekosystémy, na nichž závisí, a InnerSource je norma. Metriky zapojení a zdraví napájejí průběžné zlepšování a portfolio se převažuje, jak se posouvají závislosti, rizika a mandáty.

## Náměty k diskusi

1. Kde vede čára mezi OSPO, která umožňuje, a tou, která hlídá bránu, a jak byste zvenčí poznali, kterou jste postavili?
2. Které ze svých soukromých záplat nebo forků vláčíte ze zvyku, ne z nutnosti, a co by stálo poslat první tři proti proudu?
3. Jak byste měli rozhodovat, které správce a nadace financovat, když je seznam kritických závislostí delší než rozpočet?
4. Co by se ve vašem příštím vydání skutečně změnilo, kdybyste ho museli od prvního dne zveřejnit se skutečnou správou, ochrannou známkou a politikou koordinovaného zveřejňování?
5. Pro čtenáře z veřejného sektoru: jaký je obhajitelný proces výjimek ze zveřejnění ve výchozím stavu, který potichu neeroduje zásadu?
6. Které interní knihovny by z InnerSource měly největší užitek a co brání jinému týmu, aby vám dnes poslal pull request?

## Hlavní poznatky

- OSPO vlastní celý vztah s open source: zodpovědnou spotřebu, příspěvky proti proudu, vydávání vlastních projektů a udržování správců, na nichž závisíte.
- Přispívání proti proudu je strategie, ne charita; maže opakovanou daň ze soukromých záplat, kupuje vliv na směr a pomáhá s náborem.
- Cestu v souladu udělejte nejrychlejší díky automatizaci a kurátorství, aby kancelář inženýrům umožňovala, místo aby je hlídala.
- Vlastní projekty vydávejte jen se skutečnou správou, zvolenou licencí, chráněnou ochrannou známkou a koordinovaným zveřejňováním bezpečnostních chyb, nebo je nevydávejte vůbec.
- Financujte a podporujte kritické správce, na nichž stojí váš produkční systém, protože společný statek se sám neudrží.
- Uplatněte InnerSource, abyste open-source spolupráci přinesli dovnitř firmy, a ve státní správě otevírejte a zveřejňujte ve výchozím stavu a znovu používejte dřív, než stavíte.

## Reference a další četba

- Nadia Eghbal, *Working in Public: The Making and Maintenance of Open Source Software*
- Nadia Eghbal, *Roads and Bridges: The Unseen Labour Behind Our Digital Infrastructure*
- Karl Fogel, *Producing Open Source Software: How to Run a Successful Free Software Project*
- Danese Cooper and Klaas-Jan Stol (editors), *Adopting InnerSource: Principles and Case Studies*
- The Linux Foundation and TODO Group, *OSPO guides and Open Source Program Office resources*
- The Linux Foundation and TODO Group, *State of OSPOs and Open Source Management* (annual survey series)
- Heather Meeker, *Open (Source) for Business*
- Open Source Initiative, *The Open Source Definition* and approved-licence list
- Free Software Foundation Europe, *Public Money, Public Code* campaign materials
- U.S. Federal Source Code Policy and Code.gov guidance
