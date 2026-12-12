# 3.10 Vestavěné systémy a systémy reálného času

## Přehled a motivace

[Vestavěný systém](https://en.wikipedia.org/wiki/Embedded_system) je software, který běží na zařízení, ne na univerzálním počítači. Žije uvnitř auta, kardiostimulátoru, termostatu, továrního robota nebo naváděcí jednotky. Software je určen pro toto zařízení a zařízení má obvykle přísné limity paměti, výpočetního výkonu a energie. Nemůžete vždy přidat zdroje kliknutím v cloudové konzoli. Co dodáte, to často běží roky.

[Systém reálného času](https://en.wikipedia.org/wiki/Real-time_computing) je takový, kde správnost závisí na časování, ne jen na správné odpovědi. Řídicí jednotka airbagu, která spočítá dokonalý příkaz k rozvinutí o sekundu později, selhala úplně. Práce v reálném čase přidává ke každé úloze tvrdou otázku: skončí to do termínu, pokaždé, v nejhorším případě? To je jiná disciplína než myšlení orientované na propustnost, běžné ve webovém a cloudovém softwaru.

Pro velkou organizaci to záleží víc, než se na první pohled zdá. Podniky staví připojená auta, zdravotnické prostředky, průmyslové řídicí jednotky a miliardy zařízení [internetu věcí](https://en.wikipedia.org/wiki/Internet_of_things) (IoT). Státy provozují obranné platformy, avioniku, řídicí jednotky energetické sítě a regulátory zdravotnických prostředků. V těchto oblastech může softwarová vada zranit lidi, zastavit výrobní linku nebo ohrozit národní bezpečnost. Pravidla jsou zde přísnější, testování těžší a standardy právně závazné. Tato kapitola vám pomůže stavět software, který je správný, včasný, bezpečný a zabezpečený pod skutečnými omezeními. Souvisí s konstrukcí softwaru (kapitola 2.9), distribuovanými systémy (kapitola 3.3), škálovatelností a výkonem (kapitola 3.5), bezpečností infrastruktury a cloudu (kapitola 4.3) a údržbou softwaru (kapitola 3.7).

## Klíčové zásady

- **Časování je požadavek správnosti, ne příjemný doplněk výkonu.** Pozdní odpověď může být špatná odpověď.
- **Navrhujte pro nejhorší případ, ne pro průměrný.** Záruky reálného času stojí na chování v nejhorším případě, ne na typické rychlosti.
- **Determinismus poráží hrubou rychlost.** Předvídatelný systém, který vždy splní termín, je lepší než rychlejší, který ho občas mine.
- **Zdroje jsou konečné a pevné.** Paměť, cykly procesoru a energii rozpočtujte stejně záměrně jako peníze.
- **Bezpečnost a zabezpečení se inženýrují dovnitř, nepřidávají později.** V regulovaných oblastech musíte svou práci prokázat, ne jen tvrdit kvalitu.
- **Hardware je součástí systému.** O softwaru nemůžete uvažovat bez čipu, čidel a fyziky.
- **Aktualizace v terénu jsou schopností životního cyklu, ne dodatečným nápadem.** Zařízení ve světě potřebují bezpečný způsob, jak přijímat opravy.

## Doporučení

### Zařaďte každý časový požadavek jako tvrdý, pevný nebo měkký

Ne všechny termíny jsou stejné. Tvrdý (hard) termín reálného času se nesmí nikdy minout, protože minutí způsobí selhání systému nebo škodu: řízení motoru nebo ovládací plochy letadla. Pevný (firm) termín toleruje vzácná minutí, ale pozdní výsledek je k ničemu a zahodí se. Měkký (soft) termín reálného času ztrácí hodnotu pozvolna: videosnímek dorazivší o něco později snižuje kvalitu, ale nezpůsobí katastrofu. Označte každou časově citlivou úlohu její třídou, protože úsilí, přísnost testování a náklady se enormně liší. Časové chování popisují dvě vlastnosti. [Latence](https://en.wikipedia.org/wiki/Latency_%28engineering%29) je zpoždění mezi událostí a odezvou. [Jitter](https://en.wikipedia.org/wiki/Jitter) je kolísání této latence od jednoho výskytu k druhému. Tvrdé systémy reálného času dbají na omezení jitteru stejně jako na snížení latence, protože předvídatelnost je to, co umožňuje prokázat, že termín je vždy splněn.

### Základ pro běh volte záměrně: RTOS, nebo holý hardware

Máte dva hlavní základy. Firmware na holém hardwaru (bare metal) běží přímo na hardwaru bez operačního systému a používá jednoduchou smyčku a obsluhy přerušení. Je to nejmenší a nejpředvídatelnější varianta a hodí se pro drobná zařízení s jedním jasným úkolem. [Operační systém reálného času](https://en.wikipedia.org/wiki/Real-time_operating_system) (RTOS) je malý operační systém, který plánuje úlohy podle priority a zaručuje časové meze. Dává vám více úloh, plánovač a služby jako časovače a fronty zpráv, přičemž časování zůstává předvídatelné. RTOS volte, když máte několik souběžných úloh s různými termíny. Holý hardware volte, když je zařízení velmi omezené nebo musí být časování prokazatelně jednoduché. Pro tvrdý reálný čas upřednostněte preemptivní plánovač založený na prioritách a analyzujte jej metodou jako rate-monotonic scheduling, která přiděluje priority podle frekvence úlohy a umožňuje prokázat, že sada úloh je plánovatelná.

### Rozpočtujte paměť, procesor a energii jako prvotřídní zdroje

Zacházejte s každým vzácným zdrojem jako s rozpočtem s tvrdým stropem. U paměti dejte přednost statické alokaci před dynamickou na haldě, protože dynamická paměť se může fragmentovat a selhat nepředvídatelně v nejhorší chvíli. Mnoho bezpečnostních standardů právě proto omezuje nebo zakazuje používání haldy po startu. U procesoru měřte [dobu vykonání v nejhorším případě](https://en.wikipedia.org/wiki/Worst-case_execution_time) (WCET), nejdelší čas, který úloha může trvat, a plánujte proti tomuto číslu, ne proti průměru. U energie pamatujte, že mnoho zařízení běží na baterii nebo energii sklízí, proto navrhujte pracovní cykly, spánkové stavy a probouzecí události tak, aby splnily energetický rozpočet, který musí vydržet měsíce nebo roky. Tyto rozpočty zapište a revidujte je jako jakýkoli jiný požadavek.

### S přerušeními a souběžností zacházejte s přísnou disciplínou

[Přerušení](https://en.wikipedia.org/wiki/Interrupt) je hardwarový signál, který pozastaví současnou práci a okamžitě spustí obsluhu. Přerušení umožňují zařízení reagovat na svět okamžitě a jsou hlavním zdrojem jemných chyb. Obsluhy držte co nejkratší: potvrďte událost, uložte minimum dat a skutečnou práci odložte do běžné úlohy. Protože přerušení může přijít mezi kterýmikoli dvěma instrukcemi, musíte sdílená data pečlivě chránit před [souběhem](https://en.wikipedia.org/wiki/Race_condition). Používejte techniky bez zámků, krátké kritické sekce nebo dobře pochopená primitiva a chraňte se před inverzí priorit, kdy nízkoprioritní úloha držící zámek blokuje vysokoprioritní. Tato souběžnost sdílí uvažování kapitoly 3.3, ale s přísnějším časováním a bez prostoru pro opakování.

### Pište ovladače zařízení, které izolují hardwarové detaily

[Ovladač zařízení](https://en.wikipedia.org/wiki/Device_driver) je softwarová vrstva, která komunikuje s konkrétním kusem hardwaru: čidlem, rádiem, řídicí jednotkou motoru. Kód specifický pro hardware držte za čistým rozhraním, aby zbytek softwaru závisel na stabilní abstrakci místo na adresách registrů. Díky tomu je kód testovatelný mimo cílové zařízení, snáze se přenáší, když čip dojde na skladě, a jednodušeji se o něm uvažuje. Zdokumentujte každý předpoklad o časování, pořadí bajtů a zvláštnostech hardwaru, protože právě tyto detaily způsobují selhání v terénu. Je to disciplína konstrukce z kapitoly 2.9 uplatněná tam, kde špatný bit může zastavit motor.

### Přijměte standard funkční bezpečnosti, který řídí vaši oblast

Pokud vaše zařízení může ublížit lidem nebo majetku, pravděpodobně platí standard [funkční bezpečnosti](https://en.wikipedia.org/wiki/Functional_safety) a často jde o zákon. IEC 61508 je obecný standard bezpečnosti elektronických systémů a rodič několika dalších. [ISO 26262](https://en.wikipedia.org/wiki/ISO_26262) řídí bezpečnost silničních vozidel. [DO-178C](https://en.wikipedia.org/wiki/DO-178C) řídí palubní software v civilním letectví. IEC 62304 řídí software zdravotnických prostředků. Pro kódování je [MISRA C](https://en.wikipedia.org/wiki/MISRA_C) široce používaná sada pravidel omezující riskantní rysy jazyka C, aby byl kód bezpečnější a lépe analyzovatelný. Tyto standardy vyžadují dohledatelnost od požadavku přes kód k testu, definované procesy a důkazy, které můžete předat auditorovi nebo regulátorovi. Ten správný přijměte brzy, protože dodatečná tvorba papírové stopy je bolestivá a někdy nemožná.

### Testujte simulací a s hardwarem v uzavřené smyčce

Vestavěný software nemůžete testovat tak, jako testujete webovou aplikaci. Postavte vrstvenou strategii. Jednotkové testy spouštějte na běžném počítači proti rozhraní hardwarové abstrakce. Simulaci použijte k modelování zařízení a jeho prostředí, když je skutečný hardware vzácný nebo nebezpečné jej vystavovat zátěži. Pak použijte testování [hardware-in-the-loop](https://en.wikipedia.org/wiki/Hardware-in-the-loop_simulation) (HIL), kde skutečná řídicí jednotka běží proti simulované verzi fyzického systému, který ovládá, takže lze bezpečně testovat poruchové stavy, jako je zaseknuté čidlo nebo náhlá zátěž. Tyto testy zautomatizujte v pipeline, aby byla každá změna zkontrolována v realistických podmínkách dřív, než se dostane do zařízení.

### Navrhněte od prvního dne aktualizace na dálku a zabezpečení zařízení

Zařízení v terénu budou potřebovat opravy, proto plánujte aktualizace over-the-air (OTA): způsob, jak bezpečně doručit nový firmware po síti. Bezpečný návrh OTA každou aktualizaci kryptograficky podepíše, před instalací ověří podpis, aktualizuje atomicky a umí se vrátit k osvědčenému obrazu, pokud nový nenastartuje. Spárujte to se zásadami zabezpečení z kapitoly 4.3 přizpůsobenými omezenému hardwaru. Použijte hardwarový kořen důvěry a secure boot, aby běžel jen podepsaný firmware. Šifrujte data při přenosu i v klidu. Změňte výchozí přihlašovací údaje a vypněte nepoužívaná rozhraní. Flotila IoT je distribuovaný systém s obrovskou plochou útoku a jediné slabé výchozí heslo může kompromitovat miliony zařízení najednou.

## Kompromisy: výhody a nevýhody

| Volba | Výhody | Nevýhody / cena |
|---|---|---|
| RTOS | Multitasking, prioritní plánování, časové služby | Režie, větší paměťová stopa, křivka učení |
| Holý hardware | Nejmenší, nejpředvídatelnější, plná kontrola | Těžké škálovat na mnoho úloh, víc ruční práce |
| Statická alokace | Předvídatelná, bez fragmentace, přívětivá k bezpečnosti | Méně flexibilní, vše je třeba dimenzovat předem |
| Formální certifikace bezpečnosti | Legální přístup na trh, důsledné důkazy, vyšší důvěra | Velké náklady času a peněz, pomalejší iterace |
| Aktualizace OTA | Opravy a vylepšení nasazených zařízení, delší život | Aktualizační infrastruktura, břemeno zabezpečení, riziko vracení |

Hlavním kompromisem je předvídatelnost versus flexibilita. Vše, co činí univerzální systém pohodlným (dynamická paměť, garbage collection na pozadí, plánování typu „nejlepší snaha“, pružné zdroje), působí proti záruce, že úloha vždy skončí včas v pevné paměťové stopě. Inženýrství vestavěných systémů a systémů reálného času se záměrně vzdává flexibility, aby koupilo determinismus a bezpečnost. Dovedností je utratit tuto výměnu jen tam, kde to termín nebo riziko skutečně vyžaduje, a flexibilní, rychleji se pohybující části (jako cloudové zázemí zařízení) držet za čistou hranicí.

## Otázky k diskusi s týmem

1. **Měříte na časově kritických cestách jitter, nebo jen průměrnou latenci?** Správnost tvrdého reálného času stojí na omezení kolísání doby odezvy (jitteru), ne jen na snížení typické latence, protože předvídatelnost je to, co umožňuje prokázat, že termín je vždy splněn. Řídicí smyčka s nízkým průměrem, ale občasnými velkými špičkami může stále minout termín a způsobit škodu a průměr to skryje. Přineste měření rozptylu včetně nejhoršího případu pro každou časově kritickou úlohu a označte každou jako tvrdou, pevnou nebo měkkou, aby přísnost testování odpovídala důsledku minutí. Vše, co je v univerzálních systémech pohodlné (dynamická paměť, garbage collection, plánování typu „nejlepší snaha“), útočí na předvídatelnost, takže to z tvrdé cesty držte stranou. Pokud hlásíte jen průměry, nemůžete poctivě tvrdit, že tvrdý termín splňujete.

2. **Je vaše volba RTOS, nebo holého hardwaru stále správná a dokážete prokázat, že sada úloh je plánovatelná?** Základ pro běh je rozhodnutí, které je třeba přehodnocovat, jak zařízení roste: holý hardware je nejmenší a nejpředvídatelnější pro jeden jasný úkol, zatímco RTOS si svou režii zaslouží, jakmile máte několik souběžných úloh s různými termíny. Pro tvrdý reálný čas kapitola ukazuje na preemptivní plánovač založený na prioritách analyzovaný metodou jako rate-monotonic scheduling, která umožňuje prokázat, že se úlohy vejdou, místo v to doufat. Přineste současnou sadu úloh, jejich frekvence a doby vykonání v nejhorším případě a zkontrolujte, zda plánovatelnost skutečně platí, nebo se úlohy tiše nahromadily za to, co základ dokáže zaručit. Chraňte se před inverzí priorit, kdy nízkoprioritní úloha držící zámek zdrží vysokoprioritní. Volba základu ze zvyku místo podle sady úloh je způsob, jak časové záruky tiše erodují.

3. **Kde přesně je hranice mezi deterministickým zařízením a flexibilním cloudovým zázemím a je dost čistá na to, abyste na jedné straně postupovali rychle, aniž byste ohrozili druhou?** Hlavní kompromis kapitoly vzdává flexibilitu, aby koupil determinismus a bezpečnost, a dovedností je utratit tuto výměnu jen tam, kde to termín nebo riziko skutečně vyžaduje. Čistá hranice umožňuje, aby bezpečnostně kritický firmware zůstal konzervativní a certifikovaný, zatímco cloudové zázemí iteruje rychle, takže se obojí vyvíjí svým bezpečným tempem. Přineste svou architekturu a najděte tento šev: co musí být prokazatelně deterministické a aktualizované podepsanou, ověřenou cestou, a co se může na serveru měnit každý týden. Rozmazání hranice vtahuje cloudové návyky (dynamickou alokaci, časování typu nejlepší snaha) do řídicí cesty, nebo zbytečně zpomaluje zázemí na tempo firmwaru. Správné umístění hranice je to, co zachová jak důkazy o bezpečnosti, tak rychlost dodávek.

4. **Který standard funkční bezpečnosti řídí každý váš produkt a jak daleko je současný důkaz od toho, co by auditor přijal?** Standard (IEC 61508, ISO 26262 pro silniční vozidla, DO-178C pro palubní software, IEC 62304 pro zdravotnické prostředky) je často zákonem a vyžaduje dohledatelnost od požadavku přes kód k testu, kterou na konci nelze předstírat. U velkého týmu je riziko, že skupiny přijímají papírovou stopu nerovnoměrně, takže jedna produktová řada je připravená na audit, zatímco jiná v polovině certifikace zjistí, že její požadavky nikdy nebyly dohledatelné. Konkurujícím tahem je rychlost: plná dohledatelnost a vynucování MISRA C zpomalují každodenní iteraci a tým pod tlakem termínu je v pokušení odložit důkazy „na později“. Přineste současnou matici dohledatelnosti, dosud otevřené nálezy statické analýzy a poctivou analýzu mezer vůči cílové úrovni jistoty. V podnikovém a státním kontextu přidejte dodací lhůtu certifikace a očekávání auditora, protože dodatečná tvorba důkazů po návrhu je pomalá, nákladná a někdy nemožná a zmeškaná certifikace může zcela zablokovat přístup na trh.

5. **Kdyby se zítra v nasazeném zařízení našla vážná vada, jak rychle byste ji dokázali bezpečně opravit v celé flotile a nacvičili jste si návrat?** Zařízení, které nemůžete záplatovat, se stává trvalým bezpečnostním a zabezpečovacím závazkem a fyzické stažení z trhu stojí řádově víc než podepsaná aktualizace na dálku. Napětí je v tom, že neopatrný aktualizační mechanismus je sám plochou útoku a rizikem znehodnocení: cesta OTA, která instaluje nepodepsané obrazy nebo se neumí vrátit po špatném startu, může z jednoho špatného vydání udělat miliony mrtvých kusů. Přineste návrh aktualizací (kryptografický podpis, ověření podpisu před instalací, atomická instalace, automatický návrat k osvědčenému obrazu), stav secure boot a hardwarového kořene důvěry a poslední okamžik, kdy někdo skutečně návrat vyzkoušel na reálném hardwaru. U podnikové nebo veřejné flotily přidejte, kdo odpovídá za podpisové klíče a jak byste odvolali kompromitovaný, protože uniklý klíč nebo sdílené výchozí heslo mohou kompromitovat celou flotilu najednou.

6. **Jsou vaše rozpočty paměti, procesoru a energie zapsané s tvrdými stropy a prověřuje vaše testovací strategie jak simulaci, tak skutečný hardware?** Záruky reálného času stojí na době vykonání v nejhorším případě a pevné paměťové stopě, ne na průměrném chování, takže nerozpočtovaná alokace na haldě nebo netestovaná zátěž v nejhorším případě je místem, kde determinismus tiše eroduje. U velkého týmu je nebezpečím drift: úlohy se hromadí, paměť roste a rozpočet nikdo nevlastní, dokud zařízení neselže v terénu po týdnech běhu. Kompromisem je pokrytí versus náklady, protože stanoviště hardware-in-the-loop, které vstřikuje poruchy jako zaseknuté čidlo, je drahé postavit, zatímco čistá simulace skrývá časové chyby, které se objeví jen na skutečném čipu. Přineste zdokumentované rozpočty, změřené doby vykonání v nejhorším případě vůči nim a důkaz, že vaše pipeline před vydáním spouští jednotkové testy na vrstvě abstrakce, simulaci a hardware-in-the-loop. V regulovaném a státním prostředí to svažte se strukturálním pokrytím testy, které standard vyžaduje, protože auditor bude chtít důkaz, že poruchové stavy byly vyzkoušeny, ne ujištění, že průměrný případ vypadal v pořádku.

## Pohled podle sektoru

**Startup.** Dominují rychlost a přežití, proto zvolte lehký RTOS nebo jednoduchou smyčku na holém hardwaru, zakažte dynamickou alokaci po startu a měřte dobu vykonání v nejhorším případě u své jediné kritické smyčky místo honby za certifikačním rozpočtem, který nemáte. Formální procesy funkční bezpečnosti vynechte, pokud je váš trh nevynucuje, ale nikdy nevynechejte podepsané aktualizace na dálku s automatickým návratem: mladá firma nepřežije stažení z trhu a oprava na dálku je rozdíl mezi špatnou nocí a mrtvým produktem. Držte firmware zařízení malý a konzervativní, aby vaši vzácní inženýři neudržovali pipeline, kterou si nemohou dovolit.

**Malá firma.** Bez specialisty na vestavěné systémy se opřete o ověřené moduly, referenční návrhy a dodavatelské distribuce RTOS místo psaní vlastního plánovače nebo bootloaderu. Volbu postavit, nebo koupit zarámujte podle toho, kdo bude zařízení příštích deset let záplatovat: koupený stack zabezpečení a aktualizací, na který se můžete spolehnout, poráží zakázkový, který už nemá kdo udržovat. S výchozími hesly, otevřenými ladicími rozhraními a nepodepsanými aktualizacemi zacházejte jako s nejpravděpodobnějšími selháními, protože jejich prevence je levná a jejich objevení v terénu zničující.

**Podnik.** Problémem je konzistence napříč mnoha produktovými řadami a týmy: sdílená politika základu pro běh, společné šablony rozpočtů zdrojů, vynucovaná MISRA C a statická analýza a jediná certifikovaná platforma aktualizací na dálku a secure boot, aby ji každá skupina nevymýšlela znovu. Břemeno funkční bezpečnosti a hardware-in-the-loop rozpočtujte výslovně, standardizujte rozhraní hardwarové abstrakce, aby vyprodaný čip neuvěznil produkt, a časové důkazy, bezpečnostní artefakty a stav zabezpečení flotily řiďte jako spravovaná aktiva, ne jako folklór po týmech. Jediné slabé výchozí heslo v celé flotile je závazek podnikového rozsahu, proto správu přihlašovacích údajů a klíčů centralizujte.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí každou volbu. Vyžadujte po dodavatelích vývoj palubního, zdravotnického nebo obranného softwaru podle řídicího standardu (DO-178C, IEC 62304, IEC 61508) na úrovni jistoty odpovídající nebezpečí a předání důkazů o dohledatelnosti a strukturálním pokrytí, které auditoři přezkoumají. Požadujte secure boot, hardwarový kořen důvěry a řízený, podepsaný proces aktualizací v terénu, protože neověřená aktualizace letového nebo síťového systému je nepřijatelná. Upřednostňujte smlouvy udělující práva ke zdrojovému kódu, bezpečnostním artefaktům a možnosti opětovné certifikace s druhým dodavatelem, aby odchod dodavatele z trhu neuvěznil systém, na němž veřejnost závisí desetiletí.

## Příklady

**Startup.** Malý hardwarový startup stavějící bateriový monitor kvality ovzduší píše firmware proti lehkému RTOS s pevnou sadou úloh a bez dynamické alokace po startu, takže zařízení, které se dodá, je zařízení, které běží roky na knoflíkový článek. I bez certifikačního rozpočtu tým měří dobu vykonání smyčky čtení čidla v nejhorším případě a před každým vydáním testuje jednotku proti vstříknutým poruchovým stavům na zkušebním stanovišti. Podepsané aktualizace na dálku s automatickým návratem jim umožňují opravit vadu ve všech dodaných kusech, takže špatné čtení v terénu neznamená stažení z trhu, které by mladá firma nepřežila.

**Podnik.** Výrobce připojených vozidel staví elektronickou řídicí jednotku brzdění. Tvrdá řídicí smyčka reálného času běží na RTOS s rate-monotonic plánováním a statickou pamětí a každá úloha nese změřenou dobu vykonání v nejhorším případě. Tým vyvíjí podle ISO 26262 s plnou dohledatelností od požadavku přes kód k testu a vynucuje MISRA C statickou analýzou při každém commitu. Stanoviště hardware-in-the-loop přehrává tisíce dopravních scénářů včetně vstříknutých poruch čidel, než se jakýkoli firmware dodá. Podepsané aktualizace OTA umožňují firmě opravit vadu v celé flotile bez drahého stažení, s automatickým návratem, pokud auto nenastartuje nový obraz.

**Státní správa.** Národní letecký úřad certifikuje nový počítač pro řízení letu. Dodavatel vyvíjí palubní software podle DO-178C na úrovni jistoty odpovídající nebezpečí a vytváří důkazy o pokrytí požadavků a strukturálním pokrytí testy, které auditoři přezkoumávají. Časování je prokázáno jako deterministické pod zátěží v nejhorším případě, s omezenou latencí přerušení a bez dynamické alokace po startu. Secure boot a hardwarový kořen důvěry zajišťují, že běží jen podepsaný, certifikovaný firmware. Aktualizace v terénu probíhají řízeným, podepsaným procesem, protože neověřená aktualizace letového systému je nepřijatelná.

## Obchodní zdůvodnění: motivace, ROI a TCO

Obchodnímu zdůvodnění dominuje cena selhání a cena přístupu na trh. V regulovaných oblastech nemůžete produkt bez bezpečnostní certifikace vůbec prodávat, takže náklady procesu jsou prostě cenou vstupu. Navíc jsou vady v nasazeném hardwaru mimořádně drahé: fyzické stažení z trhu stojí mnohem víc než cloudová oprava a bezpečnostní incident nese odpovědnost, regulační pokuty a poškození pověsti, které může ukončit produktovou řadu. Zabudovat bezpečnost, determinismus a aktualizovatelnost od začátku je levné ve srovnání s tím, když jejich absenci objevíte v terénu.

Návratnost investice zarámujte kolem odvrácených stažení z trhu, rychlejší certifikace a delší životnosti zařízení. Robustní schopnost OTA promění mnoho potenciálních stažení na levné vzdálené opravy a každé odvrácené stažení může zaplatit celý aktualizační program. Důsledná analýza WCET a rozpočtování zdrojů vám umožní s jistotou dodávat na levnějším hardwaru, což snižuje jednotkové náklady napříč velkou flotilou. U celkových nákladů vlastnictví pamatujte, že tato zařízení žijí roky nebo desetiletí: břemeno údržby, bezpečnostního záplatování a podpory (kapitola 3.7) převyšuje počáteční stavbu. Navrhování pro aktualizovatelnost, jasná hardwarová abstrakce a zdokumentované rozpočty jsou to, co udrží tento dlouhý ocas dostupný.

## Antivzory a úskalí

- **Optimalizace na průměrný případ.** Splnit termín „obvykle“ znamená nesplnit tvrdý požadavek reálného času.
- **Dynamická alokace v řídicí cestě.** Fragmentace haldy způsobí selhání, které se objeví až po týdnech běhu.
- **Tučné obsluhy přerušení.** Těžké zpracování uvnitř přerušení rozbije časový rozpočet a vytváří souběhy.
- **Ignorování standardu až do auditu.** Dodatečná tvorba dohledatelnosti a důkazů je pomalá, nákladná a někdy nemožná.
- **Dodání bez cesty aktualizace.** Zařízení, které nemůžete záplatovat, se stává trvalým bezpečnostním a zabezpečovacím závazkem.
- **Výchozí hesla a otevřená rozhraní.** Jediné slabé heslo promění flotilu IoT v botnet.
- **Testování jen na simulátoru nebo jen na hardwaru.** Každé skrývá chyby, které by druhé zachytilo; potřebujete obojí.
- **Zacházení s hardwarem jako s problémem někoho jiného.** Časování, pořadí bajtů a zvláštnosti čidel jsou zde softwarové záležitosti.

## Model zralosti

- **Úroveň 1: Zahájení.** Na časování se doufá, neanalyzuje se. Paměť se alokuje dynamicky podle libosti. Neřídí se žádný standard funkční bezpečnosti. Testování je ruční a jen na zařízení. Zařízení po dodání nelze aktualizovat, takže vada v terénu znamená stažení z trhu nebo trvalý závazek.
- **Úroveň 2: Rozvoj.** Některé úlohy mají změřené časování a existuje základní RTOS nebo strukturovaná smyčka, ale praxe se tým od týmu liší. Kódovací pravidla existují, ale nevynucují se. Testování zahrnuje trochu simulace. Na některých produktech existuje ruční, riskantní cesta aktualizace, na jiných ne. Dobré návyky jsou přítomné, ale nekonzistentní a nic nezaručuje, že je zdědí další produktová řada.
- **Úroveň 3: Standardizace.** Časové požadavky jsou klasifikovány jako tvrdé, pevné nebo měkké a analyzovány dobou vykonání v nejhorším případě a metodou plánovatelnosti, zdokumentovány a vynucovány napříč organizací. Rozpočty paměti, procesoru a energie jsou zapsané s tvrdými stropy. Řídí se příslušný standard funkční bezpečnosti s dohledatelností od požadavku přes kód k testu a MISRA C nebo obdoba se vynucuje statickou analýzou při každém commitu. V pipeline běží testování hardware-in-the-loop. Podepsané, atomické aktualizace na dálku s návratem a secure boot jsou všude povinným základem.
- **Úroveň 4: Řízení.** Organizace měří a řídí svůj soubor vestavěných systémů proti základním hodnotám. Sleduje rezervy doby vykonání v nejhorším případě, rozdělení jitteru, četnost zmeškaných termínů, rezervu paměti a energie, dosud otevřené nálezy statické analýzy, pokrytí certifikačních důkazů a míry úspěšnosti a vracení aktualizací na dálku a porovnává je s dohodnutými cíli. Odchylka od časového nebo zdrojového rozpočtu spouští zásah dřív, než zařízení selže v terénu, a rozhodnutí o vydání jít, nebo nejít stojí na těchto datech, ne na úsudku v daný okamžik. Vedoucí vidí, které produktové řady jsou připravené na audit a které směřují ke zmeškanému termínu nebo překročenému rozpočtu.
- **Úroveň 5: Orchestrace.** Determinismus, důkazy bezpečnosti a zabezpečení se průběžně ověřují a automatizují. Vstřikování poruch a hardware-in-the-loop běží při každé změně a certifikační artefakty vznikají jako vedlejší produkt procesu. Flotila se monitoruje, záplatuje a aktualizuje bezpečně ve velkém po celou dlouhou dobu provozu. Organizace přizpůsobuje základy pro běh, rozpočty zdrojů a přijímání standardů, jak čipy docházejí, hrozby se vyvíjejí a regulace se mění, a převažuje celé portfolio zařízení na základě důkazů místo reagování na každou krizi zvlášť.

## Náměty k diskusi

1. Které úlohy vašeho zařízení jsou skutečně tvrdé v reálném čase a dokážete u každé prokázat, že vždy splní termín?
2. Znáte dobu vykonání své kritické řídicí smyčky v nejhorším případě, nebo jen její průměr?
3. Který standard funkční bezpečnosti řídí váš produkt a jak daleko je váš současný důkaz od toho, co vyžaduje?
4. Kdyby se zítra v nasazeném zařízení našla vážná vada, jak byste ji opravili a jak rychle?
5. Kde ve vaší řídicí cestě stále existuje dynamická alokace paměti a co se stane, když v tisící hodině selže?
6. Jak by vaše flotila IoT odolala útočníkovi, který našel jedno sdílené výchozí heslo?

## Hlavní poznatky

- Vestavěný software běží na omezeném hardwaru a správnost reálného času závisí na časování, ne jen na správné odpovědi.
- Zařaďte každý termín jako tvrdý, pevný nebo měkký a navrhujte pro časování v nejhorším případě, omezený jitter a determinismus před hrubou rychlostí.
- RTOS nebo holý hardware volte záměrně a paměť, procesor a energii rozpočtujte jako pevné, prvotřídní zdroje.
- Obsluhy přerušení držte drobné, chraňte sdílená data a hardware izolujte za čistými, testovatelnými rozhraními ovladačů.
- Standard funkční bezpečnosti, který vaše oblast vyžaduje (IEC 61508, ISO 26262, DO-178C, IEC 62304, MISRA C), přijměte brzy s plnou dohledatelností.
- Testujte simulací a hardware-in-the-loop a od prvního dne budujte bezpečné, podepsané aktualizace na dálku s možností návratu a zabezpečení zařízení.

## Reference a další četba

- IEC 61508, *Functional Safety of Electrical/Electronic/Programmable Electronic Safety-related Systems*
- ISO 26262, *Road Vehicles: Functional Safety*
- RTCA DO-178C, *Software Considerations in Airborne Systems and Equipment Certification*
- IEC 62304, *Medical Device Software: Software Life Cycle Processes*
- MISRA, *MISRA C: Guidelines for the Use of the C Language in Critical Systems*
- Michael Barr and Anthony Massa, *Programming Embedded Systems*
- Elecia White, *Making Embedded Systems*
- Jane W. S. Liu, *Real-Time Systems*
- Giorgio Buttazzo, *Hard Real-Time Computing Systems: Predictable Scheduling Algorithms and Applications*
- Colin Walls, *Embedded Software: The Works*
- Philip Koopman, *Better Embedded System Software*
- OWASP Internet of Things (IoT) security guidance
